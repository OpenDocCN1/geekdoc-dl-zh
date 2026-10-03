
# PyTorch 便携参考：深度学习模型构建与部署指南

这本简洁、易用的参考手册，将深度学习研究与开发中最流行的框架之一置于您的指尖。作者 Joe Papa 提供了对语法、设计模式和代码示例的即时访问，以加速您的开发并减少您搜索答案的时间。

研究科学家、机器学习工程师和软件开发人员将找到清晰、结构化的 PyTorch 代码，涵盖神经网络开发的每个步骤——从加载数据到自定义训练循环，再到模型优化和 GPU/TPU 加速。快速学习如何使用 AWS、Google Cloud 或 Azure 将您的代码部署到生产环境，并将您的 ML 模型部署到移动和边缘设备。

- 学习基本的 PyTorch 语法和设计模式
- 创建自定义模型和数据转换
- 使用 GPU 和 TPU 训练和部署模型
- 训练和测试深度学习分类器
- 使用优化和分布式训练加速训练
- 访问有用的 PyTorch 库和 PyTorch 生态系统

## 前言

我们正生活在激动人心的时代！我们中的一些人有幸见证了技术的巨大进步——个人电脑的发明、互联网的黎明、手机的普及以及社交媒体的出现。而现在，人工智能领域正在发生重大突破！

见证并参与这一变革令人兴奋。我认为我们才刚刚开始，想到未来十年世界可能发生的变化，真是令人惊叹。我们生活在这样的时代，并能参与人工智能的扩展，这是多么美好的事情啊！

毫无疑问，PyTorch 推动了深度学习和人工智能领域一些最优秀的进展。它可以免费下载和使用，任何拥有电脑或互联网连接的人都可以运行人工智能实验。除了像本书这样更全面的参考书外，还有许多免费和付费的培训课程、博客文章和教程可以帮助您。任何人都可以开始使用 PyTorch 进行机器学习和人工智能研究。

### 谁应该阅读本书

本书面向对机器学习和人工智能感兴趣的初学者和高级用户。最好有一些编写 Python 代码的经验，并对数据科学和机器学习有基本的了解。

如果您刚开始学习机器学习，本书将帮助您学习 PyTorch 的基础知识，并提供一些简单的示例。如果您一直在使用其他框架，如 TensorFlow、Caffe2 或 MXNet，本书将帮助您熟悉 PyTorch API 及其编程思维，从而扩展您的技能。

如果您已经使用 PyTorch 一段时间，本书将帮助您扩展关于加速和优化等高级主题的知识，并在您日常使用 PyTorch 进行开发时提供快速参考资源。

### 我为什么写这本书

学习和掌握 PyTorch 可能非常令人兴奋。有太多东西可以探索！当我刚开始学习 PyTorch 时，我希望有一个单一的资源能教我所有东西。我想要一些能让我很好地从高层次了解 PyTorch 提供的内容的东西，但在我需要深入挖掘时也能提供示例和足够的细节。

有一些非常好的关于 PyTorch 的书籍和课程，但它们通常侧重于张量和深度学习模型的训练。PyTorch 的在线文档也非常好，提供了很多细节和示例；然而，我发现使用它通常很麻烦。我不得不不断点击来学习或谷歌搜索我需要知道的内容。我需要一本放在书桌上的书，可以在编码时做标记和参考。

我的目标是，这将成为您最终的 PyTorch 参考手册。除了通读它以从高层次了解可用的 PyTorch 资源外，我希望您能为您的开发工作标记关键部分，并将其放在书桌上。这样，如果您忘记了什么，可以立即找到答案。如果您喜欢电子书或在线书籍，您可以在网上收藏本书。无论您如何使用它，我希望这本书能帮助你用 PyTorch 创造出一些令人惊叹的新技术！

### 本书导航

如果你刚开始学习 PyTorch，你应该从第 1 章开始，按顺序阅读每一章。各章节从入门到高级主题逐步深入。如果你已经有一些 PyTorch 经验，你可能想直接跳转到最感兴趣的主题。别忘了查看第 8 章关于 PyTorch 生态系统的内容。你一定会发现一些新东西！

本书的大致组织结构如下：

- 第 1 章简要介绍了 PyTorch，帮助你设置开发环境，并提供了一个有趣的示例供你亲自尝试。
- 第 2 章涵盖了张量，这是 PyTorch 的基本构建块。它是 PyTorch 中一切的基础。
- 第 3 章全面介绍了如何使用 PyTorch 进行深度学习，第 4 章提供了示例参考设计，让你看到 PyTorch 的实际应用。
- 第 5 章和第 6 章涵盖了更高级的主题。第 5 章向你展示如何为自己的工作定制 PyTorch 组件，而第 6 章则展示如何加速训练和优化模型。
- 第 7 章向你展示如何通过本地机器、云服务器以及移动或边缘设备将 PyTorch 部署到生产环境。
- 第 8 章通过介绍 PyTorch 生态系统、描述流行的包以及列出额外的培训资源，指导你下一步的方向。

### 本书使用的约定

本书使用以下排版约定：

*斜体*

表示新术语、URL、电子邮件地址、文件名和文件扩展名。

等宽字体

用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

**等宽粗体**

显示用户应按原样输入的命令或其他文本。此外，粗体用于表格中函数的强调。

*等宽斜体*

显示应替换为用户提供的值或由上下文确定的值的文本。此外，表格中列出的斜体转换目前不被 TorchScript 支持。

### 使用代码示例

补充材料（代码示例、练习等）可从 `https://github.com/joe-papa/pytorch-book` 下载。

如果你对代码示例有技术问题或遇到问题，请发送电子邮件至 `bookquestions@oreilly.com`。

本书旨在帮助你完成工作。通常，如果本书提供了示例代码，你可以在你的程序和文档中使用它。除非你复制了大部分代码，否则你不需要联系我们获取许可。例如，编写一个使用本书中多个代码块的程序不需要许可。销售或分发 O'Reilly 书籍中的示例则需要许可。通过引用本书和引用示例代码来回答问题不需要许可。将本书中大量的示例代码纳入你的产品文档则需要许可。

我们感谢但通常不要求署名。署名通常包括书名、作者、出版商和 ISBN。例如：“*PyTorch Pocket Reference* by Joe Papa (O’Reilly). Copyright 2021 Mobile Insights Technology Group, LLC, 978-1-492-09000-7.”

如果你觉得你对代码示例的使用超出了合理使用或上述许可的范围，请随时通过 `permissions@oreilly.com` 联系我们。

### O’Reilly 在线学习

![O'Reilly Logo](image_placeholder)

40 多年来，*O’Reilly Media* 一直提供技术和商业培训、知识和见解，以帮助公司取得成功。

我们独特的专家和创新者网络通过书籍、文章和我们的在线学习平台分享他们的知识和专业知识。O’Reilly 的在线学习平台为你提供按需访问的直播培训课程、深入的学习路径、交互式编码环境以及来自 O’Reilly 和 200 多家其他出版商的大量文本和视频。更多信息，请访问 `http://oreilly.com`。

### 如何联系我们

请将有关本书的意见和问题寄给出版商：

O’Reilly Media, Inc.

1005 Gravenstein Highway North

Sebastopol, CA 95472

800-998-9938 (in the United States or Canada)

707-829-0515 (international or local)

707-829-0104 (fax)

我们有一个关于本书的网页，上面列出了勘误、示例和任何其他信息。你可以通过 `https://oreil.ly/PyTorch-pocket` 访问此页面。

发送电子邮件至 `bookquestions@oreilly.com` 评论或提出有关本书的技术问题。

有关我们书籍和课程的新闻和信息，请访问 `http://oreilly.com`。

在 Facebook 上找到我们：`http://facebook.com/oreilly`

在 Twitter 上关注我们：`http://twitter.com/oreillymedia`

在 YouTube 上观看我们：`http://youtube.com/oreillymedia`

### 致谢

作为一名读者，我在阅读其他作者的致谢时常常感到惊讶。写一本书绝非易事，而写一本好书需要许多人的支持。阅读致谢不断提醒我们，我们无法独自完成。

我感谢我的朋友 Matt Kirk 的支持和鼓励，我在多年前的一次 O’Reilly 会议上认识了他。他对个人发展的共同热情激励着我创作书籍和课程，帮助他人在个人和职业上充分发挥潜力。疫情期间我们每周的 Zoom 聊天和自助项目确实帮助我保持了理智。没有 Matt，这本书就不可能完成。

我要感谢 Rebecca Novack 提议这个项目并对我寄予信任，以及 O’Reilly 的工作人员使这个项目得以实现。

写书需要努力，但写一本好书需要关心读者的专注的审阅者。我要感谢 Mike Drob、Axel Sirota 和 Jeff Bleiel 花时间审阅本书并提供了无数建议。Mike 的建议增加了很多我原本会忽略的实用资源。他确保我们使用的是在线文档中找不到的最先进工具和最佳实践。

Axel 对细节的关注令人难以置信。我感谢他的鼓励以及审阅本书代码和技术细节的努力。Jeff 是一位出色的编辑。我感谢他对本书顺序和流程的建议。他极大地帮助我成为了一名更好的作者。

PyTorch 确实是一个社区项目。我感谢 Facebook 的员工和 1,700 多位贡献者开发了这个机器学习框架。我特别要感谢那些创建文档和教程的人，他们帮助像我这样的人快速学习 PyTorch。

一些对我帮助最大的个人包括 Suraj Subramanian、Seth Juarez、Cassie Breviu、Dmitry Soshnikov、Ari Bornstein、Soumith Chintala、Justin Johnson、Jeremy Howard、Rachel Thomas、Francisco Ingham、Sasank Chilamkurthy、Nathan Inkawich、Sean Robertson、Ben Trevett、Avinash Sajanshetty、James Reed、Michael Suo、Michela Paganini、Shen Li、Séb Arnold、Rohan Varma、Pritam Damania、Jeff Tang 以及无数关于 PyTorch 主题的博主和 YouTuber。

我感谢 Manbir Gulati 向我介绍了 PyTorch，感谢 Rob Miller 给了我领导 PyTorch AI 项目的机会。我也感谢与我的朋友 Isaac Privitera 分享关于本书的深度学习想法。

当然，没有我妈妈 Grace 的辛勤工作和奉献，我在生活中将一事无成，她带领我们从 humble beginnings 走出来，给了我哥哥和我一个生活的机会。我每天都想念她。

特别感谢我的哥哥 Vinnie，他在完成我的家庭项目方面帮了大忙，让我有更多时间写作。我感谢我的继父 Lou 在我撰写本书时给予的支持。

在撰写本书时，我还要感谢我的孩子们——萨凡纳、卡罗琳和乔治，感谢他们在爸爸工作时表现出的耐心和理解。

最后，我要感谢我的妻子艾米丽。她在我一生中始终不遗余力地支持我的想法和梦想。当我着手撰写本书时，我当然再次依赖了她。在疫情期间照顾我们的三个孩子并承担新的责任，这是一项艰巨的任务。

尽管如此，她一直是我完成写作所需的支持。事实上，在撰写本书期间，我们得知我们即将迎来第四个孩子！我的妻子总是面带微笑、开着玩笑（这些玩笑常常是拿我开涮）来应对一切，我爱她这一点。

## 第1章

### PyTorch简介

PyTorch是最受欢迎的深度学习 Python 库之一，被 AI 研究界广泛使用。许多开发者和研究人员使用 PyTorch 来加速深度学习研究的实验和原型开发。

在本章中，我将简要介绍 PyTorch 是什么，以及使其受欢迎的一些特性。我还将向你展示如何在本地机器和云端安装和设置 PyTorch 开发环境。在本章结束时，你将能够验证 PyTorch 是否正确安装，并运行一个简单的 PyTorch 程序。

#### 什么是PyTorch？

PyTorch 库主要由 Facebook 的人工智能研究实验室（FAIR）开发，是一款免费且开源的软件，拥有超过 1700 名贡献者。它允许你轻松运行基于数组的计算、构建动态神经网络，并在 Python 中执行自动微分，同时提供强大的图形处理单元（GPU）加速——这些都是深度学习研究所需的重要特性。虽然有些人用它进行加速张量计算，但大多数人用它进行深度学习开发。

PyTorch 简单灵活的接口能够实现快速实验。你可以用几行代码加载数据、应用转换并构建模型。然后，你可以灵活地编写自定义的训练、验证和测试循环，并轻松部署训练好的模型。

它拥有强大的生态系统和庞大的用户社区，包括斯坦福大学等高校以及 Uber、NVIDIA 和 Salesforce 等公司。2019 年，PyTorch 在机器学习和深度学习会议论文中占据主导地位：69% 的计算机视觉与模式识别会议（CVPR）论文使用了 PyTorch，超过 75% 的计算语言学协会（ACL）和北美分会（NAACL）论文使用了它，超过 50% 的国际学习表征会议（ICLR）和国际机器学习会议（ICML）论文也使用了它。GitHub 上还有超过 60,000 个与 PyTorch 相关的代码库。

许多开发者和研究人员使用 PyTorch 来加速深度学习研究的实验和原型开发。其简单的 Python API、GPU 支持和灵活性使其成为学术和商业研究机构的热门选择。自 2018 年开源以来，PyTorch 已达到稳定版本，并可轻松安装在 Windows、Mac 和 Linux 操作系统上。该框架持续快速发展，现在支持部署到云端和移动平台的生产环境。

#### 为什么使用PyTorch？

如果你正在学习机器学习、进行深度学习研究或构建 AI 系统，你可能需要使用深度学习框架。深度学习框架使得执行常见任务（如数据加载、预处理、模型设计、训练和部署）变得容易。由于其简单性、灵活性和 Python 接口，PyTorch 在学术和研究界非常受欢迎。以下是学习和使用 PyTorch 的一些理由：

- **PyTorch 很受欢迎**

  许多公司和研究机构将 PyTorch 作为其主要的深度学习框架。事实上，一些公司已经在 PyTorch 之上构建了自定义的机器学习工具。因此，PyTorch 技能需求旺盛。

- **PyTorch 受到所有主要云平台的支持，例如亚马逊网络服务（AWS）、谷歌云平台（GCP）、微软 Azure 和阿里云**

  你可以启动一个预装了 PyTorch 的虚拟机，实现无缝开发。你可以使用预构建的 Docker 镜像，在云 GPU 平台上进行大规模训练，并以生产规模运行模型。

- **PyTorch 受到 Google Colaboratory 和 Kaggle Kernels 的支持**

  你可以在浏览器中运行 PyTorch 代码，无需安装或配置。你可以通过在 Kaggle 内核中直接运行 PyTorch 来参加 Kaggle 竞赛。

- **PyTorch 成熟且稳定**

  PyTorch 定期维护，目前已超过 1.8 版本。

- **PyTorch 支持 CPU、GPU、TPU 和并行处理**

  你可以使用 GPU 和 TPU 加速训练和推理。张量处理单元（TPU）是谷歌开发的 AI 加速专用集成电路（ASIC）芯片，旨在为神经网络硬件加速提供 GPU 的替代方案。通过并行处理，你可以在 CPU 上进行预处理，同时在 GPU 或 TPU 上训练模型。

- **PyTorch 支持分布式训练**

  你可以在多台机器的多个 GPU 上训练神经网络。

- **PyTorch 支持部署到生产环境**

  借助较新的 TorchScript 和 TorchServe 功能，你可以轻松地将模型部署到包括云服务器在内的生产环境。

- **PyTorch 开始支持移动部署**

  虽然目前仍处于实验阶段，但你现在可以将模型部署到 iOS 和 Android 设备。

- **PyTorch 拥有庞大的生态系统和一系列开源库**

  Torchvision、fastai 和 PyTorch Lightning 等库扩展了功能，并支持自然语言处理（NLP）和计算机视觉等特定领域。

- **PyTorch 还拥有 C++ 前端**

  虽然本书将重点介绍 Python 接口，但 PyTorch 也支持 C++ 前端接口。如果你需要构建高性能、低延迟或裸机应用程序，你可以使用与 Python API 相同的设计和架构，用 C++ 编写它们。

- **PyTorch 原生支持开放神经网络交换（ONNX）格式**

  你可以轻松地将模型导出为 ONNX 格式，并在兼容 ONNX 的平台、运行时或可视化工具中使用它们。

- **PyTorch 拥有庞大的开发者社区和用户论坛**

  PyTorch 论坛上有超过 38,000 名用户，通过访问 [PyTorch 讨论论坛](https://discuss.pytorch.org/)，你可以轻松获得支持或向社区提问。

#### 入门

如果你熟悉 PyTorch，你可能已经安装并设置了开发环境。如果没有，我将在本节中向你展示一些选项。最快的入门方式是使用 Google Colaboratory（或 Colab）。Google Colab 是一个免费的基于云的开发环境，类似于 Jupyter Notebook，并且已经预装了 PyTorch。Colab 提供免费的有限 GPU 支持，并且可以很好地与 Google Drive 集成，用于保存和共享笔记本。

如果你没有互联网访问权限，或者你想在自己的硬件上运行 PyTorch 代码，那么我将向你展示如何在本地机器上安装 PyTorch。你可以在 Windows、Linux 和 macOS 操作系统上安装 PyTorch。我建议你使用 NVIDIA GPU 进行加速，但这不是必需的。

最后，你可能想使用 AWS、Azure 或 GCP 等云平台来开发 PyTorch 代码。如果你想使用云平台，我将向你展示在每个平台上快速入门的选项。

##### 在 Google Collaboratory 中运行



# 使用 Google Colab 验证 PyTorch 环境

使用 Google Colab，你可以在浏览器中编写和执行 Python 和 PyTorch 代码。你可以将文件直接保存到你的 Google Drive 账户，并轻松地与他人共享你的工作。要开始使用，请访问 Google Colab 网站，如图 1-1 所示。

![](img/c0994f9ba0c2846e753d92f03dd1981c_20_0.png)

如果你已经登录了你的 Google 账户，你会看到一个弹出窗口。点击右下角的“新建笔记本”。如果弹出窗口没有出现，请点击“文件”并从菜单中选择“新建笔记本”。系统会提示你登录或创建一个 Google 账户，如图 1-2 所示。

![](img/c0994f9ba0c2846e753d92f03dd1981c_21_0.png)

图 1-2. Google 登录

要验证你的配置，请导入 PyTorch 库，打印已安装的版本，并检查你是否正在使用 GPU，如图 1-3 所示。

![](img/c0994f9ba0c2846e753d92f03dd1981c_21_1.png)

图 1-3. 在 Google Colaboratory 中验证 PyTorch 安装

默认情况下，我们的 Colab 笔记本不使用 GPU。你需要从“运行时”菜单中选择“更改运行时类型”，然后从“硬件加速器”下拉菜单中选择 GPU 并点击“保存”，如图 1-4 所示。

![](img/c0994f9ba0c2846e753d92f03dd1981c_22_0.png)

现在，通过选择单元格并按 Shift-Enter 再次运行该单元格。你应该会看到 `is_available()` 的输出为 True，如图 1-5 所示。

![](img/c0994f9ba0c2846e753d92f03dd1981c_22_1.png)

> **注意**
> 
> Google 提供了一个名为 Colab Pro 的付费版本，它提供更快的 GPU、更长的运行时间和更多的内存。对于本书中的示例，免费版的 Colab 应该就足够了。

现在你已经验证了 PyTorch 已安装，并且知道了版本。你还验证了你有一个可用的 GPU，并且正确的驱动程序已安装并正常运行。接下来，我将向你展示如何在本地机器上验证你的 PyTorch。

## 在本地计算机上运行

在某些情况下，你可能希望在本地机器或你自己的服务器上安装 PyTorch。例如，你可能希望使用本地存储，或者使用你自己的 GPU 或更快的 GPU 硬件，或者你可能没有互联网访问。运行 PyTorch 不需要 GPU，但运行 GPU 加速则需要。我建议使用 NVIDIA GPU，因为 PyTorch 与用于 GPU 支持的计算统一设备架构 (CUDA) 驱动程序紧密相关。

> **警告**
> 
> 首先检查你的 GPU 和 CUDA 版本！PyTorch 仅支持特定的 GPU 和 CUDA 版本，并且许多 Mac 电脑使用非 NVIDIA GPU。如果你使用的是 Mac，请通过点击菜单栏上的 Apple 图标，选择“关于本机”，然后点击“显示器”标签页来验证你是否有 NVIDIA GPU。如果你在 Mac 上看到 NVIDIA GPU 并想使用它，你将需要从头开始构建 PyTorch。如果你没有看到 NVIDIA GPU，你应该使用仅支持 CPU 的 PyTorch 版本，或者选择另一台具有不同操作系统的计算机。

PyTorch 网站提供了一个方便的浏览器安装工具，如图 1-6 所示。选择最新的稳定版本、你的操作系统、你首选的 Python 包管理器（推荐 Conda）、Python 语言和你的 CUDA 版本。执行命令行并按照你的配置说明进行操作。请注意先决条件、安装说明和验证方法。

![](img/c0994f9ba0c2846e753d92f03dd1981c_24_0.png)

图 1-6. PyTorch 在线安装配置工具

你应该能够在你最喜欢的 IDE（Jupyter Notebook、Microsoft Visual Studio Code、PyCharm、Spyder 等）或从终端运行验证代码片段。图 1-7 展示了如何在 Mac 的终端中验证是否安装了正确版本的 PyTorch。相同的命令也可用于在 Windows 或 Linux 终端中进行验证。

![](img/c0994f9ba0c2846e753d92f03dd1981c_24_1.png)

图 1-7. 使用 Mac 终端验证 PyTorch

## 在云平台上运行

如果你熟悉 AWS、GCP 或 Azure 等云平台，你可以在云端运行 PyTorch。云平台为训练和部署深度学习模型提供了强大的硬件和基础设施。请记住，使用云服务，尤其是 GPU 实例，会产生额外费用。要开始使用，请按照你所选平台的在线 PyTorch 云设置指南中的说明进行操作。

设置你的云环境超出了本书的范围，但我将总结可用的选项。每个平台都提供虚拟机实例以及支持 PyTorch 开发的托管服务。

### 在 AWS 上运行

AWS 提供了多种在云端运行 PyTorch 的选项。如果你喜欢完全托管的服务，可以使用 AWS SageMaker；或者如果你更愿意管理自己的基础设施，可以使用 AWS 深度学习 Amazon 机器映像 (AMI) 或容器：

*Amazon SageMaker*

这是一个用于训练和部署模型的完全托管服务。你可以从仪表板运行 Jupyter Notebook，并使用 SageMaker Python SDK 在云端训练和部署模型。你可以在专用的 GPU 实例上运行你的笔记本。

*AWS 深度学习 AMI*

这些是预配置的虚拟机环境。你可以选择 Conda AMI，它预装了许多库（包括 PyTorch），或者如果你更喜欢一个干净的环境来设置私有仓库或自定义构建，可以使用基础 AMI。

*AWS 深度学习容器*

这些是预装了 PyTorch 的 Docker 镜像。它们使你能够跳过从头开始构建和优化环境的过程，主要用于部署。

有关如何开始的更详细信息，请查阅“在 AWS 上开始使用 PyTorch”的说明。

### 在 Microsoft Azure 上运行

Azure 也提供了多种在云端运行 PyTorch 的选项。你可以使用名为 Azure Machine Learning 的完全托管服务来开发 PyTorch 模型，或者如果你更愿意管理自己的基础设施，可以运行数据科学虚拟机 (DSVM)：

*Azure Machine Learning*

这是一个用于构建和部署模型的企业级机器学习服务。它包括一个拖放式设计器和 MLOps 功能，可与现有的 DevOps 流程集成。

*DSVM*

这些是预配置的虚拟机环境。它们预装了 PyTorch 和其他深度学习框架，以及 Jupyter Notebook 和 VS Code 等开发工具。

有关如何开始的更详细信息，请查阅 Azure Machine Learning 文档。

### 在 Google Cloud Platform 上运行

GCP 也提供了多种在云端运行 PyTorch 的选项。你可以使用名为 AI Platform Notebooks 的托管服务来开发 PyTorch 模型，或者如果你更愿意管理自己的基础设施，可以运行深度学习 VM 镜像：

*AI Platform Notebooks*

这是一个托管服务，其集成的 JupyterLab 环境允许你创建预配置的 GPU 实例。

*深度学习 VM 镜像*

这些是预配置的虚拟机环境。它们预装了 PyTorch 和其他深度学习框架以及开发工具。

有关如何开始的更详细信息，请查阅 Google Cloud “AI 和机器学习产品”中的说明。

## 验证你的 PyTorch 环境

无论你使用 Colab、你的本地机器还是你最喜欢的云平台，你都应该验证 PyTorch 是否正确安装，并检查你是否有可用的 GPU。你已经看到了如何在 Colab 中执行此操作。要验证 PyTorch 是否正确安装，请使用以下代码片段。该代码导入 PyTorch 库，打印版本，并检查是否有可用的 GPU：

```
import torch
print(torch.__version__)
print(torch.cuda.is_available())
```

> **警告**
> 
> 你使用 `import torch` 导入库，而不是 `import pytorch`。PyTorch 最初基于 torch 库，这是一个基于 C 和 Lua 编程语言的开源机器学习框架。将库命名为 torch 允许 Torch 代码在更高效的 PyTorch 实现中被重用。

## 一个有趣的例子

既然你已经验证了你的环境配置正确，让我们编写一个有趣的例子来展示 PyTorch 的一些特性，并演示机器学习的最佳实践。在这个例子中，我们将构建一个经典的图像分类器

### 图像分类示例

我们将使用一个预训练的图像分类神经网络来识别图像内容，该网络可以从1000个可能的类别中进行选择。

你可以从[本书的GitHub仓库](https://github.com)访问此示例并跟随操作。尝试在 Google Colab、本地机器或 AWS、Azure、GCP 等云平台上运行代码。不必担心理解机器学习的所有概念，我们将在本书中更详细地介绍它们。

> **注意**
> 
> 在实践中，你会在代码开头导入所有必要的库。然而，在这个示例中，我们将按需导入库，以便你能看到每个任务需要哪些库。

首先，让我们选择一张要分类的图像。在这个例子中，我们将选择一杯新鲜热咖啡。使用以下代码将咖啡图像下载到你的本地环境：

```python
import urllib.request

url = 'https://pytorch.tips/coffee'
fpath = 'coffee.jpg'
urllib.request.urlretrieve(url, fpath)
```

注意，代码使用了 urllib 库的 `urlretrieve()` 函数从网络获取图像。我们通过指定 `fpath` 将文件重命名为 *coffee.jpg*。

接下来，我们使用 Pillow 库（PIL）读取本地图像：

```python
import matplotlib.pyplot as plt
from PIL import Image

img = Image.open('coffee.jpg')
plt.imshow(img)
```

图 1-8 展示了我们的图像。我们可以使用 matplotlib 的 `imshow()` 函数在系统上显示图像，如前面的代码所示。

![](img/c0994f9ba0c2846e753d92f03dd1981c_29_0.png)

注意我们还没有使用 PyTorch。接下来就是激动人心的部分了。我们将把图像传入一个预训练的图像分类神经网络（NN）——但在此之前，我们需要对图像进行 *预处理*。预处理数据在机器学习中非常常见，因为神经网络期望输入满足特定要求。

在我们的示例中，图像数据是一个 RGB 格式、1600×1200 像素的 JPEG 图像。我们需要应用一系列预处理步骤，称为 *transforms*，将图像转换为神经网络所需的正确格式。我们使用 Torchvision 在以下代码中完成此操作：

```python
import torch
from torchvision import transforms

transform = transforms.Compose([
    transforms.Resize(256),
    transforms.CenterCrop(224),
    transforms.ToTensor(),
    transforms.Normalize(
        mean=[0.485, 0.456, 0.406],
        std=[0.229, 0.224, 0.225])])

img_tensor = transform(img)
```

```python
print(type(img_tensor), img_tensor.shape)
# 输出:
# <class 'torch.tensor'> torch.Size([3, 224, 224])
```

我们使用 `Compose()` 变换来定义一系列用于预处理图像的变换。首先，我们需要调整图像大小并裁剪以适应神经网络。图像目前是 PIL 格式，因为这是我们之前读取的方式。但我们的神经网络需要张量输入，因此我们将 PIL 图像转换为张量。

张量是 PyTorch 中的基本数据对象，我们将在下一整章中探索它们。你可以将张量视为 NumPy 数组或具有许多额外功能的数值数组。目前，我们只需将图像转换为数字张量数组以准备就绪。

我们应用另一个称为 `Normalize()` 的变换，将像素值范围重新缩放到 0 到 1 之间。均值和标准差（std）的值是基于用于训练模型的数据预先计算的。归一化图像可以提高分类器的准确性。

最后，我们调用 `transform(img)` 将所有变换应用于图像。如你所见，`img_tensor` 是一个 3×224×224 的 `torch.Tensor`，表示一个 3 通道、224×224 像素的图像。

高效的机器学习以批次处理数据，我们的模型将期望一批数据。然而，我们只有一张图像，因此我们需要创建一个大小为 1 的批次，如以下代码所示：

```python
batch = img_tensor.unsqueeze(0)
print(batch.shape)
# 输出: torch.Size([1, 3, 224, 224])
```

我们使用 PyTorch 的 `unsqueeze()` 函数向张量添加一个维度，创建一个大小为 1 的批次。现在我们有一个大小为 1×3×224×224 的张量，表示批次大小为 1，3 个通道（RGB），每个通道 224×224 像素。PyTorch 提供了许多有用的函数，如 `unsqueeze()` 来操作张量，我们将在下一章中探索其中的许多函数。

现在我们的图像已准备好用于分类神经网络！我们将使用一个著名的图像分类器 AlexNet。AlexNet 在 2012 年赢得了 ImageNet 大规模视觉识别挑战赛。使用 Torchvision 可以轻松加载此模型，如以下代码所示：

```python
from torchvision import models

model = models.alexnet(pretrained=True)
```

我们将使用预训练模型，因此不需要训练它。AlexNet 模型已经使用数百万张图像进行了预训练，在图像分类方面表现相当不错。让我们传入图像看看效果如何：

```python
device = "cuda" if torch.cuda.is_available() else "cpu"
print(device)
# 输出（结果可能不同）: cpu

model.eval()
model.to(device)
y = model(batch.to(device))
print(y.shape)
# 输出: torch.Size([1, 1000])
```

GPU 加速是 PyTorch 的一个关键优势。在第一行中，我们使用 PyTorch 的 `cuda.is_available()` 函数查看我们的机器是否有 GPU。这是 PyTorch 代码中非常常见的一行，我们将在第 2 章和第 6 章中进一步探讨 GPU。我们只对一张图像进行分类，因此这里不需要 GPU，但如果我们有一个巨大的批次，使用 GPU 可能有助于加速。

`model.eval()` 函数将我们的 AlexNet 模型配置为推理或预测模式（相对于训练）。模型的某些组件仅在训练期间使用，我们不想在这里使用它们。使用 `model.to(device)` 和 `batch.to(device)` 将我们的模型和输入数据发送到 GPU（如果可用），执行 `model(batch.to(device))` 运行我们的分类器。

输出 `y` 包含 1000 个输出值。由于我们的批次只包含一张图像，第一个维度是 1，而类别数是 1000，每个类别一个值。值越高，图像包含该类别的可能性越大。以下代码找到获胜类别：

```python
y_max, index = torch.max(y,1)
print(index, y_max)
# 输出: tensor([967]) tensor([22.3059],
#     grad_fn=<MaxBackward0>)
```

使用 PyTorch 的 `max()` 函数，我们看到索引为 967 的类别具有最高值 22.3059，因此是获胜者。然而，我们不知道类别 967 代表什么。让我们加载包含类别名称的文件来找出：

```python
url = 'https://pytorch.tips/imagenet-labels'

fpath = 'imagenet_class_labels.txt'
urllib.request.urlretrieve(url, fpath)

with open('imagenet_class_labels.txt') as f:
    classes = [line.strip() for line in f.readlines()]

print(classes[967])
# 输出: 967: 'espresso',
```

像我们之前所做的那样，我们使用 `urlretrieve()` 下载包含每个类别描述的文本文件。然后，我们使用 `readlines()` 读取文件并创建一个包含类别名称的列表。当我们打印 `classes[967]` 时，它显示类别 967 是 *espresso*！

使用 PyTorch 的 `softmax()` 函数，我们可以将输出值转换为概率：

```python
prob = torch.nn.functional.softmax(y, dim=1)[0] * 100
print(classes[index[0]], prob[index[0]].item())
# 967: 'espresso', 87.85208892822266
```

要打印某个索引处的概率，我们使用 PyTorch 的 `tensor.item()` 方法。`item()` 方法经常使用，返回张量中包含的数值。结果显示模型有 87.85% 的把握认为这张图像是 espresso。

我们可以使用 PyTorch 的 `sort()` 函数对输出概率进行排序，并查看前五名：



```python
_, indices = torch.sort(y, descending=True)

for idx in indices[0][:5]:
    print(classes[idx], prob[idx].item())
# 输出:
# 967: 'espresso', 87.85208892822266
# 968: 'cup', 7.28359317779541
# 504: 'coffee mug', 4.33521032333374
# 925: 'consomme', 0.36686763167381287
# 960: 'chocolate sauce, chocolate syrup',
#     0.09037172049283981
```

我们看到模型预测图像是`espresso`的概率为87.85%。它还预测`cup`的概率为7.28%，`coffee mug`的概率为4.3%，但它似乎相当确信图像是`espresso`。

你可能现在觉得需要一杯`espresso`。我们在那个例子中涵盖了很多内容！完成所有这些的核心代码实际上要短得多。假设你已经下载了文件，你只需要运行以下代码就可以使用`AlexNet`对图像进行分类：

```python
import torch
from torchvision import transforms, models

transform = transforms.Compose([
    transforms.Resize(256),
    transforms.CenterCrop(224),
    transforms.ToTensor(),
    transforms.Normalize(
        mean=[0.485, 0.456, 0.406],
        std=[0.229, 0.224, 0.225])])

img_tensor = transform(img)
batch = img_tensor.unsqueeze(0)
model = models.alexnet(pretrained=True)

device = "cuda" if torch.cuda.is_available() else "cpu"
model.eval()
model.to(device)
y = model(batch.to(device))

prob = torch.nn.functional.softmax(y, dim=1)[0] * 100
_, indices = torch.sort(y, descending=True)
for idx in indices[0][:5]:
    print(classes[idx], prob[idx].item())
```

这就是如何使用 PyTorch 构建图像分类器。尝试将你自己的图像输入模型，看看它是如何分类的。同时，尝试在另一个平台上完成这个示例。例如，如果你使用 Colab 运行代码，可以尝试在本地或云端运行。

恭喜，你已经验证了你的环境配置正确，并且能够执行 PyTorch 代码！在本书的剩余部分，我们将更深入地探讨每个主题。在下一章中，我们将探索 PyTorch 的基础知识，并提供张量及其操作的快速参考。

## 第 2 章

张量

在深入 PyTorch 开发的世界之前，熟悉 PyTorch 中的基本数据结构`torch.Tensor`（张量）非常重要。通过理解张量，你将了解 PyTorch 如何处理和存储数据。由于深度学习本质上是浮点数的收集和操作，理解张量将帮助你理解 PyTorch 如何实现更高级的深度学习功能。此外，在模型开发过程中预处理输入数据或操作输出数据时，你可能会发现自己经常使用张量操作。

本章旨在作为理解张量和在代码中实现张量函数的快速参考。我将首先描述什么是张量，并向你展示一些简单的示例，说明如何使用函数在 GPU 上创建、操作和加速张量操作。接下来，我们将更广泛地了解用于创建张量和执行数学运算的 API，以便你可以快速参考全面的张量功能列表。在每一节中，我们将探讨一些更重要的函数，识别常见的陷阱，并检查其使用要点。

### 什么是张量？

在 PyTorch 中，张量是一种用于存储和操作数据的数据结构。与 NumPy 数组类似，张量是一个多维数组，包含单一数据类型的元素。张量可用于表示标量、向量、矩阵和 n 维数组，并且派生自`torch.Tensor`类。然而，张量不仅仅是数字数组。从`torch.Tensor`类创建或实例化张量对象，使我们可以访问一组内置的类属性和操作或类方法，这些提供了强大的内置功能。本章将详细描述这些属性和操作。

张量还包含额外的优势，使其比 NumPy 数组更适合深度学习计算。首先，使用 GPU 加速可以显著加快张量操作的速度。其次，张量可以使用多个 CPU 和 GPU 以及跨多个服务器的分布式处理进行大规模存储和操作。第三，张量会跟踪其图计算，正如我们将在第 48 页的“自动微分（Autograd）”中看到的，这对于实现深度学习库非常重要。

为了进一步解释张量到底是什么以及如何使用它，我将首先通过一个简单的示例来创建一些张量并执行张量操作。

#### 简单的 CPU 示例

这是一个简单的示例，它创建一个张量，执行一个张量操作，并使用张量本身的内置方法。默认情况下，张量数据类型将从输入数据类型派生，并且张量将被分配到 CPU 设备。首先，我们导入 PyTorch 库，然后从两个二维列表创建两个张量`x`和`y`。接下来，我们将两个张量相加，并将结果存储在`z`中。这里我们可以直接使用`+`运算符，因为`torch.Tensor`类支持运算符重载。最后，我们打印新的张量`z`，可以看到它是`x`和`y`的矩阵和，并且我们打印`z`的大小。注意`z`本身是一个张量对象，`size()`方法用于返回其矩阵维度，即 2 × 3：

```python
import torch

x = torch.tensor([[1,2,3],[4,5,6]])
y = torch.tensor([[7,8,9],[10,11,12]])
z = x + y
print(z)
# out:
# tensor([[ 8, 10, 12],
#         [14, 16, 18]])

print(z.size())
# out: torch.Size([2, 3])
```

> **注意**

你可能会在旧代码中看到`torch.Tensor()`（大写 T）构造函数。这是默认张量类型`torch.FloatTensor`的别名。你应该改用`torch.tensor()`来创建你的张量。

#### 简单的 GPU 示例

由于在 GPU 上加速张量操作的能力是张量相对于 NumPy 数组的一个主要优势，我将向你展示一个简单的例子。这与上一节的例子相同，但在这里，如果可用，我们将张量移动到 GPU 设备。注意，输出张量也被分配到 GPU。你可以使用`device`属性（例如`z.device`）来仔细检查张量所在的位置。

在第一行中，`torch.cuda.is_available()`函数在你的机器支持 GPU 时会返回`True`。这是一种编写更健壮代码的便捷方式，当 GPU 存在时可以加速，当 GPU 不存在时也可以在 CPU 上运行。在输出中，`device='cuda:0'`表示正在使用第一个 GPU。如果你的机器包含多个 GPU，你也可以控制使用哪个 GPU：

```python
device = "cuda" if torch.cuda.is_available() else "cpu"
x = torch.tensor([[1,2,3],[4,5,6]], device=device)
y = torch.tensor([[7,8,9],[10,11,12]], device=device)
z = x + y
print(z)
# out:
#     tensor([[ 8, 10, 12],
#             [14, 16, 18]], device='cuda:0')

print(z.size())
# out: torch.Size([2, 3])

print(z.device)
# out: cuda:0
```

#### 在 CPU 和 GPU 之间移动张量

前面的代码使用`torch.tensor()`在特定设备上创建张量；然而，更常见的是将现有张量移动到设备上，即如果可用则移动到 GPU。你可以使用`torch.to()`方法来执行此操作。当张量操作产生新的张量时，PyTorch 将在相同的设备上创建新的张量。在下面的代码中，`z`位于 GPU 上，因为`x`和`y`位于 GPU 上。张量`z`使用`torch.to("cpu")`移回 CPU 以进行进一步处理。另外请注意，操作中的所有张量必须位于同一设备上。如果`x`在 GPU 上而`y`在 CPU 上，我们将得到一个错误：

```python
device = "cuda" if torch.cuda.is_available() else "cpu"
x = x.to(device)
y = y.to(device)
z = x + y
z = z.to("cpu")
# out:
#     tensor([[ 8, 10, 12],
#             [14, 16, 18]])
```

##### 注意

你可以直接使用字符串作为设备参数，而不是设备对象。以下都是等效的：

- `device="cuda"`

- `device=torch.device("cuda")`

- `device="cuda:0"`

- `device=torch.device("cuda:0")`

#### 创建张量

上一节展示了创建张量的简单方法；然而，还有许多其他方法可以做到这一点。你可以从预先存在的数值数据创建张量，或者创建随机采样。张量可以从存储在类数组结构（如列表、元组、标量或序列化数据文件）以及 NumPy 数组中的预先存在的数据创建。

以下代码说明了一些创建张量的常见方法。首先，它展示了如何使用`torch.tensor()`从列表创建张量。此方法也可用于从其他数据结构（如元组、集合或 NumPy 数组）创建张量：

```python
import numpy

# Created from preexisting arrays
w = torch.tensor([1,2,3]) ①
w = torch.tensor((1,2,3)) ②
w = torch.tensor(numpy.array([1,2,3])) ③

# Initialized by size
w = torch.empty(100,200) ④
w = torch.zeros(100,200) ⑤
w = torch.ones(100,200) ⑥
```

① 从列表创建

② 从元组创建

③ 从 NumPy 数组创建

④ 未初始化；元素值不可预测

⑤ 所有元素初始化为 0.0

⑥ 所有元素初始化为 1.0

如前面的代码示例所示，你也可以通过使用`torch.empty()`、`torch.ones()`和`torch.zeros()`等函数并指定所需大小来创建和初始化张量。

如果你想用随机值初始化张量，PyTorch 支持一系列强大的函数，例如`torch.rand()`、`torch.randn()`和`torch.randint()`，如下面的代码所示：

```python
# Initialized by size with random values
w = torch.rand(100,200) ①
w = torch.randn(100,200) ②
w = torch.randint(5,10,(100,200)) ③

# Initialized with specified data type or device
w = torch.empty((100,200), dtype=torch.float64,
                device="cuda")

# Initialized to have the same size, data type,
# and device as another tensor
x = torch.empty_like(w)
```

① 创建一个 100 × 200 的张量，元素来自区间 [0, 1) 上的均匀分布。

② 元素是来自均值为 0、方差为 1 的正态分布的随机数。

③ 元素是 5 到 10 之间的随机整数。

初始化时，你可以指定数据类型和设备（即 CPU 或 GPU），如前面的代码示例所示。

此外，该示例展示了如何使用 PyTorch 创建具有与其他张量相同属性但用不同数据初始化的张量。带有`_like`后缀的函数，如`torch.empty_like()`和`torch.ones_like()`，返回与另一个张量具有相同大小、数据类型和设备但初始化方式不同的张量（参见第 32 页的“从随机样本创建张量”）。

> **注意**

>

> 有一些遗留函数，如`from_numpy()`和`as_tensor()`，在实践中已被`torch.tensor()`构造函数取代，后者可用于处理所有情况。

表 2-1 列出了用于创建张量的 PyTorch 函数。你应该在`torch`命名空间下使用每个函数，例如`torch.empty()`。你可以访问 PyTorch 张量文档以获取更多详细信息。

表 2-1. 张量创建函数

| 函数 | 描述 |

| :--- | :--- |

| `torch.tensor(data, dtype=None, device=None, requires_grad=False, pin_memory=False)` | 从现有数据结构创建一个张量 |

| `torch.empty(*size, out=None, dtype=None, layout=torch.strided, device=None, requires_grad=False)` | 基于内存中值的随机状态，从未初始化的元素创建一个张量 |

| `torch.zeros(*size, out=None, dtype=None, layout=torch.strided, device=None, requires_grad=False)` | 创建一个所有元素初始化为 0.0 的张量 |

| `torch.ones(*size, out=None, dtype=None, layout=torch.strided, device=None, requires_grad=False)` | 创建一个所有元素初始化为 1.0 的张量 |

| `torch.arange(start=0, end, step=1, out=None, dtype=None, layout=torch.strided, device=None, requires_grad=False)` | 创建一个具有公共步长值的范围内值的 1D 张量 |

| `torch.linspace(start, end, steps=100, out=None, dtype=None, layout=torch.strided, device=None, requires_grad=False)` | 创建一个在起始和结束之间线性间隔点的 1D 张量 |

| `torch.logspace(start, end, steps=100, base=10.0, out=None, dtype=None, layout=torch.strided, device=None, requires_grad=False)` | 创建一个在起始和结束之间对数间隔点的 1D 张量 |

| `torch.eye(n, m=None, out=None, dtype=None, layout=torch.strided, device=None, requires_grad=False)` | 创建一个对角线上为 1，其他位置为 0 的 2D 张量 |

| `torch.full(size, fill_value, out=None, dtype=None, layout=torch.strided, device=None, requires_grad=False)` | 创建一个用`fill_value`填充的张量 |

| `torch.load(f)` | 从序列化的 pickle 文件加载一个张量 |

| `torch.save(f)` | 将一个张量保存到序列化的 pickle 文件 |

PyTorch 文档包含创建张量的完整函数列表以及如何使用它们的更详细说明。以下是创建张量时需要注意的一些常见陷阱和额外见解：

- 大多数创建函数接受可选的`dtype`和`device`参数，因此你可以在创建时设置它们。

- 你应该使用`torch.arange()`而不是已弃用的`torch.range()`函数。当步长已知时使用`torch.arange()`。当元素数量已知时使用`torch.linspace()`。

- 你可以使用`torch.tensor()`从类数组结构（如列表、NumPy 数组、元组和集合）创建张量。要将现有张量转换为 NumPy 数组和列表，请分别使用`torch.numpy()`和`torch.tolist()`函数。

#### 张量属性

PyTorch 的一个使其广受欢迎的特性是它非常 Pythonic 且本质上是面向对象的。由于张量是其自身的数据类型，你可以读取张量对象本身的属性。既然你可以创建张量，那么能够通过访问它们的属性来快速查找关于它们的信息就很有用。假设`x`是一个张量，你可以按如下方式访问`x`的几个属性：

`x.dtype`

指示张量的数据类型（有关 PyTorch 数据类型的列表，请参见表 2-2）

`x.device`

指示张量的设备位置（例如，CPU 或 GPU 内存）

`x.shape`

显示张量的维度

`x.ndim`

标识张量的维度数或秩

`x.requires_grad`

一个布尔属性，指示张量是否跟踪图计算（参见第 48 页的“自动微分 (Autograd)”）

`x.grad`



如果`requires_grad`为`True`，则包含实际的梯度

`x.grad_fn`

如果`requires_grad`为`True`，则存储使用的图计算函数

`x.is_cuda`、`x.is_sparse`、`x.is_quantized`、`x.is_leaf`、`x.is_mkldnn`

指示张量是否满足某些条件的布尔属性

`x.layout`

指示张量在内存中的布局方式

请记住，当访问对象属性时，你不需要像类方法那样包含括号（`()`）（例如，使用`x.shape`，而不是`x.shape()`）。

### 数据类型

在深度学习开发过程中，了解你的数据及其计算所使用的数据类型非常重要。因此，当你创建张量时，你应该控制使用哪些数据类型。如前所述，所有张量元素都具有相同的数据类型。你可以在创建张量时通过使用`dtype`参数指定数据类型，或者你可以使用适当的转换方法或`to()`方法将张量转换为新的`dtype`，如以下代码所示：

```python
# 在创建时使用 dtype 指定数据类型
w = torch.tensor([1,2,3], dtype=torch.float32)

# 使用转换方法转换为新的数据类型
w.int()       # 转换后 w 仍然是 float32
w = w.int()   # 转换后 w 变为 int32

# 使用 to() 方法转换为新的类型
w = w.to(torch.float64) ①
w = w.to(dtype=torch.float64) ②

# Python 在操作期间自动转换数据类型
x = torch.tensor([1,2,3], dtype=torch.int32)
y = torch.tensor([1,2,3], dtype=torch.float32)
z = x + y ③
print(z.dtype)
# 输出: torch.float32
```

① 传入数据类型。

② 直接使用`dtype`定义数据类型。

③ Python 自动将`x`转换为`float32`并返回`z`为`float32`。

请注意，转换和`to()`方法不会更改张量的数据类型，除非你重新赋值张量。此外，在对混合数据类型执行操作时，PyTorch 会自动将张量转换为适当的类型。

大多数张量创建函数允许你在创建时使用`dtype`参数指定数据类型。当你设置`dtype`或转换张量时，请记住使用`torch`命名空间（例如，`torch.int64`，而不仅仅是`int64`）。

表 2-2 列出了 PyTorch 中所有可用的数据类型。每种数据类型根据张量的设备产生不同的张量类。相应的张量类分别在最右边的两列中显示为 CPU 和 GPU。

**表 2-2. 张量数据类型**

| 数据类型 | dtype | CPU 张量 | GPU 张量 |
| :--- | :--- | :--- | :--- |
| 32 位浮点数（默认） | `torch.float32` 或 `torch.float` | `torch.FloatTensor` | `torch.cuda.FloatTensor` |
| 64 位浮点数 | `torch.float64` 或 `torch.double` | `torch.DoubleTensor` | `torch.cuda.DoubleTensor` |
| 16 位浮点数 | `torch.float16` 或 `torch.half` | `torch.HalfTensor` | `torch.cuda.HalfTensor` |
| 8 位整数（无符号） | `torch.uint8` | `torch.ByteTensor` | `torch.cuda.ByteTensor` |
| 8 位整数（有符号） | `torch.int8` | `torch.CharTensor` | `torch.cuda.CharTensor` |
| 16 位整数（有符号） | `torch.int16` 或 `torch.short` | `torch.ShortTensor` | `torch.cuda.ShortTensor` |
| 32 位整数（有符号） | `torch.int32` 或 `torch.int` | `torch.IntTensor` | `torch.cuda.IntTensor` |
| 64 位整数（有符号） | `torch.int64` 或 `torch.long` | `torch.LongTensor` | `torch.cuda.LongTensor` |
| 布尔值 | `torch.bool` | `torch.BoolTensor` | `torch.cuda.BoolTensor` |

> **注意**
>
> 为了降低空间复杂度，你有时可能希望重用内存并使用*原地操作*覆盖张量值。要执行原地操作，请在函数名后附加下划线（`_`）后缀。例如，函数`y.add_(x)`将`x`加到`y`，但结果将存储在`y`中。

### 从随机样本创建张量

在深度学习开发过程中，经常需要创建随机数据。有时你需要将权重初始化为随机值，或者创建具有指定分布的随机输入。PyTorch 支持一套非常强大的函数，你可以使用它们从随机数据创建张量。

与其他创建函数一样，您可以在创建张量时指定数据类型和设备。表2-3列出了一些随机采样函数的示例。

**表2-3. 随机采样函数**

| 函数 | 描述 |
|---|---|
| `torch.rand(*size, out=None, dtype=None, layout=torch.strided, device=None, requires_grad=False)` | 从区间[0, 1]上的均匀分布中选取随机值 |
| `torch.randn(*size, out=None, dtype=None, layout=torch.strided, device=None, requires_grad=False)` | 从均值为0、方差为1的标准正态分布中选取随机值 |
| `torch.normal(mean, std, *, generator=None, out=None)` | 从具有指定均值和方差的正态分布中选取随机数 |
| `torch.randint(low=0, high, size, *, generator=None, out=None, dtype=None, layout=torch.strided, device=None, requires_grad=False)` | 在指定的低值和高值之间均匀生成随机整数 |
| `torch.randperm(n, out=None, dtype=torch.int64, layout=torch.strided, device=None, requires_grad=False)` | 创建从0到n-1的整数的随机排列 |
| `torch.bernoulli(input, *, generator=None, out=None)` | 从伯努利分布中抽取二元随机数（0或1） |
| `torch.multinomial(input, num_samples, replacement=False, *, generator=None, out=None)` | 根据多项式分布的权重从列表中选取随机数 |

> **提示**
>
> 您也可以创建从更高级分布（如柯西分布、指数分布、几何分布和对数正态分布）中采样的值的张量。为此，请使用`torch.empty()`创建张量，并应用该分布的原地函数（例如，柯西分布）。请记住，原地方法使用下划线后缀。例如，`x = torch.empty([10,5]).cauchy_()`会创建一个从柯西分布中抽取的随机数张量。

### 创建与其他张量相似的张量

您可能希望创建并初始化一个与另一个张量具有相似属性的张量，包括数据类型、设备和布局属性，以便于计算。许多张量创建操作都有一个相似性函数，允许您轻松完成此操作。相似性函数将带有后缀`_like`。例如，`torch.empty_like(tensor_a)`将创建一个具有`tensor_a`的数据类型、设备和布局属性的空张量。一些相似性函数的示例包括`empty_like()`、`zeros_like()`、`ones_like()`、`full_like()`、`rand_like()`、`randn_like()`和`randint_like()`。

### 张量操作

现在您已经了解了如何创建张量，让我们探索一下您可以对它们执行哪些操作。PyTorch支持一套强大的张量操作，允许您访问和转换张量数据。

首先，我将描述如何访问数据的部分内容、操作其元素以及组合张量以形成新张量。然后，我将向您展示如何执行简单计算以及高级数学运算，通常这些操作都是常数时间复杂度。PyTorch提供了许多内置函数。在创建自己的函数之前，检查可用的函数是很有用的。

#### 张量的索引、切片、组合和拆分

一旦创建了张量，您可能希望访问数据的部分内容，并组合或拆分张量以形成新张量。以下代码演示了如何执行这些类型的操作。您可以像切片和索引NumPy数组一样切片和索引张量，如以下代码的前几行所示。请注意，即使数组只有一个元素，索引和切片也会返回张量。当传递给其他函数（如`print()`）时，您需要使用`item()`函数将单元素张量转换为Python值：

```python
x = torch.tensor([[1,2],[3,4],[5,6],[7,8]])
print(x)
# out:
# tensor([[1, 2],
#         [3, 4],
#         [5, 6],
#         [7, 8]])

# 索引，返回一个张量
print(x[1,1])
# out: tensor(4)

# 索引，返回一个Python数值
print(x[1,1].item())
# out: 4
```

在以下代码中，我们看到可以使用与切片Python列表和NumPy数组相同的`[start:end:step]`格式执行切片。我们还可以使用布尔索引来提取满足特定条件的数据部分，如下所示：

```python
# 切片
print(x[:2,1])
# out: tensor([2, 4])

# 布尔索引
# 只保留小于5的元素
print(x[x<5])
# out: tensor([1, 2, 3, 4])
```

PyTorch还支持转置和重塑数组，如接下来的几行代码所示：

```python
# 转置数组；可以使用x.t()或x.T
print(x.t())
# tensor([[1, 3, 5, 7],
#         [2, 4, 6, 8]])

# 改变形状；通常view()比reshape()更受青睐
print(x.view((2,4)))
# tensor([[1, 3, 5, 7],
#         [2, 4, 6, 8]])
```

您还可以使用`torch.stack()`和`torch.unbind()`等函数分别组合或拆分张量，如以下代码所示：

```python
# 组合张量
y = torch.stack((x, x))
print(y)
# out:
# tensor([[[1, 2],
#          [3, 4],
#          [5, 6],
#          [7, 8]],

#         [[1, 2],
#          [3, 4],
#          [5, 6],
#          [7, 8]]])

# 拆分张量
a,b = x.unbind(dim=1)
print(a,b)
# out:
# tensor([1, 3, 5, 7]); tensor([2, 4, 6, 8])
```

PyTorch提供了一套强大的内置函数，可用于以不同方式访问、拆分和组合张量。表2-4列出了一些用于操作张量元素的常用函数。

**表2-4. 索引、切片、组合和拆分操作**

| 函数 | 描述 |
| :--- | :--- |
| `torch.cat()` | 在给定维度上连接给定的张量序列。 |
| `torch.chunk()` | 将张量拆分为特定数量的块。每个块都是输入张量的一个视图。 |
| `torch.gather()` | 沿维度指定的轴收集值。 |
| `torch.index_select()` | 返回一个新张量，该张量使用索引中的条目（一个LongTensor）沿维度对输入张量进行索引。 |
| `torch.masked_select()` | 返回一个新的1D张量，该张量根据布尔掩码（一个BoolTensor）对输入张量进行索引。 |
| `torch.narrow()` | 返回一个张量，它是输入张量的窄版本。 |
| `torch.nonzero()` | 返回非零元素的索引。 |
| `torch.reshape()` | 返回一个与输入张量具有相同数据和元素数量但形状不同的张量。为确保张量不被复制，请改用`view()`。 |
| `torch.split()` | 将张量拆分为块。每个块都是原始张量的一个视图或细分。 |
| `torch.squeeze()` | 返回一个张量，其中移除了输入张量中所有大小为1的维度。 |
| `torch.stack()` | 沿新维度连接一系列张量。 |
| `torch.t()` | 期望输入为2D张量，并转置维度0和1。 |
| `torch.take()` | 当切片不连续时，返回指定索引处的张量。 |
| `torch.transpose()` | 仅转置指定的维度。 |
| `torch.unbind()` | 通过返回被移除维度的元组来移除张量维度。 |
| `torch.unsqueeze()` | 返回一个新张量，该张量在指定位置插入了一个大小为1的维度。 |
| `torch.where()` | 根据指定条件，从两个张量中的一个返回所选元素的张量。 |

其中一些函数可能看起来是多余的。然而，以下关键区别和最佳实践需要牢记：

- `item()`是一个重要且常用的函数，用于从包含单个值的张量返回Python数值。
- 在大多数情况下，使用`view()`而不是`reshape()`来重塑张量。使用`reshape()`可能会导致张量被复制，具体取决于其在内存中的布局。`view()`确保它不会被复制。
- 使用`x.T`或`x.t()`是转置1D或2D张量的简单方法。处理多维张量时，请使用`transpose()`。
- `torch.squeeze()`函数在深度学习中经常用于移除未使用的维度。例如，一批单个图像可以使用`squeeze()`从4D减少到3D。
- `torch.unsqueeze()`函数在深度学习中经常用于添加一个大小为1的维度。由于大多数PyTorch模型期望一批数据作为输入，因此当您只有一个数据样本时，可以应用`unsqueeze()`。例如，您可以将3D图像传递给`torch.unsqueeze()`以创建一批单个图像。

##### 注意

PyTorch 在本质上非常 Python 化。与大多数 Python 类一样，一些 PyTorch 函数可以直接使用内置方法应用于张量，例如`x.size()`。

其他函数则直接使用`torch`命名空间调用。这些函数以张量作为输入，例如`torch.save(x, 'tensor.pt')`中的`x`。

#### 用于数学的张量操作

深度学习开发强烈依赖于数学计算，因此 PyTorch 支持一套非常强大的内置数学函数。无论你是创建新的数据转换、自定义损失函数，还是构建自己的优化算法，都可以利用 PyTorch 提供的数学函数来加速你的研究和开发。

本节的目的是快速概述 PyTorch 中可用的许多数学函数，以便你快速了解当前已有的功能，并在需要时找到合适的函数。

PyTorch 支持多种不同类型的数学函数，包括逐点操作、归约函数、比较计算和线性代数操作，以及其他谱计算和数学计算。我们将要查看的第一类有用的数学操作是*逐点操作*。逐点操作对张量中的每个点单独执行操作，并返回一个新的张量。

它们对于舍入和截断以及三角函数和逻辑操作非常有用。默认情况下，这些函数会创建一个新张量或使用通过`out`参数传入的张量。如果你想执行原地操作，请记住在函数名后附加下划线。

表 2-5 列出了一些常用的逐点操作。

**表 2-5. 逐点操作**

| 操作类型 | 示例函数 |
|---|---|
| 基本数学 | `add()`, `div()`, `mul()`, `neg()`, `reciprocal()`, `true_divide()` |
| 截断 | `ceil()`, `clamp()`, `floor()`, `floor_divide()`, `fmod()`, `frac()`, `lerp()`, `remainder()`, `round()`, `sigmoid()`, `trunc()` |
| 复数 | `abs()`, `angle()`, `conj()`, `imag()`, `real()` |
| 三角函数 | `acos()`, `asin()`, `atan()`, `cos()`, `cosh()`, `deg2rad()`, `rad2deg()`, `sin()`, `sinh()`, `tan()`, `tanh()` |
| 指数和对数 | `exp()`, `expm1()`, `log()`, `log10()`, `log1p()`, `log2()`, `logaddexp()`, `pow()`, `rsqrt()`, `sqrt()`, `square()` |
| 逻辑运算 | `logical_and()`, `logical_not()`, `logical_or()`, `logical_xor()` |
| 累积数学 | `addcdiv()`, `addcmul()` |
| 位运算符 | `bitwise_not()`, `bitwise_and()`, `bitwise_or()`, `bitwise_xor()` |
| 误差函数 | `erf()`, `erfc()`, `erfinv()` |
| Gamma 函数 | `digamma()`, `lgamma()`, `mvlgamma()`, `polygamma()` |



使用 Python 提示或参考 PyTorch 文档了解函数用法的详细信息。请注意，`true_divide()` 会先将张量数据转换为浮点数，在除以整数以获得真正的除法结果时应使用此函数。

### 注意

大多数张量操作可以使用三种不同的语法。张量支持运算符重载，因此你可以直接使用运算符，例如 `z = x + y`。虽然你也可以使用 PyTorch 函数如 `torch.add()` 来做同样的事情，但这并不常见。最后，你可以使用下划线 (`_`) 后缀执行原地操作。函数 `y.add_(x)` 实现相同的结果，但结果将存储在 `y` 中。

我们将要查看的第二类数学函数是*归约操作*。归约操作将一堆数字缩减为单个数字或更小的数字集合。也就是说，它们降低了张量的*维度*或*阶数*。归约操作包括查找最大值或最小值的函数，以及许多统计计算，如查找均值或标准差。

这些操作在深度学习中经常使用。例如，深度学习分类通常使用 `argmax()` 函数将 softmax 输出缩减为主导类别。

表 2-6 列出了一些常用的归约操作。

#### 表 2-6. 归约操作

| 函数 | 描述 |
| :--- | :--- |
| `torch.argmax(input, dim, keepdim=False, out=None)` | 返回所有元素中最大值的索引，或仅返回指定维度的索引 |
| `torch.argmin(input, dim, keepdim=False, out=None)` | 返回所有元素中最小值的索引，或仅返回指定维度的索引 |
| `torch.dist(input, dim, keepdim=False, out=None)` | 计算两个张量的 p-范数 |
| `torch.logsumexp(input, dim, keepdim=False, out=None)` | 计算输入张量在给定维度上每行的指数和的对数 |
| `torch.mean(input, dim, keepdim=False, out=None)` | 计算所有元素的均值或平均值，或仅计算指定维度的均值 |
| `torch.median(input, dim, keepdim=False, out=None)` | 计算所有元素的中位数或中间值，或仅计算指定维度的中位数 |
| `torch.mode(input, dim, keepdim=False, out=None)` | 计算所有元素的众数或最频繁值，或仅计算指定维度的众数 |
| `torch.norm(input, p='fro', dim=None, keepdim=False, out=None, dtype=None)` | 计算所有元素的矩阵或向量范数，或仅计算指定维度的范数 |
| `torch.prod(input, dim, keepdim=False, dtype=None)` | 计算所有元素的乘积，或计算输入张量每行的乘积（如果指定） |
| `torch.std(input, dim, keepdim=False, out=None)` | 计算所有元素的标准差，或仅计算指定维度的标准差 |
| `torch.std_mean(input, unbiased=True)` | 计算所有元素的标准差和均值，或仅计算指定维度的标准差和均值 |
| `torch.sum(input, dim, keepdim=False, out=None)` | 计算所有元素的和，或仅计算指定维度的和 |
| `torch.unique(input, dim, keepdim=False, out=None)` | 移除整个张量中的重复项，或仅移除指定维度的重复项 |
| `torch.unique_consecutive(input, dim, keepdim=False, out=None)` | 类似于 `torch.unique()`，但仅移除连续的重复项 |
| `torch.var(input, dim, keepdim=False, out=None)` | 计算所有元素的方差，或仅计算指定维度的方差 |
| `torch.var_mean(input, dim, keepdim=False, out=None)` | 计算所有元素的均值和方差，或仅计算指定维度的均值和方差 |

请注意，这些函数中的许多都接受 `dim` 参数，该参数指定多维张量的归约维度。这类似于 NumPy 中的 `axis` 参数。默认情况下，当未指定 `dim` 时，归约会在所有维度上进行。指定 `dim = 1` 将在每一行上计算操作。例如，`torch.mean(x,1)` 将计算张量 `x` 中每一行的均值。

> **提示**

将方法链接在一起是很常见的。例如，`torch.rand(2,2).max().item()` 创建一个 2 × 2 的随机浮点数张量，找到最大值，并从结果张量中返回该值本身。

接下来，我们将查看 PyTorch 的*比较函数*。比较函数通常比较张量内的所有值，或者将一个张量的值与另一个张量的值进行比较。它们可以返回一个充满布尔值的张量，基于每个元素的值，例如 `torch.eq()` 或 `torch.is_boolean()`。还有一些函数用于查找最大值或最小值、对张量值排序、返回张量元素的前子集等。

**表 2-7** 列出了一些常用的比较函数供你参考。

#### 表 2-7. 比较操作

| 操作类型 | 示例函数 |
|---|---|
| 将张量与其他张量进行比较 | `eq()`, `ge()`, `gt()`, `le()`, `lt()`, `ne()` 或 `==`, `>`, `>=`, `<`, `<=`, `!=` |
| 测试张量状态或条件 | `isclose()`, `isfinite()`, `isinf()`, `isnan()` |
| 返回整个张量的单个布尔值 | `allclose()`, `equal()` |
| 查找整个张量或沿给定维度的值 | `argsort()`, `kthvalue()`, `max()`, `min()`, `sort()`, `topk()` |

比较函数看起来相当直观；然而，有几个关键点需要记住。常见的陷阱包括：

- `torch.eq()` 函数或 `==` 返回一个相同大小的张量，其中每个元素都有一个布尔结果。`torch.equal()` 函数测试张量是否大小相同，并且如果张量内的所有元素都相等，则返回单个布尔值。
- 函数 `torch.allclose()` 也会在所有元素接近指定值时返回单个布尔值。

我们将要查看的下一类数学函数是*线性代数函数*。线性代数函数便于矩阵操作，对于深度学习计算非常重要。

许多计算，包括梯度下降和优化算法，都使用线性代数来实现其计算。PyTorch 支持一套强大的内置线性代数操作，其中许多基于基本线性代数子程序 (BLAS) 和线性代数包 (LAPACK) 标准化库。

表 2-8 列出了一些常用的线性代数操作。

#### 表 2-8. 线性代数运算

| 函数 | 描述 |
| :--- | :--- |
| `torch.matmul()` | 计算两个张量的矩阵乘积；支持广播 |
| `torch.chain_matmul()` | 计算 N 个张量的矩阵乘积 |
| `torch.mm()` | 计算两个张量的矩阵乘积（如果需要广播，请使用 `matmul()`） |
| `torch.addmm()` | 计算两个张量的矩阵乘积并将其加到输入上 |
| `torch.bmm()` | 计算一批矩阵乘积 |
| `torch.addbmm()` | 计算一批矩阵乘积并将其加到输入上 |
| `torch.baddbmm()` | 计算一批矩阵乘积并将其加到输入批次中 |
| `torch.mv()` | 计算矩阵与向量的乘积 |
| `torch.addmv()` | 计算矩阵与向量的乘积并将其加到输入上 |
| `torch.matrix_power` | 返回张量的 n 次幂（适用于方阵张量） |
| `torch.eig()` | 求实方阵张量的特征值和特征向量 |
| `torch.inverse()` | 计算方阵张量的逆 |
| `torch.det()` | 计算矩阵或一批矩阵的行列式 |
| `torch.logdet()` | 计算矩阵或一批矩阵的对数行列式 |
| `torch.dot()` | 计算两个张量的内积 |
| `torch.addr()` | 计算两个张量的外积并将其加到输入上 |
| `torch.solve()` | 返回线性方程组的解 |
| `torch.svd()` | 执行奇异值分解 |
| `torch.pca_lowrank()` | 执行线性主成分分析 |
| `torch.cholesky()` | 计算 Cholesky 分解 |
| `torch.cholesky_inverse()` | 计算对称正定矩阵的逆并返回 Cholesky 因子 |
| `torch.cholesky_solve()` | 使用 Cholesky 因子求解线性方程组 |

表 2-8 中的函数涵盖了从矩阵乘法和批量计算函数到求解器的范围。需要指出的是，矩阵乘法与使用 `torch.mul()` 或 `*` 运算符进行的逐点乘法不同。

全面学习线性代数超出了本书的范围，但在执行特征降维或开发自定义深度学习算法时，你可能会发现使用一些线性代数函数很有用。有关可用函数的完整列表以及更多使用细节，请参阅 [PyTorch 线性代数文档](https://pytorch.org/docs/stable/linalg.html)。

我们将考虑的最后一种数学运算是*谱运算和其他数学运算*。根据感兴趣的领域，这些函数可能对数据转换或分析很有用。例如，像快速傅里叶变换（FFT）这样的谱运算在计算机视觉或数字信号处理应用中可以发挥重要作用。

表 2-9 列出了一些用于谱分析和其他数学运算的内置操作。

#### 表 2-9. 谱运算和其他数学运算

| 操作类型 | 示例函数 |
|---|---|
| 快速、逆和短时傅里叶变换 | `fft()`, `ifft()`, `stft()` |
| 实数到复数 FFT 和复数到实数逆 FFT (IFFT) | `rfft()`, `irfft()` |
| 加窗算法 | `bartlett_window()`, `blackman_window()`, `hamming_window()`, `hann_window()` |
| 直方图和分箱计数 | `histc()`, `bincount()` |
| 累积操作 | `cummax()`, `cummin()`, `cumprod()`, `cumsum()`, `trace()`（对角线之和）, `einsum()`（使用爱因斯坦求和法的乘积之和） |
| 归一化函数 | `cdist()`, `renorm()` |
| 叉积、点积和笛卡尔积 | `cross()`, `tensordot()`, `cartesian_prod()` |
| 创建对角张量（元素来自输入张量）的函数 | `diag()`, `diag_embed()`, `diag_flat()`, `diagonal()` |
| 爱因斯坦求和 | `einsum()` |
| 矩阵约简和重构函数 | `flatten()`, `flip()`, `rot90()`, `repeat_interleave()`, `meshgrid()`, `roll()`, `combinations()` |
| 返回下三角或上三角及其索引的函数 | `tril()`, `tril_indices`, `triu()`, `triu_indices()` |

### 自动微分 (Autograd)

有一个函数值得单独介绍，那就是 `backward()`，正是它使得 PyTorch 在深度学习开发中如此强大。`backward()` 函数使用 PyTorch 的自动微分包 `torch.autograd`，基于链式法则对张量进行微分和梯度计算。

这是一个自动微分的简单示例。我们定义一个函数 $f = sum(x^2)$，其中 `x` 是一个变量矩阵。如果我们想求矩阵中每个变量的 $df / dx$，我们需要为张量 `x` 设置 `requires_grad = True` 标志，如以下代码所示：

```
x = torch.tensor([[1,2,3],[4,5,6]],
                  dtype=torch.float, requires_grad=True)
print(x)
# out:
# tensor([[1., 2., 3.],
#         [4., 5., 6.]], requires_grad=True)

f = x.pow(2).sum()
print(f)
# tensor(91., grad_fn=<SumBackward0>)

f.backward()
print(x.grad) # df/dx = 2x
# tensor([[ 2.,  4.,  6.],
#         [ 8., 10., 12.]])
```

`f.backward()` 函数执行关于 `f` 的微分，并将 $df / dx$ 存储在 `x.grad` 属性中。快速回顾微积分微分方程会告诉我们 `f` 关于 `x` 的导数是 $df / dx = 2x$。输出显示了对 `x` 的值求值 $df / dx$ 的结果。

> 注意

只有浮点数据类型的张量才能要求梯度。

训练神经网络需要我们在反向传播过程中计算权重梯度。随着我们的神经网络变得更深、更复杂，此功能自动化了复杂的计算。有关 autograd 工作原理的更多信息，请参阅 [Autograd 教程](https://pytorch.org/tutorials/beginner/basics/autogradqs_tutorial.html)。

本章提供了创建张量和执行操作的快速参考。既然你已经对张量有了良好的基础，我们将重点介绍如何使用张量和 PyTorch 进行深度学习研究。在下一章中，我们将回顾深度学习开发流程，然后再开始编写代码。

## 第 3 章

使用 PyTorch 进行深度学习开发

既然你的开发环境已经运行起来，并且对张量及其操作有了很好的理解，我们就可以开始使用 PyTorch 开发和部署深度学习模型了。本章提供了基本神经网络开发流程和执行该流程所需的 PyTorch 代码的快速参考。

首先我们将回顾整个流程，然后深入每个阶段，并查看一些实现每个功能的示例 PyTorch 代码。我们将基于你在第 2 章学到的内容，将数据加载到张量中，并应用数据转换，将张量转换为适合模型的输入。

你将构建一个深度学习模型，并使用常见的训练循环结构训练该模型。然后，你将测试模型的性能，并调整超参数以改进结果和训练速度。最后，我们将探索将模型部署到原型系统或生产环境的方法。在每个阶段，我都会提供常用的 PyTorch 代码，供你在开发自己的深度学习模型时作为参考。

本书的后续章节将提供更多示例，并涵盖更高级的主题，例如自定义、优化、加速、分布式训练和高级部署。现在，我们将专注于基本的神经网络开发流程。

### 整体流程

尽管每个人构建深度学习模型的方式不同，但整体流程大致相同。无论你是使用带标签的数据进行监督学习，使用无标签的数据进行无监督学习，还是使用两者的混合进行半监督学习，都会使用一个基本的流程来训练、测试和部署你的深度学习模型。我假设你对深度学习模型开发有一定的了解，但在我们开始之前，让我们回顾一下基本的深度学习训练流程。然后我将展示如何在 PyTorch 中实现这个流程。

图 3-1 展示了深度学习开发中最常见的任务。第一阶段是数据准备阶段，我们将从外部源加载数据并将其转换为适合模型训练的格式。这些数据可以是图像、视频、语音录音、音频文件、文本、通用表格数据或这些数据的任意组合。

首先，我们加载这些数据并将其转换为张量形式的数值。这些张量将在模型训练阶段作为输入；然而，在传入之前，张量通常会通过转换进行预处理，并分组为批次以获得更好的训练性能。因此，数据准备阶段获取通用数据并将其转换为可以传入神经网络模型的张量批次。

接下来，在模型实验和开发阶段，我们将设计一个神经网络模型，使用训练数据训练该模型，测试其性能，并优化超参数以将性能提升到所需水平。为此，我们将数据集分为三部分：一部分用于训练，一部分用于验证，一部分用于测试。我们将设计一个神经网络模型，并使用训练数据训练其参数。PyTorch 提供 `torch.nn` 模块中设计精良的模块和类，可帮助你创建和训练神经网络。我们将从众多内置的 PyTorch 函数中选择并定义一个损失函数和优化器。然后，我们将在训练循环中执行反向传播并更新模型参数。

在每个训练周期内，我们还将通过传入验证数据、衡量性能并可能调整超参数来验证我们的模型。最后，我们将通过传入测试数据并衡量模型在未见数据上的性能来测试我们的模型。在实践中，验证和测试循环可能是可选的，但为了完整性，我们在此展示它们。

深度学习模型开发的最后一个阶段是模型部署阶段。在这个阶段，我们有一个完全训练好的模型——那么我们该如何使用它呢？如果你是一名进行实验的深度学习研究科学家，你可能只想将模型保存到文件中，并加载它以进行进一步的研究和实验，或者你可能想通过 PyTorch Hub 等仓库提供访问。你也可能想将其部署到边缘设备或本地服务器，以演示原型或概念验证。

另一方面，如果你是一名软件开发人员或系统工程师，你可能想将模型部署到产品或服务中。在这种情况下，你可以将模型部署到云服务器上的生产环境，或者将其部署到边缘设备或移动电话上。部署训练好的模型时，模型通常需要额外的后处理。例如，你可能对一批图像进行分类，但你只想报告最自信的结果。模型部署阶段还处理从模型的输出值到最终解决方案所需的任何后处理。

既然我们已经探讨了整体开发流程，让我们深入了解每个部分，并展示 PyTorch 如何帮助你开发深度学习模型。

#### 数据准备

深度学习开发的第一阶段从数据准备开始。在这个阶段，我们获取数据来训练和测试我们的神经网络模型，并将其转换为 PyTorch 模型可以处理的数字张量。数据集的大小和数据本身对于开发良好的模型很重要；然而，生成良好的数据集超出了本书的范围。

在本节中，我将假设你已经确定数据是良好的，因此我将重点描述如何使用 PyTorch 的内置功能加载数据、应用转换和批处理数据。首先，我将展示如何使用 `torchvision` 包准备图像数据，然后我们将探索用于准备其他类型数据的 PyTorch 资源。

##### 数据加载



# PyTorch 数据加载与预处理

PyTorch 提供了强大的内置类和实用程序，例如`Dataset`、`DataLoader`和`Sampler`类，用于加载各种类型的数据。`Dataset`类定义了如何从文件或数据源访问和预处理数据。`Sampler`类定义了如何从数据集中采样数据以创建批次，而`DataLoader`类将数据集与采样器结合，并允许你迭代一组批次。

Torchvision 和 Torchtext 等 PyTorch 库也提供了支持计算机视觉和自然语言数据等专门数据的类。`torchvision.datasets`模块是利用内置类加载数据的一个很好的例子。`torchvision.datasets`模块提供了许多子类，用于从流行的学术数据集加载图像数据。

## CIFAR-10 数据集

其中一个流行的数据集是 CIFAR-10。CIFAR-10 数据集由 Alex Krizhevsky、Vinod Nair 和 Geoffrey Hinton 在加拿大高级研究所（CIFAR）的研究期间收集。它包含 50,000 张训练图像和 10,000 张测试图像，涉及 10 种可能的物体：飞机、汽车、鸟、猫、鹿、狗、青蛙、马、船和卡车。以下代码展示了如何使用 CIFAR-10 创建训练数据集：

```python
from torchvision.datasets import CIFAR10

train_data = CIFAR10(root="./train/",
                     train=True,
                     download=True)
```

`train`参数决定我们加载训练数据还是测试数据，将`download`设置为`True`会在我们没有数据时为我们下载数据。

### 探索数据集对象

让我们探索`train_data`数据集对象。我们可以使用其方法和属性访问有关数据集的信息，如以下代码所示：

```python
print(train_data) ❶
# out:
# Dataset CIFAR10
#     Number of datapoints: 50000
#     Root location: ./train/
#     Split: Train

print(len(train_data)) ❷
# out: 50000

print(train_data.data.shape) # ndarray ❸
# out: (50000, 32, 32, 3)

print(train_data.targets) # list ❹
# out: [6, 9, ..., 1, 1]

print(train_data.classes) ❺
# out: ['airplane', 'automobile', 'bird',
#        'cat', 'deer', 'dog', 'frog',
#        'horse', 'ship', 'truck']

print(train_data.class_to_idx) ❻
# out:
# {'airplane': 0, 'automobile': 1, 'bird': 2,
#  'cat': 3, 'deer': 4, 'dog': 5, 'frog': 6,
#  'horse': 7, 'ship': 8, 'truck': 9}
```

- ❶ 打印对象会返回其一般信息。
- ❷ 使用`len()`检查数据样本的数量。
- ❸ 数据是一个包含 50,000 张 32 × 32 像素彩色图像的 NumPy 数组。
- ❹ 目标是一个包含 50,000 个数据标签的列表。
- ❺ 你可以使用`classes`将数字标签映射到类名。
- ❻ 你可以使用`class_to_idx`将类名映射到索引值。

让我们仔细看看`train_data`数据集的数据和标签。我们可以使用索引访问一个数据样本，如以下代码所示：

```python
print(type(train_data[0]))
# out: <class 'tuple'>

print(len(train_data[0]))
# out: 2

data, label = train_data[0]
```

如代码所示，`train_data[0]`返回一个包含两个元素的元组——数据和标签。让我们先检查数据：

```python
print(type(data))
# out: <class 'PIL.Image.Image'>

print(data)
# out:
# <PIL.Image.Image image mode=RGB
#     size=32x32 at 0x7FA61-D6F1748>
```

数据由一个 PIL 图像对象组成。PIL 是一种常见的图像格式，使用 Pillow 库以高度 × 宽度 × 通道的格式存储图像像素值。彩色图像有三个通道（RGB），分别代表红色、绿色和蓝色。了解数据格式很好，因为如果模型期望不同的格式，我们可能需要转换此格式（稍后会详细介绍）。

图 3-2 显示了 PIL 图像。它有点模糊，因为分辨率只有 32 × 32，但你能看出它是什么吗？

图 3-2. 示例图像

让我们检查标签：

```python
print(type(label))
# out: <class 'int'>

print(label)
# out: 6

print(train_data.classes[label])
# out: frog
```

在代码中，标签是一个整数值，代表图像的类别（例如，飞机、狗等）。我们可以使用`classes`属性看到索引 6 对应于青蛙。

我们还可以将测试数据加载到另一个名为`test_data`的数据集对象中。更改根文件夹并将`train`标志设置为`False`即可完成此操作，如以下代码所示：

```python
test_data = CIFAR10(root="./test/",
                    train=False,
                    download=True)

print(test_data)
# out:
# Dataset CIFAR10
#     Number of datapoints: 10000
#     Root location: ./test/
#     Split: Test

print(len(test_data))
# out: 10000

print(test_data.data.shape) # ndarray
# out: (10000, 32, 32, 3)
```

`test_data`数据集与`train_data`数据集类似。但是，测试数据集中只有 10,000 张图像。尝试自己访问数据集类的一些方法和`test_data`数据集上的属性。

## 数据转换

在数据加载步骤中，我们从数据源中提取数据，并创建包含有关数据集和数据本身信息的数据集对象。然而，在将数据传递给神经网络模型进行训练和测试之前，可能需要对数据进行调整。例如，数据值可能被归一化以辅助训练，被增强以创建更大的数据集，或者从一种类型的对象转换为张量。

这些调整是通过应用转换来完成的。在 PyTorch 中使用转换的美妙之处在于，你可以定义一系列转换，并在访问数据时应用它们。稍后，在第 5 章中，你将看到如何甚至可以在 CPU 上并行于 GPU 上的训练来应用转换。

在以下代码示例中，我们将定义转换并使用这些转换创建`train_data`数据集：

```python
from torchvision import transforms

train_transforms = transforms.Compose([
    transforms.RandomCrop(32, padding=4),
    transforms.RandomHorizontalFlip(),
    transforms.ToTensor(),
    transforms.Normalize(
        mean=(0.4914, 0.4822, 0.4465),
        std=(0.2023, 0.1994, 0.2010))])

train_data = CIFAR10(root="./train/",
                     train=True,
                     download=True,
                     transform=train_transforms)
```

### 数据转换说明

1. 此处的均值和标准差值是根据数据集本身预先确定的。
2. 在创建数据集时设置转换参数。

我们使用`transforms.Compose()`类定义一组转换。该类接受一个转换列表并按顺序应用它们。这里我们随机裁剪和翻转图像，将其转换为张量，并将张量值归一化到预设的均值和标准差。

转换在实例化时传递给数据集类，并成为数据集对象的一部分。每当访问数据集对象时，转换就会被应用，返回一个由转换后数据组成的新结果。

我们可以通过打印数据集或其`transforms`属性来查看转换，如以下代码所示：

```python
print(train_data)
# out:
# Dataset CIFAR10
#     Number of datapoints: 50000
#     Root location: ./train/
#     Split: Train
#     StandardTransform
# Transform: Compose(
#             RandomCrop(size=(32, 32),
#                        padding=4)
#             RandomHorizontalFlip(p=0.5)
#             ToTensor()
#             Normalize(
#                 mean=(0.4914, 0.4822, 0.4465),
#                 std=(0.2023, 0.1994, 0.201))
#         )

print(train_data.transforms)
# out:
# StandardTransform
# Transform: Compose(
#             RandomCrop(size=(32, 32),
#                        padding=4)
#             RandomHorizontalFlip(p=0.5)
#             ToTensor()
#             Normalize(
#                 mean=(0.4914, 0.4822, 0.4465),
#                 std=(0.2023, 0.1994, 0.201))
#         )
```

我们可以使用索引来访问数据，如下面的代码块所示。PyTorch 在访问数据时会自动应用转换，因此输出数据将与我们之前看到的不同：

```python
data, label = train_data[0]

print(type(data))
# out: <class 'torch.Tensor'>

print(data.size())
# out: torch.Size([3, 32, 32])

print(data)
# out:
# tensor([[[-0.1416, ..., -2.4291],
#          [-0.0060, ..., -2.4291],
#          [-0.7426, ..., -2.4291],
#          ...,
#          [ 0.5100, ..., -2.2214],
#          [-2.2214, ..., -2.2214],
#          [-2.2214, ..., -2.2214]]])
```

如你所见，数据输出现在是一个大小为 3 × 32 × 32 的张量。它还经过了随机裁剪、水平翻转和归一化处理。图 3-3 展示了应用转换后的图像。

![](img/c0994f9ba0c2846e753d92f03dd1981c_76_0.png)

由于归一化处理，颜色可能看起来有些奇怪，但这实际上有助于神经网络模型更好地对图像进行分类。

我们可以为测试定义一组不同的转换，并将其应用于我们的测试数据。对于测试数据，我们不希望裁剪或翻转图像，但确实需要将图像转换为张量并归一化张量值，如以下代码所示：

```python
test_transforms = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize(
        (0.4914, 0.4822, 0.4465),
        (0.2023, 0.1994, 0.2010))])

test_data = torchvision.datasets.CIFAR10(
    root="./test/",
    train=False,
    transform=test_transforms)

print(test_data)
# out:
# Dataset CIFAR10
#     Number of datapoints: 10000
#     Root location: ./test/
#     Split: Test
#     StandardTransform
# Transform: Compose(
#     ToTensor()
#     Normalize(
#         mean=(0.4914, 0.4822, 0.4465),
#         std=(0.2023, 0.1994, 0.201)))
```

## 数据批处理

现在我们已经定义了转换并创建了数据集，可以一次访问一个数据样本。然而，当你训练模型时，你会希望在每次迭代中传入小批量的数据，正如我们将在第68页的“模型开发”中看到的那样。以批处理方式发送数据不仅允许更高效的训练，而且利用了GPU的并行特性来加速训练。

批处理可以使用`torch.utils.data.DataLoader`类轻松实现。让我们从一个Torchvision如何使用这个类的例子开始，然后我们将更详细地介绍它。

在下面的代码中，我们为`train_data`创建一个数据加载器，可用于加载一批样本并应用我们的转换：

```python
trainloader = torch.utils.data.DataLoader(
    train_data,
    batch_size=16,
    shuffle=True)
```

我们使用16个样本的批大小，并打乱数据集，以便数据加载器随机采样数据。

数据加载器对象组合了一个数据集和一个采样器，并提供了对给定数据集的可迭代访问。换句话说，你的训练循环可以使用这个对象来采样数据集并一次应用一批转换，而不是一次性对整个数据集应用转换。这在训练和测试模型时显著提高了效率和速度。

以下代码展示了如何从`trainloader`中检索一批样本：

```python
data_batch, labels_batch = next(iter(trainloader))
print(data_batch.size())
# out: torch.Size([16, 3, 32, 32])

print(labels_batch.size())
# out: torch.Size([16])
```

我们需要使用`iter()`将`trainloader`转换为迭代器，然后使用`next()`再次迭代数据。这只在访问单个批次时是必要的。正如我们稍后将看到的，我们的训练循环将直接访问数据加载器，而无需`iter()`和`next()`。检查数据和标签的大小后，我们看到它们返回了大小为16的批次。

我们可以为`test_data`数据集创建一个数据加载器，如以下代码所示：

```python
testloader = torch.utils.data.DataLoader(
    test_data,
    batch_size=16,
    shuffle=False)
```

这里，我们将`shuffle`设置为`False`，因为通常不需要打乱测试数据，并且研究人员希望看到可重复的测试结果。

## 通用数据准备 (`torch.utils.data`)

到目前为止，我已经向你展示了如何使用Torchvision加载、转换和批处理图像数据。然而，你也可以使用PyTorch来准备其他类型的数据。PyTorch库如Torchtext和Torchaudio为文本和音频数据提供了数据集和数据加载器类，并且新的外部库一直在开发中。

PyTorch还提供了一个名为`torch.utils.data`的子模块，你可以使用它来创建自己的数据集和数据加载器类，就像你在Torchvision中看到的那样。它由`Dataset`、`Sampler`和`DataLoader`类组成。

### 数据集类

PyTorch支持映射式和可迭代式数据集类。*映射式数据集*派生自抽象类`torch.utils.data.Dataset`。它实现了`getitem()`和`len()`函数，并表示从（可能是非整数的）索引/键到数据样本的映射。例如，这样的数据集，当使用`dataset[idx]`访问时，可以从磁盘上的文件夹读取第`idx`张图像及其对应的标签。映射式数据集比可迭代式数据集更常用，所有表示由键或数据样本构成的映射的数据集都应使用此子类。

#### 提示

创建自己的数据集类的最简单方法是继承映射式`torch.utils.data.Dataset`类，并用你自己的代码覆盖`getitem()`和`len()`函数。

所有子类都应覆盖`getitem()`，它为给定的键获取一个数据样本。子类也可以选择性地覆盖`len()`，它返回数据集的大小，被许多采样器实现和数据加载器的默认选项使用。



另一方面，可迭代式数据集派生自`torch.utils.data.IterableDataset`抽象类。它实现了`iter()`协议，并表示对数据样本的可迭代访问。这种类型的数据集通常用于从数据库或远程服务器读取数据，以及实时生成的数据。当随机读取代价高昂或不确定，以及批大小取决于获取的数据时，可迭代数据集非常有用。

PyTorch的`torch.utils.data`子模块还提供了数据集操作，用于转换、组合或分割数据集对象。这些操作包括：

- **TensorDataset(tensors)**：从张量创建一个数据集对象
- **ConcatDataset(datasets)**：从多个数据集创建一个数据集
- **ChainDataset(datasets)**：链接多个可迭代数据集
- **Subset(dataset, indices)**：从指定索引创建数据集的子集

### 采样器类

除了数据集类，PyTorch 还提供了采样器类，它提供了一种遍历数据集样本索引的方式。采样器派生自`torch.utils.data.Sampler`基类。

每个采样器子类都需要实现一个`iter()`方法，以提供遍历数据集元素索引的方式，以及一个`len()`方法，该方法返回所返回迭代器的长度。表 3-1 提供了可用采样器的列表供您参考。

表 3-1. 数据集采样器 (torch.utils.data)

| 采样器 | 描述 |
| :--- | :--- |
| SequentialSampler(data_source) | 按顺序采样数据 |
| RandomSampler(data_source, replacement=False, num_samples=None, generator=None) | 随机采样数据 |
| SubsetRandomSampler(indices, generator=None) | 从数据集的子集中随机采样数据 |
| WeightedRandomSampler(weights, num_samples, replacement=True, generator=None) | 从加权分布中随机采样 |
| BatchSampler(sampler, batch_size, drop_last) | 返回一批样本 |
| distributed.DistributedSampler(dataset, num_replicas=None, rank=None, shuffle=True, seed=0) | 跨分布式数据集进行采样 |

采样器通常不直接使用。它们通常被传递给数据加载器，以定义数据加载器采样数据集的方式。

### DataLoader 类

Dataset 类返回一个包含数据和数据信息的数据集对象。Sampler 类以指定或随机的方式返回实际的数据本身。DataLoader 类将数据集与采样器结合，并返回一个可迭代对象。

数据集和采样器对象不是可迭代的，这意味着你不能对它们运行`for`循环。数据加载器对象解决了这个问题。我们在本章前面的 CIFAR-10 示例中使用了 DataLoader 类来构建一个数据加载器对象。DataLoader 的原型如下所示：

```
torch.utils.data.DataLoader(
    dataset,
    batch_size=1,
    shuffle=False,
    sampler=None,
    batch_sampler=None,
    num_workers=0,
    collate_fn=None,
    pin_memory=False,
    drop_last=False,
    timeout=0,
    worker_init_fn=None,
    multiprocessing_context=None,
    generator=None)
```

`dataset`、`batch_size`、`shuffle`和`sampler`参数是最常用的。`num_workers`参数通常用于增加并行生成批次的 CPU 进程数。其余参数仅用于高级情况。

如果你编写自己的数据集类，你只需要调用内置的 DataLoader 来为你的数据生成一个可迭代对象。无需从头开始创建数据加载器类。

本节提供了 PyTorch 数据准备功能的快速参考。既然你已经了解了如何使用 PyTorch 加载、转换和批处理数据，你就可以开始使用你的数据来开发和训练深度学习模型了。

## 模型开发

大多数研究和开发都集中在开发新的、创新的深度学习模型上。模型开发过程包括几个步骤。在此，我假设你已经创建了良好的数据集，并已为模型处理做好了准备。

该过程的第一步是模型设计，在这一步中你设计一个或多个模型架构，并初始化模型的参数（例如，权重和偏置）。通常的做法是从现有设计开始，然后对其进行修改或创建你自己的设计。我将在本节中向你展示如何做到这两点。

下一步是训练。在训练过程中，你将训练数据通过你的模型，测量误差或损失，并调整参数以改进结果。

在验证期间，你将根据训练期间未使用的验证数据来衡量模型的性能。这有助于防止*过拟合*，即模型在训练数据上表现良好，但无法泛化到其他输入数据。

最后，模型开发过程通常以测试结束。测试是指你根据以前未见过的数据来衡量已训练模型的性能。本节提供了关于如何在 PyTorch 中完成模型开发步骤和子步骤的快速参考。

### 模型设计

在过去的十年里，模型设计研究在所有行业和领域都得到了显著扩展。每年都有成千上万的论文在计算机视觉、自然语言处理、语音识别和音频处理等领域发表，以解决诸如早期癌症检测等问题，并创新诸如自动驾驶汽车等新技术。因此，根据你要解决的问题，有许多不同类型的模型架构可供选择。你甚至可以创建一些自己的模型！

#### 使用现有和预训练模型

大多数用户通过选择现有模型开始模型开发。也许你想从现有设计开始，进行一些小的修改或实验性的改进，然后再设计你自己的架构。你也可以使用已经用海量数据训练过的现有模型或其部分。

PyTorch 提供了许多资源来利用现有的模型设计和预训练的神经网络。一个例子资源是基于 PyTorch 的用于计算机视觉的 torchvision 库。`torchvision.models`子包包含用于解决不同任务的模型定义，包括图像分类、像素级语义分割、目标检测、实例分割、人员关键点检测和视频分类。

假设我们想使用著名的 VGG16 模型进行我们的设计。VGG16（也称为 OxfordNet）是一种卷积神经网络架构，以开发它的牛津大学视觉几何组命名。它于 2014 年提交给大规模视觉识别挑战赛，并在 ImageNet（一个包含 1400 万张手工标注图像的非常大的数据集）上取得了 92.7% 的 top-5 测试准确率。

我们可以轻松地创建一个预训练的 VGG16 模型，如下所示：

```
from torchvision import models

vgg16 = models.vgg16(pretrained=True)
```

默认情况下，模型将是未训练的，并且具有随机初始化的权重。然而，在我们的情况下，我们想使用预训练模型，所以我们设置`pretrained = True`。这会下载使用 ImageNet 数据集预训练的权重，并用这些值初始化我们模型的权重。

你可以通过打印模型来查看 VGG16 模型中包含的层序列。VGG16 模型由三部分组成：`features`、`avgpool`和`classifier`。它太大了，无法在这里打印所有层，所以我们只打印分类器部分：

```
print(vgg16.classifier)

# out:
# Sequential(
#   (0): Linear(in_features=25088,
#              out_features=4096, bias=True)
#   (1): ReLU(inplace=True)
#   (2): Dropout(p=0.5, inplace=False)
#   (3): Linear(in_features=4096,
#              out_features=4096, bias=True)
#   (4): ReLU(inplace=True)
#   (5): Dropout(p=0.5, inplace=False)
#   (6): Linear(in_features=4096,
#              out_features=1000, bias=True)
# )
```

`Linear`、`ReLU`和`Dropout`是`torch.nn`模块。`torch.nn`用于创建神经网络层、激活函数、损失函数和其他神经网络组件。现在不用担心这个；我们将在下一节中更详细地介绍它。

有许多著名的未训练和预训练模型可用，包括 AlexNet、VGG、ResNet、Inception 和 MobileNet 等。有关模型的完整列表及其使用详情，请参阅 [Torchvision 模型文档](https://pytorch.org/vision/stable/models.html)。

PyTorch Hub 是另一个用于现有和预训练 PyTorch 模型的优秀资源。你可以使用`torch.hub.load()` API 从另一个仓库加载模型。以下代码展示了如何从 PyTorch Hub 加载模型：

```
waveglow = torch.hub.load(
    'nvidia/DeepLearningExamples:torchhub',
    'nvidia_waveglow')
```

这里我们加载了一个名为 WaveGlow 的模型，该模型用于从 NVIDIA DeepLearningExamples 仓库生成语音。

你可以在[PyTorch Hub 主站](https://pytorch.org/hub/)找到 PyTorch Hub 仓库的列表。要探索特定仓库的所有可用 API 端点，你可以使用`torch.hub.list()`函数，如下所示：

```
torch.hub.list(
    'nvidia/DeepLearningExamples:torchhub')

# out:
# ['checkpoint_from_distributed',
#  'nvidia_ncf',
#  'nvidia_ssd',
#  'nvidia_ssd_processing_utils',
#  'nvidia_tacotron2',
#  'nvidia_waveglow',
#  'unwrap_distributed']
```

这将列出 *nvidia/DeepLearningExamples:torchhub* 仓库中所有可用的模型，包括 WaveGlow、Tacotron 2、SSD 等。尝试在其他支持 PyTorch Hub 的仓库上使用`hub.list()`，看看你还能找到哪些现有的模型。

从 Torchvision 等 Python 库以及通过 PyTorch Hub 的仓库加载现有和预训练模型，使你能够基于先前的研究进行自己的工作。在本章后面，我将向你展示如何将你的模型部署到包和仓库中，以便其他人可以访问或基于你自己的研究和开发进行构建。

#### PyTorch NN 模块 (torch.nn)

PyTorch 最强大的功能之一是其 Python 模块`torch.nn`，它使得设计和实验新模型变得非常容易。以下代码展示了如何使用`torch.nn`创建一个简单的模型。在这个例子中，我们将创建一个名为 SimpleNet 的全连接模型。它由一个输入层、一个隐藏层和一个输出层组成，接收 2,048 个输入值并返回 2 个用于分类的输出值：

```
import torch.nn as nn
import torch.nn.functional as F
```

```
python
class SimpleNet(nn.Module):

    def __init__(self): ①
        super(SimpleNet, self).__init__() ②
        self.fc1 = nn.Linear(2048, 256)
        self.fc2 = nn.Linear(256, 64)
        self.fc3 = nn.Linear(64, 2)

    def forward(self, x): ③
        x = x.view(-1, 2048)
        x = F.relu(self.fc1(x))
        x = F.relu(self.fc2(x))
        x = F.softmax(self.fc3(x), dim=1)
        return x
```

1. 通常将层创建为类属性
2. 调用基类的`__init__()`函数来初始化参数
3. 必须定义模型如何处理数据

在 PyTorch 中创建模型据说非常“Pythonic”，意味着它以 Python 首选的方式创建对象。我们首先创建一个名为 SimpleNet 的新子类，它继承自 nn.Module 类，然后定义`__init__()`和`forward()`方法。`__init__()`函数初始化模型参数，`forward()`函数定义数据如何通过我们的模型传递。

在`__init__()`中，我们调用`super()`函数来执行父类 nn.Module 的`__init__()`方法以初始化类参数。然后我们使用`nn.Linear`模块定义一些层。

`forward()`函数定义了数据如何通过网络传递。在`forward()`函数中，我们首先使用`view()`将输入重塑为一个 2,048 元素的向量，然后通过每一层处理输入并应用`relu()`激活函数。最后，我们应用`softmax()`函数并返回输出。

> **警告**
> PyTorch 使用术语 *module* 来描述一个 NN 层或块。Python 使用这个术语来描述一个你可以导入的库包。在本书中，我将坚持 PyTorch 的用法，并使用术语 *Python module* 来描述一个 Python 库模块。

到目前为止，我们已经定义了 SimpleNet 模型包含哪些层或模块、它们如何连接以及参数如何初始化（通过 super().init()）。

以下代码展示了如何通过实例化模型对象（称为 simplenet）来创建模型：

```
simplenet = SimpleNet() ❶

print(simplenet)
# out:
# SimpleNet(
#   (fc1): Linear(in_features=2048,
#                 out_features=256, bias=True)
#   (fc2): Linear(in_features=256,
#                 out_features=64, bias=True)
#   (fc3): Linear(in_features=64,
#                 out_features=2, bias=True)
# )

input = torch.rand(2048)
output = simplenet(input) ❷
```

❶ 实例化或创建模型。
❷ 将数据通过模型运行（前向传播）。

如果我们打印模型，可以看到它的结构。执行我们的模型就像将模型对象作为函数调用一样简单。我们传入输入，模型运行前向传播并返回输出。

这个简单的模型展示了在模型设计过程中你需要做出的以下决策：

##### 模块定义

你将如何定义你的 NN 层？你将如何将这些层组合成构建块？在这个例子中，我们选择了三个线性或全连接层。

##### 激活函数

你将在每个层或模块的末尾使用哪些激活函数？在这个例子中，我们选择对输入和隐藏层使用 relu 激活函数，对输出层使用 softmax。

##### 模块连接

你的模块将如何相互连接？在这个例子中，我们选择简单地按顺序连接每个线性层。

##### 输出选择

将返回哪些输出值和格式？在这个例子中，我们从 softmax() 函数返回两个值。

这种范式的简洁性、灵活性和 Pythonic 特性正是 PyTorch 在深度学习研究中如此受欢迎的原因。PyTorch 的 torch.nn Python 模块包含用于创建 NN 模型设计所需的构建块、层和激活函数的类。让我们来看看 PyTorch 中可用的不同类型的构建块。

表 3-2 提供了 NN 容器的列表。你可以使用容器类来创建更高级别的构建块集合。例如，你可以使用 Sequential 在一个块中创建一系列层。

表 3-2. PyTorch NN 容器

| 类 | 描述 |
|---|---|
| Module | 所有 NN 模块的基类 |
| Sequential | 一个顺序容器 |
| ModuleList | 一个以列表形式保存子模块的容器 |
| ModuleDict | 一个以字典形式保存子模块的容器 |
| ParameterList | 一个以列表形式保存参数的容器 |
| ParameterDict | 一个以字典形式保存参数的容器 |

> **注意**
> nn.Module 是所有 NN 构建块的基类。你的 NN 可能由单个模块组成，也可能由多个模块组成，这些模块可能还包含其他模块，从而创建出构建块的层次结构。

表 3-3 列出了 torch.nn 支持的一些 *线性层*。Linear 通常用于全连接层。

表 3-3. PyTorch NN 线性层

| 类 | 描述 |
| --- | --- |
| nn.Identity | 一个占位符恒等运算符，对参数不敏感 |
| nn.Linear | 对传入数据应用线性变换的层 |
| nn.Bilinear | 对传入数据应用双线性变换的层 |

表 3-4 列出了 torch.nn 支持的几种 *卷积层*。卷积层在深度学习中经常用于在不同阶段对数据应用滤波器。如表所示，PyTorch 内置支持 1D、2D 和 3D 卷积以及转置和折叠变体。



### 表 3-4. PyTorch NN 卷积层

| 类 | 描述 |
| --- | --- |
| `nn.Conv1d` | 对由多个输入平面组成的输入信号应用 1D 卷积 |
| `nn.Conv2d` | 对由多个输入平面组成的输入信号应用 2D 卷积 |
| `nn.Conv3d` | 对由多个输入平面组成的输入信号应用 3D 卷积 |
| `nn.ConvTranspose1d` | 对由多个输入平面组成的输入图像应用 1D 转置卷积运算符 |
| `nn.ConvTranspose2d` | 对由多个输入平面组成的输入图像应用 2D 转置卷积运算符 |
| `nn.ConvTranspose3d` | 对由多个输入平面组成的输入图像应用 3D 转置卷积运算符 |
| `nn.Unfold` | 从批处理输入张量中提取滑动局部块 |
| `nn.Fold` | 将滑动局部块数组组合成一个大的包含张量 |

表 3-5 显示了 `torch.nn` 中可用的池化层。池化通常用于下采样或降低输出层的复杂性。PyTorch 支持 1D、2D 和 3D 池化以及最大或平均池化方法，包括它们的自适应变体。

### 表 3-5. PyTorch NN 池化层

| 类 | 描述 |
| --- | --- |
| `nn.MaxPool1d` | 对由多个输入平面组成的输入信号应用 1D 最大池化 |
| `nn.MaxPool2d` | 对由多个输入平面组成的输入信号应用 2D 最大池化 |
| `nn.MaxPool3d` | 对由多个输入平面组成的输入信号应用 3D 最大池化 |
| `nn.MaxUnpool1d` | 计算 `MaxPool1d` 的部分逆运算 |
| `nn.MaxUnpool2d` | 计算 `MaxPool2d` 的部分逆运算 |

#### PyTorch 神经网络池化层

| 类 | 描述 |
| --- | --- |
| `nn.MaxUnpool3d` | 计算 `MaxPool3d` 的部分逆操作 |
| `nn.AvgPool1d` | 对由多个输入平面组成的输入信号应用一维平均池化 |
| `nn.AvgPool2d` | 对由多个输入平面组成的输入信号应用二维平均池化 |
| `nn.AvgPool3d` | 对由多个输入平面组成的输入信号应用三维平均池化 |
| `nn.FractionalMaxPool2d` | 对由多个输入平面组成的输入信号应用二维分数最大池化 |
| `nn.LPPool1d` | 对由多个输入平面组成的输入信号应用一维幂平均池化 |
| `nn.LPPool2d` | 对由多个输入平面组成的输入信号应用二维幂平均池化 |
| `nn.AdaptiveMaxPool1d` | 对由多个输入平面组成的输入信号应用一维自适应最大池化 |
| `nn.AdaptiveMaxPool2d` | 对由多个输入平面组成的输入信号应用二维自适应最大池化 |
| `nn.AdaptiveMaxPool3d` | 对由多个输入平面组成的输入信号应用三维自适应最大池化 |
| `nn.AdaptiveAvgPool1d` | 对由多个输入平面组成的输入信号应用一维自适应平均池化 |
| `nn.AdaptiveAvgPool2d` | 对由多个输入平面组成的输入信号应用二维自适应平均池化 |
| `nn.AdaptiveAvgPool3d` | 对由多个输入平面组成的输入信号应用三维自适应平均池化 |

#### PyTorch 神经网络填充层

表 3-6 列出了可用的*填充层*。填充在层输出尺寸增大时填补缺失的数据。PyTorch 支持一维、二维和三维填充，并可以使用反射、复制、零值或常量来填充数据。

### 表 3-6. PyTorch 神经网络填充层

| 类 | 描述 |
| --- | --- |
| `nn.ReflectionPad1d` | 使用输入边界的反射来填充输入张量 |
| `nn.ReflectionPad2d` | 对二维输入使用输入边界的反射来填充输入张量 |
| `nn.ReplicationPad1d` | 使用输入边界的复制来填充输入张量 |
| `nn.ReplicationPad2d` | 对二维输入使用输入边界的复制来填充输入张量 |
| `nn.ReplicationPad3d` | 对三维输入使用输入边界的复制来填充输入张量 |
| `nn.ZeroPad2d` | 使用零值填充输入张量边界 |
| `nn.ConstantPad1d` | 使用常量值填充输入张量边界 |
| `nn.ConstantPad2d` | 对二维输入使用常量值填充输入张量边界 |
| `nn.ConstantPad3d` | 对三维输入使用常量值填充输入张量边界 |

#### PyTorch 神经网络丢弃层

表 3-7 列出了可用的*丢弃*层。丢弃通常用于降低复杂性、加速训练并引入一些正则化以防止过拟合。PyTorch 支持一维、二维和三维层的丢弃，并提供对 Alpha 丢弃的支持。

### 表 3-7. PyTorch 神经网络丢弃层

| 类 | 描述 |
| --- | --- |
| `nn.Dropout` | 在训练期间，使用来自伯努利分布的样本，以概率 `p` 随机将输入张量的某些元素置零 |
| `nn.Dropout2d` | 对二维输入随机将整个通道置零 |
| `nn.Dropout3d` | 对三维输入随机将整个通道置零 |
| `nn.AlphaDropout` | 对输入应用 Alpha 丢弃 |

#### PyTorch 神经网络归一化层

表 3-8 提供了支持归一化的类列表。归一化在某些层之间执行，通过将中间层输入保持在一定范围内来防止梯度消失或爆炸。它还可以帮助加速训练过程。PyTorch 支持一维、二维和三维输入的归一化，并提供批量归一化、实例归一化、组归一化和同步归一化等方法。

### 表 3-8. PyTorch 神经网络归一化层

| 类 | 描述 |
| --- | --- |
| `nn.BatchNorm1d` | 对二维或三维输入（一个一维输入的小批量，带有可选的额外通道维度）应用批量归一化，如论文“Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift”中所述 |
| `nn.BatchNorm2d` | 对四维输入（一个二维输入的小批量，带有额外的通道维度）应用批量归一化，如论文“Batch Normalization”中所述 |
| `nn.BatchNorm3d` | 对五维输入（一个三维输入的小批量，带有额外的通道维度）应用批量归一化，如论文“Batch Normalization”中所述 |
| `nn.GroupNorm` | 对输入的小批量应用组归一化，如论文“Group Normalization”中所述 |
| `nn.SyncBatchNorm` | 对 `n` 维输入（一个 `[n-2]D` 输入的小批量，带有额外的通道维度）应用批量归一化，如论文“Batch Normalization”中所述 |
| `nn.InstanceNorm1d` | 对三维输入（一个一维输入的小批量，带有可选的额外通道维度）应用实例归一化，如论文“Instance Normalization: The Missing Ingredient for Fast Stylization”中所述 |
| `nn.InstanceNorm2d` | 对四维输入（一个二维输入的小批量，带有额外的通道维度）应用实例归一化，如论文“Instance Normalization”中所述 |
| `nn.InstanceNorm3d` | 对五维输入（一个三维输入的小批量，带有额外的通道维度）应用实例归一化，如论文“Instance Normalization”中所述 |
| `nn.LayerNorm` | 对输入的小批量应用层归一化，如论文“Layer Normalization”中所述 |
| `nn.LocalResponseNorm` | 对由多个输入平面组成的输入信号应用局部响应归一化，其中通道占据第二维度 |

#### PyTorch 神经网络循环层

表 3-9 显示了用于循环神经网络（RNN）的循环层。RNN 通常用于处理时间序列或基于序列的数据。PyTorch 内置支持 RNN、长短期记忆（LSTM）和门控循环单元（GRU）层，以及 RNN、LSTM 和 GRU 单个单元的类。

### 表 3-9. PyTorch 神经网络循环层

| 类 | 描述 |
| --- | --- |
| `nn.RNNBase` | RNN 基类 |
| `nn.RNN` | 一个将多层 Elman RNN（带有 `Tanh` 或 `ReLU` 非线性）应用于输入序列的层 |
| `nn.LSTM` | 一个将多层 LSTM RNN 应用于输入序列的层 |
| `nn.GRU` | 一个将多层 GRU RNN 应用于输入序列的层 |
| `nn.RNNCell` | 一个带有 `tanh` 或 `ReLU` 非线性的 Elman RNN 单元 |
| `nn.LSTMCell` | 一个 LSTM 单元 |
| `nn.GRUCell` | 一个 GRU 单元 |

#### PyTorch 神经网络 Transformer 层

表 3-10 列出了用于 Transformer 网络的 *Transformer 层*。Transformer 网络通常被认为是处理序列数据的最先进技术。PyTorch 支持完整的 Transformer 模型类，并提供堆栈和层格式的编码器和解码器子模块。

### 表 3-10. PyTorch 神经网络 Transformer 层

| 类 | 描述 |
| --- | --- |
| `nn.Transformer` | 一个 Transformer 模型 |
| `nn.TransformerEncoder` | 一个由 *N* 个编码器层组成的堆栈 |
| `nn.TransformerDecoder` | 一个由 *N* 个解码器层组成的堆栈 |
| `nn.TransformerEncoderLayer` | 一个由自注意力（attn）和前馈网络组成的层 |
| `nn.TransformerDecoderLayer` | 一个由自注意力、多头注意力和前馈网络组成的层 |

#### PyTorch 神经网络稀疏层和距离函数

表 3-11 包含*稀疏层*列表。PyTorch 内置支持文本数据嵌入，以及用于余弦相似度和成对距离的稀疏层，这些常用于推荐引擎算法。

### 表 3-11. PyTorch 神经网络稀疏层和距离函数

| 类 | 描述 |
| --- | --- |
| `nn.Embedding` | 存储固定字典和大小的嵌入 |
| `nn.EmbeddingBag` | 计算嵌入“包”的和或均值，而不实例化中间嵌入 |
| `nn.CosineSimilarity` | 返回沿某个维度计算的 `x1` 和 `x2` 之间的余弦相似度 |
| `nn.PairwiseDistance` | 使用 `p`-范数计算向量 `v1` 和 `v2` 之间的批量成对距离 |

#### PyTorch 神经网络视觉层

表 3-12 包含用于支持计算机视觉的*视觉层*列表。它们包括用于打乱像素和执行多种上采样算法的层。

### 表 3-12. PyTorch 神经网络视觉层

| 类 | 描述 |
| --- | --- |
| `nn.PixelShuffle` | 将形状为 `(*, C × r^2, H, W)` 的张量中的元素重新排列为形状为 `(*, C, H × r, W × r)` 的张量 |
| `nn.Upsample` | 对给定的多通道一维（时间）、二维（空间）或三维（体积）数据进行上采样 |
| `nn.UpsamplingNearest2d` | 对由多个输入通道组成的输入信号应用二维最近邻上采样 |
| `nn.UpsamplingBilinear2d` | 对由多个输入通道组成的输入信号应用二维双线性上采样 |

#### PyTorch 神经网络激活函数

表 3-13 提供了 `torch.nn` 中所有可用*激活函数*的列表。激活函数通常应用于层输出，以为模型引入非线性。PyTorch 支持传统的激活函数，如 sigmoid、tanh、softmax，以及 ReLU，还有更近期的函数，如 leaky ReLU。随着研究人员在论文中设计和应用新的激活函数，更多的函数正在被添加进来。

### 表 3-13. PyTorch 神经网络非线性激活函数

| 类 | 描述 |
| --- | --- |
| `nn.ELU` | 逐元素应用指数线性单元函数 |
| `nn.Hardshrink` | 逐元素应用硬收缩函数 |
| `nn.Hardsigmoid` | 逐元素应用硬 Sigmoid 函数 |
| `nn.Hardtanh` | 逐元素应用硬 Tanh 函数 |
| `nn.Hardswish` | 逐元素应用 Hardswish 函数 |
| `nn.LeakyReLU` | 逐元素应用带泄漏的修正线性单元函数 |
| `nn.LogSigmoid` | 逐元素应用对数 Sigmoid 函数 |
| `nn.MultiheadAttention` | 允许模型联合关注来自不同表示子空间的信息 |
| `nn.PReLU` | 逐元素应用参数化修正线性单元函数 |
| `nn.ReLU` | 逐元素应用修正线性单元函数 |
| `nn.ReLU6` | 应用带最大值的修正线性单元函数 |
| `nn.RReLU` | 逐元素应用随机化的带泄漏修正线性单元函数 |
| `nn.SELU` | 逐元素应用缩放指数线性单元函数 |
| `nn.CELU` | 逐元素应用连续可微的指数线性单元函数 |
| `nn.GELU` | 应用高斯误差线性单元函数 |
| `nn.Sigmoid` | 逐元素应用 Sigmoid 函数 |
| `nn.Softplus` | 逐元素应用 Softplus 函数 |
| `nn.Softshrink` | 逐元素应用软收缩函数 |
| `nn.Softsign` | 逐元素应用 Softsign 函数 |
| `nn.Tanh` | 逐元素应用双曲正切函数 |
| `nn.Tanhshrink` | 逐元素应用带收缩的双曲正切函数 |
| `nn.Threshold` | 设置输入张量每个元素的阈值 |
| `nn.Softmin` | 对 n 维输入张量应用 Softmin 函数，对其进行重新缩放，使 n 维输出张量的元素位于 `[0, 1]` 范围内且总和为 1 |
| `nn.Softmax` | 对 n 维输入张量应用 Softmax 函数，对其进行重新缩放，使 n 维输出张量的元素位于 `[0, 1]` 范围内且总和为 1 |
| `nn.Softmax2d` | 对每个空间位置的特征应用 Softmax 函数 |
| `nn.LogSoftmax` | 对 n 维输入张量应用 `log(softmax(x))` 函数 |
| `nn.AdaptiveLogSoftmaxWithLoss` | 提供高效的 Softmax 近似，如 Edouard Grave 等人在《Efficient Softmax Approximation for GPUs》中所述。 |

如你所见，PyTorch 的 `torch.nn` 模块支持一套强大的神经网络层和激活函数。你可以使用它的类来创建从简单的顺序模型到复杂的多层分层网络、生成对抗网络（GANs）、Transformer 网络、RNNs 等一切模型。

既然你知道了如何设计模型，接下来让我们探索如何使用 PyTorch 来训练和测试你自己的神经网络模型设计。

### 训练

在模型设计阶段，你定义了你的神经网络模块、它们的参数以及它们如何相互连接。在 PyTorch 中，你的模型设计被实现为一个派生自 `torch.nn.Module` 类的模型对象。你可以调用该对象将数据传入模型，并根据模型架构及其参数的当前值生成输出。

模型开发的下一步是用你的训练数据来训练模型。训练模型无非就是估计模型的参数，传入数据，并调整参数以实现对数据一般建模方式的更准确表示。

换句话说，你将参数设置为某些值，传入数据，然后将模型的输出与真实输出进行比较以衡量误差。目标是改变参数并重复此过程，直到误差最小化，并且模型的输出与真实输出一致。

### 基本训练循环

PyTorch 相对于其他机器学习框架的一个关键优势是其灵活性，尤其是在创建自定义训练循环方面。在本章中，我们将探讨一个常用于监督学习的基本训练循环。

在这个例子中，我们将使用本章前面用过的 CIFAR-10 数据集来训练 LeNet5 模型。LeNet5 模型是 Yann LeCun 及其团队在贝尔实验室于 1990 年代开发的一个简单的卷积神经网络，用于对手写数字进行分类。（当时我并不知道，这项工作进行时，我实际上也在新泽西州霍姆德尔的同一栋贝尔实验室大楼里工作。）

可以使用以下代码创建一个现代化的 LeNet5 模型：



# 使用 PyTorch 训练 LeNet5 模型

## 定义模型

首先，我们定义 LeNet5 模型类。该模型包含两个卷积层和三个全连接层，并使用最大池化和 ReLU 激活函数进行现代化处理。

```python
from torch import nn
import torch.nn.functional as F

class LeNet5(nn.Module):
    def __init__(self):
        super(LeNet5, self).__init__()
        self.conv1 = nn.Conv2d(3, 6, 5)
        self.conv2 = nn.Conv2d(6, 16, 5)
        self.fc1 = nn.Linear(16 * 5 * 5, 120)
        self.fc2 = nn.Linear(120, 84)
        self.fc3 = nn.Linear(84, 10)

    def forward(self, x):
        x = F.max_pool2d(F.relu(self.conv1(x)),
                         (2, 2))
        x = F.max_pool2d(F.relu(self.conv2(x)), 2)
        x = x.view(-1,
                   int(x.nelement() / x.shape[0]))
        x = F.relu(self.fc1(x))
        x = F.relu(self.fc2(x))
        x = self.fc3(x)
        return x

device = ('cuda' if torch.cuda.is_available()
          else 'cpu')
model = LeNet5().to(device=device)
```

上述代码执行了以下步骤：

1. 定义模型类。
2. 如果可用，使用 GPU。
3. 创建模型并将其移动到 GPU（如果可用）。

如前面的代码所示，我们的 `LeNet5` 模型使用了两个卷积层和三个全连接或线性层。它已经通过最大池化和 ReLU 激活进行了现代化。在这个例子中，如果可能，我们还将利用 GPU 进行训练以加速训练。这里，我们创建了名为 `model` 的模型对象。

## 定义损失函数和优化器

接下来，我们需要定义损失函数（也称为*标准*）和优化器算法。损失函数决定了我们如何衡量模型的性能，并计算预测值与真实值之间的损失或误差。我们将在训练过程中通过调整模型参数来尝试最小化损失。优化器定义了我们在训练过程中如何更新模型的参数。

为了定义损失函数和优化器，我们使用 `torch.optim` 和 `torch.nn` 包，如下面的代码所示：

```python
from torch import optim
from torch import nn

criterion = nn.CrossEntropyLoss()
optimizer = optim.SGD(model.parameters(),
                     lr=0.001,
                     momentum=0.9)
```

1. 确保为你的模型传入 `model.parameters()`。

在这个例子中，我们使用 `CrossEntropyLoss()` 函数和随机梯度下降（SGD）优化器。交叉熵损失常用于分类问题。SGD 算法也常用作优化器函数。选择损失函数和优化器超出了本书的范围；然而，我们将在本章后面探讨许多内置的 PyTorch 损失函数和优化器。

> **警告**
>
> PyTorch 优化器要求你使用 `parameters()` 方法（即 `model.parameters()`）传入模型参数。忘记加 `()` 是一个常见的错误。

## 训练循环

以下 PyTorch 代码演示了基本的训练循环：

```python
N_EPOCHS = 10
for epoch in range(N_EPOCHS): ①
    epoch_loss = 0.0
    for inputs, labels in trainloader:
        inputs = inputs.to(device) ②
        labels = labels.to(device)

        optimizer.zero_grad() ③

        outputs = model(inputs) ④
        loss = criterion(outputs, labels) ⑤
        loss.backward() ⑥
        optimizer.step() ⑦

        epoch_loss += loss.item() ⑧
    print("Epoch: {} Loss: {}".format(epoch,
        epoch_loss/len(trainloader)))
```

```
# 输出：（结果会有所不同，可能需要几分钟）
# Epoch: 0 Loss: 1.8982970092773437
# Epoch: 1 Loss: 1.6062103009033204
# Epoch: 2 Loss: 1.484384165763855
# Epoch: 3 Loss: 1.3944422281837463
# Epoch: 4 Loss: 1.334191104450226
# Epoch: 5 Loss: 1.2834235876464843
# Epoch: 6 Loss: 1.2407222446250916
# Epoch: 7 Loss: 1.2081411465930938
# Epoch: 8 Loss: 1.1832368299865723
# Epoch: 9 Loss: 1.1534993273162841
```

1. 外层训练循环；循环 10 个 epoch。
2. 如果有 GPU，将输入和标签移至 GPU。
3. 在每次反向传播前清零梯度，否则梯度会累积。
4. 执行前向传播。
5. 计算损失。
6. 执行反向传播；计算梯度。
7. 根据梯度调整参数。
8. 累积批次损失，以便在整个 epoch 上计算平均值。

训练循环由两个循环组成。在外层循环中，我们将在每次迭代或 epoch 期间处理整个训练数据集。然而，我们不是等待处理完整个数据集才更新模型参数，而是处理较小的数据批次，一次一个批次。内层循环遍历每个批次。

> **警告**
>
> 默认情况下，PyTorch 会在每次调用 `loss.backward()`（即反向传播）时累积梯度。这在训练某些类型的神经网络（如 RNN）时很方便；然而，对于卷积神经网络（CNN）来说，这并不理想。在大多数情况下，你需要在反向传播前调用 `optimizer.zero_grad()` 来清零梯度，以便优化器正确更新模型参数。

对于每个批次，我们将批次（称为 `inputs`）传入模型。它执行前向传播并返回计算出的输出。接下来，我们使用 `criterion()` 将模型输出（称为 `outputs`）与训练数据集中的真实值（称为 `labels`）进行比较，以计算误差或损失。

接下来，我们调整模型参数（即神经网络的权重和偏置）以减少损失。为此，我们首先使用 `loss.backward()` 执行反向传播来计算梯度，然后运行 `optimizer.step()` 根据计算出的梯度更新参数。

这是用于训练神经网络模型的基本过程。实现方式可能有所不同，但你可以将此示例作为创建自己的训练循环时的快速参考。在设计训练循环时，你需要决定如何处理或批处理数据、使用什么损失函数以及运行什么优化器算法。

你可以使用 PyTorch 内置的损失函数和优化器算法之一，也可以创建自己的。

### 损失函数

PyTorch 在 `torch.nn` Python 模块中包含许多内置的损失函数。表 3-14 提供了可用损失函数的列表。

**表 3-14. 损失函数**

| 损失函数 | 描述 |
|---|---|
| `nn.L1Loss()` | 创建一个标准，用于衡量输入 `x` 和目标 `y` 中每个元素之间的平均绝对误差（MAE） |
| `nn.MSELoss()` | 创建一个标准，用于衡量输入 `x` 和目标 `y` 中每个元素之间的均方误差（平方 L2 范数） |
| `nn.CrossEntropyLoss()` | 将 `nn.LogSoftmax()` 和 `nn.NLLLoss()` 组合在一个类中 |
| `nn.CTCLoss()` | 计算连接主义时序分类损失 |
| `nn.NLLLoss()` | 计算负对数似然损失 |
| `nn.PoissonNLLLoss()` | 计算目标服从泊松分布的负对数似然损失 |
| `nn.KLDivLoss()` | 衡量 Kullback–Leibler 散度损失 |
| `nn.BCELoss()` | 创建一个标准，用于衡量目标和输出之间的二元交叉熵 |
| `nn.BCEWithLogitsLoss()` | 将 sigmoid 层和 `nn.BCELoss()` 组合在一个类中 |
| `nn.MarginRankingLoss()` | 创建一个标准，用于衡量给定输入 `x¹`、`x²`（两个 1D 小批量张量）和标签 1D 小批量张量 `y`（包含 1 或 −1）时的损失 |
| `nn.HingeEmbeddingLoss()` | 衡量给定输入张量 `x` 和标签张量 `y`（包含 1 或 −1）时的损失 |
| `nn.MultiLabelMarginLoss()` | 创建一个标准，用于优化输入 `x`（一个 2D 小批量张量）和输出 `y`（一个目标类别索引的 2D 张量）之间的多类别分类铰链损失（即基于间隔的损失） |
| `nn.SmoothL1Loss()` | 创建一个标准，如果逐元素绝对误差低于 1 则使用平方项，否则使用 L1 项 |
| `nn.SoftMarginLoss()` | 创建一个标准，用于优化输入张量 `x` 和目标张量 `y`（包含 1 或 -1）之间的二分类逻辑损失 |
| `nn.MultiLabelSoftMarginLoss()` | 创建一个标准，用于优化基于最大熵的多标签一对多损失 |
| `nn.CosineEmbeddingLoss()` | 创建一个标准，用于衡量给定输入张量 `x¹`、`x²` 和标签张量 `y`（值为 1 或 -1）时的损失 |
| `nn.MultiMarginLoss()` | 创建一个标准，用于优化多类别分类铰链损失 |
| `nn.TripletMarginLoss()` | 创建一个标准，用于衡量给定输入张量 `x¹`、`x²`、`x³` 和大于 0 的间隔时的三元组损失 |

> **警告**
>
> `CrossEntropyLoss()` 函数包含 softmax 计算，这通常在神经网络分类器模型的最后一步执行。使用 `CrossEntropyLoss()` 时，不要在模型定义的输出层中包含 `Softmax()`。

### 优化器算法

PyTorch 还在 `torch.optim` Python 子模块中包含许多内置的优化器算法。表 3-15 列出了可用的优化器算法及其描述。

**表 3-15. 优化器算法**

| 算法 | 描述 |
| :--- | :--- |
| `Adadelta()` | 一种自适应学习率方法 |
| `Adagrad()` | 一种自适应梯度算法 |
| `Adam()` | 一种随机优化方法 |
| `AdamW()` | 在“解耦权重衰减正则化”中提出的一种 `Adam` 变体 |
| `SparseAdam()` | 适用于稀疏张量的 `Adam` 版本 |
| `Adamax()` | 基于无穷范数的 `Adam` 变体 |
| `ASGD()` | 平均随机梯度下降 |
| `LBFGS()` | BFGS 算法的有限内存实现，深受 `minFunc` 启发 |
| `RMSprop()` | 均方根传播 |
| `Rprop()` | 弹性反向传播 |
| `SGD()` | 随机梯度下降 |

`torch.optim` Python 子模块支持最常用的算法。其接口足够通用，以便将来也能轻松集成新算法。有关如何配置算法和调整学习率的更多详细信息，请访问 `torch.optim` 文档。

## 验证

既然我们已经训练了模型并尝试最小化损失，我们如何评估其性能？我们如何知道模型能够泛化并适用于从未见过的数据？

模型开发通常包括验证和测试循环，以确保不会发生过拟合，并且模型在未见过的数据上表现良好。让我们先讨论验证。在这里，我将为你提供一个快速参考，说明如何使用 PyTorch 向训练循环添加验证。

通常，我们会保留一部分训练数据用于验证。验证数据不会用于训练神经网络；相反，我们将在每个 epoch 结束时使用它来测试模型的性能。

在训练模型时，验证是一种良好的实践。它通常在调整超参数时进行。例如，也许我们想在五个 epoch 后降低学习率。

在执行验证之前，我们需要将训练数据集拆分为训练数据集和验证数据集，如以下代码所示：

```python
from torch.utils.data import random_split

train_set, val_set = random_split(
    train_data,
    [40000, 10000])

trainloader = torch.utils.data.DataLoader(
    train_set,
    batch_size=16,
    shuffle=True)

valloader = torch.utils.data.DataLoader(
    val_set,
    batch_size=16,
    shuffle=True)

print(len(trainloader))
# out: 2500
```

```python
print(len(valloader))
# out: 625
```

我们使用 `torch.utils.data` 中的 `random_split()` 函数，从 50,000 张训练图像中保留 10,000 张用于验证。一旦我们创建了 `train_set` 和 `val_set`，我们就为每个数据集创建数据加载器。

然后我们定义模型、损失函数（或标准）和优化器，如下所示：

```python
from torch import optim
from torch import nn

model = LeNet5().to(device)
criterion = nn.CrossEntropyLoss()
optimizer = optim.SGD(model.parameters(),
                      lr=0.001,
                      momentum=0.9)
```

以下代码展示了添加了验证的先前基本训练示例：

```python
N_EPOCHS = 10
for epoch in range(N_EPOCHS):

    # 训练
    train_loss = 0.0
    model.train() ❶
    for inputs, labels in trainloader:
        inputs = inputs.to(device)
        labels = labels.to(device)

        optimizer.zero_grad()

        outputs = model(inputs)
        loss = criterion(outputs, labels)
        loss.backward()
        optimizer.step()

        train_loss += loss.item()

    # 验证
    val_loss = 0.0
    model.eval() ❷
    for inputs, labels in valloader:
        inputs = inputs.to(device)
        labels = labels.to(device)

        outputs = model(inputs)
        loss = criterion(outputs, labels)
        val_loss += loss.item()

    print(
        "Epoch: {} Train Loss: {} Val Loss: {}".format(
            epoch,
            train_loss/len(trainloader),
            val_loss/len(valloader)))
```

1. 为训练配置模型。
2. 为测试配置模型。

验证在每个训练周期处理完训练数据后进行。在验证期间，模型接收的是训练中未使用且模型尚未见过的数据。验证时我们只执行前向传播。

> **注意**
>
> 在模型对象上调用 `.train()` 或 `.eval()` 方法会分别将模型置于训练或测试模式。只有当你的模型在训练和评估时行为不同时，才需要调用这些方法。例如，dropout 和批归一化在训练中使用，但在验证或测试中不使用。在循环中调用 `.train()` 和 `.eval()` 是一个好习惯。

如果验证数据的损失在下降，那么模型表现良好。然而，如果训练损失下降但验证损失没有，那么模型很可能出现了过拟合。查看你上一个训练循环的结果。你应该得到类似以下的结果：

```
# out: (结果可能不同，需要几分钟)
# Epoch: 0 Train Loss: 1.987607608 Val Loss: 1.740786979
# Epoch: 1 Train Loss: 1.649753892 Val Loss: 1.587019552
# Epoch: 2 Train Loss: 1.511723689 Val Loss: 1.435539366
# Epoch: 3 Train Loss: 1.408525426 Val Loss: 1.361453659
# Epoch: 4 Train Loss: 1.339505518 Val Loss: 1.293459154
# Epoch: 5 Train Loss: 1.290560259 Val Loss: 1.245048282
# Epoch: 6 Train Loss: 1.259268565 Val Loss: 1.285989610
# Epoch: 7 Train Loss: 1.235161985 Val Loss: 1.253840940
# Epoch: 8 Train Loss: 1.207051850 Val Loss: 1.215700019
# Epoch: 9 Train Loss: 1.189215132 Val Loss: 1.183332257
```



如你所见，我们的模型训练良好，似乎没有过拟合，因为训练损失和验证损失都在下降。如果我们训练更多周期，可能会得到更好的结果。

不过，我们还没有完全结束。我们的模型可能仍然存在过拟合。我们可能只是运气好，选择了合适的超参数，从而获得了良好的验证结果。为了进一步测试过拟合情况，我们将使用一些测试数据通过我们的模型进行验证。

模型在训练期间从未见过测试数据，测试数据也没有对超参数产生任何影响。让我们看看在测试数据集上的表现如何。

### 测试

CIFAR-10 提供了自己的测试数据集，我们在本章前面创建了 `test_data` 和 `testloader`。让我们将测试数据通过测试循环运行，如下所示：

```
num_correct = 0.0
for x_test_batch, y_test_batch in testloader:
    model.eval()
    y_test_batch = y_test_batch.to(device)
    x_test_batch = x_test_batch.to(device)
    y_pred_batch = model(x_test_batch)
    _, predicted = torch.max(y_pred_batch, 1)
    num_correct += (predicted == y_test_batch).float().sum()

accuracy = num_correct/(len(testloader) * testloader.batch_size)

print(len(testloader), testloader.batch_size)
# out: 625 16
print("Test Accuracy: {}".format(accuracy))
# out: Test Accuracy: 0.6322000026702881
```

1. 将模型设置为评估模式以进行测试。
2. 预测每个批次的结果。
3. 选择概率最高的类别索引。
4. 将预测与真实标签进行比较，并统计正确预测的数量。
5. 计算正确预测的百分比（准确率）。

经过 10 个周期的训练后，我们最初的测试结果显示，对测试数据的准确率为 63%。这是一个不错的开始；看看你能否通过训练更多周期来提高准确率。

你现在知道如何使用 PyTorch 创建训练、验证和测试循环了。在创建自己的循环时，请随时参考此代码。

既然你已经有了一个完全训练好的模型，让我们探索一下在模型部署阶段你可以用它做什么。

#### 模型部署

根据你的目标，保存或部署训练好的模型有许多选择。如果你正在进行深度学习研究，你可能希望以某种方式保存模型，以便你可以重复实验或稍后访问它们用于演示和发表论文。你还可能希望将模型作为 Torchvision 等 Python 包的一部分发布，或者将它们发布到 PyTorch Hub 等存储库，以便其他研究人员可以访问你的工作。

在开发方面，你可能希望将训练好的神经网络模型部署到生产环境，或将模型与产品或服务集成。这可以是原型系统、边缘设备或移动设备。你也可能希望将其部署到本地生产服务器或提供 API 端点的云服务器，以便系统可以使用。无论你的目标是什么，PyTorch 都提供了功能来帮助你按需部署模型。

##### 保存模型

你可以做的最简单的事情之一是保存训练好的模型以备将来使用。当你想对新输入运行模型时，只需加载它并使用新值调用模型即可。

以下代码说明了保存和加载训练模型的推荐方法。它使用 `state_dict()` 方法，该方法创建一个字典对象，将每一层映射到其参数张量。换句话说，我们只需要保存模型学习到的参数。我们已经在模型类中定义了模型的设计，因此不需要保存架构。当我们加载模型时，我们使用构造函数创建一个“空白模型”，然后使用 `load_state_dict()` 设置每一层的参数：

```
torch.save(model.state_dict(), "./lenet5_model.pt")

model = LeNet5().to(device)
model.load_state_dict(torch.load("./lenet5_model.pt"))
```

请注意，`load_state_dict()` 需要一个字典对象，而不是保存的 `state_dict` 对象的路径。你必须在将其传递给 `load_state_dict()` 之前使用 `torch.load()` 反序列化保存的 `state_dict` 文件。

> **注意**

一个常见的 PyTorch 约定是使用 `.pt` 或 `.pth` 文件扩展名保存模型。

你也可以使用 `torch.save(PATH)` 和 `model = torch.load(PATH)` 来保存和加载整个模型。虽然这更直观，但不推荐这样做，因为序列化过程与定义模型类时使用的精确文件路径和目录结构绑定。如果你重构类代码并尝试在其他项目中加载模型，你的代码可能会中断。改为保存和加载 `state_dict` 对象将为你提供更大的灵活性，以便稍后恢复模型。

##### 部署到 PyTorch Hub

PyTorch Hub 是一个预训练模型存储库，旨在促进研究的可重复性。在本章前面，我向你展示了如何从 PyTorch Hub 加载现有或预训练模型。现在，我将向你展示如何通过添加一个简单的 `hubconf.py` 文件，将你的预训练模型（包括模型定义和预训练权重）发布到 GitHub 存储库。`hubconf.py` 文件定义了代码依赖项，并为 PyTorch API 提供一个或多个端点。

在大多数情况下，只需导入正确的函数就足够了，但你也可以显式定义端点。以下代码展示了如何使用 VGG16 端点从 PyTorch Hub 加载模型：

```
import torch
vgg16 = torch.hub.load('pytorch/vision',
    'vgg16', pretrained=True)
```

现在，如果你创建了 VGG16 并希望将其部署到 PyTorch Hub，你只需要在存储库的根目录中包含以下 `hubconf.py` 文件。`hubconf.py` 配置文件将 torch 设置为依赖项。此文件中定义的任何函数都将充当端点，因此只需导入 VGG16 函数即可完成工作：

```
dependencies = ['torch']
from torchvision.models.vgg import vgg16
```

如果你想显式定义端点，可以编写一个函数，如下所示：

```
dependencies = ['torch']

from torchvision.models.vgg import vgg16 as _vgg16

# vgg16 是入口点的名称

def vgg16(pretrained=False, **kwargs):

    """ # 此文档字符串会显示在 hub.help() 中：

    VGG16 模型

    pretrained (bool): kwargs,

      将预训练权重加载到模型中

    """

    # 调用模型；加载预训练权重

    model = _vgg16(pretrained=pretrained, **kwargs)

    return model
```

就是这样！世界各地的研究人员将会欣喜不已，因为他们可以轻松地从 PyTorch Hub 加载你的预训练模型。

##### 部署到生产环境

将模型保存到文件和仓库在进行研究时可能没问题；然而，为了解决大多数问题，我们必须将模型集成到产品和服务中。这通常被称为“部署到生产环境”。有多种方法可以实现这一点，PyTorch 内置了支持这些方法的功能。部署到生产环境是一个综合性话题，将在第 7 章深入讨论。

本章涵盖了很多内容，探索了深度学习开发过程，并为实现每个步骤的 PyTorch 功能提供了快速参考。下一章将介绍更多参考设计，你可以将其用于涉及迁移学习、情感分析和生成学习的项目。

## 第 4 章

### 神经网络开发参考设计

在上一章中，我们从高层次介绍了神经网络开发过程，你学习了如何在 PyTorch 中实现每个阶段。该章中的示例侧重于使用 CIFAR-10 数据集和一个简单的全连接网络来解决图像分类问题。CIFAR-10 图像分类是一个很好的学术示例，可以说明神经网络开发过程，但使用 PyTorch 开发深度学习模型还有更多内容。

本章介绍了一些使用 PyTorch 进行神经网络开发的额外参考设计。参考设计是你可以作为参考来解决类似类型问题的代码示例。

确实，本章中的参考设计集在深度学习的可能性方面只是冰山一角；然而，我将尝试提供足够多的多样性，以协助你开发自己的解决方案。我们将使用三个示例来处理各种数据、设计不同的模型架构，并探索学习过程的其他方法。

第一个示例使用 PyTorch 进行迁移学习，使用一个小数据集和一个预训练网络来对蜜蜂和蚂蚁的图像进行分类。第二个示例使用 PyTorch 进行情感分析，使用文本数据训练一个 NLP 模型来预测电影评论的正面或负面情感。第三个示例使用 PyTorch 演示生成学习，通过训练一个生成对抗网络（GAN）来生成服装图像。

在每个示例中，我将提供 PyTorch 代码，以便你可以将本章作为编写自己设计代码时的快速参考。让我们首先看看 PyTorch 如何使用迁移学习来解决计算机视觉问题。

#### 使用迁移学习进行图像分类

图像分类的主题已被深入研究，许多著名的模型，如我们之前看到的 AlexNet 和 VGG 模型，都可以通过 PyTorch 轻松获得。然而，这些模型是使用 ImageNet 数据集训练的。尽管 ImageNet 包含 1,000 个不同的图像类别，但它可能不包含你需要解决图像分类问题的类别。

在这种情况下，你可以应用*迁移学习*，这是一个我们使用小得多的新图像数据集来微调预训练模型的过程。在我们的下一个示例中，我们将训练一个模型来对蜜蜂和蚂蚁的图像进行分类——这些类别不包含在 ImageNet 中。蜜蜂和蚂蚁看起来非常相似，可能难以区分。

为了训练我们的新分类器，我们将微调另一个名为 ResNet18 的著名模型，方法是加载预训练模型，并使用 120 张新的蜜蜂和蚂蚁训练图像进行训练——与 ImageNet 中的数百万张图像相比，这是一个小得多的数据集。

##### 数据处理

让我们首先加载数据、定义转换，并为批量采样配置数据加载器。与之前一样，我们将利用 Torchvision 库中的函数来创建数据集、加载数据和应用数据转换。

首先，让我们导入此示例所需的库：

```
import torch
import torch.nn as nn
import torch.optim as optim
import numpy as np
import torchvision
from torchvision import datasets, models
from torchvision import transforms
```

然后我们将下载用于训练和验证的数据：

```
from io import BytesIO
from urllib.request import urlopen
from zipfile import ZipFile

zipurl = 'https://pytorch.tips/bee-zip'
with urlopen(zipurl) as zipresp:
    with ZipFile(BytesIO(zipresp.read())) as zfile:
        zfile.extractall('./data')
```

在这里，我们使用 `io`、`urllib` 和 `zipfile` 库来下载文件并将其解压到本地文件系统。运行前面的代码后，你应该在本地 `data/` 文件夹中拥有训练和验证图像。它们分别位于 `data/hymenoptera_data/train` 和 `data/hymenoptera_data/val` 中。

接下来，让我们定义转换、加载数据并配置批量采样器。

首先，我们将定义转换：

```
train_transforms = transforms.Compose([
    transforms.RandomResizedCrop(224),
    transforms.RandomHorizontalFlip(),
    transforms.ToTensor(),
    transforms.Normalize(
        [0.485, 0.456, 0.406],
        [0.229, 0.224, 0.225])])

val_transforms = transforms.Compose([
    transforms.Resize(256),
    transforms.CenterCrop(224),
    transforms.ToTensor(),
    transforms.Normalize(
        [0.485, 0.456, 0.406],
        [0.229, 0.224, 0.225])])
```

请注意，我们为训练随机调整大小、裁剪和翻转图像，但为验证则不这样做。`Normalize` 转换中使用的“神奇”数字是预计算的均值和标准差值。

现在让我们定义数据集：

```
train_dataset = datasets.ImageFolder(
    root='data/hymenoptera_data/train',
    transform=train_transforms)

val_dataset = datasets.ImageFolder(
    root='data/hymenoptera_data/val',
    transform=val_transforms)
```

在前面的代码中，我们使用 `ImageFolder` 数据集从数据文件夹中提取图像，并将转换设置为我们之前定义的转换。接下来，我们为批量迭代定义数据加载器：

```
train_loader = torch.utils.data.DataLoader(
    train_dataset,
    batch_size=4,
    shuffle=True,
    num_workers=4)

val_loader = torch.utils.data.DataLoader(
    val_dataset,
    batch_size=4,
    shuffle=True,
    num_workers=4)
```

我们使用批量大小为 4，并将 `num_workers` 设置为 4，以配置四个 CPU 进程来处理并行处理。

现在我们已经准备好了训练和验证数据，我们可以设计模型了。

##### 模型设计

在这个示例中，我们将使用一个使用 ImageNet 数据预训练的 ResNet18 模型。然而，ResNet18 设计用于检测 1,000 个类别，而在我们的案例中，我们只需要 2 个类别——蜜蜂和蚂蚁。我们可以修改最后一层来检测 2 个类别，而不是 1,000 个，如下面的代码所示：

```
model = models.resnet18(pretrained=True)

print(model.fc)
# 输出：
# Linear(in_features=512, out_features=1000, bias=True)

num_ftrs = model.fc.in_features
model.fc = nn.Linear(num_ftrs, 2)
print(model.fc)
# 输出：
# Linear(in_features=512, out_features=2, bias=True)
```

我们首先使用函数 `torchvision.models.resnet18()` 加载一个预训练的 ResNet18 模型。接下来，我们使用 `model.fc.in_features` 读取最后一层之前的特征数量。然后我们通过直接将 `model.fc` 设置为具有两个输出的全连接层来更改最后一层。

我们将使用预训练模型作为起点，并使用新数据微调其参数。由于我们替换了最后一个线性层，其参数现在是随机初始化的。

现在我们有了一个 ResNet18 模型，除了最后一层之外，所有权重都使用 ImageNet 图像进行了预训练。接下来，我们需要使用蜜蜂和蚂蚁的图像来训练我们的模型。

##### 提示

Torchvision 提供了许多用于计算机视觉和图像处理的著名预训练模型，包括以下几种：

- AlexNet
- VGG
- ResNet
- SqueezeNet
- DenseNet
- Inception v3
- GoogLeNet
- ShuffleNet v2
- MobileNet v2
- ResNeXt
- Wide ResNet
- MNASNet

如需更多信息，请查阅 `torchvision.models` 类或访问 [Torchvision 模型文档](https://pytorch.org/vision/stable/models.html)。

##### 训练与验证

在微调模型之前，让我们使用以下代码配置训练过程：

```python
from torch.optim.lr_scheduler import StepLR

device = torch.device("cuda:0" if torch.cuda.is_available() else "cpu") ①

model = model.to(device)
criterion = nn.CrossEntropyLoss() ②
optimizer = optim.SGD(model.parameters(),
                     lr=0.001,
exp_lr_scheduler = StepLR(optimizer,
                        step_size=7,
                        gamma=0.1)
```

1. 将模型移至可用的 GPU。
2. 定义损失函数。
3. 定义优化器算法。
4. 使用学习率调度器。



# 训练循环

这段代码应该看起来很熟悉，除了学习率调度器。这里我们将使用 PyTorch 中的一个调度器，在若干个 epoch 后调整 SGD 优化器的学习率。使用学习率调度器将有助于我们的神经网络在训练过程中更精确地调整其权重。

以下代码展示了完整的训练循环，包括验证部分：

```python
num_epochs=25

for epoch in range(num_epochs):

    model.train()
    running_loss = 0.0
    running_corrects = 0

    for inputs, labels in train_loader:
        inputs = inputs.to(device)
        labels = labels.to(device)

        optimizer.zero_grad()
        outputs = model(inputs)
        _, preds = torch.max(outputs,1)
        loss = criterion(outputs, labels)

        loss.backward()
        optimizer.step()

        running_loss += loss.item()/inputs.size(0)
        running_corrects += torch.sum(preds == labels.data) / inputs.size(0)

    exp_lr_scheduler.step() ②
    train_epoch_loss = running_loss / len(train_loader)
    train_epoch_acc = running_corrects / len(train_loader)

    model.eval() ③
    running_loss = 0.0
    running_corrects = 0

    for inputs, labels in val_loader:
        inputs = inputs.to(device)
        labels = labels.to(device)
        outputs = model(inputs)
        _, preds = torch.max(outputs,1)
        loss = criterion(outputs, labels)

        running_loss += loss.item()/inputs.size(0)
        running_corrects += torch.sum(preds == labels.data) / inputs.size(0)

    epoch_loss = running_loss / len(val_loader)
    epoch_acc = running_corrects.double() / len(val_loader)
    print("Train: Loss: {:.4f} Acc: {:.4f}"
        " Val: Loss: {:.4f}"
        " Acc: {:.4f}".format(train_epoch_loss,
                              train_epoch_acc,
                              epoch_loss,
                              epoch_acc))
```

① 训练循环。  
② 为下一个训练 epoch 调度学习率。  
③ 验证循环。

我们应该会看到训练和验证损失在下降，而准确率在提升。结果可能会有些许波动。

## 测试与部署

让我们通过将模型保存到文件来测试并部署它。为了测试模型，我们将显示一批图像并展示模型如何对它们进行分类，如以下代码所示：

```python
import matplotlib.pyplot as plt

def imshow(inp, title=None):
    inp = inp.numpy().transpose((1, 2, 0))
    mean = np.array([0.485, 0.456, 0.406])
    std = np.array([0.229, 0.224, 0.225])
    inp = std * inp + mean
    inp = np.clip(inp, 0, 1)
    plt.imshow(inp)
    if title is not None:
        plt.title(title)

inputs, classes = next(iter(val_loader))
out = torchvision.utils.make_grid(inputs)
class_names = val_dataset.classes

outputs = model(inputs.to(device))
_, preds = torch.max(outputs, 1)

imshow(out, title=[class_names[x] for x in preds])
```

1. 定义一个新函数来绘制来自我们张量图像的图像。  
2. 将图像格式从 C × H × W 转换为 H × W × C 以进行绘图。  
3. 撤销我们在转换过程中进行的归一化，以便我们可以正确查看图像。  
4. 从我们的验证数据集中抓取一批图像。  
5. 使用我们微调过的 ResNet18 进行分类。  
6. 获取“获胜”的类别。  
7. 显示输入图像及其预测的类别。

由于我们的数据集很小，我们只需通过可视化输出来测试模型，以确保图像与标签匹配。图 4-1 展示了一个测试示例。你的结果可能会有所不同，因为 `val_loader` 会返回随机采样的图像批次。

![img](img/c0994f9ba0c2846e753d92f03dd1981c_127_0.png)

图 4-1. 图像分类结果

完成后，我们保存模型：

```python
torch.save(model.state_dict(), "./resnet18.pt")
```

你可以将此参考设计用于其他迁移学习案例，不仅限于图像分类，也适用于其他类型的数据。只要能找到合适的预训练模型，你就能修改模型并仅用少量数据重新训练其中一部分。

本示例基于 Sasank Chilamkurthy 的“计算机视觉迁移学习教程”。你可以在该教程中找到更多细节。

接下来，我们将深入自然语言处理领域，探索一个处理文本数据的参考设计。

## 使用 Torchtext 进行情感分析

另一个流行的深度学习应用是*情感分析*，即对一段文本数据进行分类。在本例中，我们将训练一个神经网络，使用著名的互联网电影数据库（IMDb）数据集来预测电影评论是正面还是负面。对 IMDb 数据进行情感分析是学习自然语言处理的常见入门示例。

### 数据处理

IMDb 数据集包含来自 IMDb 的 25,000 条电影评论，这些评论按情感（例如正面或负面）进行了标注。PyTorch 项目包含一个名为 *Torchtext* 的库，它为在文本数据上进行深度学习提供了便捷的功能。为了开始我们的示例参考设计，我们将使用 Torchtext 来加载和预处理 IMDb 数据集。

在加载数据集之前，我们将定义一个名为 `generate_bigrams()` 的函数，用于预处理我们的文本评论数据。本例中我们将使用的模型会计算输入句子的 *n*-gram 并将其附加到末尾。我们将使用二元语法（bi-grams），即句子中出现的单词或标记对。

以下代码展示了我们的预处理函数 `generate_bigrams()`，并提供了其工作原理的示例：

```python
def generate_bigrams(x):
    n_grams = set(zip(*[x[i:] for i in range(2)]))
    for n_gram in n_grams:
        x.append(' '.join(n_gram))
    return x

generate_bigrams([
        'This', 'movie', 'is', 'awesome'])
# out:
# ['This', 'movie', 'is', 'awesome', 'This movie',
#  'movie is', 'is awesome']
```

现在我们已经定义了预处理函数，可以按照以下代码构建 IMDb 数据集：

```python
from torchtext.datasets import IMDB
from torch.utils.data.dataset import random_split

train_iter, test_iter = IMDB(
    split=('train', 'test')) ❶

train_dataset = list(train_iter) ❷
test_data = list(test_iter)

num_train = int(len(train_dataset) * 0.70)
train_data, valid_data = random_split(train_dataset,
    [num_train,
     len(train_dataset) - num_train])
```

1. 从 IMDb 数据集加载数据。  
2. 将迭代器重新定义为列表。  
3. 将训练数据分为两组，70% 用于训练，30% 用于验证。

在代码中，我们使用 `IMDB` 类加载训练和测试数据集。然后使用 `random_split()` 函数将训练数据分成两个较小的集合，分别用于训练和验证。

> **警告**  
> Torchtext API 在 PyTorch 1.8 中发生了重大变化。运行代码时请确保至少使用 Torchtext 0.9。

让我们快速查看一下数据：

```python
print(len(train_data), len(valid_data),
      len(test_data))
# out: 17500 7500 25000

data_index = 21
print(train_data[data_index][0])
# out: (your results may vary)
#   pos

print(train_data[data_index][1])
# out: (your results may vary)
# ['This', 'film', 'moved', 'me', 'beyond', ...
```

如你所见，我们的数据集包含 17,500 条用于训练的评论，7,500 条用于验证，25,000 条用于测试。我们还打印出了第 21 条评论及其情感，如输出所示。划分是随机采样的，因此你的结果可能有所不同。

接下来，我们需要将文本数据转换为数值数据，以便神经网络能够处理。我们通过创建预处理函数和数据管道来实现这一点。数据管道将使用我们的 `generate_bigrams()` 函数、一个分词器和一个词汇表，如下列代码所示：

```python
from torchtext.data.utils import get_tokenizer
from collections import Counter
from torchtext.vocab import Vocab

tokenizer = get_tokenizer('spacy')
counter = Counter()
for (label, line) in train_data:
    counter.update(generate_bigrams(
        tokenizer(line)))
vocab = Vocab(counter,
              max_size = 25000,
              vectors = "glove.6B.100d",
              unk_init = torch.Tensor.normal_,)
```

1. 定义我们的分词器（如何拆分文本）。  
2. 列出训练数据中使用的所有词元，并统计每个词元出现的次数。  
3. 创建一个词汇表（可能的词元列表），并定义如何将词元转换为数字。

在代码中，我们定义了将文本转换为张量的指令。对于评论文本，我们指定 spaCy 作为分词器。spaCy 是一个流行的用于自然语言处理的 Python 包，它包含自己的分词器。分词器将文本拆分为单词和标点符号等组成部分。

我们还创建了一个词汇表和一个嵌入层。词汇表只是我们可以使用的一组单词。如果我们在电影评论中发现一个不在词汇表中的单词，我们会将该单词设置为一个称为“未知”的特殊单词。我们将词典限制在 25,000 个单词，这远小于英语中的全部单词集。

我们还指定了词汇表向量，这导致我们下载一个名为 GloVe（全局词向量表示）的预训练嵌入，它有 100 个维度。下载 GloVe 数据并创建词汇表可能需要几分钟时间。

嵌入是一种将一个单词或一系列单词映射到数值向量的方法。定义词汇表和嵌入是一个复杂的主题，超出了本书的范围。对于这个例子，我们将只从训练数据中构建词汇表，并下载流行的预训练 GloVe 嵌入。

现在我们已经定义了分词器和词汇表，我们可以为评论和标签文本数据构建数据管道，如下列代码所示：

```python
text_pipeline = lambda x: [vocab[token]
    for token in generate_bigrams(tokenizer(x))]

label_pipeline = lambda x: 1 if x=='pos' else 0

print(text_pipeline('the movie was horrible'))
# out:

print(label_pipeline('neg'))
# out:
```

我们使用 lambda 函数将文本数据传递通过管道，以便 PyTorch 数据加载器可以将每个文本评论转换为一个 100 元素的向量。

现在我们已经定义了数据集和预处理，我们可以创建数据加载器。我们的数据加载器从数据集的样本中加载一批数据并进行预处理，如下列代码所示：

```python
from torch.utils.data import DataLoader
from torch.nn.utils.rnn import pad_sequence

device = torch.device("cuda" if
    torch.cuda.is_available() else "cpu")

def collate_batch(batch):
    label_list, text_list = [], []
    for (_label, _text) in batch:
        label_list.append(label_pipeline(_label))
        processed_text = torch.tensor(
                            text_pipeline(_text))
        text_list.append(processed_text)
    return (torch.tensor(label_list,
                         dtype=torch.float64).to(device),
            pad_sequence(text_list,
                         padding_value=1.0).to(device))
```

```python
batch_size = 64
def batch_sampler():
    indices = [(i, len(tokenizer(s[1])))
               for i, s in enumerate(train_dataset)]
    random.shuffle(indices)
    pooled_indices = []
    # create pool of indices with similar lengths
    for i in range(0, len(indices), batch_size * 100):
        pooled_indices.extend(sorted(
            indices[i:i + batch_size * 100], key=lambda x: x[1]))

    pooled_indices = [x[0] for x in pooled_indices]

    # yield indices for current batch
    for i in range(0, len(pooled_indices),
      batch_size):
        yield pooled_indices[i:i + batch_size]
```



```python
BATCH_SIZE = 64

train_dataloader = DataLoader(train_data,
                              # batch_sampler=batch_sampler(),
                              collate_fn=collate_batch,
                              batch_size=BATCH_SIZE,
                              shuffle=True)
                              # collate_fn=collate_batch)
valid_dataloader = DataLoader(valid_data,
                              batch_size=BATCH_SIZE,
                              shuffle=True,
                              collate_fn=collate_batch)
test_dataloader = DataLoader(test_data,
                             batch_size=BATCH_SIZE,
                             shuffle=True,
                             collate_fn=collate_batch)
```

在代码中，我们将批大小设置为 64，并在可用时使用 GPU。我们还定义了一个名为`collate_batch()`的整理函数，并将其传递给我们的数据加载器以执行数据管道。

现在我们已经配置了管道和数据加载器，让我们来定义我们的模型。

### 模型设计

对于这个例子，我们将使用一个名为 FastText 的模型，它来自 Armand Joulin 等人的论文“Bag of Tricks for Efficient Text Classification”。虽然许多情感分析模型使用循环神经网络，但这个模型采用了一种更简单的方法。

以下代码实现了 FastText 模型：

```python
import torch.nn as nn
import torch.nn.functional as F

class FastText(nn.Module):
    def __init__(self,
                 vocab_size,
                 embedding_dim,
                 output_dim,
                 pad_idx):
        super().__init__()
        self.embedding = nn.Embedding(
            vocab_size,
            embedding_dim,
            padding_idx=pad_idx)
        self.fc = nn.Linear(embedding_dim,
                            output_dim)

    def forward(self, text):
        embedded = self.embedding(text)
        embedded = embedded.permute(1, 0, 2)
        pooled = F.avg_pool2d(
            embedded,
            (embedded.shape[1], 1)).squeeze(1)
        return self.fc(pooled)
```

如你所见，该模型使用`nn.Embedded`层计算每个单词的词嵌入，然后使用`avg_pool2d()`函数计算所有词嵌入的平均值。最后，它将平均值输入一个线性层。有关此模型的更多细节，请参考该论文。

让我们使用以下代码，用适当的参数构建我们的模型：

```python
model = FastText(
    vocab_size = len(vocab),
    embedding_dim = 100,
    output_dim = 1,
    pad_idx = vocab['<PAD>'])
```

我们不会从头开始训练嵌入层，而是用预训练的嵌入来初始化该层的权重。这个过程类似于我们在第 104 页“使用迁移学习进行图像分类”示例中使用预训练权重的方式：

```python
pretrained_embeddings = vocab.vectors ❶
model.embedding.weight.data.copy_(
    pretrained_embeddings) ❷

EMBEDDING_DIM = 100
unk_idx = vocab['<UNK>'] ❸
pad_idx = vocab['<PAD>']
model.embedding.weight.data[unk_idx] = \
    torch.zeros(EMBEDDING_DIM) ❹
model.embedding.weight.data[pad_idx] = \
    torch.zeros(EMBEDDING_DIM)
```

1. 从我们的词汇表中加载预训练的嵌入。
2. 初始化嵌入层的权重。
3. 将未知词元的嵌入权重初始化为零。
4. 将填充词元的嵌入权重初始化为零。

现在它已经正确初始化，我们可以训练我们的模型了。

### 训练和验证

训练和验证过程应该看起来很熟悉。它与我们在前面示例中使用的过程相似。首先，我们配置损失函数和优化器算法，如下列代码所示：

```python
import torch.optim as optim

optimizer = optim.Adam(model.parameters())
criterion = nn.BCEWithLogitsLoss()
```

```python
model = model.to(device)
criterion = criterion.to(device)
```

在这个例子中，我们使用 Adam 优化器和`BCEWithLogitsLoss()`损失函数。Adam 优化器是 SGD 的替代品，在处理稀疏或嘈杂梯度时表现更好。`BCEWithLogitsLoss()`函数通常用于二元分类。我们还将模型移动到可用的 GPU 上。

接下来，我们运行训练和验证循环，如下列代码所示：

```python
for epoch in range(5):
    epoch_loss = 0
    epoch_acc = 0

    model.train()
    for label, text, _ in train_dataloader:
        optimizer.zero_grad()
        predictions = model(text).squeeze(1)
        loss = criterion(predictions, label)

        rounded_preds = torch.round(
            torch.sigmoid(predictions))
        correct = \
            (rounded_preds == label).float()
        acc = correct.sum() / len(correct)

        loss.backward()
        optimizer.step()
        epoch_loss += loss.item()
        epoch_acc += acc.item()

    print("Epoch %d Train: Loss: %.4f Acc: %.4f" %
          (epoch,
           epoch_loss / len(train_dataloader),
           epoch_acc / len(train_dataloader)))

    epoch_loss = 0
    epoch_acc = 0
    model.eval()
    with torch.no_grad():
        for label, text, _ in valid_dataloader:
            predictions = model(text).squeeze(1)
            loss = criterion(predictions, label)

            rounded_preds = torch.round(
```

### 测试与部署

之前，我们基于 IMDb 测试数据集构建了`test_iterator`。请记住，测试数据集中的任何数据都未用于训练或验证。

我们的测试循环如下所示：

```python
test_loss = 0
test_acc = 0
model.eval()
with torch.no_grad():
    for label, text, _ in test_dataloader:
        predictions = model(text).squeeze(1)
        loss = criterion(predictions, label)

        rounded_preds = torch.round(
            torch.sigmoid(predictions))
        correct = (rounded_preds == label).float()
        acc = correct.sum() / len(correct)

        test_loss += loss.item()
        test_acc += acc.item()

print("Test: Loss: %.4f Acc: %.4f" %
      (test_loss / len(test_dataloader),
       test_acc / len(test_dataloader)))
# 输出：（你的结果会有所不同）
#   Test: Loss: 0.3821 Acc: 0.8599
```

1. 对于此模型并非必需，但这是一个好习惯。

在上面的代码中，我们一次处理一个批次，并在整个测试数据集上累积准确率。你应该也能在测试集上获得 85-90% 的准确率。

接下来，我们将使用以下代码预测我们自己评论的情感：

```python
import spacy
nlp = spacy.load('en_core_web_sm')

def predict_sentiment(model, sentence):
    model.eval()
    text = torch.tensor(text_pipeline(
        sentence)).unsqueeze(1).to(device)
    prediction = torch.sigmoid(model(text))
    return prediction.item()

sentiment = predict_sentiment(model,
                              "Don't waste your time")
print(sentiment)
# 输出：4.763594888613835e-34

sentiment = predict_sentiment(model,
                              "You gotta see this movie!")
print(sentiment)
# 输出：0.941755473613739
```

结果接近 0 对应负面评论，而输出接近 1 则表示正面评论。如你所见，模型正确预测了示例评论的情感。你可以用一些自己的电影评论来试试！

最后，我们将保存模型以供部署，如下所示：

```python
torch.save(model.state_dict(), 'fasttext-model.pt')
```

在这个示例中，你学习了如何预处理文本数据，并设计了一个用于情感分析的 FastText 模型。你还训练了模型，评估了其性能，并保存了模型以供部署。你可以使用这种设计模式和参考代码来解决你工作中的其他情感分析问题。

本示例基于 Ben Trevett 的“更快的情感分析”教程。你可以在他的 [PyTorch 情感分析 GitHub 仓库](https://github.com/bentrevett/pytorch-sentiment-analysis) 中找到更多细节和其他优秀的 Torchtutorials。

让我们继续最后一个参考设计，在其中我们将使用深度学习和 PyTorch 来生成图像数据。

### 生成式学习——使用 DCGAN 生成 Fashion-MNIST 图像

深度学习中最有趣的领域之一是*生成式学习*，其中神经网络被用来创建数据。有时这些神经网络可以生成图像、音乐、文本和时间序列数据，其逼真程度让人难以分辨真实数据和生成数据之间的差异。生成式学习用于创建不存在的人物和地点图像、提高图像分辨率、预测视频帧、增强数据集、生成新闻文章以及转换艺术和音乐风格。

在本节中，我将向你展示如何使用 PyTorch 进行生成式学习。开发过程与前面的示例类似；然而，这里我们将使用无监督方法，其中数据没有标签。

此外，我们将设计和训练一个 GAN，这与前面示例的模型和训练循环有很大不同。测试和评估 GAN 也涉及一个略有不同的过程。整体开发顺序与第 2 章中的过程一致，但每个部分都将针对生成式学习而独特。

在这个示例中，我们将训练一个 GAN 来生成类似于 Fashion-MNIST 数据集中使用的训练图像的图像。Fashion-MNIST 是一个流行的学术数据集，用于图像分类，包含服装物品的图像。让我们访问 Fashion-MNIST 数据，以了解这些图像的样子，然后我们将根据所见创建一些合成图像。

#### 数据处理

与用于监督学习的模型（模型学习数据和标签之间的关系）不同，生成模型旨在学习训练数据的分布，以便生成与手头训练数据相似的数据。因此，在这个示例中我们只需要训练数据，因为如果我们构建一个良好的模型并训练足够长的时间，模型应该开始产生良好的合成数据。

首先，让我们导入所需的库，定义一些常量，并设置我们的设备：

```python
import torch
from torch.utils.data import DataLoader
from torchvision import datasets, transforms

CODING_SIZE = 100
BATCH_SIZE = 32
IMAGE_SIZE = 64

device = torch.device("cuda:0" if
torch.cuda.is_available() else "cpu")
```

以下代码加载训练数据，定义转换，并创建用于批量迭代的数据加载器：

```python
transform = transforms.Compose([
    transforms.Resize(IMAGE_SIZE),
    transforms.ToTensor(),
])

dataset = datasets.FashionMNIST(
    './',
    train=True,
    download=True,
    transform=transform)

dataloader = DataLoader(
    dataset,
    batch_size=BATCH_SIZE,
    shuffle=True,
    num_workers=8)
```

这段代码你应该很熟悉。我们再次使用 Torchvision 函数来定义转换、创建数据集，并设置一个数据加载器，该加载器将对数据集进行采样、应用转换，并为我们的模型返回一批图像。

我们可以用以下代码显示一批图像：

```python
from torchvision.utils import make_grid
import matplotlib.pyplot as plt

data_batch, labels_batch = next(iter(dataloader))
grid_img = make_grid(data_batch, nrow=8)
plt.imshow(grid_img.permute(1, 2, 0))
```

Torchvision 提供了一个名为`make_grid`的实用工具，用于显示图像网格。**图 4-2** 展示了一个 Fashion-MNIST 图像批次的示例。

![](img/c0994f9ba0c2846e753d92f03dd1981c_140_0.png)

让我们看看我们将使用什么模型来完成数据生成任务。

#### 模型设计

为了生成新的图像数据，我们将使用 GAN。GAN 模型的目标是根据训练数据的分布生成“假”数据。GAN 通过两个不同的模块实现这一目标：生成器和判别器。

生成器的任务是生成看起来真实的假图像。判别器的任务是正确识别图像是否为假。虽然 GAN 的设计超出了本书的范围，但我将提供一个使用深度卷积 GAN（或 DCGAN）的示例参考设计。

> 注意

GAN 最初由 Ian Goodfellow 等人在 2014 年的著名论文“生成对抗网络”中描述。Alec Radford 等人在 2015 年的论文“使用深度卷积生成对抗网络的无监督表示学习”中提出了构建更稳定的卷积 GAN 的指南。本文描述了本示例中使用的 DCGAN。

生成器被设计为从 100 个随机值的输入向量创建图像。以下是代码：



# 生成对抗网络（GAN）训练与自定义PyTorch

## 生成器模型定义

首先，我们定义生成器模型。生成器是一个基于转置卷积的神经网络，它将潜在空间中的随机向量映射为图像。

```python
import torch.nn as nn

class Generator(nn.Module):
    def __init__(self, coding_sz):
        super(Generator, self).__init__()
        self.net = nn.Sequential(
            nn.ConvTranspose2d(coding_sz,
                               1024, 4, 1, 0),
            nn.BatchNorm2d(1024),
            nn.ReLU(),
            nn.ConvTranspose2d(1024,
                               512, 4, 2, 1),
            nn.BatchNorm2d(512),
            nn.ReLU(),
            nn.ConvTranspose2d(512,
```

## 训练

训练生成对抗网络（GAN）比之前的训练示例要稍微复杂一些。在每个训练周期中，我们首先用一批真实数据训练判别器，然后使用生成器创建一批假数据，接着用这批生成的假数据训练判别器。最后，我们将训练生成器神经网络以生成更逼真的假数据。

这是一个很好的例子，展示了PyTorch在创建自定义训练循环时的强大功能。它提供了灵活性，使得开发和实现新想法变得轻松自如。

在开始训练之前，我们需要定义用于训练生成器和判别器的损失函数和优化器：

```python
from torch import optim

criterion = nn.BCELoss()

optimizerG = optim.Adam(netG.parameters(),
                       lr=0.0002,
                       betas=(0.5, 0.999))
optimizerD = optim.Adam(netD.parameters(),
                       lr=0.0001,
                       betas=(0.5, 0.999))
```

在前面的代码中，我们为真实图像和假图像定义了标签。然后我们使用二元交叉熵（BCE）损失函数，这通常用于二元分类。请记住，判别器通过将图像分类为真实或假的来执行二元分类。我们使用常用的Adam优化器来更新模型参数。

让我们为真实和假标签定义值，并创建用于计算损失的张量：

```python
real_labels = torch.full((BATCH_SIZE,),
                       1.,
                       dtype=torch.float,
                       device=device)

fake_labels = torch.full((BATCH_SIZE,),
                       0.,
                       dtype=torch.float,
                       device=device)
```

在开始训练之前，我们将创建用于存储误差的列表，并定义一个测试向量以便稍后展示结果：

```python
G_losses = []
D_losses = []
D_real = []
D_fake = []

z = torch.randn((
    BATCH_SIZE, 100)).view(-1, 100, 1, 1).to(device)
test_out_images = []
```

现在我们可以执行训练循环了。如果GAN是稳定的，随着训练周期的增加，它应该会有所改善。训练循环如下所示：

```python
N_EPOCHS = 5

for epoch in range(N_EPOCHS):
    print(f'Epoch: {epoch}')
    for i, batch in enumerate(dataloader):
        if (i%200==0):
            print(f'batch: {i} of {len(dataloader)}')

        # 使用全真实批次训练判别器。
        netD.zero_grad()
        real_images = batch[0].to(device) *2. - 1.
        output = netD(real_images).view(-1)
        errD_real = criterion(output, real_labels)
        D_x = output.mean().item()

        # 使用全假批次训练判别器。
        noise = torch.randn(BATCH_SIZE,
                            CODING_SIZE)
        noise = noise.view(-1,100,1,1).to(device)
        fake_images = netG(noise)
        output = netD(fake_images).view(-1)
        errD_fake = criterion(output, fake_labels)
        D_G_z1 = output.mean().item()
        errD = errD_real + errD_fake
        errD.backward(retain_graph=True)
        optimizerD.step()

        # 训练生成器以生成更好的假数据。
        netG.zero_grad()
        output = netD(fake_images).view(-1)
        errG = criterion(output, real_labels)
        errG.backward()
        D_G_z2 = output.mean().item()
        optimizerG.step()

        # 保存损失以便后续绘图。
        G_losses.append(errG.item())
        D_losses.append(errD.item())

        D_real.append(D_x)
        D_fake.append(D_G_z2)

test_images = netG(z).to('cpu').detach()
test_out_images.append(test_images)
```

训练循环的主要步骤如下：

1. 将真实图像传递给判别器。
2. 将假图像传递给判别器。
3. 运行反向传播并更新判别器。
4. 将假图像传递给更新后的判别器。
5. 生成器的损失基于判别器判断错误的情况。
6. 运行反向传播并更新生成器。
7. 创建一批图像并在每个训练周期后保存它们。

正如我们在前面的示例中所做的那样，在每个训练周期中，我们使用数据加载器遍历所有数据，一次处理一个批次。首先，我们用一批真实图像训练判别器，以便它可以计算输出、计算损失并计算梯度。然后，我们用一批假图像训练判别器。

假图像是由生成器从一个随机值向量生成的。同样，我们计算判别器的输出，计算损失并计算梯度。接下来，我们将所有真实批次和所有假批次的梯度相加，并应用反向传播。

我们使用相同的假数据，从刚刚训练好的判别器计算输出，并计算生成器的损失或误差。利用这个损失，我们计算梯度并在生成器本身上应用反向传播。

最后，我们将跟踪每个训练周期后的损失，以查看GAN的训练是否持续改善并保持稳定。图4-3显示了训练过程中生成器和判别器的损失曲线。

![](img/c0994f9ba0c2846e753d92f03dd1981c_147_0.png)

图4-3. GAN训练曲线

损失曲线绘制了所有训练周期中每个批次的生成器和判别器损失，因此损失会根据计算出的批次损失而波动。但我们可以看到，从训练开始到现在，两种情况下的损失都已减少。如果我们训练更多的周期，我们会期望这些损失值趋近于零。

总的来说，GAN的训练很棘手，学习率、beta值和其他优化器超参数可能会产生重大影响。

让我们检查一下判别器在所有训练周期中每个批次的平均结果，如图4-4所示。

![](img/c0994f9ba0c2846e753d92f03dd1981c_147_1.png)

图4-4. 判别器结果

如果生成对抗网络是完美的，判别器将无法正确识别假图像为假或真图像为真，我们期望两种情况下的平均误差均为0.5。结果显示，某些批次接近0.5，但我们肯定可以做得更好。

既然我们已经训练好了网络，让我们看看它在生成服装假图像方面的表现如何。

## 测试与部署

在监督学习中，我们通常会留出一个未用于训练或验证模型的测试数据集。在生成学习中，生成器不会产生标签。我们可以将生成的图像输入Fashion-MNIST分类器，但除非我们手动标注输出，否则无法确定误差是由分类器还是生成对抗网络引起的。

目前，我们通过比较第一个训练周期的结果与最后一个训练周期的生成图像来测试和评估我们的生成对抗网络。我们创建一个测试向量`z`用于测试，并在训练循环代码中使用每个训练周期结束时计算的生成器结果。

图4-5显示了第一个训练周期的生成图像，而图4-6显示了仅训练五个周期后的结果。

![](img/c0994f9ba0c2846e753d92f03dd1981c_148_0.png)

图4-5. 生成器结果（第一个训练周期）

![](img/c0994f9ba0c2846e753d92f03dd1981c_149_0.png)

图4-6. 生成器结果（最后一个训练周期）

你可以看到生成器有所改进。看看第二行末尾的靴子或第三行末尾的衬衫。我们的生成对抗网络并不完美，但似乎在仅五个训练周期后就在改进。训练更多周期或改进设计可能会产生更好的结果。

最后，我们可以保存训练好的模型用于部署，并使用以下代码生成更多合成的Fashion-MNIST图像：

```python
torch.save(netG.state_dict(), './gan.pt')
```

在这个生成学习参考设计中，我们通过设计和训练生成对抗网络扩展了PyTorch深度学习能力。你可以使用这个参考设计来创建和训练其他生成对抗网络模型，并测试它们在生成新数据方面的性能。

在本章中，我们介绍了额外的示例，展示了使用PyTorch进行各种数据处理、模型设计和训练方法——但如果你对某个新的、创新的神经网络有惊人的想法怎么办？或者如果你提出了一个前所未见的优化算法或损失函数怎么办？在下一章中，我将向你展示如何创建自己的自定义模块和函数，以便你可以扩展深度学习研究并尝试新想法。

# 第5章 自定义PyTorch

到目前为止，你一直使用内置的PyTorch类、函数和库来设计和训练各种预定义的模型、模型层和激活函数。但如果你有一个新颖的想法，或者你正在进行前沿的深度学习研究怎么办？也许你发明了一种全新的层架构或激活函数。也许你开发了一种前所未见的优化算法或特殊的损失函数。

在本章中，我将向你展示如何在PyTorch中创建自己的自定义深度学习组件和算法。我们将首先探索如何创建自定义层和激活函数，然后看看如何将这些组件组合成自定义模型架构。接下来，我将向你展示如何创建自己的损失函数和优化器算法。最后，我们将探讨如何创建用于训练、验证和测试的自定义循环。

PyTorch提供了灵活性：你可以扩展现有库，也可以将你的自定义内容组合到自己的库或包中。通过创建自定义组件，你可以解决新的深度学习问题，加速训练，并发现执行深度学习的创新方法。

让我们从创建一些自定义深度学习层和激活函数开始。

## 自定义层和激活函数

PyTorch提供了大量内置的层和激活函数。然而，PyTorch如此受欢迎，尤其是在研究界，是因为创建自定义层和激活函数非常容易。这样做的能力可以促进实验并加速你的研究。

如果我们查看PyTorch源代码，我们会看到层和激活函数是使用函数式定义和类实现来创建的。*函数式定义*指定了如何根据输入创建输出。它在`nn.functional`模块中定义。*类实现*用于创建一个对象，该对象在其核心调用此函数，但它还包括从`nn.Module`类派生的附加功能。

例如，让我们看看全连接`nn.Linear`层是如何实现的。以下代码显示了函数式定义`nn.functional.linear()`的简化版本：

```python
import torch

def linear(input, weight, bias=None):
    if input.dim() == 2 and bias is not None:
        # fused op is marginally faster
        ret = torch.addmm(bias, input, weight.t())
    else:
        output = input.matmul(weight.t())
        if bias is not None:
            output += bias
        ret = output
    return ret
```

`linear()`函数将输入张量乘以权重矩阵，可选地加上偏置向量，并将结果返回为张量。你可以看到代码针对性能进行了优化。当输入有两个维度且没有偏置时，你应该使用融合矩阵加法函数`torch.addmm()`，因为在这种情况下它更快。

将数学计算保留在单独的函数式定义中有一个好处，即可以将优化与层`nn.Module`分离。函数式定义也可以在编写通用代码时作为独立函数使用。

然而，我们通常会使用`nn.Module`类来子类化我们的神经网络。当我们创建一个`nn.Module`子类时，我们就获得了`nn.Module`对象的所有内置优势。在这种情况下，我们从`nn.Module`派生出`nn.Linear`类，如以下代码所示：

```python
import torch.nn as nn
from torch import Tensor

class Linear(nn.Module):
    def __init__(self, in_features,
                 out_features, bias):
        super(Linear, self).__init__()
        self.in_features = in_features
        self.out_features = out_features
        self.weight = Parameter(
            torch.Tensor(out_features,
                         in_features))
        if bias:
            self.bias = Parameter(
                torch.Tensor(out_features))
        else:
            self.register_parameter('bias', None)
        self.reset_parameters()

    def reset_parameters(self):
        init.kaiming_uniform_(self.weight,
                              a=math.sqrt(5))
        if self.bias is not None:
            fan_in, _ = \
                init._calculate_fan_in_and_fan_out(
                    self.weight)
            bound = 1 / math.sqrt(fan_in)
            init.uniform_(self.bias, -bound, bound)

    def forward(self, input: Tensor) -> Tensor:
        return F.linear(input,
                       self.weight,
                       self.bias)
```

1. 初始化输入和输出大小、权重和偏置。
2. 定义前向传播。
3. 使用`linear()`的函数式定义。

`nn.Linear`代码包含任何`nn.Module`子类所需的两个必要方法。一个是`__init__()`，它初始化类属性，在这种情况下即输入、输出、权重和偏置。另一个是`forward()`方法，它定义了前向传播期间的处理。

如你在前面的代码中所见，`forward()`方法通常调用与该层相关的`nn.functional`定义。这种约定在PyTorch的层代码中经常使用。

创建自定义层的约定是首先创建一个实现数学运算的函数，然后创建一个使用此函数来实现层类的`nn.Module`子类。使用这种方法使得在PyTorch模型开发中尝试新的层设计变得非常容易。

### 自定义层示例（复数线性层）

接下来，我们将看看如何创建自定义层。在这个例子中，我们将为一种特殊类型的数字——复数——创建我们自己的线性层。复数常用于物理学和信号处理中，由一对数字组成——一个“实部”分量和一个“虚部”分量。两个分量都只是浮点数。

PyTorch正在添加对复数数据类型的支持；然而，在撰写本书时，它们仍处于测试阶段。因此，我们将使用两个浮点张量来实现它们，一个用于实部分量，一个用于虚部分量。

在这种情况下，输入、权重、偏置和输出都将是复数，并且将由两个张量而非一个组成。复数乘法产生以下方程（其中 $j$ 是复数 $\sqrt{-1}$）：

$(in_r + in_i * j) * (w_r + w_i * j) + (b_r + b_i * j)$



$= (in_r * w_r - in_i * w_i + b_r) + (in_r * w_i + in_i * w_r + b_i) * j$

首先，我们将创建一个复数线性层的函数式版本，如下所示：

```
def complex_linear(in_r, in_i, w_r, w_i, b_i, b_r):
    out_r = (in_r.matmul(w_r.t())
             - in_i.matmul(w_i.t()) + b_r)
    out_i = (in_r.matmul(w_i.t())
             - in_i.matmul(w_r.t()) + b_i)

    return out_r, out_i
```

如你所见，该函数将复数乘法公式应用于张量数组。接下来，我们基于 `nn.Module` 创建 `ComplexLinear` 的类版本，如下所示：

```
class ComplexLinear(nn.Module):
    def __init__(self, in_features, out_features):
        super(Linear, self).__init__()
        self.in_features = in_features
        self.out_features = out_features
        self.weight_r = Parameter(torch.randn(out_features,
                                 in_features))
        self.weight_i = Parameter(torch.randn(out_features,
                                 in_features))
        self.bias_r = Parameter(
                                torch.randn(out_features))
        self.bias_i = Parameter(
                                torch.randn(out_features))

    def forward(self, in_r, in_i):
        return F.complex_linear(in_r, in_i,
                               self.weight_r, self.weight_i,
                               self.bias_r, self.bias_i)
```

在我们的类中，我们在 `__init__()` 函数中为实部和虚部分量定义了独立的权重和偏置。请注意，`in_features` 和 `out_features` 的数量选项没有改变，因为实部和虚部分量的数量是相同的。我们的 `forward()` 函数只是调用复数乘法和加法操作的函数式定义。

请注意，我们也可以使用 PyTorch 现有的 `nn.Linear` 层来构建我们的层，如下所示：

```
class ComplexLinearSimple(nn.Module):
    def __init__(self, in_features, out_features):
        super(ComplexLinearSimple, self).__init__()
        self.fc_r = Linear(in_features,
                           out_features)
        self.fc_i = Linear(in_features,
                           out_features)

    def forward(self, in_r, in_i):
        return (self.fc_r(in_r) - self.fc_i(in_i),
                self.fc_r(in_i)+self.fc_i(in_r))
```

在这段代码中，我们免费获得了 `nn.Linear` 的所有附加好处，并且我们不需要实现新的函数式定义。当你创建自己的自定义层时，请检查 PyTorch 的内置层，看看是否可以重用现有的类。

尽管这个例子相当简单，但你可以使用相同的方法来创建更复杂的层。此外，相同的方法也可以用于创建自定义激活函数。

激活函数与神经网络层非常相似，因为它们通过对一组输入执行数学运算来返回输出。它们的不同之处在于，运算是逐元素执行的，并且不包含在训练过程中调整的权重和偏置等参数。因此，激活函数可以仅通过函数式版本来执行。

例如，让我们看看 ReLU 激活函数。ReLU 函数对负值为零，对正值为线性：

```
def my_relu(input, thresh=0.0):
    return torch.where(
        input > thresh,
        input,
        torch.zeros_like(input))
```

当激活函数具有可配置参数时，通常会创建它的类版本。我们可以通过创建一个 ReLU 类来添加调整 ReLU 函数阈值和值的能力，如下所示：

```
class MyReLU(nn.Module):
    def __init__(self, thresh = 0.0):
        super(MyReLU, self).__init__()
        self.thresh = thresh

    def forward(self, input):
        return my_relu(input, self.thresh)
```

在构建神经网络时，通常使用激活函数的函数式版本，但如果可用，也可以使用类版本。以下代码片段展示了如何使用 `torch.nn` 中包含的两种版本的 ReLU 激活函数。

这是函数式版本：

```
import torch.nn.functional as F ❶

class SimpleNet(nn.Module):
    def __init__(self, D_in, H, D_out):
        super(SimpleNet, self).__init__()
        self.fc1 = nn.Linear(D_in, H)
        self.fc2 = nn.Linear(H, D_out)

    def forward(self, x):
        x = F.relu(self.fc1(x)) ❷
        return self.fc2(x)
```

+   ❶ 导入函数式包的一种常见方式。

❷ 这里使用的是 ReLU 的函数式版本。

这是类版本：

```
class SimpleNet(nn.Module):
    def __init__(self, D_in, H, D_out):
        super(SimpleNet, self).__init__()
        self.net = nn.Sequential(
            nn.Linear(D_in, H),
            nn.ReLU(),
            nn.Linear(H, D_out)
        )

    def forward(self, x):
        return self.net(x)
```

+   1. 我们使用 `nn.Sequential()`，因为所有组件都是类。

2. 我们使用的是 ReLU 的类版本。

#### 自定义激活示例（复数 ReLU）

我们可以创建自己的自定义 `ComplexReLU` 激活函数来处理我们之前创建的 `ComplexLinear` 层的复数值。以下代码展示了函数式和类版本：

```
def complex_relu(in_r, in_i):
    return (F.relu(in_r), F.relu(in_i))

class ComplexReLU(nn.Module):
    def __init__(self):
        super(ComplexReLU, self).__init__()

    def forward(self, in_r, in_i):
        return complex_relu(in_r, in_i)
```

+   1. 函数式版本

2. 类版本

现在你已经学会了如何创建自己的层和激活函数，让我们看看如何创建自己的自定义模型架构。

#### 自定义模型架构

在第 2 章和第 3 章中，我们使用了内置模型，并从内置的 PyTorch 层创建了自己的模型。在本节中，我们将探讨如何创建一个类似于 `torchvision.models` 的模型库，并构建灵活的模型类，这些类可以根据用户提供的配置参数调整架构。

`torchvision.models` 包提供了一个 `AlexNet` 模型类和一个 `alexnet()` 便捷函数以方便其使用。让我们先看看 `AlexNet` 类：

```
class AlexNet(nn.Module):
    def __init__(self, num_classes=1000):
        super(AlexNet, self).__init__()
        self.features = nn.Sequential(
            nn.Conv2d(3, 64, kernel_size=11, stride=4, padding=2),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(kernel_size=3, stride=2),
            nn.Conv2d(64, 192, kernel_size=5, padding=2),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(kernel_size=3, stride=2),
            nn.Conv2d(192, 384, kernel_size=3, padding=1),
            nn.ReLU(inplace=True),
            nn.Conv2d(384, 256, kernel_size=3, padding=1),
            nn.ReLU(inplace=True),
            nn.Conv2d(256, 256, kernel_size=3, padding=1),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(kernel_size=3, stride=2),
        )
        self.avgpool = nn.AdaptiveAvgPool2d((6, 6))
        self.classifier = nn.Sequential(
            nn.Dropout(),
            nn.Linear(256 * 6 * 6, 4096),
            nn.ReLU(inplace=True),
            nn.Dropout(),
            nn.Linear(4096, 4096),
            nn.ReLU(inplace=True),
            nn.Linear(4096, num_classes),
        )

    def forward(self, x):
        x = self.features(x)
        x = self.avgpool(x)
        x = torch.flatten(x, 1)
        x = self.classifier(x)
        return x
```

像所有层、激活函数和模型一样，`AlexNet` 类派生自 `nn.Module` 类。`AlexNet` 类是创建和组合子模块以构建神经网络的一个很好的例子。

该库定义了三个子网络——`features`、`avgpool` 和 `classifier`。每个子网络由 PyTorch 层和激活函数组成，并且它们按顺序连接。`AlexNet` 的 `forward()` 函数描述了前向传播；即，输入如何被处理以形成输出。

在这种情况下，PyTorch `torchvision.models` 代码提供了一个名为 `alexnet()` 的便捷函数，用于实例化或创建具有一些选项的模型。这里的选项是 `pretrained` 和 `progress`；它们决定是否加载具有预训练参数的模型以及是否显示进度条：

```
from torch.hub import load_state_dict_from_url
model_urls = {
    'alexnet':
    'https://pytorch.tips/alexnet-download',
}

def alexnet(pretrained=False,
           progress=True, **kwargs):
    model = AlexNet(**kwargs)
    if pretrained:
        state_dict = load_state_dict_from_url(
            model_urls['alexnet'],
            progress=progress)
        model.load_state_dict(state_dict)
    return model
```

`**kwargs` 参数允许你向 `AlexNet` 模型传递额外的选项。在这种情况下，你可以通过 `alexnet(n_classes = 10)` 将类别数更改为 10。该函数将实例化 `n_classes = 10` 的 `AlexNet` 模型，并

#### 自定义损失函数

如果你还记得第3章的内容，在训练神经网络模型之前，我们需要定义损失函数。损失函数，或称代价函数，定义了一个我们希望通过在训练过程中调整模型权重来最小化的度量指标。

起初，损失函数可能看起来只是一个函数定义，但请记住，损失函数是神经网络模块参数的函数。

因此，损失函数实际上表现得像一个额外的层，它以神经网络的输出作为输入，并产生一个度量指标作为其输出。当我们执行反向传播时，我们是在对损失函数进行反向传播，而不是对神经网络本身。

这允许我们直接调用该类来计算给定神经网络输出和真实值的损失。然后，我们可以在一次调用中计算所有神经网络参数的梯度，即执行反向传播。以下代码展示了如何在代码中实现这一点：

```
loss_fcn = nn.MSELoss()
loss = loss_fcn(outputs, targets)
loss.backward()
```

有时也称为 criterion。首先我们实例化损失函数本身，然后调用该函数，传入输出（来自我们的模型）和目标值（来自我们的数据）。最后，我们调用 `backward()` 方法执行反向传播，并计算所有模型参数相对于损失的梯度。

与之前讨论的层类似，损失函数是使用函数定义和从 `nn.Module` 类派生的类实现来实现的。

`mse_loss` 的函数定义和类实现的简化版本如下所示：

```
def mse_loss(input, target):
    return ((input-target)**2).mean()

class MSELoss(nn.Module):
    def __init__(self):
        super(MSELoss, self).__init__()

    def forward(self, input, target):
        return F.mse_loss(input, target)
```

让我们创建自己的损失函数：复数的 MSE 损失。要创建我们自己的自定义损失函数，我们首先定义一个从数学上描述损失函数的函数定义。然后我们将创建损失函数类，如下所示：

```
def complex_mse_loss(input_r, input_i,
                     target_r, target_i):
    return (((input_r-target_r)**2).mean(),
            ((input_i-target_i)**2).mean())

class ComplexMSELoss(nn.Module):
    def __init__(self, real_only=False):
        super(ComplexMSELoss, self).__init__()
        self.real_only = real_only

    def forward(self, input_r, input_i,
                target_r, target_i):
        if (self.real_only):
            return F.mse_loss(input_r, target_r)
        else:
            return complex_mse_loss(
                input_r, input_i,
                target_r, target_i)
```

这一次，我们在类中创建了一个名为 `real_only` 的可选设置。当我们用 `real_only = True` 实例化损失函数时，将使用函数 `mse_loss()` 而不是 `complex_mse_loss()`。



如你所见，PyTorch 在构建自定义模型架构和损失函数方面提供了卓越的灵活性。在我们开始训练之前，还有一个函数可以自定义：优化器。让我们看看如何创建自定义优化器。

## 自定义优化器算法

优化器在训练神经网络模型中扮演着重要角色。优化器是一种在训练过程中更新模型参数的算法。当我们使用 `loss.backward()` 执行反向传播时，我们确定参数应该增加还是减少以最小化损失。优化器使用梯度来确定在每个步骤中参数应该改变多少，并进行更改。

PyTorch 有一个自己的子模块 `torch.optim`，其中包含许多内置的优化器算法，正如我们在第 3 章所看到的。要创建一个优化器，我们传入模型的参数和任何优化器特定的选项。例如，以下代码创建了一个学习率为 `0.01`、动量值为 `0.9` 的 SGD 优化器：

```
from torch import optim

optimizer = optim.SGD(model.parameters(),
                     lr=0.01, momentum=0.9)
```

在 PyTorch 中，我们还可以为不同的参数指定不同的选项。当你想为模型的不同层指定不同的学习率时，这很有用。每组参数称为一个参数组。我们可以使用字典来指定不同的选项，如下所示：

```
optim.SGD([
    {'params': model.features.parameters()},
    {'params': model.classifier.parameters(),
     'lr': 1e-3}
], lr=1e-2, momentum=0.9)
```

假设我们使用的是 AlexNet 模型，前面的代码将分类器层的学习率设置为 `1e-3`，并为特征层使用默认的学习率 `1e-2`。

PyTorch 提供了一个 `torch.optim.Optimizer` 基类，以便于创建你自己的自定义优化器。以下是 `Optimizer` 基类的简化版本：

```
from collections import defaultdict

class Optimizer(object):
    def __init__(self, params, defaults):
        self.defaults = defaults
        self.state = defaultdict(dict)
        self.param_groups = []

        param_groups = list(params)
        if len(param_groups) == 0:
            raise ValueError(
                """optimizer got an empty parameter list""")
        if not isinstance(param_groups[0], dict):
            param_groups = [{'params': param_groups}]

        for param_group in param_groups:
            self.add_param_group(param_group)

    def __getstate__(self):
        return {
            'defaults': self.defaults,
            'state': self.state,
            'param_groups': self.param_groups,
        }

    def __setstate__(self, state):
        self.__dict__.update(state)

    def zero_grad(self):
        for group in self.param_groups:
            for p in group['params']:
                if p.grad is not None:
                    p.grad.detach_()
                    p.grad.zero_()

    def step(self, closure):
        raise NotImplementedError
```

1. 根据需要定义 `state`。
2. 根据需要定义 `param_groups`。
3. 根据需要定义 `zero_grad()`。
4. 你需要编写自己的 `step()` 方法。

优化器有两个主要属性或组件：`state` 和 `param_groups`。`state` 属性是一个字典，在不同的优化器中可能有所不同。它主要用于在每次调用 `step()` 函数之间维护值。`param_groups` 属性也是一个字典。它包含参数本身以及每组的关联选项。

`Optimizer` 基类中的重要方法是 `zero_grad()` 和 `step()`。`zero_grad()` 方法用于在每次训练迭代期间将梯度归零或重置。`step()` 方法用于执行优化器算法，计算每个参数的更改，并更新模型对象中的参数。`zero_grad()` 方法已经为你实现好了。但是，在创建自定义优化器时，你必须创建自己的 `step()` 方法。

让我们通过创建我们自己的简单版本的 SGD 来演示这个过程。我们的 SGD 优化器将有一个选项——学习率（LR）。在每个优化器步骤中，我们将梯度乘以 LR 并将其加到参数上（即调整模型的权重）：

```
from torch.optim import Optimizer

class SimpleSGD(Optimizer):

    def __init__(self, params, lr='required'):
        if lr is not 'required' and lr < 0.0:
            raise ValueError(
                "Invalid learning rate: {}".format(lr))

        defaults = dict(lr=lr)
        super(SimpleSGD, self).__init__(
            params, defaults)

    def step(self):
        for group in self.param_groups:
            for p in group['params']:
                if p.grad is None:
                    continue
                d_p = p.grad
                p.add_(d_p, alpha=-group['lr'])

        return
```

`__init__()` 函数设置默认选项值，并根据输入参数初始化参数组。注意，我们不必编写任何代码来完成此操作，因为 `super(SGD, self).init(params, defaults)` 调用了基类的初始化方法。我们真正需要做的就是编写 `step()` 方法。对于每个参数组，我们通过首先将参数乘以组的 LR，然后从参数本身减去该乘积来更新参数。这是通过调用 `p.add_(d_p, alpha=-group['lr'])` 来完成的。

以下是如何使用我们的新优化器的示例：

```
optimizer = SimpleSGD(model.parameters(),
                      lr=0.001)
```

我们也可以使用以下代码为模型中的不同层定义不同的学习率。这里我们假设再次使用 AlexNet 作为模型，其层名为 `feature` 和 `classifier`：

```
optimizer = SimpleSGD([
    {'params': model.features.parameters()},
    {'params': model.classifier.parameters(),
     'lr': 1e-3}
], lr=1e-2)
```

## 自定义训练、验证和测试循环

在整本书中，我们一直在使用自定义的训练、验证和测试循环。这是因为在 PyTorch 中，所有的训练、验证和测试循环都是由程序员手动创建的。

与 Keras 不同，PyTorch 没有像 `fit()` 或 `eval()` 这样执行循环的方法。相反，PyTorch 要求你编写自己的循环。在许多情况下，这实际上是一个优势，因为你可以控制训练过程中发生的事情。

事实上，第 123 页“生成学习——使用 DCGAN 生成 Fashion-MNIST 图像”中的参考设计展示了如何创建更复杂的训练循环。

在本节中，我们将探讨编写循环的常规方式，并讨论开发者自定义循环的常见方法。让我们回顾一些常用于训练、验证和测试循环的代码：

```python
for epoch in range(n_epochs):

    # Training
    for data in train_dataloader:
        input, targets = data
        optimizer.zero_grad()
        output = model(input)
        train_loss = criterion(output, targets)
        train_loss.backward()
        optimizer.step()

    # Validation
    with torch.no_grad():
        for input, targets in val_dataloader:
            output = model(input)
            val_loss = criterion(output, targets)

    # Testing
    with torch.no_grad():
        for input, targets in test_dataloader:
            output = model(input)
            test_loss = criterion(output, targets)
```

这段代码应该看起来很熟悉，因为我们在整本书中经常使用它。我们假设 `n_epochs`、`model`、`criterion`、`optimizer` 以及 `train_`、`val_` 和 `test_dataloader` 已经定义好了。对于每个 epoch，我们执行训练和验证循环。训练循环一次处理一个批次，将批次输入发送到模型中，并计算损失。然后我们执行反向传播来计算梯度，并执行优化器来更新模型的参数。

验证循环禁用梯度计算，并将验证数据一次一个批次地通过网络。测试循环将测试数据一次一个批次地通过模型，并计算测试数据的损失。

让我们为循环添加一些额外的功能。可能性是无穷无尽的，但这个示例将演示一些简单的任务，如打印信息、重新配置模型以及在训练过程中调整超参数。让我们逐步查看以下代码，看看这是如何完成的：

```python
for epoch in range(n_epochs):
    total_train_loss = 0.0 ①
    total_val_loss = 0.0 ①

    if (epoch == epoch//2):
        optimizer = optim.SGD(model.parameters(),
                             lr=0.001) ②

    # Training
    model.train() ③
    for data in train_dataloader:
        input, targets = data
        optimizer.zero_grad()
        output = model(input)
        train_loss = criterion(output, targets)
        train_loss.backward()
        optimizer.step()
        total_train_loss += train_loss ❶

    # Validation
    model.eval() ❸
    with torch.no_grad():
        for input, targets in val_dataloader:
            output = model(input)
            val_loss = criterion(output, targets)
            total_val_loss += val_loss ❶

    print("""Epoch: {}
        Train Loss: {}
        Val Loss {}""".format(
        epoch, total_train_loss,
        total_val_loss)) ❶

    # Testing
    model.eval()
    with torch.no_grad():
        for input, targets in test_dataloader:
            output = model(input)
            test_loss = criterion(output, targets)
```

- ❶ 打印 epoch、训练损失和验证损失的示例
- ❷ 重新配置模型的示例（最佳实践）
- ❸ 在训练过程中修改超参数的示例

在前面的代码中，我们添加了一些变量来跟踪运行中的训练和验证损失，并为每个 epoch 打印它们。接下来，我们使用 `train()` 或 `eval()` 方法分别将模型配置为训练或评估模式。这仅适用于模型的 `forward()` 函数在训练和评估时行为不同的情况。

例如，一些模型可能在训练期间使用 dropout，但在验证或测试期间不应应用 dropout。在这种情况下，我们可以通过在执行前调用 `model.train()` 或 `model.eval()` 来重新配置模型。

最后，我们在训练进行到一半时修改了优化器中的学习率。这使我们能够在开始时以更快的速率进行训练，同时在训练了一半的 epoch 后对参数更新进行微调。

这个示例简单地演示了如何自定义你的循环。训练、验证和测试循环可以更复杂，例如同时训练多个网络、使用多模态数据，或设计更复杂的网络甚至可以训练其他网络。PyTorch 提供了灵活性，可以为训练、验证和测试设计特殊和创新的流程。

> **提示**

PyTorch Lightning 是一个第三方 PyTorch 包，它为训练、验证和测试循环提供了样板模板。该包提供了一个框架，允许你创建自定义循环，而无需为每个模型实现重复输入样板代码。我们将在第 8 章讨论 PyTorch Lightning。你也可以在 PyTorch Lightning 网站上找到更多信息。

在本章中，你学习了如何为在 PyTorch 中开发深度学习模型创建自己的自定义组件。随着你的模型变得越来越复杂，你可能会发现训练模型所需的时间可能变得相当长——也许是几天甚至几周。在下一章中，你将看到如何使用 PyTorch 的内置功能来加速和优化你的训练过程，从而显著减少整体模型开发时间。

# 第 6 章

## PyTorch 加速与优化

在前面的章节中，你学习了如何使用 PyTorch 的内置功能，并通过为深度学习创建自己的自定义组件来扩展这些功能。这样做使你能够快速设计新的模型和算法来训练它们。

然而，在处理非常大的数据集或更复杂的模型时，在单个 CPU 或 GPU 上训练模型可能需要极长的时间——可能需要几天甚至几周才能获得初步结果。较长的训练时间可能会变得令人沮丧，特别是当你想使用不同的超参数配置进行许多实验时。

在本章中，我们将探讨使用 PyTorch 加速和优化模型开发的最新技术。首先，我们将研究使用张量处理单元（TPU）而不是 GPU 设备，并考虑使用 TPU 可以提高性能的情况。接下来，我将向你展示如何使用 PyTorch 的内置功能进行并行处理和分布式训练。这将为在多个 GPU 和多台机器上训练模型提供快速参考，以便在有更多硬件资源时快速扩展你的训练。在探索加速训练的方法之后，我们将研究如何使用高级技术（如超参数调整、量化和剪枝）来优化你的模型。

本章还将提供参考代码以方便入门，并引用我们使用过的关键包和库。一旦你创建了模型和训练循环，你可以返回本章获取有关如何加速和优化训练过程的提示。

让我们首先探讨如何在 TPU 上运行你的模型。

### 在 TPU 上运行 PyTorch

随着深度学习和 AI 的日益普及，公司正在开发定制的硬件芯片或 ASIC，旨在优化硬件中的模型性能。谷歌为其神经网络加速开发了自己的 ASIC，称为 TPU。由于 TPU 是为神经网络设计的，它没有 GPU 的一些缺点，GPU 是为图形处理设计的。谷歌的 TPU 现在可以作为 Google Cloud TPU 的一部分供你使用。你也可以在 TPU 上运行 Google Colab。

在前面的章节中，我向你展示了如何使用 GPU 测试和训练你的深度模型。如果以下条件适用于你的用例，你应该继续使用 CPU 和 GPU 进行训练：

- 你拥有小到中等规模的模型，且批次大小较小。
- 你的模型训练时间不长。
- 数据的输入和输出是你的主要瓶颈。
- 你的计算经常分支或主要按元素进行，或者你使用稀疏内存访问。
- 你需要使用高精度。双精度不适合 TPU。

另一方面，有几种原因可能促使你选择 TPU 而非 GPU 进行训练。TPU 在执行密集向量和矩阵计算方面速度极快，它们针对特定工作负载进行了优化。当你的用例满足以下条件时，应强烈考虑使用 TPU：

- 你的模型以矩阵计算为主。
- 你的模型训练时间较长。



你希望在TPU上运行整个训练循环的多次迭代。

在TPU上运行与在CPU或GPU上运行非常相似。让我们回顾一下如何在GPU上训练模型，参考以下代码：

```
device = torch.device("cuda" if torch.cuda.is_available() else "cpu") ❶

model.to(device) ❷
for epoch in range(n_epochs):
    for data in trainloader:
        input, labels = data
        input = input.to(device) ❸
        labels = labels.to(device) ❸
        optimizer.zero_grad()

        output = model(input)

        loss = criterion(input, labels)
        loss.backward()
        optimizer.step()
```

❶ 如果GPU可用，则将设备配置为GPU。

❷ 将模型发送到设备。

❸ 将输入和标签发送到GPU。

也就是说，我们将模型、输入和标签移动到GPU，其余工作由系统完成。在TPU上训练网络与在GPU上训练几乎相同，只是你需要使用`PyTorch/XLA`（加速线性代数）包，因为`PyTorch`目前不原生支持TPU。

让我们使用Google Colab在Cloud TPU上训练模型。打开一个新的Colab笔记本，从“运行时”菜单中选择“更改运行时类型”。然后从“硬件加速器”下拉菜单中选择TPU，如图6-1所示。Google Colab提供免费的Cloud TPU系统，包括一个远程CPU主机和四个TPU芯片，每个芯片有两个核心。

![图6-1. 在Google Colab中使用TPU](img/c0994f9ba0c2846e753d92f03dd1981c_173_0.png)

由于Colab默认未安装`PyTorch/XLA`，我们需要先使用以下命令安装它。这将安装最新的“nightly”版本，但你可以根据需要选择其他版本：

```
!curl 'https://raw.githubusercontent.com/pytorch' \
    '/xla/master/contrib/scripts/env-setup.py' \
    -o pytorch-xla-env-setup.py
!python pytorch-xla-env-setup.py --version "nightly"
```

> 这些命令旨在在笔记本中运行。省略“!”即可在命令行上运行。

安装`PyTorch/XLA`后，我们可以导入该包并将数据移动到TPU：

```
import torch_xla.core.xla_model as xm

device = xm.xla_device()
```

注意，这里我们没有使用`torch.cuda.is_available()`，因为它仅适用于GPU。遗憾的是，TPU没有`is_available()`方法。如果你的环境未配置TPU，将会收到错误。

设备设置完成后，其余代码完全相同：

```
model.to(device)
for epoch in range(n_epochs):
    for data in trainloader:
        input, labels = data
        input = input.to(device)
        labels = labels.to(device)
        optimizer.zero_grad()

        output = model(input)

        loss = criterion(input, labels)
        loss.backward()
        optimizer.step()

print(output.device) ①
# out: xla:1
```

① 如果Colab配置了TPU，你应该看到`xla:1`。

`PyTorch/XLA`是一个用于XLA操作的通用库，除了TPU外，可能还支持其他专用ASIC。有关`PyTorch/XLA`的更多信息，请访问[PyTorch/XLA GitHub仓库](https://github.com/pytorch/xla)。

在TPU上运行仍有许多限制，而GPU支持更为广泛。因此，大多数`PyTorch`开发者会先使用单个GPU对代码进行基准测试，然后探索使用单个TPU或多个GPU来加速代码。

我们已经在本书前面介绍了使用单个GPU。在下一节中，我将向你展示如何在具有多个GPU的机器上训练模型。

## 多GPU上的PyTorch（单机）

在加速训练和开发时，充分利用可用的硬件资源非常重要。如果你有一台本地机器或可以访问多个GPU的网络服务器，本节将向你展示如何充分利用系统上的GPU。此外，你可能希望通过在单个实例上使用云GPU来扩展GPU资源。这通常是考虑分布式训练方法之前的第一个扩展级别。

在多个GPU上运行代码通常称为*并行处理*。并行处理有两种方法：*数据并行处理*和*模型并行处理*。在数据并行处理中，数据批次在多个GPU之间分割，而每个GPU运行模型的副本。在模型并行处理中，模型在多个GPU之间分割，数据批次被流水线输入到每个部分。

数据并行处理在实践中更常用。模型并行处理通常保留用于模型无法在单个GPU上容纳的情况。我将在本节中向你展示如何执行这两种处理。

### 数据并行处理

图6-2说明了数据并行处理的工作原理。在此过程中，每个数据批次被分割成*N*部分（*N*是主机上可用的GPU数量）。*N*通常是2的幂。每个GPU持有模型的副本，并为批次的每个部分计算梯度和损失。在每次迭代结束时，梯度和损失被合并。这种方法适用于较大的批次大小和模型可以容纳在单个GPU上的用例。

数据并行处理可以在`PyTorch`中使用*单进程、多线程方法*或*多进程方法*实现。单进程、多线程方法只需要额外一行代码，但在许多情况下性能不佳。

![图6-2. 数据并行处理](img/c0994f9ba0c2846e753d92f03dd1981c_176_0.png)

遗憾的是，由于Python的全局解释器锁（GIL）在线程间的争用、每次迭代的模型复制以及分散输入和收集输出引入的额外开销，多线程性能较差。你可能想尝试这种方法，因为它非常简单，但在大多数情况下，你可能会使用多进程方法。

#### 使用`nn.DataParallel`的多线程方法

数据并行处理的多线程方法由`PyTorch`的`nn`模块原生支持。你只需在将模型发送到GPU之前，用`nn.DataParallel`包装模型，如以下代码所示。这里我们假设你已经实例化了模型：

```
if torch.cuda.device_count() > 1:
    print("This machine has",
          torch.cuda.device_count(),
          "GPUs available.")
    model = nn.DataParallel(model)

model.to("cuda")
```

首先，我们检查确保有多个GPU，然后使用`nn.DataParallel()`设置数据并行处理，再通过`to(device)`将模型发送到GPU。

这种多线程方法是在多个GPU上运行的最简单方式；然而，多进程方法通常性能更好，即使在单机上也是如此。此外，多进程方法也可用于跨多台机器运行，我们将在本章后面看到。

#### 使用DDP的多进程方法（推荐）

在多个GPU上训练模型最好使用多进程方法。`PyTorch`通过其`nn.parallel.DistributedDataProcessing`模块支持这一点。分布式数据处理（DDP）可用于单机上的多进程或多机上的多进程。我们将从单机开始。

你需要执行四个步骤来修改代码：

1. 使用`torch.distributed`初始化进程组。

2. 使用`torch.nn.to()`创建本地模型。

3. 使用`torch.nn.parallel`用DDP包装模型。

4. 使用`torch.multiprocessing`生成进程。

以下代码演示了如何将模型转换为DDP训练。我们将分步骤进行。首先，导入必要的库：

```
import torch
import torch.distributed as dist
import torch.multiprocessing as mp
import torch.nn as nn
import torch.optim as optim
from torch.nn.parallel \
    import DistributedDataParallel as DDP
```

注意，我们使用了三个新库——`torch.distributed`、`torch.multiprocessing`和`torch.nn.parallel`。以下代码向你展示如何创建分布式训练循环：

```
def dist_training_loop(rank,
                      world_size,
                      dataloader,
                      model,
```

### 模型并行处理

图6-3展示了模型并行处理的工作原理。在此过程中，模型被分割到同一台机器上的N个GPU上。如果我们按顺序处理数据批次，下一个GPU将始终等待前一个GPU完成，这违背了并行处理的目的。因此，我们需要对数据处理进行流水线化，以确保每个GPU在任何时刻都在运行。当我们对数据进行流水线化时，只有前N个批次是按顺序运行的，之后的每次运行都会激活所有GPU。

![](img/c0994f9ba0c2846e753d92f03dd1981c_180_0.png)

图6-3. 模型并行处理

实现模型并行处理不像数据并行处理那么简单，它需要你重写模型。你需要定义模型如何在多个GPU之间分割，以及数据在前向传播中如何进行流水线化。这通常通过为你的模型编写一个子类来实现，该子类针对特定数量的GPU实现了多GPU支持。

以下代码演示了AlexNet的双GPU实现：

```python
class TwoGPUAlexNet(AlexNet):
    def __init__(self):
        super(ModelParallelAlexNet, self).__init__(
            num_classes=num_classes,
            *args,
            **kwargs)
        self.features.to('cuda:0')
        self.avgpool.to('cuda:0')
        self.classifier.to('cuda:1')
        self.split_size = split_size

    def forward(self, x):
        splits = iter(x.split(self.split_size,
                              dim=0))
        s_next = next(splits)
        s_prev = self.seq1(s_next).to('cuda:1')
        ret = []

        for s_next in splits:
            s_prev = self.seq2(s_prev) ❶
            ret.append(self.fc(
                s_prev.view(s_prev.size(0), -1)))

            s_prev = self.seq1(s_next).to('cuda:1') ❷

        s_prev = self.seq2(s_prev)
        ret.append(self.fc(
            s_prev.view(s_prev.size(0), -1)))

        return torch.cat(ret)
```

- ❶ `s_prev`在`cuda:1`上运行。

- ❷ `s_next`在`cuda:0`上运行，可以与`s_prev`并发执行。

因为我们是从`AlexNet`类派生一个子类，所以我们继承了它的模型结构，因此无需创建自己的层。相反，我们需要在`__init__()`构造函数中描述模型的哪些部分放在GPU0上，哪些部分放在GPU1上。然后，我们需要在`forward()`方法中将数据流水线化通过每个GPU，以实现GPU流水线。当你训练模型时，你需要将标签放在最后一个GPU上，如以下代码所示：

```python
model = TwoGPUNet()
loss_fn = nn.MSELoss()
optimizer = optim.SGD(model.parameters(), lr=0.001)

for epochs in range(n_epochs):
    for input, labels in dataloader:
        input = input.to("cuda:0")
        labels = labels.to("cuda:1") ❶
        optimizer.zero_grad()
        outputs = model(input)
        loss_fn(outputs, labels).backward()
        optimizer.step()
```

- ❶ 将输入发送到GPU0，将标签发送到GPU1。

如你所见，训练循环需要更改一行代码，以确保标签位于最后一个GPU上，因为输出在计算损失之前将位于该GPU上。

数据并行处理和模型并行处理是利用多个GPU进行加速训练的两种有效范式。如果我们能将这两种方法结合起来，取得更好的效果，岂不是更好？让我们看看如何实现这种组合方法。

### 数据并行处理与模型并行处理的结合

你可以将数据并行处理与模型并行处理结合起来，以进一步提高性能。在这种情况下，你将使用DDP包装你的模型，以在多个进程之间分配数据批次。每个进程将使用多个GPU，你的模型将被分区到这些GPU中的每一个上。

我们只需要做两个改变：

1. 将我们的多GPU模型类更改为接受设备作为输入。

2. 在前向传播期间省略设置输出设备。DDP将确定输入和输出数据将放置在何处。

以下代码展示了如何修改多GPU模型：

```python
class Simple2GPUModel(nn.Module):
    def __init__(self, dev0, dev1):
        super(Simple2GPUModel,
              self).__init__()
        self.dev0 = dev0
        self.dev1 = dev1
        self.net1 = torch.nn.Linear(
            10, 10).to(dev0)
        self.relu = torch.nn.ReLU()
        self.net2 = torch.nn.Linear(
            10, 5).to(dev1)

    def forward(self, x):
        x = x.to(self.dev0)
        x = self.relu(self.net1(x))
        x = x.to(self.dev1)
        return self.net2(x)
```

在`__init__()`构造函数中，我们传入GPU设备对象`dev0`和`dev1`，并描述模型的哪些部分位于哪个GPU上。这允许我们在不同的进程上实例化新模型，每个进程都有两个GPU。`forward()`方法在模型中的适当位置将数据从一个GPU移动到下一个。

训练循环的更改如下所示：

```python
def model_parallel_training(rank, world_size):
    print(f"Running DDP with a model parallel")
    setup(rank, world_size)

    # set up mp_model and devices for this process
    dev0 = rank * 2
    dev1 = rank * 2 + 1
    mp_model = Simple2GPUModel(dev0, dev1)
    ddp_mp_model = DDP(mp_model) ①

    loss_fn = nn.MSELoss()
    optimizer = optim.SGD(
        ddp_mp_model.parameters(), lr=0.001)

    for epochs in range(n_epochs):
        for input, labels in dataloader:
            input = input.to(dev0),
            labels = labels.to(dev1) ②
            optimizer.zero_grad()
            outputs = ddp_mp_model(input) ③
            loss = loss_fn(outputs, labels)
            loss.backward()
            optimizer.step()

    cleanup()
```

- ① 将模型包装在DDP中。

- ② 将输入和标签移动到相应的设备ID。

- ③ 输出位于`dev1`上。



总结一下，当你在多个GPU上使用PyTorch时，有几种选择。你可以使用本节中的参考代码来实现数据并行、模型并行或组合并行处理，以加速你的模型训练和推理。到目前为止，我们只讨论了单台机器或云实例上的多个GPU。

在许多情况下，单台机器上跨多个GPU的并行处理可以将训练时间减少一半甚至更多——你只需升级GPU卡或使用更大的云GPU实例即可。然而，如果你正在训练非常复杂的模型或使用极其庞大的数据集，你可能需要使用多台机器或云实例来加快训练速度。

好消息是，多台机器上的`DDP`与单台机器上的`DDP`没有太大区别。下一节将展示如何实现这一点。

## 分布式训练（多台机器）

如果在单台机器上训练你的神经网络模型无法满足你的需求，并且你可以访问服务器集群，那么你可以使用PyTorch的分布式处理能力，将训练扩展到多台机器上。PyTorch的分布式子包`torch.distributed`提供了一套丰富的功能，以适应各种训练架构和硬件平台。

`torch.distributed`子包由三个组件组成：`DDP`、基于RPC的分布式训练（`RPC`）和集合通信（`c10d`）。我们在上一节中使用`DDP`在单台机器上运行多个进程，它最适合数据并行处理范式。`RPC`是为了支持更通用的训练架构而创建的，可用于数据并行处理范式之外的分布式架构。

`c10d`组件是一个通信库，用于在进程之间传输张量。`DDP`和`RPC`组件都使用`c10d`作为后端，PyTorch提供了一个`c10d` API，以便你可以在自定义分布式应用中使用它。

在本书中，我们将重点介绍使用`DDP`进行分布式训练。但是，如果你有更高级的用例，你可能需要使用`RPC`或`c10d`。你可以通过阅读[PyTorch文档](https://pytorch.org/docs/stable/distributed.html)来了解更多关于这些内容的信息。

对于使用`DDP`的分布式训练，我们将遵循与单台机器多进程相同的`DDP`流程。然而，在这种情况下，我们将在单独的机器或实例上运行每个进程。

要在多台机器上运行，我们使用一个指定配置的启动脚本来运行`DDP`。启动脚本包含在`torch.distributed`中，可以按照以下代码所示执行。假设你有两个节点，节点0和节点1。节点0是主节点，IP地址为`192.168.1.1`，空闲端口为`1234`。在节点0上，你将运行以下脚本：

```
>>> python -m torch.distributed.launch \
    --nproc_per_node=NUM_GPUS \
    --nnodes=2 \
    --node_rank=0 \
    --master_addr="192.168.1.1" \
    --master_port=1234 \
    TRAINING_SCRIPT.py (--arg1 --arg2 --arg3)
```

`node_rank`设置为节点0。

在节点1上，你将运行下一个脚本。请注意，此节点的rank为1：

```
>>> python -m torch.distributed.launch \
    --nproc_per_node=NUM_GPUS \
    --nnodes=2 \
    --node_rank=1 \
    --master_addr="192.168.1.1" \
    --master_port=1234 \
    TRAINING_SCRIPT.py (--arg1 --arg2 --arg3)
```

`node_rank`设置为节点1。

如果你想探索此脚本中的可选参数，请运行以下命令：

```
>>> python -m torch.distributed.launch --help
```

请记住，如果你不使用`DDP`范式，你应该考虑为你的用例使用`RPC`或`c10d` API。并行处理和分布式训练可以显著提高模型性能并缩短开发时间。在下一节中，我们将考虑通过实施优化模型本身的技术来提高神经网络性能的其他方法。

## 模型优化

模型优化是一个高级主题，侧重于神经网络模型的底层实现及其训练方式。随着该领域研究的不断发展，PyTorch增加了各种模型优化功能。在本节中，我们将探讨三个优化领域——超参数调优、量化和剪枝——并为你提供可在自己设计中使用的参考代码。

### 超参数调优

深度学习模型开发通常涉及选择许多用于设计模型及其训练方式的变量。这些变量被称为*超参数*，可以包括架构变化，如层数、层深度和内核大小，以及可选阶段，如池化或批归一化。超参数也可能包括损失函数或优化参数的变体，例如学习率或权重衰减率。

在本节中，我将向你展示如何使用一个名为Ray Tune的包来管理你的超参数优化。研究人员通常手动测试一小部分超参数。然而，Ray Tune允许你配置超参数并确定哪些设置最适合性能。

Ray Tune支持最先进的超参数搜索算法和分布式训练。它不断更新新功能。让我们看看如何使用Ray Tune进行超参数调优。

还记得我们在第3章中为图像分类训练的LeNet5模型吗？让我们尝试不同的模型配置和训练参数，看看是否可以使用超参数调优来改进我们的模型。

为了使用Ray Tune，我们需要对模型进行以下更改：

1. 定义我们的超参数及其搜索空间。
2. 编写一个函数来包装我们的训练循环。
3. 运行Ray Tune超参数调优。

让我们重新定义模型，以便我们可以配置全连接层中的节点数，如以下代码所示：

```
import torch.nn as nn
import torch.nn.functional as F

class Net(nn.Module):
    def __init__(self, nodes_1=120, nodes_2=84):
        super(Net, self).__init__()
        self.conv1 = nn.Conv2d(3, 6, 5)
        self.pool = nn.MaxPool2d(2, 2)
        self.conv2 = nn.Conv2d(6, 16, 5)
        self.fc1 = nn.Linear(16 * 5 * 5, nodes_1)
        self.fc2 = nn.Linear(nodes_1, nodes_2)
        self.fc3 = nn.Linear(nodes_2, 10)

    def forward(self, x):
        x = self.pool(F.relu(self.conv1(x)))
        x = self.pool(F.relu(self.conv2(x)))
        x = x.view(-1, 16 * 5 * 5)
        x = F.relu(self.fc1(x))
        x = F.relu(self.fc2(x))
        x = self.fc3(x)
        return x
```

1. 配置`fc1`中的节点。
2. 配置`fc2`中的节点。

到目前为止，我们有两个超参数：`nodes_1`和`nodes_2`。让我们再定义两个超参数：`lr`和`batch_size`，这样我们就可以改变训练中使用的学习率和批大小。

在以下代码中，我们导入`ray`包并定义超参数配置：

```
from ray import tune
import numpy as np

config = {
    "nodes_1": tune.sample_from(
        lambda _: 2 ** np.random.randint(2, 9)),
    "nodes_2": tune.sample_from(
        lambda _: 2 ** np.random.randint(2, 9)),
    "lr": tune.loguniform(1e-4, 1e-1),
    "batch_size": tune.choice([2, 4, 8, 16])
}
```

在每次运行期间，这些参数的值是从指定的搜索空间中选择的。你可以使用`tune.sample_from()`方法和lambda函数来定义搜索空间，也可以使用内置的采样函数。在这种情况下，`layer_1`和`layer_2`分别使用`sample_from()`设置为2到9之间的随机值。

`lr`和`batch_size`使用内置函数，其中`lr`随机选择为`1e-4`到`1e-1`之间的双精度数，采用均匀分布；`batch_size`随机选择为2、4、8或16。

接下来，我们需要用一个函数包装我们的训练循环，该函数接受配置字典作为输入。这个训练循环函数将由Ray Tune调用。

在编写训练循环之前，让我们定义一个加载CIFAR-10数据的函数，这样我们就可以重用数据在训练期间位于同一目录下。以下代码与我们在第3章中使用的数据加载代码类似：

```python
import torch
import torchvision
from torchvision import transforms

def load_data(data_dir="./data"):
    train_transforms = transforms.Compose([
        transforms.RandomCrop(32, padding=4),
        transforms.RandomHorizontalFlip(),
        transforms.ToTensor(),
        transforms.Normalize(
            (0.4914, 0.4822, 0.4465),
            (0.2023, 0.1994, 0.2010))])

    test_transforms = transforms.Compose([
        transforms.ToTensor(),
        transforms.Normalize(
            (0.4914, 0.4822, 0.4465),
            (0.2023, 0.1994, 0.2010))])

    trainset = torchvision.datasets.CIFAR10(
        root=data_dir, train=True,
        download=True, transform=train_transforms)

    testset = torchvision.datasets.CIFAR10(
        root=data_dir, train=False,
        download=True, transform=test_transforms)

    return trainset, testset
```

现在我们可以将训练循环封装到一个函数`train_model()`中，如下所示。这是一大段代码；不过，你应该会感到熟悉：

```python
from torch import optim
from torch import nn
from torch.utils.data import random_split

def train_model(config):
    device = torch.device("cuda") if \
        torch.cuda.is_available() else "cpu"

    model = Net(config['nodes_1'],
        config['nodes_2']).to(device=device)

    criterion = nn.CrossEntropyLoss()
    optimizer = optim.SGD(model.parameters(),
        lr=config['lr'],
        momentum=0.9)

    trainset, testset = load_data()

    test_abs = int(len(trainset) * 0.8)
    train_subset, val_subset = random_split(
        trainset,
        [test_abs, len(trainset) - test_abs])

    trainloader = torch.utils.data.DataLoader(
        train_subset,
        batch_size=int(config["batch_size"]),
        shuffle=True)

    valloader = torch.utils.data.DataLoader(
        val_subset,
        batch_size=int(config["batch_size"]),
        shuffle=True)

    for epoch in range(10):
        train_loss = 0.0
        epoch_steps = 0
        for data in trainloader:
            inputs, labels = data
            inputs = inputs.to(device)
            labels = labels.to(device)

            optimizer.zero_grad()

            outputs = model(inputs)
            loss = criterion(outputs, labels)
            loss.backward()
            optimizer.step()
            train_loss += loss.item()

        val_loss = 0.0
        total = 0
        correct = 0
        for data in valloader:
            with torch.no_grad():
                inputs, labels = data
                inputs = inputs.to(device)
                labels = labels.to(device)

                outputs = model(inputs)
                _, predicted = torch.max(
                    outputs.data, 1)
                total += labels.size(0)
                correct += \
                    (predicted == labels).sum().item()

                loss = criterion(outputs, labels)
                val_loss += loss.cpu().numpy()

        print(f'epoch: {epoch} ',
              f'train_loss: ',
              f'{train_loss/len(trainloader)}',
              f'val_loss: ',
              f'{val_loss/len(valloader)}',
              f'val_acc: {correct/total}')
        tune.report(loss=(val_loss / len(valloader)),
                    accuracy=correct / total)
```

1. 使模型层可配置。
2. 使学习率可配置。
3. 使批处理大小可配置。

接下来我们想运行Ray Tune，但首先需要确定要使用的调度器和报告器。调度器决定了Ray Tune如何搜索和选择超参数，而报告器则指定了我们希望如何查看结果。让我们在以下代码中设置它们：

```python
from ray.tune import CLIReporter
from ray.tune.schedulers import ASHAScheduler

scheduler = ASHAScheduler(
    metric="loss",
    mode="min",
    max_t=10,
    grace_period=1,
    reduction_factor=2)

reporter = CLIReporter(
    metric_columns=["loss",
                    "accuracy",
                    "training_iteration"])
```

对于调度器，我们将使用异步连续减半算法进行超参数搜索，并指示其最小化损失。对于报告器，我们将配置一个CLI报告器，以便在每次运行时在CLI上报告损失、准确率、训练迭代次数和选定的超参数。

最后，我们可以使用`run()`方法运行Ray Tune，如下所示：

```python
from functools import partial

result = tune.run(
    partial(train_model),
    resources_per_trial={"cpu": 2, "gpu": 1},
    config=config,
    num_samples=10,
    scheduler=scheduler,
    progress_reporter=reporter)
```

我们配置资源并指定配置。我们传入配置字典，指定样本数或运行次数，并传入调度器和报告器函数。

Ray Tune将报告结果。`get_best_trial()`方法返回一个包含最佳试验信息的对象。我们可以打印出产生最佳结果的超参数设置，如下所示：



```python
best_trial = result.get_best_trial(
    "loss", "min", "last")
print("Best trial config: {}".format(
    best_trial.config))
print("Best trial final validation loss:",
    "{}".format(
        best_trial.last_result["loss"]))
print("Best trial final validation accuracy:",
    "{}".format(
        best_trial.last_result["accuracy"]))
```

你可能会发现Ray Tune API的其他功能很有用。表6-1列出了`tune.schedulers`中可用的调度器。

**表6-1. Ray Tune调度器**

| 调度方法 | 描述 |
|---|---|
| ASHA | 运行异步连续减半算法的调度器 |
| HyperBand | 运行HyperBand早停算法的调度器 |
| Median Stopping Rule | 基于中位数停止规则的调度器，如“Google Vizier: A Service for Black-Box Optimization”中所述。 |
| Population Based Training | 基于基于种群训练算法的调度器 |
| Population Based Training Replay | 重放基于种群训练运行的调度器 |
| BOHB | 使用贝叶斯优化和HyperBand的调度器 |
| FIFOScheduler | 简单的调度器，仅按提交顺序运行试验 |
| TrialScheduler | 基于试验的调度器 |
| Shim Instantiation | 基于提供字符串的调度器 |

更多信息可以在Ray Tune文档中找到。如你所见，Ray Tune具有一系列丰富的功能，但还有其他支持PyTorch的超参数包。这些包括Allegro Trains和Optuna。

超参数调整可以通过找到最有效的设置来显著提高神经网络模型的性能。接下来，我们将探索另一种优化模型的技术：量化。

### 量化

神经网络以计算图的形式实现，其计算通常使用32位（在某些情况下为64位）浮点数。然而，我们可以通过应用量化，使我们的计算能够使用较低精度的数字，同时仍能获得可比的结果。

量化是指使用较低精度数据进行计算和访问内存的技术。这些技术可以减小模型大小，减少内存带宽，并由于节省内存带宽和使用int8算术进行更快计算而实现更快的推理。

一种快速的量化方法是将所有计算精度减半。让我们再次考虑我们的LeNet5模型示例，如下所示：

```python
import torch
from torch import nn
import torch.nn.functional as F

class LeNet5(nn.Module):
    def __init__(self):
        super(LeNet5, self).__init__()
        self.conv1 = nn.Conv2d(3, 6, 5)
        self.conv2 = nn.Conv2d(6, 16, 5)
        self.fc1 = nn.Linear(16 * 5 * 5, 120)
        self.fc2 = nn.Linear(120, 84)
        self.fc3 = nn.Linear(84, 10)

    def forward(self, x):
        x = F.max_pool2d(
            F.relu(self.conv1(x)), (2, 2))
        x = F.max_pool2d(
            F.relu(self.conv2(x)), 2)
        x = x.view(-1,
                   int(x.nelement() / x.shape[0]))
        x = F.relu(self.fc1(x))
        x = F.relu(self.fc2(x))
        x = self.fc3(x)
        return x

model = LeNet5()
```

默认情况下，所有计算和内存都以`float32`实现。我们可以使用以下代码检查模型参数的数据类型：

```python
for n, p in model.named_parameters():
    print(n, ": ", p.dtype)
```

**输出：**

- `conv1.weight` : `torch.float32`
- `conv1.bias` : `torch.float32`
- `conv2.weight` : `torch.float32`
- `conv2.bias` : `torch.float32`
- `fc1.weight` : `torch.float32`
- `fc1.bias` : `torch.float32`
- `fc2.weight` : `torch.float32`
- `fc2.bias` : `torch.float32`
- `fc3.weight` : `torch.float32`
- `fc3.bias` : `torch.float32`

正如预期，我们的数据类型是`float32`。然而，我们可以使用`half()`方法，仅用一行代码将模型降低到半精度：

```python
model = model.half()

for n, p in model.named_parameters():
    print(n, ": ", p.dtype)
```

**输出：**

- `conv1.weight` : `torch.float16`
- `conv1.bias` : `torch.float16`
- `conv2.weight` : `torch.float16`
- `conv2.bias` : `torch.float16`
- `fc1.weight` : `torch.float16`
- `fc1.bias` : `torch.float16`
- `fc2.weight` : `torch.float16`
- `fc2.bias` : `torch.float16`
- `fc3.weight` : `torch.float16`
- `fc3.bias` : `torch.float16`

现在我们的计算和内存值都是`float16`。使用`half()`通常是量化模型的一种快速简便的方法。值得尝试一下，看看性能是否满足你的用例需求。

然而，在许多情况下，我们不想以相同的方式量化所有计算，并且可能需要量化到`float16`以外的值。对于这些其他情况，PyTorch提供了三种额外的量化模式：动态量化、训练后静态量化和量化感知训练（QAT）。

动态量化用于当吞吐量受限于权重的计算或内存带宽时。这通常适用于LSTM、RNN、双向Transformer编码器表示（BERT）或Transformer网络。静态量化用于当吞吐量受限于激活值的内存带宽时，通常适用于CNN。QAT用于当静态量化无法满足精度要求时。

让我们为每种类型提供一些参考代码。所有类型都将权重转换为`int8`。它们在处理激活值和内存访问方面有所不同。

*动态量化*是最简单的类型。它将激活值动态转换为`int8`。计算使用高效的`int8`值，但激活值以浮点格式读写到内存中。

以下代码展示了如何使用动态量化来量化模型：

```python
import torch.quantization

quantized_model = torch.quantization.quantize_dynamic(
    model,
    {torch.nn.Linear},
    dtype=torch.qint8)
```

我们只需要传入模型并指定量化层和量化级别。

**警告**

量化取决于用于运行量化模型的后端。目前，量化算子仅在以下后端支持CPU推理：x86（`fbgemm`）和ARM（`qnnpack`）。然而，量化感知训练在全浮点下进行，可以在GPU或CPU上运行。

训练后静态量化可以通过观察训练期间不同激活值的分布，并决定在推理时如何量化这些激活值，来进一步降低延迟。这种量化允许我们在操作之间传递量化值，而无需在内存中来回转换浮点数和整数：

```python
static_quant_model = LeNet5()
static_quant_model.qconfig = torch.quantization.get_default_qconfig('fbgemm')

torch.quantization.prepare(
    static_quant_model, inplace=True)
torch.quantization.convert(
    static_quant_model, inplace=True)
```

训练后静态量化需要在使用前进行配置和训练以进行准备。我们配置后端使用x86（`fbgemm`），并调用`torch.quantization.prepare`来插入观察器以校准模型并收集统计数据。然后我们将模型转换为量化版本。

量化感知训练通常能获得最佳精度。在这种情况下，所有权重和激活值在训练的前向和反向传播过程中都会被“伪量化”。浮点值被四舍五入到`int8`等价值，但计算仍然在浮点下进行。也就是说，权重调整是在“意识到”它们将在训练期间被量化的前提下进行的。以下代码展示了如何使用QAT量化模型：

```python
qat_model = LeNet5()
qat_model.qconfig = torch.quantization.get_default_qat_qconfig('fbgemm')

torch.quantization.prepare_qat(
    qat_model, inplace=True)
torch.quantization.convert(
    qat_model, inplace=True)
```

同样，我们需要配置后端并准备模型，然后调用`convert()`来量化模型。

PyTorch的量化能力正在持续演进，目前处于测试阶段。有关如何使用量化包的最新信息，请参阅[PyTorch文档](https://pytorch.org/docs/stable/quantization.html)。

### 剪枝

现代深度学习模型可能有数百万个参数，部署起来可能很困难。然而，模型是过参数化的，通常可以在不影响精度或模型性能的情况下减少参数数量。*剪枝*是一种在对性能影响最小的情况下减少模型参数数量的技术。这允许你以更少的内存、更低的功耗和更少的硬件资源来部署模型。

#### 剪枝模型示例

剪枝可以应用于`nn.module`。由于`nn.module`可能由单个层、多个层或整个模型组成，因此剪枝可以应用于单个层、多个层或整个模型本身。让我们考虑我们的LeNet5模型示例：

```python
from torch import nn
import torch.nn.functional as F

class LeNet5(nn.Module):
    def __init__(self):
        super(LeNet5, self).__init__()
        self.conv1 = nn.Conv2d(3, 6, 5)
        self.conv2 = nn.Conv2d(6, 16, 5)
        self.fc1 = nn.Linear(16 * 5 * 5, 120)
        self.fc2 = nn.Linear(120, 84)
        self.fc3 = nn.Linear(84, 10)

    def forward(self, x):
        x = F.max_pool2d(
            F.relu(self.conv1(x)), (2, 2))
        x = F.max_pool2d(
            F.relu(self.conv2(x)), 2)
        x = x.view(-1,
                   int(x.nelement() / x.shape[0]))
        x = F.relu(self.fc1(x))
        x = F.relu(self.fc2(x))
        x = self.fc3(x)
        return x
```

我们的LeNet5模型有五个子模块——`conv1`、`conv2`、`fc1`、`fc2`和`fc3`。模型参数由其权重和偏置组成，可以使用`named_parameters()`方法显示。让我们看看`conv1`层的参数：

```python
device = torch.device("cuda" if
    torch.cuda.is_available() else "cpu")
model = LeNet5().to(device)

print(list(model.conv1.named_parameters()))
```

**输出：**

- `[('weight', Parameter containing:`
  `tensor([[[[0.0560, 0.0066, ..., 0.0183, 0.0783]]]],`
  `device='cuda:0',`
  `requires_grad=True)),`
  `('bias', Parameter containing:`
  `tensor([0.0754, -0.0356, ..., -0.0111, 0.0984],`
  `device='cuda:0',`
  `requires_grad=True))]`

#### 局部和全局剪枝

局部剪枝是指我们只剪枝模型的特定部分。使用这种技术，我们可以对单个层或模块应用局部剪枝。只需调用你的剪枝方法，传入层，并设置其选项，如以下代码所示：

```python
import torch.nn.utils.prune as prune

prune.random_unstructured(model.conv1,
                         name="weight",
                         amount=0.25)
```

此示例对模型中`conv1`层名为`weight`的参数应用随机非结构化剪枝。这仅剪枝权重参数。我们也可以使用以下代码剪枝偏置参数：

```python
prune.random_unstructured(model.conv1,
                        name="bias",
                        amount=0.25)
```

剪枝可以迭代应用，因此你可以使用其他剪枝方法在不同维度上进一步剪枝相同的参数。

你可以对模块和参数进行不同的剪枝。例如，你可能想按模块或层类型进行剪枝，并对卷积层和线性层应用不同的剪枝。以下代码说明了一种方法：

```python
model = LeNet5().to(device)

for name, module in model.named_modules():
    if isinstance(module, torch.nn.Conv2d):
        prune.random_unstructured(module,
                                name='weight',
                                amount=0.3) ①
    elif isinstance(module, torch.nn.Linear):
        prune.random_unstructured(module,
                                name='weight',
                                amount=0.5) ②
```

- ① 将所有2D卷积层剪枝30%。
- ② 将所有线性层剪枝50%。

剪枝API的另一个用途是应用*全局剪枝*，即我们对整个模型应用剪枝方法。例如，我们可以全局剪枝模型25%的参数，这可能会导致每层的剪枝率不同。以下代码说明了应用全局剪枝的一种方法：

```python
model = LeNet5().to(device)

parameters_to_prune = (
    (model.conv1, 'weight'),
```

#### 剪枝 API

PyTorch 在其 `torch.nn.utils.prune` 模块中提供了内置的剪枝支持。表 6-2 列出了剪枝 API 中可用的函数。

**表 6-2. 剪枝函数**

| 函数 | 描述 |
| :--- | :--- |
| `is_pruned(module)` | 检查模块是否已被剪枝 |
| `remove(module, name)` | 从模块中移除剪枝重参数化，并从 forward hook 中移除剪枝方法 |
| `custom_from_mask(module, name, mask)` | 通过应用 `mask` 中预计算的掩码，剪枝模块中名为 `name` 的参数对应的张量 |
| `global_unstructured(params, pruning_method)` | 通过应用指定的 `pruning_method`，全局剪枝 `params` 中所有参数对应的张量 |
| `ln_structured(module, name, amount, n, dim)` | 通过沿指定 `dim` 移除具有最低 Ln-norm 的指定数量（当前未剪枝的）通道，剪枝模块中名为 `name` 的参数对应的张量 |
| `random_structured(module, name, amount, dim)` | 通过沿指定 `dim` 随机移除指定数量（当前未剪枝的）通道，剪枝模块中名为 `name` 的参数对应的张量 |



| `l1_unstructured(module, name, amount)` | 通过移除具有最低 L1-norm 的指定数量（当前未剪枝的）单元，剪枝模块中名为 `name` 的参数对应的张量 |

| `random_unstructured(module, name, amount)` | 通过随机移除指定数量（当前未剪枝的）单元，剪枝模块中名为 `name` 的参数对应的张量 |

### 自定义剪枝方法

如果找不到适合您需求的剪枝方法，您可以创建自己的剪枝方法。为此，需要从 `torch.nn.utils.prune` 中提供的 `BasePruningMethod` 类创建一个子类。在大多数情况下，您可以保留 `call()`、`apply_mask()`、`apply()`、`prune()` 和 `remove()` 方法不变。但是，您需要编写自己的 `__init__()` 构造函数和 `compute_mask()` 方法，以描述您的剪枝方法如何计算掩码。此外，您需要指定剪枝类型（结构化、非结构化或全局）。以下代码展示了一个示例：

```python
class MyPruningMethod(prune.BasePruningMethod):
    PRUNING_TYPE = 'unstructured'

    def compute_mask(self, t, default_mask):
        mask = default_mask.clone()
        mask.view(-1)[::2] = 0
        return mask

def my_unstructured(module, name):
    MyPruningMethod.apply(module, name)
    return module
```

首先我们定义类。此示例剪枝每隔一个参数，如 `compute_mask()` 中的代码所定义。`PRUNING_TYPE` 用于将剪枝类型配置为非结构化。然后我们包含并应用一个实例化该方法的函数。您可以通过以下方式将此剪枝应用于您的模型：

```python
model = LeNet5().to(device)
my_unstructured(model.fc1, name='bias')
```

现在您已经创建了自己的自定义剪枝方法，并可以将其局部或全局应用。

本章向您展示了如何使用 PyTorch 加速训练和优化模型。下一步是将您的模型和创新部署到实际应用中。在下一章中，您将学习如何将模型部署到云端以及移动和边缘设备，并且我将提供一些参考代码来构建快速应用程序以展示您的设计。

## 第 7 章

### 将 PyTorch 部署到生产环境

到目前为止，本书的大部分内容都集中在模型设计和训练上。前面的章节向您展示了如何使用 PyTorch 的内置功能来设计模型并创建自定义神经网络模块、损失函数、优化器和其他算法。在上一章中，我们探讨了如何使用分布式训练和模型优化来加速模型训练时间并最小化运行模型所需的资源。

至此，您已拥有创建一些训练良好、前沿的神经网络模型所需的一切——但不要让您的创新孤立存在。现在是时候通过应用程序将您的模型部署到实际应用中了。

过去，从研究到生产是一项具有挑战性的任务，需要一个软件工程师团队将 PyTorch 模型迁移到一个框架中，并将其集成到（通常是非 Python 的）生产环境中。如今， PyTorch 包含内置工具和外部库，以支持快速部署到各种生产环境。

在本章中，我们将重点介绍部署模型用于推理，而非训练，并将探讨如何将训练好的 PyTorch 模型部署到各种应用程序中。首先，我将描述 PyTorch 中可用于部署的各种内置功能和工具。像 TorchServe 和 TorchScript 这样的工具可以让您轻松地将 PyTorch 模型部署到云端以及移动或边缘设备。

根据应用程序和环境，您可能有多种部署选择，每种选择都有其自身的权衡。我将向您展示如何在多个云和边缘环境中部署 PyTorch 模型的示例。您将学习如何部署到用于开发和大规模生产的 Web 服务器、iOS 和 Android 移动设备，以及基于 ARM 处理器、GPU 和现场可编程门阵列（FPGA）硬件的物联网（IoT）设备。

本章还将提供参考代码，包括我们使用的关键 API 和库的引用，以便于入门。当您需要部署模型时，可以参考本章作为快速参考，以便在云或移动环境中展示您的应用程序。

让我们首先回顾 PyTorch 提供的用于协助您部署模型的资源。

#### PyTorch 部署工具和库

PyTorch 包含内置工具和功能，以方便将模型部署到生产环境和边缘设备。在本节中，我们将探讨这些工具，并在本章的其余部分将其应用于各种环境。

PyTorch 的部署功能包括其原生的 Python API，以及 TorchServe、TorchScript、ONNX 和移动库。由于 PyTorch 的原生 API 基于 Python，因此 PyTorch 模型可以在任何支持 Python 的环境中直接部署。

表 7-1 总结了可用于部署的各种资源，并指出了如何适当地使用每种资源。

**表 7-1. 用于部署的 PyTorch 资源**

| 资源 | 用途 |
|---|---|
| Python API | 执行快速原型设计、训练和实验；编程 Python 运行时。 |
| TorchScript | 提高性能和可移植性（例如，在 C++ 中加载和运行模型）；编程非 Python 运行时或满足严格的延迟和性能要求。 |
| TorchServe | 一个快速的生产环境工具，具有模型存储、A/B 测试、监控和 RESTful API。 |
| ONNX | 部署到具有 ONNX 运行时或 FPGA 设备的系统。 |
| 移动库 | 部署到 iOS 和 Android 设备。 |

以下各节为每种部署资源提供了参考和一些示例代码。在每种情况下，我们将使用相同的示例模型，如下所述。

##### 通用示例模型

对于每种部署资源示例和应用程序，以及本章提供的参考代码，我们将使用相同的模型。在我们的示例中，我们将部署一个使用在 ImageNet 数据上预训练的 VGG16 模型的图像分类器。这样，每个部分都可以专注于所使用的部署方法，而不是模型本身。对于每种方法，您都可以用自己的模型替换 VGG16 模型，并遵循相同的工作流程来使用您自己的设计获得结果。

以下代码实例化了本章中使用的模型：

```python
from torchvision.models import vgg16

model = vgg16(pretrained=True)
```

我们之前已经使用过VGG16模型。为了让你了解该模型的复杂度，让我们用以下代码打印出可训练参数的数量：

```python
import numpy as np

model_parameters = filter(lambda p:
    p.requires_grad, model.parameters())

params = sum([np.prod(p.size()) for
    p in model_parameters])
print(params)

# out: 138357544
```

VGG16模型拥有138,357,544个可训练参数。在我们探讨每种方法时，请记住这个复杂度水平下的性能表现。你可以将其作为比较模型复杂度时的一个粗略基准。

实例化VGG16模型后，将其部署到Python应用程序中所需的工作量很小。事实上，我们在前面章节测试模型时已经这样做了。在深入探讨其他方法之前，让我们再回顾一下这个过程。

#### Python API

Python API并非新资源。它就是我们在整本书中一直在使用的那个。我在这里提及它，是为了指出你可以部署PyTorch模型而无需对代码进行任何更改。在这种情况下，你只需在任何Python应用程序中，使用所需的输入以评估模式调用你的模型即可，如下所示：

```python
import torch

if __name__ == "__main__":
    model = MyModel()
    model.load_state_dict(torch.load(PATH))
    model.eval()
    outputs = model(inputs)
    print(outputs)
```

这段代码加载模型，传入输入，并打印输出。这是一个简单的独立Python应用程序。本章稍后，你将看到如何使用RESTful API和Flask将模型部署到Python Web服务器。使用Flask Web服务器，你可以快速构建一个浏览器应用程序来展示模型的能力。

由于性能较慢且缺乏真正的多线程，Python并不总是在生产环境中使用。如果你的生产环境使用其他语言（例如C++、Java、Rust或Go），你可以将模型转换为TorchScript代码。

#### TorchScript

TorchScript是一种序列化和优化PyTorch模型代码的方式，使得你的PyTorch模型可以保存并在非Python运行时环境中执行，无需依赖Python。TorchScript通常用于在C++中以及任何支持C++绑定的语言中运行PyTorch模型。

TorchScript以一种可被TorchScript编译器理解、编译和序列化的格式来表示PyTorch模型。TorchScript编译器会创建一个序列化、优化的模型版本，可用于C++应用程序。要在C++中加载你的TorchScript模型，你需要使用名为*LibTorch*的PyTorch C++ API库。

有两种方法可以将你的PyTorch模型转换为TorchScript。第一种称为*追踪*，这是一个你传入一个示例输入并用一行代码执行转换的过程。它在大多数情况下使用。第二种称为*脚本化*，当你的模型具有更复杂的控制代码时使用。例如，如果你的模型有依赖于输入本身的条件if语句，你将需要使用脚本化。让我们看看每种情况的一些参考代码。

由于我们的VGG16示例模型没有任何控制流，我们可以使用追踪将模型转换为TorchScript，如下所示：

```python
import torch

model = vgg16(pretrained=True)
example_input = torch.rand(1, 3, 224, 224)
torchscript_model = torch.jit.trace(model,
                                    example_input)
torchscript_model.save("traced_vgg16_model.pt")
```

这段代码创建了一个Python可调用模型`torchscript_model`，可以使用普通的PyTorch方法（如`output = torchscript_model(inputs)`）进行评估。一旦我们保存了模型，就可以在C++应用程序中使用它。

> **注意**
> 在PyTorch中评估模型的“普通”方法通常被称为即时模式，因为它是开发过程中评估模型最快的方式。

如果我们的模型使用了控制流，我们将需要使用注解方法将其转换为TorchScript。让我们考虑以下模型：

```python
import torch.nn as nn

class ControlFlowModel(nn.Module):
    def __init__(self, N):
        super(ControlFlowModel, self).__init__()
        self.fc = nn.Linear(N,100)

    def forward(self, input):
        if input.sum() > 0:
            output = input
        else:
            output = -input
        return output

model = ControlFlowModel(10)
```

```python
torchscript_model = torch.jit.script(model)
torchscript_model.save("scripted_vgg16_model.pt")
```

在这个例子中，ControlFlowModel的输出和权重取决于输入值。在这种情况下，我们需要使用`torch.jit.script()`，然后我们就可以像使用追踪一样将模型保存为TorchScript。

现在我们可以在C++应用程序中使用我们的模型了，如下所示的C++代码：

```cpp
#include <torch/script.h>
#include <iostream>
#include <memory>

int main(int argc, const char* argv[]) {
    if (argc != 2) {
        std::cerr << "usage: example-app <path-to-exported-script-module>\n";
        return -1;
    }

    torch::jit::script::Module model;
    model = torch::jit::load(argv[1]);

    std::vector<torch::jit::IValue> inputs;
    inputs.push_back(torch::ones({1, 3, 224, 224}));

    at::Tensor output = model.forward(inputs).toTensor();
    std::cout << output.slice(/*dim=*/1, /*start=*/0, /*end=*/5) << '\n';
}
```

我们将TorchScript模块的文件名传给程序，并使用`torch::jit::load()`加载模型。然后我们创建一个示例输入向量，将其传入TorchScript模型，将输出转换为张量，并打印到标准输出。

TorchScript API提供了额外的函数来支持将模型转换为TorchScript。表7-2列出了支持的函数。

**表7-2. TorchScript API函数**

| 函数 | 描述 |
| :--- | :--- |
| `script(obj[, optimize, _frames_up, _rcb])` | 检查源代码，使用TorchScript编译器将其编译为TorchScript代码，并返回一个ScriptModule或Script Function |
| `trace(func, example_inputs[, optimize, ...])` | 追踪一个函数，并返回一个可执行的或ScriptFunction，该函数将使用即时编译进行优化 |
| `script_if_tracing(fn)` | 在追踪期间首次调用时编译fn |
| `trace_module(mod, inputs[, optimize, ...])` | 追踪一个模块，并返回一个可执行的ScriptModule，该模块将使用即时编译进行优化 |
| `fork(func, *args, **kwargs)` | 创建一个执行Func的异步任务，并返回一个指向该执行结果值的引用 |
| `wait(future)` | 强制完成一个`torch.jit.Future[T]`异步任务，并返回任务的结果 |
| `ScriptModule()` | 将脚本包装成一个C++ `torch::jit::Module` |
| `ScriptFunction()` | 与ScriptModule()工作方式相同，但表示单个函数，没有任何属性或参数 |
| `freeze(mod[, preserved_attrs])` | 克隆一个ScriptModule，并尝试将克隆模块的子模块、参数和属性内联为TorchScript IR图中的常量 |
| `save(m, f[, _extra_files])` | 保存模块的离线版本，以便在单独的进程中使用 |
| `load(f[, map_location, _extra_files])` | 加载之前使用`torch.jit.save()`保存的ScriptModule或ScriptFunction |
| `ignore([drop])` | 向编译器指示某个函数或方法应被忽略并保留为Python函数 |
| `unused(fn)` | 向编译器指示某个函数或方法应被忽略并替换为引发异常 |
| `isinstance(obj, target_type)` | 为TorchScript中的容器类型细化提供支持 |

在本节中，我们使用TorchScript来提高模型在C++应用程序或绑定到C++的语言中使用时的性能。然而，大规模部署PyTorch模型需要额外的能力，例如打包模型、配置运行时环境、暴露API端点、日志记录和监控，以及管理多个模型版本。幸运的是，PyTorch提供了一个名为TorchServe的工具来促进这些任务，并快速部署你的模型以进行大规模推理。

#### TorchServe

TorchServe 是一个开源的模型服务框架，它使得部署训练好的 PyTorch 模型变得简单。它由 AWS 工程师开发，并于 2020 年 4 月与 Facebook 联合发布，目前由 AWS 积极维护。TorchServe 支持大规模部署模型到生产环境所需的所有功能，包括多模型服务、用于 A/B 测试的模型版本控制、用于监控的日志和指标，以及用于与其他系统集成的 RESTful API。图 7-1 展示了 TorchServe 的工作原理。

![](img/c0994f9ba0c2846e753d92f03dd1981c_213_0.png)

**图 7-1. TorchServe 架构**

客户端应用程序通过多个 API 与 TorchServe 进行交互。推理 API 提供主要的推理请求和预测。客户端应用程序通过 RESTful API 请求发送输入数据，并接收预测结果。管理 API 允许你注册和管理已部署的模型。你可以注册、注销、设置默认模型、配置 A/B 测试、检查状态，并指定模型的 worker 数量。指标 API 允许你监控每个模型的性能。



TorchServe 运行所有模型实例并捕获服务器日志。它处理前端 API 并将模型存储管理到磁盘。TorchServe 还为常见应用（如目标检测和文本分类）提供了许多默认处理器。这些处理器负责将来自 API 的数据转换为你的模型可以处理的格式。这有助于加快部署速度，因为对于这些常见应用，你不必编写自定义代码。

> **警告**
>
> TorchServe 是实验性的，并且可能会发生变化。

要通过 TorchServe 部署你的模型，你需要遵循几个步骤。首先，你需要安装 TorchServe 的工具。然后，你将使用模型归档工具打包你的模型。一旦你的模型被归档，你将运行 TorchServe Web 服务器。Web 服务器运行后，你可以使用其 API 来请求预测、管理你的模型、执行监控或访问服务器日志。让我们看看如何执行每个步骤。

## 安装 TorchServe 和 torch-model-archiver

AWS 在 Amazon SageMaker 或 Amazon EC2 实例中提供了预装了 TorchServe 的机器。如果你使用的是其他云提供商，请在开始之前咨询他们是否存在预装实例。如果你使用的是本地服务器或需要安装 TorchServe，请参阅 [TorchServe 安装说明](https://pytorch.org/serve/install.html)。

一个简单的尝试方法是使用 conda 或 pip 进行安装，如以下命令行所示：

```bash
$ conda install torchserve torch-model-archiver -c pytorch

$ pip install torchserve torch-model-archiver
```

如果遇到问题，请参考前面链接中的 TorchServe 安装说明。

## 打包模型归档

TorchServe 能够将所有模型工件打包成单个模型归档文件。为此，我们将使用上一步安装的 `torch-model-archiver` 命令行工具。它将模型检查点以及 `state_dict` 打包成一个 `.mar` 文件，TorchServe 服务器使用该文件来提供模型服务。

你可以使用 `torch-model-archiver` 来归档你的 TorchScript 模型以及标准的 "eager-mode" 实现，如以下代码所示。

对于 TorchScript 模型，命令行如下：

```bash
$ torch-model-archiver --model-name vgg16 \
    --version 1.0 --serialized-file model.pt --handler \
    image_classifier
```

我们将模型设置为我们的示例 VGG16 模型，并使用保存的序列化文件 `model.pt`。在这种情况下，我们也可以使用默认的 `image_classifier` 处理器。

对于标准的 eager-mode 模型，我们将使用以下命令：

```bash
$ torch-model-archiver --model-name vgg16 \
    --version 1.0 --model-file model.py --serialized-file model.pt \
    --handler image_classifier
```

这与前面的命令类似，但我们需要指定模型文件 `model.py`。

`torch-model-archiver` 工具的完整选项集如下代码所示：

```bash
$ torch-model-archiver -h
usage: torch-model-archiver [-h]
                             --model-name MODEL_NAME
                             --version MODEL_VERSION_NUMBER
                             --model-file MODEL_FILE_PATH
                             --serialized-file MODEL_SERIALIZED_PATH
                             --handler HANDLER
                             [--runtime {python,python2,python3}]
                             [--export-path EXPORT_PATH] [-f]
                             [--requirements-file]
```

### 表 7-3. 模型归档工具选项

| 选项 | 描述 |
| :--- | :--- |
| `-h, --help` | 帮助信息。显示帮助信息后，程序将退出。 |
| `--model-name MODEL_NAME` | 导出的模型名称。如果未指定 `--export-path`，导出的文件将命名为 `<model-name>.mar` 并保存在当前工作目录中，否则将保存在导出路径下。 |
| `--serialized-file SERIALIZED_FILE` | 包含 `state_dict` 的 `.pt` 或 `.pth` 文件的路径（对于 eager 模式），或包含可执行 `ScriptModule` 的文件路径（对于 TorchScript）。 |
| `--model-file MODEL_FILE` | 包含模型架构的 Python 文件路径。此参数对于 eager-mode 模型是必需的。模型架构文件必须只包含一个从 `torch.nn.modules` 扩展的类定义。 |
| `--handler HANDLER` | TorchServe 的默认处理器名称或用于处理自定义 TorchServe 推理逻辑的 Python 文件路径。 |
| `--extra-files EXTRA_FILES` | 以逗号分隔的额外依赖文件路径。 |
| `--runtime {python, python2, python3}` | 运行时指定在何种语言上运行你的推理代码。默认运行时是 `RuntimeType.PYTHON`，但目前支持以下运行时：`python`、`python2` 和 `python3`。 |
| `--export-path EXPORT_PATH` | 导出的 `.mar` 文件将保存的路径。这是一个可选参数。如果未指定 `--export-path`，文件将保存在当前工作目录中。 |
| `--archive-format {tgz, no-archive, default}` | 模型工件归档的格式。`tgz` 以 `<model-name>.tar.gz` 格式创建模型归档。如果平台托管要求模型工件为 `.tar.gz` 格式，请使用此选项。`no-archive` 在 `<export-path>/<model-name>` 创建模型工件的非归档版本。选择此选项的结果是，将在该位置创建一个 `MANIFEST` 文件，而不归档这些模型文件。`default` 以 `<model-name>.mar` 格式创建模型归档。这是默认的归档格式。以此格式归档的模型将可直接在 TorchServe 上托管。 |
| `-f, --force` | 当指定 `-f` 或 `--force` 标志时，`--export-path` 指定路径中与 `--model-name` 提供的名称相同的现有 `.mar` 文件将被覆盖。 |
| `-v, --version` | 模型的版本。 |
| `-r, --requirements-file` | 包含模型特定 Python 包列表的 `requirements.txt` 文件的路径，TorchServe 将安装这些包以实现无缝的模型服务。 |

我们可以将模型归档 `.mar` 文件保存在 `/models` 文件夹中。我们将用它作为我们的模型存储。接下来，让我们运行 TorchServe Web 服务器。

## 运行 TorchServe

TorchServe 包含一个内置的 Web 服务器，从命令行运行。它将一个或多个 PyTorch 模型包装在一组 REST API 中，并提供用于配置端口、主机和日志记录的控制。以下命令启动 Web 服务器，加载位于 `/models` 文件夹中的模型存储中的所有模型：

```bash
$ torchserve --model-store /models --start --models all
```

完整的选项集如表 7-4 所示。

### 表 7-4. TorchServe 选项

| 选项 | 描述 |
|---|---|
| `--model-store MODEL_STORE` (必需) | 指定可以加载模型的模型存储位置 |
| `-h, --help` | 显示帮助信息并退出 |
| `-v, --version` | 返回 TorchServe 版本 |
| `--start` | 启动模型服务器 |
| `--stop` | 停止模型服务器 |
| `--ts-config TS_CONFIG` | 指示 TorchServe 的配置文件 |
| `--models MODEL_PATH1 MODEL_NAME=MODEL_PATH2... [MODEL_PATH1 MODEL_NAME=MODEL_PATH2...]` | 指示要加载的模型，使用 `[model_name=]model_location` 格式；位置可以是 HTTP URL、模型归档文件或包含 `MODEL_STORE` 中模型归档文件的目录 |
| `--log-config LOG_CONFIG` | 指示 TorchServe 的 log4j 配置文件 |
| `--ncs, --no-config-snapshots` | 禁用快照功能 |

现在 TorchServe Web 服务器正在运行，你可以使用推理 API 发送数据并请求预测。

## 请求预测

你使用推理 API 来传递数据并请求预测。推理 API 监听端口 8080，默认情况下只能从 `localhost` 访问。要更改默认设置，请参阅 TorchServe 文档。要从服务器获取预测，我们使用推理 API 的 `Service.Predictions` gRPC API 并通过 REST 调用 `/predictions/<model_name>`，如下方命令行中使用 `curl` 所示：

```bash
$ curl http://localhost:8080/predictions/vgg16
    -T hot_dog.jpg
```

该代码假设我们有一个图像文件 `hot_dog.jpg`。JSON 格式的响应将类似于：

```json
{
    "class": "n02175045 hot dog",
    "probability": 0.788482002828
}
```

你也可以使用推理 API 进行健康检查，使用以下请求：

```bash
$ curl http://localhost:8080/ping
```

如果服务器正在运行，响应将如下所示：

```json
{
    "health": "healthy!"
}
```

要获取完整的推理 API 列表，请使用以下命令：

```bash
$ curl -X OPTIONS http://localhost:8080
```

## 日志记录与监控

你可以使用 Metrics API 配置指标，并在部署后监控和记录模型的性能。Metrics API 默认监听端口 8082，且仅可从 `localhost` 访问，但你可以在配置 TorchServe 服务器时更改此默认设置。以下命令演示了如何访问指标：

```bash
$ curl http://127.0.0.1:8082/metrics
```

```prometheus
# HELP ts_inference_latency_microseconds
#    Cumulative inference

# TYPE ts_inference_latency_microseconds counter
ts_inference_latency_microseconds{
    uuid="d5f84dfb-fae8-4f92-b217-2f385ca7470b",...}
ts_inference_latency_microseconds{
    uuid="d5f84dfb-fae8-4f92-b217-2f385ca7470b",model_name="noop"...
```

```prometheus
# HELP ts_inference_requests_total Total number of inference ...
```

```prometheus
# TYPE ts_inference_requests_total counter
ts_inference_requests_total{
  uuid="d5f84dfb-fae8-4f92-b217-2f385ca7470b",...
ts_inference_requests_total{
  uuid="d5f84dfb-fae8-4f92-b217-2f385ca7470b",model_name="noop"...
```

```prometheus
# HELP ts_queue_latency_microseconds Cumulative queue duration ...
```

```prometheus
# TYPE ts_queue_latency_microseconds counter
ts_queue_latency_microseconds{
  uuid="d5f84dfb-fae8-4f92-b217-2f385ca7470b",...
ts_queue_latency_microseconds{
  uuid="d5f84dfb-fae8-4f92-b217-2f385ca7470b",model_name="noop"...
```

默认的指标端点返回 Prometheus 格式的指标。Prometheus 是一个免费的软件应用程序，用于事件监控和警报，它在一个使用 HTTP 拉取模型构建的时序数据库中记录实时指标。你可以使用 `curl` 请求查询指标，或者将 Prometheus 服务器指向该端点，并使用 Grafana 创建仪表板。更多详情请参阅 [Metrics API 文档](https://pytorch.org/serve/metrics_api.html)。

指标会被记录到文件中。TorchServe 还支持其他类型的服务器日志记录，包括访问日志和 TorchServe 日志。访问日志记录推理请求及其完成所需的时间。根据属性文件中的定义，访问日志被收集在 `<log_location>/access_log.log` 文件中。TorchServe 日志收集来自 TorchServe 及其后端工作程序的所有日志。

TorchServe 支持超出默认设置的指标和日志记录功能。指标和日志记录可以通过多种不同方式进行配置。此外，你还可以创建自定义日志。有关指标和日志记录自定义以及 TorchServe 其他高级功能的更多信息，请参阅 [TorchServe 文档](https://pytorch.org/serve/)。

> **注意**
>
> *NVIDIA Triton Inference Server* 正变得越来越流行，也用于在生产环境中大规模部署 AI 模型。虽然它不是 PyTorch 项目的一部分，但你可能希望考虑将 Triton Inference Server 作为 TorchServe 的替代方案，尤其是在部署到 NVIDIA GPU 时。

Triton Inference Server 是开源软件，可以从本地存储、GCP 或 AWS S3 加载模型。Triton 支持在单个或多个 GPU 上运行多个模型、低延迟和共享内存以及模型集成。Triton 相对于 TorchServe 的一些可能优势包括：

- Triton 已正式发布。
- 它是在 NVIDIA 硬件（常见）上进行推理的最快方式。
- 它可以使用 int4 量化。
- 你可以直接从 PyTorch 移植，无需 ONNX。

Triton Inference Server 以 Docker 容器形式提供，还集成了 Kubernetes 用于编排、指标和自动扩缩容。更多信息，请访问 [NVIDIA Triton Inference Server 文档](https://docs.nvidia.com/deeplearning/triton-inference-server/)。

## ONNX

如果你的平台不支持 PyTorch，并且你无法使用 TorchScript/C++ 或 TorchServe 进行部署，那么你的部署平台可能支持开放神经网络交换格式（ONNX）。ONNX 格式定义了一组通用的运算符和通用的文件格式，使得深度学习工程师可以在各种框架、工具、运行时和编译器之间使用模型。

ONNX 由 Facebook 和 Microsoft 开发，旨在实现 PyTorch 与其他框架（如 Caffe2 和 Microsoft Cognitive Toolkit (CTK)）之间的模型互操作性。ONNX 目前受到多家提供商推理运行时的支持，包括 Cadence Systems、Habana、Intel AI、NVIDIA、Qualcomm、Tencent、Windows 和 Xilinx。

一个示例用例是在 Xilinx FPGA 设备上进行边缘部署。FPGA 设备是可编程特定逻辑的定制芯片。它们被边缘设备用于低延迟或高性能应用，例如视频。如果你想将新的创新模型部署到 FPGA 设备，你首先需要将其转换为 ONNX 格式，然后使用 Xilinx FPGA 开发工具生成包含你模型实现的 FPGA 镜像。

让我们看一个如何将模型导出到 ONNX 的示例，再次使用我们的 VGG16 模型。ONNX 导出器可以使用跟踪或脚本。我们之前在 TorchScript 部分了解了跟踪和脚本。我们可以通过简单地提供模型和示例输入来使用跟踪。以下代码展示了如何使用跟踪将我们的 VGG16 模型导出到 ONNX：



# 将 PyTorch 模型部署到生产环境

## 导出模型为 ONNX 格式

首先，我们定义一个示例输入并调用 `torch.onnx.export()` 将模型导出为 ONNX 格式：

```python
model = vgg16(pretrained=True)
example_input = torch.rand(1, 3, 224, 224)
onnx_model = torch.onnx.export(model,
                                example_input,
                                "vgg16.onnx")
```

生成的文件 `vgg16.onnx` 是一个二进制 protobuf 文件，包含我们导出的 VGG16 模型的网络结构和参数。

如果我们想验证模型是否已正确转换为 ONNX，可以使用 ONNX 检查器，如下方代码所示：

```python
import onnx

model = onnx.load("vgg16.onnx")
onnx.checker.check_model(model)
onnx.helper.printable_graph(model.graph)
```

此代码使用 Python ONNX 库加载模型、运行检查器并打印出模型的可读版本。在运行代码之前，你可能需要使用 `conda` 或 `pip` 安装 ONNX 库。

要了解更多关于转换为 ONNX 或在 ONNX 运行时中运行的信息，请查看 PyTorch 网站上的 [ONNX 教程](https://pytorch.org/)。

## 移动端部署

除了 TorchScript、TorchServe 和 ONNX，还有更多工具正在开发中以支持 PyTorch 模型部署。让我们考虑一些用于将模型部署到移动平台的工具。

### 移动库

Android 和 iPhone 设备不断发展，并在其定制芯片组中增加了对深度学习加速的原生支持。此外，在增强现实（AR）等应用中，对减少延迟、保护隐私以及与深度学习模型无缝交互的需求日益增长。由于移动运行时可能与开发者使用的训练环境存在显著差异，导致移动部署过程中出现错误和挑战，因此部署到移动设备变得更加复杂。

PyTorch Mobile 应对了这些挑战，并提供了从训练到移动部署的端到端工作流程。PyTorch Mobile 可用于 iOS、Android 和 Linux，并为移动应用程序所需的预处理和集成任务提供 API。基本工作流程如图 7-2 所示。

#### PyTorch Mobile 工作流程

你首先像往常一样在 PyTorch 中设计你的模型。然后，你可以对模型进行量化，以在性能最小化下降的前提下降低其复杂度。随后，你可以使用跟踪或脚本将其转换为 TorchScript，并使用 `torch.utils` 为移动设备优化你的模型。接下来，保存你的模型，并使用相应的移动库进行部署。Android 使用 Maven PyTorch 库，iOS 使用带有 LibTorch pod 的 CocoPods。

> **警告**：PyTorch Mobile 仍在开发中，可能会发生变化。

有关 PyTorch Mobile 的最新详情，请参阅 [PyTorch Mobile 文档](https://pytorch.org/mobile/)。

## 部署到 Flask 应用

在部署到全面生产环境之前，你可能希望先将模型部署到开发 Web 服务器。这使你能够将深度学习算法与其他系统集成，并快速构建原型以展示你的新模型。构建开发服务器最简单的方法之一是使用 Python 和 Flask。

Flask 是一个用 Python 编写的简单微 Web 框架。它被称为“微”框架，因为它不包含数据库抽象层、表单验证、上传处理、各种身份验证技术，或任何其他可能由其他库提供的功能。我们不会在本书中深入介绍 Flask，但我会向你展示如何使用 Flask 在 Python 中部署你的模型。

我们还将公开一个 REST API，以便其他应用程序可以传入数据并接收预测。在以下示例中，我们将部署我们预训练的 VGG16 模型并对图像进行分类。首先，我们将定义我们的 API 端点、请求类型和响应类型。我们的 API 端点将是 `/predict`，它接受 POST 请求（包括图像文件）。响应将以 JSON 格式返回，并包含来自 ImageNet 数据集的 `class_id` 和 `class_name`。

让我们创建我们的主 Flask 文件，名为 `app.py`。首先，我们将导入所需的包：

```python
import io
import json

from torchvision import models
import torchvision.transforms as transforms
from PIL import Image
from flask import Flask, jsonify, request
```

我们将使用 `io` 将字节转换为图像，使用 `json` 处理 JSON 格式的数据。我们将使用 `torchvision` 创建我们的 VGG16 模型，并将图像数据转换为适合我们模型的格式。最后，我们导入 Flask、`jsonify` 和 `request` 来处理 API 请求和响应。

在创建 Web 服务器之前，让我们定义一个 `get_prediction()` 函数，该函数读取图像数据，对其进行预处理，将其传入我们的模型，并返回图像类别：

```python
import json
imagenet_class_index = json.load(
    open("./imagenet_class_index.json"))

model = models.vgg16(pretrained=True)

image_transforms = transforms.Compose(
    [transforms.Resize(255),
     transforms.CenterCrop(224),
     transforms.ToTensor(),
     transforms.Normalize(
         [0.485, 0.456, 0.406],
         [0.229, 0.224, 0.225])])

def get_prediction(image_bytes):
    image = Image.open(io.BytesIO(image_bytes))
    tensor = image_transforms(image)
    outputs = model(tensor)
    _, y = outputs.max(1)
    predicted_idx = str(y.item())
    return imagenet_class_index[predicted_idx]
```

由于我们的模型将返回一个表示类别的数字，我们需要一个查找表将这个数字转换为类别名称。我们通过读取 JSON 转换文件创建一个名为 `imagenet_class_index` 的字典。然后，我们实例化我们的 VGG16 模型，并定义图像变换以预处理 PIL 图像，包括调整大小、中心裁剪、转换为张量和归一化。在将图像送入我们的模型之前，这些步骤是必需的。

我们的 `get_prediction()` 函数根据接收到的字节创建一个 PIL 图像对象，并应用所需的图像变换以创建输入张量。接下来，我们执行前向传播（或模型推理）并找到概率最高的类别 `y`。最后，我们使用输出的类别值查找类别名称。

现在我们有了预处理图像、将其传入模型并返回预测类别的代码，我们可以创建 Flask Web 服务器和端点并部署我们的模型，如下所示：

```python
app = Flask(__name__)

@app.route('/predict', methods=['POST'])
def predict():
    if request.method == 'POST':
        file = request.files['file']
        img_bytes = file.read()
        class_id, class_name = get_prediction(image_bytes=img_bytes)
        return jsonify({'class_id': class_id,
                       'class_name': class_name})
```

我们的 Web 服务器对象名为 `app`。我们已经创建了它，但它还没有运行。我们将端点设置为 `/predict`，并将其配置为处理 POST 请求。当 Web 服务器收到 POST 请求时，它将执行 `predict()` 函数，该函数读取图像、获取预测结果并以 JSON 格式返回图像类别。

就是这样！现在我们只需要添加以下代码，以便在执行 `app.py` 时启动 Web 服务器：

```python
if __name__ == '__main__':
    app.run()
```

要测试我们的 Web 服务器，我们可以按如下方式运行它：

```bash
>>> FLASK_ENV=development FLASK_APP=app.py flask run
```

我们可以使用一个简单的 Python 文件和 `requests` 库发送图像：

```python
import requests

resp = requests.post(
    "http://localhost:5000/predict",
    files={"file": open('cat.jpg','rb')})

print(resp.json())

>>> {"class_id": "n02124075", "class_name": "Egyptian_cat"}
```

在这个例子中，我们在本地机器上运行一个 Web 服务器，端口为 5000 (`localhost:5000`)。你可能希望在 Google Colab 中运行你的开发 Web 服务器，以利用云端 GPU。接下来我将向你展示如何操作。

### Colab Flask 应用

也许你一直在 Colab 中开发你的 PyTorch 模型，以利用其快速开发或 GPU。Colab 提供了一个虚拟机 (VM)，它将 `localhost` 路由到我们机器的 `localhost`。为了将其暴露给公共 URL，我们可以使用一个名为 `ngrok` 的库。

首先在 Colab 中安装 `ngrok`：

```bash
!pip install flask-ngrok
```

要使用 `ngrok` 运行我们的 Flask 应用，我们只需要添加两行代码，如以下注释所示：

```python
from flask_ngrok import run_with_ngrok ①

@app.route("/")
def home():
    return "<h1>Running Flask on Google Colab!</h1>"

app.run()
```

```python
app = Flask(__name__)
run_with_ngrok(app) ②

@app.route('/predict', methods=['POST'])
def predict():
    if request.method == 'POST':
        file = request.files['file']
        img_bytes = file.read()
        class_id, class_name = get_prediction(image_bytes=img_bytes)
        return jsonify({'class_id': class_id,
                       'class_name': class_name})

app.run() ③
```

- ① 导入 `ngrok` 库。
- ② 当应用运行时启动 `ngrok`。
- ③ 由于我们在 Colab 中运行，不需要检查 `__main__`。

我已省略其他导入和 `get_prediction()` 函数，因为它们没有变化。现在你可以在 Colab 中运行你的开发 Web 服务器，以实现更快的原型开发。`ngrok` 库为在 Colab 中运行的服务器提供了一个安全的 URL；运行 Flask 应用时，你会在 Colab notebook 的输出中找到该 URL。例如，以下输出显示 URL 是 `http://c0c97117ba27.ngrok.io`：

```
* Serving Flask app "__main__" (lazy loading)
* Environment: production
  WARNING: This is a development server.
  Do not use it in a production deployment.
  Use a production WSGI server instead.
* Debug mode: off
* Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
* Running on http://c0c97117ba27.ngrok.io
* Traffic stats available on http://127.0.0.1:4040
127.0.0.1 - - [08/Dec/2020 20:46:05] "GET / HTTP/1.1" 200 -
127.0.0.1 - - [08/Dec/2020 20:46:05]
  "GET /favicon.ico HTTP/1.1" 404 -
127.0.0.1 - - [08/Dec/2020 20:46:06] "GET / HTTP/1.1" 200 -
```

你可以再次发送一个包含图像的 POST 请求来测试 Web 服务器。你可以在本地或另一个 Colab 笔记本中运行以下代码：

```python
import requests

resp = requests.post(
    "http://c0c97117ba27.ngrok.io/predict",
    files={"file": open('cat.jpg','rb')})

print(resp.json())

# out :
# {"class_id": "n02124075",
#  "class_name": "Egyptian_cat"}
```

请注意 URL 已经更改。将你的模型部署到 Flask 应用中是快速测试它以及通过 REST API 测试 `get_prediction()` 函数的好方法。然而，我们这里的 Flask 应用是用作开发 Web 服务器，而非生产部署。当大规模部署模型时，你需要处理诸如模型管理、A/B 测试、监控、日志记录等任务，以确保模型服务器正常运行。为了进行大规模生产部署，我们将使用 TorchServe。

## 使用 TorchServe 部署到云端

在本示例中，我们将把 VGG16 图像分类器部署到生产环境。假设我们公司开发了一款软件工具，可以根据图像中出现的物体，将零售产品图像集合分类到不同类别。公司发展迅速，目前支持数百万家每天使用该工具的小型企业。

作为机器学习工程团队的一员，你需要将模型部署到生产环境，并提供一个简单的 REST API 供软件工具用于图像分类。因为我们希望尽快部署某些东西，所以将在 AWS EC2 实例中使用 Docker 容器。

### Docker 快速入门

TorchServe 提供了基于各种平台和选项创建 Docker 镜像的脚本。运行 Docker 容器消除了重新安装运行 TorchServe 所需所有依赖项的需要。此外，我们可以通过使用 Kubernetes 启动多个 Docker 容器来扩展模型推理能力。首先，我们必须根据 EC2 实例上的资源创建 Docker 镜像。

第一步是克隆 TorchServe 仓库并导航到 `Docker` 文件夹，使用以下命令：

```bash
$ git clone https://github.com/pytorch/serve.git
cd serve/docker
```

接下来，我们需要将 VGG16 的模型归档文件添加到 Docker 镜像中。我们通过在 Dockerfile 中添加以下行来实现，该行下载归档的模型文件并将其保存在 `/home/model-server/` 目录中：

```bash
$ curl -o /home/model-server/vgg16.pth \
    https://download.pytorch.org/models/vgg16.pth
```

现在我们可以运行 `build_image.sh` 脚本来创建一个安装了公共二进制文件的 Docker 镜像。由于我们是在带有 GPU 的 EC2 实例上运行，我们将使用 `-g` 标志，如下所示：

```bash
$ ./build_image.sh -g
```

你可以运行 `./build_image.sh -h` 来查看其他选项。

Docker 镜像创建后，我们可以使用以下命令运行容器：

```bash
$ docker run --rm -it --gpus '"device=1"' \
    -p 8080:8080 -p 8081:8081 -p 8082:8082 \
    -p 7070:7070 -p 7071:7071 \
    pytorch/torchserve:latest-gpu
```

此命令将启动容器，并将 8080/81/82 和 7070/71 端口暴露给外部世界的本地主机。它使用一个具有最新 CUDA 版本的 GPU。

现在我们的 TorchServe Docker 容器正在运行。公司的软件工具可以通过向 `ourip.com/predict` 发送图像文件来发送推理请求，并通过 JSON 接收图像分类结果。



有关在 Docker 中运行 TorchServe 的更多详细信息，请参阅 [TorchServe Docker 文档](https://pytorch.org/serve/docker.html)。要了解更多关于 TorchServe 的信息，请访问 [TorchServe 仓库](https://github.com/pytorch/serve)。

现在你可以使用 Flask 进行开发或使用 TorchServe 进行生产，将模型部署到本地机器和云服务器。这对于原型设计以及通过 REST API 与其他应用程序集成非常有用。接下来，你将把部署能力扩展到云之外：在下一节中，我们将探讨如何将模型部署到移动设备和其他边缘设备。

## 部署到移动设备和边缘设备

边缘设备是（通常是小型的）硬件系统，直接与用户或环境交互，并直接在设备上运行机器学习计算，而不是在云端的集中式服务器上。边缘设备的一些例子包括手机和平板电脑、智能手表和心率监测器等可穿戴设备，以及其他物联网设备，如工业传感器和家用恒温器。为了保护隐私、减少数据传输、最小化延迟以及实时支持新的交互用例，在边缘设备上运行深度学习算法的需求日益增长。

首先，我们将探讨如何在 iOS 和 Android 移动设备上部署 PyTorch 模型，然后我们将介绍其他边缘设备。PyTorch 对边缘部署的支持有限但正在增长。这些章节将提供一些参考代码，帮助你开始使用 PyTorch Mobile。

### iOS

根据苹果公司的数据，截至 2021 年 1 月，全球有超过 16.5 亿台活跃的 iOS 设备。随着每一代新机型和定制处理单元的推出，对机器学习硬件加速的支持持续增长。学习如何将 PyTorch 模型部署到 iOS，为创建基于深度学习的 iOS 应用打开了许多机会之门。

要将模型部署到 iOS 设备，你需要学习如何使用 Xcode 等开发工具创建 iOS 应用程序。本书不会涵盖 iOS 开发，但你可以在 [PyTorch iOS 示例应用 GitHub 仓库](https://github.com/pytorch/ios-demo-app) 找到“Hello, World”程序和示例代码来帮助你构建应用。

让我们描述将 VGG16 网络部署到 iOS 应用程序的工作流程。iOS 将使用 PyTorch C++ API 与我们的模型交互，因此我们需要先将模型转换并保存为 TorchScript。然后，我们将 C++ 函数包装在 Objective-C 中，以便 iOS Swift 代码可以访问 API。我们将使用 Swift 加载和预处理图像，然后将图像数据传入模型以预测其类别。

首先，我们将使用跟踪将 VGG16 模型转换为 TorchScript，并将其保存为 `model.pt`，如以下代码所示：

```python
import torch
import torchvision
from torch.utils.mobile_optimizer \
    import optimize_for_mobile

model = torchvision.models.vgg16(pretrained=True)
model.eval()
example = torch.rand(1, 3, 224, 224) ①

traced_script_module = \
    torch.jit.trace(model, example) ②
torchscript_model_optimized = \
    optimize_for_mobile(traced_script_module) ③
torchscript_model_optimized.save("model.pt") ④
```

1. 使用随机数据定义示例输入。
2. 将模型转换为 TorchScript。
3. 新增步骤以优化代码。
4. 保存模型。

如前所述，使用跟踪需要定义一个示例输入，我们使用随机数据来完成。然后，我们使用 `torch.jit.trace()` 将模型转换为 TorchScript。接着，我们添加一个新步骤，使用 `torch.utils.mobile_optimizer` 包为移动平台优化 TorchScript 代码。最后，我们将模型保存到名为 `model.pt` 的文件中。

现在我们需要编写 Swift iOS 应用程序。我们的 iOS 应用将使用 PyTorch C++ 库，我们可以通过 CocoaPods 安装，如下所示：

```bash
$ pod install
```

然后我们需要编写一些 Swift 代码来加载示例图像。将来你可以通过访问设备上的摄像头或相册来改进这一点，但现在我们保持简单：

```swift
let image = UIImage(named: "image.jpg")!
    imageView.image = image

let resizedImage = image.resized(
    to: CGSize(width: 224, height: 224))

guard var pixelBuffer = resizedImage.normalized()
else return
```

这里我们将图像调整为 224 × 224 像素，并运行一个函数来规范化图像数据。

接下来，我们将模型加载并实例化到 iOS 应用中，如以下代码所示：

```swift
private lazy var module: TorchModule = {
    if let filePath = Bundle.main.path(
        forResource: "model", ofType: "pt"),

        let module = TorchModule(
```

### Android

Android 移动设备在全球范围内也被广泛使用，据估计，截至 2021 年初，其在移动设备中的市场份额超过 70%。这意味着将 PyTorch 模型部署到 Android 设备上也存在巨大的机会。

Android 使用 PyTorch Android API，你需要安装 Android 开发工具来构建示例应用。使用 Android Studio，你将能够安装 Android 原生开发套件（NDK）和软件开发套件（SDK）。本书不会涵盖 Android 开发，但你可以在 [PyTorch Android Example GitHub 仓库](https://github.com/pytorch/android-demo-app) 找到“Hello, World”程序和示例代码来帮助你构建应用。

在 Android 设备上部署 PyTorch 模型的工作流程与我们用于 iOS 的过程非常相似。我们仍然需要将模型转换为 TorchScript 才能使用 PyTorch Android API。然而，由于该 API 原生支持加载和运行我们的 TorchScript 模型，我们不需要像 iOS 那样将其包装在 C++ 代码中。相反，我们将使用 Java 编写一个 Android 应用，该应用加载并预处理图像文件，将其传递给我们的模型进行推理，并返回结果。

让我们将我们的 VGG16 模型部署到 Android。首先，我们像为 iOS 所做的那样将模型转换为 TorchScript，如下所示：

```python
import torch
import torchvision
from torch.utils.mobile_optimizer import optimize_for_mobile

model = torchvision.models.vgg16(pretrained=True)
model.eval()
example = torch.rand(1, 3, 224, 224)

traced_script_module = torch.jit.trace(model, example)
torchscript_model_optimized = optimize_for_mobile(traced_script_module)
torchscript_model_optimized.save("model.pt")
```

我们使用 `torch.jit.trace()` 通过跟踪将模型转换为 TorchScript。然后我们添加一个新步骤，使用 `torch.utils.mobile_optimizer` 包为移动平台优化 TorchScript 代码。最后，我们将模型保存到名为 `model.pt` 的文件中。

接下来，我们使用 Java 创建我们的 Android 应用。我们通过将以下代码添加到 `build.gradle` 文件中，将 PyTorch Android API 作为 Gradle 依赖项添加到我们的应用中：

```gradle
repositories {
    jcenter()
}

dependencies {
    implementation 'org.pytorch:pytorch_android:1.4.0'
    implementation 'org.pytorch:pytorch_android_torchvision:1.4.0'
}
```

接下来，我们编写 Android 应用。我们首先加载图像并使用以下代码进行预处理：

```java
Bitmap bitmap = BitmapFactory.decodeStream(
        getAssets().open("image.jpg"));

Tensor inputTensor = TensorImageUtils.bitmapToFloat32Tensor(
        bitmap,
        TensorImageUtils.TORCHVISION_NORM_MEAN_RGB,
        TensorImageUtils.TORCHVISION_NORM_STD_RGB);
```

现在我们有了图像，就可以预测其类别，但首先我们必须加载模型，如下所示：

```java
Module module = Module.load(
    assetFilePath(this, "model.pt"));
```

然后我们可以运行推理来预测图像的类别，并使用以下代码处理结果：

```java
Tensor outputTensor = module.forward(
    IValue.from(inputTensor)).toTensor();
float[] scores = outputTensor.getDataAsFloatArray();

float maxScore = -Float.MAX_VALUE;
int maxScoreIdx = -1;
for (int i = 0; i < scores.length; i++) {
    if (scores[i] > maxScore) {
        maxScore = scores[i];
        maxScoreIdx = i;
    }
}

String className = ImageNetClasses.IMAGENET_CLASSES[maxScoreIdx];
```

此工作流程可用于更高级的用例。你可以使用设备上的摄像头、相册或其他 Android 传感器来创建更复杂的应用。有关更多 PyTorch Android 演示应用，请访问 [PyTorch Android Demo App GitHub 仓库](https://github.com/pytorch/android-demo-app)。

### 其他边缘设备

运行 iOS 或 Android 的移动设备代表了一种类型的边缘设备，但还有更多可以执行深度学习算法的设备。边缘设备通常使用针对特定应用的定制硬件构建。其他边缘设备的例子包括传感器、视频设备、医疗监护仪、软件定义无线电、恒温器、农业机械以及用于检测缺陷的制造传感器。

大多数边缘设备包含计算机处理器、GPU、FPGA 或其他能够运行深度学习模型的定制 ASIC 计算机芯片。那么，如何将你的 PyTorch 模型部署到这些边缘设备上呢？嗯，这取决于设备上使用了哪些处理组件。让我们探讨一些常用芯片的思路：

#### CPU

如果你的边缘设备使用 CPU，例如 Intel 或 AMD 处理器，PyTorch 可以使用 TorchScript 和 C++ 前端 API 通过 Python 和 C++ 进行部署。移动和边缘 CPU 芯片组通常针对最小化功耗进行优化，而边缘设备上的内存可能更为有限。在部署前使用剪枝或量化来优化模型，以最小化运行推理所需的功耗和内存，可能是值得的。

#### ARM

ARM 处理器是一系列采用精简指令集的计算机处理器。它们通常比 Intel 或 AMD CPU 运行功耗更低、时钟速度更慢，并且可以包含在片上系统（SoC）中。除了处理器，SoC 芯片通常还包括其他电子元件，例如可编程 FPGA 逻辑或 GPU。目前，正在开发在 ARM 设备上的 Linux 中运行 PyTorch 的支持。

#### 微控制器

微控制器是功能非常有限的处理器，通常用于非常简单的控制任务。一些流行的微控制器包括 Arduino 和 Beaglebone 处理器。由于可用资源有限，对微控制器的支持有限。

#### GPU

边缘设备可能包含 GPU 芯片。NVIDIA GPU 是支持最广泛的 GPU，但其他公司（如 AMD 和 Intel）也制造 GPU 芯片。NVIDIA 在其 GPU 开发套件中支持 PyTorch，包括其 Jetson Nano、Xavier 和 NX 开发板。

#### FPGA

PyTorch 模型可以部署到许多 FPGA 设备上，包括 Xilinx（最近被 AMD 收购）和 Intel FPGA 设备系列。这两个平台都不支持直接部署 PyTorch；但是，它们支持 ONNX 格式。典型的方法是将 PyTorch 模型转换为 ONNX，并使用 FPGA 开发工具从 ONNX 模型创建 FPGA 逻辑。

#### TPU

Google 的 TPU 芯片也正在部署到边缘设备上。PyTorch 通过 XLA 库得到支持，如第 156 页“在 TPU 上使用 PyTorch”所述。将你的模型部署到使用 TPU 的边缘设备上，可以让你使用 XLA 库运行推理。

#### ASIC

许多公司正在开发自己的定制芯片或 ASIC，以高度

## 第八章

### PyTorch 生态系统与额外资源

在前面的章节中，你已经学习了使用 PyTorch 设计和部署深度学习模型所需的一切知识。你已经学会了如何在不同平台上构建、训练、测试和加速你的模型，以及如何将这些模型部署到云端和边缘设备。正如你所见，PyTorch 在开发和部署环境中都具有强大的能力，并且高度可扩展，允许你根据自己的需求进行定制。

作为本参考指南的结尾，我们将探讨 PyTorch 生态系统、其他支持库以及额外资源。PyTorch 生态系统是 PyTorch 最强大的优势之一。它提供了一套丰富的项目、工具、模型、库和平台，用于探索人工智能并加速你的 AI 开发。

PyTorch 生态系统包括由研究人员、第三方供应商和 PyTorch 社区创建的项目和库。这些项目维护良好，并经过 PyTorch 团队的审核，以确保其质量和实用性。

此外，PyTorch 项目还包括其他支持特定领域的库，包括用于计算机视觉的 Torchvision 和用于自然语言处理的 Torchtext。PyTorch 还支持其他软件包，如用于可视化的 TensorBoard，并且有丰富的学习资源可供进一步学习，例如 Papers with Code 和 PyTorch Academy。

在本章中，我们将首先概述 PyTorch 生态系统，并从高层次视角审视其支持的项目和工具。然后，我们将深入探讨一些最强大和最受欢迎的资源，并提供有关其用法和 API 的参考材料。最后，我将向你展示如何通过各种教程、书籍、课程和其他培训资源来学习更多内容。

让我们首先看看生态系统所提供的所有内容。

#### PyTorch 生态系统

截至 2021 年初，PyTorch 生态系统拥有超过 50 个库和项目，并且这个列表还在持续增长。其中一些是特定领域的项目，例如专门用于计算机视觉或自然语言处理解决方案的项目。其他项目，如 PyTorch Lightning 和 fastai，提供了编写简洁代码的框架，而像 PySyft 和 Crypten 这样的项目则支持安全和隐私。还有一些项目支持强化学习、游戏模型、模型可解释性和加速。在本节中，我们将探讨 PyTorch 生态系统中包含的项目。

表 8-1 提供了支持计算机视觉应用的生态系统项目列表。

**表 8-1. 计算机视觉项目**

| 项目 | 描述 |
|---|---|
| Torchvision | PyTorch 的计算机视觉库，提供常见的变换、模型和实用程序，以支持计算机视觉应用 (https://pytorch.tips/torchvision) |
| Detectron2 | Facebook 的目标检测和分割平台 (https://pytorch.tips/detectron2) |
| Albumentations | 图像增强库 (https://pytorch.tips/albumentations) |
| PyTorch3D | 用于 3D 计算机视觉的可重用组件集合 (https://pytorch.tips/pytorch3d) |
| Kornia | 用于计算机视觉的可微分模块库 (https://pytorch.tips/kornia) |
| MONAI | 用于医疗成像深度学习的框架 (https://pytorch.tips/monai) |
| TorchIO | 用于 3D 医学图像的工具包 (https://pytorch.tips/torchio) |

Torchvision 是用于计算机视觉应用最强大的库之一，包含在 PyTorch 项目中。它也由 PyTorch 开发团队维护。我们将在本章后面更详细地介绍 Torchvision API。

PyTorch3D 和 TorchIO 为 3D 成像提供了额外的支持，而 TorchIO 和 MONAI 则专注于医学成像应用。Detectron2 是一个强大的目标检测平台。如果你正在进行计算机视觉研究和开发，这些扩展可能有助于加速你的成果。



与计算机视觉一样，过去十年自然语言处理研究也取得了重大进展，`PyTorch` 也对自然语言处理应用提供了良好的支持。

表 8-2 提供了支持自然语言处理和基于音频的应用的生态系统项目列表。

**表 8-2. 自然语言处理和音频项目**

| 项目 | 描述 |
|---|---|
| Torchtext | PyTorch 的自然语言处理和文本处理库 (https://pytorch.tips/torchtext) |
| Flair | 简单的自然语言处理框架 (https://pytorch.tips/flair) |
| AllenNLP | 用于设计和评估自然语言处理模型的库 (https://pytorch.tips/allennlp) |
| ParlAI | 用于共享、训练和测试对话模型的框架 (https://pytorch.tips/parlai) |
| NeMo | 用于对话式 AI 的工具包 (https://pytorch.tips/nemo) |
| PyTorch NLP | 自然语言处理的基础实用程序 (https://pytorch.tips/pytorchnlp) |
| Translate | Facebook 的机器翻译平台 (https://pytorch.tips/translate) |
| TorchAudio | PyTorch 的音频预处理库 (https://pytorch.tips/torchaudio) |

与 `Torchvision` 类似，`Torchtext` 作为 `PyTorch` 项目的一部分包含在内，并由 `PyTorch` 开发团队维护。`Torchtext` 为处理文本数据和开发基于自然语言处理的模型提供了强大的功能。

`Flair`、`AllenNLP` 和 `PyTorch NLP` 为基于文本的处理和自然语言处理模型开发提供了额外的能力。`ParlAI` 和 `NeMo` 提供了开发对话和对话式 AI 系统的工具，而 `Translate` 则专注于机器翻译。

`TorchAudio` 提供了处理音频文件（如语音和音乐）的功能。

强化学习和游戏也是快速发展的研究领域，并且有使用 `PyTorch` 支持它们的工具。

表 8-3 提供了支持游戏和强化学习应用的生态系统项目列表。

**表 8-3. 游戏和强化学习项目**

| 项目 | 描述 |
|---|---|
| ELF | 用于在游戏环境中训练和测试算法的项目 (https://pytorch.tips/elf) |
| PFRL | 深度强化学习算法库 (https://pytorch.tips/pfrl) |

`ELF`（用于游戏研究的广泛、轻量级和灵活的平台）是 Facebook 开发的一个开源项目，它重新实现了像 `AlphaGoZero` 和 `AlphaZero` 这样的游戏算法。`PFRL`（首选强化学习）是一个基于 `PyTorch` 的开源深度强化学习库，由 `Chainer` 和 `ChainerRL` 的创建者 Preferred Networks 开发。它可用于创建强化学习的基线算法。`PFRL` 目前有基于原始研究论文的 11 个关键深度强化学习算法的可复现脚本。

正如你在本书中所看到的，`PyTorch` 是一个高度可定制的框架。这一特性有时会导致需要为常见任务编写相同的样板代码。为了帮助开发人员更快地编写代码并消除对样板代码的需求，一些 `PyTorch` 项目提供了高级编程 API 或与其他高级框架（如 `scikit-learn`）的兼容性。

表 8-4 提供了支持高级编程的生态系统项目列表。

**表 8-4. 高级编程项目**

| 项目 | 描述 |
|---|---|
| fastai | 使用现代实践简化训练的库 (https://pytorch.tips/fastai) |
| PyTorch Lightning | 可定制的类似 Keras 的机器学习库，可消除样板代码 (https://pytorch.tips/lightning) |
| Ignite | 用于编写紧凑、功能齐全的训练循环的库 (https://pytorch.tips/ignite) |
| Catalyst | 用于紧凑强化学习流程的框架 (https://pytorch.tips/catalyst) |
| skorch | 提供 PyTorch 与 scikit-learn 的兼容性 (https://pytorch.tips/skorch) |
| Hydra | 用于配置复杂应用的框架 (https://pytorch.tips/hydra) |

以优化和高效的方式。部署 `PyTorch` 模型的能力将很大程度上取决于定制 ASIC 芯片设计和开发工具所支持的功能。在某些情况下，如果 ASIC 支持，你可能能够使用 `PyTorch/XLA` 库。

当需要将 `PyTorch` 模型部署到边缘设备时，请考虑系统上可用的处理组件。根据可用的芯片，研究你的选项以利用 C++ 前端 API、利用 `TorchScript`、将你的模型转换为 ONNX 格式，或访问 `PyTorch XLA` 库来部署你的模型。

在本章中，你学习了如何使用标准 Python API、`TorchScript`/C++、`TorchServe`、ONNX 和 `PyTorch` 移动库来部署你的模型进行推理。本章还提供了参考代码，用于使用 `Flask` 和 `TorchServe` 将你的 `PyTorch` 模型部署到本地开发服务器或云端的生产环境，以及部署到 iOS 和 Android 设备。

`PyTorch` 支持一个庞大、活跃的生态系统，其中包含用于模型开发和部署的有用工具。我们将在下一章中探讨这个生态系统，该章还将提供一些最受欢迎的 `PyTorch` 工具的参考代码。

##### 表 8-5. 推理项目

| 项目 | 描述 |
|---|---|
| Glow | 用于硬件加速的机器学习编译器 (https://pytorch.tips/glow) |
| Hummingbird | 编译已训练模型以实现更快推理 (https://pytorch.tips/hummingbird) |

`Fastai` 是一个基于 `PyTorch` 构建的研究和学习框架。它拥有全面的文档，并且自该库早期起就为 `PyTorch` 提供了高级 API。你可以通过查阅其文档和免费在线课程，或者阅读 Jeremy Howard 和 Sylvain Gugger（O'Reilly）所著的《*Deep Learning for Coders with fastai and PyTorch*》一书，来快速掌握该框架。

`PyTorch Lightning` 也已成为 `PyTorch` 非常流行的高级编程 API 之一。它提供了训练、验证和测试循环所需的所有样板代码，同时允许你轻松地为你的方法添加自定义内容。

`Ignite` 和 `Catalyst` 也是流行的高级框架，而 `skorch` 和 `Poutyne` 则分别提供了类似 `scikit-learn` 和 `Keras` 的接口。`Hydra` 和 `higher` 用于简化复杂应用的配置。

除了高级框架，生态系统中还有支持硬件加速和优化推理的软件包。

表 8-5 提供了支持*推理加速*应用的生态系统项目列表。

`Glow` 是一个用于硬件加速器的机器学习编译器和执行引擎，它可以用作高级深度学习框架的后端。该编译器允许对神经网络图进行最先进的优化和代码生成。`Hummingbird` 是由微软开发的一个开源项目。它是一个将已训练的传统机器学习模型编译为张量计算的库，并能无缝利用 `PyTorch` 来加速传统机器学习模型。

除了加速推理，`PyTorch` 生态系统还包含用于加速训练和使用分布式训练优化模型的项目。

表 8-6 提供了支持*分布式训练和模型优化*的生态系统项目列表。

##### 表 8-6. 分布式训练和模型优化项目

| 项目 | 描述 |
|---|---|
| Ray | 用于构建和运行分布式应用的快速、简单框架 (https://pytorch.tips/ray) |
| Horovod | 用于 TensorFlow、Keras、PyTorch 和 Apache MXNet 的分布式深度学习训练框架 (https://pytorch.tips/horovod) |
| DeepSpeed | 优化库 (https://pytorch.tips/deepspeed) |
| Optuna | 自动化超参数搜索和优化 (https://pytorch.tips/optuna) |
| Polyaxon | 用于构建、训练和监控大规模深度学习应用的平台 (https://pytorch.tips/polyaxon) |
| Determined | 使用共享 GPU 和协作来训练模型的平台 (https://pytorch.tips/determined) |
| Allegro Trains | 包含深度学习实验管理器、版本控制和机器学习运维的库 (https://pytorch.tips/allegro) |

`Ray` 是一个用于构建分布式应用的 Python API，并与其他用于加速机器学习工作负载的库打包在一起。我们在第 6 章中使用了其中一个包 `Ray Tune`，在分布式系统上进行超参数调优。`Ray` 是一个非常强大的包，还可以支持可扩展的强化学习、分布式训练和可扩展的服务。`Horovod` 是另一个分布式框架。它专注于分布式训练，可以与 `Ray` 一起使用。

`DeepSpeed`、`Optuna` 和 `Allegro Trains` 也支持超参数调优和模型优化。`Polyaxon` 可用于大规模训练和监控模型，而 `Determined` 则专注于共享 GPU 以加速训练。

随着 `PyTorch` 流行度的增长，已经开发了许多专门的软件包来支持特定领域和特定工具。其中许多工具旨在改进模型或数据预处理。

表 8-7 提供了支持*建模和数据处理*的生态系统项目列表。

##### 表 8-7. 建模和数据处理项目

| 项目 | 描述 |
| :--- | :--- |
| TensorBoard | TensorBoard 的数据和模型可视化工具已集成到 PyTorch 中 (https://pytorch.tips/pytorch-tensorboard) |
| PyTorch Geometric | PyTorch 的几何深度学习扩展库 (https://pytorch.tips/geometric) |
| Pyro | 灵活且可扩展的深度概率建模 (https://pytorch.tips/pyro) |
| Deep Graph Library (DGL) | 用于实现图神经网络的库 (https://pytorch.tips/dgl) |
| MMF | Facebook 的模块化多模型深度学习（视觉和语言）框架 (https://pytorch.tips/mmf) |
| GPyTorch | 用于创建可扩展高斯过程模型的库 (https://pytorch.tips/gpytorch) |
| BoTorch | 用于贝叶斯优化的库 (https://pytorch.tips/botorch) |
| Torch Points 3D | 用于非结构化 3D 空间数据的框架 (https://pytorch.tips/torchpoints3d) |
| TensorLy | 用于张量方法和深度张量化神经网络的高级 API (https://pytorch.tips/tensorly) |
| BaaL | 实现基于贝叶斯理论的主动学习 (https://pytorch.tips/baal) |
| PennyLane | 用于量子机器学习的库 (https://pytorch.tips/pennylane) |

`TensorBoard` 是一个非常流行的可视化工具，最初为 `TensorFlow` 开发，也可用于 `PyTorch`。我们将在本章后面介绍这个工具及其 `PyTorch` API。

`PyTorch Geometric`、`Pyro`、`GPyTorch`、`BoTorch` 和 `BaaL` 都支持不同类型的建模，例如几何、概率、高斯建模和贝叶斯优化。

Facebook 的 `MMF` 是一个功能丰富的多模态建模包，而 `Torch Points 3D` 可用于建模通用的 3D 空间数据。

`PyTorch` 作为工具的成熟度和稳定性体现在用于支持安全性和隐私性的软件包的出现上。随着法规要求系统在这些领域合规，安全性和隐私性问题变得越来越重要。

表 8-8 提供了支持安全性和隐私性的生态系统项目列表。

##### 表 8-8. 安全性和隐私性项目

| 项目 | 描述 |
| --- | --- |
| AdverTorch | 用于对抗样本和防御攻击的模块 |
| PySyft | 用于模型加密和隐私的库 (https://pytorch.tips/pysyft) |
| Opacus | 用于使用差分隐私训练模型的库 (https://pytorch.tips/opacus) |
| CrypTen | 用于保护隐私的机器学习框架 (https://pytorch.tips/crypten) |

`PySyft`、`Opacus` 和 `CrypTen` 是支持安全性和隐私性的 `PyTorch` 包。它们添加了保护和加密模型以及用于创建模型的数据的功能。

深度学习常常看起来像一个黑匣子，开发者不知道模型为何做出某些决策。然而，如今这种缺乏透明度的情况已不再可接受：人们越来越意识到，公司及其高管必须对其算法的公平性和运作负责。模型可解释性对于研究人员、开发者和公司高管理解模型为何产生其结果非常重要。

表 8-9 显示了支持*模型可解释性*的生态系统项目。

##### 表 8-9. 模型可解释性项目

| 项目 | 描述 |
| :--- | :--- |
| Captum | 用于模型可解释性的库 (https://pytorch.tips/captum) |
| Visual attribution | 用于模型可解释性的最新视觉归因方法的 PyTorch 实现 (https://pytorch.tips/visual-attribution) |

目前，`Captum` 是支持模型可解释性的首要 `PyTorch` 项目。`Visual attribution` 包对于解释计算机视觉模型和识别图像显著性非常有用。随着该领域的发展，肯定会有更多项目进入这个空间。

如你所见，`PyTorch` 生态系统包含广泛的开源项目，可以以多种不同方式为你提供帮助。也许你正在从事一个可以造福其他研究人员的项目。如果你想让你的项目成为官方 `PyTorch` 生态系统的一部分，请访问 [PyTorch 生态系统申请页面](https://pytorch.org/ecosystem/)。

在考虑申请时，`PyTorch` 团队会寻找满足以下要求的项目：

#### 用于图像和视频的 Torchvision

我们在本书中已经使用过 `Torchvision`，它是用于计算机视觉研究的最强大、最有用的 `PyTorch` 库之一。从技术上讲，`Torchvision` 包是 `PyTorch` 项目的一部分。它包含一系列流行的数据集、模型架构和常见的图像变换。

##### 数据集与 I/O

`Torchvision` 提供了大量数据集。它们包含在 `torchvision.datasets` 库中，可以通过创建数据集对象来访问，如以下代码所示：

```python
import torchvision

train_data = torchvision.datasets.CIFAR10(
    root=".",
    train=True,
    transform=None,
    download=True)
```

你只需调用构造函数并传入相应的选项即可。此代码使用训练数据从 CIFAR-10 数据集创建一个数据集对象，且不应用任何变换。它会在当前目录中查找数据集文件，如果文件不存在，则会下载它们。

表 8-10 提供了 `Torchvision` 中可用数据集的完整列表。

**表 8-10. Torchvision 数据集**

| 数据集 | 描述 |
|---|---|
| CelebA | 大规模人脸属性数据集，包含超过 200,000 张名人图片，每张图片有 40 个属性标注。 |
| CIFAR-10 | CIFAR-10 数据集，包含 60,000 张 32 × 32 的彩色图像，分为 10 个类别，其中 50,000 张用于训练，10,000 张用于测试。同样提供具有 100 个类别的 CIFAR-100 数据集。 |
| Cityscapes | 大规模数据集，包含在 50 个不同城市街道场景中录制的视频序列，并带有标注。 |
| COCO | 大规模目标检测、分割和图像描述数据集。 |
| DatasetFolder | 用于从文件夹结构中的文件创建任何数据集。 |
| EMNIST | MNIST 的扩展，包含手写字母。 |
| FakeData | 一个假数据集，返回随机生成的 PIL 图像。 |
| Fashion-MNIST | Zalando 的服装图像数据集，符合 MNIST 格式（60,000 个训练样本，10,000 个测试样本，28 × 28 灰度图像，10 个类别）。 |
| Flickr | Flickr 8,000 张图像数据集。 |
| HMDB51 | 大型人体动作视频序列数据库。 |
| ImageFolder | 用于从文件夹结构中的文件创建图像数据集。 |
| ImageNet | 图像分类数据集，包含 14,197,122 张图像和 21,841 个词组。 |
| Kinetics-400 | 大规模动作识别视频数据集，包含 650,000 个 10 秒的视频片段，涵盖多达 700 种人类动作类别，如演奏乐器、握手和拥抱。 |
| KMNIST | Kuzushiji-MNIST，是 MNIST 数据集的直接替代品（70,000 张 28 × 28 灰度图像），其中每个字符代表平假名的 10 行之一。 |
| LSUN | 10 个场景类别和 20 个物体类别，每个类别各有一百万张带标签的图像。 |
| MNIST | 手写单个数字，为 28 × 28 灰度图像，包含 60,000 个训练样本和 10,000 个测试样本。 |
| Omniglot | 人类生成的数据集，包含来自 50 个不同字母表的 1,623 个不同的手写字符。 |



# Torchvision 数据集与模型

## 数据集

Torchvision 提供了多种内置数据集，以下是一些常用的数据集及其简要描述：

| 数据集 | 描述 |
|---|---|
| PhotoTour | 照片旅游数据集，包含 1,024 × 1,024 的位图图像，每张图像包含一个 16 × 16 的图像块阵列。 |
| Places365 | 包含 1000 万张图像的数据集，涵盖 400 多个独特的场景类别，每个类别有 5,000 到 30,000 张训练图像。 |
| QMNIST | Facebook 的项目，旨在从 NIST 特别数据库 19 中的原始数据生成 MNIST 数据集。 |
| SBD | 语义边界数据集，包含来自 11,355 张图像的语义分割标注。 |
| SBU | 石溪大学（SBU）带标题的照片数据集，包含超过 100 万张带标题的图像。 |
| STL10 | 类似 CIFAR-10 的数据集，用于无监督学习。包含 10 个类别，96 × 96 彩色图像，其中 5,000 张用于训练，8,000 张用于测试，以及 100,000 张未标记图像。 |
| SVHN | 街景门牌号码数据集，类似于 MNIST，但数据量是其 10 倍，且为自然场景彩色图像。 |
| UCF101 | 动作识别数据集，包含来自 101 个动作类别的 13,320 个视频。 |
| USPS | 16 × 16 手写文本图像数据集，包含 10 个类别，7,291 张训练图像和 2,007 张测试图像。 |
| VOC | PASCAL 视觉目标类别图像数据集，用于目标类别识别。2012 版本包含 20 个类别，11,530 张训练/验证图像，带有 27,450 个感兴趣区域（ROI）标注对象和 6,929 个分割。 |

Torchvision 不断添加更多数据集。要获取最新列表，请访问 [Torchvision 文档](https://pytorch.org/vision/stable/index.html)。

## 模型

Torchvision 还提供了广泛的模型列表，包含模型架构和预训练权重（如果可用）。通过调用相应的构造函数可以轻松创建模型对象，如下所示：

```python
import torchvision

model = torchvision.models.vgg16(pretrained=False)
```

此代码创建了一个具有随机权重的 VGG16 模型，因为未使用预训练权重。你可以使用类似的构造函数并设置适当的参数来实例化许多不同的计算机视觉模型。Torchvision 使用 PyTorch `torch.utils.model_zoo` 提供预训练模型。可以通过传递 `pretrained=True` 来构建它们。

表 8-11 按类别提供了 Torchvision 中包含的模型的完整列表。这些模型在研究界广为人知，表格中包含了与每个模型相关的研究论文的参考文献。

**表 8-11. Torchvision 模型**

| 模型 | 论文 |
|---|---|
| **分类** | |
| AlexNet | "One Weird Trick for Parallelizing Convolutional Neural Networks," by Alex Krizhevsky |
| VGG | "Very Deep Convolutional Networks for Large-Scale Image Recognition," by Karen Simonyan and Andrew Zisserman |
| ResNet | "Deep Residual Learning for Image Recognition," by Kaiming He et al. |
| SqueezeNet | "SqueezeNet: AlexNet-Level Accuracy with 50x Fewer Parameters and <0.5MB Model Size," by Forrest N. Iandola et al. |
| DenseNet | "Densely Connected Convolutional Networks," by Gao Huang et al. |
| Inception v3 | "Rethinking the Inception Architecture for Computer Vision," by Christian Szegedy et al. |
| GoogLeNet | "Going Deeper with Convolutions," by Christian Szegedy et al. |
| ShuffleNet v2 | "ShuffleNet V2: Practical Guidelines for Efficient CNN Architecture Design," by Ningning Ma et al. |
| MobileNet v2 | "MobileNetV2: Inverted Residuals and Linear Bottlenecks," by Mark Sandler et al. |
| ResNeXt | "Aggregated Residual Transformations for Deep Neural Networks," by Saining Xie et al. |
| Wide ResNet | "Wide Residual Networks," by Sergey Zagoruyko and Nikos Komodakis |
| MNASNet | "MnasNet: Platform-Aware Neural Architecture Search for Mobile," by Mingxing Tan et al. |
| **语义分割** | |
| FCN ResNet50 | "Fully Convolutional Networks for Semantic Segmentation," by Jonathan Long et al. |
| FCN ResNet101 | 同上 |
| DeepLabV3 ResNet50 | "Rethinking Atrous Convolution for Semantic Image Segmentation," by Liang-Chieh Chen et al. |
| DeepLabV3 ResNet101 | 同上 |
| **目标检测** | |
| Faster R-CNN ResNet-50 | "Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks," by Shaoqing Ren et al. |
| Mask R-CNN ResNet-50 FPN | "Mask R-CNN," by Kaiming He et al. |
| **视频分类** | |
| ResNet 3D 18 | "A Closer Look at Spatiotemporal Convolutions for Action Recognition," by Du Tran et al. |
| ResNet MC 18 | 同上 |
| ResNet (2+1)D | 同上 |

Torchvision 也在不断添加新的计算机视觉模型。要获取最新列表，请访问 [Torchvision 文档](https://pytorch.org/vision/stable/index.html)。

## 变换、操作和实用工具

Torchvision 还提供了一套全面的变换、操作和实用工具，以协助图像预处理和数据准备。应用变换的一种常见方法是将变换组合成一个组合，并将此变换对象传递给数据集构造函数，如以下代码所示：

```python
from torchvision import transforms, datasets

train_transforms = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize(
        (0.4914, 0.4822, 0.4465),
        (0.2023, 0.1994, 0.2010)),
])

train_data = datasets.CIFAR10(
```

**表 8-12. Torchvision transforms**

| Transform | 描述 |
|---|---|
| **操作变换** | |
| Compose() | 基于一系列其他变换创建一个变换 |
| CenterCrop(size) | 使用给定尺寸在图像中心进行裁剪 |
| ColorJitter(brightness=0, contrast=0, saturation=0, hue=0) | 随机改变图像的亮度、对比度、饱和度和色调 |
| FiveCrop(size) | 将图像裁剪为四个角和中心区域 |
| Grayscale(num_output_channels=1) | 将彩色图像转换为灰度图 |
| Pad(padding, fill=0, padding_mode=constant) | 使用给定值填充图像边缘 |
| RandomAffine(degrees, translate=None, scale=None, shear=None, resample=0, fill_color=0) | 随机应用仿射变换 |
| RandomApply(transforms, p=0.5) | 以给定概率随机应用一系列变换 |
| RandomCrop(size, padding=None, pad_if_needed=False, fill=0, padding_mode=constant) | 在随机位置裁剪图像 |
| RandomGrayscale(p=0.1) | 以给定概率随机将图像转换为灰度图 |
| RandomHorizontalFlip(p=0.5) | 以给定概率随机水平翻转图像 |
| RandomPerspective(distortion_scale=0.5, p=0.5, interpolation=2, fill=0) | 应用随机透视变换 |
| RandomResizedCrop(size, scale=(0.08, 1.0), ratio=(0.75, 1.3333333333333333), interpolation=2) | 以随机尺寸和宽高比调整图像大小 |
| RandomRotation(degrees, resample=False, expand=False, center=None, fill=None) | 随机旋转图像 |
| RandomVerticalFlip(p=0.5) | 以给定概率随机垂直翻转图像 |
| Resize(size, interpolation=2) | 将图像调整为随机大小 |
| TenCrop(size, vertical_flip=False) | 将图像裁剪为四个角和中心区域，并额外提供每个区域的翻转版本 |
| GaussianBlur(kernel_size, sigma=(0.1, 2.0)) | 应用具有随机核的高斯模糊 |
| **转换变换** | |
| ToPILImage(mode=None) | 将张量或 `numpy.ndarray` 转换为 PIL 图像 |
| ToTensor() | 将 PIL 图像或 `ndarray` 转换为张量 |
| **通用变换** | |
| Lambda(lambda) | 应用用户定义的 `lambda` 作为变换 |

大多数变换可以处理形状为 `[..., C, H, W]` 的张量或 PIL 格式图像，其中 `...` 表示任意数量的前导维度。然而，一些变换仅适用于 PIL 图像或张量图像数据。

表 8-13 中列出的变换仅适用于 PIL 图像。这些变换目前不被 TorchScript 支持。

**表 8-13. Torchvision 仅限 PIL 的变换**

| Transform | 描述 |
|---|---|
| RandomChoice(transforms) | 从列表中随机选择一个变换并应用 |
| RandomOrder(transforms) | 以随机顺序应用一系列变换 |

表 8-14 中列出的变换仅适用于张量图像。

**表 8-14. Torchvision 仅限张量的变换**

| Transform | 描述 |
|---|---|
| LinearTransformation(transformation_matrix, mean_vector) | 基于离线计算的方阵变换矩阵和均值向量，对张量图像应用线性变换。 |
| Normalize(mean, std, inplace=False) | 使用给定的均值和标准差对张量图像进行归一化。 |
| RandomErasing(p=0.5, scale=(0.02, 0.33), ratio=(0.3, 3.3), value=0, inplace=False) | 随机选择一个矩形区域并擦除其像素。 |
| ConvertImageDtype(dtype: torch.dtype) | 将张量图像转换为新的数据类型，并自动缩放其值以匹配该类型 |

> 注意
>
> 在为 C++ 用途编写脚本时，请使用 `torch.nn.Sequential()` 而不是 `torchvision.transforms.Compose()`。以下代码展示了一个示例：

```python
>>> transforms = torch.nn.Sequential(
        transforms.CenterCrop(10),
        transforms.Normalize(
            (0.485, 0.456, 0.406), (0.229, 0.224,
            0.225)),
    )

>>> scripted_transforms = torch.jit.script(transforms)
```

前面表格中列出的许多变换都包含一个用于指定参数的随机数生成器。例如，`RandomResizedCrop()` 会将图像裁剪为随机大小和宽高比。

Torchvision 还在 `torchvision.transforms.functional` 包中提供了函数式变换。你可以使用这些变换来执行你选择的特定参数集的变换。例如，你可以调用 `torchvision.transforms.functional.adjust_brightness()` 来调整一张或多张图像的亮度。

**表 8-15. Torchvision 函数式变换**

| 函数式变换和工具 |
|---|
| adjust_brightness(img: torch.Tensor, brightness_factor: float) |
| adjust_contrast(img: torch.Tensor, contrast_factor: float) |
| adjust_gamma(img: torch.Tensor, gamma: float, gain: float = 1) |
| adjust_hue(img: torch.Tensor, hue_factor: float) → torch.Tensor |
| adjust_saturation(img: torch.Tensor, saturation_factor: float) |
| affine(img: torch.Tensor, angle: float, translate: List[int], scale: float, shear: List[float], resample: int = 0, fillcolor: Optional[int] = None) |
| center_crop(img: torch.Tensor, output_size: List[int]) |
| convert_image_dtype(image: torch.Tensor, dtype: torch.dtype = torch.float32) |
| crop(img: torch.Tensor, top: int, left: int, height: int, width: int) |
| erase(img: torch.Tensor, i: int, j: int, h: int, w: int, v: torch.Tensor, inplace: bool = False) |
| five_crop(img: torch.Tensor, size: List[int]) |
| gaussian_blur(img: torch.Tensor, kernel_size: List[int], sigma: Optional[List[float]] = None) |
| hflip(img: torch.Tensor) |
| normalize(tensor: torch.Tensor, mean: List[float], std: List[float], inplace: bool = False) |
| pad(img: torch.Tensor, padding: List[int], fill: int = 0, padding_mode: str = constant) |
| perspective(img: torch.Tensor, startpoints: List[List[int]], endpoints: List[List[int]], interpolation: int = 2, fill: Optional[int] = None) |
| pil_to_tensor(pic) |
| resize(img: torch.Tensor, size: List[int], interpolation: int = 2) |



# Torchvision 函数式操作

| `resized_crop(img: torch.Tensor, top: int, left: int, height: int, width: int, size: List[int], interpolation: int = 2)` |
| `rgb_to_grayscale(img: torch.Tensor, num_output_channels: int = 1)` |
| `rotate(img: torch.Tensor, angle: float, resample: int = 0, expand: bool = False, center: Optional[List[int]] = None, fill: Optional[int] = None)` |
| `ten_crop(img: torch.Tensor, size: List[int], vertical_flip: bool = False)` |
| `to_grayscale(img, num_output_channels=1)` |
| `to_pil_image(pic, mode=None)` |
| `to_tensor(pic)` |
| `vflip(img: torch.Tensor)` |
| `utils.save_image(tensor: Union[torch.Tensor, List[torch.Tensor]], fp: Union[str, pathlib.Path, BinaryIO], nrow: int = 8, padding: int = 2, normalize: bool = False, range: Optional[Tuple[int, int]] = None, scale_each: bool = False, pad_value: int = 0, format: Optional[str] = None)` |
| `utils.make_grid(tensor: Union[torch.Tensor, List[torch.Tensor]], nrow: int = 8, padding: int = 2, normalize: bool = False, range: Optional[Tuple[int, int]] = None, scale_each: bool = False, pad_value: int = 0)` |

如上表所示，Torchvision 提供了一套强大的函数式操作，你可以用来处理图像数据。每个操作都有自己的一组参数，用于精细控制。

此外，Torchvision 还提供了便于 I/O 和操作的函数。表 8-16 列出了其中一些函数。

## 表 8-16. Torchvision 用于 I/O 和操作的函数

| 函数 |
|---|
| **视频** |
| `io.read_video(filename: str, start_pts: int = 0, end_pts: Optional[float] = None, pts_unit: str = pts)` |
| `io.read_video_timestamps(filename: str, pts_unit: str = pts)` |
| `io.write_video(filename: str, video_array: torch.Tensor, fps: float, video_codec: str = libx264, options: Optional[Dict[str, Any]] = None)` |
| **细粒度视频** |
| `io.VideoReader(path, stream=video)` |

### 函数

#### 图像

```
io.decode_image(input: torch.Tensor)
io.encode_jpeg(input: torch.Tensor, quality: int = 75)
io.read_image(path: str)
io.write_jpeg(input: torch.Tensor, filename: str, quality: int = 75)
io.encode_png(input: torch.Tensor, compression_level: int = 6)
io.write_png(input: torch.Tensor, filename: str, compression_level: int = 6)
```

提供上述函数是为了让你能够快速读写多种格式的视频和图像文件。它们允许你加速图像和视频处理，而无需从头编写这些函数。

如你所见，Torchvision 是一个功能丰富、支持良好且成熟的 PyTorch 包。本节提供了 Torchvision API 的快速参考。在下一节中，我们将探索另一个用于 NLP 和文本应用的流行 PyTorch 包，名为 Torchtext。

## 用于 NLP 的 Torchtext

Torchtext 包包含一系列用于 NLP 的数据处理工具和流行数据集。Torchtext API 与 Torchvision API 略有不同，但整体方法是相同的。

### 创建数据集对象

首先，你需要创建一个数据集并描述一个预处理流程，就像我们使用 Torchvision transforms 所做的那样。Torchtext 提供了一组开箱即用的知名数据集。例如，我们可以按照以下代码加载 IMDb 数据集：

```
from torchtext.datasets import IMDB

train_iter, test_iter = IMDB(split=('train', 'test'))

next(train_iter)
# out:
# ('neg',
# 'I rented I AM CURIOUS-YELLOW ...')
```

我们自动创建一个迭代器，并可以使用 `next()` 访问数据。

> **警告**
>
> Torchtext 在 PyTorch 1.8 中显著更改了其 API。如果本节中的代码返回错误，你可能需要升级你的 PyTorch 版本。

### 预处理数据

Torchtext 还提供了预处理文本和创建数据管道的功能。预处理任务可能包括定义分词器、词汇表和数值嵌入。

在新的 Torchtext API 中，你可以使用 `data.get_tokenizer()` 函数访问不同的分词器，如以下代码所示：

```
from torchtext.data.utils import get_tokenizer

tokenizer = get_tokenizer('basic_english')
```

在新 API 中创建词汇表也很灵活。你可以直接使用 `Vocab` 类构建词汇表，如以下代码所示：

```
from collections import Counter
from torchtext.vocab import Vocab

train_iter = IMDB(split='train')
counter = Counter()
for (label, line) in train_iter:
    counter.update(tokenizer(line))
vocab = Vocabulary(counter,
                   min_freq=10,
                   specials=('<unk>',
                             '<bos>',
                             '<eos>',
                             '<pad>'))
```

如你所见，我们可以设置 `min_freq` 来指定词汇表中的截止频率。我们还可以将标记分配给特殊符号，如 `<bos>` 和 `<eos>`，如 `Vocab` 类的构造函数所示。

另一个有用的功能是为文本和标签定义转换，如以下代码所示：

```
text_transform = lambda x: [vocab['<bos>']] \
    + [vocab[token] \
        for token in tokenizer(x)] + [vocab['<eos>']]

label_transform = lambda x: 1 \
    if x == 'pos' else 0

print(text_transform("programming is awesome"))
# out: [1, 8320, 12, 1156, 2]
```

我们将文本字符串传递给转换函数，并使用词汇表和分词器来预处理数据。

### 创建用于批处理的 Dataloader

现在我们已经加载并预处理了数据，最后一步是创建一个 dataloader 来从数据集中采样和批处理数据。我们可以使用以下代码创建一个 dataloader：

```
from torch.utils.data import DataLoader

train_iter = IMDB(split='train')
train_dataloader = DataLoader(
    list(train_iter),
    batch_size=8,
    shuffle=True)

# for text, label in train_dataloader
```

你可能注意到这段代码与我们在 Torchvision 中创建 dataloader 的代码相似。我们不是传入数据集对象，而是将 `train_iter` 转换为 `list()` 后传入。`DataLoader()` 构造函数还接受 `batch_sampler` 和 `collate_fcn` 参数（未在前面的代码中显示；请参阅文档），因此你可以自定义数据集的采样和整理方式。创建 dataloader 后，使用它来训练你的模型，如前面的代码注释所示。

Torchtext 有许多有用的功能。让我们探索一下 API 中可用的内容。

### 数据 (torchtext.data)

`torchtext.data` API 提供了在 PyTorch 中创建基于文本的数据集对象的函数。表 8-17 列出了 `torchtext.data` 中可用的函数。

#### 表 8-17. Torchtext 数据

| 函数 | 描述 |
|---|---|
| **torchtext.data.utils** | |
| `get_tokenizer(tokenizer, language=en)` | 为字符串句子生成分词器函数 |
| `ngrams_iterator(token_list, ngrams)` | 返回一个迭代器，该迭代器生成给定的标记及其 n-gram |
| **torchtext.data.functional** | |
| `generate_sp_model(filename, vocab_size=20000, model_type=unigram, model_prefix=m_user)` | 训练一个 SentencePiece 分词器 |
| `load_sp_model(spm)` | 从文件加载 SentencePiece 模型 |
| `sentencepiece_numericalizer(sp_model)` | 创建一个生成器，该生成器接收一个文本句子，并根据 SentencePiece 模型输出相应的标识符 |
| `sentencepiece_tokenizer(sp_model)` | 创建一个生成器，该生成器接收一个文本句子，并根据 SentencePiece 模型输出相应的标记 |
| `custom_replace(replace_pattern)` | 作为转换函数来转换文本字符串 |
| `simple_space_split(iterator)` | 作为转换函数，按空格分割文本字符串 |
| `numericalize_tokens_from_iterator(vocab, iterator, removed_tokens=None)` | 从带有词汇表的标记迭代器中生成标识符列表 |
| **torchtext.data.metrics** | |
| `bleu_score(candidate_corpus, references_corpus, max_n=4, weights=[0.25, 0.25, 0.25, 0.25])` | 计算候选翻译语料库和参考翻译语料库之间的 BLEU 分数 |

如你所见，`torchtext.data` 子模块支持基于字段创建数据集对象以及加载、预处理和迭代批处理的函数。接下来，让我们看看 Torchtext 库中提供了哪些 NLP 数据集。

### 数据集 (torchtext.datasets)

Torchtext 支持从流行论文和研究中加载数据集。你可以找到用于语言建模、情感分析、文本分类、问题分类、蕴含、机器翻译、序列标注、问答和无监督学习的数据集。

表 8-18 提供了 Torchtext 中包含的数据集的全面列表。

#### 表 8-18. Torchtext 数据集

| 函数 | 描述 |
|---|---|
| **文本分类** | |
| `TextClassificationDataset(vocab, data, labels)` | 通用文本分类数据集 |
| `IMDB(root=.data, split=(train, test))` | 二元情感分析数据集，包含来自 IMDb 的 50,000 条标记为正面或负面的评论 |
| `AG_NEWS(root=.data, split=(train, test))` | 标记有四个主题的新闻文章数据集 |
| `SogouNews(root=.data, split=(train, test))` | 标记有五个主题的新闻文章数据集 |
| `DBpedia(root=.data, split=(train, test))` | 标记有 14 个类别的新闻文章数据集 |
| `YelpReviewPolarity(root=.data, split=(train, test))` | 包含 500,000 条 Yelp 评论的二元分类数据集 |
| `YelpReviewFull(root=.data, split=(train, test))` | 包含 500,000 条 Yelp 评论的细粒度（五类）分类数据集 |
| `YahooAnswers(root=.data, split=(train, test))` | 标记为 10 个不同类别的 Yahoo 答案数据集 |
| `AmazonReviewPolarity(root=.data, split=(train, test))` | 二元分类的 Amazon 评论数据集 |
| `AmazonReviewFull(root=.data, split=(train, test))` | 细粒度（五类）分类的 Amazon 评论数据集 |
| **语言建模** | |
| `LanguageModelingDataset(path, text_field, newline_eos=True, encoding=utf-8, **kwargs)` | 通用语言建模数据集类 |
| `WikiText2(root=.data, split=(train, valid, test))` | WikiText 长期依赖语言建模数据集，包含从维基百科中经过验证的“良好”和“特色”文章集中提取的超过 1 亿个标记 |
| `WikiText103(root=.data, split=(train, valid, test))` | 更大的 WikiText 数据集 |
| `PennTreebank(root=.data, split=(train, valid, test))` | 一个相对较小的数据集，最初为词性标注创建 |
| **机器翻译** | |
| `TranslationDataset(path, exts, fields, **kwargs)` | 通用翻译数据集类 |
| `IWSLT2016(root=.data, split=(train, valid, test), language_pair=(de, en), valid_set=tst2013, test_set=tst2014)` | 国际口语翻译会议 (IWSLT) 2016 TED 演讲翻译任务 |
| `IWSLT2017(root=.data, split=(train, valid, test), language_pair=(de, en))` | 国际口语翻译会议 (IWSLT) 2017 TED 演讲翻译任务 |
| **序列标注** | |
| `SequenceTaggingDataset(path, fields, encoding=utf-8, separator=t, **kwargs)` | 通用序列标注数据集类 |
| `UDPOS(root=.data, split=(train, valid, test))` | 通用依赖关系版本2词性标注数据 |
| `CoNLL2000Chunking(root=.data, split=(train, test))` | 下载并加载计算语言学习会议（CoNLL）2000分块数据集的命令 |
| **问答** | |
| `SQuAD1(root=.data, split=(train, dev))` | 创建斯坦福问答数据集（SQuAD）1.0，这是一个由众包工作者针对一组维基百科文章提出问题的阅读理解数据集 |
| `SQuAD2(root=.data, split=(train, dev))` | 创建斯坦福问答数据集（SQuAD）2.0，该数据集通过添加超过50,000个无法回答的问题扩展了1.0数据集 |

Torchtext的开发者们一直在添加新的数据集。要获取最新的列表，请访问[Torchtext数据集文档](https://pytorch.org/text/stable/datasets.html)。



一旦你加载了数据，无论是来自现有数据集还是你创建的数据集，在训练模型和运行推理之前，你都需要将文本数据转换为数值数据。为此，我们使用词汇表和词嵌入来提供执行这些转换的映射。接下来，我们将研究用于支持词汇表的`Torchtext`函数。

### 词汇表（`torchtext.vocab`）

`Torchtext`为流行的词汇表提供了通用类和特定类。表8-19列出了`torchtext.vocab`中支持词汇表创建和使用的类。

**表8-19. Torchtext词汇表**

| 函数 | 描述 |
|---|---|
| **词汇表类** | |
| `Vocab(counter, max_size=None, min_freq=1, specials=(<unk>, <pad>), vectors=None, unk_init=None, vectors_cache=None, specials_first=True)` | 定义一个词汇表对象，用于将字段数值化 |
| `SubwordVocab(counter, max_size=None, specials=<pad>, vectors=None, unk_init=<method zero_of torch._C._TensorBase objects>)` | 从`collections.Counter`创建一个`revtok`子词词汇表 |
| `Vectors(name, cache=None, url=None, unk_init=None, max_vectors=None)` | 词向量嵌入的通用类 |
| **预训练词嵌入** | |
| `GloVe(name=840B, dim=300, **kwargs)` | 全局向量（GloVe）模型，用于分布式词表示，由斯坦福大学开发 |
| `FastText(language=en, **kwargs)` | 由Facebook的AI研究实验室创建的294种语言的预训练词嵌入 |
| `CharNGram(**kwargs)` | CharNGram嵌入，一种用于学习基于字符的组合模型以嵌入文本序列的简单方法 |
| **杂项** | |
| `build_vocab_from_iterator(iterator, num_lines=None)` | 通过循环遍历迭代器来构建词汇表 |

如你所见，`Torchtext`提供了一套强大的功能来支持基于文本的建模和自然语言处理研究。更多信息，请访问`Torchtext`文档。

无论你是在为自然语言处理、计算机视觉还是其他领域开发深度学习模型，能够在开发过程中可视化模型、数据和性能指标都是很有帮助的。在下一节中，我们将探索另一个强大的可视化包——TensorBoard。

### 用于可视化的TensorBoard

TensorBoard是PyTorch主要竞争对手深度学习框架TensorFlow中包含的一个可视化工具包。PyTorch没有开发自己的可视化工具包，而是集成了TensorBoard并原生地利用其可视化功能。

使用TensorBoard，你可以可视化学习曲线、标量数据、模型架构、权重分布和3D数据嵌入，以及跟踪超参数实验结果。本节将向你展示如何在PyTorch中使用TensorBoard，并提供TensorBoard API的参考。

TensorBoard应用程序在本地或远程服务器上运行，显示和用户界面在浏览器中运行。我们也可以在Jupyter Notebook或Google Colab中运行TensorBoard。

我将在本书中使用Colab来演示TensorBoard的功能，但在本地或云端远程运行的过程非常相似。Colab预装了TensorBoard，你可以直接在单元格中使用魔术命令运行它，如下所示：

```
%load_ext tensorboard
%tensorboard --logdir ./runs/
```

首先我们加载`tensorboard`扩展，然后运行`tensorboard`并指定保存事件文件的日志目录。事件文件保存来自PyTorch的数据，这些数据将在TensorBoard应用程序中显示。

由于我们还没有创建任何事件文件，你将看到一个空的显示，如图8-1所示。

![](img/c0994f9ba0c2846e753d92f03dd1981c_275_0.png)

通过点击右上角菜单中`INACTIVE`旁边的箭头，你将看到可能的显示选项卡。一个常用的显示选项卡是`SCALARS`选项卡。此选项卡可以显示随时间变化的任何标量值。我们经常使用`SCALARS`显示来查看损失和准确率的训练曲线。让我们看看如何在PyTorch代码中为TensorBoard保存标量值。

> **注意**
> PyTorch与TensorBoard的集成最初是由一个名为TensorBoardX的开源项目实现的。此后，TensorBoard支持已作为`torch.utils.tensorboard`包集成到PyTorch项目中，并由PyTorch开发团队积极维护。

首先，让我们导入PyTorch的TensorBoard接口并设置PyTorch以与TensorBoard一起使用，如下所示：

```
from torch.utils.tensorboard import SummaryWriter

writer = SummaryWriter()
```

`writer`默认将输出到`./runs/`目录。

我们只需从PyTorch `tensorboard`包导入`SummaryWriter`类并实例化一个`SummaryWriter`对象。要将数据写入TensorBoard，我们只需调用`SummaryWriter`对象的方法。为了在模型训练时保存损失值，我们使用`add_scalar()`方法，如下所示：

```
N_EPOCHS = 10
for epoch in range(N_EPOCHS):

    epoch_loss = 0.0
    for inputs, labels in trainloader:
        inputs = inputs.to(device)
        labels = labels.to(device)

        optimizer.zero_grad()

        outputs = model(inputs)
        loss = criterion(outputs, labels)

        loss.backward()
        optimizer.step()

        epoch_loss += loss.item()
    print("Epoch: {} Loss: {}".format(epoch,
        epoch_loss/len(trainloader)))
    writer.add_scalar('Loss/train',
        epoch_loss/len(trainloader), epoch)
```

将`loss.item()`记录为事件到`tensorboard`。

这只是一个示例训练循环。你可以假设模型已经定义，`trainloader`已经创建。这段代码不仅在每个epoch打印损失，还将其记录到`tensorboard`事件中。我们可以刷新前一个单元格中的TensorBoard应用程序，或者使用`%tensorboard`命令创建另一个全新的单元格。

#### 使用SCALARS绘制学习曲线

TensorBoard提供了绘制一个或多个标量值随时间变化的能力。这在深度学习开发中非常有用，可以在模型训练时显示指标。通过查看损失或准确率等指标，可以很容易地看出模型的训练是否稳定并持续改进。

图8-2展示了使用TensorBoard绘制学习曲线的示例显示。

你可以通过滑动平滑因子与显示进行交互，也可以通过将鼠标悬停在图表上来查看每个epoch的曲线。TensorBoard允许你应用平滑处理来消除不稳定性并显示整体进展。

![](img/c0994f9ba0c2846e753d92f03dd1981c_278_0.png)

**图8-2. TensorBoard学习曲线**

#### 使用GRAPHS可视化模型架构

TensorBoard的另一个有用功能是使用图来可视化你的深度学习模型。要将图保存到事件文件，我们将使用`add_graph()`方法，如下所示：

```
model = vgg16(preTrained=True)
writer.add_graph(model)
```

在这段代码中，我们实例化了一个VGG16模型并将模型写入事件文件。我们可以通过刷新现有的TensorBoard单元格或创建一个新的单元格来显示模型图。图8-3展示了TensorBoard中的图可视化工具。

#### 包含图像、文本和投影器的数据

你也可以使用TensorBoard查看不同类型的数据，例如图像、文本和3D嵌入。在这些情况下，你将分别使用`add_image()`、`add_text()`和`add_projection()`方法将数据写入事件文件。

图8-4展示了来自Fashion-MNIST数据集的一批图像数据。

通过检查图像数据批次，你可以验证数据是否符合预期，或者识别数据或结果中的错误。TensorBoard还提供了收听音频数据、显示文本数据以及查看多维数据或数据嵌入的3D投影的功能。

#### 使用DISTRIBUTIONS和HISTOGRAMS查看权重分布

TensorBoard的另一个有用功能是能够显示分布和直方图。这使你可以查看大量数据，以验证预期行为或识别问题。

模型开发中的一个常见任务是确保你避免*梯度消失问题*。当模型权重变为零或接近零时，就会发生梯度消失。当这种情况发生时，神经元实际上会死亡，无法再被更新。

如果我们可视化权重的分布，就很容易看到何时有大部分权重值已经达到零。

图8-5展示了TensorBoard中的`DISTRIBUTIONS`选项卡。在这里，我们可以检查权重值的分布。

如图8-5所示，TensorBoard可以以3D形式显示分布，因此很容易看到分布随时间或每个epoch的变化情况。

#### 使用HPARAMS查看超参数

在运行深度学习实验时，很容易忘记用于尝试假设的不同超参数集。TensorBoard提供了一种在每次实验期间跟踪超参数值的方法，并将这些值及其结果制成表格。

图8-6展示了我们如何跟踪实验及其相应超参数和结果的示例。

在`HPARAMS`选项卡中，你可以以表格视图、平行坐标视图或散点图矩阵视图查看结果。每个实验由其会话组名称、超参数（如`dropout`百分比和优化器算法）以及结果指标（如准确率）来标识。`HPARAMS`表格可帮助你跟踪实验和结果。

当你完成向TensorBoard事件文件写入数据后，你应该使用`close()`方法，如下所示：

```
writer.close()
```

这将调用析构函数并释放用于摘要写入器的任何内存。

#### TensorBoard API

PyTorch TensorBoard API非常简单。它作为`torch.utils`包的一部分包含在`torch.utils.tensorboard`中。表8-20显示了用于将PyTorch与TensorBoard接口的函数的完整列表。

**表8-20. PyTorch TensorBoard API**

| 方法 | 描述 |
| :--- | :--- |
| `SummaryWriter(log_dir=None, comment='', purge_step=None, max_queue=10, flush_secs=120, filename_suffix='')` | 创建一个`SummaryWriter`对象 |
| `flush()` | 将事件文件刷新到磁盘；确保所有待处理事件都已写入磁盘 |
| `close()` | 释放`SummaryWriter`对象并关闭事件文件 |
| `add_scalar(tag, scalar_value, global_step=None, walltime=None)` | 将标量写入事件文件 |
| `add_scalars(main_tag, tag_scalar_dict, global_step=None, walltime=None)` | 将多个标量写入事件文件，以在同一图表上显示多个标量 |
| `add_custom_scalars(layout)` | 通过收集标量中的图表标签来创建特殊图表 |
| `add_histogram(tag, values, global_step=None, bins=tensorflow, walltime=None, max_bins=None)` | 写入用于直方图显示的数据 |
| `add_image(tag, img_tensor, global_step=None, walltime=None, dataformats=CHW)` | 写入图像数据 |
| `add_images(tag, img_tensor, global_step=None, walltime=None, dataformats=NCHW)` | 将多张图像写入同一显示 |
| `add_figure(tag, figure, global_step=None, close=True, walltime=None)` | 将`matplotlib`类型的绘图作为图像写入 |
| `add_video(tag, vid_tensor, global_step=None, fps=4, walltime=None)` | 写入视频 |
| `add_audio(tag, snd_tensor, global_step=None, sample_rate=44100, walltime=None)` | 将音频文件写入事件摘要 |
| `add_text(tag, text_string, global_step=None, walltime=None)` | 将文本数据写入摘要 |
| `add_graph(model, input_to_model=None, verbose=False)` | 将模型图或计算图写入摘要 |
| `add_embedding(mat, metadata=None, label_img=None, global_step=None, tag=default, metadata_header=None)` | 将嵌入投影器数据写入摘要 |
| `add_pr_curve(tag, labels, predictions, global_step=None, num_thresholds=127, weights=None, walltime=None)` | 写入不同阈值下的精确率/召回率曲线 |
| `add_mesh(tag, vertices, colors=None, faces=None, config_dict=None, global_step=None, walltime=None)` | 将网格或3D点云添加到TensorBoard |
| `add_hparams(hparam_dict, metric_dict, hparam_domain_discrete=None, run_name=None)` | 添加一组超参数用于在TensorBoard中进行比较 |

如表8-20所示，该API很简单。你可以使用`SummaryWriter()`、`flush()`和`close()`方法来管理写入器对象，并使用其他函数将数据添加到TensorBoard事件文件。

有关TensorBoard PyTorch API的更多详细信息，请访问[TensorBoard API文档](https://www.tensorflow.org/tensorboard)。有关使用TensorBoard应用程序本身的更多详细信息，请访问[TensorBoard文档](https://www.tensorflow.org/tensorboard)。

TensorBoard通过提供可视化工具，解决了在PyTorch中开发深度学习模型的一个主要挑战。另一个主要挑战是跟上最新的研究和最先进的解决方案。研究人员通常需要复现结果并利用代码来基准测试他们自己的设计。在下一节中，我们将探讨Papers with Code，这是一个你可以用来解决此问题的资源。

### Papers with Code

Papers with Code (PwC) 是一个网站，它组织了对机器学习研究论文及其相应代码的访问，这些代码通常是用PyTorch编写的。PwC允许你轻松复现实验并扩展现有研究，该网站允许你找到给定机器学习主题中表现最佳的研究论文。例如，想要找到最佳的图像分类模型及其代码？只需点击Image Classification磁贴，你将看到该研究领域的摘要，以及基准测试和指向GitHub上相应论文和代码的链接。图8-7展示了一个图像分类的示例列表。

PwC并非一个专属的PyTorch项目；然而，PwC上提供的大部分代码都使用PyTorch。它可能能够帮助你了解当前最先进的研究状态，并解决你在深度学习和AI中的问题。在[PwC网站](https://paperswithcode.com)上探索更多内容。

### 其他PyTorch资源

阅读本书后，你应该对PyTorch及其特性有了很好的理解。然而，总有新的方面需要探索和实践。在本节中，我将提供一份额外资源列表，你可以查看这些资源以学习更多内容并提升你的PyTorch技能。

#### 教程

[PyTorch网站](https://pytorch.org/)提供了广泛的文档和教程。如果你正在寻找更多代码示例，这个资源是一个很好的起点。图8-8展示了[PyTorch教程网站](https://pytorch.org/tutorials/)，你可以在那里选择标签来帮助你找到感兴趣的教程。

该网站包括一个60分钟速成课程、PyTorch食谱、教程和PyTorch速查表。大多数代码和教程都可以在GitHub上找到，并且可以在VS Code、Jupyter Notebook和Colab中运行。



# 60 分钟速成课程

`60 分钟速成课程`是一个很好的起点，可以刷新你的技能或复习 PyTorch 的基础知识。`PyTorch 食谱`是关于如何使用特定 PyTorch 功能的简短、可操作的示例。`PyTorch 教程`比食谱稍长，由多个步骤组成，以实现或演示一个结果。

目前，你可以找到与以下主题相关的教程：

- 音频
- 最佳实践
- C++
- CUDA
- 扩展 PyTorch
- FX
- 前端 API
- 入门
- 图像/视频
- 可解释性
- 内存格式
- 移动端
- 模型优化
- 并行与分布式训练
- 生产部署
- 性能分析
- 量化
- 强化学习
- TensorBoard
- 文本
- TorchScript

PyTorch 团队持续添加新资源，此列表肯定会发生变化。有关更多信息和最新教程，请访问 PyTorch 教程网站。

## 书籍

教程非常适合学习，但也许你更喜欢阅读更多关于 PyTorch 的内容，并从多位作者那里获得不同的视角。表 8-21 提供了其他与 PyTorch 相关的书籍列表。

**表 8-21. PyTorch 书籍**

| 书籍 | 出版社，年份 | 摘要 |
| :--- | :--- | :--- |
| *Cloud Native Machine Learning* by Carl Osipov | Manning, 2021 | 学习如何在 AWS 上部署 PyTorch 模型 |
| *Deep Learning for Coders with fastai and PyTorch* by Jeremy Howard and Sylvain Gugger | O'Reilly, 2020 | 学习如何在没有博士学位的情况下构建 AI 应用程序 |
| *Deep Learning with PyTorch* by Eli Stevens et al. | Manning, 2019 | 学习如何使用 Python 工具构建、训练和调整神经网络 |
| *Deep Learning with PyTorch* by Vishnu Subramanian | Packt, 2018 | 学习如何使用 PyTorch 构建神经网络模型 |
| *Hands-On Generative Adversarial Networks with PyTorch 1.x* by John Hany and Greg Walters | Packt, 2019 | 学习如何使用 Python 实现下一代神经网络以构建强大的 GAN 模型 |
| *Hands-On Natural Language Processing with PyTorch 1.x* by Thomas Dop | Packt, 2020 | 学习如何使用深度学习和 NLP 技术构建智能的、AI 驱动的语言应用程序 |
| *Hands-On Neural Networks with PyTorch 1.0* by Vihar Kurama | Packt, 2019 | 学习如何在 PyTorch 中实现深度学习架构 |
| *Natural Language Processing with PyTorch* by Delip Rao and Brian McMahan | O'Reilly, 2019 | 学习如何使用深度学习构建智能语言应用程序 |
| *Practical Deep Learning with PyTorch* by Nikhil Ketkar | Apress, 2020 | 学习如何使用 Python 优化 GAN |
| *Programming PyTorch for Deep Learning* by Ian Pointer | O'Reilly, 2019 | 学习如何创建和部署深度学习应用程序 |
| *PyTorch Artificial Intelligence Fundamentals* by Jibin Mathew | Packt, 2020 | 学习如何使用 PyTorch 1.x 设计、构建和部署你自己的 AI 模型 |
| *PyTorch Recipes* by Pradeepta Mishra | Apress, 2019 | 学习如何解决 PyTorch 中的问题 |

## 在线课程和现场培训

如果你更喜欢在线视频课程和现场培训研讨会，有多种选择可以帮助你扩展 PyTorch 知识和技能。你可以在 PyTorch Academy、Udemy、Coursera、Udacity、Skillsshare、DataCamp、Pluralsight、edX、O'Reilly Learning 和 LinkedIn Learning 上继续向我和其他在线讲师学习。有些课程是免费的，而其他课程则需要付费或订阅。

表 8-22 列出了撰写本文时可用的部分 PyTorch 在线课程。

**表 8-22. PyTorch 课程**

| 课程 | 讲师 | 平台 |
| :--- | :--- | :--- |
| Getting Started with PyTorch Development | Joe Papa | PyTorch Academy |
| PyTorch Fundamentals | Joe Papa | PyTorch Academy |
| Advanced PyTorch | Joe Papa | PyTorch Academy |
| Introduction to Deep Learning with PyTorch | Ismail Elezi | DataCamp |
| Foundations of PyTorch | Janani Ravi | Pluralsight |
| Deep Neural Networks with PyTorch | IBM | Coursera |
| PyTorch Basics for Machine Learning | IBM | edX |
| Intro to Deep Learning with PyTorch | Facebook AI | Udacity |
| PyTorch: Deep Learning and Artificial Intelligence | Lazy Programmer | Udemy |
| PyTorch for Deep Learning and Computer Vision | Rayan Slim et al. | Udemy |
| PyTorch for Beginners | Dan We | Skillshare |
| PyTorch Essential Training: Deep Learning | Jonathan Fernandes | LinkedIn Learning |
| Introduction to Deep Learning Using PyTorch | Goku Mohandas and Alfredo Canziani | O'Reilly Learning |

本章提供了扩展你使用 PyTorch 进行学习、研究和开发的资源。你可以将此材料作为 PyTorch 项目和 PyTorch 生态系统中众多包的快速参考。当你希望扩展技能和知识时，可以返回本章，获取关于其他可用培训材料的建议。

恭喜你完成了本书！你已经走了很长一段路，掌握了张量，理解了模型开发流程，并使用 PyTorch 探索了参考设计。此外，你还学习了如何自定义 PyTorch、创建自己的功能、加速训练、优化模型，以及将你的神经网络部署到云端和边缘设备。最后，我们探索了 PyTorch 生态系统，研究了 Torchvision、Torchtext 和 TensorBoard 等关键包，并了解了通过教程、书籍和在线课程扩展知识的其他方式。

无论你将来从事什么项目，我都希望你能一次又一次地回到这本书。我也希望你继续扩展技能，掌握 PyTorch 的能力，以开发创新的新深度学习工具和系统。不要让你的新知识和技能逐渐消失。去构建一些有趣的东西，为世界带来改变！

让我知道你创造了什么！我希望在 PyTorch Academy 的某个课程中见到你，欢迎通过电子邮件 (jpapa@joepapa.ai)、Twitter (@JoePapaAI) 或 LinkedIn (@MrJoePapa) 与我联系。

# 索引

## 符号

- `*` 运算符, 46
- `+` 运算符, 22
- 16 位浮点数据类型, 31
- 16 位整数数据类型, 31
- 2D 转置卷积层, 127
- 32 位浮点数据类型, 31
- 32 位整数数据类型, 31
- 64 位浮点数据类型, 31
- 64 位整数数据类型, 31
- 8 位整数数据类型, 31

## A

### 加速与优化

- 关于, 155
- 数据并行处理, 160-164, 167-169
- 分布式训练, 169
- 超参数调优, 171-178
- 模型优化, 171-188
- 模型并行处理, 164-169
- 多 GPU, 160-169
- 剪枝, 183-188
- 量化, 178-183
- TPU, 156-159

### 激活函数, 74

### 激活

- 关于, 82
- 自定义, 136
- 自定义激活示例 (Complex ReLU), 142

- `Adadelta()` 算法, 93
- `Adagrad()` 算法, 93
- `Adam()` 算法, 93, 120
- `Adamax()` 算法, 93
- `AdamW()` 算法, 93
- `add_audio()` 方法, 268
- `add_custom_scalars()` 方法, 268
- `add_embedding()` 方法, 269
- `add_figure()` 方法, 268
- `add_graph()` 方法, 263, 269
- `add_histogram()` 方法, 268
- `add_hparams()` 方法, 269
- `add_image()` 方法, 264, 268
- `add_images()` 方法, 268
- `add_mesh()` 方法, 269
- `add_projection()` 方法, 264
- `add_pr_curve()` 方法, 269
- `add_scalar()` 方法, 261, 268
- `add_scalars()` 方法, 268
- `add_text()` 方法, 264, 268
- `add_video()` 方法, 268
- `adjust_brightness()` 变换, 247
- `adjust_contrast()` 变换, 247
- `adjust_gamma()` 变换, 247
- `adjust_hue()` 变换, 247
- `adjust_saturation()` 变换, 247
- Advanced PyTorch 课程, 274
- AdverTorch, 235
- `affine()` 变换, 247
- AI Platform Notebooks, 11
- Albumentations, 229
- AlexNet, 16, 108, 143, 166, 240
- `alexnet()` 函数, 143
- Alibaba Cloud, 3
- Allegro Trains, 178, 233
- AllenNLP, 229
- AlphaGoZero, 231
- AlphaZero, 231
- Amazon SageMaker, 10
- AMD (先进微设备), 224
- Android 设备, 221
- `apply` 方法, 187
- `apply_mask` 方法, 187
- 架构, 143-145, 263
- Arduino, 225
- `argmax()` 函数, 41
- ARM 处理器, 边缘设备与, 224
- `ASGD()` 算法, 93
- ASHA (异步连续减半算法), 176
- `ASHAScheduler`, 178
- ASIC (专用集成电路) 芯片, 3, 225
- 计算语言学协会 (ACL), 2
- `as_tensor()` 函数, 27
- 属性, 张量, 29
- 增强现实 (AR), 208
- 自动微分, 48
- AWS (亚马逊网络服务), 3, 10
- Azure Machine Learning, 11

## B

- BaaL, 235
- `backward()` 函数, 48, 146
- BASE AMI, 10
- `BasePruningMethod` 类, 187
- 基本数学运算, 39
- 批处理, 62, 252
- BCE (二元交叉熵) 损失函数, 129
- `BCEWithLogitsLoss` 函数, 120
- Beaglebone, 225
- BERT (来自 Transformer 的双向编码器表示), 181
- 二进制计数, 46
- 位运算符, 39
- BLAS (基础线性代数子程序), 44
- BOHB, 178
- 书籍, 作为资源, 273
- 布尔数据类型, 31
- BoTorch, 234
- `build_vocab_from_iterator()` 函数, 259

## C

- C++, PyTorch 与, 4
- c10d 组件, 169
- `call` 方法, 187
- Captum, 236
- Catalyst, 231
- CelebA 数据集, 238
- `CenterCrop()` 变换, 243, 247
- `CharNGram()` 类, 259
- Chilamkurthy, Sasank, PyTorch计算机视觉迁移学习教程, 112
- CIFAR（加拿大高级研究所）, 55, 238
- CIFAR-10数据集, 55, 238
- Cityscapes数据集, 238
- 类实现, 136
- 类，词汇表, 258
- 分类模型, 240
- `close()`方法, 266, 268, 269
- 云原生机器学习（Osipov）, 273
- 云平台
  - 关于, 3
  - 使用TorchServe部署到, 215
  - 在其上运行PyTorch, 10-12
- CNN（卷积神经网络）, 89
- COCO数据集, 238
- CocoPods, 209
- Colab Flask应用, 213
- Colab笔记本, 214
- `collate_batch()`函数, 117
- `ColorJitter()`变换, 243
- 比较函数, 43
- 复数, 39
- `ComplexReLU`激活函数, 142
- `Compose()`变换, 15, 243
- 计算机视觉项目, 228
- `compute_mask`方法, 188
- Conda AMI, 10
- 计算机视觉与模式识别会议（CVPR）, 2
- 容器, 74
- 转换变换, 245
- `convert()`函数, 183
- `ConvertImageDtype()`变换, 246, 247
- 卷积层, 75
- CPU
  - 边缘设备与, 224
  - 在GPU与CPU之间移动, 24
  - 张量示例, 22
- 创建函数, 27
- 损失函数, 87, 90
- `crop()`变换, 247
- 叉积, 46
- `CrossEntropyLoss()`函数, 87, 92
- CrypTen, 235
- CTK（微软认知工具包）, 207
- CUDA（统一计算设备架构）驱动程序, 8
- `cuda.is_available()`函数, 16
- 累积操作, 39, 46
- 自定义损失函数, 145
- 自定义
  - 关于, 135
  - 自定义激活函数示例（Complex ReLU）, 142
  - 自定义层示例（复数线性）, 138-142
  - 自定义层和激活函数, 136
  - 自定义损失函数, 145
  - 自定义模型架构, 143-145
  - 自定义优化器算法, 147-151
  - 自定义训练、验证和测试循环, 151-154
- `custom_from_mask()`函数, 186

## D

- 数据
  - 批处理, 62
  - 使用图像、文本和投影仪显示, 264
  - 加载, 55-59
  - 并行处理, 160-164
  - 深度学习中的准备阶段, 54-68
  - 预处理, 251
  - Torchtext, 253-254
  - 变换, 59-62
  - 类型, 30
- 数据处理
  - 生成式学习, 124
  - 图像分类, 105
  - 情感分析, 112-117
- `Dataloader`类, 55, 63, 64, 67, 253
- 数据加载器，为批处理创建, 252
- `Dataset`类, 55, 64
- `DatasetFolder`数据集, 238
- 数据集
  - 创建对象, 250
  - IO与, 237-240
  - Torchtext, 254
- DCGAN，使用其生成Fashion-MNIST图像, 123-134
- DDP（分布式数据处理）, 162
- 深度学习
  - 关于, 51
  - 数据准备阶段, 54-68
  - 开发流程, 52-54
  - 模型部署阶段, 98-101
  - 模型开发阶段, 68-98
  - 测试, 97
  - 验证, 94-97
- 深度学习AMI（AWS）, 10
- 深度学习容器（AWS）, 10
- 《面向程序员的深度学习：使用fastai和PyTorch》（Howard和Gugger）, 232, 273
- 深度学习虚拟机镜像, 12
- 《使用PyTorch进行深度学习》（Stevens等人）, 273
- 《使用PyTorch进行深度学习》（Subramanian）, 273
- 使用PyTorch的深度神经网络课程, 275
- DeepLabV3 ResNet101模型, 242
- DeepLabV3 ResNet50模型, 242
- DeepSpeed, 233
- DenseNet模型, 108, 241
- 部署
  - 关于, 189
  - Colab Flask应用, 213
  - 常见示例模型, 191
  - 深度学习与, 97
  - 生成式学习, 133-134
  - 图像分类, 111
  - 移动端库, 208
  - ONNX, 206
  - Python API, 192
  - PyTorch与, 3
  - PyTorch到生产环境, 189-226
  - 情感分析, 121
  - 使用TorchServe部署到云端, 215
  - 部署到边缘设备, 217-226
  - 部署到Flask应用, 210-213
  - 部署到移动端, 217-226
  - 部署到生产环境, 101
  - 部署到PyTorch Hub, 100
  - 部署工具和库, 190-210
  - TorchScript, 193-197
  - TorchServe, 198-206



# Detectron2, 228

# Determined, 233

# 开发者，PyTorch与, 4

# 设备参数, 25

# DGL（深度图库）, 234

# 距离函数, 81

# 分布式训练

- 关于, 169
- 模型优化项目与, 233
- PyTorch与, 3

# 分布, 265

# DISTRIBUTIONS标签页（TensorBoard）, 265

# Docker, 10, 216

# Dop, Thomas, 《使用PyTorch 1.x进行自然语言处理实战》, 273

# 点积, 46

# 丢弃层, 78

# DSVM（数据科学虚拟机）, 11

# dtype浮点数, 48

# 动态量化, 181

## E

# 即时模式, 194

# 边缘设备，部署到, 217-226

# 8位整数数据类型, 31

# 爱因斯坦求和, 46

# ELF（用于游戏研究的广泛、轻量级和灵活的平台）, 231

# EMNIST数据集, 238

# erase()变换, 247

# 误差函数, 39

# eval()方法, 96, 153

# 指数, 39

## F

# -f选项, 202

# f.backward()函数, 48

# FAIR（Facebook人工智能研究实验室）, 1

# 伪量化, 182

# FakeData数据集, 238

# Fashion-MNIST数据集, 123-134, 238, 264

# fastai, 231

# “更快的情感分析”教程（Trevett）, 123

# Faster R-CNN ResNet-50模型, 242

# FastText模型, 118, 123, 258

# FCN ResNet101模型, 241

# FCN ResNet50模型, 241

# FFT（快速傅里叶变换）, 46

# FIFO调度器, 178

# FiveCrop()变换, 243, 247

# Flair, 229

# Flask应用，部署到, 210

# Flickr数据集, 238

# flush()方法, 267, 269

# fork()函数, 196

# forward()函数, 72, 138, 140, 144, 153, 166

# PyTorch基础课程, 275

# FPGA，边缘设备与, 225

# freeze()函数, 197

# from_numpy()函数, 27

# 函数式定义, 136

# 函数式变换, 247

# 函数

- 激活函数, 74
- 比较函数, 43
- 创建函数, 27
- 自定义损失函数, 145
- 距离函数, 81
- 图像函数, 250
- lambda函数, 116, 173
- 线性代数函数, 44
- 损失函数, 87, 90-92
- 归一化函数, 46

# 基础训练循环, 86-89

## G

# 游戏与强化学习项目, 230

# 伽马函数, 39

# GaussianBlur()变换, 245, 248

# GCP（谷歌云平台）, 3

# 通用数据准备, 64-67

# generate_bigrams()函数, 113, 115

# “生成对抗网络”（Goodfellow）, 126

# 生成式学习

- 关于, 123
- 数据处理, 124
- 模型设计, 126-128
- 测试与部署, 133-134
- 训练, 128-133

# 通用变换, 245

# getitem()函数, 64

# PyTorch开发入门课程, 274

# get_best_trial()方法, 177

# get_prediction()函数, 211, 214

# GIL（全局解释器锁）, 161

# GitHub仓库, 13

# 全局剪枝, 184

# global()方法, 188

# global_unstructured()函数, 186

# GloVe（全局词向量表示）, 115, 258

# Glow, 232

# Goodfellow, Ian, “生成对抗网络”, 126

# 谷歌云，在其上运行PyTorch, 11

# Google Colab, 3, 4, 5, 158, 259

# Google Colab Pro, 7

# GoogLeNet模型, 108, 241

# GPU加速, 16

# GPU

- 关于, 3, 8
- 边缘设备与, 225
- 在CPU与GPU之间移动, 24
- 在多个GPU上运行PyTorch, 160-169
- 张量示例, 23

# GPyTorch, 234

# GRAPHS，使用其查看模型架构, 263

# Grayscale()变换, 243

# Gugger, Sylvain, 《面向程序员的深度学习：使用fastai和PyTorch》, 232, 273

## H

# half()方法, 180

# 《使用PyTorch 1.x进行生成对抗网络实战》（Hany和Walters）, 273

# 《使用PyTorch 1.x进行自然语言处理实战》（Dop）, 273

# 《使用PyTorch 1.0进行神经网络实战》（Kurama）, 273

# Hany, John, 《使用PyTorch 1.x进行生成对抗网络实战》, 273

# hflip()变换, 248

# 高级编程项目, 231

# higher（PyTorch库）, 232

# 直方图, 46, 265

# HMDB51数据集, 238

# Horovod, 233

# Howard, Jeremy, 《面向程序员的深度学习：使用fastai和PyTorch》, 232, 273

# HPARAMS标签页（TensorBoard）, 266

# Hummingbird, 232

# Hydra, 231

# HyperBand, 178

# 超参数调优, 171-178, 266

## I

# IFFT（逆快速傅里叶变换）, 46

# Ignite, 231

# ignore()函数, 197

# 图像分类

- 关于, 104
- 数据处理, 105
- 模型设计, 107
- 测试与部署, 111
- 训练与验证, 108-110
- 使用迁移学习进行, 104-112

# 图像函数, 250

# ImageFolder数据集, 238

# ImageNet数据集, 104, 238

# 图像

- 使用其显示数据, 264
- Torchvision用于处理, 237-250

# IMDb（互联网电影数据库）数据集, 112

# import torch命令, 12

# imshow()函数, 14

# 原位操作, 32, 39

# Inception v3模型, 108, 241

# 张量索引, 35-39

# 推理加速项目, 232

# 推理API, 203

# init()函数, 72, 127, 138, 140, 145, 150, 166, 188

# 安装TorchServe, 199

# 英特尔FPGA设备, 225

# 国际机器学习会议ICLR（ICLR）, 2

# PyTorch深度学习入门课程, 275

# 使用PyTorch进行深度学习导论课程, 275

# PyTorch深度学习导论课程, 274

# IO, 237-240, 249

# io库, 105

# io.decode_image()函数, 250

# io.encode_jpeg()函数, 250

# io.encode_png()函数, 250

# io.read_image()函数, 250

# io.read_video函数, 249

# io.read_video_timestamps()函数, 249

# io.VideoReader()函数, 249

# io.write_jpeg()函数, 250

# io.write_png()函数, 250

# io.write_video()函数, 249

# iOS设备, 218-220

# isinstance()函数, 197

# is_pruned()函数, 186

# item()函数, 17, 35

# iter()函数, 63, 65, 66

# 可迭代式数据集, 65

## J

# JupyterLab, 11

## K

# Kaggle Kernels, 3

# Ketkar, Nikhil, 《PyTorch实践深度学习》, 274

# Kinetics-400数据集, 239

# KMNIST数据集, 239

# Kornia, 229

# Kurama, Vihar, 《使用PyTorch 1.0进行神经网络实战》, 273

## L

# l1_unstructured()函数, 187

# lambda函数, 116, 173

# Lambda()变换, 245

# LAPACK（线性代数包）, 44

# 层, 136, 138-142

# LBFGS()算法, 93

# 学习曲线，使用SCALARS，262

# McMahan, Brian，《使用PyTorch进行自然语言处理》，273

# LeCun, Yann，86

# 均值，15

# len()函数，64，66

# 中位数停止规则，178

# LeNet5模型，86

# Metrics API，204

# 库，部署，190-210

# 微型框架，210

# LibTorch，193，209

# 微控制器，边缘设备与，225

# 线性代数函数，44

# Microsoft Azure，3，11

# 线性层，75

# Mishra, Pradeepta，《PyTorch食谱》，274

# LinearTransformation()变换，246

# MMF，234

# 实时训练，作为资源，274

# MNASNet模型，108，241

# ln_structured()函数，187

# MNIST数据集，239

# load()函数，197

# 移动部署，4，217-226

# load_state_dict()方法，100

# 移动库，190，208

# 局部剪枝，184

# MobileNet v2模型，108，241

# 对数，39

# 模型设计

- 日志记录，TorchServe与，204
- 生成式学习，126-128
- 逻辑运算，39
- 图像分类，107
- 损失函数，87，90-92
- 情感分析，118

# loss.backward()函数，89，147，163

# model()，262

# LR（学习率），149

# model.eval()函数，16

# lr函数，173

# model.parameters()方法，88

# LSUN数据集，239

# model.to()函数，16

## M

# 建模与数据处理项目，234

# 机器学习，Azure，11

# make_grid工具，125

# Management API，198

# map-style数据集，64

# Mask R-CNN ResNet-50 FPN模型，242

# MONAI，229

# 监控，TorchServe与，204

# mse_loss()函数，147

## N

# named_parameters()方法，184

# 《使用PyTorch进行自然语言处理》（Rao和McMahan），273

# NDK（原生开发套件），222

# NeMo，230

# next()函数，63，251

# ngrok，213

# NLP，229，250-259

# NN（神经网络）

- 关于，14，49，52
- 容器，74
- 卷积层，75
- Dropout层，78
- 线性层，75
- 非线性激活，83
- 归一化层，79
- 填充层，78
- 池化层，76
- 循环层，80
- 稀疏层，81
- Transformer层，81
- 视觉层，82

# NN（神经网络）开发参考设计

- 关于，103
- 数据处理，105，112-117，124-125
- 生成式学习，123-134
- 使用迁移学习进行图像分类，104-112
- 模型设计，107，118-119，126-128
- 使用Torchtext进行情感分析，112-123
- 测试与部署，111-112，121-123，133-134
- 训练与验证，108-110，119-121，128-133

# nn.DataParallel，161

# 非线性激活，83

# 归一化函数，46

# 归一化层，79

# normalize()变换，15，246，248

# 北美计算语言学协会（NAACL），2

# NumPy数组，22，25，35

# NVIDIA，225

# NVIDIA DeepLearningExamples仓库，70

# NVIDIA GPU，5，8

# NVIDIA Triton推理服务器，206

## O

# 目标检测模型，242

# Objective-C包装器，220

# Omniglot数据集，239

# 在线课程，作为资源，274

# ONNX（开放神经网络交换）格式，4，191，206，225

# Opacus，235

# 开源库，PyTorch与，4

# 操作变换，243

# 操作

- 原位，39
- 数学，39-46
- 逐点，39
- 张量，34
- Torchvision，242-250

# 优化（参见加速与优化）

# 优化器算法，87，93，147-151

# Optuna，178，233

# Osipov, Carl，《云原生机器学习》，273

# 输出选择，74

# 过拟合，96

# OxfordNet，69

## P

# 包模型归档，200-202

# pad()变换，243，248

# 填充层，78

# Papa, Joe，联系信息，237，276

# 并行处理，3

# 括号，30

# ParlAI，230

# PennyLane，235

# perspective()变换，248

# PFRL（首选强化学习），231

# PhotoTour数据集，239

# PIL（Pillow库），13，15，57，245

# Places365数据集，239

# Pointer, Ian，《为深度学习编程PyTorch》，274

# 逐点操作，39

# Polyaxon，233

# 池化层，76

# 流行度，PyTorch的，3

# 基于种群的训练，178

# 基于种群的训练回放，178

# 训练后静态量化，182

# Poutyne，232

# 《使用PyTorch的实用深度学习》（Ketkar），274

# predict()函数，212，220

# 预测，请求，203

# Preferred Networks，231

# 预处理数据，251

# 预训练模型，69-71

# print()函数，35

# 生产环境，部署到，101，189-226

# 《为深度学习编程PyTorch》（Pointer），274

# 投影仪，用其显示数据，264

# prune方法，187

# 剪枝

- 关于，183
- 自定义方法，187
- 示例，183
- 全局，184
- 局部，184

# Pruning API，186

# PwC（Papers with Code），270

# Pyro，234

# PySft，235

# Python API，191，192

# PyTorch

- 关于，1
- 自定义，135-154
- 部署到生产环境，189-226
- 入门，4
- 与TensorBoard集成，261
- 在多GPU上运行，160-169
- 使用原因，2
- 在云平台上运行，10-12
- 在Google Cloud上运行，11
- 在AWS（亚马逊网络服务）上运行，10
- 在本地计算机上运行，8
- 在Microsoft Azure上运行，11
- 验证环境，12
- 验证安装，6，8

# PyTorch学院，270-276

# 《PyTorch人工智能基础》（Mathew），274

# PyTorch机器学习基础课程，275

## PyTorch生态系统

- 关于，4，227
- 计算机视觉项目，228
- 分布式训练与模型优化项目，233
- 游戏与强化学习项目，230
- 高级编程项目，231
- 推理项目，232
- 模型可解释性项目，236
- 建模与数据处理项目，234
- NLP与音频项目，229
- 安全与隐私项目，235

# PyTorch基础训练：深度学习课程，275

# PyTorch初学者课程，275

# PyTorch深度学习与计算机视觉课程，275

# PyTorch基础课程，274

# PyTorch Geometric，234

# PyTorch Hub，70，100

# PyTorch Lightning，154，231

# PyTorch Mobile，208

# PyTorch NLP，230

# PyTorch NN模块（torch.nn），71-85

# 《PyTorch食谱》（Mishra），274

# 《PyTorch计算机视觉迁移学习教程》（Chilamkurthy），112

# PyTorch/XLA（加速线性代数）包，157

# PyTorch3D，229

# 《PyTorch：深度学习与人工智能》课程，275

## Q

# QAT（量化感知训练），181，182

# QMNIST数据集，239

# 量化，178-183

## R

# Radford, Alec，《使用深度卷积生成对抗网络进行无监督表示学习》，126

# 随机样本，从其创建张量，32

# RandomAffine()变换，243

# RandomApply()变换，244

# RandomChoice()变换，245

# RandomCrop()变换，244

# RandomErasing()变换，246

# RandomGrayscale()变换，244

# RandomHorizontalFlip()变换，244

# RandomOrder()变换，245

# RandomPerspective()变换，244

# RandomResizedCrop()变换，244，246

# RandomRotation()变换，244

# RandomVerticalFlip()变换，244

# random_split()函数，95

# random_structured()函数，187

# random_unstructured()函数，187

# Rao, Delip，《使用PyTorch进行自然语言处理》，273

# Ray Tune，171-178，233

# readlines()函数，17

# 实数到复数FFT，46

# 循环层，80

# 归约操作，41

# ReLU激活函数，141

# remove()函数，186

# resize()变换，244，248

# resized_crop()变换，248

# ResNet (2+1)D模型，242

# ResNet 3D 18模型，242

# ResNet MC 18模型，242

# ResNet模型，108，241

# ResNet18模型，104，107

# ResNeXt模型，108

# REST API，210，215

# RESTful API，198

# RexNeXt模型，241

# rgb_to_grayscale()变换，248

# RMSprop()算法，93

# rotate()变换，248

# RPC（基于RPC的分布式训练），169

# Rprop()算法，93

# run()方法，177

# 模型设计，118



# 测试或部署，121

# 训练与验证，119

# 使用Torchtext，112-123

## SGD（随机梯度下降）

优化器，87，93

## Shim实例化，178

## ShuffleNet v2模型，108，241

## SimpleNet，71

## 单进程，多线程

方法，160

## 16位浮点数据类型，31

## 16位整数数据类型，31

## 64位浮点数据类型，31

## 64位整数数据类型，31

## `size()`方法，22

## skorch，231

## 切片张量，35-39

## SoC（片上系统），224

## `softmax()`函数，17，92

## `sort()`函数，17

## spaCy包，115

## 稀疏层，81

## `SparseAdam()`算法，93

## `spawn`函数，164

## 谱操作，46

## 分割张量，35-39

## SqueezeNet模型，108，241

## 稳定性，PyTorch的，3

## `state_dict()`方法，99

## STD（标准差），15

## `step()`函数，149

## Stevens, Eli，《使用PyTorch的深度学习》，273

## STL10数据集，239

## Subramanian, Vishnu，《使用PyTorch的深度学习》，273

## `SubwordVocab()`类，258

## `SummaryWriter()`类，261，267，269

## `super()`函数，72

## SVHN数据集，239

## `Sampler`类，55，64，66

## `save()`函数，197

## 保存模型，99

## SBD数据集，239

## SBU数据集，239

## SCALAR标签页，260，262

## `script()`函数，196

## `ScriptFunction()`函数，196

## 脚本化，193

## `ScriptModule()`函数，196

## `script_if_tracing()`函数，196

## SDG优化器，149

## SDK（软件开发套件），222

## 安全与隐私项目，235

## 语义分割模型，241

## 情感分析

关于，112

数据处理，112-117

### T

`TenCrop()` 变换，244，248

`tensor.item()` 方法，17

## TensorBoard

概述，234

使用图像、文本和投影仪显示数据，264

用于可视化，259-269

使用 HPARAMS 追踪超参数，266

与 PyTorch 集成，261

使用 SCALARS 绘制学习曲线，262

使用 GRAPHS 展示模型架构，263

TensorBoard API，267-269

使用分布和直方图查看权重分布，265

TensorBoard API，267-269

TensorLy，235

## 张量

概述，21

属性，29

自动微分，48

组合，35-39

CPU 示例，22

创建，25-29

从随机样本创建，32

基于其他张量创建，34，34

数据类型，30

GPU 示例，23

索引，35-39

数学运算，39-46

在 CPU 和 GPU 之间移动，24

操作，34

切片，35-39

分割，35-39

### 测试与部署

深度学习与，97

生成式学习，133-134

图像分类，111

情感分析，121

`test_iterator`，121

文本，使用文本显示数据，264

32 位浮点数据类型，31

32 位整数数据类型，31

`to()` 方法，30

工具，部署，190-210

`ToPILImage()` 变换，245

Torch Points 3D，234

`torch-model-archiver`，200

`torch.add()` 函数，41

`torch.addbmm()` 函数，44

`torch.addmm()` 函数，44，136

`torch.addmv()` 函数，44

`torch.addr()` 函数，44

`torch.allclose()` 函数，44

`torch.argmin()` 函数，41

`torch.arange()` 函数，27

`torch.baddbmm()` 函数，44

`torch.bernoulli()` 函数，33

`torch.bmm()` 函数，44

`torch.cat()` 函数，37

`torch.chainmatmul()` 函数，44

`torch.cholesky()` 函数，44

`torch.cholesky_inverse()` 函数，44

`torch.cholesky_solve()` 函数，44

`torch.chunk()` 函数，37

`torch.cuda.is_available()` 函数，23

`torch.det()` 函数，44

`torch.dist()` 函数，41

`torch.dot()` 函数，44

`torch.eig()` 函数，44

`torch.empty()` 函数，26，27，34

`torch.empty_like()` 函数，26，34

`torch.equal()` 函数，44

`torch.eye()` 函数，27

`torch.full()` 函数，27

`torch.full_like()` 函数，34

`torch.gather()` 函数，37

`torch.hub.list()` 函数，71

`torch.hub.load()` API，70

`torch.index_select()` 函数，37

`torch.inverse()` 函数，44

`torch.is_boolean()` 函数，43

`torch.item()` 函数，38

`torch.linspace()` 函数，27

`torch.load()` 函数，27

`torch.logdet()` 函数，44

`torch.logspace()` 函数，27

`torch.logsumexp()` 函数，42

`torch.masked_select()` 函数，37

`torch.matmul()` 函数，44

`torch.matrix_power()` 函数，44

`torch.mean()` 函数，42

`torch.median()` 函数，42

`torch.mm()` 函数，44

`torch.mode()` 函数，42

`torch.mul()` 函数，46

`torch.multinomial()` 函数，33

`torch.mv()` 函数，44

`torch.narrow()` 函数，37

`torch.nonzero()` 函数，37

`torch.norm()` 函数，42

`torch.normal()` 函数，33

`torch.ones()` 函数，26，27

`torch.ones_like()` 函数，34

`torch.one_like()` 函数，26

`torch.pca_lowrank()` 函数，44

`torch.prod()` 函数，42

`torch.rand()` 函数，26，33

`torch.rand().max().item()`，43

`torch.randint()` 函数，26，33

`torch.randn()` 函数，26，33

`torch.randn_like()` 函数，34

`torch.randperm()` 函数，33

`torch.rand_int_like()` 函数，34

`torch.rand_like()` 函数，34

`torch.reshape()` 函数，37

`torch.save()` 函数，27

`torch.solve()` 函数，44

`torch.split()` 函数，37

`torch.squeeze()` 函数，37，38

`torch.stack()` 函数，36，37

`torch.std()` 函数，42

`torch.std_mean()` 函数，42

`torch.sum()` 函数，42

`torch.svd()` 函数，44

`torch.t()` 函数，37

`torch.take()` 函数，37

`torch.Tensor` 类，22

`torch.tensor()` 函数，24，27

`torch.to()` 函数，24

`torch.transpose()` 函数，37

`torch.unbind()` 函数，36，38

`torch.unique()` 函数，42

`torch.unique_consecutive()` 函数，42

`torch.unsqueeze()` 函数，38

`torch.utils.data` 子模块，64-67

`torch.var()` 函数，43

`torch.var_mean()` 函数，43

`torch.where()` 函数，38

`torch.zeros()` 函数，26，27

`torch.zeros_like()` 函数，34

TorchAudio，64，230

TorchIO，229

Torchscript，191

TorchScript，193-197，209

TorchServe

- 概述，191，198
- 使用其部署到云端，215
- 安装，199
- 日志记录与监控，204
- 打包模型归档，200-202
- 请求预测，203
- 运行，202

Torchtext

- 概述，229
- 为批处理创建数据加载器，252
- 创建数据集对象，250
- 数据，253-254
- 数据 (`torchtext.data`)，253
- 数据集 (`torchtext.datasets`)，254-258
- 用于 NLP，250-259
- 预处理数据，251
- 词汇表 (`torchtext.vocab`)，258

Torchtext API，114

Torchtext 库，55，64，112-123

`torchtext.data` API，253-254

`torchtext.datasets`，254

`torchtext.vocab`，258

## Torchvision

概述，14，16，64，125，211，228

数据集，237-240

用于图像和视频，237-250

函数式变换，247

IO，237-240

模型，240-242

操作，242-250

变换，242-250

工具，242-250

Torchvision 库，55，69，71，105

`torchvision.models.resnet18()` 函数，107

`ToTensor()` 变换，243，245，248

`to_grayscale()` 变换，248

`to_pil_image()` 变换，248

## TPU（张量处理单元）

概述，3，155

边缘设备与，225

PyTorch 在 TPU 上，156-159

`trace()` 函数，196

`trace_module()` 函数，196

追踪，193

`train()` 方法，96，153

### 训练与验证

概述，85

深度学习与，94-97

分布式，3，169，233

基础训练循环，86-89

生成式学习，128-133

图像分类，108-110

损失函数，90-92

优化器算法，93

情感分析，119

`train_model()` 函数，174

迁移学习，使用迁移学习进行图像分类，104-112

Transformer 层，81

变换，14，242-250

Translate，230

Trevett, Ben，"更快的情感分析"教程，123

Trial Scheduler，178

三角函数，39

`true_divide()` 函数，40

截断，39

`tune.sample_from()` 方法，173

教程，作为资源，271

2D 转置卷积层，127

### U

UCF101 数据集，239

下划线运算符，32，41

`unused()` 函数，197

`unsqueeze()` 函数，15

"Unsupervised Representation Learning with Deep Convolutional Generative Adversarial Networks" (Radford)，126

`urllib` 库，13，105

`urlretrieve()` 函数，13，17

用户论坛，PyTorch 与，4

USPS 数据集，239

工具，Torchvision，242-250

`utils.save_image()` 变换，249

### V

验证（参见训练与验证）

`Vectors()` 类，258

`vflip()` 变换，248

VGG 模型，108，241

VGG16 模型，69，192，210，216，218，240，263

视频分类模型，242

视频函数，249

视频，Torchvision 用于，237-250

`view()` 函数，38，72

视觉层，82

视觉归因，236

VM（虚拟机），213

VOC 数据集，240

`Vocab()` 类，258

词汇表，Torchtext，258

### W

`wait()` 函数，196

Walters, Greg，《Hands-On Generative Adversarial Networks with PyTorch 1.x》，273

权重分布，265

Wide ResNet 模型，108，241

窗口算法，46

### X

Xilinx FPGA 设备，207，225

XLA 库，225

### Z

`zero_grad()` 方法，149

`zipfile` 库，105

## 关于作者

Joe Papa 拥有超过 25 年的研发经验，是 TeachMe.AI 的创始人。他持有电气工程硕士学位，并曾在 Booz Allen Hamilton 和 Perspecta Labs 领导使用 PyTorch 的 AI 研究团队。Joe 指导过数百名数据科学家，并在 Udemy 上教授了全球超过 6,000 名学生。

## 版权页

*PyTorch Pocket Reference* 封面上的动物是 *Cyclopteridae* 科的鱼，通常被称为圆鳍鱼。已知有 7 个属，约 30 种圆鳍鱼。它们生活在北极、大西洋和太平洋的寒冷北部水域。

圆鳍鱼因其胸鳍后的吸盘而得名。它们生活在海底附近，并利用这些吸盘附着在岩石基质上，以无脊椎动物、甲壳类动物和软体动物为食。

唯一具有商业捕捞价值的圆鳍鱼物种是 *Cyclopterus lumpus*，其保护状态为近危。O'Reilly 封面上的许多动物都濒临灭绝；它们对世界都很重要。

封面插图由 Karen Montgomery 创作，基于 *Lydekker's Royal Natural History* 中的一幅黑白版画。封面字体为 Gilroy Semibold 和 Guardian Sans。正文字体为 Adobe Minion Pro；标题字体为 Adobe Myriad Condensed；代码字体为 Dalton Maag 的 Ubuntu Mono。

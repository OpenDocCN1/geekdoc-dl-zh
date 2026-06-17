

# 使用Python进行深度学习

一本通过Python编程语言插图讲解的深度学习速成课程

Robert Kissinger

# 版权信息

**版权所有©2021 Robert Kissinger**

保留所有权利。未经版权所有者事先书面许可，不得以任何方式复制或使用本书的任何部分，书评中简短引用的使用除外。

虽然本书中的建议和信息在出版时被认为是真实和准确的，但作者、编辑和出版商均不对可能存在的任何错误或遗漏承担任何法律责任。出版商对本文所含材料不作任何明示或暗示的保证。

印刷于无酸纸上。

印刷于美国
© 2021 Robert Kissinger

# 目录

- [版权信息](Copyright)
- 第一章
  - [人工智能、机器学习和深度学习：它们之间的关系](ARTIFICIAL%20INTELLIGENCE,%20MACHINE%20LEARNING%20AND%20DEEP%20LEARNING:%20HOW%20THEY%20ALL%20RELATE)
  - [人工智能与机器学习的历史](The%20History%20of%20AI%20and%20Machine%20Learning)
  - [人工智能与机器学习](Artificial%20Intelligence%20and%20Machine%20Learning)
  - [人工智能的现状如何？](Where%20are%20we%20now%20with%20Artificial%20Intelligence?)
  - [从数据中学习表征](Learning%20representation%20from%20data)
  - [深度学习迄今的成就](What%20Deep%20Learning%20has%20done%20so%20far)
  - [人工智能的前景](The%20promise%20of%20AI)
  - [机器学习：深度学习的前奏](Machine%20Learning:%20Just%20before%20Deep%20learning)
  - [概率建模](Probabilistic%20Modeling)
  - [早期神经网络](Early%20Neural%20networks)
  - [核方法](Kernel%20Methods)
  - [为什么是深度学习？](Why%20Deep%20learning?)
  - [硬件](Hardware)
  - [数据](Data)
  - [算法](Algorithm)
  - [让深度学习变得简单](Making%20Deep%20Learning%20easy)
- 第二章
  - [理解神经网络](UNDERSTANDING%20THE%20NEURAL%20NETWORK)
  - [关于Keras](About%20Keras)
  - [Keras与TensorFlow 2.0](Keras%20&%20TensorFlow%202.0)
  - [与Keras的初次接触](Making%20your%20first%20contact%20with%20Keras)
  - [Keras的安装与兼容性](Installation%20&%20compatibility%20of%20Keras)
  - 成为Keras专家
    - 函数式API
    - 训练、评估与推理
    - 自定义损失函数
    - 处理不符合标准签名的损失和指标
    - 自动划分验证集
    - 从tf.data数据集进行训练与评估
    - 使用验证数据集
    - 支持的其他输入格式
    - 将keras.utils.Sequence对象部署为输入
    - 使用类别权重和样本权重
      - 类别权重
      - 样本权重
    - 向多输入、多输出模型传递数据
- 第三章
  - TensorFlow：单层感知机
    - 单层感知机
    - 设计算法进行线性回归的步骤
    - 多层感知机
    - TensorFlow的应用
- 关于作者

# 第一章
## 人工智能、机器学习和深度学习：它们之间的关系

人工智能已成为人类的希望，试图连接机器与人类之间的每一个节点。有了智能机器，人类可以像与人交流一样轻松地与它们互动。人工智能带来了许多承诺，其中许多在近期已经显现。例如：

- 人工智能构成了智能设备的基础，这些设备近期被用于提供出行提醒和天气报告。例如，假设你计划一次紧急旅行；你可以使用你的智能设备（iPhone、iPad、Apple Watch、Fitbit设备等）来预测你将前往的城市或国家的天气报告。这样，你就能更好地决定是否可以出行。
- 人工智能以智能机器人的形式，已被用于向大量人群发送邀请，甚至可以向特定群体发送定制化的邀请。

以上例子只是为了说明人工智能在日常生活中的简单应用，适用于那些对这个看似热议的领域——人工智能——如何帮助他们简化日常任务感兴趣的人。

## 人工智能与机器学习的历史

你可能一直在想人工智能从何而来，嗯，可以说它并非仅凭梦想就演变成了今天的模样。那些长期想象一个仅凭思考就能让事情发生的世界的人们，有着——并且现在仍然有着——切实的计划。人工智能植根于统计学和军事科学，并得到了数学、哲学、认知科学和心理学的重大贡献。人工智能最初的动机是追求让计算机具备更强的独立推理能力。许多对历史感兴趣的人将人工智能的起源追溯到1956年达特茅斯的一个研究项目。根据历史记载，该项目探讨了符号方法和问题解决等热门话题。几年后，美国国防部接手了人工智能的工作，专注于让计算机模仿人类处理思想的方式。

例如，美国国防高级研究计划局（DARPA）在20世纪70年代完成了一个项目，成功匹配了美国所有的街道。甚至在亚马逊、微软或谷歌诞生之前，美国国防高级研究计划局（DARPA）在2003年就创建了智能个人助手。这为当今计算机中可观察到的自动化和形式化推理铺平了道路。

## 人工智能与机器学习

虽然人工智能涉及模仿人类能力的全面科学，但机器学习是人工智能的一个特定子集，它训练机器如何整合学习。机器学习和深度学习都是人工智能的子集。

总的来说，人工智能有许多子领域，包括：

- **机器学习**：这自动化了分析模型的构建。它运用运筹学、神经网络、物理和统计学的方法，在没有明确指示的情况下探索数据中的隐藏见解。
- **神经网络**：这是一种受人脑工作方式启发的机器学习类型。它实际上是一个计算系统，由相互连接的单元组成，这些单元通过响应外部输入来处理信息，从而在单元之间传递信息。这个过程实际上需要对数据进行多次处理，以建立连接并从未定义的数据中获取意义。
- **深度学习**：它利用具有多层处理单元的大型神经网络，严重依赖计算能力的进步和增强的训练方法，以从海量数据中学习复杂的模式。常见的应用领域包括语音和图像识别。
- **计算机视觉**：它特别依赖深度学习和模式识别来识别视频或图像中的内容。当机器被赋予处理、分析和理解图像的能力时，它们就能实时捕捉视频或图像，并对其周围环境进行解读。
- **自然语言处理**：这指的是计算机分析、理解并生成人类语言（包括语音）的能力。自然语言处理的下一阶段是自然语言交互，它使人类能够使用日常语言与计算机交谈以执行任务。

虽然机器学习基于机器应该能够通过经验适应和学习的信念，但人工智能涉及一个更广泛的概念，即机器能够以“智能”的方式执行任务。

人工智能利用深度学习、机器学习和其他一些技术来解决现实生活中的问题。

## 人工智能的现状如何？

有了人工智能，人们现在可以向机器提问（尽管是大声地），并期望得到关于任何事情的回答——从库存、销售、客户保留、欺诈检测和预防等。人工智能还可以赋予计算机发现你从未想过的信息的能力。人工智能将为你提供数据的简单摘要，同时帮助你建议其他分析方法。它还可以分享与之前提出的问题相关的细节；无论是您自己还是过去提出相同问题的其他人。答案通常会显示在屏幕上或以对话方式提供。

我们如何将所有这些应用于现实世界？例如，在医疗保健领域，可以更快地确定治疗的有效性。此外，在零售业，您可以快速获得关于附加商品的建议。在金融领域，预防欺诈变得非常容易，而不仅仅是检测欺诈。

在上述每种情况中，机器都知道需要什么细节，检查所有变量之间的关系，设计答案——然后将其提供给您，让您能够进一步查询。

## 从数据中学习表示

要解释深度学习，并完全理解深度学习与其他一些机器学习方法之间的差异，您需要理解机器学习算法实际上在做什么。您已经看到机器学习如何在用户提供一些指令的情况下执行任务。要完全理解机器学习，您需要三样东西；

- **输入数据点**。例如，如果您的任务是语音识别，人们说话的声音文件可以是输入数据点的来源。但如果您的任务是图像标记或识别，输入数据点可以是图片文件。
- **您期望的输出示例。** 如果任务是语音识别任务，预期的输出可以是声音文件的人工生成的转录文本。如果任务是关于图像的，预期的输出可以是“猫”、“狗”等结果。
- 一种知道或确定算法是否在做正确事情的方法，以确定算法当前输出与您期望输出之间的距离。这通常被用作有效调整算法工作方式的指标。这种调整就是所谓的“学习”。

良好的机器学习模型将能够将其所有输入数据转换为有意义的输出。因此，深度学习和机器学习的主要问题是数据的有意义转换，或者换句话说，理解可用输入数据的重要“表示”，这实际上是能让您更接近预期输出的表示。在开始之前，让我们先理解什么是表示。核心上，表示只是看待数据的不同方法——“编码”或“表示”您的数据。例如，您可以将彩色图像编码为HSV格式（“色调-饱和度-值”）或RGB格式（“红-绿-蓝”）：相同的数据以两种方式表示。

如果一个任务在一种表示下难以执行，那么在第二种表示下该任务很可能变得容易。例如，任务“选择图像中所有红色像素”使用RGB格式特别简单，而任务“让图像饱和度降低”在第二种表示（即HSV格式）中实际上是一个简单的任务。机器学习模型都是关于为各种输入数据获取适当的表示，转换数据使其更符合您正在执行的任务，例如分类任务。

## 深度学习迄今的成就

尽管该领域是机器学习的一个子领域，但它直到2010年才在全球范围内广为人知。它已经能够解决涉及“听”和“看”的问题，这些对机器来说似乎陌生，但对人类来说却是常见的事情。

实际上，深度学习领域已经帮助实现了以下里程碑，您可以看到所有这些成就都处于机器学习的困难水平；

- 图像分类：深度学习可以将图像分类到非常接近人类水平的程度。
- 语音识别：深度学习可以将语音识别到非常接近人类水平的程度。
- 手写转录：深度学习可以将手写转录到非常接近人类水平的程度。
- 机器翻译的改进。
- 文本到语音转换的改进。
- 数字助手，如亚马逊Alexa或谷歌Now。
- 自动驾驶：现在，在人工智能和深度学习的帮助下，我们可以拥有无需人为控制即可驶向目的地的汽车。
- 广告定向的改进，如必应、谷歌和百度所部署的那样。
- 网络搜索结果的改进。
- 回答自然语言问题。
- 超人类的围棋水平。

## 高期望：深度学习尚未实现的目标

可以理解的是，深度学习已经帮助人类解决了无数问题，但由于该领域刚刚开始获得动力并获得广泛关注，对深度学习未来几年能够做什么的预测似乎远高于实际可实现的水平。尽管深度学习的一些奇迹般应用，如自动驾驶汽车已经出现，但更多此类应用在很长一段时间内仍将难以实现，例如计算机像人类一样理解自然语言的能力、像人类一样翻译任意语言的机器，以及可信的对话系统。总而言之，目前不应过多关注任何与“人类水平通用智能”相关的话题。这种高期望的威胁在于，如果结果在合理框架内未能显现，为这些项目预留的资金将耗尽，进展将放缓，即使这些资金本可以集中在看似可实现的人工智能项目上。我们过去已经看到类似的事情发生，因为人工智能经历了几次高度乐观的周期，随后是失望和怀疑，以及研究资金的短缺。

它始于1960年代的符号人工智能。在那些早期阶段，对人工智能的期望很高。符号人工智能方法的主要支持者和先驱之一是马文·明斯基，他在1967年声称：“在一代人之内[...]创造‘人工智能’的问题将基本得到解决”。大约三年后，在1970年，他提出了一个更精确的预测：“在三到八年内，我们将拥有一台具有普通人类一般智能的机器”。到2020年，像他所说的那样的成就仍然被认为有点遥远。实际上，无法预测人工智能需要多长时间才能达到这些高期望，但在1970年代，许多人工智能专家相信变革就在眼前。几年后，由于这些高期望未能产生结果，人工智能研究人员和投资者将注意力从人工智能上转移开。这甚至不是最后一次，因为一波新的符号人工智能——“专家系统”——在1980年代开始在大公司中兴起。尽管它们取得了一些成功，促使许多大公司开始建立自己的内部人工智能部门，以致力于专家系统。到1985年，公司每年在专家系统上的投资超过十亿美元，而到了1990年代初，维护这些系统变得更加困难。现在看来，我们能做的最好的事情就是让专家们更多地研究深度学习，同时给出可实现里程碑的时间表。

## 人工智能的承诺

尽管关于人工智能不是什么的误解广泛流传，但我们仍然不能不审视未来人工智能看似光明的承诺。就目前而言，世界似乎刚刚开始使用深度学习来解决各种问题，从数字助手到医疗诊断，深度学习在这些问题上可能非常有用。从过去十年的观察来看，由于政府和企业机构理解人工智能如何帮助改变他们的生活和业务而投入的巨额资金，人工智能研究一直在以渐进的速度发展。尽管有巨额资金，但进展很少渗透到构成我们整个世界的过程和设计中。这是因为大部分人工智能研究结果尚未应用，或者这些结果尚未应用到它们实际能解决问题的最大限度。如果您愿意检查，您医院的医生对人工智能一无所知，处理您住所附近那个小组织财务承诺的会计师可能也不知道人工智能如何让他的工作更轻松，甚至您自己也对人工智能如何成为您日常活动中的头号救星没有任何线索。是的，您已经开始使用智能手机上的数字助手来获取棘手问题的结论性答案。您一直在使用亚马逊获取关于新产品的有用建议。尽管如此，与人工智能应该达到的水平和位置相比，这些仍然很小，您使用的工具至少应该是我们日常生活中通常可以部署的普通工具。人工智能尚未成为我们生活、饮食、呼吸、思考和繁衍方式的核心。老实说，这正是人工智能现在应该达到的位置。从目前的情况来看，可能很难相信人工智能会带来巨大的对我们的生活产生影响，因为此时人工智能尚未闻名——就像二十年前人们难以相信互联网能发展到今天这样。大约二三十年前，大多数人还不知道互联网如何能帮助他们的业务并塑造他们的生活，但你现在可以看到我们与互联网所处的位置——人们在互联网上投放广告，一次就能触达数百万人。同样的情况也将适用于深度学习，因为人工智能才刚刚起步。在不久的将来，人工智能将成为你的头号助手，教导你的孩子，将货物送到你家门口，并在你坐在车内惊叹时轻松驾驶你的汽车。人工智能已被预见将帮助科学家在从数学到基因组学等各个领域做出最新发现。尽管沿途会有挑战，但当然人工智能总会重回正轨。未来，人工智能将成为构成我们日常生活和社会的每一个微小过程的核心。短期时间框架可能在现实中难以实现，但长期愿景值得投资。人工智能可能需要几年时间才能达到其最大潜力，但你可以放心，我们正在接近目标。人工智能很快就会到来，当它到来时，它将改变我们看待事物的方式。

## 机器学习：深度学习之前

尽管深度学习现在正获得公众急需的关注，但它实际上并非最早的机器学习。有时，深度学习可能不一定是完成某项工作的合适工具——可能是因为缺乏足够的数据使深度学习发挥作用。解决这个问题的一种方法是了解其他方法，然后尽可能多地实践它们。虽然本书并非试图深入探讨经典机器学习方法的细节，但将简要讨论这些机器学习方法是如何产生的历史，以便我们能够知道深度学习的位置以及如何最好地处理它。

## 概率建模

当你谈论将统计原理应用于数据分析时，你当然是在谈论概率建模。概率建模是最早的机器学习类型之一，并且至今仍被广泛部署。朴素贝叶斯算法是概率建模中使用最广泛的算法之一。朴素贝叶斯只是一类基于贝叶斯定理的机器学习分类器，同时假设输入数据中的每个特征都是独立的（这是一个朴素的假设，名称由此而来）。这类数据分析实际上早于计算机，甚至在开始使用计算机实现之前几十年就已手动应用。朴素贝叶斯理论和统计学的基础实际上可以追溯到18世纪，而这些基础正是开始部署朴素贝叶斯分类器所需的全部。另一个密切相关的模型是逻辑回归（logreg），它通常被认为是当代机器学习的“hello world”。逻辑回归实际上是一种分类算法，而不是回归算法。就像朴素贝叶斯一样，逻辑回归也早于计算机，并且由于其通用性和简单性，至今仍然非常有用。通常，数据科学家会在数据表上查询它，以便实际感受手头分类的类型。

## 早期神经网络

神经网络的初始迭代已被现代版本完全取代，这些现代版本现在在深度学习领域随处可见。尽管如此，了解深度学习的来源仍然是有益的。实际上，神经网络的核心思想最早在1950年代以玩具形式研究，这个概念花了一些时间才真正开始。在很长一段时间里，问题一直是缺乏训练大型神经网络的资源。这个问题在1980年代得到解决，当时许多人重新发现了反向传播算法，该算法通过部署梯度下降优化形成了一种训练参数操作的方法，然后开始将其应用于神经网络。神经网络应用中记录的第一次成功是在1989年，当时Yann LeCun将早期的卷积神经网络概念和反向传播结合在一起，然后应用它来解决手写数字分类问题。结果被称为“LeNet”，随后被美国邮政局部署，用于自动读取邮件信封上的邮政编码。

## 核方法

在1990年代，当神经网络开始在研究者中获得动力时，一种新的系统化机器学习方法——**核方法**——迅速闻名，然后将神经网络明显地推向了遗忘。核方法是一组分类算法，其中**支持向量机（SVM）**最为著名。支持向量机的现代方法由Cortes和Vapnik在1990年代初在贝尔实验室设计，并于1995年发表。尽管可以追溯到1963年，Vapnik和Chervonenkis发表了SVM的旧版本。SVM的目的是通过探索良好的“决策边界”来解决分类问题。“决策边界”实际上可以被视为一个表面或一条线，将你的训练数据分成两个不同的空间，对应两个不同的类别。因此，要正确分类新的数据点，你只需检查它们落在决策边界上的位置。

SVM使用两种方法来探索这些边界；

- 第一种方法是将数据映射到一个新的高维表示，其中决策边界可以表示为一个超平面
- 然后你可以通过最大化超平面与每个点附近的数据点之间的实际距离来计算一个好的决策边界。这一步被称为“最大化间隔”。这使得边界能够准确地泛化到数据集之外的新样本。

这种将数据映射到使分类问题变得更简单的表示的方法实际上在理论上是一个很好的辩论，但挑战在于它在计算上特别棘手。这实际上是“核技巧”发挥作用的地方，它构成了核方法命名的主要思想。要点是：当你想在新空间中找到好的决策超平面时，你不一定需要在新空间中找到点的坐标。你只需要计算该空间中点对之间的距离，这可以使用核函数正确完成。核函数本质上是一个计算上足够可处理的操作，可以将起始空间中的任何两个点映射到目标表示空间中点之间的距离。核函数是特别手工制作的，而不是通过从数据中学习。但在SVM中，唯一学习的是分离超平面。在它们开发的时期，SVM能够在被认为简单的分类问题上表现出最先进的性能。此外，SVM是少数几个有广泛理论支持并经过一些严格数学审查的机器学习程序之一，使其易于理解和解释。由于这些重要特性，SVM在该领域非常受欢迎了很长时间。唯一的缺点是SVM似乎难以处理大型数据集，并且无法为图像分类等问题提供可靠的结果。因为SVM是一种不实在的方法，当你想应用该方法解决感知问题（如图像分类）时，你需要首先通过手动方法提取有用的表示。这种提取被称为特征工程，通常很脆弱且困难。

## 为什么是深度学习？

深度学习用于计算机视觉的两个核心主题——反向传播和卷积神经网络——到1989年时已经是获得广泛认可的概念。LSTM算法是深度学习用于时间序列的基础，于1997年问世，此后该算法没有变化。现在要问的问题是，为什么深度学习直到2012年才开始流行？在这几十年里，哪些事情做得不同了？本质上，只有三股力量在推动机器学习的进步，它们是；

- 硬件
- 算法进步。
- 数据集和基准。

由于算法进步领域是基于实验发现而非理论建立的，因此只有在有适当的硬件和数据来试验新想法或改进旧想法时，它才成为参考的东西。机器学习领域与物理学和数学不同，它不是一个主要进展可以仅靠纸笔完成的领域，因为它是一个工程与科学领域的核心结合，其中实用性和可见性是核心。

因此，在整个1990年代和2000年代，真正的问题在于硬件和数据。但那个时期发生的事情是：互联网被广泛接受，图形芯片为游戏而制造。

## 硬件

在大约十年的时间里（从1990年到2010年），中央处理器（CPU）的速度比计算机早期出现时快了大约5000倍。因此，现在比以前更容易在笔记本电脑上运行深度学习模板，而这在大约25年前是不可能的。然而，部署在语音识别或计算机视觉中的那种深度学习模型需要非常高的计算量级，至少比你的笔记本电脑能处理的要高得多。在2000年代，像AMD和NVIDIA这样的大公司投入了数十亿美元开发更快的GPU（图形处理单元），这些GPU足够强大，可以驱动那些似乎需要更高图形效果的视频游戏。当时，你屏幕上的高级3D视图是由廉价的超级计算机实时渲染的。AMD和NVIDIA的大量投资现在为研究界带来了好处。2007年，NVIDIA推出了CUDA，这实际上是其GPU的一个接口。

一小部分图形处理单元开始在许多应用中取代一些庞大的中央处理器集群，首先是在物理建模领域。

深度神经网络具有高度集中的小矩阵乘法，同时具有高度并行性，许多研究人员开始编写神经网络的CUDA实现——Alex Krizhevsky和Dan Ciresan是其中的先驱。因此，我们可以说游戏产业实际上补贴了超级计算，以满足下一代人工智能的标准。你会同意，伟大的发明有时始于游戏。现在，NVIDIA Titan X是一款游戏GPU，在2015年底售价约1000美元，其单精度峰值性能可达6.6 TLOPS，即每秒6.6万亿次浮点32位运算。这实际上比你今天使用的笔记本电脑的性能高出约350倍。在Titan X上，训练一个几年前能赢得比赛的ImageNet模型只需几天时间。与此同时，大公司使用许多专为深度学习设计的GPU来训练深度学习模型。

当然，这种集群的看似强大的计算能力，如果没有现代图形处理单元的使用，是永远不可能实现的。事实上，正如我们所说，专注于深度学习的行业已经开始超越GPU，现在正在投资高效且专用的深度学习芯片。2016年，谷歌在其年度I/O大会上公布了其张量处理单元（Tensor Processing Unit）项目，该项目将比GPU快十倍。

## 数据

人工智能已被无数次认为是新的工业革命。最好说，如果深度学习是这场革命的引擎，那么数据就是汽车。数据实际上是驱动智能机器的原材料，没有足够的数据就什么也做不了。谈到数据，最大的游戏规则改变者一直是互联网，它持续高涨，使得收集和共享用于机器学习的超大规模数据变得特别可行。如今，大型组织正在处理视频数据集、图像数据集和自然语言数据集，如果没有互联网，这些是不可能实现的。例如，Flickr上的用户生成图像标签一直是计算机视觉的重要数据来源，YouTube视频也是如此。维基百科是自然语言处理（NLP）的一个大型数据集。如果深度学习研究的增长可以归因于一个因素，那当然是ImageNet数据集。ImageNet数据集包含140万张图像，这些图像经过手工标注，大约有1000个图像类别（大约每个类别一张图像）。实际上，驱动ImageNet特殊性的不仅仅是其庞大的图像规模，还有与之相关的竞赛。根据Kaggle.com在2010年的说法，健康的竞赛是激励工程师和研究人员做得更多的完美方式。有了共同的基准，研究人员将相互竞争，以推动尽可能干净的研究。

## 算法

除了数据和快速硬件之外，在设计可靠的神经网络训练方法方面仍然存在一些差距，这个问题一直持续到2000年代末。
因此，在神经网络方面仍然存在一些知识匮乏，因为它们只能产生一两层表示。因此，与支持向量机（SVM）或随机森林相比，神经网络无法大放异彩，后者可以被认为是一种更精炼的浅层方法。主要问题是通过深层堆叠层的“梯度传播”。在训练神经网络中部署的反馈信号通常会随着层数的增加而逐渐消失。这种情况在2009-2010年发生了变化，当时开发了许多简单但重要的算法改进，这些改进允许改进的梯度传播。这些包括：

- 神经层更好的“激活函数”。
- 更好的“权重初始化方案”。它始于逐层预训练，但很快就被放弃了。
- 更好的“优化方案”，例如*RMSprop*和*Adam*。

深度学习开始大放异彩，大约是在这些改进开始允许使用超过十（10）层的模型进行训练的时候。最终，在2014年、2015年和2016年，研究人员能够提出先进的设计来进一步辅助梯度传播，例如残差连接、批归一化和深度可分离卷积。现在，可以从头开始训练具有许多层深度的模型。

## 让深度学习变得简单

推动更多人深入了解深度学习的一个主要关键影响因素一直是，部署所需的工具集已经完全民主化。在过去，从事深度学习领域的工作需要精通CUDA和C++，而只有少数人擅长这些。现在，进行深度学习高级研究所需的大部分内容是基本的Python专业知识。如果没有TensorFlow和Theano的发展，这可能是不可能的，它们是Python语言的两个符号张量框架，可以很好地与自动微分配合使用，增加了以用户为中心的库（如Keras），并简化了新模型，使学习更具吸引力。Keras在2015年早期发布后，实际上已经成为许多初创公司、研究人员和研究生在该领域的首选学习解决方案。

# 第二章
## 理解神经网络

要有效地学习神经网络的概念，你需要很好地掌握**Keras Python库**。

## 关于Keras

Keras是一个用Python编写的流行深度学习应用程序编程接口，使用TensorFlow机器学习平台。Keras的构建是出于对机器学习快速实验的需求。能够快速从想法变为现实对于高效研究至关重要。

## Keras与TensorFlow 2.0

TensorFlow 2.0是一个开源的、端到端的机器学习平台。可以将TensorFlow视为可微分编程的基础设施层。TensorFlow 2.0有四个（4）主要能力：

- 在TPU、GPU或CPU上高效执行被认为是低级别的张量操作。
- 评估任何任意可微分函数或表达式的梯度。
- 提供一个媒介，使计算扩展可访问于许多设备（例如，橡树岭国家实验室的Summit超级计算机，跨越约27,000个GPU）。
- 将程序（“图”）传输到浏览器、服务器、嵌入式设备和移动设备，这些被认为是外部运行时。

Keras实际上是TensorFlow 2.0的高级应用程序编程接口：一个高效且易于使用的接口，用于提供与机器学习相关的问题解决方案，特别专注于现代深度学习。Keras为构建和交付适用于机器学习的解决方案提供了重要的构建块和抽象，具有特别高的迭代速度。

Keras 让研究人员和工程师能够完全掌控 TensorFlow 2.0 的跨平台能力和卓越的可扩展性；这意味着 Keras 可以在大型 GPU 集群或 TPU 上运行，甚至可以导出到移动设备或浏览器上运行。

## 与 Keras 的初次接触

Keras 将**层**和**模型**作为其核心数据结构。Sequential 模型是层的线性堆叠，是最简单的模型类别。Keras 函数式 API 特别适合构建复杂架构。Keras 函数式 API 允许你构建任意的层图，或使用**子类化**从头开始编写你的模型。

**Sequential 模型**如下所示：

```
from tensorflow.keras.models import Sequential

model = Sequential()
```

堆叠层就像使用 `.add()` 一样简单：

```
from tensorflow.keras.layers import Dense

model.add(Dense(units=64, activation='relu'))
model.add(Dense(units=10, activation='softmax'))
```

一旦模型构建完成，你就可以使用 `.compile()` 来配置模型的学习结构：

```
model.compile(loss='categorical_crossentropy',
              optimizer='sgd',
              metrics=['accuracy'])
```

如果需要，优化器可以进一步配置。Keras 的基本理念是让简单的事情变得简单，同时在需要时赋予用户完全控制的能力。而用户能拥有的最大控制权，就是通过子类化轻松扩展源代码。

```
model.compile(loss=keras.losses.categorical_crossentropy,
              optimizer=keras.optimizers.SGD(learning_rate=0.01, momentum=0.9, nesterov=True))
```

现在，你可以：

- 对训练数据进行批量迭代

```
### x_train 和 y_train 是 Numpy 数组——就像在 Scikit-Learn API 中一样。
model.fit(x_train, y_train, epochs=5, batch_size=32)
```

- 一行代码评估你的指标和测试损失：

```
loss_and_metrics = model.evaluate(x_test, y_test, batch_size=128)
```

- 或者对新数据集进行预测：

```
classes = model.predict(x_test, batch_size=128)
```

你上面看到的代码片段只是使用 Keras 的基本方式，对于了解的人来说，它实际上类似于 Scikit-Learn API。

然而，Keras 是一个典型的高灵活性框架，在迭代最前沿的研究想法方面特别有效。Keras 使用了**复杂性渐进式披露**的理念：它易于上手，用户可以逐步扩展以处理更高级的用例，唯一的要求是在每个阶段进行渐进式学习。

就像你上面用几行代码评估和训练神经网络一样，Keras 也可以用于开发高级模型架构或一些特殊的训练流程。下面看看如何使用 TensorFlow GradientTape 结合 Keras 功能实现一个简单的训练循环：

```python
import tensorflow as tf

### 准备一个优化器。
optimizer = tf.keras.optimizers.Adam()
### 准备一个损失函数。
loss_fn = tf.keras.losses.kl_divergence

### 遍历数据集的批次。
for inputs, targets in dataset:
    # 打开一个 GradientTape。
    with tf.GradientTape() as tape:
        # 前向传播。
        predictions = model(inputs)
        # 计算此批次的损失值。
        loss_value = loss_fn(targets, predictions)

    # 获取损失相对于权重的梯度。
    gradients = tape.gradient(loss_value, model.trainable_weights)
    # 更新模型的权重。
    optimizer.apply_gradients(zip(gradients, model.trainable_weights))
```

## Keras 的安装与兼容性

TensorFlow 2.0 将 Keras 作为 `tensorflow.keras` 加载。如果你想开始使用 Keras，你需要安装 TensorFlow 2.0。TensorFlow 2.0/Keras 兼容于：

- Python 版本 3.5–3.8
- Ubuntu 16.04 或更高版本
- Windows 7、Windows 8 和 Windows 10。
- macOS 10.12.6 (Sierra) 或更高版本。

**要使用 pip 包安装 TensorFlow 2.0**，请按照以下步骤操作：

- 在你的系统上安装 Python IDE：所需的 Python 版本是 3.5–3.8，**pip** 和 venv 的版本应等于或大于 19.0。如果你已经安装了 Python、pip 和 venv，只需进入下一步。

```
$ python3 --version
$ pip3 --version
```

在 Ubuntu 上安装 Python、pip 和 venv：

```
$ sudo apt update
$ sudo apt install python3-dev python3-pip python3-venv
```

在 macOS 上安装 Python、pip 和 venv：

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
export PATH="/usr/local/opt/python/libexec/bin:$PATH"
### 如果你使用的是 macOS 10.12 (Sierra)，请使用 `export PATH="/usr/local/bin:/usr/local/sbin:$PATH"`
brew update
brew install python # Python 3
```

在 Windows 上安装 Python、pip 和 venv：
你需要安装 *Microsoft Visual C++ Redistributable for Visual Studio 2015, 2017, and 2019*。从 TensorFlow 2.1.0 版本开始，你需要 Visual Studio 包中的 `msvcp140_1.dll` 文件（该文件可能在旧的可再发行组件包中不可用）。该可再发行组件实际上随 *Visual Studio 2019* 提供，但需要单独安装：

1.  导航到 [Microsoft Visual C++ 下载页面](https://visualstudio.microsoft.com/visual-cpp-downloads/)，
2.  向下滚动页面，找到 *Visual Studio 2015, 2017 and 2019* 部分。
3.  下载并安装适用于你平台的 *Microsoft Visual C++ Redistributable for Visual Studio 2015, 2017 and 2019*。

## 成为 Keras 专家

### 函数式 API

**简介**

Keras 中的函数式 API 是构建比 `tf.keras.Sequential` API 更灵活模型的途径。函数式 API 可以处理具有共享层、多个输入或输出或非线性拓扑结构的模型。

其核心思想源于深度学习模型通常是一个层的有向无环图（DAG）这一事实，因此函数式 API 是一种构建*层图*的方法。

查看下面的模型：

```
(input: 784-dimensional vectors)
↓
[Dense (64 units, relu activation)]
↓
[Dense (64 units, relu activation)]
↓
[Dense (10 units, softmax activation)]
↓
(output: logits of a probability distribution over 10 classes)
```

你可以同意上述情况是一个具有三层的图。要使用函数式 API 构建此模型，你将从创建一个输入节点开始：

```python
inputs = keras.Input(shape=(784,))
```

数据的形状被设置为 784 维向量。你通常会省略批处理大小，因为这里只指定了每个样本的形状。

假设有一个输入图像的形状为 `(32, 32, 3)`，你可以使用：

```python
### 仅用于演示目的。
img_inputs = keras.Input(shape=(32, 32, 3))
```

返回的输入包含有关输入到模型的数据的 dtype 和形状的信息。形状是：

```
inputs.shape
```

```
TensorShape([None, 784])
```

而 dtype 类似于：

```
inputs.dtype
```

```
tf.float32
```

你可以通过在此 inputs 对象上调用一个层来在层图中创建另一个节点：

```
dense = layers.Dense(64, activation="relu")
x = dense(inputs)
```

“层调用”操作就像从 “inputs” 到创建的层画一个箭头。你实际上是将输入直接“传递”给密集层，而 `x` 作为输出返回。
查看下面如何向层图中添加更多层：

```
x = layers.Dense(64, activation="relu")(x)
outputs = layers.Dense(10)(x)
```

此时，只需在层图中指定模型的输入和输出，就可以创建一个模型：

```
model = keras.Model(inputs=inputs, outputs=outputs, name="mnist_model")
```

查看下面的模型摘要：

```
model.summary()
```

Model: "mnist_model"

| Layer (type) | Output Shape | Param # |
| :--- | :--- | :--- |
| input_1 (InputLayer) | [(None, 784)] | 0 |
| dense (Dense) | (None, 64) | 50240 |
| dense_1 (Dense) | (None, 64) | 4160 |
| dense_2 (Dense) | (None, 10) | 650 |

Total params: 55,050
Trainable params: 55,050
Non-trainable params: 0

该模型也可以绘制为图表；

keras.utils.plot_model(model, "my_first_model.png")

![](img/ee90b1193a10e64a1389fad794cddca1_30_0.png)

## 训练、评估与推理

对于使用函数式API构建的模型，其训练、评估和推理的工作方式与Sequential模型完全相同。

但在本例中，你将加载MNIST图像数据，将图像数据重塑为向量，让模型在数据上进行适当拟合（同时继续监控验证集上的性能），然后在测试数据上评估模型；

```python
(x_train, y_train), (x_test, y_test) = keras.datasets.mnist.load_data()

x_train = x_train.reshape(60000, 784).astype("float32") / 255
x_test = x_test.reshape(10000, 784).astype("float32") / 255

model.compile(
    loss=keras.losses.SparseCategoricalCrossentropy(from_logits=True),
    optimizer=keras.optimizers.RMSprop(),
    metrics=["accuracy"],
)

history = model.fit(x_train, y_train, batch_size=64, epochs=2,
                    validation_split=0.2)

test_scores = model.evaluate(x_test, y_test, verbose=2)
print("Test loss:", test_scores[0])
print("Test accuracy:", test_scores[1])
```

```
Epoch 1/2
750/750 [==============================] - 1s 1ms/step - loss: 0.5778 - accuracy: 0.8391 - val_loss: 0.1893 - val_accuracy: 0.9440
Epoch 2/2
750/750 [==============================] - 1s 832us/step - loss: 0.1739 - accuracy: 0.9476 - val_loss: 0.1564 - val_accuracy: 0.9528
313/313 - 0s - loss: 0.1497 - accuracy: 0.9528
Test loss: 0.14971688389778137
Test accuracy: 0.9527999758720398
```

当你想向任何特定模型的内置训练循环传递数据时，可以使用**NumPy数组**（如果数据量小且能放入内存），或者使用**tf.data Dataset对象**。你将看到如何将MNIST数据集用作NumPy数组，以正确展示如何使用损失函数、优化器和指标。请看下面的模型（虽然代码是使用函数式API构建的，但它同样可以是子类化模型或Sequential模型）；

```python
inputs = keras.Input(shape=(784,), name="digits")
x = layers.Dense(64, activation="relu", name="dense_1")(inputs)
x = layers.Dense(64, activation="relu", name="dense_2")(x)
outputs = layers.Dense(10, activation="softmax", name="predictions")(x)

model = keras.Model(inputs=inputs, outputs=outputs)
```

通常的端到端工作流程如下；

- 训练
- 在从原始训练数据生成的保留集上进行验证
- 在测试数据上进行评估

本例将使用MNIST数据；

```python
(x_train, y_train), (x_test, y_test) = keras.datasets.mnist.load_data()

### 预处理数据（这些是NumPy数组）
x_train = x_train.reshape(60000, 784).astype("float32") / 255
x_test = x_test.reshape(10000, 784).astype("float32") / 255

y_train = y_train.astype("float32")
y_test = y_test.astype("float32")

### 保留10,000个样本用于验证
x_val = x_train[-10000:]
y_val = y_train[-10000:]
x_train = x_train[:-10000]
y_train = y_train[:-10000]
```

训练配置包括优化器、指标和损失函数，具体如下；

```python
model.compile(
    optimizer=keras.optimizers.RMSprop(),  # 优化器
    # 要最小化的损失函数
    loss=keras.losses.SparseCategoricalCrossentropy(),
    # 要监控的指标列表
    metrics=[keras.metrics.SparseCategoricalAccuracy()],
)
```

将调用fit()方法来训练模型，它会将数据切分成大小为"batch_size"的各种"批次"，并在给定的"epochs"数内反复遍历整个数据集。

```python
print("Fit model on training data")
history = model.fit(
    x_train,
    y_train,
    batch_size=64,
    epochs=2,
    # 我们传递一些验证数据用于
    # 在每个epoch结束时监控验证损失和指标
    validation_data=(x_val, y_val),
)
```

```
Fit model on training data
Epoch 1/2
782/782 [==============================] - 1s 1ms/step - loss: 0.5879 - sparse_categorical_accuracy: 0.8391 - val_loss: 0.1893 - val_sparse_categorical_accuracy: 0.9440
Epoch 2/2
782/782 [==============================] - 1s 824us/step - loss: 0.1732 - sparse_categorical_accuracy: 0.9476 - val_loss: 0.1564 - val_sparse_categorical_accuracy: 0.9528
```

返回的"history"对象包含训练期间的指标值和损失值记录；

```python
history.history
```

```
{'loss': [0.34767386317253113, 0.1630229949951172],
 'sparse_categorical_accuracy': [0.9023799896240234, 0.951479971408844],
 'val_loss': [0.19535799324512482, 0.12865379452705383],
 'val_sparse_categorical_accuracy': [0.9452999830245972, 0.9617999792098999]}
```

模型将通过evaluate()在测试数据上进行评估；

```python
### 使用`evaluate`在测试数据上评估模型
print("Evaluate on test data")
results = model.evaluate(x_test, y_test, batch_size=128)
print("test loss, test acc:", results)

### 使用`predict`在新数据上生成预测（概率——最后一层的输出）
print("Generate predictions for 3 samples")
predictions = model.predict(x_test[:3])
print("predictions shape:", predictions.shape)
```

```
Evaluate on test data
79/79 [==============================] - 0s 736us/step - loss: 0.1365 - sparse_categorical_accuracy: 0.9590
test loss, test acc: [0.13652312755584717, 0.9589999914169312]
Generate predictions for 3 samples
predictions shape: (3, 10)
```

## compile()方法：指定损失函数、指标和优化器

要使用fit()高效地训练任何特定模型，需要指定一个优化器、一个损失函数和一些指标（可选）。

优化器、损失函数和指标通过compile()方法作为参数传递给模型：

```python
model.compile(
    optimizer=keras.optimizers.RMSprop(learning_rate=1e-3),
    loss=keras.losses.SparseCategoricalCrossentropy(),
    metrics=[keras.metrics.SparseCategoricalAccuracy()],
)
```

metrics参数必须是一个列表——模型可以包含任意数量的指标。

如果模型包含多个输出，可以为每个输出指定不同的指标和损失，并且可以调整每个输出对模型总损失的贡献。有关此内容的详细信息，请参阅"向多输入、多输出模型传递数据"部分。请注意，如果你接受默认设置，实际上可以使用标识符作为快捷方式来指定损失、指标和优化器；

```python
model.compile(
    optimizer="rmsprop",
    loss="sparse_categorical_crossentropy",
    metrics=["sparse_categorical_accuracy"],
)
```

你可以将所有内容放在一个函数中，如下所示；

```python
def get_uncompiled_model():
    inputs = keras.Input(shape=(784,), name="digits")
    x = layers.Dense(64, activation="relu", name="dense_1")(inputs)
    x = layers.Dense(64, activation="relu", name="dense_2")(x)
    outputs = layers.Dense(10, activation="softmax", name="predictions")(x)
    model = keras.Model(inputs=inputs, outputs=outputs)
    return model

def get_compiled_model():
    model = get_uncompiled_model()
    model.compile(
        optimizer="rmsprop",
        loss="sparse_categorical_crossentropy",
        metrics=["sparse_categorical_accuracy"],
    )
    return model
```

## 许多内置的优化器、损失函数和指标可用

简而言之，你不需要从头开始构建自己的优化器、损失函数和指标，因为它们已经是Keras API的一部分；

优化器：

- SGD()（带或不带动量）
- RMSprop()
- Adam()
- 等等。

损失函数：

- MeanSquaredError()
- KLDivergence()
- CosineSimilarity()
- 等等。

指标：

- AUC()
- Precision()
- Recall()
- 等等。

## 自定义损失函数

在Keras中，可以通过两种方式提供自定义损失函数。第一种是构建一个能够接受y_true和y_pred输入的函数。下面的例子展示了一个计算预测值与真实数据之间均方误差的损失函数；

```python
def custom_mean_squared_error(y_true, y_pred):
    return tf.math.reduce_mean(tf.square(y_true - y_pred))

model = get_uncompiled_model()
model.compile(optimizer=keras.optimizers.Adam(), loss=custom_mean_squared_error)

### 我们需要对标签进行独热编码以使用MSE
y_train_one_hot = tf.one_hot(y_train, depth=10)
model.fit(x_train, y_train_one_hot, batch_size=64, epochs=1)
```

```
782/782 [==============================] - 1s 661us/step - loss: 0.0269

<tensorflow.python.keras.callbacks.History at 0x14fc6af90>
```

如果你想使用一个除了y_true和y_pred之外还接受参数的损失函数，那么实际上可以子类化

## 处理不符合标准签名的损失和指标

绝大多数指标和损失都可以从 `y_true` 和 `y_pred` 计算得出，其中 `y_pred` 是模型的输出，尽管并非所有损失和指标都能通过这种方式计算。例如，正则化损失可能只需要某一层的激活值（在这种情况下没有目标值），而这样的激活值不一定是模型的输出。

在这样的例子中，可以通过自定义层的 `call` 方法在内部调用 `self.add_loss(loss_value)`。以这种方式添加的损失将在训练期间被添加到“主”损失中（即传递给 `compile()` 的那个损失）。下面的代码片段是一个简单的例子，其中添加了活动正则化（你应该理解活动正则化是所有 Keras 层的核心——这个层只是为了给出一个具体的实例）：

```python
class ActivityRegularizationLayer(layers.Layer):
    def call(self, inputs):
        self.add_loss(tf.reduce_sum(inputs) * 0.1)
        return inputs  # Pass-through layer.


inputs = keras.Input(shape=(784,), name="digits")
x = layers.Dense(64, activation="relu", name="dense_1")(inputs)

### Insert activity regularization as a layer
x = ActivityRegularizationLayer()(x)

x = layers.Dense(64, activation="relu", name="dense_2")(x)
outputs = layers.Dense(10, name="predictions")(x)

model = keras.Model(inputs=inputs, outputs=outputs)
model.compile(
    optimizer=keras.optimizers.RMSprop(learning_rate=1e-3),
    loss=keras.losses.SparseCategoricalCrossentropy(from_logits=True),
)

### The displayed loss will be much higher than before
### due to the regularization component.
model.fit(x_train, y_train, batch_size=64, epochs=1)
```

`add_metric()` 也可以用于执行相同的动作来记录指标值。

```python
class MetricLoggingLayer(layers.Layer):
    def call(self, inputs):
        # The `aggregation` argument defines
        # how to aggregate the per-batch values
        # over each epoch:
        # in this case we simply average them.
        self.add_metric(
            keras.backend.std(inputs), name="std_of_activation", aggregation="mean"
        )
        return inputs  # Pass-through layer.


inputs = keras.Input(shape=(784,), name="digits")
x = layers.Dense(64, activation="relu", name="dense_1")(inputs)

### Insert std logging as a layer.
x = MetricLoggingLayer()(x)

x = layers.Dense(64, activation="relu", name="dense_2")(x)
outputs = layers.Dense(10, name="predictions")(x)

model = keras.Model(inputs=inputs, outputs=outputs)
model.compile(
    optimizer=keras.optimizers.RMSprop(learning_rate=1e-3),
    loss=keras.losses.SparseCategoricalCrossentropy(from_logits=True),
)
model.fit(x_train, y_train, batch_size=64, epochs=1)
```

## 自动划分验证集

你可以注意到，在第一个端到端场景中使用了 `validation_data` 参数，将一个 NumPy 数组元组（`x_val`, `y_val`）传递给模型，以便在每个 epoch 结束时评估验证指标和验证损失。

考虑一个新的选项；参数 `validation_split` 使你能够自动保留部分训练数据用于验证。该参数的值代表要保留用于验证的数据比例；因此，你必须将其设置为大于零且小于一的值。例如，`validation_split=0.4` 表示“使用 40% 的数据用于验证”，而 `validation_split=0.5` 表示“使用 50% 的数据用于验证”。

上述验证是通过使用 `fit` 调用获得的任何特定数组的最后 x% 样本计算的，在任何打乱之前。请记住，`validation_split` 只能在使用 NumPy 数据进行训练时使用。

```python
model = get_compiled_model()
model.fit(x_train, y_train, batch_size=64, validation_split=0.2, epochs=1)
```

```
625/625 [==============================] - 1s 1ms/step - loss: 0.6143 - sparse_categorical_accuracy: 0.8025
<tensorflow.python.keras.callbacks.History at 0x150468390>
```

## 使用 tf.data 数据集进行训练和评估

在前几段中，你已经了解了如何使用优化器、指标和损失，你也看到了当数据以 NumPy 数组形式传递时，`fit` 中的 `validation_data` 和 `validation_split` 参数是如何工作的。

现在，让我们考虑一个你的数据是 `tf.data.Dataset` 对象形式的情况。

`tf.data` API 实际上是 TensorFlow 2.0 中的一组实用程序，用于以快速且可扩展的方式加载数据并进行预处理。

`Dataset` 实例也可以直接传递给 `evaluate()`、`fit()` 和 `predict()` 方法：

要创建自定义损失，你必须继承 `tf.keras.losses.Loss` 类，然后执行以下两个方法：

- `__init__(self)`：接受在调用损失函数时传递的参数。
- `call(self, y_true, y_pred)`：利用 (`y_true`) 目标值和 (`y_pred`) 模型预测值来计算模型的损失。

假设你想部署均方误差，但你想添加一个额外的项，该项能够抑制预测值远离 0.5 的情况（这是基于分类目标是 one-hot 编码且接受 0 到 1 之间的值的假设）。这使得你的模型不会过于自信，这可能会特别限制或减少过拟合。

请参阅下面了解如何完成：

```python
class CustomMSE(keras.losses.Loss):
    def __init__(self, regularization_factor=0.1, name="custom_mse"):
        super().__init__(name=name)
        self.regularization_factor = regularization_factor

    def call(self, y_true, y_pred):
        mse = tf.math.reduce_mean(tf.square(y_true - y_pred))
        reg = tf.math.reduce_mean(tf.square(0.5 - y_pred))
        return mse + reg * self.regularization_factor

model = get_uncompiled_model()
model.compile(optimizer=keras.optimizers.Adam(), loss=CustomMSE())

y_train_one_hot = tf.one_hot(y_train, depth=10)
model.fit(x_train, y_train_one_hot, batch_size=64, epochs=1)
```

```
782/782 [==============================] - 1s 736us/step - loss: 0.0487
<tensorflow.python.keras.callbacks.History at 0x14f571150>
```

如果你需要一个不属于 API 的指标，可以通过继承 `tf.keras.metrics.Metric` 类轻松创建自定义指标。这里将实现四个方法：

- `__init__(self)`：这是为指标创建状态变量的地方。
- `update_state(self, y_true, y_pred, sample_weight=None)`：利用模型预测值 `y_pred` 和目标值 `y_true` 来更新你的状态变量。
- `result(self)`：利用状态变量来计算最终结果。
- `reset_states(self)`：这是重新初始化指标状态的方法。

结果计算和状态更新是分开的（分别在 `update_state()` 和 `result()` 中）。这是因为在某些情况下，结果计算可能非常昂贵，只需要定期进行。

下面是一个简单的例子，展示了如何实现一个分类真正例指标，该指标将帮助你计算有多少样本被正确分类为属于特定类别：

```python
class CategoricalTruePositives(keras.metrics.Metric):
    def __init__(self, name="categorical_true_positives", **kwargs):
        super(CategoricalTruePositives, self).__init__(name=name, **kwargs)
        self.true_positives = self.add_weight(name="ctp", initializer="zeros")

    def update_state(self, y_true, y_pred, sample_weight=None):
        y_pred = tf.reshape(tf.argmax(y_pred, axis=1), shape=(-1, 1))
        values = tf.cast(y_true, "int32") == tf.cast(y_pred, "int32")
        values = tf.cast(values, "float32")
        if sample_weight is not None:
            sample_weight = tf.cast(sample_weight, "float32")
            values = tf.multiply(values, sample_weight)
        self.true_positives.assign_add(tf.reduce_sum(values))

    def result(self):
        return self.true_positives

    def reset_states(self):
        # The state of the metric will be reset at the start of each epoch.
        self.true_positives.assign(0.0)


model = get_uncompiled_model()
model.compile(
    optimizer=keras.optimizers.RMSprop(learning_rate=1e-3),
    loss=keras.losses.SparseCategoricalCrossentropy(),
    metrics=[CategoricalTruePositives()],
)
model.fit(x_train, y_train, batch_size=64, epochs=3)
```

## 使用验证数据集

你也可以将一个 Dataset 实例作为 `validation_data` 参数传递给 `fit()`：

```python
model = get_compiled_model()

### 准备训练数据集
train_dataset = tf.data.Dataset.from_tensor_slices((x_train, y_train))
train_dataset = train_dataset.shuffle(buffer_size=1024).batch(64)

### 准备验证数据集
val_dataset = tf.data.Dataset.from_tensor_slices((x_val, y_val))
val_dataset = val_dataset.batch(64)

model.fit(train_dataset, epochs=1, validation_data=val_dataset)
```

每个 epoch 结束后，模型将迭代验证数据集，然后评估验证指标和验证损失。

如果你计划仅使用数据集中的特定批次数进行训练，可以传递 `validation_steps` 参数，该参数指定了模型在中断验证并进入下一个 epoch 之前应使用数据集运行的精确训练步数；

```python
model = get_compiled_model()

### 准备训练数据集
train_dataset = tf.data.Dataset.from_tensor_slices((x_train, y_train))
train_dataset = train_dataset.shuffle(buffer_size=1024).batch(64)

### 准备验证数据集
val_dataset = tf.data.Dataset.from_tensor_slices((x_val, y_val))
val_dataset = val_dataset.batch(64)

model.fit(
    train_dataset,
    epochs=1,
    # 仅使用数据集的前 10 批次进行验证
    # 使用 `validation_steps` 参数
    validation_data=val_dataset,
    validation_steps=10,
)
```

## 支持的其他输入格式

除了 NumPy 数组、TensorFlow Datasets 和 eager tensors，实际上也可以使用 Pandas dataframes 或能够生成数据和标签批次的 Python 生成器来训练你的 Keras 模型。

特别是，`keras.utils.Sequence` 类提供了一个简单的接口来构建 Python 数据生成器，这些生成器可以被打乱顺序并且支持多进程。

通常，建议你使用：

- 如果你拥有少量数据且数据可以放入内存，则使用 NumPy 输入数据。
- 如果你的数据集很大且需要进行分布式训练，则使用 Dataset 对象。
- 如果你的数据集很大且需要进行自定义的 Python 端处理（例如，你只关注用于数据预处理或数据加载的外部库），则使用 Sequence 对象。

## 将 keras.utils.Sequence 对象作为输入部署

`keras.utils.Sequence` 实际上是一个实用工具，当你继承它时，可以用来获得一个具有两个重要属性的 Python 生成器：

- 它在多进程环境下表现良好。
- 它也可以被打乱顺序（例如，当你在 `fit()` 中传递 `shuffle=True` 时）。

一个 Sequence 必须能够实现两个方法：

- `__getitem__`
- `__len__`

`__getitem__` 方法应该能够返回一个完整的批次。如果你计划在 epoch 之间完全或轻微地修改数据集，可以实现 `on_epoch_end` 方法；见下文；

```python
from skimage.io import imread
from skimage.transform import resize
import numpy as np

### 这里，`filenames` 是图像路径的列表
### `labels` 是相关的标签。

class CIFAR10Sequence(Sequence):
    def __init__(self, filenames, labels, batch_size):
        self.filenames, self.labels = filenames, labels
        self.batch_size = batch_size

    def __len__(self):
        return int(np.ceil(len(self.filenames) / float(self.batch_size)))

    def __getitem__(self, idx):
        batch_x = self.filenames[idx * self.batch_size:(idx + 1) * self.batch_size]
        batch_y = self.labels[idx * self.batch_size:(idx + 1) * self.batch_size]
        return np.array([
            resize(imread(filename), (200, 200))
            for filename in batch_x]), np.array(batch_y)

sequence = CIFAR10Sequence(filenames, labels, batch_size)
model.fit(sequence, epochs=10)
```

## 使用类别权重和样本权重

根据默认设置，任何样本的权重通常是该样本在数据集中出现频率的一个因子。有两种方法可用于对数据进行加权，这两种方法不依赖于样本的频率。这两种方法包括：

- 类别权重，以及
- 样本权重

### 类别权重

类别权重通常在向 `Model.fit()` 的 `class_weight` 参数传递一个字典时设置。该字典将类别索引映射到通常应用于属于该类别的样本的权重。

这意味着你将能够平衡类别，而不必重新采样，甚至可以训练任何专注于特定类别的模型。

例如，如果类别 "0" 在你的数据集中只占类别 "1" 的一半，可以使用 `Model.fit(..., class_weight={0: 1., 1: 0.5})`。

下面是一个 NumPy 示例，其中使用了样本权重或类别权重来为类别 #5（即 MNIST 数据集中的数字 "5"）的实际分类提供更多权重。

```python
import numpy as np

class_weight = {
    0: 1.0,
    1: 1.0,
    2: 1.0,
    3: 1.0,
    4: 1.0,
    # 为类别 "5" 设置权重 "2"，
    # 使该类别重要性提高 2 倍
    5: 2.0,
    6: 1.0,
    7: 1.0,
    8: 1.0,
    9: 1.0,
}

print("Fit with class weight")
model = get_compiled_model()
model.fit(x_train, y_train, class_weight=class_weight, batch_size=64, epochs=1)
```

### 样本权重

当你不构建分类器时，可以使用 "样本权重"。这对于细粒度控制是必要的。

- 当你从 NumPy 数据进行训练时：你应该将 `sample_weight` 参数传递给 `Model.fit()`。
- 当你从 `tf.data` 或任何其他迭代器进行训练时：生成 `(input_batch, label_batch, sample_weight_batch)` 元组。

"样本权重" 数组是任何数字数组，它表示你批次中每个样本在评估总损失时可以具有的权重量。

```python
sample_weight = np.ones(shape=(len(y_train),))
sample_weight[y_train == 5] = 2.0

print("Fit with sample weight")
model = get_compiled_model()
model.fit(x_train, y_train, sample_weight=sample_weight, batch_size=64, epochs=1)
```

## 将数据传递给多输入、多输出模型

在前面的例子中，我们考虑了具有简单输入（形状为 `(764,)` 的张量）和单一输出（形状为 `(10,)` 的预测张量）的模型。但是，对于具有多个输入或输出的模型呢？

让我们考虑以下模型：它具有形状为 `(32, 32, 3)`（高度、宽度、通道）的图像输出和形状为 `(None, 10)`（时间步长、特征）的时间序列输入。该模型将具有两个从这些输入混合中评估的输出：一个 "分数"（形状为 `(1,)`）和一个在五个类别上的概率分布（形状为 `(5,)`）。

```python
image_input = keras.Input(shape=(32, 32, 3), name="img_input")
timeseries_input = keras.Input(shape=(None, 10), name="ts_input")

x1 = layers.Conv2D(3, 3)(image_input)
x1 = layers.GlobalMaxPooling2D()(x1)

x2 = layers.Conv1D(3, 3)(timeseries_input)
x2 = layers.GlobalMaxPooling1D()(x2)

x = layers.concatenate([x1, x2])

score_output = layers.Dense(1, name="score_output")(x)
class_output = layers.Dense(5, name="class_output")(x)

model = keras.Model(
    inputs=[image_input, timeseries_input], outputs=[score_output, class_output]
)
```

在编译时，可以通过将损失函数作为列表传递来为不同的输出指定不同的损失；

```python
model.compile(
    optimizer=keras.optimizers.RMSprop(1e-3),
    loss=[keras.losses.MeanSquaredError(), keras.losses.CategoricalCrossentropy()],
)
```

如果只向模型传递一个函数，那么每个输出都将共享该损失函数，这在这种情况。

另外，对于指标：

```python
model.compile(
    optimizer=keras.optimizers.RMSprop(1e-3),
    loss=[keras.losses.MeanSquaredError(), keras.losses.CategoricalCrossentropy()],
    metrics=[
        [
            keras.metrics.MeanAbsolutePercentageError(),
            keras.metrics.MeanAbsoluteError(),
        ],
        [keras.metrics.CategoricalAccuracy()],
    ],
)
```

# 第三章

## TensorFlow：单层感知机

为了正确评估单层感知机，有必要了解什么是人工神经网络（ANN）。人工神经网络（ANN）是指其机制受到生物神经电路工作方式启发的信息处理系统。人工神经网络（ANN）拥有多个相互连接的处理单元。请参阅下面的人工神经网络示意图；

![](img/ee90b1193a10e64a1389fad794cddca1_51_0.png)

上图表明，隐藏单元与外部网络进行着复杂的通信，但输入和输出单元仅通过网络的隐藏层进行通信。

节点的连接系统、层的实际数量、输出与输入之间的节点层级以及每层的神经元数量共同解释了神经网络的架构。
存在两种可能的架构类型，这两种类型实际上都集中于人工神经网络。它们包括：

- 单层感知机，以及
- 多层感知机

### 单层感知机

最早提出的神经模型是单层感知机。神经元的本地内存中有一个权重向量，单层感知机的评估是通过估算每个向量与向量对应元素的乘积之和来完成的。显示的输出将是激活函数的输入。

![](img/ee90b1193a10e64a1389fad794cddca1_52_0.png)

让我们研究如何通过部署TensorFlow来实现单层感知机以解决图像分类问题。展示单层感知机的最佳案例是通过“逻辑回归”的特征描述。

![](img/ee90b1193a10e64a1389fad794cddca1_53_0.png)

现在，你应该了解下面概述的训练逻辑回归的基本步骤；

- 在训练开始时，使用随机值初始化权重。
- 对于每个训练集元素，将估算实际输出与期望输出之间的误差。然后你可以利用计算出的误差来调整权重。
- 整个过程会持续重复，直到整个训练集的误差不小于指定的阈值，或者达到迭代次数限制。

逻辑回归是一种高效的预测分析工具。逻辑回归可用于正确描述数据，并解释一个因变量二元变量与一个或多个独立或名义变量之间的联系。

现在，我们将专注于通过部署TensorFlow实现线性回归的简单案例。线性回归或逻辑回归是一种受监督的机器学习方法，可用于对有序离散类别进行分类。在这里，你将构建一个模型，允许用户预测一个或多个独立变量与预测变量之间的关系。

这两个变量之间的关系被认为是线性的。假设X是自变量，Y是因变量，那么这两个变量的线性回归关系将如下所示；

**Y = Ax+b**

将设计一个线性回归算法，使你能够完全理解以下两个非常重要的概念；

- 代价函数，以及
- 梯度下降算法

你可以看到下面的线性回归示意图；

> **解释结果：**

$y = ax + b$

- $a$ 的值是**斜率**
- $b$ 的值是**y轴截距**
- $r$ 是**相关系数**
- $r^2$ 是**决定系数**

你可以看到下面的回归图；

![](img/ee90b1193a10e64a1389fad794cddca1_55_0.png)

### 设计算法实现线性回归的步骤

以下步骤是帮助你设计可行的线性回归算法的重要步骤；

**步骤 1**

首先要做的是导入用于绘制线性回归模块所需的模块。将导入Python NumPy库和Matplotlib。

```python
import numpy as np
import matplotlib.pyplot as plt
```

**步骤 2**

估算并指出逻辑回归所需的实际系数数量。

```python
number_of_points = 500
x_point = []
y_point = []
a = 0.22
b = 0.78
```

**步骤 3**

重复使用变量，在回归线内生成大约300个随机点；
Y = 0.22x+0.78

```python
for i in range(number_of_points):
    x = np.random.normal(0.0,0.5)
    y = a*x + b +np.random.normal(0.0,0.1)
    x_point.append([x])
    y_point.append([y])
```

**步骤 4**

你可以使用Matplotlib查看生成的点。

```python
plt.plot(x_point,y_point, 'o', label = 'Input Data')
plt.legend()
plt.show()
```

回归的完整代码如下；

```python
import numpy as np
import matplotlib.pyplot as plt

number_of_points = 500
x_point = []
y_point = []
a = 0.22
b = 0.78

for i in range(number_of_points):
    x = np.random.normal(0.0,0.5)
    y = a*x + b +np.random.normal(0.0,0.1)
    x_point.append([x])
    y_point.append([y])

plt.plot(x_point,y_point, 'o', label = 'Input Data')
plt.legend()
plt.show()
```

![](img/ee90b1193a10e64a1389fad794cddca1_57_0.png)

## 多层感知机

感知机可以被视为一个单一的模型神经元，它是更大神经网络的前身。

这是一个专业领域，探索我们如何利用生物大脑的简单模型来解决困难的计算问题，例如机器学习中的预测建模问题。其目的不是构建逼真的人类大脑模型，而是开发强大的数据结构和算法，用于对复杂问题进行建模。

神经网络的能力源于其理解训练数据中的表示并可视化如何将其与你计划预测的输出变量相关联的能力。神经网络的预测能力源于其多层结构或层次结构。这种数据结构可以学习在不同层次上表示概念，然后将它们组合起来以提供更高阶的特征。

## TensorFlow的应用

TensorFlow作为深度学习工具具有巨大的应用价值。它在分类、理解、创建、预测和感知等领域获得了最大的收益。TensorFlow的一些主要应用以及开源社区完成的许多其他优秀项目包括：

- 由*Mozilla*创建的Deep Speech是TensorFlow的一个实现，其灵感来源于百度Deep Speech的架构。代码可以在许可证下下载并使用 https://github.com/mozilla/DeepSpeech

![](img/ee90b1193a10e64a1389fad794cddca1_58_0.png)

- **RankBrain：** 这是由Google创建的，是深度神经网络在www.google.com搜索排名中的广泛应用。它构成了用于筛选其已知的数十亿页面并找到最相关页面的搜索算法的重要组成部分。RankBrain也是TensorFlow被讨论最多的应用。

![](img/ee90b1193a10e64a1389fad794cddca1_59_0.png)

- **Inception图像分类器：** 这也是由Google创建的，它是一个基线模型。它致力于实现一个非常精确的计算机视觉模型。赢得2014年Imagenet图像分类比赛的模型就是这个应用的一个典型例子。
- 来自斯坦福大学的用于药物发现的大规模多任务模型，是一个深度神经网络模型，可用于识别潜在的候选药物。

### 大规模多任务

通过设备端计算机视觉的光学字符识别，实现了实时翻译。

- 借助TensorFlow，你可以设计算法来可视化照片或绘画中的物体。你也可以训练你的电脑识别图像中的物体，并部署数据以处理新的有趣行为，了解大型数据集中自组织的异同，甚至理解如何完全生成新内容或关联其他图像的外观。你还可以教你的电脑创建和阅读新短语，这实际上是自然语言处理的一部分。
- TensorFlow同样可以与容器化工具（如docker）一起部署。例如，它可以用于部署一个使用字符级卷积网络的情感分析模型，以实现文本分类。

# 关于作者

**罗伯特·基辛格**是一位拥有五年苹果应用开发经验的苹果开发者。他也对评测数码产品和软件抱有浓厚兴趣。同时，他是一位在机器学习领域拥有非凡专业知识的程序员。罗伯特在该领域培训了大量人才。

**罗伯特**毕业于美国密歇根大学计算机科学与工程专业。
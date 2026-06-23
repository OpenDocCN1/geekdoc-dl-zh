

机器学习：基础、方法与应用

Teik Toe Teoh
Yu Jin Goh

# 商业管理中的人工智能

![](img/bceb168784e25043b055828414392650_0_0.png)

# 机器学习：基础、方法与应用

**丛书编辑**
Kay Chen Tan，香港理工大学计算系，中国香港
Dacheng Tao，悉尼科技大学，澳大利亚

本丛书出版的书籍聚焦于机器学习的理论与计算基础、先进方法论及实际应用，理想情况下将机器学习当代主题的数学严谨处理与相关算法设计的具体示例及现实世界应用演示相结合。目标读者包括计算机科学、计算机工程、电气工程、数据科学及相关领域的研究学生和研究人员，他们寻求一种便捷的媒介来追踪机器学习在基础、方法论和应用方面取得的进展。

涵盖的主题包括机器学习的所有领域，包括但不限于：

- 决策树
- 人工神经网络
- 核学习
- 贝叶斯学习
- 集成方法
- 降维与度量学习
- 强化学习
- 元学习与学会学习
- 模仿学习
- 计算学习理论
- 概率图模型
- 迁移学习
- 多视图与多任务学习
- 图神经网络
- 生成对抗网络
- 联邦学习

本丛书包括专著、入门和高级教科书以及前沿论文集。此外，它支持开放获取出版模式。

Teik Toe Teoh • Yu Jin Goh

# 商业管理中的人工智能

![](img/bceb168784e25043b055828414392650_3_0.png)

Teik Toe Teoh
信息技术与运营管理
南洋理工大学
新加坡，新加坡

Yu Jin Goh
新加坡，新加坡

ISSN 2730-9908
机器学习：基础、方法与应用
ISBN 978-981-99-4557-3
https://doi.org/10.1007/978-981-99-4558-0

ISSN 2730-9916（电子版）
ISBN 978-981-99-4558-0（电子书）

© 编者（如适用）和作者，根据与 Springer Nature Singapore Pte Ltd. 的独家许可，2023
本作品受版权保护。所有权利均由出版商独家许可，无论涉及材料的全部还是部分，特别是翻译、转载、插图重用、朗诵、广播、在微缩胶片或任何其他物理方式上复制，以及信息存储和检索、电子改编、计算机软件，或通过现在已知或未来开发的类似或不同方法进行传输的权利。
在本出版物中使用通用描述性名称、注册名称、商标、服务标志等，即使没有具体声明，也不意味着这些名称不受相关保护性法律法规的约束，因此可以自由使用。
出版商、作者和编辑有理由相信本书中的建议和信息在出版之日是真实和准确的。出版商、作者或编辑均不对本文所含材料或可能存在的任何错误或遗漏提供任何明示或暗示的保证。出版商对已出版地图中的管辖权主张和机构隶属关系保持中立。
本 Springer 印记由注册公司 Springer Nature Singapore Pte Ltd. 出版。
注册公司地址为：152 Beach Road, #21-01/04 Gateway East, Singapore 189721, Singapore
本产品中的纸张可回收利用。

# 前言

这本教科书是商业管理中人工智能的实用指南，由南洋理工大学的 Teoh Teik Toe 博士和 Goh Yu Jin 合著。它提供了多年来作为从业者将人工智能应用于商业应用所积累的大量学习材料和实际示例。

Teoh 博士在大数据、深度学习、网络安全、人工智能、机器学习和软件开发领域进行了超过 25 年的研究。他的作品已在 50 多种期刊、会议论文集、书籍和书籍章节中发表。他拥有南洋理工大学（NTU）计算机工程博士学位；纽卡斯尔大学工商管理博士学位；新加坡国立大学（NUS）法学硕士学位；伦敦大学（UoL）法学学士和法学硕士学位；以及特许金融分析师（CFA）、特许公认会计师公会（ACCA）和特许管理会计师公会（CIMA）资格。凭借在数据挖掘、定量分析、数据统计、金融、会计和法律领域超过 15 年的经验，他对商业与技术的协同作用充满热情。他相信人工智能应该为每个人所用，并渴望分享他在该领域的知识。

在职业生涯中，Teoh 博士一直向各种背景和经验水平的学生教授人工智能，包括那些编程知识有限的学生。在他的指导下，他的许多学生获得了编写自己的人工智能程序的信心。

Yu Jin 是一名拥有四年工作经验的人工智能工程师。他喜欢利用数据改进业务流程带来的挑战，并拥有 1.5 年的 AI 和数据科学教学经验。他合著了两篇关于 AI 和深度学习的会议论文，并热衷于将 AI 应用于各种用例，并使其为每个人所用。

人工智能是一个广泛的领域，涉及创建能够执行通常需要人类智能的任务的系统。随着在时间序列、图像、视频、语音和文本数据中的应用，AI 已变得足够通用，可以应用于所有类型的企业。然而，开发优秀的人工智能程序需要对该领域有深入的理解。虽然用于自动驾驶汽车和亚马逊 Alexa 等虚拟助手的概念可能看起来非常复杂且难以掌握，但本书将逐步介绍它们，并提供代码片段作为具体示例供读者学习。这种方法确保课程易于遵循。

本书旨在为读者提供易于理解的解释，说明如何应用人工智能来缓解企业面临的各种痛点。我们希望赋能那些渴望学习人工智能并将其应用于解决商业问题的个人。通过向读者介绍人工智能的潜力，本书旨在帮助他们理解如何充分利用这项技术以及如何将其用于他们的业务。通过本书汇编的材料，读者将获得创建此类系统以解决商业问题所需的知识。

本书第一部分向读者介绍了理解人工智能算法如何开发所需的各种关键概念。涵盖了人工智能中的分类、回归和聚类等主题，为初学者奠定坚实的基础。读者将学习将人工智能应用于非结构化数据的各种方法，以适当处理各种数据。

这为第二部分奠定了基础，读者将了解如何将人工智能应用于商业的各个方面。分享了人工智能的各种实现，允许读者生成自己的人工智能算法来执行各种任务，例如潜在客户评分、合同分析、使用评论进行 SWOT 分析以及产品需求预测。

新加坡，新加坡

Teik Toe Teoh
Yu Jin Goh

# 致谢

我们衷心感谢在本书撰写和出版过程中，所有给予我们支持和帮助的个人。

首先，我们要感谢所有协助收集和准备本书示例中所用数据的人员。本书中逐步讲解的示例之所以能够完成，完全得益于你们为人们实践人工智能而开发这些数据集的贡献。

其次，我们的教程和代码改编自多种来源。因此，我们要感谢在撰写本书过程中，我们从中学习的所有开发者。没有参考文献中作者们的工作，本书将无法完成。

第三，我们要向施普林格团队表示诚挚的谢意，感谢他们在将本书构想变为现实过程中提供的宝贵支持和指导。

第四，我们要感谢我们的同事和上司，他们对撰写本书表示了支持。没有我们所获得的支持，这本书将无法实现，我们对此深表感激。

最后，我们要感谢所有的家人和朋友在整个过程中的支持和鼓励。他们的爱、支持和鼓励激励我们完成了本书的撰写。吴宇进（Goh Yu Jin）要感谢他的家人，吴黄盛（Goh Huang Sheng）、罗琳茜（Loh Lin See）和吴燕娴（Goh Yan Xian），感谢他们在这段旅程中提供的支持。

# 目录

## 第一部分 人工智能算法

- 1 人工智能简介
  - 1.1 引言
  - 1.2 人工智能的历史
  - 1.3 人工智能算法的类型
  - 1.4 本书结构
  - 参考文献

- 2 回归
  - 2.1 线性回归
  - 2.2 决策树回归
  - 2.3 随机森林
  - 2.4 神经网络
  - 2.5 提升回归性能
    - 2.5.1 箱线图
    - 2.5.2 移除异常值
    - 2.5.3 移除缺失值
    - 2.5.4 特征重要性
  - 练习
  - 参考文献

- 3 分类
  - 3.1 逻辑回归
  - 3.2 决策树与随机森林
  - 3.3 神经网络
  - 3.4 支持向量机
    - 3.4.1 重要超参数
  - 3.5 朴素贝叶斯
  - 3.6 提升分类性能
  - 练习
  - 参考文献

- 4 聚类
  - 4.1 聚类简介
  - 4.2 K-均值聚类
  - 4.3 肘部法则
  - 练习
  - 参考文献

- 5 时间序列
  - 5.1 时间序列简介
  - 5.2 平稳性
  - 5.3 水平、趋势与季节性
  - 5.4 指数平滑
    - 5.4.1 简单指数平滑
    - 5.4.2 双重指数平滑（霍尔特指数平滑）
    - 5.4.3 三重指数平滑（霍尔特-温特斯指数平滑）
  - 5.5 移动平均平滑
  - 5.6 自回归
  - 5.7 移动平均过程
  - 5.8 SARIMA
  - 5.9 ARCH/GARCH
  - 练习
  - 参考文献

- 6 卷积神经网络
  - 6.1 卷积运算
  - 6.2 池化
  - 6.3 展平
  - 6.4 构建CNN
  - 6.5 CNN架构
    - 6.5.1 VGG16
    - 6.5.2 InceptionNet
    - 6.5.3 ResNet
  - 6.6 微调
  - 6.7 使用CNN的其他任务
    - 6.7.1 目标检测
    - 6.7.2 语义分割
  - 练习
  - 参考文献

- 7 文本挖掘
  - 7.1 数据准备
  - 7.2 用于分类的文本
  - 7.3 向量化
  - 7.4 TF-IDF
  - 7.5 网络爬虫
  - 7.6 分词
  - 7.7 词性标注
  - 7.8 词干提取与词形还原
  - 练习
  - 参考文献

- 8 聊天机器人、语音与自然语言处理
  - 8.1 语音转文本
  - 8.2 聊天机器人数据准备
    - 8.2.1 下载数据
    - 8.2.2 从文件读取数据
    - 8.2.3 为Seq2Seq模型准备数据
  - 8.3 定义编码器-解码器模型
  - 8.4 训练模型
  - 8.5 定义推理模型
  - 8.6 与我们的聊天机器人对话
  - 练习
  - 参考文献

## 第二部分 人工智能在商业管理中的应用

- 9 人工智能在人力资源管理中的应用
  - 9.1 人力资源管理简介
  - 9.2 人工智能在人力资源中的应用
  - 9.3 人工智能在人力资源中的具体应用
    - 9.3.1 薪资预测
    - 9.3.2 招聘
    - 9.3.3 课程推荐
    - 9.3.4 员工流失预测
  - 练习
  - 参考文献

- 10 人工智能在销售中的应用
  - 10.1 销售简介
    - 10.1.1 销售周期
  - 10.2 人工智能在销售中的应用
  - 10.3 人工智能在销售中的具体应用
    - 10.3.1 潜在客户评分
    - 10.3.2 销售助理聊天机器人
    - 10.3.3 产品推荐系统
    - 10.3.4 基于成对相关购买的推荐
  - 练习
  - 参考文献

# 目录

- 11 营销领域的人工智能 209
  - 11.1 营销简介 209
    - 11.1.1 销售与营销 211
  - 11.2 营销中的人工智能 211
  - 11.3 人工智能在营销中的应用 212
    - 11.3.1 客户细分 212
    - 11.3.2 分析品牌联想 219
  - 练习 222
  - 参考文献 223

- 12 供应链管理中的人工智能 225
  - 12.1 供应链管理简介 225
    - 12.1.1 供应链定义 225
    - 12.1.2 供应链模型类型 227
    - 12.1.3 牛鞭效应 228
    - 12.1.4 订单波动的原因 229
    - 12.1.5 减少牛鞭效应 229
  - 12.2 供应链管理中的人工智能 231
  - 12.3 人工智能在供应链管理中的应用 233
    - 12.3.1 带有异常检测的需求预测 233
    - 12.3.2 质量保证 239
    - 12.3.3 交货时间估算 245
    - 12.3.4 配送优化 249
  - 练习 254
  - 参考文献 255

- 13 运营管理中的人工智能 257
  - 13.1 运营管理简介 257
    - 13.1.1 业务流程管理 258
    - 13.1.2 六西格玛 259
    - 13.1.3 供应链管理（SCM）与运营管理（OM） 259
  - 13.2 运营管理中的人工智能 261
  - 13.3 人工智能在运营中的应用 262
    - 13.3.1 IT运营的根因分析 262
    - 13.3.2 预测性维护 267
    - 13.3.3 流程自动化 271
  - 练习 282
  - 参考文献 282

- 14 企业金融中的人工智能 283
  - 14.1 企业金融简介 283
  - 14.2 金融领域的人工智能 284
  - 14.3 人工智能在企业金融中的应用 285
    - 14.3.1 违约预测 285
    - 14.3.2 信用卡欺诈预测 294
  - 练习 302
  - 参考文献 302

- 15 商法中的人工智能 305
  - 15.1 商法简介 305
    - 15.1.1 企业类型 306
    - 15.1.2 商业法律类型 308
  - 15.2 商法中的人工智能 309
  - 15.3 人工智能在商法中的应用 311
    - 15.3.1 法律文件摘要 311
    - 15.3.2 合同审查助手 315
    - 15.3.3 法律研究助手 324
  - 练习 334
  - 参考文献 335

- 16 商业战略中的人工智能 337
  - 16.1 商业战略简介 337
    - 16.1.1 商业战略类型 337
    - 16.1.2 商业战略框架 339
    - 16.1.3 进入壁垒 343
  - 16.2 商业战略中的人工智能 344
  - 16.3 人工智能在商业战略中的应用 345
    - 16.3.1 初创公司收购 345
    - 16.3.2 识别最接近的竞争对手 353
    - 16.3.3 SWOT分析 367
  - 练习 377
  - 参考文献 377

- 索引 379

# 第一部分

# 人工智能算法

# 第一章

## 人工智能简介

### 1.1 引言

智能指的是获取知识并运用它们解决难题的能力。upGrad [1] 人类是高度智能的生物，几个世纪以来一直在学习并开发各种问题的解决方案。人工智能是人类试图在我们的机器中复制这种强大的先天学习能力。

能够自主学习的机器将能够深化其知识并做出更好的决策。此外，将人工智能与机器人技术相结合，将使我们能够受益于其带来的手工劳动效率提升和自动化。

通过使用人工智能，将有可能开发出能够自主运行而无需人类干预的解决方案。

人工智能领域非常广泛，涵盖了众多主题。人类存在许多不同类型的基础智能，人工智能工程师希望能够在他们的创造物中重现这些智能，例如：

- 视觉空间智能
- 语言智能
- 逻辑智能
- 身体动觉智能
- 人际智能

开发人工智能解决方案需要大量的前期投资来准备和清理数据。此过程如图1.1所示。为了开发一个有用的模型，收集的数据必须首先以算法能够使用的方式进行准备，并且必须执行特征提取以筛选出有用的特征，然后进行模型训练，最终进行模型测试。

### 1.1 机器学习

![](img/bceb168784e25043b055828414392650_15_0.png)

**图 1.1** 机器学习的流程与应用 [2]

这些算法可以针对不同数据类型的各种任务进行开发。人工智能算法可以用于的一些任务示例包括：

- 1. 图像识别
- 2. 语音识别
- 3. 光学字符识别
- 4. 智能数据分析
- 5. 定制数据类型
- 6. 传感数据分析

人工智能算法通常用于解决图 1.2 所示的四种不同类型问题中的一种：

**1. 分类**
分类任务用于对输入数据进行分类。算法旨在将数据归入各种预定义的类别，这些类别可以是二元的（例如，垃圾邮件与非垃圾邮件），也可以是多类的（例如，狗、猫、鸟、鱼）。

## 机器学习任务

![](img/bceb16784e25043b055828414392650_16_0.png)

图 1.2 机器学习任务的类型 [3]

**2. 回归**
回归任务用于预测真实或连续的值，例如年龄和薪水。可以进行进一步分析，以了解因变量将如何受到自变量的影响。

**3. 聚类**
聚类旨在根据数据点之间的相似性将其分组到特定的组中。它通常是一个无监督学习问题，旨在识别数据中自然存在的模式。

**4. 异常检测**
异常检测旨在通过学习什么是正常的，并将所有偏离正常的事物预测为异常来识别异常。异常可能不会经常发生，因此开发了专门的技术来尝试解决这些任务。

## 1.2 人工智能的历史

开发智能解决方案的挑战之一是能够衡量其成功与否。1950年，艾伦·图灵开发了图灵测试，以帮助确定机器是否具有智能。

除了图灵之外，许多其他学者和数学家也对这个话题深感兴趣。“人工智能”一词是在1956年的一次研讨会上创造的。多年来，各国政府一直推动人工智能解决方案的发展，直到1974年第一次人工智能寒冬开始。由于对该领域的冷漠和缓慢发展，人工智能研究一度停滞。然而，不久之后，人们对人工智能的兴趣重新燃起，使用了如果-那么逻辑，这在1980年引发了一次热潮，并在1988年随着如果-那么逻辑的局限性显现而消退。1995年，随着计算能力和大数据的广泛普及，人工智能开始大幅复兴，从而增加了开发更复杂人工智能解决方案的可能性。

自那以后，人工智能突飞猛进。1997年，一台名为“深蓝”的IBM计算机在国际象棋比赛中击败了俄罗斯冠军加里·卡斯帕罗夫。2016年，谷歌的AlphaGo在围棋比赛中击败了世界冠军李世石。

如今，人工智能无处不在，从手机到医院的医疗设备。无数企业正专注于利用人工智能构建更好的解决方案，并应对他们面临的各种困难。

## 1.3 人工智能算法的类型

如图 1.3 所示，人工智能算法通常有三种主要类型。每种类型都有其自身的优点和缺点：

- 1. **监督学习**
监督学习算法是三种算法中应用最广泛的一种。这些算法旨在从人类标注的数据中学习，以识别数据中所需的模式，从而预测和模仿标注者提供的答案。这些算法在学习手头任务方面非常有效，但需要标注者投入大量劳动力来标注所需的海量数据。
- 2. **无监督学习**
无监督学习算法旨在从无标签的数据中学习，以识别底层数据中自然存在的模式和聚类。此类算法在从数据中发现自然存在的模式方面非常有效，并且可以轻松使用大量数据，因为它们不需要监督学习所需的巨大标注工作。然而，呈现的结果可能难以理解，并且可能难以适应特定任务，因为算法不知道我们希望它从底层数据中学习什么。

![](img/bceb168784e25043b055828414392650_18_0.png)

- 3. **强化学习**
强化学习算法是使用奖励和惩罚系统开发的。这些算法通过最大化执行某些动作时可获得的奖励，并最小化执行受到惩罚的动作时的惩罚来学习。此类算法在学习那些难以定义、人类可能不知道如何实现的任务时非常有效。另一方面，与监督算法相比，它在学习那些已有答案的任务时效果较差，因为算法还需要测试和探索新的结果。深蓝和AlphaGo就是强化学习算法的例子。ChatGPT也使用了强化学习进行微调，以进一步改善用户体验。

## 1.4 本书的组织结构

商业管理中的人工智能旨在帮助管理专业人士利用人工智能的预测能力，并向人工智能从业者展示他们的专业知识如何应用于基本的商业运营。因此，本书分为两部分：人工智能算法和人工智能在商业管理中的应用。

本书第一部分旨在通过对各种算法的解释和提供的简单Python示例，帮助读者建立对常见人工智能算法的知识。另一方面，第二部分重点介绍了商业管理专业人士在核心业务职能中面临的不同问题，并阐述了如何利用人工智能来缓解这些问题。

第一部分涵盖的内容对于可能不太熟悉人工智能的商业管理专业人士来说至关重要，可以帮助他们更好地理解不同种类的人工智能算法是如何工作的。读者将接触到人工智能算法用于解决的不同问题和数据类型。在第一部分获得的知识在第二部分将特别有价值，因为这些算法将被用于帮助解决不同商业环境中的各种具体挑战。因此，第二部分将侧重于如何利用人工智能来缓解企业面临的各种问题。

通过这种方式，首先涵盖人工智能的基本概念和简单问题，然后再将人工智能应用于更复杂的商业问题，以促进学习。我们希望读者通过阅读本书，能够更好地利用人工智能的潜力来实现商业成功。

## 参考文献

- 1. upGrad (2020) Introduction to AI: History, components, pros & cons, examples & applications. In: Medium. https://medium.com/@upGrad/introduction-to-ai-history-components-pros-cons-examples-applications-c626692fcc86. Accessed 27 Apr 2023
- 2. VectorMine (2023) Free machine learning vector illustration – VectorMine. https://vectormine.com/item/machine-learning-illustrated-vector-diagram-with-icons/
- 3. VectorMine (2023) Machine Learning Tasks Graphic Scheme Classic Stock Vector (Royalty Free) 2215598449 | Shutterstock. https://www.shutterstock.com/image-vector/machine-learning-tasks-graphic-scheme-classic-2215598449. Accessed 13 May 2023
- 4. VectorMine (2023) Types Machine Learning Algorithms Classification Outline Stock Vector (Royalty Free) 2220216845 | Shutterstock. https://www.shutterstock.com/image-vector/types-machine-learning-algorithms-classification-outline-2220216845. Accessed 13 May 2023

# 第2章
回归

学习目标

- 学习并应用使用 sklearn 和 keras 进行回归任务的基本模型。
- 学习数据处理技术以获得更好的结果。
- 学习如何使用简单的特征选择技术来改进我们的模型。
- 数据清洗以帮助提高模型的 RMSE。

回归旨在寻找变量之间的关系。例如，你可以观察某公司的几名员工，并试图理解他们的薪水如何取决于各种特征，如经验、教育水平、职位、工作所在的城市等。

这是一个回归问题，其中与每位员工相关的数据代表一个观测值。其假设是经验、教育、职位和城市是独立特征，而员工的薪水取决于这些特征。

同样，你可以尝试建立房屋价格与其面积、卧室数量、到市中心的距离等之间的数学依赖关系。

通常，在回归分析中，你通常会考虑某个感兴趣的现象，并拥有多个观测值。每个观测值有两个或更多特征。基于（至少）其中一个特征依赖于其他特征的假设，你试图建立它们之间的关系。

因特征被称为因变量、输出或响应。
自特征被称为自变量、输入或预测变量。

回归问题通常有一个连续且无界的因变量。然而，输入可以是连续的、离散的，甚至是分类数据，如性别、国籍、品牌等。

图 2.1 虚假相关的示例 [5]

通常用 $y$ 表示输出，用 $x$ 表示输入。如果有两个或更多自变量，它们可以表示为向量 $\mathbf{x} = (x_1, \dots, x_r)$，其中 $r$ 是输入的数量。

通常，当你需要回答某个现象是否影响另一个现象以及它们如何相互影响时，就需要回归。你也可能需要回归来理解几个变量之间的关系。例如，你可以用它来确定经验或性别是否以及在多大程度上影响薪水。

当你想使用一组新的预测变量来预测响应时，回归也很有用。例如，你可以尝试根据室外温度、一天中的时间和该家庭的居民数量来预测一个家庭下一小时的用电量。

回归被用于许多不同的领域：经济学、计算机科学、社会科学等。随着大量数据的可用性和对数据实际价值认识的提高，其重要性与日俱增。

需要注意的是，回归并不意味着因果关系。很容易找到不相关的数据示例，这些数据在经过回归计算后，确实通过了各种统计检验。下面的图 2.1 是一个流行的例子，说明了数据驱动的“因果关系”概念。

人们常说相关性并不意味着因果关系，尽管我们有时会无意中犯错，假设两个遵循某种共同模式的变量之间存在因果联系。

**数据集：“Alumni Giving Regression (Edited).csv”** 你可以从以下链接获取数据集：

```
https://www.dropbox.com/s/veak3ugc4wj9luz/Alumni%20Giving%20Regression%20%28Edited%29.csv?dl=0.
```

此外，你可以在 google colab 中运行以下代码来下载数据集：

```
!wget https://www.dropbox.com/s/veak3ugc4wj9luz/Alumni%20Giving%20Regression%20%28Edited%29.csv?dl=0 -O --quiet  "./Alumni Giving Regression (Edited).csv"
```

```
!wget https://www.dropbox.com/s/veak3ugc4wj9luz/Alumni%20Giving%20Regression%20%28Edited%29.csv?dl=0 -O -quiet  "./Alumni Giving Regression (Edited).csv"
```

```
# 导入所需的库
# 注意，keras 通常也用于深度学习
from keras.models import Sequential
from keras.layers import Dense, Dropout
from sklearn.metrics import classification_report, confusion_matrix
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error
import numpy as np
from sklearn import linear_model
from sklearn import preprocessing
from sklearn import tree
from sklearn.ensemble import RandomForestRegressor, GradientBoostingRegressor
import pandas as pd
import csv
```

使用 TensorFlow 后端。

通常，我们将使用 pandas 导入结构化数据集的数据集。我们还将演示使用 numpy 加载数据集的代码，以展示两个库之间的差异。这里，我们使用 pandas 中一个名为 `read_csv` 的方法，它接受 csv 文件的路径。CSV 中的 'CS' 代表逗号分隔。因此，如果你在 excel 中打开该文件，你会看到值是用逗号分隔的。

```
# 固定随机种子以确保可重复性
np.random.seed(7)
df = pd.read_csv("Alumni Giving Regression (Edited).csv", delimiter="," )
df.head()
```

| | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| 0 | 24 | 0.42 | 0.16 | 0.59 | 0.81 | 0.08 |
| 1 | 19 | 0.49 | 0.04 | 0.37 | 0.69 | 0.11 |
| 2 | 18 | 0.24 | 0.17 | 0.66 | 0.87 | 0.31 |
| 3 | 8 | 0.74 | 0.00 | 0.81 | 0.88 | 0.11 |
| 4 | 8 | 0.95 | 0.00 | 0.86 | 0.92 | 0.28 |

在 pandas 中，处理数值数据非常方便。在进行任何建模之前，最好先查看一些数据集的统计信息，以“感受”一下数据。这里，我们可以简单地调用 `df.describe`，这是 pandas `dataframe` 中的一个方法。

```
python
df.describe()
```

| | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| count | 123.000000 | 123.000000 | 123.000000 | 123.000000 | 123.000000 | 123.000000 |
| mean | 17.772358 | 0.403659 | 0.136260 | 0.645203 | 0.841138 | 0.141789 |
| std | 4.517385 | 0.133897 | 0.060101 | 0.169794 | 0.083942 | 0.080674 |
| min | 6.000000 | 0.140000 | 0.000000 | 0.260000 | 0.580000 | 0.020000 |
| 25% | 16.000000 | 0.320000 | 0.095000 | 0.505000 | 0.780000 | 0.080000 |
| 50% | 18.000000 | 0.380000 | 0.130000 | 0.640000 | 0.840000 | 0.130000 |
| 75% | 20.000000 | 0.460000 | 0.180000 | 0.785000 | 0.910000 | 0.170000 |
| max | 31.000000 | 0.950000 | 0.310000 | 0.960000 | 0.980000 | 0.410000 |

此外，pandas 提供了一个有用的方法来计算两个变量之间的成对相关性。

相关性是指数量（数值）之间的相互关系或关联。在几乎任何业务中，用一个量与其他量的关系来表示该量都非常有帮助。我们之所以关注这一点，是因为业务计划和部门并非孤立存在！例如，当市场部门在广告上花费更多时，销售额可能会增加，或者客户在在线网站上的平均购买金额可能取决于他或她的特征。通常，相关性是理解这些关系并随后构建更好的业务和统计模型的第一步。

例如：“D”和“E”具有 0.93 的强相关性，这意味着当 D 向正方向移动时，E 也可能向该方向移动。这里，请注意 A 和 A 的相关性是 1。当然，A 与 A 是完全相关的。

```
python
corr=df.corr(method ='pearson')
corr
```

| | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| A | 1.000000 | -0.691900 | 0.414978 | -0.604574 | -0.521985 | -0.549244 |
| B | -0.691900 | 1.000000 | -0.581516 | 0.487248 | 0.376735 | 0.540427 |
| C | 0.414978 | -0.581516 | 1.000000 | 0.017023 | 0.055766 | -0.175102 |
| D | -0.604574 | 0.487248 | 0.017023 | 1.000000 | 0.934396 | 0.681660 |
| E | -0.521985 | 0.376735 | 0.055766 | 0.934396 | 1.000000 | 0.647625 |
| F | -0.549244 | 0.540427 | -0.175102 | 0.681660 | 0.647625 | 1.000000 |

通常，我们需要测试我们的模型。`train_test_split` 是 Sklearn 模型选择中的一个函数，用于将数据数组分割成两个子集，用于训练-ing data and for testing data. With this function, you do not need to divide the dataset manually. You can use the function `train_test_split` using the following code `sklearn.model_selection import train_test_split`. By default, Sklearn `train_test_split` will make random partitions for the two subsets. However, you can also specify a random state for the operation.

Here, take note that we will need to pass in the X and Y to the function. X refers to the features, while Y refers to the target of the dataset.

```
Y_POSITION = 5
model_1_features = [i for i in range(0,Y_POSITION)]
X = df.iloc[:,model_1_features]
Y = df.iloc[:,Y_POSITION]
# create model
X_train, X_test, y_train, y_test = train_test_split(X, Y, test_size=0.20, random_state=2020)
```

## 2.1 线性回归

线性回归是一种基础的预测分析技术，它使用历史数据来预测输出变量。它因其易于理解且能用通俗语言解释而成为预测建模的热门选择。

其基本思想是，如果我们能为观测数据拟合一个线性回归模型，那么我们就可以用这个模型来预测任何未来的值。例如，假设我们从历史数据中发现，房屋的价格（P）与其大小（S）呈线性关系——事实上，我们发现房屋价格恰好是其大小的90倍。方程将如下所示：P = 90*S。

有了这个模型，我们就可以预测任何房屋的成本。如果我们有一栋1500平方英尺的房子，我们可以计算出它的价格为：P = 90*1500 = $135,000。

线性回归模型中有两种变量：

- 输入或预测变量是帮助预测输出变量值的变量。通常称为 X。
- 输出变量是我们想要预测的变量。通常称为 Y。

为了使用线性回归估计 Y，我们假设方程：

$Y_e = \alpha + \beta X$

其中 $Y_e$ 是基于我们的线性方程对 Y 的估计或预测值。我们的目标是找到参数 $\alpha$ 和 $\beta$ 的统计显著值，以最小化 Y 和 $Y_e$ 之间的差异。如果我们能确定这两个参数的最佳值，那么我们就得到了最佳拟合线，给定 X 的值，我们就可以用它来预测 $Y$ 的值。那么，我们如何估计 $\alpha$ 和 $\beta$ 呢？我们可以使用一种叫做普通最小二乘法的方法。

最小二乘法的目标是找到使 $Y$ 和 $Y_e$ 之间差值的平方和最小的 $\alpha$ 和 $\beta$ 值。优化参数 $\alpha$ 和 $\beta$ 将为我们提供如图 2.2 所示的拟合线。

这里，我们注意到当 E 增加 1 时，我们的 Y 增加 0.175399。同样，当 C 增加 1 时，我们的 Y 减少 0.044160。

```
#Model 1 : linear regression

model1 = linear_model.LinearRegression()
model1.fit(X_train, y_train)
y_pred_train1 = model1.predict(X_train)
print("Regression")
print("========================================")
RMSE_train1 = mean_squared_error(y_train,y_pred_train1)

print("Regression Train set: RMSE {}".format(RMSE_train1))
print("========================================")
```

```
y_pred1 = model1.predict(X_test)
RMSE_test1 = mean_squared_error(y_test,y_pred1)
print("Regression Test set: RMSE {}".format(RMSE_test1))
print("========================================")

coef_dict = {}
for coef, feat in zip(model1.coef_,model_1_features):
    coef_dict[df.columns[feat]] = coef

print(coef_dict)
```

```
Regression
========================================
Regression Train set: RMSE 0.0027616933222892287
========================================
Regression Test set: RMSE 0.0042098240263563754
========================================
{'A': -0.0009337757382417014, 'B': 0.16012156890162915, 'C': -0.04416001542534971, 'D': 0.15217907817100398, 'E': 0.17539950794101034}
```

## 2.2 决策树回归

决策树是通过向数据提出一系列问题来得出估计值，每个问题都缩小了我们可能的值范围，直到模型足够确信可以做出单一预测。问题的顺序及其内容由模型决定。此外，所提出的问题都是真/假形式。

这有点难以理解，因为它不是人类自然的思维方式，也许展示这种差异的最佳方式是创建一个真实的决策树。在图 2.3 中，我们可以可视化特征如何通过从根节点开始并经过各个决策节点细化的真/假问题来用于预测目标变量 y。最终获得的结果将是终端节点中找到的值。

进行战略性分裂的决策极大地影响了树的准确性。分类树和回归树的决策标准不同。决策树回归通常使用均方误差（MSE）来决定将一个节点分裂成两个或更多子节点。假设我们正在构建一个二叉树，算法首先会选择一个值并将数据分成两个子集。对于每个子集，它将分别计算 MSE。树会选择产生最小 MSE 值的那个值。

让我们更详细地研究决策树回归器如何执行分裂。创建树的第一步是创建第一个二元决策：

1. 为了创建有效的分裂，我们需要选择一个变量和分裂值，使得两个组彼此尽可能不同。
2. 对于每个变量，对于该变量的每个可能值，看看它是否更好。
3. 取两个新节点的加权平均值（mse*num_samples）。

总结一下，我们现在有：

- 一个代表分裂好坏的数字，它是创建的两个组的均方误差的加权平均值。
- 一种找到最佳分裂的方法，即尝试每个变量并尝试该变量的每个可能值，看看哪个变量和哪个值能给我们带来最佳分数的分裂。

决策树回归器的训练将在满足某些停止条件时停止：

1. 当达到请求的限制时（例如：max_depth）
2. 当你的叶节点只包含一个项目时（无法进一步分裂，训练集的 MSE 将为零，但对任何其他集合都会过拟合——不是一个有用的模型）

```
#Model 2 decision tree
model2 = tree.DecisionTreeRegressor()
model2.fit(X_train, y_train)
print("Decision Tree")
print("========================================")
```

```
y_pred_train2 = model2.predict(X_train)
RMSE_train2 = mean_squared_error(y_train,y_pred_train2)
print("Decision Tree Train set: RMSE {}".format(RMSE_train2))
print("============================")
y_pred_test2 = model2.predict(X_test)
RMSE_test2 = mean_squared_error(y_test,y_pred_test2)
print("Decision Tree Test set: RMSE {}".format(RMSE_test2))
print("============================")
```

```
Decision Tree
============================
Decision Tree Train set: RMSE 1.4739259778473743e-36
============================
Decision Tree Test set: RMSE 0.008496
============================
```

## 2.3 随机森林

随机森林背后的基本概念简单而强大——群体的智慧。用数据科学的话来说，随机森林模型之所以如此有效，是因为：大量相对不相关的模型（决策树）作为一个委员会运作，将优于任何单个组成模型。

模型之间的低相关性是关键。就像低相关性的投资（如股票和债券）组合在一起形成一个大于其各部分之和的投资组合一样，不相关的模型可以产生比任何单个预测更准确的集成预测。这种奇妙效果的原因在于，这些树相互保护，免受各自错误的影响（只要它们不总是都朝同一个方向出错）。虽然有些树可能是错误的，但许多其他树是正确的，因此作为一个整体，树能够朝着正确的方向移动。因此，随机森林表现良好的先决条件是：

1. 我们的特征中需要有一些实际的信号，以便使用这些特征构建的模型比随机猜测表现更好。
2. 单个树做出的预测（因此也是错误）彼此之间需要具有低相关性。

那么，随机森林如何确保每棵决策树的行为与模型中其他任何树的行为不太相关呢？它使用了以下两种方法：

1.  **Bagging（自助聚合）**——决策树对其训练数据非常敏感——训练集的微小变化可能导致树结构产生显著差异。随机森林利用了这一点，允许每棵决策树从数据集中进行有放回的随机抽样，从而生成不同的树。这个过程被称为Bagging。
2.  **特征随机性**——在普通的决策树中，当需要分裂一个节点时，我们会考虑所有可能的特征，并选择那个能在左节点和右节点的观测值之间产生最大分离度的特征。相比之下，随机森林中的每棵树只能从特征的随机子集中进行选择。这迫使模型中的树产生更多的差异，最终导致树之间的相关性降低，多样性增加。

由于随机森林实际上是决策树的集合，这使得该算法在实时预测时速度较慢且效率较低。一般来说，随机森林的训练速度可能很快，但一旦训练完成，进行预测则相当缓慢。这是因为它必须在每棵决策树上运行预测，然后对它们的预测结果取平均值，以生成最终预测。

随机森林中的每棵决策树都会输出一个类别预测，得票最多的类别就成为我们模型的预测结果。决策树确实存在过拟合问题，而随机森林可以防止过拟合，从而在大多数情况下获得更好的预测效果。

```python
#Model 3 Random Forest
model3 = RandomForestRegressor()
model3.fit(X_train, y_train)
print("Random Forest Regressor")
print("============================")
y_pred_train3 = model3.predict(X_train)
RMSE_train3 = mean_squared_error(y_train,y_pred_train3)
print("Random Forest Regressor TrainSet: RMSE {}".format(RMSE_train3))
print("============================")
y_pred_test3 = model3.predict(X_test)
RMSE_test3 = mean_squared_error(y_test,y_pred_test3)
print("Random Forest Regressor TestSet: RMSE {}".format(RMSE_test3))
print("============================")
```

Random Forest Regressor
============================
Random Forest Regressor TrainSet: RMSE 0.0004964972448979589
========================================
Random Forest Regressor TestSet: RMSE 0.004843255999999997
========================================

## 2.4 神经网络

神经网络是我们对大脑的表征：神经元与其他神经元相互连接，形成一个网络。一个简单的信息在其中许多神经元中传递后，才会变成一个实际的动作，比如“移动手去拿起这支铅笔”。

神经网络的运作方式很直接：每一层的变量作为输入被接收（例如，如果神经网络需要识别图像内容，输入可能是一张图像），并产生多个输出（例如，判断图像是否为猫的概率）。

如图2.4所示，每个蓝色圆圈代表输入x，每个橙色圆圈代表一个执行操作的顶点。顶点之间由具有各自对应权重值w的边连接，这些权重在训练时学习。每个顶点会将权重与对应的输入相乘

![](img/bceb168784e25043b055828414392650_30_0.png)

图2.4 神经网络示例 [4]

并将所有值相加。得到的值将传递到下一层，直到到达输出层。

当给神经网络一个输入时，它会返回一个输出。在第一次尝试时，它无法自己得到正确的输出（除非运气好），这就是为什么在学习阶段，每个输入都带有其标签，说明神经网络应该猜出什么输出。如果选择正确，当前的参数就会被保留，然后给出下一个输入。然而，如果得到的输出与标签不匹配，权重就会被改变。这些是学习阶段唯一可以改变的变量。这个过程可以想象成多个按钮，每次输入猜错时，这些按钮就会被调整到不同的可能性。为了确定修改哪个权重更好，会执行一个称为“反向传播”的特定过程。

以下是在Python中创建一个简单神经网络的代码：

```python
model.add(Dense(64, input_dim=Y_position, activation='relu'))
```

以下代码告诉Python向神经网络添加一层64个神经元。我们可以通过添加更多神经元层来堆叠模型。或者我们可以简单地增加神经元的数量。这可以看作是增加一个人大脑中的“神经元”数量，从而提高其学习能力。

```python
#Model 5: neural network
print("Neural Network")
print("============================")
model = Sequential()
model.add(Dense(64, input_dim=Y_POSITION, activation='relu'))
model.add(Dense(64, activation='relu'))
model.add(Dropout(0.2))
model.add(Dense(1, activation='relu'))
# Compile mode
# https://www.tensorflow.org/guide/keras/train_and_evaluate
model.compile(loss='MSE', optimizer='Adamax', metrics=['accuracy'])
# Fit the model
model.fit(X_train, y_train, epochs=300, batch_size=5, verbose=0)
# evaluate the model
predictions5 = model.predict(X_train)
RMSE_train5 = mean_squared_error(y_train, predictions5)
print("Neural Network TrainSet: RMSE {}".format(RMSE_train5))
print("========================================")
predictions5 = model.predict(X_test)
RMSE_test5 = mean_squared_error(y_test, predictions5)
print("Neural Network TestSet: RMSE {}".format(RMSE_test5))
print("========================================")
```

Neural Network
========================================
Neural Network TrainSet: RMSE 0.02496122448979592
========================================
Neural Network TestSet: RMSE 0.032824
========================================

## 2.5 提高回归性能

### 2.5.1 箱线图

箱线图是一种基于五数概括（“最小值”、第一四分位数(Q1)、中位数、第三四分位数(Q3)和“最大值”）来显示数据分布的标准方法，如图2.5所示。它告诉你关于异常值的信息及其数值。它还可以告诉你数据是否对称、数据分组有多紧密，以及数据是否偏斜以及如何偏斜。

![](img/bceb168784e25043b055828414392650_32_0.png)

![](img/bceb168784e25043b055828414392650_33_0.png)

图2.6 箱线图示例 [2]

图2.6展示了箱线图如何表示正态分布中的值：
如图所示，箱线图是可视化数据集的好方法。现在，让我们尝试使用箱线图来移除异常值。这可以使用pandas数据框轻松实现。但请注意，数据集必须是数值型才能这样做。
箱线图代码：

```python
import seaborn as sns
import pandas as pd
boxplot = df.boxplot()
```

![](img/bceb168784e25043b055828414392650_34_0.png)

如图2.7所示，第0列中存在异常值，这些值是极大或极小的值。这会使我们的数据集产生偏斜。数据集中存在异常值的一个后果是，我们的模型无法学习到正确的参数。因此，这会导致预测效果变差。

### 2.5.2 移除异常值

下面的代码移除了超过第99百分位数的异常值。结果如图2.8所示。

```python
quantile99 = df.iloc[:,0].quantile(0.99)
df1 = df[df.iloc[:,0] < quantile99]
df1.boxplot()
```

接下来，让我们对低于第1百分位数的值应用此操作。

```python
quantile1 = df.iloc[:,0].quantile(0.01)
quantile99 = df.iloc[:,0].quantile(0.99)
df2 = df[(df.iloc[:,0] > quantile1) & (df.iloc[:,0] < quantile99)]
df2.boxplot()
```

如图2.9所示，我们已成功从数据中移除了第99百分位数的异常值。

![](img/bceb168784e25043b055828414392650_35_0.png)

图2.8 移除第99百分位数异常值后的箱线图

![](img/bceb168784e25043b055828414392650_35_1.png)

图2.9 移除第1和第99百分位数异常值后的箱线图

### 2.5.3 移除缺失值

要删除所有包含NaN值的行，你可以使用：

```
df.dropna()
```

```
df1 = df1.dropna()
```

### 2.5.4 特征重要性

除了数据清洗，我们还可以应用我们认为重要的变量。一种方法是通过随机森林树的特征重要性。在许多用例中，拥有一个准确且可解释的模型同样重要。通常，除了想知道模型的房价预测结果外，我们还想知道为什么预测值如此高或如此低，以及哪些特征对预测结果影响最大。另一个例子是预测客户流失——拥有一个能成功预测哪些客户可能流失的模型固然很好，但识别出哪些变量重要，可以帮助我们及早发现问题，甚至可能改进产品或服务。

了解机器学习模型指示的特征重要性可以从多个方面使你受益，例如：

- 1. 通过更好地理解模型的逻辑，你不仅可以验证其正确性，还可以通过只关注重要变量来改进模型。
- 2. 上述方法可用于变量选择——你可以移除那些不那么显著的变量，从而在更短的训练时间内获得相似或更好的性能。
- 3. 在某些业务场景中，为了可解释性而牺牲一些准确性是合理的。例如，当银行拒绝贷款申请时，它必须有一个决策依据，这个依据也可以向客户展示。

我们可以使用以下代码获取特征重要性：

```
importances = RF.feature_importances_
```

然后，我们可以对特征重要性进行排序以进行排名和索引。

```
indices = numpy.argsort(importances)[::-1]
```

```
import numpy
RF = model3
importances = RF.feature_importances_
std = numpy.std([tree.feature_importances_ for tree in RF.estimators_],axis=0)
indices = numpy.argsort(importances)[::-1]

# 打印特征排名
print("Feature ranking:")

for f in range(X.shape[1]):
    print("%d. feature (Column index) %s (%f)" % (f + 1, indices[f], importances[indices[f]]))
```

```
Feature ranking:
1. feature (Column index) 3 (0.346682)
2. feature (Column index) 1 (0.217437)
3. feature (Column index) 0 (0.174081)
4. feature (Column index) 4 (0.172636)
5. feature (Column index) 2 (0.089163)
```

让我们使用前3个特征重新训练另一个模型。在这里，我们训练模型的时间更短，但由于特征更少，RMSE并没有受到影响。

```
indices_top3 = indices[:3]
print(indices_top3)
dataset=df
df = pd.DataFrame(df)

Y_position = 5
TOP_N_FEATURE = 3

X = dataset.iloc[:,indices_top3]
Y = dataset.iloc[:,Y_position]
# 创建模型
X_train, X_test, y_train, y_test = train_test_split(X, Y, test_size=0.20, random_state=2020)
```

```
#模型1：线性回归

model1 = linear_model.LinearRegression()
model1.fit(X_train, y_train)
y_pred_train1 = model1.predict(X_train)
print("Regression")
print("============================")
RMSE_train1 = mean_squared_error(y_train,y_pred_train1)

print("Regression TrainSet: RMSE {}".format(RMSE_train1))
print("============================")
y_pred1 = model1.predict(X_test)
RMSE_test1 = mean_squared_error(y_test,y_pred1)
print("Regression Testset: RMSE {}".format(RMSE_test1))
print("============================")
```

```
[3 1 0]
Regression
============================
Regression TrainSet: RMSE 0.0027952079052752685
============================
Regression Testset: RMSE 0.004341758028139643
============================
```

## 练习

我们将使用此数据集[1]：
https://www.kaggle.com/datasets/ashydv/advertising-dataset
该广告数据集包含产品的销售量（以千为单位）以及在电视、广播和报纸上的广告支出（以千美元为单位）。
在本练习中，尝试根据分配给各种广告媒介的广告预算来预测产生的销售量。
在这里，你可以通过创建、测试和调整各种回归模型的性能，将所学知识付诸实践。

```
import pandas as pd
df = pd.read_csv('advertising.csv')
df.head()
```

| TV | Radio | Newspaper | Sales |
|---|---|---|---|
| 0 | 230.1 | 37.8 | 69.2 | 22.1 |
| 1 | 44.5 | 39.3 | 45.1 | 10.4 |
| 2 | 17.2 | 45.9 | 69.3 | 12.0 |
| 3 | 151.5 | 41.3 | 58.5 | 16.5 |
| 4 | 180.8 | 10.8 | 58.4 | 17.9 |

## 参考文献

- 1. Ashish (2019) Advertising dataset. https://www.kaggle.com/datasets/ashydv/advertising-dataset
- 2. Galarnyk M (2019) Understanding boxplots - KDnuggets. In: KDnuggets. https://www.kdnuggets.com/understanding-boxplots.html. Accessed 27 Apr 2023
- 3. Nicholson C (2023) Decision tree. In: Pathmind. http://wiki.pathmind.com/decision-tree. Accessed 27 Apr 2023
- 4. Stanford University (2013) Unsupervised feature learning and deep learning tutorial. In: Unsupervised Feature Learning and Deep Learning Tutorial. http://ufldl.stanford.edu/tutorial/supervised/MultiLayerNeuralNetworks/. Accessed 27 Apr 2023
- 5. Vigen T (2013) Spurious correlations. In: Spurious Correlations. http://tylervigen.com/spurious-correlations. Accessed 27 Apr 2023

# 第3章
## 分类

![](img/bceb168784e25043b055828414392650_40_0.png)

## 学习成果

- 了解分类与回归的区别。能够区分分类和回归问题。
- 学习并应用使用sklearn和keras进行分类任务的基本模型。
- 学习数据处理技术以获得更好的分类结果。

我们之前学习了回归。现在，让我们来看看分类。从根本上说，分类是关于预测标签，而回归是关于预测数值。

分类预测建模是近似一个从输入变量（X）到离散输出变量（y）的映射函数（f）的任务。输出变量通常被称为标签或类别。映射函数预测给定观测值的类别或类别。

例如，一封电子邮件文本可以被分类为属于两个类别之一：“垃圾邮件”和“非垃圾邮件”。分类可以具有实值或离散的输入变量。

以下是不同类型的分类问题：

- 具有两个类别的问题通常称为二类或二元分类问题。
- 具有两个以上类别的问题通常称为多类分类问题。
- 一个样本被分配多个类别的问题称为多标签分类问题。

分类模型通常预测一个连续值作为给定样本属于每个输出类别的概率。这些概率可以被解释为给定样本属于每个类别的可能性或置信度。预测概率可以通过选择具有最高概率的类别标签转换为类别值。

例如，一封特定的电子邮件文本可能被分配为“垃圾邮件”的概率为0.1，为“非垃圾邮件”的概率为0.9。我们可以通过选择“非垃圾邮件”标签（因为它具有最高的预测可能性）将这些概率转换为类别标签。

有许多方法可以评估分类预测模型的能力，但最常见的方法是计算分类准确率。

分类准确率是正确分类的样本数占所有预测总数的百分比。

例如，如果一个分类预测模型进行了5次预测，其中3次正确，2次错误，那么仅基于这些预测的模型分类准确率将是：

```
accuracy = correct predictions / total predictions * 100
accuracy = 3 / 5 * 100
accuracy = 60%
```

能够学习分类预测模型的算法称为分类算法。

数据集：“Diabetes (Edited).csv”

你可以从以下链接获取数据集 https://www.dropbox.com/s/ggxo241uog06yhj/Diabetes%20%28Edited%29.csv?dl=0

此外，你可以在google colab中运行以下代码来下载数据集：

```
!wget https://www.dropbox.com/s/ggxo241uog06yhj/Diabetes%20%28Edited%29.csv?dl=0 -O --quiet "Diabetes (Edited).csv"
```

```
from keras.models import Sequential
from keras.layers import Dense, Dropout
from sklearn.metrics import classification_report, confusion_matrix
from sklearn.model_selection import train_test_split
import numpy
from sklearn import linear_model
from sklearn import preprocessing
from sklearn import tree
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
import pandas as pd
import csv
```

使用TensorFlow后端。

首先，我们将进行数据预处理。对于数值型数据，通常我们通过缩放来进行预处理。在我们的示例中，我们应用了标准缩放器，这是一种流行的预处理技术。

标准化是一种通过移除每个特征的均值来使数据中心化，然后通过除以（非常量）特征的标准差来进行缩放的变换。数据标准化后，均值将为零，标准差为一。

标准化可以显著提升模型的性能。例如，学习算法目标函数中的许多元素都假设所有特征都以零为中心，并且具有相同数量级的方差。如果某个特征的方差比其他特征大几个数量级，它可能会主导目标函数，导致估计器无法像预期那样从其他特征中正确学习。

以下是执行缩放的代码：

```
scaler = preprocessing.StandardScaler().fit(X_train)
scaled_X_train = scaler.transform(X_train)
scaled_X_test = scaler.transform(X_test)
```

请注意，我们使用的是在`X_train`上拟合的缩放器来转换`X_test`中的值。这是为了确保我们的模型不会从测试数据中学习。通常，我们在应用缩放之前会先拆分数据。在完整数据集上进行缩放是一种不好的做法。

除了标准缩放，我们还可以使用其他缩放器，例如`MinMaxScaler`。`feature_range`指的是缩放后的最高和最低值。默认情况下，`feature_range`是-1到1。然而，这个范围可能被证明太小，因为我们的变量变化将被压缩到最大-1到1之间。

```
from sklearn.preprocessing import MinMaxScaler
scaler = MinMaxScaler(feature_range=(-3,3))
scaled_X_train = scaler.transform(X_train)
scaled_X_test = scaler.transform(X_test)
```

```
Y_position = 8

# fix random seed for reproducibility
numpy.random.seed(7)

df = pd.read_csv('Diabetes (Edited).csv')
print(df)
# summary statistics
print(df.describe())

X = df.iloc[:,0:Y_position]
Y = df.iloc[:,Y_position]

# create model
X_train, X_test, y_train, y_test = train_test_split(X, Y, test_size=0.40, random_state=2020)

#scaling to around -2 to 2 (Z)
scaler = preprocessing.StandardScaler().fit(X_train)
scaled_X_train = scaler.transform(X_train)
scaled_X_test = scaler.transform(X_test)
```

|    |   A |   B |   C |   D |   E |    F |     G |   H |   I |
|---:|----:|----:|----:|----:|----:|-----:|------:|----:|----:|
|  0 |   6 | 148 |  72 |  35 |   0 | 33.6 | 0.627 |  50 |   1 |
|  1 |   1 |  85 |  66 |  29 |   0 | 26.6 | 0.351 |  31 |   0 |
|  2 |   8 | 183 |  64 |   0 |   0 | 23.3 | 0.672 |  32 |   1 |
|  3 |   1 |  89 |  66 |  23 |  94 | 28.1 | 0.167 |  21 |   0 |
|  4 |   0 | 137 |  40 |  35 | 168 | 43.1 | 2.288 |  33 |   1 |
| .. |  .. |  .. |  .. |  .. |  .. |   .. |    .. |  .. |  .. |
| 763 | 10 | 101 |  76 |  48 | 180 | 32.9 | 0.171 |  63 |   0 |
| 764 |  2 | 122 |  70 |  27 |   0 | 36.8 | 0.340 |  27 |   0 |
| 765 |  5 | 121 |  72 |  23 | 112 | 26.2 | 0.245 |  30 |   0 |
| 766 |  1 | 126 |  60 |   0 |   0 | 30.1 | 0.349 |  47 |   1 |
| 767 |  1 |  93 |  70 |  31 |   0 | 30.4 | 0.315 |  23 |   0 |

[768 rows x 9 columns]

|        |           A |           B |           C |           D |           E |           F |           G |           H |           I |
|-------:|------------:|------------:|------------:|------------:|------------:|------------:|------------:|------------:|------------:|
|  count | 768.000000  | 768.000000  | 768.000000  | 768.000000  | 768.000000  | 768.000000  | 768.000000  | 768.000000  | 768.000000  |
|   mean |   3.845052  | 120.894531  |  69.105469  |  20.536458  |  79.799479  |  31.992578  |   0.471876  |  33.240885  |   0.348958  |
|    std |   3.369578  |  31.972618  |  19.355807  |  15.952218  | 115.244002  |   7.884160  |   0.331329  |  11.760232  |   0.476951  |
|    min |   0.000000  |   0.000000  |   0.000000  |   0.000000  |   0.000000  |   0.000000  |   0.078000  |  21.000000  |   0.000000  |
|    25% |   1.000000  |  99.000000  |  62.000000  |   0.000000  |   0.000000  |  27.300000  |   0.243750  |  24.000000  |   0.000000  |
|    50% |   3.000000  | 117.000000  |  72.000000  |  23.000000  |  30.500000  |  32.000000  |   0.372500  |  29.000000  |   0.000000  |
|    75% |   6.000000  | 140.250000  |  80.000000  |  32.000000  | 127.250000  |  36.600000  |   0.626250  |  41.000000  |   1.000000  |
|    max |  17.000000  | 199.000000  | 122.000000  |  99.000000  | 846.000000  |  67.100000  |   2.420000  |  81.000000  |   1.000000  |

为了减少如回归章节中所见的代码重复，我们可以抽象模型并创建一个函数来帮助我们进行训练和预测。以下是代码的解释：

```
model.fit(scaled_X_train, y_train)
```

我们使用`scaled_X_train`训练模型，并提供其标签`y_train`。

```
y_predicted = model3.predict(scaled_X_test)
```

我们在测试数据上预测模型，并将结果存储在变量`y_predicted`中。

```
cm_test = confusion_matrix(y_test,y_pred)
```

我们根据`y_test`和`y_pred`创建一个混淆矩阵。那么，什么是混淆矩阵？
混淆矩阵是一个N x N的矩阵，用于评估分类模型的性能，其中N是目标类别的数量。该矩阵将实际目标值与机器学习模型预测的值进行比较。这让我们全面了解分类模型的性能以及它正在犯哪些类型的错误：

-   侧边的期望值：矩阵的每一行对应一个预测的类别。
-   顶部的预测值：矩阵的每一列对应一个实际的类别。

```
acc_test = (cm_test[0,0] + cm_test[1,1]) / sum(sum(cm_test))
```

最后，这段代码为我们计算准确率。准确率是正确预测的数据点数量占所有数据点数量的比例。更正式地说，它被定义为真正例和真负例的数量除以真正例、真负例、假正例和假负例的数量之和。这些值是混淆矩阵的输出。
这里，我们假设这是一个二分类问题。对于多分类问题，我强烈建议使用sklearn的准确率函数进行计算。

```
def train_and_predict_using_model(model_name= " ", model=None):
    model.fit(scaled_X_train, y_train)
    y_pred_train = model.predict(scaled_X_train)
    cm_train = confusion_matrix(y_train,y_pred_train)
    print(model_name)
    print("========================================")
    print("Training confusion matrix: ")
    print(cm_train)
    acc_train = (cm_train[0,0] + cm_train[1,1]) / sum(sum(cm_train))
    print("TrainSet: Accuracy %.2f%%" % (acc_train*100))
    print("========================================")
    y_pred = model.predict(scaled_X_test)
    cm_test = confusion_matrix(y_test,y_pred)
    print(cm_test)
    acc_test = (cm_test[0,0] + cm_test[1,1]) / sum(sum(cm_test))
    print("Testset: Accuracy %.2f%%" % (acc_test*100))
    print("========================================")
```

## 3.1 逻辑回归

为什么不使用线性回归？
假设我们有一些肿瘤大小与恶性程度的数据，其值由绘制的X表示。作为一个分类问题，绘图显示所有值都落在0和1之间。从图中我们可以看到，将最佳回归线拟合并将阈值设置为0.5可以很好地对我们的数据进行分类[2]。如图3.1所示，我们能够在x轴上选择一个点，其左侧的所有数字为负，右侧的数字为正。
然而，如果数据中存在异常值，情况就会开始变得混乱。在图3.2中，我们说明了如果存在多个肿瘤大小为14厘米的异常值会发生什么。
在上面的例子中，如果我们保持原始阈值0.5，找到的最佳回归线将不足以帮助区分这两个类别。它会将一些正类样本插入到负类中。最初用于区分恶性肿瘤和良性肿瘤的决策边界将导致错误分类。当存在异常值时，以这种方式使用线性回归可能会导致结果偏差。因此，对于分类任务，我们通常采用逻辑回归。
如前所述，逻辑回归采用sigmoid函数，该函数在分类任务中对异常值更具抵抗力。逻辑函数是一个sigmoid函数，它接受零到一之间的任何实数值，并用于

## 3.1 逻辑回归

![](img/bceb168784e25043b055828414392650_46_0.png)

图 3.1 用于分类的回归

![](img/bceb168784e25043b055828414392650_46_1.png)

图 3.2 存在异常值时使用回归进行分类的问题

在逻辑回归中，我们在二元类别之间进行回归。其定义如下：

$$\sigma(t) = \frac{e^t}{e^t + 1} = \frac{1}{1 + e^{-t}}$$

如果我们绘制它，得到的图形将呈S形曲线，如图3.3所示。

![](img/bceb168784e25043b055828414392650_47_0.png)

图 3.3 用于分类的逻辑回归

![](img/bceb168784e25043b055828414392650_47_1.png)

图 3.4 存在异常值时用于分类的逻辑回归

如图3.4所示，在二元分类任务中，逻辑回归模型比线性回归对异常值更具鲁棒性。
假设我们正在尝试解决一个分类问题，而理想的结果是一个概率值。我们的概率输出范围将在0到1之间，代表事件发生的概率。然而，应用线性回归将产生从1到无穷大的结果。另一方面，当数据点被映射到一个`sigmoid`函数时，它们会根据线性回归的结果被映射到0和1之间。

```python
#https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html
linear_classifier = linear_model.LogisticRegression(random_state=123)
linear_classifier.fit(scaled_X_train, y_train)
y_pred_train1 = linear_classifier.predict(scaled_X_train)
cm1_train = confusion_matrix(y_train,y_pred_train1)
print("Regression")
print("=============================")
print(cm1_train)
acc_train1 = (cm1_train[0,0] + cm1_train[1,1]) / sum(sum(cm1_train))
print("Regression TrainSet: Accuracy %.2f%%" % (acc_train1*100))
print("=============================")
y_pred1 = linear_classifier.predict(scaled_X_test)
cm1 = confusion_matrix(y_test,y_pred1)
print(cm1)
acc1 = (cm1[0,0] + cm1[1,1]) / sum(sum(cm1))
print("Regression Testset: Accuracy %.2f%%" % (acc1*100))
print("=============================")
```

```
Regression
=============================
[[274  31]
 [ 62  93]]
Regression TrainSet: Accuracy 79.78%
=============================
[[172  23]
 [ 53  60]]
Regression Testset: Accuracy 75.32%
=============================
```

示例结果：

```
=============================
[[274  31]
 [ 62  93]]
Regression TrainSet: Accuracy 79.78%
=============================
```

```
[[274  31]
 [ 62  93]]
```

以下是Python中混淆矩阵的一个示例：

- 274 表示实际类别为真且预测类别也为真。
- 31 表示实际类别为真但预测类别为假。
- 62 表示实际类别为假但预测类别为真。
- 93 表示实际类别为假且预测类别也为假。

## 对我们代码的改进

还记得我们编写了一个辅助函数来帮助我们捕获训练模型、预测输出以及打印训练和测试准确率及混淆矩阵的逻辑吗？让我们在这里使用它！

```python
train_and_predict_using_model('Logistic Regression', linear_classifier)
```

```
Logistic Regression
====================
Training confusion matrix:
[[274  31]
 [ 62  93]]
TrainSet: Accuracy 79.78%
====================
[[172  23]
 [ 53  60]]
Testset: Accuracy 75.32%
====================
```

我们成功地将多行代码缩减为一个简洁的函数调用。这在代码维护和代码更改方面是一个巨大的改进。如果我们需要更改任何代码，只需将其应用到我们的`train_and_predict_using_model`函数即可。

## 3.2 决策树与随机森林

决策树和随机森林背后的代码和直觉与回归中的类似。因此，我们将不会深入探讨这两个模型。

代码如下：

```python
decision_tree_clf = tree.DecisionTreeClassifier()
train_and_predict_using_model('Decision Tree Classifier', linear_classifier)

print(
    '\n\n'
)

rf_clf = RandomForestClassifier(n_estimators=100, max_depth=2, random_state=0)
train_and_predict_using_model('Random Forest Classifier', rf_clf)
```

```
Decision Tree Classifier
========================
Training confusion matrix:
[[274  31]
 [ 62  93]]
TrainSet: Accuracy 79.78%
========================
[[172  23]
 [ 53  60]]
Testset: Accuracy 75.32%
========================

Random Forest Classifier
========================
Training confusion matrix:
[[290  15]
 [ 96  59]]
TrainSet: Accuracy 75.87%
========================
[[184  11]
 [ 80  33]]
Testset: Accuracy 70.45%
========================
```

## 3.3 神经网络

在本节中，我们将介绍神经网络。与逻辑回归类似，我们需要将输出从负无穷到正无穷映射到0到1之间。这里，我们将需要添加一个带有sigmoid激活函数的Dense层。对于多分类问题，我们应该使用softmax激活函数。

```python
model.add(Dense(1, activation='sigmoid'))
```

这里，我们添加了最后一个映射到sigmoid函数的层。注意，这一层有1个神经元，因为我们希望得到1个预测结果。对于多分类问题，这可能不同，我们应该始终查阅文档。

```python
model.compile(loss='binary_crossentropy', optimizer='Adamax', metrics=['accuracy'])
```

此外，我们需要告诉模型我们需要使用不同的损失函数。这里，对于二元问题（是/否），`binary_crossentropy`是合适的选择。对于多分类问题，我们可能需要使用`categorical_crossentropy`作为损失函数。

```python
#Neural network
#https://www.tensorflow.org/guide/keras/train_and_evaluate
model = Sequential()
model.add(Dense(5, input_dim=Y_position, activation='relu'))
model.add(Dense(1, activation='sigmoid'))

# Compile model
# https://www.tensorflow.org/guide/keras/train_and_evaluate
model.compile(loss='binary_crossentropy', optimizer='Adamax', metrics=['accuracy'])

# Fit the model
model.fit(scaled_X_train, y_train, epochs=1, batch_size=20, verbose=0)

# evaluate the model
scores = model.evaluate(scaled_X_train, y_train)

print("Neural Network Trainset: \n%s: %.2f%%" % (model.metrics_names[1], scores[1]*100))
```

```python
predictions = model.predict(scaled_X_test)

y_pred = (predictions > 0.5)
y_pred = y_pred*1 #convert to 0,1 instead of True, False
cm = confusion_matrix(y_test, y_pred)
print("========================================")
print("========================================")
print("Neural Network on testset confusion matrix")
print(cm)

## Get accuracy from Confusion matrix
## Position 0,0 and 1,1 are the correct predictions
acc = (cm[0,0] + cm[1,1]) / sum(sum(cm))
print("Neural Network on TestSet: Accuracy %.2f%%" % (acc*100))
```

```
460/460 [==============================] - 0s 63us/step
Neural Network Trainset:
accuracy: 71.09%
========================================
========================================
Neural Network on testset confusion matrix
[[177  18]
 [ 78  35]]
Neural Network on TestSet: Accuracy 68.83%
```

从上面可以看出，训练准确率为71%，这可能是欠拟合的情况。欠拟合发生在我们训练的模型过于简单，无法捕捉底层数据分布的复杂性时。为了改进我们的模型，我们可以增加神经元/层数或增加训练的epoch数。

```python
#Neural network
#https://www.tensorflow.org/guide/keras/train_and_evaluate
model = Sequential()
model.add(Dense(10, input_dim=Y_position, activation='relu'))
model.add(Dense(256, activation='relu'))
model.add(Dropout(0.1))
model.add(Dense(256, activation='tanh'))
model.add(Dropout(0.1))
model.add(Dense(1, activation='sigmoid'))

# Compile model
# https://www.tensorflow.org/guide/keras/train_and_evaluate
model.compile(loss='binary_crossentropy', optimizer='RMSprop', metrics=['accuracy'])

# Fit the model
model.fit(scaled_X_train, y_train, epochs=200, batch_size=20, verbose=0)

# evaluate the model
scores = model.evaluate(scaled_X_train, y_train)

print("Neural Network Trainset: \n%s: %.2f%%" % (model.metrics_names[1], scores[1]*100))

predictions = model.predict(scaled_X_test)

y_pred = (predictions > 0.5)
y_pred = y_pred*1 #convert to 0,1 instead of True, False
cm = confusion_matrix(y_test, y_pred)
print("========================================")
print("========================================")
print("Neural Network on testset confusion matrix")
print(cm)

## Get accuracy from Confusion matrix
## Position 0,0 and 1,1 are the correct predictions
acc = (cm[0,0] + cm[1,1]) / sum(sum(cm))
print("Neural Network on TestSet: Accuracy %.2f%%" % (acc*100))
```

```
460/460 [==============================] - 0s 126us/step
Neural Network Trainset:
accuracy: 99.57%
========================================
========================================
```

神经网络在测试集上的混淆矩阵
[[152  43]
 [ 43  70]]
神经网络在测试集上的准确率：72.08%

目前，我们在训练集上的准确率已达到99%。然而，测试集的准确率仍然较低。这可能是因为测试数据集与训练数据集存在差异，或者是由于过拟合。对于过拟合问题，我们将探讨一些正则化技术。目前，添加Dropout层并减少训练轮次就能取得不错的效果。

## 3.4 支持向量机

支持向量机是一种广泛使用的机器学习算法，常用于分类任务，但有时也用于回归和异常值检测任务。支持向量机算法旨在多维空间中找到一个合适的超平面，将数据分为两个不同的类别。
然而，有许多可能的超平面都能满足上述标准。因此，支持向量机算法不是简单地选择一个合适的超平面，而是选择最佳的超平面。这是通过找到一个能最大化两个类别之间距离的超平面来实现的。决定这个超平面位置的数据点被称为支持向量，它们位于最靠近最终超平面的位置。

```python
from sklearn import svm

clf = svm.SVC()
train_and_predict_using_model("SVM (Classifier)", clf)
```

```
SVM (Classifier)
========================================
Training confusion matrix:
[[361  46]
 [101 106]]
TrainSet: Accuracy 76.06%
========================================
[[84  9]
 [31 30]]
Testset: Accuracy 74.03%
========================================
```

![](img/bceb168784e25043b055828414392650_55_0.png)

图 3.5 使用径向基函数核的支持向量机

### 3.4.1 重要超参数

对于支持向量机，以下是一些需要注意的重要参数：

**核函数**
核函数通常将数据进行变换，使得非线性决策面在更高维度的空间中转化为线性决策面。一些可能的核函数如下：

- 径向基函数 (rbf)
- 多项式
- Sigmoid

图 3.5 展示了径向基函数核的使用示例。径向基函数核通过计算与训练集中数据的点积和平方，将数据映射到更高维度的空间。映射到这个更高维度的空间后，我们就可以应用支持向量机进行最终的线性分类。

```python
rbf_svc = svm.SVC(kernel='rbf')
train_and_predict_using_model("SVM (RBF kernel)", rbf_svc)
```

```
SVM (RBF kernel)
========================
Training confusion matrix:
[[361  46]
 [101 106]]
TrainSet: Accuracy 76.06%
========================================
[[84  9]
 [31 30]]
Testset: Accuracy 74.03%
========================================
```

```python
rbf_svc = svm.SVC(kernel='poly')
train_and_predict_using_model("SVM (polynomial kernel)", rbf_svc)
```

```
SVM (polynomial kernel)
========================================
Training confusion matrix:
[[393  14]
 [148  59]]
TrainSet: Accuracy 73.62%
========================================
[[89  4]
 [47 14]]
Testset: Accuracy 66.88%
========================================
```

```python
rbf_svc = svm.SVC(kernel='sigmoid')
train_and_predict_using_model("SVM (sigmoid kernel)", rbf_svc)
```

```
SVM (sigmoid kernel)
========================================
Training confusion matrix:
[[320  87]
 [112  95]]
TrainSet: Accuracy 67.59%
========================================
[[68 25]
 [35 26]]
Testset: Accuracy 61.04%
========================================
```

另一个重要参数是`class_weight`。这里，它主要用于处理不平衡数据集。

```python
# fit the model and get the separating hyperplane
# using weighted classes
wclf = svm.SVC(kernel='linear', class_weight={1:2})
train_and_predict_using_model('SVM uneven class weight', wclf)
```

```
SVM uneven class weight
========================================
Training confusion matrix:
[[316  91]
 [ 75 132]]
TrainSet: Accuracy 72.96%
========================================
[[71 22]
 [18 43]]
Testset: Accuracy 74.03%
========================================
```

## 3.5 朴素贝叶斯

朴素贝叶斯是一种基于贝叶斯定理的分类技术，它假设预测变量之间相互独立。简单来说，朴素贝叶斯分类器假设一个类别中某个特定特征的存在与其他任何特征的存在无关。

例如，一个水果如果它是红色的、圆形的，并且直径约为3英寸，那么它可能被认为是苹果。即使这些特征相互依赖或依赖于其他特征的存在，所有这些属性都独立地贡献了这个水果是苹果的概率，这就是为什么它被称为“朴素”。

朴素贝叶斯模型易于构建，对于非常大的数据集特别有用。除了简单性之外，众所周知，朴素贝叶斯甚至能超越高度复杂的分类方法。

贝叶斯定理提供了一种从 $P(c)$、$P(x)$ 和 $P(x|c)$ 计算后验概率 $P(c|x)$ 的方法，如下方公式所示：
$P(c|x) = \frac{P(x|c)P(c)}{P(x)}$

```python
from sklearn.naive_bayes import GaussianNB

# maximum likelihood
gnb = GaussianNB()
train_and_predict_using_model("Naive Bayes", gnb)
```

```
Naive Bayes
====================================
Training confusion matrix:
[[337  70]
 [ 93 114]]
TrainSet: Accuracy 73.45%
====================================
[[78 15]
 [28 33]]
Testset: Accuracy 72.08%
====================================
```

```python
import numpy as np
from sklearn.datasets import make_classification
from sklearn.naive_bayes import GaussianNB

X, y = make_classification(n_samples=1000, weights=[0.1, 0.9])
# your GNB estimator
gnb = GaussianNB()
gnb.fit(X, y)

print("model prior {} close to your defined prior of {}".format(gnb.class_prior_, [0.1,0.9]))
```

```
model prior [0.105 0.895] close to your defined prior of [0.1, 0.9]
```

## 3.6 提升分类性能

类似于我们在回归任务中利用特征重要性的方式，我们也可以将特征重要性应用于分类任务。

```python
RF = model3
importances = RF.feature_importances_
std = numpy.std([tree.feature_importances_ for tree
in RF.estimators_],
axis=0)
indices = numpy.argsort(importances)[::-1]

# Print the feature ranking
print("Feature ranking:")

for f in range(X.shape[1]):
    print("%d. feature (Column index) %s (%f)" % (f + 1,
    indices[f], importances[indices[f]]))
```

```
Feature ranking:
1. feature (Column index) 1 (0.307004)
2. feature (Column index) 7 (0.237150)
3. feature (Column index) 0 (0.129340)
4. feature (Column index) 5 (0.129255)
5. feature (Column index) 6 (0.069927)
6. feature (Column index) 4 (0.055137)
7. feature (Column index) 2 (0.044458)
8. feature (Column index) 3 (0.027729)
```

```python
indices_top3 = indices[:3]
print(indices_top3)

# fix random seed for reproducibility
numpy.random.seed(7)
# load pima indians dataset
dataset = numpy.loadtxt("Diabetes (Edited).csv",
delimiter=",")

df = pd.DataFrame(dataset)

Y_position = 8
TOP_N_FEATURE = 3

X = dataset[:,indices_top3]
Y = dataset[:,Y_position]
# create model
X_train, X_test, y_train, y_test = train_test_split(X,
Y, test_size=0.20, random_state=2020)
```

```python
#scaling to around -2 to 2 (Z)
scaler = preprocessing.StandardScaler().fit(X_train)
scaled_X_train = scaler.transform(X_train)
scaled_X_test = scaler.transform(X_test)

#Model 1 : linear regression
linear_classifier = linear_model.LogisticRegression(random_state=123)
linear_classifier.fit(scaled_X_train, y_train)
y_pred_train1 = linear_classifier.predict(scaled_X_train)
cm1_train = confusion_matrix(y_train,y_pred_train1)
print("Regression")
print("=============================")
print(cm1_train)
acc_train1 = (cm1_train[0,0] + cm1_train[1,1]) / sum(sum(cm1_train))
print("Regression TrainSet: Accuracy %.2f%%" % (acc_train1*100))
print("=============================")
y_pred1 = linear_classifier.predict(scaled_X_test)
cm1 = confusion_matrix(y_test,y_pred1)
print(cm1)
acc1 = (cm1[0,0] + cm1[1,1]) / sum(sum(cm1))
print("Regression Testset: Accuracy %.2f%%" % (acc1*100))
print("=============================")
print("=============================")
print("=============================")

#Model 2: decision tree
clf = tree.DecisionTreeClassifier()
clf = clf.fit(scaled_X_train, y_train)
y_pred_train2 = clf.predict(scaled_X_train)
cm2_train = confusion_matrix(y_train,y_pred_train2)
print("Decision Tree")
print("=============================")
print(cm2_train)
acc_train2 = (cm2_train[0,0] + cm2_train[1,1]) / sum(sum(cm2_train))
```

print("决策树训练集：准确率 %.2f%%" % (acc_train2*100))
print("=============================")
y_pred2 = clf.predict(scaled_X_test)
cm2 = confusion_matrix(y_test,y_pred2)
acc2 = (cm2[0,0] + cm2[1,1]) / sum(sum(cm2))
print(cm2)
print("决策树测试集：准确率 %.2f%%" % (acc2*100))
print("=============================")
print("=============================")
print("=============================")

#模型3 随机森林
model3 = RandomForestClassifier(n_estimators=100, max_depth=2,random_state=0)
model3.fit(scaled_X_train, y_train)
y_predicted3 = model3.predict(scaled_X_test)

y_pred_train3 = model3.predict(scaled_X_train)
cm3_train = confusion_matrix(y_train,y_pred_train3)
print("随机森林")
print("=============================")
print(cm3_train)
acc_train3 = (cm3_train[0,0] + cm3_train[1,1]) / sum(sum(cm3_train))
print("随机森林训练集：准确率 %.2f%%" % (acc_train3*100))
print("=============================")
y_pred3 = model3.predict(scaled_X_test)
cm_test3 = confusion_matrix(y_test,y_pred3)
print(cm_test3)
acc_test3 = (cm_test3[0,0] + cm_test3[1,1]) / sum(sum(cm_test3))
print("随机森林测试集：准确率 %.2f%%" % (acc_test3*100))
print("=============================")
print("=============================")
print("=============================")

#模型4：XGBoost

print("Xgboost")
print("============================")

model4 = GradientBoostingClassifier(random_state=0)
model4.fit(scaled_X_train, y_train)
y_pred_train4 = model4.predict(scaled_X_train)
cm4_train = confusion_matrix(y_train,y_pred_train4)
print(cm4_train)
acc_train4 = (cm4_train[0,0] + cm4_train[1,1]) / sum(sum(cm4_train))
print("Xgboost训练集：准确率 %.2f%%" % (acc_train4*100))
predictions = model4.predict(scaled_X_test)
y_pred4 = (predictions > 0.5)
y_pred4 =y_pred4*1 #转换为0,1而不是True/False
cm4 = confusion_matrix(y_test, y_pred4)
print("============================")
print("Xgboost在测试集上的混淆矩阵")
print(cm4)
acc4 = (cm4[0,0] + cm4[1,1]) / sum(sum(cm4))
print("Xgboost在测试集上：准确率 %.2f%%" % (acc4*100))
print("============================")

#模型5：神经网络
model = Sequential()
model.add(Dense(10, input_dim=TOP_N_FEATURE, activation='relu'))
#model.add(Dense(10, activation='relu'))
#model.add(Dropout(0.2))
model.add(Dense(1, activation='sigmoid'))
# 编译模型
# https://www.tensorflow.org/guide/keras/train_and_evaluate

model.compile(loss='binary_crossentropy', optimizer='Adamax', metrics=['accuracy'])

# 训练模型
model.fit(X_train, y_train, epochs=100, batch_size=5, verbose=0)
# 评估模型
scores = model.evaluate(X_train, y_train)
#print(scores)
print("神经网络训练集：\n%s: %.2f%%" % (model.metrics_names[1], scores[1]*100))

predictions5 = model.predict(X_test)
#print(predictions)
#print('predictions shape:', predictions.shape)

y_pred5 = (predictions5 > 0.5)
y_pred5 = y_pred5*1 #转换为0,1而不是True False
cm5 = confusion_matrix(y_test, y_pred5)
print("==================================")
print("==================================")
print("神经网络在测试集上的混淆矩阵")
print(cm5)

## 从混淆矩阵获取准确率
## 位置0,0和1,1是正确的预测
acc5 = (cm5[0,0] + cm5[1,1]) / sum(sum(cm5))
print("神经网络在测试集上：准确率 %.2f%%" % (acc5*100))

[1 7 0]
回归
==================================
[[361  46]
 [105 102]]
回归训练集：准确率 75.41%
==================================
[[82 11]
 [30 31]]
回归测试集：准确率 73.38%
==================================
==================================
==================================
决策树
========================================
[[407   0]
 [  0 207]]
决策树训练集：准确率 100.00%
========================================
[[68 25]
 [32 29]]
决策树测试集：准确率 62.99%
========================================
========================================
========================================
随机森林
========================================
[[377  30]
 [128  79]]
随机森林训练集：准确率 74.27%
========================================
[[87  6]
 [40 21]]
随机森林测试集：准确率 70.13%
========================================
========================================
========================================
Xgboost
========================================
[[389  18]
 [ 58 149]]
Xgboost训练集：准确率 87.62%
========================================
Xgboost在测试集上的混淆矩阵
[[80 13]
 [29 32]]
Xgboost在测试集上：准确率 72.73%
========================================
20/20 [==============================] - 0s 1ms/step - loss: 0.5480 - accuracy: 0.7671
神经网络训练集：
accuracy: 76.71%
========================================
========================================
神经网络在测试集上的混淆矩阵
[[81 12]
 [29 32]]
神经网络在测试集上：准确率 73.38%

## 练习

我们将使用这个数据集[1]：
https://www.kaggle.com/datasets/yasserh/titanic-dataset
泰坦尼克号数据集包含了泰坦尼克号上乘客的详细信息，以及他们是否在沉船中幸存。以下是所用变量的描述：

| 变量 | 定义 | 关键值 |
| --- | --- | --- |
| Survived | 乘客是否幸存 | 0 = 否，1 = 是 |
| Pclass | 乘客等级 | 1 = 一等舱，2 = 二等舱，3 = 三等舱 |
| Name | 乘客姓名 | 文本 |
| Sex | 乘客性别 | 男性或女性 |
| Age | 年龄（岁） | 数值 |
| SibSp | 泰坦尼克号上的兄弟姐妹/配偶数量 | 数值 |
| Parch | 泰坦尼克号上的父母/子女数量 | 数值 |
| Ticket | 船票号码 | 文本 |
| Fare | 乘客票价 | 数值 |
| Cabin | 船舱号码 | 文本 |
| Embarked | 登船港口 | C = 瑟堡，Q = 皇后镇，S = 南安普顿 |

在这个练习中，尝试预测每位乘客是否幸存。
在这里，你可以将所学知识付诸实践。尝试：

- 通过清洗数据集并将其转换为合适的形式来进行数据准备。
- 创建、测试并调整各种分类模型的性能。
- 通过选择合适的特征来提高性能。

```python
import pandas as pd
df = pd.read_csv('Titanic-Dataset.csv')
df.head()
```

| PassengerId | Survived | Pclass | Name | Sex | Age | SibSp | Parch | Ticket | Fare | Cabin | Embarked |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 3 | Braund, Mr. Owen Harris | male | 22.0 | 1 | 0 | A/5 21171 | 7.2500 | NaN | S |
| 2 | 1 | 1 | Cumings, Mrs. John Bradley (Florence Briggs Th...) | female | 38.0 | 1 | 0 | PC 17599 | 71.2833 | C85 | C |
| 3 | 1 | 3 | Heikkinen, Miss. Laina | female | 26.0 | 0 | 0 | STON/O2. 3101282 | 7.9250 | NaN | S |
| 4 | 1 | 1 | Futrelle, Mrs. Jacques Heath (Lily May Peel) | female | 35.0 | 1 | 0 | 113803 | 53.1000 | C123 | S |
| 5 | 0 | 3 | Allen, Mr. William Henry | male | 35.0 | 0 | 0 | 373450 | 8.0500 | NaN | S |

## 参考文献

1. M Yasser H (2021) Titanic dataset. https://www.kaggle.com/datasets/yasserh/titanic-dataset
2. Singh S (2020) Logistic Regression Algorithm Using Data Mining WEKA TOOL. https://medium.com/@singhsiddharth.1998/logistic-regression-algorithm-using-data-mining-weka-tool-d1c88cad7c97. Accessed 27 Apr 2023

# 第4章
## 聚类

![](img/bceb168784e25043b055828414392650_67_0.png)

**学习成果**

- 理解监督算法和无监督算法之间的区别。
- 学习并应用K-means算法进行聚类任务，使用scikit-learn库。
- 学习肘部法则以选择合适的聚类数量。

### 4.1 聚类简介

聚类是将总体或数据点划分为若干组的任务，使得同一组内的数据点彼此之间更相似，而与其他组的数据点不相似。聚类是一种无监督算法的形式。这意味着，与分类或回归不同，聚类不需要带有真实标签的数据。这类算法能够发现未被明确标记的组别，并识别数据集中可能出现的潜在模式。在图4.1中，我们可以看到一个数据被分成3个不同簇的示例。最简单但有效的聚类算法之一是K-means算法。

### 4.2 K-means

K-means用于多种场景[1]，例如：

- 客户画像
- 市场细分
- 计算机视觉

### 4.3 肘部法则

K-means算法通过尝试将样本分离到具有相等方差的n个组中来对数据进行聚类，最小化一个被称为惯性或组内平方和的标准。K-means算法旨在选择能使惯性或组内平方和标准最小化的质心：

$$\sum_{i=0}^{n} \min_{\mu_j \in C} (||x_i - \mu_j||)^2$$

K-means算法的过程如下：

1.  询问用户希望有多少个聚类（例如，$k = 5$）。
2.  随机猜测$k$个聚类中心的位置。
3.  每个数据点根据平方和标准确定它最接近哪个中心。（因此每个中心“拥有”一组数据点。）
4.  通过最小化平方和标准来重新定位$k$个聚类中心的位置。这可以通过将新位置设置为聚类中所有点的平均值来实现。
5.  重复步骤3和4，直到所有聚类中没有新的数据点被添加或移除，或者达到预定义的最大迭代次数。

随着时间的推移，与每个聚类的关联将稳定并收敛到一个稳定的解。图4.2显示了聚类关联在每次迭代中的进展过程。

正如你在K-means算法的第一步中看到的，用户必须指定算法要使用的聚类数量。我们可以通过尝试不同K值的K-means，并使用如图4.3所示的肘部法则直观地选择K值来实现这一点。我们希望平方和误差较小；然而，随着k值的增加，平方和误差往往会趋向于0。平方和会随着k的增加而趋向于0，因为当k等于数据点的数量时，每个数据点本身就是一个聚类，它与其中心之间将没有误差。

以下代码示例展示了K-means算法和图4.3中的肘部可视化，使用的是可以从[3]获取的鸢尾花数据集：https://www.kaggle.com/uciml/iris

```python
import numpy as np
import pandas as pd
df = pd.read_csv("iris.csv")
print(df)
df["Species"].unique()
df = df.replace("Iris-setosa", 0)
df=df.replace("Iris-versicolor", 1)
df = df.replace("Iris-virginica", 2)

X=df.loc[:, ["SepalLengthCm","SepalWidthCm",
    "PetalLengthCm","PetalWidthCm"]]
Y=df['Species']
print(X)
print(Y)

from sklearn.cluster import KMeans
model=KMeans(n_clusters=3, random_state=2021)
model.fit(X,Y)
pred=model.predict(X)

from sklearn.metrics import confusion_matrix
cm=confusion_matrix(pred, Y)
print(cm)

accuracy=(cm[0,0]+cm[1,1]+cm[2,2])/sum(sum(cm))
#cm[rows, columns]
print(accuracy)
```

```python
from yellowbrick.cluster import KElbowVisualizer

visualizer = KElbowVisualizer(model, k=(2,15))

visualizer.fit(X)
visualizer.show()
```

| | SepalLength | SepalWidth | PetalLength | PetalWidth | Iris |
|---|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | Iris-setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | Iris-setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | Iris-setosa |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | Iris-setosa |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | Iris-setosa |
| ... | ... | ... | ... | ... | ... |
| 145 | 6.7 | 3.0 | 5.2 | 2.3 | Iris-virginica |
| 146 | 6.3 | 2.5 | 5.0 | 1.9 | Iris-virginica |
| 147 | 6.5 | 3.0 | 5.2 | 2.0 | Iris-virginica |
| 148 | 6.2 | 3.4 | 5.4 | 2.3 | Iris-virginica |
| 149 | 5.9 | 3.0 | 5.1 | 1.8 | Iris-virginica |

[150 行 x 5 列]

| | SepalLength | SepalWidth | PetalLength | PetalWidth | Iris |
|---|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | 0 |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | 0 |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | 0 |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | 0 |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | 0 |
| ... | ... | ... | ... | ... | ... |
| 145 | 6.7 | 3.0 | 5.2 | 2.3 | 2 |
| 146 | 6.3 | 2.5 | 5.0 | 1.9 | 2 |
| 147 | 6.5 | 3.0 | 5.2 | 2.0 | 2 |
| 148 | 6.2 | 3.4 | 5.4 | 2.3 | 2 |
| 149 | 5.9 | 3.0 | 5.1 | 1.8 | 2 |

[150 行 x 5 列]

```
[[50  0  0]
 [ 0 48 14]
 [ 0  2 36]]
0.8933333333333333
```

## 练习

我们将使用这个数据集[4]：
https://www.kaggle.com/datasets/harrywang/wine-dataset-for-clustering

该葡萄酒数据集包含对在意大利同一地区种植的葡萄酒进行化学分析的结果，但可能来自不同的栽培品种。分析确定了葡萄酒品种中存在的13种化合物的数量。为了便于进行无监督分类问题，已移除了葡萄酒所属品种的信息。

在这个练习中，尝试将数据聚类成不同的葡萄酒类型。
在这里，你可以将所学知识付诸实践。尝试：

- 使用本章涵盖的聚类技术对数据集进行聚类。
- 选择合适的聚类数量。

```python
import pandas as pd
df = pd.read_csv('wine-clustering.csv')
df.head()
```

| Alcohol | Malic_Acid | Ash | Ash_Alcanity | Magnesium | Total_Phenols |
|---|---|---|---|---|---|
| 0 | 14.23 | 1.71 | 2.43 | 15.6 | 127 | 2.80 |
| 1 | 13.20 | 1.78 | 2.14 | 11.2 | 100 | 2.65 |
| 2 | 13.16 | 2.36 | 2.67 | 18.6 | 101 | 2.80 |
| 3 | 14.37 | 1.95 | 2.50 | 16.8 | 113 | 3.85 |
| 4 | 13.24 | 2.59 | 2.87 | 21.0 | 118 | 2.80 |

| Flavanoids | Nonflavanoid_Phenols | Proanthocyanins | Color_Intensity | Hue |
|---|---|---|---|---|
| 0 | 3.06 | 0.28 | 2.29 | 5.64 | 1.04 |
| 1 | 2.76 | 0.26 | 1.28 | 4.38 | 1.05 |
| 2 | 3.24 | 0.30 | 2.81 | 5.68 | 1.03 |
| 3 | 3.49 | 0.24 | 2.18 | 7.80 | 0.86 |
| 4 | 2.69 | 0.39 | 1.82 | 4.32 | 1.04 |

| OD280 | Proline |
|---|---|
| 0 | 3.92 | 1065 |
| 1 | 3.40 | 1050 |
| 2 | 3.17 | 1185 |
| 3 | 3.45 | 1480 |
| 4 | 2.93 | 735 |

## 参考文献

1.  Madushan D (2017) K-means聚类简介。见：Medium。https://medium.com/@dilekamadushan/introduction-to-k-means-clustering-7c0ebc997e00。访问于2023年4月27日
2.  Perera A (2017) 通过肘部法则使用数学方法与图形方法寻找k-means的最佳聚类数。https://www.linkedin.com/pulse/finding-optimal-number-clusters-k-means-through-elbow-asanka-perera
3.  UCIML (2016) 鸢尾花物种。见：Kaggle。https://www.kaggle.com/uciml/iris。访问于2023年4月27日
4.  Wang H (2020) 用于聚类的葡萄酒数据集。https://www.kaggle.com/datasets/harrywang/wine-dataset-for-clustering

# 第5章
时间序列

学习成果：

- 理解什么是平稳性以及如何检验它。
- 理解水平、趋势和季节性等概念。
- 学习使用简单、双重和三重指数平滑对时间序列数据进行建模。
- 理解自回归模型和移动平均模型之间的区别。
- 了解SARIMA模型。
- 了解异方差性以及如何预测时间序列数据的波动性。

## 5.1 时间序列简介

时间序列是按时间顺序排列的数据点集合。通常，经过清理的时间序列数据还确保任何两个连续数据点之间具有固定的、定义好的时间间隔。我们进行时间序列分析是为了从时间序列数据中揭示潜在模式并发现有用的见解。时间序列数据分析在金融、制药、社交媒体、在线服务提供商、研究以及许多其他业务等多个行业中变得越来越重要。
在本章中，我们将涵盖各种形式的时间序列分析，并演示如何对单变量时间序列问题进行建模。

我们将使用的数据集来自AirPassengers数据集，可以通过此链接[6]获取：
https://www.kaggle.com/datasets/rakannimer/air-passengers

```python
import pandas as pd
df = pd.read_csv("AirPassengers.csv")
```

```python
df.head()
```

| 月份 | #乘客数 |
|---|---|
| 1949-01 | 112 |
| 1949-02 | 118 |
| 1949-03 | 132 |
| 1949-04 | 129 |
| 1949-05 | 121 |

```python
df = df.drop(['Month'], axis=1)
df.iloc[:,0]=pd.to_numeric(df.iloc[:,0], errors="coerce")
```

```python
df = df.dropna()
df = df.interpolate()
column_name=df.columns[0]
```

```python
n_row=len(df)
train_row = int(0.8 * n_row)
train = df[0:train_row]
test = df[train_row:]
pred = test.copy()
```

```python
train.plot()
test.plot()
```

![](img/bceb168784e25043b055828414392650_76_0.png)

![](img/bceb168784e25043b055828414392650_76_1.png)

## 5.2 平稳性

时间序列趋势有多种类型，如图5.1所示。其中一种需要特别注意的时间序列是平稳时间序列。只有当一个时间序列的均值、方差和自协方差不随时间变化时，它才被认为是平稳的。

如果时间序列不平稳，你将需要使用一个能捕捉趋势和/或季节性的模型。

在建立模型之后，你可以从时间序列中移除趋势和季节性成分，然后将残差标记为平稳。如果剩余的残差仍然不平稳，那么所使用的模型不合适，或者该时间序列无法被准确预测。

### 趋势类型

![](img/bceb168784e25043b055828414392650_77_0.png)

图5.1 趋势类型 [5]

我们可以使用迪基-富勒检验来测试平稳性，如果p值 > 0.05 => 非平稳 => 需要使用趋势和季节性。

```python
from statsmodels.tsa.stattools import adfuller

dicky = adfuller(df)
print(dicky[1])
```

```
0.9918802434376408
```

在这种情况下，数据的p值 > 0.05，因此，它不是平稳的。

## 5.3 水平、趋势和季节性

水平：序列的平均值。
趋势：序列中递增或递减的值。
季节性：序列中重复出现的短期周期。
噪声：序列中的随机波动。
趋势和季节性都可以是加性的或乘性的，如图5.2所示。
我们可以使用加性模型将时间序列分解为其各个组成部分，如下所示。

```python
from statsmodels.tsa.seasonal import seasonal_decompose
import matplotlib.pyplot as plt
```

![](img/bceb168784e25043b055828414392650_78_0.png)

图5.2 趋势类型 [5]

（接上页）

```python
decomposition = seasonal_decompose(train, model='additive', period=12)
trend = decomposition.trend.dropna()
seasonal=decomposition.seasonal.dropna()
residual=decomposition.resid.dropna()

decomposition.plot()
plt.show()
```

![](img/bceb168784e25043b055828414392650_78_1.png)

我们可以通过在加性模型中将各个组成部分相加来重新组合时间序列。

```python
series = trend + seasonal + residual
plt.plot(series, linewidth=5)
plt.plot(train)
plt.show()
```

![](img/bceb168784e25043b055828414392650_79_0.png)

类似地，我们也可以使用乘性模型来分解时间序列。

```python
decomposition = seasonal_decompose(train, model='multiplicative', period=12)
trend = decomposition.trend.dropna()
seasonal=decomposition.seasonal.dropna()
residual=decomposition.resid.dropna()

decomposition.plot()
plt.show()
```

![](img/bceb168784e25043b055828414392650_80_0.png)

并通过将各元素相乘来重新组合它。

```python
series = trend*seasonal*residual
plt.plot(series, linewidth=5)
plt.plot(train)
plt.show()
```

![](img/bceb168784e25043b055828414392650_80_1.png)

## 5.4 指数平滑

### 5.4.1 简单指数平滑

简单指数平滑基于先前值的加权平均来预测未来值[1]。它适用于没有趋势和季节性的时间序列。

该模型只包含一个水平分量。

$\hat{y}_t = \alpha \cdot y_{t-1} + (1 - \alpha) \cdot \hat{y}_{t-1}$

当前水平等同于先前水平和当前在时间 $t$ 观测值的混合。Alpha是赋予当前观测值的权重，称为平滑常数。

当Alpha等于1时，预测值仅依赖于最近的观测值。

当Alpha等于0时，预测值仅依赖于过去的值，其中 l0 = x0。

使用简单指数平滑，让我们预测整个测试期。

```python
from statsmodels.tsa.api import SimpleExpSmoothing, Holt, ExponentialSmoothing
import numpy as np
from sklearn.metrics import mean_squared_error

model = SimpleExpSmoothing(np.asarray(train.iloc[:, 0])).fit(smoothing_level=0.6)
#0.6用于y(t-1)，0.4用于y(t-1及以下)
pred['ES'] = model.forecast(len(test))

mean_squared_error(pred['ES'], test[column_name])**0.5
```

```
79.71276692933388
```

```python
plt.plot(train)
plt.plot(test)
plt.plot(pred['ES'])
plt.show()
```

![](img/bceb168784e25043b055828414392650_82_0.png)

### 5.4.2 双重指数平滑（霍尔特指数平滑）

双重指数平滑基于水平和趋势来预测未来值[1]。它适用于只有趋势而没有季节性的时间序列。

该模型只包含一个水平分量和一个趋势分量。趋势可以是加性的或乘性的，以下显示了加性模型的公式。

```python
$$\ell_t = \alpha y_t + (1 - \alpha)(\ell_{t-1} + b_{t-1})$$
$$b_t = \beta(\ell_t - \ell_{t-1}) + (1 - \beta)(b_{t-1})$$
$$\hat{y}_{t+1} = \ell_t + b_t$$
```

趋势等同于先前趋势值和时间 $t$ 水平变化的混合。Beta是赋予水平变化的权重，是另一个平滑常数。

注意，水平的方程已经过调整，以包含在 $t-1$ 的趋势预测。

当Beta等于1时，预测值仅依赖于最近的水平值差异。

当Beta等于0时，预测值仅依赖于过去的趋势。

```python
# exponential = False 用于加性模型，True 用于乘性模型
model = Holt(np.asarray(train.iloc[:,0]), exponential=False).fit(smoothing_level = 0.1, smoothing_trend = 0.1)
pred['Holt'] = model.forecast(len(test))
mean_squared_error(pred['Holt'],test[column_name])**0.5
```

```
70.67897411947663
```

```python
plt.plot(train, label='Train')
plt.plot(test, label='Test')
plt.plot(pred['Holt'], label='Holt')
plt.legend(loc='best')
plt.show()
```

![](img/bceb168784e25043b055828414392650_83_0.png)

### 5.4.3 三重指数平滑（霍尔特-温特斯指数平滑）

三重指数平滑基于水平、趋势和季节性来预测未来值[1]。它适用于具有趋势和季节性的时间序列。
该模型只包含一个水平分量、一个趋势分量和一个季节性分量。季节性可以是加性的或乘性的，以下显示了加性模型的公式。

$$\ell_t = \alpha(y_t - s_{t-p}) + (1 - \alpha)(\ell_{t-1} + b_{t-1})$$
$$b_t = \beta(\ell_t - \ell_{t-1}) + (1 - \beta)(b_{t-1})$$
$$s_t = \gamma(y_t - \ell_t) + (1 - \gamma)s_{t-p}$$
$$\hat{y}_{t+m} = \ell_t + mb_t + s_{t-p+1+(m-1)modp}$$

季节性等同于先前季节性值和当前水平与时间t观测值之间差异的混合。Gamma是赋予季节性变化的权重，是另一个平滑常数。p是季节性周期。
当Gamma等于1时，预测值仅依赖于当前观测值与水平值之间的最近差异。
当Gamma等于0时，预测值仅依赖于过去的季节性。

```python
#参数 https://www.statsmodels.org/dev/generated/statsmodels.tsa.holtwinters.ExponentialSmoothing.html

model = ExponentialSmoothing(train, trend='add', seasonal='mul', seasonal_periods=12).fit()
pred['Holt_Winter'] = model.forecast(len(test))
pred = pred.dropna()
mean_squared_error(pred['Holt_Winter'],pred[column_name])**0.5
```

```
26.803585376637876
```

```python
plt.plot(train)
plt.plot(test)
plt.plot(pred['Holt_Winter'])
plt.show()
```

## 5.5 移动平均平滑

移动平均平滑是一种简单有效的时间序列预测技术，可用于特征工程或预测[2]。

它旨在通过减少时间序列中时间步长之间的细粒度方差，来消除噪声并更好地揭示潜在因果过程的信号。这是通过计算一个由原始时间序列中滑动窗口内的原始观测值平均值组成的新序列来实现的。因此，移动平均需要指定窗口大小。

术语“移动平均”指的是由窗口大小指示的值窗口如何沿着时间序列移动，以确定新序列中的值。简单移动平均、加权移动平均和指数移动平均是时间序列预测中最常用的移动平均平滑技术。

简单移动平均：$SMA_t = \frac{X_1+X_2+...+X_n}{n}$
加权移动平均：$WMA_t = (W_1X_1 + W_2X_2 + .... + W_nX_n)$
指数移动平均：$EMA_t = EMA_{t-1} + \alpha(X_t - EMA_{t-1})$

```
pred['SMA'] = df.iloc[:,0].rolling(12).mean()

mean_squared_error(pred['SMA'], test[column_name]) ** 0.5
```

71.81844893395912

```
plt.plot(train)
plt.plot(test)
plt.plot(pred['SMA'])
plt.show()
```

## 5.6 自回归

自回归意味着对自身进行回归，因为我们使用来自同一输入变量在较早时间步长的数据[3]。

回归模型，如线性回归，从输入值的线性组合预测输出值。

$y = b_0 + b_1 * X_1$
其中 $y$ 是预测值，$b_0$ 和 $b_1$ 是从训练数据中学习到的系数，$X$ 是输入值。

这种方法可以应用于时间序列，其中输入变量被视为过去时间步长的观测值，这些被称为滞后变量。这被称为自回归。

例如，我们可以使用前两个时间步长（$t-1$ 和 $t-2$）的观测值来估计时间步长 t 的值。

$X_t = b_0 + b_1 * X_{t-1} + b_2 * X_{t-2}$

```
from matplotlib import pyplot
from statsmodels.tsa.ar_model import AutoReg
from math import sqrt

model = AutoReg(train, lags=12)
model = model.fit()

predictions = model.predict(start=min(test.index),
    end=max(test.index), dynamic=False)
predictions = predictions[predictions.index.isin(test.index)]

# plot results
plt.plot(test)
plt.plot(predictions)
plt.show()

rmse = sqrt(mean_squared_error(test, predictions))
print('Test RMSE: %.3f' % rmse)
```

Test RMSE: 43.255

## 5.7 移动平均过程

这里的移动平均模型指的是移动平均过程，它与移动平均平滑不同。移动平均模型用于预测未来值，而移动平均平滑用于估计先前的值趋势周期[4]。移动平均模型使用先前预测的误差来估计未来的误差。

$y_t = c + \varepsilon_t + \theta_1 \varepsilon_{t-1} + \theta_2 \varepsilon_{t-2} + ... + \theta_q \varepsilon_{t-q}$
其中 $\varepsilon_t$ 被假定为白噪声。

阶数为 q 的移动平均模型称为 MA(q) 模型。从上面的公式可以看出，$y_t$ 的每个值都可以看作是过去几个预测误差的加权移动平均。

```
# ARMA example
from statsmodels.tsa.arima.model import ARIMA
model = ARIMA(train.iloc[:,0], order=(12, 0, 12)).fit()

pred['ARMA'] = model.forecast(max(test.index))
mean_squared_error(pred['ARMA'], pred[column_name])**0.5
```

69.89049777416116

```
plt.plot(train)
plt.plot(test)
plt.plot(pred['ARMA'])
plt.show()
```

## 5.8 SARIMA

SARIMA 是季节性自回归积分移动平均模型的缩写。该模型通过添加季节性成分扩展了 ARIMA 算法。因此，SARIMA 结合了季节性、自回归、差分和移动平均过程，并有许多参数需要调整。
ARIMA 模型由 3 个项表征：p, d, q。
其中
p 是 AR 项的阶数，
q 是 MA 项的阶数，
d 是使时间序列平稳所需差分的次数。
季节性元素
有四个季节性元素不是 ARIMA 的一部分，必须配置；它们是：
P：季节性自回归阶数。
D：季节性差分阶数。
Q：季节性移动平均阶数。
m：单个季节周期的时间步长数。

```
import statsmodels.api as sm

model = sm.tsa.statespace.SARIMAX(train.iloc[:,0],
    order=(2, 2, 2), seasonal_order=(1,1,1,12)).fit()

pred['SARIMA'] = model.forecast(max(test.index))
mean_squared_error(pred['SARIMA'],pred[column_name])**0.5
```

25.61952170892105

```
plt.plot(train)
plt.plot(test)
plt.plot(pred['SARIMA'])
plt.show()
```

```
python
# check dicky fuller on the residual

result = adfuller(residual)
print('p-value: %f' % result[1])

# p value > 0.05 means there non-stationary, need to use non stationary model
```

p-value: 0.000004

## 5.9 ARCH/GARCH

异方差性指的是回归模型中残差的标准差在不同自变量值或时间段上不恒定的情况。

自回归条件异方差性（ARCH）是一种用于分析时间序列波动性以预测未来波动性的统计模型。

GARCH 适用于误差项的方差遵循自回归移动平均过程进行序列自相关的时间序列数据。

创新项是变量在时间 t 的观测值与基于时间 t 之前可用信息对该值的最优预测之间的差值。

p：滞后方差的数量。

q：滞后残差误差的数量。

```
from arch import arch_model
model = arch_model(df, vol="ARCH", p=1)
results = model.fit()
results.summary()
```

Iteration: 1, Func. Count: 5, Neg. LLF: 854.6007658170145
Iteration: 2, Func. Count: 11, Neg. LLF: 854.5884325691222
Iteration: 3, Func. Count: 16, Neg. LLF: 854.2541165562286
Iteration: 4, Func. Count: 21, Neg. LLF: 852.6533203012712
Iteration: 5, Func. Count: 26, Neg. LLF: 846.5727355761943
Iteration: 6, Func. Count: 32, Neg. LLF: 845.7983348298947
Iteration: 7, Func. Count: 37, Neg. LLF: 845.7954504118902
Iteration: 8, Func. Count: 42, Neg. LLF: 845.7953853667937
Iteration: 9, Func. Count: 47, Neg. LLF: 845.7953355810648
Iteration: 10, Func. Count: 52, Neg. LLF: 845.7951657021088
Iteration: 11, Func. Count: 57, Neg. LLF: 845.7947852612426
Iteration: 12, Func. Count: 62, Neg. LLF: 845.7936868695066
Iteration: 13, Func. Count: 67, Neg. LLF: 845.790907784166
Iteration: 14, Func. Count: 72, Neg. LLF: 845.7834353508538
Iteration: 15, Func. Count: 77, Neg. LLF: 845.7637034098763
Iteration: 16, Func. Count: 82, Neg. LLF: 845.7110763686674
Iteration: 17, Func. Count: 87, Neg. LLF: 845.5732564306693
Iteration: 18, Func. Count: 92, Neg. LLF: 845.1900634849089
Iteration: 19, Func. Count: 97, Neg. LLF: 844.2688848009523
Iteration: 20, Func. Count: 102, Neg. LLF: 843.464456336123
Iteration: 21, Func. Count: 107, Neg. LLF: 842.3234724262779
Iteration: 22, Func. Count: 112, Neg. LLF: 842.0273124952928
Iteration: 23, Func. Count: 117, Neg. LLF: 841.9980327602752
Iteration: 24, Func. Count: 122, Neg. LLF: 841.27874414107
Iteration: 25, Func. Count: 129, Neg. LLF: 840.8270304418386
Iteration: 26, Func. Count: 135, Neg. LLF: 840.6654988236875
Iteration: 27, Func. Count: 140, Neg. LLF: 840.5572235842828
Iteration: 28, Func. Count: 145, Neg. LLF: 840.5342860613555
Iteration: 29, Func. Count: 150, Neg. LLF: 840.5335370026474
Iteration: 30, Func. Count: 155, Neg. LLF: 840.5335343507581
Optimization terminated successfully. (Exit mode 0)
Current function value: 840.5335343695717
Iterations: 30
Function evaluations: 159
Gradient evaluations: 30

```
<class 'statsmodels.iolib.summary.Summary'>
"""
Constant Mean - ARCH Model Results
==============================================================================
Dep. Variable:              #Passengers   R-squared:                       0.000
Mean Model:            Constant Mean   Adj. R-squared:                  0.000
Vol Model:                     ARCH   Log-Likelihood:                -840.534
Distribution:                  Normal   AIC:                             1687.07
Method:            Maximum Likelihood   BIC:                             1695.98
                                        No. Observations:                  144
Date:                Tue, Feb 21 2023   Df Residuals:                     143
Time:                        23:23:21   Df Model:                           1
==============================================================================
Mean Model
==============================================================================
                 coef    std err          t      P>|t|      95.0% Conf. Int.
------------------------------------------------------------------------------
mu           202.4031      8.359     24.213  1.624e-129 [1.860e+02,2.188e+02]
==============================================================================
Volatility Model
==============================================================================
                 coef    std err          t      P>|t|      95.0% Conf. Int.
------------------------------------------------------------------------------
```

# 第6章
卷积神经网络

**学习成果：**

-   理解卷积、池化和展平操作是如何执行的。
-   使用卷积神经网络执行图像分类任务。
-   熟悉著名的卷积神经网络（CNN）架构。
-   理解迁移学习和微调。
-   通过对先前在单独任务上训练的卷积神经网络进行微调，来执行图像分类任务。
-   了解卷积神经网络的各种应用。

全连接神经网络由一系列全连接层组成，这些层将一层中的每个神经元与其他层中的每个神经元连接起来。全连接神经网络的主要问题是，对于某些类型的数据，所需的权重数量非常大。例如，一张224 × 224 × 3的图像仅在第一个隐藏层就需要150,528个权重，并且对于更大的图像，这个数量会迅速增长。你可以想象，一旦图像达到8K分辨率图像（7680 × 4320）这样的大尺寸，计算会变得多么密集，训练这样的网络将需要大量的时间和资源。

然而，对于图像数据，重复的模式可能出现在不同的位置。因此，我们可以训练许多较小的检测器，使其能够在图像上滑动，以利用这些重复的模式，如图6.1所示。这将减少需要训练的权重数量。

卷积神经网络是一种包含一些卷积层（以及其他一些层）的神经网络。一个卷积层包含多个滤波器，这些滤波器执行

## 练习

我们将使用此数据集[7]：
https://www.kaggle.com/datasets/bhaveshsonagra/monthly-milk-production
该时间序列数据集以磅为单位，衡量每头奶牛每月的产奶量，时间范围从1962年1月到1975年12月。
在本练习中，尝试使用时间序列技术预测牛奶产量。
在这里，你可以将所学知识付诸实践。尝试：

-   检验平稳性。
-   尝试移动平均平滑。
-   创建、测试并调整本章涵盖的各种时间序列预测技术的性能。

```python
import pandas as pd
df = pd.read_csv('monthly-milk-production-pounds.csv')
df.head()
```

```
  Month  Monthly milk production: pounds per cow. Jan 62 ? Dec 75
0  1962-01                                                589.0
1  1962-02                                                561.0
2  1962-03                                                640.0
3  1962-04                                                656.0
4  1962-05                                                727.0
```

## 参考文献

1.  Baysan (2022) 时间序列预测导论：平滑方法。https://medium.com/codex/introduction-to-time-series-forecasting-smoothing-methods-9a904c00d0fd。访问于2023年4月27日
2.  Brownlee J (2016) 用于数据准备和时间序列预测的移动平均平滑。https://machinelearningmastery.com/moving-average-smoothing-for-time-series-forecasting-python/。访问于2023年4月27日
3.  Brownlee J (2017) 用于时间序列预测的自回归模型。https://machinelearningmastery.com/autoregression-models-time-series-forecasting-python。访问于2023年4月27日
4.  Hyndman RJ, Athanasopoulos G (2021) 预测：原理与实践。OTexts
5.  iPredict (2004) iPredict——时间序列预测软件。见：iPredict。http://www.ipredict.it/TimeSeriesForecasting/。访问于2023年4月27日
6.  Rakannimer (2017) 航空乘客。见：Kaggle。https://www.kaggle.com/datasets/rakannimer/air-passengers。访问于2023年4月27日
7.  Sonagra B (2020) 月度牛奶产量。https://www.kaggle.com//datasets/bhaveshsonagra/monthly-milk-production

```
from arch import arch_model
model = arch_model(df, vol="GARCH", p=1,q=1)
results = model.fit()
results.summary()
```

```
Iteration:     1,   Func. Count:      6, Neg. LLF: 867.8646906481998
Iteration:     2,   Func. Count:     12, Neg. LLF: 858.811426534049
Iteration:     3,   Func. Count:     19, Neg. LLF: 857.6407923629904
Iteration:     4,   Func. Count:     25, Neg. LLF: 857.5452375347352
Iteration:     5,   Func. Count:     31, Neg. LLF: 857.0520810189686
Iteration:     6,   Func. Count:     37, Neg. LLF: 854.7269894558582
Iteration:     7,   Func. Count:     44, Neg. LLF: 853.324769527305
Iteration:     8,   Func. Count:     51, Neg. LLF: 846.8532975963085
Iteration:     9,   Func. Count:     59, Neg. LLF: 843.2081443338757
Iteration:    10,   Func. Count:     65, Neg. LLF: 840.9208681923458
Iteration:    11,   Func. Count:     72, Neg. LLF: 840.812365925325
Iteration:    12,   Func. Count:     78, Neg. LLF: 840.6235710976691
Iteration:    13,   Func. Count:     84, Neg. LLF: 840.6226903990031
Iteration:    14,   Func. Count:     90, Neg. LLF: 840.6225148219894
Iteration:    15,   Func. Count:     96, Neg. LLF: 840.6225066840967
Iteration:    16,   Func. Count:    102, Neg. LLF: 840.6224171929287
Iteration:    17,   Func. Count:    108, Neg. LLF: 840.6219978934255
Iteration:    18,   Func. Count:    114, Neg. LLF: 840.6199192651045
Iteration:    19,   Func. Count:    120, Neg. LLF: 840.6100925694149
Iteration:    20,   Func. Count:    126, Neg. LLF: 840.5729297977884
Iteration:    21,   Func. Count:    132, Neg. LLF: 840.5351083598802
Iteration:    22,   Func. Count:    138, Neg. LLF: 840.5335777331641
Iteration:    23,   Func. Count:    144, Neg. LLF: 840.533535251781
Optimization terminated successfully.    (Exit mode 0)
            Current function value: 840.5335346045151
            Iterations: 23
            Function evaluations: 145
            Gradient evaluations: 23
```

```
<class 'statsmodels.iolib.summary.Summary'>
"""
                Constant Mean - GARCH Model Results                
==============================================================================
Dep. Variable:            #Passengers   R-squared:                       0.000
Mean Model:            Constant Mean   Adj. R-squared:                  0.000
Vol Model:                     GARCH   Log-Likelihood:               -840.534
Distribution:                  Normal   AIC:                           1689.07
Method:            Maximum Likelihood   BIC:                           1700.95
                                        No. Observations:                 144
Date:                Tue, Feb 21 2023   Df Residuals:                     143
Time:                        23:23:22   Df Model:                           1
==============================================================================
                 coef    std err          t      P>|t|      95.0% Conf. Int.  
------------------------------------------------------------------------------
mu           202.4018      9.040     22.389  5.019e-111 [1.847e+02,2.201e+02]
==============================================================================
                     Volatility Model                     
==============================================================================
                coef    std err          t      P>|t|      95.0% Conf. Int.
--------------------------------------------------------------------------
omega        343.8344    135.831      2.531      1.136e-02 [ 77.611, 6.101e+02]
alpha[1]       1.0000      0.260      3.842      1.222e-04 [  0.490,   1.510]
beta[1]     5.3178e-17    0.261    2.040e-16      1.000     [ -0.511,   0.511]
==========================================================================

Covariance estimator: robust
"""
```

## 6 卷积神经网络

图 6.1 滑动窗口检测器示意图 [4]

![](img/bceb168784e25043b055828414392650_96_0.png)

图 6.2 卷积运算示意图 [4]

![](img/bceb168784e25043b055828414392650_96_1.png)

卷积运算。图 6.2 展示了如何使用卷积滤波器处理输入图像以生成输出特征图。

### 6.1 卷积运算

如图 6.3 所示的卷积运算与图像处理滤波器（如 Sobel 滤波器和高斯滤波器）非常相似。卷积核在图像上滑动，并将权重与每个对齐的像素进行逐元素相乘。之后，将偏置值加到输出上。

有三个超参数决定了输出特征图的空间尺寸：

-   步幅（S）是我们每次滑动滤波器的步长。当步幅为 1 时，我们每次移动滤波器一个像素。当步幅为 2（或不常见的 3 或更多，尽管这在实践中很少见）时，滤波器在滑动时每次跳跃 2 个像素。这将产生空间上更小的输出体积。
-   填充（P）：输入将根据指定的值用特定大小的边界进行填充。最常用的是零填充来填充这些位置。在神经网络框架（Caffe、TensorFlow、Pytorch、MXNet）中，这种零填充的大小是一个超参数。零填充的大小也可用于控制输出体积的空间尺寸。
-   深度（D）：输出体积的深度也是一个超参数，它对应于我们为卷积层使用的滤波器数量。

给定输入宽度为 W，滤波器宽度为 F，填充为 P，步幅为 S，则输出宽度为：(W + 2P–F)/S + 1。通常，当步幅 S=1 时，设置 P = (F – 1)/2 可确保输入体积和输出体积在空间上具有相同的大小。

对于一个 7 × 7 × 3 的输入和深度为 2 的输出，我们将有 6 个卷积核，如下所示。3 个用于第一个深度输出，另外 3 个用于第二个深度输出。每个滤波器的输出被求和以生成输出特征图。

在图 6.4 所示的示例中，滤波器 W1 的每个卷积核的输出如下：

卷积核 1 的输出 = 1
卷积核 2 的输出 = –2
卷积核 3 的输出 = 2
滤波器 W1 的输出 = 卷积核 1 的输出 + 卷积核 2 的输出 + 卷积核 3 的输出 + 偏置 = 1–2 + 2 + 0 = 1

### 6.2 池化

如今，CNN 总是利用广泛的权重共享来减少模型的自由度。池化层有助于减少计算时间，并逐步建立空间和配置不变性。对于图像理解，池化层有助于提取更多语义信息。最大池化层简单地返回卷积核操作所应用值中的最大值。下面图 6.5 中的示例说明了在给定大小为 2、步幅为 2 的卷积核时，最大池化和平均池化操作的输出。

![](img/bceb168784e25043b055828414392650_98_0.png)

图 6.4 多通道卷积运算示例 [10]

![](img/bceb168784e25043b055828414392650_98_1.png)

图 6.5 最大池化和平均池化示例 [6]

![](img/bceb168784e25043b055828414392650_99_0.png)

**图 6.6** 使用展平进行分类的 CNN 示例 [1]

### 6.3 展平

添加全连接层是一种（通常）廉价的方法，用于学习由卷积层输出所表示的高级特征的非线性组合。全连接层正在学习该空间中可能的非线性函数。

如图 6.6 所示，将图像展平为列向量使我们能够将输入图像转换为适合多层感知器的形式。展平的输出被馈送到前馈神经网络，并在每次训练迭代中应用反向传播。经过一系列的训练周期，模型能够区分图像中的主要特征和某些低级特征，并使用 Softmax 分类技术对其进行分类。

### 6.4 构建 CNN

我们将使用卷积层、最大池化层和 dropout 层构建一个小型 CNN，以预测图片中水果的类型。

我们将使用的数据集是 fruits 360 数据集。你可以从这个链接 [5] 获取数据集：

[https://www.kaggle.com/moltean/fruits](https://www.kaggle.com/moltean/fruits)

```python
import numpy as np # linear algebra
import pandas as pd # data processing, CSV file I/O (e.g. pd.read_csv)
import os

from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, Dropout, Flatten
from tensorflow.keras.layers import Conv2D, MaxPooling2D
from tensorflow.keras import optimizers
import numpy as np
import pandas as pd
from tensorflow.keras.preprocessing.image import ImageDataGenerator

import matplotlib.pyplot as plt
import matplotlib.image as mpimg
import pathlib
```

```python
train_root = pathlib.Path("D:/Programming Stuff/Teoh's Slides/book-ai-potato (docs)/fruits-360_dataset/fruits-360/Training")
test_root = pathlib.Path("D:/Programming Stuff/Teoh's Slides/book-ai-potato (docs)/fruits-360_dataset/fruits-360/Test")
```

```python
batch_size = 10
```

```python
from skimage import io
image = io.imread("D:/Programming Stuff/Teoh's Slides/book-ai-potato (docs)/fruits-360_dataset/fruits-360/Training/Apple Braeburn/101_100.jpg")
print(image.shape)
io.imshow(image)
```

(100, 100, 3)

<matplotlib.image.AxesImage at 0x1543232f070>

![](img/bceb168784e25043b055828414392650_101_0.png)

```python
Generator = ImageDataGenerator()
train_data = Generator.flow_from_directory(train_root,
    (100, 100), batch_size=batch_size)
test_data = Generator.flow_from_directory(test_root,
    (100, 100), batch_size=batch_size)
```

Found 67692 images belonging to 131 classes.
Found 22688 images belonging to 131 classes.

```python
num_classes = len([i for i in os.listdir(train_root)])
print(num_classes)
```

131

```python
model = Sequential()

model.add(Conv2D(16, (5, 5), input_shape=(100, 100,
    3), activation='relu'))
model.add(MaxPooling2D(pool_size=(2, 2), strides=2))
model.add(Dropout(0.05))

model.add(Conv2D(32, (5, 5), activation='relu'))
model.add(MaxPooling2D(pool_size=(2, 2), strides=2))
model.add(Dropout(0.05))

model.add(Conv2D(64, (5, 5),activation='relu'))
model.add(MaxPooling2D(pool_size=(2, 2), strides=2))
model.add(Dropout(0.05))

model.add(Conv2D(128, (5, 5), activation='relu'))
model.add(MaxPooling2D(pool_size=(2, 2), strides=2))
model.add(Dropout(0.05))

model.add(Flatten())

model.add(Dense(1024, activation='relu'))
model.add(Dropout(0.05))

model.add(Dense(256, activation='relu'))
model.add(Dropout(0.05))

model.add(Dense(num_classes, activation="softmax"))
```

```python
model.compile(loss=keras.losses.categorical_crossentropy, optimizer=optimizers.Adam(), metrics=['accuracy'])
model.fit(train_data, batch_size = batch_size, epochs=2)
```

```
Epoch 1/2
6770/6770 [==============================] - 160s 24ms/step - loss: 1.2582 - accuracy: 0.6622
Epoch 2/2
6770/6770 [==============================] - 129s 19ms/step - loss: 0.5038 - accuracy: 0.8606
```

```
<tensorflow.python.keras.callbacks.History at 0x154323500a0>
```

```python
score = model.evaluate(train_data)
print(score)
score = model.evaluate(test_data)
print(score)
```

```
6770/6770 [==============================] - 105s 15ms/step - loss: 0.2151 - accuracy: 0.9366
[0.21505890786647797, 0.9366099238395691]
```

```
2269/2269 [==============================] - 34s 15ms/step - loss: 0.8411 - accuracy: 0.8114
[0.8410834670066833, 0.8113980889320374]
```

### 6.5 CNN 架构

有多种网络架构被用于图像分类任务。VGG16、Inception Net (GoogLeNet) 和 ResNet 是一些比较著名的架构，如图 6.7 所示。

#### 6.5.1 VGG16

VGG16 架构在 2014 年获得了广泛关注。它通过将大尺寸卷积核滤波器（第一和第二卷积层中分别为 11 和 5）替换为多个堆叠的 3 × 3 卷积核滤波器，对其前身 AlexNet 进行了改进。

![](img/bceb168784e25043b055828414392650_103_0.png)

#### 6.5.2 InceptionNet

在密集层（位于网络末端）之前，每当我们添加一个新层时，我们面临两个主要决策：

- (1) 决定是采用池化操作还是卷积操作
- (2) 决定通过前一层输出的滤波器的大小和数量

谷歌研究人员开发了如图6.8所示的inception模块，它允许我们在一个单一的层中同时应用不同的选项。

inception模块的主要思想是并行运行多个具有不同滤波器大小（3 × 3, 5 × 5...）的操作（池化、卷积），这样我们就不必面临任何权衡取舍。

#### 6.5.3 ResNet

研究人员曾认为增加更多的层会提高模型的准确性。但这存在两个问题：

- (1) 梯度消失问题——通过批归一化等正则化方法得到了一定程度的解决。随着网络加深，梯度变得越来越小，使得训练深层网络变得更加困难。
- (2) 作者观察到，增加更多的层并没有提高准确性。而且，这也不是过拟合，因为训练误差也在增加。

因此，他们开发了如图6.9所示的残差连接。残差连接的基本直觉是，在每个卷积层，网络学习数据的一些特征F(x)，并将剩余的误差进一步传递到网络中。因此，我们可以说卷积层的输出误差是H(x) = F(x) -x。

这个解决方案也有助于缓解梯度消失问题，因为梯度可以通过残差连接流动。

### 6.6 微调

神经网络通常用随机权重初始化。这些权重在经过一系列epoch的训练后会收敛到某些值，使我们能够正确地对输入图像进行分类。然而，我们不是随机初始化，而是可以将这些权重初始化为已经能够很好地对不同数据集进行分类的值。

迁移学习是训练一个已经在某个任务上表现良好的网络，使其执行不同任务的过程。微调是迁移学习的一个例子，我们使用另一个在更大数据集上训练的网络来初始化，并简单地训练它进行分类。在微调中，我们可以保留早期层的权重，因为观察到早期层包含更通用的特征、边缘和颜色块，并且对许多视觉任务更为常见。因此，我们只需微调那些更特定于类别细节的后期层。

通过迁移学习，与从头开始训练网络相比，我们不需要那么大的数据集。我们可以将所需的图像数量从数十万甚至数百万减少到只有几千张。在重新训练过程中，训练时间也加快了，因为由于初始化，训练变得容易得多。

在下面的练习中，我们将微调一个在imagenet（超过1400万张图像，包含1000个类别）上预训练的ResNet50，用于相同的水果分类任务。为了加快训练过程，我们将冻结ResNet，只训练最后一个线性层。

```python
from tensorflow.keras.applications.resnet import ResNet50
resnet_model = ResNet50(include_top=False, weights='imagenet', input_shape=(100,100,3))
resnet_model.trainable = False

from tensorflow.keras.layers import Conv2D, MaxPooling2D, Flatten, Dense, Dropout, InputLayer, GlobalAveragePooling2D
from tensorflow.keras.models import Sequential
from tensorflow.keras import optimizers
model = Sequential()
model.add(resnet_model)
model.add(GlobalAveragePooling2D())
model.add(Dense(num_classes, activation='softmax'))
model.compile(loss=keras.losses.categorical_crossentropy, optimizer=optimizers.Adam(), metrics=['accuracy'])
```

```python
model.summary()
```

```
Model: "sequential_1"
_________________________________________________________________
Layer (type)                Output Shape              Param #   
=================================================================
resnet50 (Model)            (None, 4, 4, 2048)        23587712  
_________________________________________________________________
global_average_pooling2d_1  (None, 2048)              0         
________________________________________________________________
dense_1 (Dense)             (None, 131)               268419    
=================================================================
Total params: 23,856,131
Trainable params: 268,419
Non-trainable params: 23,587,712
_________________________________________________________________
```

```python
model.fit(train_data, epochs=1)
```

```
6770/6770 [==============================] - 388s 57ms/step - loss: 0.1312 - accuracy: 0.9728

<tensorflow.python.keras.callbacks.History at 0x15420d63490>
```

```python
score = model.evaluate(train_data)
print(score)
score = model.evaluate(test_data)
print(score)
```

```
6770/6770 [==============================] - 387s 57ms/step - loss: 0.0214 - accuracy: 0.9927
[0.021364932879805565, 0.9926578998565674]
2269/2269 [==============================] - 132s 58ms/step - loss: 0.3093 - accuracy: 0.9347
[0.3093399107456207, 0.9346791505813599]
```

### 6.7 使用CNN的其他任务

除了图像分类，CNN还用于许多其他任务。

#### 6.7.1 目标检测

分类任务只告诉我们图像中有什么，而不告诉我们物体在哪里。目标检测是在图像中定位物体的任务。CNN，如ResNets，通常用作目标检测网络的特征提取器。图6.10展示了一个目标检测任务的示例。

#### 6.7.2 语义分割

使用全卷积网络，我们可以生成输出图，告诉我们每个像素属于哪个类别。如图6.11所示，这个任务被称为语义分割。

## 练习

我们将使用这个数据集[2]：
https://www.kaggle.com/datasets/gauravduttakiit/ants-bees
这个数据集包含膜翅目物种，即蚂蚁和蜜蜂。

在这个练习中，尝试开发一个卷积神经网络来对这两个物种进行分类。
在这里，你可以将所学知识付诸实践。尝试：

- 使用keras中的ImageDataGenerator准备和加载数据。
- 构建你自己的卷积神经网络并从头开始训练它。
- 微调一个预训练的CNN来完成此任务。
- 通过尝试不同的参数（如学习率）来提高网络的性能。

```python
import matplotlib.pyplot as plt
import os
import cv2

ants_folder = "hymenoptera_data/train/ants"
ants_sample = os.path.join(ants_folder, os.listdir(ants_folder)[0])
ants_image = cv2.cvtColor(cv2.imread(ants_sample), cv2.COLOR_BGR2RGB)
fig, axs = plt.subplots(1, 2, figsize = (20,10))
axs[0].imshow(ants_image)
axs[0].set_title("Ants")

bees_folder = "hymenoptera_data/train/bees"
bees_sample = os.path.join(bees_folder, os.listdir(bees_folder)[0])
bees_image = cv2.cvtColor(cv2.imread(bees_sample), cv2.COLOR_BGR2RGB)
axs[1].imshow(bees_image)
axs[1].set_title("Bees")
plt.show()
```

## 参考文献

1. Bansal S (2020) Convolutional neural networks explained. https://medium.datadriveninvestor.com/convolutional-neural-networks-explained-7fafea4de9c9
2. Dutta G (2021) Ants and bees. https://www.kaggle.com/datasets/gauravduttakiit/ants-bees
3. He K, Zhang X, Ren S, Sun J (2015) Deep residual learning for image recognition. CoRR abs/1512.03385. http://arxiv.org/abs/1512.03385. 1512.03385
4. Li M (2017) Cs 898: Deep learning and its applications. https://cs.uwaterloo.ca/~mli/Deep-Learning-2017-Lecture5CNN.ppt
5. Moltean (2021) Fruits 360. In: Kaggle. https://www.kaggle.com/moltean/fruits. Accessed 27 Apr 2023
6. Potrimba P (2023) What is a convolutional neural network? https://blog.roboflow.com/what-is-a-convolutional-neural-network/
7. Simonyan K, Zisserman A (2015) Very deep convolutional networks for large-scale image recognition. In: Bengio Y, LeCun Y (eds) 3rd international conference on learning representations, ICLR 2015, San Diego, CA, USA, May 7–9, 2015, Conference Track Proceedings
8. Szegedy C, Liu W, Jia Y, Sermanet P, Reed SE, Anguelov D, Erhan D, Vanhoucke V, Rabinovich A (2014) Going deeper with convolutions. CoRR abs/1409.4842. http://arxiv.org/abs/1409.4842. 1409.4842
9. University S (2017) Cs231n: Deep learning for computer vision. http://cs231n.stanford.edu/slides/2017/cs231n_2017_lecture11.pdf
10. University S (2020) CS231n convolutional neural networks for visual recognition. https://cs231n.github.io/convolutional-networks/

# 第7章
文本挖掘

**学习成果：**

- 将文本数据表示为结构化且易于机器学习和文本挖掘处理的格式。
- 对文本数据执行句子分类任务。
- 识别用于句子分类的重要关键词。

文本挖掘结合了机器学习和自然语言处理（NLP），从非结构化文本文档中提取意义。文本挖掘是推动业务分析师如何将50,000条酒店客户评论转化为具体建议、劳动力分析师如何提高生产力并降低员工流失率，以及公司如何使用聊天机器人实现流程自动化的驱动力。

该领域一个非常流行且当前的策略是向量化词频和逆文档频率（TF-IDF）表示。事实上，谷歌搜索引擎在搜索一个词时也使用了这种技术。它基于无监督学习技术。TF-IDF将你的文档文本转换为词袋，然后为每个词分配一个权重项。在本章中，我们将讨论如何使用文本挖掘技术从文本分类中获得有意义的结果。

## 7.1 准备数据

```python
import pandas as pd

#this assumes one json item per line in json file
df=pd.read_json("TFIDF_news.json", lines=True)
```

```python
df.dtypes
```

```
short_description                     object
headline                              object
date                          datetime64[ns]
link                                  object
authors                               object
category                              object
dtype: object
```

```python
#number of rows (datapoints)
len(df)
```

```
124989
```

```python
# Take sample of 3 to view the data
df.sample(3)
```

```
        short_description 
100659  The hardest battles are not fault in the stree...
74559   Mizzou seems to have catalyzed years of tensio...
48985                   But also hilariously difficult.

        headline       date 
100659  American Sniper Dials in on the Reality of War 2015-01-23
74559   Campus Racism Protests Didn't Come Out Of Nowh... 2015-11-16
48985   These People Took On Puerto Rican Slang And It... 2016-09-02

        link 
100659  https://www.huffingtonpost.com/entry/american-...
74559   https://www.huffingtonpost.com/entry/campus-ra...
48985   https://www.huffingtonpost.com/entry/these-peo...

        authors       category
100659  Zachary Bell, ContributorUnited States Marine ...  ENTERTAINMENT
74559   Tyler Kingkade, Lilly Workneh, and Ryan Grenoble       COLLEGE
48985                              Carolina Moreno       LATINO VOICES
```

查看日期范围，文章介于2014年7月至2018年7月之间。

```python
df.date.hist(figsize=(12,6),color='#86bf91',)
```

```
<matplotlib.axes._subplots.AxesSubplot at 0x1a695a80508>
```

![](img/bceb168784e25043b055828414392650_113_0.png)

在开始之前，我们需要分析标签的分布。查看数据，总共有31个类别。

```python
len(set(df['category'].values))
```

```
31
```

大多数文章与政治相关。与教育相关的文章数量最少。

```python
import matplotlib
import numpy as np
cmap = matplotlib.cm.get_cmap('Spectral')
rgba = [cmap(i) for i in np.linspace(0,1,len(set(df['category'].values)))]
df['category'].value_counts().plot(kind='bar',color=rgba)
```

```
<matplotlib.axes._subplots.AxesSubplot at 0x1a6942753c8>
```

![](img/bceb168784e25043b055828414392650_114_0.png)

## 7.2 用于分类的文本

在我们的示例中，我们将仅使用标题来预测类别。此外，为简单起见，我们将仅使用2个类别。我们将使用数据集中的CRIME和COMEDY类别。

```python
df_orig=df.copy()
df = df_orig[df_orig['category'].isin(['CRIME','COMEDY'])]
print(df.shape)
df.head()
df = df.loc[:, ['headline','category']]
df['category'].value_counts().plot(kind='bar',color = ['r','b'])
```

```
(6864, 6)
```

```
<matplotlib.axes._subplots.AxesSubplot at 0x1a695c76388>
```

![](img/bceb168784e25043b055828414392650_115_0.png)

## 7.3 向量化

文本向量化是将文本转换为数值表示的过程。一些更常用的文本向量化技术包括：

- 二元词频
- 词袋（BoW）词频
- （L1）归一化词频
- （L2）归一化TF-IDF
- Word2Vec

**二元词频**
二元词频捕获文档中词项的存在（1）或不存在（0）。对于这一部分，在TfidfVectorizer下，我们将binary参数设置为true，以便它只显示存在或不存在。

**词袋（BoW）词频**
词袋（BoW）词频捕获文档中词项的频率。在TfidfVectorizer下，我们将binary参数设置为false，以便它显示词项的实际频率，并将norm参数设置为none。

以下代码是词袋词频的一个示例：

```python
from sklearn.feature_extraction.text import CountVectorizer

sample_doc = ["Hello I am a boy", "Hello I am a student", "My name is Jill"]
cv=CountVectorizer(max_df=0.85)
word_count_vector=cv.fit_transform(sample_doc)
word_count_vector_arr = word_count_vector.toarray()
pd.DataFrame(word_count_vector_arr,columns=sorted(cv.vocabulary_, key=cv.vocabulary_.get))
```

| am | boy | hello | is | jill | my | name | student |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 |
| 0 | 0 | 0 | 1 | 1 | 1 | 1 | 0 |

一个重要的注意事项是词汇表被放置在一个字典中，而Python字典是无序的。请注意，以下代码中的标题与第一个示例不同。

```python
## Wrong example
pd.DataFrame(word_count_vector_arr,columns=cv.vocabulary_)
```

| hello | am | boy | student | my | name | is | jill |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 |
| 0 | 0 | 0 | 1 | 1 | 1 | 1 | 0 |

这是由于Python中的字典造成的。见下文：

```python
cv.vocabulary_
```

```
{'hello': 2,
 'am': 0,
 'boy': 1,
 'student': 7,
 'my': 5,
 'name': 6,
 'is': 3,
 'jill': 4}
```

让我们继续看我们的代码示例。现在，让我们看看我们词汇表中的10个词。我们还移除了出现在95%文档中的词。在文本分析中，这样的词（停用词）没有意义。理解移除停用词的一个直观方法是，在一个句子中，许多词的存在是由于语法规则，它们不增加额外的内容或含义。忽略这些词将使我们能够提炼出文档和句子的关键精髓。很好，通过设置maxdf=0.95移除停用词后，我们的关键词大多与犯罪和喜剧相关。

```python
from sklearn.feature_extraction.text import CountVectorizer
docs=df['headline'].tolist()
# create a vocabulary of words,
# ignore words that appear in 85% of documents,
# eliminate stop words
cv=CountVectorizer(max_df=0.95)
word_count_vector=cv.fit_transform(docs)
list(cv.vocabulary_.keys())[:10]
```

```
['there',
 'were',
 'mass',
 'shootings',
 'in',
 'texas',
 'last',
 'week',
 'but',
 'only']
```

我们也可以使用之前学到的机器学习模型来对我们的标题进行分类！请看下面的代码：

```python
from sklearn.feature_extraction.text import TfidfTransformer
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import confusion_matrix
df['category_is_crime'] = df['category']=='CRIME'
X_train, X_test, y_train, y_test = train_test_split(word_count_vector, df['category_is_crime'], test_size=0.2, random_state=42)
```

哇，我们在分类标题方面达到了95.19%的准确率。这对我们的机器来说是一个了不起的成就！

```python
model1 = LogisticRegression()
model1.fit(X_train, y_train)

y_pred = model1.predict(X_test)
cm=confusion_matrix(y_test, y_pred)
print(cm)
acc=(cm[0,0]+cm[1,1])/sum(sum(cm))
print('Accuracy of a simple linear model with TFIDF is .... {:.2f}%'.format(acc*100))
```

```
[[766  26]
 [ 40 541]]
Accuracy of a simple linear model with TF-IDF is .... 95.19%
```

## 7.4 TF-IDF

```python
tfidf_transformer=TfidfTransformer(smooth_idf=True, use_idf=True)
tfidf_x_train = tfidf_transformer.fit_transform(X_train)
model1 = LogisticRegression()
model1.fit(tfidf_x_train, y_train)
tfidf_x_test = tfidf_transformer.transform(X_test)
y_pred = model1.predict(tfidf_x_test)
cm=confusion_matrix(y_test, y_pred)
print(cm)
acc=(cm[0,0]+cm[1,1])/sum(sum(cm))
print('Accuracy of a simple linear model with TFIDF is .... {:.2f}%'.format(acc*100))
```

```
[[777  15]
 [ 57 524]]
Accuracy of a simple linear model with TF-IDF is .... 94.76%
```

除了文本分类，我们还可以使用TF-IDF来发现“重要”的关键词。这里有几个例子，展示了每个单独词项的重要性

### 使用TF-IDF提取重要关键词
print(df.iloc[1].headline)
vector = cv.transform([df.iloc[1].headline])
tfidf_vector = tfidf_transformer.transform(vector)
coo_matrix = tfidf_vector.tocoo()
tuples = zip(coo_matrix.col, coo_matrix.data)
sorted_tuple = sorted(tuples, key=lambda x: (x[1], x[0]), reverse=True)
[(cv.get_feature_names()[i[0]],i[1]) for i in sorted_tuple]

Rachel Dolezal面临福利欺诈重罪指控

[('welfare', 0.413332601468908),
 ('felony', 0.413332601468908),
 ('dolezal', 0.413332601468908),
 ('rachel', 0.3885287853920158),
 ('fraud', 0.3599880238280249),
 ('faces', 0.3103803916742406),
 ('charges', 0.2954500640160872),
 ('for', 0.15262948420298186)]

### 使用TF-IDF提取重要关键词
print(df.iloc[5].headline)
vector = cv.transform([df.iloc[5].headline])
tfidf_vector = tfidf_transformer.transform(vector)
coo_matrix = tfidf_vector.tocoo()
tuples = zip(coo_matrix.col, coo_matrix.data)
sorted_tuple = sorted(tuples, key=lambda x: (x[1], x[0]), reverse=True)
[(cv.get_feature_names()[i[0]],i[1]) for i in sorted_tuple]

男子在麦当劳对穆斯林学生亮出刀和电击枪后面临指控

[('stun', 0.37604716794652987),
 ('pulling', 0.3658447343442784),
 ('knife', 0.32581708572483403),
 ('mcdonald', 0.32215742177499496),
 ('students', 0.30480662832662847),
 ('faces', 0.2922589939460096),
 ('muslim', 0.28707744879148683),
 ('charges', 0.27820036570239326),
 ('gun', 0.24718607863715278),
 ('at', 0.17925932409191916),
 ('after', 0.17428789091260877),
 ('man', 0.17199120825269787),
 ('on', 0.15323370190782204)]

comedy_1 = df[~df['category_is_crime']].iloc[0].headline
print(comedy_1)

特朗普新款"MAGA"主题泳装在推特上遇冷

### 使用TF-IDF提取重要关键词
vector = cv.transform([comedy_1])
tfidf_vector = tfidf_transformer.transform(vector)
coo_matrix = tfidf_vector.tocoo()
tuples = zip(coo_matrix.col, coo_matrix.data)
sorted_tuple = sorted(tuples, key=lambda x: (x[1], x[0]), reverse=True)
[(cv.get_feature_names()[i[0]], i[1]) for i in sorted_tuple]

[('swimwear', 0.4735563110982704),
 ('sinks', 0.4735563110982704),
 ('maga', 0.4735563110982704),
 ('themed', 0.37841071080711314),
 ('twitter', 0.2770106227768904),
 ('new', 0.22822300865931006),
 ('on', 0.17796879475963143),
 ('trump', 0.15344404805174222)]

## 7.5 网页抓取

BeautifulSoup4包用于向各种网站发送请求并返回其HTML页面。然后，你可以搜索并提取相关的文本信息以进行分析。

```
import requests
from bs4 import BeautifulSoup

page = requests.get("http://www.facebook.com")
soup = BeautifulSoup(page.content, "html.parser")

print(soup)
```

## 7.6 分词

分词用于将较大的文本块分解为称为标记的较小块。这使我们能够为这些较小的构建块分配含义，这些构建块可以在各种文档中重复使用。

```
from nltk.tokenize import TweetTokenizer
tknzr = TweetTokenizer()
s0 = "This is a cooool #dummysmiley: :-) :-P <3 and some arrows < > -> <--"
print(tknzr.tokenize(s0))
```

```
['This', 'is', 'a', 'cooool', '#dummysmiley', ':', ':-)', ':-P', '<3', 'and', 'some', 'arrows', '<', '>', '->', '<--']
```

## 7.7 词性标注

词性标注用于为每个单词分配一个相应的词性标签，该标签描述了该单词在句子中的使用方式。这包括名词、动词、形容词、副词等。我们可以使用平均感知器标注器为我们的标记分配相应的词性标签。

```
import nltk
nltk.download('averaged_perceptron_tagger')
nltk.download("tagsets")
from nltk.tokenize import TweetTokenizer
tknzr = TweetTokenizer()
s0 = "This is a cooool #dummysmiley: :-) :-P <3 and <3 some arrows < > -> <--"
tokens=tknzr.tokenize(s0)
tagged = nltk.pos_tag(tokens)
print(tagged)
```

```
[('This', 'DT'), ('is', 'VBZ'), ('a', 'DT'), ('cooool', 'JJ'), ('#dummysmiley', 'NN'), (':', ':'), (':-)', 'JJ'), (':-P', 'JJ'), ('<3', 'NN'), ('and', 'CC'), ('<3', 'NN'), ('some', 'DT'), ('arrows', 'NNS'), ('<', 'VBP'), ('>', 'JJ'), ('->', 'CD'), ('<--', 'JJ')]
```

## 7.8 词干提取与词形还原

词干提取通过移除常见的后缀，试图将单词转换回其词根形式。例如，marketing、markets、marketed和marketer这四个单词，其词根都是market。因此，词干提取用于将它们全部转换为market。

```
from nltk.stem import PorterStemmer

ps = PorterStemmer()

sample_words = ["marketing", "markets", "marketed", "marketer"]

print(sample_words)

for each in sample_words:
    print("{:s} -> {:s}".format(each, ps.stem(each)))
```

```
['marketing', 'markets', 'marketed', 'marketer']
marketing -> market
markets -> market
marketed -> market
marketer -> market
```

然而，这并不总是效果良好。例如，busy和business这样的词最终会映射到busi，但它们具有完全不同的含义。另一方面，词形还原通过将单词转换为其有意义的基本形式（也称为词元）来正确处理此问题。它需要使用词汇表和对所用单词的形态分析。

```
from nltk.stem import WordNetLemmatizer
import nltk
nltk.download('wordnet')
wnl = WordNetLemmatizer()

print(wnl.lemmatize("beaten"))
print(wnl.lemmatize("beaten", "v"))
print(wnl.lemmatize("women", "n"))
print(wnl.lemmatize("happiest", "a"))
```

```
beaten
beat
woman
happy
```

## 练习

我们将使用此数据集[1]：
https://www.kaggle.com/datasets/team-ai/spam-text-message-classification
此数据集包含标记为垃圾邮件或非垃圾邮件（分别标记为spam和ham）的短信文本消息。
在此练习中，尝试开发一个文本分类模型来对两种类型的文本进行分类。
在这里，你可以将所学知识付诸实践。尝试：

- 分析标签分布。
- 使用本章涵盖的各种文本向量化器与各种分类模型进行实验。

```
import pandas as pd
df = pd.read_csv('SPAM text message 20170820 - Data.csv')
df["Spam"] = df["Category"] == "spam"
df.drop("Category", axis=1, inplace=True)
df.head()
```

| Message | Spam |
|---|---|
| 0 Go until jurong point, crazy.. Available only ... | False |
| 1 Ok lar... Joking wif u oni... | False |
| 2 Free entry in 2 a wkly comp to win FA Cup fina... | True |
| 3 U dun say so early hor... U c already then say... | False |
| 4 Nah I don't think he goes to usf, he lives aro... | False |

## 参考文献

1. AI T (2017) Spam text message classification. https://www.kaggle.com/datasets/team-ai/spam-text-message-classification

# 第8章
聊天机器人、语音与自然语言处理

## 学习成果

- 探索Python中的语音转文本功能。
- 为聊天机器人以结构化且易于使用的格式表示文本数据。
- 熟悉编码器-解码器架构。
- 开发一个聊天机器人来回答问题。

在本章中，我们将探索Python的语音转文本功能，然后我们将使用Keras函数式API组装一个序列到序列的长短期记忆（LSTM）模型，以创建一个示例聊天机器人，该机器人将回答向其提出的问题。你可以尝试将两个程序集成在一起。但是，请注意，我们提供的代码并未集成这两个组件。

聊天机器人本身已成为应用程序。你可以选择领域或流，并收集有关各种问题的数据。我们可以为电子商务网站或学校网站构建一个聊天机器人，家长可以在那里获取有关学校的信息。

像Allo这样的消息平台已经实现了聊天机器人服务来吸引用户。著名的https://assistant.google.com/Google Assistant、https://www.apple.com/in/siri/Siri、https://www.microsoft.com/en-in/windows/cortanaCortana和https://www.alexa.com/Alexa都是使用类似的模型构建的。

那么，让我们开始构建我们的聊天机器人。

## 8.1 语音转文本

```
#pip install SpeechRecognition
#pip install pipwin
```

## 8.2 为聊天机器人准备数据

### 8.2.1 下载数据

我们将使用的数据集来自此链接[1]：
https://github.com/shubham0204/Dataset_Archives/blob/master/chatbot_nlp.zip?raw=true
该数据集包含基于多个主题（如食物、历史、人工智能等）的问答对。
首先，我们需要下载数据集并解压文件。应该会有一个名为 `chatbot_nlp` 的文件夹，其中包含我们将要使用的数据。

### 8.2.2 从文件中读取数据

我们将导入 TensorFlow 和我们喜爱的 Keras。同时，我们导入其他有助于定义模型层的模块。
我们解析每个 `.yaml` 文件：

- 如果答案包含两个或多个句子，则将它们连接起来。
- 移除解析数据时产生的不需要的数据类型。
- 为所有答案添加 `<START>` 和 `<END>` 标记。
- 创建一个分词器，并将整个词汇表（问题 + 答案）加载到其中。

```python
from tensorflow.keras import preprocessing, utils
import os
import yaml

dir_path = 'chatbot_nlp/data'
files_list = os.listdir(dir_path + os.sep)

questions = list()
answers = list()

for filepath in files_list:
    stream = open(dir_path + os.sep + filepath, 'rb')
    docs = yaml.safe_load(stream)
    conversations = docs['conversations']

    for con in conversations:
        if len(con) > 2:
            questions.append(con[0])
            replies = con[1:]
            ans = ''
            for rep in replies:
                ans += ' ' + rep
            answers.append(ans)
        elif len(con) > 1:
            questions.append(con[0])
            answers.append(con[1])

answers_with_tags = list()
for i in range(len(answers)):
    if type(answers[i]) == str:
        answers_with_tags.append(answers[i])
    else:
        questions.pop(i)

answers = list()
for i in range(len(answers_with_tags)):
    answers.append('<START> ' + answers_with_tags[i] + ' <END>')

tokenizer = preprocessing.text.Tokenizer()
tokenizer.fit_on_texts(questions + answers)
VOCAB_SIZE = len(tokenizer.word_index) + 1
print('VOCAB SIZE : {}'.format(VOCAB_SIZE))
```

VOCAB SIZE : 1894

### 8.2.3 为 Seq2Seq 模型准备数据

我们的模型需要三个数组，即 `encoder_input_data`、`decoder_input_data` 和 `decoder_output_data`。
对于 `encoder_input_data`：

- 对问题进行分词。将它们填充到最大长度。

对于 `decoder_input_data`：

- 对答案进行分词。将它们填充到最大长度。

对于 `decoder_output_data`：

- 对答案进行分词。从所有分词后的答案中移除第一个元素。这是我们之前添加的 `<START>` 元素。

```python
from gensim.models import Word2Vec
import re

vocab = []
for word in tokenizer.word_index:
    vocab.append(word)

def tokenize(sentences):
    tokens_list = []
    vocabulary = []
    for sentence in sentences:
        sentence = sentence.lower()
        sentence = re.sub('[^a-zA-Z]', ' ', sentence)
        tokens = sentence.split()
        vocabulary += tokens
        tokens_list.append(tokens)
    return tokens_list, vocabulary

# encoder_input_data
tokenized_questions = tokenizer.texts_to_sequences(questions)
maxlen_questions = max([len(x) for x in tokenized_questions])
padded_questions = preprocessing.sequence.pad_sequences(tokenized_questions, maxlen=maxlen_questions, padding='post')
encoder_input_data = np.array(padded_questions)
print(encoder_input_data.shape, maxlen_questions)

# decoder_input_data
tokenized_answers = tokenizer.texts_to_sequences(answers)
maxlen_answers = max([len(x) for x in tokenized_answers])
padded_answers = preprocessing.sequence.pad_sequences(tokenized_answers, maxlen=maxlen_answers, padding='post')
decoder_input_data = np.array(padded_answers)
print(decoder_input_data.shape, maxlen_answers)

# decoder_output_data
tokenized_answers = tokenizer.texts_to_sequences(answers)
for i in range(len(tokenized_answers)):
    tokenized_answers[i] = tokenized_answers[i][1:]
padded_answers = preprocessing.sequence.pad_sequences(tokenized_answers, maxlen=maxlen_answers, padding='post')
onehot_answers = utils.to_categorical(padded_answers, VOCAB_SIZE)
decoder_output_data = np.array(onehot_answers)
print(decoder_output_data.shape)
```

```
(564, 22) 22
(564, 74) 74
(564, 74, 1894)
```

```
tokenized_questions[0], tokenized_questions[1]
```

```
([10, 7, 269], [10, 7, 269])
```

```
padded_questions[0].shape
```

```
(22,)
```

## 8.3 定义编码器-解码器模型

该模型将包含嵌入层、LSTM 层和全连接层。基本配置如图 8.1 所示：

- 2 个输入层：一个用于 `encoder_input_data`，另一个用于 `decoder_input_data`。
- 嵌入层：用于将分词向量转换为固定大小的稠密向量。（注意：不要忘记这里的 `mask_zero=True` 参数。）
- LSTM 层：提供对长短期记忆单元的访问。

工作原理：

1. `encoder_input_data` 进入嵌入层（`encoder_embedding`）。
2. 嵌入层的输出进入 LSTM 单元，产生 2 个状态向量（h 和 c，即 `encoder_states`）。
3. 这些状态被设置到解码器的 LSTM 单元中。
4. `decoder_input_data` 通过嵌入层输入。
5. 嵌入向量进入 LSTM 单元（该单元已具有状态）以生成序列。

```python
encoder_inputs = tf.keras.layers.Input(shape=(maxlen_questions,))
encoder_embedding = tf.keras.layers.Embedding(VOCAB_SIZE, 200, mask_zero=True)(encoder_inputs)
encoder_outputs, state_h, state_c = tf.keras.layers.LSTM(200, return_state=True)(encoder_embedding)
encoder_states = [state_h, state_c]

decoder_inputs = tf.keras.layers.Input(shape=(maxlen_answers,))
decoder_embedding = tf.keras.layers.Embedding(VOCAB_SIZE, 200, mask_zero=True)(decoder_inputs)
decoder_lstm = tf.keras.layers.LSTM(200, return_state=True, return_sequences=True)
decoder_outputs, _, _ = decoder_lstm(decoder_embedding, initial_state=encoder_states)
decoder_dense = tf.keras.layers.Dense(VOCAB_SIZE, activation=tf.keras.activations.softmax)
output = decoder_dense(decoder_outputs)

model = tf.keras.models.Model([encoder_inputs, decoder_inputs], output)
```

## 8.4 训练模型

我们使用 RMSprop 优化器和 categorical_crossentropy 损失函数对模型进行多个 epoch 的训练。

```python
model.compile(optimizer=tf.keras.optimizers.RMSprop(),
    loss='categorical_crossentropy')

model.summary()
```

```
Model: "model"
__________________________________________________________________________________________________
Layer (type)                    Output Shape         Param #     Connected to
==================================================================================================
input_1 (InputLayer)            [(None, 22)]         0
__________________________________________________________________________________________________
input_2 (InputLayer)            [(None, 74)]         0
__________________________________________________________________________________________________
embedding (Embedding)           (None, 22, 200)      378800      input_1[0][0]
__________________________________________________________________________________________________
embedding_1 (Embedding)         (None, 74, 200)      378800      input_2[0][0]
__________________________________________________________________________________________________
lstm (LSTM)                     [(None, 200), (None, 320800      embedding[0][0]
__________________________________________________________________________________________________
lstm_1 (LSTM)                   [(None, 74, 200), (N 320800      embedding_1[0][0]
                                                lstm[0][1]
                                                lstm[0][2]
__________________________________________________________________________________________________
dense (Dense)                   (None, 74, 1894)     380694      lstm_1[0][0]
==================================================================================================
Total params: 1,779,894
Trainable params: 1,779,894
Non-trainable params: 0
__________________________________________________________________________________________________
```

```python
model.fit([encoder_input_data , decoder_input_data],
    decoder_output_data, batch_size=50, epochs=150,
    verbose=0 )
model.save( 'model.h5' )
```

```python
output = model.predict([encoder_input_data[0,np.
    newaxis], decoder_input_data[0,np.newaxis]])
```

```python
output[0][0]
```

```
array([4.5021617e-10, 2.7967335e-06, 2.6644248e-08, ..., 7.4593916e-12,
       6.7842798e-08, 1.0224695e-08], dtype=float32)
```

```python
np.argmax(output[0][0])
```

```
132
```

```python
import pandas as pd
```

```python
tokenizer_dict = { tokenizer.word_index[i]:i for i in
    tokenizer.word_index}
pd.DataFrame.from_dict(tokenizer_dict, orient='index'
    ).tail(15)
```

| 0 | |
|---|---|
| 1879 | par |
| 1880 | dont |
| 1881 | richard |
| 1882 | nixon |
| 1883 | 1963 |
| 1884 | soviet |
| 1885 | union |
| 1886 | sputnik |
| 1887 | gyroscope |
| 1888 | edwin |
| 1889 | andromeda |
| 1890 | kingdom |
| 1891 | britain |
| 1892 | europe |
| 1893 | echolocation |

```python
tokenizer_dict[np.argmax(output[0][1])]
```

```
'intelligence'
```

```python
tokenizer_dict[np.argmax(output[0][2])]
```

```
'is'
```

```python
output = model.predict([encoder_input_data[0,np.newaxis], decoder_input_data[0,np.newaxis]])
sampled_word_indexes = np.argmax(output[0],1)
sentence = ""
maxlen_answers = 74
for sampled_word_index in sampled_word_indexes:
    sampled_word = None
    sampled_word = tokenizer_dict[sampled_word_index]
    if sampled_word == 'end' or len(sentence.split()) > maxlen_answers:
        break
    sentence += ' {}'.format( sampled_word )
sentence
```

```
' artificial intelligence is the branch of engineering and science devoted to constructing machines that think'
```

```python
def print_train_result(index):
    print(f"Question is : {questions[index]}")
    print(f"Answer is : {answers[index]}")
    output = model.predict([encoder_input_data[index,np.newaxis], decoder_input_data[index,np.newaxis]])
    sampled_word_indexes = np.argmax(output[0],1)
    sentence = ""
    maxlen_answers = 74
    for sampled_word_index in sampled_word_indexes:
        sampled_word = None
        sampled_word = tokenizer_dict[sampled_word_index]
        if sampled_word == 'end' or len(sentence.split()) > maxlen_answers:
            break
        sentence += ' {}'.format( sampled_word )
    print(f"Model prediction: {sentence}")
```

```python
print_train_result(4)
```

```
Question is : Are you sentient?
Answer is : <START> Even though I'm a construct I do have a subjective experience of the universe, as simplistic as it may be. <END>
Model prediction: even though i'm a construct i do have a subjective experience of the universe as simplistic as it may be
```

```python
print_train_result(55)
```

```
Question is : What is a motormouth
Answer is : <START> A ratchet-jaw. <END>
Model prediction: a ratchet jaw
```

```python
print_train_result(32)
```

```
Question is : Bend over
Answer is : <START> That's personal! <END>
Model prediction: that's personal
```

## 8.5 定义推理模型

我们创建用于预测答案的推理模型。

**编码器推理模型** 以问题作为输入，输出 LSTM 状态（h 和 c）。

**解码器推理模型** 接受两个输入，一个是 LSTM 状态（编码器模型的输出），另一个是答案输入序列（不包含 `<start>` 标签的序列）。它将输出我们输入到编码器模型的问题的答案及其状态值。

```python
def make_inference_models():
    encoder_model = tf.keras.models.Model(encoder_inputs, encoder_states)
    decoder_state_input_h = tf.keras.layers.Input(shape=(200,))
    decoder_state_input_c = tf.keras.layers.Input(shape=(200,))
    decoder_states_inputs = [decoder_state_input_h, decoder_state_input_c]

    decoder_outputs, state_h, state_c = decoder_lstm(
        decoder_embedding, initial_state=decoder_states_inputs)
    decoder_states = [state_h, state_c]
    decoder_outputs = decoder_dense(decoder_outputs)
    decoder_model = tf.keras.models.Model(
        [decoder_inputs] + decoder_states_inputs,
        [decoder_outputs] + decoder_states)

    return encoder_model, decoder_model
```

## 8.6 与我们的聊天机器人对话

首先，我们定义一个方法 `str_to_tokens`，将 `str` 类型的问题转换为带填充的整数 token。

```python
def str_to_tokens(sentence: str):
    words = sentence.lower().split()
    tokens_list = list()
    for word in words:
        tokens_list.append(tokenizer.word_index[word])
    return preprocessing.sequence.pad_sequences([tokens_list], maxlen=maxlen_questions, padding='post')
```

1.  首先，我们输入一个问题，并使用 `enc_model` 预测状态值。
2.  我们将状态值设置到解码器的 LSTM 中。
3.  然后，我们生成一个包含 `<start>` 元素的序列。
4.  我们将此序列输入到 `dec_model` 中。
5.  我们用 `dec_model` 预测的元素替换 `<start>` 元素，并更新状态值。
6.  我们迭代执行上述步骤，直到遇到 `<end>` 标签或达到最大答案长度。

```python
enc_model, dec_model = make_inference_models()

states_values = enc_model.predict(str_to_tokens(input('Enter question : ')))

empty_target_seq = np.zeros( ( 1 , 1 ) )
empty_target_seq[0, 0] = tokenizer.word_index['start']
stop_condition = False
decoded_translation = ''
while not stop_condition :
    dec_outputs , h , c = dec_model.predict([ empty_target_seq ] + states_values )
    sampled_word_index = np.argmax( dec_outputs[0, -1, :] )
    sampled_word = None
    for word , index in tokenizer.word_index.items() :
        if sampled_word_index == index :
            sampled_word = word
            if sampled_word == 'end' or len(decoded_translation.split()) > maxlen_answers:
                stop_condition = True
                break
            decoded_translation += ' {}'.format( word )

    empty_target_seq = np.zeros( ( 1 , 1 ) )
    empty_target_seq[ 0 , 0 ] = sampled_word_index
    states_values = [ h , c ]

print( decoded_translation )
```

```
Enter question : what is capitalism

> the economic system in which all or most of the means of production and distribution as land factories railroads etc are privately owned and operated for profit originally under fully competitive conditions
```

现在，我们有了一个在我们数据上训练过的聊天机器人的工作演示。这个例子是聊天机器人如何训练的简单演示，因为它会遇到我们数据集中没有的单词，并且可能并不总是给出很好的答案。像 Siri、Alexa 和 Google Assistant 这样的聊天机器人是使用更大的词汇量、显著更多的数据和更复杂的架构创建的，这帮助它们比提供的示例表现得更好。

## 练习

我们将使用此数据集[2]：
https://www.kaggle.com/datasets/rtatman/questionanswer-dataset/
该数据集包含关于许多不同主题的各种问答对。
在本练习中，尝试开发一个能够回答数据集中提供问题的聊天机器人。
在这里，你可以将所学知识付诸实践。尝试：

-   通过将问题和答案转换为标记来执行数据准备。
-   考虑使用所学技术清理问题和答案。
-   尝试各种网络层配置，例如增加隐藏层数量。
-   通过为输入添加语音转文本模块、为输出添加文本转语音模块来完善界面。

```python
import pandas as pd
df = pd.read_csv('S08_question_answer_pairs.txt', delimiter="\t")
df.head()
```

| ArticleTitle | Question | Answer |
|---|---|---|
| 0 | Abraham_Lincoln | Was Abraham Lincoln the sixteenth President of... | yes |
| 1 | Abraham_Lincoln | Was Abraham Lincoln the sixteenth President of... | Yes. |
| 2 | Abraham_Lincoln | Did Lincoln sign the National Banking Act of l... | yes |
| 3 | Abraham_Lincoln | Did Lincoln sign the National Banking Act of l... | Yes. |
| 4 | Abraham_Lincoln | Did his mother die of pneumonia? | no |

| DifficultyFromQuestioner | DifficultyFromAnswerer | ArticleFile |
|---|---|---|
| 0 | easy | easy | S08_set3_a4 |
| 1 | easy | easy | S08_set3_a4 |
| 2 | easy | medium | S08_set3_a4 |
| 3 | easy | easy | S08_set3_a4 |
| 4 | easy | medium | S08_set3_a4 |

## 参考文献

1.  Kausr25 (2019) Chatterbot English. In: Kaggle. https://www.kaggle.com/datasets/kausr25/chatterbotenglish. Accessed 27 Apr 2023
2.  Tatman R (2019) Question-answer dataset. https://www.kaggle.com/datasets/rtatman/questionanswer-dataset

# 第二部分
人工智能在商业管理中的应用

# 第9章
人工智能在人力资源管理中的应用

![](img/bceb168784e25043b055828414392650_141_0.png)

## 学习成果

-   理解人力资源部门的角色和职责。
-   能够列出人力资源部门面临的一些挑战。
-   识别人工智能可以应用于人力资源管理的方式。
-   开发用于推荐薪资、招聘、推荐课程和预测人员流失的人工智能解决方案。

## 9.1 人力资源管理简介

人力资源部门在管理所有企业中最宝贵的资源——其员工方面至关重要。人力资源负责从员工申请工作到离开公司的整个过程中的招聘、入职、培训和管理[10]。这种全面的人事管理包括薪资和福利管理、员工技能提升、建立健康的工作场所文化、提高员工生产力、管理员工与雇主的关系、员工解雇等。人力资源部门负责制定政策，在公司利益和员工利益之间取得平衡。

如今，普通人力资源员工的职责已不仅仅是薪资和福利管理、离职管理以及退休后互动。他们的角色现在还包括制定策略以吸引理想人才、通过解决员工顾虑来确保员工留任、管理员工离职、处理合规和法律问题，以及紧跟人力资源行业的发展动态。图9.1展示了一些人力资源部门的角色和职责。

### 人力资源管理

![](img/bceb168784e25043b055828414392650_142_0.png)

人力资源员工负责的一些任务包括：

-   **招聘**
人力资源负责填补组织内的空缺职位。招聘过程包括创建和发布职位描述、接收申请、筛选候选人、组织面试、录用和入职。这些招聘流程中的每一个都包括规划工作流程并以雇佣到最佳候选人的方式执行。许多团队依靠招聘软件来协助自动化这些流程。
-   **薪酬与福利**
处理员工薪资和福利是人力资源职责的关键组成部分。薪酬在招聘和留住顶尖员工方面起着至关重要的作用。人力资源必须想出创新的方法来补偿员工，以鼓励他们留在公司并寻求发展。除了薪资管理外，它还包括差旅费用、带薪休假、病假、退休、健康和其他福利。
-   **人才管理**
员工流失是许多公司面临的严重问题，因为失去有价值的员工在财务上代价高昂，且替换过程耗时。高流失率表明组织内部存在严重问题，可能由多种因素引起，从薪资不满到管理不善。在这种情况下，高流失率是需要解决的更深层次问题的症状。这些问题可能会损害组织的品牌，使其更难吸引优秀人才加入公司。
-   **定义组织文化**
人力资源的职责不仅仅是招聘员工，还包括确保环境有利于最佳绩效。组织需要统一的文化才能有效运作。人力资源必须通过与高层管理人员合作制定工作场所政策，并确保在整个公司范围内实施，来建立所需的企业文化。
-   **遵守劳动法**
人力资源经理还应熟悉国家的法律法规，以便有效管理部门并处理工作场所可能出现的任何法律问题。了解法律将使他们能够打击歧视和虐待、避免承担责任，并在人力资源管理中处理法律问题。劳动法由政府颁布，以保护每个人、解决争端并促进健康的工作场所。人力资源专业人士必须透彻理解法律，并有能力向雇主和员工阐明法律。人力资源部门还有责任确保公司遵守并维护劳动和就业法规。

## 9.2 人力资源中的人工智能

人力资源管理的格局不断变化，人力资源经理必须适应不断演变的工作场所。例如，随着经济日益全球化和远程工作趋势开始兴起，向远程工作的转变日益明显。组织和员工都必须适应这种转变，而人力资源部门则负责制定和执行政策，以重新定义公司的未来工作模式。人工智能有能力协助人力资源部门，帮助人力资源组织自动化重复性任务，并提供洞察力以推动人力资源决策。以下是人工智能在人力资源管理中带来的一些潜在用例：

1.  **招聘**
目前，招聘顶尖人才竞争非常激烈[3]。在你联系候选人时，他们可能已经被其他竞争对手录用。在这方面，人工智能能够通过浏览大量申请人并根据其与职位的匹配度进行排名来加速招聘过程。此外，筛选软件可以通过排除种族、年龄和性别等个人信息特征来帮助消除无意识偏见。聊天机器人也可以在招聘过程中提供帮助，例如安排会议、回答潜在问题以及提供有关面试流程的重要信息。
2.  **员工留任**
在招聘到优秀员工后，下一个挑战是留住他们。人工智能能够通过分析大量数据并提供洞察力来帮助人力资源部门减少人员流失。人工智能可用于通过分析薪资以跟上市场水平来帮助确保员工获得公平的薪酬。此外，人工智能可以利用从薪资、调查和绩效评估中收集的数据来预测流失的可能性。这可用于帮助识别面临高于正常流失率风险的群体，并协助资源和政策规划。
3.  **人力资源政策制定**
人力资源在制定塑造组织文化和劳动力的政策方面发挥着重要作用。因此，他们能够关注劳动力市场的最新变化非常重要。这可以通过分析大量评论来识别重要特征和新兴趋势来实现，例如工作与生活的平衡或远程工作，这些都有助于吸引或留住员工。
4.  **学习与发展**
人工智能可用于学习与发展，为每位员工创建个性化的培训推荐。这可以通过开发推荐系统来实现，该系统可以排名并推荐员工可能感兴趣的课程。改善学习与发展有助于培养组织的劳动力并提高员工敬业度。
5.  **减少行政工作量**
人工智能可用于帮助自动化各种人力资源职能，例如安排和处理休假请求。这有助于减少行政摩擦，提高员工满意度，并为人力资源员工腾出宝贵时间来执行其他重要任务。

总之，人工智能有潜力通过各种应用改变和塑造人力资源的未来，从简化招聘流程到为员工制定个性化学习计划。这有助于提高组织的整体效率，并为员工提供更好的工作体验。现在，我们将通过一些简单的例子来了解人工智能如何应用于人力资源管理。

## 9.3 人工智能在人力资源中的应用

### 9.3.1 薪资预测

确保员工获得良好报酬对于提高员工的整体士气和积极性以及减少人员流失至关重要，而

### 预测数据科学家薪资

对任何企业的长期成功都至关重要。支付良好薪酬的公司能更好地吸引和留住优秀人才，这是建立成功企业的关键。在这方面，人工智能可以用来根据职位描述和技能预测员工薪资。这可以用来为潜在员工提供更好的薪资报价，并确保现有员工的工作得到合理补偿。能够利用人工智能准确预测员工薪资的公司，将能更好地吸引和留住最优秀的人才，从而建立更成功的企业。

在这个例子中，我们将开发一个模型来预测数据科学家的薪资，数据来自Glassdoor [5]。我们可以从以下地址获取数据集：
https://www.kaggle.com/datasets/lokkagle/glassdoor-data
该数据集包含美国各地数据科学家的各种职位名称、描述、评分、公司和薪资信息。

现在，让我们从导入相关包开始。

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
from sklearn.preprocessing import MinMaxScaler
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_absolute_error
```

让我们更仔细地查看数据。

```python
# 加载数据
data = pd.read_csv('Human_Resources/glassdoor_jobs.csv')
data.head(3)
```

| 未命名: 0 | 职位名称 | 薪资估算 | 职位描述 | 评分 | 公司名称 | 地点 | 总部 | 规模 | 成立年份 | 所有权类型 |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 数据科学家 | $53K-$91K (Glassdoor估算) | 数据科学家\n地点：新墨西哥州阿尔伯克基\n教育... | 3.8 | Tocolote Research\n3.8 | 新墨西哥州阿尔伯克基 | 加利福尼亚州戈利塔 | 501至1000名员工 | 1973 | 私营公司 |
| 1 | 医疗保健数据科学家 | $63K-$112K (Glassdoor估算) | 你将做什么：\n\nf. 概要\n\n该... | 3.4 | 马里兰大学医疗系统\n3.4 | 马里兰州林西库姆 | | | | |
| 2 | 数据科学家 | $80K-$90K (Glassdoor估算) | KnowBe4, Inc. 是一家高速增长的信息安... | 4.8 | KnowBe4\n4.8 | 佛罗里达州克利尔沃特 | | | | |

| | | | | |
|---|---|---|---|---|
| 1 | 马里兰州巴尔的摩 | 10000+名员工 | 1984 | 其他组织 |
| 2 | 佛罗里达州克利尔沃特 | 501至1000名员工 | 2010 | 私营公司 |

| 行业 | 部门 |
|---|---|
| 航空航天与国防 | 航空航天与国防 |
| 医疗保健服务与医院 | 医疗保健 |
| 安全服务 | 商业服务 |

| 收入 | 竞争对手 |
|---|---|
| 5000万至1亿美元（美元） | -1 |
| 20亿至50亿美元（美元） | -1 |
| 1亿至5亿美元（美元） | -1 |

```python
data.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 956 entries, 0 to 955
Data columns (total 15 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   Unnamed: 0        956 non-null    int64  
 1   Job Title         956 non-null    object 
 2   Salary Estimate   956 non-null    object 
 3   Job Description   956 non-null    object 
 4   Rating            956 non-null    float64
 5   Company Name      956 non-null    object 
 6   Location          956 non-null    object 
 7   Headquarters      956 non-null    object 
 8   Size              956 non-null    object 
 9   Founded           956 non-null    int64  
 10  Type of ownership 956 non-null    object 
 11  Industry          956 non-null    object 
 12  Sector            956 non-null    object 
 13  Revenue           956 non-null    object 
 14  Competitors       956 non-null    object 
dtypes: float64(1), int64(2), object(12)
memory usage: 112.2+ KB
```

```python
data.isna().sum()
```

```
Unnamed: 0          0
Job Title           0
Salary Estimate     0
Job Description     0
Rating                     0
Company Name               0
Location                   0
Headquarters               0
Size                       0
Founded                    0
Type of ownership          0
Industry                   0
Sector                     0
Revenue                    0
Competitors                0
dtype: int64
```

现在，让我们复制数据并移除“未命名: 0”列，因为它不提供有用信息。

```python
# 复制数据并移除不必要的属性
emp_data = data.copy(deep=True)
emp_data.drop(columns=['Unnamed: 0'], inplace=True)
emp_data.head()
```

```
   职位名称              薪资估算  \n0  数据科学家         $53K-$91K (Glassdoor估算)   
1  医疗保健数据科学家 $63K-$112K (Glassdoor估算)   
2  数据科学家         $80K-$90K (Glassdoor估算)   
3  数据科学家         $56K-$97K (Glassdoor估算)   
4  数据科学家         $86K-$143K (Glassdoor估算)   

   职位描述  评分  \n0  数据科学家\n地点：新墨西哥州阿尔伯克基\n教育...  3.8   
1  你将做什么：\n\nf. 概要\n\n该...  3.4   
2  KnowBe4, Inc. 是一家高速增长的信息安...  4.8   
3  *组织与职位ID**\n职位ID: 310709\n\n...  3.8   
4  数据科学家\nAffinity Solutions / 营销...  2.9   

   公司名称  地点  \n0  Tecolote Research\n3.8  新墨西哥州阿尔伯克基   
1  马里兰大学医疗系统\n3.4  马里兰州林西库姆   
2  KnowBe4\n4.8  佛罗里达州克利尔沃特   
3  PNNL\n3.8  华盛顿州里奇兰   
4  Affinity Solutions\n2.9  纽约州纽约市   

   总部  规模  成立年份  所有权类型  \n0  加利福尼亚州戈利塔  501至1000名员工  1973  私营公司   
1  马里兰州巴尔的摩  10000+名员工  1984  其他组织   
2  佛罗里达州克利尔沃特  501至1000名员工  2010  私营公司   
3  华盛顿州里奇兰  1001至5000名员工  1965  政府机构   
4  纽约州纽约市  51至200名员工  1998  私营公司
```

| 行业 | 部门 |
|---|---|
| 航空航天与国防 | 航空航天与国防 |
| 医疗保健服务与医院 | 医疗保健 |
| 安全服务 | 商业服务 |
| 能源 | 石油、天然气、能源与公用事业 |
| 广告与营销 | 商业服务 |

| 收入 |
|---|
| 5000万至1亿美元（美元） |
| 20亿至50亿美元（美元） |
| 1亿至5亿美元（美元） |
| 5亿至10亿美元（美元） |
| 未知/不适用 |

| 竞争对手 |
|---|
| -1 |
| -1 |
| -1 |
| 橡树岭国家实验室，国家可再生... |
| Commerce Signals, Cardlytics, Yodlee |

接下来，职位名称存在许多变体，让我们通过将它们分类到相关类别中来清理它。

```python
# 职位名称清理

def jobtitle_cleaner(title):
    if 'data scientist' in title.lower():
        return 'D-sci'
    elif 'data engineer' in title.lower():
        return 'D-eng'
    elif 'analyst' in title.lower():
        return 'analyst'
    elif 'machine learning' in title.lower():
        return 'ML'
    elif 'manager' in title.lower():
        return 'manager'
    elif 'director' in title.lower():
        return 'director'
    elif 'research' in title.lower():
        return 'R&D'
    else:
        return 'na'

emp_data['JobTitles'] = emp_data['Job Title'].apply(jobtitle_cleaner)
emp_data['JobTitles'].value_counts()
```

```
D-sci        358
na           219
D-eng        158
analyst      124
manager       36
ML            26
R&D           19
director      16
Name: JobTitles, dtype: int64
```

现在，我们需要将类别分为高级、初级和其他角色。

```python
senior_list = ['sr','sr.','senior','principal',
               'research', 'lead', 'R&D','II', 'III']
junior_list = ['jr','jr.','junior']

def job_seniority(title):
    for i in senior_list:
        if i in title.lower():
            return 'Senior'

    for j in junior_list:
        if j in title.lower():
            return 'Junior'
        else:
            return 'No Desc'

emp_data['Job Seniority'] = emp_data['Job Title'].apply(job_seniority)
emp_data['Job Seniority'].value_counts()
```

```
No Desc     671
Senior      283
Junior        2
Name: Job Seniority, dtype: int64
```

我们还可以根据职位描述中指定的技能对他们的技能集进行二值化。

```python
# 职位描述
jobs_list = ['python', 'excel','r studio', 'spark',
             'aws']
```

for i in jobs_list:
    emp_data[i+'_'+'job'] = emp_data['Job Description '].apply(lambda x : 1 if i in x.lower() else 0)
for i in jobs_list:
    print(emp_data[i+'_'+'job'].value_counts())

```
1    496
0    460
Name: python_job, dtype: int64
1    486
0    470
Name: excel_job, dtype: int64
0    955
1      1
Name: r studio_job, dtype: int64
0    742
1    214
Name: spark_job, dtype: int64
0    714
1    242
Name: aws_job, dtype: int64
```

现在，让我们清理公司名称。

```
emp_data['Company Name'] = emp_data['Company Name'].apply(lambda x : x.split("\n")[0])
emp_data['Company Name'].value_counts()
```

```
Novartis                       14
MassMutual                     14
Takeda Pharmaceuticals         14
Reynolds American              14
Software Engineering Institute 13
                              ..
Systems Evolution Inc.          1
Centro                          1
comScore                        1
Genesis Research                1
Fivestars                       1
Name: Company Name, Length: 448, dtype: int64
```

这些数据科学家工作的城市有很多，每个城市的计数会太小，无法提取任何有意义的信息。让我们通过将城市分组到州来聚合数据。

```
emp_data['location spots'] = emp_data['Location'].str.split(',').str[1]
emp_data['location spots'].value_counts().head()
```

```
CA      210
MA      124
NY       96
VA       56
IL       48
Name: location spots, dtype: int64
```

现在，我们将通过仅指定主要竞争对手来清理竞争对手公司。

```
emp_data['competitor company'] = emp_data['Competitors'].str.split(',').str[0].replace('-1', 'no competitors')
emp_data['competitor company'].value_counts()
```

```
no competitors              634
Novartis                     14
Oak Ridge National Laboratory 12
Travelers                    11
Roche                         9
...
Greystar                      1
Ecolab                        1
USAA                          1
Clearlink                     1
Belly                         1
Name: competitor company, Length: 137, dtype: int64
```

同样清理所有权列。

```
emp_data['Ownership'] = emp_data['Type of ownership'].str.split('-').str[1].replace(np.NaN, 'others')
emp_data['Ownership'].value_counts()
```

```
Private      532
Public       237
others       176
1             11
Name: Ownership, dtype: int64
```

我们还可以指定这些数据科学家所在公司的收入，以获得更好的估计。

```
emp_data['Revenue'] = emp_data['Revenue'].str.replace('-1', 'others')
```

同样，通过州而不是城市来定义总部位置。

```
emp_data['HQ'] = emp_data['Headquarters'].str.split(',').str[1]
```

清理公司规模。

```
emp_data['Size'] = emp_data['Size'].str.replace('-1', 'others')
emp_data['Size'].value_counts()
```

```
1001 to 5000 employees    177
201 to 500 employees      160
51 to 200 employees       155
10000+ employees          154
501 to 1000 employees     144
5001 to 10000 employees    79
1 to 50 employees          61
Unknown                    15
others                     11
Name: Size, dtype: int64
```

现在，我们需要从glassdoor提供的薪资范围数据中提取最低、最高和平均薪资。这需要清理文本数据，并用平均值填充空行。

```
import warnings
warnings.simplefilter(action='ignore', category=FutureWarning)
emp_data['min_sal'] = emp_data['Salary Estimate'].str.split(',').str[0].str.replace('(Glassdoor est.)', '')
emp_data['min_sal'] = emp_data['min_sal'].str.replace('(Glassdoor est.)', '').str.split('-').str[0].str.replace('$', '')
emp_data['min_sal'] = emp_data['min_sal'].str.replace('K', '')
emp_data['min_sal'] = emp_data['min_sal'].str.replace('Employer Provided Salary:', '')
```

```
emp_data['min_sal'] = pd.to_numeric(emp_data['min_sal'], errors='coerce')
emp_data['min_sal'] = emp_data['min_sal'].replace(np.nan, emp_data['min_sal'].mean())

emp_data['max_sal'] = emp_data['Salary Estimate'].str.split(',').str[0].str.replace('(Glassdoor est.)','')
emp_data['max_sal'] = emp_data['max_sal'].str.replace('(Glassdoor est.)','').str.split('-').str[0].str.replace('$','')
emp_data['max_sal'] = emp_data['max_sal'].str.replace('K','')
emp_data['max_sal'] = emp_data['max_sal'].str.replace('Employer Provided Salary:','')
emp_data['max_sal'] = pd.to_numeric(emp_data['max_sal'], errors='coerce')
emp_data['max_sal'] = emp_data['max_sal'].replace(np.nan, emp_data['min_sal'].mean())

emp_data['avg.salary'] = (emp_data['min_sal'] + emp_data['max_sal'])/ 2
```

现在文本数据都已清理完毕，让我们创建虚拟变量来表示我们的分类数据列。

```
processed_data = emp_data[['Rating',
       'Company Name', 'Size',
       'Type of ownership','Sector', 'Revenue',
       'JobTitles', 'Job Seniority', 'python_job',
       'excel_job', 'r studio_job',
       'spark_job', 'aws_job', 'HQ', 'location spots',
       'competitor company', 'Ownership','avg.salary']]
processed_data = pd.get_dummies(data = processed_data,
       columns = ['Company Name', 'Size', 'Type of ownership', 'Sector',
       'Revenue', 'JobTitles', 'Job Seniority','HQ', 'location spots',
       'competitor company', 'Ownership'])
processed_data.head()
```

| | Rating | python_job | excel_job | r studio_job | spark_job | aws_job |
|---|---|---|---|---|---|---|
| 0 | 3.8 | 1 | 1 | 0 | 0 | 0 |
| 1 | 3.4 | 1 | 0 | 0 | 0 | 0 |
| 2 | 4.8 | 1 | 1 | 0 | 1 | 0 |
| 3 | 3.8 | 1 | 0 | 0 | 0 | 0 |
| 4 | 2.9 | 1 | 1 | 0 | 0 | 0 |

| | avg.salary | Company Name_1-800-FLOWERS.COM, Inc. | Company Name_19041abs |
|---|---|---|---|
| 0 | 53.0 | 0 | 0 |
| 1 | 63.0 | 0 | 0 |
| 2 | 80.0 | 0 | 0 |
| 3 | 56.0 | 0 | 0 |
| 4 | 86.0 | 0 | 0 |

| | Company Name_23andMe | ... | competitor company_World Wide Technology |
|---|---|---|---|
| 0 | 0 | ... | 0 |
| 1 | 0 | ... | 0 |
| 2 | 0 | ... | 0 |
| 3 | 0 | ... | 0 |
| 4 | 0 | ... | 0 |

| | competitor company_YOOX NET-A-PORTER GROUP | competitor company_Zocdoc |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 0 |
| 2 | 0 | 0 |
| 3 | 0 | 0 |
| 4 | 0 | 0 |

| | competitor company_bluebird bio | competitor company_eClinicalWorks |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 0 |
| 2 | 0 | 0 |
| 3 | 0 | 0 |
| 4 | 0 | 0 |

| | competitor company_no competitors | Ownership_ Private | Ownership_ Public |
|---|---|---|---|
| 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 0 |
| 2 | 1 | 1 | 0 |
| 3 | 0 | 0 | 0 |
| 4 | 0 | 1 | 0 |

| | Ownership_1 | Ownership_others |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 1 |
| 2 | 0 | 0 |
| 3 | 0 | 1 |
| 4 | 0 | 0 |

[5 rows x 758 columns]

我们将应用最小-最大缩放器将所有特征缩放到0和1之间，这样所有特征在数量级上权重相等，不会因极端数字而扭曲数据。

```
ms = MinMaxScaler()
scaled_data = processed_data.copy()
scaled_data[['Rating', 'avg.salary']] = ms.fit_transform(processed_data[['Rating', 'avg.salary']])

X = scaled_data.drop(columns= 'avg.salary').values
y = scaled_data["avg.salary"].values
```

现在我们完成了，让我们分割数据并训练我们的模型。

```
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2, random_state = 0)
# 创建随机森林回归模型
model = RandomForestRegressor(n_estimators=100, criterion='mse', random_state=0)
# 将数据集拟合到模型
model.fit(X_train, y_train)

min_avg_salary = processed_data["avg.salary"].min()
max_avg_salary = processed_data["avg.salary"].max()

train_error = mean_absolute_error(y_train, model.predict(X_train))
train_error = (train_error * (max_avg_salary - min_avg_salary) * 1000)
print("Average training error: ${0}".format(round(train_error, 2)))
test_error = mean_absolute_error(y_test, model.predict(X_test))
test_error = test_error * (max_avg_salary - min_avg_salary) * 1000
print("Average test error: ${0}".format(round(test_error, 2)))
```

```
Average training error: $3799.53
Average test error: $9666.36
```

现在我们有了一个可以估计薪资的模型，其年薪酬误差约为9.7千美元。通过更多数据以及从职位描述和头衔中提取更细粒度的特征，可以进一步改进该模型。

### 9.3.2 招聘

招聘中最具挑战性的部分之一是从长长的申请列表中筛选候选人。这非常耗时且繁琐。一名普通的招聘人员大约需要花费15小时才能确定一个合适的候选人[6]。在数字时代，职位搜索的便捷性加剧了这个问题。由于通过快速的网络搜索就能轻松找到成千上万的职位，申请数量持续显著增加。在人力相同的情况下，人力资源人员必须更高效地筛选简历。这就是人工智能可以在招聘过程中大放异彩的地方，因为它可以有助于自动化处理并筛选大量简历，从而提供候选人适用性的排名。此外，通过这种初步筛选过程，可以减少无意识的人为偏见。在这个示例中，我们将开发一个简单的AI算法来演示它如何在招聘流程中被使用[9]。

我们将使用来自此链接[8]提供的数据：
https://www.kaggle.com/datasets/rafunlearnhub/recruitment-data

该数据集包含招聘过程中各种候选人的特征。结果标签位于`Recruitment_Status`列，该列指示候选人最终是否被录用。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn import tree
from imblearn.over_sampling import SMOTE
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, confusion_matrix
```

我们将导入数据并快速查看一下。

```python
df = pd.read_csv('Human_Resources/recruitment_decision_tree.csv')
df.head()
```

| Serial_no | Gender | Python_exp | Experience_Years | Education | Internship | Score | Salary * 10E4 | Offer_History | Location | Recruitment_Status |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | Male | Yes | 0.0 | Graduate | No | 5139 | 0.0 | 1.0 | Urban | Y |
| 1 | 2 | Male | No | 1.0 | Graduate | No | 4583 | 128.0 | 1.0 | Rural | N |
| 2 | 3 | Male | No | 0.0 | Graduate | Yes | 3000 | 66.0 | 1.0 | Urban | Y |
| 3 | 4 | Male | No | 0.0 | Not Graduate | No | 2583 | 120.0 | 1.0 | Urban | Y |
| 4 | 5 | Male | Yes | 0.0 | Graduate | No | 6000 | 141.0 | 1.0 | Urban | Y |

好的，我们的数据包含各种分类变量和布尔变量。让我们将它们映射为数字。

```python
sex_map = {'Male':1, 'Female':0}
df['Gender'] = df['Gender'].map(sex_map)

pyth_map = {'Yes':1, 'No':0}
df['Python_exp'] = df['Python_exp'].map(pyth_map)

edu_map = {'Graduate':1, 'Not Graduate':0}
df['Education'] = df['Education'].map(edu_map)

intern_map = {'Yes':1, 'No':0}
df['Internship'] = df['Internship'].map(intern_map)

locat_map = {'Urban':3, 'Semiurban':2, 'Rural':1}
df['Location'] = df['Location'].map(locat_map)

status_map = {'Y':1, 'N':0}
df['Recruitment_Status'] = df['Recruitment_Status'].map(status_map)

df = df.drop('Serial_no', axis=1)
df.head()
```

```
   Gender  Python_exp  Experience_Years  Education  Internship  Score  \n0     1.0         1.0               0.0          1         0.0   5139   
1     1.0         0.0               1.0          1         0.0   4583   
2     1.0         0.0               0.0          1         1.0   3000   
3     1.0         0.0               0.0          0         0.0   2583   
4     1.0         1.0               0.0          1         0.0   6000   

   Salary * 10E4  Offer_History  Location  Recruitment_Status
0            0.0            1.0         3                   1
1          128.0            1.0         1                   0
2           66.0            1.0         3                   1
3          120.0            1.0         3                   1
4          141.0            1.0         3                   1
```

现在，让我们检查空单元格。

```python
df.isna().sum()
```

```
Gender                13
Python_exp             3
Experience_Years      15
Education              0
Internship            32
Score                  0
Salary * 10E4         21
Offer_History         50
Location               0
Recruitment_Status     0
dtype: int64
```

我们将把女性设为默认性别，假设空白处表示没有先前的录用通知或实习经历，将工作年限和Python经验设为0，并将薪资空白处设为平均值。

```python
df['Gender'].fillna(0, inplace=True)

df['Experience_Years'].fillna(0, inplace=True)

df['Python_exp'].fillna(0, inplace=True)

df['Offer_History'].fillna(0, inplace=True)

df['Internship'].fillna(0, inplace=True)

df['Salary * 10E4'].fillna(np.mean(df['Salary * 10E4']), inplace=True)

df.describe()
```

| | Gender | Python_exp | Experience_Years | Education | Internship |
|---|---|---|---|---|---|
| count | 614.000000 | 614.000000 | 614.000000 | 614.000000 | 614.000000 |
| mean | 0.796417 | 0.346906 | 0.744300 | 0.781759 | 0.133550 |
| std | 0.402991 | 0.476373 | 1.009623 | 0.413389 | 0.340446 |
| min | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 |
| 25% | 1.000000 | 0.000000 | 0.000000 | 1.000000 | 0.000000 |
| 50% | 1.000000 | 0.000000 | 0.000000 | 1.000000 | 0.000000 |
| 75% | 1.000000 | 1.000000 | 1.000000 | 1.000000 | 0.000000 |
| max | 1.000000 | 1.000000 | 3.000000 | 1.000000 | 1.000000 |

| | Score | Salary * 10E4 | Offer_History | Location |
|---|---|---|---|---|
| count | 614.000000 | 614.000000 | 614.000000 | 614.000000 |
| mean | 5402.302932 | 146.165261 | 0.773616 | 2.037459 |
| std | 6109.024398 | 84.244922 | 0.418832 | 0.787482 |
| min | 150.000000 | 0.000000 | 0.000000 | 1.000000 |
| 25% | 2877.500000 | 100.000000 | 1.000000 | 1.000000 |
| 50% | 3812.500000 | 128.500000 | 1.000000 | 2.000000 |
| 75% | 5771.500000 | 164.750000 | 1.000000 | 3.000000 |
| max | 81000.000000 | 700.000000 | 1.000000 | 3.000000 |

| | Recruitment_Status |
|---|---|
| count | 614.000000 |
| mean | 0.687296 |
| std | 0.463973 |
| min | 0.000000 |
| 25% | 0.000000 |
| 50% | 1.000000 |
| 75% | 1.000000 |
| max | 1.000000 |

我们需要相应地将数据拆分为训练集和测试集。在这种情况下，我们将把30%的数据放入测试集。

```python
np.random.seed(42)
idx = np.random.rand(len(df))<0.70

train = df[idx]
test = df[~idx]

x_train = train.drop('Recruitment_Status', axis=1)
y_train = train[['Recruitment_Status']]

x_test = test.drop('Recruitment_Status', axis=1)
y_test = test[['Recruitment_Status']]
```

由于我们的数据集在类别上是不平衡的，我们将应用合成少数类过采样技术（SMOTE），通过在少数类现有数据点的特征之间进行插值来合成更多的少数类样本。

```python
oversample = SMOTE(random_state=0)
x_train, y_train = oversample.fit_resample(x_train, y_train)
```

现在我们可以训练模型并在测试集上进行预测。

```python
model = DecisionTreeClassifier(criterion="entropy", max_depth=4, random_state=0)
model.fit(x_train, y_train)

y_test_pred = model.predict(x_test)
```

让我们看看我们的模型表现如何。

```python
print(confusion_matrix(y_test, y_test_pred))
print(accuracy_score(y_test, y_test_pred))
```

```
[[ 31  33]
 [ 17 106]]
0.732620320855615
```

现在我们已经创建了一个可以以73%的准确率预测合适候选人的模型。让我们可视化这棵树。

```python
plt.figure(0, figsize=(35, 15))
tree.plot_tree(model, fontsize=20)
plt.show()
```

![](img/bceb168784e25043b055828414392650_160_0.png)

```python
df.columns[8]
```

'Location'

如您所见，模型对Location（x[7]）和Gender（x[0]）赋予了显著的权重，这可能并不理想。通过简单地将这些特征从模型中排除，可以消除性别偏见；如果公司愿意花更多钱来支持在全球范围内招聘顶尖人才，地理位置可能就不那么重要了。让我们看看移除这些特征后会发生什么。

```python
x_train2 = x_train.drop(['Gender', 'Location'], axis=1)
x_test2 = x_test.drop(['Gender', 'Location'], axis=1)

model = DecisionTreeClassifier(criterion="entropy", max_depth=4, random_state=0)
model.fit(x_train2, y_train)

y_test_pred = model.predict(x_test2)

print(confusion_matrix(y_test, y_test_pred))
print(accuracy_score(y_test, y_test_pred))
```

```
[[ 34  30]
 [ 21 102]]
0.7272727272727273
```

看起来即使不使用这些特征，我们的模型似乎也表现得相当不错。让我们可视化一下它是如何决定谁值得录用的。

```python
plt.figure(0, figsize=(35, 15))
tree.plot_tree(model, fontsize=20)
plt.show()
```

![](img/bceb168784e25043b055828414392650_161_0.png)

让我们使用一个更复杂的模型，比如随机森林，它是由通过有放回地随机采样训练集子集生成的决策树的集成。类别是通过聚合所有决策树的投票来确定的。

```python
model = RandomForestClassifier(random_state=0)
model.fit(x_train2, np.ravel(y_train))

y_test_pred = model.predict(x_test2)

print(confusion_matrix(y_test, y_test_pred))
print(accuracy_score(y_test, y_test_pred))
```

```
[[ 31  33]
 [ 14 109]]
0.7486631016042781
```

使用随机森林，我们能够达到74.8%的准确率。现在我们可以使用我们的模型对候选人进行排名。

```python
probs = model.predict_proba(x_test2)[:, 1]
most_suitable_candidates = probs.argsort()[::-1][0:10]
print(most_suitable_candidates, probs[most_suitable_candidates])
```

```
[ 90  37 174  11  68  24  91 113  22  47] [1.  1.  1.  0.99 0.99 0.99 0.99 0.99 0.98 0.98]
```

如您所见，该模型能够推荐出它认为合适的前几位候选人。这是一个简单的模型，展示了如何利用分类变量和数值变量进行推荐。通过更多数据和更具描述性的特征，可以开发出更复杂的模型。例如，简历中的句子可以通过自然语言处理进行处理，并根据其简历与查询职位描述的匹配程度来评估其适用性，从而进一步提高与每个职位申请的相关性。

### 9.3.3 课程推荐

专业人士需要培训来填补他们的知识缺口，这既是为了满足当前职责的要求，也是为了职业发展。培训和发展在培养员工的工作信心和幸福感方面发挥着重要作用。因此，人力资源部门必须识别员工的技能差距，并为他们开展培训项目。

培训需求可能源于员工本人、员工的主管或特定岗位的要求。识别这些需求需要收集和整合数据。查看具有相似兴趣的同行中流行的培训项目是方法之一。人工智能将能够通过分析各种培训项目的评估结果，并识别特定员工可能喜欢的项目来提供帮助。在这个例子中，我们将探讨如何将人工智能用于课程推荐[2]。

协同过滤是推荐系统中用于用户物品推荐的技术之一。这种方法基于用户共同拥有的物品来识别相似用户。对于每个用户，系统会推荐相似用户喜欢或购买过的物品。许多电子商务网站利用这种方法为访客生成产品推荐。在本练习中，我们将演示如何修改该过程来开发一个课程推荐系统。

我们将使用来自此链接[1]的员工课程评分数据集：
https://www.kaggle.com/datasets/aryashah2k/datasets-in-hr-analytics-applied-ai?select=employee_course_ratings.csv

该数据集包含从员工完成的培训项目中收集的评估数据。数据集包括员工ID、完成课程的员工姓名、课程ID、课程名称以及课程结束时提供的相关评分。评分范围在1到5之间，其中5为最高分。

我们将开发一个算法来预测员工对他或她尚未参加的课程的评分。我们预计，如果员工认为培训有益，他们会提交更高的评分。

让我们从导入库和数据集开始。

```python
from csv import reader
import pandas as pd
import os
import numpy as np
import math
import torch
from sklearn.model_selection import train_test_split

ratings_data = pd.read_csv("Human_Resources/employee_course_ratings.csv")

ratings_data.head()
```

| EmployeeID | EmpName | CourseID | CourseName | Rating |
|---|---|---|---|---|
| 0 | 1408 | Ignace Ormonde | 14 | Video Production | 3 |
| 1 | 1249 | Gabriela Balcon | 17 | Translation | 2 |
| 2 | 1158 | Enrique Lewer | 8 | IT Architecture | 3 |
| 3 | 1564 | Wallie Byrd | 18 | Natural Language Processing | 3 |
| 4 | 1334 | Hannah Ganter | 6 | Java Programming | 4 |

我们将构建一个唯一员工和课程的列表。

```python
#Build list of unique Employees
emp_list=ratings_data.groupby(
    ['EmployeeID','EmpName']).size().reset_index()
emp_list.head()
print("Total Employees: ",len(emp_list))

#Build list of unique Courses
course_list=ratings_data.groupby(
    ['CourseID','CourseName']).size().reset_index()
course_list.head()
print("Total Courses: ", len(course_list))
```

```
Total Employees:  638
Total Courses:  25
```

现在我们需要将数据划分为训练集、验证集和测试集。

```python
ratings_train_val, ratings_test = train_test_split(ratings_data, test_size=0.1)
ratings_train, ratings_val = train_test_split(ratings_train_val, test_size=0.1)
```

我们需要定义一个PyTorch数据集和数据加载器，以便加载数据用于训练和评估。

```python
class ReviewDataset(torch.utils.data.Dataset):
    def __init__(self, df):
        self.df = df

    def __getitem__(self, idx):
        row = self.df.iloc[idx]
        feats = torch.tensor([row["EmployeeID"], row["CourseID"]])
        labels = torch.tensor(row["Rating"], dtype=torch.FloatTensor.dtype)
        return feats, labels

    def __len__(self):
        return len(self.df)

train_dataset = ReviewDataset(ratings_train)
val_dataset = ReviewDataset(ratings_val)
test_dataset = ReviewDataset(ratings_test)
train_dataloader = torch.utils.data.DataLoader(train_dataset, batch_size=64, shuffle=True)
val_dataloader = torch.utils.data.DataLoader(val_dataset, batch_size=64, shuffle=True)
test_dataloader = torch.utils.data.DataLoader(test_dataset, batch_size=64, shuffle=True)
```

词嵌入是一种常见的语言建模和特征学习技术，常用于深度学习，尤其是在自然语言处理领域。词嵌入将文本转换为数值，并使用向量表示单词之间的联系。在数据集上训练后，它能捕捉到不同单词之间的关系，共现的词语会获得更高的相似度分数。

在这个用例中，我们将使用员工ID和课程ID来构建嵌入，而不是使用单词。每个员工ID和课程ID都将由其自身的嵌入表示。对于每个数据点，我们将在将其输入网络之前，将课程ID嵌入与员工ID嵌入连接起来。

```python
class CourseRecommender(torch.nn.Module):
    def __init__(self, emp_emb_size = 5, course_emb_size = 5):
        super(CourseRecommender, self).__init__()
        self.employee_embedding = torch.nn.Embedding(max(emp_list), emp_emb_size)
        self.course_embedding = torch.nn.Embedding(len(course_list)+1, course_emb_size)
        self.fc1 = torch.nn.Linear(emp_emb_size + course_emb_size, 128)
        self.relu1 = torch.nn.ReLU()
        self.fc2 = torch.nn.Linear(128, 32)
        self.relu2 = torch.nn.ReLU()
        self.fc3 = torch.nn.Linear(32, 1)

    def forward(self, embedding):
        emp_x = self.employee_embedding(embedding[:, 0])
        course_x = self.course_embedding(embedding[:, 1])
        merged = torch.cat((emp_x, course_x), dim = 1)
        x = self.fc1(merged)
        x = self.relu1(x)
        x = self.fc2(x)
        x = self.relu2(x)
        x = self.fc3(x)
        x = x.squeeze(1)
        return x
```

现在我们已经设置了模型和数据集，让我们定义损失函数和优化器，并开始训练模型。

```python
model = CourseRecommender()
criterion = torch.nn.MSELoss()
optimizer = torch.optim.NAdam(model.parameters(), lr=0.001)

best_loss = np.inf
for epoch in range(50):
    training_loss = []
    validation_loss = []

    for feats, labels in train_dataloader:
        optimizer.zero_grad()
        loss = criterion(model(feats), labels)
        loss.backward()
        optimizer.step()
        training_loss.append(loss.detach().cpu().item())

    with torch.no_grad():
        for feats, labels in val_dataloader:
            loss = criterion(model(feats), labels)
            validation_loss.append(loss.detach().cpu().item())

    training_loss = np.array(training_loss).mean()
    validation_loss = np.array(validation_loss).mean()

    if validation_loss < best_loss:
        best_model_statedict = model.state_dict()
        best_loss = validation_loss

    print("Epoch: {0}, Training Loss: {1}, Validation Loss: {2}".format(epoch,
        np.array(training_loss).mean(),
        np.array(validation_loss).mean()
    ))
```

```
Epoch: 0, Training Loss: 7.713223970853365, Validation Loss: 6.383551836013794
Epoch: 1, Training Loss: 4.214089925472553, Validation Loss: 2.992550849914551
Epoch: 2, Training Loss: 2.1887883223020115, Validation Loss: 2.358051896095276
Epoch: 3, Training Loss: 1.9668291165278509, Validation Loss: 2.4290822744369507
Epoch: 4, Training Loss: 1.9138606878427358, Validation Loss: 2.4183861017227173
Epoch: 5, Training Loss: 1.867754074243399, Validation Loss: 2.1712432503700256
Epoch: 6, Training Loss: 1.8279758049891546, Validation Loss: 2.144009292125702
Epoch: 7, Training Loss: 1.8098880419364343, Validation Loss: 2.1635595560073853
Epoch: 8, Training Loss: 1.7635837426552405, Validation Loss: 2.004770040512085
Epoch: 9, Training Loss: 1.7478572313602154, Validation Loss: 1.9925899505615234
Epoch: 10, Training Loss: 1.7204478337214544, Validation Loss: 2.3151422142982483
Epoch: 11, Training Loss: 1.7139681027485774, Validation Loss: 2.2434771060943604
Epoch: 12, Training Loss: 1.6844779253005981, Validation Loss: 2.1030672788619995
Epoch: 13, Training Loss: 1.665182507955111, Validation Loss: 2.169582962989807
Epoch: 14, Training Loss: 1.6464892350710356, Validation Loss: 2.3010743856430054
Epoch: 15, Training Loss: 1.621514888910147, Validation Loss: 2.233031749725342
Epoch: 16, Training Loss: 1.604801965938158, Validation Loss: 2.1360620260238647
Epoch: 17, Training Loss: 1.5979149433282704, Validation Loss: 2.0288277864456177
Epoch: 18, Training Loss: 1.5910156139960656, Validation Loss: 1.991523027420044
Epoch: 19, Training Loss: 1.574485448690561, Validation Loss: 2.053059697151184
Epoch: 20, Training Loss: 1.559514696781452, Validation Loss: 2.073699951171875
Epoch: 21, Training Loss: 1.540119693829463, Validation Loss: 2.172857403755188
```

轮次：22，训练损失：1.522446687404926，验证损失：2.1322072743469507
轮次：23，训练损失：1.5124563019460356，验证损失：2.1579567193984985
轮次：24，训练损失：1.4868639065669134，验证损失：2.0146883726119995
轮次：25，训练损失：1.4815703722214684，验证损失：1.9257043600082397
轮次：26，训练损失：1.4848324427237878，验证损失：1.9063563346862793
轮次：27，训练损失：1.453480234512916，验证损失：2.0531848073005676
轮次：28，训练损失：1.4430676698684692，验证损失：2.1641669869422913
轮次：29，训练损失：1.4371415835160475，验证损失：2.0135166645005005
轮次：30，训练损失：1.423480189933528，验证损失：1.915759265422821
轮次：31，训练损失：1.4072460578038142，验证损失：2.134285807609558
轮次：32，训练损失：1.3975641268950243，验证损失：2.0174754858016968
轮次：33，训练损失：1.3734032190763032，验证损失：1.9743831157684326
轮次：34，训练损失：1.3530409473639269，验证损失：1.9249634146690369
轮次：35，训练损失：1.3571633192209096，验证损失：1.9951313734054565
轮次：36，训练损失：1.3370022498644316，验证损失：1.6750591397285461
轮次：37，训练损失：1.3319801550645094，验证损失：2.0654801726341248
轮次：38，训练损失：1.2990752091774573，验证损失：1.8388822674751282
轮次：39，训练损失：1.2814254027146559，验证损失：1.896884262561798
轮次：40，训练损失：1.277358889579773，验证损失：1.8458614945411682
轮次：41，训练损失：1.2613131541472216，验证损失：1.7650485634803772
轮次：42，训练损失：1.2367007961363999，验证损失：2.0034565329551697
轮次：43，训练损失：1.2196704332645123，验证损失：1.8137983083724976
轮次：44，训练损失：1.2169052912638738，验证损失：1.90548837184906
轮次：45，训练损失：1.1830403438330965，验证损失：1.9475241303443909
轮次：46，训练损失：1.1710590766026423，验证损失：2.053204596042633
轮次：47，训练损失：1.1692262979654164，验证损失：1.7238733768463135
轮次：48，训练损失：1.1471708921285777，验证损失：1.804313838481903
轮次：49，训练损失：1.1309779653182397，验证损失：2.1029959321022034

现在，让我们在测试集上评估我们的模型。

```python
model.load_state_dict(best_model_statedict)

test_loss = 0
with torch.no_grad():
    for feats, labels in test_dataloader:
        count = len(labels)
        loss = criterion(model(feats), labels)
        test_loss = loss.cpu().item() * len(labels)
    test_loss = test_loss/len(test_dataloader.dataset)
print("Average MSE:", test_loss)
```

```
0.5740793323516846
```

我们的模型能够很好地预测测试集，评分平均误差为0.57。为了预测特定课程的评分，我们需要将员工ID和课程ID都输入模型。我们将以员工Harriot Laflin为例，通过预测他所有未参加过的课程来演示这一点。收集所有评分预测后，我们可以使用`argsort`获取索引并按降序排序。这将使我们能够为他提取评分最高的五门课程。

```python
emp_to_predict="Harriot Laflin"

#Get employee ID for the employee name
pred_emp_id=emp_list[emp_list['EmpName'] == emp_to_predict]["EmployeeID"].iloc[0]

#find Courses already taken by employee. We dont want to predict those.
completed_courses=ratings_data[ratings_data["EmployeeID"] == pred_emp_id]["CourseID"].unique()

#Courses not taken by employee
new_courses = course_list.query("CourseID not in @completed_courses")["CourseID"]

#Create a list with the same employee ID repeated for the same number of times as the
#number of new courses. This provides the employee and course Series with same size
emp_dummy_list=pd.Series(np.array([pred_emp_id for i in range(len(new_courses))]))

#Predict ratings for the new courses for this employee
query_courses = torch.tensor(np.stack((emp_dummy_list.to_numpy(), new_courses.to_numpy()))).transpose()
projected_ratings = model(query_courses).detach().cpu().numpy()
flat_ratings = projected_ratings.flatten()

print("Course Ratings: ", flat_ratings)

#Recommend top 5 courses
print("\nRating  CourseID CourseName\n---------------------------")
for idx in (-flat_ratings).argsort()[:5]:
    course_id=new_courses.iloc[idx]
    course_name=course_list.query("CourseID == @course_id")["CourseName"].iloc[0]
    print("  ", round(flat_ratings[idx],1),"    ", course_id, "    ", course_name)
```

课程评分：[3.1841657 2.7555847 3.086042  3.3539135 3.1158957 3.5255125 3.583489
 3.2019932 3.8597908 3.9257545 3.8376594 2.8970377 2.7350543 2.8152738
 3.6061487 3.576098  2.9578328 2.6336784 3.0504766 3.4058409 2.6937842
 3.0530422 3.5699735]

| 评分 | 课程ID | 课程名称 |
|--------|----------|------------|
| 3.9    | 11       | 分析推理 |
| 3.9    | 10       | 移动开发 |
| 3.8    | 12       | 人员管理 |
| 3.6    | 16       | 音频制作 |
| 3.6    | 8        | IT架构 |

如您所见，我们的模型为Harriot Laflin推荐了分析推理、移动开发、人员管理、音频制作和IT架构这些课程。

### 9.3.4 员工流失预测

由于招聘成本高昂且顶尖人才稀缺，确保已入职的员工尽可能长期留在公司至关重要。人力资源部门负责与管理层合作，为新员工或经验丰富的员工提供培训和发展。鉴于我们社会日益互联的特性，竞争对手现在更容易挖走顶尖员工。为了留住公司的人才，人力资源部门制定了各种计划以鼓励员工忠诚度和留任。留住员工需要付出巨大努力来促进职业发展、提供指导、进行继任规划以及促进部门间调动。通过使用人工智能，我们可以利用从内部调查中收集的数据来预测员工离开组织的可能性。这有助于识别有离职风险的人员，并可以采取预防措施来缓解他们可能面临的问题。

在这个例子中，我们将使用以下链接中的数据集[4]：
https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset

该数据集包含从公司内部不同员工收集的各种调查结果和个人信息。已离职的员工将在“Attrition”列中标记为“Yes”。我们将使用这些历史信息来训练一个模型，以预测特定员工离开公司的可能性。

```python
import pandas as pd
import numpy as np
import seaborn as sns
from sklearn.model_selection import train_test_split
from xgboost import XGBClassifier
from sklearn.preprocessing import LabelEncoder
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import train_test_split, StratifiedKFold
from sklearn.metrics import accuracy_score, confusion_matrix, balanced_accuracy_score
import matplotlib.pyplot as plt
```

让我们看看数据。

```python
employee_attrition_data = pd.read_csv("Human_Resources/WA_Fn-UseC_-HR-Employee-Attrition.csv")
employee_attrition_data.head()
```

| 年龄 | 流失 | 商务旅行 | 日薪 | 部门 | 离家距离 | 教育程度 | 教育领域 | 员工人数 | 员工编号 | ... | 关系满意度 | 标准工时 | 股票期权级别 | 总工作年限 | 去年培训次数 | 工作生活平衡 | 在公司年数 | 在当前岗位年数 | 自上次晋升年数 | 与现任经理共事年数 |
|-----|-----------|----------------|-----------|------------|------------------|-----------|----------------|---------------|----------------|-----|-------------------------|---------------|------------------|-------------------|----------------------|-----------------|----------------|--------------------|------------------------|----------------------|
| 41  | 是       | 偶尔出差  | 1102      | 销售部      | 1                | 2         | 生命科学  | 1             | 1              | ... | 1                       | 80            | 0                | 8                 | 0                    | 1               | 6              | 4                  | 0                      | 5                    |
| 49  | 否        | 经常出差 | 279    | 研发部 | 8 | 1 | 生命科学 | 1 | 2 | ... | 4 | 80 | 1 | 10 | 3 | 3 | 10 | 7 | 1 | 7 |
| 37  | 是       | 偶尔出差  | 1373      | 研发部 | 2 | 2 | 其他 | 1 | 4 | ... | 2 | 80 | 0 | 7 | 3 | 3 | 0 | 0 | 0 | 0 |
| 33  | 否        | 经常出差 | 1392 | 研发部 | 3 | 4 | 生命科学 | 1 | 5 | ... | 3 | 80 | 0 | 8 | 3 | 3 | 8 | 7 | 3 | 0 |
| 27  | 否        | 偶尔出差  | 591       | 研发部 | 2 | 1 | 医学 | 1 | 7 | ... | 4 | 80 | 1 | 6 | 3 | 3 | 2 | 2 | 2 | 2 |

[5行 x 35列]

`employee_attrition_data.info()`

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 1470 entries, 0 to 1469
Data columns (total 35 columns):
 #   Column                    Non-Null Count  Dtype 
---  ------                    --------------  ----- 
 0   Age                       1470 non-null   int64 
 1   Attrition                 1470 non-null   object
 2   BusinessTravel            1470 non-null   object
 3   DailyRate                 1470 non-null   int64 
 4   Department                1470 non-null   object
 5   DistanceFromHome          1470 non-null   int64 
 6   Education                 1470 non-null   int64 
 7   EducationField            1470 non-null   object
 8   EmployeeCount             1470 non-null   int64 
 9   EmployeeNumber            1470 non-null   int64 
 10  EnvironmentSatisfaction   1470 non-null   int64 
 11  Gender                    1470 non-null   object
 12  HourlyRate                1470 non-null   int64 
 13  JobInvolvement            1470 non-null   int64 
 14  JobLevel                  1470 non-null   int64 
 15  JobRole                   1470 non-null   object
 16  JobSatisfaction           1470 non-null   int64 
 17  MaritalStatus             1470 non-null   object
 18  MonthlyIncome             1470 non-null   int64 
 19  MonthlyRate               1470 non-null   int64 
 20  NumCompaniesWorked        1470 non-null   int64 
 21  Over18                    1470 non-null   object
 22  OverTime                  1470 non-null   object
 23  PercentSalaryHike         1470 non-null   int64 
 24  PerformanceRating         1470 non-null   int64 
 25  RelationshipSatisfaction  1470 non-null   int64 
 26  StandardHours             1470 non-null   int64 
 27  StockOptionLevel          1470 non-null   int64 
 28  TotalWorkingYears         1470 non-null   int64 
 29  TrainingTimesLastYear     1470 non-null   int64 
 30  WorkLifeBalance           1470 non-null   int64 
 31  YearsAtCompany            1470 non-null   int64 
 32  YearsInCurrentRole        1470 non-null   int64 
 33  YearsSinceLastPromotion   1470 non-null   int64 
 34  YearsWithCurrManager      1470 non-null   int64 
dtypes: int64(26), object(9)
memory usage: 402.1+ KB
```

我们总共收集了34个特征和1个名为“Attrition”的真实标签列。以下是收集到的分类特征中每个数字所代表含义的解释。

| 变量 | 键值 |
| --- | --- |
| 教育程度 | 1 = '大学以下', 2 = '大学', 3 = '学士', 4 = '硕士', 5 = '博士' |
| 环境满意度 | 1 = '低', 2 = '中', 3 = '高', 4 = '非常高' |
| 工作投入度 | 1 = '低', 2 = '中', 3 = '高', 4 = '非常高' |
| 工作满意度 | 1 = '低', 2 = '中', 3 = '高', 4 = '非常高' |
| 绩效评级 | 1 = '低', 2 = '良好', 3 = '优秀', 4 = '卓越' |
| 人际关系满意度 | 1 = '低', 2 = '中', 3 = '高', 4 = '非常高' |
| 工作生活平衡 | 1 = '差', 2 = '好', 3 = '更好', 4 = '最好' |

让我们首先将二元变量映射为数字。

```
employee_attrition_data["IsOver18"] = employee_attrition_data["Over18"].map({"Y": 1, "N":0})
employee_attrition_data["DidOverTime"] = employee_attrition_data["OverTime"].map({"Yes": 1, "No":0})
employee_attrition_data["IsMale"] = employee_attrition_data["Gender"].map({"Male":1, "Female":0})
employee_attrition_data["Quit"] = employee_attrition_data["Attrition"].map({"Yes": 1, "No": 0})

df = employee_attrition_data.drop(["Over18", "OverTime", "Gender", "Attrition"], axis=1)
```

对于具有多个类别的特征，例如工作角色，我们需要创建虚拟变量。如果员工属于特定类别（例如是医疗代表），则虚拟变量设置为1，否则设置为0。

```
df = pd.get_dummies(df)
df.head()
```

```
   Age  DailyRate  DistanceFromHome  Education  EmployeeCount  EmployeeNumber 
0   41       1102                 1          2              1               1   
1   49        279                 8          1              1               2   
2   37       1373                 2          2              1               4   
3   33       1392                 3          4              1               5   
4   27        591                 2          1              1               7   

   EnvironmentSatisfaction  HourlyRate  JobInvolvement  JobLevel ... 
0                        2          94               3        2  ...  
1                        3          61               2        2  ...  
2                        4          92               2        1  ...  
3                        4          56               3        1  ...  
4                        1          40               3        1  ...  

   JobRole_Laboratory Technician  JobRole_Manager 
0                              0                0   
1                              0                0   
2                              1                0   
3                              0                0   
4                              1                0   

   JobRole_Manufacturing Director  JobRole_Research Director 
0                                0                         0   
1                                0                         0   
2                                0                         0   
3                                0                         0   
4                                0                         0   

   JobRole_Research Scientist  JobRole_Sales Executive 
0                           0                        1   
1                           1                        0   
2                           0                        0   
3                           1                        0   
4                           0                        0   

   JobRole_Sales Representative  MaritalStatus_Divorced 
0                             0                       0   
1                             0                       0   
2                             0                       0   
3                             0                       0   
4                             0                       0   

   MaritalStatus_Married  MaritalStatus_Single
0                      1                    0
1                      0                    1
2                      1                    0
3                      0                    1
4                      0                    1

[5 rows x 54 columns]
```

现在，让我们绘制特征图，并将离职员工的特征叠加在未离职员工的特征之上。这将使我们能够探索并查看是否有任何特征与员工流失高度相关。

```
fig, axes = plt.subplots(9, 6, figsize=(20,30))
df[df["Quit"] == 0].hist(figsize=(15,15), ax=axes, grid=False)
df[df["Quit"] == 1].hist(figsize=(15,15), ax=axes, grid=False)
plt.tight_layout()
plt.show()
```

## 9 人工智能在人力资源管理中的应用

![](img/bceb168784e25043b055828414392650_174_0.png)

![](img/bceb168784e25043b055828414392650_174_1.png)

![](img/bceb168784e25043b055828414392650_174_2.png)

![](img/bceb168784e25043b055828414392650_174_3.png)

![](img/bceb168784e25043b055828414392650_174_4.png)

![](img/bceb168784e25043b055828414392650_174_5.png)

![](img/bceb168784e25043b055828414392650_174_6.png)

![](img/bceb168784e25043b055828414392650_174_7.png)

![](img/bceb168784e25043b055828414392650_174_8.png)

![](img/bceb168784e25043b055828414392650_174_9.png)

![](img/bceb168784e25043b055828414392650_174_10.png)

![](img/bceb168784e25043b055828414392650_174_11.png)

![](img/bceb168784e25043b055828414392650_174_12.png)

![](img/bceb168784e25043b055828414392650_174_13.png)

![](img/bceb168784e25043b055828414392650_174_14.png)

![](img/bceb168784e25043b055828414392650_174_15.png)

![](img/bceb168784e25043b055828414392650_174_16.png)

![](img/bceb168784e25043b055828414392650_174_17.png)

![](img/bceb168784e25043b055828414392650_174_18.png)

![](img/bceb168784e25043b055828414392650_174_19.png)

![](img/bceb168784e25043b055828414392650_174_20.png)

![](img/bceb168784e25043b055828414392650_174_21.png)

![](img/bceb168784e25043b055828414392650_174_22.png)

![](img/bceb168784e25043b055828414392650_174_23.png)

![](img/bceb168784e25043b055828414392650_174_24.png)

![](img/bceb168784e25043b055828414392650_174_25.png)

![](img/bceb168784e25043b055828414392650_174_26.png)

![](img/bceb168784e25043b055828414392650_174_27.png)

![](img/bceb168784e25043b055828414392650_174_28.png)

![](img/bceb168784e25043b055828414392650_174_29.png)

![](img/bceb168784e25043b055828414392650_174_30.png)

![](img/bceb168784e25043b055828414392650_174_31.png)

![](img/bceb168784e25043b055828414392650_174_32.png)

![](img/bceb168784e25043b055828414392650_174_33.png)

![](img/bceb168784e25043b055828414392650_174_34.png)

![](img/bceb168784e25043b055828414392650_174_35.png)

![](img/bceb168784e25043b055828414392650_174_36.png)

![](img/bceb168784e25043b055828414392650_174_37.png)

![](img/bceb168784e25043b055828414392650_174_38.png)

![](img/bceb168784e25043b055828414392650_174_39.png)

![](img/bceb168784e25043b055828414392650_174_40.png)

![](img/bceb168784e25043b055828414392650_174_41.png)

![](img/bceb168784e25043b055828414392650_174_42.png)

![](img/bceb168784e25043b055828414392650_174_43.png)

![](img/bceb168784e25043b055828414392650_174_44.png)

![](img/bceb168784e25043b055828414392650_174_45.png)

![](img/bceb168784e25043b055828414392650_174_46.png)

![](img/bceb168784e25043b055828414392650_174_47.png)

![](img/bceb168784e25043b055828414392650_174_48.png)

![](img/bceb168784e25043b055828414392650_174_49.png)

![](img/bceb168784e25043b055828414392650_174_50.png)

![](img/bceb168784e25043b055828414392650_174_51.png)

![](img/bceb168784e25043b055828414392650_174_52.png)

![](img/bceb168784e25043b055828414392650_174_53.png)

从这张图中，我们可以了解到很多关于数据的信息。例如，留任的销售代表比例仅略高于离职的销售代表。因此，公司中的销售代表岗位存在显著的人员流失问题。此外，我们可以推断，年轻员工和薪资较低的员工更有可能离职。让我们来看看销售代表离职的可能性有多大。

```python
ratio = employee_attrition_data.groupby("JobRole")["Quit"].sum() / employee_attrition_data.groupby("JobRole")["Quit"].count()
ratio
```

```
JobRole
Healthcare Representative    0.068702
Human Resources              0.230769
Laboratory Technician        0.239382
Manager                      0.049020
Manufacturing Director       0.068966
Research Director            0.025000
Research Scientist           0.160959
Sales Executive              0.174847
Sales Representative         0.397590
Name: Quit, dtype: float64
```

接近40%的销售代表最终离职了。这个比例非常高。让我们来看看不同职位的薪资情况。

```python
mean_salary = employee_attrition_data.groupby("JobRole")["MonthlyIncome"].mean()
mean_salary
```

```
JobRole
Healthcare Representative    7528.763359
Human Resources              4235.750000
Laboratory Technician        3237.169884
Manager                     17181.676471
Manufacturing Director       7295.137931
Research Director           16033.550000
Research Scientist           3239.972603
Sales Executive              6924.279141
Sales Representative         2626.000000
Name: MonthlyIncome, dtype: float64
```

销售代表的整体薪资水平较低，这可能是导致人员流失问题的原因之一。通过绘制流失率与薪资的散点图，可以更直观地看到这一点。

```python
plt.scatter(mean_salary, ratio)
plt.show()
```

![](img/bceb168784e25043b055828414392650_176_0.png)

现在，让我们划分数据集并训练模型。

```python
features = df.drop("Quit", axis=1)
labels = df["Quit"]
X_train, X_test, y_train, y_test = train_test_split(features, labels, test_size=0.20, random_state=42)

model = XGBClassifier(random_state = 0)
model.fit(X_train, y_train)

y_pred = model.predict(X_test)
print(accuracy_score(y_test, y_pred))
print(confusion_matrix(y_test, y_pred))
```

```
0.8809523809523809
[[247   8]
 [ 27  12]]
```

我们在数据集上取得了88%的准确率。

```python
balanced_accuracy_score(y_test, model.predict(X_test))
```

```
0.6381598793363499
```

可以通过使用SMOTE来合成更多少数类样本，从而进一步改进模型。SMOTE通过在少数类特征之间进行插值来实现这一点。

```python
from imblearn.over_sampling import SMOTE
```

```python
oversample = SMOTE(random_state=42)
X_train, y_train = oversample.fit_resample(X_train, y_train)

model = XGBClassifier(random_state = 0)
model.fit(X_train, y_train)
y_pred = model.predict(X_test)

print(accuracy_score(y_test, y_pred))
print(confusion_matrix(y_test, model.predict(X_test)))
print(balanced_accuracy_score(y_test, y_pred))
```

```
0.8775510204081632
[[243  12]
 [ 24  15]]
0.6687782805429864
```

看起来我们模型的准确率略有下降，但我们能更好地预测哪些员工可能离职。让我们执行k折交叉验证，以选择最佳的数据划分来进一步提升性能。

```python
import numpy as np
from sklearn.model_selection import KFold
from copy import deepcopy
kf = KFold(n_splits=5, shuffle=True, random_state=42)

selected_model = None
best_score = -1
best_split = None
for train, test in kf.split(df):
    X_train = df.iloc[train].drop("Quit", axis=1)
    y_train = df.iloc[train]["Quit"]
    oversample = SMOTE(random_state=0)
    X_train, y_train = oversample.fit_resample(X_train, y_train)
```

```python
model = XGBClassifier(use_label_encoder=False, verbosity=0)
model.fit(X_train, y_train)
X_test = df.iloc[test].drop("Quit", axis=1)
y_test = df.iloc[test]["Quit"]

score = balanced_accuracy_score(y_test, model.predict(X_test))
if score > best_score:
    best_score = score
    selected_model = deepcopy(model)
    best_split = X_train, X_test, y_train, y_test
```

```python
X_train, X_test, y_train, y_test = best_split
print(accuracy_score(y_test, selected_model.predict(X_test)))
print(confusion_matrix(y_test, selected_model.predict(X_test)))
print(balanced_accuracy_score(y_test, selected_model.predict(X_test)))
```

```
0.8741496598639455
[[236   7]
 [ 30  21]]
0.6914790607601065
```

现在我们有了一个在预测员工流失方面表现更好的模型，其平衡准确率为69%，同时保持了87.4%的高准确率。

## 练习

1.  列出人力资源部门至少三个不同的角色和职责。
2.  列出人力资源部门面临的三个不同挑战。
3.  针对第2点中列出的每个挑战，找出一种人工智能可能用于缓解该问题的方法。
4.  预测医疗保健工作者的员工流失情况。
    我们将使用此数据集[7]：
    https://www.kaggle.com/datasets/jpmiller/employee-attrition-for-healthcare
    该数据集包含关于医疗保健行业各种员工的信息，以及一个标签，指示是否存在人员流失。

在本练习中，尝试运用你目前所学的知识，开发一个模型来预测员工是否可能离开公司。

## 参考文献

1.  Aryashah2k (2022) Hr analytics. In: Kaggle. https://www.kaggle.com/datasets/aryashah2k/datasets-in-hr-analytics-applied-ai. Accessed 27 Apr 2023
2.  Aryashah2k (2022) Recommending employee training courses. https://www.kaggle.com/code/aryashah2k/recommending-employee-training-courses. Accessed 27 Apr 2023
3.  Christina P (2022) Ai in HR: benefits, limitations, and challenges of artificial intelligence in the workplace. https://www.efrontlearning.com/blog/2022/05/ai-in-hr.html. Accessed 27 Apr 2023
4.  IBM (2017) Ibm hr analytics employee attrition & performance. In: Kaggle. https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset. Accessed 27 Apr 2023
5.  Lokkagle (2020) Glassdoor data scientist salary prediction. https://www.kaggle.com/code/lokkagle/glassdoor-data-scientist-salary-prediction/notebook. Accessed 27 Apr 2023
6.  Melanie J (2022) 7 effective uses of AI in recruitment. https://www.unleash.ai/artificial-intelligence/7-effective-uses-of-ai-in-recruitment/. Accessed 27 Apr 2023
7.  Miller J (2022) Employee attrition for healthcare. https://www.kaggle.com/datasets/jpmiller/employee-attrition-for-healthcare
8.  Rafunlearnhub (2021) Recruitment data. In: Kaggle. https://www.kaggle.com/datasets/rafunlearnhub/recruitment-data. Accessed 27 Apr 2023
9.  Rafunlearnhub (2021) should recruit or not. https://www.kaggle.com/code/rafunlearnhub/should-recruit-or-not. Accessed 27 Apr 2023
10. Shweta (2022) What is human resources? The ultimate guide. https://www.forbes.com/advisor/business/what-is-human-resources/. Accessed 27 Apr 2023
11. VectorMine (2023) Human resource management employee job Research stock vector (royalty free) 2010439232 | Shutterstock. https://www.shutterstock.com/image-vector/human-resource-management-employee-job-research-2010439232. Accessed 13 May 2023

# 第10章
销售中的人工智能

![](img/bceb168784e25043b055828414392650_180_0.png)

**学习成果**

-   理解销售部门的角色和职责。
-   能够解释销售周期的各个阶段。
-   识别人工智能可以应用于商业销售的方式。
-   为潜在客户评分、聊天机器人和产品推荐开发人工智能解决方案。

## 10.1 销售简介

销售是说服潜在客户购买商品和服务的过程。典型的销售流程通常要求销售人员联系符合其目标客户画像的潜在客户。这些潜在客户通常首先由市场部门识别，然后移交给销售团队。销售团队随后会对市场团队产生的潜在客户进行资格筛选。通过筛选的潜在客户被称为销售合格潜在客户，已准备好由销售团队接洽。销售人员随后会通过强调使用该产品可以解决的问题来说服潜在客户进行购买。

这是通过制定和执行销售计划来实现的。销售策略为销售团队提供了明确的指导方针和目标。制定这些策略是为了帮助最大化销售额，并确保销售团队步调一致。寻找潜在客户、筛选潜在客户以及制定有说服力的信息以向潜在买家展示产品价值，都是成功销售策略的重要组成部分。

销售代表通常需要承担以下职责：

1.  **转化潜在客户**
    任何公司销售团队的根本目标都是通过创造更多收入来提升公司利润。一个成功的销售团队将能够实现高转化率，从而提升公司利润。

2.  **通过建立关系拓展业务**
    当绝大多数客户对他们所接受的服务感到满意时，关于你公司的消息就会迅速传播开来。如果新客户能轻易从你现有的客户那里获得高度推荐，那么他们就更容易转化为付费客户。一个高效的销售团队通过与客户建立积极、持久的关系，为未来的扩张奠定基础。

3.  **维系现有客户**
    获取新客户的成本远远高于维系老客户的成本。这就是为什么销售和客户团队在交易完成后跟进客户、确保他们满意如此重要。

### 10.1.1 销售周期

图10.1所示的销售周期代表了销售人员为了将客户从潜在客户转化为实际客户所需完成的各个阶段。良好的销售最终会带来更积极的口碑宣传和重复购买，从而再次启动销售周期。

1.  **寻找潜在客户**
    销售周期的第一阶段始于寻找潜在客户线索。在这个阶段，你将识别理想的客户，并制定策略来最好地向他们定位你的产品或服务。你还需要识别并编制一份潜在客户名单，以便在活动开始后联系。
    你可能希望在名单中包含潜在客户的公司、职位和其他信息，并按行业或其他因素对他们进行分类。

2.  **建立联系**
    下一步是与潜在客户取得联系。有很多方法可以做到这一点——通过电子邮件、电话、面对面会议等。这些方法很有用，但前提是潜在客户在联系后能立即看到你产品的价值。首先建立联系，说服他们相信你能够提供的价值，并安排一次正式会议。

3.  **筛选潜在客户**
    这个阶段发生在与潜在客户初次会面之后。并非所有你添加到潜在客户名单中的人都适合，合适的潜在客户通常被称为合格潜在客户。这就是为什么你需要一个强有力的计划来筛选你的潜在客户。
    只联系那些对购买你的产品或服务表现出兴趣的销售合格潜在客户，可以节省大量的时间和精力。

    ![](img/bceb168784e25043b055828414392650_182_0.png)

    **图 10.1** 销售周期

    在初次会面中，通过提问来更好地了解潜在客户的需求，并确定你可能能够提供帮助的领域。他们的预期时间表和预算是需要考虑的两个重要信息。这将有助于你评估与他们合作是否有益。

4.  **培育潜在客户**
    一旦潜在客户成功通过筛选，下一步就是开始培育他们。首先确定哪些潜在客户最有可能转化，并开始向他们提供有关你产品的针对性信息。这可以通过电子邮件或社交媒体渠道轻松完成。
    然而，培育潜在客户不仅仅是向潜在客户提供与品牌相关的信息。这个过程需要让潜在客户相信他们需要类似你公司提供的产品或服务。

5.  **提出报价**
    向潜在客户提出报价是销售周期中关键的下一步。这意味着销售人员需要说服客户相信你的产品或服务是他们最佳的选择。这个阶段不仅需要付出最多的努力，而且如果执行得当，还提供了转化的可能性。

6.  **处理异议**
    当收到报价时，绝大多数潜在客户要么会直接拒绝，要么会向销售人员提出大量问题。因此，销售团队必须快速有效地回应，以解决他们的问题和疑虑。
    可能出现的一些常见问题包括“为什么价格这么高？”或“你们与竞争对手有何不同/你们的独特销售主张（USP）是什么？”。你必须准备好自信而冷静地回答他们的问题。

7.  **完成销售**
    如果之前的所有步骤都执行得当，销售团队在这一步会更容易。这个阶段的结果取决于之前阶段的执行情况。
    你在这一阶段应采取的策略取决于你的客户在之前阶段如何与你的品牌建立联系。如果你确信已经解决了他们所有的问题，并且他们积极倾听你要说的话，那么直接的方法是合适的。否则，如果你认为他们没有得到充分的培育，那么采用更温和的方法会更合适。

8.  **交付**
    完成销售后，过程并未结束。你仍然需要持续努力来赢得客户。良好的产品或服务交付可以带来口碑宣传和满意客户的更多购买。这是你给他们留下深刻印象并兑现早期承诺的机会。

## 10.2 人工智能在销售中的应用

由人工智能和机器学习驱动的高度精简的销售流程概念不仅仅是一个幻想；它已经成为现实[3]。

通过利用强大的算法和深入的数据，智能的、集成的AI赋能销售解决方案有潜力增强决策能力、提高销售代表的生产力，并提升销售流程的效率，从而提供卓越的客户体验。

将人工智能赋能的工具纳入你的销售流程，为你提供了一个与竞争对手区分开来的新机会。目前，公司正试图将其销售流程与客户感到舒适的方式对齐。

那些能够识别、传播和使用最佳销售技巧的企业可以获得可持续的竞争优势。这意味着供应商的表现现在是决定成功率的最重要因素。

在某种程度上，人工智能本身可能给销售团队带来问题。然而，当与深思熟虑的策略相结合时，人工智能在提高生产力、效率和销售成功率方面具有巨大潜力。

人工智能改变销售的方式：

-   潜在客户评分
-   价格优化
-   绩效管理
-   追加销售和交叉销售
-   预测
-   客户改进
-   实践改进
-   更轻松的优先级排序
-   销售额增长
-   成本和时间降低
-   人际互动增加

## 10.3 人工智能在销售中的应用

### 10.3.1 潜在客户评分

潜在客户评分是为每个生成的潜在客户分配分数的过程[6]。大多数企业使用积分制：潜在客户的匹配度和兴趣越高，其分数就越高。潜在客户评分帮助市场营销和销售团队集中精力，使他们始终专注于最有希望转化的潜在客户。

集客营销很棒，因为它能带来潜在客户。当你的集客营销方法全面展开时，你会注意到合格的潜在客户源源不断地进入你的网站和收件箱。

然而，并非所有潜在客户都是平等的，你的销售团队每天只有有限的时间来完成交易。潜在客户评分为你市场营销和销售团队提供了一个标准化的评分框架，以确定哪些潜在客户需要优先处理。

因此，潜在客户评分对于帮助销售团队避免倦怠并专注于完成更多相关潜在客户的交易是必要的。

大多数潜在客户评分模型使用积分制，根据潜在客户具有的属性或特质分配积分。积分可以是正分或负分。随着每个潜在客户积分的累计，得分最高的将是最合格的。

潜在客户的匹配度指的是他们与你的产品或服务的契合程度。如果他们位于你的服务区域，从事相关行业，并且在其组织中拥有合适的职位或角色，那么他们很可能符合你的买家画像。他们可能是你产品或服务的绝佳匹配。

然而，即使一个潜在客户是完美匹配，如果他们对你的组织、产品或服务缺乏兴趣，他们也不是高质量的潜在客户。在评估潜在客户时，在评估潜在客户时，必须同时考虑其**适配度**和**兴趣度**。网页访问、与优惠活动的互动以及查看定价页面等行为，是量化买家对产品或服务兴趣的一些方式。

潜在客户评分使得确定哪些新进线索最有可能转化变得简单。因此，您的销售团队将花费更少的时间培育线索，而将更多时间用于促成交易。

当他们能够一目了然地看到最优质的线索时，就可以将时间投入到能为您的**最终利润**带来最大影响的地方。这可以通过首先接触并与这些线索互动来实现。

潜在客户评分对于那些希望将精力集中在能带来最大回报的潜在客户身上的企业非常有用。

制定一个适合您公司的潜在客户评分策略需要前期的一些努力，但结果是您的营销和销售团队能够：

- 1. 就哪些线索最有价值达成一致。
- 2. 集中精力于最有可能产生利润的线索。

在此数据集中，一家教育公司 XEducation 销售在线课程。在这个例子中，我们将创建一个潜在客户评分系统，以帮助识别和选择最有可能转化为付费客户的优质线索。这将通过为每个潜在客户分配评分来实现，使得拥有高评分的客户有更高的转化机会。

数据集可以从 [2] 获取：
https://www.kaggle.com/datasets/ashydv/leads-dataset

```python
# https://www.kaggle.com/code/adityamishra0708/lead-scoring/notebook
import pandas as pd
import numpy as np

leads = pd.read_csv('Sales_Marketing/Leads.csv')
leads.head()
```

| | Prospect ID | Lead Number | Lead Origin | Lead Source | Do Not Email | Do Not Call | Converted | TotalVisits | Total Time Spent on Website | Page Views Per Visit | ... |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 7927b2df-8bba-4d29-b9a2-b6e0beafe620 | 660737 | API | Olark Chat | No | No | 0 | 0.0 | 0 | 0.0 | ... |
| 1 | 2a272436-5132-4136-86fa-dcc88c88f482 | 660728 | API | Organic Search | No | No | 0 | 5.0 | 674 | 2.5 | ... |
| 2 | 8cc8c611-a219-4f35-ad23-fdfd2656bd8a | 660727 | Landing Page Submission | Direct Traffic | No | No | 1 | 2.0 | | | ... |
| 3 | 0cc2df48-7cf4-4e39-9de9-1979f9b38cc | 660719 | Landing Page Submission | Direct Traffic | No | No | 0 | 1.0 | | | ... |
| 4 | 3256f628-e534-4826-9d63-4a8b88782852 | 660681 | Landing Page Submission | Google | No | No | 1 | 2.0 | | | ... |

## 10.3 人工智能在销售中的应用

```python
2                   1532         2.0 ...
3                    305         1.0 ...
4                   1428         1.0 ...

Get updates on DM Content   Lead Profile   City \n0                          No       Select  Select
1                          No       Select  Select
2                          No  Potential Lead  Mumbai
3                          No       Select  Mumbai
4                          No       Select  Mumbai

Asymmetrique Activity Index Asymmetrique Profile Index  \n0                   02.Medium                  02.Medium
1                   02.Medium                  02.Medium
2                   02.Medium                   01.High
3                   02.Medium                   01.High
4                   02.Medium                   01.High

Asymmetrique Activity Score Asymmetrique Profile Score  \n0                         15.0                       15.0
1                         15.0                       15.0
2                         14.0                       20.0
3                         13.0                       17.0
4                         15.0                       18.0

I agree to pay the amount through cheque  \n0                                          No
1                                          No
2                                          No
3                                          No
4                                          No

A free copy of Mastering The Interview Last Notable Activity
0                                          No            Modified
1                                          No      Email Opened
2                                         Yes      Email Opened
3                                          No            Modified
4                                          No            Modified

[5 rows x 37 columns]
```

让我们查看数据集中的列

```python
leads.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 9240 entries, 0 to 9239
Data columns (total 37 columns):
 #   Column                    Non-Null Count  Dtype  
---  ------                    --------------  -----  
 0   Prospect ID               9240 non-null   object 
 1   Lead Number               9240 non-null   int64  
 2   Lead Origin               9240 non-null   object 
 3   Lead Source               9204 non-null   object 
 4   Do Not Email              9240 non-null   object 
 5   Do Not Call               9240 non-null   object 
 6   Converted                 9240 non-null   int64  
 7   TotalVisits               9103 non-null   float64
 8   Total Time Spent on Website  9240 non-null   int64  
 9   Page Views Per Visit       9103 non-null   float64
 10  Last Activity              9137 non-null   object 
 11  Country                    6779 non-null   object 
```

| 索引 | 列名 | 计数 | 数据类型 |
|---|---|---|---|
| 12 | Specialization | 7802 non-null | object |
| 13 | How did you hear about X Education | 7033 non-null | object |
| 14 | What is your current occupation | 6550 non-null | object |
| 15 | What matters most to you in choosing a course | 6531 non-null | object |
| 16 | Search | 9240 non-null | object |
| 17 | Magazine | 9240 non-null | object |
| 18 | Newspaper Article | 9240 non-null | object |
| 19 | X Education Forums | 9240 non-null | object |
| 20 | Newspaper | 9240 non-null | object |
| 21 | Digital Advertisement | 9240 non-null | object |
| 22 | Through Recommendations | 9240 non-null | object |
| 23 | Receive More Updates About Our Courses | 9240 non-null | object |
| 24 | Tags | 5887 non-null | object |
| 25 | Lead Quality | 4473 non-null | object |
| 26 | Update me on Supply Chain Content | 9240 non-null | object |
| 27 | Get updates on DM Content | 9240 non-null | object |
| 28 | Lead Profile | 6531 non-null | object |
| 29 | City | 7820 non-null | object |
| 30 | Asymmetrique Activity Index | 5022 non-null | object |
| 31 | Asymmetrique Profile Index | 5022 non-null | object |
| 32 | Asymmetrique Activity Score | 5022 non-null | float64 |
| 33 | Asymmetrique Profile Score | 5022 non-null | float64 |
| 34 | I agree to pay the amount through cheque | 9240 non-null | object |
| 35 | A free copy of Mastering The Interview | 9240 non-null | object |
| 36 | Last Notable Activity | 9240 non-null | object |

dtypes: float64(4), int64(3), object(30)
memory usage: 2.6+ MB

现在我们需要删除：

- 1. 不相关的列，因为它们不提供有用信息。
- 2. 包含过多不完整信息的列，为了简化，我们选择删除它们，而不是研究如何填充缺失值。
- 3. 删除那些99%的答案都是同一个选项的列，因为这对区分潜在客户没有帮助。

```python
#删除 prospect id, lead number, country 和 city，因为
#它们对潜在客户评分没有帮助
leads.drop(['Prospect ID', 'Lead Number', 'Country',
'City'], axis = 1, inplace = True)

#删除列
cols = leads.columns

for i in cols:
    # 移除缺失值超过30%的列
    if((100*leads[i].isnull().sum()/len(leads.index))
    >= 30):
        leads.drop(i, axis = 1, inplace = True)
        continue
    # 移除99%的值都是同一个选项的列
    for value in leads[i].unique():
        if len(leads[leads[i] == value])/len(leads[i].dropna()) > 0.99:
            leads.drop(i, axis = 1, inplace = True)
            break
```

之后，我们只剩下11列。

```python
leads.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 9240 entries, 0 to 9239
Data columns (total 14 columns):
 #   Column                    Non-Null Count  Dtype  
---  ------                    --------------  -----  
 0   Lead Origin               9240 non-null   object 
 1   Lead Source               9204 non-null   object 
 2   Do Not Email              9240 non-null   object 
 3   Converted                 9240 non-null   int64  
 4   TotalVisits               9103 non-null   float64
 5   Total Time Spent on Website 9240 non-null   int64  
 6   Page Views Per Visit      9103 non-null   float64
 7   Last Activity             9137 non-null   object 
 8   Specialization            7802 non-null   object 
 9   How did you hear about X Education 7033 non-null   object 
 10  What is your current occupation 6550 non-null   object 
 11  Lead Profile              6531 non-null   object 
 12  A free copy of Mastering The Interview 9240 non-null   object 
 13  Last Notable Activity     9240 non-null   object 
dtypes: float64(2), int64(2), object(10)
memory usage: 1010.8+ KB
```

对于剩余的每一列，我们删除空值行。

```
cols = leads.columns

for i in cols:
    leads = leads[~pd.isnull(leads[i])]

print(len(leads))
```

```
6372
```

我们现在仍有6000多行数据可供处理。让我们将所有包含“Select”的值替换为“Others”。

```
leads = leads.replace('Select', 'Others')
```

我们需要为非数值型列创建独热编码分类变量。

```
dummy_cols= leads.loc[:, leads.dtypes == 'object']

print(dummy_cols.columns)

dummy = pd.get_dummies(leads[dummy_cols.columns], drop_first=True)

# 将结果添加到主数据框
leads = pd.concat([leads, dummy], axis=1)

leads = leads.drop(dummy_cols.columns, 1)
```

```
Index(['Lead Origin', 'Lead Source', 'Do Not Email',
       'Last Activity',
       'Specialization', 'How did you hear about X Education',
       'What is your current occupation', 'Lead Profile',
       'A free copy of Mastering The Interview',
       'Last Notable Activity'],
      dtype='object')
```

现在，我们将数值特征缩放到0到1之间。

```
from sklearn.preprocessing import MinMaxScaler

scaler = MinMaxScaler()
leads[['TotalVisits', 'Page Views Per Visit', 'Total Time Spent on Website']] = scaler.fit_transform(leads[['TotalVisits', 'Page Views Per Visit', 'Total Time Spent on Website']])
leads.head()
```

| Converted | TotalVisits | Total Time Spent on Website | Page Views Per Visit |
|---|---|---|---|
| 0 | 0.000000 | 0.000000 | 0.000000 |
| 1 | 0.019920 | 0.296655 | 0.045455 |
| 2 | 0.007968 | 0.674296 | 0.036364 |
| 3 | 0.003984 | 0.134243 | 0.018182 |
| 4 | 0.007968 | 0.628521 | 0.018182 |

| Lead Origin_Landing Page Submission | Lead Origin_Lead Add Form |
|---|---|
| 0 | 0 |
| 0 | 0 |
| 1 | 0 |
| 1 | 0 |
| 1 | 0 |

| Lead Origin_Lead Import | Lead Source_Direct Traffic | Lead Source_Facebook |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 0 | 1 | 0 |
| 0 | 0 | 0 |

| Lead Source_Google | ... | Last Notable Activity_Email Opened |
|---|---|---|
| 0 | ... | 0 |
| 0 | ... | 1 |
| 0 | ... | 1 |
| 0 | ... | 0 |
| 1 | ... | 0 |

| Last Notable Activity_Email Received |
|---|
| 0 |
| 0 |
| 0 |
| 0 |
| 0 |

| Last Notable Activity_Had a Phone Conversation |
|---|
| 0 |
| 0 |
| 0 |
| 0 |
| 0 |

| Last Notable Activity_Modified |
|---|
| 1 |
| 0 |
| 0 |
| 1 |
| 1 |

| Last Notable Activity_Page Visited on Website |
|---|
| 0 |
| 0 |
| 0 |
| 0 |
| 0 |

| Last Notable Activity_SMS Sent | Last Notable Activity_Unreachable |
|---|---|
| 0 | 0 |
| 0 | 0 |
| 0 | 0 |
| 0 | 0 |
| 0 | 0 |

| Last Notable Activity_Unsubscribed |
|---|
| 0 |
| 0 |
| 0 |
| 0 |
| 0 |

| Last Notable Activity_View in browser link Clicked |
|---|
| 0 |
| 0 |
| 0 |
| 0 |
| 0 |

[5 rows x 89 columns]

现在数据已全部清理完毕，我们可以将数据集拆分为训练集和测试集。我们将从特征中删除目标变量“Converted”，它代表成功转化的潜在客户。我们将用它作为标签。

```
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import confusion_matrix, classification_report

X = leads.drop(['Converted'], 1)
y = leads['Converted']

# 将数据集拆分为70%的训练集和30%的测试集
X_train, X_test, y_train, y_test = train_test_split(X, y, train_size=0.7, test_size=0.3, random_state=100)
```

现在让我们训练模型。

```
logreg = LogisticRegression(solver='liblinear')
logreg.fit(X_train,y_train)

print("Training Accuracy")
print(logreg.score(X_train,y_train))
print("Testing Accuracy")
print(logreg.score(X_test,y_test))

predicted = logreg.predict(X_test)
print(confusion_matrix(y_test,predicted))
print(classification_report(y_test,predicted))
```

```
Training Accuracy
0.8141255605381166
Testing Accuracy
0.8043933054393305
[[824 164]
 [210 714]]
              precision    recall  f1-score   support

           0       0.80      0.83      0.82       988
           1       0.81      0.77      0.79       924

    accuracy                           0.80      1912
   macro avg       0.81      0.80      0.80      1912
weighted avg       0.80      0.80      0.80      1912
```

我们的模型达到了80.4%的测试准确率，这意味着我们能够以80%的准确率正确分类一个潜在客户是否会被转化。我们可以进一步根据逻辑回归函数提供的概率分数对潜在客户进行排名，其中索引1代表潜在客户转化的概率。这个分数就是我们的潜在客户评分。让我们查看测试集中排名前10的潜在客户。

```
lead_score = logreg.predict_proba(X_test)[:,1]
sorted_leads = lead_score.argsort()
# 由于argsort返回升序结果，因此反转顺序
sorted_leads = sorted_leads[::-1]

print(sorted_leads[0:10])
print(lead_score[sorted_leads][0:10])
```

```
[ 399  430 1323  905 1546  160   79   91  131 1744]
[0.99916925 0.99838004 0.99774375 0.99766929 0.99766929 0.99763192
 0.99763192 0.99763192 0.99763192 0.99750443]
```

很好，现在我们知道销售人员应该首先关注哪些潜在客户了。

### 10.3.2 销售助理聊天机器人

销售人员始终面临着开发新业务的压力。然而，他们常常被行政任务所困扰，无法专注于真正重要的事情：完成交易和发展与潜在客户的关系[4]。

缩短销售周期意味着提高销售团队的生产力，从而为公司带来更多销售额。然而，改善销售周期说起来容易做起来难。为此，我们需要充分了解周期每个阶段发生的事情，以识别有效的做法和需要改进的地方。

例如，提高潜在客户的质量或识别更有可能成为忠实客户的潜在客户，将帮助你在培育不合格潜在客户上节省时间和精力。

人工智能可以应用于销售领域，以提高销售运营的生产力。这可以采取聊天机器人和虚拟助手的形式，帮助减少销售团队遇到的行政和重复性工作。例如，聊天机器人可以帮助询问和回答简单重复的问题，从而减少销售代表花费的时间。

诸如“您是现有客户吗？”之类简单的问题可以确保聊天被正确路由到客户支持部门，而不是销售部门。其他问题，如“您在寻找什么？”，可以帮助确定客户可能对哪些产品感兴趣。利用现有的客户信息，可以定制个性化的聊天以改善客户体验和参与度。所有这些信息将使聊天机器人能够根据兴趣、地点、行业和许多其他因素将对话路由到合适的销售团队。

好处包括：

-   **1. 更好的客户参与度和通过即时响应减少客户流失**
    研究表明，如果你在最初的五分钟内快速响应，潜在客户更有可能转化为客户[5]。聊天机器人支持全天候即时对话，因此允许人们随时随地与企业互动。这使企业能够与潜在客户互动，并增加将他们转化为付费客户的机会。
    对话式商务也通过即时通讯应用兴起，聊天机器人可以通过WhatsApp、Telegram和Facebook Messenger等平台帮助企业推动业务和销售。

-   **2. 以客户为中心的对话**
    个性化是聊天机器人的一个关键特性，因为它们可以分析客户数据、对话和行为，以有效地响应、推荐或引导他们进行购买。这有助于提高客户满意度并提高销售效率。

    例如，聊天机器人能够重新定位那些在购买过程中途放弃的潜在客户，从而在没有人工干预的情况下创造新的机会[1]。机器人会重新与这些客户互动，回答他们的问题，并通过提供独家优惠来说服他们完成购买。以及限时折扣。这有潜力将客户参与度提高15%，并将销售速度加快15-20%。

## 3. 让销售团队更好地专注于销售

销售团队能够更好地专注于销售任务，而非可以由聊天机器人处理的行政职责。这有助于提高业务转化率，因为销售团队能够与潜在客户进行更高质量的互动，并接触更多潜在客户。此外，对话引导可以帮助向销售代表推荐想法和信息，以帮助他们根据客户情况量身定制，并改进他们的销售话术。

售后，客户服务也可以通过聊天机器人发送跟进消息和收集反馈来提供协助。这将帮助销售团队提高客户满意度。

在这里，我们将演示如何使用SnatchBot平台开发一个简单的Telegram聊天机器人。
首先，请访问 https://snatchbot.me/ 并注册一个免费账户。
完成后，登录您的账户，您应该会被引导至您的仪表板，左侧有一个导航侧边栏。如图10.2所示，点击侧边栏上的“My Bots”来管理您的聊天机器人。
此页面将允许您查看所有机器人。
如图10.3所示，点击“Create Bot”来创建您的第一个机器人。
现在，如图10.4所示，点击“Blank Bot”。
为您的机器人确定一个名称，撰写描述，选择您选择的语言，并为您的机器人上传一张个人资料照片，如图10.5所示。
机器人创建后，我们需要开发聊天界面。
如图10.6所示，点击“Add new interaction/Plugin”来创建开场消息。

![](img/bceb168784e25043b055828414392650_194_0.png)

图 10.2 点击我的机器人

![](img/bceb168784e25043b055828414392650_195_0.png)

图 10.3 点击创建机器人

![](img/bceb168784e25043b055828414392650_195_1.png)

图 10.4 点击空白机器人

在此页面上，选择“Bot Statement”选项，将交互命名为“Welcome”，然后如图10.7所示点击“Add”。

在图10.8所示的消息框中，输入您希望客户看到的消息。例如，您可以编写一条消息说“您好，欢迎来到XYZ商店，我们是一家销售运动鞋的商家。有什么可以帮您？”

在此示例中，让我们假设客户想了解您库存中的最新运动鞋。为此，您需要编写一个回复并创建一个连接。

## 10.3 人工智能在销售中的应用

191

![](img/bceb168784e25043b055828414392650_196_0.png)

图 10.5 填写名称

![](img/bceb168784e25043b055828414392650_196_1.png)

图 10.6 添加交互

让我们通过再次点击“Add new interaction / plugin”来创建一个新的回复，就像创建欢迎语一样。
再次选择“Bot Statement”选项，将交互命名为“Response”，然后点击“Add。”
编写一个回复，例如“我们三月份新增的最新运动鞋是阿迪达斯NMD 360和耐克Air Max 270。”
现在您已经编写了回复，您需要设置一个连接。
返回“Welcome”（图10.9）。
在图10.10所示的选项卡中，选择“Connections。”
输入一个快速回复选项，例如“查看新品”，然后点击“+”按钮添加快速回复。系统会提示您是否要为快速回复添加新连接。点击“Yes”继续。您将看到图10.11中的对话框。

![](img/bceb168784e25043b055828414392650_197_0.png)

图 10.7 添加机器人语句

在Item下，选择“Response to this interaction。”在condition下，选择“contains (any part)。”在interaction下，选择“Response。”如图10.11所示，点击“Add Quick Reply”。

- 恭喜！您已经创建了您的第一个聊天机器人！
- 现在让我们将其部署到Telegram上。
- 下载Telegram。
- 创建一个账户。
- 访问Telegram网页版 https://web.telegram.org/
- 在图10.12所示的搜索栏中输入BotFather。
- 点击开始按钮，现在您将看到图10.13中的提示。
- 输入 /new bot。
- 输入您的Telegram机器人的名称，例如“XYZ store。”

10.3 人工智能在销售中的应用

193

![](img/bceb168784e25043b055828414392650_198_0.png)

图 10.8 添加消息

![](img/bceb168784e25043b055828414392650_198_1.png)

图 10.9 点击欢迎

输入您机器人的唯一Telegram用户名，这将是人们在Telegram上公开找到您机器人的方式。

- 复制图10.14中显示的令牌。
- 返回SnatchBot网页。
- 点击channels。
- 如图10.15所示，点击telegram。
- 向下滚动，点击步骤3。

![](img/bceb168784e25043b055828414392650_199_0.png)

如图10.16所示，将Telegram API令牌粘贴到文本框中，然后点击“Deploy。”

现在您的机器人已在Telegram上实时运行！

在此示例中，我们展示了如何通过SnatchBot平台创建一个简单的聊天机器人。聊天机器人还可以做更多事情。

1.  使用自然语言处理技术可以实现更复杂的对话和更好的洞察。
2.  当需要更多帮助时，可以将人工客服引导至聊天机器人。
3.  收集和验证个人详细信息，如电子邮件、电话号码、地址和身份证号码。
4.  安排和安排交货日期、会议和其他预约。
5.  将用户重定向到适当的网站。
6.  通过搜索引擎引导用户找到答案。
7.  执行不同语言之间的翻译。
8.  使用支付网关销售商品并收取付款。

善用人工智能聊天机器人可以极大地帮助企业在推动销售和缩短销售周期方面受益。

![](img/bceb168784e25043b055828414392650_200_0.png)

图 10.11 添加快速回复

![](img/bceb168784e25043b055828414392650_200_1.png)

图 10.12 Telegram搜索栏

### 10.3.3 产品推荐系统

推荐系统是一种软件，它分析通过在线互动从客户那里收集的广泛数据。然后，它可以基于这些海量数据智能地分析每个用户的使用模式，并提供最可能吸引他们的商品、优惠和特价信息。

驱动推荐系统的算法会考虑诸如一个人的页面浏览量、产品兴趣、在网站上花费的时间以及他们访问的页面类型等因素，以确定向该用户推荐哪些商品和类别。

一些系统还使用语言分析，这使它们能够确定在定制购物体验时哪些关键词会产生最大影响。

![](img/bceb168784e25043b055828414392650_201_0.png)

图 10.13 创建新机器人

推荐系统通常有2种主要类型[7]：

1.  **基于内容的过滤**
    这是创建最快的推荐系统。对于单个用户，系统可以开始研究其活动并生成定制化推荐。它根据客户的浏览活动提供个性化推荐。
    最著名的例子是Netflix和Spotify，它们建立在个性化算法之上，评估每个访问者的内容消费情况，以推荐符合其偏好的电影、电视节目和音乐。

![](img/bceb168784e25043b055828414392650_202_0.png)

基于内容的建议分析客户之前的访问和购买情况，以确定哪些产品最符合其明显偏好。这种系统的缺点是它需要大量持续的数据输入，并且如果商店流量很大，必须评估海量数据。这需要数小时的分析，并且每当新买家访问或产品目录更新时，都需要重复和修订预测。
此外，为了使此类推荐系统成功并有益于消费者，产品内容必须组织良好且分类清晰。只有这样，系统才能返回最相关的建议。

2.  **协同过滤**
    推荐是通过向访问者提供具有相似特征的用户给予高评价的产品或物品的建议来生成的。该系统不是基于每个用户的偏好生成个性化推荐，而是充当相似用户之间的桥梁

### 10.3.4 基于成对关联购买的推荐

推荐经常一起购买的产品的一种简单方法是使用相关性来识别在同一交易中经常一起购买的物品。当两个物品经常一起购买时，相关性分数会很高。另一方面，如果它们不经常一起购买，相关性分数就会很低。在这个例子中，我们可以进一步筛选结果，要求最小相关性为0.3，以过滤掉弱相关性。

```python
def get_recommendations(df, item, threshold=0.3):
    """Generate a set of product recommendations
    using item-based collaborative filtering.

    Args:
        df (dataframe): Pandas dataframe containing
        matrix of items purchased.
        item (string): Column name for target item.

    Returns:
        recommendations (dataframe): Pandas dataframe
        containing product recommendations.
    """
    recommendations = df.corrwith(df[item])
    recommendations.dropna(inplace=True)
    recommendations = pd.DataFrame(recommendations, columns=['correlation']).reset_index()
    recommendations = recommendations.sort_values(by='correlation', ascending=False)
    return recommendations[recommendations["correlation"] > threshold]
```

通过查询“WHITE HANGING HEART T-LIGHT HOLDER”，我们可以看到“GIN + TONIC DIET METAL SIGN”和“FAIRY CAKE FLANNEL ASSORTED COLOUR”的相关性分数很高，分别为0.8，这将是一个很好的推荐。

```python
recommendations = get_recommendations(df_items, 'WHITE HANGING HEART T-LIGHT HOLDER')
recommendations
```

| Description | correlation |
|---|---|
| WHITE HANGING HEART T-LIGHT HOLDER | 1.000000 |
| GIN + TONIC DIET METAL SIGN | 0.824987 |
| FAIRY CAKE FLANNEL ASSORTED COLOUR | 0.820905 |
| DOORMAT FAIRY CAKE | 0.483524 |
| TEA TIME PARTY BUNTING | 0.469207 |
| RED HANGING HEART T-LIGHT HOLDER | 0.342551 |
| TEA TIME TEA TOWELS | 0.337001 |
| HEART OF WICKER SMALL | 0.311869 |

然而，以这种方式使用相关性只能告诉我们两个物品之间的关系。为了在成对物品一起购买时找到第三个推荐，我们需要将物品集分组，这将产生许多配对。另一种我们可以识别显著推荐的方法是关联规则挖掘。

关联规则是“如果-那么”语句，有助于展示在各种类型数据库的大型数据集中，数据项之间关系的概率。

关联规则挖掘是将工程数据转化为预测特征的过程，以满足要求或提高机器学习模型的性能。Apriori算法是一种用于在结构化数据集上执行关联规则挖掘的算法。

物品集是交易中的一组物品。大小为3的物品集意味着集合中有3个项目。通常，它可以是任何大小，除非另有说明。

**关联规则**

- 形式：X => Y。
- X 与 Y 相关联。

• X 是“前项”项集，Y 是“后项”项集。
• X 或 Y 中可能包含多个项。

为了从这个小型商业场景的多种可能规则中筛选出有趣的规则，我们将使用以下度量标准：

• 支持度
支持度表示项在数据集中出现的频率。例如，某个产品在商店中的受欢迎程度。

> A 和 B 组合的支持度为，
- P(AB) 或单个 A 的 P(A)

• 置信度
置信度表示规则被发现为真的频率。它表明了规则的可靠性。例如，某人购买牙刷时购买牙膏的可能性有多大。

> 换句话说，置信度是在给定前项的情况下后项的条件概率，
- P(B|A)，其中 P(B|A) = P(AB)/P(A)

• 提升度
提升度是一个度量指标，用于衡量在统计独立的情况下，产品同时出现的置信度比率。例如，在控制另一个产品受欢迎程度的情况下，购买某个产品时购买另一个产品的可能性。
提升度分数小于 1 表示前项和后项是彼此的替代品。这意味着前项的出现对后项的出现有负面影响。提升度分数大于 1 表示前项和后项相互依赖，前项的出现对后项的出现有积极影响。提升度分数小于 1 表示前项和后项是彼此的替代品，这意味着前项的存在对后项有负面影响，反之亦然。

> 考虑关联规则 ``if A then B''。该规则的提升度定义为
- P(B|A)/P(B)，也等于 P(AB)/(P(A)*P(B))。
如公式所示，提升度是对称的，``if A then B'' 的提升度与 ``if B then A'' 的提升度相同。

图 10.17 示例事务数据库

包含 5 个事务和 5 个项的示例数据库

| 事务 ID | 牛奶 | 面包 | 黄油 | 啤酒 | 尿布 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | 1 | 0 | 0 | 0 |
| 2 | 0 | 0 | 1 | 0 | 0 |
| 3 | 0 | 0 | 0 | 1 | 1 |
| 4 | 1 | 1 | 1 | 0 | 0 |
| 5 | 0 | 1 | 0 | 0 | 0 |

• 确信度
确信度分数是一个比率，表示在它们相互依赖的情况下，一个产品出现而另一个产品不出现的概率，与一个产品存在而另一个产品不存在的实际概率之比。它衡量了规则从统计独立性中隐含的强度，例如，如果（橙子）→（苹果）关联的置信度分数为 1.5；那么如果两者之间的关联完全独立，该规则出错的频率将高出 1.5 倍（高出 50%）。

> A -> B 的确信度分数定义为：
- (1 - 支持度(B)) / (1 - 置信度(A -> B))

使用图 10.17 中的这个小例子，我们可以计算规则的支持度、置信度和提升度。
例如，对于规则 {牛奶, 面包} => 黄油，我们可以计算以下度量：

- 支持度 ({牛奶}) = 2/5 = 0.4
- 支持度 ({牛奶, 面包}) = 2/5 = 0.4
- 置信度 ({牛奶, 面包} => 黄油) = 1/2 = 0.5
- 提升度 ({牛奶, 面包} => 黄油) = (1/2) / (2/5) = 1.25

我们可以从这个场景中发现多条规则。例如，在购买牛奶和面包的交易中，如果购买了牛奶，那么顾客也会购买面包。
在下面的例子中，我们将通过分析数据来挖掘良好的关联规则，以识别好的推荐。

```
import numpy as np
df_associations = (df_items >= 1).astype(np.int)
```

我们将使用一个较小的支持度 0.02，因为数据是稀疏的，我们的客户有许多交易和许多商品选项可供购买。设置置信度阈值为 0.5，以便我们选择良好的关联。

```
from mlxtend.frequent_patterns import apriori, association_rules
item = apriori(df_associations, use_colnames=True, min_support=0.02)
item.head()
```

| 支持度 | 项集 |
|---|---|
| 0.039066 | (6 RIBBONS RUSTIC CHARM) |
| 0.025280 | (60 CAKE CASES VINTAGE CHRISTMAS) |
| 0.033871 | (60 TEATIME FAIRY CAKE CASES) |
| 0.025157 | (72 SWEETHEART FAIRY CAKE CASES) |
| 0.040088 | (ALARM CLOCK BAKELIKE GREEN) |

```
rules = association_rules(item, metric = 'confidence', min_threshold=0.5)
rules.head()
```

| 前项 | 后项 | 前项支持度 | 后项支持度 | 支持度 | 置信度 | 提升度 | 杠杆率 | 确信度 |
|---|---|---|---|---|---|---|---|---|
| (ALARM CLOCK BAKELIKE RED) | (ALARM CLOCK BAKELIKE GREEN) | 0.042993 | 0.040088 | 0.026180 | 0.608944 | 15.190043 | 0.024457 | 2.454665 |
| (ALARM CLOCK BAKELIKE GREEN) | (ALARM CLOCK BAKELIKE RED) | 0.040088 | 0.042993 | 0.026180 | 0.653061 | 15.190043 | 0.024457 | 2.758433 |
| (CHARLOTTE BAG PINK POLKADOT) | (RED RETROSPOT CHARLOTTE BAG) | 0.030394 | 0.042297 | 0.021353 | 0.702557 | 16.609974 | 0.020068 | 3.219788 |
| (RED RETROSPOT CHARLOTTE BAG) | (CHARLOTTE BAG PINK POLKADOT) | 0.042297 | 0.030394 | 0.021353 | 0.504836 | 16.609974 | 0.020068 | 1.958151 |
| (CHARLOTTE BAG SUKI DESIGN) | (RED RETROSPOT CHARLOTTE BAG) | 0.036080 | 0.042297 | 0.020740 | 0.574830 | 13.590225 | 0.019214 | 2.252517 |

从之前的分析中，我们可以看到购买 ALARM CLOCK BAKELIKE RED 的人往往也会购买 ALARM CLOCK BAKELIKE GREEN。因此，考虑创建闹钟的折扣组合包以鼓励更多购买可能是有意义的。

此外，我们能够推荐其他类似的产品，帮助客户在相关搜索中挑选更好的产品。这可以通过让客户选择更符合他们需求的产品来提高客户满意度。

在这个例子中，我们将实现一个基于文本的搜索引擎

```
import pandas as pd
df = pd.read_excel("Sales_Marketing/Online Retail.xlsx")
```

在这个例子中，我们将搜索描述与“WHITE HANGING HEART T-LIGHT HOLDER”相似的产品。为此，我们将使用 flair 库将数据集中找到的所有描述转换为文档嵌入，并将其与“WHITE HANGING HEART T-LIGHT HOLDER”的文档嵌入进行比较。

```
from flair.Embeddings import WordEmbeddings, DocumentPoolEmbeddings
from flair.data import Sentence
import torch

# 初始化词嵌入
glove_embedding = WordEmbeddings('glove')

# 初始化文档嵌入，模式 = mean
document_embeddings = DocumentPoolEmbeddings([glove_embedding])
```

首先，我们需要将数据集中的所有描述转换为嵌入。

```
product_description = df["Description"].dropna().unique()

Embeddings = []
for description in product_description:
    # 创建一个示例句子
    sentence = Sentence(str(description))
    # 使用我们的文档嵌入对句子进行嵌入
    document_embeddings.embed(sentence)
    Embeddings.append(sentence.embedding)

Embeddings = torch.stack(Embeddings)
```

现在让我们获取“WHITE HANGING HEART T-LIGHT HOLDER”的文档嵌入。我们将使用余弦相似度来识别前 5 个最相似的描述。在这种情况下，我们可以看到“RED HANGING HEART T-LIGHT HOLDER”和“PINK HANGING HEART T-LIGHT HOLDER”是用户可能感兴趣的其他相关项。

```
# 创建一个示例句子
sentence = Sentence('WHITE HANGING HEART T-LIGHT HOLDER')

# 使用我们的文档嵌入对句子进行嵌入
document_embeddings.embed(sentence)

cos = torch.nn.CosineSimilarity(dim=1)
output = cos(sentence.embedding.unsqueeze(0), Embeddings)
output.argsort(descending=True)
product_description[output.argsort(descending=True)[1:6].cpu()]
```

```
array(['RED HANGING HEART T-LIGHT HOLDER',
       'PINK HANGING HEART T-LIGHT HOLDER', 'BLACK HEART CARD HOLDER',
       'CREAM HANGING HEART T-LIGHT HOLDER',
       'HEART STRING MEMO HOLDER HANGING'], dtype=object)
```

通过各种应用，如潜在客户评分、推荐系统和聊天机器人，人工智能能够帮助简化和优化销售流程，为企业带来更高的生产力和利润。

## 练习

1. 列出销售团队的不同角色和职责。
2. 对于下面销售周期的每个阶段，解释改进每个阶段将如何影响销售过程。
   - 潜在客户开发
   - 建立联系
   - 评估潜在客户
   - 潜在客户培育
   - 提出报价
   - 处理异议
   - 达成交易
   - 交付
3. 列出销售部门面临的三个不同挑战。
4. 对于第 2 点中列出的每个挑战，找出一种人工智能可以用来缓解该问题的方法。

# 第11章
人工智能在市场营销中的应用

## 学习成果

-   理解市场营销部门的角色与职责。
-   能够解释销售团队与市场营销团队在角色上的差异。
-   识别人工智能可应用于市场营销的领域。
-   为客户细分开发人工智能解决方案，并识别品牌与哪些词汇相关联。

## 11.1 市场营销简介

市场营销是将潜在客户吸引到公司产品或服务的过程。市场营销的总体目的是通过沟通产品或服务能带来的益处来说服顾客购买。市场调研帮助企业确定目标受众并理解其需求。基于调研结果，市场营销团队将制定营销策略，即营销的4P：产品、定价、促销和渠道。

市场营销部门负责培养对公司产品的兴趣，同时也负责创建和维护公司形象。市场营销团队的职责范围包括：

1.  **品牌形象与认知**
    品牌形象是客户对品牌的印象，是随着时间逐渐形成的。客户对品牌的认知基于他们与品牌的体验和互动。这些互动可以通过多种方式发生，而不仅仅是购买或使用产品或服务。
    当消费者进行购买时，他们也在购买与该产品或服务相关的形象。因此，品牌需要具有独特性、正面性，并且能被立即识别。品牌传播，如产品包装、广告、口碑营销和其他形式的促销，也可用于提升品牌声誉。

2.  **市场调研**
    市场调研提供理解市场和竞争格局所需的关键信息。了解目标受众如何看待你的企业对于业务扩展至关重要。它可以提供洞察，帮助我们更好地与受众互动、分析我们相对于竞争对手的表现，并指明前进的方向。所有这些洞察都将带来更好的产品开发、广告投资回报率、客户满意度和潜在客户生成。

3.  **开发和传播推广内容**
    内容营销在回答受众疑问的同时，也培养关系、提高转化率并生成潜在客户。如果客户确信他们是在与行业专家打交道，他们就更有可能与公司开展业务。因此，内容营销是证明你的品牌在特定领域知识和可信度的好方法。内容营销有助于建立对品牌的信任，同时提供有用信息，使读者在购买时能做出更明智的选择。

4.  **跟踪趋势和监控竞争对手活动**
    紧跟最新趋势有助于产生更多原创想法，了解哪些趋势受欢迎可能帮助你制作类似内容并保持相关性。通过监控和分析这些趋势，市场营销团队可以找到改进的方法，更好地触达和吸引目标受众。为了保持竞争优势，关注最新的行业趋势并找出如何将其应用到自己的公司非常重要。
    了解竞争对手将使企业能够更好地预测对手的创新，并制定应对策略。关注竞争对手也有助于避免做出糟糕的商业决策。此外，我们可以从他们的失败中吸取教训，避免重蹈覆辙。

5.  **执行营销活动优化**
    改进营销活动可以通过多种方式进行，例如进行搜索引擎优化、提高内容评分、识别更好的目标受众等。通过搜索引擎优化，我们可以提高在线流量，增加产品和服务对更多人的覆盖范围。这将使我们能够产生更多潜在客户，理想情况下会增加销售额。
    内容评分使我们能够通过监控先前单个内容在潜在客户生成和转化方面的表现，来评估和衡量一篇内容的潜力。提高内容质量对于营销活动的成功至关重要，并有助于改善与受众的互动。

### 11.1.1 销售与市场营销

销售和市场营销团队似乎有许多相似的目标，例如获得更多潜在客户、将这些潜在客户转化为新客户以及尽可能多地赚钱。虽然这两个部门必须合作才能成功实现目标，但存在一些关键差异。

1.  **目标：** 市场营销专注于激发对企业产品或服务的兴趣，而销售团队旨在说服潜在客户进行购买。
2.  **方法：** 销售团队通常使用更个人化的互动方式联系潜在客户，例如展会交流、面对面会议、陌生电话拜访和零售互动。市场营销策略通常采用更非个人化的方式，例如印刷和电视广告、社交媒体营销、电子邮件营销、搜索引擎优化和数字营销。
3.  **范围：** 销售绩效指标侧重于完成短期配额，而市场营销目标通常关注长期的宏观目标。
4.  **职责：** 销售团队负责销售现有产品和服务。而市场营销团队可能通过提供市场调研获得的洞察，并将其转化为对目标人群有吸引力的产品特性，从而参与到产品开发过程中。
5.  **工具：** 销售部门通过使用CRM软件（客户关系管理）来管理销售周期、组织与潜在客户的沟通并确定任务优先级。另一方面，市场营销部门主要利用营销自动化软件来管理其数字和电子邮件营销活动，并跟踪营销合格的潜在客户。

## 11.2 人工智能在市场营销中的应用

如今，人工智能和机器学习处于广告领域的前沿。这主要是因为这些技术提供了将营销工具和数据集转化为有价值的营销洞察的机会，这将有助于公司提高投资回报率。在内容营销方面，如果公司不实施使用人工智能的营销解决方案，就有失去市场优势的风险。

人工智能使组织能够从在线活动中提取关于其关注者的洞察，这有助于他们向合适的受众推送更相关的内容和广告。此外，机器学习和自然语言处理可以帮助我们收集关于客户正在寻找什么的洞察，并分析他们在社交媒体资料上发布的内容。

人工智能的使用也可能使市场营销团队能够通过建议的回复快速回复这些客户，同时保持相关性和帮助性。博客发布和内容创作也可以通过人工智能生成想法和创建内容来辅助。

## 5. 开发一个帮助回答客户查询并将对话流程引导至不同销售团队的聊天机器人。

假设你在一家销售美容产品的公司工作。该公司销售针对不同年龄组和性别的护肤品、沐浴露、洗发水和化妆品。

在这个练习中，尝试运用你目前所学的知识，开发一个能够：

-   将潜在买家引导至相关的销售团队。
-   帮助回答潜在客户的常见问题。
-   与销售人员安排会议。

## 参考文献

1.  Alagh H (2022) 7 Ways to Shorten the Sales Cycle Using Customer Experience Automation. https://yellow.ai/customer-experience/enhance-sales-cycle-with-cx-automation/. Accessed 27 Apr 2023
2.  Ashydv (2019) Leads dataset. In: Kaggle. https://www.kaggle.com/datasets/ashydv/leads-dataset. Accessed 27 Apr 2023
3.  Brian A (2020) How Artificial Intelligence in Sales is Changing the Selling Process. https://www.ai-bees.io/post/how-artificial-intelligence-in-sales-is-changing-the-selling-process. Accessed 27 Apr 2023
4.  Brudner E (2021) Salespeople Only Spent One-Third of Their Time Selling Last Year [Infographic]. https://blog.hubspot.com/sales/salespeople-only-spent-one-third-of-their-time-selling-last-year. Accessed 27 Apr 2023
5.  James O, Kristina M, David E (2011) Harvard Business Review. https://hbr.org/2011/03/the-short-life-of-online-sales-leads. Accessed 27 Apr 2023
6.  Mackenzie (2020) What is Lead Scoring? and Why It’s Important to Sales Success. https://evenbound.com/blog/what-is-lead-scoring. Accessed 27 Apr 2023
7.  Muñoz A (2021) How Recommendation Systems Can Boost Sales | Sales Layer. https://blog.saleslayer.com/recommendation-systems-ecommerce. Accessed 27 Apr 2023

## 11.3 人工智能在市场营销中的应用

### 11.3.1 客户细分

客户细分是将客户划分为具有相似特征的较小群体的过程，其目的是为了进行市场营销。

客户细分的前提是，如果营销活动针对特定的、较小的群体，并传递与这些客户相关的信息，鼓励他们购买产品，那么营销效果会更好。

此外，公司还希望更深入地了解消费者的品味和需求，以确定每个客户群体最看重什么。这些信息将有助于更精准地将营销材料投放给相关群体。

在确定客户细分实践时，需要考虑许多因素，例如人口统计、地理位置、心理特征和行为属性。

我们将使用的数据集可以从链接[3]获取：
https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

该数据集包含访问特定超市商场的客户信息。他们的消费习惯信息是从会员卡注册和消费习惯中收集的。消费评分是根据已知的客户行为、偏好和购买数据分配给客户的。我们这里的任务是为营销团队提供关于不同客户群体的洞察，并描述他们的消费习惯，以便进行有针对性的广告活动。

```python
import os, warnings
warnings.filterwarnings("ignore")
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
from sklearn.preprocessing import StandardScaler, MinMaxScaler
from scipy.cluster import hierarchy
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score
```

```python
cust = pd.read_csv('Sales_Marketing/Mall_Customers.csv', sep=',')
cust.rename(columns={"Annual Income (k$)": "Annual Income", "Spending Score (1-100)": "Spending Score"}, inplace=True)
print("There are {:,} observations and {} columns in the data set.".format(cust.shape[0], cust.shape[1]))
print("There are {} missing values in the data.".format(cust.isna().sum().sum()))
cust.head()
```

数据集中有200个观测值和5列。
数据中有0个缺失值。

| CustomerID | Gender | Age | Annual Income | Spending Score |
|---|---|---|---|---|
| 0 | 1 | Male | 19 | 15 | 39 |
| 1 | 2 | Male | 21 | 15 | 81 |
| 2 | 3 | Female | 20 | 16 | 6 |
| 3 | 4 | Female | 23 | 16 | 77 |
| 4 | 5 | Female | 31 | 17 | 40 |

```python
cust.drop('CustomerID', axis=1, inplace=True)
pd.DataFrame(cust.describe()).style.set_caption("Summary Statistics of Numeric Variables")
```

<pandas.io.formats.style.Styler at 0x1813d5da820>

```python
cust['Gender'] = ['Women' if i == 'Female' else 'Men' for i in cust.Gender]
pd.DataFrame(cust.select_dtypes('object').describe().T).style.set_caption("Summary Statistics of Categorical Variables")
```

<pandas.io.formats.style.Styler at 0x1815edc7eb0>

```python
import matplotlib.pyplot as plt
import seaborn as sns

# Create a subplot with multiple plots
fig, axs = plt.subplots(1, 4, figsize=(20, 5))
axs = axs.ravel()

# Plot histograms for all columns
for i, column in enumerate(cust.columns):
    sns.histplot(cust[column], ax=axs[i])
    axs[i].set_title(column)

plt.tight_layout()
plt.show()
```

![](img/bceb168784e25043b055828414392650_219_0.png)

```python
# K-Means Clustering
clust_df = cust.copy()
clust_df['Gender'] = [1 if i == "Women" else 0 for i in clust_df.Gender]

k_means = list()
max_silhouette_score = -np.inf
best_cluster_number = 2
for n_clusters in range(2,10):
    km = KMeans(n_clusters=n_clusters, init='k-means++', random_state=21).fit(clust_df)
    kmeans = KMeans(init='k-means++', n_clusters = n_clusters, n_init=100)
    kmeans.fit(clust_df)
    clusters_customers = kmeans.predict(clust_df)
```

```python
silhouette_avg = silhouette_score(clust_df, clusters_customers)
print('number of clusters: {}, silhouette score: {:<.3f}'.format(n_clusters, silhouette_avg))

if silhouette_avg > max_silhouette_score:
    best_cluster_number = n_clusters
    max_silhouette_score = silhouette_avg
print("Best silhouette score: {0}, Recommended number of clusters: {1}".format(max_silhouette_score, best_cluster_number))
```

```
number of clusters: 2, silhouette score: 0.293
number of clusters: 3, silhouette score: 0.384
number of clusters: 4, silhouette score: 0.405
number of clusters: 5, silhouette score: 0.444
number of clusters: 6, silhouette score: 0.452
number of clusters: 7, silhouette score: 0.441
number of clusters: 8, silhouette score: 0.428
number of clusters: 9, silhouette score: 0.414
Best silhouette score: 0.45205475380756527, Recommended number of clusters: 6
```

根据轮廓系数，算法似乎推荐6个聚类。让我们根据原始特征绘制聚类图，以可视化其如何对数据进行聚类。

```python
km = KMeans(n_clusters=best_cluster_number, init='k-means++', random_state=21).fit(clust_df)
km_pred = km.fit_predict(clust_df)
plot_km=clust_df.copy()
plot_km['K-Means Cluster'] = km_pred
plot_km=plot_km.sort_values(by='K-Means Cluster')

# Plot of clusters
plt.figure(0)
for cluster_id in range(best_cluster_number):
    plt.scatter(plot_km[plot_km["K-Means Cluster"] == cluster_id]["Spending Score"],
                plot_km[plot_km["K-Means Cluster"] == cluster_id]["Annual Income"])
plt.legend(["Cluster {0}".format(i) for i in range(best_cluster_number)])
plt.xlabel("Spending score")
plt.ylabel("Annual Income")
plt.figure(1)
for cluster_id in range(best_cluster_number):
    plt.scatter(plot_km[plot_km["K-Means Cluster"] == cluster_id]["Spending Score"],
                plot_km[plot_km["K-Means Cluster"] == cluster_id]["Gender"])
plt.legend(["Cluster {0}".format(i) for i in range(best_cluster_number)])
plt.xlabel("Spending score")
plt.ylabel("Gender")
plt.figure(2)
for cluster_id in range(best_cluster_number):
    plt.scatter(plot_km[plot_km["K-Means Cluster"] == cluster_id]["Spending Score"],
                plot_km[plot_km["K-Means Cluster"] == cluster_id]["Age"])
plt.legend(["Cluster {0}".format(i) for i in range(best_cluster_number)])
plt.xlabel("Spending score")
plt.ylabel("Age")
plt.show()
```

![](img/bceb168784e25043b055828414392650_221_0.png)

![](img/bceb168784e25043b055828414392650_222_0.png)

![](img/bceb168784e25043b055828414392650_222_1.png)

看起来6个聚类能很好地表达数据。使用年收入属性时，5个聚类似乎很清晰，但当查看年龄属性时，聚类2和4的中心聚类可以进一步细分为2个更明显的聚类。让我们绘制这两个属性的图。

```python
for cluster_id in range(best_cluster_number):
    plt.scatter(plot_km[plot_km["K-Means Cluster"] == cluster_id]["Annual Income"],
                plot_km[plot_km["K-Means Cluster"] == cluster_id]["Age"])
plt.legend(["Cluster {0}".format(i) for i in range(best_cluster_number)])
plt.xlabel("Annual Income")
plt.ylabel("Age")
plt.show()
```

![](img/bceb168784e25043b055828414392650_223_0.png)

因此，我们可以将客户聚类为6种类型：

- 聚类0：年轻且低收入（高消费评分）
- 聚类1：年长且高收入（低消费评分）
- 聚类2：年长且中等收入（平均消费评分）
- 聚类3：年轻且高收入（高消费评分）
- 聚类4：年轻且中等收入（平均消费评分）
- 聚类5：年长且低收入（低消费评分）

在这个例子中，我们演示了如何根据客户属性进行客户细分。通过这种方式，我们能够更好地描绘不同类型的客户，并描述他们的消费习惯，以便营销团队更好地了解他们的受众画像，并创建更有针对性的广告。例如，我们可以为日常必需品创建促销活动，通过追求销量来吸引特定的老年人群体，因为他们消费较少。另一方面，我们可以专注于向年轻客户推广可能更贵但更有吸引力的生活方式产品，因为他们更愿意消费。

### 11.3.2 分析品牌联想

在本例中，我们将尝试识别人们将哪些词语与特定品牌联系起来，并与其他品牌进行比较。这有助于识别构成品牌身份的差异化特征，也有助于营销人员了解其品牌知名度宣传活动的效果。我们将通过训练一个逻辑回归模型来区分不同品牌，并识别出对识别特定品牌最具影响力的词语来实现这一目标。

```python
from sklearn.feature_extraction.text import TfidfTransformer
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import confusion_matrix, balanced_accuracy_score
from sklearn.feature_extraction.text import CountVectorizer
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize
```

让我们导入数据集。

```python
reviews = pd.read_csv("Sales_Marketing/car_5_brands.csv")
reviews.head()
```

| 未命名: 0 | 评分 | 汽车年份 | 品牌名称 | 日期 | 评论 |
|---|---|---|---|---|---|
| 0 | 5.0 | 2018 | 奥迪 | 2018-07-11 | 最佳全能跨界SUV 我没有... |
| 1 | 5.0 | 2018 | 奥迪 | 2018-06-24 | 最好的车 这是一辆很棒的车。技术... |
| 2 | 5.0 | 2018 | 奥迪 | 2018-05-20 | 超值购买 做好你的功课 |
| 3 | 5.0 | 2018 | 奥迪 | 2017-12-07 | 有趣的车 驾驶体验很棒。充满科技感。稳... |
| 4 | 5.0 | 2018 | 奥迪 | 2017-10-25 | 最佳豪华SUV，拥有完美的舒适/运动平衡... |

现在，我们将通过将品牌映射为整数类别来准备品牌标签。

```python
label_map = {brand: idx for idx, brand in enumerate(reviews["brand_name"].unique())}
reviews["brand_labels"] = reviews["brand_name"].map(label_map)
```

接下来，我们将删除所有空评论。

```python
reviews.dropna(subset=['review'], inplace=True)
```

删除所有包含数字的标记，因为它们通常不能很好地描述品牌。

```python
reviews["processed_text"] = reviews["review"].apply(lambda row: " ".join([word for word in row.split(" ") if word.isalpha()]))
```

我们还将预测并删除名词，因为我们感兴趣的是能够定义品牌（而非其产品和服务）的词语。

```python
reviews["processed_text"] = reviews["processed_text"].apply(lambda row: " ".join([i[0] for i in nltk.tag.pos_tag(word_tokenize(row)) if not i[1].startswith('NN')]))
```

现在我们需要移除停用词、品牌名称、将单词转换为小写，并使用CountVectorizer来统计每个单词的出现次数。然后我们可以将数据分割为训练集和测试集。

```python
docs=reviews["processed_text"].tolist()
stop_words = stopwords.words('english')
[stop_words.append(i.lower()) for i in reviews["brand_name"].unique()]

cv=CountVectorizer(max_df=0.90, lowercase=True, stop_words=stop_words)
word_count_vector=cv.fit_transform(docs)

X_train, X_test, y_train, y_test = train_test_split(word_count_vector, reviews["brand_labels"], test_size=0.2, random_state=42)
```

让我们检查一下类别计数。

```python
np.unique(y_train, return_counts=True)
```

```
(array([0, 1, 2, 3, 4], dtype=int64),
 array([4839, 4895, 3436, 6454, 5926], dtype=int64))
```

看起来相对平衡。现在我们将应用TF-IDF来提取术语的重要性并训练模型。

```python
tfidf_transformer=TfidfTransformer(smooth_idf=True,
use_idf=True)
tfidf_x_train = tfidf_transformer.fit_transform(X_train)
model1 = LogisticRegression(max_iter=1000)
model1.fit(tfidf_x_train, y_train)
tfidf_x_test = tfidf_transformer.transform(X_test)
y_pred = model1.predict(tfidf_x_test)
cm=confusion_matrix(y_test, y_pred)
acc=balanced_accuracy_score(y_test, y_pred)
print('Accuracy of a simple linear model with TFIDF is .... {:.2f}%'.format(acc*100))
```

使用TF-IDF的简单线性模型的准确率是 .... 29.52%

看起来我们可以以30%的准确率对品牌进行分类，这高于5个品牌随机猜测的20%。请记住，我们已经移除了大多数容易区分的词语，例如特定品牌的产品和物品。现在让我们看看哪些词语与特定品牌更相关。

```python
for brand, brand_idx in label_map.items():
    idx = model1.coef_[brand_idx].argsort()[::-1][0:25]
    print(brand, np.array(cv.get_feature_names())[idx])
    print()
```

奥迪 ['quattro' 'turbo' 'avant' 'german' 'tiptronic' 'timing' 'tie' 'understated' 'wheel' 'snowy' 'virtual' 'supercharged' 'glued' 'headlight' 'manual' 'quatro' 'settled' 'silly' 'magnetic' 'premium' 'automotive' 'wait' 'subtle' 'quart' 'given']

雷克萨斯 ['hybrid' 'quiet' 'hesitates' 'ls' 'smooth' 'older' 'rides' 'floating' 'luxurious' 'present' 'advised' 'remote' 'smoothest' 'complained' 'gs' 'reliable' 'leasing' 'negative' 'pebble' 'listed' 'soft' 'dropped' 'forever' 'annoying' 'suitable']

英菲尼迪 ['tech' 'intelligent' 'searched' 'airbag' 'watching' 'dvd' 'uneven' 'touring' 'spacious' 'dependable' 'bring' 'catalytic' 'falling' 'held' 'reasonable' 'owed' 'poor' 'secret' 'trade' 'fight' 'leased' 'stand' 'confidently' 'rotate' 'admiring']

宝马 ['idrive' 'ultimate' 'xdrive' 'flat' 'convertible' 'steptronic' 'hugs' 'manual' 'active' 'wow' 'provide' 'throttle' 'assembly' 'classic' 'polarized' 'window' 'cup' 'master' 'bavarian' 'ordered' 'cooling' 'cold' 'balanced' 'handled' 'automatic']

梅赛德斯-奔驰 ['mercedes' 'amg' 'airmatic' 'matic' 'retractable' 'electrical' 'ml'
 'benz' 'diesel' 'tall' 'mb' 'solid' 'fails' 'raise' 'classic' 'clk'
 'breaking' 'safest' 'half' 'repair' 'various' 'modern' 'repaired'
 'updated' 'sophisticated']

对于排名靠前的词语，我们可以识别出人们与品牌相关联的描述性词语。
奥迪更常与涡轮增压和增压等词语相关联。
雷克萨斯更常与安静、平顺和豪华等词语相关联。
英菲尼迪更常与智能、宽敞和可靠等词语相关联。
宝马更常与终极和敞篷等词语相关联。
梅赛德斯-奔驰更常与最安全、现代和精致等词语相关联。

## 练习

1. 列出营销部门至少三个不同的角色和职责。
2. 列出销售团队和营销团队在以下每个方面的区别：
   - 目标
   - 方法
   - 范围
   - 职责
   - 使用的工具
3. 识别人力资源部门面临的三个不同挑战。
4. 对于第3点中列出的每个挑战，找出一种人工智能可能用于缓解该问题的方法。
5. 为银行的潜在定期存款客户预测一个营销线索评分。
   我们将使用此数据集[1]：
   https://www.kaggle.com/datasets/janiobachmann/bank-marketing-dataset
   此数据集包含关于先前联系过的各种潜在客户的信息，以及他们最终是否开设了存款账户。
   在本练习中，尝试使用你目前所学的知识来开发一个模型，该模型可以提供营销线索评分，以帮助营销人员识别适合定向广告的潜在客户。
6. 对汽车客户进行客户细分。
   我们将使用此数据集[2]：
   https://www.kaggle.com/datasets/akashdeepkuila/automobile-customer
   此数据集包含关于各种汽车客户的信息。
   在本练习中，丢弃提供的细分分组，并尝试使用你目前所学的知识来开发一个模型，该模型可以将客户细分为不同的群体，以实现更好的定向营销。

## 参考文献

1. Bachmann JM (2017) 银行营销数据集。 https://www.kaggle.com/datasets/janiobachmann/bank-marketing-dataset
2. Kuila A (2021) 汽车客户。 https://www.kaggle.com/datasets/akashdeepkuila/automobile-customer
3. Vjchoudhary7 (2018) 商场客户细分数据。见于：Kaggle。 https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python. 访问于 2023年4月27日

# 第12章
## 人工智能在供应链管理中的应用

![](img/bceb168784e25043b055828414392650_229_0.png)

## 学习成果

- 理解供应链部门的角色和职责。
- 能够解释供应链周期的各个部分。
- 能够列举供应链模型的例子。
- 能够定义什么是牛鞭效应。
- 能够列举订单数量产生波动的潜在原因。
- 推荐减少牛鞭效应的方法。
- 识别人工智能可以应用于供应链管理的方式。
- 开发用于需求预测、自动化质量保证、预测交货时间和优化配送的人工智能解决方案。

## 12.1 供应链管理简介

### 12.1.1 供应链定义

供应链是公司内部以及不同公司之间一系列相互关联的流程，涵盖了从原材料到最终客户的整个供应和运营链条[4]。

供应链管理是一套用于高效整合供应商、制造商、仓库和商店的方法，以便以正确的数量、在正确的时间生产和分销商品，从而在满足服务水平要求的同时最小化整个系统的成本。

通过优化供应链，企业可以减少额外开支并加快产品交付给消费者的速度。这是通过对内部库存、内部制造、分销渠道、销售和供应商库存进行更严格的控制来实现的。

### 供应链循环

如图12.1所示，供应链循环包含5个运营环节：计划、采购、制造、交付和退货。

1.  **计划**
供应链管理（SCM）流程通常始于计划，以使供应与客户及生产预期保持一致。企业需要预测其在供应链流程各环节对原材料可用性和数量的未来需求，以及相关设备的能力和限制，还有所需员工的数量。大型组织通常依赖企业资源规划（ERP）系统模块来汇总数据并制定这些计划。

2.  **采购**
有效的供应链管理运营主要依赖于可靠的供应商关系。采购需要与供应商合作，以获取生产过程所需的原材料。企业可以提前规划并与供应商合作采购商品。然而，不同企业有不同的采购需求。通常，供应链管理采购涉及确保：
-   原材料满足制造商品所需的生产要求。
-   支付的价格符合市场预期。
-   供应商有能力在不可预见的情况下发送紧急物资。
-   供应商有按时交付高质量产品的记录。

当企业处理易腐商品时，供应链管理至关重要。在采购材料时，企业应考虑交货周期以及供应商满足这些要求的能力。

3.  **制造**
供应链管理的核心在于企业通过投入能源、时间和其他资源，将原材料转化为新产品的最终产品是制造过程的结果，尽管它并非供应链管理的最后一步。
制造过程可以细分为组装、测试、检验和包装等任务。在生产过程中，企业必须注意浪费和其他可能导致偏离计划的可控因素。例如，如果由于员工培训不足，公司使用了比计划和采购更多的原材料，该组织必须解决此问题或重新审视供应链管理的先前阶段。

4.  **交付**
一旦产品生产完成并完成销售，企业必须将其交付给客户。由于此时客户尚未与产品互动，分销通常被视为影响企业品牌形象的重要因素。拥有良好供应链管理程序的组织拥有可靠的物流资源和分销渠道，以确保货物及时、无风险且经济高效地运输。这包括在一种运输方式暂时不可用时，拥有备用分销方式或多种分销方式。

5.  **退货**
供应链管理的最后环节是支持产品和客户退货。当客户必须退货时情况很糟糕，而当退货是由于公司方面的错误时则更糟。此过程被称为逆向物流，组织必须有能力处理退货产品并适当退款。无论退货原因如何，是产品召回还是客户不满意，都必须执行退货并纠正根本问题。
许多人将客户退货视为客户与企业之间的一种接触形式。然而，企业之间为确定缺陷原因而进行的沟通对于客户退货流程的成功至关重要。如果不解决客户退货的根本原因，后续的退货很可能会继续发生。

### 12.1.2 供应链模型类型

供应链管理因公司而异。每个组织的供应链管理流程都由其自身的目标、限制和优势塑造。通常，企业可以利用六种主要模型来指导其供应链管理活动。

-   **持续流模型**
这种模型是较经典的供应链策略之一，通常最适合成熟的行业。持续流方法依赖于公司反复生产相同产品，并预期消费者需求波动最小。
-   **敏捷模型**
这种模型非常适合需求不可预测或产品按订单生产的企业。这种方法促进了适应性，因为公司可能随时有特殊需求，必须准备好相应地调整。该模型通常适用于生命周期短、需要快速周转的产品。
-   **快速模型**
当使用快速链模型时，企业旨在利用趋势，快速生产商品，并确保所有产品在趋势结束前售罄。
-   **灵活模型**
灵活模型对季节性企业最为有效。一些企业在旺季可能有显著更高的需求，而另一些企业可能需求量很小。灵活的供应链管理形式有助于提高或降低产量。
-   **高效模型**
对于在利润率极低的行业运营的企业，最高效的供应链管理技术可能提供竞争优势。这包括设备和机械的优化利用，以及库存管理和订单处理。
-   **定制模型**
如果上述模型都不能满足公司需求，它总是可以选择定制模型。这通常出现在具有严格技术标准的高度专业化行业，例如汽车行业。

### 12.1.3 牛鞭效应

供应链中的各方，如客户、供应商、制造商和商家，对供应链的控制力有限，但他们的活动会影响其他所有人[1]。当这些方试图应对需求变化时，涟漪效应会沿着供应链传播。这种效应被称为牛鞭效应。该现象得名于牛鞭的运动，其中手腕的轻微动作会导致鞭梢产生更大、不受控制的运动。

当供应链中的每一方都逐步放大最初微小的需求增长，导致需求失控时，就会发生牛鞭效应。供应链中的每个参与者都用过量的原材料需求来过度补偿这种需求，从而导致产量增加、需求预测错误和库存不均衡。

### 12.1.4 订单波动的原因

-   **结构性**
    -   **订单批量**：为了简化，供应链成员可能会将订单四舍五入，或者等到特定日期才下订单，这使得需求预测变得困难。
    -   **促销**：折扣、促销和其他特价活动会影响正常需求，并可能导致错误的估计，因为买家试图调整其通常的预测指标以适应这些交易。
    -   **长交货周期**：如果补货商品需要很长时间才能到达卖家，它将无法与需求同步，并阻碍卖家满足客户需求的能力。
-   **行为性**
    -   **短缺博弈**：当上游库存变低时，零售商和供应商会订购更大量的货物并建立自己的库存，以确保他们能够满足需求，这通常会损害整个供应链。
    -   **对积压订单的过度反应**：满足客户需求通常需要额外的选择，例如店内提货和直接从供应商发货。这些不同的要求可能会使供应链变得更加复杂，也可能增加备货的压力。试图确保所有可能选择的供应可能导致库存过剩。
    -   **对空库存的恐惧**：供应链成员可能担心库存空空如也并因此失去客户。在高需求下，他们可能会下过多的订单并导致牛鞭效应。

### 12.1.5 减少牛鞭效应

牛鞭效应加剧的原因是供应链利益相关者缺乏对买家为何增加需求的全面了解。提高全链可见性可以帮助每个人理解需求变化的背景。例如，订单的增加可能归因于促销、季节性需求或其他原因。成员可以识别过度反应的潜在原因，并在情况失控之前解决它们。
拥有精确、最新的需求信息是应对牛鞭效应的最佳方法[8]。为此，我们必须从预测驱动的订单系统转向一个能够与供应链合作伙伴共享信息，从而完全了解实际客户需求的系统。看板系统、供应商管理库存（VMI）、战略供应链合作伙伴关系、精益管理、实时信息共享和准时制库存补充系统是全球众多企业为应对牛鞭效应、建立需求驱动型供应链所采用的一些常见措施。

- **供应商管理库存**
VMI项目使供应商能够实时获取下游合作伙伴的销售和预测数据。结合预设的最低/最高货架库存等参数，算法通过机器学习分析这些数据，生成补货建议。通过运用VMI，供应商不再需要等待零售商或分销商库存耗尽才进行补货。相反，企业可以规划在最佳时间安排新货运输，以避免缺货和库存积压。

- **看板系统**
看板是一种优化供应链的工具，组织可以利用它来提高生产力。它是一种精益或准时制生产方法，仅在需要时补充必要的零部件和库存。这使企业能够在减少库存的同时提高生产力。

- **战略供应链合作伙伴关系**
通过寻找本地供应商来缩短产品的必要运输距离，可以减少交货周期和成本。这种方法并非总是可行，但总有可能找到可靠、快速的合作伙伴来帮助缩短交货周期。战略协作涉及与合作伙伴共同努力，提高预测准确性、加强联系，并在问题发生之前就加以预防。统一关键绩效指标（KPI）和其他绩效衡量标准有助于确保所有人目标一致。强有力的合作是抵御牛鞭效应最有效的保障之一，而牛鞭效应通常是由分散的库存管理实践引起的。

- **精益管理**
精益供应链管理旨在最大限度地减少浪费，从而节约成本。精益战略强调高效、简化的流程，并消除任何不为面向客户的产品或服务增加价值的环节。精益供应链管理优先考虑可靠性和可预测性，而非适应性和灵活性。

- **实时信息共享**
为了减轻“牛鞭效应”的影响，供应链中的参与者应协调其行动。在这种情况下，信息共享至关重要，因为它让不同的团队能够协同工作，并看到比他们各自控制的部分更广阔的供应链图景。在日益全球化的供应链中，协作至关重要，因为物品可能跨越国界并经过众多企业。

- **准时制库存补货系统**
准时制库存管理确保库存恰好在制造或满足消费者需求时到达，不早不晚。其目标是消除浪费并提高运营效率。这需要与可靠的供应商签订长期合同，因为主要关注点是频率和质量，而非价格。准时制是精益管理的一个例子。在准时制中，制造或服务系统的所有组成部分，包括人员，都被整合在一起。它们相互依存，共同致力于产生良好成果。

通过整合上述一种或多种方法和管理理念，我们不仅可以减轻供应链中的牛鞭效应，还能从改善的长期战略联盟中获益。

## 12.2 人工智能在供应链管理中的应用

人工智能在供应链管理中有许多用例，并能推动供应链多个环节的进步[7]。这些应用包括：

1.  **后台自动化**
    通过将对话式人工智能与机器人流程自动化（RPA）相结合，可以实现文档处理等劳动密集型和重复性任务的自动化。
2.  **物流自动化**
    人工智能和自动化流程也有助于改善供应链物流。对运输自动化技术（如无人驾驶卡车）的大量投资，将能够提高我们供应链的效率和规模。
3.  **仓库自动化**
    由人工智能赋能的技术（如协作机器人）支持的自动仓库管理，提高了仓库的效率、生产力和安全性。
4.  **自动化质量检查**
    人工智能驱动的计算机视觉系统可以辅助进行产品质量检查。由于这些系统不会疲劳，它们可以提高质量保证过程中的生产力和准确性。通过运用计算机视觉，可以自动检测缺陷，从而实现产品检测的自动化并提升产品质量。
5.  **自动化库存管理**
    具备计算机视觉和人工智能/机器学习能力的机器人可用于自动化库存管理中的重复性操作，例如实时库存扫描。此类库存扫描机器人也可用于零售业务。然而，在实施此类解决方案之前，分析其可行性并评估其长期效益非常重要。
6.  **库存优化**
    通过分析历史需求和供应数据及模式，人工智能驱动的系统可以帮助确定理想的库存水平。
7.  **区域性预测**
    供应链人工智能还可以提供全面的区域需求数据，以帮助企业管理层做出更好的决策。例如，每个地区都有自己的节日、假期、时尚潮流等。人工智能驱动的预测系统可以通过采用特定区域的参数，帮助根据区域特定需求定制履行流程。
8.  **牛鞭效应预防**
    牛鞭效应是供应链管理中一个重大的关注点。这是因为供应链一端的微小变化在向上游/下游传递时会被放大。通过整合从客户、供应商、制造商和分销商收集的数据，人工智能驱动的预测解决方案可以帮助缓解需求和供应波动，从而调控牛鞭效应。这将有助于减少缺货和积压订单。
9.  **改进供应商选择**
    人工智能赋能的供应商关系管理（SRM）软件可以根据价格、采购历史、可持续性等因素帮助进行供应商选择。人工智能驱动的系统还可以协助跟踪、分析和评估供应商绩效数据。
10. **改善供应商沟通**
    RPA和其他人工智能驱动的工具有助于自动化典型的供应商沟通，例如发票共享和付款提醒。这些活动的自动化有助于避免延误，例如忘记按时向供应商付款，这可能会对运输和产出产生不利影响。
11. **更绿色的运输物流**
    利用交通、道路封闭和天气等因素，人工智能驱动的系统可以通过减少行驶距离来帮助优化运输路线。例如，人工智能可用于优化车辆路线并减少燃料消耗，从而降低排放并增强可持续性。
12. **更绿色的仓储**
    通过运用人工智能维持理想的库存水平，可以最大限度地减少与过量库存存储和运输相关的碳排放。智能能源使用解决方案也有助于减少与仓库能源消耗相关的温室气体排放。
13. **路线优化**
    利用人工智能可以找到并规划更短、更具成本效益的路线，通过建议更好的路线来帮助优化并降低所产生的成本。还可以进行实时路线建议，以帮助减少天气和交通拥堵等道路状况带来的影响。
14. **资源分配**
    人工智能还可以通过考虑供应链不同环节的生产和需求，帮助自动化资源规划需求，从而最大限度地减少交付次数和物流运输所需时间。

## 12.3 人工智能在供应链管理中的应用

### 12.3.1 带有异常检测的需求预测

人工智能在需求预测中的应用有助于预测微观和宏观趋势，用于优化待生产商品的数量，并帮助确定应从供应商处采购的原材料数量。这将通过生成更准确的消费者需求和供应估算，帮助减少因过度或不足生产带来的牛鞭效应。

当实际需求显著高于或低于预测值时，系统也能标记出异常需求。这将使管理者能够判断该影响是源于长期趋势还是短期波动，从而指导未来的预测。

通过在需求预测中使用人工智能，组织能够快速、准确地捕捉消费者行为的宏观和微观趋势，并减少对需求变化驱动因素做出反应所需的时间，从而为组织带来更高的盈利能力。

在这个示例中，我们将使用 `pytrends` 库提取 2017 年 1 月 1 日至 2022 年 1 月 1 日期间全球关于防晒霜的 Google 趋势数据。这将为我们提供对特定类型产品兴趣度的估算。

```python
import pytrends
from pytrends.request import TrendReq
import pandas as pd
```

```python
tr = TrendReq(hl='en-US', tz=360)
tr.build_payload(kw_list = ["sunscreen"], cat=0, timeframe='2017-01-01 2022-01-01', geo='', gprop='')
```

`tr.interest_over_time()` 返回一个 pandas dataframe 对象。我们将重置索引，使索引对应于行号。我们将使用 `head` 打印前几行，以可视化数据框的样子。

```python
df = tr.interest_over_time().reset_index()
df.head()
```

```
date  sunscreen  isPartial
0 2017-01-01         11      False
1 2017-01-08         12      False
2 2017-01-15         11      False
3 2017-01-22         10      False
4 2017-01-29         11      False
```

```python
# df = pd.read_csv("Sunscreen_Google_Trends.csv")
```

如你所见，数据包含了防晒霜搜索的相对数量，其中 100 代表搜索量最高的日期，0 代表搜索量最低的日期。我们可以绘制此图来可视化需求随时间的变化情况。

```python
plt.plot(df["sunscreen"])
plt.show()
```

![](img/bceb168784e25043b055828414392650_238_0.png)

从图中我们可以看到，防晒霜的搜索量随时间推移而增加，并呈现出某种年度季节性，这很可能是因为在一年中阳光最强烈的夏季月份，对防晒霜的需求更高。

接下来，我们将数据分为训练集和测试集，其中测试集是我们提取的最后 20% 的日期数据。

```python
from statsmodels.tsa.api import SimpleExpSmoothing, Holt, ExponentialSmoothing
from sklearn.metrics import mean_squared_error
import matplotlib.pyplot as plt
import numpy as np

n_row=len(df)
train_row = int(0.8 * n_row)
train = df[0:train_row]
test = df[train_row:]
```

让我们使用从收集到的数据中观察到的加法趋势和乘法季节性来训练我们的模型。

```python
model = ExponentialSmoothing(train["sunscreen"],
    trend='add', seasonal='mul', seasonal_periods=52).fit()
pred = model.forecast(len(test))
```

```python
# model = ExponentialSmoothing(train["sunscreen"],
#     trend='add').fit()
# pred = test.copy()
# pred['Holt_Winter'] = model.forecast(len(test))
# pred = pred.dropna()
print(mean_squared_error(pred, test["sunscreen"])**0.5)

plt.plot(train["sunscreen"])
plt.plot(test["sunscreen"])
plt.plot(pred)
plt.show()
```

```
10.310581438285055
```

![](img/bceb168784e25043b055828414392650_239_0.png)

从图中看，我们的模型表现相对良好。我们可以使用此模型来预测防晒霜需求随时间的增长。然而，一年中某些时候的需求显著高于我们的预测。

此类情况可以通过应用于我们模型的异常检测方法标记出来，以便组织评估趋势变化是否值得关注。

在这个示例中，我们将使用 Brutlag 算法进行异常检测，以补充 Holt-Winters 时间序列 [2]。

置信区间是用于分类数据点是否被视为异常的区间。当数据点高于上界或低于下界时，它们被视为异常。Brutlag 算法的置信区间如下 [2]：

$$\hat{y}_{max_t} = L_{t-1} + P_{t-1} + S_{t-p} + md_{t-p}$$
$$\hat{y}_{min_t} = L_{t-1} + P_{t-1} + S_{t-p} - md_{t-p}$$
$$d_t = \gamma|y_t - \hat{y}_t| + (1 - \gamma)d_{t-p}$$
$$\hat{y}_{max_t} = \hat{y}_t + m(\gamma|y_{t-p} - \hat{y}_{t-p}| + (1 - \gamma)d_{t-2p})$$
$$\hat{y}_{min_t} = \hat{y}_t - m(\gamma|y_{t-p} - \hat{y}_{t-p}| + (1 - \gamma)d_{t-2p})$$

其中

- $k$ 代表时间序列中的测量次数。
- $t$ 代表时间点。
- $y_t$ 代表变量在时间点 $t$ 的预测值。
- $y_t$ 代表时间点 $t$ 的实际测量观测值。
- $p$ 代表时间序列的周期。
- $\alpha$ 代表数据平滑因子。
- $\beta$ 代表趋势平滑因子。
- $\gamma$ 代表季节性变化平滑因子。
- $m$ 代表 Brutlag 置信区间的缩放因子。

让我们首先计算数据点与我们模型预测值之间的差异。

```python
predictions = model.predict(start=df.iloc[:, 1].index[0], end=df.iloc[:, 1].index[-1])
diff = df["sunscreen"] - predictions
```

```python
"""Brutlag Algorithm"""
PERIOD = 52  # The given time series has seasonal_period=52
GAMMA = 0.10  # the seasonality component
SF = 2.75
# brutlag scaling factor for the confidence bands.
UB = []
# upper bound or upper confidence band
LB = []
# lower bound or lower confidence band
```

```python
difference_array = []
dt = []
difference_table = {
    "actual": df["sunscreen"], "predicted": predictions, "difference": difference_array, "UB": UB, "LB": LB}
```

让我们计算上界和下界置信区间。

```python
for i in range(len(predictions)):
    diff = df["sunscreen"][i]-predictions[i]
    if i < PERIOD:
        dt.append(abs(diff/predictions[i]))
    else:
        dt.append(GAMMA*abs(diff/predictions[i]) + (1-GAMMA)*dt[i-PERIOD])

    difference_array.append(diff)
    UB.append(predictions[i] + abs(predictions[i])*SF*dt[i])
    LB.append(predictions[i] - abs(predictions[i])*SF*dt[i])
```

```python
print("\nDifference between actual and predicted\n")
difference = pd.DataFrame(difference_table)
print(difference)
```

```
Difference between actual and predicted
```

| | actual | predicted | difference | UB | LB |
|---|---|---|---|---|---|
| 0 | 11 | 11.262954 | -0.262954 | 11.986079 | 10.539830 |
| 1 | 12 | 10.792813 | 1.207187 | 14.112578 | 7.473047 |
| 2 | 11 | 11.041324 | -0.041324 | 11.154965 | 10.927683 |
| 3 | 10 | 11.857316 | -1.857316 | 16.964936 | 6.749697 |
| 4 | 11 | 10.188302 | 0.811698 | 12.420471 | 7.956134 |
| ... | ... | ... | ... | ... | ... |
| 256 | 35 | 27.752998 | 7.247002 | 35.277667 | 20.228328 |
| 257 | 32 | 28.794269 | 3.205731 | 31.104807 | 26.483730 |
| 258 | 30 | 28.718575 | 1.281425 | 33.757684 | 23.679466 |
| 259 | 34 | 28.650632 | 5.349368 | 32.877352 | 24.423912 |
| 260 | 37 | 34.076066 | 2.923934 | 37.206145 | 30.945987 |

[261 rows x 5 columns]

现在我们已经确定了上界和下界置信区间，我们可以将每个数据点分类为正常或异常。

```python
normal = []
normal_date = []
anomaly = []
anomaly_date = []
```

```python
for i in range(len(df["sunscreen"].index)):
    if (UB[i] < df["sunscreen"][i] or LB[i] > df["sunscreen"][i]) and i > PERIOD:
        anomaly_date.append(df.index[i])
        anomaly.append(df["sunscreen"][i])
    else:
        normal_date.append(df.index[i])
        normal.append(df["sunscreen"][i])
```

```python
anomaly = pd.DataFrame({"date": anomaly_date, "value": anomaly})
anomaly.set_index('date', inplace=True)
normal = pd.DataFrame({"date": normal_date, "value": normal})
normal.set_index('date', inplace=True)
```

```python
print(len(anomaly), "data points classified as anomaly\n")
```

```
40 data points classified as anomaly
```

现在让我们可视化我们目前的工作。

```python
"""
Plotting the data points after classification as anomaly/normal.
Data points classified as anomaly are represented in red and normal in green.
"""
plt.figure(figsize=(20,20))
```

plt.plot(predictions.index, predictions)
plt.plot(df.index, df["sunscreen"])
plt.plot(normal.index, normal, 'o', color='green')
plt.plot(anomaly.index, anomaly, 'o', color='red')
# 绘制 brutlag 置信区间
plt.plot(df.index, UB, linestyle='--', color='grey')
plt.plot(df.index, LB, linestyle='--', color='grey')
# 格式化图表
plt.legend(['正常', '异常', '上界',
            '下界'])
plt.gcf().autofmt_xdate()
plt.xlabel("时间")
plt.show()

![](img/bceb168784e25043b055828414392650_243_0.png)

### 12.3.2 质量保证

将人工智能应用于供应链的另一个重要用例是质量保证。通过使用计算机视觉，供应链中的质量保证可以实现自动化，全天候运行并保持良好的准确率。这有助于减少有缺陷产品的出货量，从而提高客户满意度并增强品牌可靠性。

在本练习中，我们将使用来自[5]的数据集：
https://www.kaggle.com/datasets/ravirajsinh45/real-life-industrial-dataset-of-casting-product

该数据集将用于检测铸造制造产品中的缺陷。铸造是一种制造过程，通常将液体材料倒入具有所需形状空腔的模具中，然后使其凝固。然而，这些铸件中可能会出现铸造缺陷，这些缺陷是在金属铸造过程中形成的、需要被检测出来的不期望的不规则性。

铸件中存在多种类型的缺陷，例如气孔、针孔、毛刺、缩孔缺陷、模具材料缺陷、浇注金属缺陷、冶金缺陷等。

质量检验部门负责确保铸件的质量。然而，检验过程是手动进行的，这是一个非常耗时的过程，容易出现人为错误，且并非100%准确。因此，我们将创建一个模型来自动分类合格铸件和有缺陷的铸件。

所有这些照片都是潜水泵叶轮的俯视图。数据集总共包含7348张图像数据。所有图像均为(300*300)像素的灰度图像。所有图像都已应用数据增强。

主要有两个类别：

- 1. 有缺陷
- 2. 正常

数据已按以下分布划分：
训练集：deffront 有 3758 张图像，okfront 有 2875 张图像
测试集：deffront 有 453 张图像，ok_front 有 262 张图像

在本例中，我们将应用迁移学习，使用先前在单独任务上训练过的其他模型的权重。我们将通过仅训练模型的最后几层来实现这一点。迁移学习在训练小数据集模型时非常有效，因为它使用来自其他大数据集的预训练特征，并仅为新任务微调网络。这之所以有效，是因为卷积神经网络在较大数据集上学习到的特征能够捕获各种描述性特征，这些特征足以描述数据，因此我们只需训练最后一层来区分有缺陷的样本和正常的样本。

我们将从导入相关包并可视化用于训练的数据集开始。

```
import numpy as np
import pandas as pd
import cv2
import matplotlib.pyplot as plt

import tensorflow, os
from tensorflow.keras.layers import Conv2D, MaxPool2D, Dropout, Flatten, Dense
```

```
from tensorflow.keras.preprocessing import image
from tensorflow.keras.models import Sequential
```

```
okay_folder = "Supply_Chain/casting_data/casting_data/train/ok_front"
okay_sample = os.path.join(okay_folder, os.listdir(okay_folder)[0])
okay_image = cv2.cvtColor(cv2.imread(okay_sample), cv2.COLOR_BGR2RGB)
fig, axs = plt.subplots(1, 2)
axs[0].imshow(okay_image)
axs[0].set_title("正常样本")

def_folder = "Supply_Chain/casting_data/casting_data/train/def_front"
def_sample = os.path.join(def_folder, os.listdir(def_folder)[0])
def_image = cv2.cvtColor(cv2.imread(def_sample), cv2.COLOR_BGR2RGB)
axs[1].imshow(def_image)
axs[1].set_title("有缺陷的样本")
plt.show()
```

![](img/bceb168784e25043b055828414392650_245_0.png)

如你所见，有缺陷的样本中有微小的凹痕，这使其与正常样本区分开来。我们将训练我们的卷积神经网络来区分这两者。为此，我们首先需要创建我们的数据生成器。

```
train_data_gen = image.ImageDataGenerator(rescale= 1./255)
train= train_data_gen.flow_from_directory(directory="Supply_Chain/casting_data/casting_data/train" , target_size=(256,256) , batch_size=32, class_mode = 'binary')
```

Found 6633 images belonging to 2 classes.

```
train_data_gen = image.ImageDataGenerator(rescale= 1./255)
test= train_data_gen.flow_from_directory(directory="Supply_Chain/casting_data/casting_data/test" , target_size=(256,256) , batch_size=32, class_mode = 'binary')
```

Found 715 images belonging to 2 classes.

在这种情况下，我们将微调最初在 ImageNet 上训练的 Xception 网络。
我们需要指定将输入模型的图像的输入形状，并将 `include_top` 设置为 `False`，因为我们希望在 Xception 模型的末尾添加其他层，以便在我们自己的数据上进行训练。

```
from tensorflow.keras.applications import Xception
xcept = Xception(input_shape = (256, 256, 3), include_top = False, weights = 'imagenet')
```

在这种情况下，我们将设置 `xcept.layers` 为不可训练，因为我们希望保留已经训练好的权重。我们只会在末尾添加额外的层用于分类任务。

```
for layer in xcept.layers:
    layer.trainable = False

model = tensorflow.keras.Sequential([
    xcept,
    tensorflow.keras.layers.Flatten(),
    tensorflow.keras.layers.Dense(units=256, activation="relu"),
    tensorflow.keras.layers.Dropout(0.2),
    tensorflow.keras.layers.Dense(units=1, activation="sigmoid"),
])
```

```
model.compile(optimizer="adam",loss='binary_crossentropy',metrics=['accuracy'])
```

```
model.summary()
```

```
Model: "sequential_1"

Layer (type)                Output Shape              Param #   
=================================================================
xception (Model)            (None, 8, 8, 2048)        20861480  
_________________________________________________________________
flatten (Flatten)           (None, 131072)            0         
_________________________________________________________________
dense (Dense)               (None, 256)               33554688  
_________________________________________________________________
dropout (Dropout)           (None, 256)               0         
_________________________________________________________________
dense_1 (Dense)             (None, 1)                 257       
=================================================================
Total params: 54,416,425
Trainable params: 33,554,945
Non-trainable params: 20,861,480
```

```
model.fit(train,epochs=10,steps_per_epoch=7,validation_data=test,validation_steps=len(test))
```

```
Epoch 1/10
7/7 [==============================] - 21s 3s/step - loss: 12.7714 - accuracy: 0.5848 - val_loss: 2.0342 - val_accuracy: 0.7105
Epoch 2/10
7/7 [==============================] - 19s 3s/step - loss: 1.9719 - accuracy: 0.7455 - val_loss: 0.9434 - val_accuracy: 0.8322
Epoch 3/10
7/7 [==============================] - 19s 3s/step - loss: 1.0524 - accuracy: 0.8616 - val_loss: 1.1076 - val_accuracy: 0.8126
Epoch 4/10
7/7 [==============================] - 19s 3s/step - loss: 0.9593 - accuracy: 0.8616 - val_loss: 0.7977 - val_accuracy: 0.8629
Epoch 5/10
7/7 [==============================] - 19s 3s/step - loss: 1.0131 - accuracy: 0.8661 - val_loss: 0.4438 - val_accuracy: 0.9119
Epoch 6/10
7/7 [==============================] - 19s 3s/step - loss: 0.6367 - accuracy: 0.8973 - val_loss: 0.3567 - val_accuracy: 0.9287
Epoch 7/10
7/7 [==============================] - 19s 3s/step - loss: 0.7191 - accuracy: 0.8705 - val_loss: 0.4454 - val_accuracy: 0.9105
Epoch 8/10
7/7 [==============================] - 19s 3s/step - loss: 0.3637 - accuracy: 0.9554 - val_loss: 0.1467 - val_accuracy: 0.9706
Epoch 9/10
7/7 [==============================] - 19s 3s/step - loss: 0.0665 - accuracy: 0.9777 - val_loss: 0.1938 - val_accuracy: 0.9566
```

### 12.3.3 估算配送时间

为了高效分配资源，供应链管理者必须能够估算将一种资源或产品从一个地点转移到另一个地点所需的时间。低估资源配送所需时间可能导致供应链后续环节出现延误，而高估所需时间则会导致资源分配效率低下。因此，供应链管理者能够监控和预测配送所需时间至关重要。人工智能能够综合来自众多来源的信息，以准确预测配送时间，从而使供应链管理者能够据此进行规划。在本示例中，我们将开发一个模型来预测从餐厅到配送地点的食品配送时间。

我们将使用的数据集来自此链接 [3]：
https://www.kaggle.com/datasets/gauravmalik26/food-delivery-dataset?select=train.csv

让我们从导入所需的包和数据开始。

```python
import pandas as pd
import numpy as np
from geopy.distance import geodesic
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestRegressor
from sklearn.model_selection import GridSearchCV
from sklearn.metrics import r2_score, mean_absolute_error
```

```python
df = pd.read_csv("Supply_Chain/train.csv")
df
```

| ID | Delivery_person_ID | Delivery_person_Age | Delivery_person_Ratings | Restaurant_latitude | Restaurant_longitude | Delivery_location_latitude | Delivery_location_longitude | Order_Date | Time_Orderd | Time_Order_picked | Weatherconditions | Road_traffic_density | Vehicle_condition |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0x4607 | INDORES13DEL02 | 37 | 4.9 | 22.745049 | 75.892471 | 22.765049 | 75.912471 | 19-03-2022 | 11:30:00 | 11:45:00 | | | |
| 1 | 0xb379 | BANGRES18DEL02 | 34 | 4.5 | 12.913041 | 77.683237 | 13.043041 | 77.813237 | 25-03-2022 | 19:45:00 | 19:50:00 | | | |
| 2 | 0x5d6d | BANGRES19DEL01 | 23 | 4.4 | 12.914264 | 77.678400 | 12.924264 | 77.688400 | 19-03-2022 | 08:30:00 | 08:45:00 | | | |
| 3 | 0x7a6a | COIMBRES13DEL02 | 38 | 4.7 | 11.003669 | 76.976494 | 11.053669 | 77.026494 | 05-04-2022 | 18:00:00 | 18:10:00 | | | |
| 4 | 0x70a2 | CHENRES12DEL01 | 32 | 4.6 | 12.972793 | 80.249982 | 13.012793 | 80.289982 | 26-03-2022 | 13:30:00 | 13:45:00 | | | |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 45588 | 0x7c09 | JAPRES04DEL01 | 30 | 4.8 | 26.902328 | 75.794257 | 26.912328 | 75.804257 | 24-03-2022 | 11:35:00 | 11:45:00 | | | |
| 45589 | 0xd641 | AGRRES16DEL01 | 21 | 4.6 | 0.000000 | 0.000000 | 0.070000 | 0.070000 | 16-02-2022 | 19:55:00 | 20:10:00 | | | |
| 45590 | 0x4f8d | CHENRES08DEL03 | 30 | 4.9 | 13.022394 | 80.242439 | 13.052394 | 80.272439 | 11-03-2022 | 23:50:00 | 00:05:00 | | | |
| 45591 | 0x5eee | COIMBRES11DEL01 | 20 | 4.7 | 11.001753 | 76.986241 | 11.041753 | 77.026241 | 07-03-2022 | 13:35:00 | 13:40:00 | | | |
| 45592 | 0x5fb2 | RANCHIRES09DEL02 | 23 | 4.9 | 23.351058 | 85.325731 | 23.431058 | 85.405731 | 02-03-2022 | 17:10:00 | 17:15:00 | | | |

```
0           conditions Sunny           High            2
1           conditions Stormy           Jam             2
2           conditions Sandstorms       Low             0
3           conditions Sunny            Medium          0
4           conditions Cloudy           High            1
...
45588       conditions Windy            High            1
45589       conditions Windy            Jam             0
45590       conditions Cloudy           Low             1
45591       conditions Cloudy           High            0
45592       conditions Fog              Medium          2
```

```
    Type_of_order Type_of_vehicle multiple_deliveries Festival
0           Snack        motorcycle                   0       No
1           Snack            scooter                   1       No
2           Drinks        motorcycle                   1       No
3           Buffet        motorcycle                   1       No
4           Snack            scooter                   1       No
...
45588         Meal        motorcycle                   0       No
45589       Buffet        motorcycle                   1       No
45590       Drinks            scooter                   0       No
45591         Snack        motorcycle                   1       No
45592         Snack            scooter                   1       No
```

```
              City Time_taken(min)
0           Urban          (min) 24
1     Metropolitan          (min) 33
2           Urban          (min) 26
3     Metropolitan          (min) 21
4     Metropolitan          (min) 30
...
45588 Metropolitan          (min) 32
45589 Metropolitan          (min) 36
45590 Metropolitan          (min) 16
45591 Metropolitan          (min) 26
45592 Metropolitan          (min) 36
```

[45593 行 x 20 列]

现在，我们将通过使用测地距离将餐厅和配送地点的经纬度值转换为距离度量，来执行一些特征工程。我们还需要相应地格式化数据，使所用时间成为浮点数，并去除天气状况列的前缀。

```python
df["Straight_Line_KM"] = df.apply(lambda x: geodesic(np.array([x.Restaurant_latitude, x.Restaurant_longitude]), np.array([x.Delivery_location_latitude, x.Delivery_location_longitude])).km, axis=1)
df["Time_taken(min)"] = df["Time_taken(min)"].apply(lambda x: float(x.split(" ")[-1]))
df["Weatherconditions"] = df["Weatherconditions"].apply(lambda x: x.split(" ")[-1])
```

接下来，我们需要删除那些对预测配送所需时间没有帮助的列。

```python
df = df.drop(["Time_Orderd", "Time_Order_picked",
    "Delivery_person_ID", "ID", "Order_Date",
    "Restaurant_latitude", "Restaurant_longitude",
    "Delivery_location_latitude", "Delivery_location_longitude"], axis=1)
df = df.drop(df[(df == "NaN ").any(axis=1)].index)
df = df.drop(df[df.Straight_Line_KM > 100].index)
```

在这里，我们将数据格式化为适当的类型。

```python
df["Vehicle_condition"] = df["Vehicle_condition"].astype(str)
df["Delivery_person_Age"] = df["Delivery_person_Age"].astype(np.int_)
df["Delivery_person_Ratings"] = df["Delivery_person_Ratings"].astype(np.float16)
```

非数值变量需要转换为虚拟变量，以表示特定条件的存在或不存在。例如，在晴朗的天气下，Sunny 列将为 True 值，而 Windy、Stormy、Cloudy、Fog 和 Sandstorms 列将为 False。

```python
df = pd.get_dummies(df)
```

现在，我们需要将数据集格式化为特征和标签，并将其拆分为训练集和测试集。

```python
X = df.drop(["Time_taken(min)"], axis=1)
y = df["Time_taken(min)"]
x_train, x_test, y_train, y_test = train_test_split(X, y, test_size=0.33, random_state=42)
```

让我们训练模型并评估其性能。

```python
regressor=RandomForestRegressor(n_estimators= 20,
                                min_samples_split= 4,
                                min_samples_leaf= 1)
regressor.fit(x_train, y_train)
y_pred = regressor.predict(x_test)
```

### 12.3.4 配送优化

配送优化通过选择最有效的配送路线，帮助确定从A点到B点最省时、最经济的运输方式。

更复杂的优化算法帮助企业在考虑司机排班、可用工时、总停靠点、履约预估和法律要求等因素的同时完成订单。优化的重点并非最快或最便宜的路线，而是找到一条能有效且充分考虑所有相关因素的路径。

在本例中，我们将演示如何通过确定曼哈顿每家面包店应向每家咖啡馆配送多少可颂面包来优化供应链[6]。我们将通过最小化Wasserstein损失（也称为推土机距离）来实现这一目标。

我们将使用Python最优传输包来完成此任务[6]。

```python
try:
    import ot
except:
    !pip install POT
```

```python
import numpy as np
import matplotlib.pyplot as plt
import time
import ot
```

我们使用的数据是通过Google地图查询曼哈顿的面包店和咖啡馆提取的。我们合成了虚构的生产和销售数值，两者总和均为相同数量的可颂面包。该文件可从[6]下载：

https://github.com/PythonOT/POT/blob/master/data/manhattan.npz?raw=true

在此案例中，解决方案将通过计算推土机距离生成。推土机距离是指在给定成本矩阵的情况下，将一个分布（可颂面包的生产）转换为另一个分布（可颂面包的消费）所产生的最小成本。

```python
data = np.load('Supply_Chain/manhattan.npz')

bakery_pos = data['bakery_pos']
bakery_prod = data['bakery_prod']
cafe_pos = data['cafe_pos']
cafe_prod = data['cafe_prod']
Imap = data['Imap']

print('Bakery production: {}'.format(bakery_prod))
print('Cafe sale: {}'.format(cafe_prod))
print('Total croissants : {}'.format(cafe_prod.sum()))
```

Bakery production: [31. 48. 82. 30. 40. 48. 89. 73.]
Cafe sale: [82. 88. 92. 88. 91.]
Total croissants : 441.0

让我们在地图上绘制位置和供应/需求数量。较大的圆圈代表较大的需求/供应量。

```python
plt.figure(1, (14, 12))
plt.clf()
plt.imshow(Imap, interpolation='bilinear')  # plot the map
plt.scatter(bakery_pos[:, 0], bakery_pos[:, 1], s=bakery_prod, c='r', ec='k', label='Bakeries')
plt.scatter(cafe_pos[:, 0], cafe_pos[:, 1], s=cafe_prod, c='b', ec='k', label='Cafés')
plt.legend()
plt.title('Manhattan Bakeries and Cafés')
```

Text(0.5, 1.0, 'Manhattan Bakeries and Cafés')

# 曼哈顿面包店与咖啡馆

![](img/bceb168784e25043b055828414392650_255_0.png)

现在，我们将计算面包店和咖啡馆之间的成本矩阵，即运输成本矩阵。`ot.dist`将返回各位置之间的欧几里得距离平方。它也可以返回其他距离度量，例如曼哈顿距离。该成本矩阵也可以使用其他方法填充，例如前面示例中的预估配送时间，甚至是多种度量的融合。

```python
C = ot.dist(bakery_pos, cafe_pos)

labels = [str(i) for i in range(len(bakery_prod))]
f = plt.figure(2, (14, 7))
plt.clf()
plt.subplot(121)
plt.imshow(Imap, interpolation='bilinear')  # plot the map
for i in range(len(cafe_pos)):
    plt.text(cafe_pos[i, 0], cafe_pos[i, 1], labels[i], color='b',
             fontsize=14, fontweight='bold', ha='center', va='center')
for i in range(len(bakery_pos)):
    plt.text(bakery_pos[i, 0], bakery_pos[i, 1],
             labels[i], color='r',
             fontsize=14, fontweight='bold', ha='center', va='center')
plt.title('Manhattan Bakeries and Cafés')

ax = plt.subplot(122)
im = plt.imshow(C, cmap="coolwarm")
plt.title('Cost matrix')
cbar = plt.colorbar(im, ax=ax, shrink=0.5, use_gridspec=True)
cbar.ax.set_ylabel("cost", rotation=-90, va="bottom")

plt.xlabel('Cafés')
plt.ylabel('Bakeries')
plt.tight_layout()
```

![](img/bceb168784e25043b055828414392650_256_0.png)

矩阵图像中的红色单元格表示距离较远、因此运输成本较高的面包店和咖啡馆，而蓝色单元格则表示彼此距离较近的面包店和咖啡馆（基于欧几里得距离平方）。
现在，让我们使用`ot.emd`来寻找解决方案。

```python
start = time.time()
ot_emd = ot.emd(bakery_prod, cafe_prod, C)
time_emd = time.time() - start
print(time_emd, "seconds")
```

0.0009844303131103516 seconds

现在让我们可视化解决方案。粗线应显示需要从一个面包店运输到另一个面包店的较大量可颂面包。

```python
# Plot the matrix and the map
f = plt.figure(3, (14, 7))
plt.clf()
plt.subplot(121)
plt.imshow(Imap, interpolation='bilinear')  # plot the map
for i in range(len(bakery_pos)):
    for j in range(len(cafe_pos)):
        plt.plot([bakery_pos[i, 0], cafe_pos[j, 0]],
                 [bakery_pos[i, 1], cafe_pos[j, 1]],
                 '-k', lw=3. * ot_emd[i, j] / ot_emd.max())
for i in range(len(cafe_pos)):
    plt.text(cafe_pos[i, 0], cafe_pos[i, 1],
             labels[i], color='b', fontsize=14,
             fontweight='bold', ha='center', va='center')
for i in range(len(bakery_pos)):
    plt.text(bakery_pos[i, 0], bakery_pos[i, 1],
             labels[i], color='r', fontsize=14,
             fontweight='bold', ha='center', va='center')
plt.title('Manhattan Bakeries and Cafés')

ax = plt.subplot(122)
im = plt.imshow(ot_emd)
for i in range(len(bakery_prod)):
    for j in range(len(cafe_prod)):
        text = ax.text(j, i, '{0:g}'.format(ot_emd[i, j]),
                       ha="center", va="center",
                       color="w")
plt.title('Transport matrix')
plt.xlabel('Cafés')
plt.ylabel('Bakeries')
plt.tight_layout()
```

![](img/bceb168784e25043b055828414392650_258_0.png)

![](img/bceb168784e25043b055828414392650_258_1.png)

我们也可以计算最小化的损失值以供比较。

```python
W = np.sum(ot_emd * C)
print('Wasserstein loss (EMD) = {0:.2f}'.format(W))
```

Wasserstein loss (EMD) = 10838179.41

## 练习

1. 列出供应链部门的三个不同角色及其职责。
2. 对于下面供应链周期的每个阶段，解释改进每个阶段将如何影响供应链。
   - 计划
   - 采购
   - 制造
   - 配送
   - 退货
3. 列出三个供应链模型的例子并说明其优势。
4. 定义牛鞭效应。
5. 列出导致订单数量波动的三个潜在原因。
6. 提供三个减少牛鞭效应的解决方案。
7. 指出供应链管理中的三个不同挑战。
8. 对于第7点中列出的每个挑战，找出一种人工智能可能用于缓解该问题的方法。
9. 使用几个产品的谷歌趋势数据进行需求预测：
   - 无檐小便帽
   - 托特包
   - 自行车

观察产品趋势之间的差异，并确定哪种趋势和季节性更适合它们。

## 参考文献

1. Ashley M (2022) Understanding the Supply Chain Bullwhip Effect. https://www.truecommerce.com/blog/bullwhip-effect-supply-chain. Accessed 27 Apr 2023
2. Brutlag J (2000) Aberrant behavior detection in time series for network monitoring. In: Proceedings of the 14th USENIX conference on System administration, pp 139–146
3. Gaurav M (2022) Food delivery dataset. In: Kaggle. https://www.kaggle.com/datasets/gauravmalik26/food-delivery-dataset. Accessed 27 Apr 2023
4. Jason F (2022) Supply Chain Management (SCM): How It Works and Why It Is Important. https://www.investopedia.com/terms/s/scm.asp. Accessed 27 Apr 2023
5. ravirajsinh45 (2020) casting product image data for quality inspection. https://www.kaggle.com/datasets/ravirajsinh45/real-life-industrial-dataset-of-casting-product. Accessed 27 Apr 2023
6. Rémi F, Nicolas C (2016) Introduction to Optimal Transport with Python & —POT Python Optimal Transport 0.8.2 documentation. https://pythonot.github.io/auto_examples/plot_Intro_OT.html#sphx-glr-auto-examples-plot-intro-ot-py. Accessed 27 Apr 2023
7. Shehmir J (2023) Top 12 AI Use Cases for Supply Chain Optimization in 2023. https://research.aimultiple.com/supply-chain-ai/. Accessed 27 Apr 2023
8. Stitchdiary (2017) The Bullwhip Effect. https://medium.com/@stitchdiary/the-bullwhip-effect-c40751d768ba. Accessed 27 Apr 2023

# 第13章
运营管理中的人工智能

## 学习成果

-   理解运营部门的角色与职责。
-   解释业务流程管理中执行的步骤。
-   解释六西格玛中执行的步骤。
-   识别人工智能可应用于运营管理的方式。
-   开发用于预测根本原因、预测机器故障和执行流程自动化的人工智能解决方案。

## 13.1 运营管理简介

运营管理（OM）是对业务执行的管理，旨在实现组织内最高水平的规划。它关注的是如何尽可能高效地将材料和劳动力转化为商品和服务，以提高组织的利润。运营管理团队致力于通过平衡成本和收入，实现尽可能高的净运营利润。

运营管理涉及对员工、资源、设备和技术等资产的使用。运营管理者根据客户需求和公司能力，获取、扩展并向客户供应商品。

运营管理负责各种关键的组织决策。一些例子包括确定制造工厂的规模、项目管理流程以及维护信息技术基础设施。其他运营难题包括库存水平管理（涉及业务流程水平和原材料采购）、质量控制、人工处理和维护标准。

© 作者，经 Springer Nature Singapore Pte Ltd. 独家许可，2023
T. T. Teoh, Y. J. Goh, *Artificial Intelligence in Business Management*,
Machine Learning: Foundations, Methodologies, and Applications,
https://doi.org/10.1007/978-981-99-4558-0_13

257

### 13.1.1 业务流程管理

业务流程管理是一种评估、优化和自动化业务流程的实践[2]。业务流程管理必须定期进行，以便持续改进流程，提高运营效率。

业务流程管理的生命周期包括五个步骤，如图13.1所示：

1.  设计和分析如何改进和优化流程的想法。
2.  建模变更将如何影响流程和整个组织。
3.  使用允许您轻松创建和编辑流程的软件来执行您的新流程。
4.  监控和控制您的流程，以确保它们正常运行。
5.  持续优化和完善您的实施。

图13.1 业务流程管理[5]

在某些情况下，重新设计您的业务流程比进行渐进式改进更可取。这意味着您从头开始，重新创建您的业务程序。有时，新技术可以帮助简化这项任务，使其比当前的运营流程更容易。

### 13.1.2 六西格玛

六西格玛是一种管理方法，旨在通过识别当前流程中的问题来帮助提高商品和服务的质量。六西格玛的目标是在一百万个机会中实现少于3.4个缺陷或低效。
DMAIC是实施六西格玛方法论最广泛使用的工具。它通过5个简单的步骤来改进制造流程，如图13.2所示：
定义 – 测量 – 分析 – 改进 – 控制

-   **定义**：确定特定制造流程的问题以及如何改进它。确定要使用的适当工具或资源。
-   **测量**：量化流程的性能。这有助于找出提高性能的最佳前进道路。
-   **分析**：分析流程，找出哪里做错了或可以改进的地方。
-   **改进**：确定解决方案并确定最佳前进选项。
-   **控制**：在每个新流程中进行微小的更改，以便结果可以轻松地与之前的结果进行比较，以确定情况是否正在改善。

### 13.1.3 供应链管理（SCM）与运营管理（OM）

供应链管理和运营管理是两个密切相关的领域，两个领域的一些管理者都精通两者[4]。两种类型的管理者所处理的内容存在差异，包括他们监督组织的不同部分。如果您擅长组织、传递和管理信息，那么这两个领域中的任何一个都可能适合您。
以下是供应链管理和运营管理之间的一些区别[4]：

-   **力量管理与职能管理**
    供应链管理主要是管理商品和服务的流动。而运营管理主要是管理运营或职能。

图13.2 六西格玛[6]

-   **公司内部关注与公司外部关注**
    供应链管理主要关注发生在公司或贸易之外的事件，例如将产品交付到适当的区域、获取材料等，而运营管理主要关注发生在企业或贸易内部的事件。
-   **供应与流程**
    供应链管理管理商品和产品的供应或移动，而运营管理管理商品和产品的流程。
-   **评估与规划**
    供应链管理的大部分时间用于评估（即根据定性和定量标准分析和批准分销商）和可协商合同（即在各方之间创建合同）。

相比之下，运营管理的大部分时间用于规划、指导、安排和执行。

-   **供应链活动与发展活动**
    供应链管理流程涉及所有供应链活动的设计、规划、执行、控制和监控。运营管理流程包括规划、协调和指导工作，从而促进发展。
-   **降低运营成本与增加收入**
    供应链管理的好处包括降低运营成本、增加现金流、降低风险、改善质量控制等。运营管理的好处包括增加收入、提高员工敬业度、提高客户满意度、提高产品质量等。
-   **目标差异**
    供应链管理的主要目标是增加产生的总价值、提高整体组织绩效、有效管理库存等，而运营管理的主要目标是利用组织资源开发产品、服务或商品、提高客户满意度以及按时提供所需质量的物品。

## 13.2 运营管理中的人工智能

人工智能可以通过高效利用数据来预测事件，以多种方式提高业务运营效率。这可以帮助运营经理减少员工完成的重复性工作量，或提供有助于降低组织成本的见解。人工智能应用于业务运营的一些示例如下：

1.  **预测运营故障**：这有助于标记异常情况，使组织能够避免重大灾难。此类支持人工智能的系统应能够监控材料、机器和设备，以预测潜在故障。此外，它们还可以扩展到与客户交互的系统，例如订单和供应采购。
2.  **自动化重复性流程**：由于将日常事务外包给“智能”技术，员工可以专注于更多增值工作，单位可以用更少的人员更高效地运行。
3.  **预测故障原因**：经常发生的常见问题可以输入到这些智能算法中，这些算法可以帮助推荐处理运营过程中发生的事件的最佳方法。
4.  **改进产品质量检查**：通过使用人工智能利用过去的数据训练模型来检测缺陷，可以在质量检查过程中标记异常，从而减少制造过程中的产品缺陷，从而提高制造过程的质量。

## 13.3 人工智能在运维中的应用

### 13.3.1 IT运维的根因分析

根因分析是一种迭代的、探究性的策略，用于调查根本问题的因果关系链。

当问题发生时，我们只能观察到问题的表象。必须通过提出一系列探索性问题并执行一系列诊断测试，将这些表象映射到根本原因。这类似于医生将症状（如发烧）与其根本原因（如病毒感染）联系起来的过程。

IT运维每天会收到用户报告的大量服务事件。这些事件通常只描述用户看到的表象。IT运维工程师需要进一步调查问题并发现更多表象。这个过程需要分析表象，以便尽可能具体地识别根本原因。

例如，表象可能是用户看到一条消息：“我们无法保存您的更改。请联系管理员。”这可能是由于数据库没有磁盘空间造成的。IT运维人员需要时间来找出根本原因，而这个调查过程可能会显著影响解决时间。这可能需要其他专家的帮助，可能是开发人员或产品供应商，这可能会延长解决时间。人工智能可以通过观察表象并帮助对可能的根本原因进行数据驱动的猜测，从而帮助员工更快地修复根本原因。在这个例子中，我们将构建一个AI模型，该模型可以利用从日志中提取的特征来帮助预测所面临问题的根本原因。

我们将使用的数据名为 `root_cause_analysis.csv`。可以从[1]获取：

https://www.kaggle.com/datasets/aryashah2k/datasets-in-it-ops-applied-ai.

这些数据描述了用户报告的各种问题的观察表象，由IT运维工程师收集。每个表象都是一个单独的属性，其值包含1（如果观察到该表象）或0（如果未观察到）。表象包括CPU负载、内存负载、延迟，以及日志文件中是否出现某些特定错误代码。根本原因属性是目标变量，包含根本原因的类别。

这个例子使用了一组简单的表象。然而，在现实场景中，可能存在大量的表象。表象还可以根据观察位置进一步分类。例如，CPU负载是在负载均衡器上还是在单个微服务上？文本挖掘也可用于从广泛的文本中提取表象。

我们将首先加载数据集并对其进行预处理，使其准备好供机器学习使用。

首先，我们使用 `read_csv` 方法将CSV加载到Pandas数据框中。然后，我们打印数据框的数据类型和内容，以检查加载是否成功。

接下来，我们需要将数据转换为可用的格式。在这种情况下，根本原因是文本，需要转换为整数。我们将使用Scikit-learn中的标签编码器将根本原因转换为整数。然后，我们将特征分离为X，标签分离为Y。

```python
# Importing necessary libraries
import pandas as pd
import os
import tensorflow as tf

#Load the data file into a Pandas Dataframe
symptom_data = pd.read_csv("Operations/root_cause_analysis.csv")

#Explore the data loaded
print(symptom_data.dtypes)
symptom_data.head()
```

```
ID                     int64
CPU_LOAD               int64
MEMORY_LOAD            int64
DELAY                  int64
ERROR_1000             int64
ERROR_1001             int64
ERROR_1002             int64
ERROR_1003             int64
ROOT_CAUSE            object
dtype: object
```

```
   ID  CPU_LOAD  MEMORY_LOAD  DELAY  ERROR_1000  ERROR_1001  ERROR_1002  ERROR_1003  ROOT_CAUSE
0   1         0            0      0           0           1           0           1      MEMORY
1   2         0            0      0           0           0           0           1      MEMORY
2   3         0            1      1           0           0           1           1      MEMORY
3   4         0            1      0           1           1           0           1      MEMORY
4   5         1            1      0           1           0           1           0  NETWORK_DELAY
```

```python
# Convert input data to formats that can be used by ML Algorithms
from sklearn import preprocessing

label_encoder = preprocessing.LabelEncoder()
symptom_data['ROOT_CAUSE'] = label_encoder.fit_transform(
    symptom_data['ROOT_CAUSE'])

#Convert Pandas DataFrame to a numpy vector
np_symptom = symptom_data.to_numpy()

#Extract the feature variables (X)
X = np_symptom[:,1:8]

#Extract the target variable (Y)
Y = np_symptom[:,8]

print("Shape of feature variables :", X.shape)
print("Shape of target variable :",Y.shape)
```

```
Shape of feature variables : (1000, 7)
Shape of target variable : (1000,)
```

让我们创建一个决策树模型，根据表象预测根本原因。决策树模型允许我们追溯可能导致观察到的错误的各种条件。为了用一个更简单的例子来说明这一点，我们将 `max_depth` 设置为3，并可视化训练好的模型。
为了测试，我们将留出20%的记录用于评估我们的模型。

```python
from sklearn import tree
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.tree import DecisionTreeClassifier

X_train, X_test, y_train, y_test = train_test_split(X, Y, test_size=0.20, random_state=42)
clf = DecisionTreeClassifier(random_state=0, max_depth = 3)
clf.fit(X_train, y_train)
print("Accuracy score: {:.2f}%".format(clf.score(X_test, y_test) * 100))
```

```python
plt.figure(0, figsize=(30, 10))
tree.plot_tree(clf, fontsize=20)
plt.show()
```

```
Accuracy score: 73.50%
```

![](img/bceb168784e25043b055828414392650_268_0.png)

深度为3时，该树能够很好地隔离某些网络延迟的情况。在基尼系数为0.039且训练样本包含类别[3, 0, 148]的叶节点中，这些情况被定义为DELAY为True，但CPU_LOAD和MEMORY_LOAD均为False。这是合理的，因为错误不是由计算机引起的，而是网络问题。

在上面的例子中，为了简单可视化，我们将模型限制为仅深度为3。但正因为如此，它只能查看3个二进制特征。我们现在将移除此限制，并执行k折交叉验证来估计训练模型的预期准确率。K折交叉验证使用5种不同的数据划分训练5个模型。完成后，我们可以计算5个模型的平均准确率，以可靠地估计模型部署时的性能。

```python
from sklearn.tree import DecisionTreeClassifier

clf = DecisionTreeClassifier(random_state=0)
print("Accuracy score: {:.2f}%".format(cross_val_score(clf, X, Y, cv=5).mean() * 100))
```

```
Accuracy score: 84.10%
```

我们看到模型在测试数据上可以达到84.10%的准确率。现在我们已经设置了模型，让我们用我们的划分数据来训练它。

```python
from sklearn.tree import DecisionTreeClassifier

clf = DecisionTreeClassifier(random_state=0)
clf.fit(X_train, y_train)
y_pred = clf.predict(X_test)
print("Accuracy score: {:.2f}%".format(clf.score(X_test, y_test) * 100))
```

```
Accuracy score: 86.00%
```

我们当前的模型正确预测了86%的测试集。现在我们将演示如何使用此模型来预测根本原因。

既然我们已经开发了一个根因分析模型，我们可以用它来预测新事件的原因。当新事件发生时，我们可以识别事件的表象并在此填充相关的特征变量，如CPU负载、内存负载、延迟和错误代码。

然后将这些特征传递给模型的预测函数，该函数将返回根本原因的类别预测。然后，该类别将被转换为根本原因，在本例中可能是DATABASE_ISSUE、MEMORY或NETWORK_DELAY。

在下面的例子中，我们演示了当CPU_LOAD较高且ERROR_1003出现时，很可能是由于MEMORY问题。这可以帮助IT运维人员通过检查服务器内存来快速尝试隔离问题。

```python
CPU_LOAD=1
MEMORY_LOAD=0
DELAY=0
ERROR_1000=0
ERROR_1001=0
ERROR_1002=0
ERROR_1003=1

prediction = clf.predict([[CPU_LOAD, MEMORY_LOAD, DELAY, ERROR_1000, ERROR_1001, ERROR_1002, ERROR_1003]])
print(label_encoder.inverse_transform(prediction))
```

```
['MEMORY']
```

通过这个例子，我们展示了如何使用人工智能来帮助识别IT运维中问题的根本原因。通过监控系统的更多特征并输入更能准确描述系统所面临问题的特征，可以进一步改进这一点。

改进的根因分析有可能帮助加快解决IT运维问题的时间，因为员工能够更快地识别和修复问题。

### 13.3.2 预测性维护

预测性维护软件运用数据科学和预测分析来预估设备何时可能发生故障，从而在问题出现之前安排补救性维护。其目标是在最便捷且最具成本效益的时间规划维护，以在设备受损前，尽可能最大化设备的使用寿命。

预测性维护解决方案通常包含一个底层架构，涵盖数据采集与存储、数据转换、状态监控、资产健康评估、预测、决策支持系统以及人机交互层。

非破坏性测试方法，如声学、电晕检测、红外、油液分析、声级测量、振动分析和热成像预测性维护，通过无线传感器网络测量和收集设备实时运行数据，这些都是预测性维护技术的实例。这些措施与预测性维护机器学习技术（如分类方法或回归方法）被预测性维护服务提供商用来发现设备弱点。

在本例中，我们将为斯堪尼亚卡车的空气压力系统（APS）开发一个预测性维护模型。数据集可在此处获取[7]：https://www.kaggle.com/datasets/uciml/aps-failure-at-scania-trucks-data-set。

该数据集由从正常使用的大型斯堪尼亚车辆中获取的数据组成。所考虑的系统是空气压力系统（APS），它为卡车的各种任务（如制动和换挡）提供压缩空气。数据集的正类由给定APS系统组件的故障组成。负类中的卡车故障原因与APS无关。数据是专家选择的所有可用数据的一个子集。

出于专有原因，数据属性名称已被匿名化。它由单值计数器和由不同条件分箱组成的直方图构成。直方图通常在两端具有开放条件。例如，如果我们测量环境温度“T”，直方图可能被描述为具有四个分箱。

属性如下：类别、匿名化操作数据等。操作数据有一个标识符和一个分箱ID，例如“标识符 分箱”。总共有171个属性，其中7个是直方图变量。“na”代表缺失值。

已在`aps_failure_training_set_processed_8bit.csv`和`aps_failure_test_set_processed_8bit.csv`中应用的数据预处理步骤如下：

1.  将“na”等缺失字段替换为NaN。
2.  对于使用双曲正切函数`tanh()`作为激活函数的神经网络模型，将二值列“class”映射为{−1,1}，而非1和0。
3.  分别使用`fancyimpute` Python包的K近邻估计填充训练和测试数据中的缺失字段。
4.  在训练数据中将特征列归一化为零均值、单位方差。将为训练数据计算的归一化系数应用于测试数据。
5.  将特征列裁剪到[-1, 1]范围，以减弱异常值的影响。
6.  降低数据精度，使每个值能放入单个字节。在此步骤之前，所有字段都在[-1, 1]范围内，且为`np.float32`数据类型。在此步骤之后，它们位于[-0.9921875, 0.9921875]范围内。

让我们从导入数据开始。

```python
import pandas as pd
import numpy as np
from sklearn.metrics import confusion_matrix, balanced_accuracy_score
from sklearn.linear_model import LogisticRegression

X_train = pd.read_csv('Operations/aps_failure_training_set_processed_8bit.csv').drop('class', axis = 1)
y_train = pd.read_csv('Operations/aps_failure_training_set.csv')['class']
y_train = (y_train == 'pos').astype(np.int)

X_test = pd.read_csv('Operations/aps_failure_test_set_processed_8bit.csv').drop('class', axis = 1)
y_test = pd.read_csv('Operations/aps_failure_test_set.csv')['class']
y_test = (y_test == 'pos').astype(np.int)
```

公司已确定，进行不必要的维护检查所产生的成本为10美元，卡车故障所产生的成本为500美元。让我们计算在未实施维护预测系统的情况下，公司当前产生的成本。

```python
cost_1 = 10
cost_2 = 500

predictions = [0 for i in range(len(y_test))]
tn, fp, fn, tp = confusion_matrix(y_test.tolist(), predictions).ravel()
check_all_trucks_cost = fp * cost_1 + fn * cost_2
print("cost of checking all trucks everyday:", check_all_trucks_cost, "dollars")

predictions = [1 for i in range(len(y_test))]
tn, fp, fn, tp = confusion_matrix(y_test.tolist(), predictions).ravel()
ignore_breakdowns_cost = fp * cost_1 + fn * cost_2
print("cost of not checking trucks:", ignore_breakdowns_cost, "dollars")

print("minimum cost is", min(check_all_trucks_cost, ignore_breakdowns_cost), "dollars per", len(y_test), "truck-days")
```

cost of checking all trucks everyday: 187500 dollars
cost of not checking trucks: 156250 dollars
minimum cost is 156250 dollars per 16000 truck-days

根据我们的计算，如果不检查任何卡车，仅在故障后进行修理，公司产生的成本将是156250美元。利用人工智能预测故障发生的可能性，我们可以尝试降低维护卡车车队的成本。

```python
model = LogisticRegression(max_iter=100000)
model.fit(X_train, y_train)

print("Test Accuracy: {:.4f}%".format(model.score(X_test, y_test) * 100))
```

Test Accuracy: 98.9500%

在这种情况下，我们开发了一个准确率达到98.95%的模型。这看起来很好，但实际上，常规准确率可能无法很好地代表数据，因为无故障的情况比有故障的情况更多。相反，我们应该使用平衡准确率分数指标，它计算每个类别的准确率分数并取平均值，使所有类别获得相等的权重。

```python
print("Number of operational truck-days:", len([i for i in y_test if i == 0]))
print("Number of breakdowns:", len([i for i in y_test if i == 1]))
print()
print("Balanced accuracy score: {:.4f}%".format(balanced_accuracy_score(y_test, model.predict(X_test)) * 100))
```

Number of operational truck-days: 15625
Number of breakdowns: 375

Balanced accuracy score: 83.5861%

```python
predictions = model.predict(X_test)
tn, fp, fn, tp = confusion_matrix(y_test.tolist(), predictions).ravel()
cost = fp * cost_1 + fn * cost_2

print("cost is", cost, "dollars per", len(y_test), "truck-days")
```

cost is 61460 dollars per 16000 truck-days

使用当前模型，我们已将每16000个卡车日的运营成本从156250美元降低到61460美元。
已知数据不平衡，无故障情况比有故障情况多59倍，模型会倾向于预测没有故障。因此，我们可以通过应用SMOTE来尝试减少这种影响，通过在故障特征之间插值创建更多合成样本来增加代表性不足的类别的样本。

```python
from imblearn.over_sampling import SMOTE

oversample = SMOTE(random_state=3)
X_train2, y_train2 = oversample.fit_resample(X_train, y_train)
```

```python
model.fit(X_train2, y_train2)
print("Balanced accuracy score: {:.4f}%".format(balanced_accuracy_score(y_test, model.predict(X_test)) * 100))

tn, fp, fn, tp = confusion_matrix(y_test.tolist(), model.predict(X_test)).ravel()
cost = fp * cost_1 + fn * cost_2
print("cost is", cost, "dollars per", len(y_test), "truck-days")
```

Balanced accuracy score: 95.3696%
cost is 16470 dollars per 16000 truck-days

```python
print("cost savings in percent = {:.4f}%".format((1 - cost/min(check_all_trucks_cost, ignore_breakdowns_cost)) * 100))
```

cost savings in percent = 89.4592%

在考虑了类别不平衡之后，我们能够进一步将成本降低到每16000个卡车日16470美元。通过这个例子，我们证明了为预测性维护训练的模型能够将运营成本降低89.45%。

### 13.3.3 流程自动化

通过使用人工智能进行流程自动化，运营可以进一步精简。与其让人类执行平凡和重复性的任务，我们可以通过使用机器人流程自动化来自动化这些任务。

机器人流程自动化（RPA）是一种通过使用模拟人类动作的机器人来自动化数字操作的技术。机器人可以模仿和学习基于规则的动作，并以与人类相同的方式与任何系统或程序交互。另一方面，RPA机器人可以全天候工作而不疲劳，并且在程序中不会像人类那样表现出偏见。人工智能被用于RPA中，以帮助处理来自各种媒体（如文本、图像、网页、PDF和视频）的半结构化和非结构化数据。例如，光学字符识别是应用于RPA中最常见的人工智能形式之一，用于识别扫描文档上的打印和手写字符。

因此，RPA服务已成为业务运营的重要组成部分。许多企业运营职责，包括市场营销、信息技术（IT）、调度和时间跟踪，都可以实现自动化。IT系统作为任何公司的支柱，是RPA技术的最大受益者。

在本例中，我们将介绍如何使用UiPath [3]通过RPA自动化表单填写过程。

-   步骤1：让我们首先创建一个包含虚假个人详细信息的csv文件，如下图13.3所示。Google表单将使用这些数据填充。
-   步骤2：打开你的UiPath工作室，点击“Process”，如图13.4所示。
-   步骤3：为你的流程选择一个名称，然后点击“Create”按钮，如图13.5所示。
-   步骤4：点击“Open Main Workflow”，如图13.6所示。
-   步骤5：点击“Drop Activity Here”，然后从活动框中搜索“Sequence”活动，如图13.7所示。

## 13.3 人工智能在运营中的应用

第6步：选择一个序列活动后，点击“在此处放置活动”，搜索“读取CSV”活动，并按图13.8所示添加它。“读取CSV”活动用于读取CSV文件。

第7步：点击文件夹图标，提供CSV文件的地址。然后，通过点击“+”图标，再点击“创建变量”，创建一个新的输出变量，如图13.9所示。勾选CSV表头文件，这样我们就可以使用CSV的表头，例如“姓名”、“地址”和“联系方式”。

第8步：将变量命名为`data`并按回车键，如图13.10所示。

第9步：现在，通过点击“+”按钮并在搜索栏中搜索，添加“遍历每一行”活动，如图13.11所示。这将允许我们逐行处理CSV文件的每一行。

第10步：在“遍历”下，提供一个名为`CurrentRow`的迭代变量，如图13.12所示。在“输入”下，点击我们之前在`read_csv`过程中定义的`data`变量。

第11步：现在，在你选择的浏览器中打开要填写的Google表单链接，如图13.13所示。

第12步：现在，在每个行活动的主体中，点击“+”按钮并添加“使用应用程序/浏览器”活动，如图13.14所示。这将允许我们打开浏览器。

第13步：点击“指示要自动化的应用程序”按钮，如图13.15所示。

第14步：在“浏览器URL”下提供Google表单链接。点击“+”号，搜索“键入”活动，并将其添加到序列中，如图13.16所示。在此示例中，我们将创建3组“键入”活动，因为我的Google表单中有3个字段，但你可以根据需要添加任意数量。

第15步：首先确保你的Google表单已在UiPath的后台打开，然后点击“在Edge中指示”（图13.17）。

第16步：点击网页上要键入/添加数据的字段，并将其锚定到某个描述性内容上，如图13.18所示。

第17步：键入`CurrentRow("Name").ToString`以引用CSV文件中的“姓名”变量，如图13.19所示。对所有需要“键入活动”操作的字段重复步骤14到17。

第18步：现在搜索“点击活动”并按图13.20所示添加它。

第19步：通过单击一次按钮，再单击一次“提交”字样，将点击锚定到提交按钮，如图13.21所示。

第20步：点击“+”按钮并搜索“导航浏览器”。将其添加到序列中，如图13.22所示。

第21步：选择“关闭标签页”以关闭表单，如图13.23所示。

第22步：现在我们的流程已准备就绪，你只需点击绿色的“播放”按钮即可运行。RPA脚本将读取CSV文件中所有可用的行，并将它们逐一填入Google表单，无需任何人工交互。

此示例演示了如何使用RPA来自动化重复性任务，例如将详细信息填入Google表单。RPA还有许多其他有用的应用，例如发票自动化、员工入职、工资自动化等等。各种业务运营的自动化可以帮助减少人类完成的任务量，从而提高整个业务的运营效率。

## 练习

1. 列出运营部门的三个不同角色和职责。
2. 解释业务流程管理的目的，并列出涉及的五个步骤。
3. 解释六西格玛的目的，并列出涉及的五个步骤。
4. 识别运营管理中的三个不同挑战。
5. 对于第4点中列出的每个挑战，找出一种人工智能可能用于缓解该问题的方法。
6. 开发一个流程自动化机器人，该机器人可以使用UiPath帮助创建新账户并发送确认电子邮件。

## 参考文献

1. Aryashah2k (2022) 事件根本原因分析。https://www.kaggle.com/code/aryashah2k/incident-root-cause-analysis。访问于2023年4月27日
2. Gary (2021) 什么是运营管理 - 定义与指南。https://checkflow.io/what-is-operations-management。访问于2023年4月27日
3. Ramswarup K (2020) 使用UiPath自动化Google表单填写任务 - GeeksforGeeks。https://www.geeksforgeeks.org/automating-a-google-form-filling-task-using-uipath/。访问于2023年4月27日
4. Sakshi G (2022) 供应链管理与运营管理。https://www.tutorialspoint.com/supply-chain-management-vs-operations-management。访问于2023年4月27日
5. VectorMine (2023) BPM矢量插图轮廓业务流程库存矢量（免版税）1341921746 | Shutterstock。https://www.shutterstock.com/image-vector/bpm-vector-illustration-outlined-business-process-1341921746。访问于2023年5月13日
6. VectorMine (2023) 六西格玛技术工具流程改进库存矢量（免版税）1999676261 | Shutterstock。https://www.shutterstock.com/image-vector/six-sigma-techniques-tools-process-improvement-1999676261。访问于2023年5月13日
7. UCIML (2016) 斯堪尼亚卡车的空气压力系统故障。https://www.kaggle.com/datasets/uciml/aps-failure-at-scania-trucks-data-set。访问于2023年4月27日

# 第14章
## 人工智能在公司财务中的应用

**学习成果：**

- 理解公司财务部门的角色和职责。
- 能够列出公司财务部门面临的一些挑战。
- 识别人工智能可以应用于公司财务的方式。
- 开发用于预测信用违约和预测信用卡欺诈的人工智能解决方案。

## 14.1 公司财务简介

财务部门负责监督公司内所有涉及资金的运营。融资、风险分析、投资、会计和合规等任务由财务部门执行[1]。

**融资**

公司需要资金或资本来运营，有多种方式可以获得资金。财务部门负责决定公司的资本结构，并为运营筹集资金。企业可以使用多种工具为其运营融资。这些工具包括公司债券、银行贷款、股票和其他金融工具。为了获得所需的资金，财务部门需要谈判贷款条款、与潜在投资者建立联系，并与现有股东保持关系。他们还必须考虑每种融资方案的利弊，以最好地匹配公司的需求。

**投资**

企业领导者寻求财务部门关于如何投资可用资金的指导。财务部门的顾问会识别有利可图的机会企业可以采取的行动。他们通过分析各种机会的预期回报以及资助这些项目所需的资金，来比较不同的投资项目（包括公司内部和外部的项目）。他们还必须决定资助哪些项目以及资助多少，以帮助公司实现利润最大化。

### 风险分析

评估财务风险是财务部门支持企业成功的方式之一。他们可以通过审查贷款条款、研究客户的信用记录以及审查所在行业的价格变化来管理风险。通过对业务运营进行财务分析，财务部门可以为企业提供最佳前进方向的建议，以最小化财务风险。

### 账户管理

应收账款和应付账款由财务部门成员监督。他们通过支付欠款、发送发票以及采取措施收回仍欠公司的款项，确保组织履行其合同承诺。财务部门还负责跟踪和记录所有交易，以方便进行财务审计。

### 合规性

财务部门还有助于维护对适用金融法规和政策的遵守。这涉及对公司财务程序进行审计、与监管官员接触，并确保公司资产和财务记录相互一致。此外，他们负责准备任何必要的报告，以公开披露公司的收益或财务政策。

## 14.2 人工智能在金融中的应用

将人工智能应用于企业金融至关重要。企业金融投资和交易是企业活动的关键形式，不仅对特定行业，而且对国家和地区经济，乃至整个社会都有重大影响。

- (1) **流程自动化**
流程自动化可用于财务部门，以简化重复性流程。通过提取信息并验证交易的合法性来处理索赔，可以使用人工智能和机器人流程自动化来检测和识别发票中的文本。文档也可以被分类，以便正确标记并路由到合适的团队。此类示例有助于减少财务团队花费的时间，并使他们能够执行更复杂的任务。

- (2) **信用违约**
破产和违约是公司面临的重大风险，因为它们可能永远无法收回提供服务所得的现金，甚至无法收回借给债务人的资本。我们可以利用人工智能来预测破产，同时考虑与我们交易的公司的财务状况。更高的违约预测准确性将使企业能够更好地预测并计划有效地收回款项。

- (3) **欺诈检测**
欺诈是企业面临的另一种财务风险。企业可能因不良行为者进行的欺诈交易而损失金钱或库存。退款欺诈就是一个例子，客户在收到货物后，通过退款流程直接向支付处理器请求退款，而未通知企业。此类情况会导致库存损失，因为成本将由企业承担。人工智能可用于通过标记潜在的欺诈活动并提供交易是否为欺诈的概率来降低此类风险。

- (4) **执行监管**
业务运营需要遵守所在国家的金融法规，不遵守这些法规可能会给企业带来有害后果。其中一个例子是反洗钱法，该法旨在防止非法资金被伪装成合法交易。在这种情况下，人工智能可用于通过协助身份验证和进行客户尽职调查来帮助遵守监管要求。

## 14.3 人工智能在企业金融中的应用

### 14.3.1 违约预测

信用风险建模是评估借款人违约可能性的过程[2]。这是通过从先前借款人的历史数据中提取见解来实现的。银行和其他金融机构利用信用风险模型来改进其关于向谁贷款、贷款多少以及何时收回的决策过程。同样，企业可以应用相同的技术来确定其客户对企业（B2B）信用交易的信用风险。

当企业更好地理解导致借款人违约风险的因素时，他们就能就向谁贷款、提供多少贷款以及何时收回做出更明智的决策。他们实现这一目标的一种方法是通过使用机器学习来提高其预测信用风险的能力。机器学习模型能够从过去的数据中提取见解，并识别可能违约的客户。此外，使用机器学习的算法可以随着时间的推移从数据中获取新知识，这使它们能够在收集更多数据时改进预测。

在本练习中，我们将预测一家公司是否会破产，从而违约支付。我们将使用带有SMOTE的支持向量机来实现这一目标。

首先，让我们开始下载和导入数据。我们将使用的数据集可以从[3]获取：https://www.kaggle.com/datasets/lupitaastari/bankruptcy?select=bankruptcy_Train.csv。

我们将把bankruptcy_Train中提供的数据分为训练集和测试集，因为提供的测试集没有为我们提供标签来验证我们的模型在预测破产方面的成功程度。

```python
import pandas as pd
import numpy as np
df = pd.read_csv("Finance/bankruptcy_Train.csv")
fields = pd.read_excel("Finance/bankruptcy DataField.xlsx")
```

```python
df
```

| | Attr1 | Attr2 | Attr3 | Attr4 | Attr5 | Attr6 | Attr7 | Attr8 | Attr9 | Attr10 | ... | Attr56 | Attr57 | Attr58 | Attr59 | Attr60 | Attr61 | Attr62 | Attr63 | Attr64 | class |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | -0.031545 | -0.091313 | -0.040269 | -0.013529 | 0.007406 | -0.016047 | -0.000264 | 0.641242 | -0.748395 | 0.126789 | ... | 0.014367 | 0.005457 | -0.014143 | -0.020924 | 0.068399 | -0.214478 | -0.013915 | -0.173939 | -0.046788 | 0 |
| 1 | -0.231729 | -0.049448 | 0.304381 | -0.080975 | 0.007515 | -0.016047 | -0.034963 | 0.074710 | 0.469815 | 0.073759 | ... | 0.008492 | -0.008385 | -0.008666 | -0.023095 | -0.033498 | -0.205796 | -0.015174 | -0.073056 | -0.027236 | 0 |
| 2 | -0.058602 | 0.065060 | -0.488404 | -0.189489 | 0.006572 | -0.016047 | -0.004954 | -0.456287 | 0.270351 | -0.071287 | ... | 0.010819 | 0.006779 | -0.009437 | -0.007919 | -0.043455 | 0.019740 | -0.011736 | -0.291624 | -0.033580 | 0 |
| 3 | -0.069376 | 0.044641 | -0.181684 | -0.140032 | 0.007477 | -0.010915 | -0.005599 | -0.462971 | -0.286746 | -0.085266 | ... | 0.010683 | 0.005384 | -0.010840 | 0.001381 | -0.042828 | -0.350519 | 0.002969 | -0.554685 | -0.046823 | 0 |
| 4 | 0.236424 | -0.051912 | 0.678337 | -0.014680 | 0.007879 | -0.016047 | 0.057418 | 0.097183 | 0.423405 | 0.076880 | ... | 0.010970 | 0.025295 | -0.011056 | -0.022535 | -0.035892 | -0.181557 | -0.015623 | -0.027841 | -0.023694 | 0 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 9995 | -0.079533 | 0.034814 | -0.492082 | -0.189873 | 0.006687 | -0.006462 | -0.008582 | -0.374739 | -0.372026 | -0.034110 | ... | 0.009554 | 0.003007 | -0.009712 | -0.020924 | 0.068399 | -0.214478 | -0.013915 | -0.173939 | -0.046788 | 0 |
| 9996 | -0.081046 | -0.095260 | 0.184167 | 0.021280 | 0.007497 | -0.034968 | -0.009689 | 0.689695 | -0.393121 | 0.123218 | ... | 0.009243 | 0.002485 | -0.009400 | -0.023095 | -0.033498 | -0.205796 | -0.015174 | -0.073056 | -0.027236 | 0 |
| 9997 | -0.230571 | 0.061341 | -0.830634 | -0.222373 | 0.006716 | -0.013742 | -0.042210 | -0.471830 | -0.351828 | -0.084068 | ... | 0.009841 | -0.025046 | -0.009998 | -0.007919 | -0.043455 | 0.019740 | -0.011736 | -0.291624 | -0.033580 | 0 |
| 9998 | -0.108156 | 0.029524 | 0.102420 | -0.042692 | 0.008123 | -0.018374 | -0.013544 | -0.355796 | -0.480877 | -0.026274 | ... | 0.009595 | -0.000439 | -0.009101 | 0.001381 | -0.042828 | -0.350519 | 0.002969 | -0.554685 | -0.046823 | 0 |
| 9999 | -0.068674 | -0.081793 | 0.734155 | 0.039538 | 0.007850 | 0.001952 | -0.005791 | 0.293253 | -0.398417 | 0.066852 | ... | 0.009162 | 0.003478 | -0.009319 | -0.022535 | -0.035892 | -0.181557 | -0.015623 | -0.027841 | -0.023694 | 0 |

## 14.3 人工智能在公司金融中的应用

... ... ... ... ... ... ... ...
9995 -0.016201 -0.043479 -0.320006 0.002964 -0.554635 -0.043685 0
9996 -0.021760 -0.040991 0.081487 -0.017605 0.275468 -0.040571 0
9997 -0.009408 -0.038734 -0.250595 -0.005232 -0.463932 -0.040395 0
9998 -0.005170 -0.022103 -0.298745 -0.013596 -0.194810 -0.043671 0
9999 -0.023124 -0.015060 -0.029375 -0.018460 0.503620 -0.017615 0

[10000 行 x 65 列]

```python
{i.split("\xa0- ")[0]:i.split("\xa0- ")[1] for i in fields["Data fields"].tolist()}
```

```python
{'attr1': '净利润 / 总资产',
 'attr2': '总负债 / 总资产',
 'attr3': '营运资本 / 总资产',
 'attr4': '流动资产 / 短期负债',
 'attr5': '[(现金 + 短期证券 + 应收账款 - 短期负债) / (营业费用 - 折旧)] * 365',
 'attr6': '留存收益 / 总资产',
 'attr7': 'EBIT / 总资产',
 'attr8': '权益账面价值 / 总负债',
 'attr9': '销售额 / 总资产',
 'attr10': '权益 / 总资产',
 'attr11': '(毛利 + 非经常性项目 + 财务费用) / 总资产',
 'attr12': '毛利 / 短期负债',
 'attr13': '(毛利 + 折旧) / 销售额',
 'attr14': '(毛利 + 利息) / 总资产',
 'attr15': '(总负债 * 365) / (毛利 + 折旧)',
 'attr16': '(毛利 + 折旧) / 总负债',
 'attr17': '总资产 / 总负债',
 'attr18': '毛利 / 总资产',
 'attr19': '毛利 / 销售额',
 'attr20': '(存货 * 365) / 销售额',
 'attr21': '销售额 (n) / 销售额 (n-1)',
 'attr22': '营业活动利润 / 总资产',
 'attr23': '净利润 / 销售额',
 'attr24': '毛利 (3年) / 总资产',
 'attr25': '(权益 - 股本) / 总资产',
 'attr26': '(净利润 + 折旧) / 总负债',
 'attr27': '营业活动利润 / 财务费用',
 'attr28': '营运资本 / 固定资产',
 'attr29': '总资产的对数',
 'attr30': '(总负债 - 现金) / 销售额',
 'attr31': '(毛利 + 利息) / 销售额',
 'attr32': '(流动负债 * 365) / 产品销售成本',
 'attr33': '营业费用 / 短期负债',
 'attr34': '营业费用 / 总负债',
 'attr35': '销售利润 / 总资产',
 'attr36': '总销售额 / 总资产',
 'attr37': '(流动资产 - 存货) / 长期负债',
 'attr38': '固定资本 / 总资产',
 'attr39': '销售利润 / 销售额',
 'attr40': '(流动资产 - 存货 - 应收账款) / 短期负债',
 'attr41': '总负债 / ((营业活动利润 + 折旧) * (12/365))',
 'attr42': '营业活动利润 / 销售额',
 'attr43': '应收账款周转天数 + 存货周转天数',
 'attr44': '(应收账款 * 365) / 销售额',
 'attr45': '净利润 / 存货',
 'attr46': '(流动资产 - 存货) / 短期负债',
 'attr47': '(存货 * 365) / 产品销售成本',
 'attr48': 'EBITDA (营业活动利润 - 折旧) / 总资产',
 'attr49': 'EBITDA (营业活动利润 - 折旧) / 销售额',
 'attr50': '流动资产 / 总负债',
 'attr51': '短期负债 / 总资产',
 'attr52': '(短期负债 * 365) / 产品销售成本)',
 'attr53': '权益 / 固定资产',
 'attr54': '固定资本 / 固定资产',
 'attr55': '营运资本',
 'attr56': '(销售额 - 产品销售成本) / 销售额',
 'attr57': '(流动资产 - 存货 - 短期负债) / (销售额 - 毛利 - 折旧)',
 'attr58': '总成本 / 总销售额',
 'attr59': '长期负债 / 权益',
 'attr60': '销售额 / 存货',
 'attr61': '销售额 / 应收账款',
 'attr62': '(短期负债 * 365) / 销售额',
 'attr63': '销售额 / 短期负债',
 'attr64': '销售额 / 固定资产',
 'class': '响应变量 Y: 0 = 未破产; 1 = 破产'}
```

然后让我们可视化类别计数。

```python
pd.value_counts(df["class"]).plot.bar()
```

![](img/bceb168784e25043b055828414392650_291_0.png)

将数据拆分为训练集和测试集。

```python
train = df[:int(0.8*(len(df)))]
test = df[int(0.8*(len(df))):]
```

分别可视化训练集和测试集的类别计数。

```python
pd.value_counts(train["class"]).plot.bar()
```

![](img/bceb168784e25043b055828414392650_292_0.png)

```python
pd.value_counts(test["class"]).plot.bar()
```

![](img/bceb168784e25043b055828414392650_292_1.png)

```python
pd.value_counts(df["class"])[1] / pd.value_counts(df["class"])[0]
```

```
0.020720628763907317
```

让我们将数据拆分为特征 (X) 和标签 (Y)。

```python
from collections import Counter
train_X, train_Y = train.drop("class", axis = 1), train["class"]
test_X, test_Y = test.drop("class", axis = 1), test["class"]
# 总结类别分布
counter = Counter(train_Y)
print(counter)
```

```
Counter({0: 7838, 1: 162})
```

如你所见，类别分布高度不平衡。债券违约仅占数据集的约 2%。在此类数据集上训练分类器会产生糟糕的结果，因为模型会简单地将所有交易预测为不太可能违约，因为这样可以达到 98% 的准确率。

例如，让我们尝试使用当前不平衡数据的逻辑回归分类器。

```python
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import balanced_accuracy_score, recall_score, confusion_matrix

model = LogisticRegression(max_iter = 1000)
model.fit(train_X, train_Y)
prediction = model.predict(test_X)

confusion_matrix(test_Y, prediction)
```

```
array([[1956,     3],
       [  41,     0]], dtype=int64)
```

```python
balanced_accuracy_score(test_Y, prediction)
```

```
0.4992343032159265
```

```python
recall_score(test_Y, prediction, average = None)
```

```
array([0.99846861, 0.        ])
```

从混淆矩阵和召回率分数可以看出，由于类别不平衡，模型预测没有人会破产，因为此类情况非常罕见。为了应对不平衡数据集，我们可以使用 SMOTE 来生成更多的少数类样本。

SMOTE 的工作原理是选择特征空间中两个相近的样本，计算它们在特征空间中的一条线，并通过沿该线采样一个新点来生成一个新点。

具体来说，首先从少数类中随机选择一个样本。然后我们为该样本搜索其 k 个最近邻。从这些选定的邻居中选择一个，并在特征空间中两个示例之间的选定点随机创建一个新示例。

让我们看看它是如何工作的。

```python
from imblearn.over_sampling import SMOTE
from sklearn.decomposition import PCA
pca = PCA(n_components=2)
pca.fit(train_X)
pca_train = pca.transform(train_X)
```

这是 SMOTE 之前少数类的图。

```python
import matplotlib.pyplot as plt
plt.scatter(pca_train[train_Y==1][:,0], pca_train[train_Y==1][:,1])
```

![](img/bceb168784e25043b055828414392650_294_0.png)

```python
oversample = SMOTE(random_state=0)
train_X, train_Y = oversample.fit_resample(train_X, train_Y)
```

```python
# 总结新的类别分布
counter = Counter(train_Y)
print(counter)
```

```
Counter({0: 7838, 1: 7838})
```

```python
pca_train = pca.transform(train_X)
```

这是 SMOTE 之后少数类样本的图。

```python
plt.scatter(pca_train[train_Y==1][:,0], pca_train[train_Y==1][:,1])
```

![](img/bceb168784e25043b055828414392650_295_0.png)

现在训练集中类别相等了，让我们再次训练逻辑回归分类器。

```python
model = LogisticRegression(max_iter = 1000, random_state=0)
model.fit(train_X, train_Y)
prediction = model.predict(test_X)
```

```python
confusion_matrix(test_Y, prediction)
```

### 14.3.2 预测信用卡欺诈

拒付欺诈是指个人通过发卡行或支付处理商不诚实地对支付交易提出争议，最终导致拒付[4]。购买者的基本目标是在保留商品所有权的同时获得退款。客户故意发起拒付，而不是联系其购买商品的商家。通过这个过程，他们能够通过拒付流程从公司窃取资金。

每次拒付都会给企业带来成本。如果企业想要对拒付提出争议，通常需要经历一个漫长的争议流程。如果消费者在争议程序中胜诉，公司有义务退还最初向客户收取的金额。企业每年因拒付损失数十亿美元，而其中快速增长的部分归因于欺诈性拒付。

企业必须保持较低的拒付率，以避免产生过高成本并维持其接受主要信用卡的能力。随着拒付欺诈和善意欺诈的普遍增加，企业保持低拒付率变得越来越困难。

在这个示例中，我们将开发一个能够准确检测欺诈性信用卡交易的模型[5]。这个问题很重要，因为错误的正面欺诈检测可能会给客户带来不便，而错误的负面检测则可能导致信用卡公司遭受经济损失。

该数据集包含2013年9月欧洲信用卡持卡人进行的交易。除了“时间”和“金额”特征外，交易已通过主成分分析（PCA）进行转换。“类别”特征表示交易是否为欺诈（1）或非欺诈（0）。该数据集高度不平衡，只有0.172%的交易是欺诈性的。

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
from sklearn.linear_model import LogisticRegression
from imblearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.model_selection import cross_val_predict
from sklearn.metrics import confusion_matrix, balanced_accuracy_score, accuracy_score, recall_score
import matplotlib.pyplot as plt
from imblearn.over_sampling import SMOTE
```

```python
df=pd.read_csv("Finance/creditcard.csv")
```

```python
# 数据集的形状
print("数据集的形状:", df.shape)
```

数据集的形状: (284807, 31)

```python
# 数据概览
print("数据概览:" )
df.head()
```

数据概览:

| Time | V1 | V2 | V3 | V4 | V5 | V6 | V7 | V8 | V9 | ... | V21 | V22 | V23 | V24 | V25 | V26 | V27 | V28 | Amount | Class |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0.0 | -1.359807 | -0.072781 | 2.536347 | 1.378155 | -0.338321 | 0.462388 | 0.239599 | 0.098698 | 0.363787 | ... | -0.018307 | 0.277838 | -0.110474 | 0.066928 | 0.128539 | -0.189115 | 0.133558 | -0.021053 | 149.62 | 0 |
| 1 | 0.0 | 1.191857 | 0.266151 | 0.166480 | 0.448154 | 0.060018 | -0.082361 | -0.078803 | 0.085102 | -0.255425 | ... | -0.225775 | -0.638672 | 0.101288 | -0.339846 | 0.167170 | 0.125895 | -0.008983 | 0.014724 | 2.69 | 0 |
| 2 | 1.0 | -1.358354 | -1.340163 | 1.773209 | 0.379780 | -0.503198 | 1.800499 | 0.791461 | 0.247676 | -1.514654 | ... | 0.247998 | 0.771679 | 0.909412 | -0.689281 | -0.327642 | -0.139097 | -0.055353 | -0.059752 | 378.66 | 0 |
| 3 | 1.0 | -0.966272 | -0.185226 | 1.792993 | -0.863291 | -0.010309 | 1.247203 | 0.237609 | 0.377436 | -1.387024 | ... | -0.108300 | 0.005274 | -0.190321 | -1.175575 | 0.647376 | -0.221929 | 0.062723 | 0.061458 | 123.50 | 0 |
| 4 | 2.0 | -1.158233 | 0.877737 | 1.548718 | 0.403034 | -0.407193 | 0.095921 | 0.592941 | -0.270533 | 0.817739 | ... | -0.009431 | 0.798278 | -0.137458 | 0.141267 | -0.206010 | 0.502292 | 0.219422 | 0.215153 | 69.99 | 0 |

[5 行 x 31 列]

```python
df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 284807 entries, 0 to 284806
Data columns (total 31 columns):
 #   Column  Non-Null Count   Dtype  
---  ------  --------------   -----  
 0   Time    284807 non-null  float64
 1   V1      284807 non-null  float64
 2   V2      284807 non-null  float64
 3   V3      284807 non-null  float64
 4   V4      284807 non-null  float64
 5   V5      284807 non-null  float64
 6   V6      284807 non-null  float64
 7   V7      284807 non-null  float64
 8   V8      284807 non-null  float64
 9   V9      284807 non-null  float64
 10  V10     284807 non-null  float64
 11  V11     284807 non-null  float64
 12  V12     284807 non-null  float64
 13  V13     284807 non-null  float64
 14  V14     284807 non-null  float64
 15  V15     284807 non-null  float64
 16  V16     284807 non-null  float64
 17  V17     284807 non-null  float64
 18  V18     284807 non-null  float64
 19  V19     284807 non-null  float64
 20  V20     284807 non-null  float64
 21  V21     284807 non-null  float64
 22  V22     284807 non-null  float64
 23  V23     284807 non-null  float64
 24  V24     284807 non-null  float64
 25  V25     284807 non-null  float64
 26  V26     284807 non-null  float64
 27  V27     284807 non-null  float64
 28  V28     284807 non-null  float64
 29  Amount  284807 non-null  float64
 30  Class   284807 non-null  int64
dtypes: float64(30), int64(1)
memory usage: 67.4 MB
```

```python
df.describe()
```

| | Time | V1 | V2 | V3 | V4 |
|---|---|---|---|---|---|
| count | 284807.000000 | 2.848070e+05 | 2.848070e+05 | 2.848070e+05 | 2.848070e+05 |
| mean | 94813.859575 | 1.168375e-15 | 3.416908e-16 | -1.379537e-15 | 2.074095e-15 |
| std | 47488.145955 | 1.958696e+00 | 1.651309e+00 | 1.516255e+00 | 1.415869e+00 |
| min | 0.000000 | -5.640751e+01 | -7.271573e+01 | -4.832559e+01 | -5.683171e+00 |
| 25% | 54201.500000 | -9.203734e-01 | -5.985499e-01 | -8.903648e-01 | -8.486401e-01 |
| 50% | 84692.000000 | 1.810880e-02 | 6.548556e-02 | 1.798463e-01 | -1.984653e-02 |
| 75% | 139320.500000 | 1.315642e+00 | 8.037239e-01 | 1.027196e+00 | 7.433413e-01 |
| max | 172792.000000 | 2.454930e+00 | 2.205773e+01 | 9.382558e+00 | 1.687534e+01 |

| | V5 | V6 | V7 | V8 | V9 |
|---|---|---|---|---|---|
| count | 2.848070e+05 | 2.848070e+05 | 2.848070e+05 | 2.848070e+05 | 2.848070e+05 |
| mean | 9.604066e-16 | 1.487313e-15 | -5.556467e-16 | 1.213481e-16 | -2.406331e-15 |
| std | 1.380247e+00 | 1.332271e+00 | 1.237094e+00 | 1.194353e+00 | 1.098632e+00 |
| min | -1.137433e+02 | -2.616051e+01 | -4.355724e+01 | -7.321672e+01 | -1.343407e+01 |
| 25% | -6.915971e-01 | -7.682956e-01 | -5.540759e-01 | -2.086297e-01 | -6.430976e-01 |
| 50% | -5.433583e-02 | -2.741871e-01 | 4.010308e-02 | 2.235804e-02 | -5.142873e-02 |
| 75% | 6.119264e-01 | 3.985649e-01 | 5.704361e-01 | 3.273459e-01 | 5.971390e-01 |
| max | 3.480167e+01 | 7.330163e+01 | 1.205895e+02 | 2.000721e+01 | 1.559499e+01 |

... V21 V22 V23 V24

| | | | | |
|---|---|---|---|---|
| 计数 | 2.848070e+05 | 2.848070e+05 | 2.848070e+05 | 2.848070e+05 |
| 均值 | 1.654067e-16 | -3.568593e-16 | 2.578648e-16 | 4.473266e-15 |
| 标准差 | 7.345240e-01 | 7.257016e-01 | 6.244603e-01 | 6.056471e-01 |
| 最小值 | -3.483038e+01 | -1.093314e+01 | -4.480774e+01 | -2.836627e+00 |
| 25% | -2.283949e-01 | -5.423504e-01 | -1.618463e-01 | -3.545861e-01 |
| 50% | -2.945017e-02 | 6.781943e-03 | -1.19293e-02 | 4.097606e-02 |
| 75% | 1.863772e-01 | 5.285536e-01 | 1.476421e-01 | 4.395266e-01 |
| 最大值 | 2.720284e+01 | 1.050309e+01 | 2.252841e+01 | 4.584549e+00 |

| | V25 | V26 | V27 | V28 | 金额 |
|---|---|---|---|---|---|
| 计数 | 2.848070e+05 | 2.848070e+05 | 2.848070e+05 | 2.848070e+05 | 284807.000000 |
| 均值 | 5.340915e-16 | 1.683437e-15 | -3.660091e-16 | -1.227390e-16 | 88.349619 |
| 标准差 | 5.212781e-01 | 4.822270e-01 | 4.036325e-01 | 3.300833e-01 | 250.120109 |
| 最小值 | -1.029540e+01 | -2.604551e+00 | -2.256568e+01 | -1.543008e+01 | 0.000000 |
| 25% | -3.171451e-01 | -3.269839e-01 | -7.083953e-02 | -5.295979e-02 | 5.600000 |
| 50% | 1.659350e-02 | -5.213911e-02 | 1.342146e-03 | 1.124383e-02 | 22.000000 |
| 75% | 3.507156e-01 | 2.409522e-01 | 9.104512e-02 | 7.827995e-02 | 77.165000 |
| 最大值 | 7.519589e+00 | 3.517346e+00 | 3.161220e+01 | 3.384781e+01 | 25691.160000 |

| 类别 |
|---|
| 计数 284807.000000 |
| 均值 0.001727 |
| 标准差 0.041527 |
| 最小值 0.000000 |
| 25% 0.000000 |
| 50% 0.000000 |
| 75% 0.000000 |
| 最大值 1.000000 |

[8 行 x 31 列]

我们将查看并统计有多少笔交易是欺诈性的，并将其与非欺诈性交易的数量进行比较。

```python
#Plotting the count of each class in the target variable
sns.countplot(x='Class', data=df)

#Adding the title, x-axis label and y-axis label to the plot
plt.title("Distribution of the target variable")
plt.xlabel("Class")
plt.ylabel("Count")

#Displaying the plot
plt.show()
class_counts = df['Class'].value_counts()
print(class_counts)
```

![](img/bceb168784e25043b055828414392650_301_0.png)

```
0    284315
1       492
Name: Class, dtype: int64
```

如图所示，数据集高度不平衡，大部分样本属于类别0（非欺诈），只有极小部分属于类别1（欺诈）。具体来说，类别0有284315个样本，而类别1只有492个样本。目标变量中的这种不平衡会损害机器学习模型的性能，因为模型很可能会偏向于多数类。

现在，让我们绘制非欺诈和欺诈交易的交易金额分布图。第一张图以蓝色显示了类别0（非欺诈）相对于交易金额的分布。另一方面，第二张图以红色显示了类别1（欺诈）的分布。通过直观比较这两组数据，我们可以识别出有助于区分欺诈交易和非欺诈交易的显著差异。

```python
# Create a subplot with two plots side by side
fig, axs = plt.subplots(1, 2, figsize=(15, 5))

# Plot distribution of amount for class 0
sns.distplot(df[df['Class'] == 0]['Amount'], kde=True,
             ax=axs[0], color='b')
axs[0].set_title('Class 0')
axs[0].set_xlabel('Amount')
axs[0].set_ylabel('Count')

# Plot distribution of amount for class 1
sns.distplot(df[df['Class'] == 1]['Amount'], kde=True,
             ax=axs[1], color='r')
axs[1].set_title('Class 1')
axs[1].set_xlabel('Amount')
axs[1].set_ylabel('Count')

plt.show()
```

![](img/bceb168784e25043b055828414392650_302_0.png)

如你所见，红色图（欺诈交易）的交易金额范围比蓝色图（非欺诈交易）小，这表明欺诈交易通常涉及较小的金额，以避免引起注意。

```python
# Create a subplot with multiple plots
fig, axs = plt.subplots(8, 4, figsize=(20, 30))
axs = axs.ravel()

# Plot histograms for all columns
for i, column in enumerate(df.columns):
    sns.histplot(df[df['Class'] == 0][column], ax=axs[i])
    sns.histplot(df[df['Class'] == 1][column], ax=axs[i], color='tab:orange')
    axs[i].set_title(column)

plt.tight_layout()
plt.show()
```

300

14 企业金融中的人工智能

![](img/bceb168784e25043b055828414392650_303_0.png)

![](img/bceb168784e25043b055828414392650_303_1.png)

![](img/bceb168784e25043b055828414392650_303_2.png)

![](img/bceb168784e25043b055828414392650_303_3.png)

![](img/bceb168784e25043b055828414392650_303_4.png)

![](img/bceb168784e25043b055828414392650_303_5.png)

![](img/bceb168784e25043b055828414392650_303_6.png)

![](img/bceb168784e25043b055828414392650_303_7.png)

![](img/bceb168784e25043b055828414392650_303_8.png)

![](img/bceb168784e25043b055828414392650_303_9.png)

![](img/bceb168784e25043b055828414392650_303_10.png)

![](img/bceb168784e25043b055828414392650_303_11.png)

![](img/bceb168784e25043b055828414392650_303_12.png)

![](img/bceb168784e25043b055828414392650_303_13.png)

![](img/bceb168784e25043b055828414392650_303_14.png)

![](img/bceb168784e25043b055828414392650_303_15.png)

![](img/bceb168784e25043b055828414392650_303_16.png)

![](img/bceb168784e25043b055828414392650_303_17.png)

![](img/bceb168784e25043b055828414392650_303_18.png)

![](img/bceb168784e25043b055828414392650_303_19.png)

![](img/bceb168784e25043b055828414392650_303_20.png)

![](img/bceb168784e25043b055828414392650_303_21.png)

![](img/bceb168784e25043b055828414392650_303_22.png)

![](img/bceb168784e25043b055828414392650_303_23.png)

![](img/bceb168784e25043b055828414392650_303_24.png)

![](img/bceb168784e25043b055828414392650_303_25.png)

![](img/bceb168784e25043b055828414392650_303_26.png)

![](img/bceb168784e25043b055828414392650_303_27.png)

![](img/bceb168784e25043b055828414392650_303_28.png)

![](img/bceb168784e25043b055828414392650_303_29.png)

![](img/bceb168784e25043b055828414392650_303_30.png)

让我们可视化数据集中所有特征的直方图，以便更好地理解每个变量的分布情况。检查直方图可以帮助我们确定数据是正态分布、左偏还是右偏，或者是否具有多个峰值。这些信息有助于数据预处理，例如变量的转换或缩放，以及选择合适的建模技术。

```python
# Split the data into features and target
X = df.drop('Class', axis=1)
y = df['Class']
```

采样和数据缩放是数据准备过程中的关键步骤。然而，重要的是仅使用训练数据执行这些操作，以避免数据泄露。数据泄露发生在使用测试集的信息来训练模型时，这可能导致过拟合以及在新的未见数据上表现不佳。

```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=0)
scaler = StandardScaler()
X_train = scaler.fit_transform(X_train)
X_test = scaler.transform(X_test)

sampler = SMOTE(random_state=0)
X_train, y_train = sampler.fit_resample(X_train, y_train)

model = LogisticRegression(random_state=42)
model.fit(X_train, y_train)
y_pred = model.predict(X_test)
```

现在我们已经生成了预测结果，让我们来评估一下结果。

```python
# Calculate precision, recall, and f1-score
accuracy = accuracy_score(y_test, y_pred)
balanced_accuracy = balanced_accuracy_score(y_test, y_pred)
recall_fraud = recall_score(y_test, y_pred)
recall_non_fraud = recall_score(y_test, y_pred, pos_label=0)
print(recall_non_fraud)

# Print the metrics
print('Accuracy Score: {:.3f}'.format(accuracy.mean()))
print('Recall Fraudulent: {:.3f}'.format(recall_fraud.mean()))
print('Recall Non-Fraudulent: {:.3f}'.format(recall_non_fraud.mean()))
print('Balanced Accuracy Score: {:.3f}'.format(balanced_accuracy.mean()))
print(confusion_matrix(y_test, y_pred))
```

```
0.9760715625586194
Accuracy Score: 0.976
Recall Fraudulent: 0.918
Recall Non-Fraudulent: 0.976
Balanced Accuracy Score: 0.947
[[83255  2041]
 [    12   135]]
```

如你所见，我们成功地召回了91.8%的欺诈交易，同时确保97.6%的正常交易不会被我们的模型标记出来。只有2.4%的交易可能会被拒绝或需要进一步验证。

## 练习

- (1) 列出企业金融部门的三个不同角色和职责。
- (2) 能够列出企业金融部门面临的一些挑战。
- (3) 识别企业金融中的三个不同挑战。
- (4) 对于第3点中列出的每个挑战，找出一种人工智能可能用于缓解该问题的方法。
- (5) 开发用于预测电子商务欺诈的人工智能解决方案。我们将使用此数据集[6]：https://www.kaggle.com/datasets/vbinh002/fraud-ecommerce。该数据集包含关于各种购买交易收集的信息。在本练习中，尝试运用你目前所学的知识，开发一个可以分类交易是否为欺诈的模型。

## 参考文献

- 1. Team IE (2023) What is the role of the finance department in business? In: Indeed. https://sg.indeed.com/career-advice/career-development/role-of-finance-department. Accessed 27 Apr 2023
- 2. Ajitesh K (2022) Credit risk modeling and machine learning use cases—data analytics. https://vitalflux.com/credit-risk-modeling-machine-learning-use-cases/. Accessed 27 Apr 2023

## 参考文献

3.  Lupitaastari (2020) 破产数据集。载于：Kaggle。https://www.kaggle.com/datasets/lupitaastari/bankruptcy。访问于 2023 年 4 月 27 日

4.  Team F (2022) 拒付欺诈：是什么以及如何预防。https://www.forter.com/blog/chargeback-fraud-what-it-is-and-how-to-prevent-it/。访问于 2023 年 4 月 27 日

5.  Mlg-ulb (2019) 信用卡欺诈检测。https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud。[在线；访问于 2023-02-13]，访问于 2023 年 4 月 27 日

6.  Vu B (2018) 欺诈性电子商务。https://www.kaggle.com/datasets/vbinh002/fraud-ecommerce

# 第 15 章
商业法中的人工智能

学习成果：

-   认识构成商业法的要素。
-   分析不同商业结构之间的差异，并记住选择使用时的考虑因素。
-   能够列出不同类型的商业法律。
-   识别人工智能如何应用于商业法律领域。
-   开发用于法律文件摘要、合同审查和法律研究的人工智能解决方案。

## 15.1 商业法导论

法律是一种被广泛接受和维护的概念或因果联系，一旦违反，就会带来诸如伤害、痛苦、失败或损失之类的惩罚 [12]。法律是可执行的法规，规定了个人和公司必须如何行事。它们的制定是为了确立责任并维护法治。法律主要是地方权威人物（如立法机构或国王）正式或非正式立法的结果。法律具有制定机构的权威和力量，任何违反法律的人都将面临后果。

法律的合法性源于其基于公认的理念，例如颁布者的主权权威或每项法律的公正性。法律通常通过观察或实验得出，定义了事件原因与结果之间的精确联系。

商业法，也称为商法或商事法，是管理从事商业活动的企业的法规体系 [5]。商业法涵盖了与企业相关的所有法律，包括设立法、雇佣法、知识产权法、合同法与谈判、税收、诉讼、破产法和反垄断法。这些法规可能通过以下方式颁布：

-   协议
-   公约
-   国际或国内立法

所有类型的企业都有一个共同点：它们必须遵守必要的准则和法规 [5]。无论是帮助企业起步的设立法，还是帮助企业解散的破产法，企业的整个生命周期都建立在这些规范和约束其并赋予其结构的规则之上。

存在多种类型的企业结构，每种结构都受到法律的不同监管。以下是选择合适企业结构时的一些考虑因素 [3]：

-   **税收**
    税务义务、纳税人和适用的税收豁免因企业的组织方式而异。
-   **责任**
    在某些企业结构中，如果企业未能履行其财务义务，所有者的个人资产可能面临风险。
-   **层级结构**
    企业层级的规模和职责因所选的企业组建结构而异。
-   **文件和许可**
    向实体备案和获得必要许可的过程将因企业结构类型而异。因此，年度报告和文件要求也会有所不同。

### 15.1.1 企业类型

选择合适的企业类型进行运营是一项重要的战略，将影响企业的运营方式。不同类型的企业结构具有不同的责任、义务、特权和限制。以下是一些不同的企业结构类型：

-   **独资企业**
    在独资企业中，你和你的企业是一体的。优点是设立成本较低，并且你对所有业务决策拥有完全控制权。缺点是你没有责任保护，个人资产面临风险。
-   **合伙企业**
    合伙企业是由几个人共享资源来经营企业时形成的。这可以通过多种方式完成，但通常通过合伙协议正式确定，该协议规定了合伙人在企业中的所有权和损益百分比。
    -   普通合伙：普通合伙中的所有合伙人都享有平等的权利和义务。公司的日常管理由合伙人分担。
    -   有限合伙：这种企业结构中的一些合伙人是“沉默合伙人”，这意味着他们不承担公司的责任。他们的主要义务是投资资金。在有限合伙中，至少有一名普通合伙人负责决策。由于沉默合伙人对业务的参与极少，他们的个人资产免受责任影响。普通合伙人是承担自身资金风险的人。
    -   有限责任合伙：每个合伙人都对业务决策负责。然而，每个合伙人都免受其他合伙人的责任影响。如果其他合伙人被起诉，合伙人可以免于失去个人资产的可能性。
    -   有限责任有限合伙：这些是普通合伙人和沉默合伙人都受到责任保护的有限合伙企业。

#### 公司

公司是由投资者和董事会拥有的企业实体。营利性公司的目的是在符合股东最佳利益的前提下实现盈利。股东可以从获得投资回报的机会中受益，同时免受贷款人追索其个人资产的风险。

-   S 型公司：S 型公司企业免于纳税。S 型公司最多只能有 100 名股东。
-   C 型公司：C 型公司需缴纳双重征税，因此企业必须支付其税款。然而，其股东需缴纳个人所得税。C 型公司的成员数量不受限制。
-   B 型公司：B 型公司，通常称为“公益公司”，是一种公司认证，确保公司的目标是造福公众（员工、客户、供应商等）而非其股东。目标是在创造利润的同时造福社会。B 型公司与 C 型公司一样，采用双重征税制度。

#### 有限责任公司

有限责任公司是一种流行的企业结构。作为公司的优势包括潜在责任较低。有限责任公司防止公司成员披露个人资产来支付罚款。有限责任公司是穿透实体。成员在其个人纳税申报表上记录公司的利润和损失。这避免了公司面临的双重征税问题。

-   单人有限责任公司：单人有限责任公司由个人或团体拥有。
-   多人有限责任公司：多人有限责任公司有多个个人或团体注册为业务所有者。与其他企业一样，多人有限责任公司必须提交纳税申报表。

-   **非营利组织**
    非营利组织的成立是为了协助各类群体和公共实体。与其他企业不同，其使命宣言并非纯粹为了盈利，通常包含公司寻求服务的社会群体的语言。此外，许多公司的慈善性质使其有资格获得州和联邦税收减免。
    非营利组织和 B 型公司相似，但存在显著差异。非营利组织不为任何人所有，而 B 型公司由股东持有。另一方面，非营利组织由董事会管理。非营利组织还可以举办筹款活动并向投资者募捐以筹集收入。同时，B 型公司仅限于传统方法，如借款或出售股票。

### 15.1.2 商业法律类型

商业法是指管理企业的所有法律。因此，有许多不同类型的法律属于商业法范畴，例如 [5]：

-   **设立法**
    设立法是公司为成立并被承认为法律实体必须遵守的规则。在获得法律的正式认可之前，公司不能合法运营。为确保公司分类的合法性，必须填写适当的文件并满足相关标准。这在设立和公司法的许多领域都是如此。企业必须确定其分类和运营方式。所创立的企业类型将影响所缴纳的税款、管理风格、需要遵守的国家和州级规则等等。
-   **雇佣法**
    雇佣法规定了雇主和雇员的权利和责任。性骚扰、不当工作场所行为、工资、工作场所健康与安全以及非法歧视都是雇佣法涵盖的主题。招聘人员和员工都有根据雇佣法必须遵守的特定权利和义务。雇佣法定义了管理这些法律的规则，也处理未能遵守既定雇佣规范的情况和组织。
-   **知识产权法**
    企业不断投入资金开发新的、突破性的和前瞻性的概念。由于有如此多的尖端不断发展的解决方案，他们希望确保自己的概念没有被窃取或由他人创造。
知识产权包括发明、智力与创意作品、设计、商标、品牌以及用于商业的标识。知识产权法允许企业保护其创造性人才。知识产权法分为多个部分，包括版权和商标。

- **税法**
税款是由联邦和州政府征收并强制执行的货币费用。企业必须缴纳其应缴的税款，否则可能面临严重后果。这些处罚包括巨额罚款和/或严厉的监禁。税款的一些例子包括销售税、员工和工资税、所得税以及财产税。
- **合同法**
合同法规范商业合同的制定、实施和执行。商业合同法使企业和团体更容易达成协议。合同法是商法的重要组成部分。由于许多公司和企业涉及众多协议和讨论，因此必须找到能够承担满足各方需求和愿望并协助他们达成协议的责任的人。
- **反垄断法**
反垄断法是旨在帮助企业维持公平竞争的建议。反垄断立法的目的是为特定行业中的所有参与者或企业建立一个公平的竞争环境。这些法规旨在帮助打击那些积累过多权力并以不公平方式损害他人利益的企业。市场分配、价格固定和垄断是反垄断法试图解决的一些问题。
- **破产法**
尽管没有人愿意申请破产，但这是某些公司必须做的事情。申请破产为企业提供了多种选择，每种选择都有其自身的优点和缺点。宣布破产法律程序的一部分是选择最佳方案来帮助陷入困境的公司。破产由联邦法律管辖。当一家公司决定申请破产时，它必须出庭宣布并重组其债务。

## 15.2 商业法律中的人工智能

法律对企业运营的各个方面都有深远影响[11]。几乎所有商业交易，如销售、采购、合作、合并、收购，甚至重组，都由具有法律约束力的合同支持。如果没有强有力的法律来保护企业的创造性和知识产权，创新就无法蓬勃发展。无论我们是否意识到，我们的法律体系渗透到我们生活的方方面面，并影响着我们的生活方式。

在当今世界，为法律案件生成的信息量正在迅速增加。尽管可能收集了大量有用的信息，但需要花费大量时间进行分析。尤其是在从事法律工作时，这可能是单调且令人沮丧的。与此同时，律师面临着客户、监管机构和法院对速度日益增长的需求。

尽管全球法律服务市场是最大的市场之一，但由于其传统束缚的性质，它仍然在数字化方面严重滞后。法律界在采用新工具和技术进步方面出了名的迟缓。

人工智能在提高法律服务效率方面具有巨大潜力。通过其从大量法律文件中提取信息和识别模式的能力，人工智能能够找到相关信息、发现错误并识别不一致之处。所有这些都有助于提高律师的生产力并减少潜在的昂贵错误。

自然语言处理（NLP）在法律活动的五个方面正变得越来越普遍[4]：

- **法律研究**
通过法律研究来寻找用于法律决策的信息。这通常涉及搜寻法规和案例法，以发现与手头特定问题相关的内容。法规是由立法机构产生的文件，而案例法是由法院产生的。
- **电子发现**
电子发现或电子取证是指在法律程序或调查中，为响应制作要求而定位和收集电子存储信息的过程。这里的一个主要挑战是从标准硬盘驱动器上可能数十万个文件中进行筛选，以确定哪些内容相关，哪些不相关。
- **合同审查**
律师经常评估合同，提供改进建议，并就是否签署或争取更好条款向客户提供建议。所讨论的合同可以从小而简单（如保密协议）到相当大而复杂（长达数百页）不等。
自动化合同审查工具可用于检查内容大致规范且可预测的文件。该过程涉及将合同分解为组成部分或条款，然后分析每个部分，要么提取重要信息，要么与某些标准（可能是公司持有的其他类似合同集合）进行比较。因此，例如，合同审查系统可能会标记缺少处理贿赂的短语，或突出显示价格上涨条款缺少百分比限制。
- **文档自动化**
文档自动化系统通常采用填空方法，允许根据一组标准创建定制的法律文件。然而，生成文件所需的信息可以通过迭代的问答对话（如聊天机器人）来获取。在这种情况下，文档自动化系统的用户界面与法律咨询系统的用户界面相似。
- **法律建议**
法律顾问是交互式系统，根据其提出的一系列问题，生成针对用户需求和情况的建议。通常，这涉及针对手头案件的问答格式。法律建议可以以文档自动化的形式提供，因为结果通常是某种法律文件。

## 15.3 人工智能在商业法律中的应用

### 15.3.1 法律文件摘要

法律研究是一个劳动密集型且耗时的过程。例如，法律从业者必须阅读长达100页的法院案件，仅为了总结最关键的信息并确定他们的企业是否应该接手此案。因此，自然语言处理（NLP）方法，如信息提取和摘要，为律所节省时间提供了极好的前景。

文档摘要可以减少法律从业者为理解文档整体内容所需阅读的文本量。这可以帮助提高他们通过搜索案件摘要而不是深入研究冗长文档来识别相关文件的效率。

在这个例子中，我们将对美国证券交易委员会发布的一起关于证券操纵性交易的诉讼案件进行文本摘要。这将使用一个在法律文件摘要方面预训练的模型来完成[9]。

使用的文本提取自以下网站：[https://www.sec.gov/news/press-release/2018-28](https://www.sec.gov/news/press-release/2018-28)

要生成摘要，我们需要导入带有预训练权重的模型，对文本进行分词，然后在我们的文本上运行它。

```python
from transformers import AutoTokenizer, AutoModelForSeq2SeqLM

tokenizer = AutoTokenizer.from_pretrained("nsi319/legal-led-base-16384")
model = AutoModelForSeq2SeqLM.from_pretrained("nsi319/legal-led-base-16384")
```

padding = "max_length"

text="""2018年3月2日，美国证券交易委员会宣布对一家英国经纪交易商及其投资经理提起证券欺诈指控，指控其涉及对美国小型上市公司HD View 360 Inc.证券的操纵性交易。美国证券交易委员会还宣布对HD View的首席执行官、另一名个人以及他们控制的三家公司提起指控，指控其操纵HD View的证券以及另一家小型上市公司West Coast Ventures Group Corp.的证券。美国证券交易委员会进一步宣布下达命令暂停HD View证券的交易。这些指控部分源于联邦调查局的一项卧底行动，该行动也导致美国纽约东区联邦检察官办公室对这些被告提起了相关刑事诉讼。在美国纽约东区联邦地区法院提交的起诉书中，美国证券交易委员会指控Beaufort Securities Ltd.及其投资经理Peter Kyriacou操纵了HD View普通股的市场。该计划涉及一名卧底联邦调查局特工，他自称其业务是通过拉高出货计划操纵美国股票。Kyriacou与该特工讨论了在Beaufort账户中存入大量小型公司股票，通过促销推高股价，通过匹配交易操纵股票价格和交易量，然后出售股票以获取巨额利润。美国证券交易委员会对Beaufort和Kyriacou的起诉书指控他们：以代名人名义为卧底特工开设经纪账户，以隐瞒其身份及其与账户中预期交易活动的关联；建议卧底特工可以通过“操纵市场”制造HD View股票流动性的假象，为拉高出货做准备，即通过匹配交易执行多笔HD View股票购买订单，同时理解Beaufort的客户已安排关联方以相同价格同时出售同等数量的股票。美国证券交易委员会在纽约东区联邦地区法院提交的第二份起诉书指控，在与卧底特工的一系列录音电话交谈中，HD View首席执行官Dennis Mancino和William T. Hirschy同意通过使用该特工的经纪人网络为股票制造虚假的散户需求，以换取交易收益的回扣，从而操纵HD View的普通股。根据起诉书，这三人同意Mancino和Hirschy将HD View股票操纵至更高价格，然后使用该特工的经纪人在人为抬高的价格下清算其头寸。美国证券交易委员会的起诉书还指控，Mancino和Hirschy于2018年1月31日执行了一笔由该特工协调的“测试交易”，包括被告下达的卖单由一名经纪人在Beaufort账户中下达的对手买单成交。Mancino和Hirschy并不知道，用于此交易的Beaufort账户是一个由该特工开设并注资的名义账户。美国证券交易委员会的起诉书还指控，在与卧底特工接触之前，Mancino和Hirschy使用他们拥有、控制或关联的经纪账户——包括TJM Investments Inc.、DJK Investments 10 Inc.、WT Consulting Group LLC——进行操纵性的“匹配交易”，操纵了HD View和West Coast的市场。

... 请参考提供的链接获取全文
"""

input_tokenized = tokenizer.encode(text, return_tensors='pt', padding=padding, pad_to_max_length=True, max_length=6144, truncation=True)
summary_ids = model.generate(input_tokenized,
    num_beams=4,
    no_repeat_ngram_size=3,
    length_penalty=2,
    min_length=250,
    max_length=500)
summary = [tokenizer.decode(g, skip_special_tokens=True, clean_up_tokenization_spaces=False) for g in summary_ids][0]

现在让我们看看模型生成了什么。

```
print(summary)
```

2018年3月2日，美国证券交易委员会宣布对一家英国经纪交易商及其投资经理提起证券欺诈指控，指控其涉及对HD View 360 Inc.证券的操纵性交易。美国证券交易委员会在曼哈顿联邦法院提交的起诉书指控Beaufort Securities Ltd.及其投资经理Peter Kyriacou通过拉高出货计划操纵了HD View普通股的市场。根据起诉书，被告以代名人名义为卧底特工开设经纪账户，以隐瞒其身份及其与该股票预期交易活动的关联，然后使用该特工的经纪人网络进行操纵性的“匹配交易”。起诉书还指控，在一系列录音电话交谈中，Mancino和Hirschy讨论了在Beaufort账户中存入大量小型公司股票，通过匹配交易推高股价，通过匹配交易操纵股票价格和交易量，并出售股票以获取巨额利润。在一项平行行动中，美国纽约东区联邦检察官办公室宣布对被告提起刑事指控。3月4日，美国证券交易委员会宣布对Beaufort提起民事禁令诉讼。此案由美国证券交易委员会执法部市场滥用部门的Lara S. Mehraban、Robert Nesbitt和Antonia Chion处理，并得到经济与风险分析部的Joseph G. Sansone以及美国检察官办公室零售战略工作组的协助。美国证券交易委员会的调查由Preethi Krishnamurthy和Shah女士进行，并由Cheryl Crumpton监督。美国证券交易委员会感谢联邦调查局、美国国税局、阿尔伯塔证券委员会和安大略证券委员会在此事上的协助。

让我们看看模型能够总结多少内容。

```
print("Summarized", len(text.split(" ")), "words into", len(summary.split(" ")), "words")
```

```
Summarized 818 words into 301 words
```

该模型能够将文章压缩63%，缩减为301个单词。

### 15.3.2 合同审查助手

管理合同的传统方法需要大量人工操作，并且耗时很长[13]。更不用说，这是对计费人员本可用于向客户收费并为公司创造业务的时间的巨大浪费。

人工智能可以通过帮助自动化某些任务来缓解这一问题。例如，在生成提案的过程中，AI算法可以学会区分一系列保密协议。AI可以在文档集合中识别保密协议，然后根据您的需求设计后续程序。它还可以通过根据预定义的数据规则创建流程来协助合同检查过程，例如“如果这是保密协议，则将此合同发送给x员工进行合规检查。”

AI能够从海量文本中发现模式，并找到各种合同之间的联系。此外，它可以发现错误和异常，并制定模式以改进商业合同。您可以使用它来提取有用信息，例如签署时间和经常重新谈判的合同条款。

这意味着在合同审查过程中收集的信息可用于改进流程、协助重新谈判策略、发现追加销售机会，并逐步提升运营。

在本例中，我们将演示如何利用人工智能通过回答所提供合同中文本的问题来协助合同审查过程[7, 8]。

首先，让我们从下面的链接下载数据集[6]：https://github.com/TheAtticusProject/cuad/raw/main/data.zip。并将内容解压到名为cuad-data的文件夹中。

然后，我们将从https://zenodo.org/record/4599830/files/roberta-base.zip?download=1下载模型权重，并将内容解压到名为cuad-model的文件夹中。

然后，我们可以开始导入预训练模型、分词器和问答数据集。该模型此前已在该数据集上进行过训练，该数据集是为商业合同理解而策划的，将能够回答有关合同的问题。

```
import torch
from transformers import AutoConfig, AutoModelForQuestionAnswering, AutoTokenizer
import json

model_path = "Business_Law/cuad-models/roberta-base/"
config_class, model_class, tokenizer_class = (AutoConfig, AutoModelForQuestionAnswering, AutoTokenizer)
config = config_class.from_pretrained(model_path)
tokenizer = tokenizer_class.from_pretrained(model_path, do_lower_case=True, use_fast=False)
model = model_class.from_pretrained(model_path, config=config)

with open('Business_Law/cuad-data/CUADv1.json') as json_file:
    data = json.load(json_file)

questions = [i["question"] for i in data['data'][0]['paragraphs'][0]['qas']][0:10]
paragraph = ' '.join(data['data'][0]['paragraphs'][0]['context'].split())
```

这是一个关于合同可能被问到的问题示例。

```
questions[2]
```

### 附件 10.6 经销商协议

本经销商协议（以下简称“协议”）由特拉华州公司 Electric City Corp.（以下简称“公司”）与 Electric City of Illinois LLC（以下简称“经销商”）于1999年9月7日签订。

#### 序言

A. 公司业务。公司目前从事销售一种节能设备的业务，该设备被称为“节能器”，其现有组成可能会改进或以其他方式变更（以下简称“产品”）。公司可能从事销售除产品之外的其他产品或其他设备的业务，如果经销商根据本协议第7条行使期权，这些将被视为产品。

B. 陈述。作为公司签订本协议的诱因，经销商陈述其拥有或将拥有促进产品销售和使用的设施、人员和财务能力。作为经销商签订本协议的诱因。

---

这将是模型必须查阅的合同段落，以便为我们提供答案。

```python
paragraph[0:1000]
```

我们可以将问题与我们希望模型从中搜索的文本一起输入模型，以便为我们提供答案。

```python
# concatenates & encodes question and paragraph
encoding = tokenizer.encode_plus(text=questions[2],
    text_pair=paragraph[0:1000])
# extracts the embeddings for model prediction
inputs = encoding['input_ids']
# get the tokens
tokens = tokenizer.convert_ids_to_tokens(inputs)

# make model prediction
outputs = model(input_ids=torch.tensor([inputs]))
```

```python
# get the start and end logits
start_scores = outputs.start_logits
end_scores = outputs.end_logits

# retrieve start & end tokens with the highest probability
start_index = torch.argmax(start_scores)
end_index = torch.argmax(end_scores)

# retrieve the answer predicted by the model
answer = tokenizer.convert_tokens_to_string(tokens[start_index:end_index+1]).strip()
print(answer.strip())
```

1999年9月7日。

如您所见，模型能够从提供的文本中确定协议日期。然而，您可能注意到我们只向模型输入了合同的前1000个字符。Transformer模型使用固定长度输入进行训练，不能输入超过其训练时的令牌数。因此，我们需要通过将输入分割成多个块来解决这个问题，以便我们的网络能够一次处理一个块，然后合并结果。

```python
import torch
import time
from torch.utils.data import DataLoader, RandomSampler, SequentialSampler

from transformers import (
    AutoConfig,
    AutoModelForQuestionAnswering,
    AutoTokenizer,
    squad_convert_examples_to_features
)

from transformers.data.processors.squad import SquadResult, SquadV2Processor, SquadExample
from transformers.data.metrics.squad_metrics import compute_predictions_logits
```

我们将为算法设置以下超参数。这些可以根据不同的用例进行调整。

```python
### Setting hyperparameters
max_seq_length = 512
doc_stride = 256
n_best_size = 1
max_query_length = 64
max_answer_length = 512
do_lower_case = False
null_score_diff_threshold = 0.0
```

我们将使用Squad Examples和Squad Results来帮助我们处理大块文本的数据集。这是通过让网络预测每个单词是答案的起始令牌还是结束令牌来实现的。为此，问题将在从合同分割的每个文本段中重复输入给网络。

```python
examples = []

for i, question in enumerate(questions):
    example = SquadExample(
        qas_id=str(i),
        question_text=question,
        context_text=paragraph,
        answer_text=None,
        start_position_character=None,
        title="Predict",
        answers=None,
    )

    examples.append(example)

features, dataset = squad_convert_examples_to_features(
    examples=examples,
    tokenizer=tokenizer,
    max_seq_length=max_seq_length,
    doc_stride=doc_stride,
    max_query_length=max_query_length,
    is_training=False,
    return_dataset="pt",
    threads=1,
)
```

```python
eval_sampler = SequentialSampler(dataset)
eval_dataloader = DataLoader(dataset, sampler=eval_sampler, batch_size=10)
```

```
convert squad examples to features: 100%
|████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████

让我们从logits中整合答案。

```python
answers = compute_predictions_logits(
    all_examples=examples,
    all_features=features,
    all_results=all_results,
    n_best_size=n_best_size,
    max_answer_length=max_answer_length,
    do_lower_case=do_lower_case,
    output_prediction_file=None,
    output_nbest_file=None,
    output_null_log_odds_file=None,
    verbose_logging=False,
    version_2_with_negative=True,
    null_score_diff_threshold=null_score_diff_threshold,
    tokenizer=tokenizer
)
```

现在，我们将为这份合同中的前10个问题进行预测，并可视化生成的答案。

```python
for q, a in zip(questions, answers.values()):
    print("Question: {0}\nAnswer: {1}\n".format(q, a))
```

问题：高亮显示本合同中与“文件名称”相关的部分（如有），该部分应由律师审阅。详情：合同的名称
答案：DISTRIBUTOR AGREEMENT

问题：高亮显示本合同中与“缔约方”相关的部分（如有），该部分应由律师审阅。详情：签署合同的两方或多方
答案：Electric City of Illinois L.L.C.

问题：高亮显示本合同中与“协议日期”相关的部分（如有），该部分应由律师审阅。详情：合同的日期
答案：7th day of September, 1999.

问题：高亮显示本合同中与“生效日期”相关的部分（如有），该部分应由律师审阅。详情：合同生效的日期
答案：The term of this Agreement shall be ten (10) years (the "Term") which shall commence on the date upon which the Company delivers to Distributor the last Sample, as defined hereinafter.

问题：高亮显示本合同中与“到期日期”相关的部分（如有），该部分应由律师审阅。详情：合同初始条款将在何日到期？
答案：The term of this Agreement shall be ten (10) years (the "Term") which shall commence on the date upon which the Company delivers to Distributor the last Sample, as defined hereinafter.

问题：高亮显示本合同中与“续期条款”相关的部分（如有），该部分应由律师审阅。详情：初始条款到期后的续期条款是什么？这包括自动延期和提前通知的单方面延期。
答案：If Distributor complies with all of the terms of this Agreement, the Agreement shall be renewable on an annual basis for one (1) year terms for up to another ten (10) years on the same terms and conditions as set forth herein.

问题：高亮显示本合同中与“终止续期的通知期”相关的部分（如有），该部分应由律师审阅。详情：终止续期所需的通知期是多久？
答案：If Distributor complies with all of the terms of this Agreement, the Agreement shall be renewable on an annual basis for one (1) year terms for up to another ten (10) years on the same terms and conditions as set forth herein.

问题：高亮显示本合同中与“适用法律”相关的部分（如有），该部分应由律师审阅。详情：哪个州/国家的法律管辖合同的解释？
答案：This Agreement is to be construed according to the laws of the State of Illinois.

问题：高亮显示本合同中与“最惠国”相关的部分（如有），该部分应由律师审阅。详情：是否存在这样的条款：如果第三方在合同所述技术/商品/服务的许可或销售方面获得更优条款，则本合同下该技术/商品/服务的买方应有权获得这些更优条款？
答案：

问题：高亮显示本合同中与“竞业禁止”相关的部分（如有），该部分应由律师审阅。详情：是否存在限制一方与对方竞争或在特定地理区域、业务或技术领域运营的条款？
答案：Term of the Agreement and for a period of eighteen (18) months thereafter, nor will Distributor solicit any customer or potential customer of Company to purchase a competitive product during that period.

### 15.3.3 法律研究助手

在遵循普通法体系的国家（如英国、美国、加拿大、澳大利亚、印度），法律有两个主要来源——成文法（既定法律）和判例（先前案例）。成文法处理将法律原则应用于特定情况（导致提起案件的事实/场景/情形）。判例或先前案例帮助律师了解法院过去如何处理类似情况，并据此准备法律论证。

当律师面对一个情况（可能导致提起案件）时，如果有一个自动系统能够识别出一系列涉及类似情况的相关先前案例，以及最适合当前情况的成文法/法案，这将对他/她非常有益。这样的系统不仅有助于律师，也能让普通人在寻求律师帮助之前，获得初步的理解。它将协助他/她确定其法律问题属于哪一类，可以采取哪些法律行动（通过成文法），以及类似案件的结果是什么（通过判例）。

在本练习中，我们将开发一个人工智能法律研究助手，帮助按相关性对案件进行排序[1]。这将有助于提高律师进行法律研究时的效率，因为相关的案件更有可能首先呈现给他们。首先，我们需要下载数据集并将其放入名为AILA_2019_dataset的文件夹中。数据集可从以下网站获取[10]：https://www.kaggle.com/datasets/ananyapam7/legalai

完成后，我们可以开始导入相关的包和数据集。

```python
import glob
import functools
import datetime as dt
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import os
import random
import re
import numpy as np
import pandas as pd
import csv
```

```python
read_files = glob.glob('Business_Law/AILA_2019_dataset/Object_casedocs/*')
```

```python
with open("object_casedocs.csv", "w") as outfile:
    w=csv.writer(outfile)
    for f in read_files:
        with open(f, "r") as infile:
            w.writerow([" ".join([line.strip() for line in infile])])
```

```python
lst_arr = os.listdir('Business_Law/AILA_2019_dataset/Object_casedocs/')
df_filename = pd.DataFrame(lst_arr, columns = ['Name'])
df_filename
```

```
          Name
0       C1.txt
1      C10.txt
2     C100.txt
3    C1000.txt
4   C1001.txt
...        ...
2909  C995.txt
2910  C996.txt
2911  C997.txt
2912  C998.txt
2913  C999.txt

[2914 rows x 1 columns]
```

我们需要导入评估数据，其中包含标签，标明案件文件是否与特定查询文件相关。如果文件不相关，则相关性标记为0；如果相关，则标记为1。该数据集应总共有195个相关的查询-案件对。

```python
evaluate = pd.read_csv('Business_Law/AILA_2019_dataset/relevance_judgments_priorcases.txt', delimiter = " ", header = None)
evaluate.columns = ["Query_Number", "Q0", "Document" , "Relevance"]
evaluate=evaluate.drop(columns=["Q0"])
evaluate
```

| Query_Number | Document | Relevance |
|---|---|---|
| 0 | AILA_Q1 | C168 | 0 |
| 1 | AILA_Q1 | C382 | 0 |
| 2 | AILA_Q1 | C428 | 0 |
| 3 | AILA_Q1 | C949 | 0 |
| 4 | AILA_Q1 | C2303 | 0 |
| ... | ... | ... | ... |
| 145695 | AILA_Q50 | C1367 | 0 |
| 145696 | AILA_Q50 | C2079 | 0 |
| 145697 | AILA_Q50 | C2066 | 0 |
| 145698 | AILA_Q50 | C1951 | 0 |
| 145699 | AILA_Q50 | C1111 | 0 |

[145700 rows x 3 columns]

现在让我们导入案件文件。

```python
df = pd.read_csv('Business_Law/object_casedocs.csv', header=None)
df.columns = ["Text"]
df
```

| | Text |
|---|---|
| 0 | Masud Khan v State Of Uttar Pradesh Supreme Co... |
| 1 | Prabhakaran Nair, Etc. v State Of Tamil Nadu A... |
| 2 | Hiten P. Dalal v Bratindranath Banerjee Suprem... |
| 3 | Ashok Kumar and Others v State of Tamil Nadu S... |
| 4 | Ashok Dhingra v N.C.T. of Delhi Supreme Court ... |
| ... | ... |
| 2909 | Rajendra Singh v State of Uttaranchal Supreme ... |
| 2910 | Food Corporation Of India & Anr v Seil Ltd. & ... |
| 2911 | State of Kerala v Sasi Supreme Court of India ... |
| 2912 | Columbia Sportswear Company v Director Of Inco... |
| 2913 | Bharat Gurjar and others v State of Rajasthan ... |

[2914 rows x 1 columns]

我们需要知道哪段文本来自哪个案件文件，因此我们将文件名与文本连接起来。

```python
df = pd.concat([df_filename, df], axis = 1)
df
```

| | Name | Text |
|---|---|---|
| 0 | C1.txt | Masud Khan v State Of Uttar Pradesh Supreme Co... |
| 1 | C10.txt | Prabhakaran Nair, Etc. v State Of Tamil Nadu A... |
| 2 | C100.txt | Hiten P. Dalal v Bratindranath Banerjee Suprem... |

### 数据预处理

我们首先需要使用正则表达式和`strip`方法将文本转换为小写，并移除标点符号、数字和特殊字符。数字通常除了日期外对文本意义不大，因此予以移除。

```python
import re
#Convert lowercase remove punctuation and Character
#and then strip
text = df.iloc[0]["Text"]
text = re.sub(r'[^\w\s]', '', str(text).lower().strip())
text = re.sub(r'\d+', '', text)
txt = text.split()
print(txt[0:100])
```

['masud', 'khan', 'v', 'state', 'of', 'uttar', 'pradesh', 'supreme', 'court', 'of', 'india', '26', 'september', '1973', 'writ', 'petition', 'no', '117', 'of', '1973', 'the', 'judgment', 'was', 'delivered', 'by', 'a', 'alagiriswami', 'j', '1', 'petitioner', 'masud', 'khan', 'prays', 'for', 'his', 'release', 'on', 'the', 'ground', 'that', 'he', 'an', 'indian', 'citizen', 'has', 'been', 'illegally', 'arrested', 'and', 'confined', 'to', 'jail', 'under', 'paragraph', '5', 'of', 'the', 'foreigners', 'internment', 'order', '1962', 'he', 'had', 'come', 'to', 'india', 'from', 'pakistan', 'on', 'the', 'basis', 'of', 'a', 'pakistani', 'passport', 'dated', '1371954and', 'indian', 'visa', 'dated', '941956', 'in', 'his', 'application', 'for', 'visa', 'he', 'had', 'stated', 'that', 'he', 'had', 'migrated', 'to', 'pakistan', 'in', '1948', 'and', 'was', 'in']

接下来，我们应该移除停用词。停用词是指对文本意义贡献不大的词语。移除它们可以减少计算资源的浪费，并确保算法不会将这些词纳入考量。

```python
#remove stopwords
import nltk
nltk.download('stopwords')
lst_stopwords = nltk.corpus.stopwords.words("english")
txt = [word for word in txt if word not in lst_stopwords]
print(txt[0:100])
```

['masud', 'khan', 'v', 'state', 'uttar', 'pradesh', 'supreme', 'court', 'india', '26', 'september', '1973', 'writ', 'petition', '117', '1973', 'judgment', 'delivered', 'alagiriswami', 'j', '1', 'petitioner', 'masud', 'khan', 'prays', 'release', 'ground', 'indian', 'citizen', 'illegally', 'arrested', 'confined', 'jail', 'paragraph', '5', 'foreigners', 'internment', 'order', '1962', 'come', 'india', 'pakistan', 'basis', 'pakistani', 'passport', 'dated', '1371954and', 'indian', 'visa', 'dated', '941956', 'application', 'visa', 'stated', 'migrated', 'pakistan', '1948', 'government', 'service', 'pakistan', 'pwd', 'darogha', 'given', 'permanent', 'address', 'hyderabad', 'sind', '2', 'statements', 'correct', 'petitioner', 'would', 'clearly', 'pakistani', 'national', 'fact', 'brought', 'counter', 'affidavit', 'filled', 'behalf', 'respondent', 'petitioner', 'filed', 'affidavit', 'stating', 'appointed', 'police', 'constable', 'hasanganj', 'police', 'station', 'district', 'fatehpur', 'february', '1947', 'continued', 'police', 'constable', 'till']

[nltk_data] Downloading package stopwords to
[nltk_data]     C:\Users\YuJin\AppData\Roaming\nltk_data...
[nltk_data]   Package stopwords is already up-to-date!

最后，我们需要执行词形还原。词形还原使我们能够获取给定单词的词根形式。这有助于减少文本中使用的词元变体，因为具有相同含义的词会被归为一组。例如，`run`、`runs`和`running`都会被还原为`run`。

```python
#Lemmetization
nltk.download('omw-1.4')
nltk.download('wordnet')
nltk.download('averaged_perceptron_tagger')

from nltk.corpus import wordnet as wn

def is_noun(tag):
    return tag in ['NN', 'NNS', 'NNP', 'NNPS']

def is_verb(tag):
    return tag in ['VB', 'VBD', 'VBG', 'VBN', 'VBP', 'VBZ']

def is_adverb(tag):
    return tag in ['RB', 'RBR', 'RBS']

def is_adjective(tag):
    return tag in ['JJ', 'JJR', 'JJS']

def penn_to_wn(tag):
    if is_adjective(tag):
        return wn.ADJ
    elif is_noun(tag):
        return wn.NOUN
    elif is_adverb(tag):
        return wn.ADV
    elif is_verb(tag):
        return wn.VERB
    return wn.NOUN

lem = nltk.stem.wordnet.WordNetLemmatizer()
print([lem.lemmatize(word, penn_to_wn(pos)) for word, pos in nltk.pos_tag(txt)][0:100])
```

['masud', 'khan', 'v', 'state', 'uttar', 'pradesh', 'supreme', 'court', 'india', '26', 'september', '1973', 'writ', 'petition', '117', '1973', 'judgment', 'deliver', 'alagiriswami', 'j', '1', 'petitioner', 'masud', 'khan', 'prays', 'release', 'ground', 'indian', 'citizen', 'illegally', 'arrest', 'confine', 'jail', 'paragraph', '5', 'foreigner', 'internment', 'order', '1962', 'come', 'india', 'pakistan', 'basis', 'pakistani', 'passport', 'date', '1371954and', 'indian', 'visa', 'date', '941956', 'application', 'visa', 'state', 'migrate', 'pakistan', '1948', 'government', 'service', 'pakistan', 'pwd', 'darogha', 'give', 'permanent', 'address', 'hyderabad', 'sind', '2', 'statement', 'correct', 'petitioner', 'would', 'clearly', 'pakistani', 'national', 'fact', 'bring', 'counter', 'affidavit', 'fill', 'behalf', 'respondent', 'petitioner', 'file', 'affidavit', 'state', 'appoint', 'police', 'constable', 'hasanganj', 'police', 'station', 'district', 'fatehpur', 'february', '1947', 'continued', 'police', 'constable', 'till']

现在，让我们将所有这些步骤整合到一个函数中，用于预处理我们的数据集。

```python
#to apply all the technique to all the records on dataset
def utils_preprocess_text(text, flg_lemm=True, lst_stopwords=None, remove_numbers=True):
    text = re.sub(r'[^\w\s]', '', str(text).lower().strip()) #\w\s

    if remove_numbers:
        text = re.sub(r'\d+', '', text)

    #tokenization(convert from string to List)
    lst_text = text.split()

    #remove stopwords
    if lst_stopwords is not None:
        lst_text = [word for word in lst_text if word not in lst_stopwords]

    #Lemmentization
    if flg_lemm == True:
        lem = nltk.stem.wordnet.WordNetLemmatizer()
        lst_text = [lem.lemmatize(word, penn_to_wn(pos)) for word, pos in nltk.pos_tag(lst_text)]

    # back to string from list
    text = " ".join(lst_text)
    return text
```

```python
stopwords = nltk.corpus.stopwords.words("english")
CHARS_TO_REMOVE = list('''.()",-;''')
stopwords.extend(CHARS_TO_REMOVE)
```

让我们在所有文本上运行我们的函数，并将输出保存在`clean_text`列下。

```python
df['clean_text'] = df['Text'].apply(lambda x: utils_preprocess_text(x, flg_lemm=True, lst_stopwords=stopwords))
df.head(5)
```

| | Name | Text | clean_text |
|---|---|---|---|
| 0 | C1.txt | Masud Khan v State Of Uttar Pradesh Supreme Co... | masud khan v state uttar pradesh supreme court... |
| 1 | C10.txt | Prabhakaran Nair, Etc. v State Of Tamil Nadu A... | prabhakaran nair etc v state tamil nadu or sup... |
| 2 | C100.txt | Hiten P. Dalal v Bratindranath Banerjee Suprem... | hiten p dalal v bratindranath banerjee supreme... |
| 3 | C1000.txt | Ashok Kumar and Others v State of Tamil Nadu S... | ashok kumar others v state tamil nadu supreme ... |
| 4 | C1001.txt | Ashok Dhingra v N.C.T. of Delhi Supreme Court ... | ashok dhingra v nct delhi supreme court india ... |

```python
train = df["clean_text"]
train.head(5)
```

0    masud khan v state uttar pradesh supreme court...
1    prabhakaran nair etc v state tamil nadu or sup...
2    hiten p dalal v bratindranath banerjee supreme...
3    ashok kumar others v state tamil nadu supreme ...
4    ashok dhingra v nct delhi supreme court india ...
Name: clean_text, dtype: object

现在，我们将读取查询文档，并执行相同的预处理步骤。

test = pd.read_csv("Business_Law/AILA_2019_dataset/Query_doc.txt", delimiter="|", header=None)
test.columns = ["AILA", "NAN", "Query"]
test = test.drop(columns=["AILA", "NAN"])

test['Query_processed'] = test['Query'].apply(lambda x: utils_preprocess_text(x, flg_lemm=True, lst_stopwords=stopwords))

test.head(5)

| | Query | Query_processed |
|---|---|---|
| 0 | The appellant on February 9, 1961 was appointe... | appellant february appoint officer grade iii r... |
| 1 | The appellant before us was examined as prime ... | appellant u examine prime witness trial tr fil... |
| 2 | This appeal arises from the judgment of the le... | appeal arise judgment learn single judge high ... |
| 3 | The Petitioner was married to the Respondent N... | petitioner marry respondent th november per hi... |
| 4 | This appeal is preferred against the judgment ... | appeal preferred judgment date pass high court ... |

在对文本进行预处理后，我们需要将它们分词成各种标记，以便输入到我们的模型中。分词会将句子拆分成一系列的单词。

```python
from nltk.tokenize import word_tokenize
nltk.download("punkt")
query_array_processed = [0]*len(test)

corpus_array_processed = [0]*len(train)

train_array=df.iloc[:, 2:].values

for i in range(len(train_array)):
    corpus_array_processed[i] = train_array[i][0]

query_array=test.iloc[:,1:].values

for i in range(len(query_array)):
    query_array_processed[i] = query_array[i][0]
```

```python
tokenized_corpus_array = [word_tokenize(_d.lower()) for _d in corpus_array_processed]
tokenized_query_array = [word_tokenize(_d.lower()) for _d in query_array_processed]
```

```
[nltk_data] Downloading package punkt to
[nltk_data]    C:\Users\YuJin\AppData\Roaming\nltk_data...
[nltk_data]   Package punkt is already up-to-date!
```

我们将去除每个案件文档前的“.txt”扩展名和“C”，以便于我们轻松比较结果。

```python
ID = df["Name"]
ID = ID.str.rstrip('.txt').str.lstrip("C")
ID
```

```
0              1
1             10
2            100
3           1000
4           1001
          ...   
2909         995
2910         996
2911         997
2912         998
2913         999
Name: Name, Length: 2914, dtype: object
```

对于检索算法，我们将使用BM25+，它是最佳匹配25（BM25）排序函数的一个改进变体。BM25建立在TF-IDF的基础上，以更好地表示相关性函数。与TF-IDF一样，BM25奖励词频并惩罚文档频率，但考虑到了其假设的局限性。例如，一个高频词的频率翻倍并不会使文本的相关性翻倍。此外，文档长度与平均文档长度的比较也应被考虑在内，因为更多的文本但相同数量的词频会使文档的相关性降低。

我们将k1值设置得较高，为10，因为在法律应用中文本明显更长，且一个词的更高出现频率更为重要。

```python
from rank_bm25 import BM25Plus
bm25Plus = BM25Plus(tokenized_corpus_array, k1=10)
bm25Plus
```

```
<rank_bm25.BM25Plus at 0x208cf32ec40>
```

```python
count = 0
topn = 15
for i in range(len(query_array_processed)):
    for j in bm25Plus.get_top_n(tokenized_query_array[i], ID, n=topn):
        temp = evaluate.loc[evaluate['Query_Number'] == "AILA_Q"+str(i+1)]
        temp = temp[temp["Relevance"] == 1]["Document"]
        for k in temp.str.replace('C', ''):
            if (j==k):
                count=count+1
count
```

38

```python
Precision = count/(len(query_array_processed)*topn)
Recall = count/len(evaluate[evaluate["Relevance"]==1])

print(Precision)
print(Recall)
```

0.050666666666666665
0.19487179487179487

如你所见，通过应用我们的算法，我们可以在2914个文档中搜索前15个文档，从而检索出19.5%的相关文本。

## 练习

- (1) 解释有限合伙与有限责任合伙的区别。
- (2) 解释C型公司与S型公司的区别。
- (3) 列出至少五种不同类型的商业法律。
- (4) 识别人工智能在商业法律中可能应用的三种方式。
- (5) 开发用于预测法院判决的人工智能解决方案。我们将使用此数据集[2]：https://www.kaggle.com/datasets/deepcontractor/supreme-court-judgment-prediction 该数据集包含关于各种法庭程序以及第一方是否胜诉的信息。在本练习中，尝试运用你目前所学的知识，开发一个可以分类谁胜诉的模型。

## 参考文献

1. Ananyapam7 (2021) GitHub-Ananyapam7/AILA-Artificial-Intelligence-for-Legal-Assistance: Python implementations of the various methods used in FIRE 2019 conference. https://github.com/Ananyapam7/AILA-Artificial-Intelligence-for-Legal-Assistance. Accessed 27 Apr 2023
2. Contractor D (2022) Supreme court judgment prediction. https://www.kaggle.com/datasets/deepcontractor/supreme-court-judgment-prediction
3. ContractsCounsel (2020) Business formation. https://www.contractscounsel.com/v/us/business-formation. Accessed 27 Apr 2023
4. Dale R (2021) Law and Word Order: NLP in Legal Tech. https://towardsdatascience.com/law-and-word-order-nlp-in-legal-tech-bd14257ebd06. Accessed 27 Apr 2023
5. Elawtalk (2022) What are the types of business law? https://elawtalk.com/types-of-business-law/. Accessed 27 Apr 2023
6. Hendrycks D, Burns C, Chen A, Ball S (2021) CUAD: an expert-annotated NLP dataset for legal contract review. https://github.com/TheAtticusProject/cuad/. In: CoRR. https://arxiv.org/abs/2103.06268, 2103.06268. Accessed 27 Apr 2023
7. Hotz H (2021a) How to set up a machine learning model for legal contract review. https://towardsdatascience.com/how-to-set-up-a-machine-learning-model-for-legal-contract-review-fe3b48b05a0e. Accessed 27 Apr 2023
8. Hotz H (2021b) How to set up a machine learning model for legal contract review—Part 2. https://towardsdatascience.com/how-to-set-up-a-machine-learning-model-for-legal-contract-review-part-2-6ecbbe680ba. Accessed 27 Apr 2023
9. Naren S (2021) nsi319/legal-led-base-16384 · Hugging Face. https://huggingface.co/nsi319/legal-led-base-16384. Accessed 27 Apr 2023
10. Paheli B, Kripabandhu G, Saptarshi G, Arindam P, Parth M, Arnab B, Prasenjit M (2019) Artificial intelligence for legal assistance (AILA). https://www.kaggle.com/datasets/ananyapam7/legalai. Accessed 27 Apr 2023
11. Toews R (2019) Ai will transform the field of law. https://www.forbes.com/sites/robtoews/2019/12/19/ai-will-transform-the-field-of-law/. Accessed 27 Apr 2023
12. UpCounsel (2023) Business law definition | UpCounsel 2023. https://www.upcounsel.com/business-law-definition. Accessed 27 Apr 2023
13. Zaremba Y (2022) Understanding the impact and role of AI in contract management. https://itchronicles.com/artificial-intelligence/understanding-the-impact-and-role-of-ai-in-contract-management/. Accessed 27 Apr 2023

# 第16章
## 商业战略中的人工智能

学习成果：

- 能够定义什么是商业战略。
- 能够列举商业战略的例子。
- 能够列举并理解各种常用的商业战略框架。
- 能够列举不同类型的进入壁垒。
- 识别人工智能可以应用于商业战略的方式。
- 开发用于推荐收购、识别最接近的竞争对手和进行SWOT分析的人工智能解决方案。

## 16.1 商业战略简介

商业战略是实现公司总体目标和宗旨的有组织方法。它定义了公司计划如何在其选定的市场中竞争，包括其计划提供的产品和服务、目标客户群体以及销售和营销策略。商业战略还可能包括有关组织结构、联盟以及对公司成功至关重要的其他因素的细节。商业战略的主要目标是为组织建立持续的竞争优势。

### 16.1.1 商业战略的类型

1. 成本领先
该战略涉及成为市场中成本最低的生产者。使用此战略的公司旨在以低于其

#### 2. 差异化

此策略涉及创造竞争对手未提供的独特产品或服务。采用此策略的公司旨在通过提供对客户独特且有价值的东西来使自己与竞争对手区分开来。苹果公司就是运用差异化策略取得巨大成功的典范。

#### 3. 市场利基

此策略涉及针对特定的、狭窄的市场细分，提供专业化的产品或服务。采用此策略的公司旨在成为其选定利基市场的佼佼者，而非试图在更广阔的市场中竞争。特斯拉就是运用市场利基策略的典范，专注于电动汽车和可持续能源。

#### 4. 多元化

此策略涉及向公司的产品组合中添加新的产品、服务或市场。采用此策略的公司旨在通过将投资分散到不同领域来降低风险。通用电气（GE）就是运用多元化策略的典范，其业务涵盖航空、医疗保健和能源等多个行业。

#### 5. 结构主义

结构主义商业计划基于现有的市场和行业标准。从产品到流程的一切，都围绕当前的市场环境和行业标准进行设计，公司战略也以此为基础构建。

#### 6. 增长

增长战略专注于扩大公司的规模和市场份额。这可以通过进入新市场、发明新产品或服务，或收购其他企业来实现。增长战略可能具有风险，但也可能带来市场份额和盈利能力的提升。

#### 7. 价格撇脂

价格撇脂策略涉及在产品或生命周期的早期阶段收取高价。对于拥有强大品牌或独特且需求旺盛产品的公司来说，这可能是一种有效的策略。价格撇脂的目标是在竞争进入市场、价格下跌之前，在需求旺盛时实现利润最大化。

#### 8. 收购

收购策略涉及收购其他公司以实现战略目标，例如增长、成本节约、多元化、竞争优势或获取新技术或资源。收购公司可以是实现这些目标的快速有效方式，但也可能具有风险，需要仔细的规划和执行。

### 波特五力模型

![](img/bceb168784e25043b055828414392650_340_0.png)

### 16.1.2 商业战略框架

战略框架是帮助企业在成长和实现目标过程中构建想法并提供指导的工具。它们通常用于分析和制定战略。以下是一些常用的战略框架：

- 1. 波特五力模型：如图16.1所示，该框架由迈克尔·波特开发，分析行业中的竞争力量及其对公司盈利能力的影响。它可以帮助公司了解竞争格局，并识别差异化或成本领先的潜在机会。
- 2. BCG矩阵：波士顿咨询集团（BCG）矩阵，如图16.2所示，是分析公司产品或业务单元组合的工具。它在年度增长率与市场份额的图表上列出各种产品。它帮助公司直观地了解哪些业务单元产生最多利润，哪些使用最多资源。这些信息可用于做出关于投资、剥离或发展哪些业务单元的战略决策。
- 3. 价值链分析：如图16.3所示，价值链分析是一种帮助识别公司执行的活动以及每个步骤所增加价值的工具。它帮助公司理解其如何创造价值以及在哪里可以创造更多价值。
- 4. PESTLE分析：如图16.4所示，PESTLE分析是一种帮助识别可能影响公司的外部因素的工具。它考察可能影响企业的政治、经济、社会、技术、法律和环境因素。
- 5. 产品生命周期分析：分析产品生命周期可以通过提供产品或服务在其生命周期中所处位置的见解，以及企业应采取哪些行动以最大化其收入和利润，来帮助企业制定战略。通过了解产品或服务在其生命周期中的位置，企业可以就如何分配资源以及进行战略调整以优化收入和利润做出更明智的决策。图16.5展示了产品生命周期的不同阶段。
- 6. SWOT分析：如图16.6所示，SWOT分析是一种可用于评估公司内部优势和劣势以及外部机会和威胁的工具。它通常作为制定商业战略的起点，提供公司在市场中当前地位的概览。

所有这些框架都旨在帮助公司理解其内部和外部环境，识别机会和风险，并就其商业战略做出明智的决策。选择使用哪种框架取决于公司的目标及其想要实现的成果。

### 16.1.3 进入壁垒

进入壁垒是指使新公司难以进入市场并与现有参与者竞争的障碍。进入壁垒越高，新公司进入市场和竞争就越困难。高进入壁垒可以通过使新公司难以进入市场和竞争来帮助保护公司的竞争优势。这使得现有公司能够保持其主导地位，并继续从其竞争优势中获益。

公司可以建立各种进入壁垒来阻止来自其他公司的潜在威胁。其中一些例子包括：

- 1. **技术壁垒**：开发和维护高质量、可靠且可扩展的解决方案需要大量的技术专长和资源。这对新公司来说可能是一个重大的进入壁垒，因为他们可能没有必要的经验或资源来开发具有竞争力的产品。
- 2. **规模经济**：已经建立了庞大客户群的公司可以从规模经济中获益，这可能使新公司难以在价格上竞争。
- 3. **网络效应**：在某些情况下，随着更多客户使用产品，其价值会增加。这会产生网络效应，可能使新公司难以吸引客户，因为他们的产品在没有庞大客户群的情况下可能不那么有价值。
- 4. **品牌认知度**：现有公司通常拥有强大的品牌认知度和声誉，这可能使新公司难以吸引客户。
- 5. **资本要求**：开发和扩展某些业务可能是资本密集型的，新公司可能没有资源或获得资金的渠道来与现有参与者竞争。
- 6. **知识产权**：强大的专利、商标和版权可以保护公司的产品或流程，使新公司难以进入市场。

#### 7. **客户关系**
一家与客户建立了牢固关系的公司，例如通过忠诚度计划，可以对新进入者形成显著优势，因为新公司可能很难吸引这些客户。

#### 8. **政府法规**
某些行业，如医疗保健和能源，受到严格监管，获取许可证、执照和批准的过程可能成为新公司进入市场的重大障碍。

## 16.2 人工智能在商业战略中的应用

人工智能在战略制定方面已展现出卓越的成果。国际象棋和围棋等游戏已被人工智能攻克并取得了惊人成果，展示了其在战略制定应用中的巨大潜力。事实上，人工智能已被应用于建模和监控政府及企业的战略决策。其中一个例子是基于中国决策的机器学习模型，称为“政策变化指数”，它根据《人民日报》提供的文本预测该国面临的最相关问题[4]。这些信息突显了当前政府最关注的问题，从而为了解中国政府将如何分配资源提供线索。

然而，使用人工智能完全自动化企业战略在短期内仍难以实现。人工智能研究人员正在研究诸如通用人工智能等科幻概念，但这些想法的实现还有很长的路要走，而且这种形式的人工智能与当前现实毫不相关。虽然许多人工智能用例在战略方面显示出前景，但它通常在已知每个行动后果的条件下才能良好运作。然而，直到最近，人工智能才在信息不完全的决策场景中取得了一些成功。此外，理解复杂的人工智能算法如何做出决策在很大程度上仍未解决。再者，战略决策具有巨大的影响。因此，高管必须能够理解其预测背后的原因，并识别出它所依据的数据集。只有这样，他们才能评估是否可以信任这些预测。

虽然无法对战略商业决策进行高度自动化，但将人工智能融入战略构建模块以显著改善决策过程存在许多可能性。人工智能可用于协助和爬取来自各种来源（如评论、财务报表和社交媒体）的大量数据点，以分析企业面临的竞争格局。通过这些用例，人工智能可以帮助为商业领袖提供战略决策的有用见解。在本章中，我们将介绍一些人工智能可以带来的用例示例。

## 16.3 人工智能在商业战略中的应用

### 16.3.1 初创企业收购

并购活动已被证明与公司业绩高度相关，并且在当今社会正成为成功商业战略中日益重要的方面。收购成功的初创企业可以为大型企业带来诸多好处。通过利用被收购公司目标的优势，收购公司可以扩展其主要业务或进入全新的市场以实现收入增长。以下是收购初创企业可能成为良好商业战略的一些原因[2]：

- 1. **填补产品空白**
   企业通常不是从头开始开发技术，而是收购并将其整合到自己的产品线中。为了补充其主要产品，企业经常在新的产品类别中购买一个核心组件。收购是公司可以用来改进其向客户提供的主要产品或服务的一种策略。
- 2. **扩大客户群**
   公司可以通过收购拥有相关客户群的目标公司来扩大规模。这可以帮助组织进入新市场并提高产品/服务的声誉，从而获得更大的市场份额。
- 3. **招募领域专家**
   拥有合适的能力可以提供相对于竞争对手的显著优势，并且应该是任何企业的优先事项。通过收购经验丰富的人员，并购可以增强收购方的内部能力和核心产品。这些是相对较小的收购，将补充收购方的主要数字业务战略和技能。

对于那些希望将战略收购作为商业战略的公司来说，监控和识别成功的初创企业进行收购将非常重要。然而，调查一家公司是否值得收购需要大量的研究，并且可能非常耗时。当全球有数十万家初创企业时，识别合适的收购目标可能非常具有挑战性，这使得事情变得更加困难。在这方面，预测初创企业的成功可用于预先筛选潜在的收购目标并促进战略收购。

在这个例子中，我们将致力于预测一家初创企业是否值得收购的可能性[1]。

数据可以从[3]获取：
https://www.kaggle.com/datasets/manishkc06/startup-success-prediction

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import GridSearchCV, train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.preprocessing import PolynomialFeatures
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA
from sklearn.feature_selection import RFE
from sklearn.ensemble import RandomForestClassifier
```

让我们读取数据。

```python
df=pd.read_csv("Business_Strategy/startup data.csv")

df.head()
```

| Unnamed: 0 | state_code | latitude | longitude | zip_code | id | city | Unnamed: 6 | name | labels | object_id | has_VC | has_angel | has_roundA | has_roundB | has_roundC | has_roundD | avg_participants | is_top500 | status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1005 | CA | 42.358880 | -71.056820 | 92101 | c:6669 | San Diego | NaN | Bandsintown | 1 | c:6669 | 0 | 1 | 0 | 0 | 0 | 0 | 1.0000 | 0 | acquired |
| 1 | 204 | CA | 37.238916 | -121.973718 | 95032 | c:16283 | Los Gatos | NaN | TriCipher | 1 | c:16283 | 1 | 0 | 0 | 1 | 1 | 1 | 4.7500 | 1 | acquired |
| 2 | 1001 | CA | 32.901049 | -117.192656 | 92121 | c:65620 | San Diego | San Diego CA 92121 | Plixi | 1 | c:65620 | 0 | 0 | 1 | 0 | 0 | 0 | 4.0000 | 1 | acquired |
| 3 | 738 | CA | 37.320309 | -122.050040 | 95014 | c:42668 | Cupertino | Cupertino CA 95014 | Solidcore Systems | 1 | c:42668 | 0 | 0 | 0 | 1 | 1 | 1 | 3.3333 | 1 | acquired |
| 4 | 1002 | CA | 37.779281 | -122.419236 | 94105 | c:65806 | San Francisco | San Francisco CA 94105 | Inhale Digital | 0 | c:65806 | 1 | 1 | 0 | 0 | 0 | 0 | 1.0000 | 1 | closed |

[5 rows x 49 columns]

现在让我们看看有哪些列。

```python
df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 923 entries, 0 to 922
Data columns (total 49 columns):
 #   Column                    Non-Null Count  Dtype  
---  ------                    --------------  -----  
 0   Unnamed: 0                923 non-null    int64  
 1   state_code                923 non-null    object 
 2   latitude                  923 non-null    float64
 3   longitude                 923 non-null    float64
 4   zip_code                  923 non-null    object 
 5   id                        923 non-null    object 
 6   city                      923 non-null    object 
 7   Unnamed: 6                430 non-null    object 
 8   name                      923 non-null    object 
 9   labels                    923 non-null    int64  
 10  founded_at                923 non-null    object 
 11  closed_at                 335 non-null    object 
 12  first_funding_at          923 non-null    object 
 13  last_funding_at           923 non-null    object 
 14  age_first_funding_year    923 non-null    float64
 15  age_last_funding_year     923 non-null    float64
 16  age_first_milestone_year  771 non-null    float64
 17  age_last_milestone_year   771 non-null    float64
 18  relationships             923 non-null    int64  
 19  funding_rounds            923 non-null    int64  
 20  funding_total_usd         923 non-null    int64  
 21  milestones                923 non-null    int64  
 22  state_code.1              922 non-null    object 
 23  is_CA                     923 non-null    int64  
 24  is_NY                     923 non-null    int64  
 25  is_MA                     923 non-null    int64  
 26  is_TX                     923 non-null    int64  
 27  is_otherstate             923 non-null    int64  
 28  category_code             923 non-null    object 
 29  is_software               923 non-null    int64  
 30  is_web                    923 non-null    int64  
 31  is_mobile                 923 non-null    int64  
 32  is_enterprise             923 non-null    int64  
 33  is_advertising            923 non-null    int64  
 34  is_gamesvideo             923 non-null    int64  
 35  is_ecommerce              923 non-null    int64  
 36  is_biotech                923 non-null    int64  
 37  is_consulting             923 non-null    int64  
 38  is_othercategory          923 non-null    int64  
 39  object_id                 923 non-null    object 
 40  has_VC                    923 non-null    int64  
 41  has_angel                 923 non-null    int64  
 42  has_roundA                923 non-null    int64  
 43  has_roundB                923 non-null    int64  
dtypes: float64(6), int64(32), object(11)
memory usage: 354.2+ KB
```

### 16.3.2 识别最接近的竞争对手

品牌经常在各种评论中被相互比较，这可以为商业领袖提供洞察，了解他们需要在行业内最关注哪些公司。在这个例子中，我们将绘制竞争格局图，并查看哪些品牌在评论中经常被一起提及[5]。

```python
import os
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from bs4 import BeautifulSoup
import requests
import nltk
import nltk.corpus
from nltk.tokenize import word_tokenize
from nltk.corpus import stopwords
import string
from nltk.corpus import stopwords, wordnet
from nltk.stem import WordNetLemmatizer
nltk.download('stopwords')
nltk.download('wordnet')
nltk.download('punkt')
```

```python
44  has_roundC          923 non-null   int64
45  has_roundD          923 non-null   int64
46  avg_participants    923 non-null   float64
47  is_top500           923 non-null   int64
48  status              923 non-null   object
dtypes: float64(7), int64(28), object(14)
memory usage: 353.5+ KB
```

让我们删除不相关的列，例如位置信息。

```python
df.drop(["Unnamed: 0","Unnamed: 6","id","state_code",
       "category_code", "state_code.1","latitude",
       "longitude","zip_code","city","name",
       "closed_at","founded_at","first_funding_at",
       "last_funding_at","object_id"], axis=1,
       inplace=True)

df.head()
```

```
   labels  age_first_funding_year  age_last_funding_year  \
0       1                  2.2493                 3.0027   
1       1                  5.1260                 9.9973   
2       1                  1.0329                 1.0329   
3       1                  3.1315                 5.3151   
4       0                  0.0000                 1.6685   

   age_first_milestone_year  age_last_milestone_year  relationships  \
0                    4.6685                  6.7041              3   
1                    7.0055                  7.0055              9   
2                    1.4575                  2.2055              5   
3                    6.0027                  6.0027              5   
4                    0.0384                  0.0384              2   

   funding_rounds  funding_total_usd  milestones  is_CA ...  \
0               3             375000           3      1 ...   
1               4           40100000           1      1 ...   
2               1            2600000           2      1 ...   
3               3           40000000           1      1 ...   
4               2            1300000           1      1 ...   

   is_othercategory  has_VC  has_angel  has_roundA  has_roundB  has_roundC  \
0                 1       0          1           0           0           0   
1                 0       1          0           0           1           1   
2                 0       0          0           1           0           0   
3                 0       0          0           0           1           1   
4                 0       1          1           0           0           0   

   has_roundD  avg_participants  is_top500   status  
0           0            1.0000          0  acquired  
1           1            4.7500          1  acquired  
2           0            4.0000          1  acquired  
3           1            3.3333          1  acquired  
4           0            1.0000          1    closed  

[5 rows x 33 columns]
```

从数据中我们可以看到，标签1表示一家初创公司是成功的并被另一家公司收购，而0则表示一家初创公司不成功。

现在让我们检查数据中的空值。

```python
df.isnull().sum().sort_values(ascending=False).head()
```

```
age_first_milestone_year    152
age_last_milestone_year     152
labels                        0
has_angel                     0
is_ecommerce                  0
dtype: int64
```

我们在“age_first_milestone_year”和“age_last_milestone_year”列中都有152个空值。我们将用这些列的中位数来填充这些空值。

```python
df.age_first_milestone_year.fillna(df["age_first_milestone_year"].median(), inplace=True)
df.age_last_milestone_year.fillna(df["age_last_milestone_year"].median(), inplace=True)
```

现在我们需要将特征与真实标签分开。

```python
X=df.drop(["status", "labels"], axis=1)
Y=df.labels
```

我们将数据集按70%训练和30%测试的比例分成训练集和测试集。

```python
X_train, X_test, Y_train, Y_test = train_test_split(X, Y, test_size=0.30, random_state=42)
```

我们将每个特征标准化为均值为0，标准差为1。这将使我们的特征在使用PCA进行降维时具有相等的权重。

```python
scaler = StandardScaler()
scaler.fit(X_train)
X_train = scaler.transform(X_train)
X_test = scaler.transform(X_test)
```

我们可以在下面的图中看到原始数据有多少被所使用的主成分数量解释。正如你所看到的，在第90个百分位数之后，最后几个主成分的贡献就不那么大了。

```python
pca=PCA(n_components=len(X.columns)-1)

X_pca=pca.fit_transform(X_train)
exp_var=pca.explained_variance_ratio_
cumsum_var=np.cumsum(exp_var)
print(cumsum_var)
plt.plot(cumsum_var)
plt.grid()
```

```
[0.1308337  0.22365973 0.28174192 0.3346305  0.38009515 0.42333056
 0.46477985 0.50263267 0.53999606 0.57659398 0.6122668  0.6472743
 0.68087381 0.71354846 0.74537942 0.77623246 0.80610559 0.83372807
 0.86063452 0.88447349 0.90656267 0.92701329 0.94402292 0.96063281
 0.97485717 0.98784006 0.99323711 0.99786195 0.99992513 1.        ]
```

![](img/bceb168784e25043b055828414392650_351_0.png)

```python
pca_new=PCA(n_components=(cumsum_var > 0.9).nonzero()[0][0])
X_new=pca_new.fit_transform(X_train)

exp_var_new=pca_new.explained_variance_ratio_
cumsum_var_new=np.cumsum(exp_var_new)
```

```python
plt.plot(cumsum_var_new)
plt.grid()
X_new=pd.DataFrame(X_new)
```

![](img/bceb168784e25043b055828414392650_352_0.png)

让我们使用PCA来转换我们的特征。

```python
X_train_pca = pca_new.transform(X_train)
X_test_pca = pca_new.transform(X_test)
```

现在我们可以训练我们的模型了。我们将训练随机森林分类器算法来预测初创公司的成功，并在测试集上进行评估。

```python
forest=RandomForestClassifier(n_estimators=20,
                            max_depth=6,
                            criterion="gini",
                            random_state=42,
                            )

forest.fit(X_train,Y_train)
y_test_pred_forest=forest.predict(X_test)
y_train_pred_forest=forest.predict(X_train)

print("Classification Report:","\n",classification_report(Y_test,y_test_pred_forest),"\n")
```

```python
print("Confusion Matrix","\n",confusion_matrix(Y_test,
y_test_pred_forest),"\n")
print("Accuracy score of random forest test set:",
accuracy_score(Y_test,y_test_pred_forest))
```

```
Classification Report:
              precision    recall  f1-score   support

           0       0.83      0.60      0.70       100
           1       0.80      0.93      0.86       177

    accuracy                           0.81       277
   macro avg       0.82      0.77      0.78       277
weighted avg       0.82      0.81      0.80       277

Confusion Matrix
[[ 60  40]
 [ 12 165]]

Accuracy score of random forest test set: 0.8122743682310469
```

让我们预测测试集中前10家初创公司的成功概率。

```python
for prob, ground_truth in zip(forest.predict_proba(X_test[0:10,:])[:,1], Y_test[0:10]):
    print(round(prob,2), ground_truth)
```

```
0.82 1
0.57 1
0.71 0
0.38 0
0.47 0
0.04 0
0.7 1
0.72 1
0.77 0
0.69 1
```

现在让我们根据我们的模型，按最有可能成功的顺序对初创公司进行排名，并找出最值得深入研究的前5家。

```python
probability_of_success = forest.predict_proba(X_test)[:,1]
print("Top 5 startups most likely to succeed in the test set:", probability_of_success.argsort()[::-1][0:5])
print("With probabilities of:", probability_of_success[probability_of_success.argsort()[::-1][0:5]])
```

```
Top 5 startups most likely to succeed in the test set: [180 102 169 117 57]
With probabilities of: [0.94758606 0.94215402 0.937314 0.93586826 0.93088208]
```

#### 数据加载与预览

##### 模型详情表

模型详情表列出了每个车型所属的品牌。

```python
model_details = pd.read_csv(r"Business_Strategy\Text-Mining-Car-Review-Data\models.csv")
model_details.head()
```

| brand | model |
|---|---|
| acura | integra |
| acura | Legend |
| acura | vigor |
| acura | rlx |
| acura | ILX |

##### 属性表

属性表将各种关键词分类到主题类别中。

```python
attributes = pd.read_csv(r".\Text-Mining-Car-Review-Data\attributes.csv")
attributes.head()
```

| category | word |
|---|---|
| cost | price |
| cost | value |
| cost | warranty |
| performance | engine |
| performance | power |

##### 理想车型表

理想车型表列出了代表对购买特定车型感兴趣的词语。

```python
# import aspirational data
aspirational = pd.read_csv(r"Business_Strategy\Text-Mining-Car-Review-Data\aspirational.csv")
aspirational.head()
```

| category | word |
|---|---|
| 0 | aspirational | buy |
| 1 | aspirational | sale |
| 2 | aspirational | consider |
| 3 | aspirational | dealer |
| 4 | aspirational | offer |

##### 论坛评论数据

在本例中，我们从以下论坛提取了文本评论：https://forums.edmunds.com/discussion/7526/general/x/midsize-sedans-2-0
该论坛讨论了各种中型轿车车型和品牌，提供了关于人们如何看待中型轿车类别中各种汽车品牌的有用见解。

```python
df = pd.read_csv(r"Business_Strategy\Text-Mining-Car-Review-Data\edmunds_extraction.csv")
df.head()
```

| Counter | Date | User | Comment |
| --- | --- | --- | --- |
| 0 | 1 | April 11, 2007 6:52PM | \r\nmotownusa | \r\nHi Pat:You forgot the Chrysler Sebring |
| 1 | 2 | April 11, 2007 7:33PM | \r\nnexshoman | \r\nI'm sure some folks would appreciate havin... |
| 2 | 3 | April 12, 2007 6:51AM | \r\ntargettuning | \r\nYou can try to revive this topic but witho... |
| 3 | 4 | April 12, 2007 8:43AM | \r\npat | \r\nModel vs. model is exactly what we're here... |
| 4 | 5 | April 13, 2007 11:49AM | \r\nperna | \r\nThe Altima is my favorite of the bunch. It... |

```python
# Drop any rows with null values
df.dropna(axis=0, inplace=True)
df.shape
```

(5000, 4)

#### 文本预处理

##### 缩写词展开

我们将通过将“won't”等词转换为“will not”来开始预处理评论，即展开缩写词。

```python
#expand contraction words
import re

def decontracted(phrase):
    # specific
    phrase = re.sub(r"won\'t", "will not", phrase)
    phrase = re.sub(r"can\'t", "can not", phrase)
    # general
    phrase = re.sub(r"n\'t", " not", phrase)
    phrase = re.sub(r"\'re", " are", phrase)
    phrase = re.sub(r"\'s", " is", phrase)
    phrase = re.sub(r"\'d", " would", phrase)
    phrase = re.sub(r"\'ll", " will", phrase)
    phrase = re.sub(r"\'t", " not", phrase)
    phrase = re.sub(r"\'ve", " have", phrase)
    phrase = re.sub(r"\'m", " am", phrase)
    return phrase
```

```python
df['Comment1'] = df.apply(lambda row : decontracted(row['Comment']), axis = 1)
```

##### 分词

接下来，我们将删除尾随空格和句点，并执行分词，将评论拆分为更小的标记以进行文本分析。

```python
#Tokenization the comments column
def token_(x):
    x = x.strip(' \r.\n')
    token = word_tokenize(x)
    return token
df['Comment_token'] = df.apply(lambda row : token_(row['Comment1']), axis = 1)
```

```python
df['Comment_token']
```

```
0       [Hi, Pat, ;, You, forgot, the, Chrysler, Sebring]
1       [I, am, sure, some, folks, would, appreciate, ...
2       [You, can, try, to, revive, this, topic, but, ...
3       [Model, vs., model, is, exactly, what, we, are...
4       [The, Altima, is, my, favorite, of, the, bunch...
...
4995    [``, Let, me, try, one, more, time, ,, Accord,...
4996    [``, No, one, likes, repairs, on, their, car, ...
4997    [Toyota, &, GM, gives, you, guys, what, they, ...
4998    [What, weaknesses, ?, you, have, goota, be, ki...
4999    [Well, the, cheapest, service, did, not, have,...
Name: Comment_token, Length: 5000, dtype: object
```

##### 小写转换

文本有各种大小写，这并不理想，因为同一个词可能由于大写而被不同地捕获。因此，我们将所有字母转换为小写。

```python
# Lower Casing the Tokenized comments
def lower_case(x):
    ret = []
    for words in x:
        words = words.lower()
        ret.append(words)
    return ret
df['Comment_token'] = df.apply(lambda row : lower_case(row['Comment_token']), axis = 1)
```

```python
df.head()
```

| Counter | Date | User | Comment | Comment1 | Comment_token |
|---|---|---|---|---|---|
| 1 | April 11, 2007 6:52PM | \r\nmotownusa | \r\nHi Pat:You forgot the Chrysler Sebring | \r\nHi Pat:You forgot the Chrysler Sebring | [hi, pat, :, you, forgot, the, chrysler, sebring] |
| 2 | April 11, 2007 7:33PM | \r\nnexshoman | \r\nI'm sure some folks would appreciate havin... | \r\nI am sure some folks would appreciate havi... | [i, am, sure, some, folks, would, appreciate, ...] |
| 3 | April 12, 2007 6:51AM | \r\ntargettuning | \r\nYou can try to revive this topic but witho... | \r\nYou can try to revive this topic but witho... | [you, can, try, to, revive, this, topic, but, ...] |
| 4 | April 12, 2007 8:43AM | \r\npat | \r\nModel vs. model is exactly what we're here... | \r\nModel vs. model is exactly what we are her... | [model, vs., model, is, exactly, what, we, are...] |
| 5 | April 13, 2007 11:49AM | \r\nperna | \r\nThe Altima is my favorite of the bunch. It... | \r\nThe Altima is my favorite of the bunch. It... | [the, altima, is, my, favorite, of, the, bunch...] |

##### 模型详情表小写转换

我们将对模型详情表执行相同的操作。

```python
def lower(x):
    l = x.lower()
    return l
# Applying the 'lower' function to model_details dataframe in both the columns
model_details['brand'] = model_details.apply(lambda row : lower(row['brand']), axis = 1)
model_details['model'] = model_details.apply(lambda row : lower(row['model']), axis = 1)
```

##### 模型名称替换为品牌名称

为了确定中型轿车之间的整体品牌评价，我们将首先用相应的汽车品牌替换讨论的所有车型。这将允许我们聚合特定品牌中各种车型提供的信息。

```python
#Replacing the model names with brand names
for i in range(len(df)):
    for j in range(len(df['Comment_token'][i])):
        if df['Comment_token'][i][j] in model_details['model'].tolist():
            df['Comment_token'][i][j] = model_details['brand'][model_details['model'].tolist().index(df['Comment_token'][i][j])]
```

```python
df.head()
```

| Counter | Date | User | Comment | Comment1 | Comment_token |
|---|---|---|---|---|---|
| 1 | April 11, 2007 6:52PM | \r\nmotownusa | \r\nHi Pat:You forgot the Chrysler Sebring | \r\nHi Pat:You forgot the Chrysler Sebring | [hi, pat, :, you, forgot, the, chrysler, chrys... |
| 2 | April 11, 2007 7:33PM | \r\nnexshoman | \r\nI'm sure some folks would appreciate havin... | \r\nI am sure some folks would appreciate havi... | [i, am, sure, some, folks, would, appreciate, ... |
| 3 | April 12, 2007 6:51AM | \r\ntargettuning | \r\nYou can try to revive this topic but witho... | \r\nYou can try to revive this topic but witho... | [you, can, try, to, revive, this, topic, but, ... |
| 4 | April 12, 2007 8:43AM | \r\npat | \r\nModel vs. model is exactly what we're here... | \r\nModel vs. model is exactly what we are her... | [model, vs., model, is, exactly, what, we, are... |
| 5 | April 13, 2007 11:49AM | \r\nperna | \r\nThe Altima is my favorite of the bunch. It... | \r\nThe Altima is my favorite of the bunch. It... | [the, nissan, is, my, favorite, of, the, bunch... |

现在，我们也将从评论中移除标点符号，并删除所有包含空字符串的标记。

```python
##### 移除标点符号
import re
punctuation = re.compile(r'[-.?!,;:()%\/|0-9"\']')
def post_punctuation(x):
    ret = []
    for words in x:
        item = punctuation.sub("",words)
        if len(item) >0:
            ret.append(item)
    return ret
df['Comment_token_punct'] = df.apply(lambda row : post_punctuation(row['Comment_token']), axis = 1)
```

像“a”、“the”和“and”这样的停用词不提供关于评论的额外信息，应该被移除，以减少不必要的计算并增加对更重要词语的关注。

```python
##### 停用词
stop_words = set(stopwords.words('english'))
def remove_stopwords(x):
    filtered_sentence = []
    for w in x:
        if w not in stop_words:
            filtered_sentence.append(w)
    return filtered_sentence
df['Comment_token_punct_stopwords'] = df.apply(lambda row : remove_stopwords(row['Comment_token_punct']), axis = 1)
```

在这里，我们将对词语进行词形还原，以便将诸如“fuel”、“fueling”和“fueled”之类的相似词转换为“fuel”。最好通过向词形还原器提供词性标签来完成此操作。词性标签描述了一个词是用作名词、形容词、动词还是副词。下面，我们将使用平均感知器标注器为句子中的每个标记提供词性标签。

```python
##### 词性标注
nltk.download('averaged_perceptron_tagger')
df['pos_tags'] = df['Comment_token_punct_stopwords'].apply(nltk.tag.pos_tag)
```

```
[nltk_data] Downloading package averaged_perceptron_tagger to
[nltk_data]    C:\Users\YuYin\AppData\Roaming\nltk_data...
[nltk_data] Package averaged_perceptron_tagger is already up-to-
[nltk_data] date!
```

```python
##### WordNet词性 - 这能让我们获得更准确的词形还原
def get_wordnet_pos(tag):
    if tag.startswith('J'):
        return wordnet.ADJ
    elif tag.startswith('V'):
        return wordnet.VERB
    elif tag.startswith('N'):
        return wordnet.NOUN
    elif tag.startswith('R'):
        return wordnet.ADV
    else:
        return wordnet.NOUN
df['wordnet_pos'] = df['pos_tags'].apply(lambda x:
    [(word, get_wordnet_pos(pos_tag)) for (word, pos_tag) in x])
##### 词形还原
wnl = WordNetLemmatizer()
df['lemmatized'] = df['wordnet_pos'].apply(lambda x:
    [wnl.lemmatize(word, tag) for word, tag in x])
```

现在，我们将进一步移除重复的词语。

```python
# 所有重复的词语将从文本/评论中移除，
# 包括所有的形容词和动词。
def unique_(test_list):
    res = []
    for i in test_list:
        if i not in res:
            res.append(i)
    return res
df['Comment_token_punct_stopwords_unique'] = df.apply(lambda row : unique_(row['lemmatized']), axis = 1)
```

```python
df.head()
```

| Counter | Date | User |
|---|---|---|
| 0 | 1 | April 11, 2007 6:52PM | \r\nmotownusa |
| 1 | 2 | April 11, 2007 7:33PM | \r\nexshoman |
| 2 | 3 | April 12, 2007 6:51AM | \r\ntargettuning |
| 3 | 4 | April 12, 2007 8:43AM | \r\npat |
| 4 | 5 | April 13, 2007 11:49AM | \r\nperna |

```
Comment \n0       \r\nHi Pat:You forgot the Chrysler Sebring
1   \r\nI'm sure some folks would appreciate havin...
2   \r\nYou can try to revive this topic but witho...
3   \r\nModel vs. model is exactly what we're here...
4   \r\nThe Altima is my favorite of the bunch. It...
```

```
Comment1 \n0       \r\nHi Pat:You forgot the Chrysler Sebring
1   \r\nI am sure some folks would appreciate havi...
2   \r\nYou can try to revive this topic but witho...
3   \r\nModel vs. model is exactly what we are her...
4   \r\nThe Altima is my favorite of the bunch. It...
```

```
Comment_token \n0   [hi, pat, :, you, forgot, the, chrysler, chrys...
1   [i, am, sure, some, folks, would, appreciate, ...
2   [you, can, try, to, revive, this, topic, but, ...
3   [model, vs., model, is, exactly, what, we, are...
4   [the, nissan, is, my, favorite, of, the, bunch...
```

```
Comment_token_punct \n0   [hi, pat, you, forgot, the, chrysler, chrysler]
1   [i, am, sure, some, folks, would, appreciate, ...
2   [you, can, try, to, revive, this, topic, but, ...
3   [model, vs, model, is, exactly, what, we, are,...
4   [the, nissan, is, my, favorite, of, the, bunch...
```

```
Comment_token_punct_stopwords \n0   [hi, pat, forgot, chrysler, chrysler]
1   [sure, folks, would, appreciate, chevrolet, in...
2   [try, revive, topic, without, able, discuss, h...
3   [model, vs, model, exactly, manufacturer, vs, ...
4   [nissan, favorite, bunch, amongst, fastest, be...
```

```
pos_tags \n0   [(hi, NN), (pat, NN), (forgot, VBD), (chrysler...
1   [(sure, JJ), (folks, NNS), (would, MD), (appre...
2   [(try, VB), (revive, JJ), (topic, NN), (withou...
3   [(model, NN), (vs, NN), (model, NN), (exactly,...
4   [(nissan, JJ), (favorite, JJ), (bunch, NN), (a...
```

```
wordnet_pos \n0   [(hi, n), (pat, n), (forgot, v), (chrysler, n)...
1   [(sure, a), (folks, n), (would, n), (appreciat...
2   [(try, v), (revive, a), (topic, n), (without, ...
3   [(model, n), (vs, n), (model, n), (exactly, r)...
4   [(nissan, a), (favorite, a), (bunch, n), (amon...
```

```
lemmatized \n0   [hi, pat, forget, chrysler, chrysler]
1   [sure, folk, would, appreciate, chevrolet, inc...
2   [try, revive, topic, without, able, discus, ho...
3   [model, v, model, exactly, manufacturer, vs, m...
4   [nissan, favorite, bunch, amongst, fast, best,...
```

```
Comment_token_punct_stopwords_unique
0 [hi, pat, forget, chrysler]
1 [sure, folk, would, appreciate, chevrolet, inc...
2 [try, revive, topic, without, able, discus, ho...
3 [model, v, exactly, manufacturer, vs, belongs,...
4 [nissan, favorite, bunch, amongst, fast, best,...
```

在本次练习中，我们将重点关注数据点充足的前10个最常被讨论的品牌。

```python
##### 频率分布
from nltk.probability import FreqDist
fdist = FreqDist()
for i in range(len(df)):
    for word in df['Comment_token_punct_stopwords_unique'][i]:
        fdist[word]+=1
```

```python
freq_list = []
for i in range(len(model_details['brand'].unique())):
    if model_details['brand'].unique()[i] in fdist:
        l = model_details['brand'].unique()[i], fdist[model_details['brand'].unique()[i]]
        freq_list.append(l)
freq_table = pd.DataFrame(freq_list, columns=["Model", "Frequency"])
freq_table.sort_values(by = 'Frequency', ascending = False, inplace = True, ignore_index=True)
```

```python
freq_table.head(10)
```

| Model | Frequency |
|---|---|
| honda | 2084 |
| ford | 1344 |
| toyota | 966 |
| hyundai | 598 |
| mazda | 576 |
| nissan | 564 |
| chevrolet | 246 |
| saturn | 245 |
| chrysler | 221 |
| subaru | 158 |

```python
col_req = 10
model_list = freq_table.head(col_req)['Model'].tolist()
```

现在，为了查看哪个品牌是最接近的竞争对手，我们将查看哪些品牌经常在同一篇评论中被提及。这将使我们能够确定哪些汽车经常被相互比较，并识别出哪个是最接近的竞争对手。我们将创建一个共现矩阵，计算两个品牌在一篇评论中同时出现的次数。

```python
cooccur_mat = pd.DataFrame(np.zeros((col_req,col_req)), columns=model_list, index=model_list)
```

```python
for rows in range(len(df)):
    for i in range(len(model_list)):
        if model_list[i] in df['Comment_token_punct_stopwords_unique'][rows]:
            for j in range(i+1,len(model_list)):
                if model_list[j] in df['Comment_token_punct_stopwords_unique'][rows]:
                    cooccur_mat[model_list[i]][model_list[j]] = cooccur_mat[model_list[i]][model_list[j]] + 1
                    cooccur_mat[model_list[j]][model_list[i]] = cooccur_mat[model_list[i]][model_list[j]]
```

```python
cooccur_mat
```

| | honda | ford | toyota | hyundai | mazda | nissan | chevrolet | saturn | chrysler | subaru |
|---|---|---|---|---|---|---|---|---|---|---|
| honda | 0.0 | 652.0 | 690.0 | 358.0 | 275.0 | 339.0 | 137.0 | 131.0 | 126.0 | 89.0 |
| ford | 652.0 | 0.0 | 366.0 | 189.0 | 182.0 | 176.0 | 89.0 | 88.0 | 77.0 | 35.0 |
| toyota | 690.0 | 366.0 | 0.0 | 218.0 | 106.0 | 242.0 | 90.0 | 109.0 | 53.0 | 36.0 |
| hyundai | 358.0 | 189.0 | 218.0 | 0.0 | 75.0 | 108.0 | 52.0 | 54.0 | 43.0 | 35.0 |
| mazda | 275.0 | 182.0 | 106.0 | 75.0 | 0.0 | 94.0 | 29.0 | 31.0 | 21.0 | 59.0 |
| nissan | 339.0 | 176.0 | 242.0 | 108.0 | 94.0 | 0.0 | 55.0 | 77.0 | 28.0 | 35.0 |
| chevrolet | 137.0 | 89.0 | 90.0 | 52.0 | 29.0 | 55.0 | 0.0 | 70.0 | 22.0 | 12.0 |
| saturn | 131.0 | 88.0 | 109.0 | 54.0 | 31.0 | 77.0 | 70.0 | 0.0 | 12.0 | 14.0 |
| chrysler | 126.0 | 77.0 | 53.0 | 43.0 | 21.0 | 28.0 | 22.0 | 12.0 | 0.0 | 0.0 |
| subaru | 89.0 | 35.0 | 36.0 | 35.0 | 59.0 | 35.0 | 12.0 | 14.0 | 0.0 | 0.0 |

很好，现在我们已经创建了共现矩阵。然而，这需要进一步处理，因为被讨论得更多的品牌会有更高的计数。为了表示两个汽车之间的比较是否超过正常水平，我们将计算两个汽车品牌的提升度（lift）。提升度大于1表示这两个品牌的比较频率高于正常水平，而提升度小于1则表示比较频率低于正常水平。

```
len(df)
```

5000

```
lift = pd.DataFrame(np.zeros((col_req,col_req)), columns=model_list, index=model_list)
```

```
total = len(df)
for i in range(col_req):
    for j in range(col_req):
        lift[model_list[i]][model_list[j]] = total*(cooccur_mat[model_list[i]][model_list[j]]/(freq_table.iloc[i,1]*freq_table.iloc[j,1]))
lift
```

| | honda | ford | toyota | hyundai | mazda | nissan | chevrolet | saturn | chrysler | subaru |
|---|---|---|---|---|---|---|---|---|---|---|
| honda | 0.000000 | 1.163913 | 1.713737 | 1.436330 | 1.145467 | 1.442092 | 1.336158 | 1.282855 | 1.367888 | 1.351466 |
| ford | 1.163913 | 0.000000 | 1.409531 | 1.175794 | 1.175492 | 1.160925 | 1.345940 | 1.336249 | 1.296192 | 0.824103 |
| toyota | 1.713737 | 1.409531 | 0.000000 | 1.886897 | 0.952525 | 2.220901 | 1.893652 | 2.302784 | 1.241299 | 1.179338 |
| hyundai | 1.436330 | 1.175794 | 1.886897 | 0.000000 | 1.088698 | 1.601082 | 1.767409 | 1.842878 | 1.626841 | 1.852165 |
| mazda | 1.145467 | 1.175492 | 0.952525 | 1.088698 | 0.000000 | 1.446759 | 1.023318 | 1.098356 | 0.824849 | 3.241473 |
| nissan | 1.442092 | 1.160925 | 2.220901 | 1.601082 | 1.446759 | 0.000000 | 1.982068 | 2.786221 | 1.123199 | 1.963821 |
| chevrolet | 1.336158 | 1.345940 | 1.893652 | 1.767409 | 1.023318 | 1.982068 | 0.000000 | 5.807201 | 2.023323 | 1.543686 |
| saturn | 1.282855 | 1.336249 | 2.302784 | 1.842878 | 1.098356 | 2.786221 | 5.807201 | 0.000000 | 1.108136 | 1.808318 |
| chrysler | 1.367888 | 1.296192 | 1.241299 | 1.626841 | 0.824849 | 1.123199 | 2.023323 | 1.108136 | 0.000000 | 1.808318 |
| subaru | 1.351466 | 0.824103 | 1.179338 | 1.852165 | 3.241473 | 1.963821 | 1.543686 | 1.808318 | 1.808318 | 0.000000 |

现在我们将生成一个相异度矩阵。为此，我们需要计算该函数的倒数，并将无穷大值替换为零。这是因为在距离度量中，提升度值较高的品牌应该比提升度值较低的品牌彼此更接近。例如，马自达和斯巴鲁之间的高提升度值意味着它们之间的距离应该更小。

```
test = 1/lift
test = test.replace(np.inf, 0)
test
```

```
          honda      ford    toyota   hyundai     mazda    nissan  \
honda   0.000000  0.859171  0.583520  0.696219  0.873007  0.693437  
ford    0.859171  0.000000  0.709456  0.850489  0.850708  0.861382  
toyota  0.583520  0.709456  0.000000  0.529971  1.049842  0.450268  
hyundai 0.696219  0.850489  0.529971  0.000000  0.918528  0.624578  
mazda   0.873007  0.850708  1.049842  0.918528  0.000000  0.691200  
nissan  0.693437  0.861382  0.450268  0.624578  0.691200  0.000000  
chevrolet 0.748415  0.742975  0.528080  0.565800  0.977214  0.504524  
saturn  0.779511  0.748364  0.434257  0.542630  0.910452  0.358909  
chrysler 0.731054  0.771491  0.805608  0.614688  1.212343  0.890314  
subaru  0.739937  1.213440  0.847933  0.539909  0.308502  0.509211  

          chevrolet    saturn   chrysler     subaru  
honda     0.748415  0.779511   0.731054   0.739937  
ford      0.742975  0.748364   0.771491   1.213440  
toyota    0.528080  0.434257   0.805608   0.847933  
hyundai   0.565800  0.542630   0.614688   0.539909  
mazda     0.977214  0.910452   1.212343   0.308502  
nissan    0.504524  0.358909   0.890314   0.509211  
chevrolet 0.000000  0.172200   0.494236   0.647800  
saturn    0.172200  0.000000   0.902417   0.553000  
chrysler  0.494236  0.902417   0.000000   0.997657  
subaru    0.647800  0.553000   0.997657   0.000000
```

现在，我们将通过对数据集执行多维尺度分析（Multidimensional Scaling）来绘制结果。多维尺度分析寻找一个非线性映射，将我们提供的相异度矩阵映射到一个保留相异度的二维坐标系中。这使我们能够直观地可视化哪些品牌彼此更为相似。

```
#Need to replace 'inf' with zero, otherwise the MDS
#function does not work
from sklearn.manifold import MDS

mds = MDS(n_components=2, dissimilarity="precomputed",
          random_state=42)
results = mds.fit(test)
mds_coords = results.fit_transform(test)
```

```
#ANOTHER WAY TO PLOT THE MDS
coords = results.embedding_
plt.figure()
plt.scatter(mds_coords[:,0],mds_coords[:,1],
    facecolors = 'none', edgecolors = 'none')  # points in white (invisible)
labels = freq_table['Model']
for label, x, y in zip(labels, mds_coords[:,0], mds_coords[:,1]):
    plt.annotate(label, (x,y), xycoords = 'data')
plt.xlabel('First Dimension')
plt.ylabel('Second Dimension')
plt.title('Dissimilarity among car brands')
plt.show()
```

![](img/bceb168784e25043b055828414392650_367_0.png)

现在我们有了一个很好的可视化图，展示了公众对各种中型轿车品牌认知的相似程度。从图中，我们可以提取有价值的见解。以下是从图中可以推断出的一些示例见解：

1.  我们可以看到丰田与土星和雪佛兰非常接近，这意味着这些是它们最接近的竞争对手，可能需要警惕，因为它们被比较的频率高于正常水平。
2.  另一方面，丰田很少与本田和马自达进行比较。因此，与这些品牌的竞争不太令人担忧。
3.  有趣的是，福特与其他所有品牌都相距甚远，这表明它们在品牌差异化方面取得了成功。

### 16.3.3 SWOT 分析

SWOT 分析是了解公司当前状况并识别潜在机会和风险的有用工具。

一旦进行了 SWOT 分析，就可以利用这些信息来确定公司可以追求的潜在机会以及需要解决的领域。例如，如果公司的优势包括强大的品牌和忠诚的客户群，它可能希望考虑一种利用这些资产的差异化战略。另一方面，如果公司的劣势包括高生产成本，它可能希望专注于成本领先战略。

此外，SWOT 分析可以帮助公司识别潜在威胁并采取措施加以缓解。例如，如果公司识别出潜在的新竞争对手进入市场，它可能希望考虑一种战略来捍卫其市场地位。

然后，这些结果可用于指导制定与公司优势和劣势以及外部市场机会和威胁高度契合的商业战略。

在这个例子中，我们将使用从论坛收集的评论来执行自动化的 SWOT 分析，以分析竞争格局。

首先，让我们重新加载之前的数据框，因为我们将把评论分解成更小的句子。

```
df = pd.read_csv(r"Business_Strategy\Text-Mining-Car-Review-Data\edmunds_extraction.csv")
df.head()
```

| Counter | Date | User | Comment |
|---|---|---|---|
| 0 | 1 | April 11, 2007 6:52PM | \r\nmotownusa | \r\nHi Pat:You forgot the Chrysler Sebring |
| 1 | 2 | April 11, 2007 7:33PM | \r\nnexshoman | \r\nI'm sure some folks would appreciate havin... |
| 2 | 3 | April 12, 2007 6:51AM | \r\ntargettuning | \r\nYou can try to revive this topic but witho... |
| 3 | 4 | April 12, 2007 8:43AM | \r\npat | \r\nModel vs. model is exactly what we're here... |
| 4 | 5 | April 13, 2007 11:49AM | \r\nperna | \r\nThe Altima is my favorite of the bunch. It... |

我们将再次执行缩略语展开。

```
df['Comment1'] = df.apply(lambda row : decontracted(row['Comment']), axis = 1)
df
```

| 计数器 | 日期 | 用户 |
| --- | --- | --- |
| 0 | 1 | 2007年4月11日 下午6:52 | motownusa |
| 1 | 2 | 2007年4月11日 下午7:33 | nexshoman |
| 2 | 3 | 2007年4月12日 上午6:51 | targettuning |
| 3 | 4 | 2007年4月12日 上午8:43 | pat |
| 4 | 5 | 2007年4月13日 上午11:49 | perna |
| ... | ... | ... | ... |
| 4995 | 4996 | 2007年9月12日 下午12:49 | kdshapiro |
| 4996 | 4997 | 2007年9月12日 下午12:55 | benderofbows |
| 4997 | 4998 | 2007年9月12日 下午1:24 | jimlockey |
| 4998 | 4999 | 2007年9月12日 下午2:21 | captain2 |
| 4999 | 5000 | 2007年9月12日 下午2:24 | thegraduate |

| 评论 |
| --- |
| 0 | 嗨，Pat：你忘了克莱斯勒Sebring |
| 1 | 我相信有些人会很感激有... |
| 2 | 你可以尝试重新讨论这个话题，但不要... |
| 3 | 型号与型号的比较正是我们在这里... |
| 4 | Altima是我最喜欢的一款。它... |
| ... | ... |
| 4995 | "让我再试一次。雅阁和凯美瑞... |
| 4996 | "没人喜欢修车，但我... |
| 4997 | 丰田和通用给了你们他们想要的... |
| 4998 | 什么弱点？你一定是在开玩笑... |
| 4999 | 嗯，最便宜的服务没有问题... |

| 评论1 |
| --- |
| 0 | 嗨，Pat：你忘了克莱斯勒Sebring |
| 1 | 我相信有些人会很感激有... |
| 2 | 你可以尝试重新讨论这个话题，但不要... |
| 3 | 型号与型号的比较正是我们在这里... |
| 4 | Altima是我最喜欢的一款。它... |
| ... | ... |
| 4995 | "让我再试一次。雅阁和凯美瑞... |
| 4996 | "没人喜欢修车，但我... |
| 4997 | 丰田和通用给了你们他们想要的... |
| 4998 | 什么弱点？你一定是在开玩笑... |
| 4999 | 嗯，最便宜的服务没有问题... |

[5000行 x 5列]

现在我们将执行句子分词，将长评论分解成更小的句子。

```python
from nltk.tokenize import sent_tokenize

sent_df = {i:[] for i in df.columns}
sent_df["Sentence"] = []
for idx, line in df.iterrows():
    for sent in sent_tokenize(line["Comment1"].strip("\r\n. ")):
        for col in df.columns:
            sent_df[col].append(line[col])
```

```python
sent_df["Sentence"].append(sent)
sent_df = pd.DataFrame.from_dict(sent_df)
```

```python
sent_df.head()
```

| 计数器 | 日期 | 用户 | 评论 | 评论1 | 句子 |
|---|---|---|---|---|---|
| 0 | 1 | 2007年4月11日 下午6:52 | motownusa | 嗨，Pat：你忘了克莱斯勒Sebring | 嗨，Pat：你忘了克莱斯勒Sebring |
| 1 | 2 | 2007年4月11日 下午7:33 | nexshoman | 我相信有些人会很感激有... | 我相信有些人会很感激有... |
| 2 | 3 | 2007年4月12日 上午6:51 | targettuning | 你可以尝试重新讨论这个话题，但不要... | 你可以尝试重新讨论这个话题，但不要... |
| 3 | 3 | 2007年4月12日 上午6:51 | targettuning | 你可以尝试重新讨论这个话题，但不要... | 我同意关于其他成员/帖子的问题... |
| 4 | 4 | 2007年4月12日 上午8:43 | pat | 型号与型号的比较正是我们在这里... | 型号与型号的比较正是我们在这里的目的！ |

现在我们将对句子执行相同的预处理。但是，我们还将记录提到了哪些品牌以及评论者在谈论什么主题。这将使我们能够分解并理解评论中正在讨论品牌的哪些方面。

```python
sent_df['Sentence_token'] = sent_df.apply(lambda row : token_(row['Sentence']), axis = 1)
sent_df['Sentence_token'] = sent_df.apply(lambda row : lower_case(row['Sentence_token']), axis = 1)

model_details['brand'] = model_details.apply(lambda row : lower(row['brand']), axis = 1)
model_details['model'] = model_details.apply(lambda row : lower(row['model']), axis = 1)

sent_df['Brands'] = sent_df.apply(lambda row : set([]), axis = 1)
```

```python
for i in range(len(sent_df)):
    for j in range(len(sent_df['Sentence_token'][i])):
        if sent_df['Sentence_token'][i][j] in model_details['brand'].tolist():
            sent_df["Brands"][i].add(sent_df['Sentence_token'][i][j])

        if sent_df['Sentence_token'][i][j] in model_details['model'].tolist():
            sent_df['Sentence_token'][i][j] = model_details['brand'][model_details['model'].tolist().index(sent_df['Sentence_token'][i][j])]
            sent_df["Brands"][i].add(sent_df['Sentence_token'][i][j])

#替换某些相关词语以形成更大的属性类别
sent_df['Attributes'] = sent_df.apply(lambda row : set([]), axis = 1)
for i in range(len(sent_df)):
    for j in range(len(sent_df['Sentence_token'][i])):
        if sent_df['Sentence_token'][i][j] in attributes['word'].tolist():
            sent_df["Attributes"][i].add(attributes['category'][attributes['word'].tolist().index(sent_df['Sentence_token'][i][j])])
            sent_df['Sentence_token'][i][j] = attributes['category'][attributes['word'].tolist().index(sent_df['Sentence_token'][i][j])]
```

现在我们将删除所有不包含任何品牌或属性的条目。

```python
sent_df.drop(sent_df[sent_df["Brands"].apply(lambda x: len(x)) == 0].index, inplace=True)
sent_df.drop(sent_df[sent_df["Attributes"].apply(lambda x: len(x)) == 0].index, inplace=True)
len(sent_df)
```

2438

现在我们将删除重复的词语。

```python
sent_df['Sentence_token_punct_stopwords_unique'] = \
sent_df.apply(lambda row : unique_(row['Sentence_token']), axis = 1)
```

将标记合并成完整的句子，供我们的 sentiment analyzer 接收。

```python
sent_df['Processed_Sentence'] = sent_df.apply(lambda \
row : ' '.join(row['Sentence_token_punct_stopwords_unique']), axis = 1)
```

现在让我们开始导入 Vader，我们的 sentiment analysis 模型，并用它来为句子的情感打分。

```python
from nltk.sentiment.vader import \
SentimentIntensityAnalyzer
nltk.download('vader_lexicon')

sid = SentimentIntensityAnalyzer()
sent_df["vader_score"] = sent_df.apply(lambda row : \
sid.polarity_scores(row['Processed_Sentence']), \
axis = 1)
```

```
[nltk_data] Downloading package vader_lexicon to
[nltk_data]    C:\Users\YuJin\AppData\Roaming\nltk_data...
[nltk_data]   Package vader_lexicon is already up-to-date!
```

我们将结果整理到单独的行中。

```python
sent_df['neutral'] = sent_df.apply(lambda row : row['vader_score']["neu"], axis = 1)
sent_df['sentiment'] = sent_df.apply(lambda row : row['vader_score']["compound"], axis = 1)
```

让我们删除所有完全中性的句子。

```python
sent_df.drop(sent_df[sent_df['neutral'] == 1.0].index, \
inplace=True)
```

现在我们想找出哪些属性在汽车品牌中被讨论得更多。

```python
discussed_attributes = {}
for attrs in sent_df["Attributes"]:
    for attr in attrs:
        if attr in discussed_attributes:
            discussed_attributes[attr] += 1
        else:
            discussed_attributes[attr] = 1

discussed_attributes = pd.DataFrame.from_dict(dussed_attributes, orient="index", columns=["Frequency"])
discussed_attributes = discussed_attributes.reset_index()
discussed_attributes.sort_values(by = 'Frequency', ascending = False, inplace = True, ignore_index=True)
attr_list = discussed_attributes['index'].tolist()
attr_list
```

['performance', 'look', 'cost', 'gas', 'size']

现在我们可以看到讨论最多的话题是性能，频率最高。让我们将数据框分解成更小的数据框，针对每个已识别的主题。

```python
topic_dfs = {}
for attr in attr_list:
    topic_dfs[attr] = sent_df[sent_df.apply(lambda row: attr in row["Attributes"], axis = 1)]
```

现在我们已经将数据分解成相关主题，让我们对土星进行 SWOT 分析。

在 SWOT 分析中，我们可以将公司的优势定义为公司 sentiment score 高于行业平均水平的领域。同样，劣势将定义为公司表现不佳的领域。

机会和威胁是外部因素，将来自我们的竞争格局。这将通过分析竞争对手的情感并将其归类为威胁来完成，如果它们接近或高于我们该类别的 sentiment score。另一方面，如果竞争对手的情感显著低于我们的，我们将将其归类为一个机会，我们可以通过这个机会使我们的品牌差异化并加以利用。

为了简化，让我们分析句子中只提到一个品牌的评论，因为两个品牌之间的比较可能更复杂。

首先，让我们从定义一个函数开始，该函数将为我们提供品牌和行业评分。

```python
def get_brand_sentiment_scores(brand, attr_list, topic_dfs):
    brand_scores = {}
    industry_scores = {}
    for attr in attr_list:
        topic_df = topic_dfs[attr]
        industry_score = topic_dfs[attr]["sentiment"].mean()
        brand_topic_df = topic_df[topic_df.apply(lambda row: (brand in row["Brands"]) and (len(row["Brands"]) == 1), axis = 1)]
        brand_score = brand_topic_df["sentiment"].mean()
        if np.isnan(brand_score):
            # 对于评论中未提及的属性，我们将其设置为等于行业平均值
            brand_scores[attr] = industry_score
        else:
            brand_scores[attr] = brand_score
        industry_scores[attr] = industry_score
    return brand_scores, industry_scores
```

很好，现在假设我们为雪佛兰工作，并希望对公司进行SWOT分析。让我们看看我们的表现如何。

```python
brand = "chevrolet"
chevrolet_scores, industry_scores = get_brand_sentiment_scores(brand, attr_list, topic_dfs)

for attr, score in chevrolet_scores.items():
    print(attr, round(score, 3), round(industry_scores[attr], 3))
```

```
performance 0.108 0.229
look 0.469 0.33
cost 0.639 0.227
gas 0.219 0.229
size 0.178 0.296
```

我们的评分看起来相当不错。
既然我们已经获得了品牌相对于整个汽车行业的评分，让我们将它们归类为优势和劣势。

让我们设定一些阈值来定义什么会被视为优势或劣势。在这里，我们将定义评分比行业平均值至少高出0.05的属性为优势，评分比行业平均值至少低0.05的属性为劣势。

```python
Strengths = []
Weaknesses = []

for attr, score in chevrolet_scores.items():
    if (score - industry_scores[attr]) > 0.05:
        Strengths.append("我们的" + attr + "优于行业标准，我们可以利用这一优势")
    if (score - industry_scores[attr]) < -0.05:
        Weaknesses.append("我们的" + attr + "劣于行业标准，我们需要在这方面进行改进")
```

现在让我们看看我们一些最接近的竞争对手——土星和丰田的评分。

```python
brand = "toyota"
toyota_scores, industry_scores = get_brand_sentiment_scores(brand, attr_list, topic_dfs)

for attr, score in toyota_scores.items():
    print(attr, round(score, 3), round(industry_scores[attr], 3))
```

```
performance 0.231 0.229
look 0.446 0.33
cost 0.127 0.227
gas 0.22 0.229
size 0.3 0.296
```

```python
brand = "saturn"
saturn_scores, industry_scores = get_brand_sentiment_scores(brand, attr_list, topic_dfs)

for attr, score in saturn_scores.items():
    print(attr, round(score, 3), round(industry_scores[attr], 3) )
```

```
performance 0.294 0.229
look 0.305 0.33
cost 0.272 0.227
gas 0.229 0.229
size 0.129 0.296
```

我们现在将雪佛兰的评分与竞争对手的评分进行比较。这次我们将更加严格，因为监控在表现上与我们接近的公司非常重要。因此，我们将列出评分与我们相差在0.05以内的竞争对手作为需要监控的威胁。随后，我们将列出竞争对手中评分比我们相应评分高出0.05以上的属性作为比我们更强的威胁。最后，我们将列出竞争对手中评分比我们相应评分低0.05以上的属性作为机会。

```python
Opportunities = []
Threats = []

for attr, score in chevrolet_scores.items():
    if toyota_scores[attr] < score - 0.05:
        Opportunities.append("丰田的" + attr + "弱于我们的，我们可以利用这一机会")
    if abs(toyota_scores[attr] - score) < 0.05:
        Threats.append("丰田的" + attr + "接近我们的，我们需要仔细监控情况")
    elif toyota_scores[attr] > score - 0.05:
        Threats.append("丰田的" + attr + "强于我们的，这是我们需要注意的问题")

for attr, score in chevrolet_scores.items():
    if saturn_scores[attr] < score - 0.05:
        Opportunities.append("土星的" + attr + "弱于我们的，我们可以利用这一机会")
    if abs(saturn_scores[attr] - score) < 0.05:
        Threats.append("土星的" + attr + "接近我们的，我们需要仔细监控情况")
    elif saturn_scores[attr] > score - 0.05:
        Threats.append("土星的" + attr + "强于我们的，这是我们需要注意的问题")
```

让我们整理一下SWOT分析的结果。

```python
print("Strengths: ")
for strength in Strengths:
    print(strength)
print()

print("Weaknesses:")
for weakness in Weaknesses:
    print(weakness)
print()

print("Opportunities: ")
for opportunity in Opportunities:
    print(opportunity)
print()

print("Threats:")
for threat in Threats:
    print(threat)
```

```
Strengths:
Our look is better than the industry standard, we can use this to our advantage
Our cost is better than the industry standard, we can use this to our advantage

Weaknesses:
Our performance is worse than the industry standard, we will need to improve in this aspect
Our size is worse than the industry standard, we will need to improve in this aspect

Opportunities:
Toyota's cost is weaker than our's, we can leverage on this opportunity
Saturn's look is weaker than our's, we can leverage on this opportunity
Saturn's cost is weaker than our's, we can leverage on this opportunity

Threats:
Toyota's performance is stronger than our's, this is a concern we need to address
Toyota's look is close to our's, we will need to monitor the situation carefully
Toyota's gas is close to our's, we will need to monitor the situation carefully
Toyota's size is stronger than our's, this is a concern we need to address
Saturn's performance is stronger than our's, this is a concern we need to address
Saturn's gas is close to our's, we will need to monitor the situation carefully
Saturn's size is close to our's, we will need to monitor the situation carefully
```

很好，现在我们知道我们通过成本优势和更美观的汽车，在与丰田和土星的竞争中保持了竞争力。另一方面，我们需要改进我们的性能和尺寸。

## 练习

1.  定义什么是商业战略。
2.  列出三个不同的商业战略示例。
3.  列出三个不同的常用商业战略框架，并解释它如何帮助企业制定商业战略。
4.  列出三个不同的进入壁垒示例。
5.  识别两种人工智能可以应用于商业战略的方式。

## 参考文献

1.  Afranur (2020) Machine learning algorithms with PCA. https://www.kaggle.com/code/afranur/machine-learning-algorithms-with-pca. Accessed 27 Apr 2023
2.  FasterCapital (2022) The business community's guide to acquiring a successful startup. https://fastercapital.com/content/The-Business-Community-s-Guide-to-Acquiring-a-Successful-Startup.html. Accessed 27 Apr 2023
3.  Manishkc06 (2020) Startup success prediction. https://www.kaggle.com/datasets/manishkc06/startup-success-prediction. Accessed 27 Apr 2023
4.  Shapiro D (2019) Can artificial intelligence generate corporate strategy? https://www.forbes.com/sites/danielshapiro1/2019/08/19/can-artificial-intelligence-generate-corporate-strategy/. Accessed 27 Apr 2023
5.  Tarashjain (2021) Github—tarashjain/text-mining-car-review-data. https://github.com/tarashjain/Text-Mining-Car-Review-Data. Accessed 27 Apr 2023
6.  VectorMine (2023) BCG Matrix vector illustration outlined cash stock vector (royalty free) 1341905255 | Shutterstock. https://www.shutterstock.com/image-vector/bcg-matrix-vector-illustration-outlined-cash-1341905255. Accessed 13 May 2023
7.  VectorMine (2023) Free swot vector illustration—vectormine. https://vectormine.com/item/free-swot-scheme-outline-vector-illustration-icons/. Accessed 13 May 2023
8.  VectorMine (2023) Pestle vector illustration labeled market cognition stock vector (royalty free) 1329752819 | Shutterstock. https://www.shutterstock.com/image-vector/pestle-vector-illustration-labeled-market-cognition-1329752819. Accessed 13 May 2023
9.  VectorMine (2023) Product life cycle vector illustration outlined stock vector (royalty free) 1344410870 | Shutterstock. https://www.shutterstock.com/image-vector/product-life-cycle-vector-illustration-outlined-1344410870. Accessed 13 May 2023
10. VectorMine (2023) Value chain vector illustration outlined product stock vector (royalty free) 1341923684 | Shutterstock. https://www.shutterstock.com/image-vector/value-chain-vector-illustration-outlined-product-1341923684. Accessed 13 May 2023

## 索引

## A
- 准确率，15，25，30，33，37，38，40–43，52，54，61，94–96，98，99，110，150，153–155，164，170–172，187，219，221，230，231，239，243–245，265，266，268–270，285，290，293，294，302，352
- 收购，309，338，345
- 激活函数，40，267
- Adamax优化器，21，40，41，52
- Adam优化器，94，98，243
- 广告，178，210–212，218
- AlexNet，95
- AlphaGo，6
- 异常，5，236，238，239，261
- 异常检测，5，233，236，238
- 前件，203，205
- 反垄断，306，309
- Apriori算法，202，205
- 资产，257，284，287，288，306，307，367
- 关联规则，202–205
- 审计，284
- 自相关，81
- 自协方差，67
- 自回归，65，77，80，81

## B
- 积压工作，229，232
- 反向传播，20，91
- Bagging，18
- 词袋模型，103，107，108
- 破产，285，286，306，309
- 进入壁垒，337，343
- 批量归一化，96
- 贝叶斯定理，46
- 共益企业，307，308
- 最佳匹配25（BM25），333
- 二元分类，29，33，36
- 二元词频，107
- 债券，17，283，293
- 波士顿咨询集团（BCG）矩阵，339
- 品牌建设，137，177，178，209，210，212，219–222，227，239，309，338，343，353–355，358，362–367，369–374
- Brutlag算法，236，237，239
- 牛鞭效应，225，228–233
- 企业创建，306，308
- 业务流程管理，257，258
- 商业战略，337，339，341，343–345，367
- 企业结构，305–307

## C
- 资本，283–285，288，343
- 判例法，310
- C型公司，307
- 退款，285，294
- 聊天机器人，117，119–121，129，130，138，175，188，189，192，194，207，311
- 分类，4，11，15，29–31，33–36，39，43，44，46，87，91，95，97，99，103，106，109–111，187，221，236，238，240，242，262，267，284，290，292，308，351，352，372，374
- 聚类，5，57，215
- 协同过滤，156，197–199，202
- 竞争优势，178，228，337，338，343
- 竞争格局分析，210，212，339，344，353，367，372
- 计算机视觉，57，231，239
- 置信度，203–205
- 置信区间，236–239
- 置信分数，30，118，293
- 混淆矩阵，11，30，33，34，37，38，42，43，45–47，52，54，61，109，110，150，153–155，164，170–172，186，187，219，221，268–270，290，292–294，302，352
- 后件，203，205
- 消费者行为，212，233
- 内容过滤，196，198
- 内容生成，212
- 内容营销，210
- 合同，231，261，284，305，306，309，310，315–319，321–323
- 置信度，204，205
- 卷积，87–89，91，95–97
- 卷积神经网络（CNN），87，88，90，91，95，99，100，240，241
- 版权，309，343
- 公司财务，283–285
- 相关性，10，12，17，18，167，198，201，202，221
- 成本领先，337–339
- 信用违约，283，285，286，290，293
- 信用风险，285，286
- 交叉熵，40–42，52，94，98，125，243
- 客户细分，209，212，218

## D
- 决策树，15–18，38，39，52，54，155，264
- 解码器，117，121，123–125，127–129
- 深度学习，11，158
- 需求预测，225，228，233
- 全连接层，11，20，21，31，40–42，52，92，94，96，98，123，125，129，241，243
- 因变量，5，9，13，72，73，75
- 数字营销，211
- 降维，349
- 董事，93，142，143，167，169，307
- 分销渠道，225，227
- 多元化，18，338
- Dropout，11，21，31，42，43，52，91，92，94，98，241，243

## E
- 推土机距离，249
- 规模经济，343
- 肘部法则，57，59，61
- 电子发现，310
- 嵌入，123–125，129，158，159，206，207，318，366
- 员工流失，135，137，138，163–167，169，172
- 员工保留，135，138，163
- 就业，137，306，308
- 编码器，117，121，123–125，127–129，164，170–172，263，264，266
- 企业资源规划（ERP），226
- 训练轮次，21，41–43，52，91，94，97，98，125，160，161，243–245
- 股票，283
- 指数移动平均，76
- 指数移动平均（EMA），76
- 指数平滑，65，72，73，75

## F
- 假阴性，33，294
- 假阳性，33，294
- 特征重要性，25，26，47
- 金融工具，283
- 财务报表，344
- 融资，283
- 微调，87，97，242
- 展平，87，91，92，94，98，162，241，243
- 欺诈，111，283，285，294，297–299，302，313，315

## G
- 政府，6，137，142，309，344

## H
- 异方差性，65，81
- 直方图，214，267，299
- 人力资源，135–138，150，163，169
- 双曲正切，42，267
- 超参数，88，89，319
- 超平面，43，46

## I
- 图像处理，88
- 不平衡数据，46，153，270，271，290，294，298
- Inception Net，95
- 独立性，203，204
- 自变量，5，9，10，46，81
- 推理，128–130，320，366
- 知识产权，306，308，309，343
- 不变性，90
- 投资者，283，307，308
- 发票，199，201，232，276，284

## K
- 看板系统，230
- 核函数，44
- 关键绩效指标（KPI），230
- K折交叉验证，171，265
- K均值，61，213，215，216
- K近邻，267，291

## L
- 劳动法，137
- 法律，137，285，305，306，308–310，323，324
- LBFGS优化器，52
- 潜在客户培育，177
- 潜在客户资质评估，175–177，179，180
- 潜在客户，175–177，179–189，210，211
- 潜在客户评分，175，179，180，183，187，207
- 精益管理，230，231
- 离职，136，138
- 立法，284，305，306，309，310
- 词形还原，115，329，331，353，359，360，362
- 水平，65，68，72–75
- 负债，137，287，288，306，307
- 提升度，203–205，364，365
- 有限责任，307，308，313，317
- 线性回归，13，15，27，34，36，52，77
- 贷款，25，283–286
- 逻辑回归，34–36，38，40，187，219，290，292，293
- 长短期记忆（LSTM），117，123–125，128，129
- 损失函数，40，125，244，254
- 忠诚度计划，344

## M
- 机器学习，25，33，103，109，142，178，202，211，230，262，267，286，298，344
- 营销，12，114，175，179，180，199，206，209–213，218，219，271，337
- 营销合格线索，211
- 营销策略，209
- 市场研究，209–211
- 市场份额，338，339，345
- 均值，31，67，83，84，146，152，333，349
- 均方误差（MSE），15–17，19，21，26，27，52，78，149，160，161
- 合并，309，345
- 垄断，309
- 移动平均过程，65，79–81
- 移动平均平滑，76
- 多维尺度分析，365

## N
- 朴素贝叶斯，46，47
- 自然语言处理（NLP），103，156–158，194，211，311
- Nesterov Adam优化器，160
- 网络效应，343
- 神经网络，19–21，40–43，52，54，87–91，95，97，99，100，240，241，267
- 神经网络架构，87，95，117，130
- 利基市场，210，338
- 非营利，308
- 归一化，96，107，268，349

## O
- 目标检测，99
- 运营，225，226，231，257–262，266–271，276，283–285，308，315
- 光学字符识别，271
- 优化器，21，40–42，52，92，94，98，125，159，160，243
- 订单批处理，229
- 普通最小二乘法，14
- 异常值，21–23，34–36，43，268
- 过拟合，16，18，43，301

## P
- 填充，89，123，129，312，313
- 参数，14，20，23，44，80，232
- 合作伙伴关系，230，306，307，309
- 词性标注，114
- 专利，343
- 应付账款，284
- 支付，194，232，285，286，294
- 工资单，135，136，276，309
- 感知机，91，114，209，329，330，359，360，366
- PESTLE分析，339
- 政策，135，137，138，257，284，344
- 池化，90–92，94，96，98
- 波特五力模型，339
- 先例，324
- 预测性维护，267，268，271
- 预处理，11，30–32，49，92，119–121，123，129，139，164，185，213，220，241，264，267，294，301，327，331，332，346，355，369
- 撇脂定价，338
- 定价，180，209，231，232
- 主成分分析（PCA），291，292，294，346，349–351
- 产品开发，210，211
- 产品生命周期，341
- 促销，209，210，218，229
- 潜在客户开发，175–177，180–183，188，189

## Q
- 质量保证，225，231，239，240，257，259，261
- 问答，117，120，121，123，127–130，311，316–318，321，323

## R
- 径向基函数（rbf），44，45
- 随机森林，17–19，25，38，39，52，54，149，155，351，352
- 应收账款，284，288
- 推荐系统，138，156，159，160，162，195，196，198，199，201，202，204，205，207
- 招聘，135，136，138，150–153，163
- 回归，5，9，10，13，15，21，27，29，34–37，43，52，54，77，81，149，187，219，249，267，290，292
- 正则化，43，96
- 法规，137，284，285，305，306，308–310，313，344
- 强化学习，7
- 残差，67，69–71，81，83，84
- 残差连接，97
- ResNet，95，97–99
- 逆向物流，227
- RMSprop优化器，42，125
- 机器人流程自动化（RPA），231，232，271，276，284
- 均方根误差（RMSE），9，15，17–19，21，26，27，78

## S
- 薪资，5，9，10，135–141，146–152，165，169，170，308
- 销售，12，175–180，187–189，194，199，206，207，209–211，213，219，225，227，230，249，288，309，337
- 销售合格线索，175，176
- 缩放，31，301，346，349，365
- 调度，138，271
- S型公司，307
- 搜索引擎优化（SEO），210，211
- 季节性，65，67–73，75，80，229，234–237
- 语义分割，100
- 句子分类，103
- 情感分析，212，371–375
- Seq2Seq，117，121，312
- 股东，283，307，308
- 短缺博弈，229
- Sigmoid函数，35，36，40–42，44，45，52，243
- 轮廓系数，213，215
- 简单移动平均（SMA），76
- 六西格玛，257，259
- 社交媒体营销，211
- Softmax函数，40，91，94，98，125
- 个体经营者，306
- 语音，117–119，359
- 语音转文本，117，119
- 标准差，31，81，349
- 标准化，31
- 平稳性，65，67，68，80，81
- 成文法，310，324
- 词干提取，114，115
- 缺货，230，232
- 停用词，219，220，328，331，332，353，354，359，360，362，363，371
- 战略框架，339，343
- 步幅，88–90，94，319，320
- 结构主义，338
- 结构化数据，11，103
- 摘要，290，292，305，311，315
- 监督学习，6，7，57
- 供应商关系管理（SRM），232
- 供应链，225–232，239，245，249，259–261
- 支持度，187，203–205，352
- 支持向量机，43–46，286
- SWOT分析，337，341，367，372，373，376
- 合成少数类过采样技术（SMOTE），150，153，171，172，270，286，290–292，294，301

## T
- 人才管理，136
- 目标受众，175，209–211
- 定向广告，212，218
- 税收，306–309
- 词频，103，107，108，333
- 词频-逆文档频率（TF-IDF），103，107，109–112，219–221，333

## 索引

终止，135
文本分类，103，111
文本挖掘，103，262
时间序列，65，67，68，70，72，73，75–77，80，81，236，237
分词，113，220，311，316，332，356，357，368
商标，309，343
培训与发展，138，156，163
迁移学习，87，97，240
趋势，65，67–75，79，137，138，233–236
真阴性，33
真阳性，33

## U

欠拟合，41
非结构化数据，103，271
无监督学习，5–7，57，103

## V

价值链分析，339
梯度消失，96
方差，31，58，67，76，81，268
供应商管理库存（VMI），230
VGG16，95
词汇表，108，109，120，123，130

## W

Wasserstein距离，249，254
加权移动平均（WMA），76
词嵌入，158，206
职场文化，135，137
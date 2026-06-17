

# Python 人工智能编程：从零到精通


# 关于作者

**Perry Xiao博士**是英国伦敦南岸大学工程学院的教授兼课程主任。他获得了光电子学工程学士学位、固体物理学硕士学位和光物理学博士学位。他是特许工程师（CEng）、工程技术学会（IET）会士（FIET）和高等教育学院（HEA）高级会士（SFHEA）。近二十年来，他一直在本科和研究生层面教授电子学、软件、计算机网络和电信课程。他每年还指导工程学士最终项目学生和硕士项目学生。他的主要研究兴趣是开发用于皮肤生物工程应用和工业无损检测（NDT）的新型红外和电子传感技术。迄今为止，他已完成超过12名博士生的指导，获得了两项英国专利申请，发表了100多篇科学论文，担任九家期刊的编辑审稿人，并获得了近100万英镑的研究资助。

他还是英国Biox Systems Ltd.的董事兼联合创始人，这是一家大学衍生公司，设计和制造最先进的皮肤测量仪器AquaFlux和Epsilon，这些仪器已被全球200多家机构使用，包括领先的化妆品公司、大学、研究机构和医院。

# 关于技术编辑

**何红梅（Mary）博士**（FHEA，SIEEE）是德蒙福特大学计算机科学与信息学院网络安全副教授。此前，她是克兰菲尔德大学人工智能与网络安全讲师。她于2006年获得英国拉夫堡大学计算机科学博士学位，并在多所大学积累了丰富的博士后研究经验。她在计算机科学与工程领域从事学术工作多年，并在中国摩托罗拉设计院担任高级嵌入式系统工程师，拥有短暂的工业经验。她的研究可简要分为四个主题：人工智能与数据科学、认知网络安全、认知机器人与可信自主系统，以及计算理论与优化。何博士是IEEE计算智能、网络安全、机器人与自动化系统以及女性工程学会的高级会员。

**廖伟恒博士**，DPhil（牛津），是计算机科学家和人工智能技术企业家。他在顶级期刊和会议上撰写和合著了多篇有影响力的论文，并是多所研究大学的访问学者。他的兴趣包括机器学习、AutoML、深度学习、可解释人工智能、自然语言处理及其在金融和投资中的应用。他是YouShore的联合创始人，该团队是世界上最早采用深度自然语言处理分析社交媒体数据、提取另类数据并构建Alpha信号的团队之一。

如果您想了解更多关于他近期的工作，请访问 www.madebydata.com。

# 致谢

我要向Wiley出版社表达我诚挚的感谢，感谢他们给我这个机会。我还要感谢Devon Lewis、Liz Britten、Pete Gaughan、廖伟恒博士和何红梅的支持。没有他们，这本书是不可能完成的。

# 目录概览

前言 xxiii

第一部分 引言

第1章 人工智能简介 3

第2章 人工智能开发工具 23

第二部分 机器学习与深度学习

第3章 机器学习 53

第4章 深度学习 117

第三部分 人工智能应用

第5章 图像分类 201

第6章 人脸检测与人脸识别 265

第7章 目标检测与图像分割 337

第8章 姿态检测 433

第9章 生成对抗网络与神经风格迁移 465

第10章 自然语言处理 491

第11章 数据分析 543

第12章 高级人工智能计算 613

索引 659

本书附赠额外内容！以下附加资料可从 www.wiley.com/go/aiwithpython 下载：

- 人工智能MATLAB速查表
- 人工智能Python速查表
- Python深度学习速查表
- Python虚拟环境
- Jupyter Notebook、Google Colab和Kaggle


# 前言

2020年是动荡、冲突和分裂的一年。最重要的事件无疑是COVID-19大流行，它当时正在，且至今仍在200多个国家肆虐，影响着数亿人的生活。我一年中有相当一部分时间在家工作。远程工作有许多缺点；然而，它至少有一个优点：它每天至少为我节省了两个小时的通勤时间。这让我有更多时间去思考、规划并提出这本书的构想。

我绝对着迷于人工智能，也读过许多人工智能方面的书籍。但大多数书籍都过于侧重人工智能的数学原理，这使得没有数学或计算机科学背景的人难以理解。我一直想写一本书，能让来自不同学科的初学者更容易地进入人工智能领域。感谢世界各地无数的研究人员和开发者以及他们的开源代码，特别是基于Python的开源代码，现在使用人工智能比10年前容易多了。通过本书，你会发现只需几行代码就能完成惊人的事情，而且在某些情况下，你甚至不需要编写代码。

我是开源的忠实拥护者，对于像人工智能这样充满争议的研究领域，大家携手合作对每个人都有益。因此，我要向那些将自己的工作成果公之于众、造福他人的人们表达最深切的感谢。

我们生活在一个数字革命的时代，人工智能、物联网、工业4.0、5G技术、数字孪生、网络安全、大数据、云计算、区块链，以及即将到来的量子计算等数字技术正以惊人的速度发展。未来，物联网将提供一种连接我们周围所有事物并利用传感器收集数据的方式。物联网的工业版本被称为工业4.0，它将为制造商连接各种事物。数字孪生是基于实时数据更新的流程、产品或服务的数字表示。借助数字孪生，我们可以在问题发生之前就预测到它们，防止停机，并通过模拟为未来创造新的机会。5G技术将为数据提供快速、低延迟的通信手段。网络安全将提供保护数据的方法。大数据将提供分析海量数据的方法。云计算将在云端提供数据的远程存储、显示和分析。区块链将通过分布式账本为数据提供可追溯性。量子计算将使某些计算变得更快，事实上，是快上许多个数量级。人工智能将处于所有这些技术的核心，使我们能够智能地分析数据。正如你所见，所有这些数字技术将相互交织，使我们工作更高效，生活更智能。

这就是为什么我总是对我的学生说，你可以改变你的未来。你的未来掌握在你自己手中。关键在于学习，即使在毕业之后。学习是一项终身使命。在当今这个不断发展的世界，随着所有数字技术的飞速发展，你需要不断地重塑自己；你需要学习一切，学习任何东西。快速变化的技术的缺点是你需要不断学习，但优点是没有人比你更有优势；你和所有人都在同一起跑线上。剩下的就取决于你自己了！

我相信人工智能在未来对每个人来说都只是一个工具，就像今天的软件编码一样。人工智能无疑将影响我们生活的方方面面，并从根本上改变我们的生活方式、工作方式和社交方式。你对人工智能了解得越多，参与得越深，就越能更好地改变你的生活。

许多成功人士都是终身学习者。美国企业家和商业大亨埃隆·马斯克就是一个典型的例子。作为世界首富，他自学了许多东西，从计算机编程、互联网、金融，到制造汽车和火箭。英国喜剧演员李·埃文斯曾说过，如果一天结束时你学到了新东西，那么这一天就是美好的一天。我希望你每天都过得愉快，并享受阅读本书！

Perry Xiao 教授
2021年7月，伦敦

# 为何购买本书

人工智能（AI）无疑是当下最热门的流行词之一。AI已经渗透到我们生活的许多方面。了解AI并能够使用AI将为我们的工作和生活带来巨大的好处。然而，对许多人来说，学习AI是一项艰巨的任务，这主要是由于其背后复杂的数学和复杂的编码。本书旨在揭开AI的神秘面纱，通过使用平实的语言和简单、具有说明性的代码示例，从零开始教授读者AI知识。全书分为三个部分。

在第一部分，本书提供了关于AI的易读介绍，包括历史、AI类型、当前状态以及可能的未来趋势。然后介绍了AI开发工具和Python，这是AI领域最广泛使用的编程语言。

在第二部分，本书介绍了AI的机器学习和深度学习方面。机器学习主题包括分类、回归和聚类。还包括最流行的强化学习。深度学习主题包括卷积神经网络（CNN）和长短期记忆网络（LSTM）。

在第三部分，本书介绍了AI案例研究；主题包括图像分类、迁移学习、循环神经网络以及最新的生成对抗网络。还包括GPU、TPU、云计算和边缘计算的最新进展。本书充满了有趣且令人兴奋的例子，例如模式识别、图像分类、人脸识别（最具争议性）、年龄和性别检测、语音/语音识别、聊天机器人、自然语言处理、翻译、情感分析、预测性维护、金融和股票价格分析、销售预测、客户细分、生物医学数据分析等等。

# 本书结构

本书分为三个部分。第一部分介绍AI。第二部分涵盖机器学习和深度学习。第三部分涵盖案例研究，即AI应用项目。研发人员和学生会对第三部分感兴趣。

**第一部分**
第1章：AI简介
第2章：AI开发工具

# 第二部分

第3章：机器学习
第4章：深度学习

# 第三部分

第5章：图像分类
第6章：人脸检测与识别
第7章：目标检测与图像分割
第8章：姿态检测
第9章：生成对抗网络与神经风格迁移
第10章：自然语言处理
第11章：数据分析
第12章：高级人工智能计算

## 示例代码

所有示例源代码均可在本书配套网站上获取。

## 本书适用读者

本书面向大学/学院学生，以及软件和电子爱好者、研究人员、开发者和研发工程师。本书假定读者理解计算机及其主要组件（如CPU、内存、硬盘、网络接口等）的基本概念。读者应能熟练使用计算机，例如，能够开关机、登录注销、运行程序、复制/移动/删除文件，以及使用终端软件（如Microsoft Windows命令提示符）。

本书还假定读者具备一定的编程基础，最好是Python，但也可以是其他语言，如Java、C/C++、Fortran、MATLAB、C#、BASIC、R等。读者应了解基本语法、不同类型的变量、标准输入输出、条件选择、循环和子程序。

最后，本书假定读者对计算机网络和互联网有基本的了解，并熟悉一些最常用的互联网服务，如万维网、电子邮件、文件下载/上传、网上银行/购物等。

本书既可用作核心教材，也可作为背景阅读材料。

## 本书不适用范围

本书并非供读者纯粹学习Python编程语言；市场上已有大量优秀的Python编程书籍。然而，为了吸引更广泛的读者群体，第2章提供了Python的基础介绍以及如何开始Python编程，因此即使你以前从未编程过Python，你仍然可以使用本书。

如果你想学习Python的所有技术细节，请参考以下建议的先决条件阅读清单和资源。

## 建议的先决条件阅读

**计算机基础**

**《计算机基础绝对初学者指南（绝对初学者指南（Que））》，第5版，Michael Miller，QUE，2009年9月1日。**
ISBN-10: 0789742535
ISBN-13: 978-0789742537

**《初学者计算机指南（维基教科书）》**
https://en.wikibooks.org/wiki/Computers_for_Beginners

**Python编程**

**《Python编程快速上手（第2版）：基于项目的编程入门实践，Eric Matthes，No Starch Press，2019年5月9日。**
ISBN-10: 1593279280
ISBN-13: 978-1593279288

**《笨办法学Python 3：计算机与代码世界的恐怖与美丽入门，第3版，Zed A. Shaw，Addison-Wesley Professional；2013年10月10日。**
ISBN-10: 0321884914
ISBN-13: 978-0321884916

**《Head First Python 2e：大脑友好指南，第2版，Paul Barry，O’Reilly；2016年12月16日。**
ISBN-10: 1491919531
ISBN-13: 978-1491919538

**《像计算机科学家一样思考Python（第2版），Allen B. Downey，O’Reilly，2015年12月25日。**
ISBN-10: 1491939362
ISBN-13: 978-1491939369

**《Python袖珍参考（第5版），Mark Lutz，O’Reilly Media，2014年2月9日。**
ISBN-10: 1449357016
ISBN-13: 978-1449357016

**《Python初学者教程（维基教科书）》**
https://en.wikibooks.org/wiki/A_Beginner%27s_Python_Tutorial

**《Python编程（维基教科书）》**
https://en.wikibooks.org/wiki/Python_Programming

## 本书配套阅读建议

**《Python机器学习导论：数据科学家指南，Sarah Guido，O’Reilly Media；2016年5月25日。**
ISBN-10: 1449369413
ISBN-13: 978-1449369415

**《使用Scikit-Learn、Keras和TensorFlow进行机器学习实战：构建智能系统的概念、工具与技术，第2版，Aurelien Geron，O’Reilly，2019年10月14日。**
ISBN-10: 1492032646
ISBN-13: 978-1492032649

**《Python深度学习，Francois Chollet，Manning Publications，2017年11月30日。**
ISBN-10: 9781617294433
ISBN-13: 978-1617294433

**《深度学习（自适应计算与机器学习系列），插图版，Ian Goodfellow，MIT Press，2017年1月3日**
ISBN-10: 0262035618
ISBN-13: 978-0262035613

**《Python机器学习：使用Python、scikit-learn和TensorFlow 2进行机器学习与深度学习，第3版，Sebastian Raschka，Vahid Mirjalili，Packt Publishing，2019年12月12日。**
ISBN-10: 1789955750
ISBN-13: 978-1789955750

**《机器学习实战（吴恩达免费电子书）》**
https://www.deeplearning.ai/machine-learning-yearning/

**《动手学深度学习（免费电子书）》**
https://d2l.ai/

## 你需要什么

在本书中，你需要以下内容：

- 一台标准个人电脑，至少250 GB硬盘，8 GB内存，Intel或AMD 2 GHz处理器，运行Windows操作系统（Vista/7/8/10，Internet Explorer 9及以上，或最新版Edge浏览器，或Google Chrome）或Linux操作系统（如Ubuntu Linux 16.04（或更新版本）等）。你也可以使用Mac（需Mac OS X 10.13或更高版本，安装需要管理员权限，64位浏览器）。
- Python软件
  https://www.python.org/downloads/
- 文本编辑器和Python IDE（参见第2章）
- 树莓派（可选）
  https://www.raspberrypi.org/
- Arduino NANO 33 BLE Sense（可选）
  https://www.arduino.cc/en/Guide/NANO33BLESense

> 本书附有额外内容！以下额外资料可从 www.wiley.com/go/aiwithpython 下载：
- 人工智能MATLAB速查表
- 人工智能Python速查表
- Python深度学习速查表
- Python虚拟环境
- Jupyter Notebook、Google Colab和Kaggle

# Python®人工智能编程

## 第一部分

### 引言

**本部分内容：**

- 第1章：人工智能简介
- 第2章：人工智能开发工具

第一部分对人工智能（AI）和AI开发资源进行了鸟瞰式概述。

# 第1章

## 人工智能简介

> “到2035年，人类心智没有理由也没有办法跟上人工智能机器。”
—格雷·斯科特（美国未来学家）

- 1.1 什么是人工智能？
- 1.2 人工智能的历史
- 1.3 人工智能热潮与寒冬
- 1.4 人工智能的类型
- 1.5 边缘人工智能与云计算人工智能
- 1.6 人工智能的关键时刻
- 1.7 人工智能的现状
- 1.8 人工智能资源
- 1.9 总结
- 1.10 章节复习题

### 1.1 什么是人工智能？

人工智能（AI）无疑是当下最热门的流行词之一。它时常出现在新闻中。那么，什么是人工智能，它为什么重要？当谈到人工智能时，大多数人脑海中浮现的可能是一个能做复杂、聪明事情的类人机器人形象，如图1.1所示。人工智能实际上不止于此。

人工智能是计算机科学的一个领域，旨在让机器做智能的事情，即学习和解决问题，类似于人类和动物的自然智能。在人工智能中，智能体从环境中接收信息，执行计算以决定采取何种行动来实现目标，并自主地采取行动。人工智能可以通过学习来提高其性能。

更多信息，请参见约翰·麦卡锡2004年题为“什么是人工智能？”的论文。

```
https://homes.di.unimi.it/borghese/Teaching/AdvancedIntelligentSystems/Old/IntelligentSystems_2008_2009/Old/IntelligentSystems_2005_2006/Documents/Symbolic/04_McCarthy_whatisai.pdf
```

![](img/0af3630b4fb74ae50fd5239700832216_37_0.png)

**图1.1：** 人工智能的普遍认知
（来源：https://commons.wikimedia.org/wiki/File:Artificial_Intelligence_%26_AI_%26_Machine_Learning_-_30212411048.jpg）

你可能没有意识到，人工智能已经广泛应用于我们生活的许多方面。个人助手，如亚马逊的Alexa、iPhone的Siri、微软的Cortana和Google Assistant，都依赖人工智能来理解你所说的话，并按照指令执行任务。

Spotify和Netflix等在线娱乐服务也依赖人工智能来推测你可能喜欢什么，并推荐歌曲和电影。谷歌、Facebook、亚马逊和eBay等其他服务则分析你的在线活动，以投放定向广告。我妻子有一次在白天工作时搜索了*Arduino开发板*，晚上回家后，无论她访问哪个网站，Arduino开发板的广告都会不断弹出！

你是否在手机上使用过SwiftKey程序，或在电脑上使用过Grammarly？它们也是人工智能。

人工智能也已应用于医疗保健、制造业、无人驾驶汽车、金融、农业等领域。在最近的一项研究中，谷歌健康和伦敦帝国理工学院的研究人员开发了一种算法，其表现优于六名人类

## 1.2 人工智能的历史

人工智能可以追溯到20世纪40年代，即第二次世界大战期间。当时，英国数学家和计算机科学家艾伦·图灵在英国布莱切利公园开发了一种名为*炸弹机*的密码破译机器，用于破译德国恩尼格玛密码机加密的信息（见图1.2）。好莱坞电影《模仿游戏》（2014年）生动地再现了这段历史。图灵的工作帮助盟军击败了纳粹，据估计，这使战争缩短了两年多，挽救了超过1400万人的生命。

![](img/0af3630b4fb74ae50fd5239700832216_38_0.png)

1950年10月，图灵在曼彻斯特大学工作期间，在《*Mind*》（牛津大学出版社）期刊上发表了一篇题为“计算机器与智能”的论文。在这篇论文中，他提出了一个后来被称为著名的图灵测试的实验。图灵测试通常被描述为一个名为*模仿游戏*的三人游戏，如图1.3所示，其中玩家C（审问者）试图确定玩家A和B中哪个是计算机，哪个是人类。审问者仅限于使用对书面问题的回答来进行判断。此后，图灵测试一直被用来测试机器的智能是否等同于人类。迄今为止，还没有计算机通过图灵测试。

![](img/0af3630b4fb74ae50fd5239700832216_39_0.png)

人工智能作为一门研究学科，于1956年在达特茅斯学院的一次研讨会上确立，该研讨会由该学院年轻的数学助理教授约翰·麦卡锡组织（http://raysolomonoff.com/dartmouth/）。研讨会持续了大约六到八周，本质上是一次延长的头脑风暴会议。大约有11位数学家参加，如马文·明斯基、艾伦·纽厄尔、亚瑟·塞缪尔和赫伯特·西蒙。他们被广泛认为是人工智能的奠基人。约翰·麦卡锡为这个新的研究领域选择了*人工智能*这个术语。

人工智能的历史可以分为三个阶段，如图1.4所示。

- **20世纪50年代至70年代，神经网络（NNs）：** 在此期间，神经网络，也称为*人工神经网络*（ANNs），是基于人脑开发的，模拟人类的生物神经网络。一个神经网络通常有三层：输入层、隐藏层和输出层。要使用神经网络，你需要用大量给定数据对其进行训练。训练完成后，神经网络就可以用于预测未见过数据的结果。神经网络在此期间吸引了大量关注。20世纪70年代后，当神经网络未能兑现其承诺时，被称为*人工智能炒作*，资金和研究活动大幅削减。这被称为*人工智能寒冬*。
- **20世纪80年代至2010年代，机器学习（ML）：** 这是机器学习蓬勃发展的时期。机器学习是人工智能的一个子集，由一组可以自动分析数据的数学算法组成。经典机器学习可以分为监督学习和无监督学习。监督学习的例子包括语音识别和图像识别。无监督学习的例子包括客户细分、缺陷检测和欺诈检测。经典的机器学习算法有支持向量机（SVM）、K均值聚类、决策树、朴素贝叶斯等。
- **2010年代至今，深度学习（DL）：** 这是深度学习（DL）发展的时期。深度学习是一种特殊类型的神经网络，具有多于一层的隐藏层。这只有在计算能力（特别是图形处理单元（GPU））增加和算法改进的情况下才成为可能。深度学习是机器学习的一个子集。迄今为止，深度学习在大型数据集上的表现优于许多其他算法。但是深度学习是炒作还是现实？这还有待观察。

![](img/0af3630b4fb74ae50fd5239700832216_40_0.png)

**图1.4：** 英伟达网站上的人工智能历史
（来源：https://developer.nvidia.com/deep-learning）

人工智能经常与数据科学、大数据和数据挖掘混淆。图1.5展示了人工智能、机器学习、深度学习、数据科学和数学之间的关系。数学和数据科学都与人工智能相关，但不同于人工智能。数据科学主要关注数据，包括大数据和数据挖掘。数据科学在处理数据时可以使用机器学习和深度学习。

## 第一部分 ■ 引言

![](img/0af3630b4fb74ae50fd5239700832216_41_0.png)

**图1.5：** 人工智能、机器学习、深度学习、数据科学和数学之间的关系

图1.6展示了一个有趣的网站，解释了数据科学的生命周期。它包括业务理解、数据挖掘、数据清洗、数据探索、特征工程、预测建模和数据可视化。

![](img/0af3630b4fb74ae50fd5239700832216_41_1.png)

**图1.6：** 数据科学的生命周期
（来源：http://sudeep.co/data-science/Understanding-the-Data-Science-Lifecycle/）

总结如下：

- 人工智能意味着使机器能够做智能的事情来模仿人类。人工智能的两个重要方面是机器学习和深度学习。
- 机器学习是人工智能的一个子集，由可以自动化数据分析的算法组成。
- 深度学习是机器学习的一个子集。它是一个具有多于一个隐藏层的神经网络。

## 1.3 人工智能炒作与人工智能寒冬

与许多其他技术一样，人工智能也存在炒作，如图1.7所示。一个人工智能炒作可以分为几个阶段。第一阶段（20世纪50年代至70年代）称为技术触发期，人工智能发展迅速，资金、研究活动、热情、乐观情绪和高期望不断增加。第二阶段（20世纪70年代），人工智能达到顶峰，称为期望膨胀的顶峰。顶峰之后，在第三阶段（20世纪70年代至80年代），当人工智能未能兑现其承诺时，人工智能跌入谷底，称为幻灭的低谷。这就是人工智能寒冬发生的节点。低谷之后，人工智能缓慢复苏；这是第四阶段（20世纪80年代至今），即我们现在所处的阶段，称为启蒙的斜坡。最后，人工智能将达到第五阶段，即生产力的平台期，届时人工智能发展将变得更加稳定。

![](img/0af3630b4fb74ae50fd5239700832216_42_0.png)

**图1.7：** 技术炒作周期
（来源：https://en.wikipedia.org/wiki/Hype_cycle）

## 第一部分 ■ 引言

*人工智能寒冬*指的是公众对人工智能的兴趣和研究活动显著减少的一段时期。历史上曾出现过两次人工智能寒冬，一次在20世纪70年代末，一次在20世纪80年代末。

从20世纪50年代到70年代，人工神经网络吸引了大量关注。但自20世纪60年代末以来，经历了许多失望和批评后，资金和研究活动显著减少；这是第一次人工智能寒冬。一个著名的案例是1966年机器翻译的失败。在花费2000万美元资助一个研究项目后，国家研究委员会（NRC）得出结论，机器翻译比人工翻译更昂贵、更不准确、更慢，因此NRC终止了所有支持。许多人的职业生涯被毁，研究也随之终止。

1973年，英国议会委托詹姆斯·莱特希尔教授评估英国人工智能研究的状况。他的报告，即著名的莱特希尔报告，批评了人工智能的彻底失败，并得出结论：人工智能所做的任何事情在其他科学领域也能做到。报告还指出，人工智能许多最成功的算法无法应用于现实世界的问题。该报告在1973年BBC系列节目《争议》中播出的一场辩论中受到质疑，辩论双方是莱特希尔与唐纳德·米基、约翰·麦卡锡和理查德·格雷戈里的团队。莱特希尔报告实际上导致了20世纪70年代英国人工智能研究的解散。

20世纪80年代，一种名为*专家系统*的人工智能程序形式在全球流行起来。第一个商业专家系统是在卡内基梅隆大学为数字设备公司开发的。它取得了巨大成功，为公司节省了数百万美元。世界各地的公司开始开发和部署自己的专家系统。然而，到20世纪90年代初，大多数商业专家系统公司都失败了。

另一个例子是第五代计算机项目。1981年，日本通商产业省投资8.5亿美元用于第五代计算机项目，旨在制造能够进行对话、翻译语言、解释图像和像人类一样推理的机器。到1991年，该项目被终止，因为1981年设定的目标未能实现。这是一个期望远高于人工智能项目实际能力的经典例子。

在撰写本书时，即2020年，深度学习正在快速发展，吸引了大量活动和资金，每天都令人兴奋的发展。深度学习是炒作吗？深度学习何时达到顶峰，是否会出现深度学习寒冬？这些都是价值数十亿美元的问题。

## 1.4 人工智能的类型

根据许多资料，人工智能可以分为三类。

- **狭义人工智能**，也称为*弱人工智能*或*人工狭义智能*（ANI），指的是用于解决特定问题的人工智能。我们今天几乎所有的AI应用都属于狭义人工智能。例如，图像分类、目标检测、语音识别（如亚马逊的Alexa、苹果的Siri、微软的Cortana和谷歌助手）、翻译、自然语言处理、天气预报、定向广告、销售预测、电子邮件垃圾邮件检测、欺诈检测、人脸识别和计算机视觉都属于狭义人工智能。
- **通用人工智能**，也称为*强人工智能*或*人工通用智能*（AGI），指的是用于解决通用问题的人工智能。它更像人类，能够学习、思考、发明并解决更复杂的问题。奇点，也称为*技术奇点*，是指人工智能超越人类智能的时刻，如图1.8所示。根据美国作家、发明家和未来学家雷·库兹韦尔的说法，人工智能将在2029年通过图灵测试，并在2045年达到奇点。狭义人工智能是我们目前所实现的，而通用人工智能是我们对未来的期望。
- **超级人工智能**，也称为*超级智能*，指的是奇点之后的人工智能。没有人知道超级人工智能会发生什么。一种愿景是通过脑芯片接口实现人机融合。2020年8月，美国最著名的创新企业家埃隆·马斯克已经展示了一只大脑中植入芯片的猪。虽然有些人对人工智能的未来更加悲观，但另一些人则更加乐观。我们无法预测未来，但我们可以为之做好准备。

![](img/0af3630b4fb74ae50fd5239700832216_44_0.png)

有关人工智能类型的更多详情，请参阅以下资源：
https://azure.microsoft.com/en-gb/overview/what-is-artificial-intelligence/
https://www.ubs.com/microsites/artificial-intelligence/en/new-dawn.html
https://doi.org/10.1016/B978-0-12-817024-3.00008-8

本书将主要涵盖人工智能的机器学习和深度学习方面，这些属于狭义人工智能或弱人工智能。

## 1.5 边缘人工智能与云端人工智能

人工智能应用可以在大型远程服务器上运行，称为*云端人工智能*，也可以在本地机器上运行，称为*边缘人工智能*。云端人工智能的优点是您无需购买昂贵的硬件；您可以上传大型训练数据集，并充分利用云提供的强大计算能力。缺点是可能需要更多带宽，并且延迟更高，存在安全问题。三大云端人工智能服务提供商如下：

**亚马逊AWS机器学习** AWS拥有最大的市场份额和最长的历史，并提供比其他任何人都多的云服务。但它也是最贵的。
https://aws.amazon.com/machine-learning/

**微软Azure** Azure拥有第二大的市场份额，也提供许多服务。Azure可以轻松与Windows和许多其他软件应用程序（如.NET）集成。
https://azure.microsoft.com/

**谷歌云平台** 谷歌相对较新，服务和功能比AWS和Azure少。但谷歌云平台具有吸引人的、“对客户友好”的定价，并且正在迅速扩张。
https://cloud.google.com/

其他云端人工智能服务提供商包括：

- **IBM云：** https://www.ibm.com/cloud
- **阿里云：** https://www.alibabacloud.com/
- **百度云：** https://cloud.baidu.com/

图1.9是一个有趣的网站，比较了AWS、Azure和谷歌云，并展示了云平台的魔力象限。

![](img/0af3630b4fb74ae50fd5239700832216_46_0.png)

边缘人工智能的优点是低延迟、无需互联网连接即可工作、实时且安全。边缘人工智能的缺点是您需要购买自己的硬件，并且计算能力有限。边缘设备可能受到功耗限制，因为它们通常由电池供电。以下是最受欢迎的边缘人工智能设备：

- **基于微控制器的人工智能**：https://www.arduino.cc/en/Guide/NANO33BLESense
- **基于树莓派的人工智能**：https://magpi.raspberrypi.org/articles/learn-artificial-intelligence-with-raspberry-pi
- **谷歌Edge TPU张量处理单元**：https://cloud.google.com/edge-tpu
- **英伟达Jetson基于GPU的人工智能**：https://developer.nvidia.com/embedded-computing
- **英特尔和赛灵思基于...的人工智能**：https://www.intel.co.uk/content/www/uk/en/products/docs/storage/programmable/applications/machine-learning.html 和 https://www.xilinx.com/applications/industrial/analytics-machine-learning.html
- **BeagleBone AI**：https://beagleboard.org/ai
- **96Boards AI**：https://www.96boards.ai/
- **百度Edgeboard**：https://ai.baidu.com/tech/hardware/deepkit

您将在第12章了解更多关于边缘人工智能和云端人工智能的细节。

## 1.6 人工智能的关键时刻

自从艾伦·图灵提出著名的图灵测试或模仿游戏以来，人工智能发展经历了几个关键时刻。以下是它们的列表：

- 艾伦·图灵提出模仿游戏（1950年）。
- 达特茅斯举办人工智能研讨会（1956年）。
- 弗兰克·罗森布拉特制造了感知机（1957年）。
- 第一次人工智能寒冬（1970年代）。
- 第二次人工智能寒冬（1987年）。
- IBM的深蓝击败卡斯帕罗夫（1997年）。
- 杰弗里·辛顿释放了深度学习网络（2012年）。
- AlphaGo击败了人类围棋冠军（2016年）。
- OpenAI发布了GPT-3（2020年）。
- AlphaFold预测了蛋白质折叠（2020年）。

如上所列，1997年，IBM深蓝计算机在六局惊心动魄的比赛中击败了世界国际象棋冠军加里·卡斯帕罗夫。比赛持续了几天，IBM赢了两局，加里·卡斯帕罗夫赢了一局，三局平局。这场比赛在全球范围内获得了大量媒体报道。尽管被贴上“人工智能”的标签，IBM深蓝实际上是通过“暴力计算”来下棋的，即计算所有可能的走法。深蓝每秒能评估2亿个位置，是第一个也是最快的面对世界国际象棋冠军的计算机（https://www.ibm.com/ibm/history/ibm100/us/en/icons/deepblue/）。

2011年1月，IBM沃森与肯·詹宁斯和布拉德·拉特竞争，他们是美国热门节目《危险边缘》中最成功的参赛者之一。练习赛和两场正式比赛于2011年1月13日至15日进行。最终，IBM沃森赢得了100万美元的一等奖，詹宁斯获得了30万美元的第二名，拉特获得了20万美元的第三名。IBM将50%的奖金捐给了世界宣明会慈善机构，50%捐给了世界社区网格慈善机构（https://en.wikipedia.org/wiki/Watson_(computer)）。

2012年9月，由亚历克斯·克里热夫斯基、伊利亚·苏茨克维和杰弗里·辛顿开发的名为AlexNet的卷积神经网络（CNN）赢得了ImageNet大规模视觉识别挑战赛。这激发了全球对深度学习的研究兴趣，至今仍然强劲。AlexNet论文已被引用超过7万次。

2016年3月，谷歌DeepMind的AlphaGo与韩国世界围棋冠军李世石对弈。李世石赢得了18个世界冠军头衔，被广泛认为是当时最伟大的棋手。AlphaGo在韩国首尔以令人信服的4-1击败了李世石。比赛进行了直播，全球超过2亿人观看了比赛。这一人工智能成就的里程碑比其预测提前了十年。

围棋是一种流行的棋盘游戏，起源于3000多年前的中国（见图1.10）。在围棋游戏中，两名玩家轮流在棋盘上放置棋子，一名玩家使用黑子，另一名玩家使用白子。持黑子的玩家总是先开始游戏。游戏的目标是包围并吃掉对手的棋子，并尽可能多地占领领土。领土较大的玩家获胜。

![](img/0af3630b4fb74ae50fd5239700832216_48_0.png)

**图1.10：** 传统围棋棋盘游戏
（来源：https://en.wikipedia.org/wiki/Go_(game)）

## 第一部分 ■ 引言

围棋棋盘有19×19个交叉点，每个交叉点可以放置黑子或白子。这产生了2^261（约10的170次方）种可能性。与国际象棋仅10的40次方种可能性相比，这极其复杂。即使使用世界上最快的计算机（日本富岳的富士通），计算所有可能性也需要超过100亿年。而宇宙的年龄才138亿年！显然，你无法通过蛮力来教会机器下围棋。

谷歌DeepMind的AlphaGo通过结合统计分析和深度学习来下围棋。计算在1,920个中央处理器（CPU）、280个图形处理器（GPU）以及可能的谷歌张量处理单元（TPU）上进行。这需要大量的计算能力（https://www.deepmind.com/research/case-studies/alphago-the-story-so-far）！

2020年6月，OpenAI的GPT-3引起了全世界的关注。OpenAI是一家由埃隆·马斯克联合创立的研究机构，他同时也是著名电动汽车公司特斯拉的创始人。GPT-3代表生成式预训练Transformer 3，是一种语言预测模型，属于深度学习神经网络的一种形式。GPT-3通过爬取互联网收集的海量文本信息进行训练，包括维基百科的文本。GPT-3拥有96层和多达1750亿个参数；它是迄今为止最大的语言模型。据谷歌称，训练1000个参数大约需要1美元。这意味着训练GPT-3可能需要数千万美元。一旦训练完成，GPT-3可以完成许多令人惊叹的事情，例如生成新文本、撰写文章、创作诗歌、回答问题、翻译语言，甚至创建计算机代码。这被誉为人工智能研究中最伟大的突破之一，并展示了一些令人震惊的潜在应用。OpenAI在线向选定的开发者提供了GPT-3应用程序编程接口（API）（https://gpt3examples.com/），此后涌现了许多诗歌、散文、新闻、报告和小说的例子。2020年9月，OpenAI将GPT-3语言模型独家授权给微软（https://openai.com/blog/openai-api/）。2021年1月，OpenAI发布了DALL-E和CLIP，这是两个基于GPT-3的令人印象深刻的神经网络模型。DALL-E能够根据文本生成令人惊叹的高质量图像（https://openai.com/blog/dall-e/），而CLIP可以将文本与图像联系起来（https://openai.com/blog/clip/）。

2020年11月，谷歌的DeepMind凭借其AlphaFold人工智能系统在蛋白质折叠问题上取得了突破。众所周知，蛋白质是由氨基酸链组成的大型复杂分子，对我们的生命至关重要。蛋白质的功能在很大程度上取决于其独特的3D结构以及蛋白质将折叠成何种形状。这些复杂的氨基酸链具有海量的可能性，然而在现实中，蛋白质只会折叠成非常特定的形状。这半个世纪以来一直是生物学领域的一个重大挑战。目前已知约有1.8亿种蛋白质，但只有约17万种蛋白质结构被绘制出来。AlphaFold成功预测了SARS-CoV病毒的两种蛋白质结构，这些结构在几个月后分别被研究人员鉴定出来。这一突破可能极大地加速理解蛋白质工作原理和开发疾病治疗方法的进程（https://deepmind.com/research/case-studies/alphafold）。

2021年1月，谷歌宣布开发了一种名为Switch Transformer的新语言模型，它包含1.6万亿个参数。在相同的计算资源下，它提供了高达7倍的预训练速度提升。这些改进扩展到多语言环境，涵盖101种语言。更多详情，请参阅以下内容：

https://arxiv.org/pdf/2101.03961v1.pdf
https://github.com/labmlai/annotated_deep_learning_paper_implementations

2021年6月，北京人工智能研究院（BAAI）发布了一个新的自然语言处理（NLP）模型——悟道2.0，它使用1.75万亿个参数进行训练，是迄今为止最大的模型。该模型是在来自多个组织的100多位科学家的帮助下开发的。更多详情，请参阅以下内容：

https://gpt3demo.com/apps/wu-dao-20

## 1.7 人工智能现状

过去几十年来，人工智能的发展一直在加速。了解当前状况的最佳途径之一是阅读年度人工智能研发报告，例如以下报告：

- 斯坦福人工智能指数报告：https://aiindex.stanford.edu/report/
- 剑桥人工智能现状报告：https://www.stateof.ai/

这些年度报告展示了人工智能投资和发展的现实情况，并预测了未来一年的趋势。由内森·贝纳奇和伊恩·霍加斯撰写的《人工智能现状报告》分为五个主要部分：研究、人才、行业、政策和预测。

根据2020年《人工智能现状》报告，过去一年，新的自然语言处理公司筹集了超过1亿美元。自动驾驶公司在2019年行驶了数百万英里。包括葛兰素史克、默克和诺华在内的大型制药公司以及初创公司都已采用机器学习进行药物发现。许多大学已开设人工智能学位。谷歌在2019年10月宣称实现了量子霸权，并于2020年3月宣布了TensorFlow Quantum，这是一个用于量子机器学习的开源库。

在研究方面，只有15%的人工智能论文公开了其代码。一些组织，如OpenAI和DeepMind，从不公开其代码。最受欢迎的人工智能研究课题是计算机视觉和自然语言处理。计算机视觉包括语义分割、图像分类、目标检测、图像生成和姿态估计。自然语言处理包括机器翻译、语言建模、问答、情感分析和文本分类。谷歌的TensorFlow是最受欢迎的人工智能平台，但Facebook的PyTorch正在迎头赶上。训练数十亿模型参数需要数百万美元，但更大的模型比更小的模型需要更少的数据就能达到相同的性能。新一代的Transformer语言模型，如GPT-3、T5和BART，正在解锁新的应用，例如将C++代码翻译成Java或将Python翻译成C++，甚至调试代码。自2017年以来，人工智能在生物学领域的出版物每年增长超过50%。2019年和2020年发表的人工智能论文占自2000年以来所有人工智能出版物的25%。图神经网络（GNN）是一种新兴的深度学习神经网络，旨在处理3D数据，例如分子结构。这增强了化学性质的预测，并有助于新药的发现。通过分析超过400万人的症状，人工智能可以在公共卫生界之前检测到新的疾病症状，并且可以在没有检测的情况下为诊断提供信息。在计算机视觉领域，EfficientDet-D7在目标检测方面达到了最先进水平，其模型参数比同类最佳模型少多达9倍，并且在GPU上的运行速度比其他目标检测器快多达4倍，在CPU上快多达11倍。

在人才方面，越来越多的人工智能教授离开美国大学，加入谷歌、DeepMind、亚马逊和微软等科技公司。这导致了美国69所大学研究生创业活动的减少。美国人工智能博士项目的外国毕业生最有可能进入大公司，而美国公民则更有可能进入初创公司或学术界。埃因霍温理工大学（TUE）已承诺投入1亿欧元创建一个新的人工智能研究所，阿布扎比则开设了“世界上第一所人工智能大学”。在人工智能就业市场，由于COVID-19大流行，2020年发布的职位数量有所下降。但总体需求仍然超过人工智能人才的供应。根据Indeed.com的美国数据，人工智能相关职位的职位发布数量几乎是职位浏览数量的三倍。从2016年底到2018年底，职位发布的增长速度是职位浏览速度的12倍。

在行业方面，主要制药公司已采用人工智能进行药物发现，基于人工智能的药物发现初创公司已筹集了数百万美元。自2019年7月以来，主要自动驾驶公司已筹集了近70亿美元的投资。英国的Graphcore发布了其Mk2智能处理单元（IPU）处理器。与与传统CPU和GPU相比，Mk2 IPU采用7纳米工艺，在800平方毫米的芯片上集成了约600亿个晶体管——这是有史以来最复杂的处理器。IPU在图像分类任务上的训练速度比NVIDIA的GPU快16倍，而成本却低12倍。对企业而言，人工智能持续推动销售与市场营销的收入增长，同时降低供应链管理和制造环节的成本。

对于政策制定者来说，人工智能的伦理问题已成为主流议题。人脸识别技术在全球范围内广泛应用，但至今仍是争议最大的人工智能技术。已发生多起因滥用人脸识别导致错误逮捕的高调案例。监管人工智能应用的压力持续增大。两大领先的人工智能会议NeurIPS和ICLR均已提出新的伦理准则。人工智能也助长了民族主义情绪，许多政府正日益加强对人工智能企业收购案的审查。

展望未来，构建更大规模语言模型的竞赛将在来年持续，首个拥有10万亿参数的模型即将问世。军事人工智能领域的投资将不断增加，一批国防领域的人工智能初创企业将共同筹集1亿美元。一家领先的人工智能药物研发初创企业估值将突破10亿美元。谷歌DeepMind将在结构生物学和药物研发领域取得超越AlphaFold的重大突破。Facebook将在增强现实与虚拟现实领域，借助3D计算机视觉技术实现重大突破。最后，NVIDIA将*无法*完成对Arm的收购。

## 1.8 人工智能资源

如果您想了解更多人工智能的技术细节，或仅想跟进最新的创新与发现，以下是一些优质资源：

**谷歌**

https://ai.googleblog.com/

https://research.google/pubs/?area=algorithms-and-theory&team=brain&team=ai-fundamentals-applications

**DeepMind**

https://deepmind.com/blog?filters=%7B%22category%22:%5B%22Research%22%5D%7D

https://deepmind.com/research?filters=%7B%22collection%22:%5B%22Publications%22%5D%7D

**Facebook AI**

https://ai.facebook.com/results/?q&content_types[0]=publication&sort_by=most_recent&view=list&page=1
https://ai.facebook.com/blog/

**微软**

https://www.microsoft.com/en-us/research/research-area/artificial-intelligence/?facet%5Btax%5B%5D=msr-research-area%5D%5B0%5D=13556&sort_by=most-recent

**麻省理工学院**

https://news.mit.edu/topic/artificial-intelligence2
https://www.technologyreview.com/topic/artificial-intelligence/

**斯坦福大学**

http://ai.stanford.edu/blog/

**加州大学伯克利分校**

https://bair.berkeley.edu/blog/

**领先的人工智能会议**

- NeurIPS: https://papers.nips.cc/
- RecSys: https://recsys.acm.org/recsys20/accepted-contributions/
- KDD: https://www.kdd.org/kdd2020/accepted-papers
- ICLR: https://iclr.cc/virtual_2020/papers.html?filter=keywords

**arXiv最新动态**

https://arxiv.org/search/advanced

**Paper with Code的“前沿技术”页面**

这是我最喜欢的网络资源之一。在Paper with Code上，您可以浏览人工智能在多个不同应用领域的前沿技术，例如计算机视觉、自然语言处理、医疗、语音、时间序列、音频等等。如图1.11所示，该平台拥有3,711个基准测试；1,942个任务；3,234个数据集；以及39,567篇附带代码的论文。

**Towards Data Science与Medium**

这是我另一个最喜欢的网络资源。Towards Data Science是Medium上一个专注于分享概念、想法和代码的出版物。Towards Data Science Inc.是在加拿大注册的公司。通过Medium，它为成千上万的人提供了一个交流思想、拓展数据科学理解的平台。每月可免费阅读有限数量的文章，但如需无限制访问，则需注册并付费。更多详情，请访问以下资源：

https://towardsdatascience.com/

https://medium.com/

![](img/0af3630b4fb74ae50fd5239700832216_54_0.png)

**图1.11：** Paper with Code的“前沿技术”页面
（来源：https://paperswithcode.com/sota）

## 1.9 总结

本章对人工智能进行了鸟瞰式概述。人工智能是一门旨在让机器执行智能任务的科学技术研究领域，类似于人类和动物所展现的自然智能。

人工智能可追溯至20世纪40至50年代，当时英国数学家艾伦·图灵提出了著名的图灵测试，也称为*模仿游戏*。作为一门研究学科，人工智能于1956年在达特茅斯学院的一次研讨会上正式确立。

人工智能的发展在历史上大致可分为三个时期：1950–1980年，专注于神经网络，或称人工神经网络；1980–2010年，专注于机器学习；2010年至今，专注于深度学习。深度学习是当前人工智能领域最热门的研究课题，其中GPU被广泛使用。

人工智能寒冬是指研究资金和活动急剧减少的时期。迄今为止，已出现两次人工智能寒冬，分别在20世纪70年代和80年代。人工智能炒作是指人工智能未能实现其承诺的情况。

人工智能大致可分为三种类型：弱人工智能、强人工智能和超级人工智能。奇点是指人工智能超越人类智能的临界点。人工智能也可分为边缘人工智能和云端人工智能。

## 1.10 章节复习题

- Q1.1. 什么是人工智能？请列举几个您日常生活中的人工智能应用示例。
- Q1.2. 什么是图灵测试？什么是模仿游戏？
- Q1.3. 请结合合适的图表，解释历史上人工智能发展的三个阶段。
- Q1.4. 解释神经网络、机器学习和深度学习之间的区别。
- Q1.5. 什么是人工智能炒作？请用图表解释人工智能炒作的不同阶段。什么是人工智能寒冬？
- Q1.6. 人工智能有哪三种类型？什么是奇点？
- Q1.7. 边缘人工智能和云端人工智能有什么区别？
- Q1.8. 搜索互联网，列出您自己心目中人工智能历史上的十大关键时刻。
- Q1.9. 搜索互联网，列出您自己对“人工智能现状”的看法，并给出您对人工智能的预测。
- Q1.10. 您对人工智能的未来是乐观还是悲观？为什么？

# 第2章
## 人工智能开发工具

> "成功创造人工智能将是人类历史上最重大的事件。不幸的是，除非我们学会如何规避风险，否则它也可能是最后一次。"
> ——斯蒂芬·霍金（英国理论物理学家）

- 2.1 人工智能硬件工具
- 2.2 人工智能软件工具
- 2.3 Python简介
- 2.4 Python开发环境
- 2.5 人工智能数据集
- 2.6 Python人工智能框架
- 2.7 总结
- 2.8 章节复习题

## 2.1 人工智能硬件工具

正如一句古语所说：“工欲善其事，必先利其器。”如果您想开发人工智能应用，也需要一套工具。这包括硬件和软件。硬件主要指计算机。由于人工智能需要一定的处理能力，您将需要一台功能强大的笔记本电脑或台式机。

**标准计算机** 对于初学者来说，当前的标准计算机就足够了，通常包括一个主频为2 GHz的英特尔或AMD CPU、8 GB内存、500 GB硬盘，以及当前的Windows、Mac或Linux操作系统。成本通常在500美元左右。您可以轻松地在网上搜索“*畅销笔记本电脑*”或“*畅销台式机*”来找到您理想的计算机。

**配备GPU的计算机** 对于更高级的用户，如果您想训练更多数据或构建更复杂、更大的人工智能模型，您将需要一台更高级的计算机，即配备图形处理单元（GPU）的计算机。这通常包括一个8核CPU、32 GB内存、1 TB硬盘，以及最重要的——一块NVIDIA GeForce RTX 1080（或2080）系列8GB GPU。GPU最初是为视频游戏开发的，但由于其强大的并行处理能力，已越来越多地应用于机器学习和深度学习。GPU可以显著加速计算。我们将在第12章中进一步讨论GPU。一台预装GPU的计算机通常价格在3,000美元左右，但如果您自己组装，价格会便宜得多。

**配备FPGA的计算机** 现场可编程门阵列（FPGA）也越来越多地应用于人工智能领域。Altera和Xilinx是两家最知名的FPGA制造商。英特尔于2015年收购了Altera，此后开发了许多基于FPGA的人工智能应用。例如，2018年，英特尔使用其Arria 10 GX 1150 FPGA实现了每秒3,700帧的处理速度。一台配备英特尔Arria 10 GX FPGA的计算机很容易花费超过5,000美元。更多关于英特尔Arria FPGA的详情，请查看以下资源：

https://arxiv.org/ftp/arxiv/papers/1806/1806.11547.pdf
https://www.intel.co.uk/content/www/uk/en/products/programmable/fpga/arria-10.html

我们还将在第12章中进一步讨论FPGA。

**Graphcore的IPU** 除了GPU和FPGA，还有另一种新型的人工智能计算硬件：Graphcore的大规模并行智能处理单元（IPU）。Graphcore是一家年轻的英国公司，总部位于布里斯托尔，由Simon Knowles和Nigel Toon于2016年创立。2020年7月，Graphcore发布了其采用7纳米工艺的第二代处理器，该处理器在800平方毫米的芯片上集成了约600亿个晶体管，拥有1,472个计算核心和900 MB的本地内存。如第1章所述，IPU的运行速度比GPU快得多，而成本却低得多。更多详情，请访问此资源：

https://www.graphcore.ai/

我们还将在第12章中进一步讨论FPGA。

## 2.2 人工智能软件工具

软件工具主要取决于您选择的编程语言，例如C/C++、Java、C#、Python、Matlab、Ruby、R、Julia、Go等。
C和C++是最流行的软件编程语言。用C/C++编写的软件运行速度通常比用许多其他语言编写的软件快得多。

编程语言。许多人工智能库，例如用于计算机视觉的OpenCV (https://opencv.org/) 和用于目标检测的YOLO (https://pjreddie.com/darknet/yolo/)，都是用C/C++编写的。要在人工智能开发中使用C/C++，你可以使用以下库：

- Google TensorFlow (https://github.com/tensorflow/tensorflow)
- Caffe (https://github.com/intel/caffe)
- Microsoft Cognitive Toolkit (CNTK) (https://docs.microsoft.com/en-us/cognitive-toolkit/)
- MLPACK Library (https://www.mlpack.org/)
- SHARK Library (https://github.com/Shark-ML/Shark)
- OpenNN (https://www.opennn.net/)

Java是另一种流行的语言。安卓手机上的所有应用程序都是用Java编写的。要在人工智能开发中使用Java，你可以使用以下库：

- Weka (https://www.cs.waikato.ac.nz/ml/weka/)
- Deeplearning4j (https://deeplearning4j.org/)

C#在开发Windows桌面图形用户界面（GUI）程序方面很受欢迎。使用C#，你可以使用以下库：

- Emgu CV (http://www.emgu.com/wiki/index.php/Main_Page)
- ML.NET (https://dotnet.microsoft.com/apps/machinelearning-ai/ml-dotnet)

Python可能是当今使用最广泛的编程语言。与C/C++和Java等编译型语言不同，Python是一种解释型编程语言。这意味着你不需要编译Python代码就可以运行它。Python代码是逐行执行的。因此，即使Python代码中存在错误，它也会执行错误之前的行，并仅在错误发生的位置停止。

要在人工智能开发中使用Python，你可以使用许多库，例如Numpy、Pandas、Matplotlib和NLTK。你也可以使用许多开源框架，例如以下：

- Scikit-Learn (https://scikit-learn.org/stable/)
- Keras (https://keras.io/)
- Google TensorFlow (https://github.com/tensorflow/tensorflow)
- Facebook's PyTorch (https://pytorch.org/)
- Caffe2 (https://caffe2.ai/)
- Baidu's Paddle (https://github.com/PaddlePaddle/Paddle)

## 第一部分 ■ 简介

MATLAB在学生中很受欢迎，因为许多大学/学院都选择了站点许可证。这意味着学生和教职员工可以免费使用。它最好的功能之一是其工作区，允许用户查看内容并跟踪使用的变量。MATLAB是一个非常棒的学习工具，并为人工智能开发提供了许多工具箱。

- Statistics and Machine Learning Toolbox (https://uk.mathworks.com/products/statistics.html)
- Deep Learning Toolbox (https://uk.mathworks.com/products/deep-learning.html)
- Reinforcement Learning Toolbox (https://uk.mathworks.com/products/reinforcement-learning.html)
- Predictive Maintenance Toolbox (https://uk.mathworks.com/products/predictive-maintenance.html)
- Text Analytics Toolbox (https://uk.mathworks.com/products/text-analytics.html)

MATLAB Online允许你通过网络浏览器使用MATLAB。这对于在线教学和远程学习非常出色。

https://matlab.mathworks.com/

MATLAB还为在人工智能开发中使用GPU和FPGA提供支持。查看这篇关于如何仅用11行MATLAB代码执行图像分类的有趣文章：

https://blogs.mathworks.com/pick/2017/03/03/deep-learning-in-11-lines-of-matlab-code/

R编程语言相对较新，广泛用于统计分析和图形。R是免费软件，由R统计计算基金会支持。它包括用于机器学习、线性回归、时间序列和统计推断的算法。更多详情，请访问此网站：

https://www.r-project.org/

Julia编程语言也相对较新，专为高级、高性能、动态编程而设计。Julia非常适合数值分析和计算科学。更多详情，请访问此网站：

https://julialang.org/

Go编程语言由Robert Griesemer、Rob Pike和Ken Thompson于2007年在Google开发。它类似于C编程语言，旨在构建简单、可靠和高效的软件。Go编程语言的主要吸引力之一是你可以轻松地用它创建可执行文件。更多详情，请访问此网站：

https://golang.org/

图2.1展示了近年来各种编程语言的有趣趋势。传统上最常见的三种编程语言C/C++、C#和Java的使用率在下降，但仍然突出，而JavaScript和R保持停滞，Python则快速上升，开始超越C/C++、C#和Java。Julia和Go的使用率仍然相对较低。这个网络应用程序是使用Python和Streamlit (https://www.streamlit.io/) 开发的；我们将在本书后面向你展示如何开发此类应用程序。

![](img/0af3630b4fb74ae50fd5239700832216_60_0.png)

**图2.1：** 不同编程语言的流行趋势
（来源：https://share.streamlit.io/jcharis/streamlit-trend-app/main/app.py）

在本书中，我们将只关注Python，仅仅因为它是最流行的人工智能开发编程语言。

## 2.3 Python简介

Python由荷兰程序员Guido van Rossum于1980年代末在荷兰Centrum Wiskunde & Informatica (CWI) 开发。Python被创建为一种通用编程语言，并于1991年首次向公众发布。Van Rossum以1970年代著名的英国喜剧团体Monty Python的名字为Python命名。与MATLAB一样，Python易于使用，你不需要定义变量并担心变量的类型，Python可以自动确定最合适的变量类型。Python也是一种解释型高级编程语言。这与C/C++、Fortran和Java等其他编译型编程语言不同，后者要求你将源代码编译成二进制代码才能执行。使用Python和MATLAB，你的代码是逐行执行的。Python是机器学习和深度学习最流行的编程语言。

要使用Python，你必须首先在计算机上下载并安装Python。有两个主要版本，版本2和版本3。我们建议安装版本3。最新版本是3.9.7，但由于许多在线示例基于较旧版本，我们将在本书中使用Python 3.6.8。我们将依赖Windows操作系统。对于其他操作系统，如Mac和Unix/Linux，请相应调整。

对于Windows，默认安装程序`python-3.6.8.exe`是32位安装程序。除非你使用的是非常旧的计算机，否则你应该选择64位安装程序`python-3.6.8-amd64.exe`。值得注意的是，一些流行的人工智能框架，如tensorflow，只支持64位Python。

```
https://www.python.org/downloads/
https://www.python.org/ftp/python/3.6.8/python-3.6.8-amd64.exe
```

默认情况下，Python安装到你的个人账户目录中。如果你想将Python安装到标准的`C:\`或`C:\Program Files\`，你需要在双击安装程序后出现的第一个对话框中选择“自定义安装”。以下是全面的安装指南；如果在安装Python时遇到任何困难，请查看：

```
https://realpython.com/installing-python/
```

安装Python后，你可以使用Python的集成开发和学习环境（IDLE）来编辑、调试和运行Python代码。参见图2.2。接下来，你还需要下载并安装以下SciPy库：

- **Numpy**：用于处理N维数组数据
- **Pandas**：用于读取数据文件和分析数据
- **Matplotlib**：用于绘制数据
- **SciPy**：用于科学计算
- **iPython**：用于增强的交互式控制台
- **Jupyter**：用于基于网络的Python编辑器
- **SymPy**：用于符号数学
- **Nose**：用于更轻松的测试

更多详情，请参阅SciPy网站：

```
https://www.scipy.org/install.html
```

## 2.4 Python 开发环境

虽然 Python 自带 IDLE 编辑器，但许多开发者更倾向于使用第三方 Python 文本编辑器和集成开发环境（IDE），以引入更多功能。以下是一份简短的列表：

- **Notepad++** 是一款流行的文本编辑器，支持多种编程语言，包括 Python。我经常使用 Notepad++。
  https://notepad-plus-plus.org/downloads/
- **TextPad** 是另一款类似的文本编辑器。TextPad 和 Notepad++ 在 Windows 用户中很受欢迎。
  https://www.textpad.com/home
- **Sublime Text** 是一款通用文本编辑器，于 2007 年首次发布。它支持 44 种主要编程语言，包括 Python。它在 Mac 和 Linux 用户中是一款流行的文本编辑器。
  http://www.sublimetext.com/
- **Atom/Atom-IDE** 是一款相对较新的跨平台通用 IDE。Atom 具有语法高亮、自动补全和完全可定制界面等吸引人的特性。
  https://atom.io/
- **PyCharm** 是一款面向专业开发者的 Python IDE。它具有语法高亮、自动补全和实时代码验证等功能。
  https://www.jetbrains.com/pycharm/
- **Spyder** 是一款免费的跨平台 Python IDE，具有语法高亮和自动补全等功能。它还集成了许多库，如 Matplotlib、Numpy、IPython 和 Scipy。它有一个变量资源管理器，类似于 MATLAB 的工作区，允许你查看变量的详细信息。
  https://github.com/spyder-ide/spyder
- **Visual Studio Code**，也称为 VS Code，是微软开发的一款跨平台软件 IDE。不要与 Visual Studio 混淆，VS Code 体积小巧但功能齐全，并且该软件在 MIT 许可证下开源。
  https://code.visualstudio.com/
- **Jupyter** 是一款基于 Web 的 Python IDE，允许你从 Web 浏览器中编辑和运行 Python 代码。我发现 Jupyter 非常易于使用。许多人认为 Jupyter 是数据科学家的计算笔记本。要安装 Jupyter，只需在终端窗口中输入以下 `pip install` 命令：
  ```
  pip install jupyter
  ```
  要在 Web 浏览器中启动 Jupyter notebook，只需输入以下命令。这将启动一个网页（http://localhost:8888/），你可以从中创建、打开和运行 Jupyter notebook。
  ```
  Jupyter notebook
  ```
  Python 程序文件的扩展名是 `.py`，而 Jupyter notebook 的扩展名是 `.ipynb`。你可以通过安装以下两个库，使 `.ipynb` 文件在 Windows 中可双击打开（即可以通过双击打开）：
  ```
  pip install nbopen
  python -m nbopen.install_win
  ```
  有关 Jupyter 的更多详情，请访问此网站：
  https://jupyter.org/
- **Google Colaboratory**，也称为 Google Colab，是一款基于 Web 的 Python IDE，基于 Jupyter，允许你从 Web 浏览器中编辑和运行 Python 代码。这是我最喜欢的 Python 开发环境之一。你需要一个 Google 帐号才能登录使用它。一旦登录，你就拥有了所需的一切，可以开始用 Python 编程。你不必担心要安装哪个 Python 版本、要安装哪些 Python 库等等。我最喜欢的 Google Colab 特性之一是它支持 CPU、GPU 和 TPU 计算。因此，你可以免费在 GPU 和 TPU 上运行你的代码。
  https://colab.research.google.com/
- **Kaggle Notebook** 是另一款基于 Web 的 Python IDE，类似于 Google Colab。但 Kaggle 还提供了大量的数据集并举办了许多 AI 挑战赛，使得开发新算法和训练新模型变得更加容易。还有大量其他人的项目可供你复制和编辑，这是一个很好的学习场所。Kaggle 也提供 CPU 和 GPU 计算支持，因此它也是我的最爱之一。
  https://www.kaggle.com/
- **百度 AI Studio** 是一个基于 PaddlePaddle（百度自有的深度学习框架）的一站式在线开发平台。在 AI Studio，有数据集、竞赛、课程和许多可分享的项目。你也可以使用 Jupyter notebook 创建自己的在线项目，类似于 Colab 和 Kaggle。
  https://aistudio.baidu.com/aistudio/index?lang=en
  https://www.paddlepaddle.org.cn/

以下是一些更多的在线 Python/Jupyter 编辑器：

- **Deepnote** 是 Google Colab 的一个替代品，但具有一些有趣的功能，例如实时协作、长时间运行的任务不会中断，并且免费。
  https://beta.deepnote.com/
- **Binder** 和 **Gesis Notebooks** 也是流行的 Jupyter 在线笔记本。例如，在 Scikit-Learn 网站上，你可以使用 Binder Notebook 在线运行许多示例代码。
  https://notebooks.gesis.org/
  https://mybinder.org/
- **Paperspace Gradient** 是另一款 Jupyter 在线笔记本。与 Google Colab 替代品相比，它具有更快的内存、持久化的笔记本、更长的训练时间和更大的数据集。
  https://www.paperspace.com/console/gradient
- 当我们谈论 Python 开发环境时，我们不得不提到 **Anaconda**。许多初学者对此感到困惑，但 Anaconda 只是一个用于 Python 和 R 编程语言的科学计算平台。它还旨在简化包管理和部署。它是跨平台的，并附带了一组库，如 Matplotlib、Numpy、IPython 和 Scipy，以及一组编辑器/IDE，如 Spyder、Jupyter、VS Code 等。Anaconda 基本上是一个一站式商店；它拥有 Python 开发所需的一切。因此，在许多 Python 教程中，你首先会被要求安装 Anaconda。从 Anaconda 的图形用户界面（如图 2.3 所示），你可以启动所有需要的工具。然而，Anaconda 体积相当大，需要大量的磁盘空间。因此，对于本书来说，它是可选的。

**图 2.3：** Anaconda 用户界面
（来源：https://upload.wikimedia.org/wikipedia/commons/f/f4/Anaconda.Starting_page.png）

> Anaconda 声称是世界上最受欢迎的 Python 发行平台，全球拥有超过 2000 万用户。
https://www.anaconda.com/

我们还需要谈谈 Python 虚拟环境。如果你编写的是简单的 Python 程序，你不需要这个。但如果你编写更复杂的 Python 程序并需要使用第三方软件，你会发现不同的软件使用不同版本的 Python 库和包。例如，一些软件代码适用于 Google TensorFlow 版本 1，而其他代码适用于 Google TensorFlow 版本 2。很快你就会发现自己面临许多版本冲突。解决这个问题的方法是使用 Python 虚拟环境，你可以为每个项目创建一个隔离的 Python 环境，这样你的计算机就可以运行需要不同版本 Python 库的多个项目。你可以使用 Anaconda 和 Virtualenv 创建 Python 虚拟环境。与 Anaconda 相比，Virtualenv 体积小得多且更易于使用。有关如何安装和使用 Python 虚拟环境，请参见附录 D。有关 Virtualenv 的更多详情，请访问此网站：
https://virtualenv.pypa.io/en/latest/

在本书中，我们将主要使用 Python 的 IDLE，以及 Jupyter、Kaggle 和 Google Colab 的混合。

## 2.4 Python入门

本书并非关于Python编程的，这方面已有大量优秀著作。我们无意重复造轮子。但为了内容的完整性，我们将在此提供一个简短的Python入门介绍。

与学习任何其他编程语言一样，你总是从一个“Hello World”程序开始。“Hello World”程序只是向屏幕输出Hello World!。在计算机中，屏幕被称为标准输出。键盘被称为标准输入。学习一门新的编程语言总是从标准输入和标准输出开始，然后是变量、循环、if else语句、函数等等。

示例2.1展示了一个简单的Python“Hello World”程序，它向屏幕打印Hello World!。它只包含一行代码。要运行此代码，请启动Python IDLE（如图2.2（上）所示），从文件菜单中选择新建文件，将出现一个新的编辑器窗口（如图2.2（下）所示）。然后输入示例2.1所示的代码，并从编辑器的运行菜单中选择运行模块，或按F5键来运行代码。结果将显示在Python IDLE shell中。

```
#Example 2.1
print("Hello World!")
```

Python使用#进行单行注释，使用一对'''进行多行注释。示例2.2展示了一个例子。

```
#Example 2.2
'''
This is a multiple line
comments.
'''
print("Hello World")
```

print的一个很酷的特性是你可以将数学函数嵌入其中，修改下面的print语句，看看你会得到什么：

```
print("Hello World"*5)
```

Python支持多种类型的变量，类似于MATLAB。你不需要声明变量，不需要指定类型，可以直接使用它们。Python不要求在每条语句末尾使用;。示例2.3展示了一个例子。

### 示例 2.3：HELLO3.PY 程序

```
#Example 2.3
a = 5
b = 7
c = a + b
print("c = " , c)

d = 'x'
e = 'y'
print(d + e)

f = "Hello"
g = "World"
l = f + " " + g
print(l)
```

对于更复杂的结构，如循环、选择或函数，Python不像其他编程语言那样使用{和}或Begin和End来组合结构，而是使用:和缩进来区分不同的结构。这迫使用户编写具有正确缩进的代码。默认情况下，每个缩进级别有四个空格。示例2.4展示了一个简单的for循环；你可以看到:字符，并且可能推断出两个print语句处于不同的结构级别。第一个print语句在for循环内部，而第二个print语句在循环外部。

### 示例 2.4：LOOP.PY 程序

```
#Example 2.4
for i in range(5):
    print(i)
print("Finished")
```

示例2.5展示了一个嵌套for循环的例子；同样，三个print语句处于不同的结构级别。

### 示例 2.5：LOOP2.PY 程序

```
#Example 2.5
for i in range(5):
    for j in range(5):
        x = i * j
        print(x)
    print("Inner Loop Finished")
print("Outer Loop Finished")
```

示例2.6展示了一个while循环的例子，只要测试条件x < 5满足，它就会继续执行。

```
示例 2.6：LOOP3.PY 程序
#Example 2.6
x = 0
while x < 5:
    x = x + 1
    print(x)
print("Finished")
```

示例2.7展示了一个if else的例子，它将根据x的值执行不同的代码行。

```
示例 2.7：IFELSE.PY 程序
#Example 2.7
x = 60
if x >= 70:
    print("Excellent")
elif x >= 60:
    print("Good")
else:
    print("OK")
```

示例2.8展示了一个Python函数的例子，其中定义了一个函数add(x, y)，然后调用了该函数。函数以关键字def开头，有两个输入参数x和y。函数将x和y相加，将值传递给z，然后返回值z。

```
示例 2.8：FUNCS.PY 程序
#Example 2.8
def add(x, y):
    z = x + y
    return z
t = add(30, 20)
print(t)
```

示例2.9展示了一个Python示例，用于查找数组（也称为列表）中的最大值。它首先定义了一个名为maxarray(xs)的函数，该函数有一个名为xs的数组类型输入参数。该函数使用for循环和if语句来找出最大值。然后它创建一个数组并调用该函数。Python使用[和]来引用数组，并使用,来分隔数组的每个元素。

```
示例 2.9：ARRAY.PY 程序

#Example 2.9

def maxarray (xs):
    m = xs[0]
    for x in xs:
        if m < x:
            m = x
    return m

data = [0,1,2,3,4,5]
t = maxarray(data)
print(t)
```

```
练习 2.1

修改示例2.9中的Python程序，创建一个名为minarray(xs)的函数来找出数组的最小值。
```

```
练习 2.2

修改示例2.9中的Python程序，创建一个名为sortarray(xs)的函数来对数组进行升序排序。
```

示例2.10展示了如何从键盘读取文本。在print语句中，单引号(')和双引号(")是相同的。

```
示例 2.10：INPUT.PY 程序

#Example 2.10
print('What is your name? ')
x = input()
print('Hello ' + x + "!")
```

这是程序的输出：

```
What is your name?
Perry
Hello Perry!
```

示例2.11展示了如何从键盘读取文本，然后使用`int()`函数将其转换为整数，执行一些计算，并显示结果。你也可以使用`float()`将文本转换为浮点数（即带小数点的数字），并使用`str()`函数将数字转换为文本。在Python中，+、-、*和/分别表示加法、减法、乘法和除法。**表示平方。

```
#Example 2.11
print('Input a number: ')
x = input()
y = int(x)
y = y ** 2
print('The square of ' + str(x) + " is " + str(y))
```

这是程序的输出：

```
Input a number:
4
The square of 4 is 16
```

修改示例2.11中的Python程序，使其从键盘读取一个浮点数。你也可以使用`float()`将文本转换为浮点数（即带小数点的数字）。然后计算平方并将其显示在屏幕上。

基于示例2.10和2.11中的Python程序，编写一个Python程序，从键盘读取姓名、年龄和分数。年龄应作为整数读取，分数应作为浮点数读取。然后将它们显示在屏幕上。

示例2.12展示了如何从键盘读取一列数字。它首先将数字作为文本读入一个名为`s`的变量，然后使用`split()`函数将其分割成多个部分，最后使用`map`函数将每个部分映射为一个整数。

```
#Example 2.12
s = input("Input a list of numbers: ")
numbers = list(map(int, s.split()))
print(numbers)
```

这是程序的输出：

```
Input a list of numbers: 1 2 3 4
[1, 2, 3, 4]
```

Python有一个有用的数学库。示例2.13展示了该库的一些常用函数。你需要先使用`import math`导入该库，然后使用点表示法（如`math.pi`和`math.sqrt`）来调用函数。

```
#Example 2.13
import math

r =5
cir = 2 * math.pi * r
print('The circumference is ' + str(cir))

x = 5
y = math.sqrt(x)
print("The square root of " + str(x) +" is " + str(y))

x = 7
y = math.factorial(x)
print("The factorial of " + str(x) +" is " + str(y))

x = 16.4
y = math.floor(x)
print("The floor of " + str(x) +" is " + str(y))

x = 16.4
y = math.ceil(x)
print("The ceiling of " + str(x) +" is " + str(y))
```

这是程序的输出：

```
The circumference is 31.41592653589793
The square root of 5 is 2.23606797749979
The factorial of 7 is 5040
The floor of 16.4 is 16
The ceiling of 16.4 is 17
```

有关数学库的更多详细信息，请查看RealPython.com上的这个有趣教程：

https://realpython.com/python-math-module/

### 练习 2.5

基于示例2.10和2.13中的Python程序，编写一个Python程序，从键盘读取一列浮点数，然后使用`math.sin()`函数计算这些数字的正弦值，最后将结果显示在屏幕上。

绘图对于数据可视化非常重要。Python有一个强大的Matplotlib库，类似于MATLAB的plot函数。示例2.14展示了使用该库进行绘图的例子。它首先使用`import matplotlib.pyplot as plt`导入该库的`pyplot`函数。它还导入了另一个有用的库Numpy，该库对于处理数值数组很有帮助。然后它使用`range`函数创建一个包含100个数字的数组`x`，即`x = 0, 1, 2, 3 . . . 99`，使用`np.array()`将`x`转换为Numpy数组，将`x`缩放到0到2π之间，步长为0.01。Numpy也有一个π函数`np.pi`，类似于`math.pi`。然后，它使用`np.sin()`函数计算数组`x`的正弦值。注意这里没有使用`math.sin()`，因为它只适用于标量。最后，它使用`plt.plot()`函数绘制正弦曲线，并使用`plt.show()`函数显示绘图。

### 示例 2.14：PLOT.PY 程序

```
#Example 2.14
import matplotlib.pyplot as plt
import numpy as np

x = [i for i in range(100)]
x = np.array(x)
x = 2 * np.pi* x * 0.01
y = np.sin(x)
plt.plot(x,y)
plt.title('Sin Plot')
plt.xlabel('x')
plt.ylabel('Sin')
plt.show()
```

图2.4展示了示例2.14的输出，它绘制了范围[0, 2π]内的`sin()`函数。

示例2.15展示了另一个绘图示例。在这个例子中，使用了Numpy的`linspace`函数来创建一个值数组`x`，范围从-π到π，中间有50个数据点。然后计算值`x`的正弦和余弦值，并用不同的颜色和不同的标记绘制数据，还显示了图例。

## 示例 2.15：PLOT2.PY 程序

```python
#Example 2.15
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-np.pi, np.pi, 50)
y1 = np.sin(x)
y2 = np.cos(x)
plt.plot(x, y1, color = 'blue', marker = "s", label='Sin')
plt.plot(x, y2, color = 'red', marker = "o", label='Cos')
plt.legend()
plt.show()
```

图 2.5 展示了示例 2.15 的输出，该程序绘制了在 -π 到 π 范围内的 sin() 和 cos() 函数。

![图 2.5：示例 2.15 的输出](img/0af3630b4fb74ae50fd5239700832216_75_0.png)

## 练习 2.6

基于示例 2.14 和 2.15 中的 Python 程序，编写一个 Python 程序，在同一张图上使用不同颜色绘制不同的数学函数，例如 $y = 3x + 4$、$y = 2x^2 + 1$ 和 $y = x^3 + 9$，并显示图例。

有关 Matplotlib 库的更多详情，请访问以下网站：https://matplotlib.org/tutorials/introductory/pyplot.html

最后但同样重要的是数据文件的读写。在机器学习和深度学习中，最常用的数据文件格式是逗号分隔值（CSV）。CSV 文件只是纯文本，包含许多行数据，每行有固定数量的列，列之间用逗号分隔。CSV 文件可以轻松导入 Microsoft Excel 作为电子表格。

创建和读取 CSV 文件最简单的方法是使用 Pandas 库。示例 2.16 展示了如何创建一个 CSV 文件。它首先创建一个名为 `data` 的数组，包含两列值：`Name` 和 `Age`。然后，它从数组 `data` 创建一个名为 `df` 的数据框。最后，它显示数据框，并使用 `to_csv()` 函数将数据保存到名为 `test.csv` 的 CSV 文件中。数据框有一个额外的索引列（参见示例 2.16）；你可以使用 `index=False` 来避免在 CSV 文件中保存索引列。

## 示例 2.16：DATA.PY 程序

```python
#Example 2.16
import pandas as pd

data = {'Name':    ['Tony','Robert','John','Alice'],
        'Age':     [18,24,19,21],
        }

df = pd.DataFrame (data, columns = ['Name','Age'])

print (df)
df.to_csv('test.csv', index=False)
```

以下是程序的输出，显示了名为 `df` 的数据框的内容。请注意，有一个额外的索引列。

```
   Name  Age
0   Tony   18
1  Robert   24
2   John   19
3   Alice   21
```

这是 `test.csv` 文件的内容：

```
Name,Age
Tony,18
Robert,24
John,19
Alice,21
```

示例 2.17 展示了如何读取 CSV 文件。它使用 `read_csv()` 函数将名为 `test.csv` 的 CSV 文件读取到名为 `df` 的数据框中。

## 示例 2.17：DATA2.PY 程序

```python
#Example 2.17
import pandas
df = pandas.read_csv('test.csv')
print (df)
```

有关 CSV 文件的更多详情，请参阅 RealPython.com 上的这个有趣教程：

https://realpython.com/python-csv/

Excel 数据文件在 Windows 用户中很受欢迎。与 CSV 文件类似，Python Pandas 库也可以轻松读写 Excel 文件。但你需要通过在终端程序的命令行中输入 `pip install xlsxwriter` 来安装 xlsxwriter 库。示例 2.18 展示了如何创建一个数据框并将其保存到 Excel 文件。它使用 `ExcelWriter()` 和 `to_excel()` 函数将数据框变量 `df` 保存到名为 `test.xlsx` 的 Excel 文件中。

```python
#Example 2.18
#pip install xlsxwriter

import pandas as pd

data = {'Name':     ['Tony','Robert','John','Alice'],
        'Age':      [18,24,19,21],
        }

df = pd.DataFrame (data, columns = ['Name','Age'])

print (df)
writer = pd.ExcelWriter("test.xlsx", engine='xlsxwriter')
#df.to_excel(writer, sheet_name='Sheet1',
#            startrow=7, startcol=4, header=False, index=False)
df.to_excel(writer,sheet_name = 'Sheet1', index=False)
writer.save()
```

示例 2.19 展示了如何读取 Excel 文件。它使用 `read_excel()` 函数将名为 `test.xlsx` 的 Excel 文件读取到名为 `df` 的数据框中。

```python
#Example 2.19
#pip install xlsxwriter

import pandas

df = pandas.read_excel('test.xlsx', sheet_name='Sheet1')
print(df)
```

就是这样！这就是你跟随本书练习所需的一切。如果你想通过 Python 编程学习更多，除了书籍和付费课程，互联网上有大量免费的 Python 编程教程。以下是最受欢迎的免费教程：

- https://docs.python.org/3/tutorial/index.html
- https://realpython.com/
- https://www.learnpython.org/
- https://www.geeksforgeeks.org/python-programming-language/
- https://www.python.org/about/gettingstarted/
- https://docs.python-guide.org/intro/learning/
- https://www.w3schools.com/python/

以下是包含大量 Python 机器学习、深度学习和计算机视觉示例的网站：

- https://machinelearningmastery.com/
- https://www.pyimagesearch.com/start-here/
- https://pythonprogramming.net/
- https://www.learnopencv.com/
- https://d2l.ai/

## 2.5 AI 数据集

许多 AI 应用需要大量数据。许多公共数据集可用于此类应用。以下是 AI 应用常用的数据集列表：

- **UCI 机器学习库**可能是机器学习中使用最广泛的数据集。它包含 559 个数据集，分为不同类别，如分类、回归、聚类等。
  https://archive.ics.uci.edu/ml/datasets.php

- **CIFAR-10** 是一个用于图像识别的流行图像数据集。CIFAR 代表加拿大高级研究所。CIFAR-10 数据集包含 60,000 张 32 × 32 的彩色图像，分为 10 个类别（或类别），每个类别有 6,000 张图像。有 50,000 张训练图像和 10,000 张测试图像。
  https://www.cs.toronto.edu/~kriz/cifar.html

- **ImageNet** 是用于对象识别研究的最大视觉数据库，拥有超过 1400 万张图像。至少有一百万张图像有对象边界框。图像分为超过 20,000 个类别。然而，在 ImageNet 大规模视觉识别挑战赛（ILSVRC）中只使用了 1,000 个不重叠的类别。
  http://www.image-net.org/

- **COCO**（Common Objects in Context）是一个用于对象检测、图像分割和图像描述的大型图像数据集。COCO 有 330,000 张图像（超过 200,000 张已标注），150 万个对象实例，80 个对象类别和 91 个材料类别。
  http://www.image-net.org/

- **Kaggle** 是一个公共数据平台，也是数据科学和人工智能教育的基于云的工作台。Kaggle 有一个公共数据平台，为研究人员提供开源数据集，并举办一系列机器学习竞赛。Kaggle Kernel 允许用户分享 Python 和 R 的代码和分析。已分享超过 150,000 个内核（代码片段）。Kaggle 还有 Kaggle Learn 用于短期 AI 教育，以及供雇主发布机器学习和 AI 职位的招聘板。它拥有超过 100 万注册用户，称为 Kagglers。Kaggle 于 2017 年被 Google 收购。
  https://www.kaggle.com/

- **Google 的 Open Images** 收集了 900 万张带有超过 6,000 个类别标签的图像。
  https://ai.googleblog.com/2016/09/introducing-open-images-dataset.html

- **Labeled Faces in the Wild (LFW)** 是一个用于研究无约束人脸识别问题的人脸照片数据集。原始 LFW 数据集包含来自 5,749 人的 13,000 张标注人脸图像。
  http://vis-www.cs.umass.edu/lfw/

- **Quandl** 是经济和金融数据的首要来源。它声称被超过 400,000 人使用，来自世界顶级对冲基金、资产管理公司和投资银行。
  https://www.quandl.com/

- **Financial Times Market Data** 提供来自世界各地的股票价格指数、商品和外汇的最新信息。
  https://markets.ft.com/data/

- **US Data.Gov** 是美国政府开放数据的主页。数据范围可以从政府预算到学校表现。
  https://www.data.gov/

- **US Healthcare Data** 包括有关人口健康、疾病、药物和健康计划的数据。
  https://healthdata.gov/

- **EU Open Data Portal** 提供对欧盟机构在经济、就业、科学、环境和教育等领域发布的开放数据的访问。
  https://data.europa.eu/euodp/en/home

## 2.6 Python AI 框架

要开发 Python AI 应用程序，您不仅需要数据集，还需要开源库和框架。使用 Python 进行 AI 开发的主要吸引力之一在于有大量可用资源，其中许多是开源且免费使用的。以下是常用的 Python AI 框架：

- **Scikit-Learn** 是使用最广泛的 Python 机器学习框架。它分为两大类：监督学习和无监督学习。对于监督学习，它有一套用于分类和回归的算法。对于无监督学习，它有用于聚类的算法。您可以在以下网站上找到更多详细信息，最好从“入门”和“教程”部分开始：
  https://scikit-learn.org/stable/
  https://scikit-learn.org/stable/getting_started.html
  https://scikit-learn.org/stable/tutorial/index.html

- **Google 的 TensorFlow** 无疑是使用最广泛的 Python AI 框架。它之所以被称为 TensorFlow，是因为其基本数据结构是张量，即一个简单的数字或函数的多维数组。TensorFlow 广泛用于图像分类、目标检测、图像分割、姿态检测、文本情感、语言翻译、语音识别等。它还提供了 TensorFlow.js，一个用于基于 Web 的 AI 开发的 JavaScript 平台。
  https://github.com/tensorflow/tensorflow
  https://www.tensorflow.org/tutorials

- **Keras** 是一个开源软件库，为其他 AI 库和框架提供 Python 接口。Keras 最著名的是作为 TensorFlow 的标准接口。然而，Keras 作为后端，也支持许多其他框架，例如 Microsoft Cognitive Toolkit、R、Theano 和 PlaidML。
  https://keras.io/

- **Facebook 的 PyTorch** 是一个基于 Torch 库的开源机器学习库。它由 Facebook 的 AI 研究实验室开发。近年来，PyTorch 越来越受欢迎，并已赶上 TensorFlow。
  https://pytorch.org/

- **Caffe2**（用于快速特征嵌入的卷积架构）是一个著名的开源深度学习框架，最初由杨庆嘉在加州大学伯克利分校攻读博士学位期间开发。Caffe2 是 Caffe 的第二版，进行了许多改进，例如大规模分布式训练、移动部署和新硬件支持，以及循环神经网络等新功能。
  https://caffe2.ai/

- **百度的 Paddle Paddle** 是一个由百度创建和支持的开源深度学习框架。Paddle 代表 PArallel Distributed Deep LEarning（并行分布式深度学习），它提供 146 种算法和 200 多个预训练模型。它支持在数百个节点上分布式数据源的超大型深度神经网络训练。它拥有超过 150 万开发者。它还提供免费的在线 AI 计算，类似于 Google 的 Colab。
  https://github.com/PaddlePaddle/Paddle

- **H2O** 是一个完全开源、分布式、快速且可扩展的机器学习平台，是任何机器学习团队在处理大量数据时的最佳工具之一。它声称是企业机器学习排名第一的开源平台。
  https://www.h2o.ai/

- **DeepMind** 由 Demis Hassabis 于 2010 年 9 月联合创立。2016 年，其 AlphaGo 程序击败了韩国围棋世界冠军李世石，成为头条新闻。随后，它推出了 AlphaZero，一个用于下围棋、国际象棋和将棋（日本象棋）的程序。2020 年，它再次成为头条新闻，其 AlphaFold 解决了蛋白质折叠问题。DeepMind 通过其 GitHub 网站提供一系列示例、工具和库。
  https://deepmind.com/
  https://github.com/deepmind

- **OpenAI** 由埃隆·马斯克于 2015 年 10 月联合创立，投资超过 10 亿美元。它被广泛视为 DeepMind 的竞争对手。2016 年，它发布了用于强化学习的 OpenAI Gym 平台。2020 年，当它宣布用于自然语言处理的生成式预训练 Transformer 3 (GPT-3) 时，激起了全球的兴趣。GPT-3 拥有惊人的 1750 亿个参数。
  https://openai.com/

- **Apache MXNet** 是一个为效率和灵活性而设计的机器学习框架。它拥有 R、Python 和 Julia 等 API 语言，并已被 Amazon Web Services 采用。
  https://github.com/dmlc/mxnet

- **OpenCV**（开源计算机视觉库）可能是最受欢迎的跨平台免费库。它最初由 Intel 开发，旨在实现实时计算机视觉。
  https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_tutorials.html

- **Scikit-image**，以前称为 Scikits.image，是一组用于图像处理的算法集合。它是一个用于 Python 编程语言的开源图像处理库。它建立在 NumPy 和 SciPy 库之上，包含用于图像分割、几何变换、颜色空间操作、分析、滤波、形态学、特征检测等的算法。
  https://scikit-image.org/

还有许多其他库、平台和框架。我们将在本书中使用时介绍它们。

## 2.7 总结

本章介绍了 AI 开发工具，包括硬件工具和 AI 软件工具。对于 AI 硬件，介绍了标准计算机、配备 GPU 的计算机、配备 FPGA 的计算机以及 Graphcore 最新的 IPU 的概念。对于 AI 软件，列出了一系列不同的编程语言，例如 C/C++、Java、C#、Python、Matlab、Ruby、R、Julia 和 Go，并选择 Python 作为本书的主要重点。

本章还介绍了 Python 编程语言，包括下载和安装、其开发环境以及 Python 语言的简短教程，以帮助您入门。

最后，介绍了常用的 AI 数据集和 Python AI 框架。

## 2.8 章节复习题

- Q2.1. AI 开发有哪些类型的计算机硬件？进行互联网搜索，找到您理想的用于 AI 开发的笔记本电脑/台式机。
- Q2.2. 哪些编程语言可用于 AI 开发？列出每种语言的优缺点。
- Q2.3. Python 与其他编程语言（如 C/C++ 或 Java）有何不同？
- Q2.4. 什么是 Python 虚拟环境？
- Q2.5. AI 中最常用的数据集有哪些？搜索互联网，找到另外五个数据集。
- Q2.6. 什么是 Scipy？
- Q2.7. 什么是 Scikit-Learn？
- Q2.8. 什么是 TensorFlow？
- Q2.9. 什么是 Keras？
- Q2.10. 什么是 PyTorch？
- Q2.11. 什么是 Caffe2？
- Q2.12. Python 程序中的标准输入和输出是什么？
- Q2.13. 常用的 AI 数据集有哪些？
- Q2.14. 流行的 Python AI 框架有哪些？

# 第二部分

## 机器学习与深度学习

### 本部分内容：

- 第 3 章：机器学习
- 第 4 章：深度学习

第二部分详细介绍了机器学习和深度学习，这是 AI 的两个最重要方面。

# 第 3 章
## 机器学习

> “在我们致力于人工智能之前，为什么不先解决一下自然愚蠢的问题呢？”
—史蒂夫·波利亚克（美国神经学家）

## 章节大纲

- 3.1. 引言
- 3.2. 监督学习：分类
- 3.3. 监督学习：回归
- 3.4. 无监督学习
- 3.5. 半监督学习
- 3.6. 强化学习
- 3.7. 集成学习
- 3.8. AutoML
- 3.9. PyCaret
- 3.10. LazyPredict
- 3.11. 总结
- 3.12. 章节复习题

## 3.1 引言

正如您在第 1 章所看到的，AI 涵盖了广泛的领域，而 AI 最重要的方面之一是机器学习。机器学习（ML）基本上是一组在 1980 年代开发的数学算法。机器学习是 AI 的一个重要子集，它是科学其目标是教会计算机或机器从数据中学习，并在无需人工干预的情况下自动分析数据。它包含一系列数学算法，能够做出决策，或者更准确地说，能够针对给定的数据集预测结果。*机器学习*这一术语由美国计算机科学与人工智能先驱亚瑟·塞缪尔于1959年在IBM工作时提出。1997年，汤姆·米切尔给出了一个更现代的机器学习定义：“如果一个计算机程序针对某类任务T和性能度量P，利用经验E来改善其在任务T上的性能（由P度量），则称该程序从经验E中学习。”机器学习可分为以下四个不同类别：

- **监督学习：** 在监督学习中，模型使用带标签的数据进行训练。在训练过程中，算法不断调整模型参数，直到给定输入的输出与期望输出之间的计算误差最小化。监督学习通常用于分类和回归。分类是指对于给定的输入样本，识别其所属的类别（或类型），例如狗或猫、男性或女性、癌症或非癌症、真品或赝品等。最流行的监督学习算法包括：支持向量机、朴素贝叶斯、线性判别分析、决策树、k近邻算法、神经网络（多层感知机）和相似性学习。回归是指对于给定的数据，用一个模型拟合数据以获得最佳拟合参数。最流行的回归算法是线性回归、逻辑回归和多项式回归。
- **无监督学习：** 在无监督学习中，模型接收未标记的数据。算法将研究数据并根据特征将其分组。无监督学习通常用于聚类和关联。*聚类*是指将数据分成组。最流行的聚类算法是K均值聚类。*关联*是指发现描述大部分数据的规则。一个流行的关联算法是Apriori算法。
- **半监督学习：** 在半监督学习中，同时使用带标签的数据和未标记的数据。当并非所有数据都能被标记时，这尤其有用。基本流程是使用无监督学习算法将数据分组到不同的簇中，然后利用现有的带标签数据为其余未标记数据打标签。最流行的半监督学习算法包括自训练、生成方法、混合模型和基于图的方法。半监督学习通常可用于语音分析、互联网内容分类和蛋白质序列分类。
- **强化学习：** 在强化学习中，算法通过试错学习，找出哪些动作能带来最大的累积奖励。强化学习广泛应用于机器人、视频游戏和导航领域。

如今，机器学习已被应用于各种领域。例如，在医疗保健领域，机器学习已用于早期疾病检测、癌症诊断和药物发现。在社交媒体领域，机器学习已用于情感分析，例如判断一条评论是正面还是负面。在银行业，机器学习已用于欺诈检测。在电子商务领域，机器学习已用于根据客户之前的购物记录推荐歌曲、电影或产品。

## 3.2 监督学习：分类

监督学习是机器学习最重要的部分。监督学习可用于分类和回归。本节将基于流行的Scikit-Learn库（https://scikit-learn.org/）介绍分类，下一节将介绍回归。

分类是指对于给定的样本，你需要预测它属于哪个类别。机器学习领域最著名的分类例子是鸢尾花分类，即根据测量的萼片和花瓣的长度和宽度，将鸢尾花分为三个物种（山鸢尾、变色鸢尾或维吉尼亚鸢尾）。另一个流行的分类是乳腺癌分类。在这个例子中，给定一组组织样本的测量结果（如半径、面积、周长、纹理、平滑度、紧凑度、凹度、对称性等），以决定该组织是恶性还是良性。

在机器学习中，常用以下术语。花的类别或乳腺组织的类型（恶性或良性）称为*类别*。萼片和花瓣的长度和宽度，或乳腺组织的测量值称为*特征*。数据点称为*样本*，模型中的变量称为*参数*。

- **类别：** 数据的类别
- **特征：** 测量值
- **样本：** 数据点
- **参数：** 模型的变量

最流行的监督学习算法包括支持向量机、朴素贝叶斯、线性判别分析、主成分分析、决策树、随机森林、k近邻、神经网络（多层感知机）等。

有关使用Scikit-Learn库可用的监督学习算法的更多详细信息，请参阅：

```
https://scikit-learn.org/stable/supervised_learning.html
```

## Scikit-Learn 数据集

数据集在机器学习中非常重要。为了便于访问，Scikit-Learn库提供了多个数据集。

### 玩具数据集

- 波士顿房价数据集
- 鸢尾花植物数据集
- 糖尿病数据集
- 手写数字光学识别数据集
- Linnerrud数据集
- 葡萄酒识别数据集
- 威斯康星乳腺癌（诊断）数据集

### 真实世界数据集

- Olivetti人脸数据集
- 20个新闻组文本数据集
- 野外标记人脸（LFW）人脸识别数据集
- 森林覆盖类型
- RCV1数据集
- Kddcup 99数据集
- 加州房价数据集

还有生成的数据集；更多详情，请参阅：

```
https://scikit-learn.org/stable/datasets.html
```

## 支持向量机

支持向量机（SVM）是最著名的监督学习算法。你总是从SVM开始学习机器学习。SVM算法可用于分类和回归问题。它由弗拉基米尔·纳乌莫维奇·瓦普尼克及其同事于20世纪90年代在AT&T贝尔实验室开发。它是基于统计学习框架的最稳健的预测方法之一。

图3.1展示了使用SVM解决两类分类问题的一个简单示例。你可以想象这两组数据是两种类型的花，水平轴和垂直轴是花瓣的长度和宽度值。SVM将在此数据上进行训练，并创建一个超平面来分隔这两组数据。在这种情况下，超平面是一条直线。SVM调整超平面的位置，以最大化到两组数据的间隔。间隔上的数据点称为*支持向量*。这是一个简单的二维线性分类问题。SVM也可以处理三维非线性分类问题，在这种情况下，超平面可能是一个平面或更复杂的曲面。

![图3.1：支持向量机，包含两组数据点、超平面（实线）、间隔（两条虚线之间）和支持向量（虚线上的圈出点）](img/0af3630b4fb74ae50fd5239700832216_90_0.png)

**图3.1：** 支持向量机，包含两组数据点、超平面（实线）、间隔（两条虚线之间）和支持向量（虚线上的圈出点）

以下是一个有趣的SVM教程，解释了SVM的工作原理以及如何在Scikit-Learn中使用SVM：

```
https://www.datacamp.com/community/tutorials/svm-classification-scikit-learn-python
```

现在让我们看一些Python SVM分类示例。在本章中，我们将使用Scikit-Learn库进行分类。你可以通过在命令行输入`pip install scikit-learn`来安装该库，如第2章所示。

示例 3.1 展示了一个基于身高、体重和鞋码的简单 SVM 性别分类示例。它首先使用 `from sklearn import svm` 导入 SVM 库。它使用一个名为 `x` 的数组来存储四组以厘米为单位的身高、以公斤为单位的体重和以英国尺码为单位的鞋码的值，并使用一个名为 `y` 的数组来存储四组已知的性别，0 代表男性，1 代表女性。然后，它训练 SVM 分类器，并对给定的身高、体重和鞋码 [[160, 60, 7]] 进行预测。

```python
#Example 3.1 Python SVM Classifications
from sklearn import svm
X = [[170, 70, 10], [180, 80,12], [170, 65, 8],[160, 55, 7]]
#Height [cm], Weight [kg], Shoesize [UK]
y = [0, 0, 1, 1]    #Gender, 0: Male, 1: Female
clf = svm.SVC()
clf.fit(X, y)
#Predict
p = clf.predict([[160, 60, 7]])
print(p)
```

运行代码后，你将得到以下输出；这里的 [1] 表示是女性：

```
[1]
```

修改示例 3.1 中的 Python 程序，使用六个 X 和 y 的样本。

鸢尾花数据集可能是分类问题中最广泛使用的示例。图 3.2 展示了三种不同类型的鸢尾花——变色鸢尾、山鸢尾和维吉尼亚鸢尾的照片，以及花萼和花瓣的位置。

**变色鸢尾及其花萼和花瓣的位置**

**山鸢尾**
(来源: https://upload.wikimedia.org/wikipedia/commons/7/70/Iris_setosa_var._setosa_%282594194341%29.jpg)

**维吉尼亚鸢尾**
(来源: https://en.wikipedia.org/wiki/Iris_virginica#/media/File:Iris_virginica_2.jpg)

![](img/0af3630b4fb74ae50fd5239700832216_92_0.png)

变色鸢尾及其花萼和花瓣的位置
(修改自来源: https://commons.wikimedia.org/wiki/File:Iris_versicolor_3.jpg)

![](img/0af3630b4fb74ae50fd5239700832216_92_1.png)

山鸢尾
(来源: https://upload.wikimedia.org/wikipedia/commons/7/7f/iris_setosa_var_setosa_%282594194341%29.jpg)

![](img/0af3630b4fb74ae50fd5239700832216_92_2.png)

维吉尼亚鸢尾
(来源: https://en.wikipedia.org/wiki/Iris_virginica#/media/File:Iris_virginica_2.jpg)

**图 3.2：** 三种不同类型的鸢尾花示例，变色鸢尾（上）、山鸢尾（中）和维吉尼亚鸢尾（下），以及花萼和花瓣的位置（修改自来源: https://commons.wikimedia.org/wiki/File:Iris_versicolor_3.jpg）

更多详情，请参阅以下关于鸢尾花和机器学习的有趣文章：
https://medium.com/analytics-vidhya/exploration-of-iris-dataset-using-scikit-learn-part-1-8ac5604937f8

示例 3.2 展示了一个使用 Scikit-Learn 自带的鸢尾花数据集的 SVM 分类示例。它使用 `datasets.load_iris()` 加载鸢尾花数据集。

```python
#Example 3.2 Python SVM Iris Classifications
from sklearn import svm, datasets
iris = datasets.load_iris()
# Take the first two features: Sepal length and Sepal width
X = iris.data[:, :2]
y = iris.target #0: Setosa, 1: Versicolour, 2:Virginica
print(y)
clf = svm.SVC()
clf.fit(X, y)
#Predict the flower for a given Sepal length and width
p = clf.predict([[5.4, 3.2]])
print(p)
```

修改示例 3.2 中的 Python 程序，使其使用第三和第四个特征（花瓣长度和宽度）作为 X。将结果与示例 3.2 进行比较。

在机器学习中，数据通常以 CSV 格式保存。示例 3.3 展示了一个使用 `pd.read_csv()` 函数从名为 `iris.csv` 的 CSV 文件读取鸢尾花数据集的 SVM 分类示例。

```python
#Example 3.3 Python SVM Iris CSV Classifications
from sklearn import svm, datasets
import pandas as pd
df = pd.read_csv('iris.csv')
X = df.values[:,:2]
s = df['species']
d = dict([(y,x) for x,y in enumerate(sorted(set(s)))])
y = [d[x] for x in s]
clf = svm.SVC()
clf.fit(X, y)
#Predict the flower for a given Sepal length and width
p = clf.predict([[5.4, 3.2]])
print(p)
```

许多人在网上分享了他们的 CSV 数据集，例如 GitHub.com。你可以使用 `pd.read_csv()` 函数从 URL 读取数据，就像从本地文件读取一样。

示例 3.4 展示了一个 SVM 分类示例，从 URL 读取鸢尾花数据集中的 CSV 文件。`pd.read_csv()` 函数读取的数据存储在一个名为 `df` 的变量中，该变量是 Pandas 的 dataframe 格式。dataframe 格式中有几个有用的函数。

`df.shape` 包含有关数据大小、行数和列数的信息。

`df.head(10)` 显示数据的前五行。默认情况下，`df.head()` 显示数据的前五行。

`df.tail(10)` 显示数据的后五行。默认情况下，`df.tail()` 显示数据的后五行。

`df.describe` 显示数据的摘要。

`df.isna()` 或 `df.isnull()` 是一个显示非数字 (NAN) 或缺失数字的函数。`df.isna().sum()` 显示每列中 NAN 或缺失数字的数量。`df.isna().sum().sum()` 显示数据中 NAN 或缺失数字的总数。

`df.dropna()` 移除 NAN。

`df.groupby('species').size()` 显示每个物种的数量。

`df.hist()` 绘制数据的直方图。

`scatter_matrix()` 绘制数据的散点矩阵图。

`pyplot.show()` 显示绘图。

## 示例 3.4 SVM4.PY 程序

```python
#Example 3.4 Python SVM Iris URL Classifications
from sklearn import svm, datasets
import pandas as pd
from matplotlib import pyplot
from pandas.plotting import scatter_matrix

df = pd.read_csv('https://gist.githubusercontent.com/curran/a08a1080b88344b0c8a7/raw/0e7a9b0a5d22642a06d3d5b9bcbad9890c8ee534/iris.csv')

print(df.shape)
print(df.head(10))
print(df.tail(10))
print(df.describe())
#count NAN
print(df.isna().sum().sum())
#drop NAN values
df = df.dropna()

print(df.groupby('species').size())
# histograms
df.hist()
pyplot.show()
# scatter plot matrix
scatter_matrix(df)
pyplot.show()

X = df.values[:,:2]
s = df['species']
d = dict([(y,x) for x,y in enumerate(sorted(set(s)))])
y = [d[x] for x in s]

clf = svm.SVC()
clf.fit(X, y)
#Predict the flower for a given Sepal length and width
p = clf.predict([[5.4, 3.2]])
print(p)
```

以下是上述程序的输出。这显示了数据的形状，150 行和 5 列。

```
(150, 5)
```

这显示了数据的前 10 行：

| sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | setosa |
| 5 | 5.4 | 3.9 | 1.7 | 0.4 | setosa |
| 6 | 4.6 | 3.4 | 1.4 | 0.3 | setosa |
| 7 | 5.0 | 3.4 | 1.5 | 0.2 | setosa |
| 8 | 4.4 | 2.9 | 1.4 | 0.2 | setosa |
| 9 | 4.9 | 3.1 | 1.5 | 0.1 | setosa |

这显示了数据的后 10 行：

| sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|
| 140 | 6.7 | 3.1 | 5.6 | 2.4 | virginica |
| 141 | 6.9 | 3.1 | 5.1 | 2.3 | virginica |
| 142 | 5.8 | 2.7 | 5.1 | 1.9 | virginica |
| 143 | 6.8 | 3.2 | 5.9 | 2.3 | virginica |
| 144 | 6.7 | 3.3 | 5.7 | 2.5 | virginica |
| 145 | 6.7 | 3.0 | 5.2 | 2.3 | virginica |
| 146 | 6.3 | 2.5 | 5.0 | 1.9 | virginica |
| 147 | 6.5 | 3.0 | 5.2 | 2.0 | virginica |
| 148 | 6.2 | 3.4 | 5.4 | 2.3 | virginica |
| 149 | 5.9 | 3.0 | 5.1 | 1.8 | virginica |

这显示了数据的描述：

| | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| count | 150.000000 | 150.000000 | 150.000000 | 150.000000 |
| mean | 5.843333 | 3.054000 | 3.758667 | 1.198667 |
| std | 0.828066 | 0.433594 | 1.764420 | 0.763161 |
| min | 4.300000 | 2.000000 | 1.000000 | 0.100000 |
| 25% | 5.100000 | 2.800000 | 1.600000 | 0.300000 |
| 50% | 5.800000 | 3.000000 | 4.350000 | 1.300000 |
| 75% | 6.400000 | 3.300000 | 5.100000 | 1.800000 |
| max | 7.900000 | 4.400000 | 6.900000 | 2.500000 |

这显示了具有 NAN 值的行数：

```
0
```

这显示了不同物种的行数：

```
species
setosa        50
versicolor    50
virginica     50
```

这显示了给定输入 ([[5.4, 3.2]]) 的预测结果（setosa）：

```
dtype: int64
[0]
```

图 3.3 展示了上述程序的直方图（上）和矩阵散点图（下）。在直方图中，y 轴显示样本数量，x 轴显示花萼长度、花萼宽度、花瓣长度和花瓣宽度的值。矩阵散点图显示了数据点在四个特征（花萼长度、花萼宽度、花瓣长度和花瓣宽度）两两对比下的二维散点图矩阵。这很有用，因为它提供了所有数据点在所有特征方面的概览，使你可以轻松地看到哪两个特征能更好地分离数据。例如，花瓣长度与花萼宽度的散点图将点分成两组的分离度最大，而在花瓣宽度与花萼长度的散点图中，一组数据在角落处聚集在一起。
在矩阵的对角线上，由于是同一特征与同一特征对比，因此显示的是该特征的直方图。

## 第二部分 ■ 机器学习与深度学习

![](img/0af3630b4fb74ae50fd5239700832216_97_0.png)

![](img/0af3630b4fb74ae50fd5239700832216_97_1.png)

图 3.3：示例 3.4 的直方图（上）和矩阵图（下）

## 练习 3.3

修改示例 3.4 中的 Python 程序，使其将所有数据点的前两个特征（花萼长度和花萼宽度）绘制为散点图。

乳腺癌数据集是另一个用于分类问题的流行数据集。示例 3.5 展示了如何使用 `load_breast_cancer()` 函数从 Scikit-Learn 库加载乳腺癌数据，然后在屏幕上打印特征名称、数据和目标名称。

## 示例 3.5 CANCER.PY 程序

```
#Example 3.5 Breast Cancer Data
from sklearn.datasets import load_breast_cancer

cancer = load_breast_cancer()
print(cancer['feature_names'])
print(cancer['data'])
print(cancer.target_names)
```

以下是乳腺癌数据集特征名称的输出。这里的每个特征都是一种测量类型，例如半径、大小、纹理、平滑度等。

```
['mean radius' 'mean texture' 'mean perimeter' 'mean area'
 'mean smoothness' 'mean compactness' 'mean concavity'
 'mean concave points' 'mean symmetry' 'mean fractal dimension'
 'radius error' 'texture error' 'perimeter error' 'area error'
 'smoothness error' 'compactness error' 'concavity error'
 'concave points error' 'symmetry error' 'fractal dimension error'
 'worst radius' 'worst texture' 'worst perimeter' 'worst area'
 'worst smoothness' 'worst compactness' 'worst concavity'
 'worst concave points' 'worst symmetry' 'worst fractal dimension']
```

以下是数据的输出，即乳腺癌数据集每个特征的值：

```
[[1.799e+01 1.038e+01 1.228e+02 ... 2.654e-01 4.601e-01 1.189e-01]
 [2.057e+01 1.777e+01 1.329e+02 ... 1.860e-01 2.750e-01 8.902e-02]
 [1.969e+01 2.125e+01 1.300e+02 ... 2.430e-01 3.613e-01 8.758e-02]
 ...
 [1.660e+01 2.808e+01 1.083e+02 ... 1.418e-01 2.218e-01 7.820e-02]
 [2.060e+01 2.933e+01 1.401e+02 ... 2.650e-01 4.087e-01 1.240e-01]
 [7.760e+00 2.454e+01 4.792e+01 ... 0.000e+00 2.871e-01 7.039e-02]]
```

以下是乳腺癌数据集目标名称的输出。有两个类别：0 表示恶性，1 表示良性。

```
['malignant' 'benign']
```

示例 3.6 展示了一个乳腺癌 SVM 分类的例子。它首先加载乳腺癌数据的 `load_breast_cancer()` 函数，然后将数据放入数据框格式，使用 `features` 数据作为 X，`target` 作为 y，并使用 `train_test_split()` 将 x 和 y 分割为训练集和测试集。具体来说，80% 的数据用于训练，20% 用于测试。它使用训练数据 `X_train` 和 `y_train` 来训练一个 SVM，并使用测试数据 `X_test` 进行预测。最后，它打印混淆矩阵和分类报告。

```
EXAMPLE 3.6  THE CANCER2.PY PROGRAM

#Example 3.6 Python SVM Breast Cancer Classifications
import pandas as pd
import numpy as np
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
from sklearn.svm import SVC

cancer = load_breast_cancer()
X = cancer.data  # All of the features
y = cancer.target  # All of the labels
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2, random_state = 20)

clf = SVC()
clf.fit(X_train, y_train)

#Prediction
y_predict = clf.predict(X_test)

#Print Confusion Matrix and Classification Report
from sklearn.metrics import classification_report, confusion_matrix
cm = np.array(confusion_matrix(y_test, y_predict, labels=[1,0]))
confusion = pd.DataFrame(cm, index=['is_cancer', 'is_healthy'],
                         columns=['predicted_cancer','predicted_healthy'])
print(confusion)
print(classification_report(y_test, y_predict))
```

以下是混淆矩阵的输出。混淆矩阵是展示分类性能的一种简单方式。结果显示，有 66 个癌变组织被正确预测为癌变（恶性），40 个健康组织被正确预测为健康（良性）。有 8 个健康组织被错误预测为癌变，0 个癌变组织被错误预测为健康。

| | predicted_cancer | predicted_healthy |
|---|---|---|
| is_cancer | 66 | 0 |
| is_healthy | 8 | 40 |

以下是分类报告的输出，从中可以看出 SVM 分类的准确率为 93%：

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0.0 | 1.00 | 0.83 | 0.91 | 48 |
| 1.0 | 0.89 | 1.00 | 0.94 | 66 |
| accuracy | | | 0.93 | 114 |
| macro avg | 0.95 | 0.92 | 0.93 | 114 |
| weighted avg | 0.94 | 0.93 | 0.93 | 114 |

## 练习 3.4

修改示例 3.6 中的 Python 程序，使其绘制所有数据点的半径、大小、纹理和平滑度的直方图。

## 朴素贝叶斯

朴素贝叶斯是另一种流行的监督学习算法，它应用贝叶斯定理，并对给定数据集的特征概率做出朴素假设。朴素假设意味着每个特征都独立于其他特征。

根据贝叶斯定理，给定一组特征（X）时，某个类别（C）发生的概率可以计算如下：

$$P(C|X) = \frac{P(C) \times P(X|C)}{P(X)}$$

或：

$$Posterior = \frac{Prior \times Likelihood}{Evidence}$$

其中：

| $P(C|X)$ | 是后验概率，即给定特征（$X$）时类别（$C$）的概率。 |
| --- | --- |
| $P(C)$ | 是先验概率，即类别（$C$）的概率。 |
| $P(X|C)$ | 是似然概率，即给定类别（$C$）时特征（$X$）的概率。 |
| $P(X)$ | 是先验概率，即特征（$X$）的概率。 |

要训练一个朴素贝叶斯分类器，你只需要计算给定特征（花萼和花瓣的长度和宽度）下所有类别（花的类型）的概率 $P(C)$ 和证据 $P(X)$。对于给定的数据集，$P(C)$ 和 $P(X)$ 是常数。因此，它们会被保存以供将来使用。给定一个样本 $X$，将计算似然概率 $P(X | C)$，然后可以计算后验概率 $P(C | X)$。

更多详情，请参阅以下资源：

```
https://scikit-learn.org/stable/modules/naive_bayes.html
https://en.wikipedia.org/wiki/Naive_Bayes_classifier
```

示例 3.7 展示了一个用于鸢尾花的朴素贝叶斯分类的例子。在这种情况下，它使用 $X, y = load\_iris(return\_X\_y=True)$ 来加载鸢尾花数据，并将数据作为 $X$ 和 $y$ 返回，其中 $X$ 包含该数据的所有四个特征。然后它训练朴素贝叶斯分类器模型，并对给定的具有花萼长度和宽度以及花瓣长度和宽度的样本进行预测。

```
#Example 3.7 Naive Bayes Iris
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.naive_bayes import GaussianNB
X, y = load_iris(return_X_y=True)
print(X)
clf = GaussianNB()
clf.fit(X, y)
p = clf.predict([[5.0, 3.4, 1.5, 0.4]])
print(p)
```

对于大量数据，你可以将训练好的模型保存到文件中，然后稍后从文件中加载模型。将模型保存到文件称为*序列化*。你可以使用 Sklearn 的 `joblib` 来完成此操作。

```
from sklearn.externals import joblib
joblib.dump(clf, 'model.pkl')
```

一旦模型被保存，你就可以用一行代码将此模型加载到内存中。将模型加载回你的工作区称为*反序列化*。

```
clf2 = joblib.load('model.pkl')
```

## 练习 3.5

修改示例 3.7 中的 Python 程序，使其首先训练朴素贝叶斯模型，将模型保存到文件，从文件加载模型，然后使用该模型进行预测。

## 线性判别分析

线性判别分析（LDA）是机器学习中最常用的降维技术之一。其目标是将数据集投影到一个更低维的空间，以便更好地将它们分离到不同的类别中，并降低计算成本。

图 3.4 说明了 LDA 的工作原理。对于一组具有三个类别的给定数据，基于两个特征（x1 和 x2）进行测量，所有数据混杂在一起，很难将它们分开；见图 3.4（左）。LDA 将尝试找到新的轴（见虚线），并将数据投影到新轴（LDA1 和 LDA2）上；它将根据每组数据的均值和方差调整轴，以最好地将数据分离到不同的类别中。经过 LDA 后，你可以根据新轴（LDA1 和 LDA2）绘制数据，这可以改善分离效果，如图 3.4（右）所示。

![](img/0af3630b4fb74ae50fd5239700832216_102_0.png)

LDA 基本上是将数据从一个维度线性投影到另一个维度。除了 LDA，还有非线性判别分析。

- 二次判别分析（QDA）
- 灵活判别分析（FDA）
- 正则化判别分析（RDA）

有关 Scikit-Learn 库中 LDA 和 QDA 的更多详情，请参阅以下内容：

```
https://scikit-learn.org/stable/modules/lda_qda.html
```

这里有一个来自StatQuest的Josh Starmer的有趣YouTube视频，清晰地解释了LDA：

https://www.youtube.com/watch?v=azXCzI57Yfc

示例3.8展示了一个简单的LDA分类示例。在这个例子中，它使用`make_classification()`生成一个模拟数据集作为X和y，包含1,000个样本和4个特征。然后，它训练LDA分类器模型，并对一个给定的、具有四个值的样本进行预测。

```
#Example 3.8 LinearDiscriminantAnalysis Classification
from sklearn.datasets import load_iris
from sklearn.datasets import make_classification
from sklearn.discriminant_analysis import LinearDiscriminantAnalysis

X, y = make_classification(n_samples=1000, n_features=4,
                           n_informative=2, n_redundant=0,
                           random_state=0, shuffle=False)

print(X)
clf = LinearDiscriminantAnalysis()
clf.fit(X, y)
print(clf.predict([[0, 0, 0, 0]]))
```

**练习 3.6**

修改示例3.8中的Python程序，使其使用6个特征和2,000个样本。将结果与示例3.8进行比较。

## 主成分分析

主成分分析（PCA）是机器学习中另一种常见的降维技术，与LDA类似。其目标也是将数据集投影到一个更低维的空间。LDA旨在创建新的轴（称为*判别式*）以最大化类别分离，而PCA旨在找到新的轴（称为*主成分*）以最大化方差（与均值差的平方的平均值）。在PCA中，主成分的数量小于或等于原始变量的数量，第一个主成分将具有尽可能大的方差，而后续的每个成分依次在与前面成分正交的约束下具有尽可能大的方差。图3.5展示了根据其特征（x1和x2）绘制的原始数据，以及根据新轴（PCA1和PCA2）绘制的PCA后的数据。

![](img/0af3630b4fb74ae50fd5239700832216_104_0.png)

图3.5：PCA：一组给定数据在PCA之前（左）和PCA之后（右）

图3.6展示了一篇关于LDA的有趣文章，其中也对比了LDA和PCA。LDA可以被描述为一种监督算法，因为它旨在最大化类别间的分离；而PCA可以被描述为一种无监督算法，因为它忽略类别，旨在最大化数据的方差。作者还对鸢尾花数据集进行了生动的解释，并提供了LDA的Python实现及分步说明。因此，如果你有兴趣学习LDA的数学背景，这是一篇值得一读的有趣文章。

![](img/0af3630b4fb74ae50fd5239700832216_104_1.png)

图3.6：一篇关于线性判别分析的文章，其中比较了PCA和LDA
（来源：https://sebastianraschka.com/Articles/2014_python_lda.html）

这是另一篇展示PCA分步Python实现的文章：

```
https://sebastianraschka.com/Articles/2014_pca_step_by_step.html
```

这里还有另一个来自StatQuest的Josh Starmer的有趣YouTube视频，清晰地解释了PCA：

https://www.youtube.com/watch?app=desktop&v=FgakZw6K1QQ

示例3.9展示了一些简单的PCA示例代码。在这个例子中，它使用`make_classification()`生成一个模拟数据集作为X和y，包含1,000个样本和4个特征。然后，它训练PCA模型并显示PCA结果。虽然PCA不能直接用于分类，但它通常被用作分类前的降维技术。

```
#Example 3.9 Principal Component Analysis
from sklearn.datasets import load_iris
from sklearn.datasets import make_classification
from sklearn.decomposition import PCA

X, y = make_classification(n_samples=1000, n_features=4,
                          n_informative=2, n_redundant=0,
                          random_state=0, shuffle=False)

print(X)
clf = PCA()
clf.fit(X, y)
print(clf.explained_variance_ratio_)
print(clf.singular_values_)
```

示例3.10展示了一个针对鸢尾花数据集的简单PCA示例。在这个例子中，它将鸢尾花数据集加载为X和y数组，绘制原始X数据，训练PCA模型，并将X转换到PCA域。最后，它使用前两个PCA成分（PCA1和PCA2）显示转换到PCA域的X。图3.7展示了示例3.10的输出，你可以清楚地看到原始数据和PCA转换后数据之间的差异。

```
#Example 3.10 Principal Component Analysis Iris
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D
from sklearn import decomposition
from sklearn import datasets

#Load Iris data
iris = datasets.load_iris()
X = iris.data
y = iris.target

#Plot Iris data
f = plt.figure(1)
plt.scatter(X[:,0], X[:,1], c=y)
plt.xlabel('sepals length')
plt.ylabel('sepals width')
plt.title('Original Data')
f.show()

#Perform PCA
pca = decomposition.PCA(n_components=3)
pca.fit(X)
X1 = pca.transform(X)

#Plot PCA data
g = plt.figure(2)
#y = np.choose(y, [1, 2, 0]).astype(float)
plt.scatter(X1[:, 0], X1[:, 1], c=y)
plt.xlabel('PCA1')
plt.ylabel('PCA2')
plt.title('PCA Data')
g.show()
```

## 练习 3.7

修改示例3.10中的Python程序，使其对乳腺癌数据执行PCA。

## 决策树

决策树是最广泛使用的非参数、监督学习方法之一，可用于分类和回归问题。可以从决策树（一棵倒置的树）中推导出一组规则。可以根据推导出的规则进行决策。在决策树中，节点是查询变量，边是查询变量的值。决策过程从树根开始，向下延伸到分支和叶子。因此，每个分支代表一个if-then规则。例如，图3.8中决策树的第一个分支代表的规则是：如果天气预报是晴天且湿度高，那么就不打高尔夫球。树越深，规则和模型就越复杂。决策树训练算法的目标是基于数据集创建一棵决策树，最终为给定样本的预测产生一组规则。

![](img/0af3630b4fb74ae50fd5239700832216_107_0.png)

![](img/0af3630b4fb74ae50fd5239700832216_107_1.png)

图3.7：原始鸢尾花数据集的散点图（上）和相应PCA结果前两个成分的散点图（下）

图3.8展示了一个用于决定是否打高尔夫球的简单决策树。

![](img/0af3630b4fb74ae50fd5239700832216_108_0.png)

**图3.8：** 一个用于决定是否打高尔夫球的简单决策树

这是一个类似的决策树示例：
https://www.geeksforgeeks.org/decision-tree/
有关Scikit-Learn库中决策树的更多细节，请参阅以下页面：
https://scikit-learn.org/stable/modules/tree.html

示例3.11展示了鸢尾花分类的决策树示例。在这种情况下，它使用`X, y = load_iris(return_X_y=True)`加载鸢尾花数据，并将数据作为X和y返回，使用数据的所有四个特征。然后，它将数据分为训练集和测试集。接着，它训练决策树分类器模型，并在测试集上进行预测。它还计算并显示了总点数以及正确预测的点数。

```
#Example 3.11 Decision Tree Classification
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier

X, y = load_iris(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.5, random_state=0)
clf = DecisionTreeClassifier()
clf.fit(X_train, y_train)
y_pred = clf.predict(X_test)
N = y_test.shape[0]
C = (y_test == y_pred).sum()
print("Total points: %d Correctly labeled points : %d" % (N,C))
```

## 练习 3.8

修改示例 3.11 中的 Python 程序，使其能够对 Scikit-Learn 的葡萄酒数据集 (https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_wine.html) 执行决策树分类。

## 随机森林

随机森林是一种使用多棵决策树的算法。对于某些应用，单棵决策树可能不够。随机森林会随机创建一组决策树，每棵决策树处理数据样本的一个随机子集。创建随机森林有不同的方法。然后，随机森林会结合各个决策树的输出来生成最终结果。随机森林是一种集成学习算法，可用于分类和回归问题。图 3.9 展示了随机森林算法；通过使用多棵决策树，它可以减少过拟合并提高性能。

![](img/0af3630b4fb74ae50fd5239700832216_109_0.png)

**图 3.9：** 基于多棵决策树的随机森林

这里有一个来自 Augmented Startups 的有趣 YouTube 视频，以轻松有趣的方式解释了随机森林：

```
https://www.youtube.com/watch?v=D_2LkhMJcfY
```

有关 Scikit-Learn 库中随机森林的更多详细信息，请参阅以下内容：

```
https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html
```

示例 3.12 展示了一个对鸢尾花进行随机森林分类的例子。在这个例子中，它使用 `x, y = load_iris(return_X_y=True)` 加载鸢尾花数据，并将数据作为 X 和 y 返回，使用了数据的所有四个特征。然后，它训练随机森林分类器模型，对测试样本进行预测，并计算正确预测的点数。

### 示例 3.12 RF.PY 程序

```python
#Example 3.12 Random Forest
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier

X, y = load_iris(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.5, random_state=0)
clf = RandomForestClassifier()
clf.fit(X_train, y_train)
y_pred = clf.predict(X_test)
print("Total points: %d Correctly labeled points : %d" %(y_test.shape[0], (y_test == y_pred).sum()))
```

## 练习 3.9

修改示例 3.12 中的 Python 程序，使其能够对 Scikit-Learn 的糖尿病数据集 (https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_diabetes.html#sklearn.datasets.load_diabetes) 执行随机森林分类。

## K-近邻算法

K-近邻 (K-NN) 是一种分类（或回归）算法，它使用 K 个最近的点来确定数据集的分类。图 3.10 展示了来自维基百科的 K-NN 分类示例。圆形点是一个测试样本，需要被分类为方形或三角形。关于三个最近的邻居，看实线圆圈；它应该属于三角形，因为圆圈内有两个三角形，只有一个方形。如果我们选择五个最近的邻居，看虚线圆圈；它应该属于方形，因为圆圈内有三个方形，两个三角形。不要将 K-近邻与 K-均值混淆。K-均值是一种无监督学习算法，主要用于聚类。我们将在 3.4 节介绍 K-均值。

这里有一个来自 Simplilearn 的关于 K-NN 的有趣 YouTube 视频：

```
https://www.youtube.com/watch?v=4HKqjENq9OU
```

有关 Scikit-Learn 库中 K-NN 的更多详细信息，请访问此网站：

```
https://scikit-learn.org/stable/modules/neighbors.html
```

![](img/0af3630b4fb74ae50fd5239700832216_111_0.png)

**图 3.10：** K-近邻示例
(来源：https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm#/media/File:KnnClassification.svg)

示例 3.13 展示了一个对鸢尾花进行 K-NN 分类的例子。在这个例子中，它使用 `X, y = load_iris(return_X_y=True)` 加载鸢尾花数据，并将数据作为 X 和 y 数组返回，使用了该数据的所有四个特征。然后，它训练 K-NN 分类器模型，对测试样本进行预测，并计算正确预测的点数。

```python
#Example 3.13 K-Nearest Neighbors Classification
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier

X, y = load_iris(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.5, random_state=0)
clf = KNeighborsClassifier()
clf.fit(X_train, y_train)
y_pred = clf.predict(X_test)
print("Total points: %d Correctly labeled points : %d" % (y_test.shape[0], (y_test == y_pred).sum()))
```

## 神经网络

神经网络 (NN)，或称人工神经网络 (ANN)，是一种典型的三层网络，包含一个输入层、一个隐藏层和一个输出层。神经网络可用于分类和回归。我们将在第 4 章对神经网络进行更详细的描述。

有关 Scikit-Learn 库中神经网络（也称为*多层感知机*）的更多详细信息，请参阅以下内容：

```
https://scikit-learn.org/stable/modules/neural_networks_supervised.html
```

示例 3.14 比较了不同的分类模型。它使用一个名为 `names` 的数组来存储所有不同分类器的名称，并使用一个名为 `classifiers` 的数组来存储所有不同分类器的函数。然后，它加载鸢尾花数据并将其分割为训练集和测试集。一个 `for` 循环遍历所有分类模型，从训练模型、进行预测到计算准确率（即正确分类的数量占总点数的比例百分比）。

### 示例 3.14 CLASSIFY.PY 程序

```python
#Example 3.14 Comparison of Different Classification
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.svm import SVC
from sklearn.naive_bayes import GaussianNB
from sklearn.discriminant_analysis import LinearDiscriminantAnalysis
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import RandomForestClassifier
from sklearn.neighbors import KNeighborsClassifier
from sklearn.neural_network import MLPClassifier
from sklearn.discriminant_analysis import QuadraticDiscriminantAnalysis

names = [ "SVM", "Naive Bayes", "LDA",
          "QDA", "Decision Tree", "Random Forest",
          "Nearest Neighbors", "Neural Networks"]

classifiers = [
    SVC(),
    GaussianNB(),
    LinearDiscriminantAnalysis(),
    QuadraticDiscriminantAnalysis(),
    DecisionTreeClassifier(),
    RandomForestClassifier(),
    KNeighborsClassifier(),
    MLPClassifier(alpha=1, max_iter=1000)]

X, y = load_iris(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.5, random_state=0)

for name, clf in zip(names, classifiers):
    clf.fit(X_train, y_train)
    score = clf.score(X_test, y_test)
    print(name +": " + str(score))
```

以下是程序的输出。它显示神经网络给出了最佳的分类结果，准确率为 98.7%，优于其他模型。

```
SVM: 0.9466666666666667
Naive Bayes: 0.9466666666666667
LDA: 0.96
QDA: 0.96
Decision Tree: 0.96
Random Forest: 0.9466666666666667
Nearest Neighbors: 0.96
Neural Networks: 0.9866666666666667
```

## 练习 3.10

修改示例 3.14 中的 Python 程序，使其能够对 Scikit-Learn 的糖尿病数据集 (https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_diabetes.html#sklearn.datasets.load_diabetes) 执行分类。

## 3.3 监督学习：回归

回归是监督学习的另一个重要方面。回归意味着使用一种称为*最小二乘拟合*的技术，用数学模型来拟合数据。回归可以分为线性回归和非线性回归。在线性回归中，我们用一条直线 ($f(x) = ax + b$) 来拟合数据，其中 $a$ 是斜率，$b$ 是截距，如图 3.11 所示。对于给定的数据集，我们计算误差 ($e_i$) 的平方和，计算数据点与直线之间的距离，并调整直线的斜率 (a) 和截距 (b)，直到达到最小的平方和 ($\chi^2$)，这就是为什么它被称为*最小二乘*。线性回归也可以扩展到多元线性回归；在这种情况下，我们用多条直线来拟合数据。

## 3.11 线性回归与数据点到直线的距离

![](img/0af3630b4fb74ae50fd5239700832216_114_0.png)

**图 3.11：** 线性回归与数据点到直线的距离

如果你对最小二乘回归的数学细节感兴趣，这里有一个来自 Wolfram MathWorld 的关于最小二乘拟合的有趣教程：

```
https://mathworld.wolfram.com/LeastSquaresFitting.html
```

对于非线性回归，我们使用更复杂的数学模型来拟合数据，例如指数函数和多项式；参见图 3.12。

![](img/0af3630b4fb74ae50fd5239700832216_114_1.png)

**图 3.12：** 非线性回归示例

一种常见的非线性回归是逻辑回归，我们使用逻辑函数来拟合数据。逻辑回归特别适用于二分（二元）数据；参见图 3.13。它通常用于根据一组独立变量预测二元结果（通过/失败，赢/输）。

![](img/0af3630b4fb74ae50fd5239700832216_115_0.png)

接下来，让我们看一些 Python 回归示例。
示例 3.15 展示了一个简单的二维（X 和 Y）Python 线性回归示例。它首先为 x 和 y 值创建两个数组，然后通过调用 `linregress()` 执行线性回归，并显示线性回归结果：斜率和截距。斜率代表直线的斜率，0.9 接近 1，这意味着一条 45° 斜率的直线。截距代表直线与 y 轴的交点。它还定义了一个名为 `myfunc()` 的线性函数，并定义了函数 `list()` 和 `map()` 来根据 `myfunc()` 函数的 x 值计算 y 值。最后，它使用函数 `plt.scatter()` 和 `plt.show()` 来显示和绘制原始的 x 和 y 值以及最佳拟合线。

```python
# 示例 3.15 线性回归
import matplotlib.pyplot as plt
from scipy import stats

x = [0,1,2,3,4]
y = [3,5,5,6,7]

slope, intercept, r, p, std_err = stats.linregress(x, y)
print("slope: ", slope)
print("intercept: ", intercept)

def myfunc(x):
    return slope * x + intercept

mymodel = list(map(myfunc, x))

plt.scatter(x, y)
plt.plot(x, mymodel)
plt.show()
```

以下是程序输出，斜率和截距值。图 3.14 显示了程序的绘图。圆点是 x 和 y 值，直线是最佳拟合线。

```
slope:  0.9
intercept:  3.4000000000000004
```

![](img/0af3630b4fb74ae50fd5239700832216_116_0.png)

图 3.14：示例 3.15 的绘图

### 练习 3.11

修改示例 3.15 中的 Python 程序，使其在 x 和 y 中有更多数据点。此外，为绘图添加 x 标签、y 标签、标题、图例和网格。

Statsmodels 库是一个强大的统计模型库，包含许多数学函数，例如回归。要使用该库，你需要先安装它，如下所示：

```
pip install statsmodels
```

更多详情，请参见此网站：
https://www.statsmodels.org/stable/regression.html

示例 3.15a 是一个类似的线性回归示例，使用 Statsmodels 库。

```python
# 示例 3.15a 线性回归
import matplotlib.pyplot as plt
import numpy as np
import statsmodels.api as sm

x = [0,1,2,3,4]
y = [3,5,5,6,7]
x1 = sm.add_constant(x)

model = sm.OLS(y, x1)
results = model.fit()
print(results.params)
print(results.summary())

y_pred = results.predict(x1)
plt.scatter(x, y)
plt.xlabel("X")
plt.ylabel("Y")
plt.plot(x, y_pred, "r")
plt.show()
```

以下是程序的输出：

```
[3.4 0.9]

                            OLS Regression Results
==============================================================================
Dep. Variable:                      y   R-squared:                       0.920
Model:                            OLS   Adj. R-squared:                  0.894
Method:                 Least Squares   F-statistic:                     34.71
Date:                Sat, 09 Jan 2021   Prob (F-statistic):            0.00976
Time:                        09:46:37   Log-Likelihood:                -2.1794
No. Observations:                   5   AIC:                             8.359
Df Residuals:                       3   BIC:                             7.578
Df Model:                           1
Covariance Type:            nonrobust
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
const          3.4000      0.374      9.087      0.003       2.209       4.591
x1             0.9000      0.153      5.892      0.010       0.414       1.386
==============================================================================
Omnibus:                        nan   Durbin-Watson:                   2.914
Prob(Omnibus):                  nan   Jarque-Bera (JB):                0.901
Skew:                       1.031   Prob(JB):                        0.637
Kurtosis:                    2.729   Cond. No.                         4.74
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is
correctly specified.
```

图 3.15 是程序的绘图输出。

![](img/0af3630b4fb74ae50fd5239700832216_118_0.png)

**图 3.15：** 示例 3.15a 的绘图

示例 3.16 展示了一个简单的二维（X 和 Y）Python 多项式回归示例。它通过调用 `np.poly1d(np.polyfit(x, y, 3))` 执行多项式回归函数，其中数字 3 表示多项式函数的三项，即 y = a x³ + b x² + c x + d。

```python
# 示例 3.16 多项式回归
import matplotlib.pyplot as plt
from scipy import stats
import numpy as np

x = [0,1,2,3,4,5]
y = [3,8,6,6,7,3]

mymodel = np.poly1d(np.polyfit(x, y, 3))
print(mymodel)

myline = np.linspace(0, 5, 100)
plt.scatter(x, y)
plt.plot(myline, mymodel(myline))
plt.show()
```

以下是程序输出，斜率和截距值。图 3.16 显示了程序的绘图；圆点是 x 和 y 值，曲线是最佳多项式曲线。

```
        3         2
0.06481 x - 1.075 x + 3.749 x + 3.556
```

![](img/0af3630b4fb74ae50fd5239700832216_119_0.png)

**图 3.16：** 示例 3.16 的绘图

示例 3.17 展示了一个简单的 Python 最小二乘拟合示例。它首先为 x 值和 y 值创建 Numpy 数组。然后定义一个名为 `func()` 的函数，可用于拟合 x 和 y 值。你可以定义自己的函数。这里是一个简单的指数衰减函数：$y = a * \exp(-b x) + c$。它使用 `optimization.curve_fit()` 函数执行最小二乘拟合，并显示最佳拟合结果。

### 示例 3.17 LSF.PY 程序

```python
# 示例 3.17 最小二乘拟合
import numpy as np
import scipy.optimize as optimization

x = np.array([0,1,2,3,4,5])
y = np.array([100,90,60,30,10,1])

def func(x, a, b, c):
    return a * np.exp(-b * x) + c

popt, pcov = optimization.curve_fit(func, x, y)
print("Best fit a b c: ", popt)
print("Best fit covariance: ", pcov)
```

以下是程序的输出：

```
Best fit a b c:  [ 4.09564212e+02  6.21466356e-02 -3.04106531e+02]
Best fit covariance:  [[ 4.92882349e+05 -8.73845292e+01 -4.95819953e+05]
 [-8.73845292e+01  1.55361498e-02  8.79409202e+01]
 [-4.95819953e+05  8.79409202e+01  4.98815648e+05]]
```

示例 3.18 展示了一个简单的多维线性回归示例。它首先为 $x$ 和 $y$ 值创建 Numpy 数组。请注意 $x$ 数组和 $y$ 数组的格式差异。这里，$x$ 数组是二维的，而 $y$ 数组是一维的。然后，它使用 `LinearRegression()` 函数创建一个线性回归模型，并用 $x$ 数组和 $y$ 数组之间的线性关系拟合该模型。最后，它显示线性回归结果：系数和截距。系数代表直线的斜率。0.9 接近 1，这意味着一条斜率为 45° 的直线。截距代表直线与 y 轴的交点。

### 示例 3.18 MLR.PY 程序

```python
# 示例 3.18 多元线性回归
from sklearn import linear_model
import numpy as np

x = np.array([[0,3,5],[1,4,6],[2,5,7],[3,6,8],[4,7,9]])
y = np.array([3,5,5,6,7])

reg = linear_model.LinearRegression()
reg.fit(x, y)
print('Coefficients: \n', reg.coef_)
print('Intercept: \n', reg.intercept_)
pred = reg.predict([[5,8,10]])
print('Prediction: \n', pred)
```

以下是程序的输出结果：

```
Coefficients:
 [0.3 0.3 0.3]
Intercept:
 0.9999999999999991
Prediction:
 [7.9]
```

## 练习 3.12

修改示例 3.18 中的 Python 程序，使其在 Scikit-Learn 的 Linnurd 数据集上执行多元线性回归；请参阅以下内容：
https://scikit-learn.org/stable/datasets/toy_dataset.html#linnurud-dataset
https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_linnerud.html

示例 3.19 展示了一个简单的 Python 逻辑回归示例。它首先创建名为 x 和 y 的 Numpy 数组，其中包含一系列 X 和 Y 数据点。然后，它使用 `LogisticRegression()` 函数和 `fit()` 函数执行逻辑回归。最后，它预测给定的样本并显示结果。

## 示例 3.19 LOGR.PY 程序

```
#Example 3.19 Logistic Regression
import numpy as np
from sklearn.linear_model import LogisticRegression

X = np.array([[0],[1],[2],[3],[4],[5]])
y = np.array([1,2,3,30,32,31])

clf = LogisticRegression(random_state=0).fit(X, y)
print(clf.predict([[6]]))

print(clf.predict_proba([[6]]))
print(clf.score(X, y))
```

以下是程序的输出结果：

```
[31]
[[0.00111369 0.00810381 0.03285485 0.09764849 0.61051015 0.24976901]]
0.6666666666666666
```

有关线性回归、多元线性回归、非线性回归和逻辑回归的更多详细信息，请访问 Scikit-Learn 库：

```
https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html
https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html
```

## 3.4 无监督学习

无监督学习是一种机器学习技术，它不需要你提供知识来监督模型。模型将自行发现信息。这与监督学习不同，监督学习需要带标签的训练数据来训练模型。当你有大量未标记的数据时，无监督学习非常有用；它可用于聚类、关联、异常检测等应用。聚类意味着将数据点划分为不同的组，称为 *簇*。关联意味着在大型数据集中建立数据点之间的关联。异常检测意味着检测数据集中的异常数据点。这对于发现欺诈交易很有用。

无监督学习包括多种聚类算法，例如以下几种：

- 层次聚类
- K-均值聚类
- K-近邻
- 主成分分析
- 奇异值分解
- 独立成分分析

## K-均值聚类

K-均值聚类是最常用的聚类算法之一。它是一种迭代算法，可帮助你为给定的数据集聚类。

以下是该算法的步骤，如图 3.17 所示：

1.  随机选择 K 个点作为 K 个簇的中心，称为 *质心*。
2.  计算所有质心与数据点之间的距离。根据距离将数据点划分为不同的簇。
3.  计算每个簇所有数据的均值，并将质心移动到簇的新中心。
4.  重复步骤 2 和 3，直到所有簇都清晰分离。

![](img/0af3630b4fb74ae50fd5239700832216_123_0.png)

有关 K-均值聚类的更多详细信息，请参阅以下内容：
https://www.educba.com/k-means-clustering-algorithm/
https://www.edureka.co/blog/k-means-clustering/

示例 3.20 展示了一个简单的 Python K-均值聚类示例。它首先创建一个名为 x 的 Numpy 数组，其中包含两组值。然后，它使用 `KMeans()` 和 `fit()` 函数执行二维 K-均值聚类。最后，它显示聚类结果：两个簇的标签和两个簇的中心，并为给定的样本预测一个结果。

```
Example 3.20 K-means Clustering
from sklearn.cluster import KMeans
import numpy as np

X = np.array([[1, 2, 3], [1, 4, 2], [1, 0, 3], \n              [10, 2, 4], [9, 4, 3], [11, 0, 2]])

kmeans = KMeans(n_clusters=2, random_state=0).fit(X)
print(kmeans.labels_)
print(kmeans.cluster_centers_)
print(kmeans.predict([[12, 3, 1]]))
```

以下是程序的输出结果：

```
[1 1 1 0 0 0]
[[10.          2.          3.        ]
 [ 1.          2.          2.66666667]]
[0]
```

## 练习 3.13

修改示例 3.20 中的 Python 程序，使其使用 Scikit-Learn 的函数 `sklearn.datasets.make_blobs()` 为 K-均值聚类生成样本数据点。有关 `sklearn.datasets.make_blobs()` 的更多信息，请参阅以下链接：
https://scikit-learn.org/stable/modules/generated/sklearn.datasets.make_blobs.html
https://scikit-learn.org/stable/datasets/sample_generators.html#sample-generators

有关 K-均值聚类的更多详细信息，请参阅 Scikit-Learn 库：
https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html

有关无监督学习的更多详细信息，请参阅 Scikit-Learn 库：
https://scikit-learn.org/stable/unsupervised_learning.html

## 3.5 半监督学习

半监督学习介于无监督学习（无标记训练数据）和监督学习（有标记训练数据）之间。当你有少量标记数据和大量未标记数据时，通常使用半监督学习。在半监督学习中，首先使用无监督学习算法将数据划分为不同的簇，然后使用现有的标记数据来标记其余的未标记数据。

为了利用未标记数据，半监督学习至少假设以下关于数据的假设之一：

- **连续性假设：** 彼此更接近的数据点更可能具有相同的标签。
- **簇假设：** 数据可以划分为不同的簇，并且每个簇共享相同的标签。
- **流形假设：** 数据位于比输入空间低得多的维度空间（称为 *流形*）上。这允许学习使用在流形上定义的距离和密度。

以下是半监督学习中使用的四种基本方法：

- **生成模型：** 这些是给定可观测变量和目标变量上联合概率分布的统计模型。
- **低密度分离：** 这试图在数据点（标记或未标记）较少的区域放置边界。
- **基于图的方法：** 这将问题空间建模为一个图。
- **启发式方法：** 这使用一种实用的方法来产生解决方案，这些解决方案可能不是最优的，但在有限的时间范围内是足够的。

以下是半监督学习的三个实际应用：

- **语音分析：** 例如标记音频文件
- **互联网内容分类：** 例如标记网页
- **蛋白质序列分类：** 例如根据氨基酸序列对蛋白质家族进行分类

有关半监督学习的更多详细信息，请访问以下内容：
https://www.geeksforgeeks.org/ml-semi-supervised-learning/
https://scikit-learn.org/stable/modules/semi_supervised.html

示例 3.21 展示了一个简单的 Python 半监督学习示例。它首先创建一个名为 x 的 Numpy 数组，其中包含两组值。然后，它创建一个名为 `labels` 的标签变量。所有数据点都未标记，值为 -1，除了第一个点标记为 0，最后一个点标记为 1。然后，它通过调用 `LabelSpreading()` 函数创建半监督学习模型，通过调用 `label_spread.fit()` 函数训练模型，通过调用 `label_spread.transduction_function` 扩展标签，最后显示标签结果。

```
#Example 3.21 Semi-supervised Learning
import numpy as np
import matplotlib.pyplot as plt
from sklearn.semi_supervised import LabelSpreading
from sklearn.datasets import make_circles

X = np.array([[0,1], [1,1], [2,0], [3,1], [10,5], [11,6], [12,4], [13,5]])
y = np.array([0,0,0,0,1,1,1,1])

labels = np.full(8, -1.)
labels[0] = 0
labels[-1] = 1
print(labels)
```

label_spread = LabelSpreading(kernel='knn', alpha=0.8)
label_spread.fit(X, labels)
output_labels = label_spread.transduction_
print(output_labels)

以下是程序输出，展示了执行 `LabelSpreading()` 函数前后的标签。如你所见，所有数据点都已被正确标记。

```
[ 0. -1. -1. -1. -1. -1. -1.  1.]
[0. 0. 0. 0. 1. 1. 1. 1.]
```

## 练习 3.14

在纸上画出 X 数据点，为每组添加两个点，并相应修改示例 3.20 中的 Python 程序。

## 练习 3.15

在纸上画出 X 数据点，添加第三组点，并相应修改示例 3.20 中的 Python 程序。确保每组中只有一个点被标记。

## 3.6 强化学习

强化学习（RL）是另一种机器学习技术，它使软件代理能够在交互环境中通过试错学习，并利用反馈来最大化累积奖励。你可能在现实生活中已经使用过强化学习；例如，可以使用强化学习来训练狗学习技巧。狗就是软件代理，而环境就是你教它技巧的地方。狗并不理解你希望它做什么；它只是尝试不同的动作，每次当它做出正确的动作时，它就会得到奖励或零食。下一次，狗会学会再次做同样的事情并再次得到零食。这就是训练狗的工作原理，也是强化学习的工作原理。强化学习是当前最热门的研究课题之一。

图 3.18 展示了强化学习的示意图。在这种情况下，代理在环境中采取行动。解释器将这些行动解释为奖励和状态，并将其反馈给代理。代理相应地调整其行动。这个过程会重复多次以最大化奖励。

![](img/0af3630b4fb74ae50fd5239700832216_127_0.png)

图 3.18：强化学习示意图，包括代理、行动、环境、奖励和状态
（来源：https://en.wikipedia.org/wiki/Reinforcement_learning）

强化学习中经常使用一些关键术语，列举如下：

- **环境：** 代理操作的物理世界
- **状态：** 代理的当前情况
- **奖励：** 来自环境的正面或负面反馈
- **策略：** 将代理状态转变为行动的规则
- **价值：** 代理将获得的未来奖励

Q-Learning 和 SARSA（状态-行动-奖励-状态-行动）是两种常用的无模型强化学习算法。Q-Learning 是一种离策略方法，代理基于从另一个策略得出的行动来学习价值。SARSA 是一种在策略方法，它基于从其当前策略得出的当前行动来学习价值。这两种方法实现简单，但缺乏估计未见状态价值的能力。
这可以通过更先进的算法来解决，例如深度 Q 网络（DQN）和深度确定性策略梯度（DDPG）。然而，DQN 只能处理离散的、低维的行动空间。DDPG 通过在高维、连续的行动空间中学习策略来解决这个问题。
以下是强化学习的一些实际应用：

- **游戏：** 强化学习广泛应用于计算机游戏。最好的例子是谷歌的 AlphaGo，它在古老的中国围棋游戏中击败了世界冠军。AlphaGo 并不理解围棋规则；它只是通过多次试错来学习下围棋。
- **机器人学：** 强化学习也广泛应用于机器人学和工业自动化，使机器人能够为自己创建一个高效的自适应控制系统，从自身的经验和行为中学习。
- **自然语言处理：** 强化学习用于文本摘要引擎和对话代理，它们可以从用户交互中学习并随着时间的推移而改进。这在医疗保健和在线股票交易中很常见。

以下是几个流行的强化学习在线平台：

- **DeepMind Lab：** 这是一个开源的 3D 游戏式平台，为强化学习模拟环境而创建。
https://deepmind.com/blog/article/open-sourcing-deepmind-lab

- **Project Malmo：** 这是另一个用于强化学习的实验平台。
https://www.microsoft.com/en-us/research/project/project-malmo/

- **OpenAI Gym：** 这是一个用于构建和比较强化学习算法的工具包。
https://gym.openai.com/

## Q-Learning

Q-learning 是最常用的强化学习算法之一。让我们看一个例子来解释 Q-learning 是如何工作的。以一个简单的路由问题为例，如图 3.19 所示。它包含七个节点（0-6），称为*状态*，目标是选择从起始状态（0）到目标状态（6）的最佳路径。

![](img/0af3630b4fb74ae50fd5239700832216_128_0.png)

**图 3.19：** 一个包含七个状态的简单路由问题，0 为起始状态，6 为目标状态

基于图 3.19，你可以构建一个相应的矩阵 R，它表示从一个状态采取行动到下一个状态的奖励值，如图 3.20 所示。值 0 表示可以从一个状态到达另一个状态，例如，从状态 0 到状态 1，从状态 1 到状态 2，等等。值 -1 表示不可能，例如，从状态 0 到状态 3，或从状态 2 到状态 6，等等。值 100 表示到达目标状态；只有两种可能性，从状态 3 到状态 6，以及从状态 6 到状态 6。

![](img/0af3630b4fb74ae50fd5239700832216_129_0.png)

基于奖励矩阵 R，你也可以构建一个类似的矩阵 Q，并通过使用以下公式迭代更新矩阵 Q 的值：

$$Q(s, a) = R(s, a) + \gamma \times \max(Q(ns, aa))$$

其中：

- $Q(s, a)$ 是状态 $(s)$ 和行动 $(a)$ 处的 Q 矩阵值。
- $R(s, a)$ 是状态 $(s)$ 和行动 $(a)$ 处的 R 矩阵值。
- $\gamma$ 是学习率。
- $Q(ns, aa)$ 是下一个状态 $(ns)$ 和所有行动 $(aa)$ 处的 Q 矩阵值。
- $Max()$ 是获取最大值的函数。

该公式基本上表示，状态 $(s)$ 和行动 $(a)$ 处的矩阵 Q 值等于矩阵 R 中的相应值与学习参数 $\gamma$ 的和，乘以下一个状态所有可能行动的矩阵 Q 的最大值。

示例 3.22 展示了针对上述路由问题的 Q-learning 简单示例。它包含两个程序，`Q_test.py` 和 `Q_Utils.py`。以下是 `Q_test.py` 程序。

## 示例 3.22 Q_TEST.PY 程序

```
#Example 3.22 - Q_test.py
#Modified from:
#https://amunategui.github.io/reinforcement-learning/index.html
#http://firsttimeprogrammer.blogspot.com/2016/09/getting-ai-smarter-
with-q-learning.html
#http://mnemstudio.org/path-finding-q-learning-tutorial.htm
import numpy as np
import pylab as plt
from Q_Utils import *

# Setting up Parameters ======================================
# Create a routing list and set the goal
points_list = [(0,1),(1,2),(1,3),(2,4),(3,5),(3,6)]
goal = 6

# Show the routing graph
showgraph(points_list)

# The number of points of the R matrix
MATRIX_SIZE = 7

# create matrix R
R = createRmat(MATRIX_SIZE,points_list,goal)

# Create matrix Q
Q = np.matrix(np.zeros([MATRIX_SIZE,MATRIX_SIZE]))

# Learning parameter
gamma = 0.8

# Training ======================================
scores = []
for i in range(700):
    #Select a random current_state (starting point)
    current_state = np.random.randint(0, int(Q.shape[0]))
    #Work out all the available next step actions
    available_act = available_actions(R, current_state)
    #Choose a random next step action
    action = sample_next_action(available_act)
    #Update the Q matrix
    score = update(R,Q,current_state,action,gamma)
    scores.append(score)
    print ('Score:', str(score))

print("Trained Q matrix:")
print(Q/np.max(Q)*100)
```

## 测试

```python
current_state = 0
steps = [current_state]

while current_state != goal:

    next_step_index = np.where(Q[current_state,] == np.max(Q[current_state,]))[1]

    if next_step_index.shape[0] > 1:
        next_step_index = int(np.random.choice(next_step_index, size = 1))
    else:
        next_step_index = int(next_step_index)

    steps.append(next_step_index)
    current_state = next_step_index

# 显示结果
print("最有效路径：")
print(steps)

plt.plot(scores)
plt.show()
```

以下是 `Q_Utils.py` 程序，其中包含 Q 学习所需的函数：

```python
# 示例 3.22 - Q_Utils.py
# 修改自：
# https://amunategui.github.io/reinforcement-learning/index.html
# http://firsttimeprogrammer.blogspot.com/2016/09/getting-ai-smarter-with-q-learning.html
# http://mnemstudio.org/path-finding-q-learning-tutorial.htm
import numpy as np
import pylab as plt
import networkx as nx

def showgraph(points_list):
    G=nx.Graph()
    G.add_edges_from(points_list)
    pos = nx.spring_layout(G)
    nx.draw_networkx_nodes(G,pos)
    nx.draw_networkx_edges(G,pos)
    nx.draw_networkx_labels(G,pos)
    plt.show()

def createRmat(MATRIX_SIZE,points_list,goal):
    # 创建 x*y 矩阵
    R = np.matrix(np.ones(shape=(MATRIX_SIZE, MATRIX_SIZE)))
    R *= -1

    # 为路径赋值 0，为目标点赋值 100
    for point in points_list:
        print(point)
        if point[1] == goal:
            R[point] = 100
        else:
            R[point] = 0

        if point[0] == goal:
            R[point[::-1]] = 100
        else:
            # point 的反向
            R[point[::-1]] = 0

    # 添加目标点往返路径
    R[goal,goal] = 100
    print(R)
    return R

def available_actions(R, state):
    current_state_row = R[state,]
    av_act = np.where(current_state_row >= 0)[1]
    return av_act

def sample_next_action(available_act):
    next_action = int(np.random.choice(available_act,1))
    return next_action

def update(R, Q, current_state, action, gamma):

    max_index = np.where(Q[action,] == np.max(Q[action,]))[1]

    if max_index.shape[0] > 1:
        max_index = int(np.random.choice(max_index, size = 1))
    else:
        max_index = int(max_index)
    max_value = Q[action, max_index]

    Q[current_state, action] = R[current_state, action] + gamma * max_value
    print('max_value', R[current_state, action] + gamma * max_value)

    if (np.max(Q) > 0):
        return(np.sum(Q/np.max(Q)*100))
    else:
        return (0)
```

图 3.21 和图 3.22 展示了示例 3.22 的相应输出。

![](img/0af3630b4fb74ae50fd5239700832216_133_0.png)

**图 3.21：** 示例 3.22 的输出，展示了网络图

![](img/0af3630b4fb74ae50fd5239700832216_133_1.png)

**图 3.22：** 示例 3.22 的学习过程

以下是示例的文本输出，展示了从节点 0 到节点 6 的可能路径、带有奖励值的 R 矩阵、训练过程（大部分已省略）以及最终训练好的 Q 矩阵。

```
(0, 1)
(1, 2)
(1, 3)
(2, 4)
(3, 5)
(3, 6)
[[ -1.  0. -1. -1. -1. -1. -1. -1.]
 [  0. -1.  0.  0. -1. -1. -1. -1.]
 [ -1.  0. -1. -1.  0. -1. -1. -1.]
 [ -1.  0. -1. -1. -1.  0. 100. -1.]
 [ -1. -1.  0. -1. -1. -1. -1. -1.]
 [ -1. -1. -1.  0. -1. -1. -1. -1.]
 [ -1. -1. -1.  0. -1. -1. 100. -1.]
 [ -1. -1. -1. -1. -1. -1. -1. -1.]]
max_value 0.0
max_value 0.0
Score: 0
max_value 0.0
max_value 0.0
Score: 0
max_value 0.0
Score: 0
max_value 0.0
Score: 0

... ...

max_value 255.93353860021085
Score: 890.5013677573843
训练好的 Q 矩阵：
[[  0.          64.          0.          0.          0.          0.          0.        ]
 [ 51.2         0.          51.18893731  80.          0.          0.          0.        ]
 [  0.          63.98617164  0.          0.          40.95114985  0.          0.        ]
 [  0.          63.98617164  0.          0.          0.          64.         100.        ]
 [  0.          0.          51.18893731  0.          0.          0.          0.        ]
 [  0.          0.          0.          80.          0.          0.          0.        ]
 [  0.          0.          0.          80.          0.          0.         100.        ]]
最有效路径：
[0, 1, 3, 6]
```

## 练习 3.16

基于示例 3.22 的示例程序，设计你自己的八状态路由图，并相应地修改示例 3.22 的程序来解决你的路由问题。

示例 3.23 展示了一个使用 OpenAI Gym 库的 Python 强化学习简单程序，用于平衡车杆。图 3.23 展示了其输出。

```python
# 示例 3.23 OpenAI Gym CartPole
# https://gym.openai.com/docs/
# https://gym.openai.com/envs/CartPole-v0/

import gym
env = gym.make('CartPole-v0')
for i_episode in range(20):
    observation = env.reset()
    for t in range(100):
        env.render()
        print(observation)
        action = env.action_space.sample()
        observation, reward, done, info = env.step(action)
        if done:
            print("Episode finished after {} timesteps".format(t+1))
            break
env.close()
```

![](img/0af3630b4fb74ae50fd5239700832216_135_0.png)

**图 3.23：** 示例 3.23 的输出，展示了使用强化学习平衡车杆

## 3.7 集成学习

集成学习是一个使用多个学习算法或多个模型的过程，以获得比单个学习算法或模型更好的性能。集成学习主要用于提高分类、回归、预测等应用的性能。

集成学习通常使用两种方法：

- **平均法：** 在此方法中，独立创建多个估计器，然后对其预测进行平均。平均而言，组合估计器通常优于任何单个基础估计器，因为其方差降低了。平均法的例子包括 bagging、随机森林等。
- **提升法：** 此方法按顺序构建基础估计器，并试图减少组合估计器的偏差。通过组合多个弱模型，可以产生一个强大的集成。提升法的例子包括 AdaBoost、梯度提升树等。

有关 Scikit-Learn 库中集成学习的更多详细信息，请访问此页面：

https://scikit-learn.org/stable/modules/ensemble.html

示例 3.24 展示了一个用于鸢尾花分类的 Python 集成学习简单程序。它使用了四种不同的分类器：逻辑回归、随机森林、朴素贝叶斯和 SVM。然后使用 `VotingClassifier` 来选择最佳分类器。

```python
# 示例 3.24 Ensemble1.py
from sklearn import datasets
from sklearn.model_selection import cross_val_score
from sklearn.linear_model import LogisticRegression
from sklearn.naive_bayes import GaussianNB
from sklearn.ensemble import RandomForestClassifier
from sklearn.ensemble import VotingClassifier
from sklearn.svm import SVC

iris = datasets.load_iris()
X, y = iris.data[:, 1:3], iris.target

clf1 = LogisticRegression(random_state=1)
clf2 = RandomForestClassifier(n_estimators=50, random_state=1)
clf3 = GaussianNB()
clf4 = SVC()

eclf = VotingClassifier(
    estimators=[('lr', clf1), ('rf', clf2), ('gnb', clf3), ('svc', clf4)],
    voting='hard')

for clf, label in zip([clf1, clf2, clf3, clf4, eclf], ['Logistic Regression', 'Random Forest', 'naive Bayes', 'SVM', 'Ensemble']):
    scores = cross_val_score(clf, X, y, scoring='accuracy', cv=5)
    print("Accuracy: %0.2f (+/- %0.2f) [%s]" % (scores.mean(), scores.std(), label))
```

以下是程序的输出，展示了每个模型的准确率。

```
Accuracy: 0.95 (+/- 0.04) [Logistic Regression]
Accuracy: 0.94 (+/- 0.04) [Random Forest]
Accuracy: 0.91 (+/- 0.04) [naive Bayes]
Accuracy: 0.95 (+/- 0.04) [SVM]
Accuracy: 0.95 (+/- 0.04) [Ensemble]
```

## 练习 3.17

修改示例 3.24 的 Python 程序，向集成学习中添加另一个分类器，例如 K 近邻 (https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html)。

示例 3.25 展示了一个用于糖尿病数据回归的 Python 集成学习简单程序。它首先加载糖尿病数据集作为 X 和 y，其中 X 包含 442 名糖尿病患者的年龄、性别、体重指数、平均血压和六项血清测量值，y 是响应变量，范围为 25–346；它是基线后一年疾病进展的度量。它使用四种不同的回归器：梯度提升、随机森林、线性回归和 MLP（神经网络）。然后使用 VotingRegressor 来选择最佳回归器。图 3.24 展示了其输出。

## 示例 3.25 Ensemble2.py 程序

```python
# 示例 3.25 Ensemble2.py

import matplotlib.pyplot as plt

from sklearn.datasets import load_diabetes
from sklearn.ensemble import GradientBoostingRegressor
from sklearn.ensemble import RandomForestRegressor
from sklearn.linear_model import LinearRegression
from sklearn.ensemble import VotingRegressor
from sklearn.neural_network import MLPRegressor
```

## 3.8 AutoML

自动化机器学习（AutoML）是将机器学习过程自动化的过程，从原始数据集到可部署的模型，以便轻松解决现实世界的问题。借助AutoML，你无需成为该领域专家即可使用机器学习。

有关AutoML的更多详情，请访问此网站：
https://www.automl.org/automl/

目前有多种AutoML框架可供选择，如下所列：

- **AutoWEKA** 是针对WEKA包的自动化机器学习。
  http://www.cs.ubc.ca/labs/beta/Projects/autoweka/
  https://github.com/automl/pyautoweka
- **Auto-sklearn** 是针对Python Scikit-Learn库的自动化机器学习。
  https://automl.github.io/auto-sklearn/master/
- **TPOT** 代表基于树的流水线优化工具。它建立在Scikit-Learn库之上，使用遗传编程优化机器学习流水线。
  http://epistasislab.github.io/tpot/
- **H2O AutoML** 为H2O平台提供自动化模型选择和集成学习。H2O是一个面向大数据和企业应用的开源机器学习平台。
  http://docs.h2o.ai/h2o/latest-stable/h2o-docs/automl.html
- **TransmogrifAI** 是一个用Scala编写的AutoML库，运行在Apache Spark之上。
  https://github.com/salesforce/TransmogrifAI
- **MLBoX** 是一个包含三个组件的AutoML库：预处理、优化和预测。
  https://github.com/AxeldeRomblay/MLBox

让我们看一些AutoML示例代码，以演示如何使用名为AutoML的AutoML库。你可以使用`pip`命令安装该库，如下所示：

```
pip install automl
```

有关该库的更多详情，请查看以下内容：
https://pypi.org/project/automl/

示例3.26展示了一个使用AutoML库进行波士顿房价回归的简单Python AutoML测试程序。

```
# 示例 3.26 Auto_ml_test.py
from auto_ml import Predictor
from auto_ml.utils import get_boston_dataset

df_train, df_test = get_boston_dataset()

column_descriptions = {
    'MEDV': 'output',
    'CHAS': 'categorical'
}

ml_predictor = Predictor(type_of_estimator='regressor',
                         column_descriptions=column_descriptions)
ml_predictor.train(df_train)
ml_predictor.score(df_test, df_test.MEDV)
```

以下是输出结果：

```
[360] random_holdout_set_from_training_data's score is: -3.019
The number of estimators that were the best for this training dataset: 260
The best score on the holdout set: -3.0164762974861277
Finished training the pipeline!
Total training time:
0:00:02

Here are the results from our GradientBoostingRegressor
predicting MEDV
Calculating feature responses, for advanced analytics.
The printed list will only contain at most the top 100 features.
+---+-------------------+-------------+----------+------------------+------------------+
|   | Feature Name      | Importance  | Delta    | FR_Decrementing  | FR_Incrementing  |
|---|-------------------|-------------|----------|------------------|------------------|
| 12 | CHAS=0.0         | 0.0002      | nan      | nan              | nan              |
|  1 | ZN                | 0.0004      | 11.5619  | -0.0076          | 0.0274           |
| 13 | CHAS=1.0         | 0.0006      | nan      | nan              | nan              |
|  7 | RAD               | 0.0026      | 4.2895   | -0.7435          | 0.1468           |
... ...

************************************************************
Advanced scoring metrics for the trained regression model on this
particular dataset:

Here is the overall RMSE for these predictions:
2.6904150974597933

Here is the average of the predictions:
21.162475591449812

Here is the average actual value on this validation set:
21.488235294117654

Here is the median prediction:
20.198866346944087

Here is the median actual value:
20.15

Here is the mean absolute error:
1.9106331359259123

Here is the median absolute error (robust to outliers):
1.3878228036848688

Here is the explained variance:
0.9027431327637244

Here is the R-squared value:
0.9012960591325954
Count of positive differences (prediction > actual):
46
Count of negative differences:
56
Average positive difference:
1.7571422846991702
Average negative difference:
-2.03671490657645

***********************************
```

# 练习 3.18

修改示例3.26中的Python程序，使用加利福尼亚房价数据集进行回归（https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_california_housing.html）。

## 3.9 PyCaret

PyCaret是Python中一个令人印象深刻的开源机器学习库，它允许你使用多种模型自动分析数据。PyCaret本质上是多个机器学习库（如Scikit-Learn、XGBoost、Microsoft LightGBM、spaCy等）的封装器。PyCaret是一个低代码库，以其易用性和高效性而闻名。

要使用PyCaret库，你需要使用`pip`命令安装该库，如下所示：

```
pip install pycaret
```

示例3.27展示了一个针对鸢尾花数据集的简单Python PyCaret分类演示程序。它非常简单，只需一行代码即可设置分类环境，再用一行代码即可比较所有模型。

```
#示例 3.27 The PyCaret_demo.py
#!pip install pycaret
import pandas as pd
from sklearn import datasets

iris = datasets.load_iris(as_frame=True)
iris.data['Target'] = iris.target
iris = iris.data
iris.head()

from pycaret import classification
classification.setup(data= iris, target='Target')
classification.compare_models()
```

在Google Colab中运行上述代码更为便捷。只需登录Google Colab并加载文件PyCaret_Demo.ipynb。图3.25展示了加载鸢尾花数据集、将其格式化为所需数据框的代码，以及数据的前五行。图3.26展示了设置分类环境和比较模型的代码。结果显示，线性判别分析给出了最佳结果，准确率超过99%。

# 练习 3.19

修改示例3.27的Python PyCaret演示程序，使用乳腺癌数据集进行分类（https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_breast_cancer.html#sklearn.datasets.load_breast_cancer）。

你可以将PyCaret用于分类问题和回归问题。有关PyCaret的更多详情，请参阅以下内容：
https://pycaret.org/
https://pycaret.org/create-model/

## 3.10 LazyPredict

LazyPredict是另一个很酷的库，可以使用一系列算法执行分类和回归。更多详情，请参阅以下内容：
https://github.com/shankarpandala/lazypredict

要安装LazyPredict库，请使用以下命令：

```
pip install lazypredict
```

示例3.28（a, b, c, d 和 e）是一个简单的Python LazyPredict演示示例程序。同样，它可以轻松地在Google Colab上运行。只需前往Google Colab并上传名为lazypredict.ipynb的文件。

示例3.28a展示了代码的第一部分，该部分只是在Google Colab上安装LazyPredict库。

### 示例 3.28A LAZYPREDICT.IPYNB 程序（第1部分）

```
!pip install lazypredict
```

示例 3.28b 是代码的第二部分，以鸢尾花数据集为例，演示如何使用 `LazyClassifier()` 函数进行分类。同样，它非常简单，只需一行代码创建 LazyPredict 分类器，再用一行代码拟合并比较模型。

```
EXAMPLE 3.28B  THE LAZYPREDICT.IPYNB PROGRAM (PART 2)

import lazypredict
from lazypredict.Supervised import LazyClassifier
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split

X, y = load_iris(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=.25, random_state=1)

clf = LazyClassifier()
models, predictions = clf.fit(X_train, X_test, y_train, y_test)
print(models)
```

图 3.27 展示了该程序前两部分的 Google Colab 代码。图 3.28 展示了第二部分分类代码的输出结果。结果显示，LabelSpreading 给出了最佳的分类结果，准确率达到 100%！

![](img/0af3630b4fb74ae50fd5239700832216_145_0.png)

![](img/0af3630b4fb74ae50fd5239700832216_146_0.png)

示例 3.28c 展示了绘制不同模型准确率的代码部分。图 3.29 展示了该绘图的输出结果。

```
EXAMPLE 3.28C THE LAZYPREDICT. IPYNB PROGRAM (PART 3)

import matplotlib.pyplot as plt
plt.figure(figsize=(10, 5))
plt.plot(models.index, models['Accuracy'])
```

![](img/0af3630b4fb74ae50fd5239700832216_146_1.png)

示例 3.28d 展示了如何使用 LazyPredict 进行回归分析。它以加利福尼亚房价数据集为例。

```
EXAMPLE 3.28D  THE LAZYPREDICT.IPYNB PROGRAM (PART 4)

import lazypredict
from lazypredict.Supervised import LazyRegressor
from sklearn import datasets
from sklearn.utils import shuffle
import numpy as np
from sklearn.datasets import fetch_california_housing

X, y = fetch_california_housing(return_X_y=True, as_frame=True)
X_train, X_test, y_train, y_test = train_test_split(X, y,test_size=.1,random_state =1)

reg = LazyRegressor()
models, predictions = reg.fit(X_train, X_test, y_train, y_test)
print(models)
```

图 3.30 展示了加利福尼亚房价数据集的 Google Colab 回归代码和输出结果。结果显示，XGBRegressor 的 R 平方值最高，为 0.84，而 GaussianProcessRegressor 的 R 平方值最低，为 -4467.92。

![](img/0af3630b4fb74ae50fd5239700832216_147_0.png)

示例 3.28e 绘制了不同模型的 R 平方值。图 3.31 展示了不同模型 R 平方值的绘图。

```
EXAMPLE 3.28E  THE LAZYPREDICT.IPYNB PROGRAM (PART 5)

import matplotlib.pyplot as plt
plt.figure(figsize=(10, 5))
plt.plot(models.index, models['R-Squared'], '-s')
```

![](img/0af3630b4fb74ae50fd5239700832216_148_0.png)

图 3.31：不同模型的 R 平方值绘图

```
EXERCISE 3.20

使用不同的数据集修改示例 3.28 中的 Python 程序，进行分类任务。
```

```
EXERCISE 3.21

使用不同的数据集修改示例 3.28 中的 Python 程序，进行回归任务。
```

## 3.11 总结

本章全面概述了机器学习。机器学习是人工智能的一个重要方面，可分为监督学习、无监督学习、半监督学习和强化学习。

监督学习通常可分为分类和回归。分类是指预测数据所属的类别或类型。常用的分类算法包括支持向量机、朴素贝叶斯、线性判别分析、决策树、随机森林、K 近邻、神经网络等。回归是指预测给定输入值集合的输出值。

无监督学习主要用于数据聚类，K 均值聚类是一种流行的算法。

半监督学习介于监督学习和无监督学习之间。当你拥有少量标记数据和大量未标记数据时，通常使用半监督学习。

强化学习涉及在交互式环境中通过试错进行学习，利用反馈来最大化累积奖励。Q 学习是最常用的强化学习算法之一。

集成学习使用多个学习算法或多个模型，以获得比单个学习算法或模型更好的性能。

AutoML、PyCaret 和 LazyPredict 是一些流行的库，它们可以自动使用多种学习算法来分析数据。

## 3.12 章节复习题

- Q3.1. 什么是机器学习？
- Q3.2. 什么是监督学习？
- Q3.3. 监督学习中的分类和回归有什么区别？
- Q3.4. 什么是 SVM？它可以用来做什么？
- Q3.5. 什么是朴素贝叶斯，它是如何工作的？
- Q3.6. 什么是线性判别分析，什么是主成分分析？
- Q3.7. 决策树和随机森林有什么区别？
- Q3.8. K 近邻是如何工作的？
- Q3.9. 什么是无监督学习？
- Q3.10. 什么是 K 均值聚类？
- Q3.11. 什么是半监督学习？
- Q3.12. 什么是强化学习，它可以用来做什么？
- Q3.13. 什么是 Q 学习？
- Q3.14. 什么是集成学习？
- Q3.15. AutoML、PyCaret 和 LazyPredict 库是什么？

# 第 4 章
## 深度学习

> “我们的智能使我们成为人类，而人工智能是这种品质的延伸。”
> ——杨立昆（法国计算机科学家）

## 章节大纲

1. 4.1. 引言
2. 4.2. 人工神经网络
3. 4.3. 卷积神经网络
4. 4.4. 循环神经网络
5. 4.5. Transformer 模型
6. 4.6. 图神经网络
7. 4.7. 贝叶斯神经网络
8. 4.8. 元学习
9. 4.9. 总结
10. 4.10. 章节复习题

## 4.1 引言

自 2012 年 AlexNet 赢得著名的 ImageNet 挑战赛以来，深度学习就吸引了全世界的关注。从那时起，深度学习一直是人工智能领域最热门的研究课题。你今天听到的大多数人工智能研究新闻都是基于深度学习的。

深度学习在很大程度上被认为是机器学习的一个子集，它建立在传统的人工神经网络之上。如图 4.1（左）所示，传统的人工神经网络通常有一个输入层、一个输出层和一个隐藏层。它们只有一个隐藏层的原因是，随着隐藏层数量的增加，复杂性也会增加，这使得计算变得不稳定且不可能实现。深度学习神经网络有一个输入层、一个输出层和多个隐藏层。由于算法的改进和计算能力的提高，深度学习神经网络可以拥有多个隐藏层。

![](img/0af3630b4fb74ae50fd5239700832216_151_0.png)

深度学习神经网络通常可分为两种类型：

- 卷积神经网络
- 循环神经网络

卷积神经网络主要用于图像，而循环神经网络主要用于序列数据，如文本和时间序列。

深度学习可以追溯到 1989 年，当时杨立昆和他的同事提出了一种卷积神经网络的结构，称为 LeNet。LeNet 成功地应用于手写数字识别。

2010 年，斯坦福大学的李飞飞教授创建了 ImageNet (http://image-net.org/)，这是最大的图像数据库，包含超过 1400 万张日常物品的图像，分为超过 20,000 个类别，如猫、狗、汽车、桌子、椅子等。ImageNet 随后启动了一项名为 ImageNet 大规模视觉识别挑战赛 (ILSVRC) 的年度图像分类挑战赛。ImageNet 挑战赛仅使用 1,000 个类别。比赛从 2010 年持续到 2017 年，2017 年后转移到 Kaggle (https://www.kaggle.com/c/imagenet-object-localization-challenge)。

突破发生在 2012 年，当时多伦多大学的 Alex Krizhevsky、Ilya Sutskever 和 Geoffrey Hinton 开发了 AlexNet。AlexNet以85%的惊人前五名准确率赢得了比赛。第二名的结果远落后于它，仅为74%。

在图像分类中，前一准确率是指最佳预测必须与预期答案匹配的准确率。前五准确率意味着前五个答案中的每一个都有最高的概率与预期答案匹配。

原始AlexNet论文的关键发现是，模型的深度对其高性能至关重要。这在计算上代价高昂，但通过在训练期间使用图形处理单元（GPU）使其变得可行。

杰弗里·辛顿、杨立昆和约书亚·本吉奥，一位加拿大计算机科学家，有时被称为人工智能之父或深度学习之父，以表彰他们在深度学习方面的工作。

2014年，克里斯蒂安·塞格迪和谷歌的同事们凭借其GoogLeNet模型在目标检测方面取得了顶尖成果，该模型使用了inception模块和架构。这种方法在其2014年题为“用卷积更深入”的论文中进行了描述。GoogLeNet（后来被称为Inception）成为最接近的神经网络对应物，前五错误率为6.66%。牛津视觉几何组（VGG）的卡伦·西蒙尼安和安德鲁·齐瑟曼凭借其VGG模型在图像分类和定位方面取得了顶尖成果。VGG以7.3%的前五错误率位居第二。人类在ImageNet数据分类上的最佳错误率为5.1%。

2015年，何恺明和微软研究院的同事们使用其残差网络（ResNet）在目标检测和带定位的目标检测任务中取得了顶尖成果。ResNet超越了人类识别能力，以3.7%的前五错误率对图像进行了分类。

EfficientNet声称在2019年实现了97.1%的前五分类准确率。图4.2展示了由Papers with Code发布的ImageNet图像分类的最新技术水平。

![](img/0af3630b4fb74ae50fd5239700832216_152_0.png)

**图4.2：** ImageNet图像分类的最新技术水平（来源：https://paperswithcode.com/sota/image-classification-on-imagenet）

图4.3展示了传统机器学习算法、传统神经网络（也称为浅层神经网络）以及深度学习神经网络的典型性能。
最初，当数据较少时，传统机器学习算法非常高效且有效。但当数据量达到数百万时，它们的性能达到平台期，即使数据规模增加，性能也保持稳定水平。传统神经网络在数据集更大时表现更好，但最终也会在某个点达到平台期。只有深度学习神经网络随着数据规模的增加而持续提升性能。这就是为什么深度学习神经网络吸引了大量研究关注的原因。

![](img/0af3630b4fb74ae50fd5239700832216_153_0.png)

**图4.3：** 传统机器学习算法、传统神经网络和深度学习神经网络相对于数据的典型性能

## 4.2 人工神经网络

当我们谈论深度学习神经网络时，我们必须从传统神经网络（NNs）开始，它们也被称为*人工神经网络*（ANNs）。传统神经网络是人类大脑中生物神经网络的计算机模拟。神经网络的概念最初由美国神经生理学家沃伦·麦卡洛克和美国逻辑学家沃尔特·皮茨于1943年提出。生物神经网络是一个由相互连接的神经元组成的网络。生物神经元通常由细胞体、树突和轴突组成。细胞体也称为*胞体*，而树突和轴突是从其延伸出的丝状物。树突通常从胞体延伸几百微米，而轴突可长达一米。轴突末端是轴突末梢，每个末梢通过突触与另一个神经元连接。对于每个神经元，树突是来自其他神经元的输入，轴突是向其他神经元的输出。人类大脑通常有1000亿个神经元。

神经元有三种类型：感觉神经元对触觉、声音或光等刺激做出反应，并将信号发送到大脑。运动神经元接收来自大脑的信号以控制肌肉。中间神经元将神经元与其他神经元连接起来。

与生物神经元类似，人工神经元也有输入和输出，如图4.4所示。人工神经元接收输入信号，将它们乘以权重，将它们相加，然后将它们传递给非线性激活函数进行输出。节点的激活函数将该节点的输出定义为输入或一组输入的函数。与生物神经网络类似，人工神经网络由相互连接的人工神经元组成。它们通常有三层，如图4.4所示：输入层、输出层和隐藏层。它们只有一个隐藏层的原因是，随着层数的增加，计算复杂性也会增加。

![](img/0af3630b4fb74ae50fd5239700832216_154_0.png)

**图4.4：** 生物神经元与人工神经元，以及生物神经网络与人工神经网络

要训练人工神经网络，我们首先随机初始化神经网络的权重，然后向网络提供一组具有特定输入和输出的训练数据。每次网络从输入产生输出时，它使用损失函数将计算出的输出与期望输出进行比较，然后将差异（称为*误差*）返回给网络以相应地调整权重。这称为*反向传播*，是“误差反向传播”的简称。权重根据误差使用一种称为*梯度下降*的方法进行调整，该方法计算误差相对于神经网络权重的梯度，并调整权重以减少误差。然后重复此过程多次，直到神经网络权重稳定。训练人工神经网络本质上是一个优化问题。

梯度下降是一种常用的迭代优化算法，用于寻找函数的局部最小值。其思想是沿着梯度的反方向重复采取步骤，梯度给出了最陡下降的方向。这就像从山顶向下走，寻找一条探索底部的路。标准梯度下降遵循最陡下降的路径，容易陷入局部最小值。随机梯度下降是梯度下降的一个变体，它通过向路径添加随机性来解决这个问题，如图4.5所示。因此，随机梯度下降比梯度下降收敛（达到全局最小值）得更快。

![](img/0af3630b4fb74ae50fd5239700832216_155_0.png)

**图4.5：** 梯度下降和随机梯度下降的路径

训练后，你可以向网络提供一组未见过的数据作为输入，网络将给你一个预测输出。人工神经网络通常需要大量训练且训练时间很长，但一旦训练完成，它们可以非常快速地产生结果。

美国心理学家弗兰克·罗森布拉特于1958年在纽约州布法罗市康奈尔大学康奈尔航空实验室工作时，开发了第一个称为感知器的人工神经网络。感知器是一种基于生物神经网络的电子设备，具有学习能力。感知器的主要目标是识别不同的模式。

示例4.1展示了一个使用单个神经元的简单Python示例。它有两个输入和一个输出，并执行输入的逻辑与运算。

## 示例 4.1 NEURON.PY 程序

```python
#Example 4.1 Neuron.py

from numpy import exp, array, random, dot

#Set up parameters ==========================================
inputs = array([[0, 0], [1, 1], [1, 0], [0, 1]])
outputs = array([[0, 1, 1, 1]]).T
random.seed(1)
weights = 2 * random.random((2, 1)) - 1

#Define a Single Neuron function ============================
def neuron(inputs, weights):
    output = 1 / (1 + exp(-(dot(inputs, weights))))
    return output

#Train the Neuron ===========================================
for iteration in range(50000):
    output = 1 / (1 + exp(-(dot(inputs, weights))))
    weights += dot(inputs.T, (outputs - output) * output * (1 - output))

#Test the Neuron ============================================
x = array([1, 0])
print(neuron(x, weights))
```

## 练习 4.1

修改示例 4.1 中的 Python 程序，使其对输入执行逻辑或运算。

示例 4.2 展示了一个使用 Scikit-Learn 库的 Python 多层感知器。它有两个输入和一个输出，并执行输入的逻辑与运算。

## 示例 4.2 MLP.PY 程序

```python
#Example 4.2 Multiple Layer Perceptron
#https://scikit-learn.org/stable/modules/neural_networks_supervised.html
from sklearn.neural_network import MLPClassifier
X = [[0., 0.], [1., 1.], [0., 1.], [1., 0.]]
y = [0, 1, 1, 1]
clf = MLPClassifier(solver='lbfgs', alpha=1e-5,
                    hidden_layer_sizes=(5, 2), random_state=1)
clf.fit(X, y)
print(clf.predict([[2., 2.], [-1., -2.]]))
print([coef.shape for coef in clf.coefs_])
```

## 练习 4.2

修改示例 4.2 中的 Python 程序，使其具有三个输入，而不是两个输入。

示例 4.3 展示了一个用于乳腺癌分类的简单 Keras 多层感知器。它有一个输入层、一个包含 10 个神经元的隐藏层（密集层）和一个输出层。密集层是一种神经网络层，其中密集层中的每个神经元都从其前一层的所有神经元接收输入。

## 示例 4.3 MPL2.PY 程序

```python
#Example 4.4 Multiple Layer Perceptron Classification
from keras.models import Sequential
from keras.layers import Activation, Dense
from keras import optimizers
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split

whole_data = load_breast_cancer()
X_data = whole_data.data
y_data = whole_data.target
X_train, X_test, y_train, y_test = train_test_split(X_data, y_data,
test_size = 0.3, random_state = 7)

features = X_train.shape[1]

#MPL 3-layer Model ==========================================
model = Sequential()
model.add(Dense(10, activation='relu', input_shape=[X_train
.shape[1]]))
model.add(Dense(10, activation='relu'))
model.add(Dense(1))
print(model.summary())
print(model.get_config())

model.compile(optimizer = 'adam', loss = 'mean_squared_error',
metrics = ['mse'])
model.fit(X_train, y_train, batch_size = 50, validation_split=0.2,
epochs = 100, verbose = 1)

results = model.evaluate(X_test, y_test)

print('loss: ', results[0])
print('accuracy: ', results[1])
```

## 练习 4.3

修改示例 4.3 中的 Python 程序，使其密集层使用五个神经元，而不是十个神经元。比较性能，例如训练时间和准确率。

有关传统神经网络（也称为多层感知器）的更多信息，请查看以下链接：

- https://scikit-learn.org/stable/modules/neural_networks_supervised.html
- https://scikit-neuralnetwork.readthedocs.io/en/latest/module_mlp.html
- https://docs.oracle.com/javase/8/docs/technotes/guides/swing/index.html
- https://keras.io/guides/sequential_model/

## 4.3 卷积神经网络

卷积神经网络（CNN，或 ConvNet）可能是应用最广泛的深度学习神经网络。CNN 主要用于图像分析，例如图像分类、目标检测和图像分割。它也可用于推荐系统、自然语言处理、脑机接口和金融时间序列。迄今为止，已经开发了许多 CNN，例如 LeNet、AlexNet、GoogLeNet（现为 Inception）、VGG、ResNet、DenseNet、MobileNet、EfficientNet、YOLO 等。

图 4.6 展示了一个典型的卷积神经网络架构，包含输入层、卷积层、池化层（子采样或下采样）、激活层、全连接层和输出层。

![](img/0af3630b4fb74ae50fd5239700832216_159_0.png)

**图 4.6：** 典型的卷积神经网络架构
（来源：https://en.wikipedia.org/wiki/Convolutional_neural_network）

**输入层** 这是接收图像作为输入的层。对于灰度手写数字图像，其尺寸通常为 32 × 32 × 1，对于彩色照片图像，则为 224 × 224 × 3。

**卷积层** 这是卷积神经网络的核心结构。它使用特征滤波器（也称为 *核*）从输入中提取特征信息。图 4.7a 展示了一些常用的图像滤波器或图像核，它们可以对输入图像执行锐化、模糊和边缘检测。图 4.7b 展示了图像和核的卷积过程。卷积过程本质上是将图像矩阵值与核值进行逐元素乘积，然后将所有值相加得到卷积结果。

**池化层** 池化层是 CNN 的另一个核心结构。池化层用于下采样。最大池化是最常用的池化方式。如图 4.8 所示，最大池化将输入图像划分为一系列不重叠的矩形区域，并输出每个子区域的最大值。在此示例中，一个 4 × 48 × 8 的图像通过一个 2 × 2 的窗口（步幅为 2）进行了映射。在 2 × 2 的窗口内，每个区域（2 × 2）通过选择最大值被合并为单个像素。这样，整个 4 × 4 的图像被下采样为 2 × 2 的图像。另一种常用的池化是平均池化。

**激活层** 节点的激活函数将该节点的输出定义为输入或一组输入的函数。有三种常用的激活函数：修正线性单元（ReLU）、双曲正切和 Sigmoid 函数，如图 4.9 所示。在深度学习中，ReLU 通常是首选，因为它使神经网络训练速度更快。

![](img/0af3630b4fb74ae50fd5239700832216_160_0.png)

**图 4.7a：** 常用的图像卷积滤波器（核）
（来源：https://en.wikipedia.org/wiki/Kernel_(image_processing)）

**全连接层** 经过几个卷积层和最大池化层后，神经网络中的高级推理通过全连接层完成。全连接层中的神经元与前一层的所有激活值都有连接，如常规（非卷积）人工神经网络所示。全连接层也称为 *密集层*。

**Dropout 层** Dropout 层会丢弃神经网络中的一些节点以防止过拟合。Dropout 层可以与大多数类型的层一起使用，通常在全连接层之后。

**输出层** 该层给出 CNN 的最终输出。对于分类神经网络，输出数量取决于类别数量。对于回归神经网络，只有一个输出，是一个浮点数（带小数点的数字）。

![](img/0af3630b4fb74ae50fd5239700832216_161_0.png)

图 4.7b：图像和核的卷积过程

![](img/0af3630b4fb74ae50fd5239700832216_161_1.png)

图 4.8：使用 2×2 滤波器和步幅 = 2 的最大池化

（来源：https://en.wikipedia.org/wiki/Convolutional_neural_network）

![](img/0af3630b4fb74ae50fd5239700832216_162_0.png)

图 4.9：常用的激活函数
（来源：https://stanford.edu/~shervine/teaching/cs-230/cheatsheet-recurrent-neural-networks#architecture）

以下链接展示了一个使用 Keras 实现的简单 CNN 示例。
https://github.com/buomsoo-kim/Easy-deep-learning-with-Keras/blob/master/2.%20CNN/1-Basic-CNN/1-basic-cnn.py

### 4.3.1 LeNet、AlexNet、GoogLeNet

LeNet，通常称为 LeNet-5，可能是最著名的第一代卷积神经网络。由 Yann LeCun 及其同事于 1989 年开发，LeNet 是一个七层的卷积神经网络。LeNet 以对手写数字进行分类而闻名，输入图像的尺寸必须为 28（高）× 28（宽）× 1（通道）。详情请参阅以下 LeNet 官方网站。

http://yann.lecun.com/exdb/lenet/

AlexNet 是一个卷积神经网络，由 Alex Krizhevsky 与 Ilya Sutskever 和 Geoffrey Hinton 合作开发。Krizhevsky 当时是 Geoffrey Hinton 的博士研究生。

AlexNet 在 2012 年 9 月 30 日赢得 ImageNet 大规模视觉识别挑战赛后声名鹊起。它取得了 15.3% 的 top-5 错误率，比第二名低了 10 个百分点以上。

AlexNet 有八层；前五层是卷积层，后接最大池化层，最后三层是全连接层。它被分为两个分支，为两个 GPU 设计。它还使用了非饱和 ReLU 激活函数，其训练性能优于双曲正切（Tanh）和 Sigmoid 激活函数。AlexNet 总共有大约 6100 万个参数和超过 6 亿个连接。

图4.10展示了来自missinglink.ai网站的AlexNet架构。AlexNet接收尺寸为224（高度）× 224（宽度）× 3（通道）的输入图像。

![](img/0af3630b4fb74ae50fd5239700832216_163_0.png)

**图4.10：** 来自missinglink.ai网站的AlexNet架构
（来源：https://missinglink.ai/guides/convolutional-neural-networks/convolutional-neural-network-architecture-forging-pathways-future/）

请参阅以下链接获取AlexNet原始论文，该论文被认为是计算机视觉领域最具影响力的论文之一。根据谷歌学术统计，AlexNet原始论文已被引用超过70,000次。

https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks.pdf

GoogLeNet，现称为Inception，是另一个令人印象深刻的深度学习神经网络。Inception v3是谷歌Inception卷积神经网络的第三版。GoogLeNet接收尺寸为224（高度）× 224（宽度）× 3（通道）的输入图像，而Inception接收尺寸为299（高度）× 299（宽度）× 3（通道）的输入图像。

与AlexNet相比，Inception引入了Inception模块的概念，该模块执行不同大小的卷积并将滤波器拼接起来供下一层使用，如图4.11所示。Inception v3有48层和2400万个参数。尽管Inception的层数比AlexNet多，但其参数数量却少得多。

![](img/0af3630b4fb74ae50fd5239700832216_164_0.png)

图4.11：Inception v3架构示意图

更多详情，请查阅GoogLeNet原始论文：
https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/43022.pdf
https://cloud.google.com/tpu/docs/inception-v3-advanced

示例4.4展示了LeNet-5深度学习神经网络的Keras实现及其模型摘要输出。

```
#示例4.4 LeNet-5 Keras
from keras.models import Sequential
from keras.layers import Dense, Conv2D, Flatten,AveragePooling2D
from keras import optimizers

model = Sequential()
model.add(Conv2D(filters=6, kernel_size=(3, 3), activation='relu', input_shape=(32,32,1)))
model.add(AveragePooling2D())
model.add(Conv2D(filters=16, kernel_size=(3, 3), activation='relu'))
model.add(AveragePooling2D())
model.add(Flatten())
model.add(Dense(units=120, activation='relu'))
model.add(Dense(units=84, activation='relu'))
model.add(Dense(units=10, activation = 'softmax'))
model.summary()
```

以下是输出结果：

```
Using TensorFlow backend.
Model: "sequential_1"
_________________________________________________________________
Layer (type)                 Output Shape              Param #   
=================================================================
conv2d_1 (Conv2D)            (None, 30, 30, 6)         60        
_________________________________________________________________
average_pooling2d_1 (Average (None, 15, 15, 6)         0         
_________________________________________________________________
conv2d_2 (Conv2D)            (None, 13, 13, 16)        880       
_________________________________________________________________
average_pooling2d_2 (Average (None, 6, 6, 16)          0         
_________________________________________________________________
flatten_1 (Flatten)          (None, 576)               0         
_________________________________________________________________
dense_1 (Dense)              (None, 120)               69240     
_________________________________________________________________
dense_2 (Dense)              (None, 84)                10164     
_________________________________________________________________
dense_3 (Dense)              (None, 10)                850       
=================================================================
Total params: 81,194
Trainable params: 81,194
Non-trainable params: 0
_________________________________________________________________
```

### 练习4.4

修改示例4.4中的Python LeNet程序，使用不同数量的滤波器，并观察这如何影响总参数数量。

示例4.5展示了AlexNet深度学习神经网络的Keras实现及其模型摘要输出。

## 示例4.5 ALEXNET.PY程序

```
#示例4.5 使用Keras实现AlexNet
#修改自：
#https://engmrk.com/alexnet-implementation-using-keras/

import keras
from keras.models import Sequential
from keras.layers import Dense, Dropout, Flatten, Conv2D, MaxPooling2D
from keras.layers.normalization import BatchNormalization

#创建AlexNet模型
model = Sequential()

# 第1个卷积层
model.add(Conv2D(filters=96, input_shape=(224,224,3), kernel_size=(11,11), activation='relu', strides=(4,4), padding='valid'))
model.add(MaxPooling2D(pool_size=(2,2), strides=(2,2), padding='valid'))

# 第2个卷积层
model.add(Conv2D(filters=256, kernel_size=(11,11), activation='relu', strides=(1,1), padding='valid'))
model.add(MaxPooling2D(pool_size=(2,2), strides=(2,2), padding='valid'))

# 第3个卷积层
model.add(Conv2D(filters=384, kernel_size=(3,3), activation='relu', strides=(1,1), padding='valid'))

# 第4个卷积层
model.add(Conv2D(filters=384, kernel_size=(3,3), activation='relu', strides=(1,1), padding='valid'))

# 第5个卷积层
model.add(Conv2D(filters=256, kernel_size=(3,3), activation='relu', strides=(1,1), padding='valid'))
model.add(MaxPooling2D(pool_size=(2,2), strides=(2,2), padding='valid'))

# 第1个全连接层
model.add(Flatten())
model.add(Dense(4096, activation='relu', input_shape=(224*224*3,)))
model.add(Dropout(0.4))

# 第2个全连接层
model.add(Dense(4096,activation='relu'))
model.add(Dropout(0.4))

# 第3个全连接层
model.add(Dense(1000,activation='relu'))
model.add(Dropout(0.4))

# 输出层
model.add(Dense(17,activation='softmax'))

model.summary()

# 编译模型
model.compile(loss=keras.losses.categorical_crossentropy, optimizer='adam', metrics=["accuracy"])

# 训练模型
#model.fit()

# 使用模型进行预测
#model.evaluate()
```

以下是输出结果：

```
Using TensorFlow backend.
Model: "sequential_1"
_________________________________________________________________
Layer (type)                 Output Shape              Param #   
=================================================================
conv2d_1 (Conv2D)            (None, 54, 54, 96)        34944     
_________________________________________________________________
max_pooling2d_1 (MaxPooling2 (None, 27, 27, 96)        0         
_________________________________________________________________
conv2d_2 (Conv2D)            (None, 17, 17, 256)       2973952   
_________________________________________________________________
max_pooling2d_2 (MaxPooling2 (None, 8, 8, 256)         0         
_________________________________________________________________
conv2d_3 (Conv2D)            (None, 6, 6, 384)         885120    
_________________________________________________________________
conv2d_4 (Conv2D)            (None, 4, 4, 384)         1327488   
_________________________________________________________________
conv2d_5 (Conv2D)            (None, 2, 2, 256)         884992    
_________________________________________________________________
max_pooling2d_3 (MaxPooling2 (None, 1, 1, 256)         0         
_________________________________________________________________
flatten_1 (Flatten)          (None, 256)               0         
_________________________________________________________________
dense_1 (Dense)              (None, 4096)              1052672   
_________________________________________________________________
dropout_1 (Dropout)          (None, 4096)              0         
_________________________________________________________________
dense_2 (Dense)              (None, 4096)              16781312  
_________________________________________________________________
dropout_2 (Dropout)          (None, 4096)              0         
_________________________________________________________________
dense_3 (Dense)              (None, 1000)              4097000   
_________________________________________________________________
dropout_3 (Dropout)          (None, 1000)              0         
_________________________________________________________________
dense_4 (Dense)              (None, 17)                17017     
=================================================================
Total params: 28,054,497
Trainable params: 28,054,497
Non-trainable params: 0
_________________________________________________________________
```

## 练习 4.5

修改示例 4.5 中的 Python AlexNet 程序，使用不同数量的全连接层单元，并观察这如何影响总参数数量。

示例 4.6 展示了一段 Python 代码，它可以加载 Google Inception V3 模型，并使用 Keras 内置函数显示模型摘要。只需三行代码！

## 示例 4.6 INCEPT.PY 程序

```python
#Example 4.6
from tensorflow.keras.applications import inception_v3

# init the models
model = inception_v3.InceptionV3(weights='imagenet')
print(model.summary())
```

以下是截断的输出，显示了前几层和最后几层：

Model: "inception_v3"

| 层 (类型) | 输出形状 | 参数数量 | 连接到 |
| :--- | :--- | :--- | :--- |
| input_1 (InputLayer) | [(None, 299, 299, 3)] | 0 | |
| conv2d (Conv2D) | (None, 149, 149, 32) | 864 | input_1[0][0] |
| ... ... | | | |
| mixed10 (Concatenate) | (None, 8, 8, 2048) | 0 | activation_85[0][0]<br>mixed9_1[0][0]<br>concatenate_1[0][0]<br>activation_93[0][0] |
| avg_pool (GlobalAveragePooling2D) | (None, 2048) | 0 | mixed10[0][0] |
| predictions (Dense) | (None, 1000) | 2049000 | avg_pool[0][0] |
| 总参数: 23,851,784 | | | |
| 可训练参数: 23,817,352 | | | |
| 不可训练参数: 34,432 | | | |
| None | | | |

示例 4.7 展示了一段 Python 代码，你可以用它来创建一个简单的自定义深度学习神经网络，并输出模型摘要。它包含一个输入层 (28, 28, 1)、一个卷积层、一个最大池化层、一个丢弃层、一个展平层、一个全连接层和一个输出层。全连接层是一种神经网络层，其中该层的每个神经元都从其前一层的所有神经元接收输入。展平层将数据展平为一维数组，这通常在卷积神经网络中用于全连接层之前。

```python
#Example 4.7

from keras.models import Sequential
from keras.layers import Dense, Dropout, Flatten
from keras.layers.convolutional import Conv2D, MaxPooling2D
# Create model
model = Sequential()
model.add(Conv2D(32, (5, 5), input_shape=(28, 28, 1),
activation='relu'))
model.add(MaxPooling2D())
model.add(Dropout(0.2))
model.add(Flatten())
model.add(Dense(128, activation='relu'))
model.add(Dense(2, activation='softmax'))
# Compile model
model.compile(loss='categorical_crossentropy', optimizer='adam',
metrics=['accuracy'])
print(model.summary())
```

这是该示例的输出，显示了自定义神经网络的摘要：

```
Using TensorFlow backend.
Model: "sequential_1"
_________________________________________________________________
Layer (type)                 Output Shape              Param #   
=================================================================
conv2d_1 (Conv2D)            (None, 24, 24, 32)        832       
_________________________________________________________________
max_pooling2d_1 (MaxPooling2 (None, 12, 12, 32)        0         
_________________________________________________________________
dropout_1 (Dropout)          (None, 12, 12, 32)        0         
_________________________________________________________________
flatten_1 (Flatten)          (None, 4608)              0         
_________________________________________________________________
dense_1 (Dense)              (None, 128)               589952    
_________________________________________________________________
dense_2 (Dense)              (None, 2)                  258      
=================================================================
Total params: 591,042
Trainable params: 591,042
Non-trainable params: 0
_________________________________________________________________
None
```

## 练习 4.6

修改示例 4.7 中的 Python 程序，在展平层之前添加另一个 Conv2D、MaxPooling 和 Dropout 层。比较参数数量。

示例 4.8 展示了加载 MNIST 手写图像并显示它们的 Python 代码。

## 示例 4.8 MNIST.PY 程序

```python
#Example 4.8

from keras.datasets import mnist
import matplotlib.pyplot as plt

# load data
(X_train, y_train), (X_test, y_test) = mnist.load_data()
# plot 4 images as gray scale
plt.subplot(141)
plt.imshow(X_train[0])
plt.subplot(142)
plt.imshow(X_train[1])
plt.subplot(143)
plt.imshow(X_train[2])
plt.subplot(144)
plt.imshow(X_train[3])
plt.show()
```

图 4.12 显示了 MNIST 手写图像的一些样本图像。示例 4.9 展示了之前代码的改进版本。它创建了一个简单的深度学习神经网络，用于对 MNIST 手写数字进行分类。

![](img/0af3630b4fb74ae50fd5239700832216_171_0.png)

图 4.12：MNIST 手写数字图像的样本图像

## 示例 4.9 MNIST2.PY 程序

```python
#Example 4.9

# Simple CNN for the MNIST Dataset
from keras.datasets import mnist
from keras.models import Sequential
from keras.layers import Dense, Dropout, Flatten
from keras.layers.convolutional import Conv2D, MaxPooling2D
from keras.utils import np_utils
# load data
(X_train, y_train), (X_test, y_test) = mnist.load_data()
# plot 4 images as gray scale
plt.subplot(141)
plt.imshow(X_train[0])
plt.subplot(142)
plt.imshow(X_train[1])
plt.subplot(143)
plt.imshow(X_train[2])
plt.subplot(144)
plt.imshow(X_train[3])
plt.show()

# reshape to be [samples][width][height][channels]
X_train = X_train.reshape((X_train.shape[0], 28, 28, 1)).astype('float32')
X_test = X_test.reshape((X_test.shape[0], 28, 28, 1)).astype('float32')
# normalize inputs from 0-255 to 0-1
X_train = X_train / 255
X_test = X_test / 255
# one hot encode outputs
y_train = np_utils.to_categorical(y_train)
y_test = np_utils.to_categorical(y_test)
num_classes = y_test.shape[1]
# Create model
model = Sequential()
model.add(Conv2D(32, (5, 5), input_shape=(28, 28, 1),
    activation='relu'))
model.add(MaxPooling2D())
model.add(Dropout(0.2))
model.add(Flatten())
model.add(Dense(128, activation='relu'))
model.add(Dense(num_classes, activation='softmax'))
# Compile model
model.compile(loss='categorical_crossentropy', optimizer='adam',
    metrics=['accuracy'])

# Fit the model
model.fit(X_train, y_train, validation_data=(X_test, y_test),
    epochs=10, batch_size=200)
# Evaluation of the model
scores = model.evaluate(X_test, y_test, verbose=0)
print("CNN Error: %.2f%%" % (100-scores[1]*100))
```

这是该示例的输出，显示了神经网络的摘要：

```
Using TensorFlow backend.
Model: "sequential_1"
_________________________________________________________________
Layer (type)                 Output Shape              Param #   
=================================================================
conv2d_1 (Conv2D)            (None, 24, 24, 32)        832       
_________________________________________________________________
max_pooling2d_1 (MaxPooling2 (None, 12, 12, 32)        0         
_________________________________________________________________
dropout_1 (Dropout)          (None, 12, 12, 32)        0         
_________________________________________________________________
flatten_1 (Flatten)          (None, 4608)              0         
_________________________________________________________________
dense_1 (Dense)              (None, 128)               589952    
_________________________________________________________________
dense_2 (Dense)              (None, 2)                 258       
=================================================================
Total params: 591,042
Trainable params: 591,042
Non-trainable params: 0
_________________________________________________________________
None
```

## 练习 4.7

修改示例 4.9 中的 Python 程序，将 Conv2D 层中的卷积核数量从 32 改为 64，并比较它们的性能。将滤波器大小 (5,5) 改为 (3,3) 并比较性能。

## 练习 4.8

修改示例 4.9 中的 Python 程序，在展平层之前添加另一个 Conv2D、MaxPooling 和 Dropout 层。比较性能。

## 4.3.2 VGG、ResNet、DenseNet、MobileNet、EfficientNet 和 YOLO

VGG 深度学习神经网络由牛津大学视觉几何组开发。有两个版本，VGG 16 和 VGG 19。VGG 16 是一个 16 层的架构，包含一对卷积层、一个池化层和一个全连接层。VGG 网络的理念是使用更深的网络和更小的滤波器。VGG 接受大小为 224 (高度) × 224 (宽度) × 3 (通道) 的输入图像。

以下链接展示了牛津大学一个有趣的 VGG 实践网站，你可以在那里学习使用 MATLAB 软件 (www.mathworks.com) 逐步构建 VGG 网络。

https://www.robots.ox.ac.uk/~vgg/practicals/cnn/index.html

图 4.13 显示了 VGG16 神经网络的架构。它的输入是 224 × 224 × 3，接着是一个卷积层和一个 ReLU 层，将尺寸减小到 224 × 224 × 64，然后是 112 × 112 × 128、56 × 56 × 256，最后是 1 × 1 × 1000。

**ResNet**（残差网络）是微软开发的一种卷积神经网络。它在 2015 年席卷了深度学习领域，成为第一个能够训练数百或数千层而不会陷入“梯度消失”问题的神经网络。

ResNet 建立在大脑皮层锥体细胞中已知的结构之上。这是通过利用跳跃连接或捷径来跳过一些层来实现的。典型的 ResNet 模型使用双层或三层跳跃实现，其中包含非线性（ReLU）和批归一化；参见图 4.14。ResNet 接受大小为 224 (高度) × 224 (宽度) × 3 (通道) 的输入图像。

## 4.13 VGG16神经网络架构
（来源：https://towardsdatascience.com/step-by-step-vgg16-implementation-in-keras-for-beginners-a833c686ae6c）

## 4.14 双层跳跃连接的ResNet结构示意图

更多关于ResNet的细节，请参阅以下链接：
https://arxiv.org/abs/1512.03385v1
https://paperswithcode.com/method/resnet

**DenseNet** 是一种卷积神经网络，它使用层与层之间的密集连接，其中所有层都直接相连；参见图4.15。DenseNet相比其他神经网络有几个显著优势。它可以缓解梯度消失问题，增强特征传播，促进特征重用，并显著减少参数数量。DenseNet接受输入图像尺寸为224（高度）× 224（宽度）× 3（通道）。
更多关于DenseNet的细节，请参阅以下链接：
https://arxiv.org/abs/1608.06993
https://paperswithcode.com/method/densenet

MobileNet是一系列为移动设备设计的通用卷积神经网络。MobileNet有两个版本，可用于图像分类、目标检测等任务。MobileNets基于一种精简的架构，用于构建轻量级深度神经网络。引入了两个简单的全局超参数，以在延迟和准确性之间找到高效的平衡。这些超参数允许建模者为其应用选择合适的模型。
图4.16展示了MobileNetV1的概览和深度可分离卷积（轻量级模型）的结构。MobileNet接受输入图像尺寸为224（高度）× 224（宽度）× 3（通道）。

更多关于MobileNet的细节，请参阅以下链接：
https://arxiv.org/abs/1704.04861
https://ai.googleblog.com/2019/11/introducing-next-generation-on-device.html
https://github.com/tensorflow/models/tree/master/research/slim/nets/mobilenet

**EfficientNet** 是由Google AI的Mingxing Tan于2019年5月开发的一种相对较新的深度学习神经网络。它基于AutoML和复合缩放开发。首先，使用AutoML MNAS Mobile框架开发了一个名为EfficientNet-B0的移动尺寸基线网络。然后，使用复合缩放方法将该基线网络扩展，得到EfficientNet-B1到B7。EfficientNet在准确性和效率方面都优于以前的卷积神经网络。EfficientNet-B7在ImageNet上实现了84.3%的顶级准确率；参见图4.17。EfficientNet接受输入图像尺寸为224（高度）× 224（宽度）× 3（通道）。

## 4.17 不同深度学习神经网络在ImageNet上的准确率
（来源：https://ai.googleblog.com/2019/05/efficientnet-improving-accuracy-and.html）

EfficientNet在ImageNet分类排行榜上也名列前茅，如图4.18所示。

## 4.18 ImageNet图像分类的SOTA榜单
（来源：https://sotabench.com/benchmarks/image-classification-on-imagenet）

更多关于EfficientNet的细节，请参阅以下链接：
https://arxiv.org/abs/1905.11946
https://github.com/tensorflow/tpu/tree/master/models/official/efficientnet

YOLO（you only look once）是一个用于实时目标检测的先进系统。与其他卷积神经网络不同，YOLO将单个神经网络应用于整个图像，然后将图像划分为区域，并为每个区域预测边界框和概率。这些边界框由预测的概率加权。更多详情，请访问YOLO网站：
https://pjreddie.com/darknet/yolo/

现在让我们看一些示例代码。
示例4.10展示了加载深度学习神经网络（如VGG16）并打印模型摘要的Python代码。

```python
#Example 4.10
from tensorflow.keras.preprocessing import image
from tensorflow.keras.applications.vgg16 import VGG16
from tensorflow.keras.applications.vgg16 import preprocess_input
from keras.applications.imagenet_utils import decode_predictions
import numpy as np

model = VGG16(weights='imagenet')
print(model.summary())
```

这是示例的输出，显示了VGG16网络的摘要：

```
Using TensorFlow backend.
Model: "vgg16"

Layer (type)                 Output Shape              Param #
=================================================================
input_1 (InputLayer)         [(None, 224, 224, 3)]     0
_________________________________________________________________
block1_conv1 (Conv2D)        (None, 224, 224, 64)      1792
_________________________________________________________________
block1_conv2 (Conv2D)        (None, 224, 224, 64)      36928
_________________________________________________________________
block1_pool (MaxPooling2D)   (None, 112, 112, 64)      0
_________________________________________________________________
block2_conv1 (Conv2D)        (None, 112, 112, 128)     73856
_________________________________________________________________
block2_conv2 (Conv2D)        (None, 112, 112, 128)     147584
_________________________________________________________________
block2_pool (MaxPooling2D)   (None, 56, 56, 128)       0
_________________________________________________________________
block3_conv1 (Conv2D)        (None, 56, 56, 256)       295168
_________________________________________________________________
block3_conv2 (Conv2D)        (None, 56, 56, 256)       590080
_________________________________________________________________
block3_conv3 (Conv2D)        (None, 56, 56, 256)       590080
_________________________________________________________________
block3_pool (MaxPooling2D)   (None, 28, 28, 256)       0
_________________________________________________________________
block4_conv1 (Conv2D)        (None, 28, 28, 512)       1180160
_________________________________________________________________
block4_conv2 (Conv2D)        (None, 28, 28, 512)       2359808
_________________________________________________________________
block4_conv3 (Conv2D)        (None, 28, 28, 512)       2359808
_________________________________________________________________
block4_pool (MaxPooling2D)   (None, 14, 14, 512)       0
_________________________________________________________________
block5_conv1 (Conv2D)        (None, 14, 14, 512)       2359808
_________________________________________________________________
block5_conv2 (Conv2D)        (None, 14, 14, 512)       2359808
_________________________________________________________________
block5_conv3 (Conv2D)        (None, 14, 14, 512)       2359808
_________________________________________________________________
block5_pool (MaxPooling2D)   (None, 7, 7, 512)         0
_________________________________________________________________
flatten (Flatten)            (None, 25088)             0
_________________________________________________________________
fc1 (Dense)                  (None, 4096)              102764544
_________________________________________________________________
fc2 (Dense)                  (None, 4096)              16781312
_________________________________________________________________
predictions (Dense)          (None, 1000)              4097000
=================================================================
Total params: 138,357,544
Trainable params: 138,357,544
Non-trainable params: 0
_________________________________________________________________
None
```

# 练习4.9

修改示例4.10中的Python程序，使其加载VGG19模型，而不是VGG16模型。

示例4.11展示了前一个示例代码的改进版本。在这种情况下，它还使用模型对图像进行分类。

# 示例4.11 VGG16A.PY程序

```python
#Example 4.11
from tensorflow.keras.preprocessing import image
from tensorflow.keras.applications.vgg16 import VGG16
from tensorflow.keras.applications.vgg16 import preprocess_input
from keras.applications.imagenet_utils import decode_predictions
import numpy as np

model = VGG16(weights='imagenet')

img_path = 'Elephant.jpg'
img = image.load_img(img_path, target_size=(224, 224))
x = image.img_to_array(img)
x = np.expand_dims(x, axis=0)
x = preprocess_input(x)

# prediction
predictions = model.predict(x)
results = decode_predictions(predictions)

print(results)
```

这是示例的输出，显示了分类结果：

```
[[('n02504458', 'African_elephant', 0.80238396), ('n01871265',
'tusker', 0.12562281), ('n02504013', 'Indian_elephant', 0.07094732),
('n02099849', 'Chesapeake_Bay_retriever', 0.00035384137), ('n02437312',
'Arabian_camel', 0.00018172464)]]
```

## 练习 4.10

修改示例 4.11 中的 Python 程序，使用 VGG19 进行分类，并将其性能与 VGG16 进行比较。

示例 4.12 展示了一段 Python 代码，该代码可以加载一组深度学习神经网络模型，例如 VGG16、ResNet50、MobileNet 和 Inception V3，显示模型摘要，并使用该模型对图像进行分类。

## 示例 4.12 MULTICLASSIFY.PY 程序

```python
#Example 4.12
from tensorflow.keras.preprocessing import image
from keras.applications.imagenet_utils import decode_predictions
import numpy as np

from tensorflow.keras.applications import (
    vgg16,
    resnet50,
    mobilenet,
    inception_v3
)

# init the models
#model = vgg16.VGG16(weights='imagenet')
#model = resnet50.ResNet50(weights='imagenet')
model = mobilenet.MobileNet(weights='imagenet')
#model = inception_v3.InceptionV3(weights='imagenet')
print(model.summary())

img_path = 'Elephant.jpg'
img = image.load_img(img_path, target_size=(224, 224))
x = image.img_to_array(img)
x = np.expand_dims(x, axis=0)
#processed_image = vgg16.preprocess_input(x)
#processed_image = resnet50.preprocess_input(x)
processed_image = mobilenet.preprocess_input(x)
#processed_image = inception_v3.preprocess_input(x)

# prediction
predictions = model.predict(x)
results = decode_predictions(predictions)
print(results)
```

网络摄像头（webcam）是捕获图像的有用工具，可为使用深度学习进行图像分类提供数据资源。示例 4.13 展示了一段 Python 代码，该代码基于网络摄像头（webcam）的图像数组，使用 VGG16 深度学习神经网络进行图像分类。

## 示例 4.13 WEBCAMCLASSIFY.PY 程序

```python
#Example 4.13

import cv2
from tensorflow.keras.preprocessing.image import img_to_array
from keras.applications.imagenet_utils import decode_predictions
from tensorflow.keras.applications import vgg16
import numpy as np

image_size = 224
model = vgg16.VGG16(weights='imagenet')
print(model.summary())

camera = cv2.VideoCapture(0)

while camera.isOpened():
    ok, cam_frame = camera.read()

    frame= cv2.resize(cam_frame, (image_size, image_size))
    numpy_image = img_to_array(frame)
    image_batch = np.expand_dims(numpy_image, axis=0)
    processed_image = vgg16.preprocess_input(image_batch.copy())

    # get the predicted probabilities for each class
    predictions = model.predict(processed_image)
    label = decode_predictions(predictions)

    # format final image visualization to display the results of experiments
    cv2.putText(cam_frame, "VGG16: {}, {:.1f}".format(label[0][0][1],
    label[0][0][2]) , (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 0, 0), 2)


    cv2.imshow('video image', cam_frame)

    key = cv2.waitKey(30)
    if key == 27: # press 'ESC' to quit
        break

camera.release()
cv2.destroyAllWindows()
```

图 4.19 展示了前述基于网络摄像头图像的 VGG16 分类器的输出，该分类器以 90% 的置信度正确识别了一个计算机鼠标。

![](img/0af3630b4fb74ae50fd5239700832216_182_0.png)

图 4.19：VGG16 网络摄像头分类程序的输出

## 练习 4.11

修改 Python VGG16 网络摄像头程序，使用 VGG19 对网络摄像头图像进行分类。比较两者的性能。

示例 4.14 展示了一段 Python 代码，该代码基于网络摄像头，使用不同的深度学习神经网络（如 VGG16、ResNet50、MobileNet 和 Google 的 Inception V3）进行图像分类。

## 示例 4.14 WEBCAMCLASSIFY2.PY 程序

```python
# Example 4.14
import cv2
from tensorflow.keras.preprocessing.image import img_to_array
from keras.applications.imagenet_utils import decode_predictions
from tensorflow.keras.applications import (
    vgg16,
    resnet50,
    mobilenet,
    inception_v3
)
import numpy as np

# init the models
#model = vgg16.VGG16(weights='imagenet')
model = resnet50.ResNet50(weights='imagenet')
#model = mobilenet.MobileNet(weights='imagenet')
#model = inception_v3.InceptionV3(weights='imagenet')

print(model.summary())

camera = cv2.VideoCapture(0)
image_size = 224
#image_size = 299
while camera.isOpened():
    ok, cam_frame = camera.read()

    frame= cv2.resize(cam_frame, (image_size, image_size))
    numpy_image = img_to_array(frame)
    image_batch = np.expand_dims(numpy_image, axis=0)

    #processed_image = vgg16.preprocess_input(image_batch.copy())
    processed_image = resnet50.preprocess_input(image_batch.copy())
    #processed_image = mobilenet.preprocess_input(image_batch.copy())
    #processed_image = inception_v3.preprocess_input(image_batch.copy())

    # get the predicted probabilities for each class
    predictions = model.predict(processed_image)
    label = decode_predictions(predictions)

    # format final image visualization to display the results of experiments
    cv2.putText(cam_frame, "{}, {:.1f}".format(label[0][0][1],
    label[0][0][2]) , (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 0, 0),
    2)

    cv2.imshow('video image', cam_frame)

    key = cv2.waitKey(30)
    if key == 27: # press 'ESC' to quit
        break
```

## 练习 4.12

修改示例 4.14 中的 Python 程序，并添加 DenseNet 模型来对网络摄像头图像进行分类。比较各模型的性能。

Image-Classifier 库是一个分类模型库，支持 13 种不同类型的深度学习神经网络。它基于 Keras 和 TensorFlow (https://pypi.org/project/image-classifiers/)。要使用该库，必须先安装它。

```
pip install image-classifiers
```

示例 4.15 展示了一段 Python 代码，该代码基于网络摄像头，使用 Image-Classifier 库进行图像分类，该库支持多种不同的深度学习神经网络，例如 VGG、ResNet、MobileNet 和 Google 的 Inception 等。

## 示例 4.15 WEBCLASSIFY3.PY 程序

```python
# Example 4.15
#https://pypi.org/project/image-classifiers/

!pip install image-classifiers
from keras.applications.imagenet_utils import decode_predictions
from keras.applications.imagenet_utils import preprocess_input
from classification_models.keras import Classifiers

import numpy as np
import cv2

#Set up a model
clf, preprocess_input = Classifiers.get('vgg16')
#clf, preprocess_input = Classifiers.get('resnet50')
#clf, preprocess_input = Classifiers.get('mobilenetv2')
#clf, preprocess_input = Classifiers.get('densenet201')
sz = 224
#clf, preprocess_input = Classifiers.get('inceptionv3')
#sz = 299
model = clf(input_shape=(sz,sz,3), weights='imagenet', classes=1000)

model.summary()
while True:
    ret, cam_frame = camera.read()
    frame= cv2.resize(cam_frame, (image_size, image_size))
    image = np.asarray(frame)
    image = np.expand_dims(image, 0)
    image = preprocess_input(image)

    preds = model.predict(image)
    label = decode_predictions(preds)


    cv2.putText(cam_frame, "{}, {:.1f}".format(label[0][0][1],
label[0][0][2]),
        (10, 30),cv2.FONT_HERSHEY_SIMPLEX, 0.9, (0, 255, 0), 2)
    cv2.imshow("Classification", cam_frame)
    key = cv2.waitKey(30)
    if key == 27: # press 'ESC' to quit
        break

camera.release()
cv2.destroyAllWindows()
```

## 练习 4.13

修改示例 4.15 中的 Python 程序，取消注释不同的模型，并比较它们的性能。

## 练习 4.14

修改示例 4.15 中的 Python 程序，使用 `if-else` 语句来选择用于分类的模型。

### 4.3.3 U-Net

U-Net 是一种卷积神经网络，由德国弗莱堡大学计算机科学系计算机视觉小组开发，用于生物医学图像分割。图 4.20 展示了 U-Net 网站及其架构。

![](img/0af3630b4fb74ae50fd5239700832216_185_0.png)

U-Net 基于全卷积网络，输入尺寸为 572 × 572。它使用三个卷积层和池化层将输入图像缩减为一个 1,024 特征向量。然后，它使用三个池化层和卷积层将特征向量恢复为 382 × 382 的分割图像。其架构看起来像一个 *U*，这也是其名称的由来。

迄今为止，U-Net 已在许多生物医学图像分割应用中得到使用，例如脑图像分割、肝脏图像分割和医学图像重建。

实现 U-Net 最简单的方法是使用 Keras-Unet 库。更多详情请参见以下链接：

- https://pypi.org/project/keras-unet/
- https://github.com/karolzak/keras-unet

要安装 Keras-Unet 库，请执行以下操作：

```
pip install keras-unet
```

要创建一个简单的原生 U-Net 模型并显示模型摘要，请使用以下代码：

```python
from keras_unet.models import vanilla_unet
model = vanilla_unet(input_shape=(512, 512, 3))
model.summary()
```

以下是原生 U-Net 的模型摘要。如您所见，U-Net 从输入尺寸 (512 × 512 × 3) 逐渐缩减至 (44 × 44 × 512)，然后再恢复至 (324 × 324 × 1)。

模型: "model"

| 层 (类型) | 输出形状 | 参数数量 | 连接到 |
| :--- | :--- | :--- | :--- |
| input_1 (InputLayer) | [(None, 512, 512, 3)] | 0 | |
| conv2d (Conv2D) | (None, 510, 510, 64) | 1792 | input_1[0][0] |
| conv2d_1 (Conv2D) | (None, 508, 508, 64) | 36928 | conv2d[0][0] |
| max_pooling2d (MaxPooling2D) | (None, 254, 254, 64) | 0 | conv2d_1[0][0] |
| conv2d_2 (Conv2D) | (None, 252, 252, 128) | 73856 | max_pooling2d[0][0] |
| conv2d_3 (Conv2D) | (None, 250, 250, 128) | 147584 | conv2d_2[0][0] |
| max_pooling2d_1 (MaxPooling2D) | (None, 125, 125, 128) | 0 | conv2d_3[0][0] |
| conv2d_4 (Conv2D) | (None, 123, 123, 256) | 295168 | max_pooling2d_1[0][0] |
| conv2d_5 (Conv2D) | (None, 121, 121, 256) | 590080 | conv2d_4[0][0] |
| max_pooling2d_2 (MaxPooling2D) | (None, 60, 60, 256) | 0 | conv2d_5[0][0] |

## 154 第二部分 ■ 机器学习与深度学习

| 层（类型） | 输出形状 | 参数数量 | 连接至 |
| :--- | :--- | :--- | :--- |
| conv2d_6 (Conv2D) | (None, 58, 58, 512) | 1180160 | max_pooling2d_2[0][0] |
| conv2d_7 (Conv2D) | (None, 56, 56, 512) | 2359808 | conv2d_6[0][0] |
| max_pooling2d_3 (MaxPooling2D) | (None, 28, 28, 512) | 0 | conv2d_7[0][0] |
| dropout (Dropout) | (None, 28, 28, 512) | 0 | max_pooling2d_3[0][0] |
| conv2d_8 (Conv2D) | (None, 26, 26, 1024) | 4719616 | dropout[0][0] |
| conv2d_9 (Conv2D) | (None, 24, 24, 1024) | 9438208 | conv2d_8[0][0] |
| conv2d_transpose (Conv2DTranspose) | (None, 48, 48, 512) | 2097664 | conv2d_9[0][0] |
| cropping2d (Cropping2D) | (None, 48, 48, 512) | 0 | conv2d_7[0][0] |
| concatenate (Concatenate) | (None, 48, 48, 1024) | 0 | conv2d_transpose[0][0]<br>cropping2d[0][0] |
| conv2d_10 (Conv2D) | (None, 46, 46, 512) | 4719104 | concatenate[0][0] |
| conv2d_11 (Conv2D) | (None, 44, 44, 512) | 2359808 | conv2d_10[0][0] |
| conv2d_transpose_1 (Conv2DTranspose) | (None, 88, 88, 256) | 524544 | conv2d_11[0][0] |
| cropping2d_1 (Cropping2D) | (None, 88, 88, 256) | 0 | conv2d_5[0][0] |
| concatenate_1 (Concatenate) | (None, 88, 88, 512) | 0 | conv2d_transpose_1[0][0]<br>cropping2d_1[0][0] |
| conv2d_12 (Conv2D) | (None, 86, 86, 256) | 1179904 | concatenate_1[0][0] |
| conv2d_13 (Conv2D) | (None, 84, 84, 256) | 590080 | conv2d_12[0][0] |
| conv2d_transpose_2 (Conv2DTranspose) | (None, 168, 168, 128) | 131200 | conv2d_13[0][0] |
| cropping2d_2 (Cropping2D) | (None, 168, 168, 128) | 0 | conv2d_3[0][0] |
| concatenate_2 (Concatenate) | (None, 168, 168, 256) | 0 | conv2d_transpose_2[0][0]<br>cropping2d_2[0][0] |
| conv2d_14 (Conv2D) | (None, 166, 166, 128) | 295040 | concatenate_2[0][0] |
| conv2d_15 (Conv2D) | (None, 164, 164, 128) | 147584 | conv2d_14[0][0] |
| conv2d_transpose_3 (Conv2DTranspose) | (None, 328, 328, 64) | 32832 | conv2d_15[0][0] |
| cropping2d_3 (Cropping2D) | (None, 328, 328, 64) | 0 | conv2d_1[0][0] |
| concatenate_3 (Concatenate) | (None, 328, 328, 128) | 0 | conv2d_transpose_3[0][0]<br>cropping2d_3[0][0] |
| conv2d_16 (Conv2D) | (None, 326, 326, 64) | 73792 | concatenate_3[0][0] |
| conv2d_17 (Conv2D) | (None, 324, 324, 64) | 36928 | conv2d_16[0][0] |
| conv2d_18 (Conv2D) | (None, 324, 324, 1) | 65 | conv2d_17[0][0] |
| ================================================================= | | | |
| 总参数: 31,031,745 | | | |
| 可训练参数: 31,031,745 | | | |
| 不可训练参数: 0 | | | |

以下代码展示了如何绘制U-Net模型并将模型保存为可移植网络图形（PNG）文件。图4.21展示了U-Net的绘图。

```
from keras.utils import plot_model
plot_model(model, to_file='model.png')
```

你也可以创建一个自定义的U-Net模型，并使用以下代码显示模型摘要：

```
from keras_unet.models import custom_unet

model = custom_unet(
    input_shape=(512, 512, 3),
    use_batch_norm=False,
    num_classes=1,
    filters=64,
    dropout=0.2,
    output_activation='sigmoid')
model.summary()
```

使用Keras-Unet库尝试图像分割最快的方法是通过其GitHub仓库。它使用Keras U-Net对果蝇一龄幼虫腹神经索（VNC）的连续切片透射电子显微镜（ssTEM）数据集中的图像进行分割，如图4.22所示。只需按照这个IPython Notebook中的代码操作即可：

https://github.com/karolzak/keras-unet/blob/master/notebooks/kz-isbi-challenge.ipynb

![](img/0af3630b4fb74ae50fd5239700832216_189_0.png)

图4.21：原生U-Net模型的绘图

![](img/0af3630b4fb74ae50fd5239700832216_190_0.png)

图4.22：Keras-Unet库的GitHub网站，展示了连续切片透射电子显微镜图像
（来源：https://github.com/karolzak/keras-unet）

以下是更多U-Net项目的示例：

- https://github.com/zhixuhao/unet
- https://github.com/Hsankesara/DeepResearch
- https://github.com/devswaha/keras-Unet
- http://deeplearning.net/tutorial/unet.html
- https://www.kaggle.com/phoenigs/u-net-dropout-augmentation-stratification
- https://www.kaggle.com/kmader/baseline-u-net-model-part-1

## 4.3.4 自编码器

自编码器是一种神经网络架构，由两个相连的网络组成：编码器和解码器，如图4.23所示。编码器接收输入图像，并将其编码为一个低维的潜在空间向量。网络在训练过程中学会忽略信号噪声，以实现这种降维。解码器接收这个向量并将其解码，以产生尽可能接近原始输入的输出。自编码器的开发目标是学习输入数据的低维特征表示。

![](img/0af3630b4fb74ae50fd5239700832216_191_0.png)

**图4.23：** 自编码器架构，包含两个相连的网络：编码器和解码器

示例4.16展示了一个Python自编码器示例代码。它基于示例代码（https://stackabuse.com/autoencoders-for-image-reconstruction-in-python-and-keras/）修改而来。它首先加载MNIST手写数字图像，并将像素值归一化到1。然后，它构建了一个简单的自编码器，包含一个简单的编码器和一个简单的解码器。接着，它训练自编码器，并使用训练好的自编码器来重建数字。

```
示例4.16  AUTOENCODERKERAS.PY程序

# 示例4.16 AutoencoderKeras.py
# 修改自：
# https://stackabuse.com/autoencoders-for-image-reconstruction-in-python-and-keras/
#
# 加载MNIST手写数字图像 ==========================
from keras.datasets import mnist
import numpy as np
(x_train, _), (x_test, _) = mnist.load_data()
x_train = x_train.astype('float32') / 255.
x_test = x_test.astype('float32') / 255.
print(x_train.shape)
print(x_test.shape)

# 构建自编码器 ===================================================
from keras.layers import Dense, Flatten, Reshape, Input, InputLayer
from keras.models import Sequential, Model

def build_autoencoder(img_shape, code_size):
    # 编码器
    encoder = Sequential()
    encoder.add(InputLayer(img_shape))
    encoder.add(Flatten())
    encoder.add(Dense(code_size))

    # 解码器
    decoder = Sequential()
    decoder.add(InputLayer((code_size,)))
    decoder.add(Dense(np.prod(img_shape)))
    decoder.add(Reshape(img_shape))

    return encoder, decoder

IMG_SHAPE = x_train[0].shape
encoder, decoder = build_autoencoder(IMG_SHAPE, 32)

inp = Input(IMG_SHAPE)
code = encoder(inp)
reconstruction = decoder(code)

autoencoder = Model(inp,reconstruction)
autoencoder.compile(optimizer='adamax', loss='mse')

print(autoencoder.summary())

# 训练自编码器 ==========================================
history = autoencoder.fit(x=x_train, y=x_train, epochs=20,
                          validation_data=(x_test, x_test))

# 绘制训练结果 ==================================
import matplotlib.pyplot as plt

plt.plot(history.history['loss'])
plt.plot(history.history['val_loss'])
plt.title('model loss')
plt.ylabel('loss')
plt.xlabel('epoch')
plt.legend(['train', 'test'], loc='upper left')
plt.show()

# 绘制原始、编码和解码后的图像 =============
import matplotlib.pyplot as plt
def show_image(x):
    plt.imshow(np.clip(x + 0.5, 0, 1))

def visualize(img,encoder,decoder):
    """绘制原始、编码和解码后的图像"""
    # img[None] 的形状将是 (1, 32, 32, 3)，与模型输入相同
    code = encoder.predict(img[None])[0]
    reco = decoder.predict(code[None])[0]

    plt.subplot(1,3,1)
    plt.title("Original")
    show_image(img)

    plt.subplot(1,3,2)
    plt.title("Code")
    plt.imshow(code.reshape([code.shape[-1]//2,-1]))

    plt.subplot(1,3,3)
    plt.title("Reconstructed")
    show_image(reco)
    plt.show()

for i in range(5):
    img = x_test[i]
    visualize(img,encoder,decoder)
```

这是示例的输出，展示了自编码器的结构：

```
(60000, 28, 28)
(10000, 28, 28)
Model: "model"
_________________________________________________________________
Layer (type)                Output Shape              Param #   
=================================================================
input_3 (InputLayer)        [(None, 28, 28)]          0         
_________________________________________________________________
sequential (Sequential)     (None, 32)                25120     
_________________________________________________________________
sequential_1 (Sequential)   (None, 28, 28)            25872     
=================================================================
Total params: 50,992
Trainable params: 50,992
Non-trainable params: 0
_________________________________________________________________
None
```

图4.24展示了自编码器程序的示例输出，包括原始数字图像（左）、编码器的输出（称为编码，中）以及解码器重建的数字图像。

有关自编码器的更多信息，请参阅以下内容：

https://blog.keras.io/building-autoencoders-in-keras.html
https://stackabuse.com/autoencoders-for-image-reconstruction-in-python-and-keras/

https://www.analyticsvidhya.com/blog/2020/02/what-is-autoencoder-enhance-image-resolution/

https://www.kaggle.com/shivamb/how-autoencoders-work-intro-and-usecases

https://theaisummer.com/Autoencoder/

![](img/0af3630b4fb74ae50fd5239700832216_194_0.png)

## 4.3.5 孪生神经网络

当我刚开始接触深度学习时，有一件事总是让我困惑。以图像分类为例。深度学习神经网络需要大量的标注训练数据才能达到高性能。然而，我们人类只需看一眼物体就能学会识别。即使我们从未见过百香果，也不需要看成千上万张图片才能认出它们。

深度学习神经网络能以同样的方式学习吗？答案是肯定的，这被称为*单样本学习*。在单样本学习中，我们只需要每个类别一个训练样本，而不是训练大量的图像集。最常用的单样本学习神经网络是孪生网络。

图4.25展示了Keras中关于单样本学习和孪生网络的一个有趣介绍。它以一个卷积孪生网络的典型架构为例，用于分类omniglot图像对（https://github.com/brendenlake/omniglot）。omniglot数据集包含来自50个不同字母表的1,623个不同的手写字符。

![](img/0af3630b4fb74ae50fd5239700832216_195_0.png)

**图4.25：** Keras中的单样本学习和孪生网络
（来源：https://sorenbouma.github.io/blog/oneshot/）

孪生网络包含两个卷积神经网络，称为*孪生神经网络*。这两个神经网络将输入降维到低维张量；最后，有一个包含4,096个单元的全连接层。两个向量之间的绝对差值被用作线性分类器的输入。线性分类器根据特征线性组合的值进行分类决策。该网络有38,951,745个参数，其中96%属于全连接层。使用比较损失函数以这种方式训练孪生网络可以获得更好的性能。孪生网络也已被用于人脸识别。

要尝试使用孪生网络对omniglot图像进行分类，只需按照这个有趣的IPython笔记本操作：

```
https://github.com/sorenbouma/keras-oneshot/blob/master/SiameseNet.ipynb
```

有关孪生网络的更多信息，请访问以下网站：

- https://github.com/tensorfreitas/Siamese-Networks-for-One-Shot-Learning
- https://towardsdatascience.com/one-shot-learning-with-siamese-networks-using-keras-17f34e75bb3d
- https://github.com/hlamba28/One-Shot-Learning-with-Siamese-Networks
- https://github.com/akshaysharma096/Siamese-Networks
- https://github.com/sorenbouma/keras-oneshot
- https://github.com/aspamers/siamese
- https://www.cs.cmu.edu/~rsalakhu/papers/oneshot1.pdf
- https://machinelearningmastery.com/one-shot-learning-with-siamese-networks-contrastive-and-triplet-loss-for-face-recognition/

除了单样本学习，还有少样本学习和零样本学习。少样本学习意味着神经网络使用少量（一到五张）图像进行训练。零样本学习意味着神经网络使用零张图像进行训练。这很奇妙！少样本学习和零样本学习有时被归类为N样本学习，这意味着神经网络使用N张图像进行训练。

N样本学习的关键概念是原型网络。与典型的深度学习神经网络不同，原型网络不直接对图像进行分类；相反，它们学习图像在度量空间中的映射，并将图像分组到不同的簇中，称为*原型*。在度量空间中，没有特殊的“原点”；相反，你只需计算一个点到另一个点的距离。原型网络然后使用原型与编码查询图像之间的距离来对它们进行分类。

N样本学习是一种允许网络用更少数据学习更多内容的学习算法。它通常用于难以找到训练数据的情况，例如罕见疾病，或者标注数据成本过高的情况。

更多详情，请查看以下有趣的博客及其GitHub代码：

- https://blog.floydhub.com/n-shot-learning/
- https://github.com/Hsankesara/Prototypical-Networks

## 4.3.6 胶囊网络

当待分类的图像与训练图像数据集相似时，卷积神经网络表现最佳。如果待分类的图像不同（例如，旋转、倾斜或平移），则性能会下降。以人脸检测为例；如果检测到眼睛、鼻子和嘴巴，即使它们位置不对，图像也会被分类为人脸。因此，图像分类中存在许多令人震惊的错误。

如何解决这个问题？答案是胶囊网络。胶囊网络是一种新的深度学习网络架构，由Sara Sabour、Nicholas Frost和Geoffrey Hinton在他们2017年题为“胶囊之间的动态路由”的论文中提出。参见图4.26了解原始论文和一个简单的三层胶囊网络架构，称为CapsNet。在这个模型中，有称为*胶囊*的模块，它们特别擅长处理不同类型的视觉刺激，如位置、大小、方向、变形、纹理等。因此，性能得到了显著提高。

![](img/0af3630b4fb74ae50fd5239700832216_197_0.png)

**图4.26：** 原始胶囊网络论文和一个三层简单胶囊网络架构
（来源：https://arxiv.org/pdf/1710.09829.pdf）

以下网站展示了胶囊网络的一个有趣简单介绍，并提供了在TensorFlow中实现的完整胶囊网络源代码。

```
https://hackernoon.com/what-is-a-capsnet-or-capsule-network-2bfbe48769cc
```

这是源代码对应的Github站点。

```
https://github.com/debarko/CapsNet-Tensorflow
```

以下网站展示了在TensorFlow中的胶囊网络实现。

```
https://github.com/debarko/CapsNet-Tensorflow
```

图4.27展示了胶囊图神经网络的PyTorch实现。

![](img/0af3630b4fb74ae50fd5239700832216_198_0.png)

**图4.27：** 胶囊图神经网络的PyTorch实现
（来源：https://github.com/benedekrozemberczki/CapsGNN）

## 4.3.7 CNN层可视化

在开发过程中，你可能想查看卷积神经网络（CNN）每一层的输出，无论是出于调试目的还是仅仅出于好奇。
最简单的方法是单独可视化每一层。以下示例展示了如何可视化VGG19模型中不同卷积层的输出；它基于一篇关于可视化卷积神经网络中滤波器和特征图的优秀文章（https://machinelearningmastery.com/how-to-visualize-filters-and-feature-maps-in-convolutional-neural-networks/）修改而来。
我们将分节展示代码。你可以在名为`CNN_Visualize_Filters.ipynb`的文件中找到完整代码。我们将通过将其上传到Google Colab来运行它。
示例4.17是代码的第一部分，展示了如何加载VGG19模型并显示模型摘要。

```
# 示例 4.17 CNN Visualize Filters.ipynb
#修改自：
#https://machinelearningmastery.com/how-to-visualize-filters-and-feature-maps-in-convolutional-neural-networks/
```

```
# 加载vgg模型
from keras.applications.vgg19 import VGG19
# 加载模型
model = VGG19()
# 显示模型摘要
model.summary()
```

以下是显示模型摘要的输出：

模型："vgg19"

| 层（类型） | 输出形状 | 参数数量 |
| :--- | :--- | :--- |
| input_31 (InputLayer) | [(None, 224, 224, 3)] | 0 |
| block1_conv1 (Conv2D) | (None, 224, 224, 64) | 1792 |
| block1_conv2 (Conv2D) | (None, 224, 224, 64) | 36928 |
| block1_pool (MaxPooling2D) | (None, 112, 112, 64) | 0 |
| block2_conv1 (Conv2D) | (None, 112, 112, 128) | 73856 |
| block2_conv2 (Conv2D) | (None, 112, 112, 128) | 147584 |
| block2_pool (MaxPooling2D) | (None, 56, 56, 128) | 0 |
| block3_conv1 (Conv2D) | (None, 56, 56, 256) | 295168 |
| block3_conv2 (Conv2D) | (None, 56, 56, 256) | 590080 |
| block3_conv3 (Conv2D) | (None, 56, 56, 256) | 590080 |
| block3_conv4 (Conv2D) | (None, 56, 56, 256) | 590080 |
| block3_pool (MaxPooling2D) | (None, 28, 28, 256) | 0 |
| block4_conv1 (Conv2D) | (None, 28, 28, 512) | 1180160 |
| block4_conv2 (Conv2D) | (None, 28, 28, 512) | 2359808 |
| block4_conv3 (Conv2D) | (None, 28, 28, 512) | 2359808 |
| block4_conv4 (Conv2D) | (None, 28, 28, 512) | 2359808 |
| block4_pool (MaxPooling2D) | (None, 14, 14, 512) | 0 |
| block5_conv1 (Conv2D) | (None, 14, 14, 512) | 2359808 |

| 层（类型） | 输出形状 | 参数数量 |
|---|---|---|
| block5_conv2 (Conv2D) | (None, 14, 14, 512) | 2359808 |
| block5_conv3 (Conv2D) | (None, 14, 14, 512) | 2359808 |
| block5_conv4 (Conv2D) | (None, 14, 14, 512) | 2359808 |
| block5_pool (MaxPooling2D) | (None, 7, 7, 512) | 0 |
| flatten (Flatten) | (None, 25088) | 0 |
| fc1 (Dense) | (None, 4096) | 102764544 |
| fc2 (Dense) | (None, 4096) | 16781312 |
| predictions (Dense) | (None, 1000) | 4097000 |
| 总参数：143,667,240 |
| 可训练参数：143,667,240 |
| 不可训练参数：0 |

示例 4.17 展示了如何显示 VGG19 模型中的所有层，并显示层编号。

## 示例 4.17 CNN 可视化滤波器.IPYNB 程序（第 2 部分）

```
n=0
for layer in model.layers:
    print(n,layer.name)
    n+=1
```

以下是输出结果，显示了所有 25 层的层编号和层名称：

```
0 input_16
1 block1_conv1
2 block1_conv2
3 block1_pool
4 block2_conv1
5 block2_conv2
6 block2_pool
7 block3_conv1
8 block3_conv2
9 block3_conv3
10 block3_conv4
11 block3_pool
12 block4_conv1
13 block4_conv2
14 block4_conv3
15 block4_conv4
16 block4_pool
17 block5_conv1
18 block5_conv2
19 block5_conv3
20 block5_conv4
21 block5_pool
22 flatten
23 fc1
24 fc2
25 predictions
```

以下代码段展示了 VGG16 模型中卷积层的滤波器形状和偏置形状。它使用函数 `layer.get_weights()` 来获取滤波器和偏置参数。

```
示例 4.17 CNN 可视化滤波器.IPYNB 程序（第 3 部分）

n=0
for layer in model.layers:
    if 'conv' in layer.name:
        filters, biases = layer.get_weights()
        print(n,layer.name, filters.shape, biases.shape)
        n+=1
```

以下输出显示了所有卷积层、它们的层编号以及它们的滤波器和偏置参数。共有 20 个卷积层。对于第 1 层，有 3 个颜色通道；滤波器核为 (3,3)，滤波器总数为 64，偏置总数也为 64。

```
1 block1_conv1 (3, 3, 3, 64) (64,)
2 block1_conv2 (3, 3, 64, 64) (64,)
4 block2_conv1 (3, 3, 64, 128) (128,)
5 block2_conv2 (3, 3, 128, 128) (128,)
7 block3_conv1 (3, 3, 128, 256) (256,)
8 block3_conv2 (3, 3, 256, 256) (256,)
9 block3_conv3 (3, 3, 256, 256) (256,)
10 block3_conv4 (3, 3, 256, 256) (256,)
12 block4_conv1 (3, 3, 256, 512) (512,)
13 block4_conv2 (3, 3, 512, 512) (512,)
14 block4_conv3 (3, 3, 512, 512) (512,)
15 block4_conv4 (3, 3, 512, 512) (512,)
17 block5_conv1 (3, 3, 512, 512) (512,)
18 block5_conv2 (3, 3, 512, 512) (512,)
19 block5_conv3 (3, 3, 512, 512) (512,)
20 block5_conv4 (3, 3, 512, 512) (512,)
```

以下代码段展示了 VGG19 模型中第一个卷积层（n = 1）的滤波器。同样，使用函数 `layer.get_weights()` 来获取滤波器和偏置参数。此外，为了可视化目的，滤波器被归一化到 0–1 范围。然后，显示了第一层总共 64 个滤波器中的前四个滤波器（n_filters, ix = 4, 1）。

```
示例 4.17 CNN 可视化滤波器.IPYNB 程序（第 4 部分）

from matplotlib import pyplot
# 从第一个隐藏层检索权重
n = 1
filters, biases = model.layers[n].get_weights()
s = filters.shape
print("颜色通道数：", s[0])
print("滤波器大小：", s[1],s[2])

print("滤波器总数：", s[3])
# 将滤波器值归一化到 0-1 范围以便可视化
f_min, f_max = filters.min(), filters.max()
filters = (filters - f_min) / (f_max - f_min)
# 绘制前几个滤波器
#n_filters, ix = s[3], 1
n_filters, ix = 4, 1

pyplot.figure(figsize=(10,10))
for i in range(n_filters):
    # 获取滤波器
    f = filters[:, :, :, i]

    # 分别绘制每个通道
    for j in range(s[0]):
        ax = pyplot.subplot(n_filters, s[0], ix)
        ax.set_xticks([])
        ax.set_yticks([])
        pyplot.imshow(f[j,:, :], cmap='gray')
        ix += 1
# 显示图形
pyplot.show()
```

图 4.28 显示了上述代码的输出，表明第 1 层有 3 个颜色通道，(3,3) 的滤波器大小，以及总共 64 个滤波器。它还显示了第 1 层的 (3,3) 滤波器。

## 练习 4.15

修改上一个示例中的 Python 代码，通过将 n = 1 改为 n = 2 来选择第二个卷积层进行可视化，并对结果进行评论。

# 170 第二部分 ■ 机器学习与深度学习

![](img/0af3630b4fb74ae50fd5239700832216_203_0.png)

图 4.28：上一个示例代码的输出，显示了第 1 层的滤波器

## 练习 4.16

修改上一个示例中的 Python 代码，通过将 n_filters, ix = 4, 1 改为 n_filters, ix = s[3], 1 来显示所有滤波器，并对结果进行评论。

以下是一个简单的函数，用于在具有多行多列的子图中绘制特征图。列数设置为八，col = 8。

## 示例 4.17 CNN 可视化滤波器.IPYNB 程序（第 5 部分）

```
def plot_feature_maps(feature_maps):
    # 绘制所有特征图
    col = 8
    row = int(feature_maps.shape[3]/col)
    ix = 1
    plt.figure(figsize=(20,20))
    for _ in range(row):
        for _ in range(col):
            # 指定子图并关闭坐标轴
            ax = plt.subplot(row, col, ix)
            ax.set_xticks([])
            ax.set_yticks([])
            # 以灰度图绘制滤波器通道
            plt.imshow(feature_maps[0, :, :, ix-1], cmap='gray')
            ix += 1
    # 显示图形
    plt.show()
```

你可以通过将第 1 层（n = 1）的输出设置为模型输出来可视化 VGG19 模型第一层的输出；参见以下代码段中的 `Model(inputs=model.inputs, outputs=model.layers[n].output)`。然后使用 `feature_maps = model.predict(img)` 来获取第 1 层的输出。我们将这个第 1 层的输出称为特征图。接着，调用 `plot_feature_maps(feature_maps)` 来显示特征图。特征图基本上显示了应用所有第 1 层滤波器后图像的样子。你可以通过更改 n = 1 来切换到其他层。

```
示例 4.17 CNN 可视化滤波器.IPYNB 程序（第 6 部分）

from keras.applications.vgg19 import VGG19
from keras.applications.vgg19 import preprocess_input
from keras.preprocessing.image import load_img
from keras.preprocessing.image import img_to_array
from keras.models import Model
import matplotlib.pyplot as plt
from numpy import expand_dims
# 加载模型
model = VGG19()
# 选择要可视化的隐藏层
n = 1
# 重新定义模型以在隐藏层之后输出
model = Model(inputs=model.inputs, outputs=model.layers[n].output)
model.summary()

# 加载所需形状的图像
img = load_img('Elephant.jpg', target_size=(224, 224))
# 将图像转换为数组
img = img_to_array(img)
# 扩展维度以表示单个“样本”
img = expand_dims(img, axis=0)
# 准备图像（例如，为 vgg 缩放像素值）
img = preprocess_input(img)
# 获取第一个隐藏层的特征图
feature_maps = model.predict(img)
print("特征图：", feature_maps.shape)
# 绘制所有特征图
plot_feature_maps(feature_maps)
```

图 4.29 显示了上述代码的输出，展示了以第一层为输出的 VGG19 模型结构。它还显示了第 1 层的特征图（输出）。

# 172 第二部分 ■ 机器学习与深度学习

![](img/0af3630b4fb74ae50fd5239700832216_205_0.png)

**图 4.29：** 上述代码的输出，展示了以第一层为输出的 VGG19 模型结构。它还显示了第 1 层的特征图（输出）。

> **练习 4.17**

修改上一个示例的 Python 代码，通过将 n = 1 改为 n = 2 等来选择第二个、第三个或第四个卷积层进行可视化，并对结果进行评论。

另一种可视化每一层的方法是使用 Keras 可视化工具包，详情请参见以下链接。

```
https://raghakot.github.io/keras-vis/
```

图 4.30 展示了 Keras 可视化工具包中的卷积滤波器可视化、全连接层可视化和注意力图示例。以下是关于卷积神经网络中间层可视化的更多示例：

```
https://keras.io/examples/conv_filter_visualization/
https://www.analyticsvidhya.com/blog/2018/03/essentials-of-deep-learning-visualizing-convolutional-neural-networks/
https://github.com/JGuillaumin/DeepLearning-NoBlaBla/blob/master/KerasViz.ipynb
https://towardsdatascience.com/visualizing-intermediate-activation-in-convolutional-neural-networks-with-keras-260b36d60d0
https://github.com/gabrielpierobon/cnnshapes/blob/master/README.md
https://www.kaggle.com/amarjeet007/visualize-cnn-with-keras
```

## 4.4 循环神经网络

循环神经网络（RNN）是与卷积神经网络并列的另一种流行的深度学习神经网络。卷积神经网络专精于处理图像，而RNN则专精于处理序列。RNN源自前馈神经网络，能够利用其内部状态（记忆）来处理可变长度的输入序列。RNN已被应用于序列预测、文本分析和语音识别。

图4.31展示了循环神经网络及其展开结构的示意图。$X$是序列输入数据，$O$是序列输出数据，$h$是循环单元（也称为单元），$v$是反馈回路。如图4.31所示，循环结构在网络中重复出现。$h$循环单元可以实现为长短期记忆（LSTM）网络单元和门控循环单元（GRU）。

**图4.31：** 循环神经网络及其展开结构的示意图
（来源：https://en.wikipedia.org/wiki/Recurrent_neural_network）

图4.32展示了一篇有趣的文章，解释了RNN、LSTM和GRU之间的区别。

**图4.32：** RNN、LSTM和GRU的示意图
（来源：http://dprogrammer.org/rnn-lstm-gru）

图4.33展示了四种类型的循环神经网络。

- **一对一：** 一个输入和一个输出
- **一对多：** 一个输入和多个输出
- **多对一：** 多个输入和一个输出
- **多对多：** 多个输入和多个输出

**图4.33：** 不同类型的普通RNN
（来源：https://calvinfeng.gitbook.io/machine-learning-notebook/supervised-learning/recurrent-neural-network/recurrent_neural_networks）

有关递归神经网络的更多详情，请参阅以下内容：
https://stanford.edu/~shervine/teaching/cs-230/cheatsheet-recurrent-neural-networks
https://www.simplilearn.com/tutorials/deep-learning-tutorial/rnn

### 4.4.1 普通RNN

普通RNN是最简单的循环神经网络，它具有一个输入向量、一个输出向量和一个循环单元或单元，如图4.34所示。在循环单元内部，有一个激活函数，称为*tanh*。你也可以使用不同的激活函数。

**图4.34：** 普通RNN结构
（来源：https://subscription.packtpub.com/book/data/9781789340990/5/ch05lvl1sec21/vanilla-rnns）

实现普通RNN最简单的方法是使用名为SimpleRNN的Keras函数；有关更多详情，请参阅以下链接：

```
https://www.tensorflow.org/api_docs/python/tf/keras/layers/SimpleRNN
https://keras.io/api/layers/recurrent_layers/simple_rnn/
```

以下是另一个使用Keras SimpleRNN的普通RNN示例。它来自一个名为Easy-deep-learning-with-Keras的令人印象深刻的网站，该网站包含许多关于深度学习神经网络的示例代码；参见图4.35。

```
https://github.com/buomsoo-kim/Easy-deep-learning-with-Keras/blob/master/3.%20RNN/1-Basic-RNN/1-1-vanilla-rnn.py
```

（来源：https://github.com/buomsoo-kim/Easy-deep-learning-with-Keras）

### 4.4.2 长短期记忆

长短期记忆（LSTM）是最流行的循环神经网络架构。与传统的前馈神经网络不同，LSTM具有反馈连接。它可以处理单个输入数据（例如，一张图像）和数据序列（例如，视频中的图像序列）。LSTM网络是为了解决梯度消失问题而开发的，非常适合基于时间序列数据的分类和预测。

图4.36展示了一个普通的LSTM单元，由一个单元、一个输入门、一个输出门和一个遗忘门组成。单元在任意时间间隔内记住值，三个门调节进出单元的信息流。

**图4.36：** 长短期记忆单元结构
（来源：https://en.wikipedia.org/wiki/Long_short-term_memory）

LSTM通常用于以下方面：

- 时间序列预测
- 时间序列异常检测
- 语音识别
- 语言翻译
- 音乐创作
- 文本生成
- 手写识别
- 人体动作识别
- 机器人控制

LSTM网络有五种类型：

- LSTM经典型
- 窥孔连接
- 门控循环单元
- 乘法LSTM（2017）
- 带注意力的LSTM

有关五种LSTM网络类型的更多信息，请参阅以下网站：
https://blog.exxactcorp.com/5-types-lstm-recurrent-neural-network/

现在，让我们看一些RNN Python示例代码。示例4.18展示了一个简单的Keras SimpleRNN示例。

```
示例 4.18  SIMPLERNN.PY 程序

#示例 4.18 SimpleRNN.py
#https://www.tensorflow.org/api_docs/python/tf/keras/layers/SimpleRNN
import tensorflow as tf
import numpy as np

i = 4
s = 5
n = 1
inputs = np.random.random([i, s, n]).astype(np.float32)
simple_rnn = tf.keras.layers.SimpleRNN(i)
print(inputs)

output = simple_rnn(inputs)  # 输出形状为 `[32, 4]`。
print(output)
```

这是该示例的输出，显示了SimpleRNN的输入和输出：

```
[[[0.62100476]
  [0.6268874 ]
  [0.29603383]
  [0.7806354 ]
  [0.2677117 ]]

 [[0.07438648]
  [0.4314253 ]
  [0.8583106 ]
  [0.37769878]
  [0.6659656 ]]

 [[0.7893332 ]
  [0.52695924]
  [0.7091379 ]
  [0.7229491 ]
  [0.4395296 ]]

 [[0.7297753 ]
  [0.9190028 ]
  [0.16167772]
  [0.24619947]
  [0.00972256]]]
```

```
tf.Tensor(
[[ 0.74350387  0.14273308 -0.606336    0.03686696]
 [ 0.9149856  -0.29274157 -0.41164276 -0.18939926]
 [ 0.86783993 -0.00522089 -0.5399761  -0.09883117]
 [ 0.2526757   0.2733288  -0.5457421   0.54237866]], shape=(4, 4),
dtype=float32)
```

示例4.19是另一个Keras SimpleRNN示例，展示了如何创建RNN模型并显示模型摘要。

### 示例 4.19 SIMPLERNN2.PY 程序

```
#示例 4.19 SimpleRNN2.py
from keras.models import Sequential
from keras.layers import Dense, SimpleRNN, Activation
from keras import optimizers

model = Sequential()
model.add(SimpleRNN(50, input_shape = (49,1), return_sequences = False))
model.add(Dense(46))
model.add(Activation('softmax'))

adam = optimizers.Adam(lr = 0.001)
model.compile(loss = 'categorical_crossentropy', optimizer = adam, metrics = ['accuracy'])
print(model.summary())
```

这是前一个示例的输出，显示了SimpleRNN的输入和输出：

```
Model: "sequential_1"
__________________________________________________________________________________________________
Layer (type)                    Output Shape         Param #     
==================================================================================================
simple_rnn_1 (SimpleRNN)        (None, 50)           2600        
__________________________________________________________________________________________________
dense_1 (Dense)                  (None, 46)           2346        
__________________________________________________________________________________________________
activation_1 (Activation)        (None, 46)           0           
==================================================================================================
Total params: 4,946
Trainable params: 4,946
Non-trainable params: 0
__________________________________________________________________________________________________
None
```

以下是另一个Keras SimpleRNN示例，用于预测航空公司乘客数量，该示例基于 https://www.datatechnotes.com/2018/12/rnn-example-with-keras-simplernn-in.html 的示例代码修改而成。首先，从网站获取航空公司乘客数据：

```
df = pd.read_csv('https://raw.githubusercontent.com/jbrownlee/Datasets/master/airline-passengers.csv', usecols=[1], engine='python')
```

然后，将前80%的数据作为训练数据，剩余20%用于预测。

```
Tp = int(df.shape[0]*0.8)
```

接着，构建一个简单的RNN模型，用训练数据（总数据的前80%）训练模型，预测数据，最后绘制结果。

```
#Example 4.20
#Modified based on:
#https://www.datatechnotes.com/2018/12/rnn-example-with-keras-simplernn-in.html
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from keras.models import Sequential
from keras.layers import Dense, SimpleRNN

# convert into dataset matrix
def convertToMatrix(data, step):
    X, Y =[], []
    for i in range(len(data)-step):
        d=i+step
        X.append(data[i:d,])
        Y.append(data[d,])
    return np.array(X), np.array(Y)

# https://www.kaggle.com/rakannimer/air-passengers
#df = pd.read_csv('AirPassengers.csv', usecols=[1], engine='python')
df = pd.read_csv('https://raw.githubusercontent.com/jbrownlee/Datasets/master/airline-passengers.csv', usecols=[1], engine='python')
df.head()
plt.plot(df)
plt.show()

step = 4
N = df.shape[0]
Tp = int(df.shape[0]*0.8)
```

```
values=df.values
train,test = values[0:Tp,:], values[Tp:N,:]

# add step elements into train and test
test = np.append(test,np.repeat(test[-1,],step))
train = np.append(train,np.repeat(train[-1,],step))

trainX,trainY =convertToMatrix(train,step)
testX,testY =convertToMatrix(test,step)
trainX = np.reshape(trainX, (trainX.shape[0], 1, trainX.shape[1]))
testX = np.reshape(testX, (testX.shape[0], 1, testX.shape[1]))

model = Sequential()
model.add(SimpleRNN(units=32, input_shape=(1,step),
activation="relu"))
model.add(Dense(8, activation="relu"))
model.add(Dense(1))
model.compile(loss='mean_squared_error', optimizer='rmsprop')
model.summary()

model.fit(trainX,trainY, epochs=10, batch_size=16, verbose=2)
trainPredict = model.predict(trainX)
testPredict= model.predict(testX)
predicted=np.concatenate((trainPredict,testPredict),axis=0)

trainScore = model.evaluate(trainX, trainY, verbose=0)
print(trainScore)

index = df.index.values

plt.plot(df,label='Data')
plt.plot(predicted,label='Prediction')
plt.axvline(df.index[Tp], c="r")
plt.legend()
plt.show()
```

这是示例的输出，展示了SimpleRNN的输入和输出：

```
Model: "sequential_1"
_________________________________________________________________
Layer (type)                Output Shape              Param #   
=================================================================
simple_rnn_1 (SimpleRNN)    (None, 32)                1184      
_________________________________________________________________
dense_1 (Dense)             (None, 8)                 264       
_________________________________________________________________
dense_2 (Dense)             (None, 1)                 9         
=================================================================
Total params: 1,457
Trainable params: 1,457
Non-trainable params: 0
_________________________________________________________________
```

```
Total params: 1,457
Trainable params: 1,457
Non-trainable params: 0

Epoch 1/10
 - 0s - loss: 41144.4444
Epoch 2/10
 - 0s - loss: 17512.6174
Epoch 3/10
 - 0s - loss: 8119.1773
Epoch 4/10
 - 0s - loss: 4370.8642
Epoch 5/10
 - 0s - loss: 2613.2462
Epoch 6/10
 - 0s - loss: 2054.8084
Epoch 7/10
 - 0s - loss: 1925.8166
Epoch 8/10
 - 0s - loss: 1789.0628
Epoch 9/10
 - 0s - loss: 1733.9799
Epoch 10/10
 - 0s - loss: 1731.7953
1606.9956946331522
```

图4.37展示了示例4.20的输出，显示了原始数据、预测值以及代表80%预测点的垂直红线。x轴由不同时间点的数据点组成，y轴由航空乘客数量组成。在80%预测点之后的预测结果与原始数据吻合良好，尽管模型之前从未见过这些数据。

示例4.21展示了如何创建一个简单的Keras LSTM网络。它基于TensorFlow RNN网站 (https://www.tensorflow.org/guide/keras/rnn) 修改而成。

## 示例 4.21 SimpleLSTM.py 程序

```
#Example 4.21 SimpleLSTM.py
#Based on
#https://www.tensorflow.org/guide/keras/rnn
from tensorflow import keras
from tensorflow.keras import layers
model = keras.Sequential()
model.add(layers.Embedding(input_dim=100, output_dim=32))
model.add(layers.LSTM(64))
model.add(layers.Dense(1))
model.summary()
```

![](img/0af3630b4fb74ae50fd5239700832216_216_0.png)

**图 4.37：** 示例 4.17 的绘图输出

这是示例的输出，展示了LSTM网络的摘要：

```
Model: "sequential"

Layer (type)                Output Shape              Param #
=================================================================
embedding (Embedding)       (None, None, 32)          3200
_________________________________________________________________
lstm (LSTM)                 (None, 64)                24832
_________________________________________________________________
dense (Dense)               (None, 1)                 65
=================================================================
Total params: 28,097
Trainable params: 28,097
Non-trainable params: 0
```

## 4.4.3 自然语言处理与Python自然语言工具包

自然语言处理（NLP）是人工智能的一种形式，它处理人类（自然）语言，特别是处理和分析大量的自然语言数据。NLP的主要挑战包括语音识别、自然语言理解和自然语言生成。

Python自然语言工具包（NLTK）是一个领先的开源自然语言处理库。它提供了易于使用的接口，包含超过50个语料库词汇资源（如WordNet）。在语言学中，语料库是由大量结构化文本集合组成的语言资源。NLTK拥有多个用于分类、分词、词干提取、标注、解析、语义推理等的库。

有关NLTK的更多详细信息，请参阅以下内容：

https://www.nltk.org/

示例4.22展示了一个使用NLTK库进行文本分析的Python示例代码。代码中的文本来自维基百科页面“人工智能”（https://en.wikipedia.org/wiki/Artificial_intelligence）。

```
# Example 4.22 The NLTK.py Program
# https://www.nltk.org/
# pip install nltk
import nltk
nltk.download('maxent_ne_chunker')
nltk.download('words')

sentence = """
Artificial intelligence (AI), is intelligence demonstrated by machines,
    unlike the natural intelligence displayed by humans and animals.
    Leading AI textbooks define the field as the study of "intelligent agents":
        any device that perceives its environment and takes actions that
        maximize its
            chance of successfully achieving its goals.[3] Colloquially, the
            term
                "artificial intelligence" is often used to describe machines (or
                computers)
                    that mimic "cognitive" functions that humans associate with the
                    human mind,
                        such as "learning" and "problem solving".[4]
"""
tokens = nltk.word_tokenize(sentence)
print(tokens)
tagged = nltk.pos_tag(tokens)
print(tagged)
entities = nltk.chunk.ne_chunk(tagged)
print(entities)
```

以下是示例的输出，展示了文本的标记、标签和实体。此代码块显示了文本的标记实体。

```
['Artificial', 'intelligence', '(', 'AI', ')', ',', 'is', 'intelligence', 'demonstrated', 'by', 'machines', ',', 'unlike', 'the', 'natural', 'intelligence', 'displayed', 'by', 'humans', 'and', 'animals', '.', 'Leading', 'AI', 'textbooks', 'define', 'the', 'field', 'as', 'the', 'study', 'of', '"intelligent', 'agents', '":', 'any', 'device', 'that', 'perceives', 'its', 'environment', 'and', 'takes', 'actions', 'that', 'maximize', 'its', 'chance', 'of', 'successfully', 'achieving', 'its', 'goals.', '[3]', 'Colloquially', ',', 'the', 'term', '"artificial', 'intelligence"', 'is', 'often', 'used', 'to', 'describe', 'machines', '(', 'or', 'computers', ')', 'that', 'mimic', '"cognitive"', 'functions', 'that', 'humans', 'associate', 'with', 'the', 'human', 'mind', ',', 'such', 'as', '"learning"', 'and', '"problem', 'solving".', '[4]']
```

以下代码块显示了文本的标签实体：

```
[('Artificial', 'JJ'), ('intelligence', 'NN'), ('(', '('), ('AI', 'NNP'), (')', ')'), (',', ','), ('is', 'VBZ'), ('intelligence', 'NN'), ('demonstrated', 'VBN'), ('by', 'IN'), ('machines', 'NNS'), (',', ','), ('unlike', 'IN'), ('the', 'DT'), ('natural', 'JJ'), ('intelligence', 'NN'), ('displayed', 'VBN'), ('by', 'IN'), ('humans', 'NNS'), ('and', 'CC'), ('animals', 'NNS'), ('.', '.'), ('Leading', 'VBG'), ('AI', 'NNP'), ('textbooks', 'NNS'), ('define', 'VBP'), ('the', 'DT'), ('field', 'NN'), ('as', 'IN'), ('the', 'DT'), ('study', 'NN'), ('of', 'IN'), ('"intelligent', 'JJ'), ('agents', 'NNS'), ('"', '""'), (':', ':'), ('any', 'DT'), ('device', 'NN'), ('that', 'WDT'), ('perceives', 'VBZ'), ('its', 'PRP$'), ('environment', 'NN'), ('and', 'CC'), ('takes', 'VBZ'), ('actions', 'NNS'), ('that', 'IN'), ('maximize', 'VB'), ('its', 'PRP$'), ('chance', 'NN'), ('of', 'IN'), ('successfully', 'RB'), ('achieving', 'VBG'), ('its', 'PRP$'), ('goals.', 'NNS'), ('[', '$'), ('3', 'CD'), (']', 'NNP'), ('Colloquially', 'NNP'), (',', ','), ('the', 'DT'), ('term', 'NN'), ('"artificial', 'JJ'), ('intelligence', 'NN'), ('"', '""'), ('is', 'VBZ'), ('often', 'RB'), ('used', 'VBN'), ('to', 'TO'), ('describe', 'VB'), ('machines', 'NNS'), ('(', '('), ('or', 'CC'), ('computers', 'NNS'), (')', ')'), ('that', 'IN'), ('mimic', 'JJ'), ('"cognitive"', 'JJ'), ('functions', 'NNS'), ('that', 'WDT'), ('humans', 'NNS'), ('associate', 'VBP'), ('with', 'IN'), ('the', 'DT'), ('human', 'JJ'), ('mind', 'NN'), (',', ','), ('such', 'JJ'), ('as', 'IN'), ('"learning"', 'VBG'), ('and', 'CC'), ('"problem', 'NN'), ('solving".', 'NN'), ('[', 'VB'), ('4', 'CD'), (']', 'NN')]
```

以下代码块显示了文本的实体部分：

```
(S
  (GPE Artificial/JJ)
  intelligence/NN
  (/(
  AI/NNP
  )/)
  ,/,
```

## 4.5 Transformers

Transformers 是由 Hugging Face 在 2017 年推出的一种新型深度学习神经网络，主要用于自然语言处理领域。Transformers 基于一种称为 *注意力* 的概念，这是一种根据输入不同部分的重要性进行加权的机制。Transformers 的创建和发展证明了大型预训练模型在处理机器翻译和问答等 NLP 任务方面的有效性。Transformers 正在使循环神经网络逐渐过时。

Transformers 由多个堆叠的编码器（形成编码器层）、多个堆叠的解码器（形成解码器层）以及一系列注意力层（形成自注意力和编码器-解码器注意力）组成。

与循环神经网络一样，Transformers 旨在处理序列数据。但是，与 RNNs 不同，Transformers 不需要按正确顺序处理序列数据。例如，如果输入数据是自然语言句子，Transformers 不需要先处理开头再处理结尾。因此，Transformers 允许更多的并行化，从而缩短训练时间。

以下是三种主要的 Transformers 类型：

- **BERT：** 双向编码器表示来自 Transformers
- **ALBERT：** 一个轻量级的 BERT
- **GPT：** 生成式预训练 Transformer

Transformers 已在 TensorFlow 和 PyTorch 中实现。详情请参阅以下 Transformers GitHub 网站：

```
https://github.com/huggingface/transformers
```

### 4.5.1 BERT 和 ALBERT

**BERT**（双向编码器表示来自 Transformers）是一个用于自然语言处理的库。BERT 由 Jacob Devlin 及其同事于 2018 年在 Google 创建并发布。Google 使用 BERT 来更好地理解用户的搜索查询。最初的英语 BERT 模型在预训练中使用了两个语料库：BookCorpus 和英语维基百科，它们总共包含约 16GB 的未压缩文本。

**ALBERT** 是 BERT 的“轻量级”版本。ALBERT 使用两种参数缩减技术来减少内存需求并提高训练速度。Google 的 ALBERT 在三个流行的自然语言理解基准测试中取得了最高分：GLUE、RACE 和 SQuAD 2.0。Google 通过 ALBERT 引入了三项杰出的创新：分解嵌入参数化、跨层参数共享和句子间一致性损失。因此，大型 ALBERT 模型的参数比 BERT-large 少约 18 倍。

图 4.38 显示了机器在 RACE 挑战中的表现，其中 ALBERT 超越了其他模型。

![](img/0af3630b4fb74ae50fd5239700832216_221_0.png)

**图 4.38：** 机器在 RACE 挑战中的表现
（来源：https://ai.googleblog.com/2019/12/albert-lite-bert-for-self-supervised.html?m=1）

示例 4.23 展示了使用 Transformers 进行文本情感分析的 Python 示例代码。

```python
# Example 4.23
# https://github.com/huggingface/transformers
# pip install transformers
# https://aka.ms/vs/16/release/vc_redist.x64.exe

from transformers import pipeline
classifier = pipeline('sentiment-analysis')
classifier('This is a good movie.')
```

这是示例的输出，显示分类结果为正面：

```
[{'label': 'POSITIVE', 'score': 0.9998612999916077}]
```

### 练习 4.19

修改前面的示例 Python 代码，选择一些不同的句子，并确保有些是正面的，有些是负面的。对结果进行评论。

示例 4.24 展示了使用 Transformers 进行问答的 Python 示例代码。

### 示例 4.24 TRANSFORMERS2.PY 程序

```python
#Example 4.24
from transformers import pipeline
question_answerer = pipeline('question-answering')
question_answerer({
    'question': 'What is the name of the company?',
    'context': 'We created Biox Systems Ltd company back in the year of 2000.'
})
```

这是示例的输出，显示了问题的答案：

```
{'answer': 'Biox Systems Ltd',
 'end': 27,
 'score': 0.7553602457046509,
 'start': 11}
```

### 练习 4.20

修改前面的示例 Python 代码，选择一段不同的文本，并提出不同的问题。对结果进行评论。

### 4.5.2 GPT-3

生成式预训练 Transformer（GPT）是一种自回归自然语言处理模型，它使用深度学习神经网络来生成类似人类的文本。GPT 由位于旧金山的人工智能研究实验室 OpenAI 创建。目前有三个版本：

- GPT
- GPT-2
- GPT-3

最新的 GPT-3 拥有 1750 亿个机器学习参数，并于 2020 年 7 月以其惊人的能力引起了全世界的关注。这里有一个关于 GPT-3 演示的令人印象深刻的 YouTube 视频：

```
https://www.youtube.com/watch?v=8V20HkoiNtc&t=502s
```

在 GPT-3 之前，最大的语言模型是微软的 Turing-NLG，拥有 170 亿个参数，于 2020 年 2 月发布。已经有一些初创公司使用 GPT-3 来提供很酷的服务。

**Dover.io** 允许用户根据简单的关键词创建职位描述。有关职位描述创建器 - Dover.io 的更多详细信息，请参阅以下内容。

```
https://www.dover.io/tools/job-description-rewriter
```

**Fitness AI** 是一款 iPhone 应用程序，它使用人工智能生成个性化的锻炼计划。免费向 GPT-3 提出与健康或健身相关的问题。

```
https://www.fitnessai.com/
```

**OthersideAI** 允许用户根据几个要点列表生成电子邮件消息。

```
https://www.othersideai.com/
```

**Philosopher AI** 允许用户提出哲学问题。您需要为该服务付费。

```
https://philosopherai.com/
```

**CopyAI** 帮助用户根据您的输入自动生成专业的营销文案。它声称能够自动化文案创作中繁琐且常常令人沮丧的部分。

```
https://www.copy.ai/
```

### 4.5.3 Switch Transformers

2021 年初，Google Brain 的研究人员开发了一种新的开源 AI 模型用于 NLP，称为 Switch Transformer，它拥有惊人的 1.6T 参数，几乎是 GPT-3 的十倍。Switch Transformer 的训练速度也比之前的架构提高了七倍。Switch Transformer 使用一个开关前馈神经网络（FFN）层来替代 Transformer 架构中的标准 FFN 层。每个开关层包含多个 FFN，称为 *专家*，而不是单个 FFN。Switch Transformer 架构基于混合专家（MoE）的概念。这种方法简化了计算并降低了通信成本。

在撰写本书时，Google 尚未发布 Switch Transformer 的预训练模型权重；有关 Switch Transformer 的更多详细信息，请访问以下内容：

```
https://arxiv.org/abs/2101.03961
https://github.com/tensorflow/mesh/blob/master/mesh_tensorflow/transformer/
```

## 4.6 图神经网络

尽管循环神经网络在自然语言处理领域已被 Transformers 取代，但它们在需要顺序决策和强化学习的许多领域仍然有用。循环神经网络通常按顺序接收输入数据，例如时间序列数据或语言文本。图神经网络（GNN）是一种特殊类型的循环神经网络，可以将图作为输入数据。GNN 已用于许多应用，例如分析社交媒体数据和分子结构。还有用于量子化学分析的量子图神经网络（QGNNs）。QGNNs 已应用于学习量子动力学、图聚类和图同构分类。

卷积神经网络在具有规则网格结构的数据（如图像）上表现良好，但在图上则不然，因为图的大小是任意的且拓扑结构复杂。

以下网站对 GNN 进行了友好的介绍。它还涵盖了 GNN 的未来，包括量子图神经网络（QGNNs）。

```
https://www.kdnuggets.com/2020/11/friendly-introduction-graph-neural-networks.html
```

以下网站介绍了 GNN 及其应用，例如建模现实世界的物理系统、分子指纹、蛋白质界面预测、建模社交互动等。

```
https://neptune.ai/blog/graph-neural-network-and-some-of-gnn-applications
```

以下是 Google DeepMind 的 GNN 实现：

```
https://github.com/deepmind/graph_nets
```

以下是 Facebook PyTorch 的 GNN 实现：

```
https://github.com/rusty1s/pytorch_geometric
```

有关 GNN 的更多详细信息，请访问以下网站：

```
https://theaisummer.com/Graph_Neural_Networks/
https://www.dgl.ai/
```

## 4.6.1 SuperGLUE

SuperGlue 是 Magic Leap 进行的一个 CVPR 2020 研究项目。CVPR（计算机视觉与模式识别会议）是计算机视觉领域的顶级年度盛会，除了主会议外，还包括多个配套研讨会和短期课程。SuperGlue 网络是一个结合了最优匹配层的图神经网络（GNN），经过训练以匹配两组稀疏的图像特征。本仓库包含运行基于 SuperPoint 关键点和描述符的 SuperGlue 匹配网络的 PyTorch 代码和预训练权重。给定一对图像，你可以使用此仓库提取图像对的匹配特征。详情请参见以下链接。

```
https://github.com/magicleap/SuperGluePretrainedNetwork
https://psarlin.com/superglue/
```

## 4.7 贝叶斯神经网络

传统的深度学习神经网络其参数值是固定的；因此，它们也被称为*确定性神经网络*。传统的深度学习神经网络在许多应用中取得了成功。然而，它们也有一些缺点。例如，当需要在其预测中生成预测不确定性时，仅仅知道输入-输出映射是不够的。当可用数据有限或数据未覆盖整个感兴趣空间时，这一点可能很重要。

贝叶斯神经网络（BNNs）的开发就是为了解决这些问题。贝叶斯神经网络是一种权重或参数表示为分布而非确定性值的神经网络，并使用贝叶斯推断进行学习。贝叶斯神经网络的输出也是一个分布，而不是一个固定值。

图 4.39 展示了传统神经网络与贝叶斯神经网络之间的区别。

![](img/0af3630b4fb74ae50fd5239700832216_225_0.png)

以下是 Keras 网站上关于概率贝叶斯神经网络的内容，提供了详细介绍和一个包含源代码的 Google Colab IPython Notebook。你可以通过点击 "View in Colab" 链接访问代码。

```
https://keras.io/examples/keras_recipes/bayesian_neural_networks/
```

图 4.40 展示了 Google Colab 代码的修改版本。你可以通过以下链接访问修改后的代码，或者将名为 `Copy_of_bayesian_neural_networks_wine.ipynb` 的文件上传到你的 Google Colab。

![](img/0af3630b4fb74ae50fd5239700832216_226_0.png)

**图 4.40：** Keras 网站上关于概率贝叶斯神经网络的对应 Google Colab 代码

> （来源：https://colab.research.google.com/drive/1hs_3acGOq5NHoJ7l7tObri-uMTJE20q0#scrollTo=13ypK49LNsHo）

修改后的代码执行了三个实验来预测葡萄酒质量。

**实验 1：标准神经网络** 在此实验中，使用基本的确定性模型来预测葡萄酒质量。从以下输出可以看出，对于每个输入，只预测了一个固定值：

```
Predicted: 5.8 - Actual: 6.0
Predicted: 5.6 - Actual: 6.0
Predicted: 6.1 - Actual: 6.0
Predicted: 5.4 - Actual: 6.0
Predicted: 5.5 - Actual: 5.0
Predicted: 5.5 - Actual: 6.0
Predicted: 5.8 - Actual: 5.0
Predicted: 5.6 - Actual: 8.0
Predicted: 6.6 - Actual: 6.0
Predicted: 6.1 - Actual: 7.0
```

**实验 2：贝叶斯神经网络（BNN）** 在此实验中，使用贝叶斯神经网络模型来预测葡萄酒质量。

以下输出显示，对于每个输入，预测了一个均值、一个最小值和一个最大值：

```
Predictions mean: 6.08, min: 5.47, max: 6.34, range: 0.86 - Actual: 6.0
Predictions mean: 5.46, min: 4.78, max: 5.96, range: 1.17 - Actual: 6.0
Predictions mean: 6.11, min: 5.75, max: 6.38, range: 0.63 - Actual: 6.0
Predictions mean: 5.19, min: 4.58, max: 5.81, range: 1.23 - Actual: 6.0
Predictions mean: 5.25, min: 4.76, max: 5.84, range: 1.08 - Actual: 5.0
Predictions mean: 5.15, min: 4.49, max: 5.79, range: 1.29 - Actual: 6.0
Predictions mean: 5.89, min: 5.23, max: 6.26, range: 1.03 - Actual: 5.0
Predictions mean: 5.53, min: 4.7, max: 6.15, range: 1.46 - Actual: 8.0
Predictions mean: 6.36, min: 6.12, max: 6.52, range: 0.4 - Actual: 6.0
Predictions mean: 6.02, min: 5.57, max: 6.31, range: 0.74 - Actual: 7.0
```

**实验 3：概率贝叶斯神经网络** 此实验使用概率贝叶斯神经网络模型来预测葡萄酒质量。以下是输出。如你所见，输出现在是一个分布，包括预测的均值、方差和置信区间（CI）。

```
Prediction mean: 5.99, stddev: 0.75, 95% CI: [7.47 - 4.52] - Actual: 6.0
Prediction mean: 5.3, stddev: 0.7, 95% CI: [6.68 - 3.93] - Actual: 6.0
Prediction mean: 6.05, stddev: 0.77, 95% CI: [7.57 - 4.54] - Actual: 6.0
Prediction mean: 5.22, stddev: 0.69, 95% CI: [6.58 - 3.86] - Actual: 6.0
Prediction mean: 5.2, stddev: 0.69, 95% CI: [6.56 - 3.85] - Actual: 5.0
Prediction mean: 5.15, stddev: 0.69, 95% CI: [6.5 - 3.8] - Actual: 6.0
Prediction mean: 6.02, stddev: 0.75, 95% CI: [7.5 - 4.55] - Actual: 5.0
Prediction mean: 5.93, stddev: 0.74, 95% CI: [7.38 - 4.47] - Actual: 8.0
Prediction mean: 6.61, stddev: 0.87, 95% CI: [8.32 - 4.9] - Actual: 6.0
Prediction mean: 5.77, stddev: 0.75, 95% CI: [7.24 - 4.29] - Actual: 7.0
```

你也可以在图表上绘制均值、最大值和最小值。图 4.41 展示了绘制预测均值、最大值和最小值的代码（上图），以及对应的图表（下图）。

以下是关于贝叶斯神经网络的一些有趣教程和项目列表：

- https://github.com/JavierAntoran/Bayesian-Neural-Networks
- https://davidstutz.de/a-short-introduction-to-bayesian-neural-networks/
- https://sanjaykthakur.com/2018/12/05/the-very-basics-of-bayesian-neural-networks/
- http://edwardlib.org/tutorials/bayesian-neural-network
- http://krasserm.github.io/2019/03/14/bayesian-neural-networks/
- https://nbviewer.jupyter.org/github/krasserm/bayesian-machine-learning/blob/dev/bayesian-neural-networks/bayesian_neural_networks.ipynb
- https://github.com/krasserm/bayesian-machine-learning
- https://inferpy.readthedocs.io/en/0.0.3/notes/guidebayesian.html

![](img/0af3630b4fb74ae50fd5239700832216_228_0.png)

![](img/0af3630b4fb74ae5fd5239700832216_228_1.png)

**图 4.41：** 绘制预测均值、最大值和最小值的代码（上图），以及对应的图表（下图）
（来源：https://colab.research.google.com/drive/1hs_3acGOq5NHoJ7l7tObri-uMTJE20q0#scrollTo=13ypK49LNsHo）

## 4.8 元学习

元学习是人工智能中近年来流行的另一种方法。*Meta* 是一个希腊词，意思是“之后”或“超越”。当用作前缀时，*meta* 意思是“关于”。因此，元学习是“关于学习的学习”或“学会学习”。

# 第二部分 ■ 机器学习与深度学习

*元学习*一词由 Donald Maudsley 于 1979 年提出，他描述了一种机制，通过这种机制，人们变得“越来越能掌控他们内化的感知、探究、学习和发展的模式”。后来在 1985 年，John Biggs 使用元学习的概念来描述“意识到自己的学习并掌控它”的状态。你可以将元学习描述为对学习过程本身的意识和理解，就像思考思考一样。

人工智能中的元学习本质上是关于使用高级或元级人工智能来优化低级人工智能，使其能够学会有效且快速地学习，如图 4.42 所示。

![](img/0af3630b4fb74ae50fd5239700832216_229_0.png)

以下是两篇有趣的文章，对元学习进行了全面介绍，包括其背后的数学原理：

```
https://jameskle.com/writes/meta-learning-is-all-you-need
https://lilianweng.github.io/lil-log/2018/11/30/meta-learning.html
```

以下两个 GitHub 站点提供了一个精选的元学习论文、代码、书籍、博客、视频、数据集和其他资源列表。

```
https://github.com/sudharsan13296/Awesome-Meta-Learning
https://github.com/dragen1860/awesome-meta-learning
```

以下 GitHub 站点提供了本书的所有代码示例：

```
https://github.com/sudharsan13296/Hands-On-Meta-Learning-With-Python
```

以下两个 GitHub 站点是使用 PyTorch 实现的元学习项目。

```
https://github.com/learnables/learn2learn
https://github.com/yaoyao-liu/meta-transfer-learning
https://github.com/facebookresearch/LearningToLearn/tree/main/ml3
```

## 4.9 总结

本章对深度学习进行了全面概述。深度学习是人工智能最重要的方面，也是机器学习的一个子集。深度学习是人工智能领域最热门的研究课题。

深度学习神经网络建立在传统神经网络（也称为人工神经网络）的基础上。深度学习神经网络通常可分为两类：卷积神经网络和循环神经网络。卷积神经网络是最流行的深度学习神经网络，包括LeNet、AlexNet、GoogLeNet（Inception）、VGG、ResNet、DenseNet、MobileNet、YOLO等网络。

除了传统的卷积神经网络，还有一些新型网络，如U-Net、自编码器、孪生神经网络和胶囊网络。

循环神经网络是另一种流行的深度学习神经网络。卷积神经网络专门处理图像，而循环神经网络专门处理序列。

Transformer是新型的深度学习神经网络，主要用于自然语言处理领域。Transformer正逐渐使循环神经网络过时。

图神经网络是一种特殊的循环神经网络，可以将图作为输入数据。

贝叶斯神经网络是一种权重或参数表示为分布而非确定值的神经网络。贝叶斯神经网络的学习是通过贝叶斯推断完成的。

## 4.10 章节复习题

- Q4.1. 机器学习和深度学习有什么区别？
- Q4.2. 什么是人工神经网络？
- Q4.3. 什么是卷积神经网络？
- Q4.4. 在卷积神经网络的背景下，解释卷积层、池化层、激活层、丢弃层和全连接层这些术语。
- Q4.5. 比较三种常用激活函数的特征：修正线性单元（ReLU）、双曲正切和Sigmoid函数。
- Q4.6. 使用表格比较AlexNet、Inception、VGG、ResNet、DenseNet、MobileNet和EfficientNet的特征。
- Q4.7. 什么是U-Net，它最适合用于什么？
- Q4.8. 什么是自编码器？
- Q4.9. 什么是孪生神经网络？绘制一个孪生神经网络的示意图。
- Q4.10. 零样本学习、单样本学习、少样本学习和n样本学习之间有什么区别？
- Q4.11. 什么是胶囊网络，它与卷积神经网络有何不同？
- Q4.12. 什么是循环神经网络？
- Q4.13. 什么是长短期记忆（LSTM）网络？
- Q4.14. 什么是Transformer？
- Q4.15. 什么是BERT和ALBERT？
- Q4.16. 什么是GPT-3？
- Q4.17. 什么是图神经网络？
- Q4.18. 什么是贝叶斯神经网络？

# 第三部分

## 人工智能应用

### 本部分内容：

- 第5章：图像分类
- 第6章：人脸检测与人脸识别
- 第7章：目标检测与图像分割
- 第8章：姿态检测
- 第9章：生成对抗网络与神经风格迁移
- 第10章：自然语言处理
- 第11章：数据分析
- 第12章：云计算与边缘计算

本部分涵盖流行的人工智能应用，包括一些最新发展。本部分旨在让你了解我们今天能用人工智能做什么。

# 第5章

## 图像分类

> "如果我们的时代是下一次工业革命，正如许多人所声称的那样，人工智能无疑是其驱动力之一。"
> ——李飞飞（美国计算机科学家）

## 章节大纲

- 5.1. 引言
- 5.2. 使用预训练模型进行分类
- 5.3. 使用自定义训练模型进行分类：迁移学习
- 5.4. 癌症/疾病检测
- 5.5. 用于图像分类的联邦学习
- 5.6. 基于Web的图像分类
- 5.7. 图像处理
- 5.8. 总结
- 5.9. 章节复习题

## 5.1 引言

图像分析或图像处理是深度学习中研究最多的课题。*图像处理*简单来说就是从图像中提取信息并从图像中学习。这是计算机视觉的一个重要方面。在深度学习中，图像处理主要使用卷积神经网络（CNN）完成，通常可分为图像分类、目标检测、图像分割等。

图5.1说明了图像分类、目标检测和图像分割之间的区别。*图像分类*是关于识别图像或对图像进行分类。图像分类通常可以使用深度学习神经网络（如AlexNet、GoogLeNet、VGG、ResNet、MobileNet等）来完成。*目标检测*是关于识别图像中的特定对象。目标检测通常可以使用深度学习神经网络（如基于区域的卷积神经网络（R-CNN）、你只需看一次（YOLO）等）来完成。*图像分割*意味着根据内容将图像分成不同的部分。图像分割通常可以使用Detectron、Gluon、PixelLib库等来完成。第7章包含更多关于目标检测和图像分割的细节。

![](img/0af3630b4fb74ae50fd5239700832216_235_0.png)

图像分类是最简单和最常用的图像处理技术。图像分类允许你识别图像的内容，例如，图像是狗还是猫，是哪种花，是癌症还是非癌症，等等。图像分类通过两个步骤完成，称为*训练*和*推理*，如图5.2所示。在训练期间，你向深度学习神经网络提供训练图像和目标（也称为*标签*），并调整神经网络的权重，直到其识别率（称为*准确率*）最大化。训练图像越多，神经网络越复杂，训练准确率就越高。训练完成后，你可以向网络提供查询图像，它将预测结果。使用训练好的深度学习模型对以前未见过的数据进行预测的过程称为*推理*。

对于图像分类，你可以使用预训练模型或自定义训练模型。预训练模型是在数据源（如ImageNet数据集（http://www.image-net.org/）或CIFAR-10数据集（https://www.cs.toronto.edu/~kriz/cifar.html））上训练的。ImageNet有1,000个类别，CIFAR-10由10个类别组成；因此，预训练模型将只识别这1,000个类别或10个类别。你也可以使用自己的数据集重新训练预训练模型，这称为*迁移学习*。你可以在第5.3节中找到更多关于迁移学习的细节。

![](img/0af3630b4fb74ae50fd5239700832216_236_0.png)

图像分类有无数的实际应用。例如，拍一张皮肤痣的照片；图像分类可以告诉你它是良性还是恶性。或者，拍一张花或植物的照片；它可以告诉你这是什么类型的花或植物。对于游客，它可以告诉你照片中的建筑或景点是什么。对于时尚人士，它可以告诉你照片中的衣服或鞋子是什么品牌。在医疗保健中，它还可以对X光图像、CT图像和MRI图像进行分类。潜力真的是无穷无尽的！

在本章中，我们将首先了解使用预训练模型进行图像分类，然后了解使用自定义训练模型进行图像分类，以及图像分类在医学成像中的一些应用。我们还将了解用于图像分类的联邦学习，最后，我们将了解如何开发基于Web的图像分类应用程序。

## 5.2 使用预训练模型进行分类

如第4章所示，有许多深度学习神经网络可用。使用它们进行图像分类的最简单方法是通过TensorFlow和Keras库。

示例5.1显示了一些Python代码，可以加载深度学习神经网络模型，如VGG16、ResNet50、MobileNet、Inception V3和EfficientNet，并显示模型的摘要。这些模型是在ImageNet数据集（包含1,000个类别）上预训练的。

## 示例 5.1：kerasmodel.py 程序

```python
# 示例 5.1
# https://www.tensorflow.org/api_docs/python/tf/keras/applications

from tensorflow.keras.preprocessing import image
from keras.applications.imagenet_utils import decode_predictions
import numpy as np

from tensorflow.keras.applications import (
    vgg16,
    resnet50,
    mobilenet_v2,
    inception_v3,
    efficientnet
)

# 初始化模型
# model = vgg16.VGG16(weights='imagenet')
# model = resnet50.ResNet50(weights='imagenet')
# model = mobilenet_v2.MobileNetV2(weights='imagenet')
# model = inception_v3.InceptionV3(weights='imagenet')
model = efficientnet.EfficientNetB0(weights='imagenet')
print(model.summary())
```

你需要最新的 TensorFlow 2.4 版本才能查看 EfficientNet。因此，最好在 Google Colab 中运行前面的代码，如图 5.3 所示。只需访问 Google Colab 网站 (https://colab.research.google.com/)，使用你的 Google 账户登录，创建一个新笔记本，复制并粘贴前面的代码，然后运行它。你可以单独注释掉每个模型，以查看每个模型结构的摘要。

## 练习 5.1

修改示例 5.1 中的 Python 程序，使用 `if-else` 结构来选择要显示哪个模型。

你可以在 Keras 应用网站上找到更多预定义模型，如下方链接所示。如果你感兴趣，可以在这里找到关于每个模型的更多详细信息。

https://keras.io/api/applications/

## 练习 5.2

继续上一个练习，根据 Keras 应用网站上显示的模型，在 Python 程序中添加更多模型，例如 VGG19、DenseNet201 和 EfficientNetB7。

![](img/0af3630b4fb74ae50fd5239700832216_238_0.png)

图 5.3：在 Google Colab 上运行的前面的程序

示例 5.2 展示了前面 Python 代码的修订版本。它选择一个深度学习神经网络模型，显示模型的摘要，并使用该模型对名为 elephant.jpg 的图像文件进行分类。同样，你可以单独注释掉每个模型，以查看每个模型的表现。

## 示例 5.2：kerasmodel2.py 程序

```python
# 示例 5.2
from tensorflow.keras.preprocessing import image
from keras.applications.imagenet_utils import decode_predictions
import numpy as np

from tensorflow.keras.applications import (
    vgg16,
    resnet50,
    mobilenet,
    inception_v3
)

# 初始化模型
# model = vgg16.VGG16(weights='imagenet')
# model = resnet50.ResNet50(weights='imagenet')
model = mobilenet.MobileNet(weights='imagenet')
# model = inception_v3.InceptionV3(weights='imagenet')
print(model.summary())

img_path = 'Elephant.jpg'
img = image.load_img(img_path, target_size=(224, 224))
x = image.img_to_array(img)
x = np.expand_dims(x, axis=0)
# processed_image = vgg16.preprocess_input(x)
# processed_image = resnet50.preprocess_input(x)
processed_image = mobilenet.preprocess_input(x)
# processed_image = inception_v3.preprocess_input(x)

# 预测
predictions = model.predict(x)
results = decode_predictions(predictions)
print(results)
```

## 练习 5.3

上网查找更多动物图片并下载它们。尝试使用示例 5.2 来识别它们，并评论不同模型的表现。

在 Google Colab 中，你不必先将图像下载到计算机，然后再上传到 Colab；你可以使用 `wget` 命令通过统一资源定位符 (URL) 直接从互联网将图像加载到 Colab 中。由于 `wget` 是一个外部命令，你必须在其前面加上感叹号，即 `!wget`。以下是一个从互联网获取猫图像并将其保存为 Colab 中的 `cat.jpg` 的示例：

```bash
!wget -O cat.jpg 'https://upload.wikimedia.org/wikipedia/commons/thumb/b/bb/KittyPly_edit1.jpg/1024px-KittyPly_edit1.jpg'
img_path = 'cat.jpg'
```

以下命令展示了如何在 Colab 中加载和查看 `cat.jpg` 文件：

```python
import cv2
from google.colab.patches import cv2_imshow
image = cv2.imread(img_path)
cv2_imshow(image)
```

对于许多计算机用户来说，网络摄像头或 *网络摄像头* 是处理图像的有用工具。示例 5.3 展示了如何扫描和打开计算机上所有可用的网络摄像头。它在一个 `for` 循环中遍历前五个可能的网络摄像头，在每次循环中使用 `cv2.VideoCapture()` 函数创建一个网络摄像头对象，然后检查是否可以打开它。如果你有超过五个网络摄像头，只需将数字 5 增加到适当的值。你必须在本地计算机上运行此程序。

## 示例 5.3：webcamscan.py 程序

```python
# 示例 5.3
import cv2
for i in range(5):
    print("Checking camera #{0}...".format(i))
    cap = cv2.VideoCapture(i)
    if cap.isOpened():
        print("Camera found!")
    if not cap.isOpened():
        print("Camera not found!")
```

一旦你知道计算机上哪个网络摄像头可用，你就可以使用示例 5.4 中的代码打开网络摄像头并显示实时图像。首先，使用 cv2.VideoCapture() 函数创建一个网络摄像头对象。id = 0 表示计算机上的第一个网络摄像头。然后，它使用一个 while 循环从网络摄像头持续读取图像，只要网络摄像头是打开的。在 while 循环内部，它首先使用 camera.read() 函数从网络摄像头读取图像。如果读取成功，则继续；否则，停止。然后，它使用 cv2.imshow() 函数显示图像帧。显示图像后，它使用 cv2.waitKey() 函数等待 30 毫秒，查看是否有按键被按下；如果按下了 Esc 键，则停止 while 循环。while 循环停止后，释放网络摄像头对象，并关闭所有窗口。

## 示例 5.4：webcam.py 程序

```python
# 示例 5.4
import cv2
id = 0
camera = cv2.VideoCapture(id)
# image_size = 224

while camera.isOpened():
    ok, cam_frame = camera.read()
    if not ok:
        break
    # cam_frame = cv2.resize(cam_frame, (image_size, image_size))
    cv2.imshow('video image', cam_frame)
    key = cv2.waitKey(30)
    if key == 27:  # 按 'ESC' 退出
        break

camera.release()
cv2.destroyAllWindows()
```

示例 5.5 是图像分类代码的网络摄像头版本。它首先使用网络摄像头获取图像，然后使用深度学习神经网络对网络摄像头图像进行分类。你可以单独注释掉每个模型，以查看每个模型的表现。

## 示例 5.5：kerasmodel3.py 程序

```python
# 示例 5.5
import cv2
from tensorflow.keras.preprocessing.image import img_to_array
from keras.applications.imagenet_utils import decode_predictions
from tensorflow.keras.applications import (
    vgg16,
    resnet50,
    mobilenet,
    inception_v3
)
import numpy as np

# 初始化模型
# model = vgg16.VGG16(weights='imagenet')
model = resnet50.ResNet50(weights='imagenet')
# model = mobilenet.MobileNet(weights='imagenet')
# model = inception_v3.InceptionV3(weights='imagenet')
print(model.summary())

camera = cv2.VideoCapture(0)
image_size = 224
# image_size = 299
while camera.isOpened():
    ok, cam_frame = camera.read()
    frame = cv2.resize(cam_frame, (image_size, image_size))
    numpy_image = img_to_array(frame)
    image_batch = np.expand_dims(numpy_image, axis=0)
    # processed_image = vgg16.preprocess_input(image_batch.copy())
    processed_image = resnet50.preprocess_input(image_batch.copy())
    # processed_image = mobilenet.preprocess_input(image_batch.copy())
    # processed_image = inception_v3.preprocess_input(image_batch.copy())
    # 获取每个类别的预测概率
    predictions = model.predict(processed_image)
    label = decode_predictions(predictions)
    # 格式化最终图像可视化以显示实验结果
    cv2.putText(cam_frame, "{}, {:.1f}".format(label[0][0][1],
    label[0][0][2]), (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 0, 0),
    2)

    cv2.imshow('video image', cam_frame)
    key = cv2.waitKey(30)
    if key == 27:  # 按 'ESC' 退出
        break
```

## 练习 5.4

修改示例 5.5 中的 Python 程序，每次选择一个不同的模型，运行程序并比较结果。除了从网络摄像头读取图像，你还可以修改代码以从视频文件中读取图像。提示：修改 `cv2.VideoCapture(0)` 函数，并将 0 替换为视频文件的名称。

## 5.3 使用自定义训练模型进行分类：迁移学习

虽然使用预训练模型对图像进行分类很有用，但它只能对之前指定的图像进行分类。例如，如果一个模型是在 ImageNet 上训练的，那么该模型只能对 ImageNet 定义的 1,000 种图像进行分类。如果一个模型是在 CIFAR-10 上训练的，那么它只能对 CIFAR-10 定义的 10 类图像进行分类。

因此，如果你想对新型图像进行分类，你可以使用预训练的深度学习神经网络模型作为第二个感兴趣任务（例如，在你自己的图像数据上）模型的起点。这被称为 *迁移学习*。迁移学习之所以流行，是因为它可以用相对较少的数据训练深度学习神经网络。迁移学习的潜力巨大，确实可以使图像分类变得生动起来。

示例 5.6 展示了如何创建一个定制的深度学习神经网络来训练你自己的图像数据集。在这个示例中，所有训练图像都存储在一个文件夹中，不同的类别存储在不同的子文件夹中，这些子文件夹以类别名称命名。这是一个很长的程序，因此我们将逐节介绍它。

示例 5.6a 包含第一部分，展示了如何加载所有需要的库。请注意，`h5py` 库的首选版本是 2.10.0。你可以通过输入 `pip install h5py==2.10.0` 来安装它。

## 示例 5.6A：transferlearningkeras.ipynb 程序（第 1 部分）

```python
# 示例 5.6a
# 加载所有库
# ============================================================
# pip install h5py==2.10.0
import matplotlib
from sklearn.model_selection import train_test_split
from keras.preprocessing.image import img_to_array
from keras.utils import to_categorical
from imutils import paths
import matplotlib.pyplot as plt
```

import numpy as np
import argparse
import random
import cv2
import os

示例 5.6b 展示了如何指定训练图像的文件夹，并创建相应的类别标签和类别名称。在此示例中，所有训练图像都存储在一个名为 SkinArea 的文件夹中。在该文件夹内，来自六个不同皮肤区域（即面部、前臂、前额、小腿、颈部和手掌）的皮肤图像存储在六个子文件夹中。这些文件夹以类别名称命名。

## 示例 5.6B：TRANSFERLEARNINGKERAS.IPYNB 程序（第 2 部分）

```python
# 选择图像文件夹
# =============================================================================
datapath=os.getcwd() + "\SkinArea"

# 获取图像路径并随机打乱
imagePaths = sorted(list(paths.list_images(datapath)))
random.seed()
random.shuffle(imagePaths)

# 初始化训练的轮数、初始学习率和批处理大小
batch_size=32
epochs=50
lr = 1e-3        # 初始学习率

image_size = 224 # 对于 Inception 使用 299
num_classes=0    # 分类的类别数量

# 初始化数据和标签
data = []
labels = []
classNum=[]
classNames=[]

# 获取子文件夹列表作为标签
subfolders = [ f.path for f in os.scandir(datapath) if f.is_dir() ]
i=0
for folder in subfolders:
    s = folder.split("")[-1]
    #print(s)
    classNum.append(i)
    classNames.append(s)
    i=i+1

num_classes=len(classNum)
print(classNum)
print(classNames)
print(num_classes)
```

以下是上述代码的输出，显示了类别的数值、类别的名称以及类别总数（六个）。

```
[0, 1, 2, 3, 4, 5]
['Face', 'Forearm', 'Forehead', 'LowerLeg', 'Neck', 'Palm']
6
```

示例 5.6c 展示了如何遍历训练图像文件夹（包括子文件夹）中的所有图像，读取图像，获取类别名称，并将类别名称映射为数值。这对于深度学习模型至关重要，因为模型在训练期间只能使用数值作为目标。

## 示例 5.6C：TRANSFERLEARNINGKERAS.IPYNB 程序（第 3 部分）

```python
# 创建训练数据和标签
# =================================================================
for imagePath in imagePaths:
    # 加载图像，预处理并存储在数据列表中
    image = cv2.imread(imagePath)
    image = cv2.resize(image, (image_size, image_size))
    image = img_to_array(image)
    data.append(image)

    # 从图像路径中提取类别标签并更新标签列表
    label = imagePath.split(os.path.sep)[-2]

    i=0
    for name in classNames:
        if label == name:
            label = classNum[i]
            #print(name)
            break
        i = i+1
    labels.append(label)
    #print(label)

print(labels[0:20])
```

以下输出显示了类别标签的前 20 个数值：

```
[1, 0, 3, 3, 0, 2, 1, 2, 4, 2, 1, 4, 4, 0, 2, 4, 3, 0, 2, 0]
```

示例 5.6d 展示了如何将图像数据拆分为 X 训练数据、Y 训练数据、X 测试数据和 Y 测试数据。X 是模型的输入，Y 是模型的输出。这里，所有图像被随机分为训练数据（75%）和测试数据（25%）。

## 示例 5.6D：TRANSFERLEARNINGKERAS.IPYNB 程序（第 4 部分）

```python
data = np.array(data, dtype="float") / 255.0
labels = np.array(labels)
print(labels[0:30])

# 将数据拆分为训练集（75%）和测试集（25%）
(trainX, testX, trainY, testY) = train_test_split(data, labels,
test_size=0.25, random_state=42)

# 将标签从整数转换为向量
trainY = to_categorical(trainY, num_classes=len(classNum))
testY = to_categorical(testY, num_classes=len(classNum))
```

示例 5.6e 展示了如何使用 X 和 Y 数据创建和训练模型。它使用预训练的 VGG16 模型作为基础模型，然后添加展平层、全连接层和最终输出层。通过使用预训练的基础模型，重新训练可以更高效、更快捷。有许多预训练的深度学习神经网络，例如 VGG16、ResNet50、DenseNet、MobileNet V2、Inception V3 (GoogLeNet) 和 EfficientNet。对于 EfficientNet，你需要 TensorFlow 2.4。

## 示例 5.6E：TRANSFERLEARNINGKERAS.IPYNB 程序（第 5 部分）

```python
# 创建并训练模型
# =================================================================
from keras.models import Model, load_model, Sequential
from keras.layers import Activation, Dropout, Flatten, Dense

from keras.applications import (
    vgg16,
    resnet50,
    densenet,
    mobilenet_v2,
    inception_v3,
    # efficientnet
)

#Keras 模型: https://keras.io/api/applications/
base_model = vgg16.VGG16(weights='imagenet', include_top=False,
input_shape=(image_size, image_size, 3))

#base_model = mobilenet_v2.MobileNetV2(weights='imagenet', include_top=False, input_shape=(image_size, image_size, 3))
#base_model = densenet.DenseNet201(weights='imagenet', include_top=False, input_shape=(image_size, image_size, 3))
#base_model = resnet50.ResNet50(weights='imagenet', include_top=False, input_shape=(image_size, image_size, 3))
#base_model = inception_v3.InceptionV3(weights='imagenet', include_top=False, input_shape=(image_size, image_size, 3))
#base_model = efficientnet.EfficientNetB0(weights='imagenet', include_top=False, input_shape=(image_size, image_size, 3))
#print(base_model.summary())

# 冻结层
for layer in base_model.layers:
    layer.trainable = False
# # 创建模型
model = Sequential()

# # 添加卷积基础模型
model.add(base_model)

# # 添加新层
model.add(Flatten())
model.add(Dense(1024, activation='relu'))
model.add(Dense(1024, activation='relu'))
model.add(Dense(num_classes, activation='softmax'))
print(model.summary())

# # 编译模型
model.compile(optimizer= 'adam' , loss= keras.losses.categorical_crossentropy, metrics=['accuracy'])
#model.compile(optimizer= 'sgd' , loss= keras.losses.categorical_crossentropy, metrics=['accuracy'])
#from keras.optimizers import SGD
#model.compile(loss='categorical_crossentropy',
#              optimizer=SGD(lr=1e-3),
#              metrics=['accuracy'])

# 开始训练过程
model.fit(trainX, trainY, validation_split=0.30, batch_size=32, epochs=50, verbose=2)
# 详细模式。0 = 静默，1 = 进度条，2 = 每轮一行。

#保存模型
model.save('model.h5')
```

以下是上述示例程序的输出。它首先显示了 VGG16 基础模型的摘要以及添加到基础模型的层，然后在 X 和 Y 训练数据上训练模型。根据你的计算机和训练图像的数量，此训练可能需要很长时间。

```
Model: "sequential_6"

Layer (type)                 Output Shape              Param #
=================================================================
vgg16 (Model)                (None, 7, 7, 512)         14714688
_________________________________________________________________
flatten_5 (Flatten)          (None, 25088)             0
_________________________________________________________________
dense_13 (Dense)             (None, 1024)              25691136
_________________________________________________________________
dense_14 (Dense)             (None, 1024)              1049600
_________________________________________________________________
dense_15 (Dense)             (None, 6)                 6150
=================================================================
Total params: 41,461,574
Trainable params: 26,746,886
Non-trainable params: 14,714,688
_________________________________________________________________
None
Train on 46 samples, validate on 21 samples
Epoch 1/50
 - 25s - loss: 4.6965 - accuracy: 0.1957 - val_loss: 4.2004 - val_accuracy: 0.3333
Epoch 2/50
 - 27s - loss: 5.0228 - accuracy: 0.3043 - val_loss: 5.6886 - val_accuracy: 0.1905
Epoch 3/50
 - 29s - loss: 4.2033 - accuracy: 0.4348 - val_loss: 3.1784 - val_accuracy: 0.3810
Epoch 4/50
 - 31s - loss: 1.7474 - accuracy: 0.5652 - val_loss: 1.7178 - val_accuracy: 0.3810
Epoch 5/50
 - 31s - loss: 1.0725 - accuracy: 0.5435 - val_loss: 0.3896 - val_accuracy: 0.9048

... ...

 - 33s - loss: 1.7668e-04 - accuracy: 1.0000 - val_loss: 0.1156 - val_accuracy: 0.9048
Epoch 49/50
 - 34s - loss: 1.6812e-04 - accuracy: 1.0000 - val_loss: 0.1155 - val_accuracy: 0.9048
Epoch 50/50
 - 35s - loss: 1.6058e-04 - accuracy: 1.0000 - val_loss: 0.1147 - val_accuracy: 0.9048
```

训练完成后，你将能够使用训练好的神经网络模型对您自己的图像进行分类。示例 5.6f 展示了如何加载新训练的模型，并使用 X 和 Y 测试图像评估其性能：

## 示例 5.6F：TRANSFERLEARNINGKERAS. IPYNB 程序（第 6 部分）

```python
model = load_model('model.h5')
score = model.evaluate(testX, testY, verbose=0)
print('Test loss:', score[0])
print('Test accuracy:', score[1])
```

以下是输出结果，显示了损失值和准确率。在此例中，准确率为 39%。你可以通过增加样本数量或增加训练轮次（即更多轮训练）来提高准确率。

```
Test loss: 2.6502907276153564
Test accuracy: 0.39130434
```

示例 5.6g 是用于对 X 测试图像数据进行预测的代码。

## 示例 5.6G：TRANSFERLEARNINGKERAS. IPYNB 程序（第 7 部分）

```python
names = model.predict(testX)
print(len(testX))
print((trainX[0,:].shape))
print(name)
print(testY)
```

以下是输出结果：

```
23
(224, 224, 3)
Forearm
[[0. 0. 1. 0. 0. 0.]
 [0. 0. 1. 0. 0. 0.]
 [0. 0. 0. 0. 1. 0.]
 [1. 0. 0. 0. 0. 0.]
 [1. 0. 0. 0. 0. 0.]
 [0. 0. 0. 0. 1. 0.]
 [1. 0. 0. 0. 0. 0.]
 [0. 1. 0. 0. 0. 0.]
 [0. 0. 1. 0. 0. 0.]
 [0. 0. 0. 1. 0. 0.]
 [0. 0. 0. 0. 0. 1.]
 [0. 0. 0. 1. 0. 0.]
 [0. 1. 0. 0. 0. 0.]
 [1. 0. 0. 0. 0. 0.]
 [0. 0. 0. 1. 0. 0.]
 [0. 0. 0. 0. 0. 1.]
 [0. 0. 1. 0. 0. 0.]
 [0. 0. 1. 0. 0. 0.]
 [1. 0. 0. 0. 0. 0.]
 [0. 1. 0. 0. 0. 0.]
 [0. 0. 0. 0. 1. 0.]
 [1. 0. 0. 0. 0. 0.]
 [0. 0. 1. 0. 0. 0.]]
```

示例 5.6h 是用于对特定图像文件进行预测的代码：

## 示例 5.6H：TRANSFERLEARNINGKERAS. IPYNB 程序（第 8 部分）

```python
import numpy as np
from keras.preprocessing import image
base_dir = datapath
testfile = base_dir +'\Face\elen_f4-r02-03.jpg'
image_size = 224
test_image = image.load_img(testfile , target_size=(image_size,
image_size))
test_image = image.img_to_array(test_image)
test_image = np.expand_dims(test_image, axis=0)
results = model.predict(test_image)
print(results)
i=0
prediction="Unknown"
for name in classNames:
    if results[0] [i]>0.4:
        prediction=name
        break
    i += 1
print(prediction)

plt.figure()
plt.title(str(testfile))
plt.imshow(image.load_img(testfile ))
plt.show()
```

以下是输出结果，图 5.4 是用于预测的图像：

```
[[0.0000000e+00 1.4933567e-10 0.0000000e+00 0.0000000e+00 1.0000000e+00
 0.0000000e+00]]
Neck
```

该示例的完整代码可在本书配套示例代码的第 6 章文件夹中的 Jupyter Notebook 文件 *TransferLearningKeras.ipynb* 中找到。你可以从网页浏览器中编辑和运行该文件，如图 5.5 所示。

![](img/0af3630b4fb74ae50fd5239700832216_250_0.png)

**图 5.4：** 用于分类的测试图像

![](img/0af3630b4fb74ae50fd5239700832216_250_1.png)

**图 5.5：** 在网页浏览器中的 TransferLearningKeras.ipynb 文件

**练习 5.5**

使用不同的预训练模型运行前面的 Python 程序，并评论其性能，即训练所需的时间和可达到的准确率。

**练习 6.6**

在前面的 Python 程序中添加更多基础模型，并评论其性能。

模型优化器是迁移学习的关键因素之一。更多详情，请参阅以下内容：

```
https://keras.io/api/optimizers/
```

示例 5.7 展示了另一个用于皮肤癌图像分类的迁移学习版本。在此例中，使用 `ImageDataGenerator()` 函数来存储图像，并使用 `model.fit_generator()` 函数来训练模型。同样，我们将分节展示代码。完整代码可在名为 `TransferLearningKeras2.ipynb` 的 IPython Jupyter Notebook 文件中找到，如图 5.6 所示。

![](img/0af3630b4fb74ae50fd5239700832216_251_0.png)

第一部分，如示例 5.7a 所示，展示了如何加载所有需要的库。

## 示例 5.7A：TRANSFERLEARNINGKERAS2.IPYNB 程序（第 1 部分）

```python
from keras.preprocessing.image import ImageDataGenerator
import numpy as np
import matplotlib.pyplot as plt
import os
```

第二部分，如示例 5.7b 所示，展示了如何指定训练图像和测试图像的文件夹，在此例中为 SkinArea。然后使用 ImageDataGenerator() 函数来生成训练图像数据。

## 示例 5.7B：TRANSFERLEARNINGKERAS2.IPYNB 程序（第 2 部分）

```python
train_path = os.getcwd() + "\SkinArea"
test_path = os.getcwd() + "\SkinArea"

batch_size = 16
image_size = 224 # For Inception use 299

train_datagen = ImageDataGenerator(validation_split=0.3,
                                   shear_range=0.2,
                                   zoom_range=0.2,
                                   horizontal_flip=True)

train_generator = train_datagen.flow_from_directory(
                                   directory=train_path,
                                   target_size=(image_size,image_size),
                                   batch_size=batch_size,
                                   class_mode='categorical',
                                   color_mode='rgb',
                                   shuffle=True)

x_batch, y_batch = train_generator.next()

it = train_generator.class_indices
print(it.items())
print(train_generator.n)
print(np.unique(train_generator.classes))
num_classes = len(np.unique(train_generator.classes))

fig=plt.figure(figsize=(15,6))
columns = 4
rows = 4
for i in range(1, columns*rows):
    num = np.random.randint(batch_size)
    image = x_batch[num].astype(np.int)
    fig.add_subplot(rows, columns, i)
    plt.title(y_batch[num])
    plt.imshow(image)
plt.show()
```

图 5.7 展示了一些示例训练图像的绘图。

![](img/0af3630b4fb74ae50fd5239700832216_253_0.png)

**图 5.7：** 示例训练图像

第三部分，在示例 5.7c 中，展示了如何基于 VGG16、ResNet50 等创建定制的深度学习模型；训练模型；并将其保存。

## 示例 5.7C：TRANSFERLEARNINGKERAS2.IPYNB 程序（第 3 部分）

```python
from tensorflow.keras.models import Model, load_model,Sequential
from tensorflow.keras.layers import Activation, Dropout, Flatten, Dense

from tensorflow.keras.applications import (
    vgg16,
    resnet50,
    densenet,
    mobilenet_v2,
    inception_v3,
    inception_resnet_v2,
    # efficientnet
)

#Keras Models: https://keras.io/api/applications/
base_model = vgg16.VGG16(weights='imagenet', include_top=False, input_shape=(image_size, image_size, 3))
#base_model = mobilenet_v2.MobileNetV2(weights='imagenet', include_top=False, input_shape=(image_size, image_size, 3))
#base_model = densenet.DenseNet201(weights='imagenet', include_top=False, input_shape=(image_size, image_size, 3))
#base_model = resnet50.ResNet50(weights='imagenet', include_top=False, input_shape=(image_size, image_size, 3))
#base_model = inception_v3.InceptionV3(weights='imagenet', include_top=False, input_shape=(image_size, image_size, 3))
#base_model = inception_resnet_v2.InceptionResNetV2(weights='imagenet', include_top=False, input_shape=(image_size, image_size, 3))
#base_model = efficientnet.EfficientNetB0(weights='imagenet', include_top=False, input_shape=(image_size, image_size, 3))
#print(base_model.summary())

# Freeze the layers
for layer in base_model.layers:
    layer.trainable = False

# # Create the model
model = Sequential()

# # Add the vgg convolutional base model
model.add(base_model)

# # Add new layers
model.add(Flatten())
model.add(Dense(128, activation='relu'))
model.add(Dense(128, activation='relu'))
model.add(Dense(num_classes, activation='softmax'))
print(model.summary())

# # Compile the model
model.compile(optimizer= 'adam' , loss= keras.losses.categorical_crossentropy, metrics=['accuracy'])
#model.compile(optimizer= 'sgd' , loss= keras.losses.categorical_crossentropy, metrics=['accuracy'])
#from keras.optimizers import SGD
#model.compile(loss='categorical_crossentropy',
#              optimizer=SGD(lr=1e-3),
#              metrics=['accuracy'])

history = model.fit_generator(
    train_generator,
    steps_per_epoch=train_generator.n/batch_size,
    epochs=3)

model.save('fine_tune.h5')

# summarize history for accuracy
import matplotlib.pyplot as plt
```

plt.plot(history.history['loss'])
plt.title('损失')
plt.ylabel('损失')
plt.xlabel('轮次')
plt.legend(['损失'], loc='upper right')
plt.show()

图5.8展示了模型结构和模型训练输出。

![](img/0af3630b4fb74ae50fd5239700832216_255_0.png)

**图5.8：** 模型结构和模型训练输出

第四部分，示例5.7d，展示了如何预测测试图像。同样，使用函数`ImageDataGenerator()`来生成测试图像数据，并在测试数据生成器上进行预测。最后，将一些测试图像绘制在4×4的网格中。

## 示例5.7D：TRANSFERLEARNINGKERAS2.IPYNB程序（第4部分）

```python
import keras
from keras.models import Model, load_model
from keras.layers import Activation, Dropout, Flatten, Dense
from keras.preprocessing.image import ImageDataGenerator
```

```python
#测试图像分类
#model = load_model('fine_tune.h5')

test_datagen = ImageDataGenerator()
test_generator = test_datagen.flow_from_directory(
    directory=test_path,
    target_size=(image_size, image_size),
    color_mode='rgb',
    shuffle=False,
    class_mode='categorical',
    batch_size=1)

filenames = test_generator.filenames
nb_samples = len(filenames)
test_generator.reset()

fig=plt.figure(figsize=(15,6))
columns = 4
rows = 4
for i in range(1, columns*rows -1):
    x_batch, y_batch = test_generator.next()

    name = model.predict(x_batch)
    name = np.argmax(name, axis=-1)
    true_name = y_batch
    true_name = np.argmax(true_name, axis=-1)

    label_map = (test_generator.class_indices)
    label_map = dict((v,k) for k,v in label_map.items()) #翻转k,v
    predictions = [label_map[k] for k in name]
    true_value = [label_map[k] for k in true_name]

    image = x_batch[0].astype(np.int)
    fig.add_subplot(rows, columns, i)
    plt.title(str(predictions[0]) + ':' + str(true_value[0]))
    plt.imshow(image)
plt.show()
```

图5.9展示了一些测试样本图像的绘图。它还在图像顶部显示了预测结果与真实值的对比。第五部分，示例5.7e，展示了如何计算模型的准确率。参见图5.10。

## 示例5.7E：TRANSFERLEARNINGKERAS2.IPYNB程序（第5部分）

```python
score = model.evaluate_generator(test_generator, STEP_SIZE_TEST,
                                workers=12)
print("损失: ", score[0], "准确率: ", score[1])
```

# 224 第三部分 ■ AI应用

![](img/0af3630b4fb74ae50fd5239700832216_257_0.png)

图5.9：测试样本图像以及预测结果与真实值的对比

![](img/0af3630b4fb74ae50fd5239700832216_257_1.png)

图5.10：上一节代码的代码和输出准确率

你也可以自己构建深度学习模型。示例5.8展示了如何逐层构建一个定制的深度学习模型。其余代码与之前的示例`TransferLearningKeras2.ipynb`类似。完整代码可在名为`TransferLearningKeras3.ipynb`的IPython Jupyter Notebook文件中找到，如图5.11所示。

```python
# 示例5.8
from tensorflow.keras.models import Model, load_model, Sequential
from tensorflow.keras.layers import Activation, Dropout, Flatten, Dense,Conv2D,MaxPooling2D

model = Sequential()
model.add(Conv2D(32, (3, 3),  input_shape=(image_size, image_size, 3)))
model.add(Activation('relu'))
model.add(MaxPooling2D(pool_size=(2, 2)))

model.add(Conv2D(32, (3, 3)))
model.add(Activation('relu'))
model.add(MaxPooling2D(pool_size=(2, 2)))

model.add(Conv2D(64, (3, 3)))
model.add(Activation('relu'))
model.add(MaxPooling2D(pool_size=(2, 2)))

model.add(Flatten())
model.add(Dense(64))
model.add(Activation('relu'))
model.add(Dropout(0.5))
model.add(Dense(num_classes))
model.add(Activation('sigmoid'))
print(model.summary())

# # 编译模型
model.compile(optimizer= 'adam' , loss= keras.losses.categorical_crossentropy, metrics=['accuracy'])
#model.compile(optimizer= 'sgd' , loss= keras.losses.categorical_crossentropy, metrics=['accuracy'])

history = model.fit_generator(
    train_generator,
    steps_per_epoch=train_generator.n/batch_size,
    epochs=1)

model.save('fine_tune.h5')

# 总结准确率历史
```

```python
import matplotlib.pyplot as plt

plt.plot(history.history['loss'])
plt.title('损失')
plt.ylabel('损失')
plt.xlabel('轮次')
plt.legend(['损失'], loc='upper right')
plt.show()
```

![](img/0af3630b4fb74ae50fd5239700832216_259_0.png)

**图5.11：** 在网页浏览器中的TransferLearningKeras3.ipynb文件

如果你不喜欢编程，许多网络服务也提供无需编写任何代码的图像分类迁移学习。
以下链接展示了一个令人印象深刻的网站Vize.ai，它允许用户通过三个简单步骤执行图像分类：

1.  **定义：** 在这里你定义你的问题并上传你自己的图像数据。
2.  **训练：** 这允许你使用你的数据训练模型。
3.  **识别：** 这允许你使用你训练好的模型执行图像分类。

```
https://vize.ai
```

更多详情，请查看这篇有趣的文章，题为《如何在5分钟内训练自定义图像分类器》，它将逐步向你展示如何使用Vize.ai进行性别分类。

```
https://towardsdatascience.com/how-to-train-custom-image-classifier-in-5-minutes-4efa61255fc7
```

## 5.4 癌症/疾病检测

在本节中，我们将展示一些对医学图像进行分类的例子。在医疗保健领域，有许多不同的成像模式，例如X光图像、计算机断层扫描（CT）图像、磁共振成像（MRI）图像、视网膜图像等。手动检查这些图像速度缓慢，并且需要多年的经验。使用深度学习神经网络对这些图像进行分类要容易和快速得多。2020年1月，谷歌和伦敦帝国理工学院已经证明，他们的算法在阅读乳房X光片以检测乳腺癌方面可以超越六位人类放射科医生。图像分类可能是AI在医疗保健中应用的最佳范例。

### 5.4.1 皮肤癌图像分类

皮肤癌影响着全球数百万人。治疗效果在很大程度上取决于早期检测。图像分类是提高早期检测的一种非常有效的方法，因为有许多皮肤癌的数字图像。已经有一些皮肤诊断应用程序用于此目的。

- UMSkinCheck
  https://www.uofmhealth.org/patient%20and%20visitor%20guide/my-skin-check-app
- SkinVision
  www.skinvision.com/
- MoleCare
  https://www.nhs.uk/apps-library/molecare/

那么，你如何开发自己的皮肤疾病/癌症分类软件呢？首先你需要皮肤疾病/癌症图像，而且需要大量。最常被引用的皮肤疾病/癌症图像来源是国际皮肤影像协作组织（ISIC）；参见以下链接。有海量的皮肤疾病/癌症图像，并且每年举办ISIC挑战赛，用于皮肤病变分析以检测黑色素瘤。

```
https://www.isic-archive.com/
```

你也可以从其他各种地方找到皮肤图像，例如以下：

```
https://www.cancer.org/cancer/skin-cancer/skin-cancer-image-gallery.html
https://www.skincancer.org/
https://www.medicinenet.com/image-collection/skin_cancer_picture/picture.htm
```

一旦你获得了皮肤疾病/癌症图像，你基本上可以使用上一节的迁移学习示例来训练模型并对图像进行分类。

如果你想从其他人的皮肤疾病/癌症图像分类项目中学习，最好的地方是Kaggle，在那里你可以获得数据集（皮肤图像）和其他人的项目（也称为*代码库*），你可以复制和编辑。你可以使用你的Google账户创建一个账户。

以下展示了Kaggle上的一个皮肤癌数据集，包含2.7GB的皮肤色素图像。从Code菜单中，你可以看到有176个项目基于此数据集。你可以按热度、最多投票、最近运行等对项目进行排序。一旦你找到一个喜欢的项目，你可以选择在Kaggle上你自己的账户中复制并编辑它，下载副本，或在Google Cloud中打开它。

```
https://www.kaggle.com/kmader/skin-cancer-mnist-ham10000
```

以下是基于皮肤癌数据集的两个有趣的示例项目：

```
https://www.kaggle.com/ingbiodanielh/skin-cancer-classification-with-resnet-50-fastai
https://www.kaggle.com/mikeleske/2-stage-densenet201-fine-tuning-98-4-accuracy
```

> **练习5.7**

通过网页浏览器登录你的Kaggle账户，找到之前的一个Kaggle项目，复制该项目，然后修改代码以使用VGG16作为基础模型。比较性能。

## 5.4.2 视网膜病变分类

视网膜成像常用于检查眼部健康状况，尤其是在糖尿病患者中。视网膜成像拍摄眼球后部的数字图像，显示视网膜、视盘和血管。视网膜是对光敏感的组织，视盘是视网膜上的一个暗点，包含视神经，负责将信息传递到大脑。

图5.12展示了Kaggle上的一个糖尿病视网膜病变图像数据库。它包含3,663张视网膜图像，分为五个类别：轻度、中度、无糖尿病视网膜病变（No_DR）、增殖性糖尿病视网膜病变（Proliferate_DR）和重度。

![](img/0af3630b4fb74ae50fd5239700832216_262_0.png)

> 练习5.8
通过网页浏览器登录你的Kaggle账户，找到前面的Kaggle数据集，选择一个合适的项目，复制该项目，并修改代码以使用VGG16作为基础模型。对结果进行评论。

以下是基于前面糖尿病视网膜病变图像数据集的三个有趣的示例项目：

- https://www.kaggle.com/mattmcfee/retinopathy-classification-with-vgg16
- https://www.kaggle.com/akshat0007/diabetic-retinopathy-detection-and-classification
- https://www.kaggle.com/huseyinefe/diabetic-retinopathy-with-cnn-by-keras

## 5.4.3 胸部X光片分类

X光片在医院中常用于检测骨折和肺炎。当X射线穿过我们的身体时，它们会在金属胶片上产生图像。软组织，如皮肤和器官，吸收很少的X射线，而致密组织，如骨骼，则吸收辐射。与相机胶片类似，X光胶片会根据哪些区域暴露在X射线下而显影。X光片上的黑色区域代表软组织，X射线未被吸收。白色区域代表骨骼，X射线被吸收。

以下展示了Kaggle上的一个胸部X光片图像数据集。它包含近6,000张图像，分为三个子文件夹：`test`、`train`和`val`（代表“验证”）。在每个子文件夹中，图像分为两类：正常和肺炎。基于此数据集有超过900个项目。

```
https://www.kaggle.com/paultimothymooney/chest-xray-pneumonia
```

以下两个基于前面数据集的项目获得了最高票数：

```
https://www.kaggle.com/aakashnain/beating-everything-with-depthwise-convolution
https://www.kaggle.com/amyjang/tensorflow-pneumonia-classification-on-x-rays
```

在COVID-19大流行期间，人们对应用深度学习进行COVID-19检测产生了浓厚兴趣。以下展示了Kaggle上的COVID-19胸部X光片图像数据集。

```
https://www.kaggle.com/alifrahman/covid19-chest-xray-image-dataset
```

以下展示了一个在Kaggle上使用前面两个数据集进行X光片图像分类的简单迁移学习项目。它使用了一个基于VGG16的定制模型，类似于我们在5.3节中所做的，并使用X光片作为定制模型的输入。

```
https://www.kaggle.com/alifrahman/covid-19-detection-using-transfer-learning
```

> **练习5.9**

通过网页浏览器登录你的Kaggle账户，找到前面的Kaggle项目，复制该项目，最后修改代码，使其使用MobileNet作为基础模型，而不是VGG16。比较两者的性能。

## 5.4.5 脑肿瘤MRI图像分类

磁共振成像（MRI）是一种医学成像技术，利用强磁场和无线电波产生身体内部的详细图像。我们知道，人体主要由水组成，而水分子由氢原子和氧原子构成。氢原子的核心是一个带正电的粒子，称为*质子*。质子就像一个小磁铁，对磁场敏感。当人体处于强磁场中，例如MRI扫描仪内时，所有的质子都会与磁场对齐。在MRI扫描过程中，一系列短无线电波脉冲被发送到身体的特定区域，导致质子偏离对齐状态。当无线电波脉冲消失时，质子会重新对齐到它们原来的位置。这会发出无线电信号，被MRI接收线圈接收。这些信号不仅提供了质子在身体中确切位置的信息，还提供了身体中不同类型组织（如脂肪和水）的信息，因为质子在不同类型的组织中以不同的速率对齐，可以被分别识别。与主要用于骨骼成像的X射线不同，MRI主要用于软组织成像，例如大脑。

以下展示了Kaggle上用于脑肿瘤检测的脑部MRI图像数据集。它包含98张标记为*no*（即无肿瘤）的脑部MRI图像，以及155张标记为*yes*（即有肿瘤）的图像。

```
https://www.kaggle.com/navoneel/brain-mri-images-for-brain-tumor-detection
```

以下是一些有趣的脑部MRI肿瘤检测项目：

```
https://www.kaggle.com/ruslankl/brain-tumor-detection-v1-0-cnn-vgg-16
https://www.kaggle.com/ethernext/brain-tumour-detection-with-cnn-96-accuracy
https://www.kaggle.com/monkira/brain-mri-segmentation-using-unet-keras
```

## 5.4.5 RSNA颅内出血检测

CT是另一种医学成像技术，它使用X射线从不同角度拍摄身体的一系列图像，并借助计算技术将这些图像组合起来，创建身体内部结构的详细图像。在CT扫描过程中，X射线管围绕患者旋转，并将窄束X射线射穿身体。然后，X射线被特殊的X射线探测器接收。当X射线离开患者时，它们被位于X射线管正对面的X射线探测器接收，并传输到计算机。计算机将使用复杂的数学算法构建患者的二维切片图像，包括内部器官、血管和骨骼。与MRI成像相比，CT更便宜、更快。但MRI可以提供比CT更高分辨率的软组织图像。

以下展示了北美放射学会（RSNA）在Kaggle上的颅内出血检测数据集。它拥有令人印象深刻的427GB脑部CT图像。

```
https://www.kaggle.com/c/rsna-intracranial-hemorrhage-detection/data
```

以下是基于前面数据集的两个高票项目：

```
https://www.kaggle.com/marcovasquez/basic-eda-data-visualization
https://www.kaggle.com/akensert/rsna-inceptionv3-keras-tf1-14-0
```

> **练习5.10**

通过网页浏览器登录你的Kaggle账户，找到前面的Kaggle项目之一，复制该项目，然后修改代码以使用VGG16作为基础模型。比较两者的性能。

## 5.5 用于图像分类的联邦学习

传统的深度学习要求所有数据都上传到执行计算的计算机，无论是云中的服务器还是你的本地计算机。对于移动用户来说，可能有数百万部手机每天产生大量数据，将所有数据上传以执行计算是不切实际的。这就是联邦学习的用武之地。

联邦学习是一种新的模型训练技术，它使移动设备能够从共享模型中协同训练和学习。中央服务器使用代理数据创建和训练共享模型，然后将其分发给移动设备。每个移动设备使用自己的数据训练共享模型，并将更新发送回去。然后服务器能够改进共享模型，如图5.13所示。这个过程被称为*联邦学习*，因为服务器使用*联邦数据*——移动数据——来改进其模型。联邦学习既可用于图像分类，也可用于回归。

这种方法有几个好处。首先，它不需要大量带宽来传输数据。其次，服务器不需要大量的存储空间。最后但同样重要的是，用户的隐私得到了保护，因为数据从未离开移动设备。

## 5.6 基于Web的图像分类

近年来，基于Web的应用程序（或称Web应用）日益流行。与需要下载并安装到手机上的移动应用不同，Web应用通过互联网浏览器访问，因此无需下载和安装。移动应用运行在手机上，而Web应用则运行在远程服务器上。不同类型的手机（如Android和iPhone）需要不同的移动应用，而Web应用则能自适应你查看它们的任何设备。

有多种方法可以使用Python开发基于Web的应用程序；更多详情请参见第12章。最快捷的方式是使用Streamlit库（https://docs.streamlit.io/en/stable/）。要使用Streamlit库，你需要先安装它。只需在终端窗口中输入以下命令：

```
pip install --upgrade protobuf
pip install streamlit
```

### 5.6.1 Streamlit图像文件分类

示例5.9展示了如何使用Streamlit库创建一个用于图像分类的Web应用。以下是关键步骤。加载Streamlit库。

```
import streamlit as st
```

定义一个使用VGG16进行图像分类的函数，并在Streamlit缓存中运行该函数。

```
@st.cache(allow_output_mutation=True)
def vgg16_predict(cam_frame, image_size):
    ... ...
```

创建一个VGG16模型并指定图像大小。

```
model = vgg16.VGG16(weights='imagenet')
image_size = 224
```

创建一个空的Streamlit Web应用，默认包含一个主页面和一个左侧边栏，并指定标题和边栏。

```
frameST = st.empty()
```

指定主页面的标题和左侧边栏的Markdown。Markdown是一种轻量级标记语言，旨在使网页的纯文本格式设置更加容易。Markdown号称是世界上最流行的标记语言之一（https://www.markdownguide.org/）。

```
st.title("Image Classification")
st.sidebar.markdown("# Image Classification")
```

允许用户上传文件进行分类。如果文件不存在，则显示错误信息；如果成功，则执行图像分类。

```
file_image = st.sidebar.file_uploader("Upload your Images", type=['jpeg',
'jpg','png','gif'])
if file_image is None:
    st.write("No image file!")
else:
    ... ...
```

创建一个下载按钮，点击后将图像保存为名为output.jpg的文件。

```
if st.button("Download"):
```

示例5.9展示了完整的代码。

```
#Example 5.9
#pip install --upgrade protobuf
#pip install streamlit

import streamlit as st
import cv2
import numpy as np
import pandas as pd
from PIL import Image
from tensorflow.keras.preprocessing.image import load_img
from tensorflow.keras.preprocessing.image import img_to_array
from keras.applications.imagenet_utils import decode_predictions
import time
import matplotlib.pyplot as plt
import random
import os

# import the models for further classification experiments
from tensorflow.keras.applications import vgg16

@st.cache(allow_output_mutation=True)
def vgg16_predict(cam_frame, image_size):
    frame= cv2.resize(cam_frame, (image_size, image_size))
    numpy_image = img_to_array(frame)
    image_batch = np.expand_dims(numpy_image, axis=0)
    processed_image = vgg16.preprocess_input(image_batch.copy())

    # get the predicted probabilities for each class
    predictions = model.predict(processed_image)
    label_vgg = decode_predictions(predictions)
    cv2.putText(cam_frame, "VGG16: {}, {:.2f}".format(label_vgg[0][0][1], label_vgg[0][0][2]) , (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.7, (255, 0, 0), 1)
    return cam_frame

model = vgg16.VGG16(weights='imagenet')
image_size = 224
frameST = st.empty()
st.title("Image Classification")
st.sidebar.markdown("# Image Classification")

file_image = st.sidebar.file_uploader("Upload your Images", type=['jpg','png','gif'])
if file_image is None:
    st.write("No image file!")
else:
    img = Image.open(file_image)
    img = np.asarray(img)[:,:,::-1].copy()
    #imcv = cv2.cvtColor(np.asarray(im), cv2.COLOR_RGB2BGR)
    st.write("Image")

    img = vgg16_predict(img, image_size)
    img = img[:,:,::-1]
    st.image(img, use_column_width=True)
    if st.button("Download"):
        im_pil = Image.fromarray(img)
        im_pil.save('output.jpg')
        st.write('Download completed')
```

要运行它，只需在终端窗口中输入以下命令：

```
streamlit run StreamlitImageClassification0.py
```

图5.14展示了输出结果。如你所见，苹果不仅被正确识别，还被识别为青苹果。图像文件apple.jpeg以及本章中使用的其他图像文件均来自Pexels.com网站（https://www.pexels.com/search/apple/）的免版税图片。首次运行程序时，可能需要一些时间，因为它需要先下载VGG16模型。

示例5.9a展示了前述图像分类Web应用的改进版本，允许你选择不同的模型来对图像进行分类。以下是主要区别。

它加载了四个不同的深度学习模型：VGG16、ResNet50、MobileNet和Inception V3。

```
from tensorflow.keras.applications import (
    vgg16,
    resnet50,
    mobilenet,
    inception_v3
)
```

创建四个函数，使用这四个模型进行图像分类，并在Streamlit缓存中运行这些函数。

```
@st.cache(allow_output_mutation=True)
def vgg16_predict(cam_frame, image_size):
    ... ...

@st.cache(allow_output_mutation=True)
def resnet50_predict(cam_frame, image_size):
    ... ...

@st.cache(allow_output_mutation=True)
def mobilenet_predict(cam_frame, image_size):
    ... ...
@st.cache(allow_output_mutation=True)
def inception_v3_predict(cam_frame, image_size):
    ... ...
```

创建一个空的Web应用，并指定主页面标题和边栏Markdown。

```
frameST = st.empty()
st.title("Image Classification")
st.sidebar.markdown("# Image Classification")
```

创建一个下拉列表，允许用户选择并创建不同的模型，并指定图像大小。它使用`K.clear_session()`为每个模型清除会话，以便每个模型都从干净的状态开始运行。它还使用`mode`变量来区分不同的模型。

```
option = st.sidebar.selectbox(
    'Select a Deep Learning Model:',
    ["VGG16","RESNET50","MOBILENET","INCEPTION_V3"], index=0)
st.sidebar.write('You selected:', option)
if option == "VGG16":
    K.clear_session()
    model = vgg16.VGG16(weights='imagenet')
    image_size = 224
    mode = 1
elif option == "RESNET50":
    K.clear_session()
    model = resnet50.ResNet50(weights='imagenet')
    image_size = 224
    mode = 2
elif option == "MOBILENET":
    ... ...
elif option == "INCEPTION_V3":
    ... ...
```

一旦上传了图像文件，就会根据`mode`变量的值调用不同的函数来对图像进行分类。

```
if mode == 1:
    img = vgg16_predict(img, image_size)
elif mode == 2:
    img = resnet50_predict(img, image_size)
elif mode == 3:
    img = mobilenet_predict(img, image_size)
elif mode == 4:
    img = inception_v3_predict(img, image_size)
```

示例5.9a展示了程序的完整代码。

```
#Example 5.9a
#https://github.com/streamlit/streamlit/issues/511
#pip install --upgrade protobuf
#pip install streamlit

import streamlit as st
import cv2
import numpy as np
import pandas as pd
from PIL import Image
from tensorflow.keras.preprocessing.image import load_img
from tensorflow.keras.preprocessing.image import img_to_array
from keras.applications.imagenet_utils import decode_predictions
import time
import matplotlib.pyplot as plt
```

import random
import os
# 为确保可重复性而导入的库
from keras import backend as K

# 导入用于后续分类实验的模型
from tensorflow.keras.applications import (
    vgg16,
    resnet50,
    mobilenet,
    inception_v3
)

@st.cache(allow_output_mutation=True)
def vgg16_predict(cam_frame, image_size):
    frame= cv2.resize(cam_frame, (image_size, image_size))
    numpy_image = img_to_array(frame)
    image_batch = np.expand_dims(numpy_image, axis=0)
    # 为VGG16模型准备图像
    processed_image = vgg16.preprocess_input(image_batch.copy())
    predictions = model.predict(processed_image)
    label_vgg = decode_predictions(predictions)
    cv2.putText(cam_frame, "VGG16: {}, {:.2f}".format(label_vgg[0][0][1], label_vgg[0][0][2]) , (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.7, (255, 0, 0), 1)
    return cam_frame

@st.cache(allow_output_mutation=True)
def resnet50_predict(cam_frame, image_size):
    frame= cv2.resize(cam_frame, (image_size, image_size))
    numpy_image = img_to_array(frame)
    image_batch = np.expand_dims(numpy_image, axis=0)
    # 为ResNet50模型准备图像
    processed_image = resnet50.preprocess_input(image_batch.copy())
    predictions = model.predict(processed_image)
    label_resnet = decode_predictions(predictions, top=3)
    cv2.putText(cam_frame, "ResNet50: {}, {:.2f}".format(label_resnet[0][0][1], label_resnet[0][0][2]) , (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.7, (255, 0, 0), 1)
    return cam_frame

@st.cache(allow_output_mutation=True)
def mobilenet_predict(cam_frame, image_size):
    frame= cv2.resize(cam_frame, (image_size, image_size))
    numpy_image = img_to_array(frame)
    image_batch = np.expand_dims(numpy_image, axis=0)
    # 为MobileNet模型准备图像
    processed_image = mobilenet.preprocess_input(image_batch.copy())
    predictions = model.predict(processed_image)
    label_mobilenet = decode_predictions(predictions)
    cv2.putText(cam_frame, "MobileNet: {}, {:.2f}".format(label_mobilenet[0][0][1], label_mobilenet[0][0][2]) , (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.7, (255, 0, 0), 1)
    return cam_frame

@st.cache(allow_output_mutation=True)
def inception_v3_predict(cam_frame, image_size):
    frame= cv2.resize(cam_frame, (image_size, image_size))
    numpy_image = img_to_array(frame)
    image_batch = np.expand_dims(numpy_image, axis=0)
    # 为Inception模型准备图像
    processed_image = inception_v3.preprocess_input(image_batch.copy())
    predictions = model.predict(processed_image)
    label_inception = decode_predictions(predictions)
    cv2.putText(cam_frame, "Inception: {}, {:.2f}".format(label_inception[0][0][1], label_inception[0][0][2]) , (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.7, (255, 0, 0), 1)
    return cam_frame

mode = 1
#model = vgg16.VGG16(weights='imagenet')
#image_size = 224

frameST = st.empty()
st.title("图像分类")
st.sidebar.markdown("# 图像分类")
option = st.sidebar.selectbox(
    '选择一个深度学习模型:',
    ["VGG16","RESNET50","MOBILENET","INCEPTION_V3"], index=0)
st.sidebar.write('你选择了:', option)
if option == "VGG16":
    K.clear_session()
    model = vgg16.VGG16(weights='imagenet')
    image_size = 224
    mode = 1
elif option == "RESNET50":
    K.clear_session()
    model = resnet50.ResNet50(weights='imagenet')
    image_size = 224
    mode = 2
elif option == "MOBILENET":
    K.clear_session()
    model = mobilenet.MobileNet(weights='imagenet')
    image_size = 224
    mode = 3
elif option == "INCEPTION_V3":
    K.clear_session()
    model = inception_v3.InceptionV3(weights='imagenet')
    image_size = 299
    mode = 4

file_image = st.sidebar.file_uploader("上传你的图片",
    type=['jpeg','jpg','png','gif'])

if file_image is None:
    st.write("没有图片文件！")

else:
    img = Image.open(file_image)
    img = np.asarray(img)[:,:,::-1].copy()
    #imcv = cv2.cvtColor(np.asarray(im), cv2.COLOR_RGB2BGR)
    st.write("图片")

    if mode == 1:
        img = vgg16_predict(img, image_size)
    elif mode == 2:
        img = resnet50_predict(img, image_size)
    elif mode == 3:
        img = mobilenet_predict(img, image_size)
    elif mode == 4:
        img = inception_v3_predict(img, image_size)

    img = img[:,:,::-1]
    st.image(img, use_column_width=True)
    if st.button("下载"):
        im_pil = Image.fromarray(img)
        im_pil.save('output.jpg')
        st.write('下载完成')

同样，只需在终端窗口中输入以下命令即可运行它：

```
streamlit run StreamlitImageClassification.py
```

图5.15展示了使用MobileNet的输出结果。如你所见，它正确识别了橙子。当你首次使用不同的模型运行程序时，可能需要一些时间，因为它需要先下载模型。

## 练习 5.12

修改前面的Python程序，添加另一个深度学习模型，例如VGG19。运行代码并评论结果。

![](img/0af3630b4fb74ae50fd5239700832216_275_0.png)

**图5.15：** 使用MobileNet对橙子图像进行图像分类的结果

## 5.6.2 Streamlit 网络摄像头图像分类

使用Streamlit库可以做的最酷的事情之一是从Web应用程序访问网络摄像头。示例5.10展示了如何创建一个Web应用程序，对来自网络摄像头的实时图像进行图像分类。以下是关键步骤。

创建一个用于网络摄像头的函数，并在Streamlit缓存中运行该函数以获得最佳性能。

```python
@st.cache(allow_output_mutation=True)
def get_cap():
    return cv2.VideoCapture(0)
```

创建一个空的Web应用程序，并在左侧边栏创建两个滑块来控制网络摄像头图像的对比度和亮度。

```python
frameST = st.empty()
contrast=st.sidebar.slider('对比度')/50.0
brightness=st.sidebar.slider('亮度')
```

使用while循环读取网络摄像头图像。

```python
while True:
    ret, frame = cap.read()
```

将图像转换为HSV颜色空间，调整对比度和亮度，然后将图像转换回RGB颜色空间。

```python
frame = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
frame[:,:,2] = np.clip(contrast * frame[:,:,2] + brightness, 0, 255)
frame = cv2.cvtColor(frame, cv2.COLOR_HSV2BGR)
```

示例5.10展示了程序的完整代码。

```python
#示例 5.10
#pip install --upgrade protobuf
#pip install streamlit

import streamlit as st
import cv2
import numpy as np

@st.cache(allow_output_mutation=True)
def get_cap():
    return cv2.VideoCapture(0)

cap = get_cap()

frameST = st.empty()
contrast=st.sidebar.slider('对比度')/50.0
brightness=st.sidebar.slider('亮度')

while True:
    ret, frame = cap.read()
    frame = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
    frame[:,:,2] = np.clip(contrast * frame[:,:,2] + brightness, 0, 255)
    frame = cv2.cvtColor(frame, cv2.COLOR_HSV2BGR)
    # 如果到达视频末尾，则停止程序
    if not ret:
        print("处理完成 !!!")
        cv2.waitKey(3000)
        # 释放设备
        cap.release()
        break

    frameST.image(frame, channels="BGR")
```

图5.16展示了示例5.10程序的输出，其中包含来自网络摄像头的实时图像以及用于对比度和亮度控制的两个滑块。

![](img/0af3630b4fb74ae50fd5239700832216_277_0.png)

图5.16：示例5.10程序的输出，显示来自网络摄像头的实时图像以及用于对比度和亮度控制的两个滑块

## 练习 5.13

修改前面的Python程序，使其从视频文件读取图像，而不是从网络摄像头读取图像。提示：修改 `cv2.VideoCapture(0)` 并将0替换为视频文件的名称。

示例5.10a展示了如何创建一个Web应用程序，对来自网络摄像头的实时图像进行图像分类。

## 示例 5.10A：STREAMLITWEBCAMIMAGECLASSIFICATION.PY 程序

```python
#示例 5.10a
#pip install --upgrade protobuf
#pip install streamlit

import streamlit as st
import cv2
import numpy as np
import pandas as pd

from tensorflow.keras.preprocessing.image import load_img
from tensorflow.keras.preprocessing.image import img_to_array
from keras.applications.imagenet_utils import decode_predictions
import time
```

# 导入模型以进行后续的分类实验
from tensorflow.keras.application import (
    vgg16,
    resnet50,
    mobilenet,
    inception_v3
)

import matplotlib.pyplot as plt

# 导入以确保可复现性
import tensorflow as tf
import random
import os
from keras import backend as K

@st.cache(allow_output_mutation=True)
def get_cap():
    return cv2.VideoCapture(0)

@st.cache(allow_output_mutation=True)
def vgg16_predict(cam_frame, image_size):
    frame= cv2.resize(cam_frame, (image_size, image_size))
    numpy_image = img_to_array(frame)
    image_batch = np.expand_dims(numpy_image, axis=0)
    processed_image = vgg16.preprocess_input(image_batch.copy())
    predictions = model.predict(processed_image)
    label_vgg = decode_predictions(predictions)
    cv2.putText(cam_frame, "VGG16: {}, {:.2f}".format(label_vgg[0][0][1], label_vgg[0][0][2]) , (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.7, (255, 0, 0), 1)
    return cam_frame

@st.cache(allow_output_mutation=True)
def resnet50_predict(cam_frame, image_size):
    frame= cv2.resize(cam_frame, (image_size, image_size))
    numpy_image = img_to_array(frame)
    image_batch = np.expand_dims(numpy_image, axis=0)
    processed_image = resnet50.preprocess_input(image_batch.copy())
    predictions = model.predict(processed_image)
    label_resnet = decode_predictions(predictions, top=3)
    cv2.putText(cam_frame, "ResNet50: {}, {:.2f}".format(label_resnet[0][0][1], label_resnet[0][0][2]) , (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.7, (255, 0, 0), 1)
    return cam_frame

@st.cache(allow_output_mutation=True)
def mobilenet_predict(cam_frame, image_size):
    frame= cv2.resize(cam_frame, (image_size, image_size))
    numpy_image = img_to_array(frame)
    image_batch = np.expand_dims(numpy_image, axis=0)
    processed_image = mobilenet.preprocess_input(image_batch.copy())
    predictions = model.predict(processed_image)
    label_mobilenet = decode_predictions(predictions)
    cv2.putText(cam_frame, "MobileNet: {}, {:.2f}".format(label_mobilenet[0][0][1], label_mobilenet[0][0][2]) , (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.7, (255, 0, 0), 1)
    return cam_frame

@st.cache(allow_output_mutation=True)
def inception_v3_predict(cam_frame, image_size):
    frame= cv2.resize(cam_frame, (image_size, image_size))
    numpy_image = img_to_array(frame)
    image_batch = np.expand_dims(numpy_image, axis=0)
    processed_image = inception_v3.preprocess_input(image_batch.copy())
    predictions = model.predict(processed_image)
    label_inception = decode_predictions(predictions)
    cv2.putText(cam_frame, "Inception: {}, {:.2f}".format(label_inception[0][0][1], label_inception[0][0][2]) , (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.7, (255, 0, 0), 1)
    return cam_frame

cap = get_cap()

mode = 1
frameST = st.empty()
st.title("图像分类")
st.sidebar.markdown("# 图像分类")
option = st.sidebar.selectbox(
'选择一个深度学习模型:',
["VGG16","RESNET50","MOBILENET","INCEPTION_V3"], index=0)
st.sidebar.write('你选择了:', option)
if option == "VGG16":
    K.clear_session()
    model = vgg16.VGG16(weights='imagenet')
    image_size = 224
    mode = 1
elif option == "RESNET50":
    K.clear_session()
    model = resnet50.ResNet50(weights='imagenet')
    image_size = 224
    mode = 2
elif option == "MOBILENET":
    K.clear_session()
    model = mobilenet.MobileNet(weights='imagenet')
    image_size = 224
    mode = 3
elif option == "INCEPTION_V3":
    K.clear_session()
    model = inception_v3.InceptionV3(weights='imagenet')
    image_size = 299
    mode = 4

while True:
    ret, frame = cap.read()
    if mode == 1:
        frame = vgg16_predict(frame, image_size)
    elif mode == 2:
        frame = resnet50_predict(frame, image_size)
    elif mode == 3:
        frame = mobilenet_predict(frame, image_size)
    elif mode == 4:
        frame = inception_v3_predict(frame, image_size)

    # 如果到达视频末尾，则停止程序
    if not ret:
        cv2.waitKey(3000)
        # 释放设备
        cap.release()
        break

    frameST.image(frame, channels="BGR")

要运行它，只需在终端窗口中输入以下命令：

```
streamlit run StreamlitWebcamImageClassification.py
```

图5.17展示了输出结果。

![](img/0af3630b4fb74ae50fd5239700832216_280_0.png)

**图5.17：** 使用VGG16模型通过网络摄像头进行图像分类

## 练习5.14

修改前面的Python程序，添加另一个深度学习模型，例如VGG19。运行代码并评论结果。

## 5.6.3 来自GitHub的Streamlit

GitHub (https://github.com/) 是一个在软件开发者中很受欢迎的在线平台。通过GitHub，你可以轻松地创建、共享和协作项目。你也可以直接从你的GitHub网站运行你的Streamlit程序。

要在GitHub上创建你自己的项目，只需登录GitHub，并按照说明创建你的项目。GitHub上的项目也称为仓库。图5.18展示了我用于streamlit-file-image-classification仓库的GitHub网站。

![](img/0af3630b4fb74ae50fd5239700832216_281_0.png)

图5.18：我用于streamlit-file-image-classification仓库的GitHub网站（来源：https://github.com/PerryXiao2015/streamlit-file-image-classification）

创建你的GitHub仓库后，你可以直接从你的GitHub网站运行Streamlit。以下是如何在你的GitHub网站上运行代码的示例：

```
streamlit run https://raw.githubusercontent.com/PerryXiao2015/streamlit-file-image-classification/main/StreamlitFileImageClassification.py
```

## 练习5.15

根据前面的步骤，创建你自己的GitHub账户，创建一个名为`streamlit-file-image-classification`的新项目，将文件`StreamlitFileImageClassification.py`添加到你的仓库中，并运行该程序。

## 5.6.4 Streamlit部署

你也可以通过`https://share.streamlit.io`部署你的GitHub仓库。

只需访问该网站，使用你的GitHub账户登录，输入你的GitHub目录名称（在本例中为`PerryXiao2015/streamlit-file-image-classification`），并输入Python Streamlit文件（在本例中为`StreamlitFileImageClassification.py`）。然后点击部署按钮。这将需要相当长的时间；参见图5.19。

![](img/0af3630b4fb74ae50fd5239700832216_282_0.png)

图5.19：通过Streamlit网站进行项目部署

部署后，你将在网站上看到你的项目，如图5.20所示。现在你可以将网页链接分享给你的朋友，这样他们也可以在线运行你的程序。

## 练习5.16

根据前面的步骤，通过(`https://share.streamlit.io`)部署你的GitHub仓库，并评论结果。

![](img/0af3630b4fb74ae50fd5239700832216_283_0.png)

**图5.20：** 我在Streamlit网站上的项目

更多详情、示例和文档，请访问以下网址：
https://docs.streamlit.io/en/stable/

## 5.7 图像处理

在本节中，我们将介绍一些常用的图像处理技术，例如图像拼接、模板匹配、照片修复、老照片修复和黑白照片着色。

### 5.7.1 图像拼接

图像拼接允许你将多张图像拼接成一张图像。示例5.11展示了图像拼接的Python代码。这允许你指定多个图像文件并将它们拼接在一起。两个图像文件`London_left.jpg`和`London_right.jpg`来自网站www.pexels.com/。

```
示例5.11：IMAGESTITCHING.PY程序

#示例5.11 图像拼接
import numpy as np
import cv2 as cv
import sys

modes = (cv.Stitcher_PANORAMA, cv.Stitcher_SCANS)
names=['London_left.jpg','London_right.jpg']
imgs = []
for img_name in names:
    img = cv.imread(cv.samples.findFile(img_name))
    cv.imshow(img_name,img)
    if img is None:
        print("can't read image " + img_name)
        sys.exit(-1)
    imgs.append(img)

stitcher = cv.Stitcher.create(modes[0])
status, pano = stitcher.stitch(imgs)

if status != cv.Stitcher_OK:
    print("Can't stitch images, error code = %d" % status)
    sys.exit(-1)

cv.imwrite('result.jpg', pano)
cv.imshow('result', pano)
```

图5.21展示了文件`London_left.jpg`的图像。图5.22展示了文件`London_right.jpg`的图像。图5.23展示了最终的合成结果图像。

![](img/0af3630b4fb74ae50fd5239700832216_284_0.png)

**图5.21：** 图像`London_left.jpg`

## 5.7.2 图像修复

图像修复是修复和恢复图像中损坏、退化或缺失部分的过程。示例5.12展示了Python代码，允许你在图像中选择一个感兴趣区域（ROI），并使用图像修复技术将其移除。文件`church.jpeg`同样来自网站www.pexels.com/。

```
#示例5.12 照片修复示例
import numpy as np
import cv2

img = cv2.imread('church.jpeg')
rows,cols,channels = img.shape
print(rows, cols)
cv2.imshow('Orignial',img)

height,width,depth = img.shape
mask = np.zeros(shape=img.shape, dtype="uint8")
r = cv2.selectROI(img)
left = int(r[0])
top = int(r[1])
right= int(r[0]+r[2])
bottom= int(r[1]+r[3])

cv2.rectangle(img=mask,
              pt1=(left, top), pt2=(right, bottom),
              color=(255, 255, 255),
              thickness=-1)
# 应用掩码并显示结果
maskedImg = cv2.bitwise_and(src1=img, src2=mask)
cv2.imshow("Masked", maskedImg)
mask = cv2.cvtColor(mask, cv2.COLOR_BGR2GRAY)
(thresh, mask) = cv2.threshold(mask, 127, 255, cv2.THRESH_BINARY)
cv2.imshow('Mask',mask)

dst = cv2.inpaint(img,mask,3,cv2.INPAINT_TELEA)
cv2.imshow('Result',dst)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

图5.24展示了原始图像文件`church.jpeg`。图5.25展示了在`church.jpeg`图像上选择的ROI。图5.26展示了图像修复效果。如你所见，教堂的顶部神奇地消失了！

## 练习5.18

运行前面的Python程序，尝试不同的照片，选择不同的ROI，并对结果进行评论。

## 5.7.3 图像着色

为旧的黑白照片添加颜色最近变得流行起来。图5.27展示了一个令人印象深刻的GitHub项目，用于使用Python为旧照片着色。它使用PySimpleGUI创建图形用户界面，选择旧的黑白照片并将其转换为彩色照片。

## 练习5.19

通过网络浏览器连接到GitHub网站，找到前面的项目，并在一些旧照片上运行该程序。

## 5.7.4 图像超分辨率

使用深度学习神经网络，你还可以提高图像分辨率。这个过程被称为*图像超分辨率*。如果你想在执行图像分类之前提高图像质量，这很重要。

示例5.13展示了图像超分辨率的Python代码。它修改自https://www.pyimagesearch.com/2020/11/09/opencv-super-resolution-with-deep-learning/。它从网络摄像头读取图像，并使用模型`LapSRN_x8.pb`将图像放大八倍。

```
#示例5.13 图像超分辨率
#修改自：
#https://www.pyimagesearch.com/2020/11/09/opencv-super-resolution-
with-deep-learning/
# pip install opencv-contrib-python
from imutils.video import VideoStream
import imutils
import time
import cv2
import os

modelfile = 'LapSRN_x8.pb'
modelName = modelfile.split(os.path.sep)[-1].split("_")[0].lower()
modelScale = modelfile.split("_x")[-1]
modelScale = int(modelScale[:modelScale.find(".")])

sr = cv2.dnn_superres.DnnSuperResImpl_create()
sr.readModel(modelfile)
sr.setModel(modelName, modelScale)

vs = VideoStream(src=0).start()
time.sleep(2.0)
while True:
    frame = vs.read()
    frame = imutils.resize(frame, width=100)

    upscaled = sr.upsample(frame)
    bicubic = cv2.resize(frame,
        (upscaled.shape[1], upscaled.shape[0]),
        interpolation=cv2.INTER_CUBIC)

    cv2.imshow("Original", frame)
    cv2.imshow("Bicubic", bicubic)
    cv2.imshow("Super Resolution", upscaled)
    key = cv2.waitKey(1) & 0xFF
    # 如果按下了`q`键，则跳出循环
    if key == ord("q"):
        break

cv2.destroyAllWindows()
vs.stop()
```

你也可以下载以下不同的模型：

- **EDSR_x4.pb** EDSR：用于单图像超分辨率的增强深度残差网络 (https://github.com/Saafke/EDSR_Tensorflow)
- **ESPCN_x4.pb** ESPCN：使用高效亚像素卷积神经网络的实时单图像和视频超分辨率 (https://github.com/fannymonori/TF-ESPCN)
- **FSRCNN_x3.pb** FSRCNN：加速超分辨率卷积神经网络 (https://github.com/Saafke/FSRCNN_Tensorflow)
- **LapSRN_x8.pb** LapSRN：使用深度拉普拉斯金字塔网络的快速准确图像超分辨率 (https://github.com/fannymonori/TF-LAPSRN)

> **练习5.20**

修改前面的Python程序，使用不同的深度学习模型，运行程序，并对结果进行评论。

## 5.7.5 Gabor滤波器

Gabor滤波器是一种线性滤波器，通常用于图像纹理分析。它以匈牙利裔英国电气工程师和物理学家Dennis Gabor的名字命名。Gabor滤波器使用小波（小波）的频率（或波长）和方向的概念来分析图像纹理。Gabor滤波器中的频率和方向与人类视觉系统的相似。研究发现，Gabor滤波器在纹理表示和判别方面特别有用。访问以下链接了解更多关于Gabor滤波器和小波的信息：

```
https://en.wikipedia.org/wiki/Gabor_filter
https://en.wikipedia.org/wiki/Gabor_transform
https://en.wikipedia.org/wiki/Wavelet
```

示例5.14展示了一个Python代码，显示了具有四种不同波长（或频率）和四种不同方向的Gabor滤波器。

波长：4, 8, 12, 16
方向：0, π/4, π/2, 3π/4

## 示例5.14：GABORFILTER.PY程序

```
#示例5.14
import math
import cv2
import numpy as np
import matplotlib.pyplot as plt

# cv2.getGaborKernel(ksize, sigma, theta, lambda, gamma, psi, ktype)
# ksize - gabor滤波器的大小 (n, n)
# sigma - 高斯函数的标准差
# theta - 平行条纹法线的方向
# lambda - 正弦因子的波长
# gamma - 空间纵横比
# psi - 相位偏移
# ktype - gabor内核中每个像素可以持有的值的类型和范围

No = 4
Nw = 4
N = No*Nw
n = 0
plt.figure(figsize=(20,20))
for j in range(Nw): #波长
    for i in range(No):  #方向
        kernel = cv2.getGaborKernel((21, 21), 5, np.pi/4*i, 4*(j+1), 1, 0, cv2.CV_32F)
        kernel /= math.sqrt((kernel * kernel).sum())

        n = n + 1
        plt.subplot(Nw,No,n)
        plt.imshow(kernel, cmap='rainbow')
plt.show()
```

图5.28展示了四种不同波长（行）和四种不同方向（列）的Gabor滤波器的小波。

## 练习5.21

修改前面的Python程序，使用六种不同的波长（4, 8, 12, 16, 20, 24）和六种不同的方向（0, π/6, 2π/6, 3π/6, 4π/6, 5π/6），运行程序，并对结果进行评论。

示例5.15展示了一个将Gabor滤波器应用于图像的Python代码。Gabor滤波器有四种不同的波长和四种不同的方向。文件pineapple.jpeg同样来自网站www.pexels.com/。

## 示例5.15：GABORFILTER2.PY程序

```
# 示例5.15
import math
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = cv2.imread('pineapple.jpeg', 0).astype(np.float32) / 255
cv2.imshow('Image', image)

No = 4
```

## 5.8 总结

本章涵盖了人工智能中研究最为深入的主题之一——图像分类。你可以使用预训练的深度学习神经网络模型，或使用自定义训练的模型来执行图像分类，这也被称为*迁移学习*。

使用预训练模型，如AlexNet、GoogLeNet、VGG、ResNet、MobileNet、EfficientNet等，你可以对具有预定义类别的图像进行分类。例如，当你在ImageNet上训练深度神经网络时，它可以识别1000种日常物品。

通过迁移学习，你可以使用自己的图像数据训练模型，以识别新的图像类别。迁移学习可用于许多领域，例如皮肤癌分类、视网膜病变分类、胸部X光分类、MRI分类等。

联邦学习是一种新的模型训练技术。它使移动设备能够共同训练，并从共享模型中协同学习。

使用Streamlit库，你可以轻松构建基于网络的图像分类应用程序。

在图像处理中，图像拼接允许你将多张图像合并为一张图像。通过图像模板匹配，你可以在不同的图像中搜索相同的感兴趣区域。图像修复允许你修复图像中损坏、退化或缺失的部分。图像着色允许你为旧的黑白照片添加颜色。图像超分辨率允许你提高图像分辨率。Gabor滤波器使用频率和方向来分析图像纹理。

## 5.9 章节复习题

- Q5.1. 什么是图像分类？
- Q5.2. 图像分类、目标检测和图像分割之间有什么区别？
- Q5.3. 什么是迁移学习？
- Q5.4. 什么是医学成像技术？
- Q5.5. 使用合适的表格比较X光、MRI和CT成像的特征。
- Q5.6. 什么是联邦学习？
- Q5.7. 什么是Streamlit库？
- Q5.8. 在图像处理的背景下，图像拼接、模板匹配、感兴趣区域和照片修复分别是什么意思？
- Q5.9. 什么是PySimpleGUI库？
- Q5.10. 什么是图像超分辨率？
- Q5.11. 什么是Gabor滤波器？不同的波长（或频率）和不同的方向对Gabor小波有什么影响？
- Q5.12. 什么是分形效果？

# 第6章
人脸检测与人脸识别

> “为什么AI领域有如此多令人震惊的成果？因为AI是新的电力。”
—吴恩达（美国计算机科学家）

## 章节大纲

- 6.1. 引言
- 6.2. 人脸检测与人脸关键点
- 6.3. 人脸识别
- 6.4. 年龄、性别和情绪检测
- 6.5. 人脸交换
- 6.6. 人脸检测Web应用
- 6.7. 如何击败人脸识别
- 6.8. 总结
- 6.9. 章节复习题

## 6.1 引言

人脸检测和人脸识别可能是最具争议性的AI技术，但它们仍在许多领域被广泛采用。通过人脸检测，智能手机和许多数码相机可以在拍摄照片和视频时识别人脸。通过人脸识别，人们可以解锁手机、寻找和追踪失踪人员或罪犯，并在机场和车站提供门禁控制。许多大公司，如Facebook、Google、Amazon、Microsoft、IBM等，都在开发自己的人脸识别技术。在许多情况下，人脸识别的准确率已接近100%，超越了人类。围绕人脸识别的主要争议是伦理和隐私问题，这将是未来几年的研究重点。

人脸识别可以追溯到20世纪60年代，当时Woody Bledsoe、Helen Chan Wolf和Charles Bisson致力于使用计算机识别照片中的人脸。在他们的项目中，首先需要确定照片中面部特征的坐标，然后计算20个关键特征点之间的距离。2001年，岑凯奇发表了一篇题为《Viola-Jones实时人脸检测器研究》的论文，这是第一篇关于使用算法进行人脸检测的科学研究（https://web.stanford.edu/class/cs231a/prev_projects_2016/cs231a_final_report.pdf）。

许多人对人脸检测和人脸识别之间的区别感到困惑。人脸检测仅指检测图像中的人脸，而人脸识别则指通过人脸来识别一个人。你需要先检测人脸，然后才能进行识别。一个典型的人脸识别范式可以包括以下四个步骤：

1. **人脸检测**：检测图像中的人脸。
2. **人脸对齐**：将人脸（大小、方向）与数据库中的人脸对齐。
3. **人脸特征提取**：分析人脸并从每张人脸中提取可区分的关键点，也称为*节点点*。每张人脸最多可以有80个节点点，例如眼睛、鼻子、脸颊和嘴唇。其他特征包括眼睛之间的距离或颧骨的形状。
4. **人脸匹配**：根据节点点值将人脸与已知人脸数据库进行匹配，并返回最佳匹配结果。

在本章中，我们将介绍如何检测图像中的人脸（无论是来自图像文件还是网络摄像头），以及如何识别人脸。

## 6.2 人脸检测与人脸关键点

实时检测人脸最流行的方法是使用Haar级联分类器，这是Paul Viola和Michael Jones在2001年提出的一种有效目标检测方法。在这种方法中，从大量正负样本图像中训练一个级联函数，然后用于检测其他图像中的人脸。

示例6.1展示了一个使用OpenCV的简单人脸检测程序。它从一个名为`face0.jpeg`的文件（https://www.pexels.com/search/face/）加载人脸图像。请注意，OpenCV将图像文件读取为BGR（蓝、绿、红）格式，而不是常用的RGB（红、绿、蓝）格式，这在使用不同的图像处理库时可能会导致问题。

你还需要从 https://github.com/Itseez/opencv/tree/master/data/haarcascades 下载 Haar 级联 XML 文件。

```python
# 示例 6.1 OpenCV 人脸检测
import cv2
img = cv2.imread('face0.jpg')
cascade_classifier = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
faces = cascade_classifier.detectMultiScale(gray, minNeighbors=5)

for (x, y, w, h) in faces:
    cv2.rectangle(img, (x, y), (x+w, y+h), (255, 255, 0), 2)
    cv2.putText(img, 'face', (x + 10, y + 10), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 0, 255), 2)

cv2.imshow('face', img)
cv2.waitKey(0)
```

图 6.1 展示了程序的输出，其中包括 face0.jpeg 文件的图像以及在图像中检测到的人脸。

![](img/0af3630b4fb74ae50fd5239700832216_300_0.png)

**图 6.1：** face0.jpeg 文件的图像以及在图像中检测到的人脸

当你尝试不同的照片时，你会发现有时人脸检测会误识别面孔。不幸的是，对于人工智能来说，这并非罕见问题。为了解决这个问题，OpenCV 的人脸检测函数（`faceCascade.detectMultiScale()`）允许你调整其参数，例如 `scaleFactor`、`minNeighbors` 和 `minSize`，如下所示：

```python
faces = faceCascade.detectMultiScale(
    gray,
    scaleFactor=1.3,
    minNeighbors=5,
    minSize=(30, 30)
)
```

## 练习 6.1

修改示例 6.1 的 Python 程序。尝试不同的人脸图像，并评论人脸检测的准确性。调整 `scaleFactor`、`minNeighbors` 和 `minSize` 参数，观察它们如何影响结果。

有关 OpenCV 人脸检测的更多信息，请参阅以下内容：
https://realpython.com/face-recognition-with-python/
https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_objdetect/py_face_detection/py_face_detection.html

示例 6.2 展示了之前使用 OpenCV 的人脸检测程序的另一个版本。它使用网络摄像头获取图像，并对网络摄像头图像执行人脸检测。

## 示例 6.2 FACEWEBCAM.PY 程序

```python
# 示例 6.2 使用网络摄像头的 OpenCV 人脸检测
import cv2

cascade_classifier = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')
camera = cv2.VideoCapture(0)

while camera.isOpened():
    ok, cam_frame = camera.read()
    if not ok:
        break

    gray_img = cv2.cvtColor(cam_frame, cv2.COLOR_BGR2GRAY)
    faces = cascade_classifier.detectMultiScale(gray_img, minNeighbors=5)

    for (x, y, w, h) in faces:
        cv2.rectangle(cam_frame, (x, y), (x+w, y+h), (255, 255, 0), 2)
        cv2.putText(cam_frame, 'face', (x + 10, y + 10), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 0, 255), 2)

    cv2.imshow('video image', cam_frame)
    key = cv2.waitKey(30)
    if key == 27: # 按 'ESC' 退出
        break

camera.release()
cv2.destroyAllWindows()
```

## 练习 6.2

修改示例 6.2 的 Python 程序，使其从视频文件读取图像。提示：修改 `cv2.VideoCapture(0)` 并将 0 替换为视频文件名。

示例 6.3 展示了一个使用 OpenCV 的简单人脸和眼睛检测程序。它从名为 `face1.jpeg` 的文件（https://www.pexels.com/search/face/）加载人脸图像。微笑检测基于 `haarcascade_eye.xml` 文件。

## 示例 6.3 FACEEYE.PY 程序

```python
# 示例 6.3 OpenCV 人脸和眼睛检测
import cv2
img = cv2.imread('face1.jpeg')
faceCascade = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')
eyeCascade = cv2.CascadeClassifier('haarcascade_eye.xml')

gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
faces = faceCascade.detectMultiScale(
    gray,
    scaleFactor=1.3,
    minNeighbors=5,
    minSize=(30, 30)
)

for (x, y, w, h) in faces:
    cv2.rectangle(img, (x, y), (x+w, y+h), (255, 255, 0), 2)
    cv2.putText(img, 'face', (x + 10, y + 10), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 0, 255), 2)
    face_gray = gray[y:y+h, x:x+w]
    face_color = img[y:y+h, x:x+w]

    eyes = eyeCascade.detectMultiScale(
        face_gray,
        scaleFactor=1.1,
        minNeighbors=10,
        minSize=(10, 10),
    )

    for (ex, ey, ew, eh) in eyes:
        cv2.rectangle(face_color, (ex, ey), (ex + ew, ey + eh), (0, 255, 0), 2)

cv2.imshow('face', img)
cv2.waitKey(0)
```

图 6.2 展示了程序的输出，其中包括 face1.jpeg 文件的图像以及在图像中检测到的人脸和眼睛。

![](img/0af3630b4fb74ae50fd5239700832216_303_0.png)

**图 6.2：** face1.jpeg 文件的图像以及在图像中检测到的人脸和眼睛

## 练习 6.3

修改示例 6.3 的 Python 程序，尝试不同的图像并评论检测的准确性。

示例 6.4 展示了一个使用 OpenCV 的简单人脸、眼睛和微笑检测程序。它从名为 face2.jpeg 的文件（https://www.pexels.com/search/face/）加载人脸图像。微笑检测基于 haarcascade_smile.xml 文件。

## 示例 6.4 FACEEYESMILE.PY 程序

```python
# 示例 6.4 OpenCV 人脸、眼睛和微笑检测
import cv2
img = cv2.imread('face2.jpeg')
faceCascade = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')
eyeCascade = cv2.CascadeClassifier('haarcascade_eye.xml')
smileCascade = cv2.CascadeClassifier('haarcascade_smile.xml')

gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
faces = faceCascade.detectMultiScale(
    gray,
    scaleFactor=1.3,
    minNeighbors=5,
    minSize=(30, 30)
)

for (x, y, w, h) in faces:
    cv2.rectangle(img, (x, y), (x+w, y+h), (255, 255, 0), 2)
    cv2.putText(img, 'face', (x + 10, y + 10), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 0, 255), 2)
    face_gray = gray[y:y+h, x:x+w]
    face_color = img[y:y+h, x:x+w]

    eyes = eyeCascade.detectMultiScale(
        face_gray,
        scaleFactor=1.1,
        minNeighbors=10,
        minSize=(10, 10),
    )

    for (ex, ey, ew, eh) in eyes:
        cv2.rectangle(face_color, (ex, ey), (ex + ew, ey + eh), (0, 255, 0), 2)

    smile = smileCascade.detectMultiScale(
        face_gray,
        scaleFactor=1.5,
        minNeighbors=5,
        minSize=(10, 10),
    )

    for (xx, yy, ww, hh) in smile:
        cv2.rectangle(face_color, (xx, yy), (xx + ww, yy + hh), (0, 0, 255), 2)

cv2.imshow('face', img)
cv2.waitKey(0)
```

图 6.3 展示了上一个程序的输出，显示了 face2.jpeg 文件的图像以及在图像中检测到的人脸、眼睛和微笑。

![](img/0af3630b4fb74ae50fd5239700832216_305_0.png)

**图 6.3：** face2.jpeg 文件的图像以及在图像中检测到的人脸、眼睛和微笑

## 练习 6.4

修改示例 6.4 的 Python 程序，尝试不同的图像并评论检测的准确性。

示例 6.5 是之前使用 OpenCV 的人脸、眼睛和微笑检测程序的网络摄像头版本。

## 示例 6.5 FACEEYESMILEWEBCAM.PY 程序

```python
# 示例 6.5 使用网络摄像头的 OpenCV 人脸、眼睛和微笑检测
import cv2

faceCascade = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')
eyeCascade = cv2.CascadeClassifier('haarcascade_eye.xml')
smileCascade = cv2.CascadeClassifier('haarcascade_smile.xml')

camera = cv2.VideoCapture(0)

while camera.isOpened():
    ok, frame = camera.read()
    if not ok:
        break
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    faces = faceCascade.detectMultiScale(
        gray,
        scaleFactor=1.3,
        minNeighbors=5,
        minSize=(30, 30)
    )

    for (x, y, w, h) in faces:
        cv2.rectangle(frame, (x, y), (x+w, y+h), (255, 255, 0), 2)
        cv2.putText(frame, 'face', (x + 10, y + 10), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 0, 255), 2)
        face_gray = gray[y:y+h, x:x+w]
        face_color = frame[y:y+h, x:x+w]

        eyes = eyeCascade.detectMultiScale(
            face_gray,
            scaleFactor=1.1,
            minNeighbors=10,
            minSize=(10, 10),
        )

        for (ex, ey, ew, eh) in eyes:
            cv2.rectangle(face_color, (ex, ey), (ex + ew, ey + eh), (0, 255, 0), 2)

        smile = smileCascade.detectMultiScale(
            face_gray,
            scaleFactor=1.6,
            minNeighbors=5,
            minSize=(10, 10),
        )
```

for (xx, yy, ww, hh) in smile:
    cv2.rectangle(face_color, (xx, yy), (xx + ww, yy + hh),
                  (0, 0, 255), 2)

cv2.imshow('face', frame)
key = cv2.waitKey(30)
if key == 27: # 按 'ESC' 键退出
    break

camera.release()
cv2.destroyAllWindows()
```

## 练习 6.5

修改前面的 Python 程序，使其从视频文件中读取图像。提示：修改 `cv2.VideoCapture(0)`，将 0 替换为视频文件名。

除了 OpenCV，你还可以使用许多其他库进行人脸检测和人脸识别。其中，Face_Recognition 库 (https://github.com/ageitgey/face_recognition) 可能是最简单、最准确的人脸检测和人脸识别方式。它建立在著名的 DLib 库 (http://dlib.net/) 之上。它不仅可以检测人脸，还可以识别面部的九个区域和 72 个关键点。
要使用 Face_Recognition 库，你需要先安装它。

```
pip install face-recognition
```

更多详情请参阅以下 PyPi 网站：
https://pypi.org/project/face-recognition/
示例 6.6 是一个使用 Face_Recognition 库的人脸检测程序的简单示例。它使用 PIL 库的 Image 函数来读取图像，因为 Face_Recognition 库需要 RGB 格式的图像。同样，图像文件 faces.jpeg 来自 https://www.pexels.com/search/face/。

## 示例 6.6 FACEMARKS.PY 程序

```
#示例 6.6 使用 face_recognition 库进行人脸检测
from PIL import Image
import face_recognition

image = face_recognition.load_image_file("faces.jpg")
face_locations = face_recognition.face_locations(image)
count = 0
for face_location in face_locations:
    count = count + 1
    top, right, bottom, left = face_location
    print("Face {} Top: {}, Left: {}, Bottom: {}, Right: {}".
format(count, top, left, bottom, right))

    face_image = image[top:bottom, left:right]
    pil_image = Image.fromarray(face_image)
    pil_image.show()
```

示例 6.6a 是使用 Face_Recognition 库的前面人脸检测程序的 OpenCV 版本。由于 OpenCV 以 BGR（蓝、绿、红）格式读取图像文件，因此在调用 Face_Recognition 库函数之前，你需要先将其转换为 RGB 格式。

```
#示例 6.6a 使用 face_recognition 库进行人脸检测
import cv2
import face_recognition

image = cv2.imread("faces.jpg")
cv2.imshow('photo', image)

rgb_frame = image[:, :, ::-1]  #转换为 RGB 格式
face_locations = face_recognition.face_locations(rgb_frame)

count = 0
for face_location in face_locations:
    count = count + 1
    top, right, bottom, left = face_location
    print("Face {} Top: {}, Left: {}, Bottom: {}, Right: {}"
.format(count, top, left, bottom, right))

    face_image = image[top:bottom, left:right]
    title = 'face' + str(count)
    cv2.imshow(title, face_image)

cv2.waitKey(0)
cv2.destroyAllWindows()
```

图 6.4 显示了 faces.jpg 文件的原始图像，图 6.5 显示了在图像中检测到的相应人脸。

![](img/0af3630b4fb74ae50fd5239700832216_309_0.png)

**图 6.4：** faces.jpg 文件的原始图像

![](img/0af3630b4fb74ae50fd5239700832216_309_1.png)

**图 6.5：** 在 faces.jpg 文件图像中检测到的相应人脸

## 练习 6.6

修改前面的 Python 程序，尝试使用包含多张人脸的不同图像。然后运行程序并评论其准确性。

示例 6.7 是一个使用 Face_Recognition 库检测人脸特征点的示例。它使用 OpenCV 库从文件中读取和显示图像。它可以检测九个面部区域和 72 个关键点：

- 下巴
- 左眉毛
- 右眉毛
- 鼻梁
- 鼻尖
- 左眼
- 右眼
- 上唇
- 下唇

## 示例 6.7 FACEMARKS.PY 程序

```
#示例 6.7 使用 face_recognition 库检测人脸特征点
import cv2
import face_recognition

image = cv2.imread("face1.jpeg")
cv2.imshow('photo', image)

rgb_frame = image[:, :, ::-1]
face_landmarks_list = face_recognition.face_landmarks(rgb_frame)
count = 0
for face_landmarks in face_landmarks_list:
    for facial_feature in face_landmarks.keys():
        print( facial_feature)
        a = face_landmarks[facial_feature]
        for index, item in enumerate(a):
            if index == len(a) -1:
                break
            cv2.line(image, item, a[index + 1], [0, 255, 0], 2)
        for pt in face_landmarks[facial_feature]:
            image = cv2.circle(image, pt, 2, (0, 0, 255), 2)
            count = count +1
            print(pt)

print(count)
cv2.imshow('Face Landmarks', image)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

图 6.6 显示了前面程序的输出，该输出显示了在 face1.jpeg 文件图像上检测到的人脸特征点关键点。

![](img/0af3630b4fb74ae50fd5239700832216_310_0.png)

**图 6.6：** 在 face1.jpeg 文件图像上检测到的人脸特征点关键点

## 练习 6.7

修改前面的 Python 程序，使其使用 `print()` 函数打印出人脸特征点名称和相应的坐标值。

示例 6.8 是使用 Face_Recognition 库的前面人脸特征点检测程序的网络摄像头版本。

## 示例 6.8 FACEMARKSWEBCAM.PY 程序

```
#示例 6.8 使用 face_recognition 库通过网络摄像头检测人脸特征点
import cv2
import face_recognition

# 获取网络摄像头的引用
video_capture = cv2.VideoCapture(0)

# 初始化变量
face_locations = []

while True:
    # 捕获单帧视频
    ret, frame = video_capture.read()
    rgb_frame = frame[:, :, ::-1]
    face_landmarks_list = face_recognition.face_landmarks(rgb_frame)
    for face_landmarks in face_landmarks_list:
        for facial_feature in face_landmarks.keys():
            a = face_landmarks[facial_feature]
            for index, item in enumerate(a):
                if index == len(a) -1:
                    break
                cv2.line(frame, item, a[index + 1], [0, 255, 0], 2)
            for pt in face_landmarks[facial_feature]:
                frame = cv2.circle(frame, pt, 2, (0, 0, 255), 2)

    cv2.imshow('Face Landmarks', frame)

    # 按键盘上的 'q' 键退出！
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# 释放网络摄像头的句柄
video_capture.release()
cv2.destroyAllWindows()
```

## 练习 6.8

修改前面的 Python 程序，使其使用 `cv2.putText()` 函数在网络摄像头实时图像的相应位置显示人脸特征点名称。

## 6.3 人脸识别

人脸识别是一个热门话题，并且应用日益广泛，从解锁手机（如 iPhone X 的 Face ID）到授予员工进入办公室的权限（如百度）。有几个人脸识别的开源库。我们将主要关注 Face_Recognition 库和 OpenCV 库。

### 6.3.1 使用 Face_Recognition 进行人脸识别

示例 6.9 是一个使用 Face_Recognition 库的人脸识别程序。它使用网络摄像头加载图像。它可以识别三张不同的面孔。三张已知的面孔存储在三个文件中：`face0.jpeg`、`face1.jpeg` 和 `face2.jpeg`。文件名用作标签；它们是 `face0`、`face1` 和 `face2`。

## 示例 6.9 FACERECWEBCAM.PY 程序

```
#示例 6.9 使用 face_recognition 库通过网络摄像头进行人脸识别
import face_recognition
import cv2
import numpy as np

video_capture = cv2.VideoCapture(0)

face0_image = face_recognition.load_image_file("face0.jpeg")
face1_image = face_recognition.load_image_file("face1.jpeg")
face2_image = face_recognition.load_image_file("face2.jpeg")
face0_encoding = face_recognition.face_encodings(face0_image)[0]
face1_encoding = face_recognition.face_encodings(face1_image)[0]
face2_encoding = face_recognition.face_encodings(face2_image)[0]

# 创建已知人脸编码及其名称的数组
known_face_encodings = [
    face0_encoding,
    face1_encoding,
    face2_encoding
]
```

```python
known_face_names = [
    "Face 0",
    "Face 1",
    "Face 2"
]

while True:
    ret, frame = video_capture.read()
    rgb_frame = frame[:, :, ::-1]

    face_locations = face_recognition.face_locations(rgb_frame)
    face_encodings = face_recognition.face_encodings(rgb_frame, face_locations)

    for (top, right, bottom, left), face_encoding in zip(face_locations, face_encodings):
        matches = face_recognition.compare_faces(known_face_encodings, face_encoding)
        name = "Unknown"
        face_distances = face_recognition.face_distance(known_face_encodings, face_encoding)
        best_match_index = np.argmin(face_distances)
        if matches[best_match_index]:
            name = known_face_names[best_match_index]
        cv2.rectangle(frame, (left, top), (right, bottom), (0, 0, 255), 2)

        cv2.rectangle(frame, (left, bottom - 35), (right, bottom), (0, 0, 255), cv2.FILLED)
        font = cv2.FONT_HERSHEY_DUPLEX
        cv2.putText(frame, name, (left + 6, bottom - 6), font, 1.0, (255, 255, 255), 1)

    # 显示结果图像
    cv2.imshow('Video', frame)

    # 按键盘上的 'q' 键退出！
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# 释放网络摄像头句柄
video_capture.release()
cv2.destroyAllWindows()
```
图 6.7 展示了上一个程序的输出。它显示了在摄像头图像中识别出的人脸。

![](img/0af3630b4fb74ae50fd5239700832216_314_0.png)

**图 6.7：** 在摄像头图像中识别出的人脸

## 练习 6.9

修改前面的 Python 程序，使其包含 10 个已知的人脸文件。运行该程序，并评论在摄像头实时图像上进行人脸识别的准确性和速度。

示例 6.9a 是前面人脸识别程序的另一个版本，它使用了 Face_Recognition 库。所有已知图像都保存在由 `path` 变量指定的目录中。它使用 `def getFaces(path)` 函数遍历文件夹中的所有文件，收集所有人脸和标签，并将它们保存在 `faces` 和 `IDs` 列表变量中。

## 示例 6.9A FACEREC2.PY 程序

```python
#示例 6.9a 使用 face_recognition 库通过摄像头进行人脸识别
import face_recognition
import cv2
import numpy as np
import os

path='.'

def getFaces(path):
    imagepaths=[os.path.join(path,f) for f in os.listdir(path)]
    faces=[]
    IDs=[]
    count = 0
    for imagepath in imagepaths:
        if (os.path.split(imagepath)[-1].split('.')[1]!='jpeg'):
            continue
        print(imagepath)
        face_image = face_recognition.load_image_file(imagepath)
        face_encoding = face_recognition.face_encodings(face_image)[0]
        faces.append(face_encoding)
        ID=os.path.split(imagepath)[-1].split('.')[0]
        IDs.append(ID)
        count = count + 1
    return IDs,faces

known_face_names, known_face_encodings = getFaces(path)
print(known_face_names)
testpath = "face2.jpeg";

frame = cv2.imread(testpath)
rgb_frame = frame[:, :, ::-1]

face_locations = face_recognition.face_locations(rgb_frame)
face_encodings = face_recognition.face_encodings(rgb_frame, face_locations)

for (top, right, bottom, left), face_encoding in zip(face_locations,
face_encodings):
    matches = face_recognition.compare_faces(known_face_encodings,
face_encoding)
    name = "Unknown"
    face_distances = face_recognition.face_distance(known_face_
encodings, face_encoding)
    best_match_index = np.argmin(face_distances)
    if matches[best_match_index]:
        name = known_face_names[best_match_index]
    cv2.rectangle(frame, (left, top), (right, bottom), (0, 0, 255), 2)

    cv2.rectangle(frame, (left, bottom - 35), (right, bottom), (0, 0,
255), cv2.FILLED)
    font = cv2.FONT_HERSHEY_DUPLEX
    cv2.putText(frame, name, (left + 6, bottom - 6), font, 1.0, (255,
255, 255), 1)

# 显示结果图像
cv2.imshow('Video', frame)
cv2.waitKey(0)
cv2.destroyAllWindows()
```
以下是文本输出，它显示了使用的三个已知人脸图像文件及其从图像名称中提取的标签。

```
.\face0.jpeg
.\face1.jpeg
.\face2.jpeg
['face0', 'face1', 'face2']
```
图 6.8 展示了上一个程序的摄像头输出。它显示了在摄像头图像中识别出的人脸。

![](img/0af3630b4fb74ae50fd5239700832216_316_0.png)

**图 6.8：** 在摄像头图像中识别出的人脸

示例 6.9b 是前面人脸识别程序的摄像头版本。同样，所有已知的人脸图像都保存在由 `path` 变量指定的目录中。

```python
#示例 6.9b 使用 face_recognition 库通过摄像头进行人脸识别
import face_recognition
import cv2
import numpy as np
import os

path='.'

def getFaces(path):
    imagepaths=[os.path.join(path,f) for f in os.listdir(path)]
    faces=[]
    IDs=[]
    count = 0
    for imagepath in imagepaths:
        if (os.path.split(imagepath)[-1].split('.')[1]!='jpeg'):
            continue
        print(imagepath)
        face_image = face_recognition.load_image_file(imagepath)
        face_encoding = face_recognition.face_encodings(face_image)[0]
        faces.append(face_encoding)
        ID=os.path.split(imagepath)[-1].split('.')[0]
        IDs.append(ID)
        count = count + 1
    return IDs,faces

known_face_names, known_face_encodings = getFaces(path)
print(known_face_names)

video_capture = cv2.VideoCapture(0)
while True:
    ret, frame = video_capture.read()
    rgb_frame = frame[:, :, ::-1]

    face_locations = face_recognition.face_locations(rgb_frame)
    face_encodings = face_recognition.face_encodings(rgb_frame, face_locations)

    for (top, right, bottom, left), face_encoding in zip(face_locations, face_encodings):
        matches = face_recognition.compare_faces(known_face_encodings, face_encoding)
        name = "Unknown"
        face_distances = face_recognition.face_distance(known_face_encodings, face_encoding)
        best_match_index = np.argmin(face_distances)
        if matches[best_match_index]:
            name = known_face_names[best_match_index]
        cv2.rectangle(frame, (left, top), (right, bottom), (0, 0, 255), 2)

        cv2.rectangle(frame, (left, bottom - 35), (right, bottom), (0, 0, 255), cv2.FILLED)
        font = cv2.FONT_HERSHEY_DUPLEX
        cv2.putText(frame, name, (left + 6, bottom - 6), font, 1.0,
        (255, 255, 255), 1)

    # 显示结果图像
    cv2.imshow('Video', frame)

    # 按键盘上的 'q' 键退出！
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# 释放网络摄像头句柄
video_capture.release()
cv2.destroyAllWindows()
```

## 6.3.2 使用 OpenCV 进行人脸识别

OpenCV 也提供了几种人脸识别方法。你需要先安装 opencv-contrib-python 库。

```
pip install opencv-contrib-python
```
要使用 OpenCV 进行人脸识别，你需要做两个步骤：训练识别器，然后使用训练好的识别器来识别人脸。示例 6.10 是一个使用 OpenCV 库的人脸识别训练程序。示例 6.11 是一个人脸识别程序。

示例 6.10 使用局部二值模式直方图识别器（LBPHFaceRecognizer）训练三个不同的人脸，并将训练结果保存到名为 cvtraining.yml 的文件中。三个已知的人脸存储在三个文件中：face0.jpeg、face1.jpeg 和 face2.jpeg。文件名用作标签；它们是 face0、face1 和 face2。

```python
#示例 6.10 使用 OpenCV 训练人脸识别模型

#pip install opencv-contrib-python
import os
import cv2
import numpy as np
import os

recognizer=cv2.face.LBPHFaceRecognizer_create()

imagePaths = ["face0.jpeg", "face1.jpeg", "face2.jpeg"]
faceCascade = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')
X = []
ids = []
count = 0
for imagePath in imagePaths:
    image = cv2.imread(imagePath)
    gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
    img_numpy = np.array(gray,'uint8')
    faces = faceCascade.detectMultiScale(
        img_numpy ,
        scaleFactor=1.3,
        minNeighbors=10,
        minSize=(100, 100)
    )

    for (x,y,w,h) in faces:
        X.append(img_numpy[y:y+h,x:x+w])
        ids.append(count)
        print(ids)
        break
    count = count + 1

recognizer.train(X,np.array(ids))
recognizer.save('cvtraining.yml')
```
示例 6.11 是一个使用 OpenCV 库的人脸识别程序。它从名为 cvtraining.yml 的文件加载训练数据，并使用 LBPHFaceRecognizer 识别不同的人脸。

## 示例 6.11 FACERECCV2.PY 程序

```python
#示例 6.11 使用在 OpenCV 中训练的模型进行图像人脸识别

#pip install opencv-contrib-python
import os
import cv2
import numpy as np
import os

recognizer=cv2.face.LBPHFaceRecognizer_create()
recognizer.read('cvtraining.yml')

testpath = "face2.jpeg";

faceCascade = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')
image = cv2.imread(testpath)
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
```

img_numpy = np.array(gray, 'uint8')
faces = faceCascade.detectMultiScale(
    img_numpy,
    scaleFactor=1.3,
    minNeighbors=10,
    minSize=(100, 100)
)
for (x,y,w,h) in faces:
    id, confidence = recognizer.predict(gray[y:y+h,x:x+w])
    print(id)
    print(confidence)

以下是输出结果，显示人脸ID为2，置信度为0。这里的置信度更像是一种误差；值越低越好。0到50之间的置信度通常意味着完美匹配。

```
2
0.0
```

有关使用OpenCV进行人脸识别的更多信息，请参阅以下内容：
https://docs.opencv.org/2.4/modules/contrib/doc/facerec/facerec_tutorial.html

## 练习 6.10

修改前面的Python程序，尝试使用不同的OpenCV人脸识别器，例如EigenFaceRecognizer、FisherFaceRecognizer和LBPHFaceRecognizer，并评论其准确性。

示例6.12是前面人脸识别程序的网络摄像头版本，使用了OpenCV库。它加载训练数据，并使用LBPHFaceRecognizer函数识别不同的人脸。

## 示例 6.12 FACERECCVWEBCAM.PY 程序

```
#示例 6.12 使用OpenCV训练模型的网络摄像头人脸识别

import os
import cv2
import numpy as np
import os

recognizer=cv2.face.LBPHFaceRecognizer_create()
recognizer.read('cvtraining.yml')
faceCascade = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')

cam = cv2.VideoCapture(0)
font = cv2.FONT_HERSHEY_SIMPLEX

while True:

    ret, img =cam.read()
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

    img_numpy = np.array(gray,'uint8')
    faces = faceCascade.detectMultiScale(
        img_numpy ,
        scaleFactor=1.3,
        minNeighbors=10,
        minSize=(100, 100)
    )
    for (x,y,w,h) in faces:
        cv2.rectangle(img, (x,y), (x+w,y+h), (0,255,0), 2)
        id, confidence = recognizer.predict(gray[y:y+h,x:x+w])
        print(confidence)
        cv2.putText(img, str(id), (x+5,y-5), font, 1, (255,255,255), 2)
        cv2.putText(img, str(int(confidence)), (x+5,y+h-5), font, 1,
        (255,255,0), 1)

    cv2.imshow('camera',img)

    k = cv2.waitKey(10) & 0xff # 按 'ESC' 退出视频
    if k == 27:
        break

cam.release()
cv2.destroyAllWindows()
```

图6.9显示了前面程序的输出。它展示了在网络摄像头图像中识别出的人脸。

### 6.3.3 基于GUI的人脸识别系统

通过使用PySimpleGUI等库，你也可以开发一个带有图形用户界面（GUI）的人脸识别系统。有关PySimpleGUI库的更多详情，请访问此网站：

https://pysimplegui.readthedocs.io/en/latest/

![img/0af3630b4fb74ae50fd5239700832216_322_0.png](img/0af3630b4fb74ae50fd5239700832216_322_0.png)

**图6.9：** 在网络摄像头图像中识别出的人脸

示例6.13展示了一个完整的、功能齐全的基于GUI的学生记录人脸识别系统示例。人脸识别通过OpenCV实现，GUI则通过PySimpleGUI库实现。你可以在本书配套代码的第6章目录下的`FaceRecSystem1`子目录中找到该程序。它具有以下文件结构。`data`目录用于存储人脸图像文件。`database.txt`文件用于存储每个学生的信息，如ID、姓名和课程。`FaceRecSystem1.py`文件是主Python程序。`haarcascade_frontalface_default.xml`文件是用于检测正面人脸的Haar级联分类器。`Trainner.yml`文件保存了训练好的OpenCV人脸识别模型。

```
FaceRecSystem1
    |--data
    |   |--perry.0.0.jpg
    |   |--perry.0.1.jpg
    . . . . .
    |   |--tony.1.0.jpg
    |   |--tony.1.1.jpg
    . . . . .
    |--database.txt
    |--FaceRecSystem1.py
    |--haarcascade_frontalface_default.xml
    |--Trainner.yml
```

在`FaceRecSystem1.py`文件中，`createImages`函数从网络摄像头获取图像帧作为输入，然后使用OpenCV Haar级联代码查找并定位人脸，并将人脸保存到`data`目录中。人脸文件名遵循以下格式：`name.ID.count.jpg`。

```
def createImages(frame, count):
    ... ...
```

这个`writeDatabase()`函数将学生信息（如ID、姓名和课程）保存到`database.txt`文件中。

```
def writeDatabase(databaseFile, row):
    ... ...
```

这个`getImagesAndLabels()`函数遍历`data`目录，获取所有人脸文件图像及其ID，将它们放入`faces`和`Id`列表变量中，并返回。

```
def getImagesAndLabels(path):
    ... ...
```

这个`Train()`函数使用`faces`和`Id`数据训练OpenCV人脸识别器，并将训练好的模型保存到名为`Trainner.yml`的文件中。

```
def Train(path):
    ... ...
```

这个`TrackImages()`函数从`Trainner.yml`文件加载训练好的模型，检测图像中的人脸，并使用训练好的识别器识别人脸。

```
def TrackImages(frame):
    ... ...
```

`main()`是程序的主函数。它首先使用PySimpleGUI库创建一个GUI窗口，然后使用`while`循环捕获窗口事件、从网络摄像头读取图像并执行相应的任务。

```
def main():
    ... ...
```

该程序通过窗口上的三个按钮，分三个简单步骤运行：

- 1. **注册**：允许你检测网络摄像头图像中的人脸，将人脸图像保存到文件中，并将相应的学生信息（如ID、姓名和课程）保存到`database.txt`文件中。
- 2. **训练**：使用人脸图像文件和ID训练OpenCV人脸识别器（如`LBPHFaceRecognizer`），并将训练好的模型保存到`Trainner.yml`文件中。
- 3. **识别**：从`Trainner.yml`文件加载训练好的模型，识别人脸，并在网络摄像头实时图像中显示相应信息。

示例6.13展示了`FaceRecSystem1.py`文件的完整代码。

```
#示例 6.13 OpenCV人脸识别系统
import cv2
import numpy as np
import PySimpleGUI as sg
import sys
import os
from PIL import Image
import pandas as pd
import csv

dataPath = "data"
databaseFile = "database.txt"

register = False
recognizeFrame = False
sampleNum = 20
name = ""
Id = ""
course = ""

faces=[]
Id =[]
# 局部二值模式直方图是一种人脸识别器
recognizer = cv2.face.LBPHFaceRecognizer_create()
#recognizer = cv2.face.EigenFaceRecognizer_create()
#recognizer = cv2.face.FisherFaceRecognizer_create()

# 创建人脸检测器
detector = cv2.CascadeClassifier("haarcascade_frontalface_default.xml")

def createImages(frame,count):
    global dataPath,name,Id,detector
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    faces = detector.detectMultiScale(gray, 1.3, 5)
    for (x, y, w, h) in faces:
        cv2.rectangle(frame, (x, y), (x + w, y + h), (255, 0, 0), 2)
        cv2.imwrite(dataPath+""+name +"."+Id +'.'+ str(count) +
".jpg", gray[y:y + h, x:x + w])
    return frame
def writeDatabase(databaseFile,row):
    # 如果学生记录文件不存在，则创建它
    if not os.path.exists(databaseFile):
        with open(databaseFile, 'a+') as csvFile:
            writer = csv.writer(csvFile)
            writer.writerow(["Id","Name","Course"])
        csvFile.close()
    with open(databaseFile, 'a+') as csvFile:
        writer = csv.writer(csvFile)
        writer.writerow(row)
    csvFile.close()
    return "已保存到数据库"
def getImagesAndLabels(path):
    imagePaths =[os.path.join(path, f) for f in os.listdir(path)]
    faces =[]
    Ids =[]
    for imagePath in imagePaths:
        extension = os.path.splitext(imagePath)[1]
        if extension != '.jpg':
            print(extension)
            continue
        pilImage = Image.open(imagePath).convert('L')
        imageNp = np.array(pilImage, 'uint8')
        Id = int(os.path.split(imagePath)[-1].split(".")[1])
        faces.append(imageNp)
        Ids.append(Id)
    return faces, Ids

def Train(path):
    global recognizer,detector
    faces, Id = getImagesAndLabels(path)
    recognizer.train(faces, np.array(Id))
    recognizer.save("Trainer.yml")
    return "训练完成..."

# 用于测试阶段
def TrackImages(frame):
    global recognizer,detector
    recognizer.read("Trainner.yml")
    df = pd.read_csv(databaseFile,delimiter=',')
    font = cv2.FONT_HERSHEY_SIMPLEX
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    faces = detector.detectMultiScale(gray, 1.2, 5)
    person = ""
    person_to_show = ""
    for(x, y, w, h) in faces:
```

cv2.rectangle(frame, (x, y), (x + w, y + h), (225, 0, 0), 2)
Id, conf = recognizer.predict(gray[y:y + h, x:x + w])
#print("ID:" + str(Id) + " conf:" + str(conf))
#print(df['Id'] )

#如果置信度小于100，则表示"0"为完美匹配
if(conf < 50):
    person = df.loc[df['Id'] == Id]['Name'].values
    cr = df.loc[df['Id'] == Id]['Course'].values
    print(person)
    person = str(Id)+"-"+person+"-"+cr
else:
    Id ='Unknown'
    person = str(Id)
person = (str(person)+" " +str(int(conf))+"%")
#cv2.putText(frame, person, (x, y + h),
#            font, 1, (255, 255, 255), 2)
if(conf < 50):
    person_to_show = person # 仅显示已识别的人员，
    # 当检测到多张人脸时很有用

return frame, person_to_show

count = 0
def main():
    global register,sampleNum,dataPath,name,Id,course,recognizeFrame
    sg.ChangeLookAndFeel('LightGreen')

    # 定义窗口布局
    leftpanel = [
        [sg.Text('人脸识别', size=(20, 1),
        justification='center', font='Helvetica 20',key='title')],
        [sg.Image(filename='', key='image')],
        ]
    rightpanel =[[sg.Text('Id:', size =(10, 1))],
                 [sg.InputText("", key="Id")],
                 [sg.Text('姓名:', size =(10, 1))],
                 [sg.InputText("", key="name")],
                 [sg.Text('课程:', size =(10, 1))],
                 [sg.InputText("", key="course")],
                 [sg.Button('1.注册', size=(15, 1),
                 font='Helvetica 14')],
                 [sg.Button('2.训练', size=(15, 1), font='Any 14')],
                 [sg.Button('3.识别', size=(15, 1),
                 font='Helvetica 14')],
                 ]
    layout = [
        [   sg.Column(leftpanel),
            sg.VSeparator(),
            sg.Column(rightpanel),
        ]
    ]

    window = sg.Window('人脸识别系统',location=(100, 100))
    window.Layout(layout).Finalize()

    info = ""
    cap = cv2.VideoCapture(0)
    while True:
        event, values = window.read(timeout=20, timeout_key='timeout')
        if event == sg.WIN_CLOSED:
            break
        elif event == '1.注册':
            register = True
            count = 0
        elif event == '2.训练':
            info = Train(dataPath)
        elif event == '3.识别':
            recognizeFrame = True

        name = values["name"]
        Id = values["Id"]
        course = values["course"]

        ret, frame = cap.read()

        if register:
            createImages(frame,count)
            info = "正在保存 "+str(count)
            count = count + 1
            if count > sampleNum:  # 对于每个学生，我们采集多个样本
                row = [Id, name,course]
                info = writeDatabase(databaseFile,row)
                register = False
        if recognizeFrame:
            frame,info =  TrackImages(frame)

        imgbytes = cv2.imencode('.png', frame)[1].tobytes()
        window['image'].update(data=imgbytes)
        window['title'].update(info)

    # 释放摄像头并关闭窗口
    cap.release()
    cv2.destroyAllWindows()
    window.close()

# 启动主程序 ==============
main()

图6.10和图6.11展示了前面基于GUI的人脸识别系统程序的输出。图6.10显示了注册步骤，图6.11显示了识别步骤。

![](img/0af3630b4fb74ae50fd5239700832216_328_0.png)

**图6.10：** 基于GUI的人脸识别系统程序，注册步骤

![](img/0af3630b4fb74ae50fd5239700832216_328_1.png)

**图6.11：** 基于GUI的人脸识别系统程序，识别步骤

## 练习 6.11

修改前面的Python程序，使其也能存储学生的地址。

有关PySimpleGUI库的更多详细信息，请参阅以下内容：
https://pysimplegui.readthedocs.io/en/latest/
https://github.com/PySimpleGUI/PySimpleGUI

示例6.14展示了前面基于GUI的人脸识别系统的另一个版本。你可以在第6章目录的`FaceRecSystem2`子目录中找到该程序。

这次人脸识别是通过使用Face_Recognition库实现的。GUI仍然是通过使用PySimpleGUI库实现的。它具有相同的文件结构和相同的功能，并执行相同的三个步骤：注册、更新和识别。

区别在于第2步，更新，你不再需要训练模型；相反，它使用以下函数来获取所有面部的编码及其ID：

```
def getFaces(path):
    ... ...
```

示例6.14展示了完整的代码。

## 示例 6.14 FACERECSYSTEM2.PY 程序

```
#示例 6.14 人脸识别系统 face_recognition
#pip install face-recognition
import cv2
import numpy as np
import PySimpleGUI as sg
import sys
import os

import pandas as pd
import csv
import face_recognition
dataPath = "data"
databaseFile = "database.txt"

register = False
recognizeFrame = False
sampleNum = 1
name = ""
Id = ""
course = ""
faces=[]
Id=[]
def getFaces(path):
    imagepaths=[os.path.join(path,f) for f in os.listdir(path)]
    faces=[]
    IDs=[]
    count = 0
    for imagepath in imagepaths:
        ext = os.path.split(imagepath)[-1].split('.')[-1]
        if (ext!='jpg'):
            continue

        face_image = face_recognition.load_image_file(imagepath)
        face_encoding = face_recognition.face_encodings(face_image)
        if len(face_encoding)<1:
            continue
        faces.append(face_encoding[0])
        ID=os.path.split(imagepath)[-1].split('.')[0]

        #Id = int(os.path.split(imagePath)[-1].split(".")[1])
        IDs.append(ID)
        count = count + 1
    print(IDs)
    return IDs,faces

def createImages(frame,count):
    global dataPath,name,Id
    rgb_frame = frame[:, :, ::-1]

    face_locations = face_recognition.face_locations(rgb_frame)
    face_encodings = face_recognition.face_encodings(rgb_frame,
    face_locations)

    for (top, right, bottom, left), face_encoding in zip(face_
    locations, face_encodings):
        cv2.imwrite(dataPath+""+name +"."+Id +'.'+ str(count) +
        ".jpg", frame)
        cv2.rectangle(frame, (left, top), (right, bottom), (0, 0,
        255), 2)
    return frame

def writeDatabase(databaseFile,row):
    #如果不存在，则创建学生记录文件
    if not os.path.exists(databaseFile):
        with open(databaseFile, 'a+') as csvFile:
            writer = csv.writer(csvFile)
            writer.writerow(["Id","Name","Course"])
        csvFile.close()
    with open(databaseFile, 'a+') as csvFile:
        writer = csv.writer(csvFile)
        writer.writerow(row)
    csvFile.close()
    return "已保存到数据库"

# 用于测试阶段
def recogImages(frame,known_face_names, known_face_encodings):
    global recognizer,detector
    rgb_frame = frame[:, :, ::-1]
    df = pd.read_csv(databaseFile,delimiter=',')
    face_locations = face_recognition.face_locations(rgb_frame)
    face_encodings = face_recognition.face_encodings(rgb_frame, face_locations)
    name = "Unknown"
    for (top, right, bottom, left), face_encoding in zip(face_locations, face_encodings):
        matches = face_recognition.compare_faces(known_face_encodings, face_encoding)
        if (len(matches)<1):
            continue

        face_distances = face_recognition.face_distance(known_face_encodings, face_encoding)
        best_match_index = np.argmin(face_distances)
        if matches[best_match_index]:
            name = known_face_names[best_match_index]
            cr = df.loc[df['Name'] == name]['Course'].values
            name = name + "-" + cr[0]
            print(name)

        cv2.rectangle(frame, (left, top), (right, bottom), (0, 0, 255), 2)
        cv2.rectangle(frame, (left, bottom - 35), (right, bottom), (0, 0, 255), cv2.FILLED)
        font = cv2.FONT_HERSHEY_DUPLEX
        cv2.putText(frame, name, (left + 6, bottom - 6), font, 1.0, (255, 255, 255), 1)
    return frame,name

count = 0
def main():
    global register,sampleNum,dataPath,name,Id,course,recognizeFrame
    sg.ChangeLookAndFeel('LightGreen')

    # 定义窗口布局
    leftpanel = [
        [sg.Text('人脸识别', size=(20, 1), justification='center', font='Helvetica 20',key='title')],
        [sg.Image(filename='', key='image')],
    ]

rightpanel = [[sg.Text('Id:', size=(10, 1))],
              [sg.InputText("", key="Id")],
              [sg.Text('Name:', size=(10, 1))],
              [sg.InputText("", key="name")],
              [sg.Text('Course:', size=(10, 1))],
              [sg.InputText("", key="course")],
              [sg.Button('1.注册', size=(15, 1), font='Helvetica 14')],
              [sg.Button('2.更新', size=(15, 1), font='Any 14')],
              [sg.Button('3.识别', size=(15, 1), font='Helvetica 14')],
              ]

layout = [
    [sg.Column(leftpanel),
     sg.VSeparator(),
     sg.Column(rightpanel),
     ]
]
window = sg.Window('人脸识别系统', location=(100, 100))
window.Layout(layout).Finalize()

known_face_names, known_face_encodings = getFaces(dataPath)

info = ""
cap = cv2.VideoCapture(0)
# frame = cv2.imread('./data/face 0.0.0.jpg')
while True:
    event, values = window.read(timeout=20, timeout_key='timeout')
    if event == sg.WIN_CLOSED:
        break
    elif event == '1.注册':
        register = True
        count = 0
    elif event == '2.更新':
        known_face_names, known_face_encodings = getFaces(dataPath)
        info = "更新完成！"
    elif event == '3.识别':
        recognizeFrame = True

    name = values["name"]
    Id = values["Id"]
    course = values["course"]

    ret, frame = cap.read()

    if register:
        createImages(frame, count)
        info = "正在保存 " + str(count)
        count = count + 1
        if count >= sampleNum:
            row = [Id, name, course]
            info = writeDatabase(databaseFile, row)
            register = False
    if recognizeFrame:
        frame, info = recogImages(frame, known_face_names,
                                  known_face_encodings)

    imgbytes = cv2.imencode('.png', frame)[1].tobytes()
    window['image'].update(data=imgbytes)
    window['title'].update(info)

# 释放摄像头并关闭窗口
cap.release()
cv2.destroyAllWindows()
window.close()

# 启动主程序 ================
main()

## 练习 6.12

修改前面的 Python 程序；不要使用 `database.txt`，而是添加另一个文本框，以便用户可以指定文件名。

## 其他 GUI 开发库

除了 PySimpleGUI 库之外，还有其他几个用于 Python 的 GUI 库。

- **WxPython** 是一个开源的 Python 接口，它将其 wxWidgets 跨平台 GUI 库从原生 C++ 带到了 Python。
  https://www.wxpython.org/
  https://www.tutorialspoint.com/wxpython/index.htm
- **Tkinter** 是 Python 附带的 Tk GUI 工具包的 Python 接口。
  https://wiki.python.org/moin/TkInter
  https://docs.python.org/3/library/tkinter.html
- **JPython** 是 Python 的 Java 实现，它使 Python 脚本能够无缝访问本地机器上的 Java 类库。
  http://www.jython.org
- **PyQt** 是开源小部件工具包 Qt 的 Python 绑定，Qt 是一个流行的 C++ 跨平台应用程序开发框架。
  https://wiki.python.org/moin/PyQt
  https://www.guru99.com/pyqt-tutorial.html
  https://realpython.com/qt-designer-python/
  https://www.tutorialspoint.com/python/python_gui_programming.htm
- **Python GTK+ 3** 提供了 GTK 对象（窗口、小部件等）的 Python 绑定。
  https://python-gtk-3-tutorial.readthedocs.io/en/latest/
- **Pyramid** 是一个简单的 Python Web 框架。
  https://trypyramid.com/
- **Pywebview** 是一个轻量级的跨平台包装器，用于在其原生 GUI 窗口中显示 Web HTML 内容。
  https://github.com/r0x0r/pywebview
- **Pyforms** 是一个 Python 3 框架，用于开发桌面 GUI、终端和 Web 环境的应用程序。
  https://pyforms.readthedocs.io/en/latest/

### 6.3.4 Google FaceNet

Google 的 FaceNet (https://github.com/davidsandberg/facenet) 通过使用 *孪生* 网络在人脸识别方面取得了最先进的性能。孪生网络具有一种架构，包含两个并行的神经网络，每个网络接收不同的输入，其输出被组合以进行预测。
有关 Google FaceNet 的更多详细信息，请参阅以下资源：
https://thedatamage.com/face-recognition-tensorflow-tutorial/
https://missinglink.ai/guides/tensorflow/tensorflow-face-recognition-three-quick-tutorials/
https://machinelearningmastery.com/one-shot-learning-with-siamese-networks-contrastive-and-triplet-loss-for-face-recognition/
https://github.com/davidsandberg/facenet

### 6.4 年龄、性别和情绪检测

在本节中，我们将讨论年龄、性别和情绪检测。

#### 6.4.1 DeepFace

另一个有趣的应用是年龄、性别和情绪检测。DeepFace 仓库是一个很酷的库，它允许你使用不同的深度学习模型来检测人脸、识别人脸、验证和分析人脸，并获取年龄、性别、种族和情绪信息。

要使用它，只需像这样安装库：

```
pip install deepface
```

示例 6.15 是一个简单的 DeepFace 演示示例。它首先展示如何在图像文件 `oldwoman.jpeg` 中检测人脸；然后展示如何验证两张图像 `face11a.jpeg` 和 `face11b.jpeg`，以查看它们是否是同一个人；最后展示如何分析图像文件 `face10.jpeg` 以获取年龄、性别、种族和情绪信息。同样，所有图像均来自 https://www.pexels.com/。

```
# 示例 6.15
from deepface import DeepFace

# 检测人脸 =========================================
detected_face = DeepFace.detectFace("oldwoman.jpeg")

# 验证图像========================================
result = DeepFace.verify("face11a.jpeg", "face11b.jpeg")
print("是否验证通过: ", result["verified"])

# 获取年龄、性别、种族、情绪 =====================
# from deepface import DeepFace
# demography = DeepFace.analyze("perry1.jpg") # 第二个参数不传任何内容将查找所有信息
# demography = DeepFace.analyze("face5.jpeg", ['age', 'gender', 'race', 'emotion']) # 与上面一行相同
demography = DeepFace.analyze("face10.jpeg") # 第二个参数不传任何内容将查找所有信息

print("年龄: ", int(demography["age"]))
print("情绪: ", demography["dominant_emotion"])
print("性别: ", demography["gender"])
print("种族: ", demography["dominant_race"])
```

图 6.12 显示了来自 `oldwoman.jpeg` 文件的原始图像（左）和检测到的人脸（右）。

![](img/0af3630b4fb74ae50fd5239700832216_336_0.png)

**图 6.12：** 来自 oldwoman.jpeg 文件的原始图像（左）和检测到的人脸（右）

图 6.13 显示了用于验证是否为同一个人的两张图像 face11a.jpeg 和 face11b.jpeg。

![](img/0af3630b4fb74ae50fd5239700832216_336_1.png)

**图 6.13：** 用于同一个人验证的两张图像 face11a.jpeg 和 face11b.jpeg

以下是相应的文本输出，确认 face11a.jpeg 和 face11b.jpeg 图像是同一个人。

```
是否验证通过:  True
```

图 6.14 显示了 face10.jpeg，这是用于年龄、性别、种族和情绪检测的输入文件。

以下是相应的文本输出，显示了来自 face10.jpeg 文件的年龄、性别、种族和情绪信息：

```
要执行的操作:  ['emotion', 'age', 'gender', 'race']

查找操作:  0%|          | 0/4 [00:00<?, ?it/s]
操作: emotion:  0%|          | 0/4 [00:00<?, ?it/s]
操作: emotion: 25%|##5 | 1/4 [00:00<00:00, 3.34it/s]
操作: age: 25%|##5 | 1/4 [00:00<00:00, 3.34it/s]
操作: age: 50%|##### | 2/4 [00:01<00:00, 2.09it/s]
操作: gender: 50%|##### | 2/4 [00:01<00:00, 2.09it/s]
操作: gender: 75%|#######5 | 3/4 [00:02<00:00, 1.72it/s]
操作: race: 75%|#######5 | 3/4 [00:02<00:00, 1.72it/s]
操作: race: 100%|##########| 4/4 [00:02<00:00, 1.51it/s]
操作: race: 100%|##########| 4/4 [00:02<00:00, 1.39it/s]
年龄: 29
性别: 女
情绪: 开心
种族: 亚洲人
```

![](img/0af3630b4fb74ae50fd5239700832216_337_0.png)

**图 6.14：** 用于年龄、性别、种族和情绪检测的 `face10.jpeg` 文件

## 练习 6.13

修改前面的 Python 程序，尝试使用不同的照片进行人脸检测、人脸识别以及年龄、性别、种族和情绪检测。评论结果。

你也可以将此程序与网络摄像头一起使用。它将从网络摄像头读取图像；分析图像以获取年龄、性别、种族和情绪信息；然后等待五秒钟并重新开始。只需一行代码！参见示例 6.15a 和图 6.15。

## 示例 6.15A DEEPFACESTREAM.PY 程序

```python
# https://github.com/serengil/deepface
# pip install deepface
# 示例 6.15a 使用 DeepFace 进行在线人脸分析

from deepface import DeepFace
DeepFace.stream(".")
```

![](img/0af3630b4fb74ae50fd5239700832216_338_0.png)

关于 DeepFace 库的更多详情，请参阅以下内容：
https://github.com/serengil/deepface

## 6.4.2 TCS-HumAIn-2019

以下仓库是年龄、性别、情绪和种族检测的一个有趣示例。它是 TCS-HumAIn-2019 竞赛的参赛作品，该竞赛由塔塔咨询服务公司（TCS）（https://www.tcs.com/）组织。

要使用该代码，只需将整个仓库作为压缩文件下载，如图 6.16 所示。默认情况下，压缩文件名为 `TCS-HumAIn-2019-Age-Emotions-Ethnicity-Gender-Predictions-Using-Computer-Vision-master.zip`。只需将文件解压到一个文件夹中；然后从终端软件（如 Windows 命令提示符）进入该文件夹并运行以下 Python 程序：

```bash
python data_preprocessing_and_model_training.py
```

![](img/0af3630b4fb74ae50fd5239700832216_339_0.png)

**图 6.16：** TCS-HumAIn-2019-Age-Emotions-Ethnicity-Gender-Predictions-Using-Computer-Vision GitHub 网站
（来源：https://github.com/akash18tripathi/TCS-HumAIn-2019-Age-Emotions-Ethnicity-Gender-Predictions-Using-Computer-Vision）

该程序将首先根据 `Face_Recognition.json` 文件下载一系列不同年龄、性别、情绪和种族的训练人脸图像，然后使用四个不同的深度学习模型对数据进行训练。人脸图像被调整为 70×70 像素大小。最后，保存训练好的模型。还有一个相同代码的 Jupyter notebook 版本，名为 `data_preprocessing_and_model_training.ipynb`。

训练完成后，你可以运行以下程序来进行年龄、性别、情绪和种族预测：

```bash
python get_predictions.py
```

然而，代码中有两个拼写错误，它们将人脸大小设置为 25×25，在第 78 行：

```python
image = img.load_img('face.jpg',target_size=(25,25))
```

以及在第 82 行：

```python
image = image.reshape(1,25,25,3)
```

你需要在这两处将 25 改为 70。该程序将通过 Flask 库在网页上运行预测，你可以在其中上传图像，它会给你结果。因此，你需要先安装 Flask 库，如下所示，并且它在 TensorFlow 版本 1 上运行：

```bash
pip install flask
```

示例 6.15b 是 `get_predictions.py` 程序的修订版本，它作为普通 Python 程序运行，并且可以同时适用于 TensorFlow 版本 1 和版本 2。

## 示例 6.15B GET_PREDICTIONS0.PY 程序

```python
#示例 6.15b
#修改自：
#https://github.com/akash18tripathi/TCS-HumAIn-2019-Age-Emotions-
#Ethnicity-Gender-Predictions-Using-Computer-Vision/blob/master/get_
#predictions.py

from tensorflow.keras.models import load_model
from PIL import Image
import numpy as np
import cv2
import tensorflow as tf
from tensorflow.keras.models import load_model
from tensorflow.keras.preprocessing import image as img
import cv2
import matplotlib.pyplot as plt

age_dict={
    0:'below_20',
    1:'20-30',
    2:'30-40',
    3:'40-50',
    4:'above_50'
}

gender_dict = {
    0:'Male',
    1:'Female'
}
ethnicity_dict={
    0:'arab',
    1:'asian',
    2:'black',
    3:'hispanic',
    4:'indian',
    5:'white'
}
emotion_dict={
    0:'angry',
    1:'happy',
    2:'neutral',
    3:'sad'
}

def predict(file):
    #image = img.load_img(file)
    #image = np.array(image,dtype='uint8')
    image = cv2.imread(file)

    gray = cv2.cvtColor(image,cv2.COLOR_BGR2GRAY)
    faces = face_cascade.detectMultiScale(gray,1.3,10)
    for (x,y,w,h) in faces:
        cv2.rectangle(image,(x,y),(x+w,y+h),(0,255,0),2)
        roi_color = image[y:y+h,x:x+w]
        roi_color = cv2.resize(roi_color, (70,70), interpolation = cv2.INTER_AREA)
        face = np.array(roi_color,dtype='uint8')
        face = face/255
        face = face.reshape(1,70,70,3)
        #预测
        g_pred = gender_pred(face)
        e_pred = ethnicity_pred(face)
        a_pred = age_pred(face)
        emo_pred = emotions_pred(face)
        cv2.putText(image,"Age:"+str(a_pred),(x,y+h+20),cv2.FONT_HERSHEY_SIMPLEX,0.8,(0,255,0),1,cv2.LINE_AA)
        cv2.putText(image,"Gender: "+str(g_pred),(x,y+h+40),cv2.FONT_HERSHEY_SIMPLEX,0.8,(0,255,0),1,cv2.LINE_AA)
        cv2.putText(image,"Emotion: "+str(emo_pred),(x,y+h+60),cv2.FONT_HERSHEY_SIMPLEX,0.8,(0,255,0),1,cv2.LINE_AA)
        cv2.putText(image,"Ethnicity: "+str(e_pred),(x,y+h+80),cv2.FONT_HERSHEY_SIMPLEX,0.8,(0,255,0),1,cv2.LINE_AA)
    cv2.imwrite('output.jpg',image)
    cv2.imshow('output',image)

def gender_pred(image):
    gen = gender_model.predict(image).argmax()
    return gender_dict[gen]

def emotions_pred(image):
    emotion = emotions_model.predict(image).argmax()
    return emotion_dict[emotion]

def ethnicity_pred(image):
    eth = ethnicity_model.predict(image).argmax()
    return ethnicity_dict[eth]

def age_pred(image):
    age = age_model.predict(image).argmax()
    return age_dict[age]

ethnicity_model = load_model('ethnicity_model.h5')
gender_model = load_model('gender_model.h5')
age_model = load_model('age_model.h5')
emotions_model = load_model('emotions_model.h5')
face_cascade = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')

file = 'image2.jpeg'
predict(file)
```

**图 6.17** 展示了上述程序的输出，它预测了年龄、性别、种族和情绪。如你所见，它相当准确。

![](img/0af3630b4fb74ae50fd5239700832216_342_0.png)

**图 6.17：** `get_predictions0.py` 程序的输出

**练习 6.14**

修改前面的 Python 程序，并尝试使用不同的照片进行年龄、性别、种族和情绪检测。评论结果。

## 6.5 人脸交换

人脸交换是一个有争议但流行的 AI 应用程序，它允许你在照片和视频中交换人脸。已经有许多应用程序实现了人脸交换，例如 Snapchat、B612、Cupace、Microsoft 的 Face Swap、Face App、Face Swap、MSQRD、Face Swap Booth、MixBooth 等。Face Swap Live 应用程序甚至可以让你在实时视频中实时交换人脸。实现这一点最简单的方法是使用 Face_Recognition 和 OpenCV 库。

### 6.5.1 Face_Recognition 和 OpenCV

示例 6.16 展示了一个人脸交换示例，它修改自 https://github.com/spmallick/learnopencv/blob/master/FaceSwap/faceSwap.py。它基本上从两个图像文件 `face0.jpeg` 和 `face1.jpeg` 加载图像，并使用 Face_Recognition 库检测和定位人脸；这包括查找人脸特征点。然后，它遮罩 `face0.jpeg` 文件中的人脸，并将其混合到 `face1.jpeg` 文件的人脸位置中。

**示例 6.16 FACESWAP.PY 程序**

```python
#示例 6.16 使用 OpenCV 和 Face_Recognition 进行人脸交换
#修改自：
#https://github.com/spmallick/learnopencv/blob/master/FaceSwap/
#faceSwap.py
import sys
import numpy as np
import cv2
import face_recognition

# 从文本文件读取点
def readPoints(path) :
    # 创建一个点数组。
    points = [];

    image = cv2.imread(path)

    rgb_frame = image[:, :, ::-1]
    face_landmarks_list = face_recognition.face_landmarks(rgb_frame)
    for face_landmarks in face_landmarks_list:
        for facial_feature in face_landmarks.keys():
            #print( facial_feature)
            a = face_landmarks[facial_feature]
            for index, item in enumerate(a):
                if index == len(a) -1:
                    break
                cv2.line(image, item, a[index + 1], [0, 255, 0], 2)
            for pt in face_landmarks[facial_feature]:
                image = cv2.circle(image, pt, 2, (0, 0, 255), 2)
                points.append(pt)
    cv2.imshow(path, image)
    print(points)
    return points

# 应用使用 srcTri 和 dstTri 计算的仿射变换到 src，
# 并输出指定大小的图像。
def applyAffineTransform(src, srcTri, dstTri, size) :

    # 给定一对三角形，找到仿射变换。
    warpMat = cv2.getAffineTransform( np.float32(srcTri),
    np.float32(dstTri) )

    # 将刚找到的仿射变换应用于源图像
    dst = cv2.warpAffine( src, warpMat, (size[0], size[1]), None,
    flags=cv2.INTER_LINEAR, borderMode=cv2.BORDER_REFLECT_101 )

    return dst


# 检查一个点是否在矩形内
def rectContains(rect, point) :
    if point[0] < rect[0] :
        return False
    elif point[1] < rect[1] :
        return False
    elif point[0] > rect[0] + rect[2] :
        return False
    elif point[1] > rect[1] + rect[3] :
        return False
    return True


#计算德劳内三角形
def calculateDelaunayTriangles(rect, points):
    #创建细分
    subdiv = cv2.Subdiv2D(rect);

    # 将点插入细分
    for p in points:
        subdiv.insert(p)

    triangleList = subdiv.getTriangleList();

    delaunayTri = []

    pt = []

    for t in triangleList:
        pt.append((t[0], t[1]))
        pt.append((t[2], t[3]))
        pt.append((t[4], t[5]))
```

## 312 第三部分 ■ 人工智能应用

```python
pt1 = (t[0], t[1])
pt2 = (t[2], t[3])
pt3 = (t[4], t[5])

if rectContains(rect, pt1) and rectContains(rect, pt2) and rectContains(rect, pt3):
    ind = []
    # 通过坐标获取人脸关键点（来自68点人脸检测器）
    for j in range(0, 3):
        for k in range(0, len(points)):
            if(abs(pt[j][0] - points[k][0]) < 1.0 and abs(pt[j][1] - points[k][1]) < 1.0):
                ind.append(k)
    # 三个点构成一个三角形。三角形数组对应FaceMorph中的tri.txt文件
    if len(ind) == 3:
        delaunayTri.append((ind[0], ind[1], ind[2]))

pt = []

return delaunayTri

# 将img1和img2中的三角形区域进行变形并进行alpha混合，输出到img
def warpTriangle(img1, img2, t1, t2) :

    # 找到每个三角形的边界矩形
    r1 = cv2.boundingRect(np.float32([t1]))
    r2 = cv2.boundingRect(np.float32([t2]))

    # 将点偏移到各自矩形的左上角
    t1Rect = []
    t2Rect = []
    t2RectInt = []

    for i in range(0, 3):
        t1Rect.append(((t1[i][0] - r1[0]),(t1[i][1] - r1[1])))
        t2Rect.append(((t2[i][0] - r2[0]),(t2[i][1] - r2[1])))
        t2RectInt.append(((t2[i][0] - r2[0]),(t2[i][1] - r2[1])))

    # 通过填充三角形获取掩码
    mask = np.zeros((r2[3], r2[2], 3), dtype = np.float32)
    cv2.fillConvexPoly(mask, np.int32(t2RectInt), (1.0, 1.0, 1.0), 16, 0);

    # 对小矩形块应用warpImage
    img1Rect = img1[r1[1]:r1[1] + r1[3], r1[0]:r1[0] + r1[2]]
    #img2Rect = np.zeros((r2[3], r2[2]), dtype = img1Rect.dtype)

    size = (r2[2], r2[3])

    img2Rect = applyAffineTransform(img1Rect, t1Rect, t2Rect, size)

    img2Rect = img2Rect * mask

    # 将矩形块的三角形区域复制到输出图像
    img2[r2[1]:r2[1]+r2[3], r2[0]:r2[0]+r2[2]] = img2[r2[1]:r2[1]+r2[3], r2[0]:r2[0]+r2[2]] * ( (1.0, 1.0, 1.0) - mask )

    img2[r2[1]:r2[1]+r2[3], r2[0]:r2[0]+r2[2]] = img2[r2[1]:r2[1]+r2[3], r2[0]:r2[0]+r2[2]] + img2Rect

if __name__ == '__main__' :

    # 确保OpenCV版本为3.0或更高
    (major_ver, minor_ver, subminor_ver) = (cv2.__version__).split('.')

    if int(major_ver) < 3 :
        print >>sys.stderr, 'ERROR: Script needs OpenCV 3.0 or higher'
        sys.exit(1)

    # 读取图像
    filename1 = 'face1.jpeg'
    filename2 = 'face2.jpeg'

    img1 = cv2.imread(filename1);
    img2 = cv2.imread(filename2);
    img1Warped = np.copy(img2);

    # 读取对应点数组
    points1 = readPoints(filename1 )
    points2 = readPoints(filename2 )

    # 寻找凸包
    hull1 = []
    hull2 = []

    hullIndex = cv2.convexHull(np.array(points2), returnPoints = False)

    for i in range(0, len(hullIndex)):
        hull1.append(points1[int(hullIndex[i])])
        hull2.append(points2[int(hullIndex[i])])

    # 为凸包点寻找德劳内三角剖分
    sizeImg2 = img2.shape
    rect = (0, 0, sizeImg2[1], sizeImg2[0])

    dt = calculateDelaunayTriangles(rect, hull2)

    if len(dt) == 0:
        quit()

    # 对德劳内三角形应用仿射变换
    for i in range(0, len(dt)):
        t1 = []
        t2 = []

        #获取img1, img2中对应三角形的点
        for j in range(0, 3):
            t1.append(hull1[dt[i][j]])
            t2.append(hull2[dt[i][j]])

        warpTriangle(img1, img1Warped, t1, t2)

    # 计算掩码
    hull8U = []
    for i in range(0, len(hull2)):
        hull8U.append((hull2[i][0], hull2[i][1]))

    mask = np.zeros(img2.shape, dtype = img2.dtype)

    cv2.fillConvexPoly(mask, np.int32(hull8U), (255, 255, 255))

    r = cv2.boundingRect(np.float32([hull2]))

    center = ((r[0]+int(r[2]/2), r[1]+int(r[3]/2)))

    # 无缝克隆。
    output = cv2.seamlessClone(np.uint8(img1Warped), img2, mask, center,
    cv2.NORMAL_CLONE)

    cv2.imshow("Face Swapped", output)
    cv2.waitKey(0)

    cv2.destroyAllWindows()
```

该程序输出两张图像的72个人脸关键点。

```
[(162, 194), (163, 216), (166, 239), (171, 261), (178, 282), (191, 300),
(206, 316), (223, 330), (243, 334), (263, 331), (282, 319), (298, 305),
(311, 290), (320, 271), (324, 250), (328, 228), (329, 206), (175, 171),
(189, 165), (204, 166), (218, 170), (231, 178), (266, 179), (279, 174),
(294, 173), (308, 174), (319, 181), (248, 199), (247, 216), (247, 234),
(247, 251), (231, 258), (238, 262), (246, 265), (254, 263), (261, 259),
(192, 195), (202, 190), (215, 191), (225, 202), (213, 203), (200, 202),
(270, 204), (280, 195), (293, 195), (303, 202), (294, 207), (281, 207),
(215, 286), (227, 281), (237, 278), (246, 281), (254, 279), (264, 282),
(276, 287), (270, 288), (254, 287), (245, 288), (237, 287), (221, 287),
(276, 287), (265, 298), (254, 302), (245, 302), (236, 301), (226, 296),
(215, 286), (221, 287), (237, 288), (245, 289), (254, 289), (270, 288)]
[(127, 306), (131, 330), (136, 354), (144, 378), (155, 399), (172, 417),
(192, 433), (216, 445), (243, 444), (270, 434), (291, 416), (310, 393),
(322, 369), (327, 341), (325, 312), (321, 285), (315, 258), (131, 286),
(137, 271), (153, 266), (170, 266), (187, 270), (223, 262), (239, 251),
(256, 244), (274, 243), (290, 248), (208, 282), (211, 300), (214, 318),
(218, 336), (202, 351), (212, 352), (223, 352), (233, 347), (243, 342),
(152, 298), (161, 289), (174, 287), (186, 291), (176, 297), (163, 300),
(237, 279), (247, 269), (260, 267), (270, 270), (263, 276), (251, 279),
(193, 387), (206, 379), (218, 374), (228, 374), (239, 369), (255, 368),
(270, 366), (265, 369), (241, 376), (229, 380), (220, 381), (198, 387),
(270, 366), (259, 379), (246, 389), (234, 393), (223, 395), (210, 395),
(193, 387), (198, 387), (221, 381), (231, 379), (242, 375), (265, 369)]
```

图6.18显示了来自`face0.jpeg`文件的第一张输入人脸图像。图6.19显示了来自`face1.jpeg`文件的第二张输入人脸图像。图6.20是输出图像，显示了`face1.jpeg`文件图像，其人脸已与`face0.jpeg`的人脸进行了交换。人脸交换的结果令人印象深刻；它甚至相应地重新对齐了交换后的人脸。

## 练习 6.15

修改前面的Python程序，尝试使用不同的照片进行人脸交换。评论结果。

## 6.5.2 Simple_Faceswap

这是另一个有趣的人脸交换Python仓库（https://github.com/Jacen789/simple_faceswap），它使用Dlib获取68个人脸关键点，并使用OpenCV对来自网络摄像头的实时视频图像执行人脸交换。示例6.17是该程序的修订版本。

316 第三部分 ■ 人工智能应用

![](img/0af3630b4fb74ae50fd5239700832216_349_0.png)

**图6.18：** 来自face0.jpeg文件的第一张人脸图像

![](img/0af3630b4fb74ae50fd5239700832216_349_1.png)

**图6.19：** 来自face1.jpeg文件的第二张人脸图像

![](img/0af3630b4fb74ae50fd5239700832216_350_0.png)

**图6.20：** face1.jpeg文件图像，其人脸已与face0.jpeg的人脸交换

示例6.17是主程序FaceSwap2.py。它使用一个名为face1.jpeg的文件作为人脸模板，检测网络摄像头图像中的人脸，并将网络摄像头人脸与模板人脸进行交换。

### 示例 6.17  FACESWAP2.PY 程序

```python
#示例 6.17 使用dlib和OpenCV进行人脸交换
#修改自：
#https://raw.githubusercontent.com/Jacen789/simple_faceswap/master/faceswap.py

#pip install opencv-python, dlib
#下载dlib人脸关键点检测模型：shape_predictor_68_face_landmarks.dat.bz2
#并解压
#http://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2

import os
import cv2
import dlib
import numpy as np
from FaceSwap_Utils import * # 参见示例 6.17b

here = os.path.dirname(os.path.abspath(__file__))

models_folder_path = os.path.join(here)
faces_folder_path = os.path.join(here)
predictor_path = os.path.join(models_folder_path, 'shape_predictor_68_face_landmarks.dat')
image_face_path = os.path.join(faces_folder_path, 'face1.jpeg')

detector = dlib.get_frontal_face_detector()
predictor = dlib.shape_predictor(predictor_path)


def main():
    im1 = cv2.imread(image_face_path)
    im1 = cv2.resize(im1, (600, im1.shape[0] * 600 // im1.shape[1]))
    landmarks1 = get_face_landmarks(im1, detector, predictor)  # 68_face_landmarks
    if landmarks1 is None:
        print('{}:Face not detected'.format(image_face_path))
        exit(1)
    im1_size = get_image_size(im1)
    im1_mask = get_face_mask(im1_size, landmarks1)

    cam = cv2.VideoCapture(0)
    while True:
        ret_val, im2 = cam.read()  # camera_image
        landmarks2 = get_face_landmarks(im2, detector, predictor)  # 68_face_landmarks
        if landmarks2 is not None:
            im2_size = get_image_size(im2)
            im2_mask = get_face_mask(im2_size, landmarks2)

            affine_im1 = get_affine_image(im1, im2, landmarks1, landmarks2)
            affine_im1_mask = get_affine_image(im1_mask, im2, landmarks1, landmarks2)

            union_mask = get_mask_union(im2_mask, affine_im1_mask)

            affine_im1 = skin_color_adjustment(affine_im1, im2, mask=union_mask)
            point = get_mask_center_point(affine_im1_mask)
            seamless_im = cv2.seamlessClone(affine_im1, im2, mask=union_mask, p=point, flags=cv2.NORMAL_CLONE)
            cv2.imshow('seamless_im', seamless_im)
        else:
            cv2.imshow('seamless_im', im2)
        if cv2.waitKey(1) == 27:
```

break
cv2.destroyAllWindows()

if __name__ == '__main__':
    main()

示例 6.17 使用了 FaceSwap_Utils 包，如示例 6.17a 所示。

## 示例 6.17A：FACESWAP_UTILS.PY 程序

```python
#示例 6.17a 用于示例 6.17 的 FaceSwap_Utils
#修改自：
#https://raw.githubusercontent.com/Jacen789/simple_faceswap/master/faceswap.py

import os
import cv2
import dlib
import numpy as np

def get_image_size(image):
    """
    :param image: image
    :return: (height,width)
    """
    image_size = (image.shape[0], image.shape[1])
    return image_size

def get_face_landmarks(image, face_detector, shape_predictor):
    """
    Get face landmark, 68 key points
    :param image: image
    :param face_detector: dlib.get_frontal_face_detector
    :param shape_predictor: dlib.shape_predictor
    :return: np.array([[],[]]), 68 key points
    """
    dets = face_detector(image, 1)
    num_faces = len(dets)
    if num_faces == 0:
        print("Sorry, there were no faces found.")
        return None
    shape = shape_predictor(image, dets[0])
    face_landmarks = np.array([[p.x, p.y] for p in shape.parts()])
    return face_landmarks

def get_face_mask(image_size, face_landmarks):
    """
    Get Face Mask
    :param image_size: Image Size
    :param face_landmarks: 68 key points
    :return: image_mask, Face Mask
    """
    mask = np.zeros(image_size, dtype=np.uint8)
    points = np.concatenate([face_landmarks[0:16],
                             face_landmarks[26:17:-1]])
    cv2.fillPoly(img=mask, pts=[points], color=255)

    # mask = np.zeros(image_size, dtype=np.uint8)
    # points = cv2.convexHull(face_landmarks)  # 凸包
    # cv2.fillConvexPoly(mask, points, color=255)
    return mask

def get_affine_image(image1, image2, face_landmarks1,
                     face_landmarks2):
    """
    Get Affine Image
    :param image1: Image 1
    :param image2: Image 2
    :param face_landmarks1: Image 1 face landmarks
    :param face_landmarks2: Image 2 face landmarks
    :return: The Affine Image 1
    """
    three_points_index = [18, 8, 25]
    M = cv2.getAffineTransform(face_landmarks1[three_points_index].astype(np.float32),
                               face_landmarks2[three_points_index].astype(np.float32))
    dsize = (image2.shape[1], image2.shape[0])
    affine_image = cv2.warpAffine(image1, M, dsize)
    return affine_image.astype(np.uint8)

def get_mask_center_point(image_mask):
    """
    Get Mask Center Point
    :param image_mask: Image mask
    :return: center point
    """
    image_mask_index = np.argwhere(image_mask > 0)
    miny, minx = np.min(image_mask_index, axis=0)
    maxy, maxx = np.max(image_mask_index, axis=0)
    center_point = ((maxx + minx) // 2, (maxy + miny) // 2)
    return center_point

def get_mask_union(mask1, mask2):
    """
    Get Mask Union
    :param mask1: mask_image, Mask 1
    :param mask2: mask_image, Mask 2
    :return: The union of two masks
    """
    mask = np.min([mask1, mask2], axis=0)
    mask = ((cv2.blur(mask, (5, 5)) == 255) * 255).astype(np.uint8)
    mask = cv2.blur(mask, (3, 3)).astype(np.uint8)
    return mask

def skin_color_adjustment(im1, im2, mask=None):
    """
    Skin Color Adjustment
    :param im1: Image 1
    :param im2: Image 2
    :param mask: Face mask.
    :return: Adjusted Image 1
    """
    if mask is None:
        im1_ksize = 55
        im2_ksize = 55
        im1_factor = cv2.GaussianBlur(im1, (im1_ksize, im1_ksize), 0).astype(np.float)
        im2_factor = cv2.GaussianBlur(im2, (im2_ksize, im2_ksize), 0).astype(np.float)
    else:
        im1_face_image = cv2.bitwise_and(im1, im1, mask=mask)
        im2_face_image = cv2.bitwise_and(im2, im2, mask=mask)
        im1_factor = np.mean(im1_face_image, axis=(0, 1))
        im2_factor = np.mean(im2_face_image, axis=(0, 1))

    im1 = np.clip((im1.astype(np.float) * im2_factor / np.clip(im1_factor, 1e-6, None)), 0, 255).astype(np.uint8)
    return im1
```

图 6.21 展示了示例 6.17 的网络摄像头输出，显示网络摄像头中的人脸已被替换。

## 练习 6.16

修改前面的 Python 程序，为换脸选择一个不同的文件模板。评论结果。

![图 6.21：示例 6.17 的网络摄像头输出，显示人脸已被替换](img/0af3630b4fb74ae50fd5239700832216_355_0.png)

### 6.5.3 DeepFaceLab

在计算机科学中，*深度伪造* 指的是使用深度学习神经网络生成虚假图像。这通常通过使用大量两个人的面部图像来训练深度学习神经网络模型，以学习特征并交换面部来实现。深度伪造极具争议性，因其在色情内容、名人照片/视频、虚假新闻、恶作剧等方面的使用而引起了广泛关注。

DeepFaceLab 声称是创建深度伪造的领先软件。使用 DeepFaceLab，你可以替换面部或头部、使面部年轻化，甚至可以操纵某人的嘴唇。它甚至在 2020 年制作了一个逼真的伪造女王演讲，并在英国第四频道播出。详情请参见以下链接。

```
https://github.com/iperov/DeepFaceLab
```

有关 DeepFaceLab 的更多详细信息，请参见以下内容：

```
https://arxiv.org/abs/2005.05535
```

以下是其他 Python 换脸仓库：

```
https://awesomeopensource.com/project/deepfakes/faceswap
https://faceswap.dev/
https://github.com/topics/faceswap
```

### 6.6 人脸检测 Web 应用

使用 Streamlit 库 (https://docs.streamlit.io/en/stable/)，你可以开发一个基于 Web 的人脸检测应用。

示例 6.18 展示了如何创建一个执行人脸检测的 Web 应用。它首先允许用户上传图像文件，然后通过点击“检测人脸”按钮执行人脸检测。

## 示例 6.18：STREAMLITFACE.PY 程序

```python
#示例 6.18 使用 Streamlit 的人脸检测 Web 应用
#pip install --upgrade protobuf
#pip install streamlit

import streamlit as st
import cv2
from PIL import Image
import numpy as np

face_cascade = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')

def detect_faces(our_image):
    new_img = np.array(our_image.convert('RGB'))
    img = cv2.cvtColor(new_img,1)
    gray = cv2.cvtColor(new_img, cv2.COLOR_BGR2GRAY)
    # Detect faces
    faces = face_cascade.detectMultiScale(gray, 1.1, 4)
    # Draw rectangle around the faces
    for (x, y, w, h) in faces:
        cv2.rectangle(img, (x, y), (x+w, y+h), (255, 0, 0), 2)
    return img,faces

def main():
    st.title("Face Detection")
    st.text("Built with Streamlit and OpenCV")

    image_file = st.file_uploader("Upload Image",type=['jpg','jpeg','png','gif'])

    if image_file is not None:
        our_image = Image.open(image_file)
        st.text("Original Image")
        st.image(our_image)

    if st.button("Detect Faces"):
        result_img,result_faces = detect_faces(our_image)
        st.image(result_img)
        st.success("Found {} faces".format(len(result_faces)))

if __name__ == '__main__':
    main()
```

要运行它，只需在命令提示符窗口中输入以下命令：

```
streamlit run StreamlitFace.py
```

图 6.22 展示了输出结果。

# 第 324 页 第三部分 ■ AI 应用

![图 6.22：`StreamlitFace.py` 程序的输出，显示文件的原始图像（上）和图像中检测到的人脸（下）](img/0af3630b4fb74ae50fd5239700832216_357_0.png)

![图 6.22：`StreamlitFace.py` 程序的输出，显示文件的原始图像（上）和图像中检测到的人脸（下）](img/0af3630b4fb74ae50fd5239700832216_357_1.png)

## 练习 6.17

修改前面的 Python 程序，添加另一个“保存人脸”按钮，点击后将检测到人脸的图像保存到文件中。

示例 6.19 是示例 6.18 的基于网络摄像头的版本。它还有三个滑块，允许用户调整 `scaleFactor`、`minNeighbours` 和 `minSize` 参数。这些参数会影响人脸检测的结果和准确性。此示例允许你使用网络摄像头文件或视频文件。你可以注释和取消注释相应的行，`return cv2.VideoCapture(0)` 和 `return cv2.VideoCapture('Roller Coaster.mp4')`。这里的 `Roller Coaster.mp4` 是一个你可以从此处下载的视频片段：

https://www.pexels.com/video/roller-coaster-852415/

## 示例 6.19：STREAMLITWEBFACE.PY 程序

```python
#示例 6.19 网络摄像头中的人脸检测 - 使用 Streamlit 的 Web 应用
#pip install --upgrade protobuf
#pip install streamlit

import streamlit as st
import cv2

cascade_classifier = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')

@st.cache(allow_output_mutation=True)
def get_cap():
    #from webcam
#    return cv2.VideoCapture(0)
    #from a video file
    return cv2.VideoCapture('Roller Coaster.mp4')

cap = get_cap()

frameST = st.empty()
st.title("Face Detection")
st.text("Built with Streamlit and OpenCV")

scale=st.sidebar.slider('Scale Factor:', 1.0, 2.0, 1.3)
mn=st.sidebar.slider('minNeighbors:', 5, 20, 5)
mSize=st.sidebar.slider('minSize:', 10, 200, 30)

while True:
    ret, frame = cap.read()
    # Stop the program if reached end of video
```

## 练习 6.18

修改前面的 Python 程序，添加另一个“保存人脸”按钮，点击该按钮时，会将网络摄像头图像保存到文件中。

示例 6.20 是一个基于网络摄像头的美颜网页应用。它还包含滑块，允许用户调整来自网络摄像头的实时视频流的不同参数。

## 示例 6.20 StreamlitWebcamBeauty 程序

```python
#Example 6.20 Webcam Beautify web app with Streamlit
#pip install --upgrade protobuf
#pip install streamlit

from PIL import Image
from PIL import ImageEnhance
import streamlit as st
import cv2
import numpy as np
import pandas as pd

@st.cache(allow_output_mutation=True)
def get_cap():
    return cv2.VideoCapture(0)

brightness = 1.5
contrast = 0.2
color=1.9
sharpness=0.1
whiteness = 1

cap = get_cap()

frameST = st.empty()
st.subheader("Webcam Beauty App")
st.sidebar.markdown("# Brightness Contrast ")
brightness = st.sidebar.slider("Brightness", 0, 255, 0, 1)
contrast = st.sidebar.slider("Contrast", 0, 255, 0, 1)
smothness = st.sidebar.slider("Smothness", 0.0, 5.0, 1.0, 0.1)

st.sidebar.markdown("# Alpha * frame + Beta")
alpha = st.sidebar.slider("Alpha", 0.0, 5.0, 2.0, 0.1)
beta = st.sidebar.slider("Beta", 0, 100, 10, 1)

def apply_brightness_contrast(input_img, brightness = 0, contrast = 0):
    if brightness != 0:
        if brightness > 0:
            shadow = brightness
            highlight = 255
        else:
            shadow = 0
            highlight = 255 + brightness
        alpha_b = (highlight - shadow)/255
        gamma_b = shadow

        buf = cv2.addWeighted(input_img, alpha_b, input_img, 0, gamma_b)
    else:
        buf = input_img.copy()

    if contrast != 0:
        f = 131*(contrast + 127)/(127*(131-contrast))
        alpha_c = f
        gamma_c = 127*(1-f)

        buf = cv2.addWeighted(buf, alpha_c, buf, 0, gamma_c)

    return buf

while True:
    ret, frame = cap.read()
    # Stop the program if reached end of video
    if not ret:
        cv2.waitKey(3000)
        # Release device
        cap.release()
        break

    #Alpha and Beta ==========================================================
    frame2 = np.uint8(np.clip((alpha * frame + beta), 0, 255))

    #Ajust the Smoothness of the Image========================================
    level = int(smothness*10)
    frame2 = cv2.bilateralFilter(frame2, level, 75, 75)

    #Adjust the brightness and contrast ======================================
    frame2 = apply_brightness_contrast(frame2, brightness , contrast )

    #concatanate image Vertically ============================================
    result=np.concatenate((frame,frame2),axis=0)

    frameST.image(result, channels="BGR")
```

要运行它，只需在命令提示符窗口中输入以下命令：

```
streamlit run StreamlitWebcamBeauty.py
```

图 6.24 显示了前面程序的输出；右侧是用于调整不同参数的滑块。

![](img/0af3630b4fb74ae50fd5239700832216_362_0.png)

示例 6.21 是一个照片铅笔素描程序。

## 示例 6.21 PencilSketch Webapp.py 程序

```python
#Example 6.21 Pencil Sketch web app with Streamlit
import streamlit as st
import numpy as np
from PIL import Image
import cv2

def pencilSketch(inp_img):
    img_gray = cv2.cvtColor(inp_img, cv2.COLOR_BGR2GRAY)
    img_invert = cv2.bitwise_not(img_gray)
    img_smoothing = cv2.GaussianBlur(img_invert, (21, 21),sigmaX=0, sigmaY=0)
    final_img = cv2.divide(img_gray, 255 - img_smoothing, scale=256)
    return(final_img)

st.title("Photo Pencil Sketch")
st.write("Convert your photos to pencil sketches")

file_image = st.sidebar.file_uploader("Upload your Photos",
    type=['jpeg','jpg','png','gif'])

if file_image is None:
    st.write("No image file!")

else:
    input = Image.open(file_image)
    final_sketch = pencilSketch(np.array(input))
    st.write("Original Photo")
    st.image(input, use_column_width=True)
    st.write("Pencil Sketch")
    st.image(final_sketch, use_column_width=True)
    if st.button("Download"):
        im_pil = Image.fromarray(final_sketch)
        im_pil.save('output.jpg')
        st.write('Download completed')
```

要运行它，只需在命令提示符窗口中输入以下命令：

```
streamlit run pencilsketch_webapp.py
```

图 6.25 显示了前面程序的输出，它展示了一张照片图像令人印象深刻的铅笔素描效果。

![](img/0af3630b4fb74ae50fd5239700832216_363_0.png)

**图 6.25：** `pencilsketch_webapp.py` 程序的输出

## 练习 6.19

修改前面的 Python 程序，添加滑块以调整 `cv2.GaussianBlur(img_invert, (21, 21),sigmaX=0, sigmaY=0)` 函数中的参数。评论结果。

**TensorFlow.js Facemesh** TensorFlow.js 是 Google 通过使用 JavaScript 将 Python 代码部署到网页应用的解决方案。以下是 TensorFlow.js Facemesh 仓库的 GitHub 网站，其中包含一个令人印象深刻的 Facemesh 示例。

```
https://github.com/tensorflow/tfjs-models/tree/master/face-landmarks-detection
```

它还有一个在线演示网站 (https://storage.googleapis.com/tfjs-models/demos/face-landmarks-detection/index.html)，如图 6.26 所示，你可以使用自己的网络摄像头生成人脸网格。

![](img/0af3630b4fb74ae50fd5239700832216_364_0.png)

(来源：https://storage.googleapis.com/tfjs-models/demos/face-landmarks-detection/index.html)

**Mediapipe** Mediapipe 是另一个令人印象深刻的库，提供了一系列深度学习功能，包括人脸检测和人脸网格生成；有关更多详细信息，请参见以下链接。

```
https://github.com/google/mediapipe
```

要使用它，你需要先安装它。

```
pip install mediapipe
```

使用 Mediapipe，你也可以检测人脸并生成人脸网格。示例 6.22 展示了一个简单的 Mediapipe 示例，用于检测文件中的人脸。

## 示例 6.22 Mediapipe Facemesh.py 程序

```python
#Example 6.22 mediapipe facemesh
#Modified based on:
#https://google.github.io/mediapipe/solutions/face_mesh.html
#pip install mediapipe

import cv2
import mediapipe as mp
mp_drawing = mp.solutions.drawing_utils
mp_face_mesh = mp.solutions.face_mesh

# For static images:
face_mesh = mp_face_mesh.FaceMesh(
    static_image_mode=True,
    max_num_faces=1,
    min_detection_confidence=0.5)
drawing_spec = mp_drawing.DrawingSpec(thickness=1, circle_radius=1)

file_list = ['emotion10.jpeg']
for idx, file in enumerate(file_list):
    image = cv2.imread(file)
    # Convert the BGR image to RGB before processing.
    results = face_mesh.process(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))

    # Print and draw face mesh landmarks on the image.
    if not results.multi_face_landmarks:
        continue
    annotated_image = image.copy()
    for face_landmarks in results.multi_face_landmarks:
        print('face_landmarks:', face_landmarks)
        mp_drawing.draw_landmarks(
            image=annotated_image,
            landmark_list=face_landmarks,
            connections=mp_face_mesh.FACEMESH_CONTOURS,
            landmark_drawing_spec=drawing_spec,
            connection_drawing_spec=drawing_spec)
```

## 练习 6.20

修改之前的 Python 程序，在 `file_list = ['emotion10.jpeg']` 处，使其包含多个文件。运行程序并评论结果。

示例 6.23 展示了一个简单的 Mediapipe 示例，用于在摄像头实时画面中检测人脸。

## 示例 6.23 MEDIAPIPE FACEMESH WEBCAM.PY 程序

```python
#Example 6.23 mediapipe facemesh from webcam feed
#Modified based on:
#https://google.github.io/mediapipe/solutions/face_mesh.html
#pip install mediapipe

import cv2
import mediapipe as mp
mp_drawing = mp.solutions.drawing_utils
mp_face_mesh = mp.solutions.face_mesh

# For webcam input:
face_mesh = mp_face_mesh.FaceMesh(
    min_detection_confidence=0.5, min_tracking_confidence=0.5)
drawing_spec = mp_drawing.DrawingSpec(thickness=1, circle_radius=1)
cap = cv2.VideoCapture(0)
#image = cv2.imread('emotion10.jpeg')

#while cap.isOpened():
while True:

    success, image = cap.read()
    if not success:
        print("Ignoring empty camera frame.")
        # If loading a video, use 'break' instead of 'continue'.
        continue

    # Flip the image horizontally for a later selfie-view display, and convert
    # the BGR image to RGB.
    image = cv2.cvtColor(cv2.flip(image, 1), cv2.COLOR_BGR2RGB)
    # To improve performance, optionally mark the image as not writeable to
    # pass by reference.
    image.flags.writeable = False
    results = face_mesh.process(image)

    # Draw the face mesh annotations on the image.
    image.flags.writeable = True
    image = cv2.cvtColor(image, cv2.COLOR_RGB2BGR)
    if results.multi_face_landmarks:
        for face_landmarks in results.multi_face_landmarks:
            mp_drawing.draw_landmarks(
                image=image,
                landmark_list=face_landmarks,
                connections=mp_face_mesh.FACEMESH_CONTOURS,
                landmark_drawing_spec=drawing_spec,
                connection_drawing_spec=drawing_spec)
    cv2.imshow('MediaPipe FaceMesh', image)
    if cv2.waitKey(5) & 0xFF == 27:
        break
face_mesh.close()
cap.release()
```

**练习 6.21**

修改之前的 Python 程序，并使用 `print()` 函数打印所有的人脸关键点及其对应位置。运行程序并评论结果。

## 6.7 如何对抗人脸识别

正如我们所解释的，人脸识别极具争议性。如果你不希望自己的脸被检测和识别，可以采取一系列措施，例如，在衣服上穿戴特定图案、佩戴特定类型的眼镜或化妆，或者留特定类型的发型。

更多详情，请查看 Survivopedia 网站上关于六种对抗人脸识别的方法。

```
https://www.survivopedia.com/6-ways-to-defeat-facial-recognition/
```

## 6.8 总结

本章涵盖了人脸检测和人脸识别。人脸检测是指在图像中检测人脸，而人脸识别——人工智能中最具争议的研究课题之一——是指识别每张人脸对应的人。人脸识别可分为四个步骤：人脸检测、人脸对齐、人脸特征提取和人脸匹配。

一种流行的人脸检测方法是使用 Haar 级联分类器，这是由 Paul Viola 和 Michael Jones 在 2001 年提出的一种有效目标检测方法。人脸检测也可以通过使用许多深度学习神经网络模型库来实现，例如 DLib 库和 Face_Recognition 库，它们不仅能检测人脸，还能识别人脸关键点，如眉毛、眼睛、鼻子、下巴和嘴巴。

人脸识别可以通过使用 Face_Recognition 库或 OpenCV（例如，使用其局部二值模式直方图识别器 LBPHFaceRecognizer）来实现。我们还展示了一个基于图形用户界面的人脸识别系统示例，你可以在其中注册、检测和识别人脸。

- 使用 DeepFace 库，你可以进行年龄、性别、种族和情绪检测。
- 使用 OpenCV 和 DLib，你可以检测两张图像中的人脸并交换人脸。
- 使用 Streamlit 库，你可以轻松地将这些程序转换为基于 Web 的应用程序。
- 使用 TensorFlow.js 和 Mediapipe 库，你可以创建人脸网格，甚至可以在 Web 浏览器中实现。

最后，请记住，也存在对抗人脸识别的方法，但由于技术的不断进步，这正变得越来越困难。

## 6.9 章节复习题

- Q6.1. 什么是人脸检测？
- Q6.2. 什么是人脸识别？人脸识别包含多少个步骤？
- Q6.3. 什么是人脸关键点？
- Q6.4. 年龄检测是如何工作的？
- Q6.5. 性别检测是如何工作的？
- Q6.6. 情绪检测是如何工作的？
- Q6.7. 什么是 DeepFace 库？
- Q6.8. 什么是人脸交换，它是如何工作的？
- Q6.9. 什么是 PySimpleGUI 库？
- Q6.10. 什么是 TensorFlow.js？它能做什么？
- Q6.11. 什么是 Mediapipe 库？你可以用它实现什么？
- Q6.12. 进行一次互联网搜索，了解更多关于如何对抗人脸识别的信息。

# 第 7 章

# 目标检测与图像分割

> “AI 不必是邪恶的才会毁灭人类——如果 AI 有一个目标，而人类恰好挡了路，它会理所当然地毁灭人类，甚至都不会去想，没有恶意。”
—埃隆·马斯克（美国企业家、工业设计师和工程师）

## 章节大纲

- 7.1 引言
- 7.2 使用预训练模型进行目标检测
- 7.3 使用自定义训练模型进行目标检测
- 7.4 目标跟踪
- 7.5 图像分割
- 7.6 背景移除
- 7.7 深度估计
- 7.8 增强现实
- 7.9 总结
- 7.10 章节复习题

## 7.1 引言

目标检测是图像分析或图像处理的另一个重要方面。与识别整幅图像内容的图像分类不同，目标检测是在图像中检测并定位不同的对象，例如，检测图像中的狗和猫，或检测图像中的骑行者、车辆和行人。

传统上，目标检测是通过检测颜色、形状和轮廓来实现的，你通常可以使用流行的 OpenCV 库来实现这一点。在好莱坞，人们长期以来在拍摄时使用绿色背景，之后可以轻松地将其替换为不同的场景。然而，这种方法仅适用于检测简单的对象。

一种更现代的方法是使用深度学习神经网络模型，它们适用于检测更复杂的对象。使用深度学习进行目标检测本质上是将整个图像划分为小区域，并对每个区域进行图像分类。

以下是一些常用于目标检测的深度学习神经网络模型：

- R-CNN：基于区域的卷积神经网络（两步法）
- YOLO：你只需看一次（一步法）
- SSD：单次检测器（一步法）

R-CNN 是一种两步法，首先识别区域，然后使用卷积神经网络（CNN）在这些区域中检测对象。YOLO 和 SSD 是一步法，它们使用一个 CNN，能够一步找到图像中的所有对象。

### R-CNN 家族

R-CNN 是一系列用于解决目标定位和识别任务的技术，包括 R-CNN、Fast R-CNN、Faster R-CNN 以及最新的 Mask R-CNN。Facebook 的 Mesh R-CNN 也是一个很酷的实现，甚至可以预测每个检测到的对象的完整 3D 形状。

R-CNN 由加州大学伯克利分校的 Ross Girshick 及其同事于 2013 年在一篇题为“用于精确目标检测和语义分割的丰富特征层次结构”的论文中提出。传统上，目标检测是通过滑动窗口完成的，即使用不同大小的滑动窗口扫描图像，试图找到窗口内是否有对象。如你所见，这个过程极其耗时。一种更高效的方法是选择性搜索，这是一种先进的算法，旨在合并相似的像素并找到图像中可能包含对象的区域。R-CNN 首先使用选择性搜索从图像中生成 2000 个区域，称为感兴趣区域（ROIs）。然后，它使用 CNN 从这些区域中提取特征，并通过使用支持向量机（SVM）分类器将特征分类为已知类别之一，来检查这些区域中是否包含任何对象。换句话说，R-CNN 将图像划分为 2000 个提议区域，并对每个区域进行图像分类。对于每个包含已知对象的区域，它会给该区域打上标签并放置一个框。在该区域周围。R-CNN在VOC-2012数据集和200类ILSVRC-2013目标检测数据集上取得了当时的最先进结果。

然而，R-CNN也非常慢。处理每张图像大约需要40到50秒，这使得它无法用于实时目标检测。

Fast R-CNN同样由Ross Girshick提出，旨在减轻R-CNN的计算负担。它不再将图像分割成2000个区域并对每个区域运行CNN，而是首先对整张图像运行CNN，生成卷积特征图，然后使用ROI池化层将所有提议区域（区域提议）重塑为固定大小，以便输入全连接网络。因此，Fast R-CNN将每张图像的检测时间从40到50秒大幅减少到约2秒。然而，每张图像2秒对于实时检测来说仍然不够快。这时，Faster R-CNN登场了。

Faster R-CNN是Fast R-CNN的改进版本。它不再使用选择性搜索来生成感兴趣区域，而是使用区域提议网络（RPN），该网络以图像特征图作为输入，生成一组目标提议，每个提议输出一个目标得分。

Mask R-CNN基本上是Faster R-CNN的扩展。它构建在Faster R-CNN之上。除了每个目标的类别标签和边界框坐标外，Mask R-CNN还会返回目标掩码。

Mesh R-CNN来自Facebook AI Research (FAIR)。Mesh R-CNN接收输入图像，预测图像中的目标实例，并推断其3D形状。Mesh R-CNN的实现基于Detectron2和PyTorch3D (https://github.com/facebookresearch/meshrcnn)。

## YOLO

YOLO最初由Joseph Redmon和Ross Girshick于2015年开发，论文标题为“You Only Look Once: Unified, Real-Time Object Detection.”。YOLO使用一个从头到尾训练的单一神经网络来预测图像中的目标及其边界框和类别标签。它首先将图像分割成不重叠的NxN网格。然后，对于每个网格单元，如果边界框的中心落在该单元内，它就预测一个边界框。它还预测类别和置信度。YOLO使用一种称为*非极大值抑制*的技术，通过返回概率最大的框并抑制附近概率非最大的框来移除重叠的框。YOLO精度较低，不擅长检测小目标，但YOLO比其他目标检测算法快几个数量级。YOLO能够以每秒45帧的速度显著处理图像，对于速度优化版本的模型，最高可达每秒155帧。YOLO有四个官方版本：v1、v2、v3和v4。

## SSD

SSD由Wei Liu及其同事于2016年开发，论文标题为“SSD: Single Shot MultiBox Detector”。与YOLO不同，SSD不将图像分割成任意大小的网格，而是利用卷积神经网络的金字塔特征层次结构来高效检测各种尺寸的目标。SSD有两个组成部分：特征提取网络和检测网络。特征提取网络通常是一个预训练的图像分类网络，用作特征提取器，例如在ImageNet上训练的ResNet。检测网络只是添加到此特征提取网络的一个或多个卷积层。检测网络的输出是目标的边界框和类别。

表7.1比较了不同的目标检测算法。

**表7.1：不同目标检测算法的比较**

| 算法 | 特点 | 每张图像预测时间 | 优缺点 |
| :--- | :--- | :--- | :--- |
| R-CNN | 使用选择性搜索从每张图像生成2000个区域，并使用CNN从每个区域提取特征。 | 40到50秒 | 精确但慢。计算时间长，并且使用三个不同的模型进行预测。不适合实时检测。 |
| Fast R-CNN | 仅对图像使用一次CNN提取特征图，并在特征图上使用选择性搜索来检测目标。 | 2.3秒 | 对于实时检测来说计算时间仍然较长。选择性搜索较慢。 |
| Faster R-CNN | 使用RPN提取特征。RPN快得多。 | 0.2秒 | 非常精确且速度合理。 |
| Mask R-CNN | 构建在Faster R-CNN之上；不仅返回目标类别、标签、边界框，还返回其掩码。 | 0.2秒 | 非常精确且带有目标掩码。 |
| YOLO | 将图像分割成网格，并使用单一神经网络预测图像中的目标 | 0.02秒 | 精度较低但非常快。 |
| SSD | 使用预训练的特征提取网络和检测网络来检测目标。 | 0.02秒 | 精度较低但非常快。 |

总之，如果你追求精确的目标检测，选择Faster R-CNN或Mask R-CNN；如果你追求快速的目标检测，选择YOLO或SSD。事实上，YOLO和SSD的变体可以达到与Faster R-CNN相当的精度；有关详细的精度比较，请参阅以下文章：
https://jonathan-hui.medium.com/object-detection-speed-and-accuracy-comparison-faster-r-cnn-r-fcn-ssd-and-yolo-5425656ae359

## 7.2 使用预训练模型进行目标检测

目标检测可以使用预训练模型或定制训练模型来完成。预训练模型是在大型目标图像数据集上训练的，例如COCO图像数据集 (https://cocodataset.org/)。

### 7.2.1 使用OpenCV进行目标检测

OpenCV是使用最广泛的目标检测工具。要使用OpenCV，首先需要安装该库。

```
pip install opencv-python
```

OpenCV可以通过使用形状、轮廓、颜色或Haar级联代码来检测目标。
示例7.1是一个简单的Python圆形检测代码。它首先从名为ball.jpeg的文件读取图像，转换为灰度图，然后使用cv2.HoughCircles()函数检测圆形。图像文件ball.jpeg再次来自http://www.pexels.com。

```
#示例7.1 圆形检测
import cv2

img = cv2.imread("ball.jpeg")
width,height,c=img.shape
print(img.shape)

gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
gray = cv2.medianBlur(gray, 5)
circles = cv2.HoughCircles(gray,cv2.HOUGH_GRADIENT,1,20,
                          param1=50,param2=30,minRadius=35,maxRadius=50)

for co, i in enumerate(circles[0, :], start=1):
    cv2.circle(img,(int(i[0]),int(i[1])),int(i[2]),(0,255,0),2)
    cv2.circle(img,(int(i[0]),int(i[1])),2,(0,0,255),3)
print("Number of circles detected:", co)
cv2.imshow('Circle Detection',img)
```

图7.1显示了输出。你可以使用`minRadius`和`maxRadius`来控制检测到的圆形数量。

![](img/0af3630b4fb74ae50fd5239700832216_375_0.png)

**图7.1：** 示例7.1程序的输出，检测到两个圆形

### 练习7.1

修改示例7.1的Python程序，尝试不同的图像，并评论检测的准确性。调整`cv2.HoughCircles()`函数的参数，看看它们如何影响结果。

示例7.2是一个简单的Python形状检测代码。它从名为`shapes1.jpeg`的文件读取图像，将其转换为灰度图，使用`cv2.medianBlur()`函数模糊图像，使用`cv2.findContours()`函数检测不同的形状，然后仅选择面积大于10的轮廓。图像文件`shapes1.jpeg`再次来自http://www.pexels.com。

### 示例7.2 OPENCV2.PY程序

```
#示例7.2 形状检测
import cv2
import numpy as np

img = cv2.imread("shapes1.jpeg")
width,height,c=img.shape
print(img.shape)

gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
gray = cv2.medianBlur(gray, 5)
ret, thresh = cv2.threshold(gray, 0, 255, cv2.THRESH_BINARY | cv2.THRESH_OTSU)
cnts, _ = cv2.findContours(thresh.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
cnts = np.array(cnts)[[cv2.contourArea(c)>10 for c in cnts]]
```

```
for c in cnts:
    area = cv2.contourArea(c)
    if area > 10:
        cv2.drawContours(img, [c], -1, (0, 255, 0), 2)
        M = cv2.moments(c)
        if M["m00"] != 0:
            cX = int((M["m10"] / M["m00"]) )
            cY = int((M["m01"] / M["m00"]) )
        # 查找斑点（检测到的轮廓）的中心
        cv2.circle(img, (cX,cY), 2, (255, 255,0), 2)
cv2.imshow("Output", img)
cv2.waitKey(0)
```

图7.2显示了输出。

![](img/0af3630b4fb74ae50fd5239700832216_376_0.png)

**图7.2：** 示例7.2程序的输出，检测到不同的形状

### 练习7.2

修改示例7.2的Python程序，尝试不同的图像，并评论检测的准确性。

示例7.2a是前面Python形状检测代码的一个不同版本。它首先从文件读取图像，转换为灰度图，然后使用`cv2.Canny()`函数查找边缘，使用`cv2.findContours()`函数检测不同的形状，并使用`cv2.drawContours()`函数绘制不同的轮廓。

### 示例7.2A OPENCV2A.PY程序

```
#示例7.2a 使用OpenCV识别和绘制轮廓
import cv2
import numpy as np

image = cv2.imread('shapes.jpeg')
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
```

edged = cv2.Canny(gray, 30, 200)
contours, hierarchy = cv2.findContours(edged,
    cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_NONE)

print("Number of Contours found = " + str(len(contours)))

# contourIdx=-1 signifies drawing all contours  3: thickness
cv2.drawContours(image=image, contours=contours, contourIdx=-1,
    color=(0, 255, 0), thickness=2, lineType=cv2.LINE_AA)
cv2.imshow('Contours', image)
cv2.waitKey(0)

## 练习 7.3

修改示例 7.2a 的 Python 程序，尝试不同的图像并评论检测的准确性。调整 `cv2.Canny()` 函数的参数，观察它们如何影响结果。

示例 7.3 是一个基于颜色的简单 Python 物体检测代码。它使用网络摄像头读取图像，使用跟踪条选择 HSV 值的范围，使用 HSV 范围生成掩码，然后使用掩码遮盖图像的背景。我们剩下的是检测到的物体。你可以使用此程序为你想要的物体选择所需的颜色范围，例如皮肤或手。

## 示例 7.3 OPENCV3.PY 程序

```python
#Example 7.3 Color Detection
import cv2
import numpy as np

def callback(x):
    pass

cap = cv2.VideoCapture(0)
cv2.namedWindow('HSV Color')

# create trackbars for HSV color
cv2.createTrackbar('H0','HSV Color',0,179,callback)
cv2.createTrackbar('H1','HSV Color',179,179,callback)

cv2.createTrackbar('S0','HSV Color',0,255,callback)
cv2.createTrackbar('S1','HSV Color',255,255,callback)

cv2.createTrackbar('V0','HSV Color',0,255,callback)
cv2.createTrackbar('V1','HSV Color',255,255,callback)

while(1):
    ret, frame = cap.read()
    h0 = cv2.getTrackbarPos('H0', 'HSV Color')
    h1 = cv2.getTrackbarPos('H1', 'HSV Color')
    s0 = cv2.getTrackbarPos('S0', 'HSV Color')
    s1 = cv2.getTrackbarPos('S1', 'HSV Color')
    v0 = cv2.getTrackbarPos('V0', 'HSV Color')
    v1 = cv2.getTrackbarPos('V1', 'HSV Color')

    hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
    cv2.imshow('HSV', hsv)
    lower = np.array([h0, s0, v0])
    higher = np.array([h1, s1, v1])
    mask = cv2.inRange(hsv, lower, higher)
    frame = cv2.bitwise_and(frame, frame, mask=mask)

    cv2.imshow('frame', frame)

    if(cv2.waitKey(1) & 0xFF == ord('q')):
        break
cv2.destroyAllWindows()
cap.release()
```

图 7.3 显示了上述程序的输出，包括掩码图像、HSV 颜色空间中的图像和 HSV 滑块。

![img/0af3630b4fb74ae50fd5239700832216_378_0.png](img/0af3630b4fb74ae50fd5239700832216_378_0.png)

**图 7.3：** 示例 7.3 程序的输出，显示了原始网络摄像头图像（左上）、掩码图像（右上）和 HSV 滑块（下方）

## 练习 7.4

修改示例 7.3 的 Python 程序，使用 `cv2.imshow()` 函数也显示掩码。

示例 7.4 是一个基于 Haar 级联代码的简单 Python 全身检测代码。你可以从 https://github.com/opencv/opencv/tree/master/data/haarcascades 了解更多关于 Haar 级联代码的信息。

## 示例 7.4 OPENCV4.PY 程序

```python
#Example 7.4 Haar Cascade Code Detection
import time
import numpy as np
import cv2
classifier = cv2.CascadeClassifier('haarcascade_fullbody.xml')
cap = cv2.VideoCapture(0)

while cap.isOpened():
    ret, frame = cap.read()
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

    # Pass frame to the classifier
    bodys = classifier.detectMultiScale(gray, 1.5, 10)

    # Extract bounding boxes for any bodies identified
    for (x,y,w,h) in bodys:
        cv2.rectangle(frame, (x, y), (x+w, y+h), (0, 255, 255), 2)

    cv2.imshow('Body', frame)
    if cv2.waitKey(1) == 13: #13 is the Enter Key
        break
cap.release()
cv2.destroyAllWindows()
```

## 练习 7.5

修改示例 7.4 的 Python 程序，使其能够使用上半身 Haar 级联代码（位于 `haarcascade_upperbody.xml`）来检测上半身。

### 7.2.2 使用 YOLO 进行物体检测

YOLO 是最受欢迎的物体检测库之一。你可以使用 YOLO 检测 20 种不同类别的物体。更多详情，请参阅以下内容：

https://github.com/pjreddie/darknet

示例 7.5 是一个简单的 Python YOLO 程序，适用于 YOLOv3 和 YOLOv4。它修改自这个 GitHub 仓库：https://github.com/iArunava/YOLOv3-Object-Detection-with-OpenCV。它有两个文件：yolov3.py 和 yolo_util.py。要运行此程序，你还需要从以下链接下载 YOLOv3 权重、CFG 和 COCO 标签文件，并将它们保存到名为 yolov3-coco 的子文件夹中：

https://pjreddie.com/media/files/yolov3.weights
https://github.com/pjreddie/darknet/blob/master/cfg/yolov3.cfg
https://github.com/pjreddie/darknet/blob/master/data/coco.names
https://github.com/iArunava/YOLOv3-Object-Detection-with-OpenCV/blob/master/yolov3-coco/coco-labels

这是 yolov3.py 程序。

```python
#Example 7.5 YOLOv3 Detection
import numpy as np
import argparse
import cv2 as cv
import subprocess
import time
import os
from yolo_utils import infer_image, show_image
from types import SimpleNamespace

d = {'confidence':0.5,'threshold':0.3,
     'weights':'./yolov3-coco/yolov3.weights',
     'config':'./yolov3-coco/yolov3.cfg',
     'show_time':False}
FLAGS = SimpleNamespace(**d)
cocolabels='./yolov3-coco/coco-labels'
labels = open(cocolabels).read().strip().split('\n')
print(FLAGS)

colors = np.random.randint(0, 255, size=(len(labels), 3), dtype='uint8')
net = cv.dnn.readNetFromDarknet(FLAGS.config, FLAGS.weights)

layer_names = net.getLayerNames()
layer_names = [layer_names[i[0] - 1] for i in net
.getUnconnectedOutLayers()]

vid = cv.VideoCapture(0)

while True:
    _, frame = vid.read()
    #frame = cv.resize(frame, (1280,720), interpolation = cv.INTER_AREA)
    #1920, 1080
    frame = cv.resize(frame, (640,360), interpolation = cv.INTER_AREA)
    height, width = frame.shape[:2]
    frame, boxes, confidences, classids, idxs = infer_image(net,
        layer_names, height, width, frame, colors, labels, FLAGS)
    cv.imshow('webcam', frame)

    if cv.waitKey(1) & 0xFF == ord('q'):
        break
vid.release()
cv.destroyAllWindows()
```

这是 `yolo_utils.py` 程序：

```python
#Example 7.5 yolo_utils.py
import numpy as np
import argparse
import cv2 as cv
import subprocess
import time
import os


def show_image(img):
    cv.imshow("Image", img)
    cv.waitKey(0)

def draw_labels_and_boxes(img, boxes, confidences, classids, idxs, colors,
    labels):
    # If there are any detections
    if len(idxs) > 0:
        for i in idxs.flatten():
            # Get the bounding box coordinates
            x, y = boxes[i][0], boxes[i][1]
            w, h = boxes[i][2], boxes[i][3]

            # Get the unique color for this class
            color = [int(c) for c in colors[classids[i]]]

            # Draw the bounding box rectangle and label on the image
            cv.rectangle(img, (x, y), (x+w, y+h), color, 2)
            text = "{}: {:4f}".format(labels[classids[i]], confidences[i])
            cv.putText(img, text, (x, y-5), cv.FONT_HERSHEY_SIMPLEX, 0.5,
                color, 2)
    return img

def generate_boxes_confidences_classids(outs, height, width, tconf):
    boxes = []
    confidences = []
    classids = []

    for out in outs:
        for detection in out:
            #print (detection)
            #a = input('GO!')

            # Get the scores, classid, and the confidence of the prediction
            scores = detection[5:]
            classid = np.argmax(scores)
            confidence = scores[classid]

            # Consider only the predictions that are above a certain confidence level
            if confidence > tconf:
                # TODO Check detection
                box = detection[0:4] * np.array([width, height, width, height])
                centerX, centerY, bwidth, bheight = box.astype('int')

                # Using the center x, y coordinates to derive the top
                # and the left corner of the bounding box
                x = int(centerX - (bwidth / 2))
                y = int(centerY - (bheight / 2))

                # Append to list
                boxes.append([x, y, int(bwidth), int(bheight)])
                confidences.append(float(confidence))
                classids.append(classid)

    return boxes, confidences, classids

def infer_image(net, layer_names, height, width, img, colors, labels, FLAGS,
                boxes=None, confidences=None, classids=None, idxs=None,
                infer=True):

    if infer:
        # Constructing a blob from the input image
        blob = cv.dnn.blobFromImage(img, 1 / 255.0, (416, 416),
                                   swapRB=True, crop=False)

        # Perform a forward pass of the YOLO object detector
        net.setInput(blob)
```

## 从输出层获取输出
start = time.time()
outs = net.forward(layer_names)
end = time.time()

if FLAGS.show_time:
    print("[INFO] YOLOv3 took {:6f} seconds".format(end - start))

# 生成边界框、置信度和类别ID
boxes, confidences, classids = generate_boxes_confidences_classids(outs, height, width, FLAGS.confidence)

# 应用非极大值抑制以抑制重叠的边界框
idxs = cv.dnn.NMSBoxes(boxes, confidences, FLAGS.confidence, FLAGS.threshold)

if boxes is None or confidences is None or idxs is None or classids is None:
    raise '[ERROR] Required variables are set to None before drawing boxes on images.'

# 在图像上绘制标签和边界框
img = draw_labels_and_boxes(img, boxes, confidences, classids, idxs, colors, labels)

return img, boxes, confidences, classids, idxs

### 练习 7.6

修改示例 7.5 的 Python 程序，使其使用 YOLOv3-Tiny 模型进行目标检测。评论其准确性和速度。你可以从这里获取 YOLOv3-Tiny 模型的权重和 CFG 文件：

https://pjreddie.com/media/files/yolov3-tiny.weights
https://github.com/pjreddie/darknet/blob/master/cfg/yolov3-tiny.cfg

### 练习 7.7

修改示例 7.5 的 Python 程序，使其使用 YOLOv4 模型进行目标检测。评论其准确性和速度。你可以从这里获取 YOLOv4 模型的权重和 CFG 文件：

https://github.com/AlexeyAB/darknet/releases/download/darknet_yolo_v3_optimal/yolov4.weights
https://raw.githubusercontent.com/AlexeyAB/darknet/master/cfg/yolov4.cfg

有关 YOLOv4 的更多详情，请参阅以下内容：
https://github.com/AlexeyAB/darknet

**PySimpleGUI-YOLO** 你也可以使用 PySimpleGUI 库来创建 YOLO 目标检测程序；参见图 7.4 中的现成示例。

![](img/0af3630b4fb74ae50fd5239700832216_384_0.png)

**图 7.4：** PySimpleGUI-YOLO 项目的 GitHub 网站
（来源：https://github.com/PySimpleGUI/PySimpleGUI-YOLO）

有关使用 PySimpleGUI 库的更多示例，请参阅以下内容：
https://pysimplegui.readthedocs.io/en/latest/

## 7.2.3 使用 OpenCV 和深度学习进行目标检测

示例 7.6 是一个使用 OpenCV 和深度学习神经网络的目标检测 Python 程序。它使用 OpenCV 加载 MobileNet SSD 深度学习模型，从网络摄像头图像中检测 20 种不同的物体。

你需要从这里下载 MobileNet SSD 模型文件 `MobileNetSSD_deploy.prototxt` 和 `MobileNetSSD_deploy.caffemodel`：
https://github.com/TheNsBhasin/DNN_Object_Detection/

在程序中，这是指定深度学习模型文件和检测置信度：

```python
prototxt = 'MobileNetSSD_deploy.prototxt'
model = 'MobileNetSSD_deploy.caffemodel'
confidence = 0.1
```

这是指定所有物体标签：

```python
CLASSES = ["background", "aeroplane", "bicycle", "bird", "boat",
          "bottle", "bus", "car", "cat", "chair", "cow", "diningtable",
          "dog", "horse", "motorbike", "person", "pottedplant", "sheep",
          "sofa", "train", "tvmonitor"]
```

这是使用 OpenCV 加载深度学习模型：

```python
net = cv2.dnn.readNetFromCaffe(prototxt, model)
```

这是使用深度学习模型检测图像中的物体：

```python
net.setInput(blob)
detections = net.forward()
```

这是在图像上显示所有置信度大于 0.1 的检测到的物体：

```python
for i in np.arange(0, detections.shape[2]):
    conf = detections[0, 0, i, 2]

    if conf > confidence:
        ... ...
```

示例 7.6 展示了完整的代码。

```python
# 示例 7.6 MobileNet SSD 目标检测
# 基于以下内容修改：
# https://www.pyimagesearch.com/2017/09/18/
# real-time-object-detection-with-deep-learning-and-opencv/

# 导入必要的包
from imutils.video import VideoStream
from imutils.video import FPS
import numpy as np
import argparse
import imutils
import time
import cv2

prototxt = 'MobileNetSSD_deploy.prototxt'
model = 'MobileNetSSD_deploy.caffemodel'
confidence = 0.1

CLASSES = ["background", "aeroplane", "bicycle", "bird", "boat",
          "bottle", "bus", "car", "cat", "chair", "cow", "diningtable",
          "dog", "horse", "motorbike", "person", "pottedplant", "sheep",
          "sofa", "train", "tvmonitor"]

COLORS = np.random.uniform(0, 255, size=(len(CLASSES), 3))

net = cv2.dnn.readNetFromCaffe(prototxt, model)

vf=0
vs = VideoStream(vf).start()

time.sleep(2.0)
fps = FPS().start()

while True:
    frame = vs.read()
    frame = imutils.resize(frame, width=400)
    (h, w) = frame.shape[:2]
    blob = cv2.dnn.blobFromImage(cv2.resize(frame, (300, 300)),
        0.007843, (300, 300), 127.5)
    net.setInput(blob)
    detections = net.forward()

    for i in np.arange(0, detections.shape[2]):
        conf = detections[0, 0, i, 2]

        if conf > confidence:
            idx = int(detections[0, 0, i, 1])
            box = detections[0, 0, i, 3:7] * np.array([w, h, w, h])
            (startX, startY, endX, endY) = box.astype("int")
            label = "{}: {:.2f}%".format(CLASSES[idx],
                conf * 100)
            cv2.rectangle(frame, (startX, startY), (endX, endY),
                COLORS[idx], 2)
            y = startY - 15 if startY - 15 > 15 else startY + 15
            cv2.putText(frame, label, (startX, y),
                cv2.FONT_HERSHEY_SIMPLEX, 0.5, COLORS[idx], 2)
    cv2.imshow("Frame", frame)
    key = cv2.waitKey(1) & 0xFF
    # 如果按下了 `q` 键，则跳出循环
    if key == ord("q"):
        break
    fps.update()

fps.stop()
print("[INFO] elapsed time: {:.2f}".format(fps.elapsed()))
print("[INFO] approx. FPS: {:.2f}".format(fps.fps()))
# 进行一些清理
cv2.destroyAllWindows()
vs.stop()
```

以下是示例输出：

### 练习 7.8
修改前面的 Python 程序，添加一个用于调整不同置信度水平的滑块。评论其准确性。

## 7.2.4 使用 TensorFlow、ImageAI、Mask RNN、PixelLib、Gluon 进行目标检测

在本节中，我们将讨论使用更多库进行目标检测。

### TensorFlow 目标检测

你也可以使用 TensorFlow 进行目标检测。以下链接展示了使用 TensorFlow 2 进行目标检测的 GitHub 网站。
https://github.com/TannerGilbert/Tensorflow-Object-Detection-with-Tensorflow-2.0
更多详情也可从这里获取：
https://gilberttanner.com/blog/object-detection-with-tensorflow-2
还有一个关于使用 TensorFlow 2 进行目标检测的 Google Colab 教程供你尝试；请参阅以下链接。
https://colab.research.google.com/github/tensorflow/models/blob/master/research/object_detection/colab_tutorials/object_detection_tutorial.ipynb

### 练习 7.9
从网络浏览器中，使用前面显示的 URL 找到 Google Colab 教程，在你自己的 Google Colab 账户中创建一个副本，在不同的图像上运行该程序，并评论其准确性。

以下链接展示了一个有趣的示例代码，用于通过网络摄像头使用 TensorFlow 目标检测。
https://tensorflow-object-detection-api-tutorial.readthedocs.io/en/latest/auto_examples/object_detection_camera.html

### 练习 7.10
将前面的示例代码保存到一个 Python 文件中，在不同的物体上运行该程序，并评论其准确性和速度。

### ImageAI 目标检测

ImageAI 是一个基于 TensorFlow 1.x 版本构建的目标检测库。更多详情请参阅以下链接：
https://imageai.readthedocs.io/en/latest/
https://github.com/OlafenwaMoses/ImageAI

示例 7.7 展示了一些使用 ImageAI 库进行目标检测的简单代码。如你所见，它只有八行代码。它基于 ResNet50 深度学习神经网络。你需要从这里下载 ResNet50 库：
https://github.com/OlafenwaMoses/ImageAI/releases/download/essentials-v5/resnet50_imagenet_tf.2.0.h5
https://github.com/OlafenwaMoses/ImageAI/releases/download/1.0/resnet50_coco_best_v2.0.1.h5

```python
# 示例 7.7 使用 ImageAI 进行目标检测
# https://github.com/OlafenwaMoses/ImageAI
# 仅适用于 TensorFlow 1.X
# pip install imageai

from imageai.Detection import ObjectDetection
import cv2
import time;

t0 = time.time();
detector = ObjectDetection()
detector.setModelTypeAsRetinaNet()
detector.setModelPath("resnet50_coco_best_v2.0.1.h5")
detector.loadModel()
detections = detector.detectObjectsFromImage("fruits.jpeg", output_image_path="imagenew.jpg")
print(detections)
t1 = time.time() - t0;
print(t1)
```

### 练习 7.11
修改前面的 Python 程序以使用 YOLOv3 模型；参见此处可下载的模型文件。运行该程序并评论其准确性和速度。
https://github.com/OlafenwaMoses/ImageAI/releases/download/1.0/yolo.h5/

## 示例 7.8 IMAGEAI2.PY 程序

示例 7.8 是早期程序的扩展版本。它不仅检测物体，还打印出物体的 x、y 位置。

```python
# 示例 7.8 使用 ImageAI 进行目标检测
# https://github.com/OlafenwaMoses/ImageAI
# 仅适用于 TensorFlow 1.X
# pip install imageai

import matplotlib.pyplot as plt
from imageai.Detection import ObjectDetection
import os
import cv2

import tensorflow.compat.v1 as tf
tf.disable_v2_behavior

execution_path = os.getcwd()
print(execution_path)
input_image=os.path.join(execution_path , "fruits.jpeg")

detector = ObjectDetection()
detector.setModelTypeAsRetinaNet()
detector.setModelPath( os.path.join(execution_path ,
"resnet50_coco_best_v2.0.1.h5"))
#detector.setModelTypeAsYOLOv3()
#detector.setModelPath(os.path.join(execution_path , "yolo.h5")) #
通过此链接下载模型 https://github.com/OlafenwaMoses/
ImageAI/releases/tag/1.0

detector.loadModel()
detections = detector.detectObjectsFromImage(input_image, output_
image_path=os.path.join(execution_path , "imagenew.jpg"))

for eachObject in detections:
    print(eachObject["name"] , " : " , eachObject["percentage_
probability"] , " : ", eachObject["box_points"] )
    x1= int(eachObject["box_points"][0])
    y1= int(eachObject["box_points"][1])
    x2= int(eachObject["box_points"][2])
    y2= int(eachObject["box_points"][3])
    start_point = (x1,y1)
    end_point = (x2,y2)
    image = cv2.rectangle(image, start_point, end_point, color,
thickness)
    cv2.putText(image, eachObject["name"] , (x1, y1-10), cv2.FONT_
HERSHEY_SIMPLEX, 0.9, color , thickness)
```

```python
# 显示图像
cv2.imshow(window_name, image)
```

## 练习 7.12

修改前面的 Python 程序，使用 YOLOv3-Tiny 模型；请参阅此处的模型文件进行下载。运行程序并评论其准确性和速度。
https://github.com/OlafenwaMoses/ImageAI/releases/download/1.0/yolo-tiny.h5/

示例 7.9 是早期程序的网络摄像头版本。

## 示例 7.9 IMAGEAIWEBCAM.PY 程序

```python
# 示例 7.9 使用 ImageAI 从实时网络摄像头源进行目标检测
from imageai.Detection import VideoObjectDetection
import os
import cv2

camera = cv2.VideoCapture(0)

detector = VideoObjectDetection()
detector.setModelTypeAsRetinaNet()
detector.setModelPath("resnet50_coco_best_v2.0.1.h5")
detector.loadModel()

video_path = detector.detectObjectsFromVideo(camera_input=camera,
    output_file_path=os.path.join(execution_path, "camera_detected_video")
    , frames_per_second=20, log_progress=True, minimum_percentage_
    probability=40, detection_timeout=120)
```

## 练习 7.13

修改前面的 Python 程序，使用 YOLOv3 或 YOLOv3-Tiny 模型。运行程序并评论其准确性和速度。

## MaskRCNN 目标检测

MaskRCNN 也是一个流行的用于目标检测的 Python 库。它基于 Mask R-CNN 算法；有关更多详细信息，请参阅以下 GitHub 站点：
https://github.com/matterport/Mask_RCNN/

要使用它，您需要先安装它，以及它所依赖的 scikit-image，方法是输入以下命令：

```
pip install mrcnn scikit-image
```

示例 7.10 是使用 MaskRCNN 库进行目标检测的代码。它基于以下内容修改而来：

https://machinelearningmastery.com/how-to-perform-object-detection-in-photographs-with-mask-r-cnn-in-keras/

请注意，此示例需要 TensorFlow 版本 1。

## 示例 7.10 MASK R-CNN.PY 程序

```python
# 示例 7.10 使用 MaskRCNN 进行目标检测
# 基于以下内容修改：
# https://machinelearningmastery.com/how-to-perform-object-detection-in-photographs-with-mask-r-cnn-in-keras/
# 使用预训练 coco 模型进行推理的示例：从以下地址下载
# https://github.com/matterport/Mask_RCNN/releases/download/v2.0/mask_rcnn_coco.h5

from keras.preprocessing.image import load_img
from keras.preprocessing.image import img_to_array
from mrcnn.config import Config
from mrcnn.model import MaskRCNN
from mrcnn import model as modellib
from mrcnn import visualize

from matplotlib import pyplot
from matplotlib.patches import Rectangle
import cv2
import numpy as np
import imutils
import colorsys
import random
import os

# 从磁盘加载类别标签名称，每行一个标签
#内容似乎不正确
#CLASS_NAMES = open('coco_labels.txt').read().strip().split("\n")

CLASS_NAMES = ['BG', 'person', 'bicycle', 'car', 'motorcycle', 'airplane',
               'bus', 'train', 'truck', 'boat', 'traffic light',
               'fire hydrant', 'stop sign', 'parking meter', 'bench', 'bird',
               'cat', 'dog', 'horse', 'sheep', 'cow', 'elephant', 'bear',
               'zebra', 'giraffe', 'backpack', 'umbrella', 'handbag', 'tie',
               'suitcase', 'frisbee', 'skis', 'snowboard', 'sports ball',
               'kite', 'baseball bat', 'baseball glove', 'skateboard',
               'surfboard', 'tennis racket', 'bottle', 'wine glass', 'cup',
               'fork', 'knife', 'spoon', 'bowl', 'banana', 'apple',
               'sandwich', 'orange', 'broccoli', 'carrot', 'hot dog', 'pizza',
               'donut', 'cake', 'chair', 'couch', 'potted plant', 'bed',
               'dining table', 'toilet', 'tv', 'laptop', 'mouse', 'remote',
               'keyboard', 'cell phone', 'microwave', 'oven', 'toaster',
               'sink', 'refrigerator', 'book', 'clock', 'vase', 'scissors',
               'teddy bear', 'hair drier', 'toothbrush']
#
# 为每个类别标签生成随机（但视觉上可区分）的颜色
# （感谢 Matterport Mask R-CNN 提供的方法！）
hsv = [(i / len(CLASS_NAMES), 1, 1.0) for i in
range(len(CLASS_NAMES))]
COLORS = list(map(lambda c: colorsys.hsv_to_rgb(*c), hsv))
random.seed(42)
random.shuffle(COLORS)


# 定义测试配置
class TestConfig(Config):
    NAME = "test"
    GPU_COUNT = 1
    IMAGES_PER_GPU = 1
    NUM_CLASSES = 1 + 80


# 定义模型
rcnn = MaskRCNN(mode='inference', model_dir='./',
config=TestConfig())
# 加载 coco 模型权重
rcnn.load_weights('mask_rcnn_coco.h5', by_name=True)


image = cv2.imread("./apple.jpeg")
image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
image = imutils.resize(image, width=512)
r = rcnn.detect([image], verbose=1)[0]


for i in range(0, r["rois"].shape[0]):
    classID = r["class_ids"][i]
    mask = r["masks"][:, :, i]
    color = COLORS[classID][::-1]
    # 可视化物体的像素级掩码
    image = visualize.apply_mask(image, mask, color, alpha=0.5)


image = cv2.cvtColor(image, cv2.COLOR_RGB2BGR)
for i in range(0, len(r["scores"])):
    (startY, startX, endY, endX) = r["rois"][i]
    classID = r["class_ids"][i]
    label = CLASS_NAMES[classID]
    score = r["scores"][i]
    color = [int(c) for c in np.array(COLORS[classID]) * 255]
    # 绘制物体的边界框、类别标签和分数
    cv2.rectangle(image, (startX, startY), (endX, endY), color, 2)
    text = "{}: {:.3f}".format(label, score)
    y = startY - 10 if startY - 10 > 10 else startY + 10
    cv2.putText(image, text, (startX, y), cv2.
FONT_HERSHEY_SIMPLEX,
0.6, color, 2)
cv2.imshow('image', image)
```

## 练习 7.14

修改前面的 Python 程序，尝试不同的图像。运行程序并评论其准确性和速度。

示例 7.11 是使用 MaskRCNN 库进行目标检测的早期代码的网络摄像头版本。它适用于 TensorFlow 1.x，并且速度非常慢。

## 示例 7.11 MASK R-CNN WEBCAM.PY 程序

```python
# 示例 7.11 使用 MaskRCNN 从实时网络摄像头源进行目标检测
# 基于以下内容修改：
# https://machinelearningmastery.com/how-to-perform-object-detection-in-photographs-with-mask-r-cnn-in-keras/
# 使用预训练 coco 模型进行推理的示例

from keras.preprocessing.image import load_img
from keras.preprocessing.image import img_to_array
from mrcnn.config import Config
from mrcnn.model import MaskRCNN
from mrcnn import model as modellib
from mrcnn import visualize

from matplotlib import pyplot
from matplotlib.patches import Rectangle
import cv2
import numpy as np
import imutils
import colorsys
import random
import os

# 从磁盘加载类别标签名称，每行一个标签
#内容似乎不正确
#CLASS_NAMES = open('coco_labels.txt').read().strip().split("\n")
```

## 7.2.5 使用 Colab OpenCV 进行目标检测

Google Colab 是一个用于机器学习和深度学习 Python 编程的优秀平台。但其中一个难点是使用网络摄像头。以下示例展示了如何在 Google Colab 中使用网络摄像头并进行目标检测。我们将逐节展示代码，你可以从 `Camera_Capture.ipynb` 笔记本文件中获取完整代码。要使用它，只需登录你的 Google Colab 账户并上传该笔记本文件。

图 7.5 展示了启动网络摄像头的第 1 节代码（上）和显示的网络摄像头图像（下）。运行该节后，你将看到来自网络摄像头的实时图像。

![](img/0af3630b4fb74ae50fd5239700832216_398_0.png)

图 7.6 展示了从网络摄像头录制视频的第 2 节代码（上）和录制的视频（下）。当你运行该节时，它将开始录制；点击按钮停止录制。停止后，视频将保存在名为 `test.mp4` 的文件中，你将能够查看该视频。

![](img/0af3630b4fb74ae50fd5239700832216_399_0.png)

图 7.7 展示了从网络摄像头捕获图像的第 3 节代码（上）和捕获的图像（下）。运行该节后，它将开始显示网络摄像头图像；点击“捕获”按钮以捕获图像。

**图 7.7：** 从网络摄像头捕获图像的第 3 节代码（上）和捕获的图像（下）

图 7.8 展示了使用 OpenCV 对名为 `test.mp4` 的网络摄像头视频文件进行全身检测的第 4 节代码。

![](img/0af3630b4fb74ae50fd5239700832216_400_0.png)

图 7.9 展示了使用 ImageAI 库对图像进行目标检测的第 5 节代码。它首先安装 ImageAI 库，然后使用 `!wget` 命令将 ResNet 模型下载到 Google Colab，最后对 `photo.jpg` 图像文件执行目标检测。

## 练习 7.15

修改前面的 Python 程序，尝试使用不同的图像。运行该程序，并评论其准确性和速度。

## Gluon 目标检测

Apache MXNet 中的 Gluon 库是另一个流行的库，它为深度学习提供了清晰、简洁和简单的 API。它使得在不牺牲训练速度的情况下，轻松地进行深度学习模型的原型设计、构建和训练。示例 7.12 展示了使用 Gluon 库进行目标检测的一些简单代码。它基于以下内容修改：

https://cv.gluon.ai/build/examples_detection/demo_webcam.html

## 示例 7.12 GLUONWEBCAM.PY 程序

```python
# 示例 7.12 使用 Gluon 从实时网络摄像头源进行目标检测
# 基于以下内容修改：
# https://cv.gluon.ai/build/examples_detection/demo_webcam.html
import gluoncv as gcv
import cv2
import mxnet as mx

# 加载模型
net = gcv.model_zoo.get_model('ssd_512_mobilenet1.0_voc', pretrained=True)
# 编译模型以提高速度
net.hybridize()

# 加载网络摄像头处理器
cap = cv2.VideoCapture(0)

while(cap.isOpened()):
    ret, frame = cap.read()
    frame = mx.nd.array(cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)).astype('uint8')
    rgb_nd, frame = gcv.data.transforms.presets.ssd.transform_test(frame, short=512, max_size=700)
    class_IDs, scores, bounding_boxes = net(rgb_nd)

    # 显示结果
    img = gcv.utils.viz.cv_plot_bbox(frame, bounding_boxes[0], scores[0], class_IDs[0], class_names=net.classes)
    gcv.utils.viz.cv_plot_image(img)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

在程序中，以下代码将加载深度学习模型并编译以提高速度：

```python
net = gcv.model_zoo.get_model('ssd_512_mobilenet1.0_voc', pretrained=True)
net.hybridize()
```

这是为了将网络摄像头帧准备成所需格式并检测帧中的对象：

```python
frame = mx.nd.array(cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)).astype('uint8')
rgb_nd, frame = gcv.data.transforms.presets.ssd.transform_test(frame, short=512, max_size=700)
class_IDs, scores, bounding_boxes = net(rgb_nd)
```

这是为了在帧中的对象周围绘制边框：

```python
img = gcv.utils.viz.cv_plot_bbox(frame, bounding_boxes[0], scores[0], class_IDs[0], class_names=net.classes)
gcv.utils.viz.cv_plot_image(img)
```

# 练习 7.16

修改前面的 Python 程序，并使用不同的模型，例如 YOLOv3，如下所示：

```python
net = model_zoo.get_model('yolo3_darknet53_voc', pretrained=True)
```

运行该程序并评论其准确性和速度。

```python
CLASS_NAMES = ['BG', 'person', 'bicycle', 'car', 'motorcycle', 'airplane',
               'bus', 'train', 'truck', 'boat', 'traffic light',
               'fire hydrant', 'stop sign', 'parking meter', 'bench', 'bird',
               'cat', 'dog', 'horse', 'sheep', 'cow', 'elephant', 'bear',
               'zebra', 'giraffe', 'backpack', 'umbrella', 'handbag', 'tie',
               'suitcase', 'frisbee', 'skis', 'snowboard', 'sports ball',
               'kite', 'baseball bat', 'baseball glove', 'skateboard',
               'surfboard', 'tennis racket', 'bottle', 'wine glass', 'cup',
               'fork', 'knife', 'spoon', 'bowl', 'banana', 'apple',
               'sandwich', 'orange', 'broccoli', 'carrot', 'hot dog', 'pizza',
               'donut', 'cake', 'chair', 'couch', 'potted plant', 'bed',
               'dining table', 'toilet', 'tv', 'laptop', 'mouse', 'remote',
               'keyboard', 'cell phone', 'microwave', 'oven', 'toaster',
               'sink', 'refrigerator', 'book', 'clock', 'vase', 'scissors',
               'teddy bear', 'hair drier', 'toothbrush']
#
# 为每个类别标签生成随机（但视觉上可区分）的颜色
# （感谢 Matterport Mask R-CNN 提供的方法！）
hsv = [(i / len(CLASS_NAMES), 1, 1.0) for i in range(len(CLASS_NAMES))]
COLORS = list(map(lambda c: colorsys.hsv_to_rgb(*c), hsv))
random.seed(42)
random.shuffle(COLORS)


# 定义测试配置
class TestConfig(Config):
    NAME = "test"
    GPU_COUNT = 1
    IMAGES_PER_GPU = 1
    NUM_CLASSES = 1 + 80

# 定义模型
rcnn = MaskRCNN(mode='inference', model_dir='./', config=TestConfig())
# 加载 coco 模型权重
rcnn.load_weights('mask_rcnn_coco.h5', by_name=True)

# 读取视频
cap = cv2.VideoCapture(0)
vf='./Vehicle Detection/vehicle-detection-master/examples/PedalPostIncident20200821.mp4'
#cap = cv2.VideoCapture(vf)
#while cap.isOpened():
#    ok, image = cap.read()
#    if not ok:
#        break

while True:
    # image = cv2.imread("images/3ft.jpg")
    image = cv2.imread("./apple.jpeg")
    image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
    image = imutils.resize(image, width=512)
    # 执行网络的前向传播以获取结果
    print("[INFO] 使用 Mask R-CNN 进行预测...")
    r = rcnn.detect([image], verbose=1)[0]

    # 遍历检测到的对象的边界框和掩码
    for i in range(0, r["rois"].shape[0]):
        # 提取当前检测的类别 ID 和掩码，然后
        # 获取用于可视化掩码的颜色（BGR 格式）
        classID = r["class_ids"][i]
        mask = r["masks"][:, :, i]
        color = COLORS[classID][::-1]
        # 可视化对象的像素级掩码
        image = visualize.apply_mask(image, mask, color, alpha=0.5)

    # 将图像转换回 BGR，以便我们可以使用 OpenCV 的绘图
    # 函数
    image = cv2.cvtColor(image, cv2.COLOR_RGB2BGR)
    # 遍历预测的分数和类别标签
    for i in range(0, len(r["scores"])):
        # 提取边界框信息、类别 ID、标签、
        # 预测概率和可视化颜色
        (startY, startX, endY, endX) = r["rois"][i]
        classID = r["class_ids"][i]
        label = CLASS_NAMES[classID]
        score = r["scores"][i]
        color = [int(c) for c in np.array(COLORS[classID]) * 255]
        # 绘制对象的边界框、类别标签和分数
        cv2.rectangle(image, (startX, startY), (endX, endY), color, 2)
        text = "{}: {:.3f}".format(label, score)
        y = startY - 10 if startY - 10 > 10 else startY + 10
        cv2.putText(image, text, (startX, y), cv2.FONT_HERSHEY_SIMPLEX,
                    0.6, color, 2)
    # 显示输出图像
    cv2.imshow('video image', image)
    key = cv2.waitKey(30)
    if key == 27: # 按 'ESC' 退出
        break

cap.release()
cv2.destroyAllWindows()
```

## 第三部分 AI 应用 368

![](img/0af3630b4fb74ae50fd5239700832216_401_0.png)

图 7.8：第 4 节代码，使用 OpenCV 从网络摄像头视频图像中执行全身检测

![](img/0af3630b4fb74ae50fd5239700832216_401_1.png)

图 7.9：第 5 节代码，使用 ImageAI 库对名为 photo.jpg 的图像文件执行目标检测

## 练习 7.17

登录你的 Google Colab 账户，并上传 Camera_Capture.ipynb 文件。运行该程序并评论结果。

## 7.3 使用自定义训练模型进行目标检测

使用预训练模型，你只能识别预先定义好的目标。要在你自己的图像中识别你自己的目标，你需要用自己的数据重新训练/更新预训练模型；这是一种迁移学习。这与我们在第 5 章介绍的图像分类完全相同。在本节中，我们将介绍如何使用 OpenCV、YOLO、TensorFlow、Gluon 和 ImageAI 重新训练模型以识别你自己的目标。

### 7.3.1 OpenCV

正如你所看到的，你可以使用 Haar 级联代码在 OpenCV 中检测目标。你也可以为你自己的自定义目标训练 Haar 级联代码。在下面的示例中，我们将展示如何训练 Haar 级联代码来检测图像中的水獭。

### 步骤 1

要从头开始训练 Haar 级联代码，你需要软件。因此，请使用以下链接下载 `Cascade-Trainer-GUI` 软件：

```
https://amin-ahmadi.com/cascade-trainer-gui/
```

下载后，安装并启动它。

### 步骤 2

要使用 Haar 级联代码训练自定义目标检测器，你需要一个训练图像数据集。在此示例中，我们使用名为 `icrawler` 的 Python 库从 Bing 图片 (https://www.bing.com/images/) 获取水獭图像数据集。

除了 Bing 图片，你也可以将其用于 Google 和百度图片。有关 `icrawler` 的更多详细信息，请访问其网站：

```
https://icrawler.readthedocs.io/en/latest/builtin.html
```

要安装 `icrawler`，请输入以下命令：

```
pip install icrawler
```

### 步骤 3

要创建数据集 XML 文件，你需要将你拥有的图像分类为正样本图像和负样本图像。正样本图像是包含你想要预测的目标的图像，负样本图像是不包含你想要预测的目标的图像。示例 7.13 展示了如何从 Bing 图片网站搜索和下载正样本图像（水獭）以及负样本图像（非水獭）。

```
# 示例 7.13 训练 Haar 级联代码 - 准备图像
# pip install icrawler
from icrawler.builtin import BingImageCrawler
# 查找一些水獭图像并将其保存在 /p 目录中
classes=['otter']
number=100
for c in classes:
    bing_crawler=BingImageCrawler(storage={'root_dir':f'p/'})
    bing_crawler.crawl(keyword=c,filters=None,max_num=number,offset=0)

# 查找一些非水獭图像并将其保存在 /n 目录中
classes=['trees','roads','cars']
number=100
for c in classes:
    print(number)
    bing_crawler=BingImageCrawler(storage={'root_dir':f'n/'})
    bing_crawler.crawl(keyword=c,filters=None,max_num=number,offset=0)
    number = number + number
```

运行程序后，你将看到创建了两个文件夹：一个用于正样本图像的 p 文件夹和一个用于负样本图像的 n 文件夹。假设你当前的文件夹是 E:/Chapter 7/，以下是文件结构：

```
E:/Chapter 7/
    |--p/
        |--000001.jpg
        |--000002.jpg
        ... ...
    |--n/
        |--000001.jpg
        |--000002.jpg
        ... ...
```

### 步骤 4

打开 Cascade-Trainer-GUI 程序，并将当前文件夹路径 E:/Chapter 7/ 粘贴到样本文件夹位置。同时，请计算负样本图像的数量并将其填入负样本图像计数中，如图 7.10 所示。然后单击“开始”按钮进行训练并生成水獭 Haar 级联代码。

## 第 7 章 ■ 目标检测与图像分割 371

![](img/0af3630b4fb74ae50fd5239700832216_04_0.png)

图 7.10：Cascade-Trainer-GUI 程序，包含样本文件夹输入和负样本图像计数输入

### 步骤 5

运行后，将创建一个名为 `classifier` 的新目录，并创建一个名为 `cascade.xml` 的新文件。从 Bing 图片网站找到一张水獭图像，并将其保存到文件中。示例 7.14 展示了如何使用 `cascade.xml` 文件检测文件中的水獭。

```
# 示例 7.14 训练 Haar 级联代码 - 测试训练好的代码

import cv2
face_cascade=cv2.CascadeClassifier(r"./classifier/cascade.xml")
img= cv2.imread(r"Otter_6336.jpeg")
scale_percent = 60 # 原始尺寸的百分比
width = int(img.shape[1] * scale_percent / 100)
height = int(img.shape[0] * scale_percent / 100)
dim = (width, height)
resized = cv2.resize(img,dim)
gray=cv2.cvtColor(resized,cv2.COLOR_BGR2GRAY)
faces=face_cascade.detectMultiScale(gray,6.5,17)
for(x,y,w,h) in faces:
    resized=cv2.rectangle(resized,(x,y),(x+w,y+h),(0,255,0),2)
cv2.imshow('img',resized)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

## 练习 7.18

重复前面的步骤，并创建你自己的目标数据集。运行该程序并评论结果。

### 7.3.2 YOLO

YOLO 是一个令人惊叹的实时目标检测库。这里我们将以皮肤癌检测为例来说明如何训练你的 YOLOv3 模型。我们将遵循一篇有趣文章中逐步说明的步骤，如下网站所示。

https://blog.insightdatascience.com/how-to-train-your-own-yolov3-detector-from-scratch-224d10e55de2

### 步骤 1

将 GitHub 仓库克隆到本地计算机，如下链接所示。

https://github.com/AntonMu/TrainYourOwnYOLO

### 步骤 2

从 https://www.isic-archive.com 创建你自己的皮肤癌图像数据集，并将其放入 `TrainYourOwnYOLO/Data/Source_Images/` 文件夹中，如下所示。训练图像存储在 `Training_Images` 文件夹中。测试图像存储在 `Test_Images` 文件夹中。

```
TrainYourOwnYOLO/
    |--Data/
        |--Source_Images/
            |--Training_Images/
                |--actinic_keratorsis_0024468.jpg
                |--actinic_keratorsis_0024470.jpg
                ... ...
                |--carcinoma_0001120.jpg
                |--carcinoma_0001149.jpg
                ... ...
                |--nevus_0000000.jpg
                |--nevus_0000001.jpg
                |--nevus_0000003.jpg
                ... ...
            |--Test_Images/
                |--actinic_keratorsis_0032437.jpg
                ... ...
                |--carcinoma_0028542.jpg
                ... ...
                |--nevus_0000075.jpg
                ... ...
```

### 步骤 3

使用 Microsoft 的 Visual Object Tagging Tool (VoTT) 标注你自己的图像数据集。从以下链接下载并安装 VoTT 软件。

```
https://github.com/Microsoft/VoTT/releases
```

运行 VoTT 软件，并通过单击“新建项目”按钮创建一个新项目，如图 7.11 所示。

![](img/0af3630b4fb74ae50fd5239700832216_406_0.png)

然后你将被带到新的项目设置页面，如图 7.12 所示。在显示名称中输入 **Annotations**。然后单击“添加连接”按钮进行源连接。

然后你将被带到连接设置页面，如图 7.13 所示。选择 Skin Cancer 作为显示名称，选择 Local File System 作为提供程序，并选择 `TrainYourOwnYOLO/Data/Source_Images/Training_Images` 文件夹作为文件夹路径。单击绿色的“保存连接”按钮以保存设置。

这将使你返回到项目设置页面，如图 7.12 所示。为源连接和目标连接都选择 Skin Cancer。单击页面底部的绿色“保存项目”按钮以保存项目设置。

## 第三部分 ■ AI 应用 374

![](img/0af3630b4fb74ae50fd5239700832216_407_0.png)

图 7.12：VoTT 软件的新项目设置

![](img/0af3630b4fb74ae50fd5239700832216_407_1.png)

图 7.13：VoTT 软件创建新连接设置

接下来，你将被带到图像标注页面，如图7.14所示。这是最耗时的部分；只需浏览图像，选择并标注图像中的对象。在此示例中，标注了三种类型的皮肤癌对象。

![](img/0af3630b4fb74ae50fd5239700832216_408_0.png)

**图7.14：** 用于标注图像中对象的VoTT软件

## 步骤4

前往 `TrainYourOwnYOLO/1_Image_Annotation` 文件夹并运行Python程序，将标注转换为YOLO格式。

```bash
python Convert_to_YOLO_format.py
```

## 步骤5

前往 `TrainYourOwnYOLO/2_Training` 文件夹并运行以下Python程序以下载预训练的YOLOv3权重：

```bash
python Download_and_Convert_YOLO_weights.py
```

完成后，运行以下Python程序来训练你的YOLOv3模型：

```bash
python TrainYourOwnYOLO/2_Training/Train_YOLO.py
```

训练完成后，运行以下Python程序来测试你的YOLOv3模型。这将使用 `TrainYourOwnYOLO/Data/Source_Images/Test_Images` 文件夹中的图像来检测皮肤癌对象。

```python
python TrainYourOwnYOLO/3_Inference/Train_YOLO.py
```

> **练习7.19**

重复前面的步骤，创建你自己的对象数据集。运行程序并评论结果。

## 7.3.3 TensorFlow、Gluon和ImageAI

你也可以使用其他库或框架来训练自己的目标检测模型，例如TensorFlow、Gluon和ImageAI。

### TensorFlow

以下展示了如何使用TensorFlow来训练你自己的目标检测模型：

```
https://tensorflow-object-detection-api-tutorial.readthedocs.io/en/latest/training.html
https://neptune.ai/blog/how-to-train-your-own-object-detector-using-tensorflow-object-detection-api
```

> **练习7.20**

使用前面的链接，创建你自己的对象数据集，并训练你自己的TensorFlow目标检测模型。运行程序并评论结果。

### Gluon

以下展示了如何使用Gluon来训练你自己的目标检测模型：

```
https://cv.gluon.ai/build/examples_datasets/detection_custom.html
```

### ImageAI

以下展示了如何使用ImageAI来训练你自己的目标检测模型：

```
https://github.com/OlafenwaMoses/ImageAI/blob/master/imageai/Detection/Custom/CUSTOMVIDEODETECTION.md
```

## 练习7.21

按照前面链接中的说明，创建你自己的对象数据集，并训练你自己的ImageAI目标检测模型。运行程序并评论结果。

## 7.4 目标跟踪

图像中的目标检测简单直接。视频中的目标检测则另当别论。最简单的方法是逐帧执行目标检测。由于标准视频通常为每秒30帧，这种方法显然效率低下且繁琐。一种更优雅的方法是通过目标跟踪，这意味着你在第一帧中检测对象，然后在后续帧中简单地跟踪同一对象。在本节中，我们将展示如何使用OpenCV、YOLO和Gluon进行目标跟踪。

### 7.4.1 目标尺寸和距离检测

让我们首先从目标尺寸和距离检测开始。使用网络摄像头，你可以轻松检测目标尺寸、距离和速度。这在现实生活中可能有许多应用。图7.15展示了简单的相机成像系统以及物体高度（H）、物体距离（D）、图像高度（h）和焦距（f）之间的关系。

如果我们知道物体高度（H）、物体距离（D）和图像高度（h），我们就可以计算焦距（f）。一旦我们知道焦距（f），如果我们知道物体距离（D），我们就可以计算物体高度（H），或者如果我们知道物体高度（H），我们就可以计算物体距离（D）。

![](img/0af3630b4fb74ae50fd5239700832216_410_0.png)

图7.15：简单的相机成像系统以及物体高度（H）、物体距离（D）、图像高度（h）和焦距（f）之间的关系。

示例7.15展示了一个简单的Python程序，用于计算网络摄像头的焦距。它使用一张标准A4纸（210×297毫米）在1040毫米的距离处来计算相机焦距。

## 示例7.15 GETWEBCAMFOCALLENGTH.PY程序

```python
# 示例7.15
# 使用一张标准A4纸（210 x 297毫米），在1040毫米距离处，
# 计算相机焦距

import cv2
import imutils

# 横向A4纸尺寸（毫米）
paperHeight = 210
paperWidth = 297
# A4纸到相机的距离（毫米）
distance = 1040

def find_paper(image):
    x,y,w,h = -1, -1, -1, -1
    gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
    gray = cv2.GaussianBlur(gray, (5, 5), 0)

    mask  = cv2.Canny(gray, 35, 125)
    cv2.imshow('Mask', mask)
    #ret,mask = cv2.threshold(gray,127,255,0)
    contours, _ = cv2.findContours(mask, cv2.RETR_TREE, cv2.CHAIN_APPROX_NONE)
    if len(contours)>0:
        c = max(contours, key = cv2.contourArea)
        cv2.drawContours(image, [c], 0, (0, 255, 0), 3)
        area = cv2.contourArea(c)
        #print(area)
        c = cv2.boundingRect(c)
        x,y,w,h = int(c[0]), int(c[1]),int(c[2]),int(c[3])
    return x,y,w,h

def getFocalLength(image, KNOWN_DISTANCE, KNOWN_WIDTH):
    focalLength = -1
    x,y,w,h = find_paper(image)
    focalLength = (w * KNOWN_DISTANCE) / KNOWN_WIDTH
    return x,y,w,h, focalLength

# 从视频中捕获帧
cap = cv2.VideoCapture(0)
while True:
    # 从视频中读取帧
    ret, frame = cap.read()
    x,y,w,h, f = getFocalLength(frame, distance,paperWidth)

    if (f>0):
        cv2.rectangle(frame,(x,y),(x+w,y+h),(0,0,255),2)
        text = "宽度: {:0.1f} 高度: {:0.1f} 像素".format(w,h)
        cv2.putText(frame, text, (x, y-20), cv2.FONT_HERSHEY_SIMPLEX,
        0.5, (0,0,255), 2)
        text = "焦距: {:0.1f}毫米".format(f)
        cv2.putText(frame, text, (x, y-5), cv2.FONT_HERSHEY_SIMPLEX,
        0.5, (0,0,255), 2)

    # 在窗口中显示帧
    cv2.imshow('Webcam', frame)

    # 等待Esc键停止
    if cv2.waitKey(33) == 27:
        break

# 关闭已打开的摄像头
cap.release()

# 释放任何关联的内存使用
cv2.destroyAllWindows()
```

图7.16展示了程序的输出，包括检测到的A4纸掩码、以像素为单位的A4纸宽度和高度，以及以毫米为单位计算的焦距。

![](img/0af3630b4fb74ae50fd5239700832216_412_0.png)

**图7.16：** 检测到的A4纸掩码（左），以像素为单位的A4纸宽度和高度，以及以毫米为单位计算的焦距（右）

一旦你知道了网络摄像头的焦距，你就能计算出A4纸到网络摄像头的距离。
示例7.16展示了一个简单的Python程序，用于计算A4纸到网络摄像头的距离。

## 示例7.16 GETWEBCAMDISTANCE.PY程序

```python
# 示例7.16
# 使用一张标准A4纸（210 x 297毫米），在1040毫米距离处，
# 计算相机焦距

import cv2
import imutils

focalLength = 448 #毫米
# 横向A4纸尺寸（毫米）
paperHeight = 210
paperWidth = 297

def find_paper(image):
    x,y,w,h = -1, -1, -1, -1
    gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
    gray = cv2.GaussianBlur(gray, (5, 5), 0)

    mask  = cv2.Canny(gray, 35, 125)
    cv2.imshow('Mask', mask)
    #ret,mask = cv2.threshold(gray,127,255,0)
    contours, _ = cv2.findContours(mask, cv2.RETR_TREE, cv2.CHAIN_APPROX_NONE)
    if len(contours)>0:
        c = max(contours, key = cv2.contourArea)
        cv2.drawContours(image, [c], 0, (0, 255, 0), 3)
        area = cv2.contourArea(c)
        #print(area)
        c = cv2.boundingRect(c)
        x,y,w,h = int(c[0]), int(c[1]),int(c[2]),int(c[3])
    return x,y,w,h

def distance_to_camera(image, focalLength, KNOWN_WIDTH):
    x,y,w,h = find_paper(image)
    distance = (KNOWN_WIDTH * focalLength) / w
    return x,y,w,h, distance

# 从视频中捕获帧
cap = cv2.VideoCapture(0)
while True:
    # 从视频中读取帧
    ret, frame = cap.read()

    x,y,w,h, D = distance_to_camera(frame, focalLength, paperWidth)

    if (D>0):
        cv2.rectangle(frame, (x,y), (x+w,y+h), (0,0,255), 2)
        text = "宽度: {:0.1f} 高度: {:0.1f} 像素".format(w,h)
        cv2.putText(frame, text, (x, y-20), cv2.FONT_HERSHEY_SIMPLEX,
        0.5, (0,0,255), 2)
```

## 7.4.2 使用 OpenCV 进行目标跟踪

本节将讨论如何使用 OpenCV 进行目标跟踪。

### 使用 OpenCV 进行单目标跟踪

示例 7.17 展示了一个使用鼠标选择感兴趣区域（ROI）进行单目标跟踪的例子。该示例修改自 https://www.learnopencv.com/object-tracking-using-opencv-cpp-python/。它首先打开网络摄像头，读取一帧图像，等待你选择一个 ROI，然后使用 OpenCV 的跟踪器执行目标跟踪。此程序仅适用于单目标跟踪。

#### 示例 7.17 WEBCAM OBJECTTRACKING ROI.PY 程序

```python
# Example 7.17 webcam ObjectTracking ROI
# Modified based on:
# https://www.learnopencv.com/object-tracking-using-opencv-cpp-python/
import cv2
import sys

#OpenCV Trackers:
#tracker = cv2.TrackerBoosting_create()
tracker = cv2.TrackerMIL_create()
#tracker = cv2.TrackerKCF_create()
#tracker = cv2.TrackerTLD_create()
#tracker = cv2.TrackerMedianFlow_create()
#tracker = cv2.TrackerGOTURN_create()
#tracker = cv2.TrackerMOSSE_create()
#tracker = cv2.TrackerCSRT_create()

#Open Webcam and select a ROI box
video = cv2.VideoCapture(0)
ok, frame = video.read()
bbox = cv2.selectROI(frame, True)

# Initialize tracker with first frame and bounding box
ok = tracker.init(frame, bbox)

while True:
    ok, frame = video.read()
    # Start timer
    timer = cv2.getTickCount()

    if bbox is not None:
        ok, bbox = tracker.update(frame)
        # Calculate Frames per second (FPS)
        fps = cv2.getTickFrequency() / (cv2.getTickCount() - timer);
        # Draw bounding box
        if ok:
            p1 = (int(bbox[0]), int(bbox[1]))
            p2 = (int(bbox[0] + bbox[2]), int(bbox[1] + bbox[3]))
            cv2.rectangle(frame, p1, p2, (0,255,0), 2, 1)
        else :
            cv2.putText(frame, "Tracking failure detected", (100,80),
            cv2.FONT_HERSHEY_SIMPLEX, 0.75,(0,0,255),2)

        # Display FPS on frame
        cv2.putText(frame, "FPS : " + str(int(fps)), (100,50),
        cv2.FONT_HERSHEY_SIMPLEX, 0.75, (50,170,50), 2);
        # Display result
        cv2.imshow("Tracking", frame)
        # Exit if ESC pressed
        k = cv2.waitKey(1) & 0xff
        if k == 27 : break

video.release()
# close all windows
cv2.destroyAllWindows()
```

图 7.18 展示了上述程序的输出。在此例中，第一帧中选择了一个高尔夫球，并在后续帧中对其进行跟踪。该程序能够以每秒 14 帧的速度运行。

![](img/0af3630b4fb74ae50fd5239700832216_417_0.png)

**图 7.18：** 通过网络摄像头进行目标跟踪。在第一帧（左）中选择了一个高尔夫球，并在后续帧（右）中对其进行跟踪。

#### 练习 7.23

修改上述程序，尝试使用不同的 OpenCV 跟踪器。运行程序并评论结果。

以下是更多关于目标跟踪的示例：

- https://www.pyimagesearch.com/2018/07/23/simple-object-tracking-with-opencv/
- https://www.pyimagesearch.com/2018/07/30/opencv-object-tracking/
- https://learnopencv.com/object-tracking-using-opencv-cpp-python/

### 使用 OpenCV 进行多目标跟踪

示例 7.18 展示了一个使用鼠标选择感兴趣区域进行多目标跟踪的例子。该示例修改自 https://stackoverflow.com/questions/54730427/multi-object-tracking-initialization-in-opencv-using-multitracker-object。在此程序中，你按下 S 键在网络摄像头图像上选择一个 ROI，按下 R 键清除所有选择。

#### 示例 7.18 OBJECTOPENCV.PY 程序

```python
# Example 7.18 OpenCV multi-objects tracking
# Modified based on:
# https://stackoverflow.com/questions/54730427/multi-object-tracking-initialization-in-opencv-using-multitracker-object
# Worked for multi Object tracking
# This programe doesn't work for OpenCV > 4.5.0

import imutils
import cv2
from random import randint

trackerName = 'csrt'

OPENCV_OBJECT_TRACKERS = {
    "csrt": cv2.TrackerCSRT_create,
    "kcf": cv2.TrackerKCF_create,
    "boosting": cv2.TrackerBoosting_create,
    "mil": cv2.TrackerMIL_create,
    "tld": cv2.TrackerTLD_create,
    "medianflow": cv2.TrackerMedianFlow_create,
    "mosse": cv2.TrackerMOSSE_create
}

# initialize OpenCV's special multi-object tracker
trackers = cv2.MultiTracker_create()
cap = cv2.VideoCapture(0)

while cap.isOpened():

    ret, frame = cap.read()

    if frame is None:
        break

    frame = imutils.resize(frame, width=600)
    (success, boxes) = trackers.update(frame)

    # loop over the bounding boxes and draw them on the frame
    count = 1
    for box in boxes:
        (x, y, w, h) = [int(v) for v in box]
        cv2.rectangle(frame, (x, y), (x + w, y + h), (0, 255, 0), 2)
        cv2.putText(frame, str(count) , (x,y), cv2.FONT_HERSHEY_SIMPLEX, 0.75, (50,170,50), 2)
        print(count)
        count = count + 1
    cv2.imshow("Frame", frame)
    key = cv2.waitKey(1) & 0xFF

    # if the 's' key is selected, we are going to "select" a bounding
    # box to track
    if key == ord("s"):
        colors = []
        # select the bounding box of the object we want to track (make
        # sure you press ENTER or SPACE after selecting the ROI)
        box = cv2.selectROIs("Frame", frame, fromCenter=False,
                             showCrosshair=True)
        box = tuple(map(tuple, box))
        for bb in box:
            tracker = OPENCV_OBJECT_TRACKERS[trackerName]()
            trackers.add(tracker, frame, bb)

    # if you want to reset bounding box, select the 'r' key
    elif key == ord("r"):
        trackers.clear()
        trackers = cv2.MultiTracker_create()

        box = cv2.selectROIs("Frame", frame, fromCenter=False,
                            showCrosshair=True)
        box = tuple(map(tuple, box))
        for bb in box:
            tracker = OPENCV_OBJECT_TRACKERS[trackerName]()
            trackers.add(tracker, frame, bb)

    elif key == ord("q"):
        break
cap.release()
cv2.destroyAllWindows()
```

图 7.19 展示了上述程序的输出。运行程序时，按下 s 键冻结视频，选择一个高尔夫球的区域（顶部），按下 Enter 键，选择另一个高尔夫球的区域（中部），按下 Enter 键，然后按下 Esc 键开始跟踪（底部）。你也可以按下 s 键重置选择。

### 7.4.2 使用 YOLOv4 和 DeepSORT 进行目标跟踪

你也可以使用 YOLO 实现目标跟踪。以下链接展示了一个使用 YOLOv4 实现的有趣目标跟踪项目，称为 DeepSORT：

https://github.com/theAIGuysCode/yolov4-deepsort

YOLOv4 是一种最先进的目标检测算法。DeepSORT 基于 YOLOv4 的输出构建，能够创建一个高精度的目标跟踪器。
一个名为 `YOLOv4_DeepSORT.ipynb` 的 IPython notebook 已经创建，你可以将其上传到 Google Colab 进行尝试。
示例 7.19 突出显示了部分代码。它首先将 DeepSORT 项目克隆到你的 Google Colab 并安装所有必需的库。下载 YOLOv4 权重文件，将其放入 `/yolov4-deepsort/data/` 目录，将其转换为 TensorFlow 模型，然后在一个名为 `car.mp4` 的视频上运行 DeepSORT 目标跟踪器。结果保存在一个名为 `car.avi` 的文件中。该代码也支持 YOLOv4 tiny 权重；只需下载 tiny 权重并遵循相同的过程。结果保存在一个名为 `car.avi` 的文件中。视频文件 `car.mp4` 也来自 www.pexels.com。

距离：{:0.1f}mm".format(D)
cv2.putText(frame, text, (x, y-5), cv2.FONT_HERSHEY_SIMPLEX,
0.5, (0,0,255), 2)

# 在窗口中显示帧
cv2.imshow('Webcam', frame)

# 等待 Esc 键停止
if cv2.waitKey(33) == 27:
    break

# 关闭已打开的摄像头
cap.release()

# 释放任何关联的内存使用
cv2.destroyAllWindows()
```

图 7.17 展示了上述程序的两个示例输出，包括检测到的 A4 纸掩码、以像素为单位的 A4 纸宽度和高度，以及计算出的 A4 纸到网络摄像头的距离（以毫米为单位）。

![](img/0af3630b4fb74ae50fd5239700832216_414_0.png)

**图 7.17：** 检测到的 A4 纸掩码（左），以像素为单位的 A4 纸宽度和高度，以及计算出的 A4 纸到网络摄像头的距离（以毫米为单位）（右）

#### 练习 7.22

修改前面的两个程序，使其能够处理圆形物体。运行程序并评论结果。

你可以从以下网站找到更多关于检测物体尺寸、距离和相机焦距的详细信息：

- http://emaraic.com/blog/distance-measurement
- https://www.pyimagesearch.com/2015/01/19/find-distance-camera-objectmarker-using-python-opencv/
- https://www.pyimagesearch.com/2016/04/04/measuring-distance-between-objects-in-an-image-with-opencv/

## 第7章 ■ 目标检测与图像分割 389

![](img/0af3630b4fb74ae50fd5239700832216_420_0.png)

图7.19：通过网络摄像头进行多目标跟踪。选择了两个高尔夫球（顶部和中部）并进行了跟踪（底部）。

## 示例7.19 YOLOV4 DEEPSORT.IPYNB程序

```
# Example 7.19 YOLOv4_DeepSORT on Google Colab
#https://github.com/theAIGuysCode/yolov4-deepsort
#!git clone https://github.com/theAIGuysCode/yolov4-deepsort
!git clone https://github.com/PerryXiao2015/yolov4-deepsort

# TensorFlow GPU
!pip install -r requirements-gpu.txt

!curl -L "https://drive.google.com/u/0/uc?export=download&confirm=T6-x&id=1cewMfusmpjYWbrnuJRuKhPMwRe_b9PaT" > yolov4.weights

!mv yolov4.weights /content/yolov4-deepsort/data/

# Convert darknet weights to tensorflow model
!python save_model.py --model yolov4

# Run yolov4 deep sort object tracker on video
!python object_tracker.py --video ./data/video/car.mp4 --output ./outputs/car.avi --model yolov4

# Run yolov4 deep sort object tracker on webcam (set video flag to 0)
#!python object_tracker.py --video 0 --output ./outputs/webcam.avi --model yolov4

!wget https://github.com/AlexeyAB/darknet/releases/download/darknet_yolo_v4_pre/yolov4-tiny.weights
!mv yolov4-tiny.weights /content/yolov4-deepsort/data/

import os
os.environ["CUDA_VISIBLE_DEVICES"] = "1"
from google.colab.patches import cv2_imshow
#cv2_imshow(img)

# save yolov4-tiny model
!python save_model.py --weights ./data/yolov4-tiny.weights --output ./checkpoints/yolov4-tiny-416 --model yolov4 --tiny

# Run yolov4-tiny object tracker
!python object_tracker.py --weights ./checkpoints/yolov4-tiny-416 --model yolov4 --video ./data/video/cars.mp4 --output ./outputs/cartiny.avi --tiny
```

图7.20展示了上述程序的视频跟踪结果输出。如你所见，它可以识别并跟踪不同的汽车；从每个汽车框中心延伸出的跟踪尾迹显示了汽车在画面内的相对运动。

![](img/0af3630b4fb74ae50fd5239700832216_422_0.png)

图7.20：YOLOv4-DeepSORT项目的视频跟踪结果
(来源：https://colab.research.google.com/drive/1EnaiYUrH-M8ZDKJPCX_D7_9tNziPICf0)

## 练习7.24

根据前面的信息，尝试在你自己的视频上运行DeepSORT项目程序。评论结果。

### 7.4.3 使用Gluon进行目标跟踪

你也可以使用Gluon库进行目标跟踪；更多信息请参见以下链接。

```
https://cv.gluon.ai/build/examples_tracking/index.html
```

### 7.5 图像分割

图像分割对许多应用都很重要。图像分割可分为图像语义分割和图像实例分割。*图像语义分割*是找出每个像素属于哪个物体类别。
*图像实例分割*与图像语义分割类似，但更进一步；它不仅识别每个像素属于哪个物体类别，还识别每个像素属于哪个物体实例。

图7.21展示了图像语义分割和图像实例分割之间的区别。

![](img/0af3630b4fb74ae50fd5239700832216_423_0.png)

当应用语义分割时，所有的梨都属于同一类别，因此被着以相同的颜色。在实例分割中，它更进一步；不同的梨属于不同的实例，因此被着以不同的颜色。

### 7.5.1 图像语义分割与图像实例分割

本节涵盖用于图像语义分割和图像实例分割的不同工具。

### PexelLib

PexelLib是一个Python库，可以执行目标检测、图像语义分割和图像实例分割；参见 https://github.com/ayoolaolafenwa/PixelLib。

示例7.20是一个图像语义分割示例。你需要从 https://github.com/ayoolaolafenwa/PixelLib/releases/download/1.1/deeplabv3_xception_tf_dim_ordering_tf_kernels.h5 下载DeepLab V3 Xception模型库。

```python
#Example 7.20 Pixellib Semantic Segmentation
#pip install pixellib
import pixellib
from pixellib.semantic import semantic_segmentation
import cv2

segment_image = semantic_segmentation()
segment_image.load_pascalvoc_model("deeplabv3_xception_tf_dim_ordering_tf_kernels.h5")

f = "city0.jpeg"
segment_image.segmentAsPascalvoc(f, output_image_name = "output.jpg",
overlay = True)
image = cv2.imread(f)
cv2.imshow("Original", image)
output = cv2.imread("output.jpg")
cv2.imshow("Semantic Segment", output)
```

## 练习7.25

修改前面的程序，尝试不同的图像。运行程序并评论结果。

你也可以在网络摄像头或视频文件上应用语义分割，如示例7.21所示。如你所见，在网络摄像头和视频上应用语义分割相当慢。

## 示例7.21 PIXELLIB SEMANTIC WEBCAM.PY程序

```python
#Example 7.21 Pixellib Semantic Segmentation - Webcam Feed
#Model download
#https://github.com/ayoolaolafenwa/PixelLib/releases/download/1.1/deeplabv3_xception_tf_dim_ordering_tf_kernels.h5

import pixellib
from pixellib.semantic import semantic_segmentation
import cv2

capture = cv2.VideoCapture(0)
segment_video = semantic_segmentation()
segment_video.load_pascalvoc_model("deeplabv3_xception_tf_dim_ordering_tf_kernels.h5")
#Webcam
segment_video.process_camera_pascalvoc(capture, overlay = True,
frames_per_second= 15, output_video_name="output_video.mp4", show_
frames= True,frame_name= "frame", check_fps = True)
#Video
#segment_video.process_video("cityscene.mp4", show_bboxes = True,
frames_per_second= 15, output_video_name="output_video.mp4")
```

## 练习7.26

修改前面的程序，先尝试在网络摄像头运行；然后尝试在视频文件上运行。运行程序并评论结果。

示例7.22展示了前面网络摄像头示例的一个不同版本。在这个示例中，它从网络摄像头逐帧处理，将结果保存到文件中。然后加载文件并显示文件。正如你将看到的，这种方法甚至更慢。

## 示例7.22 PIXELLIB SEMANTIC WEBCAM 2.PY程序

```python
import pixellib
from pixellib.semantic import semantic_segmentation
import cv2

segment_frame = semantic_segmentation()
segment_frame.load_pascalvoc_model("deeplabv3_xception_tf_dim_ordering_tf_kernels.h5")

cap = cv2.VideoCapture(0)
count = 0
while True:
    ret, frame = cap.read()
    outfile = str(count) + ".jpg"
    segment_frame.segmentFrameAsPascalvoc(frame, output_frame_name=outfile, overlay = True)
    image = cv2.imread(outfile)
    cv2.imshow("Semantic Segmentation",image)
    count = count + 1
    k = cv2.waitKey(1) & 0xff
    if k == 27 :
        break
cap.release()
cv2.destroyAllWindows()
```

示例7.23是一个使用PixelLib的图像实例分割示例。

## 示例7.23 PIXELLIB INSTANCE SEGMENT.PY程序

```python
#Example 7.23 Pixellib Instance Segment
#pip install pixellib
import pixellib
from pixellib.instance import instance_segmentation
import cv2

segment_frame = instance_segmentation()
segment_frame.load_model("mask_rcnn_coco.h5")

image = cv2.imread("strawberrys2.jpeg")
cv2.imshow("Original", image)

segmask, output =segment_frame.segmentFrame(image)
cv2.imshow("Instance Segment", output)
```

示例7.24是前面图像实例分割示例的网络摄像头版本。

## 示例7.24 PIXELLIB INSTANCE WEBCAM.PY程序

```python
#Example 7.24 Pixellib Instance Webcam Feed
import time
import pixellib
from pixellib.instance import instance_segmentation
import cv2

segment_frame = instance_segmentation()
segment_frame.load_model("mask_rcnn_coco.h5")

capture = cv2.VideoCapture(0)
while True:
    start = time.time()
    ret, frame = capture.read()
    segmask, output =segment_frame.segmentFrame(frame)
    # Display result
    cv2.imshow("Webcam", output)

    # Exit if ESC pressed
    k = cv2.waitKey(1) & 0xff
    if k == 27 :
        break
    end = time.time()
    print(f"Inference Time: {end-start:.2f}seconds")
```

## 练习7.27

修改前面的程序，尝试不同的实例分割模型。运行程序并评论结果。

PixelLib 的主要优势之一是其简洁性。你只需使用 PixelLib 编写七行代码，就能构建自己的自定义训练目标检测器；详情请参阅以下链接。

```
https://github.com/ayoolaolafenwa/PixelLib#Custom-Training-with-7-Lines-of-Code
```

## Detectron2

Facebook 的 Detectron2 是另一个流行的图像分割库。Detectron2 基于 PyTorch 框架。它还提供了一个 Google Colab 笔记本文件供你尝试；详情请参阅以下链接。

```
https://github.com/facebookresearch/detectron2
https://colab.research.google.com/drive/16jcaJoc6bCFAQ96jDe2HwtXj7BMD_-m5
```

## Gluon CV

另一个强大的深度学习框架是 Gluon CV，它可以执行一系列任务，包括图像分割和目标检测。Gluon 的 GitHub 网站请参阅以下链接。

```
https://github.com/gluon-api/gluon-api
```

以下链接展示了 Gluon 在 Mxnet 上的文档站点。

```
https://gluon.mxnet.io/
```

以下链接展示了 Gluon 在语义分割方面的示例。

```
https://cv.gluon.ai/build/examples_segmentation/index.html
```

以下链接展示了 Gluon 在实例分割方面的示例。

```
https://cv.gluon.ai/build/examples_instance/index.html
```

Gluon 还发布了一本名为 *Dive into Deep Learning* 的开源教科书，涵盖了深度学习的各个方面；详情请参阅以下网站。

```
https://d2l.ai/
```

### 7.5.2 K-means 聚类图像分割

K-means 聚类是另一种流行的图像分割技术。它通过最小化所有点与聚类中心之间的平方距离之和，将图像像素分组到不同的簇中。

示例 7.25 展示了使用 K-means 聚类进行图像分割的一些简单代码。

## 示例 7.25 THE KMEANS_IMAGE.PY 程序

```
#示例 7.25 用于图像分割的 K-means 聚类
import numpy as np
import matplotlib.pyplot as plt
import cv2

# 加载图像并更改 RGB 颜色
image = cv2.imread('strawberry.jpeg')
cv2.imshow('Original',image)
image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

# 重塑图像并转换为浮点类型
pixel_vals = np.float32(image.reshape((-1,3)))

# 算法停止的标准：100 次迭代或 85% 准确率
criteria = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 100, 0.85)

# 使用 3 个簇和随机初始中心进行 K-means 聚类
k = 3
retval, labels, centers = cv2.kmeans(pixel_vals, k, None, criteria, 10, cv2.KMEANS_RANDOM_CENTERS)

# 将数据转换为 8 位值
centers = np.uint8(centers)
segmented_data = centers[labels.flatten()]

# 将数据重塑为原始图像尺寸
segmented_image = segmented_data.reshape((image.shape))
segmented_image = cv2.cvtColor(segmented_image, cv2.COLOR_RGB2BGR)
cv2.imshow('Segmented', segmented_image)
```

图 7.22 展示了上述程序的输出，包括原始图像（上）和使用 K-means 聚类分割后的图像（下）。

## 练习 7.28

修改上述程序，尝试 K-means 聚类中的不同参数和不同的图像。运行程序并评论结果。

![](img/0af3630b4fb74ae50fd5239700832216_429_0.png)

**图 7.22：** 使用 K-means 聚类的原始图像（上）和分割后的图像（下）

### 7.5.3 分水岭图像分割

在图像处理中，分水岭是一种用于处理灰度图像的算法。它将图像灰度视为地形图，其中亮度代表高度。分水岭算法找到山脊线，然后用于将图像分割成不同的区域。在本节中，我们将展示如何使用 OpenCV 库和 Scikit-image 库进行分水岭图像分割。更多详情，请参阅以下内容：

- OpenCV 库
  https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_imgproc/py_watershed/py_watershed.html
- Scikit-image 库
  https://scikit-image.org/docs/stable/index.html

示例 7.26 展示了一个使用 OpenCV 库的简单分水岭图像分割示例。

## 示例 7.26 THE WATERSHED DEMO.PY 程序

```
#示例 7.26 使用 OpenCV 的分水岭图像分割
# 基于以下内容修改：
# https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_imgproc/py_watershed/py_watershed.html

import numpy as np
import cv2
from matplotlib import pyplot as plt
import urllib.request as urllibib
#from urllib.request import Request, urlopen

#通过 url 获取图像
#req = urllibib.Request('https://opencv-python-tutroals.readthedocs.io/en/latest/_images/water_coins.jpg', headers={'User-Agent': 'Mozilla/5.0'})
#req = urllibib.Request('https://images.wisegeek.com/skin-mole.jpg', headers={'User-Agent': 'Mozilla/5.0'})
#req = urllibib.Request('http://www.anti-aging-skin-care-illusions.com/images/Dry-Skin.jpg', headers={'User-Agent': 'Mozilla/5.0'})

#req = urllibib.Request('https://jooinn.com/images/human-skin-4.jpg', headers={'User-Agent': 'Mozilla/5.0'})
#req = urllibib.Request('https://images.pexels.com/photos/4046561/pexels-photo-4046561.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=650&w=940', headers={'User-Agent': 'Mozilla/5.0'})
req = urllibib.Request('https://images.pexels.com/photos/4046567/pexels-photo-4046567.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=650&w=940', headers={'User-Agent': 'Mozilla/5.0'})
#req = urllibib.Request('https://images.pexels.com/photos/2709386/pexels-photo-2709386.jpeg?auto=compress&cs=tinysrgb&dpr=3&h=750&w=1260', headers={'User-Agent': 'Mozilla/5.0'})
#req = urllibib.Request('https://images.pexels.com/photos/2683373/pexels-photo-2683373.jpeg?auto=compress&cs=tinysrgb&dpr=1&w=500', headers={'User-Agent': 'Mozilla/5.0'})
#req = urllibib.Request('https://images.pexels.com/photos/952360/pexels-photo-952360.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=650&w=940', headers={'User-Agent': 'Mozilla/5.0'})

resp = urllibib.urlopen(req)

image = np.asarray(bytearray(resp.read()), dtype="uint8")
img = cv2.imdecode(image, cv2.IMREAD_COLOR)
img = cv2.resize(img, (520,480), interpolation = cv2.INTER_AREA)

cv2.imshow('Original',img)
gray = cv2.cvtColor(img,cv2.COLOR_BGR2GRAY)
ret, thresh = cv2.threshold(gray,127,255,cv2.THRESH_BINARY_INV+cv2.THRESH_OTSU)
```

```
#thresh = cv2.adaptiveThreshold(gray,255,cv2.ADAPTIVE_THRESH_MEAN_C,
    cv2.THRESH_BINARY,11,2)
#thresh = cv2.adaptiveThreshold(gray,255,cv2.ADAPTIVE_THRESH_
    GAUSSIAN_C, cv2.THRESH_BINARY,11,2)

cv2.imshow('Thresh',thresh)

# 去噪
kernel = np.ones((3,3),np.uint8)
opening = cv2.morphologyEx(thresh,cv2.MORPH_OPEN,kernel,
    iterations = 2)

# 确定背景区域
sure_bg = cv2.dilate(opening,kernel,iterations=3)
cv2.imshow('Sure BG',sure_bg)

# 寻找确定的前景区域
dist_transform = cv2.distanceTransform(opening,cv2.DIST_L2,5)
ret, sure_fg = cv2.threshold(dist_transform,0.7*dist_transform
    .max(),255,0)
cv2.imshow('Sure FG',sure_fg)
# 寻找未知区域
sure_fg = np.uint8(sure_fg)
unknown = cv2.subtract(sure_bg,sure_fg)

# 标记连通区域
ret, markers = cv2.connectedComponents(sure_fg)

# 为所有标签加一，使确定的背景不是 0，而是 1
markers = markers+1

# 现在，将未知区域标记为零
markers[unknown==255] = 0


markers = cv2.watershed(img,markers)
img[markers == -1] = [255,0,0]
cv2.imshow('Watershed',img)
```

图 7.23 展示了原始图像。
图 7.24 展示了使用 OpenCV 分水岭图像分割的普通阈值（左）和分割后的图像（右）。我们在示例中选择了一张皮肤图像，以展示使用不同阈值技术进行分水岭图像分割的效果。
图 7.25 展示了使用 OpenCV 分水岭图像分割的自适应阈值（左）和分割后的图像（右）。

![](img/0af3630b4fb74ae50fd5239700832216_432_0.png)

**图 7.23：** 用于 Scikit 分水岭图像分割的原始图像

![](img/0af3630b4fb74ae50fd5239700832216_432_1.png)

**图 7.24：** 使用 OpenCV 分水岭图像分割的普通阈值（左）和分割后的图像（右）

图 7.26 展示了使用 OpenCV 分水岭图像分割的高斯阈值（左）和分割后的图像（右）。

## 练习 7.29

修改上述程序，尝试不同的阈值方法和不同的图像。运行程序并评论结果。

## 400 第三部分 ■ AI 应用

![](img/0af3630b4fb74ae50fd5239700832216_433_0.png)

图 7.25：使用 OpenCV 分水岭图像分割得到的自适应阈值（左）和分割图像（右）

![](img/0af3630b4fb74ae50fd5239700832216_433_1.png)

图 7.26：使用 OpenCV 分水岭图像分割得到的高斯阈值（左）和分割图像（右）

示例 7.27 是一个使用 Scikit-image 库进行的简单分水岭图像分割。

### 示例 7.27 SCIKIT WATERSHED.PY 程序

```python
#Example 7.27 Watershed Image Segmentation with using Scikit-image
import numpy as np
from skimage import data, util, filters, color
from skimage.segmentation import watershed
import matplotlib.pyplot as plt
import cv2

image = cv2.imread('skin.jpeg',0)
edges = filters.sobel(image)

grid = util.regular_grid(image.shape, n_points=200)

seeds = np.zeros(image.shape, dtype=int)
seeds[grid] = np.arange(seeds[grid].size).reshape(seeds[grid].shape) + 1

w0 = watershed(edges, seeds)

image0 = color.label2rgb(w0, image, bg_label=-1)
cv2.imshow('Classical watershed', image0)
```

图 7.27 展示了使用 Scikit-image 库进行图像分割的结果，其中 `util.regular_grid()` 函数使用了 200 个点。

![](img/0af3630b4fb74ae50fd5239700832216_434_0.png)

**图 7.27：** 使用 Scikit-image 分水岭图像分割得到的分割图像

### 练习 7.30

修改前面的程序，尝试在 `util.regular_grid()` 函数中使用不同的点数，并尝试不同的图像。运行程序并评论结果。

示例 7.28 是前面使用 Scikit-image 库的简单分水岭图像分割的网络摄像头版本。

```python
# Example 7.28 Scikit Watershed Webcam
import numpy as np
from skimage import data, util, filters, color
from skimage.segmentation import watershed
import matplotlib.pyplot as plt
import cv2

cap = cv2.VideoCapture(0)
while True:
    ret, frame = cap.read()
    image = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

    edges = filters.sobel(image)

    grid = util.regular_grid(image.shape, n_points=468)

    seeds = np.zeros(image.shape, dtype=int)
    seeds[grid] = np.arange(seeds[grid].size).reshape(seeds[grid].shape) + 1

    w0 = watershed(edges, seeds)

    image0 = color.label2rgb(w0, image, bg_label=-1)
    cv2.imshow('Classical watershed', image0)

    if cv2.waitKey(25) & 0xFF == ord('q'):
        cap.release()
        cv2.destroyAllWindows()
        break
```

示例 7.29 是一个使用 Scikit-image 库的简单分水岭图像分割。完整代码保存在名为 `plot_watershed.ipynb` 的文件中。最简单的运行方式是从 Google Colab 运行。

```python
#Example 7.29 plot_watershed with Scikit-image
#import necessary packages
import numpy as np
import urllib.request as urllib
import cv2
import matplotlib.pyplot as plt
from scipy import ndimage as ndi
from skimage.segmentation import watershed
from skimage.feature import peak_local_max

#get image by url
#resp = urllib.urlopen("https://jooinn.com/images/human-skin-4.jpg")

image = np.asarray(bytearray(resp.read()), dtype="uint8")
image = cv2.imdecode(image, cv2.IMREAD_COLOR)

#show image
#cv2.imshow("Image", image)

image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
thresh = cv2.adaptiveThreshold(gray,255,cv2.ADAPTIVE_THRESH_MEAN_C,
    cv2.THRESH_BINARY,11,2)

# Now we want to separate the two objects in image
# Generate the markers as local maxima of the distance to the background
distance = ndi.distance_transform_edt(thresh)
coords = peak_local_max(distance, footprint=np.ones((3, 3)),
    labels=gray)
mask = np.zeros(distance.shape, dtype=bool)
mask[tuple(coords.T)] = True
markers, _ = ndi.label(mask)
labels = watershed(-distance, markers, mask=thresh)

fig, axes = plt.subplots(ncols=3, figsize=(9, 3), sharex=True,
    sharey=True)
ax = axes.ravel()

ax[0].imshow(image_rgb, cmap=plt.cm.gray)
ax[0].set_title('Overlapping objects')
ax[1].imshow(-distance, cmap=plt.cm.gray)
ax[1].set_title('Distances')
ax[2].imshow(labels, cmap=plt.cm.nipy_spectral)
ax[2].set_title('Separated objects')

for a in ax:
    a.set_axis_off()

fig.tight_layout()
plt.show()
```

![](img/0af3630b4fb74ae50fd5239700832216_437_0.png)

图 7.28：`plot_watershed.ipynb` 文件的 Google Colab 输出

图 7.28 展示了 `plot_watershed.ipynb` 文件的 Google Colab 输出。

示例 7.30 是一个使用 PoreSpy 库 (https://github.com/PMEAL/porespy) 中的 SNOW 滤波器进行的简单分水岭图像分割。PoreSpy 是一个流行的库，用于从多孔材料的 3D 图像中提取信息。

### 示例 7.30 PORESPY SNOW.PY 程序

```python
#Example 7.30 Image segmentation by using SNOW filter from Porespy
#https://www.researchgate.net/post/Watershed-segmentation-implementation-using-scikit-image
#pip install porespy
import porespy as ps
import os
import matplotlib.pyplot as plt
import cv2
import numpy as np

# Import image
file="blueberrys.jpeg"
gray= cv2.imread(file,0)
plt.imshow(gray)
plt.show()
#ret,thresh = cv2.threshold(gray,164,255,cv2.THRESH_BINARY)
thresh = cv2.adaptiveThreshold(gray,255,cv2.ADAPTIVE_THRESH_MEAN_C,
    cv2.THRESH_BINARY,11,2)

#cv2.imshow('Thresh',thresh)
plt.imshow(thresh)
plt.show()
# Perform SNOW on Binarized image
watershed = ps.filters.snow_partitioning(thresh > 0, randomize=True,
                                        return_all=True)

# Display and Load
plt.imshow(watershed.regions)
plt.show()
```

图 7.29 展示了使用 SNOW 滤波器进行分水岭分割的输出。

## 7.6 背景移除

在 2020 年的 COVID-19 大流行期间，许多人被迫在家工作。Zoom、Microsoft Teams、WebEx、Google Meet 等在线会议工具因此变得流行起来。在线会议软件的功能之一是能够设置背景。在本节中，我们将向您展示如何使用 Python 移除背景和设置背景。

### 7.6.1 使用 OpenCV 进行背景移除

示例 7.31 展示了一些使用 OpenCV 进行背景减除的简单代码。OpenCV 提供了三种不同的背景减除器；您可以尝试看看哪一种适用于您的视频。参见图 7.30。

## 406 第三部分 ■ AI 应用

![](img/0af3630b4fb74ae50fd5239700832216_439_0.png)

![](img/0af3630b4fb74ae50fd5239700832216_439_1.png)

![](img/0af3630b4fb74ae50fd5239700832216_439_2.png)

图 7.29：使用 SNOW 滤波器进行分水岭分割的输出。顶部是原始灰度图像，中间是对应的阈值图像，底部是分割后的图像。

## 示例 7.31 BACKGROUNDSUBTRACTIONOPENCV.PY 程序

```python
#Example 7.31 OpenCV Background Subtractor

# importing libraries
import numpy as np
import cv2

# creating background subtractor object
fgbg = cv2.bgsegm.createBackgroundSubtractorMOG();
#fgbg = cv2.createBackgroundSubtractorMOG2();
#fgbg = cv2.bgsegm.createBackgroundSubtractorGMG();

#cap = cv2.VideoCapture(0);
cap = cv2.VideoCapture('vtest.avi')

while(1):
    # read frames
    ret, img = cap.read();
    fgmask = fgbg.apply(img);
    output = cv2.bitwise_and(img, img, mask=fgmask)

    cv2.imshow("Video", output)

    k = cv2.waitKey(30) & 0xff;
    if k == 27:
        break;

cap.release();
cv2.destroyAllWindows();
```

## 练习 7.31

修改前面的程序，尝试不同的背景移除方法，并尝试不同的图像。运行程序并评论结果。

移除视频背景后，您还可以添加新的背景。示例 7.32 是前面代码的修订版本；它从图像文件读取背景并将其设置为视频背景。参见图 7.31。

## 408 第三部分 ■ AI 应用

![](img/0af3630b4fb74ae50fd5239700832216_441_0.png)

![](img/0af3630b4fb74ae50fd5239700832216_441_1.png)

**图 7.30：** 背景减除程序的输出。顶部是原始视频，底部是移除背景后的视频。

## 示例 7.32 BACKGROUNDSUBTRACTIONOPENCV1.PY 程序

```python
#Example 7.32 OpenCV Background Subtractor

# importing libraries
import numpy as np
import cv2

# creating background subtractor object
fgbg = cv2.bgsegm.createBackgroundSubtractorMOG();
#fgbg = cv2.createBackgroundSubtractorMOG2();
#fgbg = cv2.bgsegm.createBackgroundSubtractorGMG();
# Kernel for denoise
kernel = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (3, 3));

#cap = cv2.VideoCapture(0);
cap = cv2.VideoCapture('vtest.avi')
bg=cv2.imread("londoneye.jpg")
while(1):
    # read frames
    ret, img = cap.read();
    fgmask = fgbg.apply(img);
    fgmask = cv2.morphologyEx(fgmask, cv2.MORPH_OPEN, kernel);
    output = cv2.bitwise_and(img, img, mask=fgmask)
    #Change the background========================================
    height,width,depth = output.shape
    dim = (width, height)
    bg = cv2.resize(bg, dim, interpolation = cv2.INTER_AREA)
    fgmask1a = cv2.bitwise_not(fgmask)
    bg2 = cv2.bitwise_and(bg, bg, mask=fgmask1a)
    output = cv2.add(output,bg2)
    cv2.imshow("Video", output)

    k = cv2.waitKey(30) & 0xff;
    if k == 27:
        break;

cap.release();
cv2.destroyAllWindows();
```

示例 7.33 是一个评估不同 OpenCV 背景减除方法效果的例子。参见图 7.32 和图 7.33。

410 第三部分 ■ AI 应用

![](img/0af3630b4fb74ae50fd5239700832216_443_0.png)

图 7.31：重置背景后的背景减除程序输出

## 示例 7.33 BACKGROUNDSUBTRACTIONOPENCV2 程序

```python
# https://www.geeksforgeeks.org/background-subtraction-opencv/?ref=rp
# OpenCV Background Subtraction
# Worked on TensorFlow 2.0 23/10/2020

# importing libraries
import numpy as np
import cv2

# creating object
fgbg1 = cv2.bgsegm.createBackgroundSubtractorMOG();
fgbg2 = cv2.createBackgroundSubtractorMOG2();
fgbg3 = cv2.bgsegm.createBackgroundSubtractorGMG();
# Kernel for denoise
kernel = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (3, 3));

#Create a tracker bars========================================
def nothing(x):
    # any operation
    pass
cv2.namedWindow("Trackbars")
cv2.createTrackbar("Alpha", "Trackbars", 4, 10, nothing)

# capture frames from a camera  or a video ====================
#cap = cv2.VideoCapture(0);
cap = cv2.VideoCapture('vtest.avi')
#load background image
bg = cv2.imread("bg.jpg")
#cv2.imshow("background", bg)
while(1):
    # read frames
    ret, img = cap.read();

    # apply mask for background subtraction ==========================
    fgmask1 = fgbg1.apply(img);
    fgmask2 = fgbg2.apply(img);
    fgmask3 = fgbg3.apply(img);

    # apply transformation to remove noise ===========================
    fgmask4 = cv2.morphologyEx(fgmask3, cv2.MORPH_OPEN, kernel);

    #Bitwise AND the image and mask
    output = cv2.bitwise_and(img, img, mask=fgmask1)
    #Change the background============================================
    height,width,depth = output.shape
    dim = (width, height)
    # resize background image
    bg = cv2.resize(bg, dim, interpolation = cv2.INTER_AREA)
    fgmask1a = cv2.bitwise_not(fgmask1)
    bg2 = cv2.bitwise_and(bg, bg, mask=fgmask1a)

    alpha=cv2.getTrackbarPos("Alpha", "Trackbars")/10
    output2 = cv2.addWeighted(output,alpha,bg2,1-alpha,0)
    output3 = cv2.add(output,bg2)

    #Display the images ===============================================
    res1 = np.hstack((fgmask1, fgmask2,fgmask3, fgmask4))
    res2 = np.hstack((img, output,output2,output3))

    cv2.namedWindow("Mask", 0)
    cv2.resizeWindow("Mask", 640, 480)
    cv2.imshow("Mask", res1)

    cv2.namedWindow("Video", 0)
    cv2.resizeWindow("Video", 640, 480)
    cv2.imshow("Video", res2)

    k = cv2.waitKey(30) & 0xff;
    if k == 27:
        break;

cap.release();
cv2.destroyAllWindows();
```

412 第三部分 ■ AI 应用

![](img/0af3630b4fb74ae50fd5239700832216_445_0.png)

图 7.32：用于调整的滑块

![](img/0af3630b4fb74ae50fd5239700832216_445_1.png)

![](img/0af3630b4fb74ae50fd5239700832216_445_2.png)

图 7.33：重置背景后的背景减除程序输出

示例 7.34 是另一种使用 OpenCV 进行背景移除的方法。在这种情况下，它首先使用阈值将彩色图像转换为黑白图像，然后使用 `cv.findContours()` 方法查找图像的轮廓，接着使用 `cv.copyMakeBorder()` 方法在轮廓周围创建边框。最后，它基于这些边框移除背景。参见图 7.34。

## 示例 7.34 BGREMOVAL.PY 程序

```python
# Example 7.34 BGRemoval with OpenCV
import cv2 as cv

def remove_background(image, thresh, scale_factor=.25, kernel_range=range(1, 15), border=None):
    gray = cv.cvtColor(image, cv.COLOR_BGR2GRAY)

    im_bw = cv.threshold(gray, thresh, 255, cv.THRESH_BINARY)[1]
    im_bw_inv = cv.bitwise_not(im_bw)

    contour, _ = cv.findContours(im_bw_inv, cv.RETR_CCOMP, cv.CHAIN_APPROX_SIMPLE)
    for cnt in contour:
        cv.drawContours(im_bw_inv, [cnt], 0, 255, -1)

    nt = cv.bitwise_not(im_bw)
    im_bw_inv = cv.bitwise_or(im_bw_inv, nt)

    border = border or kernel_range[-1]

    small = cv.resize(im_bw_inv, None, fx=scale_factor, fy=scale_factor)
    bordered = cv.copyMakeBorder(small, border, border, border, border, cv.BORDER_CONSTANT)

    for i in kernel_range:
        kernel = cv.getStructuringElement(cv.MORPH_ELLIPSE, (2*i+1, 2*i+1))
        bordered = cv.morphologyEx(bordered, cv.MORPH_CLOSE, kernel)

    unbordered = bordered[border: -border, border: -border]
    mask = cv.resize(unbordered, (image.shape[1], image.shape[0]))
    fg = cv.bitwise_and(image, image, mask=mask)
    return fg

img = cv.imread('person_football.jpeg')
cv.imshow('image', img)
nb_img = remove_background(img, 100)
cv.imshow('bg rm', nb_img)
```

![](img/0af3630b4fb74ae50fd5239700832216_447_0.png)

**图 7.34：** 原始图像与移除背景后的图像

示例 7.35 是另一个使用 OpenCV 从网络摄像头图像中移除背景的示例代码。在此示例中，它首先将网络摄像头图像转换为灰度图，使用 `cv2.Canny()` 方法通过 Canny 边缘检测器查找边缘，并使用 `cv2.dilate()` 和 `cv2.erode()` 方法模糊图像。然后，它使用 `cv.findContours()` 方法找出所有轮廓，并根据面积对轮廓进行排序。最后，它使用最大的轮廓来移除背景。

## 示例 7.35 BACKBROUNDREMOVALWEBCAM.PY 程序

```python
#Example 7.35 Webcam Feed BGRemoval with OpenCV
import keyboard  # using module keyboard

import cv2
import numpy as np
import imutils

#== Parameters
MASK_COLOR = (0.0,0.0,1.0) # In BGR format

#-- Get the background mask
def getBackgroundMask(img):
    gray = cv2.cvtColor(img,cv2.COLOR_BGR2GRAY)

    #-- Edge detection
    edges = cv2.Canny(gray, 10, 100)
    edges = cv2.dilate(edges, None)
    edges = cv2.erode(edges, None)

    #-- Find contours in edges, sort by area
    contour_info = []
    contours, _ = cv2.findContours(edges, cv2.RETR_LIST, cv2.CHAIN_APPROX_NONE)

    for c in contours:
        contour_info.append((
            c,
            cv2.isContourConvex(c),
            cv2.contourArea(c),
        ))
    contour_info = sorted(contour_info, key=lambda c: c[2], reverse=True)
    max_contour = contour_info[0]

    #-- Create empty mask, draw filled polygon on it corresponding to
    # largest contour ----
    # Mask is black, polygon is white
    mask = np.zeros(edges.shape)
    cv2.fillConvexPoly(mask, max_contour[0], (255))

    #-- Smooth mask, then blur it
    mask = cv2.dilate(mask, None, iterations=10)
    mask = cv2.erode(mask, None, iterations=10)
    mask = cv2.GaussianBlur(mask, (21, 21), 0)
    mask_stack = np.dstack([mask]*3)    # Create 3-channel alpha mask
    return mask_stack

camera = cv2.VideoCapture(0)
bolMask = False
while camera.isOpened():
    ok, img = camera.read()
    if not ok:
        break

    if keyboard.is_pressed('t'):  # if key 't' is pressed, bolMask = not bolMask
        bolMask = not bolMask
    if (bolMask==True):
        mask_stack  = getBackgroundMask(img)
        #-- Blend masked img into MASK_COLOR background
        mask_stack  = mask_stack.astype('float32') / 255.0
        img         = img.astype('float32') / 255.0
        masked = (mask_stack * img) + ((1-mask_stack) * MASK_COLOR)
        img = (masked * 255).astype('uint8')

    cv2.imshow('video image', img)
    key = cv2.waitKey(30)
    if key == 27: # press 'ESC' to quit
        break

camera.release()
cv2.destroyAllWindows()
```

图 7.35 展示了上述代码的输出。

![](img/0af3630b4fb74ae50fd5239700832216_449_0.png)

**图 7.35：** 原始网络摄像头图像（左）与移除背景后显示为红色的图像（右）

示例 7.36 展示了使用 OpenCV 从网络摄像头图像中移除背景并将背景与另一个视频混合的代码。

## 7.6.2 使用 PaddlePaddle 进行背景移除

PaddlePaddle 是百度开发的深度学习框架。它功能强大且易于使用；其 GitHub 网站请参见以下链接。

https://github.com/PaddlePaddle/Paddle

你可以使用以下命令通过终端或 Windows 命令提示符安装 PaddlePaddle：

```
pip install paddlehub paddlepaddle
hub install deeplabv3p_xception65_humanseg==1.0.0
```

你可以使用以下命令检查安装情况：

```
C:\python
>>> import paddle
>>> paddle.utils.run_check()
```

示例 7.39 展示了使用 PaddlePaddle 框架进行照片背景移除的一些简单代码。它只有四行代码。它对文件 ./img/01.jpg 执行背景移除，并将结果保存在 humanseg_output 文件夹中。

```
# 示例 7.39 paddlepaddle 背景移除
import os, paddlehub as hub
huseg = hub.Module(name='deeplabv3p_xception65_humanseg')
files = ['./imgs/01.jpg']
results = huseg.segmentation(data={'image': files} ,
visualization=True, output_dir='humanseg_output/')
```

示例 7.40 展示了上述代码的改进版本。它可以获取文件夹中的所有文件并移除它们的背景。它只有五行代码。

```
# 示例 7.40 paddlepaddle 批量背景移除
import os, paddlehub as hub
huseg = hub.Module(name='deeplabv3p_xception65_humanseg')
path = './imgs/'
files = [path + i for i in os.listdir(path)]
results = huseg.segmentation(data={'image': files} ,
visualization=True, output_dir='humanseg_output/')
```

## 示例 7.36 WEBCAMBGVIDEO.PY 程序

```
# 示例 7.36 摄像头背景与视频混合
import cv2
import numpy as np
import time

# 获取视频捕获
cap = cv2.VideoCapture(0)
background_capture = cv2.VideoCapture(r'./londoneye.mp4')
#background = cv2.imread('green.jpg')

counter = -1
while cap.isOpened():
    counter += 1
    start_time_extract_figure = time.time()
    # 提取人物
    _, frame = cap.read()
    frame = cv2.resize(frame, (640, 480), interpolation=cv2.INTER_AREA)
    cv2.imshow('original', frame)
    frame = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
    mask = np.zeros(frame.shape[:2], np.uint8)
    bgdModel = np.zeros((1, 65), np.float64)
    fgdModel = np.zeros((1, 65), np.float64)
    rect = (10, 10, 300, 400)
    start_time_grabCut = time.time()
    cv2.grabCut(frame, mask, rect, bgdModel, fgdModel, 1, cv2.GC_INIT_WITH_RECT)
    during_time_grabCut = time.time() - start_time_grabCut
    print('{}-th t_time: {}'.format(counter, during_time_grabCut))
    mask2 = np.where((mask == 2) | (mask == 0), (0,), (1,)).astype('uint8')
    frame = frame * mask2[:, :, np.newaxis]
    elapsed_time_extract_figure = time.time() - start_time_extract_figure
    print('{}-th extract_figure_time: {}'.format(counter, elapsed_time_extract_figure))

    # 提取背景
    start_time_combination = time.time()
    ret, background = background_capture.read()
    background = cv2.resize(background, (640, 480), interpolation=cv2.INTER_AREA)

    # 使用掩码而非迭代来组合人物和背景
    mask_1 = frame > 0
    mask_2 = frame <= 0
    combination = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB) * mask_1 + background * mask_2
    elapsed_time_combination = time.time() - start_time_combination
    print('{}-th combination_time: {}'.format(counter, elapsed_time_combination))

    cv2.imshow('combination', combination)

    k = cv2.waitKey(30) & 0xff
    if k == 27:
        break

cap.release()
cv2.destroyAllWindows()
```

图 7.36 显示了原始的摄像头图像（上）和移除背景并与另一个视频混合后的图像（下）。

![](img/0af3630b4fb74ae50fd5239700832216_451_0.png)

![](img/0af3630b4fb74ae50fd5239700832216_451_1.png)

**图 7.36：** 原始的摄像头图像（上）和移除背景并与另一个视频混合后的图像（下）

示例 7.37 展示了另一个版本的代码，用于从摄像头图像中移除背景，并使用 OpenCV 将背景与 green.jpg 背景文件混合。参见图 7.37。

## 示例 7.37 WEBCAMBGFILE.PY 程序

```
# 示例 7.37 摄像头背景与图片混合
import cv2
import numpy as np
import time

# 获取视频捕获
cap = cv2.VideoCapture(0)
background = cv2.imread('green.jpg')

counter = -1
while cap.isOpened():
    counter += 1
    start_time_extract_figure = time.time()
    # 提取人物
    _, frame = cap.read()
    frame = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
    mask = np.zeros(frame.shape[:2], np.uint8)
    bgdModel = np.zeros((1, 65), np.float64)
    fgdModel = np.zeros((1, 65), np.float64)
    rect = (20, 20, 300, 400)
    start_time_grabCut = time.time()
    cv2.grabCut(frame, mask, rect, bgdModel, fgdModel, 1, cv2.GC_INIT_WITH_RECT)
    during_time_grabCut = time.time() - start_time_grabCut
    print('{}-th t_time: {}'.format(counter, during_time_grabCut))
    mask2 = np.where((mask == 2) | (mask == 0), (0,), (1,)).astype('uint8')
    frame = frame * mask2[:, :, np.newaxis]
    elapsed_time_extract_figure = time.time() - start_time_extract_figure
    print('{}-th extract_figure_time: {}'.format(counter, elapsed_time_extract_figure))

    # 提取背景
    start_time_combination = time.time()
    background = cv2.resize(background, (320, 240), interpolation=cv2.INTER_AREA)
    # 嵌入式摄像头的默认尺寸可能是 640x480

    # 使用掩码而非迭代来组合人物和背景
    mask_1 = frame > 0
    mask_2 = frame <= 0
    combination = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB) * mask_1 + background * mask_2
    elapsed_time_combination = time.time() - start_time_combination
    print('{}-th combination_time: {}'.format(counter, elapsed_time_combination))

    cv2.imshow('combination', combination)

    k = cv2.waitKey(30) & 0xff
    if k == 27:
        break

cap.release()
cv2.destroyAllWindows()
```

![](img/0af3630b4fb74ae50fd5239700832216_453_0.png)

**图 7.37：** 移除背景并与绿色图像文件混合的摄像头图像

在好莱坞大片电影*《哈利·波特》*中，哈利有一件隐形斗篷，他可以躲在里面变得隐形。示例 7.38 展示了一些示例 Python 代码，可以基于我们之前展示的相同背景移除原理实现这种神奇的隐形斗篷效果。它首先拍摄 30 帧作为背景；然后当有人进入时，它使用 HSV 颜色掩码来识别匹配颜色的区域，然后用背景替换该区域，从而产生一种错觉，即被该区域覆盖的人变得透明或隐形。参见图 7.38。

## 示例 7.38 CLOAK.PY 程序

```
# 示例 7.38 哈利的斗篷

import cv2
import numpy as np
import time
print(cv2.__version__)


# 选择摄像头或视频
#capture_video = cv2.VideoCapture("video1.mp4")
capture_video = cv2.VideoCapture(0)

# 预热摄像头
time.sleep(1)
count = 0
background = 0

# 获取背景
for i in range(30):
    return_val, background = capture_video.read()
    if return_val == False :
        continue
    background = np.flip(background, axis = 1)

# 启动摄像头
while (capture_video.isOpened()):
    return_val, img = capture_video.read()
    if not return_val :
        break

    count = count + 1
    img = np.flip(img, axis = 1)

    # 将图像从 BGR 转换为 HSV
    hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)

    # 在 HSV 空间中选择红色范围
    lower_red = np.array([0,120,70])
    upper_red = np.array([10,255,255])
    mask1 = cv2.inRange(hsv, lower_red, upper_red)

    # mask2
    lower_red = np.array([170,120,70])
    upper_red = np.array([180,255,255])
    mask2 = cv2.inRange(hsv, lower_red, upper_red)

    # 将掩码应用于图像
    mask1 = mask1 + mask2
    mask1 = cv2.morphologyEx(mask1, cv2.MORPH_OPEN, np.ones((3, 3),np.uint8), iterations = 2)
    mask1 = cv2.dilate(mask1, np.ones((3, 3), np.uint8),
    iterations = 1)
    mask2 = cv2.bitwise_not(mask1)

    # 最终输出
    res1 = cv2.bitwise_and(background, background, mask = mask1)
    res2 = cv2.bitwise_and(img, img, mask = mask2)
    final_output = cv2.addWeighted(res1, 1, res2, 1, 0)
    cv2.imshow("INVISIBLE CLOAK", final_output)

    k = cv2.waitKey(30) & 0xff
    if k == 27:
        break

capture_video.release()
cv2.destroyAllWindows()
```

![](img/0af3630b4fb74ae50fd5239700832216_455_0.png)

![](img/0af3630b4fb74ae50fd5239700832216_455_1.png)

**图 7.38：** 带有红色笔记本的摄像头图像（上）和相应的红色笔记本变得隐形的图像（下）

这个进一步改进的版本可以从文件夹中选择所有扩展名为jpg、jpeg、bmp、png和gif的图像文件，并移除它们的背景。参见示例7.41。

```python
# 示例 7.41 paddlepaddle 批量背景移除
import os, paddlehub as hub
module = hub.Module(name='deeplabv3p_xception65_humanseg')
path = './imgs/'
included_extensions = ['jpg','jpeg', 'bmp', 'png', 'gif']
files = [path + i for i in os.listdir(path)
         if any(i.endswith(ext) for ext in included_extensions)]
results = module.segmentation(data={'image': files} ,
visualization=True, output_dir='humanseg_output/')
```

示例7.42展示了一些使用PaddlePaddle框架进行照片背景移除的简单代码。

```python
# 示例 7.42 PaddlePaddle 背景移除
import matplotlib.pyplot as plt
import matplotlib.image as mpimg
from matplotlib import animation
import cv2
import paddlehub as hub
from PIL import Image, ImageSequence
from IPython.display import display, HTML
import numpy as np
import imageio
import os

# 1. 定义输入和输出图像文件夹
test_path = 'imgs/'
output_path = 'humanseg_output/'
# 获取所有输入图像
test_img_path = ['01.jpg', '02.jpg']
test_img_path = [test_path + img for img in test_img_path]
# 显示第一张图像
img = mpimg.imread(test_img_path[0])
plt.figure(figsize=(10,10))
plt.imshow(img)
plt.axis('off')
plt.show()
#2. 获取深度学习模型
# PaddleHub DeepLabv3+(deeplabv3p_xception65_humanseg)
module = hub.Module(name="deeplabv3p_xception65_humanseg")
input_dict = {"image": test_img_path}
# 执行预测并打印结果
results = module.segmentation(data=input_dict, visualization=True,
    output_dir=output_path)
for result in results:
    print(result)
    out_img_path = result['save_path']
    img = mpimg.imread(out_img_path)
    plt.figure(figsize=(10,10))
    plt.imshow(img)
    plt.axis('off')
    plt.show()
```

**练习 7.32**

修改前面的程序，尝试不同的深度学习模型和不同的图像。运行程序并评论结果。

## 7.6.3 使用PixelLib进行背景移除

在此处了解如何在图像和视频中使用PixelLib进行背景编辑：

https://github.com/ayoolaolafenwa/PixelLib

你可以在此处下载模型：

https://github.com/ayoolaolafenwa/PixelLib/releases/download/1.1/xception_pascalvoc.pb

示例7.43展示了一个使用PixelLib模糊背景的程序。

```python
# 示例 7.43 Pixellib 背景编辑
import pixellib
from pixellib.tune_bg import alter_bg

change_bg = alter_bg(model_type = "pb")
change_bg.load_pascalvoc_model("xception_pascalvoc.pb")
change_bg.blur_bg("person1.jpeg", extreme = True, detect = "person",
    output_image_name="out.jpg")
```

PixelLib还可以用五行代码设置视频的背景。参见示例7.44。

### 示例 7.44 PIXELLIB BG 视频程序

```python
# 示例 7.44 Pixellib 背景编辑

import pixellib
from pixellib.tune_bg import alter_bg

change_bg = alter_bg(model_type="pb")
change_bg.load_pascalvoc_model("xception_pascalvoc.pb")
change_bg.change_video_bg("person.mp4", "londoneye.jpg", frames_per_second = 10, output_video_name="output_video.mp4", detect = "person")
```

图7.39是前面代码的视频输出。

## 练习 7.33

修改前面的程序，尝试不同的深度学习模型和不同的视频。运行程序并评论结果。

## 7.7 深度估计

深度估计是一种从图像中估计深度信息的技术。深度估计可以通过使用单张图像或两张图像（也称为*立体图像*）来实现。当从单张图像估计深度时，也称为*单目深度估计*。深度估计有许多实际应用，例如自动驾驶技术。有关更多详细信息，请参阅以下网站：

https://paperswithcode.com/task/monocular-depth-estimation

### 7.7.1 从单张图像进行深度估计

以下链接展示了一个有趣的GitHub项目，名为“通过迁移学习实现高质量单目深度估计”（arXiv 2018），它可以估计视频中单张图像的深度信息。只需按照说明运行代码即可。

https://github.com/priya-dwivedi/Deep-Learning/tree/master/depth_estimation

以下链接展示了另一个名为MonoDepth2的GitHub项目，它是用于训练和测试深度估计模型的PyTorch实现。它还有一个IPython笔记本，方便你轻松运行代码。

https://github.com/nianticlabs/monodepth2

# 第7章 ■ 目标检测与图像分割 427

![](img/0af3630b4fb74ae50fd5239700832216_460_0.png)

![](img/0af3630b4fb74ae50fd5239700832216_460_1.png)

图7.39：原始视频（上）和移除背景并替换为伦敦眼图像的视频（下）

你也可以使用Gluon库进行深度估计。以下网站展示了用于深度预测的Gluon示例。

https://cv.gluon.ai/build/examples_depth/index.html

### 7.7.2 从立体图像进行深度估计

类似地，你可以使用两张图像或立体图像来估计深度信息。有关如何使用OpenCV创建深度图的详细信息，请参阅以下链接：

https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_calib3d/py_depthmap/py_depthmap.html

示例7.45展示了如何从立体图像获取深度图的示例。

```python
## 示例 7.45 OpenCV 从立体图像进行深度估计
import numpy as np
import cv2
from matplotlib import pyplot as plt

imgL = cv2.imread('tsukuba_l.png',0)
imgR = cv2.imread('tsukuba_r.png',0)

stereo = cv2.StereoBM_create(numDisparities=16, blockSize=15)
disparity = stereo.compute(imgL,imgR)
plt.imshow(disparity,'nipy_spectral')
plt.show()
```

修改前面的程序，使其允许用户选择两个图像文件。运行程序并评论结果。提示：你可以使用Tkinter库通过文件打开对话框选择文件，如下所示：

```python
import tkinter as tk
from tkinter import filedialog as fd
root = tk.Tk()
root.withdraw()
filenames = fd.askopenfilenames()
```

示例7.46展示了前面代码的网络摄像头版本，它从两个网络摄像头获取左图像和右图像，将它们组合起来，并创建一个实时深度图。

### 示例 7.46 OPENCVDEPTHMAPWEBCAM.PY 程序

```python
# 示例 7.46 使用两个实时网络摄像头的深度图
import numpy as np
import cv2
from matplotlib import pyplot as plt

capL = cv2.VideoCapture(0)
capR = cv2.VideoCapture(1)

while capL.isOpened() and capR.isOpened():
    ok, imgL = capL.read()
    if not ok:
        break
    ok, imgR = capR.read()
    if not ok:
        break

    # stereo.compute() 需要将输入图像转换为单通道，
    # 即 CV_8UC1 类型
    imgL=cv2.cvtColor(imgL, cv2.COLOR_BGR2GRAY)
    imgR=cv2.cvtColor(imgR, cv2.COLOR_BGR2GRAY)

    stereo = cv2.StereoBM_create(numDisparities=16, blockSize=15)
    disparity = stereo.compute(imgL,imgR)

    disparity = (disparity - np.amin(disparity))/(np.amax(disparity)-np.amin(disparity))*255
    w,h, = imgR.shape
    img = np.zeros([w,h,3])
    img[:,:,0] = np.ones([w,h])*0/255.0
    img[:,:,1] = np.ones([w,h])*0/255.0
    img[:,:,2] = np.ones([w,h])*disparity/255.0

    cv2.imshow('Depth Map',img)
    key = cv2.waitKey(30)
    if key == 27: # 按 'ESC' 退出
        break

capL.release()
capR.release()
cv2.destroyAllWindows()
```

## 7.8 增强现实

增强现实（AR）和虚拟现实（VR）是当前最热门的两项技术。增强现实意味着将虚拟对象融入真实世界的视频图像中，而虚拟现实意味着用虚拟世界取代真实世界。这通常通过佩戴VR眼镜来实现。

增强现实可用于许多实际应用。其中一个例子是微软的HoloLens 2，这是一个令人惊叹的设备，可用于工程、医疗保健等领域。有关更多详细信息，请参阅以下链接：

https://www.microsoft.com/en-us/hololens/

以下链接展示了一个关于增强现实项目的有趣GitHub网站。这是一个关于如何使用OpenCV创建增强现实的两部分教程。本教程向你展示如何检测和识别图像中的目标平面，估计单应性，从单应性推导出从目标表面坐标系到目标图像坐标系的变换，最后将3D模型投影到图像中的目标表面并绘制出来。

- https://github.com/juangallostra/augmented-reality
- https://bitesofcode.wordpress.com/2017/09/12/augmented-reality-with-python-and-opencv-part-1/

以下链接展示了另一个使用OpenCV实现增强现实的例子。这是来自LearnOpenCV GitHub网站的一个名为“在OpenCV中使用AruCo标记实现增强现实”的项目。本项目向你展示如何使用AruCo标记替换图片中的图像，以在画面中显示新的图像或视频。

https://github.com/spmallick/learnopencv/tree/master/Augmented-RealityWithArucoMarkers

ArUco标记是由宽黑边框和内部二进制矩阵组成的合成方形标记，该矩阵决定了其标识符（id）。有关更多详细信息，请参阅以下链接。

https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html

以下链接展示了来自PyImageSearch网站的另一个OpenCV增强现实示例。本教程向你展示如何在视频流中执行实时增强现实。

https://www.pyimagesearch.com/2021/01/11/opencv-video-augmented-reality/

## 7.9 总结

本章涵盖了目标检测和图像分割，这两个都是人工智能领域中研究深入的方向。图像分类是指将整幅图像归入不同类别，目标检测是指检测并定位图像中的不同物体，而图像分割则是指将图像划分为不同的区域。

目标检测可以通过检测颜色、形状和轮廓来实现，你可以使用流行的OpenCV库来实现这一点。目标检测也可以通过使用预训练的深度学习模型来实现，例如在COCO图像数据集上训练的模型。你可以检测多个预定义类别的物体。你也可以在自己的图像数据上重新训练或更新现有的深度学习模型，以检测新的物体，这是一种迁移学习。你可以使用OpenCV、YOLO、ImageAI等工具进行这种迁移学习。

目标跟踪也是一个有趣的领域，你可以从一系列图像（如视频）中检测和跟踪物体。

图像分割包括图像语义分割和图像实例分割。图像语义分割根据内容将图像划分为不同的区域，并将单个类别中的多个物体视为一个整体。而图像实例分割则识别单个物体，并据此将图像划分为不同的区域。

K-means聚类是另一种流行的图像分割算法。它用于根据像素数据与不同中心的相似程度将图像划分为不同的区域。同一聚类中的像素数据点比其他聚类中的数据点更为相似。

分水岭算法将图像视为地形图，其中每个点的亮度代表其高度，并找到沿着山脊顶部延伸的线条。然后，分水岭算法利用山脊和山谷来分割图像。

背景去除检测并移除图像的背景。
深度估计从单个或多个二维图像估计深度。
增强现实将计算机生成的图案与实时摄像机图像实时混合。

## 7.10 章节复习题

- Q7.1. 什么是目标检测？
- Q7.2. R-CNN、YOLO和SSD在目标检测中有什么区别？
- Q7.3. 什么是R-CNN？
- Q7.4. 什么是Fast R-CNN？
- Q7.5. 什么是Faster R-CNN？
- Q7.6. 什么是Mask R-CNN？
- Q7.7. 什么是YOLO？
- Q7.8. 什么是SSD？
- Q7.9. 什么是Haar级联代码？
- Q7.10. 什么是COCO数据集？
- Q7.11. 什么是基于迁移学习的目标检测？
- Q7.12. 什么是目标跟踪？
- Q7.13. 什么是图像语义分割，什么是图像实例分割？
- Q7.14. 什么是K-means聚类图像分割？
- Q7.15. 什么是分水岭图像分割？
- Q7.16. 什么是图像背景去除？
- Q7.17. 什么是图像深度估计？
- Q7.18. 什么是增强现实？

# 第8章

## 姿态检测

> “软件正在吞噬世界，但人工智能将吞噬软件。”
—黄仁勋（英伟达联合创始人兼首席执行官）

## 章节大纲

- 8.1. 引言
- 8.2. 手势检测
- 8.3. 手语检测
- 8.4. 身体姿态检测
- 8.5. 人体活动识别
- 8.6. 总结
- 8.7. 章节复习题

## 8.1 引言

姿态检测，也称为*人体姿态检测*或*人体姿态估计*，是过去几十年来计算机视觉领域关注的热门研究课题。姿态检测的关键在于检测和定位图像或视频中的人体关节，也称为*关键点*，例如头部、颈部、肩部、臀部、肘部、手腕、膝盖、脚踝等。姿态估计问题通常被称为*透视n点问题*，其目标是使用校准的相机找到物体的姿态，并找到物体上*n*个三维点的位置及其在图像中对应的二维投影。

通过姿态检测，你可以做很多很酷的事情，例如识别人的活动、在线教学（运动、锻炼、瑜伽）和游戏。在2020年COVID-19大流行期间，使用姿态检测帮助人们在线学习瑜伽的瑜伽应用程序兴起。

在本章中，我们将首先向你展示如何检测和识别手势，以及相关的手语。然后我们将介绍身体姿态检测，最后是人体活动识别（HAR）。

以下是一些姿态检测数据集和挑战：

- COCO关键点挑战
  https://cocodataset.org/#keypoints-2020
- MPII人体姿态数据集
  http://human-pose.mpi-inf.mpg.de/
- VGG姿态数据集
  https://www.robots.ox.ac.uk/~vgg/data/pose_evaluation/
- 剑桥-帝国理工APE（动作-姿态-估计）数据集
  https://labicvl.github.io/APE.html

有关人体姿态检测的更多信息，请参阅以下链接：

https://learnopencv.com/tag/human-pose-estimation/
https://learnopencv.com/deep-learning-based-human-pose-estimation-using-opencv-cpp-python/
https://github.com/garyzhao/SemGCN
https://docs.openvinotoolkit.org/latest/omz_demos_python_demos_human_pose_estimation_3d_demo_README.html

## 8.2 手势检测

手势检测是人机交互中最流行的解决方案之一。它在视频游戏、医疗、无障碍支持等领域得到了广泛应用。它也在智能手机、平板电脑和笔记本电脑等设备上流行起来。在本节中，我们将介绍如何使用OpenCV库和TensorFlow.js库进行手势检测。

### 8.2.1 OpenCV

以下展示了使用OpenCV进行手势检测的示例。这是一个分为两部分的教程。在第1部分中，它基本上通过减去背景来识别手，因此需要一个简单、纯色的背景。它还要求手位于摄像头的特定区域。

https://github.com/Gogul09/gesture-recognition

示例8.1展示了第1部分中可以将手从背景中分离出来的segment.py代码（https://github.com/Gogul09/gesture-recognition/blob/master/segment.py），并进行了少量修改。

```
# Example 8.1 segment.py
# https://github.com/Gogul09/gesture-recognition/blob/master/segment.py
# With minor modifications.
#----------------------------------------------------
# SEGMENT HAND REGION FROM A VIDEO SEQUENCE
#----------------------------------------------------

# organize imports
import cv2
import imutils
import numpy as np

# global variables
bg = None

#----------------------------------------------------
# To find the running average over the background
#----------------------------------------------------
def run_avg(image, aWeight):
    global bg
    # initialize the background
    if bg is None:
        bg = image.copy().astype("float")
        return

    # compute weighted average, accumulate it and update the background
    cv2.accumulateWeighted(image, bg, aWeight)

#----------------------------------------------------
# To segment the region of hand in the image
#----------------------------------------------------
def segment(image, threshold=25):
    global bg
    # find the absolute difference between background and current frame
    diff = cv2.absdiff(bg.astype("uint8"), image)

    # threshold the diff image so that we get the foreground
    thresholded = cv2.threshold(diff, threshold, 255, cv2.THRESH_BINARY)[1]

    # get the contours in the thresholded image
    #(_, cnts, _) = cv2.findContours(thresholded.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    (cnts, _) = cv2.findContours(thresholded.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

    # return None, if no contours detected
    if len(cnts) == 0:
        return
    else:
        # based on contour area, get the maximum contour which is the hand
        segmented = max(cnts, key=cv2.contourArea)
        return (thresholded, segmented)

#------------------
# MAIN FUNCTION
#------------------
if __name__ == "__main__":
    # initialize weight for running average
    aWeight = 0.5

    # get the reference to the webcam
    camera = cv2.VideoCapture(0)

    # region of interest (ROI) coordinates
    #top, right, bottom, left = 10, 350, 225, 590
    top, right, bottom, left = 10, 10, 250, 300

    # initialize num of frames
    num_frames = 0

    # keep looping, until interrupted
    while(True):
        # get the current frame
        (grabbed, frame) = camera.read()

        # resize the frame
        frame = imutils.resize(frame, width=700)

        # flip the frame so that it is not the mirror view
        frame = cv2.flip(frame, 1)

        # clone the frame
        clone = frame.copy()
```

# 获取帧的高度和宽度
(height, width) = frame.shape[:2]

# 获取感兴趣区域
roi = frame[top:bottom, right:left]

# 将感兴趣区域转换为灰度图并进行模糊处理
gray = cv2.cvtColor(roi, cv2.COLOR_BGR2GRAY)
gray = cv2.GaussianBlur(gray, (9, 9), 0)

# 为了获取背景，持续观察直到达到一个阈值
# 这样我们的运行平均模型就能完成校准
if num_frames < 30:
    run_avg(gray, aWeight)
else:
    # 分割手部区域
    hand = segment(gray)

    # 检查手部区域是否被分割出来
    if hand is not None:
        # 如果是，则解包阈值化图像和分割区域
        (thresholded, segmented) = hand

        # 绘制分割区域并显示帧
        cv2.drawContours(clone, [segmented + (right, top)], -1, (0, 0, 255))
        cv2.imshow("Thresholded", thresholded)

    # 绘制分割出的手部
    cv2.rectangle(clone, (left, top), (right, bottom), (0,255,0), 2)

    # 增加帧数
    num_frames += 1

    # 显示带有分割手部的帧
    cv2.imshow("Video Feed", clone)

    # 观察用户的按键
    keypress = cv2.waitKey(1) & 0xFF

    # 如果用户按下 "q"，则停止循环
    if keypress == ord("q"):
        break

# 释放内存
camera.release()
cv2.destroyAllWindows()

图 8.1 展示了教程第一部分中 `segment.py` 代码的输出，该代码演示了如何从图像中提取手部。

![](img/0af3630b4fb74ae50fd5239700832216_471_0.png)

**图 8.1：** 手势识别项目教程第一部分中 `segment.py` 代码的输出

在第二部分教程中，我们识别并计算手指的数量。示例 8.2 展示了第二部分中可以识别并计算手指数量的 `recognize.py` 代码（https://github.com/Gogul09/gesture-recognition/blob/master/recognize.py），并进行了少量修改。

```python
# 示例 8.2
# https://github.com/Gogul09/gesture-recognition/blob/master/recognize.py
# 进行了少量修改。
#--------------------------------------------------------------
# 从视频序列中分割、识别并计数手指
#--------------------------------------------------------------

# 组织导入
import cv2
import imutils
import numpy as np
from sklearn.metrics import pairwise

# 全局变量
bg = None

#-----------------------------------------------------------------------
# 查找背景的运行平均值
#-----------------------------------------------------------------------
def run_avg(image, accumWeight):
    global bg
    # 初始化背景
    if bg is None:
        bg = image.copy().astype("float")
        return

    # 计算加权平均值，累积并更新背景
    cv2.accumulateWeighted(image, bg, accumWeight)

#-----------------------------------------------------------------------
# 分割图像中的手部区域
#-----------------------------------------------------------------------
def segment(image, threshold=25):
    global bg
    # 查找背景与当前帧之间的绝对差异
    diff = cv2.absdiff(bg.astype("uint8"), image)

    # 对差异图像进行阈值处理，以获取前景
    thresholded = cv2.threshold(diff, threshold, 255, cv2.THRESH_BINARY)[1]

    # 获取阈值化图像中的轮廓
    #(_, cnts, _) = cv2.findContours(thresholded.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    (cnts, _) = cv2.findContours(thresholded.copy(), cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE)

    # 如果未检测到轮廓，则返回 None
    if len(cnts) == 0:
        return
    else:
        # 根据轮廓面积，获取最大的轮廓，即手部
        segmented = max(cnts, key=cv2.contourArea)
        return (thresholded, segmented)

#-----------------------------------------------------------------------
# 计算分割手部区域中的手指数量
#-----------------------------------------------------------------------
def count(thresholded, segmented):
    # 查找分割手部区域的凸包
    chull = cv2.convexHull(segmented)

    # 查找凸包中最极端的点
    extreme_top    = tuple(chull[chull[:, :, 1].argmin()][0])
    extreme_bottom = tuple(chull[chull[:, :, 1].argmax()][0])
    extreme_left   = tuple(chull[chull[:, :, 0].argmin()][0])
    extreme_right  = tuple(chull[chull[:, :, 0].argmax()][0])

    # 查找手掌中心
    cX = int((extreme_left[0] + extreme_right[0]) / 2)
    cY = int((extreme_top[1] + extreme_bottom[1]) / 2)

    # 查找手掌中心与凸包最极端点之间的最大欧几里得距离
    distance = pairwise.euclidean_distances([(cX, cY)], Y=[extreme_left,
    extreme_right, extreme_top, extreme_bottom])[0]
    maximum_distance = distance[distance.argmax()]

    # 计算半径为最大欧几里得距离 80% 的圆的半径
    radius = int(0.8 * maximum_distance)

    # 查找圆的周长
    circumference = (2 * np.pi * radius)

    # 提取包含手掌和手指的圆形感兴趣区域
    circular_roi = np.zeros(thresholded.shape[:2], dtype="uint8")

    # 绘制圆形感兴趣区域
    cv2.circle(circular_roi, (cX, cY), radius, 255, 1)

    # 使用圆形感兴趣区域作为掩码，对阈值化手部图像进行按位与操作
    # 这将得到使用掩码在阈值化手部图像上获得的切割区域
    circular_roi = cv2.bitwise_and(thresholded, thresholded,
    mask=circular_roi)

    # 计算圆形感兴趣区域中的轮廓
    #(_, cnts, _) = cv2.findContours(circular_roi.copy(), cv2.RETR_
    #EXTERNAL, cv2.CHAIN_APPROX_NONE)
    (cnts, _) = cv2.findContours(circular_roi.copy(), cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_NONE)

    # 初始化手指计数
    count = 0

    # 遍历找到的轮廓
    for c in cnts:
        # 计算轮廓的边界框
        (x, y, w, h) = cv2.boundingRect(c)

        # 仅在以下情况下增加手指计数：
        # 1. 轮廓区域不是手腕（底部区域）
        # 2. 沿轮廓的点数不超过圆形感兴趣区域周长的 25%
        if ((cY + (cY * 0.25)) > (y + h)) and ((circumference * 0.25) > c.shape[0]):
            count += 1

    return count

#------------------
# 主函数
#------------------
if __name__ == "__main__":
    # 初始化累积权重
    accumWeight = 0.5

    # 获取网络摄像头的引用
    camera = cv2.VideoCapture(0)

    # 感兴趣区域 (ROI) 坐标
    #top, right, bottom, left = 10, 350, 225, 590
    top, right, bottom, left = 10, 10, 250, 300

    # 初始化帧数
    num_frames = 0

    # 校准指示器
    calibrated = False

    # 持续循环，直到中断
    while(True):
        # 获取当前帧
        (grabbed, frame) = camera.read()

        # 调整帧的大小
        frame = imutils.resize(frame, width=700)

        # 翻转帧，使其不是镜像视图
        frame = cv2.flip(frame, 1)

        # 克隆帧
        clone = frame.copy()

        # 获取帧的高度和宽度
        (height, width) = frame.shape[:2]

        # 获取感兴趣区域
        roi = frame[top:bottom, right:left]

        # 将感兴趣区域转换为灰度图并进行模糊处理
        gray = cv2.cvtColor(roi, cv2.COLOR_BGR2GRAY)
        gray = cv2.GaussianBlur(gray, (9, 9), 0)

        # 为了获取背景，持续观察直到达到一个阈值
        # 这样我们的加权平均模型就能完成校准
        if num_frames < 30:
            run_avg(gray, accumWeight)
            if num_frames == 1:
                print("[STATUS] 请稍候！正在校准...")
            elif num_frames == 29:
                print("[STATUS] 校准成功...")
        else:
            # 分割手部区域
            hand = segment(gray)

            # 检查手部区域是否被分割出来
            if hand is not None:
                # 如果是，则解包阈值化图像和分割区域
                (thresholded, segmented) = hand

                # 绘制分割区域并显示帧
                cv2.drawContours(clone, [segmented + (right, top)], -1, (0, 0, 255))

                # 计算手指数量
                fingers = count(thresholded, segmented)

                cv2.putText(clone, str(fingers), (70, 45), cv2.FONT_HERSHEY_SIMPLEX, 1, (0,0,255), 2)

                # 显示阈值化图像
                cv2.imshow("Thresholded", thresholded)

            # 绘制分割出的手部
            cv2.rectangle(clone, (left, top), (right, bottom), (0,255,0), 2)

        # 增加帧数
        num_frames += 1

        # 显示带有分割手部的帧
        cv2.imshow("Video Feed", clone)

        # 观察用户的按键
        keypress = cv2.waitKey(1) & 0xFF
```

## 练习 8.1

下载之前的 Python GitHub 项目。运行程序并评论结果。

以下展示了一个基于 OpenCV 的类似手势识别。它基于与前一个示例相同的原理，可以识别手势为指向、石头、布、剪刀；你还需要将手放在摄像头的特定区域。

```
https://github.com/ishfulthinking/Python-Hand-Gesture-Recognition
```

示例 8.3 展示了基于 (https://github.com/ishfulthinking/Python-Hand-Gesture-Recognition/blob/master/checkpoint5.ipynb) 的 `checkpoint5.py` 示例代码，并进行了少量修改。

## 示例 8.3 CHECKPOINT5.PY 程序

```python
# 示例 8.3 checkpoint5.py
# https://github.com/ishfulthinking/Python-Hand-Gesture-Recognition/
# blob/master/checkpoint5.ipynb
# 进行了少量修改。
#!/usr/bin/env python
# coding: utf-8

# # Python 手势识别（检查点 5）

# 此检查点位于目标 5 的末尾。
#
# 此时，你的代码应该完全可用——它将识别
# 挥手、指向、和平手势（剪刀）和拳头（石头）。恭喜
# 你走到这一步！

# ### 头部：导入库并创建全局变量

# In[21]:

import numpy as np
import cv2

# 保存背景帧用于背景减除。
background = None
# 保存手的数据，使其所有细节集中在一起。
hand = None
# 用于计算已过去帧数和设置窗口大小的变量。
frames_elapsed = 0
FRAME_HEIGHT = 480
FRAME_WIDTH = 640
# 人类有各种美丽的肤色和色调。
# 如果你的程序在识别你的肤色时遇到问题，可以尝试编辑这些值。
CALIBRATION_TIME = 30
BG_WEIGHT = 0.5
OBJ_THRESHOLD = 18

# ### HandData：一个保存手的所有细节和标志的类

# In[22]:

class HandData:
    top = (0,0)
    bottom = (0,0)
    left = (0,0)
    right = (0,0)
    centerX = 0
    prevCenterX = 0
    isInFrame = False
    isWaving = False
    fingers = None
    gestureList = []

    def __init__(self, top, bottom, left, right, centerX):
        self.top = top
        self.bottom = bottom
        self.left = left
        self.right = right
        self.centerX = centerX
        self.prevCenterX = 0
        isInFrame = False
        isWaving = False

    def update(self, top, bottom, left, right):
        self.top = top
        self.bottom = bottom
        self.left = left
        self.right = right

    def check_for_waving(self, centerX):
        self.prevCenterX = self.centerX
        self.centerX = centerX

        if abs(self.centerX - self.prevCenterX > 3):
            self.isWaving = True
        else:
            self.isWaving = False

# ### write_on_image()：写入手势相关信息并勾勒出感兴趣区域

# In[23]:


# 这里我们获取当前帧、已过去的帧数以及我们检测到的手指数量，
# 以便在屏幕上打印当前发生的手势（或摄像头是否正在校准）。
def write_on_image(frame):
    text = "Searching..."
    if frames_elapsed < CALIBRATION_TIME:
        text = "Calibrating..."
    elif hand == None or hand.isInFrame == False:
        text = "No hand detected"
    else:
        if hand.isWaving:
            text = "Waving"
        elif hand.fingers == 0:
            text = "Rock"
        elif hand.fingers == 1:
            text = "Pointing"
        elif hand.fingers == 2:
            text = "Scissors"

    cv2.putText(frame, text, (10,20), cv2.FONT_HERSHEY_COMPLEX, 0.4, (0, 0, 0), 2, cv2.LINE_AA)
    cv2.putText(frame, text, (10,20), cv2.FONT_HERSHEY_COMPLEX, 0.4, (255,255,255), 1, cv2.LINE_AA)

    # 高亮显示感兴趣区域。
    cv2.rectangle(frame, (region_left, region_top), (region_right, region_bottom), (255,255,255), 2)

# ### get_region()：分离感兴趣区域并为边缘检测做准备

# In[24]:

def get_region(frame):
    # 将感兴趣区域从帧的其余部分分离出来。
    region = frame[region_top:region_bottom, region_left:region_right]
    # 将其转换为灰度图，以便更容易检测边缘。
    region = cv2.cvtColor(region, cv2.COLOR_BGR2GRAY)
    # 使用高斯模糊防止帧噪声被标记为边缘。
    region = cv2.GaussianBlur(region, (5,5), 0)

    return region

# ### get_average()：为图像差分创建背景的加权平均值

# In[25]:

def get_average(region):
    # 我们必须使用 global 关键字，因为我们想要编辑
    # 全局变量。
    global background
    # 如果我们还没有捕获背景，则将当前区域
    # 设为背景。
    if background is None:
        background = region.copy().astype("float")
        return
    # 否则，将此捕获的帧添加到背景的
    # 平均值中。
    cv2.accumulateWeighted(region, background, BG_WEIGHT)

# ### segment()：使用图像差分将手与背景分离

# In[26]:

# 这里我们使用差分将背景与感兴趣对象
# 分离。
def segment(region):
    global hand
    # 找出背景与当前帧之间的绝对差异。
    diff = cv2.absdiff(background.astype(np.uint8), region)

    # 使用严格的 0 或 1 规则对该区域进行阈值处理，只保留
    # 前景。
    thresholded_region = cv2.threshold(diff, OBJ_THRESHOLD, 255, cv2
    .THRESH_BINARY)[1]

    # 获取区域的轮廓，这将返回手的
    # 轮廓。
    #(_, contours, _) = cv2.findContours(thresholded_region.copy(), cv2
    #.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    (contours, _) = cv2.findContours(thresholded_region.copy(), cv2
    .RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

    # 如果我们没有得到任何东西，说明没有手。
    if len(contours) == 0:
        if hand is not None:
            hand.isInFrame = False
        return
    # 否则返回一个包含填充手（thresholded_region）的元组，
    # 以及轮廓（segmented_region）。
    else:
        if hand is not None:
            hand.isInFrame = True
        segmented_region = max(contours, key = cv2.contourArea)
        return (thresholded_region, segmented_region)

# ### get_hand_data()：找到手的极端点并将它们放入全局 hand 对象中

# In[27]:

def get_hand_data(thresholded_image, segmented_image):
    global hand

    # 用凸包包围极端点周围的区域，以连接所有突出部分。
    convexHull = cv2.convexHull(segmented_image)

    # 找到凸包的极端点并将其存储为点。
    top    = tuple(convexHull[convexHull[:, :, 1].argmin()][0])
    bottom = tuple(convexHull[convexHull[:, :, 1].argmax()][0])
    left   = tuple(convexHull[convexHull[:, :, 0].argmin()][0])
    right  = tuple(convexHull[convexHull[:, :, 0].argmax()][0])

    # 获取手掌中心，以便我们可以检查挥手并找到手指。
    centerX = int((left[0] + right[0]) / 2)

    # 我们将所有信息放入一个对象中以便于提取（明白了吗？HANDy？）
    if hand == None:
        hand = HandData(top, bottom, left, right, centerX)
    else:
        hand.update(top, bottom, left, right)

    # 每 6 帧只检查一次挥手。
    if frames_elapsed % 6 == 0:
        hand.check_for_waving(centerX)

    # 我们每帧都计算竖起的手指数量，但只有在
    # 过去 12 帧后才更改 hand.fingers，以防止手势计数不稳定。
    hand.gestureList.append(count_fingers(thresholded_image))
    if frames_elapsed % 12 == 0:
        hand.fingers = most_frequent(hand.gestureList)
        hand.gestureList.clear()

# ### count_fingers()：使用一条与指尖相交的线来计算手指数量

# In[28]:
```

def count_fingers(thresholded_image):

    # 找到用于计数手指的线条高度。
    line_height = int(hand.top[1] + (0.2 * (hand.bottom[1] - hand.top[1])))

    # 获取手指可能出现的线性感兴趣区域。
    line = np.zeros(thresholded_image.shape[:2], dtype=int)

    # 在这个感兴趣区域上画一条线，手指应该在这里。
    cv2.line(line, (thresholded_image.shape[1], line_height), (0, line_height), 255, 1)

    # 进行按位与运算，找到线条与手相交的位置——这就是手指所在的位置。
    line = cv2.bitwise_and(thresholded_image, thresholded_image, mask=line.astype(np.uint8))

    # 获取线条的新轮廓。轮廓基本上就是横跨手指的大线条中由间隙形成的小线条，
    # 因此除非它非常宽，否则每条都代表一根手指。
    #(_, contours, _) = cv2.findContours(line.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_NONE)
    (contours, _) = cv2.findContours(line.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_NONE)

    fingers = 0

    # 通过确保轮廓线是“手指大小”的（即不太宽）来计数手指。
    # 这可以防止“石头”手势被误认为是手指。
    for curr in contours:
        width = len(curr)

        if width < 3 * abs(hand.right[0] - hand.left[0]) / 4 and width > 5:
            fingers += 1

    return fingers

### most_frequent(): 返回列表中出现最频繁的值

def most_frequent(input_list):
    dict = {}
    count = 0
    most_freq = 0

    for item in reversed(input_list):
        dict[item] = dict.get(item, 0) + 1
        if dict[item] >= count :
            count, most_freq = dict[item], item

    return most_freq

### 主函数：从摄像头获取输入并调用函数进行理解

# 我们的感兴趣区域将是画面的右上部分。
region_top = 0
region_bottom = int(2 * FRAME_HEIGHT / 3)
region_left = int(FRAME_WIDTH / 2)
region_right = FRAME_WIDTH

frames_elapsed = 0

capture = cv2.VideoCapture(0)

while (True):
    # 存储视频捕获的帧并将其调整为窗口大小。
    ret, frame = capture.read()
    frame = cv2.resize(frame, (FRAME_WIDTH, FRAME_HEIGHT))
    # 沿垂直轴翻转帧，使其像镜子一样工作，这对用户来说更直观。
    frame = cv2.flip(frame, 1)

    # 分离感兴趣区域并为其边缘检测做准备。
    region = get_region(frame)
    if frames_elapsed < CALIBRATION_TIME:
        get_average(region)
    else:
        region_pair = segment(region)
        if region_pair is not None:
            # 如果我们成功分割了区域，就在另一个窗口中为用户显示它们。
            (thresholded_region, segmented_region) = region_pair
            cv2.drawContours(region, [segmented_region], -1, (255, 255, 255))
            cv2.imshow("Segmented Image", region)

            get_hand_data(thresholded_region, segmented_region)

            # 在屏幕上写下正在执行的手势动作，并绘制感兴趣区域。
            write_on_image(frame)
            # 显示之前捕获的帧。
            cv2.imshow("Camera Input", frame)
            frames_elapsed += 1
            # 检查用户是否想要退出。
            if (cv2.waitKey(1) & 0xFF == ord('x')):
                break

# 当我们退出循环时，也必须停止捕获。
capture.release()
cv2.destroyAllWindows()

图 8.3 显示了输出。

![](img/0af3630b4fb74ae50fd5239700832216_484_0.png)

**图 8.3：** Python-Hand-Gesture-Recognition 项目中 `checkpoint5.py` 代码的输出

# 练习 8.2

下载之前的 Python GitHub 项目。运行程序并评论结果。然后添加一个三指敬礼手势，如大片电影《饥饿游戏》中所示。

以下网站展示了另一个名为 Hand Gesture Recognition 的手语识别示例项目。这个 Python 项目首先创建三个模板图像来表示胜利、点赞和尊重三种手势。然后它使用网络摄像头捕获图像中的手，并使用 OpenCV 的 `cv2.matchTemplate()` 函数来寻找与手势模板图像的最佳匹配。

```
https://github.com/adilsofficial/HandGesture
```

以下展示了一个名为 Training a Neural Network to Detect Gestures with OpenCV in Python 的 GitHub 项目；它基本上只用一个网络摄像头就构建了微软 Kinect 的功能。

```
https://github.com/athena15/project_kojak
```

## 8.2.2 TensorFlow.js

谷歌的 TensorFlow.js 是一个用于 JavaScript 机器学习的库。使用 TensorFlow.js 库，你可以用 JavaScript 开发机器学习模型，并直接在浏览器或 Node.js 中使用机器学习。

以下展示了谷歌 TensorFlow.js MediaPipe Handpose 项目的 GitHub 网站。它有一个令人印象深刻的实时演示网站（见图 8.4），可以使用你的网络摄像头实时检测手部姿势。

```
https://github.com/tensorflow/tfjs-models/tree/master/handpose
```

![](img/0af3630b4fb74ae50fd5239700832216_485_0.png)

**练习 8.3**

访问之前的实时手部姿势演示网站，并使用你自己的网络摄像头尝试。也尝试用不同的手在不同的背景下进行。评论结果。

TensorFlow.js 提供了适用于一系列应用的模型；例如图像分类、物体检测、身体分割、姿势检测、手部姿势检测等。详情请参见以下链接。

https://www.tensorflow.org/js/models

Kaggle 上也有一个手势识别数据库和相应的项目。更多信息，请参见以下内容：

https://www.kaggle.com/gti-upm/leapgestrecog
https://www.kaggle.com/benenharrington/hand-gesture-recognition-database-with-cnn

## 8.3 手语检测

与手势检测相关的是手语检测。一个很好的起点是 Kaggle，它有一个 Sign Language MNIST 数据集和一系列手语项目；详情请参见以下链接。

https://www.kaggle.com/datamunge/sign-language-mnist/kernels

以下展示了一个有趣的 Kaggle 项目，名为“CNN using Keras (100% Accuracy)”。这个仓库使用 CNN Keras，并在 Sign Language MNIST 数据集上达到了 100% 的准确率。

https://www.kaggle.com/madz2000/cnn-using-keras-100-accuracy

**练习 8.4**

从网络浏览器登录你的 Kaggle 账户，找到之前的 Kaggle 项目，并将其复制并添加到你自己的账户中。运行代码并评论结果。

图 8.5 展示了另一个名为 Sign Language Recognition Using OpenCV 的手语项目示例。
以下是该项目的相应 GitHub 网站，你可以在那里获取所有源代码：

https://github.com/Arshad221b/Sign-Language-Recognition

![](img/0af3630b4fb74ae50fd5239700832216_487_0.png)

图 8.5：一个名为 Sign Language Recognition Using OpenCV 的项目，用于 Sign Language MNIST 数据集
（来源：https://www.arshad-kazi.com/sign-language-recognition-using-cnn-and-opencv/）

## 8.4 人体姿势检测

在本节中，我们将展示如何使用不同的库来检测人体姿势，例如 OpenPose、OpenCV、Gluon、PoseNet、ML5JS、MediaPipe 等。

### 8.4.1 OpenPose

OpenPose 是一个在卡内基梅隆大学开发的用于人体姿势检测的开源库，是人体姿势估计最准确的库之一。它是第一个能够实时在单张图像上联合检测人体、手、面部和脚关键点（总共 135 个关键点）的多人系统。
OpenPose 使用基于卷积神经网络的方法，并使用多阶段分类器来解决姿势估计问题。每个阶段都改进了前一个阶段的结果。第一阶段接收输入图像，并预测图像中每个关键点的可能位置及其置信度分数，称为*置信度图*。每个后续阶段不仅接收图像数据，还接收前一阶段的置信度图。这在每一步之后都改进了预测。

置信度图（confidence map）适用于单人姿态估计，但在多人姿态估计中效果不佳，因为重叠的身体部位使得难以唯一识别每个人的肢体。为了解决这个问题，OpenPose引入了部分亲和图（part affinity maps）的概念，即引入另一个卷积神经网络分支来预测肢体的位置和方向。

在最后阶段，它只需使用贪心推理（greedy inference）连接这些点，即可生成图像中所有人的姿态关键点。

以下展示了OpenPose项目的GitHub网站，你可以按照说明运行代码。

```
https://github.com/CMU-Perceptual-Computing-Lab/openpose
```

## 练习 8.5

下载之前的Python GitHub项目。运行程序并评论结果。

## 8.4.2 OpenCV

以下网站展示了一个有趣的教程，介绍如何使用OpenCV和深度学习网络进行人体姿态估计。在本教程中，它使用了一个预训练的Caffe模型，该模型在2016年赢得了COCO关键点挑战赛，用于检测关键点位置。

```
https://learnopencv.com/deep-learning-based-human-pose-estimation-using-opencv-cpp-python/
```

以下展示了其GitHub网站上对应的IPython Notebook，你可以在其中尝试示例代码。

```
https://github.com/spmallick/learnopencv/blob/master/OpenPose/OpenPose_Notebook.ipynb
```

## 练习 8.6

从网页浏览器登录你的Google Colab账户，并上传之前的IPython Notebook。运行代码并评论结果。

## 8.4.3 Gluon

Gluon是另一个可用于姿态估计的开源库。以下链接展示了Gluon的姿态估计示例网站。

```
https://cv.gluon.ai/build/examples_pose/index.html
```

以下展示了Gluon的简单姿态演示示例。
https://cv.gluon.ai/build/examples_pose/demo_simple_pose.html
以下展示了Gluon用于姿态估计的网络摄像头演示示例。
https://cv.gluon.ai/build/examples_pose/cam_demo.html

> **练习 8.7**
> 下载之前的Gluon网络摄像头演示代码。运行代码并评论结果。

## 8.4.4 PoseNet

谷歌的PoseNet是一个库，用于在浏览器中使用TensorFlow.js库运行实时姿态估计。最近发布的2.0版本具有新的ResNet模型和API。
以下链接展示了PoseNet的TensorFlow.js网站。
https://github.com/tensorflow/tfjs-models/tree/master/posenet
PoseNet还有一个令人印象深刻的网络演示网站，你可以在自己的网络摄像头上运行姿态检测；参见图8.6。该演示支持MobileNet和ResNet50。

![](img/0af3630b4fb74ae50fd5239700832216_489_0.png)

## 练习 8.8

从网页浏览器访问之前的PoseNet演示网站，并在你自己的网络摄像头上尝试。同时尝试不同的模型，例如MobileNet和ResNet 50，并尝试单姿态和多姿态检测。评论结果。

## 8.4.5 ML5JS

ML5JS是一个用户友好的机器学习库，允许你通过网络浏览器运行一系列机器学习算法。以下是ML5JS网站，你可以在其中获取所有说明。

```
https://ml5js.org/
```

以下展示了ML5JS - PoseNet网站，你可以通过简单、友好的网络浏览器运行谷歌的PoseNet。

```
https://learn.ml5js.org/#/reference/posenet
```

以下展示了通过网络摄像头运行ML5JS - PoseNet的示例。

```
https://github.com/ml5js/ml5-library/tree/main/examples/p5js/PoseNet/PoseNet_webcam
```

它本质上只有两个文件。

```
index.html
sketch.js
```

`index.html`文件用于创建网页（图8.7），`sketch.js`文件用于运行PoseNet的机器学习代码（图8.8）。要运行代码，只需使用网络浏览器打开`index.html`文件，如图8.9所示。很简单！如你所见，你不需要安装任何库；一切都由`sketch.js`文件自动处理。

## 练习 8.9

将`index.html`文件和`sketch.js`文件下载到本地计算机，然后从网络浏览器打开`index.html`文件。评论结果。然后修改`sketch.js`文件，使其在网页上显示关键姿态点，如图8.9所示。

# 第三部分 ■ AI应用 458

![](img/0af3630b4fb74ae50fd5239700832216_491_0.png)

图8.7：ML5JS - PoseNet网络摄像头示例的index.html文件（来源：https://github.com/ml5js/ml5-library/blob/main/examples/p5js/PoseNet/PoseNet_webcam/index.html）

![](img/0af3630b4fb74ae50fd5239700832216_491_1.png)

图8.8：ML5JS - PoseNet网络摄像头示例的sketch.js文件（来源：https://github.com/ml5js/ml5-library/blob/main/examples/p5js/PoseNet/PoseNet_webcam/sketch.js）

![](img/0af3630b4fb74ae50fd5239700832216_492_0.png)

图8.9：通过网络浏览器运行的ML5JS - PoseNet网络摄像头示例

ML5JS还允许你通过https://editor.p5js.org网站在线运行示例。图8.10展示了https://editor.p5js.org网站上所有可用的ML5JS示例。

图8.11展示了https://editor.p5js.org网站上的ML5JS PoseNet网络摄像头示例。

## 8.4.6 MediaPipe

谷歌的MediaPipe是一个库，为实时和流媒体提供跨平台、可定制的ML解决方案。示例解决方案包括人脸检测、人脸网格、眼睛虹膜、手部、姿态、整体、头发分割、物体检测、框跟踪、即时运动跟踪等。以下链接展示了MediaPipe姿态项目的GitHub网站。

https://google.github.io/mediapipe/solutions/pose.html

# 第三部分 ■ AI应用 460

![](img/0af3630b4fb74ae50fd5239700832216_493_0.png)

图8.10：https://editor.p5js.org网站上的ML5JS示例（来源：https://editor.p5js.org/ml5/sketches/）

![](img/0af3630b4fb74ae50fd5239700832216_493_1.png)

图8.11：https://editor.p5js.org网站上的ML5JS PoseNet网络摄像头示例（来源：https://editor.p5js.org/ml5/sketches/rP8x1mML0O）

## 练习 8.10

下载之前的Python GitHub项目。运行程序并评论结果。

## 8.5 人体活动识别

本节涵盖人体活动识别。

### ActionAI

ActionAI是一个用于人体活动识别的开源库。请参阅以下链接获取ActionAI的GitHub网站。

```
https://github.com/smellslikeml/ActionAI
```

### 练习 8.11

下载之前的Python GitHub项目。运行程序并评论结果。

### Gluon动作检测

以下链接展示了Gluon的动作识别示例。

```
https://cv.gluon.ai/build/examples_action_recognition/index.html
```

### 练习 8.12

从之前的Gluon动作识别示例中选择一个示例，并下载项目代码。运行程序并评论结果。

### 加速计数据HAR

以下网站展示了一个有趣的教程，介绍如何使用长短期记忆（LSTM）循环神经网络，基于加州大学欧文分校（UCI）智能手机加速计数据集进行人体活动识别。

```
https://machinelearningmastery.com/how-to-develop-rnn-models-for-human-activity-recognition-time-series-classification/
```

加速计是一种测量动态加速度或固有加速度的设备。加速度是速度的变化率。动态加速度是物体在其自身坐标系中的加速度，这与固定坐标系加速度不同。例如，静止在地球表面的加速计将测量到约9.81 m/s²（地球重力）的加速度，而自由落体中的加速计将测量到零。加速计以米每二次方秒（m/s²）或重力加速度（G力，g）为单位进行测量。陀螺仪是一种用于测量方向和角速度的设备。传统的陀螺仪通常包含一个旋转轮，其旋转轴可以自由地自行假设任何方向。微机电系统（MEMS）陀螺仪通常使用振动机械元件作为传感元件来检测角速度。它们没有旋转部件，这使得易于小型化和制造。微机电系统加速计和陀螺仪体积小、价格低廉，并且在现代智能手机中普遍可用。

在这个HAR识别教程中，一组30名志愿者（19-48岁）在腰部佩戴智能手机执行了六项活动。他们的运动被记录为智能手机的x、y和z轴加速计数据（线性加速度）和陀螺仪数据（角速度），采样频率为50 Hz（即每秒50个数据点）。预处理后的去噪数据被分割成固定为2.56秒（128个数据点）的窗口，重叠率为50%。数据还被随机划分为两个集合，70%用于训练，30%用于测试。

执行的六项活动如下：

- 行走
- 上楼
- 下楼
- 坐着
- 站着
- 躺着

**练习 8.13**

从网页浏览器访问之前的网站，按照说明操作，运行示例代码，并评论结果。

以下网站展示了另一个基于相同UCI智能手机加速计数据集的有趣HAR项目，同样使用LSTM循环神经网络。

```
https://github.com/guillaume-chevalier/LSTM-Human-Activity-Recognition
```

与经典的机器学习方法相比，这个使用循环神经网络的示例无需进行特征工程。数据可以像黑盒一样直接输入神经网络。本项目基于TensorFlow 1.x构建。

基于原始版本（https://github.com/guillaume-chevalier/LSTM-Human-Activity-Recognition/blob/master/LSTM.ipynb），已创建了一个修改后的`LSTM.ipynb`文件。要运行代码，只需登录你的Google Colab，上传该文件，然后运行代码即可。

> **练习 8.14**

从网页浏览器登录你的Google Colab，并上传文件`LSTM.ipynb`。运行程序并评论结果。

以下链接展示了另一个用于人体活动识别的GitHub项目；它使用TensorFlow中的CNN实现。
https://aqibsaed.github.io/2016-11-04-human-activity-recognition-cnn/

> **练习 8.15**

下载前面的Python GitHub项目。运行程序并评论结果。

以下链接展示了一个用于HAR项目的GitHub项目。在此项目中，它比较了不同深度学习网络的准确性，例如CNN、LSTM、CNN+LSTM、CNN+Inception和Xgboost。Xgboost给出了最高的96%准确率。
https://github.com/JohnnyHaan/HumanActivityRecognition_HAR

> **练习 8.16**

下载前面的Python GitHub项目。运行程序并评论结果。

以下展示了用于健康数据科学HAR的GitHub项目。该项目使用深度学习算法讨论HAR问题，并将结果与使用工程特征的标准机器学习算法进行比较。
https://github.com/healthDataScience/deep-learning-HAR

## 练习 8.17

下载前面的Python GitHub项目。运行程序并评论结果。

## 8.6 总结

本章涵盖了姿态检测或姿态估计，其定义为在图像或视频中定位人体关节（也称为关键点）的问题，例如肘部、手腕、肩部、腰部和腿部。
手势检测用于检测和识别不同的手势。
手语检测用于检测手语。
身体姿态检测、人体姿态检测或人体姿态估计，用于检测和识别人体姿势。
人体活动识别用于通过摄像头或加速度计数据检测和识别人类活动。

## 8.7 章节复习题

- Q8.1. 什么是姿态检测？
- Q8.2. 什么是手势检测？
- Q8.3. 什么是手语检测？
- Q8.4. 什么是身体姿态检测？
- Q8.5. 什么是OpenPose？
- Q8.6. 什么是PoseNet？
- Q8.7. 什么是ML5JS？
- Q8.8. 什么是MediaPipe？
- Q8.9. 什么是人体活动识别？
- Q8.10. 什么是ActionAI？

# GAN与神经风格迁移

> "在人工智能领域度过一年，足以让人相信上帝的存在。"
> ——艾伦·佩利斯（美国计算机科学家）

## 章节大纲

1. 9.1. 引言
2. 9.2. 生成对抗网络
3. 9.3. 神经风格迁移
4. 9.4. 对抗性机器学习
5. 9.5. 音乐生成
6. 9.6. 总结
7. 9.7. 章节复习题

## 9.1 引言

多年来，深度学习领域有许多令人兴奋的发展，例如生成对抗网络（GANs）和神经风格迁移。在本章中，我们将首先介绍GAN和神经风格迁移，然后介绍对抗性机器学习和音乐生成。

## 9.2 生成对抗网络

生成对抗网络（GAN）可能是深度学习中最令人兴奋的发展之一。GAN是一类新的深度学习神经网络，由Ian Goodfellow及其同事于2014年在蒙特利尔大学设计。Ian Goodfellow当时在Yoshua Bengio和Aaron Courville的指导下攻读机器学习博士学位。

在GAN架构中，两个神经网络（*代理*）以零和博弈的形式相互竞争，其中一个代理的收益是另一个代理的损失。GAN是一种使用深度学习方法（如卷积神经网络）生成新图像的方法。

图9.1展示了GAN的示意图，包括两个关键组件：生成器和判别器。在此示例中，生成器和判别器都基于卷积神经网络构建。GAN使用生成器从随机噪声输入生成假图像，并使用判别器将假图像与真实图像进行比较。然后，它将比较结果反馈回来并微调生成器。经过多次迭代后，生成器将能够生成逼真的图像。

![](img/0af3630b4fb74ae50fd5239700832216_499_0.png)

**图9.1：** GAN的示意图，包括两个关键组件：生成器和判别器

图9.2展示了GAN的维基百科页面和由GAN生成的逼真图像。你可以访问“This Person Does Not Exist”网站（https://thispersondoesnotexist.com/）查看更多此类图像。

以下网站展示了如何使用Keras从头开始为一维函数开发GAN的简单教程。

```
https://machinelearningmastery.com/how-to-develop-a-generative-adversarial-network-for-a-1-dimensional-function-from-scratch-in-keras/
```

![](img/0af3630b4fb74ae50fd5239700832216_500_0.png)

图9.2：GAN的维基百科页面和由GAN生成的非常逼真的图像
（来源：https://en.wikipedia.org/wiki/Generative_adversarial_network）

### 练习 9.1

从网页浏览器访问前面的网站，按照说明操作，运行代码，并评论结果。

### 9.2.1 CycleGAN

循环生成对抗网络（CycleGAN）是一种训练深度卷积神经网络以进行图像到图像转换任务的方法。CycleGAN使用循环一致性损失，使得训练无需配对数据。以下是CycleGAN项目Torch实现的GitHub站点。

```
https://github.com/junyanz/CycleGAN
```

以下是他们的PyTorch实现：

```
https://github.com/junyanz/pytorch-CycleGAN-and-pix2pix
```

使用CycleGAN，你可以将马变成斑马或将斑马变成马，你可以将画作变成照片或将照片变成画作，你还可以将照片中的夏季场景变成冬季场景或将冬季场景变成夏季场景。这真的很酷！

### 练习 9.2

下载前面的Python GitHub项目。运行程序并评论结果。

以下是CycleGAN的TensorFlow教程站点。它也有示例代码，你可以下载或在Google Colab中运行。

https://www.tensorflow.org/tutorials/generative/cyclegan

### 练习 9.3

下载前面的Python GitHub项目。运行程序并评论结果。

以下链接展示了如何使用Keras开发用于图像到图像转换的CycleGAN的简单教程。

https://machinelearningmastery.com/cyclegan-tutorial-with-keras/

基于前面的教程代码，已创建了一个名为`CycleGAN.ipynb`的IPython Notebook。要使用代码，只需登录你的Google Colab，然后上传该文件。

### 练习 9.4

从网页浏览器访问Google Colab，上传`CycleGAN.ipynb`文件，运行代码，并评论结果。

以下链接展示了另一个使用PyTorch实现的CycleGAN项目，它非常简单，只有几行代码可供使用：

https://cyxu.tv/portfolio/simplified-cyclegan-implementation-in-pytorch/

```
#克隆项目
git clone https://github.com/cy-xu/simple_CycleGAN
cd simple_CycleGAN

pip install -r requirements.txt

#从作者处下载CycleGAN数据集（例如horse2zebra）：
bash ./util/download_cyclegan_dataset.sh horse2zebra
#训练模型（与原始实现不同）：
python simple_cygan.py train
#测试模型：
python simple_cygan.py test
```

### 9.2.2 StyleGAN

基于风格的GAN架构（StyleGAN）是Nvidia于2018年12月推出的一种新型GAN。StyleGAN在数据驱动的无条件生成图像建模方面取得了最先进的成果。StyleGAN2是StyleGAN的第二个版本。

以下是使用TensorFlow实现的StyleGAN2项目的GitHub站点。使用StyleGAN和StyleGAN2，你可以将照片中的人从年轻变到年老，从女性变成男性。它通过将照片图像投影到潜在空间来实现这一点，潜在空间包含图像的压缩表示。从潜在空间中，你可以改变年龄和性别等变量。

https://github.com/NVlabs/stylegan2

以下是两个有趣的StyleGAN2 IPython Notebooks；你可以直接将它们上传到Google Colab中运行：

https://github.com/Puzer/stylegan-encoder/blob/master/Play_with_latent_directions.ipynb

https://github.com/pbaylies/stylegan-encoder/blob/master/StyleGAN_Encoder_Tutorial.ipynb

### 练习 9.5

从网页浏览器登录你的Google Colab账户，上传前面的IPython Notebooks，运行代码，并评论结果。

1. StyleGAN_Encoder_Notebook.ipynb 图9.3展示了一个有趣的Google Colab Notebook，名为1. StyleGAN_Encoder_Notebook.ipynb，用于在TensorFlow中实现的StyleGAN。有关此示例代码的更多详细信息，请参见以下链接：

https://colab.research.google.com/drive/1jrSki9OXahtnS20kcf7_ubvLkPnboJey

https://www.youtube.com/watch?v=dCKbRCUyop8

要运行代码，只需登录你的Google Colab并上传前面的IPython Notebook。

将一张高质量的照片上传到名为raw_images的子文件夹中。在IPython Notebook中运行以下命令，将原始照片图像转换为对齐的照片图像：

```
!python align_images.py raw_images/ aligned_images/ --output_size=1024
```

## 9.2.3 Pix2Pix

Pix2Pix模型是一种用于图像到图像翻译的条件生成对抗网络。Pix2Pix是荷兰公共广播网络NPO的创意成果。它作为NPO希望创建自己的人工智能系统并观察机器在分析人类创作并将其转化为逼真画作方面表现如何的一部分而被开发出来。

Pix2Pix使用了一系列特性，包括一个用于解释信息的算法、一个可以在生成时分析原始图像和输出图像的判别器，以及一个它所依赖的用于猜测图像应该是什么样子的神经网络。例如，Pix2Pix可以基于其对形状、人类绘画和现实世界的理解，将简单的线条画转换为油画。如果你是一位有造诣的艺术家，它实际上可能会输出一些有趣的东西。

以下是Pix2Pix项目的GitHub网站，使用Torch实现，展示了如何将标签转换为街景、卫星航拍图像转换为街道地图以及草图转换为照片的示例。

```
https://github.com/phillipi/pix2pix
```

### 练习 9.6

下载前面的GitHub项目，按照说明操作，运行代码，并对结果进行评论。

以下网站是一个关于如何开发用于图像到图像翻译的Pix2Pix GAN的有趣教程。
https://machinelearningmastery.com/how-to-develop-a-pix2pix-gan-for-image-to-image-translation/

> **练习 9.7**

从网络浏览器访问前面的网站，按照说明操作，运行代码，并对结果进行评论。

## 9.2.4 PULSE

通过生成模型的潜在空间探索进行自监督照片上采样（PULSE）是一个令人印象深刻的库，可以将低分辨率图像转换为高分辨率图像。它使用低分辨率图像作为输入，并使用StyleGAN生成模型在高分辨率自然图像流形中搜索感知上逼真且正确降采样的图像。
以下是PULSE项目的GitHub网站。
https://github.com/adamian98/pulse

> **练习 9.8**

下载前面的GitHub项目，按照说明操作，运行代码，并对结果进行评论。

## 9.2.5 图像超分辨率

图像超分辨率（ISR）是一个旨在通过使用新颖的残差密集网络来提升低分辨率图像的质量和分辨率的项目。以下是ISR项目的GitHub网站。
https://github.com/idealo/image-super-resolution
该项目包含用于单图像超分辨率的不同残差密集网络的Keras实现，以及使用内容损失和对抗损失组件训练这些网络的脚本。
要使用ISR库，您需要先安装它。

```
pip install ISR
```

示例9.1展示了使用ISR通过深度学习模型放大图像的Python代码。它打开一个名为`pexels-thierry-fillieul-1046492.jpg`（来自www.pexels.com）的小苍蝇图像，并使用超分辨率放大图像。首次运行时，下载模型需要一些时间。第二次运行会快得多。

```
#示例 9.1 使用ISR放大图像
#https://github.com/idealo/image-super-resolution
#pip install ISR

import numpy as np
from PIL import Image

#pip install 'h5py<3.0.0'
#pip install h5py==2.10.0
#import h5py
#h5py.run_tests()

img = Image.open('pexels-thierry-fillieul-1046492.jpg')
img.show()
lr_img = np.array(img)
from ISR.models import RDN

rdn = RDN(weights='psnr-small')
#rdn = RDN(weights='psnr-large')
#rdn = RDN(weights='noise-cancel')
sr_img = rdn.predict(lr_img)
sr_img = Image.fromarray(sr_img)
sr_img.show()
```

图9.11展示了示例9.1的输出，包括原始图像和放大后的图像（顶部）以及超分辨率图像（底部）。

如果您使用的是h5py 3.0.0或更高版本，您可能需要将其降级到版本2，例如2.10.0。您可以通过以下pip命令降级h5py库：

```
pip install 'h5py<3.0.0'
```

或

```
pip install h5py==2.10.0
```

### 练习 9.9

在您自己的图像上运行前面的程序，并对结果进行评论。尝试不同的RDN权重，例如psnr-small、psnr-large、noise-cancel，并评论其效果。

示例9.2是前面ISR程序的网络摄像头版本。

### 示例 9.2 ISR2.PY 程序

```
#示例 9.2 ISR网络摄像头
#https://github.com/idealo/image-super-resolution
#pip install ISR

import numpy as np
from PIL import Image
from imutils.video import VideoStream
import cv2
import imutils

#pip install 'h5py<3.0.0'
#pip install h5py==2.10.0
#import h5py
#h5py.run_tests()

from ISR.models import RDN

#rdn = RDN(weights='psnr-small')
#rdn = RDN(weights='psnr-large')
rdn = RDN(weights='noise-cancel')


vs = VideoStream(src=0).start()
while True:
    frame = vs.read()
    #frame = imutils.resize(frame, width=50)
    lr_img = np.array(frame)
    sr_img = rdn.predict(lr_img)
    #sr_img = Image.fromarray(sr_img)
```

## 9.2.6 二维到三维

“PIFuHD - 用于高分辨率三维人体数字化的多层级像素对齐隐式函数”（CVPR 2020）是由Facebook开发的一个库，可以将二维图像转换为三维图像。它能够利用深度神经网络，仅凭一张照片就生成令人印象深刻的三维人体形状构建。以下是PIFuHD项目的GitHub网站。

```
https://github.com/facebookresearch/pifuhd
```

它还提供了一个Google Colab Notebook示例供你尝试，参见下方链接。

```
https://colab.research.google.com/drive/11z58bl3meSzo6kFqkahMa35G5jmh2Wgt?usp=sharing
```

## 9.3 神经风格迁移

神经风格迁移是一种优化技术，它利用深度学习将一张图像以另一张图像的风格进行合成。它通常以两张图像作为输入；一张用作内容图像，另一张用作风格参考图像（例如著名画家的艺术作品），并将它们融合在一起，使得输出图像看起来像内容图像，但具有风格参考图像的风格。

以下是Keras关于神经风格迁移的网站。

```
https://keras.io/examples/generative/neural_style_transfer/
```

它也提供了一个Google Colab Notebook示例；参见下方链接。

```
https://colab.research.google.com/github/keras-team/keras-io/blob/master/examples/generative/ipynb/neural_style_transfer.ipynb
```

图9.13展示了一篇关于使用卷积神经网络像梵高一样绘画的文章。

以下链接展示了一篇关于如何使用百度的PaddlePaddle库进行神经风格迁移的文章：

https://www.pythonf.cn/read/103549

图9.14展示了一个关于如何使用百度的PaddlePaddle库进行神经风格迁移的IPython Notebook示例。它基于百度的AIStudio，你可以注册或使用你的GitHub账户登录。

图9.14：一个关于如何使用百度的PaddlePaddle库进行神经风格迁移的IPython Notebook示例
（来源：https://aistudio.baidu.com/aistudio/projectdetail/439779）

如果你有兴趣尝试不同的绘画风格，可以试试Pinterest（图9.15），在那里你可以找到不同艺术家的不同风格的绘画，比如毕加索和梵高。

示例9.3展示了一段Python代码，它使用PaddleHub框架，仅用几行代码就能执行神经风格迁移。

```
示例 9.3  PADDLE1.PY 程序

#示例 9.3 使用PaddleHub进行神经风格迁移

import cv2
import paddlehub as hub

stylepro_artistic = hub.Module(name="stylepro_artistic")
result = stylepro_artistic.style_transfer(
    images=[{
        'content': cv2.imread('people1.jpeg'),
        'styles': [cv2.imread('style2.jpg')],
        'weights': [1]
    }],
    alpha = 1.0,
    use_gpu = False,
    visualization=True,
    output_dir='result')
import matplotlib.pyplot as plt
plt.imshow(result[0]['data'])
plt.show()
```

**图9.15：** Pinterest网站，拥有不同艺术家的不同风格绘画，如毕加索和梵高
（来源：https://www.pinterest.co.uk/pin/29203097574051641/）

输出结果见图9.16。

**图9.16：** PaddlePaddle神经风格迁移示例的输出。左边是用作风格的毕加索画作。中间是原始照片。右边是风格迁移后的照片。

### 练习 9.11

修改前面的Python程序，尝试在不同的照片上应用不同的风格，运行代码，并对结果进行评论。

PaddleHub也可以处理视频。只需读出视频中的所有帧，对所有帧进行神经风格迁移，然后将帧重新组合成视频。

示例9.4a展示了如何读出视频文件`work/person.mp4`中的所有帧，并将帧保存为JPEG图像到文件夹`work/target`中。

```
示例 9.4A  PADDLE2.PY 程序

#示例 9.4a
# 读出视频中的所有帧
import cv2
from tqdm import tqdm
video = cv2.VideoCapture("work/person.mp4")
fps = video.get(cv2.CAP_PROP_FPS)
frameCount = video.get(cv2.CAP_PROP_FRAME_COUNT)
size = (int(video.get(cv2.CAP_PROP_FRAME_WIDTH)), int(video.get(cv2.CAP_PROP_FRAME_HEIGHT)))
print("Total Frames:",frameCount)
success, frame = video.read()
index = 0
for i in tqdm(range(int(frameCount)),desc='Progress'):
    if success:
        cv2.imwrite('work/target/'+str(index)+'.jpg', frame)
    success, frame = video.read()
    index += 1
```

示例9.4b展示了如何对所有帧执行神经风格迁移，并将所有迁移后的帧保存为JPG文件到子文件夹`work/result`中；这可能需要很长时间。

```
示例 9.4B  PADDLE2B.PY 程序

#示例 9.4b
# 对所有帧执行神经风格迁移
import cv2
import paddlehub as hub
from tqdm import tqdm
stylepro_artistic = hub.Module(name="stylepro_artistic")
video = cv2.VideoCapture("work/person.mp4")
fps = video.get(cv2.CAP_PROP_FPS)
frameCount = video.get(cv2.CAP_PROP_FRAME_COUNT)
size = (int(video.get(cv2.CAP_PROP_FRAME_WIDTH)), int(video.get(cv2.CAP_PROP_FRAME_HEIGHT)))
print("Total Frames:", frameCount)
success, frame = video.read()
file_paths = []
index = 0
for i in tqdm(range(int(frameCount))):
    if success and index > 33:
        result = stylepro_artistic.style_transfer(
            images=[{
                'content': frame,
                'styles': [cv2.imread('work/style.jpg')]
            }],
            visualization=True,
            output_dir='work/result')
        file_paths.append(result[0]['save_path'])
    elif success:
        filep = 'work/result/'+str(index)+'.jpg'
        cv2.imwrite(filep, frame)
        file_paths.append(filep)
    success, frame = video.read()
    index += 1
```

示例9.4c展示了如何将前面代码中保存的所有迁移后的帧重新组合成一个视频。

```
示例 9.4C  PADDLE2C.PY 程序

# 示例 9.4c
# 接下来将所有帧重新组合成一个视频
import os
import cv2
import datetime
file_dict = {}
video = cv2.VideoCapture("work/person.mp4")
fps = video.get(cv2.CAP_PROP_FPS)
frameCount = video.get(cv2.CAP_PROP_FRAME_COUNT)
size = (int(video.get(cv2.CAP_PROP_FRAME_WIDTH)),
int(video.get(cv2.CAP_PROP_FRAME_HEIGHT)))
for i in os.listdir('work/result/'):
    filename, file_extension = os.path.splitext(i)
    if file_extension != '.jpg':
        continue
    file_dict['work/result/'+i] = float(i.replace('ndarray_','')
.replace('.jpg',''))
file_dict = sorted(file_dict.items(),key = lambda x:x[1])
videoWriter = cv2.VideoWriter('trans.avi', cv2.VideoWriter_
fourcc(*"MJPG"), fps, size)
flag = True
for i in file_dict:
    if flag:
        for j in range(34):
            videoWriter.write(cv2.imread('work/target/0.jpg'))
        flag = False
    videoWriter.write(cv2.imread(i[0]))
videoWriter.release()
cv2.destroyAllWindows()
```

图9.17展示了前面代码的输出，包括原始视频帧（左）、用作风格的毕加索画作（中）和风格迁移后的帧图像（右）。

**图9.17：** 原始视频帧（左）、用作风格的毕加索画作（中）和风格迁移后的帧图像（右）

### 练习 9.12

修改前面的Python代码，将它们合并成一个Python程序，尝试在不同的视频上应用不同的风格，运行代码，并对结果进行评论。

## 9.4 对抗性机器学习

对抗性机器学习是一个研究领域，它试图通过提供欺骗性输入来愚弄机器学习模型。它安排输入数据以利用特定的漏洞并破坏结果。例如，它可以通过微小、有意的特征扰动来修改输入图像，从而导致机器学习模型做出错误的预测。

更多详情，请参阅以下内容：
https://en.wikipedia.org/wiki/Adversarial_machine_learning
https://openai.com/blog/adversarial-example-research/

图9.18展示了一篇关于通过对抗性攻击破解神经网络的文章，其中在熊猫图像上添加了微小的噪声（0.007x），导致机器学习模型以99.3%的置信度将其错误分类为长臂猿。

## 9.5 音乐生成

音乐生成也是一个令人兴奋的研究领域。它通常在一组乐器数字接口（MIDI）文件（如莫扎特的音乐）上训练一个深度学习神经网络模型。训练重点在于和声、节奏和风格的模式。训练完成后，它就能预测新的音乐音符。

以下是一篇关于如何使用LSTM网络训练和创作音乐的有趣文章。它基于Music21库（https://web.mit.edu/music21/）。
https://www.toutiao.com/i6797601979804680717/?channel=news_tech

相应的代码保存在一个名为`Music21_Midi.ipynb`的文件中。最简单的方法是将其上传到你的Google Colab账户并在GPU上运行，因为训练需要一些时间；参见图9.21。

![](img/0af3630b4fb74ae50fd5239700832216_520_0.png)

## 练习 9.13

从网络浏览器访问以下网站，选择一个不同的古典音乐钢琴数据集，相应地修改前面的程序，运行代码，并对结果进行评论。
http://www.piano-midi.de/

WaveNet是Google DeepMind开发的另一个强大的生成模型，用于创建你自己的音频；有关DeepMind WaveNet网站的更多详情，请参见以下链接。然而，DeepMind并未提供WaveNet的任何源代码。
https://deepmind.com/blog/article/wavenet-generative-model-raw-audio

有几种实现WaveNet的尝试。以下GitHub仓库，WaveNet Keras实现，包含了WaveNet的基本实现，如DeepMind发表的论文 https://arxiv.org/pdf/1609.03499.pdf 所述。
https://github.com/peustr/wavenet

图9.22展示了WaveNet Keras实现的Google Colab Notebook示例。你可以在名为WaveNet_Keras.ipynb的文件中找到完整代码。

以下是另一个名为“DeepMind's WaveNet的TensorFlow实现”的GitHub项目。该项目是用于音频生成的WaveNet生成神经网络架构的TensorFlow实现。
https://github.com/ibab/tensorflow-wavenet

![](img/0af3630b4fb74ae50fd5239700832216_521_0.png)

除了生成音乐，WaveNet还可以用于生成文本和图像。请参见以下GitHub仓库：
https://github.com/Zeta36/tensorflow-text-wavenet
https://github.com/Zeta36/tensorflow-image-wavenet

图9.23展示了使用WaveNet进行文本生成的Google Colab Notebook示例。你可以在名为WaveNet_Text.ipynb的文件中找到完整代码。

![](img/0af3630b4fb74ae50fd5239700832216_521_1.png)

## 练习 9.14

从网络浏览器登录你的Google Colab账户，上传`WaveNet_Text.ipynb`文件，运行代码，并对结果进行评论。

## 9.6 总结

本章涵盖了一些令人兴奋的AI主题，例如生成对抗网络（GAN）、神经风格迁移、对抗性机器学习和音乐生成。

生成对抗网络（GAN）可以说是AI研究中最令人兴奋的主题之一，它使用一个生成器和一个判别器来生成逼真的输出（通常是图像）。常见的GAN实现类型有CycleGAN和StyleGAN。

Pix2Pix是一种用于图像到图像转换的条件GAN。

神经风格迁移是一种优化技术，它接收两张图像——一张内容图像和一张风格参考图像——并将它们融合成一张图像。

对抗性机器学习是一种通过提供欺骗性输入来欺骗机器学习模型的技术。

音乐生成也是一个令人兴奋的研究领域，可以在一组音乐文件上进行训练，从而从中生成新的音乐音符。

## 9.7 章节复习题

- Q9.1. 什么是生成对抗网络（GAN），它是如何工作的？
- Q9.2. 什么是CycleGAN？
- Q9.3. 什么是StyleGAN？
- Q9.4. 什么是Pix2Pix？
- Q9.5. 什么是PULSE？
- Q9.6. 什么是神经风格迁移？
- Q9.7. 什么是对抗性机器学习？
- Q9.8. 你可以用哪些方法欺骗图像分类模型？
- Q9.9. 如何避免在人脸或人物检测中被发现？
- Q9.10. 什么是音乐生成？

# 第10章

# 自然语言处理

> “有些人称之为人工智能，但现实是这项技术将增强我们。所以，我认为我们不是要发展人工智能，而是要增强我们的智能。”
—吉尼·罗梅蒂（美国商业高管，IBM前董事长、总裁兼首席执行官）

## 章节大纲

- 10.1 引言
- 10.2 文本摘要
- 10.3 文本情感分析
- 10.4 文本/诗歌生成
- 10.5 文本转语音与语音转文本
- 10.6 机器翻译
- 10.7 光学字符识别
- 10.8 二维码
- 10.9 PDF和DOCX文件
- 10.10 聊天机器人与问答系统
- 10.11 总结
- 10.12 章节复习题

## 10.1 引言

自然语言处理（NLP）是人工智能中另一个广受研究的子领域。它致力于开发能够处理和理解人类语言、从中检索有意义的信息片段，甚至生成文本输出/对话的应用程序和服务。NLP的一些实际应用包括文本摘要、文本情感分析、文本生成、语音识别、翻译、聊天机器人等。NLP已广泛应用于商业、金融、保险和医疗保健领域。

NLP的发展大致可分为三个阶段：

- **符号NLP（1950年代至1990年代初）：** 这是基于规则的NLP，计算机通过应用一组规则来处理语言。
- **统计NLP（1990年代至2010年代）：** 这是使用大量数据和机器学习算法来训练NLP模型的过程。一旦训练完成，模型就能自动处理文本。
- **神经NLP（2010年代至今）：** 这是深度学习神经网络应用于自然语言处理的时期。

NLP有以下常见任务：

- **词汇分析：** 它通过识别和分析单词的结构，将一大段文本分解为段落、句子和单词。
- **句法分析：** 这涉及分析句子中的单词语法，并以显示单词之间关系的方式排列单词。
- **语义分析：** 这从文本中提取与语言无关的含义。
- **指代分析：** 指代分析考虑文本的上下文。它考虑句子结束前的含义。例如：“他在谷歌工作。”在这个句子中，“他”必须在前一句中有所指代。
- **语用分析：** 语用分析处理语言的整体沟通和解释。它涉及在各种情况下推导语言的有意义用法。

以下是流行且易于使用的NLP库。

### 10.1.1 自然语言工具包

自然语言工具包（NLTK）是一套用于符号和统计自然语言处理的Python库。NLTK通常用作教育和研究工具。它通常不用于生产应用。然而，由于其易用性，可用于构建令人兴奋的程序。

NLTK支持以下功能：

- 分词
- 词性标注（POS）

## 10.1.2 spaCy

spaCy 是一个免费的开源自然语言处理库，使用 Python 和 Cython 编程语言编写。它旨在实现快速且适用于生产环境。spaCy 专注于为生产用途提供软件。

spaCy 支持以下功能：

- 分词
- 词性标注
- 命名实体识别
- 文本分类
- 情感分析
- 依存句法分析
- 词向量

spaCy 可用于以下示例：

- 自动补全与自动纠错
- 评论分析
- 文本摘要

## 10.1.3 Gensim

Gensim 是一个 Python 自然语言处理框架，通常用于无监督主题建模和相似度检测。它并非通用型自然语言处理库，但目前支持多种其他自然语言处理任务，例如将词语转换为向量（word2vec）、文档转换为向量（doc2vec）、查找文本相似度以及文本摘要。

Gensim 支持以下功能：

- 潜在语义分析
- 非负矩阵分解
- TF-IDF

Gensim 可用于以下示例：

- 将文档转换为向量
- 查找文本相似度
- 文本摘要

## 10.1.4 TextBlob

TextBlob 是一个为处理文本数据而设计的简单 Python 库。TextBlob 支持对文本数据进行复杂分析和操作，例如词性标注、名词短语提取、情感分析、分类、翻译等。

TextBlob 支持以下功能：

- 词性标注
- 名词短语提取
- 情感分析
- 文本分类
- 语言翻译
- 句法解析
- WordNet 集成

TextBlob 可用于以下示例：

- 情感分析
- 拼写纠正
- 翻译与语言检测

## 10.2 文本摘要

文本摘要 是自然语言处理中最重要的任务之一；它是一种在不丢失整体意义的前提下，为长文本生成简洁精确摘要的技术。

示例 10.1 展示了使用 SpaCy 库进行自然语言处理的一些 Python 示例代码。要使用 SpaCy 库，你需要先安装它。

```
pip install spacy
```

要下载英文词典，请使用以下命令：

```
python -m spacy download en_core_web_sm
```

对于 Windows 用户，你还需要下载并安装 Microsoft Visual C++ Redistributable。

https://aka.ms/vs/16/release/vc_redist.x64.exe

以下基于 spaCy 的示例，首先读取一段文本，然后找出所有句子、词元（或关键词）和词元还原结果。在自然语言处理中，*词元还原* 是指在确保还原后的形式仍属于该语言的前提下，减少单词屈折变化的过程。这种还原后的形式或词根被称为 *词元*。最后，它找出使用频率最高的词和独特的词。

### 示例 10.1：SPACY1.PY 程序

```
# 示例 10.1 spaCy 示例 - 从文本中找出常见词和独特词
# pip install spacy
# python -m spacy download en_core_web_sm
# https://aka.ms/vs/16/release/vc_redist.x64.exe

import spacy
nlp = spacy.load('en_core_web_sm')

introduction_text = ('London is the capital of the UK,'
                     ' with a population of nearly 9 millions people.'
                     ' London is one of the most diverse cities in the world.'
                     ' London has over 100 museums, galleries and exhibitions.'
                     ' London has 40 universities and higher education institutions.'
                     ' London has over 15,500 restaurants, serving Italian, Indian, Thai and Chinese cuisines.'
                     ' London is also one of the world''s capitals of finance, fashion, arts and entertainment.')

#file_name = 'london.txt'
#introduction_text = open(file_name).read()

introduction_doc = nlp(introduction_text)

print("#Sentences ===================================================")
sentences = list(introduction_doc.sents)
print(len(sentences))
for sentence in sentences:
    print (sentence)

# Extract tokens for the given doc
print("#Tokens ============================================================")
for token in introduction_doc:
    print (token, token.idx)
print("#Tokens not in the stop list =====================================")
for token in introduction_doc:
    if not token.is_stop:
        print (token)

print("#Lemmatization ====================================================")
for token in introduction_doc:
    print (token, token.lemma_)

print("#Word Frequency ===================================================")
from collections import Counter
# Remove stop words and punctuation symbols
words = [token.text for token in introduction_doc
         if not token.is_stop and not token.is_punct]
word_freq = Counter(words)
# 5 commonly occurring words with their frequencies
common_words = word_freq.most_common(5)
print (common_words)

print("#Unique words =====================================================")
unique_words = [word for (word, freq) in word_freq.items() if freq == 1]
print (unique_words)
```

以下是部分输出结果，展示了句子、词元、词元还原和词频。

```
#Sentences ==========================================================
6
London is the capital of the UK, with a population of nearly 9 millions people.
London is one of the most diverse cities in the world.
London has over 100 museums, galleries and exhibitions.
London has 40 universities and higher education institutions.
London has over 15,500 restaurants, serving Italian, Indian, Thai and Chinese cuisines.
London is also one of the worlds capitals of finance, fashion, arts and entertainment.
#Tokens =============================================================
London 0
is 7
the 10
capital 14
of 22
the 25
UK 29
, 31
with 33
a 38
population 40
of 51
nearly 54
9 61
millions 63
... ...
.
#Lemmatization ========================================
London London
is be
the the
capital capital
... ...
.
#Word Frequency ========================================
[('London', 6), ('capital', 1), ('UK', 1), ('population', 1), ('nearly', 1)]
#Unique words ========================================
['capital', 'UK', 'population', 'nearly', '9', 'millions', 'people',
'diverse', 'cities', 'world', '100', 'museums', 'galleries', 'exhibitions',
'40', 'universities', 'higher', 'education', 'institutions', '15,500',
'restaurants', 'serving', 'Italian', 'Indian', 'Thai', 'Chinese',
'cuisines', 'worlds', 'capitals', 'finance', 'fashion', 'arts',
'entertainment']
```

### 练习 10.1

修改前面的代码，尝试不同的文本，运行代码，并对结果进行评述。

示例 10.2 展示了更多使用 SpaCy 库进行文本摘要的 Python 示例代码。它分几个步骤工作。第一步是获取所有关键词。第二步是根据最常见的词计算句子强度。第三步是根据句子强度，使用排名前三的句子对文本进行摘要。

### 示例 10.2：SPACY2.PY 程序

```
#示例 10.2 基于句子强度的摘要
# pip install spacy
# python -m spacy download en_core_web_sm
# https://aka.ms/vs/16/release/vc_redist.x64.exe

import spacy
from spacy.lang.en.stop_words import STOP_WORDS
from string import punctuation
from collections import Counter
from heapq import nlargest

#nlp = spacy.load('en')
nlp = spacy.load('en_core_web_sm')

introduction_text = ('London is the capital of the UK,'
                     ' with a population of nearly 9 millions people.'
                     ' London is one of the most diverse cities in the world.'
                     ' London has over 100 museums, galleries and exhibitions.'
                     ' London has 40 universities and higher education institutions.'
                     ' London has over 15,500 restaurants, serving Italian, Indian, Thai and Chinese cuisines.'
                     ' London is also one of the world''s capitals of finance, fashion, arts and entertainment.')

doc = nlp(introduction_text)

print("1. Keywords =============================================")
keyword = []
stopwords = list(STOP_WORDS)
pos_tag = ['PROPN','ADJ','NOUN','VERB']
for token in doc:
    if(token.text in stopwords or token.text in punctuation):
        continue
    if(token.pos_ in pos_tag):
        keyword.append(token.text)
print(keyword)

freq_word = Counter(keyword)
print(freq_word.most_common(5))

print("2. Sentence Strength ====================================")
sent_strength = {}
for sent in doc.sents:
    for word in sent:
        if word.text in freq_word.keys():
            if sent in sent_strength.keys():
                sent_strength[sent]+=freq_word[word.text]
            else:
                sent_strength[sent]=freq_word[word.text]
print(sent_strength)
```

print("6. 总结 =============================================")
summerized_sentences = nlargest(3,sent_strength,key=sent_strength.get)
print(summerized_sentences)

## 练习 10.2

修改前面的代码，尝试不同的文本，运行代码，并对结果进行评论。

示例 10.3 展示了一个使用 Gensim 库进行文本摘要和关键词提取的 Python 示例代码。它将文本摘要化为原来的 50%（`summarize(text, ratio = 0.5)`）。同样，你需要先安装 Gensim 库。

```
pip install gensim
```

## 示例 10.3：GENSIM.PY 程序

```
# 示例 10.3：Gensim.py 程序
# https://radimrehurek.com/gensim/
# pip install gensim==3.8
# 注意：摘要功能在 gensim>4.0 版本中已被移除
from gensim.summarization import summarize
# 如何从句子列表创建字典？
text = '''
    Artificial intelligence (AI), is intelligence demonstrated by machines,
    unlike the natural intelligence displayed by humans and animals.
    Leading AI textbooks define the field as the study of "intelligent agents":
    any device that perceives its environment and takes actions that maximize its
    chance of successfully achieving its goals.[3] Colloquially, the term
    "artificial intelligence" is often used to describe machines (or computers)
    that mimic "cognitive" functions that humans associate with the human mind,
    such as "learning" and "problem solving".[4]
'''

print(summarize(text, ratio = 0.5))

from gensim.summarization import keywords
print(keywords(text))
```

这是示例的输出，展示了摘要和关键词：

```
Artificial intelligence (AI), is intelligence demonstrated by machines,
unlike the natural intelligence displayed by humans and animals.
Leading AI textbooks define the field as the study of "intelligent agents":
"artificial intelligence" is often used to describe machines (or computers)

intelligent
artificial intelligence
cognitive
humans
human
machines
```

## 练习 10.3

修改前面的代码，尝试不同的摘要比例和不同的文本，运行代码，并对结果进行评论。

示例 10.4 展示了一些 Python 示例代码，说明如何读取维基百科页面的内容并使用 Gensim 库进行文本摘要。

## 示例 10.4：GENSIMWIKI.PY 程序

```
# 示例 10.4：使用 gensim 摘要维基页面
#!pip install wikipedia

from gensim.summarization.summarizer import summarize
from gensim.summarization import keywords
import wikipedia

wikisearch = wikipedia.page("Artificial_intelligence")
wikicontent = wikisearch.content

# 摘要（原始内容的 0.5%）。
summ = summarize(wikicontent, ratio = 0.05)
print(summ)
```

这是示例输出的一部分，展示了 0.05% 的摘要：

> Colloquially, the term "artificial intelligence" is often used to describe machines (or computers) that mimic "cognitive" functions that humans associate with the human mind, such as "learning" and "problem solving". As machines become increasingly capable, tasks considered to require "intelligence" are often removed from the definition of AI, a phenomenon known as the AI effect.

... ...

Dick considers the idea that our understanding of human subjectivity is altered by technology created with artificial intelligence.

示例 10.5 展示了前面 Python 示例代码的另一个版本，它读取维基百科页面的内容，将内容保存到文本文件中，读取文本文件的内容，并使用 Gensim 库进行文本摘要。

## 示例 10.5：GENSIMWIKI2.PY 程序

```
# 示例 10.5：使用 gensim 摘要维基页面
#!pip install wikipedia

from gensim.summarization.summarizer import summarize
from gensim.summarization import keywords
import wikipedia

wikisearch = wikipedia.page("Artificial_intelligence")
wikicontent = wikisearch.content

# 将内容保存到文本文件
with open("wiki.txt", 'w', encoding='utf-8') as f:
    print(wikicontent, file=f)

from smart_open import smart_open
text = " ".join((line for line in smart_open('wiki.txt',
    encoding='utf-8')))

# 摘要（原始内容的 0.5%）。
summ = summarize(text, ratio = 0.05)
print(summ)
```

## 练习 10.4

修改前面的代码，尝试不同的摘要比例和不同的维基百科主题，运行代码，并对结果进行评论。

示例 10.6 展示了一些 Python 示例代码，说明如何使用 TextBlob 库分析文本；显示标签、名词、单词和句子；以及进行情感分析。

## 示例 10.6：TEXTBLOB.PY 程序

```
# 示例 10.6 TextBlob
# https://textblob.readthedocs.io/en/dev/
#!pip install textblob
#!pip install nltk
#!python -m textblob.download_corpora

from textblob import TextBlob

text = '''
Artificial intelligence (AI), is intelligence demonstrated by machines,
    unlike the natural intelligence displayed by humans and animals.
    Leading AI textbooks define the field as the study of "intelligent agents":
    any device that perceives its environment and takes actions that
    maximize its
    chance of successfully achieving its goals.[3] Colloquially, the
    term
    "artificial intelligence" is often used to describe machines (or
    computers)
    that mimic "cognitive" functions that humans associate with the
    human mind,
    such as "learning" and "problem solving".[4]
'''

blob = TextBlob(text)
print(blob.tags)
print(blob.noun_phrases)

#分词
print(blob.words)
print(blob.sentences)

#情感分析
blob = TextBlob("This is a cool gadget!")
print(blob.sentiment)
blob = TextBlob("I am not really interested!")
print(blob.sentiment)
```

这是示例的输出，展示了摘要和关键词：

```
[('Artificial', 'JJ'), ('intelligence', 'NN'), ('AI', 'NNP'), ('is', 'VBZ'),
('intelligence', 'NN'), ('demonstrated', 'VBN'), ('by', 'IN'), ('machines',
'NNS'), ('unlike', 'IN'), ('the', 'DT'), ('natural', 'JJ'), ('intelligence',
'NN'), ('displayed', 'VBN'), ('by', 'IN'), ('humans', 'NNS'), ('and', 'CC'),
('animals', 'NNS'), ('Leading', 'VBG'), ('AI', 'NNP'), ('textbooks', 'NNS'),
('define', 'VBP'), ('the', 'DT'), ('field', 'NN'), ('as', 'IN'), ('the', 'DT'),
('study', 'NN'), ('of', 'IN'), ('intelligent', 'JJ'), ('agents', 'NNS'),
('any', 'DT'), ('device', 'NN'), ('that', 'WDT'), ('perceives', 'VBZ'), ('its', 'PRP$'), ('environment', 'NN'), ('and', 'CC'), ('takes', 'VBZ'), ('actions', 'NNS'), ('that', 'IN'), ('maximize', 'VB'), ('its', 'PRP$'), ('chance', 'NN'), ('of', 'IN'), ('successfully', 'RB'), ('achieving', 'VBG'), ('its', 'PRP$'), ('goals', 'NNS'), ('[', 'RB'), ('3', 'CD'), (']', 'NNP'), ('Colloquially', 'NNP'), ('the', 'DT'), ('term', 'NN'), ('artificial', 'JJ'), ('intelligence', 'NN'), ('is', 'VBZ'), ('often', 'RB'), ('used', 'VBN'), ('to', 'TO'), ('describe', 'VB'), ('machines', 'NNS'), ('or', 'CC'), ('computers', 'NNS'), ('that', 'IN'), ('mimic', 'JJ'), ('cognitive', 'JJ'), ('functions', 'NNS'), ('that', 'WDT'), ('humans', 'NNS'), ('associate', 'VBP'), ('with', 'IN'), ('the', 'DT'), ('human', 'JJ'), ('mind', 'NN'), ('such', 'JJ'), ('as', 'IN'), ('learning', 'VBG'), ('and', 'CC'), ('problem', 'NN'), ('solving', 'NN'), ('[', 'RB'), ('4', 'CD'), (']', 'NNS')]
['artificial', 'ai', 'natural intelligence', 'ai', 'intelligent agents',
'colloquially', 'artificial intelligence', 'describe machines', 'human mind']

['Artificial', 'intelligence', 'AI', 'is', 'intelligence', 'demonstrated',
'by', 'machines', 'unlike', 'the', 'natural', 'intelligence', 'displayed',
'by', 'humans', 'and', 'animals', 'Leading', 'AI', 'textbooks', 'define',
'the', 'field', 'as', 'the', 'study', 'of', 'intelligent', 'agents', 'any',
'device', 'that', 'perceives', 'its', 'environment', 'and', 'takes', 'actions',
'that', 'maximize', 'its', 'chance', 'of', 'successfully', 'achieving', 'its',
'goals', '3', 'Colloquially', 'the', 'term', 'artificial', 'intelligence',
'is', 'often', 'used', 'to', 'describe', 'machines', 'or', 'computers', 'that',
'mimic', 'cognitive', 'functions', 'that', 'humans', 'associate', 'with',
'the', 'human', 'mind', 'such', 'as', 'learning', 'and', 'problem', 'solving',
'4']

[Sentence("Artificial intelligence (AI), is intelligence demonstrated by machines,
    unlike the natural intelligence displayed by humans and animals."),
Sentence("Leading AI textbooks define the field as the study of "intelligent
agents":
    any device that perceives its environment and takes actions that maximize its
    chance of successfully achieving its goals."), Sentence("[3] Colloquially,
the term
    "artificial intelligence" is often used to describe machines (or computers)
    that mimic "cognitive" functions that humans associate with the human mind,
    such as "learning" and "problem solving"."), Sentence("[4]")]

Sentiment(polarity=0.4375, subjectivity=0.65)
Sentiment(polarity=-0.15625, subjectivity=0.5)
```

示例 10.7 展示了一些 Python 示例代码，可以读取来自 Google 和 BBC 网站的 RSS（RDF 站点摘要或真正简单的聚合）新闻源。你需要安装几个库来解析 XML/HTML：

```
pip install beautifulsoup4
pip install lxml
```

## 示例 10.7：GOOGLENEWS.PY 程序

```python
#示例 10.7 读取 RSS 新闻源
# https://www.w3resource.com/python-exercises/basic/python-basic-1-exercise-8.php
# pip install BeautifulSoup4
# pip install lxml

import bs4
from bs4 import BeautifulSoup as soup
from urllib.request import urlopen

url="https://news.google.com/news/rss"
url="http://feeds.bbci.co.uk/news/rss.xml"
Client=urlopen(url)
page=Client.read()
Client.close()

soup_page=soup(page,"xml")
news_list=soup_page.findAll("item")
word = "UK"
# 打印包含关键词的新闻
for news in news_list:
    if word in news.title.text:
        #print(news)
        print(news.title.text)
        print(news.description.text)
        print(news.link.text)
        print(news.pubDate.text)
        print("="*80)
```

以下是输出结果的节选。如你所见，它读取并显示了所有标题中包含关键词“UK”的最新 BBC 新闻源。

```
气候变化：英国是否有望实现其目标？
随着英国准备主办全球气候峰会，政府是否有望兑现其自身承诺？
https://www.bbc.co.uk/news/58160547?at_medium=RSS&at_campaign=KARANGA
Fri, 22 Oct 2021 13:19:46 GMT
================================================================================
英国的绿色计划足以阻止气候变化吗？
对道路、航空和化石燃料钻探的支持可能会削弱英国在 COP26 上的绿色信誉。
https://www.bbc.co.uk/news/science-environment-58973826?at_medium=RSS&at_campaign=KARANGA
Wed, 20 Oct 2021 09:10:54 GMT
================================================================================
什么是净零排放，英国和其他国家做得如何？
专家建议发达国家设定目标，到 2050 年将排放量减少至净零。
https://www.bbc.co.uk/news/science-environment-58874518?at_medium=RSS&at_campaign=KARANGA
Tue, 19 Oct 2021 15:31:27 GMT
=================================================================
什么是 Covid B 计划，今年冬天英国各地的规定是什么？
卫生服务机构呼吁在英格兰实施更严格的 Covid 限制措施，以保护 NHS。
https://www.bbc.co.uk/news/explainers-52530518?at_medium=RSS&at_campaign=KARANGA
Mon, 25 Oct 2021 08:19:01 GMT
=================================================================
英国的 Covid-19：我所在地区有多少冠状病毒病例？
探索英国冠状病毒的数据，了解你所在地区有多少病例。
https://www.bbc.co.uk/news/uk-51768274?at_medium=RSS&at_campaign=KARANGA
Mon, 25 Oct 2021 16:42:40 GMT
=================================================================
Covid：为什么英国的病例如此之高？
英国的感染率高于大多数邻国，科学家们担心一个艰难的冬天。
https://www.bbc.co.uk/news/health-58954793?at_medium=RSS&at_campaign=KARANGA
Fri, 22 Oct 2021 13:37:29 GMT
=================================================================
```

## 练习 10.5

修改前面的代码，尝试不同的 RSS 新闻源和搜索不同的新闻，运行代码，并对结果进行评论。

如果你有一个关键词列表，可以使用正则表达式库或 `any()` 函数来搜索文本，查看它是否包含这些关键词。参见示例 10.8。

## 示例 10.8：GOOGLENEWS1.PY 程序

```python
#示例 10.8 在新闻源中搜索关键词 import re

search_list = ['bbc', 'google', 'yahoo']
long_string = 'Read RSS news from bbc and '
if re.compile('|'.join(search_list),re.IGNORECASE).
search(long_string):
    print("Key words present")
else:
    print("Key words not present")

results = any(item in long_string for item in search_list)
print(results)
```

示例 10.9 是另一个读取和显示来自 Google 和 BBC 的新闻源的例子。你需要先通过输入以下命令安装 `feedparser` 库：

```
pip install feedparser
```

## 示例 10.9：GOOGLENEWS2.PY 程序

```python
# 示例 10.9 使用 feedparser 读取新闻源
# https://codeloop.org/how-to-read-google-rss-feeds-in-python/
# pip install feedparser
import feedparser

def getHeadlines(rss_url):
    headlines = []
    feed = feedparser.parse(rss_url)
    for newsitem in feed['items']:
        #print(newsitem)
        item = newsitem['title']+"\n"+newsitem['link']+"\n"+newsitem['published']
        headlines.append(item)
    return headlines

allheadlines = []
newsurls = {
    'googlenews': 'https://news.google.com/news/rss/',
    'bbcnews':"http://feeds.bbci.co.uk/news/rss.xml"
}

for key, url in newsurls.items():
    allheadlines.extend(getHeadlines(url))

for hl in allheadlines:
    print(hl)
    print("="*80)
```

以下是输出结果的节选。如你所见，它读取并显示了所有最新的新闻源。

```
{"Five dead in US Capitol riot after Donald Trump's supporters storm Washington - everything we know - The Telegraph", 'https://news.google.com/__i/rss/rd/articles/CBMibGh0dHBzOi8vd3d3LnRlbGVncmFwaC5jby51ay9uZXdzLzIwMjEvMDEvMDgvdXMtY2FwaXRvbC1yaW90LXByb3Rlc3Qtc2hvdWQtdGhlLXdpbmRvd3MtZXZlcnl0aGluZy13ZS1rbm93LXRoZS10ZWxlZ3JhcGgvaW50ZXJuYXRpb25hbC91cy1jYXBpdG9sLXJpb3QtZG9uYWxkLXRydW1wLXN1cHBvcnRlcnMtc3Rvcm0td2FzaGluZ3Rvbi1ldmVyeXRoaW5nLXdlLWtub3c/dm09Y21CaUdod0RIWjBPb2I4dmQzZDNMblJsYkdWbmNGV2FjQ2pieTUxYXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YVc5MGxYQnlCM1JscTNRdGNoZDJob0NMb1lYQnctWVc1bEMxM2E2OGQ0R2lsWkMxMGNuVnRDQzFaYnd3YjMwZVp4WjNMM0lCQ0doR0hkb0hIemJpOGQzZDNMblJsYkdWbmNGV2FjQ2pieTUxYXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF5YXk5dVpYZHpsWjR3bU1qRXZNREVmVk1EZ3ZkWE10WTJGd2FYUnZiQzF

## 10.3 文本情感分析

文本情感分析是另一项重要的自然语言处理任务。文本情感分析对文本（如电影评论或推特消息）进行分析，并试图预测文本的情感（积极、消极和中性）。

![](img/0af3630b4fb74ae50fd5239700832216_542_0.png)

**图 10.1：** NLTK 示例代码的词云输出

示例 10.11 展示了一个使用 NLTK 库进行文本情感分析的例子。正如你在示例中所见，NLTK 库使得分析文本情感变得简单；它只需要三行代码。

```
示例 10.11：NLTK SENTIMENT.PY 程序

# 示例 10.11 NLTK Sentiment
from nltk.sentiment import SentimentIntensityAnalyzer
sia = SentimentIntensityAnalyzer()
print(sia.polarity_scores("London is really beautiful!"))
```

这是代码的输出，显示该文本是积极的，置信度超过 59.9%。

```
{'neg': 0.0, 'neu': 0.401, 'pos': 0.599, 'compound': 0.6689}
```

```
练习 10.7

修改前面的代码，使用 while 循环从键盘输入一个句子并执行情感分析，运行代码，并对结果进行评论。提示：使用 line = input("Enter your sentence: ") 从键盘获取文本。
```

以下链接展示了一个关于使用 Python 进行情感分析（观点挖掘）的有趣 NLP 教程。它还展示了一个对女性服装评论进行情感分析的例子。情感分析已广泛应用于市场监控、跟踪客户反馈、推荐系统等领域。

```
https://pub.towardsai.net/sentiment-analysis-opinion-mining-with-python-nlp-tutorial-d1f173ca4e3c
```

它还提供了一个 IPython Notebook 和相应的 Google Colab Notebook。

```
https://colab.research.google.com/drive/1eosolvfJqXi9xQHMLtmE91_pfq_RM8zF?usp=sharing
https://github.com/towardsai/tutorials/tree/master/sentiment_analysis_tutorial
```

## 10.4 文本/诗歌生成

文本生成和诗歌生成是有趣的 NLP 应用。以下是使用 LSTM 模型在 *《爱丽丝梦游仙境》* 文本上进行训练，并基于训练模型生成新文本的示例。它包含两个 Python 程序，基于示例代码 (https://machinelearningmastery.com/text-generation-lstm-recurrent-neural-networks-python-keras/) 修改而来。

第一个 Python 程序是在 *《爱丽丝梦游仙境》* 文本上训练一个逐字符的 LSTM 模型，该文本可以从古腾堡计划下载。参见示例 10.12。

```
https://www.gutenberg.org/ebooks/11
```

```
# 示例 10.12 训练一个逐字符的 LSTM 预测模型
# 基于以下内容修改：
# https://machinelearningmastery.com/text-generation-lstm-recurrent-neural-networks-python-keras/
# Text Generation With LSTM Recurrent Neural Networks in Python with Keras
# Larger LSTM Network to Generate Text for Alice in Wonderland
import numpy
from keras.models import Sequential
from keras.layers import Dense
from keras.layers import Dropout
from keras.layers import LSTM
from keras.callbacks import ModelCheckpoint
from keras.utils import np_utils

# 加载 ASCII 文本并转换为小写
# 准备编码为整数的输入输出对数据集
def get_textdata(filename):
    raw_text = open(filename, 'r', encoding='utf-8').read()
    raw_text = raw_text.lower()
    # 创建唯一字符到整数的映射
    chars = sorted(list(set(raw_text)))
    char_to_int = dict((c, i) for i, c in enumerate(chars))
    # 总结加载的数据
    n_chars = len(raw_text)
    n_vocab = len(chars)
    print ("Total Characters: ", n_chars)
    print ("Total Vocab: ", n_vocab)

    seq_length = 100
    dataX = []
    dataY = []
    for i in range(0, n_chars - seq_length, 1):
        seq_in = raw_text[i:i + seq_length]
        seq_out = raw_text[i + seq_length]
        dataX.append([char_to_int[char] for char in seq_in])
        dataY.append(char_to_int[seq_out])
    n_patterns = len(dataX)
    print ("Total Patterns: ", n_patterns)
    # 将 X 重塑为 [样本数, 时间步长, 特征数]
    X = numpy.reshape(dataX, (n_patterns, seq_length, 1))
    # 归一化
    X = X / float(n_vocab)
    # 对输出变量进行独热编码
    y = np_utils.to_categorical(dataY)
    return X, y

# 定义 LSTM 模型
def get_model(X, y):
    model = Sequential()
    model.add(LSTM(256, input_shape=(X.shape[1], X.shape[2]), return_sequences=True))
    model.add(Dropout(0.2))
    model.add(LSTM(256))
    model.add(Dropout(0.2))
    model.add(Dense(y.shape[1], activation='softmax'))
    model.compile(loss='categorical_crossentropy', optimizer='adam')
    # 定义检查点
    filepath="weights-improvement-{epoch:02d}-{loss:.4f}-bigger.hdf5"
    checkpoint = ModelCheckpoint(filepath, monitor='loss', verbose=1, save_best_only=True, mode='min')
    callbacks_list = [checkpoint]
    return model,callbacks_list

# 主函数
filename = "wonderland.txt"
X,y = get_textdata(filename)
model,callbacks_list = get_model(X, y)
# 训练模型
model.fit(X, y, epochs=50, batch_size=64, callbacks=callbacks_list)
```

第二个 Python 程序，如示例 10.13 所示，使用训练好的 LSTM 模型生成新文本。

### 示例 10.13：WONDERLAND2.PY 程序

```
# 示例 10.13 基于示例 10.12 训练的模型生成文本
# 基于以下内容修改：
# https://machinelearningmastery.com/text-generation-lstm-recurrent-
neural-networks-python-keras/
# Text Generation With LSTM Recurrent Neural Networks in Python with
Keras
# Larger LSTM Network to Generate Text for Alice in Wonderland
import numpy
import sys
from keras.models import Sequential
from keras.layers import Dense
from keras.layers import Dropout
from keras.layers import LSTM
from keras.callbacks import ModelCheckpoint
from keras.utils import np_utils


# 加载 ASCII 文本并转换为小写
# 准备编码为整数的输入输出对数据集
def get_textdata(filename):
    raw_text = open(filename, 'r', encoding='utf-8').read()
    raw_text = raw_text.lower()
    # 创建唯一字符到整数的映射
    chars = sorted(list(set(raw_text)))
    char_to_int = dict((c, i) for i, c in enumerate(chars))
    int_to_char = dict((i, c) for i, c in enumerate(chars))
    # 总结加载的数据
    n_chars = len(raw_text)
    n_vocab = len(chars)
    print ("Total Characters: ", n_chars)
    print ("Total Vocab: ", n_vocab)

    seq_length = 100
    dataX = []
    dataY = []
    for i in range(0, n_chars - seq_length, 1):
        seq_in = raw_text[i:i + seq_length]
```

## 第10章 自然语言处理 515

```python
seq_out = raw_text[i + seq_length]
dataX.append([char_to_int[char] for char in seq_in])
dataY.append(char_to_int[seq_out])
n_patterns = len(dataX)
print ("Total Patterns: ", n_patterns)
# reshape X to be [samples, time steps, features]
X = numpy.reshape(dataX, (n_patterns, seq_length, 1))
# normalize
X = X / float(n_vocab)
# one hot encode the output variable
y = np_utils.to_categorical(dataY)
return X, y, dataX, int_to_char, n_vocab

# define the LSTM model
def get_model(X, y):
    model = Sequential()
    model.add(LSTM(256, input_shape=(X.shape[1], X.shape[2]), return_sequences=True))
    model.add(Dropout(0.2))
    model.add(LSTM(256))
    model.add(Dropout(0.2))
    model.add(Dense(y.shape[1], activation='softmax'))
    model.compile(loss='categorical_crossentropy', optimizer='adam')
    # define the checkpoint
    filepath="weights-improvement-{epoch:02d}-{loss:.4f}-bigger.hdf5"
    checkpoint = ModelCheckpoint(filepath, monitor='loss', verbose=1, save_best_only=True, mode='min')
    callbacks_list = [checkpoint]
    return model, callbacks_list

def get_prediction(filename, dataX, int_to_char, n_vocab):
    model.load_weights(filename)
    model.compile(loss='categorical_crossentropy', optimizer='adam')
    # pick a random seed
    start = numpy.random.randint(0, len(dataX)-1)
    pattern = dataX[start]
    print ("Seed:")
    print (""", ''.join([int_to_char[value] for value in pattern]), """)
    # generate characters
    for i in range(1000):
        x = numpy.reshape(pattern, (1, len(pattern), 1))
        x = x / float(n_vocab)
        prediction = model.predict(x, verbose=0)
        index = numpy.argmax(prediction)
        result = int_to_char[index]
        seq_in = [int_to_char[value] for value in pattern]
        sys.stdout.write(result)
        pattern.append(index)
        pattern = pattern[1:len(pattern)]
print ("\nDone.")
# Main function
filename = "wonderland.txt"
X, y, dataX, int_to_char, n_vocab = get_textdata(filename)
model, callbacks_list = get_model(X, y)

# load the network weights and get prediction
filename = "weights-improvement-49-1.3079-bigger.hdf5"
get_prediction(filename, dataX, int_to_char, n_vocab)
```

在标准台式计算机上训练上一个示例需要很长时间。前两个示例还有一个名为 `Wonderland1.ipynb` 的 IPython Notebook，你可以将其上传到 Google Colab，在 GPU 和 TPU 上运行，速度会快得多。

图 10.2（上）展示了在 *《爱丽丝梦游仙境》* 文本上训练 LSTM 模型的过程。如你所见，它需要 50 个训练周期，并且在每个周期都会保存一个中间模型。图 10.2（下）展示了使用训练好的模型进行文本生成或预测。只需确保模型文件名与保存的某个中间模型匹配即可。

### 练习 10.8

修改前面的两个 Python 程序，尝试不同的 LSTM 参数，并在不同的文本上训练模型，运行代码，并对结果进行评论。

以下是有趣的巴科斯-瑙尔（上下文无关文法）诗歌生成器；它还有一个在线演示页面。
`https://github.com/schollz/poetry-generator`

### 练习 10.9

克隆前面的 GitHub 仓库，按照说明操作，运行代码，并对结果进行评论。

以下是诗歌生成器网站的相应在线演示，可以生成不同类型的诗歌，并提供源代码。
`http://www.poetrygenerator.ninja/`

图 10.3 是一个有趣的中文诗歌生成器，它在中国古代数千首唐诗上进行训练，可以生成非常逼真、随机的新诗。

![](img/0af3630b4fb74ae50fd5239700832216_548_0.png)

图 10.2：在 *《爱丽丝梦游仙境》* 文本上训练 LSTM 模型（上）和使用训练好的模型进行文本生成（下）

文本转语音是指将文本转换为语音，语音转文本是指检测语音并将其转换为文本。通过结合文本转语音和语音转文本，你可以创建非常酷且有用的应用程序。

## 10.5.1 文本转语音

示例 10.14 展示了一个可以将文本转换为语音的 Python 示例代码。你需要安装 `pyttsx3` 库。

```bash
pip install pyttsx3
```

516 第三部分 ■ AI 应用

![](img/0af3630b4fb74ae50fd5239700832216_549_0.png)

图 10.3：Poems_generator_Keras.project 的 GitHub 站点

（来源：https://github.com/youyuge34/Poems_generator_Keras）

## 10.5 文本转语音和语音转文本

### 示例 10.14：TEXTTOSPEECH1.PY 程序

```python
#Example 10.14 Text to Speech
#pip install pyttsx3

import pyttsx3

text = "Welcome to London!"

engine = pyttsx3.init()
engine.say(text)
engine.runAndWait()
```

### 练习 10.10

修改前面的代码，使用 while 循环从键盘输入句子并执行文本转语音，运行代码，并对结果进行评论。提示：使用 line = input("Enter your sentence: ") 从键盘获取文本。

示例 10.15 展示了前面程序的修订版本，它从文本文件中读取文本，然后将其转换为语音。

```python
#Example 10.15 Text to Speech 2
#pip install pyttsx3
#pip install googletrans==3.1.0a0

import pyttsx3

file_name = 'Bolna.txt'
text = open(file_name).read()

engine = pyttsx3.init()
engine.say(text)
engine.runAndWait()
```

修改前面的代码，尝试不同的文本文件，运行代码，并对结果进行评论。

## 10.5.2 语音转文本

示例 10.16 展示了一些可以从麦克风识别语音的 Python 示例代码。你需要安装 PyAudio 库。

```python
#Example 10.16 Speech Recognition through Microphone
#pip3 install pyaudio
#pip install googletrans==3.1.0a0

import speech_recognition as sr
print(sr.__version__)

r = sr.Recognizer()
with sr.Microphone() as source:
    print(source)
    audio_data = r.record(source, duration=5)
    #audio_data = r.listen(source,timeout=1,phrase_time_limit=10)
    print("Recognizing...")
    # convert speech to text
    text = r.recognize_google(audio_data)
    #text = r.recognize_google(audio_data, language="es-ES")
    print(text)
```

示例 10.17 展示了一个可以从音频文件识别语音的 Python 示例代码。你需要安装 SpeechRecognition 和 PyAudio 库。

```bash
pip install SpeechRecognition
pip install pyaudio
```

### 示例 10.17：SPEECH RECOGNITION 1.PY 程序

```python
# Example 10.17 Speech Recognition from an audio file
# pip install SpeechRecognition

# pip install pyaudio
# https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyaudio
# PyAudio-0.2.11-cp37-cp37m-win_amd64.whl
# pip install PyAudio-0.2.11-cp37-cp37m-win_amd64.whl

import speech_recognition as sr
print(sr.__version__)

r = sr.Recognizer()
'''
recognize_bing(): Microsoft Bing Speech
recognize_google(): Google Web Speech API
recognize_google_cloud(): Google Cloud Speech - requires installation
of the google-cloud-speech package
recognize_houndify(): Houndify by SoundHound
recognize_ibm(): IBM Speech to Text
recognize_sphinx(): CMU Sphinx - requires installing PocketSphinx
recognize_wit(): Wit.ai
'''
#mic = sr.Microphone()
#print(sr.Microphone.list_microphone_names())
#=================================================================
harvard = sr.AudioFile('harvard.wav')
with harvard as source:
    audio = r.record(source)
    #audio = r.record(source, duration=4)
    #audio = r.record(source, offset=4, duration=3)

print(type(audio))
print(r.recognize_google(audio))
```

### 练习 10.12

修改前面的代码，尝试不同的语音识别 API，运行代码，并对结果进行评论。

如果你有 MP4 格式的视频文件，你需要先将其转换为 MP3 格式的音频文件，然后再将 MP3 格式的音频文件转换为 WAV 格式的音频文件，然后才能进行语音识别。你可以使用 FFmeg 库来完成此操作。更多详情，请参阅以下内容：

https://ffmpeg.org/

只需下载 FFmeg 最新版本并将其解压到一个文件夹中。然后你可以运行以下命令将 MP4 转换为 MP3 再转换为 WAV：

```bash
E:\ffmpeg\bin\ffmpeg -i Goal-GAN.mp4 Bolna.mp3
E:\ffmpeg\bin\ffmpeg -i Bolna.mp3 Bolna.wav
```

### 练习 10.13

修改前面的代码，尝试转换不同的 MP4 视频文件，运行代码，并对结果进行评论。

示例 10.17a 展示了如何使用一些 Python 代码与 os 库。

### 示例 10.17A：COVERT WAV 1.PY 程序

```python
# Example 10.17a Convert an mp4 file to a wav file

import os

cmd1 = "E:\ffmpeg\bin\ffmpeg -i Goal-GAN.mp4 Bolna.mp3"
failure = os.system(cmd1)
if failure:
    print ('Execution of "%s" failed!\n' % cmd1)

cmd2 = "E:\ffmpeg\bin\ffmpeg -i Bolna.mp3 Bolna.wav"
failure = os.system(cmd2)
if failure:
    print ('Execution of "%s" failed!\n' % cmd2)
```

示例 10.17b 展示了如何使用一些 Python 代码与 subprocess 库。

### 示例 10.17B：COVERT WAV 2.PY 程序

```python
# Example 10.17b Convert an mp4 file to a wav file
import subprocess

cmd1 = "E:\ffmpeg\bin\ffmpeg -i Goal-GAN.mp4 Bolna.mp3"
```

## 10.6 机器翻译

机器翻译是自然语言处理的一个重要应用。示例10.20展示了使用Google翻译将文本翻译成另一种语言的示例代码。你需要通过输入以下命令安装`googletrans`库：

```
pip install googletrans==3.1.0a0
```

```
#示例10.20 Google翻译
#pip install googletrans==3.1.0a0

text = "Welcome to London!"

#翻译成指定的语言
from googletrans import Translator
p = Translator()
# 将文本翻译成德语
k = p.translate(text,dest='ja')
print(k)
```

修改前面的代码，尝试不同的文本和不同的语言，运行代码，并对结果进行评论。

修改前面的代码，从文本文件中读取文本，将其翻译成另一种语言，运行代码，并对结果进行评论。

示例10.21展示了前面程序的修订版本，它可以检测文本的语言，也可以将文本翻译成另一种语言。

```
#示例10.21 语言检测与翻译
#pip install googletrans==3.1.0a0
from googletrans import Translator

translator = Translator()
translator = Translator(service_urls=[
    'translate.google.com',
    'translate.google.co.kr',
])

translator.detect('이 문장은 한글로 쓰여졌습니다.')

translator.translate('안녕하세요.')
# <Translated src=ko dest=en text=Good evening. pronunciation=Good evening.>
```

### 练习10.17

修改前面的代码，尝试不同的文本和不同的语言，运行代码，并对结果进行评论。

## 10.7 光学字符识别

示例10.22展示了一些Python示例代码，可以从图像文件中读取文本，即光学字符识别（OCR）。你需要安装`pytesseract`库，它是Google `tesseract`程序的封装，你可以从这里安装：

https://github.com/tesseract-ocr/tesseract
https://tesseract-ocr.github.io/tessdoc/Downloads

### 示例10.22：THE GOOGLEOCR1.PY 程序

```
# 示例10.22 OCR与Google翻译
# 导入以下库
# 将图像转换为文本字符串
import pytesseract

# 添加图像处理功能
from PIL import Image

# 将文本转换为语音
import pyttsx3

#翻译成指定的语言
from googletrans import Translator

# 从源路径打开图像
img = Image.open('text1.png')
# 在输出中描述图像格式
print(img)
# tesseract模块安装路径
pytesseract.pytesseract.tesseract_cmd ='C:/Program Files (x86)/Tesseract-OCR/tesseract.exe'
# 将图像转换为结果并保存到result变量
result = pytesseract.image_to_string(img)
print(result)
# 将文本写入文本文件并保存到源路径
with open('abc.txt',mode ='w') as file:
    file.write(result)
    print(result)

p = Translator()
# 将文本翻译成德语
k = p.translate(result,dest='german')
print(k)
engine = pyttsx3.init()

# 如果pyttsx3能识别，将播放一段朗读文本的音频
engine.say(k.text)
engine.runAndWait()
```

### 练习10.18

修改前面的代码，尝试不同的OCR图像，运行代码，并对结果进行评论。

## 10.8 二维码

快速响应（QR）码是条形码的二维版本，能够存储多达7,089个数字或4,296个字符，包括标点符号和特殊字符。该代码同样可以编码单词和短语，例如互联网地址。随着添加的数据增多，QR码的结构变得更加复杂。QR码的结构还提供了冗余性，允许高达30%的代码结构受损而不影响其在扫描仪上的可读性。
QR码由日本电装波（Denso Wave）子公司制造公司的原昌宏及其团队于1994年发明。QR码为条形码提供了更好、更快、更强大的技术，以处理公司中跟踪车辆和零件的更高数量的字符。

示例10.23展示了一个Python示例代码，可以生成一个链接到URL的QR码图像。你需要安装`qrcode`库。

```
pip install qrcode
```

```
# 示例10.23 QR码生成
# https://pypi.org/project/qrcode/
# https://en.wikipedia.org/wiki/QR_code
# pip install qrcode

import qrcode

#创建一个QR码
qr = qrcode.QRCode(
    version=1,
    box_size=10,
    border=5)
qr.add_data("https://www.bioxsystems.com/")
qr.make(fit=True)
img = qr.make_image(fill='black', back_color='white')
img.save('qrcode001.png')
```

图10.4展示了由该示例生成的QR码图像。

![](img/0af3630b4fb74ae50fd5239700832216_558_0.png)

**图10.4：** 由该示例生成的QR码图像

### 练习10.19

修改前面的代码，尝试为不同的网站生成QR码，运行代码，并对结果进行评论。

示例10.24展示了一个Python示例代码，可以读取QR码图像并解码其URL。你需要安装`qrcode`库。

### 示例10.24：THE QRCODE2.PY 程序

```
# 使用cv2 QRCode检测器检测QR码
import cv2

img = cv2.imread('qrcode001.png')
detector = cv2.QRCodeDetector()

# 检测并解码
data, bbox, straight_qrcode = detector.detectAndDecode(img)
# 如果存在QR码
if bbox is not None:
    print(f"QRCode data:\n{data}")
    # 显示带有线条的图像
    # 边界框的长度
    n_lines = len(bbox)
    for i in range(n_lines):
        point1 = tuple(bbox[i][0].astype(int))
        point2 = tuple(bbox[i][2].astype(int))
        cv2.rectangle(img, point1, point2, (255, 0, 0), 2)# 显示结果
cv2.imshow("img", img)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

以下是程序的输出：

```
QRCode data:
https://www.bioxsystems.com/
```

### 练习10.20

修改前面的代码，使其能够从命令行获取QR码文件名，运行代码，并对结果进行评论。*提示：以下是获取命令行参数的Python示例代码：*

```
# cmd.py - 命令行示例
import sys
print 'Number of arguments:', len(sys.argv), 'arguments.'
print 'Argument List:', str(sys.argv)
测试代码的方法如下：
python cmd.py arg1 arg2 arg3
```

## 10.9 PDF与DOCX文件

示例10.25展示了一些可以读取图像文件并将其转换为PDF文件的Python示例代码。

```python
# 示例 10.25 图像转PDF
# --- 将单张图像保存为PDF -------------------------------------------------
# https://datatofish.com/images-to-pdf-python/
from PIL import Image

image1 = Image.open(r'images\000_000.jpg')
im1 = image1.convert('RGB')
im1.save(r'myFirstImage1.pdf')

# --- 将多张图像保存为PDF ---------------------------------------------
image1 = Image.open(r'images\000_000.jpg')
image2 = Image.open(r'images\000_010.jpg')
image3 = Image.open(r'images\000_020.jpg')
im1 = image1.convert('RGB')
im2 = image2.convert('RGB')
im3 = image3.convert('RGB')
imagelist = [im2, im3]
im1.save(r'mySecondImage1.pdf', save_all=True, append_images=imagelist)
```

### 练习 10.21

修改前面的代码，尝试不同的图像文件，运行代码，并对结果进行评论。

示例10.26展示了一个Python示例代码，该代码可以使用PDF2DOCX库将目录中的PDF文件转换并保存为DOCX文件。

```python
# 示例 10.26 PDF转Word

from pdf2docx import Converter

pdf_file = 'source.pdf'
docx_file = 'source1.docx'

# 将PDF转换为DOCX
cv = Converter(pdf_file)
cv.convert(docx_file)    # 默认转换所有页面
cv.close()
```

示例10.26a展示了前面Python示例代码的一个变体，该代码可以使用PDF2DOCX和GLOB库将目录中的所有PDF文件转换为DOCX文件。

### 示例 10.26A：PDF2A.PY程序

```python
# 示例 10.26a PDF转Word

from pdf2docx import Converter
import glob
import os

pdfs_path = "" # 存储.pdf文件的文件夹
for i, pdf_file in enumerate(glob.iglob(pdfs_path + "*.pdf")):
    print(pdf_file)
    filename = pdf_file.split('\\')[-1]
    in_file = os.path.abspath(pdf_file)
    docx_file = os.path.abspath(filename[0:-4] + ".docx")
    print(in_file)
    cv = Converter(in_file)
    cv.convert(docx_file)
    cv.close()
```

示例10.27展示了另一个Python示例代码，该代码可以使用PyPDF2和Tkinter库选择并转换PDF文件为DOC文件。

### 示例 10.27：PDF3.PY程序

```python
# 示例 10.27 PDF转Word

from tkinter import *
from tkinter import filedialog
from tkinter.filedialog import askopenfilename, asksaveasfile
from PyPDF2 import PdfFileReader

# 选择一个输入PDF文件
input_file = askopenfilename(defaultextension=".pdf",
                            filetypes=[("Pdf files", "*.pdf")])
text = ""

pdfFile = open(input_file, 'rb')

# 创建一个PDF读取器对象
read_pdf = PdfFileReader(pdfFile)

c = read_pdf.numPages
for i in range(c):
    page = read_pdf.getPage(i)
    text += (page.extractText())

# 关闭PDF文件对象
pdfFile.close()

# 选择一个输出DOC文件
wordfile = asksaveasfile(mode='w', defaultextension=".doc",
                        filetypes=[("word file", "*.doc"),
                                   ("text file", "*.txt")])

# 将PDF文件转换为DOC文件
wordfile.write(text)
wordfile.close()
print("saved: ", wordfile)
```

示例10.28展示了一个Python示例代码，该代码可以将多个PDF文件合并为一个文件。

### 示例 10.28：PDF4.PY程序

```python
# 示例 10.28 合并PDF文件
# https://stackoverflow.com/questions/3444645/merge-pdf-files
#
from PyPDF2 import PdfFileMerger

#pdfs = ['file1.pdf', 'file2.pdf', 'file3.pdf', 'file4.pdf']
pdfs = ['file1.pdf', 'file2.pdf']
merger = PdfFileMerger()

for pdf in pdfs:
    merger.append(pdf)

merger.write("result.pdf")
merger.close()
```

### 练习 10.22

修改前面的代码，尝试合并不同的PDF文件，运行代码，并对结果进行评论。

## 10.10 聊天机器人与问答

聊天机器人和问答系统有许多实际应用，并已在许多网上银行、网上购物、航班和酒店预订网站等中实现。在本节中，我们将探讨如何在Python中创建聊天机器人和问答应用。

### 10.10.1 ChatterBot

ChatterBot是一个简单、用户友好的库，允许你开发自己的聊天机器人和问答应用。它支持SQL（结构化查询语言）数据库，如MongoDB，并可用于处理和评估数学和基于时间的问题。要使用它，你需要安装以下库和包：

```
pip install spacy
pip install https://github.com/explosion/spacy-models/releases/download/en_core_web_sm-2.2.0/en_core_web_sm-2.2.0.tar.gz
python -m spacy download en
pip install chatterbot, chatterbot_corpus
```

更多详情请参阅以下链接。
https://chatterbot.readthedocs.io/en/stable/examples.html

示例10.29展示了一个基本ChatterBot演示的Python示例代码。

### 示例 10.29：CHATTERBOT1.PY程序

```python
# 示例 10.29 Chatterbot基础演示
# https://chatterbot.readthedocs.io/en/stable/setup.html
# https://chatterbot.readthedocs.io/en/stable/examples.html

# pip install spacy
# pip install https://github.com/explosion/spacy-models/releases/download/en_core_web_sm-2.2.0/en_core_web_sm-2.2.0.tar.gz
# python -m spacy download en
# pip install chatterbot_corpus

from chatterbot import ChatBot
from chatterbot.trainers import ChatterBotCorpusTrainer

chatbot = ChatBot('Ron Obvious')

# 为聊天机器人创建一个新的训练器
trainer = ChatterBotCorpusTrainer(chatbot)

# 基于英语语料库训练聊天机器人
trainer.train("chatterbot.corpus.english")

# 获取对输入语句的响应
#chatbot.get_response("Hello, how are you today?")

while True:
    message = input('You:')
    if message.strip() != 'Bye':
        reply = chatbot.get_response(message)
        print('ChatBot:', reply)
    if message.strip() == 'Bye':
        print('ChatBot:Bye')
        break
```

示例10.30展示了一个ChatterBot最佳匹配演示的Python示例代码。

### 示例 10.30：CHATTERBOT2.PY程序

```python
# https://chatterbot.readthedocs.io/en/stable/setup.html
# https://chatterbot.readthedocs.io/en/stable/examples.html

from chatterbot import ChatBot
from chatterbot.trainers import ListTrainer

# 创建一个新的ChatBot实例
bot = ChatBot(
    'Example Bot',
    storage_adapter='chatterbot.storage.SQLStorageAdapter',
    logic_adapters=[
        {
            'import_path': 'chatterbot.logic.BestMatch',
            'default_response': 'I am sorry, but I do not understand.',
            'maximum_similarity_threshold': 0.90
        }
    ]
)

trainer = ListTrainer(bot)

# 使用一些响应来训练聊天机器人
trainer.train([
    'How can I help you?',
    'I want to create a chat bot',
    'Have you read the documentation?',
    'No, I have not',
    'This should help get you started: http://chatterbot.rtfd.org/en/latest/quickstart.html'
])

# 获取对一些意外输入的响应
response = bot.get_response('can I help you')
print(response)
response = bot.get_response('read the documentation')
print(response)
response = bot.get_response('How do I make an omelette?')
print(response)
```

### 练习 10.23

修改前面的代码，尝试你自己的问题和答案，运行代码，并对结果进行评论。

### 10.10.2 Transformers

Transformers是一种新型的循环神经网络，特别适合自然语言处理。自2017年以来，Transformers已成为自然语言处理领域的最先进方法。使用Transformers，你可以轻松构建聊天机器人和问答应用。

示例10.31展示了使用Transformers库进行文本情感分析的示例。

```
pip install transformers
```

正如你在示例中所看到的，Transformers库使得分析文本情感变得简单；它只需要三行代码。

### 示例 10.31：TRANSFORMERS1.PY程序

```python
# 示例 10.31 使用transformers进行情感分析
# https://github.com/huggingface/transformers
from transformers import pipeline

# 分配一个用于情感分析的管道
classifier = pipeline('sentiment-analysis')
classifier('We are very happy to visit London.')
```

这是代码的输出，显示文本是积极的，置信度超过99.9%。

```
[{'label': 'POSITIVE', 'score': 0.9998719096183777}]
```

示例10.32展示了一些使用transformers进行问答的Python示例代码。

## 示例 10.32：TRANSFORMERS2.PY 程序

```python
# 示例 10.32 使用 transformers 进行问答
from transformers import pipeline
question_answerer = pipeline('question-answering')
question_answerer({
    'question': 'What is the name of the company?',
    'context': 'We created Biox Systems Ltd company back in the year of 2000.'
})
```

这是该示例的输出，显示了问题的答案：

```python
{'answer': 'Biox Systems Ltd',
 'end': 27,
 'score': 0.7553602457046509,
 'start': 11}
```

## 练习 10.24

修改前面的代码，尝试不同的文本和不同的问题，运行代码，并对结果进行评论。

示例 10.33 展示了前面 Python 示例的另一个版本；在这种情况下，它要求用户从键盘输入问题。

## 示例 10.33：TRANSFORMERS3.PY 程序

```python
# 示例 10.33 使用 transformers 进行开放式问答
from transformers import pipeline

context = '''
We created Biox Systems Ltd company back in the year of 2000.
'''
Question = input('Ask a question:')
question_answerer = pipeline('question-answering')
result = question_answerer(question=Question, context=context)
print("Answer:", result['answer'])
print("Score:", result['score'])
```

## 练习 10.25

修改前面的代码，从文本文件中读取文本，使用 `while` 循环要求用户输入问题，运行代码，并对结果进行评论。

示例 10.34 展示了另一个使用生成式预训练 Transformer 2 (GPT-2) 模型 Transformers 进行文本生成的 Python 示例。GPT-2 是由 OpenAI 开发的大型基于 Transformer 的语言模型。最新版本是 GPT-3。GPT-2 拥有 15 亿参数，并在包含 800 万网页的数据集上进行训练。GPT-2 被训练用于根据文本中的前文预测下一个词。GPT-3 的访问权限有限，而 GPT-2 可以免费访问。

```python
# 示例 10.34 使用 transformers 进行文本生成（GPT-2 模型）
# pip install transformers
from transformers import pipeline, set_seed
generator = pipeline('text-generation', model='gpt2')
set_seed(20)
generator("I feel amazing about", max_length=20,
num_return_sequences=5)
```

以下是代码的输出，结果非常令人印象深刻。

```python
[{'generated_text': 'I feel amazing about how this whole project is making sense and I am incredibly proud of how it got'},
 {'generated_text': 'I feel amazing about this. I am a proud believer. You can do great things, but I\' },
 {'generated_text': 'I feel amazing about my relationship with women," said her former assistant, who declined to be identified,'},
 {'generated_text': 'I feel amazing about this, and I think there\'s good reason for it. We love these guys'},
 {'generated_text': 'I feel amazing about that," she said. "I\'d rather sleep with somebody who\'s more comfortable'}]
```

修改前面的代码，使用不同的短语或句子进行文本生成，运行代码，并对结果进行评论。

有关 GPT-2 模型的详细信息，请参见以下链接。
https://huggingface.co/transformers/model_doc/gpt2.html

### 10.10.3 J.A.R.V.I.S.

J.A.R.V.I.S.（Just A Rather Very Intelligent System，一个相当非常智能的系统）是好莱坞大片电影《钢铁侠》中的人工智能系统，能够进行对话和回答问题。

示例 10.35 展示了一些基于 PySimpleGUI 的 Python J.A.R.V.I.S. 示例代码，允许用户提问，搜索 WolframAlpha 和 Wikipedia，然后返回答案。运行代码时，请将“XXX-XXXX”替换为您自己的 WolframAlpha ID。有关如何获取 ID 的更多详细信息，请查看以下内容：

https://products.wolframalpha.com/simple-api/documentation/

## 示例 10.35：JAVIS 1.PY 程序

```python
# 示例 10.35 Jarvis 1.py
# pip install wolframalpha
# pip install pyttsx3

import wolframalpha
client = wolframalpha.Client("XXX-XXXX")

import wikipedia

import PySimpleGUI as sg
sg.theme('LightGreen')

searchpanel = [[sg.InputText()], [sg.Button('Search'),
sg.Button('Cancel')]]
resultspanel =[[sg.Text('Wolfram Result:', size =(20, 1))],
               [sg.Multiline("", key='Wolfram')],
               [sg.Text('Wikipedia Result:', size =(20, 1))],
               [sg.Multiline("", key='Wikipedia')],
               [sg.Frame('Search the Web:', searchpanel, font='Any
12', title_color='blue')],
               ]
layout = [[sg.Column(resultspanel)]]
window = sg.Window('Javis 1 ',location=(100, 100))
window.Layout(layout).Finalize()

#layout =[[sg.Text('Enter a command'), sg.InputText()], [sg
.Button('Ok'), sg.Button('Cancel')]]
#window = sg.Window('PyDa', layout)

import pyttsx3
engine = pyttsx3.init()

searching = False
while True:
    event, values = window.read(timeout=20, timeout_key='timeout')
    if event == sg.WIN_CLOSED:
        break
    elif event == 'Search':
        searching = True
    if event in (None, 'Cancel'):
        break
    if searching:
        wiki_res = wikipedia.summary(values[0], sentences=2)
        wolfram_res = next(client.query(values[0]).results).text
        engine.say(wiki_res)
        engine.say(wolfram_res)
        #sg.PopupNonBlocking("Wikipedia Result: "+wiki_res)
        window['Wolfram'].update(wolfram_res)
        window['Wikipedia'].update(wiki_res)

        engine.runAndWait()
        searching = False
        print (values[0])

window.close()
```

图 10.5 显示了前面基于 PySimpleGUI 的示例程序的输出，其中显示了问题以及来自 WolframAlpha 和 Wikipedia 的答案。

![](img/0af3630b4fb74ae50fd5239700832216_569_0.png)

**图 10.5：** 基于 PySimpleGUI 的示例程序

## 练习 10.27

修改前面的代码，允许用户通过麦克风使用语音提问，运行代码，并对结果进行评论。*提示：参见语音转文本示例。*

示例 10.36 展示了更多 J.A.R.V.I.S. Python 示例代码，这些代码可以与用户进行语音对话。

## 示例 10.36：JARVIS DEMO.PY 程序

```python
# 示例 10.36 Jarvis 对话
# 基于以下内容修改：
# https://www.geeksforgeeks.org/personal-voice-assistant-in-python/
# pip install speechrecognition
# pip install playsound
# pip install gtts
# pip install selenium
# pip install pyaudio

# 从 google api 导入语音识别包
import speech_recognition as sr
import playsound # 播放保存的 mp3 文件
from gtts import gTTS # google 文本转语音

import os # 保存/打开文件
import wolframalpha # 将字符串计算为公式
from selenium import webdriver # 控制浏览器操作
#driver = webdriver.Firefox(executable_path=r'E:\geckodriver.exe')

num = 1
def assistant_speaks(output):
    global num

    # num 用于重命名每个音频文件
    # 使用不同的名称以消除歧义
    num += 1
    print("PerSon : ", output)

    toSpeak = gTTS(text = output, lang ='en', slow = False)
    # 保存 google 文本转语音提供的音频文件
    file = str(num)+".mp3 "
    toSpeak.save(file)

    # playsound 包用于播放相同的文件。
    playsound.playsound(file, True)
    os.remove(file)

def get_audio():

    rObject = sr.Recognizer()
    audio = ''

    with sr.Microphone() as source:
        print("Speak...")

        # 使用语音识别录制音频
        audio = rObject.listen(source, phrase_time_limit = 5)
        print("Stop.") # 限制 5 秒

    try:
        text = rObject.recognize_google(audio, language = 'en-US')
        print("You : ", text)
        return text

    except:
        assistant_speaks("Could not understand your audio, Please try again !")
        return 0

def process_text(input):
    try:
        if 'search' in input:
            # 使用 selenium 的基本网络爬虫
            driver = webdriver.Chrome()
            driver.implicitly_wait(1)
            driver.maximize_window()

            indx = input.lower().split().index('google')
            query = input.split()[indx + 1:]
            driver.get("https://www.google.com/search?q=" + '+'.join(query))
            return

        elif "calculate" in input.lower():
            # 在此处写入您的 wolframalpha app_id
            app_id = "XXX-XXXX"
            client = wolframalpha.Client(app_id)

            indx = input.lower().split().index('calculate')
            query = input.split()[indx + 1:]
            res = client.query(' '.join(query))
            answer = next(res.results).text
            assistant_speaks("The answer is " + answer)
            return

        elif 'open microsoft word' in input:
            # 另一个用于打开
            # 可用不同应用程序的函数
            assistant_speaks("Opening Microsoft Word")
```

```python
os.startfile('C:\ProgramData\Microsoft\nWindows\Start Menu\Programs\Microsoft Office\Microsoft Word 2010.lnk')
    return

else:
    assistant_speaks("....")

except :
    assistant_speaks("I don't understand, please try again.")

# Driver Code
if __name__ == "__main__":
    assistant_speaks("What's your name, Human?")
    name ='Human'
    name = get_audio()
    assistant_speaks("Hello, " + name + '.')

    while(1):
        assistant_speaks("What can i do for you?")
        text = get_audio().lower()

        if text == 0:
            continue

        if "exit" in str(text) or "bye" in str(text) or "sleep" in str(text):
            assistant_speaks("Ok bye, "+ name+'.')
            break

        # calling process text to process the query
        process_text(text)
```

以下是程序与用户对话的输出示例：

```
PerSon :  What's your name, Human?
Speak...
Stop.
You :  Perry
PerSon :  Hello, Perry.
PerSon :  What can i do for you?
Speak...
Stop.
You :  search python
PerSon :  I don't understand, please try again.
```

```
PerSon : What can i do for you?
Speak...
Stop.
You : open Microsoft Word
PerSon : Opening Microsoft Word
PerSon : What can i do for you?
Speak...
Stop.
You : calculate 2 + 3
PerSon : The answer is 5
PerSon : What can i do for you?
Speak...
Stop.
You : search
PerSon : I don't understand, please try again.
PerSon : What can i do for you?
Speak...
Stop.
You : bye
PerSon : Ok bye, Perry.
```

## 练习 10.28

修改前面的代码，使用 PySimpleGUI 等库为程序添加图形用户界面，运行代码，并对结果进行评论。

## 10.10.4 聊天机器人资源与示例

以下是有趣的聊天机器人资源和示例项目列表：

- 构建你自己的 AI（人工智能）助手入门
  https://www.instructables.com/id/Build-Your-Own-AI-Artificial-Intelligence-Assistan/
- Leon
  https://github.com/leon-ai/leon
- Wit.Ai
  https://wit.ai/
- Mycroft – 开源语音助手（包括树莓派版本）
  https://mycroft.ai/
  https://mycroft-ai.gitbook.io/docs/using-mycroft-ai/get-mycroft/picroft
- Open Assistant
  https://openassistant.org/
- 10+ 顶级开源语音助手项目
  https://www.google.com/amp/s/medevel.com/10-open-source-voice-assistants/amp/
- 18 个顶级个人助手开源项目
  https://awesomeopensource.com/projects/personal-assistant
- Healthcare.ai
  https://healthcareai-py.readthedocs.io/en/master/
- GEEKSFORGEEKS Python 中的个人语音助手
  https://www.google.com/amp/s/www.geeksforgeeks.org/personal-voice-assistant-in-python/amp/
- 简单 AI 聊天机器人
  https://techwithtim.net/tutorials/ai-chatbot/part-1/
- 如何将你的电脑变成 JARVIS
  https://www.youtube.com/watch?v=fm8MGPKgUPk
  https://mega-voice-command.com/
  https://jarvis.ai-dot.net/betaRelease/publish.html
- MELISSA，一个可爱的虚拟助手！
  https://www.youtube.com/watch?v=r1yoaq3BcUA
  https://github.com/Melissa-AI

## 10.11 总结

本章涵盖了自然语言处理的主题，这是一个关于开发能够理解人类语言的应用程序和服务的热门研究领域。
NLP 通常包括词法分析、句法分析、语义分析、语篇分析和语用分析。最常用的 NLP 库是自然语言工具包（NLTK）、SpaCy、Gensim 和 TextBlob。
文本摘要将给定的长文本总结为较短的文本。文本情感分析分析文本，例如客户反馈和社交媒体评论，以确定用户情感是积极的、消极的还是中性的。
文本生成基于现有文本生成新文本。诗歌生成基于现有诗歌生成新诗歌。文本转语音是将文本数据转换为语音数据的过程。语音转文本将语音数据转换为文本数据；这包括语音检测、语音分析和语音识别。翻译将一种人类语言翻译成另一种语言。

光学字符识别检测并识别图像中的字符和单词。二维码是条形码的二维版本，用于快速、方便地存储信息。

PDF 和 DOCX 文件可以使用 Python 库轻松地相互转换，也可以合并在一起。

聊天机器人和问答应用程序在许多在线商业网站中被广泛使用。Python 中有许多聊天机器人和问答的示例和资源。

## 10.12 章节复习题

- Q10.1. 什么是自然语言处理（NLP）？
- Q10.2. 描述基于规则的 NLP 和统计 NLP 之间的区别。
- Q10.3. 在自然语言处理的背景下，解释句法分析、语义分析、语篇分析和语用分析的概念。
- Q10.4. 什么是文本摘要？
- Q10.5. 什么是文本情感分析？
- Q10.6. 什么是文本生成和诗歌生成？
- Q10.7. 什么是文本转语音，什么是语音转文本？
- Q10.8. 什么是机器翻译？
- Q10.9. 什么是光学字符识别？
- Q10.10. 什么是二维码？
- Q10.11. 什么是聊天机器人，什么是问答？

# 第 11 章
数据分析

> “数据是新的石油。”
—克莱夫·罗伯特·汉比（英国数学家和数据科学企业家）

## 章节大纲

- 11.1 引言
- 11.2 回归
- 11.3 时间序列分析
- 11.4 预测性维护分析
- 11.5 异常检测与欺诈检测
- 11.6 COVID-19 数据可视化与分析
- 11.7 KerasClassifier 和 KerasRegressor
- 11.8 SQL 和 NoSQL 数据库
- 11.9 不可变数据库
- 11.10 总结
- 11.11 章节复习题

## 11.1 引言

正如克莱夫·罗伯特·汉比所说，数据是新的石油。每天，企业都在生成海量数据，无论是来自社交媒体的数据、零售商的销售和营销数据，还是制造商的数据。正确分析和利用这些数据可以极大地造福企业。

这就是为什么数据分析师和数据科学家是收入最高的职业之一。但你不必为了获得这种好处而换工作。正如吴恩达（Andrew Ng，英裔美国计算机科学家）曾经建议的那样，不要换工作；只需在工作中加入人工智能。数据无处不在，数据存在于每个学科，将人工智能数据分析能力添加到你的专业知识中无疑将增强你的职业前景并带来经济收益。

那么，如何开始呢？数据分析可以分为三个步骤：收集数据、分析数据和撰写报告。

1.  **收集数据：** 首先是收集数据，这些数据可以是科学测量数据或业务数据。收集到的数据可以保存在纯文本文件中，例如逗号分隔值（CSV）格式，或 Microsoft Excel 格式。大型数据也可以保存在数据库中。根据数据结构，数据库可以分为 SQL 或 NoSQL 数据库。传统数据库是典型的结构化查询语言（SQL）数据库，例如 Oracle 和 MySQL，其中数据以表的形式保存，表之间存在关系。NoSQL 是一种相对较新的数据库类型，例如 MongoDB，它具有更灵活的数据结构，可以水平扩展，处理速度极快，并且易于开发人员使用。更多详情，请参见第 11.8 节。数据清理也是数据收集的重要组成部分，涉及纠正错误数据以及移除或处理不完整数据、异常数据或空值数据。许多机器学习算法还需要数据归一化，这意味着将值重新缩放到 0 到 1 之间。
2.  **分析数据：** 数据准备好后，接下来就是分析数据。可以采用一系列技术，例如回归、时间序列预测、异常检测和分类。这是本章的主要重点。
3.  **撰写报告：** 分析数据后，最后一步是撰写报告。一份好的报告可以总结结果，与他人分享你的发现，并提升你的研究声誉。

在本章中，我们将引导你了解一些常用的数据分析技术。

## 11.2 回归

回归是最广泛使用的数据分析技术之一。我们在第 3 章看到了一些简单的回归示例。这里我们有更多示例。传统的回归技术包括线性回归、逻辑回归、多项式回归等。一种更现代的方法是使用机器学习进行回归，例如支持向量回归、最近
```

## 11.2.1 线性回归

示例 11.1 展示了如何从名为 `data.csv` 的 CSV 文件中读取数据，然后使用 Scipy 库的 `stats.linregress(x, y)` 函数执行线性回归。

```python
#Example 11.1 Linear Regression
import matplotlib.pyplot as plt
from scipy import stats
import pandas

df = pandas.read_csv('data.csv')
print(df)
x = df['Time']
y = df['Voltage']

slope, intercept, r, p, std_err = stats.linregress(x, y)
print("slope: ", slope)
print("intercept: ", intercept)
print("std_err: ", std_err)
def myfunc(x):
  return slope * x + intercept

mymodel = list(map(myfunc, x))

plt.scatter(x, y, label="data")
plt.plot(x, mymodel, "r", label="fitted line")
plt.xlabel("Time")
plt.ylabel("Voltage")
plt.legend()
plt.show()
```

以下是程序的输出，显示了 `data.csv` 文件的内容以及线性平方拟合结果，包括斜率、截距和标准误差：

```
   Time  Voltage
0     0        10
1     1        12
2     2        12
3     3        14
4     4        13
5     5        15
6     6        16
7     7        18
8     8        17
9     9        19

slope:  0.9333333333333333
intercept:  10.399999999999999
std_err:  0.08287754140107488
```

图 11.1 展示了绘图结果。

![](img/0af3630b4fb74ae50fd5239700832216_579_0.png)

**图 11.1：** 上一个示例的绘图结果。

### 练习 11.1

修改前面的代码，使其使用文件打开对话框来选择数据文件，运行代码，并对结果进行评论。*提示：你可以使用 Tkinter 库通过文件打开对话框来选择文件，如下所示：*

```python
import tkinter as tk
from tkinter import filedialog
root = tk.Tk()
root.withdraw()
file_path = filedialog.askopenfilename()
print(file_path)
```

## 11.2.2 支持向量回归

正如我们在第 2 章中所示，你也可以使用机器学习算法进行回归，例如支持向量回归。示例 11.2 展示了如何从 CSV 文件中读取数据，然后执行 SVR 回归。SVR 支持不同类型的核函数，例如线性核、多项式核和径向基函数核。

```python
#Example 11.2 SVR Regression
import matplotlib.pyplot as plt
from scipy import stats
import pandas

df = pandas.read_csv('data.csv')
print(df)
x1 = df['Time'].values.reshape(-1,1)
y1 = df['Voltage'].values.reshape(-1,1)
print(x1)
print(y1)

from sklearn.svm import SVR
lr = SVR(kernel = 'linear', C =1000.0)
pr = SVR(kernel = 'poly', C =1000.0, degree = 2)
rr = SVR(kernel = 'rbf', C =1000.0, gamma = 0.85)
lr.fit(x1,y1)
pr.fit(x1,y1)
rr.fit(x1,y1)

plt.figure()
plt.scatter(x1, y1, color='r', label='Data')
plt.plot(x1, lr.predict(x1),label='linear SVR')
plt.plot(x1, pr.predict(x1),label='poly SVR')
plt.plot(x1, rr.predict(x1),label='rbf SVR')
plt.legend()
plt.show()
```

图 11.2 展示了上一个程序的输出。

![](img/0af3630b4fb74ae50fd5239700832216_581_0.png)

图 11.2：SVR 回归中线性核、多项式核和径向基函数核的差异。

### 练习 11.2

修改前面的代码，在代码中添加线性回归，以便将 SVR 回归与线性回归进行比较，运行代码，并对结果进行评论。

更多详情，请参阅以下内容：

https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVR.html

除了本地 CSV 文件，你也可以读取互联网上的 CSV 文件，只要你知道完整的统一资源定位符。示例 11.3 展示了如何从 URL 读取 CSV 数据，然后执行线性回归。

### 示例 11.3：线性回归 2.py 程序

```python
#Example 11.3 Linear Regression
import matplotlib.pyplot as plt
from scipy import stats
import pandas as pd

#df = pd.read_csv('data.csv')
#wine_names = ['Class', 'Alcohol', 'Malic acid', 'Ash', 'Alcalinity of ash', 'Magnesium', 'Total phenols', 'Flavanoids', 'Nonflavanoid phenols', 'Proanthocyanins', 'Color intensity', 'Hue', 'OD280/OD315', 'Proline']
#df = pd.read_csv('https://archive.ics.uci.edu/ml/machine-learning-databases/wine/wine.data', names = wine_names)
#df = pd.read_csv('https://archive.ics.uci.edu/ml/machine-learning-databases/adult/adult.data')
#df = pd.read_csv('https://archive.ics.uci.edu/ml/machine-learning-databases/car/car.data', header=None)
df = pd.read_csv('https://archive.ics.uci.edu/ml/machine-learning-databases/00291/airfoil_self_noise.dat', sep="\t",
    names = ['Frequency','Angle of attack','Chord length','Free-stream velocity','Suction/side','Scaled/sound'])

print(df)
#print(df.head())
#print(df.describe())

x = df['Frequency']
y = df['Scaled/sound']

slope, intercept, r, p, std_err = stats.linregress(x, y)
print("slope: ", slope)
print("intercept: ", intercept)
print("std_err: ", std_err)
def myfunc(x):
    return slope * x + intercept

mymodel = list(map(myfunc, x))

plt.scatter(x, y, label='original data')
plt.plot(x, mymodel, "r", label='fitted line')
plt.xlabel("Time")
plt.ylabel("Voltage")
plt.legend()
plt.show()
```

以下是程序的输出，显示了远程 CSV 文件的内容以及线性平方拟合结果，包括斜率、截距和标准误差：

| | Frequency | Angle of attack | ... | Suction/side | Scaled/sound |
|---|---|---|---|---|---|
| 0 | 800 | 0.0 | ... | 0.002663 | 126.201 |
| 1 | 1000 | 0.0 | ... | 0.002663 | 125.201 |
| 2 | 1250 | 0.0 | ... | 0.002663 | 125.951 |
| 3 | 1600 | 0.0 | ... | 0.002663 | 127.591 |
| 4 | 2000 | 0.0 | ... | 0.002663 | 127.461 |
| ... | ... | ... | ... | ... | ... |
| 1498 | 2500 | 15.6 | ... | 0.052849 | 110.264 |
| 1499 | 3150 | 15.6 | ... | 0.052849 | 109.254 |
| 1500 | 4000 | 15.6 | ... | 0.052849 | 106.604 |
| 1501 | 5000 | 15.6 | ... | 0.052849 | 106.224 |
| 1502 | 6300 | 15.6 | ... | 0.052849 | 104.204 |

[1503 行 x 6 列]

```
slope:  -0.000854979012525303
intercept:  127.30373759248681
std_err:  5.199230158034171e-05
```

图 11.3 展示了结果。

![](img/0af3630b4fb74ae50fd5239700832216_583_0.png)

**图 11.3：** 上一个示例的绘图结果。

### 练习 11.3

修改前面的代码，从 UCI 网站 (https://archive.ics.uci.edu/ml/index.php) 选择一个不同的数据集，运行代码，并对结果进行评论。

Pandas 库还允许你从网页读取表格数据。示例 11.4 展示了如何从网站读取表格数据。你需要通过输入以下命令安装 `html5lib` 库：

```
pip install html5lib
```

### 示例 11.4：html5lib1.py 程序

```python
#Example 11.4 - html5lib library
import matplotlib.pyplot as plt
from scipy import stats
import pandas as pd
import numpy as np

#pip install html5lib
df = pd.read_html('https://en.wikipedia.org/wiki/World_population')
print(f'Total tables: {len(df)}')
df = pd.read_html('https://en.wikipedia.org/wiki/World_population',
match='Global annual population growth')
df =df[0]

x = df['Year'].astype('float')
y = df['Population'].astype('float')

plt.scatter(x, y)
plt.show()
```

图 11.4 展示了结果。

![](img/0af3630b4fb74ae50fd5239700832216_584_0.png)

BeautifulSoup 是另一个允许你从网页读取表格数据的库。示例 11.5 展示了如何从维基百科读取表格数据。

网站。你需要通过输入以下命令来安装 `beautifulsoup4` 库和 `requests` 库：

```
pip install requests beautifulsoup4
```

## 示例 11.5：BeautifulSoup1.py 程序

```
#示例 11.5 使用 BeautifulSoup 抓取维基表格
#pip install requests beautifulsoup4
from bs4 import BeautifulSoup
import requests
import csv

#url = "https://en.wikipedia.org/wiki/List_of_countries_by_GDP_(nominal)"
url = "https://en.wikipedia.org/wiki/World_population"
soup = BeautifulSoup(requests.get(url).text, 'html.parser')

tables = soup.find_all('table', class_='sortable')
print(len(tables))

for table in tables:
    ths = table.find_all('th')
    headings = [th.text.strip() for th in ths]
    #print(headings)

table = tables[4]
population = []
for tr in table.find_all('tr'):
    tds = tr.find_all('td')
    #print(tds)
    if not tds:
        continue
    population.append(tds[0].text.replace('\n', ' ').strip())
print(population)
```

示例 11.6 展示了如何从雅虎财经网站获取一系列公司的财务数据。

## 示例 11.6：BeautifulSoup2.py 程序

```
#示例 11.6 使用 BeautifulSoup 抓取财经数据
#pip install requests beautifulsoup4
import pandas as pd
from bs4 import BeautifulSoup
import requests

def get_stock(t):
    url = f'http://finance.yahoo.com/quote/{t}?p={t}'
    res = requests.get(url)
    soup = (BeautifulSoup(res.content, 'lxml'))
    table = soup.find_all('table')[0]
    labels, data = pd.read_html(str(table))[0].values.T
    return pd.Series(data, labels, name = t)

stock_name = ["AAPL","AMZN","GOOG","TSLA"]
df = pd.concat(map(get_stock, stock_name), axis=1)
print(df.T)
```

示例 11.7 展示了一个如何从文件夹中读取所有 CSV 数据文件，然后对所有数据文件执行线性回归并绘制所有结果的示例。

## 示例 11.7：fit1.py 程序

```
# 示例 11.7 从文件夹进行线性回归
import matplotlib.pyplot as plt
from scipy import stats
import pandas as pd

from os import listdir
from os.path import isfile, join

def myFit(file):
    df = pd.read_csv(file)
    #print(df.columns)
    x = df[df.columns[0]]
    y = df[df.columns[1]]

    slope, intercept, r, p, std_err = stats.linregress(x, y)
    print(file)
    print("slope: ", slope)
    print("intercept: ", intercept)
    print("std_err: ", std_err)
    def myfunc(x):
        return slope * x + intercept
    mymodel = list(map(myfunc, x))
    plt.figure()
    plt.scatter(x, y, label='original data')
    plt.plot(x, mymodel, "r", label='fitted line')
    plt.title(file)
    plt.xlabel(df.columns[0])
    plt.ylabel(df.columns[1])
    plt.legend()

mypath = "./datasets"
files = [join(mypath, f) for f in listdir(mypath) if f.split(".")[-1]=="csv"]
#print(files)

for file in files:
    myFit(file)
plt.show()
```

另一种从文件夹获取所有文件的方法是使用 Glob 库。

```
import glob
mypath = "./datasets"
files = glob.glob(join(mypath,"*.csv"))
```

以下是程序的输出，显示了文件夹中三个 CSV 文件的最小二乘拟合：

```
./datasets\data0.csv
slope:  0.9030303030303031
intercept:  20.636363636363637
std_err:  0.08549536957373294
Index(['Time', 'Voltage'], dtype='object')
./datasets\data1.csv
slope:  0.9333333333333333
intercept:  10.399999999999999
std_err:  0.08287754140107488
Index(['Time', 'Voltage'], dtype='object')
./datasets\data2.csv
slope:  0.9515151515151515
intercept:  30.21818181818182
std_err:  0.1087536875450082
```

图 11.5 显示了绘图结果，展示了三个不同数据文件的数据和拟合线。

**练习 11.4**

修改前面的代码，使用 Glob 库获取文件夹中的所有数据文件，运行代码，并对结果进行评注。

### 11.2.3 偏最小二乘回归

偏最小二乘（PLS）回归是一种广泛用于分析光谱数据的技术。它不是在原始数据上进行回归，而是在一组较小的不相关成分上工作，并对这些成分执行最小二乘回归。PLS 在自变量数量明显大于因变量数量的情况下尤其有用。PLS 回归主要用于化学、制药、食品和塑料行业。一个常见的应用是研究光谱测量（NIR、IR、UV）数据与样品化学成分之间的关系，这被称为*化学计量学*。

![](img/0af3630b4fb74ae50fd5239700832216_588_0.png)

**图 11.5：** 前一个示例的绘图结果，显示了三个不同数据文件的数据和拟合线。

以下是 NIRPY Research 网站，该网站有许多关于使用各种技术（如 PLS 回归）进行近红外（NIR）光谱分析的有趣文章。

https://nirpyresearch.com/

以下是 NIRPY Research 对应的 GitHub 站点。

https://github.com/nevernervous78/nirpyresearch

示例 11.8 展示了如何使用 Scikit-Learn 库对不同的 NIR 光谱数据执行 PLS 回归。它是基于 NIRPY 研究网站提供的 Python 代码修改而来的。我们将逐节展示示例代码；完整代码可在名为 `Python_PLS.ipynb` 的 IPython Notebook 文件中找到。

示例 11.8a 展示了如何导入所有库。

```
#示例 11.8 偏最小二乘
from sys import stdout
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from scipy.signal import savgol_filter
from sklearn.cross_decomposition import PLSRegression
from sklearn.model_selection import cross_val_predict
from sklearn.metrics import mean_squared_error, r2_score
```

以下代码段展示了如何从 NIRPY GitHub 站点获取 NIR 光谱数据并绘制数据。在本例中，我们获取奶粉光谱。请注意，不同的光谱具有不同的波长范围，因此请查看 NIRPY 网站并选择正确的范围。参见示例 11.8b。

```
data = pd.read_csv('https://raw.githubusercontent.com/nevernervous78/nirpyresearch/master/data/milk-powder.csv')
#data = pd.read_csv('https://raw.githubusercontent.com/nevernervous78/nirpyresearch/master/data/milk.csv')
#data = pd.read_csv('https://raw.githubusercontent.com/nevernervous78/nirpyresearch/master/data/plums.csv')

y = pd.DataFrame.as_matrix(data)[:,1].astype('uint8')
X = pd.DataFrame.as_matrix(data)[:,2:]
wl = np.linspace(350,2500, num=X.shape[1], endpoint=True)
# wl = np.arange(1100,2300,2) # wavelengths

import matplotlib.pyplot as plt
plt.plot(wl,X.T)
plt.ylabel('Absorption')
plt.title('NIR Spectra')
plt.figure()
plt.plot(y)
plt.title('Milk %')
plt.ylabel('Measured Values')
plt.show()
```

图 11.6 显示了相应的输出，包括奶粉光谱（上）和牛奶浓度水平（下）。

![](img/0af3630b4fb74ae50fd5239700832216_590_0.png)

图 11.6：奶粉光谱（上）和牛奶浓度水平（下）。

示例 11.8c 展示了如何计算 NIR 光谱的二阶导数以及如何绘制它们。

```
示例 11.8C：PYTHON PLS.IPYNB 程序（第 3 部分）

# 计算二阶导数
X2 = savgol_filter(X, 17, polyorder = 2,deriv=2)
# 绘制二阶导数
plt.figure(figsize=(8,4.5))
with plt.style.context(('ggplot')):
    plt.plot(X2.T)
    plt.xlabel('Wavelength (nm)')
    plt.ylabel('D2 Absorbance')
    plt.show()
```

图 11.7 显示了奶粉光谱数据二阶导数的相应绘图输出。

# 第 558 页 第三部分 ■ AI 应用

![](img/0af3630b4fb74ae50fd5239700832216_591_0.png)

图 11.7：奶粉光谱数据的二阶导数。

示例 11.8d 展示了如何对奶粉光谱数据执行偏最小二乘回归，以及如何找出给出最低均方误差（MSE）的最佳成分数。一旦找到最佳成分数，它就会绘制 PLS 回归结果。

```
示例 11.8D：PYTHON PLS.IPYNB 程序（第 4 部分）

def optimise_pls_cv(X, y, n_comp, plot_components=True):
    '''运行 PLS，包括可变数量的成分，最多到
    n_comp，
        并计算 MSE '''
        mse = []
        component = np.arange(1, n_comp)
        for i in component:
            pls = PLSRegression(n_components=i)
            # 交叉验证
            y_cv = cross_val_predict(pls, X, y, cv=10)
            mse.append(mean_squared_error(y, y_cv))
            comp = 100*(i+1)/40
            # 在同一行更新状态的技巧
            stdout.write("\r%d%% completed" % comp)
            stdout.flush()
        stdout.write("\n")
```

## 11.3 时间序列分析

时间序列数据是在一段时间内收集的测量值集合。它是我们日常生活中最常见的数据类型之一。例如，股市股价、随时间变化的传感器测量数据、全球温度和二氧化碳水平变化、季节性顾客数量和购物模式等，都属于时间序列数据。

### 11.3.1 股票价格数据

你可以从雅虎网站获取金融股票价格数据，在“历史数据”选项卡中，你可以选择数据的时间段。点击“应用”按钮以应用更改，然后点击“下载”按钮将数据下载为CSV文件。

https://finance.yahoo.com/quote/GOOG/history?p=GOOG

示例11.9展示了如何从雅虎或谷歌网站获取特定公司的股票价格数据，计算20天滚动平均值和100天滚动平均值，并绘制数据图。它使用`pandas_datareader`库从网站读取数据。

```
示例 11.9：STOCK1.PY 程序
#示例 11.9 从雅虎获取股票数据
from pandas_datareader import data
import matplotlib.pyplot as plt
import pandas as pd

symbol = 'MSFT'            #'AMZN','AAPL', 'GOOGL'
data_source='yahoo'        #'google'
start_date = '2016-01-01'
end_date = '2021-01-01'

df = data.DataReader(symbol, data_source, start_date, end_date)
#print(df)
close = df['Close']
#print(close)
#print(close.head(10))
#print(close.describe())
```

```
# 计算20天和100天移动平均线
short_rolling = close.rolling(window=20).mean()
long_rolling = close.rolling(window=100).mean()

from pandas.plotting import register_matplotlib_converters
register_matplotlib_converters()

# 计算“买入”和“卖出”信号及头寸
df['Signal'] = 0.0
df['Signal'] = np.where(short_rolling > long_rolling, 1.0, 0.0)
df['Position'] = df['Signal'].diff()

# 绘制数据
fig, ax = plt.subplots(figsize=(16,9))
ax.plot(close.index, close, label=symbol)
ax.plot(short_rolling.index, short_rolling, label='20天滚动平均')
ax.plot(long_rolling.index, long_rolling, label='100天滚动平均')

# 绘制“买入”信号
plt.plot(df[df['Position'] == 1].index,
         short_rolling[df['Position'] == 1],
         '^', markersize = 15, color = 'g', label = '买入')

# 绘制“卖出”信号
plt.plot(df[df['Position'] == -1].index,
         short_rolling[df['Position'] == -1],
         'v', markersize = 15, color = 'r', label = '卖出')
ax.set_xlabel('日期')
ax.set_ylabel('收盘价 ($)')
ax.legend()
plt.show()
```

图11.11展示了上一个示例的输出，显示了MSFT（微软）从2010年到2020年的股票价格，以及20天滚动平均值和100天滚动平均值，并带有多个买入和卖出信号。当20天滚动平均线上穿100天滚动平均线时，会产生买入信号。当20天滚动平均线下穿100天滚动平均线时，会产生卖出信号。

结果表明，滚动平均线可以有效地平滑数据。20天滚动平均线（短期滚动平均线）比100天滚动平均线（长期滚动平均线）更接近原始数据。短期滚动平均线与长期滚动平均线的交叉点通常被用作算法交易中的买卖点。例如，当短期滚动平均线开始低于长期滚动平均线时，是卖出信号。当短期滚动平均线开始上穿长期滚动平均线时，是买入信号。

![](img/0af3630b4fb74ae50fd5239700832216_598_0.png)

**图 11.11：** MSFT从2016年到2020年的股票价格，以及20天滚动平均线和100天滚动平均线，并带有多个买入和卖出信号。

**练习 11.6**

修改前面的代码，尝试从雅虎和谷歌获取不同的股票，运行代码，并对结果进行评论。

有关Python算法交易的更多信息，请查看以下内容：

https://www.datacamp.com/community/tutorials/finance-python-trading
https://www.freecodecamp.org/news/algorithmic-trading-in-python/

### 11.3.2 股票价格预测

以下示例展示了如何对股票价格进行预测。它基于以下内容修改而来：

https://machinelearningmastery.com/time-series-prediction-lstm-recurrent-neural-networks-python-keras/

该程序首先从CSV文件读取股票价格数据，然后将数据分割为X和Y值，在一个简单的LSTM模型上进行训练，并进行预测。它使用前90%的数据作为训练数据，使用另外10%的数据作为测试数据。参见示例11.10。

# 计算并打印MSE最小值的位置
msemin = np.argmin(mse)
print("建议的成分数目: ", msemin+1)
stdout.write("\n")
if plot_components is True:
    with plt.style.context(('ggplot')):
        plt.plot(component, np.array(mse), '-v', color = 'blue', mfc='blue')
        plt.plot(component[msemin], np.array(mse)[msemin], 'P', ms=10, mfc='red')
        plt.xlabel('PLS成分数目')
        plt.ylabel('MSE')
        plt.title('PLS')
        plt.xlim(left=-1)
        plt.show()
# 使用最优成分数定义PLS对象
pls_opt = PLSRegression(n_components=msemin+1)
# 拟合整个数据集
pls_opt.fit(X, y)
y_c = pls_opt.predict(X)
# 交叉验证
y_cv = cross_val_predict(pls_opt, X, y, cv=10)
# 计算校准和交叉验证的得分
score_c = r2_score(y, y_c)
score_cv = r2_score(y, y_cv)
# 计算校准和交叉验证的均方误差
mse_c = mean_squared_error(y, y_c)
mse_cv = mean_squared_error(y, y_cv)
print('R2 校准: %5.3f'  % score_c)
print('R2 交叉验证: %5.3f'  % score_cv)
print('MSE 校准: %5.3f' % mse_c)
print('MSE 交叉验证: %5.3f' % mse_cv)
# 绘制回归图和性能指标图
rangey = max(y) - min(y)
rangex = max(y_c) - min(y_c)
# 拟合一条交叉验证值与响应值的直线
z = np.polyfit(y, y_c, 1)
with plt.style.context(('ggplot')):
    fig, ax = plt.subplots(figsize=(9, 5))
    ax.scatter(y_c, y, c='red', edgecolors='k')
    #绘制最佳拟合线
    ax.plot(np.polyval(z,y), y, c='blue', linewidth=1)
    #绘制理想的1:1线
    ax.plot(y, y, color='green', linewidth=1)
    plt.title('$R^{2}$ (交叉验证): '+str(score_cv))
    plt.xlabel('预测的 $^{\circ}$Brix')
    plt.ylabel('测量的 $^{\circ}$Brix')
    plt.show()
return
optimise_pls_cv(X2,y, 40, plot_components=True)
```

图11.8显示了PLS成分数目与均方误差（MSE）的关系，它清楚地表明最佳成分数目是13。

![](img/0af3630b4fb74ae50fd5239700832216_593_0.png)

**图 11.8：** PLS成分数目与MSE的关系。

图11.9显示了奶粉光谱数据对应的PLS回归绘图结果，其中真实的奶粉浓度水平与预测的浓度水平相对应。结果表明，PLS回归可以根据不同的奶粉浓度水平有效地对数据点进行分组。

示例11.8e展示了如何对奶粉光谱数据执行偏最小二乘回归，使用五个成分，然后绘制PLS回归结果。

![](img/0af3630b4fb74ae50fd5239700832216_594_0.png)

图 11.9：奶粉光谱数据的PLS回归绘图结果。

## 示例 11.8E：PYTHON PLS.IPYNB 程序（第5部分）

```
# 交叉验证 ============================================================
from sklearn.cross_decomposition import PLSRegression
from sklearn.metrics import mean_squared_error, r2_score
from sklearn.model_selection import cross_val_predict
# 定义PLS对象
pls = PLSRegression(n_components=5)
# 拟合
pls.fit(X, y)
# 交叉验证
y_cv = cross_val_predict(pls, X, y, cv=10)
# 计算得分
score = r2_score(y, y_cv)
mse = mean_squared_error(y, y_cv)
print(score)
print(mse)
```

以下是输出结果，显示准确率约为98%，MSE为0.2。

```
0.9799675085710466
0.2003249142895337
```

与PLS回归相关的还有主成分分析（PCA），更进一步是主成分回归（PCR）。两者也广泛用于近红外数据的定性分析。
图11.10展示了NIRPY Research网站上另一篇关于使用PCA对奶粉光谱数据进行分类的文章。如你所见，数据点也根据不同的奶粉浓度水平进行了分组。

![](img/0af3630b4fb74ae50fd5239700832216_595_0.png)

图 11.10：使用PCA对奶粉光谱数据进行分类。
(来源：https://nirpyresearch.com/classification-nir-spectra-principal-component-analysis-python/)

## 练习 11.5
从网页浏览器登录你的Google Colab账户，上传前面的IPython文件，运行代码，并对结果进行评论。

## 示例 11.10：STOCK2.PY 程序

```python
# 示例 11.10 使用 LSTM 进行股票预测
# 改编自
# https://machinelearningmastery.com/time-series-prediction-lstm-recurrent-neural-networks-python-keras/
import numpy
import matplotlib.pyplot as plt
from pandas import read_csv
import math
from keras.models import Sequential
from keras.layers import Dense
from keras.layers import LSTM
from sklearn.preprocessing import MinMaxScaler
from sklearn.metrics import mean_squared_error

def create_dataset(dataset, xback=1):
    dataX, dataY = [], []
    for i in range(len(dataset)-xback-1):
        a = dataset[i:(i+xback), 0]
        dataX.append(a)
        dataY.append(dataset[i + xback, 0])
    return numpy.array(dataX), numpy.array(dataY)

def getData(file, col):
    # 加载数据集
    dataframe = read_csv(file,usecols=[col], engine='python')
    dataset = dataframe.values
    dataset = dataset.astype('float32')
    # 归一化数据集
    dataset = scaler.fit_transform(dataset)
    # 划分训练集和测试集
    train_size = int(len(dataset) * ratio)
    test_size = len(dataset) - train_size
    train, test = dataset[0:train_size,:], dataset[train_size:len(dataset),:]

    trainX, trainY = create_dataset(train, xback)
    testX, testY = create_dataset(test, xback)
    # 将输入重塑为 [样本数, 时间步长, 特征数]
    trainX = numpy.reshape(trainX, (trainX.shape[0], trainX.shape[1], 1))
    testX = numpy.reshape(testX, (testX.shape[0], testX.shape[1], 1))
    return trainX, trainY,testX, testY, dataset

def train(trainX, trainY,testX, testY):
    # 创建并训练 LSTM 网络
    model = Sequential()
    model.add(LSTM(4, input_shape=(xback, 1)))
    model.add(Dense(1))
    model.compile(loss='mean_squared_error', optimizer='adam')
    model.fit(trainX, trainY, epochs=10, batch_size=1, verbose=2)
    return model

def predict(model, trainX, trainY,testX, testY, dataset):
    # 进行预测
    trainPredict = model.predict(trainX)
    testPredict = model.predict(testX)
    # 反归一化预测结果
    trainPredict = scaler.inverse_transform(trainPredict)
    trainY = scaler.inverse_transform([trainY])
    testPredict = scaler.inverse_transform(testPredict)
    testY = scaler.inverse_transform([testY])
    # 计算均方根误差
    trainScore = math.sqrt(mean_squared_error(trainY[0],
        trainPredict[:,0]))
    print('训练集得分: %.2f RMSE' % (trainScore))
    testScore = math.sqrt(mean_squared_error(testY[0],
        testPredict[:,0]))
    print('测试集得分: %.2f RMSE' % (testScore))
    # 平移训练集预测结果以便绘图
    trainPredictPlot = numpy.empty_like(dataset)
    trainPredictPlot[:, :] = numpy.nan
    trainPredictPlot[xback:len(trainPredict)+xback, :] = trainPredict
    # 平移测试集预测结果以便绘图
    testPredictPlot = numpy.empty_like(dataset)
    testPredictPlot[:, :] = numpy.nan
    testPredictPlot[len(trainPredict)+(xback*2)+1:len(dataset)-1, :] = testPredict
    # 绘制基准数据和预测数据
    plt.plot(scaler.inverse_transform(dataset),'o',label='原始数据')
    plt.plot(trainPredictPlot,label='训练集预测')
    plt.plot(testPredictPlot,label='测试集预测')
    plt.legend()
    plt.show()

# 重塑为 X=5 和 Y=5+1
xback = 5
#numpy.random.seed(7)
scaler = MinMaxScaler(feature_range=(0, 1))
ratio = 0.9
file = 'AAPL.csv'
col = 4

trainX, trainY,testX, testY, dataset = getData(file,col)
model = train(trainX, trainY,testX, testY)
predict(model, trainX, trainY,testX, testY, dataset)
```

以下是程序的输出：

```
Epoch 1/10
1127/1127 - 1s - loss: 0.0050
Epoch 2/10
1127/1127 - 1s - loss: 1.4707e-04
Epoch 3/10
1127/1127 - 1s - loss: 1.4058e-04
Epoch 4/10
1127/1127 - 1s - loss: 1.2915e-04
Epoch 5/10
1127/1127 - 1s - loss: 1.2593e-04
Epoch 6/10
1127/1127 - 1s - loss: 1.1901e-04
Epoch 7/10
1127/1127 - 1s - loss: 1.2254e-04
Epoch 8/10
1127/1127 - 1s - loss: 1.2025e-04
Epoch 9/10
1127/1127 - 3s - loss: 1.1931e-04
Epoch 10/10
1127/1127 - 1s - loss: 1.0878e-04
训练集得分: 1.06 RMSE
测试集得分: 4.79 RMSE
```

图 11.12 展示了上一个示例的绘图结果。右侧 10% 的数据展示了预测数据，这是基于左侧 90% 的训练数据得出的。结果显示，预测结果与真实的股票价格数据匹配得相当合理。

![](img/0af3630b4fb74ae50fd5239700832216_601_0.png)

**图 11.12：** 上一个示例的绘图结果。

## 练习 11.7

修改前面的代码，为 LSTM 模型添加更多层，运行代码，并对结果进行评论。

## Streamlit 股票价格 Web 应用

示例 11.11 展示了一个使用 Streamlit 库构建的非常酷的股票价格 Web 应用示例。

## 示例 11.11：GOOGLE-APP.PY 程序

```python
# 示例 11.11
import yfinance as yf
import streamlit as st
from datetime import datetime
from datetime import date
import datetime as dt
import pandas as pd
import numpy as np
import altair as alt

st.write("""
# 简易股票价格应用

展示的是某公司的股票**收盘价**和***成交量***！
""")

@st.cache
def load_data():
    url = 'https://en.wikipedia.org/wiki/List_of_S%26P_500_companies'
    html = pd.read_html(url, header = 0)
    df = html[0]
    return df

@st.cache
def load_ftse100data():
    url = 'https://en.wikipedia.org/wiki/FTSE_100_Index'
    html = pd.read_html(url, header = 0)
    df = html[3]
    return df

start = date.today()-dt.timedelta(days=365)
st.sidebar.markdown("# 开始和结束日期：")
w1 = st.sidebar.date_input("开始", start, min_value=date(1970, 1, 1))
#st.write("值 1:", w1)
w2 = st.sidebar.date_input("结束", date.today(), min_value=date(1970, 1, 1))
#st.write("值 1:", w2)

tickerSymbol = 'GOOGL'
name = 'Google'

option = st.sidebar.selectbox(
    '选择股票市场：',
    ["S&P 500","FTSE 100"], index=0)
st.sidebar.write('您选择了：', option)
if option == "S&P 500":
    df = load_data()
    #print(df)
    #coms = df.groupby('EPIC')

    #coms = df['Symbol'].unique()
    #names = df['Security'].unique()
    coms = df['Symbol']
    names = df['Security']
    #print(coms)

    # 侧边栏 - 行业选择
    #selected_scoms = st.sidebar.multiselect('公司', coms , coms)

    option1 = st.sidebar.selectbox(
        '选择一家公司：',
        coms, index=0)
    #st.sidebar.write('您选择了：', option1)
    i=[i for i, j in enumerate(coms) if j == option1]
    #i = np.where(coms == option1)
    name = names[i]
    #print(i)
    #print(name)
    tickerSymbol = option1
    st.sidebar.write(option1)

elif option == "FTSE 100":
    df = load_ftse100data()
    #print(df)
    #coms = df.groupby('EPIC')

    coms = df['EPIC']
    names = df['Company']
    #print(coms)

    # 侧边栏 - 行业选择
    #selected_scoms = st.sidebar.multiselect('公司', coms , coms)

    option2 = st.sidebar.selectbox(
        '选择一家公司：',
        coms, index=0)
    #st.sidebar.write('您选择了：', option2)
    i=[i for i, j in enumerate(coms) if j == option2]
    #i = np.where(coms == option2)
    name = names[i]
    tickerSymbol = option2
    st.sidebar.write(option2)

# https://towardsdatascience.com/how-to-get-stock-data-using-python-c0de1df17e75
#定义股票代码
#tickerSymbol = 'GOOGL'
#获取该股票的数据
tickerData = yf.Ticker(tickerSymbol)
#获取该股票的历史价格
tickerDf = tickerData.history(period='1d', start=w1, end=w2)
# 开盘价        最高价        最低价        收盘价        成交量        股息
# 股票拆分

st.write(name)
st.write("""
## 收盘价
""")
if (len(tickerDf)>1):
    st.line_chart(tickerDf.Close)
    st.write("百分比变化 : " +str(int((tickerDf.Close[-1] - tickerDf.Close[0])/tickerDf.Close[0]*1000)/10.0) + "%")
else:
    st.write("数据不可用...")
st.write("""
## 成交量
""")
if (len(tickerDf)>1):
    st.line_chart(tickerDf.Volume)
else:
    st.write("数据不可用...")

toplist = []
if ( st.button("表现最佳")):
    #for i in coms:
    for i in range(len(coms)):
```

tickerData = yf.Ticker(coms[i])
#获取该股票的历史价格
tickerDf = tickerData.history(period='1d', start=w1, end=w2)
print(len(tickerDf))
if (len(tickerDf)<1):
    continue
percentChange = int((tickerDf.Close[-1] - tickerDf.Close[0])/tickerDf.Close[0]*1000)/10.0
name = names[i]
toplist.append([coms[i],name,percentChange])
print(coms[i])
print(name)
print(percentChange )

results = sorted(toplist,key=lambda l:l[2], reverse=True)
st.write(results[0:19])
#https://docs.streamlit.io/en/stable/api.html
#chart_data = pd.DataFrame(
#    np.random.randn(50, 3),
#    columns=["a", "b", "c"])
#st.bar_chart(chart_data)

#https://discuss.streamlit.io/t/sort-the-bar-chart-in-descending-order/1037/2
#import streamlit as st
#import pandas as pd
#import altair as alt

x = [x[0] for x in results[0:19]]
print(x)
y = [x[1] for x in results[0:19]]
print(y)
z = [x[2] for x in results[0:19]]
print(z)
data = pd.DataFrame({
    'Company Symbol': x,
    'Company Name': y,
    'Percentage Change': z,
})

st.write(data)
st.write(alt.Chart(data).mark_bar().encode(
    x=alt.X('Company Symbol', sort=None),
    y='Percentage Change',
))

要运行该程序，只需输入以下命令：

```
streamlit run google-app.py
```

图11.13是上述程序的网页输出，你可以从中选择股价的起始和结束日期、标普500或富时100的股票市场指数，以及该指数的成分股。

![](img/0af3630b4fb74ae50fd5239700832216_606_0.png)

**图11.13：** Streamlit股价网页应用示例的网页输出。

**练习11.8**

修改前面的代码，使其能够显示所选公司的最高和最低股价，运行代码，并对结果进行评论。

## 11.3.4 季节性趋势分析

使用LOESS的季节性趋势分解，或称STL，是一种通用且稳健的数学算法，用于分解时间序列。STL由Cleveland、McRae和Terpenning于1990年开发。STL可以将时间序列分解为三个组成部分：趋势、季节性和残差。STL使用局部估计散点图平滑（LOESS）来提取这三个组成部分的平滑估计。STL有三个关键输入参数。

- **季节性（Season）：** 季节性平滑器的长度。必须是奇数。
- **趋势（Trend）：** 趋势平滑器的长度，通常是季节性长度的150%左右。必须是奇数且大于季节性长度。
- **低通滤波（Low_pass）：** 低通估计窗口的长度，通常是最小的、大于数据周期性的奇数。

使用STL最简单的方法是通过Statsmodels库，正如我们在第3章中看到的。你需要先安装它。

```
pip install statsmodels
```

示例11.12展示了一个简单的例子，说明如何使用STL将全球CO2年度数据分解为趋势和季节性。在此代码中，它首先从美国国家海洋和大气管理局地球系统研究实验室（NOAA ESRL）网站检索全球CO2数据，格式为CSV文件。然后使用STL将其分解为趋势、季节性和残差分量。最后，它还展示了如何使用ARIMA模型预测未来24个月的数据。

### 示例11.12：STL1.PY程序

```
import pandas as pd
#全球CO2数据
df = pd.read_csv('https://www.esrl.noaa.gov/gmd/webdata/ccgg/trends/co2/co2_mm_gl.csv', comment='#')

print(df.head())
dl = df['average'].values.tolist()
df = pd.Series(dl, index=pd.date_range('1-1-1980', periods=len(df), freq='M'), name = 'CO2')
print(df.head())
df.describe()

from statsmodels.tsa.seasonal import STL
stl = STL(df)
res = stl.fit()
fig = res.plot()
fig.show()

#预测 ============================================================
from statsmodels.tsa.forecasting.stl import STLForecast
from statsmodels.tsa.arima.model import ARIMA
import matplotlib.pyplot as plt

data = df
stlf = STLForecast(data , ARIMA, model_kwargs={"order": (2, 1, 0)})
res = stlf.fit()

forecast = res.forecast(24)
plt.figure()
plt.plot(data)
plt.plot(forecast)
plt.show()
```

以下是程序的文本输出。它首先显示了自1980年1月以来全球CO₂数据的前五行。然后显示了用于STL分析的数据序列的前五行。

```
   year  month  decimal  average  trend
0  1980      1  1980.042  338.56  337.93
1  1980      2  1980.125  339.27  338.22
2  1980      3  1980.208  339.60  338.25
3  1980      4  1980.292  340.00  338.38
4  1980      5  1980.375  340.43  338.91
1980-01-31  338.56
1980-02-29  339.27
1980-03-31  339.60
1980-04-30  340.00
1980-05-31  340.43
```

图11.14显示了程序的输出，展示了原始CO₂数据以及趋势、季节性和残差分量。趋势数据表明CO₂稳步增加，季节性数据显示了全年的上下波动。冬季CO₂往往较高，夏季较低。

![](img/0af3630b4fb74ae50fd5239700832216_608_0.png)

**图11.14：** 原始CO₂数据以及趋势、季节性和残差分量。

图11.15显示了原始CO₂数据和预测结果。预测明显遵循了趋势和季节性波动。

![](img/0af3630b4fb74ae50fd5239700832216_609_0.png)

**图11.15：** 原始CO₂数据和预测结果。

> **练习11.9**

修改前面的代码，尝试使用NOAA网站上的不同数据集；参见以下链接了解CH₄、N₂O和SF₆的趋势，运行代码，并对结果进行评论：

https://gml.noaa.gov/ccgg/trends_ch4/
https://gml.noaa.gov/ccgg/trends_n2o/
https://gml.noaa.gov/ccgg/trends_sf6/

## 11.3.5 声音分析

声音是另一种吸引众多研究兴趣的时间序列数据类型。已研究的声音类型包括自然环境声音、呼吸声、心跳声、超声波等。通过声音分析，你可以识别活动，例如鸟鸣、狗吠或人类活动，这意味着一种人类活动识别（HAR）。在工业中，声音长期以来一直用于燃气管道或水管泄漏检测。

人工智能中的声音分析通常是一个分类问题。有两种常见方法。一种是直接处理声音数值数据，并使用循环神经网络来训练和分类声音。另一种方法是将声音数据转换为二维图像，通过频谱图、梅尔频率倒谱系数（MFCCs）和交叉递归图（CRP）。然后使用卷积神经网络来训练和分类图像。

示例11.13展示了一段Python代码，它可以录制计算机麦克风五秒钟的语音数据，播放它，将其保存到名为`test.wav`的文件中，并绘制声音的两个声道。它使用SoundDevice库进行录音和播放，使用SoundFile库将声音保存为WAV文件。因此，你需要安装这两个库，如下所示：

```
pip install sounddevice soundfile
```

### 示例11.13：SOUND1.PY程序

```
# 示例11.13
# pip install sounddevice soundfile

import sounddevice as sd
import soundfile as sf
import numpy as np
import scipy.io.wavfile as wav
import matplotlib.pyplot as plt
from scipy import signal

fs=44100
duration = 5  # 秒
myrecording = sd.rec(duration * fs, samplerate=fs, channels=2, dtype='float64')
print ("正在录音 ...")
sd.wait()
print ("正在播放音频 ...")
sd.play(myrecording, fs)
sd.wait()
print ("正在写入音频: test.wav")
filename = "test.wav"
sf.write(filename, myrecording, fs)

# 通过音频帧绘制波形
plt.figure(figsize=(10, 5))
plt.subplot(2,1,1)
plt.plot(myrecording[:,0], 'r-', label='左声道');
plt.legend()
plt.subplot(2,1,2)
plt.plot(myrecording[:,1], 'g-', label='右声道');
plt.legend()
plt.show()
```

图11.16显示了绘图结果，展示了五秒钟声音的左声道和右声道；在本例中，录音期间说了三次“Hello”。

578 第三部分 ■ 人工智能应用

![](img/0af3630b4fb74ae50fd5239700832216_611_0.png)

图11.16：包含三次“Hello”的五秒钟声音的左声道和右声道。

### 练习11.10

修改前面的代码，尝试说不同的词语，运行代码，并对结果进行评论。

短时傅里叶变换（STFT）是分析声音数据的一种有趣技术。STFT将声音时间信号分成更短的等长片段，然后对每个较短的片段分别计算傅里叶变换。通过绘制不同频率随时间的变化，你可以得到频谱图。

示例11.14展示了一些简单的Python代码，它从WAV文件读取声音数据，并使用`matplotlib.pyplot`函数绘制左声道的声音振幅和相应的频谱图。

### 示例11.14：SOUND2.PY程序

```
# 示例11.14

import soundfile as sf
import matplotlib.pyplot as plt

path = 'test.wav'
data, rate = sf.read(path)
# 绘制从wav文件读取的信号
plt.subplot(211)
plt.title('WAV文件的频谱图')
plt.plot(data[:,0])
```

plt.xlabel('样本')
plt.ylabel('振幅')

plt.subplot(212)
plt.specgram(data[:,0],Fs=rate)
plt.xlabel('时间')
plt.ylabel('频率')
plt.show()
```

图11.17展示了`test.wav`文件左声道声音数据的振幅（上图）和频谱图（下图）。

![](img/0af3630b4fb74ae50fd5239700832216_612_0.png)

**图11.17：** `test.wav`文件左声道声音数据的振幅（上图）和频谱图（下图）。

## 练习11.11

修改之前的代码，尝试不同的声音文件，运行代码，并对结果进行评论。

有关STFT和频谱图的更多信息，请参阅以下链接。如你所见，除了`matplotlib.pyplot`库，你还可以使用`scipy.signal`库和`librosa`库来绘制频谱图。

```
https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.specgram.html
https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.spectrogram.html
https://librosa.org/doc/main/generated/librosa.feature.melspectrogram.html
```

以下是Kaggle上一些有趣的声音数据集及其对应的Python示例代码列表：

- https://www.kaggle.com/mmoreaux/environmental-sound-classification-50
- https://www.kaggle.com/vbookshelf/respiratory-sound-database
- https://www.kaggle.com/kinguistics/heartbeat-sounds
- https://www.kaggle.com/pavansanagapati/ultrasound-dataset
- https://www.kaggle.com/pavansanagapati/spotify-music-data

## 11.4 预测性维护分析

预测性维护分析在工业中应用广泛。例如，通过分析发动机数据，你可以预测发动机的剩余使用寿命，从而在故障发生前进行维修或更换。

开始进行预测性维护分析的最佳途径是通过Kaggle，它拥有多个预测性维护数据集并举办多项挑战赛。

以下网站展示了一个Kaggle挑战赛，旨在预测涡轮风扇发动机的剩余使用寿命（RUL）。让我们以这个数据集为例。点击右上角的“New Notebook”按钮来创建你自己的笔记本。

https://www.kaggle.com/c/predictive-maintenance/code

图11.18展示了用于预测性维护数据集的新Kaggle笔记本，其中包含自动生成的代码，显示了默认数据文件夹`/kaggle/input/`中所有可用的数据文件。你也可以在右侧面板中看到所有文件，该面板显示了四个训练数据文件、四个测试数据文件和四个RUL文件。每个数据文件包含以下32列或特征：

- 'engine_no',
- 'time_in_cycles',
- 'op_setting_1',
- 'op_setting_2',
- 'op_setting_3',
- 'sensor_1',
- 'sensor_2',
- 'sensor_3',
- ...
- 'sensor_25',
- 'sensor_26',
- 'sensor_27'

![](img/0af3630b4fb74ae50fd5239700832216_614_0.png)

完整的代码位于名为`predictivemaintenance-tutorial.ipynb`的文件中，你可以将其上传或复制粘贴到你的新Kaggle笔记本中。这里我们只展示几个关键输出。

图11.19展示了数据集的最后几列，其中在末尾添加了RUL列。

图11.20展示了绘制传感器数据的代码和前三个传感器图。

图11.21展示了使用随机森林回归器从发动机数据预测RUL的代码以及绘制结果的代码。

# 第582页 第三部分 ■ AI应用

![](img/0af3630b4fb74ae50fd5239700832216_615_0.png)

图11.19：数据集的最后几列，其中在末尾添加了RUL列。

![](img/0af3630b4fb74ae50fd5239700832216_615_1.png)

图11.20：绘制传感器数据的代码和前三个传感器图。

图11.22展示了理想的RUL结果图（上图）和预测的RUL结果图（下图）。水平轴是真实的RUL数据，垂直轴是预测的RUL；理想情况下，它应该是一条直线，如上图所示。结果表明，预测的RUL虽然噪声较大，但接近一条直线。

## 训练随机森林

```
In [24]: from sklearn.ensemble import RandomForestRegressor
rf_reg = RandomForestRegressor()
rf_reg.fit(X_train, y_train)

print("Score on train data : " + str(rf_reg.score(X_train, y_train)))
print("Score on test data : " + str(rf_reg.score(X_val, y_val)))

/opt/conda/lib/python3.6/site-packages/sklearn/ensemble/forest.py:246: FutureWarning: The default value of n_estimators will change from 10 in version 0.20 to 100 in 0.22.
    "10 in version 0.20 to 100 in 0.22.", FutureWarning)

Score on train data : 0.9335086350869007
Score on test data : 0.6310047761108404
```

## 绘制结果

```
In [29]: df_pred = data_train.copy()
df_pred['pred'] = rf_reg.predict(X_train)
#print(df_pred['pred'])
df_pred['error'] = df_pred['pred'] - df_pred['RUL']
df_plot = df_pred.copy()
df_plot = df_plot.sort_values(['engine_no', 'time_in_cycles'])
g = sns.PairGrid(data=df_plot, x_vars="RUL", y_vars=['RUL', 'pred', 'error'], hue="engine_no", height=4)
g = g.map(plt.plot, alpha=0.5)
g = g.set(xlim=(df_plot['RUL'].min(),df_plot['RUL'].max()))
g = g.add_legend()
```

图11.21：使用随机森林回归器从发动机数据预测RUL的代码以及绘制结果的代码。

![](img/0af3630b4fb74ae50fd5239700832216_616_0.png)

## 练习11.12

从网页浏览器登录你的Kaggle账户，重复之前的步骤来构建你自己的IPython笔记本代码，运行代码，并对结果进行评论。

## 11.5 异常检测与欺诈检测

异常检测与欺诈检测是金融、医疗保健和其他行业的实际应用。同样，我们将使用Kaggle数据集示例。

### 11.5.1 Numenta异常检测

以下是Numenta异常基准（NAB）数据集的Kaggle网站。NAB是一个用于评估流式在线应用中异常检测算法的新型基准。它由超过50个带标签的真实世界和人工时间序列数据文件组成，以及一个专为实时应用设计的新型评分机制。

```
https://www.kaggle.com/boltzmannbrain/nab
```

> 练习11.13
从网页浏览器登录你的Kaggle账户，找到NAB数据集，选择一个IPython笔记本，运行代码，并对结果进行评论。

### 11.5.2 纺织品缺陷检测

以下是纺织品缺陷检测数据集的Kaggle网站。在纺织品背景下，可能会发生罕见的异常，从而损害纺织品的质量。为了避免这种情况，在某些场景下，检测缺陷至关重要。

```
https://www.kaggle.com/belkhirnacim/textiledefectdetection
```

### 11.5.3 医疗保健欺诈检测

医疗保健欺诈被认为是许多社会面临的挑战。本可用于药品、老年人护理或急诊室就诊的医疗保健资金，却被唯利是图的从业者或患者的欺诈活动所侵占。随着医疗保健成本的上升，医疗保健欺诈是这些不断增长的医疗保健成本的主要贡献者。以下是名为“用于异常检测的医疗保健提供者数据”的Kaggle网站。

```
https://www.kaggle.com/tamilsel/healthcare-providers-data
```

### 11.5.4 桑坦德客户交易预测

以下是名为“桑坦德客户交易预测挑战赛”的Kaggle网站。

```
https://www.kaggle.com/c/santander-customer-transaction-prediction
```

该挑战赛的目标是为二元分类问题开发新的机器学习算法，例如：客户是否满意？客户会购买这个产品吗？客户能偿还这笔贷款吗？
在此挑战赛中，目标是识别哪些客户将在未来进行特定交易。为此竞赛提供的数据具有与真实数据相同的结构。
以下网站展示了KDnuggets网站上一篇名为“欺诈检测系统简介”的有趣文章。
https://www.kdnuggets.com/2018/08/introduction-fraud-detection-systems.html
以下是相应的IPython笔记本示例：
https://github.com/miguelfierro/sciblog_support/blob/master/Intro_to_Fraud_Detection/fraud_detection.ipynb

## 11.6 COVID-19数据可视化与分析

始于2020年的COVID-19大流行引发了人们对开发Python代码来可视化和分析COVID-19数据的极大兴趣。
示例11.15展示了一些简单的Python代码，这些代码从约翰·霍普金斯大学GitHub站点读取COVID-19数据，计算每个国家的总和，并选择一个国家（英国）来显示总确诊病例数和每日病例数。你还可以设置最小病例数，用作绘图的起始阈值。通过取消注释相应的语句，该示例还可以读取死亡人数、康复人数和最新数据。

```
# 示例 11.15 Covid-19.py

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
#import seaborn as sns

from matplotlib.ticker import MaxNLocator

# 新冠死亡人数
#path = 'https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_deaths_global.csv'
# 新冠康复人数
#path = 'https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_recovered_global.csv'
```

## 第三部分 ■ AI 应用

# 最新的 Covid 数据

```python
#path = 'https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_daily_reports/08-19-2021.csv'

# Number of Confirmed Covid Cases
path = 'https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_time_series/time_series_covid19_confirmed_global.csv'
df = pd.read_csv(path)
df.info()
df.head()

# The country to plot the data for.
country = 'United Kingdom'

# Group by country and sum over the different states/regions of each country.
grouped = df.groupby('Country/Region')
df2 = grouped.sum()
print(df2)

# Start the plot on the day when the number of confirmed cases reaches MIN_CASES.
MIN_CASES = 1

def make_plot(country):
    """Make the bar plot of case numbers and change in numbers line plot."""

    # Extract the Series corresponding to the case numbers for country.
    confirmed = df2.loc[country, df2.columns[3:]]
    print(confirmed)
    # Discard any columns with fewer than MIN_CASES.
    confirmed = confirmed[confirmed >= MIN_CASES].astype(int)
    # Convert index to a proper datetime object
    confirmed.index = pd.to_datetime(confirmed.index)
    n = len(confirmed)
    if n == 0:
        print('Too few data to plot: minimum number of cases is {}'.format(MIN_CASES))
        sys.exit(1)

    fig = plt.Figure()

    # Arrange the subplots on a grid
    ax2 = plt.subplot2grid((2,1), (0,0))
    ax1 = plt.subplot2grid((2,1), (1,0))
    ax1.bar(confirmed.index, confirmed.values)

    # Force the x-axis to be in integers (whole number of days)
    ax1.xaxis.set_major_locator(MaxNLocator(integer=True))

    confirmed_change = confirmed.diff()
    # Running average of daily cases
    sevenday_rolling = confirmed_change.rolling(window=7).mean()
    ax2.plot(confirmed.index, confirmed_change.values, label = 'Daily Cases')
    ax2.plot(confirmed.index, sevenday_rolling.values,'-r', label = '7 Day Average')
    ax2.set_xticks([])
    ax2.legend()

    ax1.set_xlabel('Date ')
    ax1.set_ylabel('Total Confirmed cases, $N$')
    ax2.set_ylabel('Daily Cases $\Delta N$')

    # Add a title reporting the latest number of cases available.
    title = '{}\nTotal {} cases on {}'.format(country, confirmed[-1],
                                              confirmed.index[-1].strftime('%d %B %Y'))
    plt.suptitle(title)

make_plot(country)
plt.show()
print('Today New Cases:', confirmed_change[-1])
print('Today Total Cases:', confirmed[-1])
```

图 11.23 展示了上述程序的绘图结果，显示了总确诊病例数（底部）、每日病例数（顶部）以及相应的七日移动平均线。

## 练习 11.14

修改前面的示例代码，尝试使用不同的 COVID-19 数据，例如死亡人数、康复人数、最新数据，以及不同的国家。运行代码并评论结果。

## 练习 11.15

修改前面的示例代码，使用股票数据预测算法，如季节性趋势分析，来预测 COVID-19 数据。运行代码并评论结果。

![](img/0af3630b4fb74ae50fd5239700832216_621_0.png)

以下是 PySimpleGUI-COVID19 项目的 GitHub 网站，这是一个令人印象深刻的基于图形用户界面（GUI）的 Python 程序，可以显示和分析 COVID-19 数据。它使用了约翰·霍普金斯大学的时间序列数据。

```
https://github.com/PySimpleGUI/PySimpleGUI-COVID19
```

以下是 COVID-19 开放研究数据集挑战（CORD-19）的 Kaggle 网站。CORD-19 是最广泛的机器可读冠状病毒文献资源，包含超过 50 万篇关于 COVID-19、SARS-CoV-2 和相关冠状病毒的学术文章。它呼吁全球研究界应用 AI 技术的最新进展，以产生新的见解，支持持续对抗这种传染病的斗争。

```
https://www.kaggle.com/allen-institute-for-ai/CORD-19-research-challenge
```

## 11.7 KerasClassifier 和 KerasRegressor

KerasClassifier 和 KerasRegressor 是 Keras 的包装类，旨在简化分类和回归任务的执行。

### 11.7.1 KerasClassifier

让我们用一个例子来说明如何使用 KerasClassifier 进行分类。以下是皮马印第安人糖尿病数据库的 Kaggle 网站。点击“New Notebook”按钮创建你自己的 IPython notebook。

https://www.kaggle.com/uciml/pima-indians-diabetes-database

然后将下面的示例 11.16a 代码复制或上传到你的 Kaggle notebook 中。这里我们分段展示代码，完整代码位于名为 `KerasClassifier1.ipynb` 的文件中。

代码的第一部分是在 Kaggle 上创建新 notebook 时自动生成的，它简单地显示了 Kaggle 数据文件夹 `/kaggle/input` 中有哪些数据文件。

```python
# This Python 3 environment comes with many helpful analytics libraries installed
# It is defined by the kaggle/python Docker image: https://github.com/kaggle/docker-python
# For example, here's several helpful packages to load

import numpy as np # linear algebra
import pandas as pd # data processing, CSV file I/O (e.g. pd.read_csv)

# Input data files are available in the read-only "../input/" directory
# For example, running this (by clicking run or pressing Shift+Enter) will list all files under the input directory

import os
for dirname, _, filenames in os.walk('/kaggle/input'):
    for filename in filenames:
        print(os.path.join(dirname, filename))

# You can write up to 20GB to the current directory (/kaggle/working/) that gets preserved as output when you create a version using "Save & Run All"
# You can also write temporary files to /kaggle/temp/, but they won't be saved outside of the current session
```

示例 11.16b 展示了导入所有库的代码。

```python
# EXAMPLE 11.16B: THE KerasClassifier1.IPYNB PROGRAM (PART 2)

from keras.models import Sequential
from keras.layers import Dense
from keras.layers import Dropout
from keras.wrappers.scikit_learn import KerasClassifier
from sklearn.model_selection import StratifiedKFold
from sklearn.model_selection import cross_val_score
from sklearn.metrics import accuracy_score
from sklearn.preprocessing import StandardScaler

import numpy
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from pandas.plotting import scatter_matrix
```

示例 11.16c 定义了一个名为 `get_data()` 的函数和另一个名为 `create_model()` 的函数。`get_data()` 函数将加载糖尿病 CSV 数据，绘制直方图，并绘制散点图。`create_model()` 函数将使用 KerasClassifier 创建一个用于分类的深度学习模型。

```python
# EXAMPLE 11.16C: THE KerasClassifier1.IPYNB PROGRAM (PART 3)

# Get the data
def get_data():
    # load pima indians dataset
    dataset=pd.read_csv("/kaggle/input/pima-indians-diabetes-database/diabetes.csv", delimiter=",")
    print(dataset.shape )
    print(dataset.head())

    # Plotting Histogram
    dataset.hist(figsize=(10,8))
    plt.show()

    # Plotting Scatterplot Matrix
    plt.rcParams['figure.figsize'] = [20, 20]
    scatter_matrix(dataset)
    plt.show()

    X = dataset.drop(['Outcome'],axis=1).values
    y = dataset['Outcome'].values

    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3)
    sc = StandardScaler()
    X_train = sc.fit_transform(X_train)
    X_test = sc.transform(X_test)
    return X_train, X_test, y_train, y_test

# Function to create model, required for KerasClassifier
def create_model():
    # create model
    model = Sequential()
    model.add(Dense(12, input_dim=8, activation='relu'))
    model.add(Dropout(rate = 0.1))
    model.add(Dense(8, activation='relu'))
    model.add(Dropout(rate = 0.1))
    model.add(Dense(1, activation='sigmoid'))
    # Compile model
    model.compile(loss='binary_crossentropy', optimizer='adam', metrics=['accuracy'])
    return model
```

示例 11.16d 调用了 `get_data()` 函数，该函数加载糖尿病 CSV 数据，绘制直方图，并绘制散点图。它还使用 KerasClassifier 基于 `create_model()` 函数创建了一个模型。

```python
# get data
X_train, X_test, y_train, y_test = get_data()
# create model
model = KerasClassifier(build_fn=create_model, epochs=150, batch_size=10, verbose=0)
```

以下显示了糖尿病数据集信息的文本输出，显示它有 768 个样本和九列特征。“Outcome”列表示是否患有糖尿病。它还显示了数据的前五行。

(768, 9)

| | Pregnancies | Glucose | BloodPressure | SkinThickness | Insulin | BMI | DiabetesPedigreeFunction | Age | Outcome |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 6 | 148 | 72 | 35 | 0 | 33.6 | 0.627 | 50 | 1 |
| 1 | 1 | 85 | 66 | 29 | 0 | 26.6 | 0.351 | 31 | 0 |
| 2 | 8 | 183 | 64 | 0 | 0 | 23.3 | 0.672 | 32 | 1 |
| 3 | 1 | 89 | 66 | 23 | 94 | 28.1 | 0.167 | 21 | 0 |
| 4 | 0 | 137 | 40 | 35 | 168 | 43.1 | 2.288 | 33 | 1 |

图11.24展示了皮马印第安人糖尿病数据集九个特征的散点图，从中可以看出不同特征之间的相关性。

![](img/0af3630b4fb74ae50fd5239700832216_625_0.png)

示例11.16e对KerasClassifier模型进行了交叉验证。

```
seed = 7
numpy.random.seed(seed)
# evaluate using 10-fold cross validation
kfold = StratifiedKFold(n_splits=10, shuffle=True, random_state=seed)
results = cross_val_score(model, X_train, y_train, cv=kfold)
print("Mean: ", results.mean())
print("Variance: ", results.var())
```

以下是输出结果，显示准确率为75%，方差为0.002：

```
Mean:  0.7578965842723846
Variance:  0.0024074942801846433
```

示例11.16f展示了使用训练数据构建KerasClassifier模型的代码，并对测试数据进行预测。

```
EXAMPLE 11.16F:  THE KerasClassifier1.IPYNB PROGRAM (PART 6)

model.fit(X_train, y_train)
prediction = model.predict(X_test)
print(accuracy_score(y_test, prediction))
```

输出显示其准确率约为76%。

```
0.7575757575757576
```

练习 11.16

从网页浏览器登录你的Kaggle账户，按照前面的步骤构建你自己的IPython notebook代码，运行代码，并对结果进行评论。

## 11.7.2 KerasRegressor

示例11.17展示了一个简单的例子，说明如何使用KerasRegressor对物理锻炼Linnerud数据集数据进行回归分析。Linnerud数据集包含20个物理锻炼数据样本，有三个特征（引体向上、仰卧起坐、跳跃）和三个目标变量（体重、腰围、脉搏）。Linnerud数据集通常适用于多输出回归。
在这个例子中，首先构建一个简单的基线深度学习模型，然后使用KerasRegressor基于该基线模型创建一个估计器。

```
EXAMPLE 11.17:  THE KerasRegressor1.PY PROGRAM

# Example 11.17
from sklearn import datasets, linear_model
from sklearn.model_selection import cross_val_score, KFold
from keras.models import Sequential
#from sklearn.metrics import accuracy_score
from keras.layers import Dense
from keras.wrappers.scikit_learn import KerasRegressor
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline
```

```
import numpy as np

linnerud = datasets.load_linnerud()
print(linnerud.DESCR)
print(linnerud.data.shape)
print(linnerud.feature_names)
print(linnerud.target_names)
print(linnerud.target)

# Use only one feature
#linnerud_X = linnerud.data[:, np.newaxis, 0]
X = linnerud.data
# Choose one target 0: 'Weight', 1: 'Waist', 2:'Pulse'
#y = linnerud.target[:,1]
y = linnerud.target

# Split the data into training/testing sets
X_train = X[:-10]
X_test = X[-10:]
# Split the targets into training/testing sets
y_train = y[:-10]
y_test = y[-10:]

def baseline_model():
    model = Sequential()
    model.add(Dense(10, input_dim=3, activation='relu'))
    model.add(Dense(3))
    model.compile(loss='mean_squared_error', optimizer='adam')
    return model

seed = 1
estimator = KerasRegressor(build_fn=baseline_model, nb_epoch=100,
                           batch_size=100, verbose=False)
kfold = KFold(n_splits=10, random_state=seed, shuffle=True)
results = cross_val_score(estimator, X, y, cv=kfold)
print("Results: %.2f (%.2f) MSE" % (results.mean(), results.std()))

estimator.fit(X, y)
prediction = estimator.predict(X)

import numpy as np
train_error =  np.abs(y - prediction)
print("Mean Prediction Error: ", np.mean(train_error))
```

以下是控制台输出，显示了Linnerud数据集的详细信息、回归器的均值和标准差以及平均预测误差。由于这里只使用了一个简单的模型，误差相当大。

```
Using TensorFlow backend.
.. _linnerrud_dataset:

Linnerrud dataset
-----------------

**Data Set Characteristics:**

    :Number of Instances: 20
    :Number of Attributes: 3
    :Missing Attribute Values: None

The Linnerud dataset is a multi-output regression dataset. It consists of three
exercise (data) and three physiological (target) variables collected from
twenty middle-aged men in a fitness club:

- *physiological* - CSV containing 20 observations on 3 physiological variables:
  Weight, Waist and Pulse.
- *exercise* - CSV containing 20 observations on 3 exercise variables:
  Chins, Situps and Jumps.

.. topic:: References

    * Tenenhaus, M. (1998). La regression PLS: theorie et pratique. Paris: Editions Technic.

(20, 3)
['Chins', 'Situps', 'Jumps']
['Weight', 'Waist', 'Pulse']
[[191.  36.  50.]
 [189.  37.  52.]
 [193.  38.  58.]
 [162.  35.  62.]
 [189.  35.  46.]
 [182.  36.  56.]
 [211.  38.  56.]
 [167.  34.  60.]
 [176.  31.  74.]
 [154.  33.  56.]
 [169.  34.  50.]
 [166.  33.  52.]
 [154.  34.  64.]
 [247.  46.  50.]
 [193.  36.  46.]
 [202.  37.  62.]
 [176.  37.  54.]
 [157.  32.  52.]
 [156.  33.  54.]
 [138.  33.  68.]]

Warning (from warnings module):
  File "C:\Program Files\Python36\lib\site-packages\sklearn\model_selection\_split.py", line 297
    FutureWarning
FutureWarning: Setting a random_state has no effect since shuffle is
False. This will raise an error in 0.24. You should leave random_state
to its default (None), or set shuffle=True.
Results: -19721.18 (8690.13) MSE
Mean Prediction Error:  128.35342439015707
```

示例11.18展示了前一个示例的改进版本，它使用了更大的深度学习模型；它还使用了Scikit-Learn的`Pipeline`来执行回归。`Pipeline`通常用于将多个估计器组合成一个，并自动化机器学习流程。

## 示例 11.18：KerasRegressor2.PY 程序

```
# Example 11.18
from sklearn import datasets, linear_model
from sklearn.model_selection import cross_val_score, KFold
from keras.models import Sequential
#from sklearn.metrics import accuracy_score
from keras.layers import Dense
from keras.wrappers.scikit_learn import KerasRegressor
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline

import numpy as np
import matplotlib.cm as cm

linnerud = datasets.load_linnerud()
#print(linnerud.DESCR)
#print(linnerud.data.shape)
#print(linnerud.feature_names)
#print(linnerud.target_names)
#print(linnerud.target)

# Use only one feature
#linnerud_X = linnerud.data[:, np.newaxis, 0]
X = linnerud.data
# Choose one target 0: 'Weight', 1: 'Waist', 2:'Pulse'
#y = linnerud.target[:,1]
y = linnerud.target

# Split the data into training/testing sets
X_train = X[:-10]
X_test = X[-10:]
```

```
# Split the targets into training/testing sets
y_train = y[:-10]
y_test = y[-10:]

# define the model
def larger_model():
    # create model
    model = Sequential()
    model.add(Dense(20, input_dim=3, activation='relu'))
    model.add(Dense(10, activation='relu'))
    model.add(Dense(6, activation='relu'))
    model.add(Dense(3))
    # Compile model
    model.compile(loss='mean_squared_error', optimizer='adam')
    return model

seed = 1
np.random.seed(seed)
estimators = []
estimators.append(('standardize', StandardScaler()))
estimators.append(('mlp', KerasRegressor(build_fn=larger_model,
    epochs=50, batch_size=5, verbose=0)))
pipeline = Pipeline(estimators)
kfold = KFold(n_splits=10, random_state=seed, shuffle=True)
results = cross_val_score(pipeline, X, y, cv=kfold, n_jobs=1)
print("Larger: %.2f (%.2f) MSE" % (results.mean(), results.std()))

pipeline.fit(X, y)
prediction = pipeline.predict(X)

import numpy as np
train_error = np.abs(y - prediction)
print("Mean Prediction Error: ", np.mean(train_error))
#print(np.min(train_error))
#print(np.max(train_error))
#print(np.std(train_error))

import matplotlib.pyplot as plt
plt.figure()
plt.subplot(2,1,1)

ys = [i for i in range(3)]
colors = cm.rainbow(np.linspace(0, 1, len(ys)))
for i, c in zip(ys, colors):
    plt.scatter(y[:,i], prediction[:,i], color=c)

#plt.scatter(y,prediction)
plt.title('Prediction')
```

```
plt.subplot(2,1,2)
plt.scatter(y,train_error)
plt.title('Error')
plt.show()
```

以下是控制台输出，显示预测误差有所降低：

```
Larger: -10523.43 (2416.25) MSE
Mean Prediction Error: 80.99469582041105
```

图11.25展示了输出图。上方显示预测结果；横轴是真实数据，纵轴是预测数据。通过使用随机森林回归，如你所见，不同的目标输出有不同的表现。下方是回归误差。结果显示“腰围”数据给出了最好的回归结果，预测数据与真实数据接近一条直线，且误差较小。但由于数据集较小，整体误差仍然较大。

![](img/0af3630b4fb74ae50fd5239700832216_631_0.png)

**图11.25：** 随机森林回归的预测（上）和误差（下）。

## 练习 11.17

修改前面的代码，尝试不同的Scikit-Learn数据集，参见以下链接，运行代码，并对结果进行评论：

```
https://scikit-learn.org/stable/datasets/toy_dataset.html
https://scikit-learn.org/stable/datasets/real_world.html
```

## 11.8 SQL 与 NoSQL 数据库

SQL 还是 NoSQL，这是一个问题！
当你拥有大量数据时，通常最好将其保存到数据库中。传统上，这是通过使用关系型数据库来完成的，数据以表格形式保存，且表之间存在关联。你可以使用结构化英语查询语言（SEQUEL）来操作传统的关系型数据库，该语言现在通常被称为结构化查询语言（SQL）。关系型数据库也称为 SQL 数据库。
以下是流行的 SQL 数据库：

- MySQL
  https://www.mysql.com/
- PostgreSQL
  https://www.postgresql.org/
- Oracle
  https://www.oracle.com/uk/database/
- Microsoft SQL Server
  https://www.microsoft.com/en-us/sql-server

NoSQL 是一种相对较新的数据库类型。与 SQL 不同，NoSQL 是非关系型的，可以处理更复杂的结构。使用 NoSQL，你可以创建文档而无需预先定义其结构，允许每个文档拥有其独特的结构，语法可以因数据库而异，并且可以随时添加字段。
SQL 是垂直扩展的，这意味着你可以通过增加服务器的 CPU、RAM 和硬盘空间来增加负载。NoSQL 是水平扩展的，这意味着你可以通过扩展数据库集群（例如添加更多服务器）来处理更多流量。这被称为*分片*。这可能更强大，使得 NoSQL 数据库成为大型或不断变化的数据集的首选。
表 11.1 展示了 SQL 和 NoSQL 的快速比较。

### 表 11.1：SQL 与 NoSQL 对比

| SQL | NOSQL |
|---|---|
| 关系型 | 非关系型 |
| 使用 SQL 语言并具有预定义的模式 | 具有用于非结构化数据的动态模式 |
| 垂直扩展 | 水平扩展 |
| 基于表 | 基于文档、键值、图形或宽列存储 |
| 更适合多行事务 | 更适合非结构化数据，如文档或 JSON |

图 11.26 展示了 SQL 和 NoSQL 之间的数据差异。

![](img/0af3630b4fb74ae50fd5239700832216_633_0.png)

以下是流行的 NoSQL 数据库：

- MongoDB
  https://www.mongodb.com/
- Apache Cassandra
  https://cassandra.apache.org/
- Google Cloud BigTable
  https://cloud.google.com/bigtable/
- XPlenty
  https://www.xplenty.com/

接下来，让我们看一些 Python 数据库示例。
SQLite3 是一个 Python 集成模块，用于创建和管理小型、轻量级的 SQL 数据库，这些数据库可以轻松地在你的本地计算机上运行。有关更多详细信息，请参阅以下 SQLite3 链接：
https://docs.python.org/3/library/sqlite3.html
示例 11.19 展示了一个简单的 SQLite3 示例，演示了如何创建并连接到一个数据库文件（本例中称为 test.db），如何创建一个名为 COURSE 的表，如何向表中插入一条记录，以及如何搜索表并显示结果。

```
示例 11.19：SQLite3 DEMO.PY 程序

# 示例 11.19 SQLite3
import sqlite3
# 创建并连接到 SQLite3 数据库
conn = sqlite3.connect('test.db')
print ("Opened database successfully")

# 创建表 ==========================================
conn.execute('''CREATE TABLE IF NOT EXISTS COURSE
            (ID INT PRIMARY KEY     NOT NULL,
            NAME            TEXT    NOT NULL,
            STUDENT_NO      INT     NOT NULL,
            ADDRESS         CHAR(50),
            MARK            REAL);''')
print ("Table created successfully")

# 插入记录 =======================================
conn.execute("INSERT INTO COURSE (ID,NAME,STUDENT_NO,ADDRESS,MARK) \n        VALUES (1, 'Billy', 202119, '103 Borough Road, London', 75.00
)");

#conn.commit()
print ("Records created successfully")

# 搜索表 =======================================
cursor = conn.execute("SELECT id, name, address, mark from COURSE")
for row in cursor:
    print ("ID = ", row[0])
    print ("NAME = ", row[1])
    print ("ADDRESS = ", row[2])
    print ("MARK = ", row[3], "\n")

print ("Operation done successfully")
conn.close()
```

以下是该示例的控制台输出：

```
Opened database successfully
Table created successfully
Records created successfully
ID = 1
NAME = Billy
ADDRESS = 103 Borough Road, London
MARK = 75.0

Operation done successfully
```

### 练习 11.18

修改前面的代码，向数据库中添加电子邮件和性别信息，运行代码，并对结果进行评论。

MongoDB Atlas 是一个基于 Amazon AWS、Microsoft Azure 和 Google Cloud Platform (GCP) 的云原生 NoSQL 数据库平台。从其网站（如图 11.27 所示），你可以创建一个账户或使用你的 Google 账户登录。

![](img/0af3630b4fb74ae50fd5239700832216_635_0.png)

**图 11.27：** MongoDB Atlas 数据库网站。
（来源：https://cloud.mongodb.com/）

创建账户或登录后，你可以在 MongoDB 云网站上命名你的组织、创建你的项目并选择首选语言。

创建项目后，你可以在 MongoDB 云网站上选择集群；由于是免费的，这里选择了共享集群，如图 11.28 所示。对于你选择的集群，你还需要选择提供商（如 AWS、Azure 或 GCP）以及区域（如欧洲、北美、亚洲或澳大利亚）。

![](img/0af3630b4fb74ae50fd5239700832216_636_0.png)

**图 11.28：** 在 MongoDB 云网站上选择共享集群。

新集群现在将被创建，这需要几分钟时间。新集群创建完成后，点击“连接”按钮以设置连接，如图 11.29 所示。

![](img/0af3630b4fb74ae50fd5239700832216_636_1.png)

**图 11.29：** 在 MongoDB 云网站上创建集群。

对于连接，你需要向集群添加一个连接 IP 地址并创建一个数据库用户。
然后你需要选择一种连接方法；为此，你选择“连接你的应用程序”方法，如图 11.30（上）所示。然后你需要选择编程语言及其版本，并生成相应的代码，如图 11.30（下）所示。

![](img/0af3630b4fb74ae50fd5239700832216_637_0.png)

**图 11.30：** 在 MongoDB 云网站上选择连接方法（上），选择编程语言及其版本，并生成相应的代码（下）。

现在你已准备好使用 Python 连接到你的 MongoDB 云数据库。
示例 11.20 展示了一个简单的 MongoDB 示例代码，演示了如何连接到云中的 MongoDB 数据库集群，如何创建一个名为 `test` 的数据库，如何向 `test` 数据库中插入记录（称为 `posts`），以及如何搜索数据库。在本例中，帖子采用 JavaScript 对象表示法（JSON）格式，这在 Web 应用程序中很流行。
你需要为该示例安装两个库。

```
pip install pymongo
pip install dnspython
```

另外，请记住将 `MongoClient("...")` 内部的内容替换为你自己生成的代码，并将 `<username>` 和 `<password>` 替换为你自己的 MongoDB 数据库用户名和密码。

### 示例 11.20：MongoDB TEST.PY 程序

```
# 示例 11.20
# pip install pymongo
# pip install dnspython
import pymongo
from pymongo import MongoClient

# 将 MongoClient("...") 内部的内容替换为你自己的
# 生成的代码
# 将 <username> 和 <password> 替换为你自己的用户名和
# 密码
cluster = MongoClient("mongodb+srv://<username>:<password>@cluster0.6alke.mongodb.net/myFirstDatabase?retryWrites=true&w=majority")
db = cluster.test
collection = db['test']

post1 = {"_id": 0, "name": "Tom", "mark": 54}
post2 = {"_id": 1, "name": "John", "mark": 78}
#collection.insert_one(post1)
collection.insert_many([post1,post2])

#results = collection.find()
results = collection.find({"name":"John"})
for result in results:
    print(result)
```

以下是控制台输出，显示了搜索结果：

```
{'_id': 1, 'name': 'John', 'mark': 78}
```

从你的MongoDB云网站，点击Collections标签页。你可以看到相应的变化：一个`test`数据库将被创建，并且两条帖子将被插入，如图11.31所示。

![](img/0af3630b4fb74ae50fd5239700832216_639_0.png)

**图11.31：** MongoDB云网站上的相应变化。

## 练习11.19

修改前面的代码，向MongoDB添加更多记录，运行代码，并对结果进行评论。

示例11.21展示了如何使用GridFS库将图像文件保存到MongoDB。同时，请记住将`MongoClient("...")`中的内容替换为你自己生成的代码，并将`<username>`和`<password>`替换为你自己的MongoDB数据库用户名和密码。

## 示例11.21：MongoDB TEST2.PY程序

```python
# Example 11.21
# pip install pymongo
# pip install dnspython
import pymongo
from pymongo import MongoClient

# Replace the content inside MongoClient("...") with your own generated code
# Replace <username> and <password> with your own username and password
cluster = MongoClient("mongodb+srv://<username>:<password>@cluster0.6alke.mongodb.net/myFirstDatabase?retryWrites=true&w=majority")
db = cluster.test
collection = db['test']

# Save image to MongoDB
import gridfs

# Create an object of GridFs for the above database.
fs = gridfs.GridFS(db)

# Define an image object with the location.
file = "child.jpg"

# Open the image in read-only format.
with open(file, 'rb') as f:
    contents = f.read()

# Now store/put the image via GridFs object.
fs.put(contents, filename="file")
```

图11.32显示了在MongoDB云网站上已创建的相应图像文件。

![](img/0af3630b4fb74ae50fd5239700832216_640_0.png)

**图11.32：** 在MongoDB云网站上已创建的相应图像文件。

## 练习11.20

修改前面的代码，向MongoDB添加更多图像文件，运行代码，并对结果进行评论。

以下是一些相关的教程：

```
https://www.mongodb.com/blog/post/getting-started-with-python-and-mongodb
https://pymongo.readthedocs.io/en/stable/tutorial.html
https://www.w3schools.com/python/python_mongodb_getstarted.asp
https://realpython.com/introduction-to-mongodb-and-python/
```

## 11.9 不可变数据库

传统数据库不是不可变的，这意味着它们不记录变更。因此，当某些东西被更改或被入侵时，你不知道什么被更改了或何时被更改的。换句话说，无法知道你的数据库是否已被破坏。这对于许多应用程序来说是不可取的，例如银行交易、供应链记录、艺术品和古董记录等。

为了解决这个问题，引入了不可变数据库。在不可变数据库中，任何内容都不会被删除或更改而不留记录。所有数据库操作都记录在基于区块链的账本中，并带有加密验证。使用不可变数据库，你可以跟踪数据库中敏感数据的变化，然后将这些变化不可磨灭地记录在防篡改的不可变数据库中。这使你能够保留所有操作的不可磨灭的历史记录。

不可变数据库是集中式数据库系统，其信息存储方式使其完整性可以通过加密验证。每次数据更改都会被跟踪，并维护完整的更改历史，以便可以随时间验证“数据库的完整性”。这就是为什么我们称它们为*不可变*，因为数据存储中执行的所有更改的历史记录都被维护，以便在发生意外或恶意修改时，可以检测、报告，并且在许多情况下甚至可以恢复。

### 11.9.1 Immudb

Immudb是一个轻量级、高速的不可变数据库，适用于系统和应用程序。它是一个在Apache v2.0许可下的开源数据库，并声称是最快的不可变数据库。

Immudb是不可变的，这意味着你只能添加记录，但永远不能更改或删除记录。存储在Immudb中的数据是加密和可验证的，就像区块链一样，但没有其复杂性。Immudb简单易用，支持node.js、Java、Python、Golang、.NET等多种编程语言。你可以在Linux、Windows和macOS上运行Immudb，也可以在Kubernetes和Docker上运行。

更多详情，请查看以下Immudb GitHub和官方网站：

```
https://github.com/codenotary/immudb
https://www.codenotary.com/technologies/immudb/
https://docs.immudb.io/master/
```

Immudb还有一个令人印象深刻的在线游乐场，你可以无需安装和配置的麻烦即可使用，详情请参见以下链接。

```
https://play.codenotary.com/
```

以下是登录和开始使用Immudb数据库的Linux命令：

```
Bash-5.1#immuclient login immudb
Password: immudb
Bash-5.1#immuclient
immuclient>set balance 9000
immuclient>get balance
immuclient>history balance
immuclient>safeset balance
```

以下是在Immudb数据库中保存键值对并检索它的简单Python代码：

```python
from immudb.client import ImmudbClient
ic = ImmudbClient("localhost:3322")
ic.login(username = "immudb", password = "immudb")
key = "Hello".encode('utf8')
value = "Immutable world".encode('utf8')
ic.set(key, value)
readback = ic.get(key)
saved_value = readback.value.decode('utf8')
key = key.decode('utf8')
print(key, saved_value)
print("The transaction number was ", readback.tx)
```

### 11.9.2 Amazon Quantum Ledger Database

亚马逊也提供了自己的不可变数据库，称为Amazon Quantum Ledger Database (QLDB)，这是一个完全托管的账本数据库，提供由中央可信机构拥有的透明、不可变且可加密验证的事务日志。使用Amazon QLDB，你可以跟踪每个应用程序数据的变化，并维护随时间变化的完整且可验证的更改历史。

有关QLDB的更多详情，请访问以下内容：

```
https://aws.amazon.com/qldb/
```

## 11.10 总结

本章涵盖了数据分析的主题。最常用的数据分析技术是回归，它研究因变量集和自变量集之间的关系。传统的回归技术包括线性回归、逻辑回归、多项式回归等。现代方法使用机器学习进行回归，例如支持向量回归、最近邻回归、高斯过程回归（GPR）和随机森林回归。你也可以使用偏最小二乘回归和主成分回归来分析光谱数据。

对于时间序列数据，你可以使用深度学习循环神经网络模型来预测未来数据。你也可以使用基于LOESS的季节性趋势分解（STL）将时间序列数据分解为趋势、季节性和残差。

预测性维护分析是分析数据并预测设备的剩余使用寿命（RUL）。

异常检测是检测数据集中的异常数据。它在银行、医疗保健和许多其他业务中被广泛用作欺诈检测。

KerasClassifier和KerasRegressor是Keras中用于深度学习模型的便捷包装类，用于在Scikit-Learn库中训练分类或回归估计器。

NoSQL是一种相对较新的数据库类型，不同于传统的SQL数据库。NoSQL是非关系型的，在处理复杂、非结构化数据方面更强大。

使用不可变数据库，你可以跟踪数据库中的变化，并保留所有操作的不可磨灭的历史记录。

## 11.11 章节复习题

- Q11.1. 什么是数据分析？在你的生活和工作中举几个例子。
- Q11.2. 什么是回归？什么是多元线性回归？
- Q11.3. 什么是支持向量回归（SVR）？解释线性SVR、多项式SVR和RBF SVR之间的区别。
- Q11.4. 回归和分类有什么区别？
- Q11.5. 什么是时间序列数据？举几个例子。
- Q11.6. 什么是预测性维护分析？
- Q11.7. 什么是剩余使用寿命？
- Q11.8. 什么是异常检测？
- Q11.9. 什么是欺诈检测？
- Q11.10. 什么是KerasClassifier？
- Q11.11. 什么是KerasRegressor？
- Q11.12. 什么是SQL数据库？
- Q11.13. 什么是NoSQL数据库？
- Q11.14. 什么是不可变数据库？

## 第12章

## 高级人工智能计算

> “人工智能既非善也非恶。它是一种工具。它是我们可以使用的一种技术。”
—奥伦·埃齐奥尼（美国计算机科学家）

## 章节大纲

- 12.1 引言
- 12.2 基于图形处理单元的人工智能
- 12.3 基于张量处理单元的人工智能
- 12.4 基于智能处理单元的人工智能
- 12.5 基于云计算的人工智能
- 12.6 基于Web的人工智能
- 12.7 代码打包
- 12.8 基于边缘计算的人工智能（树莓派、谷歌TPU套件）
- 12.9 创建移动人工智能应用
- 12.10 量子人工智能
- 12.11 总结
- 12.12 章节复习题

## 12.1 引言

人工智能算法通常计算密集且资源消耗大；因此，它们通常运行在图形处理单元（GPU）和张量处理单元（TPU）上。GPU和TPU硬件通常价格昂贵；因此，通过Google Colab和Kaggle等在线平台利用GPU和TPU功能非常流行。

除了在本地计算机、笔记本电脑或台式机上运行人工智能算法外，人工智能算法也越来越多地在远程服务器上运行；这被称为*云计算*，或云人工智能。当它们在嵌入式设备（如树莓派、微控制器或您的手机）上运行时，这被称为*边缘计算*，或边缘人工智能。

由于物联网（IoT）的快速发展，云人工智能和边缘人工智能正受到越来越多的关注。

在本章中，我们将首先介绍基于GPU和TPU的人工智能，然后介绍云人工智能；我们还将展示如何开发基于Web的人工智能应用。我们还将涵盖使用Kubernetes（K8s）和Docker打包您的AI代码、理解边缘人工智能、开发移动人工智能应用，最后了解量子人工智能。

## 12.2 基于图形处理单元的人工智能

GPU是一种电子图形加速卡，这个术语由Nvidia推广。与设计用于执行通用计算和顺序计算任务的CPU不同，GPU设计用于并行处理大块数据。图12.1展示了CPU和GPU架构之间的关键区别，其中GPU拥有大量的算术逻辑单元（ALU）。GPU最初是为游戏设计的，用于快速处理图像，现在由于其大规模并行数据处理能力，正越来越多地用于人工智能。可以说，GPU点燃了全球范围内的人工智能热潮，并已成为现代超级计算基础设施的关键组成部分。

![](img/0af3630b4fb74ae50fd5239700832216_647_0.png)

以下展示了Nvidia网站上其最新的GeForce RTX 3080 GPU。

```
https://www.nvidia.com/en-gb/geforce/graphics-cards/30-series/rtx-3080/
```

图12.2展示了用于选择AI计算服务器和GPU的Dive to Deep Learning (D2L)网站。从图表中可以看出，性价比最高的是Nvidia GTX 9XX系列，其次是GTX 10XX系列、RTX 20XX系列。Titan系列性能最佳，但也是最昂贵的选择。

![](img/0af3630b4fb74ae50fd5239700832216_648_0.png)

**图12.2：** 用于服务器和GPU选择的D2L网站
（来源：https://d2l.ai/chapter_appendix-tools-for-deep-learning/selecting-servers-gpus.html）

根据以下文章，每美元GPU性能最佳的是最新的Nvidia GeForce RTX 3080（10GB）：

```
https://timdettmers.com/2020/09/07/which-gpu-for-deep-learning/
```

要在本地计算机上使用GPU，您需要遵循以下步骤：

1. 下载并安装Nvidia GPU驱动程序。
   https://www.nvidia.com/Download/index.aspx
2. 下载并安装Nvidia CUDA工具包。
   https://developer.nvidia.com/cuda-toolkit
3. 下载并安装GPU并安装cuDNN库。
   https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html
4. 安装TensorFlow-GPU库。
   https://www.tensorflow.org/install/gpu

安装后，您可以运行示例12.1中显示的代码来测试GPU是否适用于TensorFlow、Keras或PyTorch。示例12.1展示了一个简单的GPU测试示例。

```
# 示例 12.1 GPUTest.py
# 使用GPU检查TensorFlow
from tensorflow.python.client import device_lib
print(device_lib.list_local_devices())

# 使用GPU检查Keras
from keras import backend as K
print(K. _get_available_gpus())

#使用GPU检查PyTorch
import torch
print(torch.cuda.is_available())
print(torch.cuda.get_device_name())
```

从Web浏览器登录您的Google Colab账户或Kaggle账户，运行上述代码，并评论结果。

有关GPU用于AI计算的更多详情，请参阅以下内容：
https://developer.nvidia.com/deep-learning
https://www.quora.com/What-is-currently-the-best-GPU-for-deep-learning
https://lambdalabs.com/blog/choosing-a-gpu-for-deep-learning/
https://www.tomshardware.com/uk/reviews/gpu-buying-guide,5844.html

以下展示了使用TensorFlow与GPU的Google Colab Notebook示例。
https://colab.research.google.com/notebooks/gpu.ipynb

示例12.2展示了一个简单的GPU测试示例，它不仅显示了您计算机上的GPU是什么，还显示了在GPU和CPU上运行简单的MNIST数据分类代码所需的时间。

```
# 示例 12.2 GPUTest2.ipynb
#import tensorflow and print the version
import tensorflow as tf
print(tf.__version__)

#Display GPU info
device_name = tf.test.gpu_device_name()
if device_name != '/device:GPU:0':
    raise SystemError('GPU device not found')
print('Found GPU at: {}'.format(device_name))

import time
def current_milli_time():
    return round(time.time() * 1000)

#Test MNIST data on GPU
t0 = current_milli_time()
mnist=tf.keras.datasets.mnist
(x_train, y_train), (x_test, y_test) = mnist.load_data()
x_train, x_test = x_train / 255.0, x_test/255.0
with tf.device('/GPU:0'):
    model=tf.keras.models.Sequential([
        tf.keras.layers.Flatten(input_shape=(28,28)),
        tf.keras.layers.Dense(512, activation=tf.nn.relu),
        tf.keras.layers.Dropout(0.2),
        tf.keras.layers.Dense(10, activation=tf.nn.softmax)
    ])
    model.compile(optimizer='adam',
                  loss='sparse_categorical_crossentropy')
    #           metices=['accuracy'])
    model.fit(x_train, y_train, epochs=5)
    model.evaluate(x_test, y_test)
    dt = current_milli_time() - t0
    print("time: ",dt)

    #Test MNIST data on CPU
    t0 = current_milli_time()
    with tf.device('/CPU:0'):
        model=tf.keras.models.Sequential([
            tf.keras.layers.Flatten(input_shape=(28,28)),
            tf.keras.layers.Dense(512, activation=tf.nn.relu),
            tf.keras.layers.Dropout(0.2),
            tf.keras.layers.Dense(10, activation=tf.nn.softmax)
        ])
        model.compile(optimizer='adam',
                      loss='sparse_categorical_crossentropy')
        model.fit(x_train, y_train, epochs=5)
        model.evaluate(x_test, y_test)
        dt = current_milli_time() - t0
        print("time: ",dt)

from tensorflow.python.client import device_lib
device_lib.list_local_devices()
```

练习 12.2
从Web浏览器登录您的Google Colab账户或Kaggle账户，运行上述代码，并评论结果。

## 12.3 基于张量处理单元的人工智能

TPU是谷歌开发的一种新型硬件，专为AI计算而设计。它专门为张量运算而设计。在AI计算中，张量是一个多维对象，描述了与向量空间相关的代数对象集合之间的多线性关系。图12.3展示了标量、向量、矩阵和张量之间的区别。

![](img/0af3630b4fb74ae50fd5239700832216_651_0.png)

图12.4展示了TPU架构的Google Cloud网站。

![](img/0af3630b4fb74ae50fd5239700832216_651_1.png)

以下展示了在Colab中使用TPU的Google Colab Notebook示例。它使用一个花卉分类示例来展示如何在Google Colab中使用TPU进行模型训练以及执行分类。

https://colab.research.google.com/notebooks/tpu.ipynb

示例12.3展示了一个简单的TPU测试示例，它首先初始化TPU，显示TPU信息，然后在TPU和CPU上执行简单的矩阵计算。您需要将此代码上传到您的Google Colab以运行它。

```
# 示例 12.3 TPU Test
#import tensorflow and print the version
import tensorflow as tf
print(tf.__version__)

#Display TPU info
resolver = tf.distribute.cluster_resolver.TPUClusterResolver(tpu='')
tf.config.experimental_connect_to_cluster(resolver)
# This is the TPU initialization code that has to be at the beginning.
tf.tpu.experimental.initialize_tpu_system(resolver)
print("All devices: ", tf.config.list_logical_devices('TPU'))

import time
def current_milli_time():
    return round(time.time() * 1000)

#Test Matrix calculation on TPU
t0 = current_milli_time()
a = tf.constant([[1.0, 2.0, 3.0], [4.0, 5.0, 6.0]])
b = tf.constant([[1.0, 2.0], [3.0, 4.0], [5.0, 6.0]])
with tf.device('/TPU:0'):
    c = tf.matmul(a, b)
print("c device: ", c.device)
print(c)
dt = current_milli_time() - t0
print("TPU time: ",dt)

#Test calculation on CPU
t0 = current_milli_time()
a = tf.constant([[1.0, 2.0, 3.0], [4.0, 5.0, 6.0]])
b = tf.constant([[1.0, 2.0], [3.0, 4.0], [5.0, 6.0]])
with tf.device('/CPU:0'):
    c = tf.matmul(a, b)
print("c device: ", c.device)
print(c)
```

## 练习 12.3

从网页浏览器登录你的 Google Colab 账户，运行之前的代码，并对结果进行评论。

有关 TPU 的更多信息，请查看以下内容：
https://www.kdnuggets.com/2019/03/train-keras-model-20x-faster-tpu-free.html

以下是 CPU、GPU 和 TPU 的快速比较：

性能

- CPU 每个周期可以处理数十个操作。
- GPU 每个周期可以处理数万个操作。
- TPU 每个周期最多可以处理 128,000 个操作。

用途

- CPU 是为解决通用计算问题而设计的处理器。其缓存和内存也针对通用编程问题进行了优化。
- GPU 是为加速图形渲染而设计的处理器。它也已被用于机器学习模型的训练和推理。
- TPU 是为加速使用 TensorFlow 开发的深度学习任务而设计的处理器。它不适用于通用编程。

AI 计算

- CPU 在 RNN 上实现了最高的每秒浮点运算次数（FLOPS）利用率，并且由于其大内存容量，支持最大的模型。
- GPU 针对需要大量并行数据的深度学习模型训练进行了优化，这得益于其并行计算能力。
- TPU 针对大批量处理和 CNN 进行了高度优化，具有最高的训练吞吐量。

制造商

- CPU：Intel、AMD、Qualcomm、NVIDIA、IBM、Samsung、Hewlett-Packard、VIA、Atmel 等众多厂商
- GPU：NVIDIA、AMD、Broadcom Limited、Imagination Technologies (PowerVR)
- TPU：Google

## 12.4 使用智能处理单元的 AI

如第 1 章所述，智能处理单元（IPU）是一种新型的人工智能计算基础设施，由总部位于英国布里斯托尔的 Graphcore 公司开发。IPU 展现出了优于传统 GPU 的性能，并且更具成本效益。它特别适用于自然语言处理和计算机视觉。

Graphcore 的入门级产品是 IPU-Machine: IPU-M2000。它采用强大的 Colossus MK2 IPU 构建，在纤薄的 1U 刀片中集成了 1 petaFLOP 的 AI 计算能力和高达 526GB 的交换内存。

**IPU-Machine: IPU-M2000** https://www.graphcore.ai/products/mk2/ipu-m2000-ipu-pod4

还有更先进的产品，例如 IPU-POD16，它基本上是预配置的四 petaFLOPS AI 系统，以及 IPU-POD64，这是一个 16 petaFLOPS AI 系统。详情请参见以下链接：

https://www.graphcore.ai/products/mk2/ipu-pod16
https://www.graphcore.ai/products/mk2/ipu-pod64

Graphcore 提供名为 Graphcloud 的基于云的 AI 计算服务，这是一个安全的、基于云的商业机器学习（ML）平台，运行在由 Cirrascale 与 Graphcore 合作托管的 Graphcore MK2 IPU-POD 系统上，可供全球客户使用。

**Graphcloud** https://www.graphcore.ai/graphcloud

Graphcore 还运营一个学术计划，旨在支持教授、研究人员、首席研究员和研究生使用 IPU 进行研究和发表成果，或将其用于课程或教学中。

- Graphcore 学术计划：
  https://www.graphcore.ai/academic
- Graphcore 资源：
  https://www.graphcore.ai/resources
- Graphcore 软件文档：
  https://docs.graphcore.ai/en/latest/

## 12.5 使用云计算的 AI

云计算是提供虚拟机（VM）（Linux 或 Windows）、数据库（SQL 和 NoSQL）、存储、应用程序和其他服务的在线计算平台，通常采用按需付费的定价模式。毫无疑问，云计算是未来趋势，越来越多的企业依赖于云计算。三大云计算提供商是 Amazon AWS、Microsoft Azure 和 Google GCP，其次是 IBM、Oracle、Baidu 等。

云计算通常根据以下三种标准模型提供其服务：

- 基础设施即服务（IaaS）
- 平台即服务（PaaS）
- 软件即服务（SaaS）

图 12.5 展示了本地部署、基础设施即服务（IaaS）、平台即服务（PaaS）和软件即服务（SaaS）之间的区别。本地部署是提供计算服务的传统方式，组织负责所有硬件和软件；这种方法可能成本高昂且难以扩展。通过云计算，组织可以根据其需求选择 IaaS、PaaS 或 SaaS。这可以更便宜、更灵活且更易于扩展。

![](img/0af3630b4fb74ae50fd5239700832216_655_0.png)

### 12.5.1 Amazon AWS

Amazon Web Services（Amazon AWS）是最大的云计算提供商。始于 2006 年，Amazon AWS 在全球 190 个国家提供超过 175 项服务。

以下展示了 Amazon AWS 的机器学习网站。
https://aws.amazon.com/machine-learning/

要使用 Amazon AWS，首先你需要创建一个免费的 AWS 账户；它可能会要求你提供银行信息，但第一年是免费的：
https://aws.amazon.com/free/

以下是我推荐的一系列任务，用于熟悉 Amazon AWS。
请记住在同一天内完成每项任务，并在完成后删除你创建的服务；否则，你可能会被收费。

1. **任务 1 使用 AWS Lambda 运行无服务器 Hello, World!。**
   https://aws.amazon.com/getting-started/hands-on/run-serverless-code/
2. **任务 2 存储和检索文件。**
   https://aws.amazon.com/getting-started/hands-on/backup-files-to-amazon-s3/
3. **任务 3 使用 AWS Systems Manager 在 EC2 实例上远程运行命令。**
   https://aws.amazon.com/getting-started/hands-on/remotely-run-commands-ec2-instance-systems-manager/
4. **任务 4 使用 Amazon DynamoDB 创建和查询 NoSQL 表。**
   https://aws.amazon.com/getting-started/hands-on/create-nosql-table/
5. **任务 5 使用 Amazon Rekognition 检测、分析和比较人脸。**
   https://aws.amazon.com/getting-started/hands-on/detect-analyze-compare-faces-rekognition/
6. **任务 6 使用 Amazon Transcribe 创建音频转录。**
   https://aws.amazon.com/getting-started/hands-on/create-audio-transcript-transcribe/
7. **任务 7 使用 Amazon Comprehend 分析文本情感。**
   https://aws.amazon.com/getting-started/hands-on/analyze-sentiment-comprehend/
8. **任务 8 使用 AWS Amplify 创建一个简单的 Web 应用程序。**
   https://aws.amazon.com/getting-started/hands-on/deploy-react-app-cicd-amplify/

请注意以下使用 Amazon Lightsail 的任务，该服务仅免费一个月：

**任务 9 使用 Amazon Lightsail 启动和配置 WordPress 实例。**
https://aws.amazon.com/getting-started/hands-on/launch-a-wordpress-website/?trk=gs_card

**任务 10 使用 Amazon Lightsail 启动 Linux 虚拟机。**
https://aws.amazon.com/getting-started/hands-on/launch-a-virtual-machine/

**任务 11 在 Amazon Lightsail 中启动 Windows 虚拟机。**
https://aws.amazon.com/getting-started/hands-on/launch-windows-vm/

此外，这里是 AWS 入门指南的 PDF 版本：
https://awsdocs.s3.amazonaws.com/gettingstarted/latest/awsgsg-intro.pdf

以下是来自 Simplilearn 和 Edureka! 的几个 YouTube 入门链接：
https://www.youtube.com/watch?v=r4YIdn2eTm4&list=PLeiEAq2VkUULlNtIFhEQHo8gacvme35rz
https://www.youtube.com/watch?time_continue=15&v=RY5FdAk7jp4&feature=emb_logo
https://www.youtube.com/watch?v=k1RI5locZE4

### 12.5.2 Microsoft Azure

Microsoft Azure 是一个云计算平台，于 2010 年 2 月推出。它是一个开放且灵活的云平台，有助于开发、数据存储、服务托管和服务管理。Microsoft Azure 拥有超过 50 个全球数据中心，目前 90% 的财富 500 强公司都依赖 Microsoft Azure。

以下展示了 Microsoft Azure 网站。
https://azure.microsoft.com/en-us/

要开始使用 Microsoft Azure，你也可以申请一个为期 12 个月的免费账户。以下是 Microsoft Azure 的机器学习网站，以及一个关于如何使用 Azure 机器学习创建无代码预测模型的分步教程。
https://azure.microsoft.com/en-gb/services/machine-learning/
https://docs.microsoft.com/en-us/learn/paths/create-no-code-predictive-models-azure-machine-learning/

以下是一些关于 Microsoft Azure 的更多教程：
https://www.tutorialspoint.com/microsoft_azure/index.htm
https://mindmajix.com/microsoft-azure-tutorial

## 12.5.3 Google Cloud Platform

与 Amazon AWS 和 Microsoft Azure 相比，Google Cloud Platform (GCP) 相对较新且规模较小。Google GCP 于 2011 年启动，提供一套云计算服务，包括计算、数据存储、数据分析和机器学习。Google Cloud Platform 在全球 24 个区域和 73 个可用区提供服务。以下展示了 Google GCP 网站。
https://cloud.google.com/gcp/getting-started
以下是一些有趣的教程：
https://www.freecodecamp.org/news/google-cloud-platform-from-zero-to-hero/
https://www.javatpoint.com/google-cloud-platform
https://www.edureka.co/blog/google-cloud-platform-tutorial/

## 12.5.4 AWS、Azure 和 GCP 的比较

以下是 Amazon AWS、Microsoft Azure 和 Google Cloud Platform (GCP) 之间的一些主要区别：

- Amazon AWS 按小时对其虚拟机收费，采用按需付费模式。Microsoft Azure 虚拟机按分钟收费。Google GCP 虚拟机按分钟收费。
- Amazon AWS 使用 ECS 作为 Docker 管理工具，而 Microsoft Azure 使用 Container Services，Google GCP 使用 Container Engine。
- Amazon AWS 使用 Glacier 进行归档存储。Microsoft Azure 使用 Archive Storage，Google GCP 使用 Coldline Storage。
- Amazon AWS 使用 Amazon Cloud Search 作为搜索服务。Microsoft Azure 使用 Azure Search。Google GCP 使用 Google Cloud Search。
- Amazon AWS 使用 Amazon Kinesis 进行分析。Microsoft Azure 使用 Azure Stream Analytics。Google GCP 使用 Cloud Dataflow 和 Cloud Data prepare 进行分析。
- Amazon AWS 使用 AWS OpsWorks 进行自动化。Microsoft Azure 使用 Azure Automation。Google GCP 使用 Compute Engine 管理工具，如 Puppet、Chef 等。
- Amazon AWS 使用 AWS cloud HSM 合规性。Microsoft Azure 使用 Azure Trust Center。Google GCP 使用 Cloud Platform Security 进行合规性管理。
- Amazon AWS 使用 AWS 密钥管理服务管理安全凭证。Microsoft Azure 使用 Azure Key Vault。Google GCP 使用 Google Cloud Platform Security。

表 12.1 比较了 AWS、Azure 和 GCP 的主要功能。

**表 12.1：AWS、Azure 和 GCP 主要功能比较**

| 功能 | AWS | AZURE | GCP |
| :--- | :--- | :--- | :--- |
| 网站 | https://aws.amazon.com | https://azure.microsoft.com | https://cloud.google.com |
| 收入 (2020) | $12B | $8B | $2B |
| 市场份额 (2019) | 33% | 18% | 8% |
| 全球覆盖 | 区域：25<br>可用区：80<br>国家/地区：245 | 区域：60+<br>国家/地区：140 | 区域：24<br>可用区：73<br>国家/地区：35 |
| 知名客户 | Netflix<br>Unilever<br>Samsung<br>MI<br>Airbnb<br>BMW<br>ESPN<br>AstraZeneca<br>Financial Times<br>Dow Jones<br>Nasdaq<br>Nike<br>Pfizer<br>McDonald's | eBay<br>Apple<br>Pixar<br>HP<br>Honeywell<br>Pearson<br>Ford<br>NBC News<br>Easyjet | HSBC<br>Snapchat<br>HTC<br>Phillips<br>Spotify |
| 服务数量 | 212 | 100+ | 60+ |
| 处理器 | 128 | 128 | 96 |

表 12.2 比较了 AWS、Azure 和 GCP 的计算服务。

**表 12.2：AWS、Azure 和 GCP 计算服务比较**

| 计算服务 | AWS | AZURE | GCP |
| :--- | :--- | :--- | :--- |
| 基础设施即服务 | Amazon EC2 | Virtual Machines | Google Compute Engine |
| 平台即服务 | AWS Elastic Beanstalk | App Service and Cloud Services | Google App Engine |
| 容器服务 | Amazon Elastic Container Service | Azure Kubernetes Service 或 AKS | Google Kubernetes Engine |
| 无服务器计算 | Amazon Lambda | Azure Functions | Cloud Functions |
| 媒体服务 | Amazon Elastic Transcoder | Azure Media Services | Cloud Video Intelligence API |
| AI/ML | 1) SageMaker<br>2) Comprehend<br>3) Lex<br>4) Polly<br>5) Rekognition<br>6) Machine Learning<br>7) Translate<br>8) Transcribe<br>9) DeepLens<br>10) Deep Learning AMIs<br>11) Apache MXNet on AWS<br>12) TensorFlow on AWS | 1) Machine Learning<br>2) Azure Bot Service<br>3) Cognitive Services | 1) Cloud Machine Learning Engine<br>2) Dialogflow Enterprise Edition<br>5) Cloud Natural Language<br>6) Cloud Speech API<br>7) Cloud Translation API<br>8) Cloud Video Intelligence<br>9) Cloud Job Discovery (Private Beta) |

表 12.3 显示了 AWS、Azure 和 GCP 的存储服务比较。

**表 12.3：AWS、Azure 和 GCP 存储比较**

| 存储 | AWS | AZURE | GCP |
|---|---|---|---|
| 对象存储 | Amazon S3 | Azure Disk Storage | Google Cloud Storage |
| 块存储 | Amazon EBS | Azure Blob Storage | Google Compute Engine (Persistent Disks) |
| 归档/冷存储 | Amazon Glacier | Azure Archive Blob Storage | Google Nearline/Coldline |
| 文件系统存储 | Amazon EFS | Azure File Storage | Google ZFS |

表 12.4 显示了 AWS、Azure 和 GCP 的数据库服务比较。

**表 12.4：AWS、Azure 和 GCP 数据库比较**

| 数据库 | AWS | AZURE | GCP |
|---|---|---|---|
| 关系型数据库 | Amazon RDS | SQL DB | Google Cloud SQL |
| NoSQL 数据库：键值存储 | Amazon DynamoDB | Table Storage | Google Cloud Datastore, Google Cloud Bigtable |
| NoSQL 数据库：带索引 | Amazon SimpleDB | Azure Cosmos DB | Google Cloud Datastore |
| 关系型数据库 | Amazon RDS | SQL DB | Google Cloud SQL |

表 12.5 比较了 AWS、Azure 和 GCP 的定价。

**表 12.5：AWS、Azure 和 GCP 定价比较**

| 定价 | AWS | AZURE | GCP |
|---|---|---|---|
| 具有最小 RAM 和虚拟 CPU 的小型虚拟实例 | 每月 $69 | 每月 $70 至 $75 | 每月 $50 至 $55 |
| 具有 4TB RAM 和约 128 个虚拟 CPU 的小型虚拟实例 | 每月 $2,700 至 $3,000 | 每月 $5,000 | 每月 $3,800 至 $4,000 |
| 价格计算器 | https://calculator.s3.amazonaws.com/index.html | https://azure.microsoft.com/en-gb/pricing/calculator/?cdn=disable | https://cloud.google.com/products/calculator/ |

## 12.6 基于 Web 的 AI

正如我们之前所见，基于 Web 的应用程序或 Web 应用程序已变得越来越流行。与传统的静态网页或使用 PHP、JSP 或 ASP 开发的动态网页不同，Web 应用程序像移动应用程序一样运行，并且可以自动调整布局以适应移动设备。使用 Python，你可以使用多个库（如 Django、Flask、Streamlit 等）来开发 Web 应用程序。使用 Web 应用程序，你无需担心编程语言版本以及库或框架的版本，也无需在计算机上安装任何软件的麻烦。所有这些使得 Web 应用程序特别适合 AI 应用程序。

### 12.6.1 Django

Django 是一个基于 Python 的强大综合 Web 框架，由经验丰富的开发者构建。Django 声称它使构建更好的 Web 应用程序变得更快、更简单，且代码更少。Django 是免费且开源的。它还极其快速、安全可靠，并且具有极强的可扩展性。
以下是 Django 网站和一些教程：

```
https://www.djangoproject.com/
https://docs.djangoproject.com/en/3.1/intro/tutorial01/
https://realpython.com/lessons/web-frameworks-and-django/
https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django
```

### 12.6.2 Flask

Flask 是一个用 Python 编写的轻量级 Web 框架。它旨在使 Web 应用程序的开发快速而简单，并能够扩展到复杂的应用程序。它已成为最受欢迎的 Python Web 应用程序框架之一。如果你把 Django 想象成一个工具箱，那么 Flask 就只是一把锤子。Django 提供了一整套完整的功能，而 Flask 只提供一些简单的功能。
以下展示了 Full Stack Python Flask 网站。

```
https://www.fullstackpython.com/flask.html
```

以下是 Flask 文档网站和快速入门教程：

```
https://flask.palletsprojects.com/en/1.1.x/
https://flask.palletsprojects.com/en/1.1.x/quickstart/#quickstart
```

示例 12.4 展示了一个简单的 Flask Web 应用程序程序，它只是在网页上打印“Hello World”。

## 示例 12.4：FlaskApp.py 程序

```python
# 示例 12.4
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello, World!'

if __name__ == '__main__':
    app.run()
```

要运行该程序，只需在 Windows 命令提示符下输入以下命令：

```
C:\>python FlaskApp.py
```

以下是相应的输出，表明 Flask Web 服务器正在以下统一资源定位符 (URL) 上运行：http://127.0.0.1:5000/。

```
* Serving Flask app "FlaskApp" (lazy loading)
* Environment: production
  WARNING: This is a development server. Do not use it in a
  production WSGI server instead.
* Debug mode: off
* Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
```

从 Web 浏览器中，复制并粘贴 URL http://127.0.0.1:5000/；你将看到网页上显示了“Hello World”，如图 12.6 所示。

![](img/0af3630b4fb74ae50fd5239700832216_663_0.png)

图 12.6：FlaskApp.py 程序的网页输出

示例 12.5 是前面 Flask Web 应用程序的改进版本，它将在 http://127.0.0.1:5000/hello/<name> 上运行 Web 服务。然后它将在网页上打印“Hello <name>”，其中 <name> 是你通过 URL 更改的名称。

```python
# 示例 12.5
from flask import Flask
app = Flask(__name__)

# 路由装饰器函数 hello_name
@app.route('/hello/<name>')
def hello_name(name):
    return 'Hello %s!' % name

if __name__ == '__main__':
    app.run(debug = True)
```

图 12.7 显示了 FlaskApp2.py 程序的网页输出。

![](img/0af3630b4fb74ae50fd5239700832216_664_0.png)

示例 12.6 展示了 Flask Web 应用程序的另一个版本，它将在 http://127.0.0.1:5000/ 上运行 Web 服务。但它显示的是位于名为 `template` 的文件夹中、名为 `index.html` 的文件中的网页。

```python
# 示例 12.6
from flask import Flask, render_template
app = Flask(__name__)

@app.route("/")
def index():
    return render_template("index.html")

if __name__ == '__main__':
    app.run(debug = True)
```

这是该程序的文件结构：

```
flask/
    |-->FlaskApp2.py
        |-->template/
            |-->index.html
```

## 练习 12.4

修改前面的代码，添加另一个名为 `help.html` 的网页，当 URL 为 `http://127.0.0.1:5000/help/` 时加载该网页，运行前面的代码，并对结果进行评论。

示例 12.7 展示了 Flask Web 应用程序的网络摄像头版本，它将通过 `http://127.0.0.1:5000/` 上的 Web 服务显示网络摄像头的实时流图像。它有三个文件：`FlaskWebcam.py`、`camera.py` 和 `indexwc.html`，位于名为 `template` 的文件夹中。

## 示例 12.7：FlaskWebcam.py 程序

```python
# 示例 12.7

from flask import Flask, render_template, Response
from camera import VideoCamera

app = Flask(__name__)

@app.route('/')
def index():
    return render_template('indexwc.html')

def gen(camera):
    while True:
        frame = camera.get_frame()
        yield (b'--frame\r\n'
               b'Content-Type: image/jpeg\r\n\r\n' + frame +
               b'\r\n\r\n')

@app.route('/video_feed')
def video_feed():
    return Response(gen(VideoCamera()),
                    mimetype='multipart/x-mixed-replace; boundary=frame')

if __name__ == '__main__':
    app.run(host='0.0.0.0', debug=True)
```

`camera.py` 文件定义了 `Webcam` 类，如示例 12.8 所示。

```python
# 示例 12.8
import cv2

class VideoCamera(object):
    def __init__(self):
        self.video = cv2.VideoCapture(0)

    def __del__(self):
        self.video.release()

    def get_frame(self):
        success, image = self.video.read()
        ret, jpeg = cv2.imencode('.jpg', image)
        return jpeg.tobytes()
```

`indexwc.html` 文件指定了网页，如示例 12.9 所示。

```html
# 示例 12.9
<html>
  <head>
    <title>视频流演示</title>
  </head>
  <body>
    <h1>视频流演示</h1>
    <img src="{{ url_for('video_feed') }}">
  </body>
</html>
```

以下是文件结构：

```
flask/
|-->FlaskWebcam.py
|-->camera.py
    |-->template/
        |-->indexwc.html
```

图 12.8 显示了网页输出。如你所见，页面中包含了网络摄像头的实时流。

![](img/0af3630b4fb74ae50fd5239700832216_667_0.png)

图 12.8：FlaskWebcam.py 程序的网页输出

## 练习 12.5

修改前面的代码，使其先将网络摄像头图像转换为灰度图，然后在网页上显示，运行前面的代码，并对结果进行评论。

以下链接提供了一些关于使用 Flask 部署深度学习 Web 应用的更多教程：

- https://www.kdnuggets.com/2020/05/build-deploy-machine-learning-web-app.html
- https://realpython.com/flask-by-example-part-3-text-processing-with-requests-beautifulsoup-nltk/

### 12.6.3 Streamlit

Streamlit 是我最喜欢的用于创建 Python Web 应用的库。它简单快捷，最重要的是，它专为创建机器学习应用而设计。它还允许你在线分享你的项目。我们在各章中已经看到了许多 Streamlit 示例，因此这里不再赘述。更多详情，请参阅以下内容：

- https://streamlit.io/
- https://share.streamlit.io/

### 12.6.4 其他库

有一些用于开发基于 Web 的 AI 应用的库，例如 ML5.js 和 TensorFlow.js，它们都基于 JavaScript。

如第 8 章所示，ML5.js 是一个令人印象深刻、用户友好的机器学习 Web 框架，它提供了许多有趣的 AI 模型；它还允许你在线编辑和运行代码。

```
https://learn.ml5js.org/#/
https://editor.p5js.org/ml5/sketches/
```

TensorFlow.js 是一个用于 JavaScript 中机器学习的库，它允许你直接在 Web 浏览器或 Node.js 中运行 AI 模型。

```
https://www.tensorflow.org/js
```

## 12.7 打包代码

开发完代码后，你可以将代码打包以便交给他人使用。打包代码很重要且有用，因为它使其他人更容易使用，而无需重新构建应用程序的麻烦。如果你选择不公开源代码，它还可以保护你的源代码。在本节中，我们将介绍几种流行的代码打包方式。

### Pyinstaller

Pyinstaller 可能是将你的 Python 程序转换为 EXE 文件最强大的工具。除了 Windows，它还支持 Unix/Linux 和 macOS。Pyinstaller 允许你将你的 Python 应用程序及其所有依赖项捆绑到一个包中。然后你可以运行打包后的应用程序，而无需安装 Python 解释器或任何模块。使用它也非常简单；只需先安装它，然后在你的 Python 文件上运行 Pyinstaller。

```
pip install pyinstaller
pyinstaller yourprogram.py
```

更多详情，请参阅以下内容：

```
https://www.pyinstaller.org/
https://pypi.org/project/pyinstaller/
```

### Nbconvert

Nbconvert 是一个简单的库，可以将 IPython Jupyter 文件 (.ipynb) 转换为 Python 文件 (.py)，然后再从 Python 文件 (.py) 转换为可执行文件 (.exe)。你需要安装两个库：

```
pip install ipython
pip install nbconvert
```

例如，如果你有一个名为 `test.ipynb` 的文件，你可以运行以下命令将其转换为 Python 文件 `test.py`：

```
ipython nbconvert --to script test.ipynb
```

然后你可以使用 Pyinstaller 库将 `test.py` 转换为 `test.exe`。

```
pyinstaller test.py
```

以下是文件结构。你可以在 `dist/test/` 子文件夹中找到 `test.exe` 文件。

```
test.ipynb
test.py
__pycache__/
build/
dist/
    |-->test/
        |-->test.exe
        |-->test.exe.manifest
        ... ...
```

更多详情，请参阅以下内容：

https://nbconvert.readthedocs.io/en/latest/

### Py2Exe

Py2exe 是一个将 Python 脚本转换为可执行 Windows 程序的库，兼容 Python 2.4+，包括 Python 3.0 和 3.1。

https://sourceforge.net/p/py2exe/svn/HEAD/tree/trunk/py2exe-3/py2exe/

### Py2app

Py2app 是一个 Python setup 工具命令，用于使用 Python 创建独立的 macOS 应用程序。它的目的和设计与用于 Windows 的 Py2exe 类似。

https://py2app.readthedocs.io/en/latest/

### Auto-Py-To-Exe

Auto-Py-To-Exe 库是一个使用简单图形界面和 Python 中的 Pyinstaller 将 Python (`.py`) 转换为可执行文件 (`.exe`) 的转换器（见图 12.9）。要安装该应用程序，请在 Windows 命令提示符下运行以下命令：

```
pip install auto-py-to-exe
```

要打开应用程序，请在 Windows 命令提示符下运行此行：

```
auto-py-to-exe
```

![](img/0af3630b4fb74ae50fd5239700832216_670_0.png)

更多详情，请参阅以下内容：
https://pypi.org/project/auto-py-to-exe/

## cx_Freeze

cx_Freeze 是一个跨平台库，用于将 Python 脚本冻结为具有相同性能的可执行文件，其方式与 Py2exe 和 Py2app 非常相似。但与这两个工具不同的是，cx_Freeze 应该可以在 Python 本身能运行的任何平台上工作。它支持 Python 3.6 到 3.9。

以下命令将 Python 文件 `hello.py` 转换为存储在 `dist/` 子文件夹中的可执行文件：

```
cxfreeze -c hello.py --target-dir dist
```

更多详情，请参阅以下内容：
https://pypi.python.org/pypi/cx_Freeze
http://cx-freeze.readthedocs.io/en/latest/overview.html

## Cython

Cython 是一种编程语言，可以将类似 Python 的代码编译成 C 编程语言代码。Cython 是 Python 语言的超集，允许你添加类型信息和类属性，然后这些信息可以被翻译成 C 代码以及 Python 的 C 扩展。

Cython 代码必须被编译。这分两个阶段完成：

- 一个 Python `.pyx` 文件由 Cython 编译成一个 `.c` 文件。
- 该 `.c` 文件由 C 编译器在 Windows 上编译成 `.pyd` 文件，或在 Linux/Unix 上编译成 `.so` 文件，这些文件可以直接导入到 Python 会话中。`Distutils` 或 `setuptools` 负责这部分工作。

让我们用一个例子来说明这个过程。创建一个名为 `hello.pyx` 的 Python 文件，内容如示例 12.10a 所示。

```
EXAMPLE 12.10A: THE HELLO.PYX PROGRAM

def say_hello(name):
    print("Hello %s!" % name)
def say_bye(name):
    print("Goodbye %s!" % name)
```

然后创建一个名为 `setup.py` 的 Python 文件，内容如示例 12.10b 所示。

```
EXAMPLE 12.10B: THE SETUP.PY PROGRAM

from setuptools import setup
from Cython.Build import cythonize

setup(
    name='Hello world app',
    ext_modules=cythonize("hello.pyx"),
    zip_safe=False,
)
```

要编译它，请输入以下内容：

```
python setup.py build_ext --inplace
```

如果成功，将生成一个名为 `hello.c` 的文件和一个名为 `hello.cp36-win_amd64.pyd`（在 Windows 上）或 `hello.so`（在 Unix/Linux 上）的文件。`hello.c` 文件是 `hello.pyx` 文件的 C 文件。`.pyd` 文件或 `.so` 文件是 `hello.c` 编译成的二进制文件。你现在可以将 `.pyd` 文件或 `.so` 文件分发给其他人，而无需透露你在 `hello.pyx` 文件中定义的原始 Python 代码。

要测试 .pyd 文件或 .so 文件，请创建另一个名为 hellotest.py 的 Python 测试文件，内容如示例 12.10c 所示。

```
EXAMPLE 12.10C: THE HELLOTEST.PY PROGRAM
import pyximport; pyximport.install()
import hello

hello.say_hello("Perry")
hello.say_bye("Tony")
```

要运行程序，请输入以下内容：

```
python hellotest.py
```

你应该在屏幕上看到以下输出：

```
Hello Perry!
Goodbye Tony!
```

### 练习 12.6

重复前面的步骤，创建你自己的 Cython 程序，运行该服务，并对结果进行评论。

更多详情，请参阅以下内容：
https://cython.org/
https://cython.readthedocs.io/en/latest/

## Kubernetes

Kubernetes，也缩写为 K8S，是一个用于管理容器化服务的开源平台。Kubernetes 一词源于希腊语，意为舵手或飞行员。由 Google 开发，Kubernetes 拥有一个庞大且快速增长的生态系统。

图 12.10 展示了 Kubernetes 网站上关于软件部署历史的内容。传统上，软件代码需要根据操作系统进行编译；因此，对于不同的操作系统，如 Windows 和 Linux/Unix，你需要以不同的方式编译代码。操作系统为软件运行提供所有库、依赖项和运行时环境。这种方法的主要问题是可扩展性；随着应用程序数量的增加，你也需要增加硬件能力。

# 640 第三部分 ■ AI 应用

![](img/0af3630b4fb74ae50fd5239700832216_673_0.png)

图 12.10：Kubernetes 网站上关于软件部署历史的内容
（来源：https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/）

然后出现了虚拟机，其中软件代码需要在每个虚拟机的操作系统内编译和运行，而虚拟机则在操作系统的虚拟机管理程序内运行。这种方法提高了可扩展性，但每个虚拟机都是一个完整的操作系统，体积仍然庞大、复杂且资源消耗大。

最新的是容器技术，其中软件代码被编译并打包成一个隔离的、轻量级的单元，称为 *容器*。容器包含软件运行所需的所有必要的库和依赖项，并且容器在容器运行时中运行。与虚拟机相比，容器体积小得多、更易于移植、更具可扩展性，且资源消耗更少。

图 12.11 展示了 Kubernetes 架构的示意图。一个 Kubernetes 集群包含一个主节点和若干个工作节点。在主节点上，有 API 服务器 (kube-apiserver)、控制器管理器 (kube-controller-manager)、云控制器管理器 (cloud-controller-manager)、调度器 (kube-scheduler) 和 etcd，后者用作所有集群数据的后端存储。API 服务器是 Kubernetes 集群的大脑，负责协调整个操作。用户可以通过用户界面 (UI)、应用程序编程接口 (API) 和命令行界面 (CLI) 与 API 服务器进行交互。

在工作节点上，有代理 (kubelet)、代理 (kube-proxy) 和容器运行时以及 Pod。Pod 是你在 Kubernetes 中可以创建和管理的最小可部署计算单元。在每个 Pod 内部，都有容器。

![](img/0af3630b4fb74ae50fd5239700832216_674_0.png)

**图 12.11：** Kubernetes 架构示意图

入门 Kubernetes 的最佳方式是遵循其在线交互式教程，该教程提供了关于如何创建 Kubernetes 集群、如何部署和运行应用程序等的分步交互式说明，如图 12.12 所示。

![](img/0af3630b4fb74ae50fd5239700832216_674_1.png)

**图 12.12：** Kubernetes 基础教程
（来源：https://kubernetes.io/docs/tutorials/kubernetes-basics/）

你也可以在线尝试 Kubernetes，而无需在自己的计算机上安装和配置它。以下展示了 Play with Kubernetes 的网站，它允许你在线创建 Kubernetes 集群并部署和运行应用程序。全部免费！

```
https://labs.play-with-k8s.com/
```

## Docker

Docker 是另一个开源容器化工具，用于快速创建隔离的、可重现的应用程序环境。它由 Docker 公司开发，是 Python 开发者中流行的开发工具。

许多人对 Kubernetes 和 Docker 感到困惑。作为一个容器平台，你可以单独使用 Kubernetes，也可以单独使用 Docker。一般来说，Kubernetes 更复杂、更强大，更适合大型集群。但因此，Kubernetes 更难学习。另一方面，Docker 轻量级、简单得多、更易于使用，但功能较少。Docker 更适合小型集群。你也可以同时使用 Kubernetes 和 Docker，即使用 Docker 创建容器，使用 Kubernetes 来编排这些容器。

Docker 也有自己的编排软件，称为 Docker Swarm。表 12.6 展示了 Kubernetes 和 Docker Swarm 的快速比较。

表 12.6：Kubernetes 与 Docker Swarm

| KUBERNETES | DOCKER SWARM |
|---|---|
| 安装和配置困难 | 安装和配置简单 |
| 更复杂但更强大 | 不太复杂，易于使用，功能较少 |
| 内置监控 | 第三方监控 |
| 自动扩缩容 | 无自动扩缩容 |
| 手动负载均衡器 | 自动负载均衡器 |
| 需要单独的 CLI 工具 | 集成 Docker CLI |
| 仪表板 GUI | 无 GUI |

要开始使用 Docker，首先你需要在计算机上安装 Docker 程序；只需按照此处的说明操作：

```
https://docs.docker.com/get-docker/
```

安装和上手 Docker 最简单的方式是使用 Ubuntu，例如 20.04 (LTS)、18.04 (LTS) 和 16.04 (LTS) 版本。以下命令用于安装 Docker 并使其运行：

```
sudo apt-get update
sudo apt install docker.io
sudo systemctl start docker
sudo systemctl enable docker
```

以下命令用于检查 Docker 版本、容器列表、Docker 信息和 Docker 镜像：

```
docker --version
docker ps
docker info
docker images
```

然后，创建一个文件夹，例如 `docker`，并在该文件夹内创建一个名为 `main.py` 的文件、一个名为 `requirements.txt` 的文件和一个名为 `dockerfile` 的文件。`main.py` 文件是 Python 程序。例如，示例 12.11 中展示的示例代码绘制了正弦函数。

```
# Example 12.11
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-np.pi, np.pi, 50)
y1 = np.sin(x)
plt.plot(x, y1, color = 'blue', marker = "s", label='Sin')
plt.legend()
plt.show()
```

示例 12.12 中展示的 `requirements.txt` 文件包含了 Python 程序所需的所有库。

```
numpy
matplotlib
```

示例 12.13 中展示的 `dockerfile` 文件包含了如何使用 Docker 设置和运行 Python 程序的所有指令。

## 示例 12.13：DOCKERFILE 程序

```
# set base image (host OS)
FROM python:3.7

# set the working directory in the container
WORKDIR /docker

# copy the dependencies file to the working directory
COPY requirements.txt .

# install dependencies
RUN pip install -r requirements.txt

# copy the content of the local src directory to the working directory
COPY . .

# command to run on container start
CMD [ "python", "main.py" ]
```

以下是文件结构：

```
docker/
|-->main.py
|-->requirements.txt
|-->Dockerfile
```

要构建 Docker 镜像，请从该文件夹运行以下命令：

```
docker build -t myimage .
```

构建完成后，运行以下命令查看所有 Docker 镜像：

```
docker images
```

要在 Docker 中运行 Python 程序，请输入以下命令：

```
docker run myimage
```

要查看所有运行中镜像的状态，请输入以下命令：

```
docker ps
```

示例 12.14 是前一个示例的 Streamlit 版本。同样，它包含三个文件。main2.py 文件是 Streamlit Python 程序，它根据左侧面板中的选择，在 Web 应用上绘制正弦或余弦函数。

## 示例 12.14：MAIN2.PY 程序

```
# Example 12.14
import streamlit as st
import numpy as np
import matplotlib.pyplot as plt
st.title('Streamlit Plotting')
selectbox = st.sidebar.selectbox(
    "What you do like to plot?",
    ("Sin", "Cos")
)
x = np.linspace(-np.pi, np.pi, 50)
if selectbox == "Sin":
    y1 = np.sin(x)
    plt.plot(x, y1, color = 'blue', marker = "s", label='Sin')
else:
    y1 = np.cos(x)
    plt.plot(x, y1, color = 'red', marker = "d", label='Cos')
plt.legend()
plt.show()
st.pyplot()
```

示例 12.15 中展示的 `requirements.txt` 文件包含了 Python 程序所需的所有库。

## 示例 12.15：REQUIREMENTS.TXT 程序

```
numpy
matplotlib
cython
streamlit
```

示例 12.16 中展示的 `dockerfile` 文件包含了如何使用 Docker 设置和运行 Python 程序的所有指令。

## 示例 12.16：DOCKERFILE 程序

```
# set base image (host OS)
FROM python:3.7

# set the working directory in the container
WORKDIR /docker

# copy the dependencies file to the working directory
COPY requirements.txt .

# install dependencies
RUN pip install -r requirements.txt

# copy the content of the local src directory to the working directory
COPY . .

# exposing default port for streamlit
EXPOSE 8501
# command to run on container start
CMD [ "streamlit", "run", "main2.py" ]
```

Docker 的构建和运行过程是相同的。你可以在通常的 https://localhost:8501/ 处查看 Web 应用，如图 12.13 所示。通过从选择框中选择 Sin 或 Cos，你可以相应地绘制函数。

![](img/0af3630b4fb74ae50fd5239700832216_679_0.png)

## 练习 12.7

重复前面的步骤，创建你自己的 Streamlit Web 应用 Docker 服务，运行该服务，并对结果进行评论。

有关 Docker 入门的更多详细信息，请查看以下内容：
https://www.docker.com/blog/containerized-python-development-part-1/
https://kubernetes.io/blog/2019/07/23/get-started-with-kubernetes-using-python/

## PIP

PIP 是最酷的 Python 工具，它使得安装和卸载 Python 包变得非常简单。你也可以通过 PyPI.org 网站将你的代码作为可安装的 PIP 包发布。

```
https://python-packaging-user-guide.readthedocs.io/
https://docs.python-guide.org/shipping/packaging/
```

以下展示了 RealPython 上名为“如何将开源 Python 包发布到 PyPI”的教程。

```
https://realpython.com/pypi-publish-python-package/
```

## 12.8 边缘计算中的 AI

边缘计算意味着在边缘运行你的软件程序，即在微控制器、嵌入式系统、单板计算机或手机上运行。与拥有强大服务器的云计算不同，边缘设备往往计算能力有限、内存资源有限，并且通常受电池供电限制。要在边缘运行 AI 模型，首先你需要在云端训练模型，然后将模型缩减为轻量级版本，最后将它们部署到边缘。本节将展示几个在边缘设备上运行 AI 模型的示例。

### 12.8.1 Google Coral

Google Coral 提供了一系列基于 Google Edge TPU 技术构建的工具，允许你在本地设备或边缘运行 AI。原型设备包括单板计算机和 USB 配件，生产就绪设备包括系统模块和 PCIe 模块。

以下展示了 Google Coral 网站，它提供 Coral USB 棒和 Edge TPU 单板计算机。

```
https://coral.ai/
```

你可以找到许多有趣的项目教程和示例代码（参见以下链接）。

```
https://coral.ai/examples/#project-tutorials
```

以下展示了 Teachable Machine 教程。在这个示例中，它教你如何构建一个可教学的机器，并使用 TensorFlow.js、Coral USB 加速器和 Raspberry Pi 来识别不同的棋子。

```
https://coral.ai/projects/teachable-machine/
```

### 12.8.2 TinyML

TinyML 是另一项有趣的技术，它允许你在 Arduino 开发板（如 Arduino Nano 33 BLE Sense 和 Arduino Portenta H7）上运行 TensorFlow。TinyML 使用 Edge Impulse，它使开发人员能够利用嵌入式机器学习创建下一代智能设备解决方案。详情请参见以下链接。

```
https://store.arduino.cc/arduino-nano-33-ble-sense
```

以下是 Edge Impulse 网站及其对应的 Arduino Nano 33 BLE Sense 的 GitHub 网站：

```
https://docs.edgeimpulse.com/docs/arduino-nano-33-ble-sense
https://github.com/edgeimpulse/firmware-arduino-nano-33-ble-sense
```

上手 TinyML 的最佳方式是关注有趣的 Arduino 博客，如下所示。它逐步向你展示如何在 Arduino Nano 33 开发板上训练 TensorFlow Lite Micro 模型，如何识别语音命令以及手势（如握拳、出拳和勾拳）。

```
https://blog.arduino.cc/2019/10/15/get-started-with-machine-learning-on-arduino/
```

以下是使用 TinyML 训练手势识别模型的步骤：

**步骤 1. 下载并设置 Arduino IDE**
下载并安装 Arduino IDE：

```
https://arduino.cc/downloads
```

从 Arduino IDE 中，从 Boards Manager 搜索并安装 Nano BLE 开发板。
从 Library Manager 搜索并安装 `Arduino_TensorFlowLite` 库和 `Arduino_LSM9DS1` 库。

**步骤 2. 从 Arduino 开发板流式传输传感器数据**
从以下链接下载 `IMU_Capture.ino`，并在 Arduino IDE 中打开它。编译并将其上传到开发板。

```
https://github.com/arduino/ArduinoTensorFlowLiteTutorials/blob/master/GestureToEmoji/ArduinoSketches/IMU_Capture/IMU_Capture.ino
```

在 Arduino IDE 中，打开串口监视器。
手持开发板做出 10 个出拳手势，然后将串口监视器中的数据复制并粘贴到一个名为 `punch.csv` 的新文本文件中。
清除控制台窗口输出，做出 10 个弯曲手势，并将数据保存在名为 `flex.csv` 的文件中。

重复上一步，制作10个钩形手势，并将数据保存到名为`hook.csv`的文件中。

## 第3步：在TensorFlow中训练

打开以下Google Colab笔记本；将其复制到你自己的Google Colab账户；上传三个文件`punch.csv`、`flex.csv`和`hook.csv`；并运行代码。

```
https://colab.research.google.com/github/arduino/ArduinoTensorFlowLiteTutorials/blob/master/GestureToEmoji/arduino_tinyml_workshop.ipynb
```

代码应生成两个文件：`model.h`和`gesture_model.tflite`。将这两个文件下载到本地文件夹。

## 第4步：手势识别

从以下链接下载`IMU_Classifier.ino`。将其保存到一个目录中。复制`model.h`文件和`gesture_model.tflite`文件。使用Arduino IDE编译并运行代码。

```
https://github.com/arduino/ArduinoTensorFlowLiteTutorials/blob/master/GestureToEmoji/ArduinoSketches/IMU_Classifier/IMU_Classifier.ino
```

现在，你应该能从Arduino IDE串行监视器中看到手势识别结果。

**Arduino Portenta H7** 另一款令人印象深刻的、能够运行TensorFlow Lite模型的Arduino开发板是Arduino Portenta H7。它的主处理器具有两个并行核心：一个运行在480 MHz的Cortex M7和一个运行在240 MHz的Cortex M4。这两个核心通过远程过程调用（RPC）无缝通信。主处理器还集成了片上GPU以及专用的JPEG编码器和解码器。Portenta H7配备了3个16位分辨率的ADC（最多36个通道，最高3.6 MSPS）、2个12位DAC（1 MHz）、USB-C，以及内置的WiFi 802.11b/g/n和蓝牙5.1 BR/EDR/LE。它支持MicroPython和JavaScript语言。

```
https://store.arduino.cc/portenta-h7
https://github.com/ARM-software/developer/tree/master/projects/portenta_person_detection
```

## 12.8.3 树莓派

树莓派是我最喜欢的单板计算设备之一。借助树莓派及其摄像头，你可以构建一个可教学的机器来识别你的身体手势，例如以下链接中的教程。

https://developer.arm.com/solutions/machine-learning-on-arm/developer-material/how-to-guides/teach-your-raspberry-pi-yeah-world/run-your-new-network

以下是步骤：

- 1. 安装所有库。

```
sudo apt update
sudo apt install python3-dev python3-pip
sudo apt install libatlas-base-dev    # numpy所需
sudo apt install libhdf5-dev
sudo pip3 install -U virtualenv        # 系统级安装
sudo pip3 install --no-cache-dir tensorflow
```

- 2. 验证TensorFlow。

```
python3 -c "import tensorflow as tf; tf.enable_eager_execution();
print(tf.reduce_sum(tf.random_normal([1000, 1000])))"
```

- 3. 安装ARM训练脚本。

```
git clone https://github.com/ARM-software/ML-examples.git
cd ML-examples/yeah-world
```

- 4. 预览树莓派摄像头。

```
python3 preview.py
```

- 5. 录制15秒双手举起的视频。

```
mkdir example
python record.py example/yeah 15
```

- 6. 录制15秒双手放下的视频。

```
python3 record.py example/sitting 15
```

- 7. 录制15秒随机姿势的视频。

```
python3 record.py example/random 15
```

- 8. 在数据上训练网络。

```
python3 train.py example/model.h5 example/yeah example/sitting
example/random
```

- 9. 运行你的新网络。

```
python3 run.py example/model.h5
```

接下来，在空中挥动双手，放下双手，并做一些随机姿势。控制台应打印出预测结果：

- 0：欢呼。
- 1：在视野中但未欢呼。
- 2：随机行为。

以下展示了另一个示例，使用树莓派作为图像分类器。

```
https://www.instructables.com/Image-Recognition-With-TensorFlow-on-Raspberry-Pi/
```

以下是步骤：

- 1. 更新系统。

```
sudo apt-get update
sudo apt-get upgrade
```

- 2. 显示Python 3版本。

```
python3 --version
```

- 3. 安装libatlas库（ATLAS - 自动调优线性代数软件）。

```
sudo apt install libatlas-base-dev
```

- 4. 安装TensorFlow。

```
pip3 install tensorflow
```

- 5. 克隆TensorFlow仓库。

```
git clone https://github.com/tensorflow/models.git
cd models/tutorials/image/imagenet
```

- 6. 在默认图像上运行图像分类代码。

```
python3 classify_image.py
```

或者，在自定义图像上运行图像分类代码

```
python3 classify_image.py --image_file=/home/pi/Downloads/TensorImageTest1.jpg
```

## 12.9 创建移动AI应用

MIT App Inventor 2是由Google和MIT开发的在线平台。借助MIT App Inventor 2，你可以通过使用积木式编程轻松开发手机应用。目前它仅支持Android手机应用，但计划扩展到Apple iOS手机。

以下展示了MIT App Inventor网站上的人工智能，其中展示了几个AI示例。

```
https://appinventor.mit.edu/explore/ai-with-mit-app-inventor
```

以下是一个简单的个人图像分类示例，包含分步说明：

```
https://appinventor.mit.edu/explore/resources/ai/personal-image-classifier-part1
```

## 第1步：训练模型。

打开浏览器，访问 https://classifier.appinventor.mit.edu/oldpic/。

按照说明创建几个个人图像类别，例如微笑、惊讶和皱眉。训练模型并下载model.mdl模型文件。

## 第2步：执行个人图像分类。

从以下链接下载名为PIC.aia的个人图像分类（PIC）项目模板文件：

```
http://bit.ly/2BYiNoG
```

访问 http://appinventor.mit.edu/ 并将PIC.aia文件导入你的项目。

将模型文件model.mdl上传到项目中。

构建项目并创建二维码。扫描二维码以在手机上下载并安装应用。

以下是关于MIT App Inventor 2扩展的更多信息：

```
http://ai2.appinventor.mit.edu/reference/other/extensions.html
```

以下是关于Google可教学机器的更多信息：

```
https://teachablemachine.withgoogle.com/
```

以下是关于儿童AI资源的更多信息：

```
https://machinelearningforkids.co.uk/#!/links
```

Thunkable.com是另一个基于网络的移动应用开发平台，支持Google Android、Apple iOS和Windows手机（参见以下链接）。与MIT App Inventor 2类似，无需编码。

```
https://thunkable.com/#/
```

你也可以使用以下软件来开发移动应用：

- OpenCV for Android
  https://opencv.org/android/
- TensorFlow for Android
  https://www.tensorflow.org/lite/guide/android
- Mediapipe for Android and iOS
  https://google.github.io/mediapipe/getting_started/android.html
  https://google.github.io/mediapipe/getting_started/ios.html

## 12.10 量子AI

量子计算多年来一直是一个热门研究课题。量子计算基于量子现象，如叠加和纠缠来执行计算。基于量子物理的计算机被称为*量子计算机*。

传统计算机基于二进制系统，称为*比特*。你可以想象一个比特就像一个开关，可以打开和关闭，以表示零和一。所有的软件程序、所有的照片和所有的文件最终在计算机中都以比特的形式表示，即一和零的组合。

量子计算机不使用比特，而是使用量子比特。有关比特和量子比特，请参见图12.14。量子比特不仅可以是零或一，还可以处于叠加态，即它们可以同时是零和一，或者介于两者之间的某个状态。量子计算机使用具有量子特性的粒子来表示量子比特，这些粒子通常需要冷却到接近绝对零度。你可以将量子比特想象成一枚旋转的硬币；它可能是正面或反面，或者介于两者之间，直到你停止硬币。然后它就会变成正面或反面。量子比特可以不仅仅是零和一，这正是量子计算机如此强大的原因。

![](img/0af3630b4fb74ae50fd5239700832216_686_0.png)

量子计算可能改变我们的生活。它有望变革医疗、破解加密、并彻底改变通信与人工智能领域。全球范围内，IBM、微软、谷歌和百度等公司都在竞相构建自己的量子计算机。

IBM是首家大规模构建量子计算机的公司。其最新的量子计算机拥有53个量子比特。这些量子比特是通过在真空环境中捕获原子实现的，环境温度接近绝对零度（-273°C），并与地球磁场隔绝。

以下展示了IBM量子计算工具网站。

```
https://www.ibm.com/quantum-computing/tools
```

IBM开发了一个名为Qiskit的量子计算工具包，如下方链接所示。借助Qiskit，你可以离线编写量子计算模拟代码，或在真实的IBM量子计算机上在线运行代码。

```
https://qiskit.org/
```

基于Qiskit，IBM提供了IBM Quantum Composer和IBM Quantum Lab这两个在线平台，允许公众和高级用户访问基于云的量子计算服务。

IBM Quantum Composer允许用户使用符号来组合量子计算程序，就像谱曲一样；参见图12.15。

![](img/0af3630b4fb74ae50fd5239700832216_687_0.png)

(来源：https://quantum-computing.ibm.com/composer/files/new)

IBM Quantum Lab允许用户使用Python编写量子计算程序；它还提供了Qiskit-Textbook、Qiskit-Tutorial以及许多有用的示例，例如量子增强支持向量机（QSVM）。它还允许用户在真实的IBM量子计算机上运行代码，如图12.16所示。

![](img/0af3630b4fb74ae50fd5239700832216_688_0.png)

图12.16：IBM量子计算实验室网站
(来源：https://quantum-computing.ibm.com/lab)

谷歌是另一家大力投资量子计算的公司；参见以下链接。

```
https://quantumai.google/
```

谷歌在2019年10月宣称实现了量子霸权，当时谷歌开发了一个名为“悬铃木”的54量子比特处理器，在实验中仅用200秒就完成了目标计算，而世界上最快的超级计算机完成类似输出则需要1万年；详细报告参见图12.17。

以下展示了谷歌TensorFlow量子计算网站。

```
https://www.tensorflow.org/quantum
```

2020年12月，中国科学技术大学的一个团队也宣称实现了量子霸权，他们使用了一个名为“九章”的76量子比特系统，其计算速度比经典超级计算机快100万亿倍。与需要冷却到接近绝对零度的IBM和谷歌量子计算机不同，“九章”基于光子，可以在环境温度下工作；详细报告参见图12.18。

## 656 第三部分 ■ AI应用

![](img/0af3630b4fb74ae50fd5239700832216_689_0.png)

左图：安装在低温恒温器中的“悬铃木”处理器的艺术渲染图。（高分辨率版本；Forest Stearns，谷歌AI量子驻场艺术家）右图：“悬铃木”处理器的照片。（高分辨率版本；Erik Lucero，研究科学家兼量子硬件生产负责人）

图12.17：谷歌在2019年宣称实现了量子计算霸权。
(来源：https://ai.googleblog.com/2019/10/quantum-supremacy-using-programmable.html)

![](img/0af3630b4fb74ae50fd5239700832216_689_1.png)

图12.18：关于中国科学技术大学宣称实现量子霸权的新闻报道
(来源：https://www.futuretimeline.net/blog/2020/12/5-quantum-supremacy-china-2020.htm)

百度也通过其PaddlePaddle框架提供量子计算服务；参见以下链接。它提供了一个构建和训练量子神经网络（QNNs）的平台，支持组合优化、量子化学和其他前沿量子应用。它声称是中国首个支持量子机器学习的深度学习框架。

```
https://github.com/PaddlePaddle/Quantum
```

## 12.11 总结

本章介绍了一些AI的高级主题。对于简单的AI应用，你可以基于CPU在标准计算机上训练和运行模型。要训练更大的模型，最好在GPU和TPU上运行。IPU是一种新型的AI计算硬件基础设施，具有改进的性能和更高的成本效益。

云计算是许多业务的未来趋势，三大云计算服务提供商是亚马逊AWS、微软Azure和谷歌GCP，其次是甲骨文、IBM和百度。

Web应用也日益流行。你可以使用Django、Flask、Streamlit以及许多其他库和框架来开发基于Web的AI应用。

有几种方法可以打包和部署你的Python程序，例如Nbconvert、Pyinstaller、Py2Exe、Py2app、Auto-Py-To-Exe、Cx_Freeze、Cython和PIP。

Kubernetes（K8s）和Docker是基于容器的软件打包和部署技术。

边缘AI意味着在边缘设备（如嵌入式系统、单板计算机和移动电话）上运行AI应用。

开发移动AI应用也有几种方法，例如MIT App Inventor 2、Thunkable、OpenCV、TensorFlow和Mediapipe。

量子计算近年来备受关注，IBM、谷歌和百度都提供了量子AI服务。

## 12.12 章节复习题

- Q12.1. 什么是GPU？GPU相对于CPU的优势是什么？
- Q12.2. 什么是TPU？使用表格比较CPU、GPU和TPU。
- Q12.3. 什么是IPU？
- Q12.4. 什么是云计算？
- Q12.5. AWS提供哪些AI服务？
- Q12.6. Azure提供哪些AI服务？
- Q12.7. GCP提供哪些AI服务？
- Q12.8. Django、Flask和Streamlit是什么？
- Q12.9. 比较不同的Python打包技术，例如Nbconvert、Pyinstaller、Py2Exe、Py2app、Auto-Py-To-Exe、Cx_Freeze、Cython和PIP。
- Q12.10. 什么是Kubernetes？什么是容器？
- Q12.11. 比较传统计算机、虚拟机和基于容器的技术。
- Q12.12. 什么是Docker？什么是Docker Swarm？
- Q12.13. 什么是边缘计算？
- Q12.14. 什么是TinyML？
- Q12.15. 如何开发移动AI应用？
- Q12.16. 什么是量子计算？什么是量子AI？

## 索引

- }（花括号），35
- {（花括号），35
- 96Boards AI，14
- 数据科学与，8
- 深度学习与，8
- 定义，3–4
- 边缘AI，12
- 专家系统，10
- 通用，11
- 历史，5–9
- 发展中的关键时刻，14–17
- 机器学习与，8
- 数学与，8
- 狭义AI，11
- NVidia网站，7
- 超级AI（超级智能），11
- 技术奇点，11
- 术语，6

**A**
- 加速度计数据HAR，人类活动检测，461–463
- 对抗性机器学习，484–486
- 年龄检测
  - DeepFace仓库，302–305
  - TCS（塔塔咨询服务公司），305–309
  - TCS-HumAIn-2019，305–309
- AGI（通用人工智能），11
- AI（人工智能）
  - AGI（通用人工智能），11
  - ANI（狭义人工智能），11
  - 当前用途，4–5
- AI会议，19
- AI框架
  - Apache MXNet，49
  - Caffe2（用于快速特征嵌入的卷积架构），48
  - DeepMind，48
  - H2O，48
  - Keras，48
  - OpenAI，49
  - OpenCV，49
  - Paddle（百度），48
  - PyTorch（Facebook），48
  - Scikit-image，49
  - Scikit-Learn，47
  - TensorFlow（谷歌），47
- AI炒作周期，9
  - 期望膨胀的峰值，9
  - 生产力的高原期，9
  - 启蒙的斜坡，9
  - 技术触发，9
  - 幻灭的低谷，9
- AI指数报告（斯坦福），17
- AI Studio（百度），32
- AI寒冬，10，14
- Alexa，4
- AlexNet，15，118–119，125
- 阿里云，12
- AlphaFold，14，16–17
- AlphaGo，14，15–16
- Altera，24
- ALU（算术逻辑单元），614
- 亚马逊Alexa，4
- 亚马逊AWS机器学习，12
- 亚马逊QLDB（量子账本数据库），609–610
- Anaconda，32–33
- ANI（狭义人工智能），11
- ANN（人工神经网络），6，78–80，120–121
- 异常检测
  - 医疗欺诈检测，584
  - NAB（Numenta异常基准），584
  - 桑坦德客户交易预测挑战赛，584–585
  - 纺织品缺陷检测数据集，584
- Apache Cassandra，600
- Apache MXNet，49
- API（应用程序编程接口），640
- Apriori算法，55
- 数组，37
- 分类器，79
- 列表，36
- 人工神经元，121
- 关联，55
- Atom/Atom-IDE，30
- 增强现实，430
- 自编码器，157–161
- AutoML（自动化机器学习），框架
  - Auto-sklearn，106
  - AutoWEKA，106
  - H2O AutoML，107
  - MLBoX，107
  - TPOT（基于树的管道优化工具），106
  - TransmogrifAI，107
- Auto-Py-To-Exe，636–637
- Auto-sklearn，106
- AutoWEKA，106
- AWS（亚马逊网络服务），623–624
  - 比较，625–628
  - AWS机器学习，12
  - Azure，12

## B

BAAI（北京人工智能研究院），17

背景减除
- OpenCV 与，405–422
- PaddlePaddle 与，423–425
- PixelLib 与，425–426

反向传播，122

百度云，12

百度 Edgeboard AI，14

百度 Paddle，25

百度 Paddle（并行分布式深度学习），48

BeagleBone AI，14

BeautifulSoup 库，551

Bengio, Yoshua，119

伯克利，AI 资源，19

Binder，32

生物神经元，120

Bisson, Charles，266

Bledsoe, Woody，266

BNN（贝叶斯神经网络），192
- Google Colab 代码，192–193

人体姿态检测
- Gluon，455–456
- MediaPipe，459–460
- ML5JS，457–459
- OpenCV，455
- OpenPose，454–455
- PoseNet，456–457

bombe 密码破译机，5

脑肿瘤 MRI 图像，231

构建你自己的 AI 助手 101，540

## C

Caffe，25

Caffe2，25

Caffe2（用于快速特征嵌入的卷积架构），48

癌症检测，图像分类
- 脑肿瘤 MRI 图像，231
- ISIC（国际皮肤影像协作组织），227–228
- MoleCare，227
- 皮肤癌图像，227–228
- SkinVision，227
- UMSkinCheck，227

胶囊网络，163–165

C/C++，24–25

Cen, Kaiqi，266

质心，89

聊天机器人
- ChatterBot，530–532
- Transformers，532–535

化学计量学，555

胸部 X 光片，230

CIFAR-10，45

分类器数组，79

云端 AI，614，622
- AWS（亚马逊网络服务），623–624
- GCP（谷歌云平台），625
- IaaS（基础设施即服务），622
- 微软 Azure，624–625
- PaaS（平台即服务），622
- SaaS（软件即服务），622

云端 AI 服务提供商
- 阿里云，12
- 亚马逊 AWS 机器学习，12
- 百度云，12
- 谷歌云平台，12
- IBM 云，12
- 魔力象限，13
- 微软 Azure，12

云计算，614

聚类，55
- K-means 聚类，55
- 图像分割，394–396

簇，89

CNN（卷积神经网络），15，125。*另见* R-CNN（基于区域的卷积神经网络）
- 激活层，126
- AlexNet，129–140
- 架构，126
- 自编码器，157–161
- 胶囊网络，163–165
- 卷积层，126
- DenseNet，141–142
- Dropout 层，127
- EfficientNet，143–144
- 全连接层，127
- GoogLeNet，129–140
- 输入层，126
- 层可视化，165–173
- LeNet，129–140
- MobileNet，142–143
- 输出层，127
- 池化层，126
- ResNet，140–141
- 孪生神经网络，161–163
- U-Net，152–157
- VGG，140
- VGG16，144–150
- YOLO，144

CNTK（认知工具包），25

COCO（通用物体上下文数据集），45

计算机要求，23

混淆矩阵，66–67

容器，640

ConvNet。*见* CNN（卷积神经网络）

卷积神经网络，118

CopyAI，190

CORD（COVID-19 开放研究数据集挑战），588

Cortana，4

COVID-19 数据可视化与分析，585–588

CPU（中央处理单元）与 GPU 和 TPU 的比较，620
- 制造商，621

CRP（交叉递归图），577

CSV（逗号分隔值），42，60–61

CT（计算机断层扫描），227

CWI（数学与计算机科学中心），27

cx_Freeze，637

CycleGAN，467–468

Cython，638–639

声音分析，576–580

股票价格数据，563–565

股票价格预测，565–573

写作，544

## D

D2L（动手学深度学习），615

数据分析，544
- 分析，544
- 异常检测
    - 医疗欺诈检测，584
    - NAB（Numenta 异常基准），584
    - 桑坦德客户交易预测挑战，584–585
    - 纺织品缺陷检测数据集，584
- 化学计量学，555
- 收集，544
- COVID-19，585–588
- MSE（均方误差），558
- NIR（近红外）光谱分析，555
- NoSQL 数据库，599
- 预测性维护分析，580–583
- 回归，544–545
    - KerasClassifier，589–593
    - KerasRegressor，593–598
    - 线性回归，545–547
    - PLS（偏最小二乘）回归，554–563
    - SVR（支持向量回归），547–554
- SQL 数据库，599
- 时间序列分析
    - 季节性趋势分析，573–576

数据科学
- AI（人工智能）与，8
- 生命周期，8

数据科学家，544

数据可视化，COVID-19，585–588

数据库
- 不可变
    - Amazon QLDB（量子账本数据库），609–610
    - Immudb，608–609
- NoSQL 数据库，599
- SQL 数据库，599

数据集
- CIFAR-10，45
- COCO（通用物体上下文数据集），45
- 欧盟开放数据门户，46
- 金融时报市场数据，46
- 谷歌开放图像，46
- ImageNet，45
- Kaggle，46
- LFW（野外标记人脸），46
- Quandl，46
- UCI 机器学习库，45
- 英国数据服务，47
- 美国 Data.Gov，46
- 美国医疗保健数据，46
- 世界银行开放数据，47

DDPG（深度确定性策略梯度），94

决策树，7，73–76
- 随机森林，76–77

深度学习
- AI（人工智能）与，8
- GAN（生成对抗网络），466–467
    - 2D 到 3D，478–479
    - CycleGAN，467–468
    - ISR（图像超分辨率），475–478
    - Pix2Pix，474–475
    - PULSE，475
    - StyleGAN，469–474
- 神经风格迁移，479–484
- 目标检测与，351–354

深度学习工具箱（MATLAB），26

DeepFace 仓库，302–305

DeepFaceLap，322

Deeplearning4j，25

DeepMind，48
- AI 资源，19
- 代码披露，18
- WaveNet，487

DeepMind Lab，95

Deepnote，32

DeepSORT，目标跟踪与，386–389

DenseNet，125

深度估计
- 单目图像，426–428
- 立体图像，428–429

反序列化，68

台式计算机，23

Detectron2，图像分割与，394

Devlin, Jacob，187

披露分析，NLP，492

判别式，70

疾病检测，图像分类
- 胸部 X 光片，230
- 视网膜病变，229
- RSNA 颅内出血，231–232

DL（深度学习），117
- AlexNet，118–119
- EfficientNet，119
- GoogLeNet（Inception），119
- NN（神经网络），118
- ResNet，119
- VGG（视觉几何组），119

Docker，642–645

DQN（深度 Q 网络），94

无人驾驶汽车，5

## E

eBay，4

边缘 AI，12，614
- 96Boards AI，14
- 百度 Edgeboard AI，14
- BeagleBone AI，14
- 谷歌 Edge TPU TensorFlow 处理单元，13
- 基于英特尔和赛灵思的 AI，13
- 基于微控制器的 AI，13
- 基于 NVidia Jetson GPU 的 AI，13
- 基于树莓派的 AI，13

边缘计算，614
- 谷歌 Coral，647
- 树莓派，649–651
- TinyML，648–649

编辑器
- Anaconda，32–33
- Binder，32
- Deepnote，32
- Gesis Notebooks，32
- Paperspace Gradient，32

EfficientNet，119，125

Emgu CV，25

情绪检测
- DeepFace 仓库，302–305
- TCS（塔塔咨询服务公司），305–309
- TCS-HumanAI-2019，305–309

恩尼格玛密码机，5

集成学习，102–106
- 平均法，103
- 提升法，103

ESRL（地球系统研究实验室），574

欧盟开放数据门户，46

Haar 级联，267

TCS（塔塔咨询服务公司），305–309

TCS-HumanAI-2019，305–309

Web 应用，322–334

人脸识别，265
- 破解，334–335
- 人脸对齐，266
- 人脸检测
    - 人脸关键点，266–279
    - OpenCV，266–279
- 人脸特征提取，266
    - 节点，266
- 人脸匹配，266
- FaceNet（谷歌），301
- Face_Recognition 库，279–285
    - OpenCV 与，285–288
    - 基于 GUI 的系统，288–301
- 范式，266
- 人脸交换，309–310
    - DeepFaceLap，322
    - Face_Recognition 库，310–315
    - FaceSwap_Utils，319–320
    - Mediapipe，331
    - OpenCV，310–315
    - Simple_Faceswap，315–322
    - TensorFlow.js Facemesh，331

Facebook，4
- PyTorch，25

Facebook AI，19

Facemesh，331

FaceNet（谷歌），301

Face_Recognition 库，274–285

## F

人脸检测，265
- 年龄检测，302–305
    - DeepFace 仓库，302–305
- 情绪检测，302–305
- 人脸关键点，266–279
- 人脸交换，309–310
    - DeepFaceLap，322
    - Face_Recognition 库，310–315
    - OpenCV，310–315
    - Simple_Faceswap，315–322
- 性别检测，302–305
- 人脸交换，310–315
    - OpenCV 与，285–288
- FaceSwap_Utils，319–320

Fast R-CNN，339

Faster R-CNN，339

FDA（柔性判别分析），69

联邦学习，图像分类，232–233

FFN（前馈神经网络），190–191

第五代项目，10

金融时报市场数据，46

Fitness AI，190

for 循环，35，36

FPGA（现场可编程门阵列），24
- MATLAB，26

Frost, Nicholas，164

## G

Gabor, Dennis，257

Gabor 滤波器，257–262

GAN（生成对抗网络），465，466–467
- 2D 到 3D，478–479
- CycleGAN，467–468
- ISR（图像超分辨率），475–478
- Pix2Pix，474–475
- PULSE，475
- StyleGAN，469–474

GCP（谷歌云平台），625
- 比较，625–628

GEEKSFORGEEKS 用 Python 构建个人语音助手，541

性别检测
- DeepFace 仓库，302–305
- TCS（塔塔咨询服务公司），305–309
- TCS-HumanAI-2019，305–309

通用 AI，11

Gensim，493–494
- 库安装，499–500

Gesis Notebooks，32

Girshick, Ross，338，339

GitHub
- 通过迁移学习实现高质量单目深度估计，426
- 图像分类与，248–249
- Immudb，609
- PySimpleGUI-COVID19 项目，588
- 仓库，248

Gluon
- 人体姿态检测，455–456
- 目标检测，363–364，376
- 目标跟踪，389

Gluon CV，图像分割与，394

GNN（图神经网络），18，191
- SuperGlue，192

围棋，15–16

Go 编程语言，26

AI/深度学习之父，119

谷歌，4

## H

H2O, 48
H2O AutoML, 107
Haar级联，人脸检测, 267
手势检测
- OpenCV与, 434–452
- TensorFlow.js, 452–453
HAR（人类活动识别）, 434
- 声音分析, 576
硬件
- GPU（图形处理单元）, 613
- TPU（张量处理单元）, 613
硬件工具, 23–24
何恺明, 119
医疗保健欺诈检测, 584
Healthcare.ai, 541
Hello World, 34–35
辛顿，杰弗里, 14, 15, 118, 119, 164
直方图, 63–64
如何将你的电脑变成贾维斯, 541
人体姿态检测, 433
人体姿态估计, 433
休比，克莱夫·罗伯特, 543

I

IaaS（基础设施即服务）, 622

IBM Cloud, 12

IBM深蓝击败加里·卡斯帕罗夫, 14

IBM Quantum Composer, 654

IBM Watson在《危险边缘》节目中, 14

IDE（集成开发环境）
- AI Studio（百度）, 32
- Atom / Atom-IDE, 30
- VS Code（Visual Studio Code）, 31
- Google Colaboratory, 31
- Jupyter, 31
- Kaggle Notebook, 31–32
- Notepad++, 30
- PyCharm, 30
- Spyder, 30
- Sublime Text, 30
- TextPad, 30

IDLE（集成开发与学习环境）, 28
- 编辑器, 29
- 命令行, 29

if else语句, 36
if语句, 36
ILSVRC（ImageNet大规模视觉识别挑战赛）, 118

图像分类, 202
- 准确率, 202
- 癌症检测
  - 脑肿瘤MRI图像, 231
  - ISIC（国际皮肤影像协作组织）, 227–228
  - MoleCare, 227
  - 皮肤癌图像, 227–228
  - SkinVision, 227
  - UMSkinCheck, 227
- CT（计算机断层扫描）, 227
- 自定义训练模型, 209–227
- 疾病检测
  - 胸部X光片, 230
  - 视网膜病变, 229
  - RSNA颅内出血, 231–232
- 联邦学习, 232–233
- 图像处理
  - Gabor滤波器, 257–262
  - 图像着色, 255
  - 图像修复, 253–255
  - 图像拼接, 250–252
  - 图像超分辨率, 256–257
- 推理, 202–203
- Keras库与, 203–204
- MRI（磁共振成像）, 227
- 预训练模型, 203–209
- TensorFlow库与, 203–204
- 训练, 202–203
- 迁移学习, 202, 209–227
- 基于Web的, 233–234
  - Streamlit, 部署, 249–250
  - Streamlit, GitHub与, 248–249
  - Streamlit库, 234–242
  - Streamlit网络摄像头与, 242–248
  - 网络摄像头, 206–207

图像处理, 201
- CNN与, 201
- Gabor滤波器, 257–262
- 图像着色, 255
- 图像修复, 253–255
- 图像拼接, 250–252
- 图像超分辨率, 256–257

图像分割, 202
- Detectron2, 394
- Gluon CV, 394
- 图像实例分割, 389
- 图像语义分割, 389
- K-means聚类与, 394–396
- PixelLib, 389–394
- 分水岭算法, 396–405

ImageNet, 45, 118
- ILSVRC（ImageNet大规模视觉识别挑战赛）, 118
- 图像分类, 119
- ImageNet大规模视觉识别挑战赛, 15

模仿游戏（图灵测试）, 5–6
- *模仿游戏*, 5

Immudb, 608–609

不可变数据库
- Amazon QLDB（量子账本数据库）, 609–610
- Immudb, 608–609

伦敦帝国理工学院, 4–5

Inception（GoogLeNet）, 119

英特尔和基于Xilinx的AI, 13

中间神经元, 121

IoT（物联网）, 614

iPhone, Siri, 4

IPU（智能处理单元）, 24, 621
- Graphcloud, 621
- IPU-M2000, 621

iPython, 28

ISIC（国际皮肤影像协作组织）, 227–228

ISR（图像超分辨率）, 475–478

## J

J.A.R.V.I.S.（一个相当非常智能的系统）, 534–540
- 如何将你的电脑变成贾维斯, 541

Java
- Deeplearning4j, 25
- Weka, 25

詹宁斯，肯, 14

琼斯，迈克尔, 266

JPython, 300

Julia编程语言, 26

Jupyter, 28, 31

## K

K8s（Kubernetes）, 614

Kaggle, 46, 228
- COVID-19开放研究数据集挑战赛（CORD）, 588
- 预测性维护分析, 580–581
- 手语检测, 452–453

Kaggle Notebook, 31–32

卡斯帕罗夫，加里, 14

Keras, 25, 48
- 神经风格迁移, 479
- SimpleRNN, 176
- 包装类, 588–598

Keras U-Net, 155–156

KerasClassifier, 589–593

KerasRegressor, 593–598

K-means聚类, 7, 55, 89–91
- 图像分割与, 394–396

K-NN（K近邻）, 77–78

诺尔斯，西蒙, 24

克里热夫斯基，亚历克斯, 15, 118

Kubernetes（K8S）, 639–642

## L

笔记本电脑, 23

LazyPredict, 111–115

LDA（线性判别分析）, 69–70

最小二乘拟合, 80

勒丘恩，杨, 118, 119

词形还原, 495–497

LeNet, 118, 125

Leon, 540

词法分析, NLP, 492

LFW（野外标记人脸）, 46

李飞飞, 118

莱特希尔，詹姆斯, 10

莱特希尔报告, 10

线性回归, 545–547

列表, 36
- 数组, 36

LOESS（局部估计散点图平滑）, 573–574

逻辑回归, 81–82

循环, 35
- for, 35
- while, 36

LSTM（长短期记忆）, 174, 176
- 门控循环单元, 177
- LSTM经典网络, 177
- 带注意力的LSTM, 177
- 乘法LSTM, 177
- 窥孔连接, 177
- 用途, 177

## M

机器学习, 54. *另见* ML（机器学习）
- 对抗性机器学习, 484–486
- 机器翻译, NLP, 522–523

Mask R-CNN, 339

数学库, 39

数学，AI（人工智能）与, 8

MATLAB
- 深度学习工具箱, 26
- 预测性维护工具箱, 26
- 强化学习工具箱, 26
- 统计与机器学习工具箱, 26
- 文本分析工具箱, 26

Matplotlib, 28

矩阵图, 63–64

莫兹利，唐纳德, 196

麦卡锡，约翰, 4, 6

麦卡洛克，沃伦, 120

Mediapipe, 331

MediaPipe, 人体姿态检测, 459–460

MELISSA，一个可爱的虚拟助手, 541

Mesh R-CNN, 339

元学习, 195–196

MFCCs（梅尔频率倒谱系数）, 577

基于微控制器的AI, 13

微软
- AI资源, 19
- Cortana, 4
- Microsoft Azure, 12, 624–625
  - 比较, 625–628
- Microsoft SQL Server数据库, 599

MIDI（乐器数字接口）, 486

明斯基，马文, 6

MIT, AI资源, 19

米切尔，汤姆, 54

ML（机器学习）, 6–7, 53–54
- AI（人工智能）与, 8
- 类别, 54–55
  - LDA（线性判别分析）, 69–70
  - 强化学习, 55
  - 半监督学习, 54–55
  - 监督学习, 54
  - 无监督学习, 54

ML5JS, 人体姿态检测, 457–459

MLBOX, 107

ML.NET, 25

MLPACK库, 25

移动AI应用, 651–653

MobileNet, 125

MobileNet SSD, 351–352

MoleCare, 227

MongoDB, 600

MongoDB Atlas, 602–608

运动神经元, 121

MRI（磁共振成像）, 227
- 脑肿瘤图像分类, 231

MSE（均方误差）, 558

MSFT股价, 564–565

多层感知机, 79

音乐生成, 486–489

Mycroft, 540

MySQL数据库, 599

## N

NAB（Numenta异常基准）, 584

朴素贝叶斯, 7

朴素贝叶斯分类, 67–69

NAN（非数字）, 61

弱人工智能, 11

Nbconvert, 635–636

Netflix, 4

神经NLP, 492

神经风格迁移, 479–484
- 对抗性机器学习, 484–486
- QR（快速响应）码, 524–526
- 音乐生成, 486–489
- 问答
  - J.A.R.V.I.S., 534–540
  - Transformers, 532–535
- 语义分析, 492
  - SpaCy, 493
- 统计NLP, 492
- 符号NLP, 492
- 句法分析, 492
- 文本生成, 510–515
- 语音转文本, 517–521
- 文本转语音, 515–517
- 文本情感分析, 508–510
- 文本摘要, 494–508
  - TextBlob, 494
  - NLTK（自然语言工具包）, 492–493
- 资源, 540–541
- Transformers, 532–535
- 披露分析, 492
- DOCX文件, 527–529
- Google Colab代码, 192–193
- Gensim, 493–494
- 词元, 495
- 词形还原, 495–497
- 词法分析, 492
- 机器翻译, 522–523
- 神经NLP, 492
- NLTK（自然语言工具包）, 492–493
- OCR（光学字符识别）, 523–524
- PDF文件, 527–529
- 语用分析, 492

神经元, 120
- 人工神经元, 121
- 中间神经元, 121
- 运动神经元, 121
- 感觉神经元, 121

纽厄尔，艾伦, 6

吴恩达, 544

NIR（近红外）光谱分析, 555

NIRPY Research, 555–556

NLKT（自然语言工具包）, 183–187

NLP（自然语言处理）, 17, 183–187, 491–492
- 聊天机器人
  - ChatterBot, 530–532
- 资源, 540–541

NN（神经网络）, 6, 78–80
- ANN（人工神经网络）, 6, 78–80, 120–125
- BNN（贝叶斯神经网络）, 192
- CNN（卷积神经网络）, 125
  - 激活层, 126
  - AlexNet, 129–140
  - 架构, 126
  - 自编码器, 157–161
  - 胶囊网络, 163–165
  - 卷积层, 126
  - DenseNet, 141–142
  - Dropout层, 127
  - EfficientNet, 143–144
  - 全连接层, 127

AI资源, 19
FaceNet, 301
Google Assistant, 4
Google Cloud, 5
Google Cloud BigTable, 600
Google Cloud Platform, 12
Google Colab, 206
神经风格迁移, 479
TPU（张量处理单元）, 619
Google Colaboratory, 31
Google Coral, 647
Google DeepMind, 15
Google Edge TPU TensorFlow处理单元, 13
Google Health, 4
Google Open Images, 46
GoogLeNet（Inception）, 119, 125
GPT-2（生成式预训练Transformer 2）, 534
GPU（图形处理单元）, 24, 119, 613, 614
- 与CPU和TPU的比较, 620
- 硬件, 613
- 制造商, 621
MATLAB, 26
NVidia GeForce RTX 3080 GPU, 614–616
梯度下降, 122
Graphcloud, 621
格里塞默，罗伯特, 26
雷诺集团, 5
GRU（门控循环单元）, 174
基于GUI的人脸识别系统, 288–289
JPython, 300

Pyforms, 301
PyQt, 301
Pyramid, 301
PySimpleGUI, 288–300
Python GTK+ 3, 301
Pywevbiew, 301
Tkinter, 300
WxPython, 300

## O

目标检测，202，337–338
- 算法，340
- 自定义训练模型
    - Gluon，376
    - ImageAI，376
    - OpenCV，369–372
    - TensorFlow，376
    - YOLO，372–376
- 神经网络（NNs）
    - R-CNN（基于区域的卷积神经网络），338–339
    - SSD（单次检测器），338，340–341
    - YOLO（你只需看一次），338，339
- 预训练模型
    - Colab（Google），OpenCV，364–368
    - 深度学习与，351–354
    - Gluon库与，363–364
    - ImageAI与，355–357
    - MaskRCNN与，357–363
    - OpenCV，341–346，351–354
    - ResNet，367
    - TensorFlow与，354
    - YOLO，346–351

目标跟踪
- DeepSORT与，386–389
- 距离检测与，377–382
- Gluon，389
- 目标尺寸与，377–382
- OpenCV与
    - 多目标跟踪，384–386
    - 单目标跟踪，382–384
    - 网络摄像头焦距，379
- YOLOv4与，386–389

单样本学习，162
Open Assistant，541
开源语音助手
- 项目，541
OpenAI，49
- 代码披露，18
- GPT-3发布，14，16
OpenAI Gym，95

OpenCV，25，49
- 背景减除与，405–422
- 人体姿态检测，455
- 人脸检测，266–279
- 人脸交换，310–315
- Face_Recognition库，285–288
- 手势检测，434–452
- MobileNet SSD，351–352
- 目标检测与，351–354
- 目标跟踪
    - 多目标跟踪，384–386
    - 单目标跟踪，382–384
- 分水岭图像分割，396–405

OpenNN，25
OpenPose，人体姿态检测，454–455
Oracle数据库，599
Otherside AI，190

## P

PaaS（平台即服务），622
代码打包
- Auto-Py-To-Exe，636–637
- cx_Freeze，637
- Cython，638–639
- Docker，642–645
- Kubernetes，639–642
- Nbconvert，635–636
- PIP，647
- Py2app，636
- Py2Exe，636
- Pyinstaller，635

PaddleHub，神经风格迁移，482–483
PaddlePaddle
- 背景减除与，423–425
- 神经风格迁移，480
Pandas，28
Paperspace Gradient，32
PCA（主成分分析），70–73
期望膨胀的峰值（技术成熟度曲线），9
个人助手开源项目，541
- Gluon动作检测，461
Philosopher AI，190
- 人体姿态检测，433
PIFuHD项目，478–479
- 人体姿态估计，433
Pike, Rob，26
- 关键点，433
PIL库，274
- MPII人体姿态数据集，434
PIP，647
- 透视n点问题，433
Pitts, Walter，120
- 手语检测，452–453
Pix2Pix，474–475
- VGG姿态数据集，434
PixelLib
- PoseNet，人体姿态检测，456–457
- 背景减除与，425–426
- PostgreSQL数据库，599
- 图像分割与，389–394
- 语用分析，NLP，492
生产力的平台期（技术成熟度曲线），9
预测性维护分析，580–583
绘图，40
预测性维护工具箱（MATLAB），26
PLS（偏最小二乘法）
- 打印语句，35
- 回归，554–563
- 编程语言流行度，27
- 化学计量学，555
Project Malmo，95
姿态检测，433
- PULSE（通过生成模型的潜在空间探索进行照片上采样），475
- 人体姿态检测
    - Gluon，455–456
    - Py2app，636
    - MediaPipe，459–460
    - Py2Exe，636
    - ML5JS，457–459
    - PyAudio库，517–518
    - OpenCV，455
    - PyCaret，109
    - OpenPose，454–455
    - 演示，110
    - PoseNet，456–457
    - PyCharm，30
    - 剑桥-帝国理工APE（动作-姿态-估计）数据集，434
    - Pyforms，301
    - COCO关键点挑战，434
    - Pyinstaller，635
    - 手势
        - PyQt，301
        - OpenCV与，434–452
        - Pyramid，301
        - TensorFlow.js，452–453
        - PySimpleGUI，288–300
        - 人体活动检测
            - 跑步，290–291
            - Action AI，461
PySimpleGUI-COVID19项目，588
Python
- 下载，28
- IDLE（集成开发与学习环境），28
- 编辑器，29
- shell，29
- 安装，28–29
- 开源框架，25
- SciPy库
    - iPython，28
    - Jupyter，28
    - Matplotlib，28
    - Nose，28
    - Numpy，28
    - Pandas，28
    - SciPy，28
    - SymPy，28
- van Rossum, Guido，27
Python数据库，SQLite3，601
Python GTK+ 3，301
PyTorch（Facebook），25，48
Pywevbiiew，301

## Q

QDA（二次判别分析），69
QGNNs（量子图神经网络），192
Qiskit，654
QLDB（量子账本数据库），609–610
Q学习
- 矩阵，96–97
- Q_Utils.py，98–99
- 状态，95
Quandl，46
量子AI，653–657
- IBM Quantum Composer，654
- 量子计算机，653
问答
- J.A.R.V.I.S.，534–540
- Transformers，532–535

## R

R编程语言，26
随机森林，76–77
树莓派，649–651
基于树莓派的AI，13
RBF（径向基函数），547
R-CNNs（基于区域的卷积神经网络），338–339
- Fast R-CNN，339
- Faster R-CNN，339
- Mask R-CNN，339
- Mesh R-CNN，339
RDA（正则化判别分析），69
回归，544–545
- KerasClassifier，589–593
- KerasRegressor，593–598
- 线性回归，545–547
- PLS（偏最小二乘法）回归，554–563
- SVR（支持向量回归），547–554
回归
- 最小二乘拟合，80
- 逻辑回归，81–82
- 非线性回归，81
强化学习工具箱（MATLAB），26
ResNet，119，125
资源，19–21
视网膜病变，229
RL（强化学习），55，93–95
- DDPG（深度确定性策略梯度），94
- DeepMind Lab与，95
- DQN（深度Q网络），94
- 环境，94
- 游戏，94
- 自然语言处理，95
- OpenAI Gym，95
- 策略，94
- Project Malmo，95
- Q学习，95–102
- 奖励，94
- 机器人学，94
- SARSA（状态-动作-奖励-状态-动作），94
- 状态，94
- 价值，94
RNNs（循环神经网络），173
- GRU（门控循环单元），174
- LSTM（长短期记忆网络），174，176–183
- 多对多，174
- 多对一，174
- NLKT（自然语言工具包），183–187
- NLP（自然语言处理），183–187
- 一对多，174
- 一对一，174
- 普通RNN，175–176
ROIs（感兴趣区域），338
Rosenblatt, Frank，14，122
RSNA颅内出血，231–232
RUL（剩余使用寿命），580–583
Rutter, Brad，14

## S

SaaS（软件即服务），622
Sabour, Sara，164
Samuel, Arthur，6，54
Santander客户交易预测挑战，584–585
SARSA（状态-动作-奖励-状态-动作），94
Scikit-image，49
Scikit-image库，分水岭图像分割，396–405
Scikit-Learn，25
SciPy，28
SciPy库
- iPython，28
- Jupyter，28
- Matplotlib，28
- Nose，28
- Numpy，28
- Pandas，28
- SciPy，28
- SymPy，28
季节性趋势分析，573–576
Sedol, Lee，15
选择，35
语义分析，NLP，492
半监督机器学习，54–55
- 聚类，91
- 连续性，91
- 生成模型，92
- 基于图的方法，92
- 启发式方法，92
- 互联网内容分类，92
- 低密度分离，92
- 流形，91
- 蛋白质序列分类，92
- 语音分析，92
感觉神经元，121
SEQUEL（结构化英语查询语言），599
序列化，68
SHARK库，25
孪生网络，301
孪生神经网络，161–163
手语检测，452–453
Simon, Herbert，6
Simonyan, Karen，119
Simple AI Chatbot，541
Simple_Faceswap，315–322
Siri，4
皮肤癌图像，227–228
SkinVision，227
启蒙的斜坡（技术成熟度曲线），9
软件工具，24–27
胞体，120
声音分析，576
- CRP（交叉递归图），577
- HAR（人体活动识别），声音分析，576
- MFCCs（梅尔频率倒谱系数），577
- SoundDevice库，577
- STFT（短时傅里叶变换），578
SoundDevice库，577
SpaCy，493
- 库安装，494–495
语音转文本，NLP文本生成，517–521
Spotify，4
Spyder，30
SQL（结构化查询语言），599
SQL数据库，599
- Microsoft SQL Server数据库，599
- MySQL数据库，599
- NoSQL比较，599
- Oracle数据库，599
- PostgreSQL数据库，599
- SQLite3，601
SSD（单次检测器），340–341
标准输出，34
斯坦福大学，AI资源，19
AI现状报告（剑桥），17
统计NLP，492
统计与机器学习工具箱（MATLAB），26
Statsmodel库，82–83
STL，574

STFT（短时傅里叶变换），578
STL（季节性、趋势、低通），573–574
股票价格数据，563–565
股票价格预测，565–573
StyleGAN，469–474
Sublime Text，30
超级AI（超级智能），11
SuperGlue，192
监督式机器学习，54
分类
    类别，55
    特征，55
    参数，55
朴素贝叶斯分类，67–69
回归
    最小二乘拟合，80
    逻辑回归，81–82
    非线性回归，81
Scikit-Learn数据集，56
支持向量机，56
    混淆矩阵，66–67
支持向量机（SVM），56
Sutskever, Ilya，15，118
SVM（支持向量机），7，338
    分类，57–58
    数据点，57
    鸢尾花数据集，58–59
    教程，57
Svm2.py，60
Svm3.py程序，60
Svm4.py，61–62
SVR（支持向量回归），547–554
SwiftKey，4
Switch Transformer，17
符号NLP，492
SymPy，28
句法分析，NLP，492
Szegedy, Christian，119

## T

tanh，175–176
技术奇点，11
技术成熟度曲线（炒作周期），9
TensorFlow（谷歌），25，47
TensorFlow.js，手势检测，452–453
TensorFlow.js Facemesh，331
文本分析工具箱（MATLAB），26
文本生成，NLP，510–515
    语音转文本，517–521
    文本转语音，515–517
文本转语音，NLP文本生成，515–517
TextBlob，494
纺织品缺陷检测数据集，584
TextPad，30
Thompson, Ken，26
时间序列分析
    季节性趋势分析，573–576
    声音分析，576–580
    股票价格数据，563–565
    股票价格预测，565–573
    Streamlit库，569–573
TinyML，648–649
Tkinter，300
Toon, Nigel，24
TPOT（基于树的管道优化工具），106
TPU（张量处理单元），613，618
    与CPU和GPU的比较，620
    Google Colab，619
    硬件，613
    制造商，621
迁移学习，262
Transformer模型
    ALBERT，187–189
    BERT（来自Transformer的双向编码器表示），187–189
    GPT-3（生成式预训练Transformer），189–190
    Switch Transformer，190–191
Transformer模型，GPT-2（生成式预训练Transformer 2），534
TransmogrifAI，107
幻灭低谷（炒作周期），9
Turing, Alan，5，14
图灵测试（模仿游戏），5–6
孪生神经网络，162

## U

UCI机器学习库，45
UI（用户界面），640
UK Data Service，47
UMSkinCheck，227
U-Net，152–157
    Keras U-Net，155–156
无监督式机器学习，54
    K-means聚类，89–91
US Data.Gov，46
US Healthcare Data，46

## V

van Rossum, Guido，27
标准RNN，175–176
Vapnik, Vladimir Naumovich，57
变量，34–35
VGG（视觉几何组），119，125
Viola, Paul，266
VM（虚拟机），622
VS Code（Visual Studio Code），31

## W

分水岭图像分割，396–405
WaveNet，487
基于Web的AI
    Django，629
    Flask，629–634
    ML5.js库，634
    Streamlit，634
    TensorFlow.js库，634
基于Web的人脸检测，换脸，322–334
基于Web的图像分类，233–234
    Streamlit库，234–242
    部署，249–250
    GitHub与，248–249
    网络摄像头与，242–248
网络摄像头，206–207
    焦距，379
Weka，25
while循环，36
Wit.Ai，540
Wolf, Helen Chan，266
Wolfram MathWorld，81
世界银行开放数据，47
WxPython，300

## X–Y–Z

Xilinx，24
XPlenty，600
YOLO（你只看一次），125，339
YOLOv4，目标跟踪与，386–389
Zisserman, Andrew，119

# WILEY 最终用户许可协议

请访问 www.wiley.com/go/eula 获取Wiley电子书最终用户许可协议。
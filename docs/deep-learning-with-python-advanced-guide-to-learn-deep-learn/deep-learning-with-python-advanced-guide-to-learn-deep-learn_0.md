
![](img/cover1.jpeg)

![](img/Image00000.gif)

© 版权所有 2021 - 保留所有权利。

未经作者或出版商直接书面许可，不得复制、转载或传播本书所含内容。

在任何情况下，出版商或作者均不对因本书所含信息直接或间接造成的任何损害、赔偿或金钱损失承担任何责任或法律责任。

法律声明：

本书受版权保护。仅供个人使用。未经作者或出版商同意，不得修改、分发、销售、使用、引用或转述本书的任何部分或内容。

免责声明：

请注意，本文档所含信息仅供教育和娱乐目的。已尽一切努力提供准确、最新、可靠、完整的信息。不声明或暗示任何类型的保证。读者承认作者不提供法律、财务、医疗或专业建议。本书内容源自多种来源。在尝试本书概述的任何技术之前，请咨询持证专业人士。

阅读本文档即表示读者同意，在任何情况下，作者均不对因使用本文档所含信息而造成的任何直接或间接损失负责，包括但不限于错误、遗漏或不准确之处。

# 目录

### ![](img/Image00001.jpg)

《Python 深度学习》

从 A 到 Z 全面学习 Python 深度学习领域的初学者指南

引言

本书内容

第 1 章 : Python 基础

Python 数据类型

Python 字符串

Python 列表

Python 元组

第 2 章 : Python 高级编程

If 语句

Python 用户输入与循环

Python Input()

Python 循环

Python 函数

Python 类

第 3 章 : 什么是深度学习？

人工智能

机器学习

深度学习

线性回归

第 4 章 : 商业中的人工智能

商业中的 AI

客户服务中的 AI

零售业务中的 AI

医疗保健中的 AI

金融中的 AI

第 5 章 : 深度学习的实际应用

自动驾驶汽车

自然语言处理

为无声电影添加声音

文本生成

预测地震与检测脑癌

深度学习的未来

第 6 章 : 人工神经网络

神经网络能做什么？

基本结构

卷积神经网络

使用 Keras 实现

第 7 章 : 使用 Keras 进行深度学习

数据加载

第 8 章 : 深度学习应用

社交媒体情感分析器

Detectron

Project Debater

肺癌检测

图像放大

IBM Watson

第 9 章 : 深度学习的伦理影响

失业问题

不平等

人性

虚假信息

AI 与恶人

种族主义机器人

邪恶

第 10 章 : 深度学习的缺点

深度学习的劣势

开发

数据

透明度问题

数据隐私

结论

资源

《Python 深度学习》

学习 Python 深度学习的简单有效技巧

引言

第一章 : 深度学习简介

深度学习如何工作？

什么是深度学习神经网络？

深度学习方法

深度学习应用

深度学习的挑战与局限

机器学习 vs. 深度学习

简史

第二章 : Python 与深度学习

深度学习的顶级 Python 库

第三章 : 神经网络概览

神经网络应用

深度学习能做什么的示例

神经网络的要素

前馈网络

多元线性回归

梯度下降

逻辑回归

第四章 : 深入探讨循环神经网络和 LSTM

更多关于前馈网络

循环神经网络

时间反向传播 (BPTT)

长短期记忆单元 (LSTM)

捕获远程依赖和多样化时间尺度

第五章 : CNN 与图像处理入门

图像作为 4D 张量

卷积的定义

卷积神经网络如何工作？

最大池化/下采样

第六章 : 深度强化学习入门




## Python 深度学习

### 从零开始学习 Python 深度学习领域的全面入门指南

#### 本杰明·史密斯

## 引言

我并非天生就是技术型人才。有些人天生就对某些事物有倾向性。有些人被艺术吸引，而另一些人则被科技吸引；有些人则拥有演讲天赋。我一样都没有。是的，我必须承认这一点。我无法想象自己长大后会做什么。我确实想过自己会加入技术人群，但直到高中，我仍然犹豫不决。我最喜欢的领域是市场营销，所以我开始学习这个。我喜欢销售东西。

有一次，我得到了一份为一家新公司销售牙刷的工作，这家公司旨在牙刷界闯出名堂。这是一把外观精美、握感良好的牙刷。它在嘴里感觉柔软，并有助于产生泡沫。所以，我认为人们会买它，因为这把牙刷有这么多优点。我认为人们在其他地方找不到它，无论他们怎么努力。我订购了大约 30,000 把牙刷，并在两天内收到了货。我选择了加利福尼亚州的一个小镇来销售这些牙刷，认为那个镇上的人可能无法通过正常的分销和供应链轻易获得该产品。

于是，有一天我准备好车，开始开车去那个小镇。太阳从地平线上的云层中升起，光芒四射。我喜欢那景象。风从北向南吹，让我脊背发凉。我需要行驶的总距离是 50 英里，所以没什么好担心的。我有充足的时间。我的目标是拜访镇上所有的超市老板来推销我的产品。我确信第一次拜访就能卖出产品。




一切都很顺利，除了天气突然变坏。地平线上再次乌云密布，它们像公牛一样狂怒。风疯狂地吹着。它将树木连根拔起，并迫使我开得非常慢。我缓慢前行，直到风暴平息。倾盆大雨现在结束了，但风仍在以前所未有的方式吹着。风已变成凉爽的微风，我喜欢这景象。几分钟后，我到达了小镇。我在那里待了一整天，试图销售产品。我只预订了 5000 支牙刷的订单，而且还是赊账。花了大约三个月才卖完全部牙刷库存。我极度失望，至少可以这么说。我一直在思考失败背后的原因。最大的错误是缺乏关于我所针对市场的连贯有序的数据。我不知道客户是谁，也不知道他们的需求是什么。我不了解该地区的需求，例如客户正在寻找什么品牌，以及他们遇到了什么问题。这让我对定向营销活动产生了真正的好奇。我知道我可以通过在线方式接触到客户，这就是我所做的。我创建了一个网站并推出了产品。我仔细优化了它，但无济于事。我的销售额在很大程度上有所提高，但仍未达到我想象或计划的水平。

有一天，我了解了深度学习神经网络及其在定向营销活动中的作用。从那天起，我开始学习它，并学习如何对产品销售产生影响。深度学习神经网络对销售量的影响让我着迷。我喜欢这一点，当我学会它时，我惊讶地看到该模型如何通过在线搜索和社交媒体收集潜在客户的数据。我能够发起高度定向的销售活动，有一天我能够在一天内卖完所有库存。

## 本书内容

本书包含大量关于深度学习神经网络的信息。我试图从广泛的角度探讨这个主题，以便您在读完本书时能获得大量信息。我将本书分为不同的章节，每章讨论深度学习的一个独特角度。让我们看看本书有什么内容。

第一章涉及 Python 的基础知识。我将从讨论不同的 Python 数据类型开始本章，例如字典、集合、字节、字符串、整数、浮点数、列表和元组。我将向您演示每种类型，例如如何在编码中使用它们以及可能的结果是什么。在下一节中，我将解释如何分析 Python 字符串。我提供字符串的示例以及编写和在代码中使用它们的方法。建议您在操作系统上下载并安装 Python 3，以便您可以在 Python 终端中练习代码。在下一节中，我将详细解释字符串方法。本书的下一节是关于 Python 列表。Python 中的列表是编程最重要的特性，因为您可以使用它们做很多事情，例如打包客户信息或商店中的文章。您可以创建列表来填充无限数据。创建后，您可以随时更新它们。您可以通过将列表中的一个项目替换为另一个来修改它们。

下一节包含关于 Python 元组的信息。我解释如何创建元组并在程序中使用它。列表和元组之间的基本区别在于您不能修改或更新元组。一旦创建它，您就不能对它做任何其他事情。我将为您提供一种详细的方法，通过将元组转换为列表、更新它们，然后将它们转换回列表来更改元组的值。本章以解释各种元组方法结束。

然后本书专注于高级 Python 编码。我将解释一些高级 Python 特性，例如 Python if 语句。if 语句表示代码中存在条件。Python 检查条件是否为真并得出结果。条件可以像两个数学数字之间的不等式一样简单。本章的下一节涉及用户输入和循环。当我们创建一个需要用户输入的简单 Python 程序时，我们需要添加一些便于用户输入的特殊函数。这个函数最好的地方是它使你的程序看起来具有交互性。我在本章中给出了几个例子。有一个鹦鹉程序，它重复用户给它的任何输入。我还将解释什么是 Python 循环。

此外，我将创建一个列表，然后使用 for 循环遍历列表中的所有项目。然后轮到 while 循环。我将解释 while 循环在视频游戏或程序中扮演的重要角色。

我将解释函数以及如何定义函数。您将了解函数中的参数是什么，以及如何定义或使用参数。我将解释不同类型的参数，例如默认参数和位置参数。我在本章中给出了几个例子来解释 Python 函数是如何操作的以及它们有多有用。您只需创建一次函数，之后就可以通过调用该函数多次使用它。我将解释如何进行函数调用。我还将解释沿途可能出现的不同类型的错误。

正是 Python 类特性使 Python 成为面向对象的编程。我将在本节中解释如何使用此特性对对象建模。我将创建不同的对象，例如摩托车。Python 类可用于创建复杂的程序，例如摩托车展厅的软件，您可以在本书中找到。您将能够复制代码并根据需要进行编辑。包含前两章的原因是为了刷新您对 Python 的知识。即使您是 Python 新手，我也试图清晰地包含几乎所有基本和高级概念，以便您了解 Python 的工作原理以及如何使用这种语言构建可操作的程序。

本书的第三章侧重于深度学习的概念。我将解释三个在某种意义上相互关联的基本概念。我将解释什么是人工智能，以及如何通过实施和使用它来为您的业务带来杠杆。人工智能以多种方式改变了世界，从自动驾驶汽车到运行我们家庭的自动化机器。下一节包含对机器学习概念的解释。之后，我将继续讨论深度学习的概念。深度学习与机器学习略有不同，因为它通过自己的经验学习。每次经历后，它都会改进自己。这就是它每次面对挑战时变得更好的方式。我将使用几个例子来解释这个概念。下一节包含关于神经网络功能的信息。我将解释它的工作原理，并使深度学习系统像人脑一样工作。本章的最后一节侧重于线性回归；那是神经网络的一种学习技术。



本书第四章聚焦于人工智能在商业领域的作用。我将阐述人工智能如何在全球范围内变革商业运营。首先需要人工智能的领域是客户服务。电子商务和全球市场的兴起正在彻底改变客户服务的传统运作模式。你必须全天候在线以满足全球客户的需求。一种方式是雇佣三到四名员工轮班工作，如早班、晚班和夜班；另一种方式则是部署一套人工智能系统来解答查询，且不会显露丝毫疲态。最佳方案是将人工智能系统与人工客服相结合，这样复杂查询可转交人工处理，而常规查询则由聊天机器人应对。

同样，人工智能可用于呼叫中心以解答常见的客户咨询。另一个需要人工智能的领域是零售业。你可以为零售门店购买或开发人工智能系统。人工智能将作为销售机器人助你推销产品。你无需雇佣人工来完成这项工作，而是可以将认知挑战性强且复杂的任务分配给人类。人工智能可通过分析顾客购买行为来促进销售。它能筛选顾客的在线搜索记录，扫描他们在社交媒体上的讨论内容，以及他们关注的广告类型。利用这些数据，人工智能系统可以精准定位潜在客户，从而提升你的销售额。

人工智能可以护士的形式应用于医疗保健领域，并用于汇编关键的患者数据。你可以部署人工智能来收集患者数据，例如患者所患疾病、服用的药物以及康复所需天数。这些数据可用于改进未来的患者治疗方案。你可以推荐对治疗该疾病效果最显著的药物。本章最后一节讨论了人工智能在金融领域的作用。金融机构可依赖人工智能在发放信用卡前核查申请人的信用记录。人工智能系统还能帮助机构判断是否存在欺诈风险。总体而言，人工智能已改善了商业领域的决策流程。

本书第五章聚焦于深度学习神经网络的实际应用。当今最流行且首要的应用是自动驾驶汽车。特斯拉已宣布其人工智能驱动的汽车在测试驾驶和实际道路上均展现出令人鼓舞的成果。专家认为，这些自动驾驶汽车能减少事故数量并提升乘客安全性。

第二个实际应用是自然语言处理，例如翻译工作。Alexa 非常受欢迎，她能高效处理自然语言。人工智能现在可以通过分析图像、识别手势并根据动作添加相应音效，为无声电影配音。下一个主导人工智能产业的实际应用是文本生成。

人工智能系统还可用于预测地震等自然灾害以及脑癌和肿瘤等疾病。基础科学在于收集数据、匹配模式，最终解决问题。对于地震，人工智能系统可以对比过去的地震读数，将当前的地震活动与历史活动进行匹配。如果匹配成功，它就能预测地震可能发生的时间和强度。当然，它有可能预测失败，但人类尝试预测时同样可能失败。至于数学计算，人工智能系统可以为你代劳。其余部分则可交由人类判断是否存在可能性。另一个应用是癌症检测。人工智能系统能检测细胞生长中的任何异常或大脑中指示癌症存在的侵入性细胞。

数据驱动人工智能系统。你向这些系统输入的现实数据越丰富，它们生成准确结果的能力就越强。在不久的将来，人工智能系统可能会以更简化的形式出现。

本书第六章聚焦于人工神经网络。我将解释人工神经网络的构建方式及其能为你带来的功能。这些网络是通过模拟人脑创建的。人脑拥有传输数据并提升我们认知活动的神经元。同样，神经网络也拥有神经元，它们传输你输入网络的数据。这些数据随后在并行结构的不同层之间传递。当数据通过这些层时，系统性能得到提升。本章我将尝试构建一个卷积神经网络，并使用 Keras 实现代码。

本书第七章聚焦于借助 Keras 进行深度学习。我将解释如何在系统上加载数据、如何定义数据，以及如何使用 Python 中的 Keras 训练模型。

下一章聚焦于深度学习领域的当前趋势。首先探讨的趋势是其在不同社交媒体中作为情感分析器的应用。我将阐述人工智能在辩论等其他领域的应用。在此，我将全面介绍 IBM 团队的“辩论家”项目。该项目旨在针对给定主题进行辩论，并对复杂查询提供答案。当该项目被安排与顶尖人类辩手同台竞技时，接受了实战检验。它在构建和陈述答案时展现出的认知推理能力确实令观众印象深刻。然而，该项目也表明，尽管机器人在展示知识技能方面可以与人类竞争，但它们缺乏情感因素。人类能够引发观众的情感共鸣，这是人工智能机器人无法比拟的。当前人工智能应用的趋势还包括肺癌检测。另一个应用是图像增强。最后一个是 IBM Watson 项目，这是一个医疗保健项目。

本书倒数第二章聚焦于深度学习神经网络的伦理影响。首要问题是全球范围内的失业问题。社会各阶层日益担忧人工智能最终会夺走他们的工作。虽然这在某些情况下确实如此，但不能断定人工智能会让所有人失业。我将在本节中论证，人工智能将转移某些工作类别，淘汰一些岗位，同时创造新的就业机会。例如，客户服务这类高度非技能性的工作很可能被人工智能机器人取代。一些公司已开始使用聊天机器人。这一趋势可能会持续增长。同时，人类将转向认知要求更高的工作，这对他们的进化是必要的。

下一个伦理关切是人工智能系统可能加剧人类之间的不平等。如果一家企业从上到下在其劳动力部门全面使用人工智能，企业所有者将攫取所有利润。无人领取工资，财富将不断集中在少数人手中。这最终会加剧社会不平等。当社会特定阶层缺乏资金时，将影响全球的消费主义模式，最终影响生产、分配和供应链。这可能引发严重的经济衰退或经济不稳定，最终反噬发起这一进程的企业。



我将解释如果人工智能落入坏人手中会发生什么。接下来轮到种族主义机器人了。作为一个例子，我将解释 AI 系统的开发者是人类，那么如果一个人类将 AI 系统编程为预测黑人是未来的罪犯，会发生什么。这些是人类在开发这些系统时必须关注的 AI 的负面方面。如果你从头开始开发任何系统，同样的原则也适用。AI 系统不应该对特定种族或宗教存在偏见。

本书的最后一章涉及深度学习神经网络的缺点。我将解释深度学习系统如何影响开发过程。AI 系统所依赖的大量数据是开发这些系统的一大障碍。例如，如果你想构建一个预测地震的系统，你必须收集过去所有主要和次要地震的大量数据。数据可能包括每次地震的里氏震级强度和每次地震的地震读数，这是一个耗时且令人沮丧的过程。数据的隐私是另一个问题。在线工作的 AI 系统并不关心你的隐私。它们会扫描你的在线搜索模式、我们的购买习惯，甚至你的社交媒体帖子，以准备一个定制的营销计划，以便它们可以在你的社交媒体页面上推销他们的产品。

本书面向所有对深度学习神经网络充满热情的人。你不需要达到专家水平才能阅读本书，但你应该具备一些关于 Python 是什么以及如何运作的基础知识。别忘了在你的操作系统上安装 Python 2 或 3，这样你就可以练习我在书中编写的代码和程序。我鼓励你复制代码，编辑它们，并查看它们的结果。

## 第 1 章

### Python 基础

![](img/Image00002.jpg)

Python 与其他操作系统略有不同；这就是为什么在开始编码之前你应该记住一些注意事项。总的来说，Python 是一种跨脚本编程语言，这意味着它支持所有类型的操作系统。你可以在任何安装了 Python 软件的现代计算机上编写任何类型的 Python 程序。不同操作系统的 Python 安装方法各不相同，但它就像安装简单软件一样。安装向导在安装过程中会很好地指导你，这使得它易于处理。

#### Python 数据类型

我将使用 Python 3.8 版本来编写代码。你可以从 Python 的官方网站下载相同的版本。导航到下载选项，你几乎可以找到从 Python 2 到 Python 3 的所有 Python 版本。下载你想要使用的版本，安装它，然后开始练习代码。Python 是深度学习过程的基础。你应该掌握这门语言来实践深度学习。Python 中的变量可以存储多种数据类型。每种数据类型都有特定的用途。你不能用一种数据类型替换另一种。用途已经定义好了。让我们看看不同的 Python 数据类型以及使用它们编写程序的方法。

```
Python 3.8.1 (tags/v3.8.1:1b293b6, Dec 18 2019, 22:39:24) [MSC v.1916 32 bit (Intel)] on win32
Type "help", "copyright", "credits" or "license()" for more information.
>>> a = str("I am moving into deep learning with python.")
>>> print(a)
I am moving into deep learning with python.
>>> a = float(55.5555)
>>> print(a)
55.5555
>>> a = bytes(50)
>>> print(a)
b'\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00'
>>> a = complex(1j)
>>> print(a)
1j
>>> a = int(555)
>>> print(a)
555
>>> a = list(("table", "chair", "computer", "bottle", "woofers", "data cable"))
>>> print(a)
['table', 'chair', 'computer', 'bottle', 'woofers', 'data cable']
>>> a = tuple(("table", "chair", "computer", "bottle", "woofers", "data cable"))
>>> print(a)
('table', 'chair', 'computer', 'bottle', 'woofers', 'data cable')
>>> a = set(("table", "chair", "computer", "bottle", "woofers", "data cable"))
>>> print(a)
{'table', 'chair', 'woofers', 'data cable', 'computer', 'bottle'}
>>> a = frozenset(("table", "chair", "computer", "bottle", "woofers", "data cable"))
>>> print(a)
frozenset({'table', 'chair', 'woofers', 'data cable', 'computer', 'bottle'})
>>> a = range(7)
>>> print(a)
range(0, 7)
>>> a = dict( element1 = "laptop", element2 = "woofers", element3 = "bottle", totalelements = 5)
>>> print(a)
{'element1': 'laptop', 'element2': 'woofers', 'element3': 'bottle', 'totalelements': 5}
>>> x = 10
>>> print(x)
10
>>>
```

我在 Python shell 中使用了不同的数据类型将它们存储在一个变量中。然后我在 Python shell 中打印了它们。你可以看到所有数据类型都以不同的样式显示。即使是那些以相同格式编写的，在终端中打印时也有不同的样式。

#### Python 字符串

字符串字面量通常用单引号和双引号括起来。例如，世界表达式‘string’的写法与“string”相同。你可以使用`print()`函数在 shell 中打印它，就像我在 Python shell 中处理数据类型一样。第一步是将一个字符串赋给你选择的某个变量。你可以写下你想使用的变量名，后面可以跟等号，然后是字符串。请注意，你可以使用单个字母或全名作为变量的名称。在程序中明智地使用它们，这样当你阅读代码时，你就知道每个变量的作用。

```
>>> myString = "I am learning deep learning with python."
>>> print(myString)
I am learning deep learning with python.
>>> myString = "I am studying deep learning with python."
>>> print(myString)
I am studying deep learning with python.
>>> myString = """I am studying deep learning,
with Python,
and I am really enjoying it,
and writing programs with it."""
>>> print(myString)
I am studying deep learning,
with Python,
and I am really enjoying it,
and writing programs with it.
>>> myString = '''I am studying deep learning,
with Python,
and I am really enjoying it,
and writing programs with it.'''
>>> print(myString)
I am studying deep learning,
with Python,
and I am really enjoying it,
and writing programs with it.
>>>
```

与许多编程语言一样，Python 字符串类似于字节数组，它们表示 Unicode 字符。Python 中没有字符数据类型。然而，单个字符是一个长度为 1 的字符串。你可以使用方括号来访问字符串的元素。

```
>>> myString = """I am studying deep learning,
with Python,
and I am really enjoying it,
and writing programs with it."""
>>> print(myString[10])
i
>>> print(myString[1])
>>> print(myString[2])
a
>>> print(myString[0])
I
>>>
```

你喜欢切片吗？切片总是对人脑产生令人满意的效果。Python 字符串为你提供了使用切片语法返回广泛字符的自由。这方面的第一步是指定起始索引和结束索引。用冒号分隔两者以返回字符串的一部分。

```
>>> myString = """I am studying deep learning,
with Python,
and I am really enjoying it,
and writing programs with it."""
>>> print(myString[20:35])
earning,
with P
>>> print(myString[10:35])
ing deep learning,
with P
>>> print(myString[0:50])
I am studying deep learning,
with Python,
and I am
>>>
```

Python 还允许你使用负索引来切片字符串。让我们看看如何做到这一点。唯一的区别是你将在字符串中使用负数。



## Python 字符串与列表操作

### 字符串基础

```python
>>> myString = """I am studying deep learning,

with Python,

and I am really enjoying it,

and writing programs with it."""

>>> print(myString[-50:-1])

really enjoying it,

and writing programs with it

>>> print(myString[-60:-1])

,

and I am really enjoying it,

and writing programs with it

>>> print(myString[-70:-10])

ith Python,

and I am really enjoying it,

and writing program

>>>
```

你可以使用以下代码计算字符串的总长度：

```python
>>> myString = """I am studying deep learning,

with Python,

and I am really enjoying it,

and writing programs with it."""

>>> print(len(myString))

100

>>>
```

### 字符串方法

首先讨论的是 `strip()` 方法，它用于移除字符串开头或结尾的空白字符。

```python
>>> myString = """  I am studying deep learning,

with Python,

and I am really enjoying it,

and writing programs with it.  """

>>> print(myString.strip())

I am studying deep learning,

with Python,

and I am really enjoying it,

and writing programs with it.

>>>
```

在下面的例子中，我将对同一个字符串尝试三种不同的方法。一种是将文本转换为小写；第二种是转换为大写；第三种是将文本转换为标题大小写。它们都很简单，在编写要显示给用户的消息时非常方便。

```python
>>> myString = """I am studying deep learning,

with Python,

and I am really enjoying it,

and writing programs with it."""

>>> print(myString.lower())

i am studying deep learning,

with python,

and i am really enjoying it,

and writing programs with it.

>>> print(myString.upper())

I AM STUDYING DEEP LEARNING,

WITH PYTHON,

AND I AM REALLY ENJOYING IT,

AND WRITING PROGRAMS WITH IT.

>>> print(myString.title())

I Am Studying Deep Learning,

With Python,

And I Am Really Enjoying It,

And Writing Programs with It.

>>>
```

让我们讨论更多字符串方法，了解它是如何操作的。

```python
>>> myString = """I am studying deep learning,

with Python,

and I am really enjoying it,

and writing programs with it."""

>>> print(myString.replace("studying", "reading"))

I am reading deep learning,

with Python,

and I am really enjoying it,

and writing programs with it.

>>> print(myString.replace("really", " "))

I am studying deep learning,

with Python,

and I am   enjoying it,

and writing programs with it.

>>> print(myString.replace("really", ""))

I am studying deep learning,

with Python,

and I am  enjoying it,

and writing programs with it.

>>> print(myString.replace("studying",""))

I am  deep learning,

with Python,

and I am really enjoying it,

and writing programs with it.

>>>
```

在上面的例子中，我尝试用一个新单词替换一个单词。然后我继续通过将其替换为空单词来消除一个单词。我尝试了三次来解释如何管理如果不修复可能发生的额外空白。最好的方法是从代码中消除额外的空格。有一个特殊的方法叫做 `split()` 方法，可以将字符串分割成几个子字符串。

```python
>>> myString = """I am studying deep learning,

with Python,

and I am really enjoying it,

and writing programs with it."""

>>> print(myString.split(","))

['I am studying deep learning,' '\nwith Python,' '\nand I am really enjoying it,' '\nand writing programs with it.']

>>> myString = "I, am, studying, deep, learning."

>>> print(myString.split(","))

['I', ' am', ' studying', ' deep', ' learning.']

>>>
```

还有另一个有趣的方法，你可以用它来检查某个短语或字符是否存在于特定字符串中。有两个关键字 `in` 或 `not in` 可以用于此方法。

```python
>>> myString = "I am studying deep learning."

>>> a = "studying" not in myString

>>> print(a)

False

>>> a = "studying" in myString

>>> print(a)

True

>>>
```

如果你能回忆起我之前与你分享的数据类型，你会意识到 Python 正在用布尔数据类型与你通信。你的查询得到了 `False` 和 `True` 的答案。这种方法是通过特定方法提取有关 Python 字符串的更多信息的方式。

如果你有两个字符串，你可以使用 Python 字符串连接方法轻松地将它们组合起来。这里可以使用的主要运算符是 `+` 运算符。让我们看看如何做到这一点。

```python
>>> myString = "I am studying deep learning."

>>> myString1 = "with Python."

>>> combstring = myString + myString1

>>> print(combstring)

I am studying deep learning with Python.

>>> myString = "I am studying deep learning."

>>> myString1 = " with Python."

>>> combstring = myString + myString1

>>> print(combstring)

I am studying deep learning with Python.

>>>
```

上面的代码片段有两个类似的代码示例。第一个有一个缺陷。第一个在单词 `learning` 之后没有空格。两个单词被错误地组合在一起。我通过在第二个字符串的开头添加空格来修复了这个问题。当你组合两个字符串来编写程序时，这个公式将对你有所帮助。这是最简单的方法；但是，还有另一种方法可以用来在两个字符串之间添加必要的空格。两者扮演相同的角色，所以由你决定最喜欢哪一个。

```python
>>> myString = "I am studying deep learning."

>>> myString1 = "with Python."

>>> combString = myString + " " + myString1

>>> print(combString)

I am studying deep learning with Python.

>>>
```

你可以通过以下方法随意格式化字符串。格式化字符串意味着你可以在为用户编写程序时组合两种数据类型。如果你尝试使用我们用于两个字符串的相同技术来连接它们，这对你来说不太可能有效。让我们看看当你尝试这样做时会发生什么。

```python
>>> myString = 23

>>> myString1 = "I am John and I am " + myString

Traceback (most recent call last):

  File "<pyshell#98>", line 1, in <module>

    myString1 = "I am John and I am " + myString

TypeError: can only concatenate str (not "int") to str
```

别担心。有一个特殊的方法用于此目的，即 `format()` 方法。此方法获取传递的参数，对其进行格式化，然后将它们添加到字符串中你放置占位符 `{}` 的位置。让我们看看如何插入数字。

```python
>>> myString = 23

>>> myString1 = "I am John and I am {}"

>>> print(myString1.format(myString))

I am John and I am 23

>>>
```

### Python 列表

在本节中，我将尝试创建 Python 列表。你将学习如何在 Python 列表中处理不同的元素。列表还允许程序员在单个位置存储不同的信息集。一个 Python 列表可以存储从几个项目到一百万个项目的任何内容。它们是 Python 中最强大的功能，程序员可以轻松访问。列表是按特定顺序放置的项目的集合。你可以创建数字、名称和字母的列表。你可以用任何你想要的东西填充列表。列表用 `([])` 表示，各个元素用逗号分隔。

```python
>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> print(items)

['laptop', 'speakers', 'table', 'pen', 'diary']

>>>
```

你可以轻松地从列表中访问不同的元素。列表通常是有序的集合。你可以告诉 Python 项目的精确位置并访问它。只需写下列表的名称和用方括号括起来的项目的索引号。

```python
>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> print(items[0])

laptop

>>> print(items[1])

speakers

>>> print(items[2])

table

>>> print(items[3])

pen

>>> print(items[4])

diary

>>> print(items[5])

Traceback (most recent call last):

  File "<pyshell#112>", line 1, in <module>

    print(items[5])

IndexError: list index out of range

>>>
```




当你输入的值超过列表的长度时，会返回一个错误。你也可以通过使用负索引来访问列表中的不同元素。

```python
>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> print(items[-5])

laptop

>>> print(items[-4])

speakers

>>> print(items[-1])

diary

>>> print(items[0])

laptop

>>> print(items[-6])

Traceback (most recent call last):

  File "<pyshell#118>", line 1, in <module>

    print(items[-6])

IndexError: list index out of range

>>>
```

正如你在上面的例子中看到的，负索引也可能超出范围。让我们看看如何访问不同范围的索引。有一种方法可以通过指定起始位置和结束位置来指定索引范围。如果你需要查看列表的特定部分而不是整个列表，这个功能非常有用。

```python
>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> print(items [0:3])

['laptop', 'speakers', 'table']

>>> print(items [0:7])

['laptop', 'speakers', 'table', 'pen', 'diary']

>>> print(items [0:50])

['laptop', 'speakers', 'table', 'pen', 'diary']

>>>
```

如果你没有准确指定最终范围，这个功能不会超出范围。

```python
>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> print(items[3:])

['pen', 'diary']

>>> print(items[0:])

['laptop', 'speakers', 'table', 'pen', 'diary']

>>>
```

现在让我们继续学习如何用另一个项目替换列表中的一个项目。

```python
>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> items[3] = "books"

>>> print(items)

['laptop', 'speakers', 'table', 'books', 'diary']

>>> items[-2] = "paper"

>>> print(items)

['laptop', 'speakers', 'table', 'paper', 'diary']

>>>
```

以下代码将帮助你遍历列表并以整洁的方式显示每个项目。如果你想显示列表的所有项目以查看数据，这很有用。

```python
>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> for a in items:

print(a)

laptop

speakers

table

pen

diary

>>>
```

你可以让 Python 判断一个项目是否存在于列表中，然后为最终用户显示一条整洁的消息。

```python
>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> if 'table' in items:

print("Yes, we have 'table' in the storage.")

Yes, we have a 'table' in the storage.

>>> if 'laptop' in items:

print("Yes, we have 'laptop' in the storage.")

Yes, we have 'laptop' in the storage.

>>>
```

现在让我们继续学习 Python 列表方法。有一个`append()`方法，你可以用它来向现有列表添加不同的项目。你也可以使用这个方法从头开始构建一个列表。

```python
>>> items = []

>>> items.append("laptop")

>>> print(items)

['laptop']

>>> items.append("speakers")

>>> print(items)

['laptop', 'speakers']

>>> items.append("table")

>>> print(items)

['laptop', 'speakers', 'table']

>>> items.append("pen")

>>> print(items)

['laptop', 'speakers', 'table', 'pen']

>>> items.append("diary")

>>> print(items)

['laptop', 'speakers', 'table', 'pen', 'diary']
```

`append()`方法通常将项目添加到列表的末尾。你不能使用这个函数在特定索引处添加项目。我们有一个单独的函数可以在列表的特定索引处添加项目。这个方法被称为`insert()`方法。顾名思义，你可以将项目添加到列表的特定索引处。让我们在一个列表上应用这个方法。

```python
>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> items.insert(1, "stick")

>>> print(items)

['laptop', 'stick', 'speakers', 'table', 'pen', 'diary']

>>> items.insert(5, "stick")

>>> print(items)

['laptop', 'stick', 'speakers', 'table', 'pen', 'stick', 'diary']

>>> items.insert(3, "stick")

>>> print(items)

['laptop', 'stick', 'speakers', 'stick', 'table', 'pen', 'stick', 'diary']

>>>
```

每个人都会搞砸事情，所以如果你做过类似的事情，这并没有错。如果你在创建 Python 列表时搞砸了，你可以使用`remove()`方法。让我们看看如何应用这个方法。

```python
>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> items.remove("speakers")

>>> print(items)

['laptop', 'table', 'pen', 'diary']

>>> items.remove("pen")

>>> print(items)

['laptop', 'table', 'diary']

>>> items.remove[1]

Traceback (most recent call last):

  File "<pyshell#169>", line 1, in <module>

    items.remove[1]

TypeError: 'builtin_function_or_method' object is not subscriptable

>>>
```

我尝试使用索引号删除项目，但`remove()`方法拒绝这样做。好消息是你可以使用另一种方法，这样你就不用费心写下不同项目的名称了。请看下面的代码片段。

```python
>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> print(items)

['laptop', 'speakers', 'table', 'pen', 'diary']

>>> items.pop()

'diary'

>>> print(items)

['laptop', 'speakers', 'table', 'pen']

>>> items.pop()

'pen'

>>> print(items)

['laptop', 'speakers', 'table']

>>>
```

你可以看到`pop()`方法从列表的末尾删除了项目。这是从列表中删除不需要的元素的最简单方法。程序员讨厌它，因为它倾向于不加区分地从列表中删除项目。如果你想使用索引号从列表中删除项目，你可以通过以下方法实现。

```python
>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> del items[0]

>>> print(items)

['speakers', 'table', 'pen', 'diary']

>>> del items[1]

>>> print(items)

['speakers', 'pen', 'diary']

>>> del items[2]

>>> print(items)

['speakers', 'pen']

>>> del items[5]

Traceback (most recent call last):

  File "<pyshell#183>", line 1, in <module>

    del items[5]

IndexError: list assignment index out of range

>>>
```

只需确保你保持在索引范围内，否则你会在终端看到错误消息。

```python
>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> del items

>>> print(items)

Traceback (most recent call last):

  File "<pyshell#186>", line 1, in <module>

    print(items)

NameError: name 'items' is not defined

>>>
```

在这个例子中，这个错误消息是完全合理的。还有另一种方法可以在一秒钟内清空列表。请看下面的代码片段。

```python
>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> items.clear()

>>> print(items)

[]

>>>
```

有时你需要准备数据的完美副本。Python 列表允许你这样做，这样你的数据在系统崩溃或黑客攻击时仍然安全。你可以将其存储在不同的系统上。这里的关键词是“copy”，这个方法被称为`copy()`。请注意，`copy()`是 Python 中的内置方法。

```python
>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> items1 = items.copy()

>>> print(items1)

['laptop', 'speakers', 'table', 'pen', 'diary']

>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> items1 = list(items)

>>> print(items1)

['laptop', 'speakers', 'table', 'pen', 'diary']

>>>
```

我在上面的例子中使用了两种方法。我之前告诉过你`copy()`方法。第二种方法是`list()`方法，它也是内置的，是创建列表副本的简单方法。现在让我们用 Python 列表做一些有趣的事情。你可以使用`+`运算符以一种巧妙的方式连接两个列表。

```python
>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> quantity = [2, 3, 6, 1, 7]

>>> comblist = items + quantity

>>> print(comblist)

['laptop', 'speakers', 'table', 'pen', 'diary', 2, 3, 6, 1, 7]

>>>
```

还有其他方法可以制作完美的配对。让我们将它们应用于这两个列表。

### Python 元组

元组通常是一个有序且不可更改的集合。Python 元组通常写在圆括号内。让我们看看如何创建一个元组。

```python
>>> mytuple = ('laptop', 'speakers', 'table', 'pen', 'diary')

>>> print(mytuple)

('laptop', 'speakers', 'table', 'pen', 'diary')

>>>
```




## 访问元组中的项目

与列表一样，您可以轻松地从元组中访问项目。只需在方括号内写下索引号即可。

```python
>>> mytuple = ('laptop', 'speakers', 'table', 'pen', 'diary')

>>> print(mytuple[1])
speakers

>>> print(mytuple[5])
Traceback (most recent call last):
  File "<pyshell#218>", line 1, in <module>
    print(mytuple[5])
IndexError: tuple index out of range

>>> print(mytuple[3])
pen

>>>
```

与列表一样，您不能超出索引范围。这是行不通的。

```python
>>> mytuple = ('laptop', 'speakers', 'table', 'pen', 'diary')

>>> print(mytuple[-2])
pen

>>> print(mytuple[-5])
laptop

>>> print(mytuple[0])
laptop

>>> print(mytuple[-6])
Traceback (most recent call last):
  File "<pyshell#224>", line 1, in <module>
    print(mytuple[-6])
IndexError: tuple index out of range

>>>
```

与普通索引一样，负索引也不能超出范围。Python 元组允许您指定索引范围。您可以通过指定范围的起点和终点来指定范围。让我们看看如何做到这一点。

```python
>>> mytuple = ('laptop', 'speakers', 'table', 'pen', 'diary')

>>> print(mytuple[1:4])
('speakers', 'table', 'pen')

>>> mytuple = ('laptop', 'speakers', 'table', 'pen', 'diary')

>>> print(mytuple[-4:-1])
('speakers', 'table', 'pen')

>>>
```

### 更改元组

Python 元组与 Python 列表的不同之处在于您无法更改它们。一旦创建，它们往往会保持原样，直到您找到一种方法。首先，您必须将元组转换为列表，然后更改列表，最后将其转换回元组。

```python
>>> mytuple = ('laptop', 'speakers', 'table', 'pen', 'diary')

>>> mytuple1 = list(mytuple)

>>> mytuple1[3] = "glass"

>>> mytuple = tuple(mytuple1)

>>> print(mytuple)
('laptop', 'speakers', 'table', 'glass', 'diary')

>>>
```

在下面的示例中，我将通过应用 `for` 循环遍历元组的所有项目。`for` 循环将遍历不同的元组项目并打印值。

```python
>>> mytuple = ('laptop', 'speakers', 'table', 'pen', 'diary')

>>> for mytuple1 in mytuple:
        print(mytuple1)
laptop
speakers
table
pen
diary

>>>
```

### 杂项元组方法

让我们尝试找出某个项目是否存在于元组中。Python 为我们提供了 `in` 关键字来实现此目的。

```python
>>> mytuple = ('laptop', 'speakers', 'table', 'pen', 'diary')

>>> if "speakers" in mytuple:
        print("Yes, 'speakers' are in the tuple.")
Yes, 'speakers' are in the tuple.

>>> mytuple = ('laptop', 'speakers', 'table', 'pen', 'diary')

>>> print(len(mytuple))
5

>>>
```

在上面的示例中，我检查了列表中是否存在某个项目，还检查了元组的总长度。您可以看到，有一些简短的关键字可以用于这些目的。只需记住关键字就足以帮助您完成这些小任务。让我们尝试向元组添加项目。

```python
>>> mytuple = ('laptop', 'speakers', 'table', 'pen', 'diary')

>>> mytuple[2] = "glass"
Traceback (most recent call last):
  File "<pyshell#250>", line 1, in <module>
    mytuple[2] = "glass"
TypeError: 'tuple' object does not support item assignment

>>>
```

您看到了一个错误，因为元组不允许您对其进行更改。同样，您也不能从元组中删除项目。它是不可更改的。

```python
>>> mytuple = ('laptop', 'speakers', 'table', 'pen', 'diary')

>>> del mytuple

>>> print(mytuple)
Traceback (most recent call last):
  File "<pyshell#253>", line 1, in <module>
    print(mytuple)
NameError: name 'mytuple' is not defined

>>>
```

这次错误消息是合理的，因为元组不再存在。Python 列表和元组各有其用途。列表灵活，可用于存储实时数据，而元组更静态，可用于存储已最终确定的数据集。

## 第 2 章

### Python 高级编码

![](img/Image00002.jpg)

Python 编程涉及测试不同的条件集，并决定应采取何种行动。本章将引导您完成 Python 的高级编码。我将解释如何编写 `if` 语句以及如何将其应用于 Python 列表。您还将了解 Python 循环，它在 Python 程序的执行中起着关键作用。我还将引导您了解 Python 用户输入，这对于创建交互式程序是必要的。有一个程序的实际示例，该程序要求用户以文本或整数的形式填写有效的用户输入。这两个程序有不同的方法，并且需要程序员采用不同的方法。

### If 语句

在下面的示例中，我将创建一个列表，并查看如何将 `if` 语句应用于它，以及程序如何响应。让我们使用我们已经创建的同一个列表。我将编写的代码将遍历项目列表。

```python
>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> for item in items:
        if item == 'speakers':
            print(item.upper())
        else:
            print(item.title())
Laptop
SPEAKERS
Table
Pen
Diary

>>> items = ['laptop', 'speakers', 'table', 'pen', 'diary']

>>> for item in items:
        if item == 'laptops':
            print(item.title())
        else:
            print(item.lower())
laptop
speakers
table
pen
diary

>>>
```

`if` 语句帮助我从列表中找到所需的项目并以格式化形式显示它。它没有找到的项目没有在 shell 中显示。就像正常的人类语言一样，计算机语言中的 `if` 语句也意味着一个条件。它就像对表达式应用 `True` 或 `False` 条件。如果条件为假，Python 就会忽略该代码。有许多条件可以测试。每个条件都有不同的逻辑运算符。我将通过多个示例来解释每一个。

您看到了一个简单的 `if` 语句是如何操作的。让我们在 `if` 语句中添加另一个语句。`else` 关键字允许您添加另一个条件，并在第一个条件为假时对其进行测试。这允许程序即使在先前的条件为假时也能继续运行。让我们创建一个程序，允许用户检查他们是否有资格获得驾驶执照。

```python
qualifying_age = 17

if qualifying_age >= 18:
    print("You can apply for a driving license! Please proceed!")
    print("Have you applied yet?")
else:
    print("Sorry, you cannot apply for a driving license.")
    print("Please apply when you turn 18.")

    ===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====
Sorry, you cannot apply for a driving license.
Please apply when you turn 18.

>>>

qualifying_age = 25

if qualifying_age >= 18:
    print("You can apply a driving license! Please proceed!")
    print("Have you applied yet?")
else:
    print("Sorry, you cannot apply for a driving license.")
    print("Please apply when you turn 18.")

    ===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====
You can apply a driving license! Please proceed!
Have you applied yet?

>>>
```

(Matthes, 2016)

### Python 用户输入和循环

Python 程序通常是为了解决用户面临的各种问题而编写的。因此，您必须从最终用户那里获取信息。我将采用同一个程序，该程序要求用户提供他们的年龄，并告诉他们是否有资格获得执照。缺少的是允许用户输入其输入的选项。代码中没有提示。用户输入选项允许我们添加该提示，允许用户填写数字。一旦程序获得输入，它将根据条件测试该数字，并在几分之一秒内输出结果。

Python `input()`



## Python 输入与循环

`input()` 函数会暂停程序，等待用户输入一个数字或你提示的任何其他文本。一旦 Python 获取到输入，就会将其存储到一个变量中。然后你可以根据需要在各种程序中使用该输入。

```python
txt = input("I am a parrot. And I will repeat whatever you tell me :")
print(txt)
```

```
===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====
I am a parrot. And I will repeat whatever you tell me :you are bad
you are bad
>>>
```

```
===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====
I am a parrot. And I will repeat whatever you tell me :I like the way you annoyingly repeat things.
I like the way you annoyingly repeat things.
>>>
```

让我们将 `input()` 函数应用到判断用户是否达到驾驶执照申请年龄的程序中。

```python
qualifying_age = input("Please enter your age: ")
if qualifying_age >= 18:
    print("You can apply a driving license! Please proceed!")
    print("Have you applied yet?")
else:
    print("Sorry, you cannot apply for a driving license.")
    print("Please apply when you turn 18.")
```

```
===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====
Please enter your age: 34
Traceback (most recent call last):
  File "C:/Users/saifia computers/Desktop/vote.py", line 2, in <module>
    if qualifying_age >= 18:
TypeError: '>=' not supported between instances of 'str' and 'int'
>>>
```

问题在于 Python 无法识别数值比较。它会产生错误，因为它无法找到比较字符串和整数的方法。你可以使用特定的函数 `int()` 来解决这个问题。`int()` 函数将字符串表示转换为数值表示。请看以下示例。

```python
qualifying_age = input("Please enter your age: ")
qualifying_age = int(qualifying_age)
if qualifying_age >= 18:
    print("You can apply for a driving license! Please proceed!")
    print("Have you applied yet?")
else:
    print("Sorry, you cannot apply for a driving license.")
    print("Please apply when you turn 18.")
```

```
===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====
Please enter your age: 34
You can apply for a driving license! Please proceed!
Have you applied yet?
>>>
```

```
===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====
Please enter your age: 15
Sorry, you cannot apply for a driving license.
Please apply when you turn 18.
>>>
```

### Python 循环

`for` 循环接收一个项目集合，然后为集合中存在的所有项目执行特定的代码块。`for` 循环通常用于迭代目的。

```python
items = ['laptop', 'paper', 'speakers', 'books', 'glass']
for a in items:
    print(a)
```

```
===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====
laptop
paper
speakers
books
glass
>>>
```

我们也可以将循环应用于 Python 字符串。让我们看看如何做到这一点。

```python
>>> for a in "excellent":
        print(a)
e
x
c
e
l
l
e
n
t
>>>
```

在下一个代码片段中，我将把 `if` 语句与 `for` 循环配对使用。我将在代码块中插入一个 `break` 语句，以便在我选择的点停止迭代。让我们看看如何做到这一点。

```python
items = ['laptop', 'paper', 'speakers', 'books', 'glass']
for a in items:
    print(a)
    if a == 'books':
        break
```

```
===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====
laptop
paper
speakers
books
>>>
```

让我们看另一个例子。

```python
items = ['laptop', 'paper', 'speakers', 'books', 'glass']
for a in items:
    print(a)
    if a == 'speakers':
        break
```

```
===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====
laptop
paper
speakers
>>>
```

(Python For Loops, n.d)

Python `for` 循环的下一个特性是 `continue` 语句，它会在你指定的点中断当前迭代，然后继续下一次迭代。

```python
items = ['laptop', 'paper', 'speakers', 'books', 'glass']
for a in items:
    if a == 'speakers':
        continue
    print(a)
```

```
===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====
laptop
paper
books
glass
>>>
```

### Python While 循环

Python `while` 循环只要某个条件保持为真就会运行。你可以使用 `while` 循环来计数一系列数字。

```python
>>> num = 1
>>> while num <= 10:
        print(num)
        num += 1
1
2
3
4
5
6
7
8
9
10
>>>
```

在第一行，我从 1 开始计数。然后我设置 `while` 循环在数字小于或等于 10 时运行。循环在条件为真时运行。我使用了一个数学运算符来设置条件。Python 循环无处不在，例如在我们日常使用的程序中。所有游戏都需要 Python 循环。游戏基于某些条件运行。只要它们为真，用户就可以玩游戏。一旦你要求它停止，它就会停止运行。`while` 循环使程序变得有趣。它们非常有用。回到我们的鹦鹉程序，让我们看看如何在你的程序中利用 `while` 循环。你可以通过在其中插入一个 `while` 循环来使程序按需运行。我将首先定义一个退出值，然后让程序持续运行，直到用户输入退出值。退出值可以是任何关键字。你玩过电子游戏吗？在游戏中，你被要求按键盘上的某个键退出游戏？让我们看看如何创建这样的程序。

```python
msg1 = "\nWhatever you say, I will repeat it. That's my job:"
msg1 += "\nYou can enter 'x' any time to exit out of the program."
msg3 = ""
while msg3 != 'x':
    msg3 = input(msg1)
    print(msg3)
```

```
===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====
Whatever you say, I will repeat it. That's my job:
You can enter 'x' any time to exit out of the program. I like you
I like you
Whatever you say, I will repeat it. That's my job:
You can enter 'x' any time to exit out of the program. The weather is balmy today. Would you mind a walk down the street to the lake?
The weather is balmy today. Would you mind a walk down the street to the lake?
Whatever you say, I will repeat it. That's my job:
You can enter 'x' any time to exit out of the program.x
x
>>>
```

```
===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====
Whatever you say, I will repeat it. That's my job:
You can enter 'x' any time to exit out of the program. I am back.
I am back.
Whatever you say, I will repeat it. That's my job:
You can enter 'x' any time to exit out of the program.
>>>
```

(Matthes, 2016)

我让程序重复我说的话。然后我输入 'x' 退出。我不得不从头开始再次运行程序。程序运行顺利，但当你尝试退出时，它会打印 'x'。这看起来整洁吗？我不这么认为。有一个简单的解决方法。我将添加一个简单的 `if` 语句来修复这个问题，使代码看起来整洁干净。

```python
msg1 = "\nWhatever you say, I will repeat it. That's my job:"
msg1 += "\nYou can enter 'x' any time to exit out of the program."
msg3 = ""
while msg3 != 'x':
    msg3 = input(msg1)
    if msg3 != 'x':
        print(msg3)
```

```
===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====
Whatever you say, I will repeat it. That's my job:
You can enter 'x' any time to exit out of the program. The weather is balmy today. Would you mind a walk down the street to the lake?
The weather is balmy today. Would you mind a walk down the street to the lake?
Whatever you say, I will repeat it. That's my job:
You can enter 'x' any time to exit out of the program.x
>>>
```

还有另一种退出循环的方法。你可以在代码中插入一个 `break` 语句。`break` 语句将指导程序，你可以用它来确定哪些代码需要执行，哪些应该被忽略。让我们创建一个程序，询问不同用户他们一直在使用的设备。我将在代码中插入一个 `while` 循环，并在某个用户输入退出值时立即插入 `break`。



## Python 函数与类

### 函数基础

#### 定义函数

Python 允许你向函数传递信息以修改它，并根据不断变化的需求调整程序。让我们看看如何向函数添加一个名称。我将把变量 `username` 放在这个函数定义的括号内。当你向函数添加 `username` 时，你就允许它接受放在 `username` 位置的任何值。

```python
def ask_user(username):
    print("Hello " + username.title() + "! How is your health today?")

ask_user('Jasmine')
ask_user('Johnny')
ask_user('Adam')
```

```
Hello Jasmine! How is your health today?
Hello Johnny! How is your health today?
Hello Adam! How is your health today?
```

变量 `username` 是这里的参数，而两个男孩和一个女孩的名字是参数。参数是你传递给函数的一段信息，以便执行一段代码。

```python
def cars(car_name, car_model):
    print("This is " + car_name.title() + ".")
    print("It is a " + car_model.lower() + ".")

cars('bmw', 'taser')
cars('mercedes', 'fire')
cars('Ferrari', 'blueberry')
```

```
This is Bmw.
It is a taser.
This is Mercedes.
It is a fire.
This is Ferrari.
It is a blueberry.
```

如果我们改变参数的顺序会怎样？请看下面的示例。

```python
def cars(car_name, car_model):
    print("This is " + car_name.title() + ".")
    print("It is a " + car_model.lower() + ".")

cars('taser', 'bmw')
cars('fire', 'mercedes')
cars('blueberry', 'Ferrari')
```

```
This is Taser.
It is a bmw.
This is Fire.
It is a mercedes.
This is Blueberry.
It is a ferrari.
```

(Matthes, 2016)

这就是为什么开发人员为 Python 函数引入了位置参数。关键字参数就像一个名称-值对。这确保了你的代码中混淆最少。

```python
def cars(car_name, car_model):
    print("This is " + car_name.title() + ".")
    print("It is a " + car_model.lower() + ".")

cars(car_model='taser', car_name='bmw')
cars(car_model='fire', car_name='mercedes')
cars('blueberry', 'Ferrari')
```

```
This is Bmw.
It is a taser.
This is Mercedes.
It is a fire.
This is Blueberry.
It is a ferrari.
```

在下面的代码示例中，我将解释默认值的重要性以及它们如何为你简化编写代码的过程。

```python
def cars(car_name, car_model='fieryflare'):
    print("This is " + car_name.title() + ".")
    print("It is a " + car_model.lower() + ".")

cars(car_name='bmw')
cars(car_model='fire', car_name='mercedes')
cars('blueberry',)
```

```
This is Bmw.
It is a fieryflare.
This is Mercedes.
It is a fire.
This is Blueberry.
It is a fieryflare.
```

#### 错误

在函数中，错误发生在不同的点。你必须记住如何处理它们。有时，是一个不匹配的参数显示错误。在下面的示例中，我将不写参数。

```python
def cars(car_name, car_model):
    print("This is " + car_name.title() + ".")
    print("It is a " + car_model.lower() + ".")

cars()
```

```
Traceback (most recent call last):
  File "C:/Users/saifia computers/Desktop/vote.py", line 5, in <module>
    cars()
TypeError: cars() missing 2 required positional arguments: 'car_name' and 'car_model'
```

错误代码清楚地告诉你代码中缺少了什么。你可以添加缺少的内容，错误消息就会消失。

### Python 类

面向对象编程是使 Python 成为编写软件最有效方法的原因。当你在 Python 中创建自定义对象时，你可以根据自己的喜好为每个对象赋予独特的特征。你可以借助 Python 类对不同的东西进行建模。在 Python 中创建一个独特的对象被称为实例化。你可以使用 Python 类创建任何东西的模型。在下面的示例中，我将编写一个 `Tiger` 类。让我们看看如何创建一个。

```python
class Tiger():
    """This is an attempt at creating a model of a dog."""

    def __init__(self, name_tiger, age_tiger):
        """Now I will initialize the name as well as age attributes in this class."""
        self.name_tiger = name_tiger
        self.age_tiger = age_tiger

    def sit(self):
        """Now I will make the dog act on my directions."""
        print(self.name_tiger.title() + " is in preparing for an attack.")

    def attack(self):
        print(self.name_tiger.title() + " is now attacking a deer.")

    def eating(self):
        print(self.name_tiger.title() + " is now eating the prey.")

tiger1 = Tiger('Jack', 5)
print("The name of the tiger is " + tiger1.name_tiger.title() + ".")
print("The tiger is currently " + str(tiger1.age_tiger) + " years old.")
tiger1.sit()
tiger1.attack()
tiger1.eating()

tiger2 = Tiger('Brown', 7)
print("The name of the tiger is " + tiger2.name_tiger.title() + ".")
print("The tiger is currently " + str(tiger2.age_tiger) + " years old.")
tiger2.sit()
tiger2.attack()
tiger2.eating()

tiger3 = Tiger('Tom', 8)
print("The name of the tiger is " + tiger2.name_tiger.title() + ".")
print("The tiger is currently " + str(tiger2.age_tiger) + " years old.")
tiger2.sit()
tiger2.attack()
tiger2.eating()
```

```
The name of the tiger is Jack.
The tiger is currently 5 years old.
Jack is in preparing for an attack.
Jack is now attacking a deer.
Jack is now eating the prey.
The name of the tiger is Brown.
```



老虎目前 7 岁。

布朗正在准备攻击。

布朗正在攻击一只鹿。

布朗正在吃猎物。

老虎的名字叫布朗。

老虎目前 7 岁。

布朗正在准备攻击。

布朗正在攻击一只鹿。

布朗正在吃猎物。

>>>

(Matthes, 2016)

在这个 Python 类中，我创建了三个实例，然后调用函数来使对象动起来。一个实例代表一只老虎。因为有三只老虎，所以我们有三个实例。现在让我们用类做一些更具交互性的事情。我将创建一个用于二手摩托车的类。让我们看看如何创建这个类以及其实例。

```python
class MotorBike():

    def __init__(self, mname, mmodel):
        """Now I will initialize the name as well as age attributes in this class."""
        self.mname = mname
        self.mmodel = mmodel
        self.odometer_reading = 0

    def descriptive_namem(self):
        formatted_name = str(self.mmodel) + ' ' + self.mname
        return formatted_name.upper()

motorbike1 = MotorBike('BMW', 2004)
print(motorbike1.descriptive_namem())

motorbike2 = MotorBike('Harley Davidson', 2015)
print(motorbike2.descriptive_namem())

motorbike3 = MotorBike('Honda', 2018)
print(motorbike3.descriptive_namem())
```

===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====

2004 BMW
2015 HARLEY DAVIDSON
2018 HONDA

>>>

我将为这个类添加里程表读数，这样你就可以跟踪记录摩托车行驶了多少英里。

```python
class MotorBike():

    def __init__(self, mname, mmodel):
        """Now I will initialize the name as well as age attributes in this class."""
        self.mname = mname
        self.mmodel = mmodel
        self.odometer_reading = 0

    def descriptive_namem(self):
        formatted_name = str(self.mmodel) + ' ' + self.mname
        return formatted_name.upper()

    def read_odometer(self):
        """This will print a statement about the mileage of the bike."""
        print("This motorbike has " + str(self.odometer_reading) + " miles on the meter.")

motorbike1 = MotorBike('BMW', 2004)
print(motorbike1.descriptive_namem())
motorbike1.read_odometer()

motorbike2 = MotorBike('Harley Davidson', 2015)
print(motorbike2.descriptive_namem())
motorbike2.read_odometer()

motorbike3 = MotorBike('Honda', 2018)
print(motorbike3.descriptive_namem())
motorbike3.read_odometer()
```

===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====

2004 BMW
This motorbike has 0 miles on the meter.
2015 HARLEY DAVIDSON
This motorbike has 0 miles on the meter.
2018 HONDA
This motorbike has 0 miles on the meter.

>>>

让我们为这个类添加另一个函数。每辆摩托车的里程表读数都不同。你可以通过向代码中添加一个更新函数来设置它。对于二手摩托车展厅来说，这个函数非常方便，因为它能让你通过告知客户摩托车行驶了多少里程来建立业务透明度。这个函数将通过一次点击更新整个数据库。

```python
class MotorBike():

    def __init__(self, mname, mmodel):
        """Now I will initialize the name as well as age attributes in this class."""
        self.mname = mname
        self.mmodel = mmodel
        self.odometer_reading = 0

    def descriptive_namem(self):
        formatted_name = str(self.mmodel) + ' ' + self.mname
        return formatted_name.upper()

    def read_odometer(self):
        """This will print a statement about the mileage of the bike."""
        print("This motorbike has " + str(self.odometer_reading) + " miles on the meter.")

    def update_odometer(self, mileage):
        """You can set the reading of the odometer to a given value."""
        self.odometer_reading = mileage   

motorbike1 = MotorBike('BMW', 2004)
print(motorbike1.descriptive_namem())
motorbike1.read_odometer()
motorbike1.update_odometer(55)
motorbike1.read_odometer()

motorbike2 = MotorBike('Harley Davidson', 2015)
print(motorbike2.descriptive_namem())
motorbike2.read_odometer()
motorbike2.update_odometer(10)
motorbike2.read_odometer()

motorbike3 = MotorBike('Honda', 2018)
print(motorbike3.descriptive_namem())
motorbike3.read_odometer()
motorbike3.update_odometer(500)
motorbike3.read_odometer()
```

===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====

2004 BMW
This motorbike has 0 miles on the meter.
This motorbike has 55 miles on the meter.
2015 HARLEY DAVIDSON
This motorbike has 0 miles on the meter.
This motorbike has 10 miles on the meter.
2018 HONDA
This motorbike has 0 miles on the meter.
This motorbike has 500 miles on the meter.

>>>

你可以在代码中添加一点逻辑，这样你的员工就无法回滚里程表的读数。这将提高你的业务在客户眼中的可信度。让我们看看如何添加这个特殊功能，让你的程序更人性化。此外，我还添加了增量因子，这样如果客户进行试驾，你可以将额外的里程添加到程序中，为下一位客户更新它。

```python
class MotorBike():

    def __init__(self, mname, mmodel):
        """Now I will initialize the name as well as age attributes in this class."""
        self.mname = mname
        self.mmodel = mmodel
        self.odometer_reading = 50

    def descriptive_namem(self):
        formatted_name = str(self.mmodel) + ' ' + self.mname
        return formatted_name.upper()

    def read_odometer(self):
        """This will print a statement about the mileage of the bike."""
        print("This motorbike has " + str(self.odometer_reading) + " miles on the meter.")

    def update_odometer(self, miles):
        """You can set the reading of the odometer to a given value."""
        self.odometer_reading = miles
        if miles >= self.odometer_reading:
            self.odometer_reading = miles
        else:
            print("You don't have permission to roll back the odometer.")

    def increment_odometer(self, mileage):
        self.odometer_reading += mileage

motorbike1 = MotorBike('BMW', 2004)
print(motorbike1.descriptive_namem())
motorbike1.update_odometer(56)
motorbike1.read_odometer()
motorbike1.increment_odometer(100)
motorbike1.read_odometer()

motorbike2 = MotorBike('Harley Davidson', 2015)
print(motorbike2.descriptive_namem())
motorbike2.update_odometer(10)
motorbike2.read_odometer()
motorbike2.increment_odometer(800)
motorbike2.read_odometer()

motorbike3 = MotorBike('Honda', 2018)
print(motorbike3.descriptive_namem())
motorbike3.update_odometer(500)
motorbike3.read_odometer()
motorbike3.increment_odometer(700)
motorbike3.read_odometer()
```

===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====

2004 BMW
This motorbike has 56 miles on the meter.
This motorbike has 156 miles on the meter.
2015 HARLEY DAVIDSON
This motorbike has 10 miles on the meter.
This motorbike has 810 miles on the meter.
2018 HONDA
This motorbike has 500 miles on the meter.
This motorbike has 1200 miles on the meter.

>>>

(Matthes, 2016)

以下示例可以帮助你将子类添加到父类中。

```python
class MotorBike():

    def __init__(self, mname, mmodel):
        """Now I will initialize the name as well as age attributes in this class."""
        self.mname = mname
        self.mmodel = mmodel
        self.odometer_reading = 50

    def descriptive_namem(self):
        formatted_name = str(self.mmodel) + ' ' + self.mname
        return formatted_name.upper()

    def read_odometer(self):
        """This will print a statement about the mileage of the bike."""
        print("This motorbike has " + str(self.odometer_reading) + " miles on the meter.")

    def update_odometer(self, miles):
        """You can set the reading of the odometer to a given value."""
        self.odometer_reading = miles
        if miles >= self.odometer_reading:
            self.odometer_reading = miles
```



## 第三章

### 什么是深度学习？

![](img/Image00002.jpg)

过去几年，人工智能（AI）一直是媒体热议的话题。无数文章探讨了深度学习、机器学习和人工智能。科技巨头们宣称，他们将推出智能聊天机器人，这些机器人无需人类协助和监督即可工作。他们声称将推出无人驾驶汽车，挑战优步（Uber）交通服务的存在。有了这一切，未来似乎近在咫尺。有些人则以阴暗和严峻的眼光看待它。他们认为机器人会让出租车司机失业，让服务员失去工作。这种担忧在社会各阶层蔓延。本章我将解释什么是人工智能、机器学习和深度学习，以及它们如何影响世界。

### 人工智能

人工智能是计算机科学的一个分支，旨在回答“机器能否思考”这个问题。人工智能致力于在各种不同尺寸的机器中模拟和复制人类智能。人工智能的宏大目标引发了诸多疑问和辩论。人工智能使机器能够像人类一样从自身经验中学习。它们能适应来自不同来源的新输入，并执行通常由人类完成的任务。你身边熟知的大多数人工智能示例，如下棋的计算机和自动驾驶汽车，都严重依赖自然语言处理和深度学习。通过使用这些技术，计算机可以通过处理海量数据并识别数据中存在或在处理阶段出现的不同模式，来训练完成特定任务。

开发具有类人智能以执行日常任务的机器，对全世界的人工智能研究人员来说是令人惊叹的，但事实是，通用人工智能（AGI）的开发之路充满挑战。通用人工智能长期以来一直是科幻小说的主题。你可能看过一些电影，里面有超级智能的机器人角色，它们比人类更聪明。专家表示，我们可能很快就能看到科幻变为现实。

智能机器人和人工智能机器早在古希腊神话中就已出现。亚里士多德首先发展了三段论，并使用演绎推理来理解人类智能。我们今天所见的人工智能历史还不到一个世纪。

我们现在拥有自动驾驶汽车，并且可以宣称人工智能（AI）的进化速度超出了我们的预期。实际上，人工智能并不像我们在电影中看到的那些机器人。目前，人工智能包括谷歌的搜索算法和 IBM 的沃森设备。研究人员称，当今的人工智能被称为狭义人工智能或弱人工智能，因为它被设计用于执行特定任务，如面部识别、改进搜索引擎结果或驾驶汽车。研究人员的目标是开发通用人工智能或强人工智能。狭义人工智能旨在在所有认知任务上超越人类。

目标是开发能够处理日常任务的人工智能系统，从驾驶汽车到驾驶飞机，从管理心脏起搏器到自动化交易系统。研究人员和政府担心的是，完全自主的致命性武器军备竞赛的开始。世界各地的顶尖人才质疑：如果机器人比人类更聪明、比我们更优秀怎么办？如果它开始思考和做决定怎么办？事实上，制造这样的超级智能机器人本身就是一个巨大的挑战，但这并非完全不可能。这样的系统必须经历某种递归自我改进，并可能引发巨大的智能爆炸。大多数研究人员同意，即使我们成功制造出超级智能机器人，它也无法表现出人类的情感，如爱、激情和仇恨。他们认为，缺乏情感将使它们失去任何善意或恶意。尽管如此，某些情景仍使人工智能具有风险和危险性。

如果程序员开发了一个被设定为具有破坏性的人工智能系统，它可能会变得致命。自主武器通常是人工智能系统，其唯一任务就是杀死敌人。如果这些武器落入错误的人手中，可能引发大规模伤亡。不受约束的人工智能军备竞赛可能导致人工智能战争，有潜力毁灭人类。这是随着人工智能研究力量不断壮大而日益增长的风险之一。

另一个困扰研究人员的问题是：如果人工智能被设定为尝试有益的事情，但在过程中却发展出破坏性的方法来实现这个目标，会发生什么？如果有人未能将人工智能的目标与他或她自己的目标对齐，会怎样？如果你指示你的自动驾驶汽车尽快将你送到机场，会发生什么？你可能会被直升机追赶，并在车里吐得一塌糊涂。人工智能系统只做它们被要求做的事情。它们无法理解这样做的负面影响。人类会考虑地球工程项目对环境的影响，但如果人工智能系统被赋予该项目，它不太可能关心副作用。你可能会目睹生态系统灾难作为副作用发生。

### 机器学习

机器学习通常是人工智能的一个应用，它为不同系统提供了自动学习和基于经验自我改进的能力，无需显式编程。机器学习通常专注于开发各种计算机程序，这些程序能够访问数据并利用数据进行学习。学习过程类似于人类。机器首先观察数据，如指令、直接经验和示例。然后它寻找数据的不同连贯模式，并提高其决策能力。目标是让计算机在没有任何人类程序员干预的情况下自动学习。

### 代码示例

```python
        else:

            print("You don't have permission to roll back the odometer.")

    def increment_odometer(self, mileage):

        self.odometer_reading += mileage

class Ebike(MotorBike):

    def __init__(self, name, model):

        super().__init__(name, model)

        self.battery_size = 100

    def describe_b(self):

        print("This bike runs on a " + str(self.battery_size) + " -kwh battery.")

motorbike1 = MotorBike('BMW', 2004)

print(motorbike1.descriptive_namem())

motorbike1.update_odometer(56)

motorbike1.read_odometer()

motorbike1.increment_odometer(100)

motorbike1.read_odometer()

motorbike2 = MotorBike('Harley Davidson', 2015)

print(motorbike2.descriptive_namem())

motorbike2.update_odometer(10)

motorbike2.read_odometer()

motorbike2.increment_odometer(800)

motorbike2.read_odometer()

motorbike3 = MotorBike('Honda', 2018)

print(motorbike3.descriptive_namem())

motorbike3.update_odometer(500)

motorbike3.read_odometer()

motorbike3.increment_odometer(700)

motorbike3.read_odometer()

my_ebmw = Ebike('bmw', 2020)

print(my_ebmw.descriptive_namem())

my_ebmw.describe_b()
```

### 运行输出

```
===== RESTART: C:/Users/saifia computers/Desktop/vote.py =====

2004 BMW

This motorbike has 56 miles on the meter.

This motorbike has 156 miles on the meter.

2015 HARLEY DAVIDSON

This motorbike has 10 miles on the meter.

This motorbike has 810 miles on the meter.

2018 HONDA

This motorbike has 500 miles on the meter.

This motorbike has 1200 miles on the meter.

2020 BMW

This bike runs on a 100 -kwh battery.

>>>
```




监督式机器学习算法能够通过使用示例来应用过去学到的知识。它们通过对数据进行有根据的分析来预测未来事件。它们查看一个训练数据集并预测输出值。学习算法可以将输出与正确答案进行比较，定位输出中的任何错误，并进行自我调整，以便做出准确的未来预测。无监督式机器学习算法通常在用于训练的信息既未标记也未分类时使用。半监督式算法介于前两者之间。它们使用未标记和已标记的数据来训练自己。大部分数据是未标记的。

要理解深度学习，我们需要理解机器学习和深度学习方法之间的基本区别。对于机器学习，你需要理解以下几点。

#### 输入数据点

如果任务是语音识别，这些数据点通常是不同人说话的音频文件。如果你需要构建一个识别图像的系统，你必须用大量的图片来填充该系统。

预期输出的示例：在语音识别任务中，示例可以是不同音频文件的人工生成的转录文本。至于图像识别任务，系统的预期输出可以是不同的标签，例如猫、狗和其他不同的动物。

你还可以衡量算法是否在做正确的工作。确定算法的预期输出与其当前输出之间的差异至关重要。这种测量通常用作一种反馈信号，以调整算法所采取的路径。这种调整被称为学习。

机器学习模型将输入数据转换为有意义的输出，这是一个通过接触一些已知的输出和输入示例而学习的过程。深度学习和机器学习中的基本问题是数据的有意义转换。简而言之，就是学习流入系统的数据的有用表示。表示是数据的编码。简单来说，一张彩色图像可以成功地编码为 KGB 格式或 HSV 格式。某些任务可能难以用单一表示完成；因此，你将不得不尝试另一种。机器学习模型是关于为输入数据找到正确的表示。几乎所有机器学习算法的目标都是自动找到不同的转换，将数据转换为特定任务的表示。因此，从技术上讲，机器学习是寻找输入数据的一些有用表示，并利用系统接收到的反馈进行指导。这个简单的想法在后台工作，以解决广泛的智力任务，范围从语音识别到图像识别和自动驾驶汽车。

### 深度学习

深度学习被认为是机器学习的一个子领域，它关注的是受人类大脑结构启发并被称为人工神经网络的算法。简单来说，深度学习是一种教导计算机执行自然属于人类任务的技术。它通过示例进行学习。深度学习也是自动驾驶汽车背后的关键技术。深度学习使它们能够看到停车标志，识别图像，并在那里停下。它们知道行人长什么样。因此，即使人静止不动，它们也能立即识别出他或她，并将其与路灯柱区分开来。

深度学习以语音控制系统的形式在我们的电子设备中发挥作用。该系统倾听我们的声音并学习其语调。深度学习已经是一个热门话题有一段时间了。它正因所有正当理由而备受关注。深度学习正在为人类带来一些过去不可能实现的结果。在深度学习中，计算机模型从声音、文本或图像中学习并执行某些分类任务。这些模型具有最先进的准确性，在某些情况下甚至超过了人类水平的表现。

### 深度学习模型准确性的关键

深度学习因其高水平的识别准确性而日益普及。这有助于消费电子产品满足用户的期望。此外，它对于安全关键型应用（如自动驾驶软件）也非常有用。在过去的几年里，深度学习已经有了显著的改进，以至于现在，深度学习可以在多项任务（如图像中不同对象的分类）上超越人类。该概念最早在 20 世纪 80 年代被理论化，但直到最近才因以下原因变得有用。第一个原因是深度学习需要大量的标记数据。这就是为什么开发一个深度学习系统是一项艰巨的任务。要构建无人驾驶软件，你需要数百万张图像和视频。第二个困难是深度学习需要强大的计算能力。你需要一些高端且高性能的图形处理单元（`GPUs`），它们运行在并行架构上，这对于深度学习非常高效。

深度学习是一种从数据中学习表示的新方法，它强调学习不同层次的高度有意义的表示。深度学习中的“深度”一词并非指真实的表示。它指的是模型中存在的模型中存在的层数。层数越多，模型的深度就越大。如今的深度学习涉及数百层表示。所有数据层首先通过接触来学习，然后通过数据训练来学习。其他机器学习方法只处理一两层表示；因此它们被称为浅层学习。

在深度学习中，数据的分层系统表示是通过称为神经网络的不同模型学习的。神经网络这个术语可以在神经生物学的书籍中找到。至关重要的是要理解，神经网络并不像大脑。你的大脑不是作为神经网络工作的。大脑用来学习的机制与神经网络不同。深度学习是一个学习数据不同表示的数学框架。

### 示例

深度学习应用通常用于从自动驾驶到医疗设备等不同行业。现在它正在进入国防和航空航天领域。它被用于定位卫星等物体。癌症研究人员使用深度学习来诊断癌症。它可以在人体内定位癌细胞。深度学习现在正在帮助雇主在工人操作重型机械时提高他们的安全性。这些系统可以检测物体和人员何时处于机器的安全范围内或外。它可以提醒他们并使他们回到安全区域。深度学习系统也用于语音翻译和自动听力。你可以在家庭辅助设备中找到这样的系统，它们通常对人声做出反应。

### 神经网络是如何工作的？

大多数深度学习网络使用神经网络架构；这就是为什么深度学习模型被称为深度学习网络。传统的神经网络通常只包含 2-3 个隐藏层，而深度网络可能包含多达 150 层。大量的标记数据训练深度学习模型。它们从数据中学习特征，无需手动特征提取。




深度神经网络中一种广受欢迎的类型被称为卷积神经网络（CNN）。当你向系统输入数据时，它会学习特征。它还使用二维卷积层，使其结构非常适合处理图像等二维数据。CNN 通过将数据传递给数百甚至数千个隐藏层，自我学习以发现单张图像的多个特征。每个隐藏层都会增加系统所学图像特征的复杂程度。例如，第一层将学习如何检测图像的边缘；最后一层将学习如何检测复杂形状，这些形状对应于你希望识别的物体的多种形态。深度学习之所以大有裨益，是因为它能够从原始数据形式中自动提取特征。这个过程被称为特征学习。

### 神经网络

2010 年，神经网络曾被开发者们所冷落，但一群仍在研究这些神经网络的人开始取得一些重要突破。2011 年，IDSIA 的 Dan Ciresan 开始借助 GPU 训练的神经网络赢得图像分类的学术竞赛。这被誉为现代深度学习进程的首次成功。尽管如此，当时仍不清楚这种神经网络未来将走向何方。这方面的决定性时刻直到 2012 年才到来，当时 Hinton 的团队参加了名为 ImageNet 的大规模图像分类挑战赛。这项挑战在当时无疑难以完成。Hinton 的团队成功达到了 83.6%的准确率，这是一个惊人的突破。自那以后，该竞赛一直由不同的卷积神经网络模型主导。到 2015 年，准确率跃升至 96.4%。深度卷积神经网络（convnets）现在已成为各种计算机视觉任务的关键算法。总的来说，它们适用于所有感知任务。

深度学习在短时间内获得了极高的人气，因为它为程序员在多个问题上提供了高性能，但这并非其人气飙升的唯一原因。深度学习也是解决一些复杂问题的最佳选择，因为它完全实现了系统自动化。这在机器学习过程中曾是一个挑战。以前的技术涉及借助决策树等变换将数据转换为连续的表示空间。在深度学习系统中，初始输入是最重要的。过去，人们费力地改进初始原始输入，使其更易于处理。他们必须对表示层进行人工工程以改进输入数据。这个过程被称为特征工程。深度学习实现了特征工程的自动化，这使其成为最佳且最受欢迎的选择。这一特性简化了机器学习的工作流程。

深度学习具有变革性的原因在于，它允许你的模型同时以组合形式学习不同的表示层，而不是依次执行该过程。关于计算机视觉，深度学习通常有两个核心思想——反向传播和卷积神经网络。在 1990 年至 2010 年的 20 年间，中央处理器（CPU）的速度提升了 5000 倍。这一巨大的提升使得人们可以在家中舒适地使用笔记本电脑运行小规模的深度学习模型。这在 25 年前是不可能的。

### 线性回归

线性回归被认为是最基本的预测分析类型。线性回归背后的思想是考察两件事：第一，预测变量是否在预测结果变量方面表现良好；第二，哪些变量能够显著且准确地预测结果变量。这类回归估计通常用于解释因变量和自变量之间的关系。

在其最简单的形式中，包含因变量和自变量的方程可以简化为公式 `y = c + b*x`。如果我们分解这个方程，`c` 是一个常数，`b` 是回归系数，`y` 是估计的因变量。最后一个，‘x’，是自变量的得分。

回归变量的名称各不相同。你可以称它们为标准变量、结果变量和内生变量。如果你想深入研究基本的机器学习概念，如代价函数、梯度下降和监督学习，线性回归是最容易理解的算法之一。此外，线性回归使得理解逻辑回归算法变得更加容易。简而言之，线性回归属于监督学习算法的范畴，其目标是基于给定的数据输入来预测数值。如果我们从几何角度分析，所有数据样本都是点。线性回归通常试图定位线性函数的参数，使得不同点与主线之间的距离尽可能小。用于更新参数的算法被称为梯度下降。

让我们分析一个例子。如果你有一个数据集，包含特定区域内不同公寓的属性及其价格，你可以使用线性回归算法来找到一个数学函数，该函数将尝试根据这些属性计算和估计你的公寓价值。另一个例子可以是一家水果店，它在零售点销售水果，同时也向整个城市供应水果。你可以使用线性回归算法来减少水果浪费。

在进行编码工作之前，最好先明确你需要解决的问题。在 Kaggle 等不同网站上找到大量数据集是完全可能的。你也可以从 dominium.pl 网站获取数据。这是一个用于查找不同公寓的搜索引擎。如果你能想到任何其他收集数据来训练模型的资源，你也可以使用它。数据集很可能以.csv 文件的形式存在。主要目标是训练线性回归模型，使其能够预测公寓价格。

数据的结构与数据集本身同样重要。你需要仔细理解它。如果特征更多，理解数据将变得更加困难。接下来是初始化阶段，模型的第一个版本在此阶段诞生。初始化过程后的模型可以用于预测，但如果没有训练过程，结果很可能远非理想。

## 第 4 章：商业中的人工智能

![](img/Image00002.jpg)

许多人将人工智能（AI）与科幻小说联系起来，但实际上，它已经超越了那个范畴。AI 正在发展，并在我们的生活中变得越来越普遍。AI 目前是一个家喻户晓的名词。你是否想过是谁在操作 Alexa？AI 已经进入人类社会；然而，这个概念并不新。深度学习被认为是执行与业务相关的任务（如欺诈检测和更高级的功能）的关键。深度学习分析广泛的因素，例如与工作相关的问题。深度学习算法可用于测量不同物体的距离、它们的速度。深度学习网络计算不同的信息片段，以帮助自动驾驶汽车做出关键决策，例如汽车何时应该变道，何时应该转弯。



在商业领域，深度学习展现出巨大的潜力，并且很可能很快就会被广泛应用。深度学习模型与其他机器学习模型的不同之处在于，随着更多数据的流入，它们能够持续提升各自的性能。这将提升深度学习模型的规模，使其更加精细。你甚至可以说，深度学习模型显得更加独立。

### 商业中的人工智能

人工智能并非取代人类的创造力和智慧，而是被视为一种辅助工具。人工智能擅长处理和分析无限的数据，速度比你的大脑更快。人工智能软件可以生成综合性的行动方案，并将其呈现给人类用户。这就是人类如何利用人工智能来帮助确定其行动可能产生的后果，并简化决策过程。

人工智能是一种能够自主决策的软件。这种软件能够在程序员通常无法预见的情况下采取行动。人工智能凭借其卓越的决策能力变得异常强大。人工智能正在改变企业管理客户关系的方式。目前使用的软件，例如 `Salesforce`，需要持续的人工干预才能保持高效、准确和最新。当你用人工智能系统取代它时，一个普通的客户关系管理系统就会转变为一个智能的、自我更新和自动纠正的模型，始终满足你的客户服务需求。

关于商业中人工智能的辩论涵盖了更广泛的情感。一些人认为它将引发世界无法应对的前所未有的失业潮，而另一些人则对人们在机器增强帮助下能够实现的前景感到兴奋。人工智能已逐渐从硅谷到亚洲企业成为热议话题。如果你仔细观察周围，你会发现它正被应用于各种商业应用中，例如数据分析、自动化和自然语言处理。以下是人工智能在商业中的一些常见用途：

*   它可以用来分析客户的行为。它可以预测行为并为客户推荐产品。

*   它可以帮助你传输数据和更新文件。

*   它可以帮助你个性化营销活动，例如在互联网上展示广告和发送营销信息。

*   它可以帮助你通过聊天机器人和电话线扩展客户服务。

### 客户服务中的人工智能

市场上有几种基于人工智能的解决方案。`CommBox` 正在为寻求客户服务管理的公司赢得关注。这些解决方案帮助企业简化其运营。这些系统以具有成本效益的方式为人类提供支持，从而提升卓越的客户体验。人工智能在客户服务领域的早期应用已经展示了其降低成本、提高组织内员工保留率、培养忠诚度领域、增加收入和提升客户满意度的能力。

#### 提升客户服务

许多客户请求都很简单且常见。你的大多数客户会问你相同或类似的问题。这就是为什么你不应该犹豫使用人工智能来处理这类常见查询。它将确保你的企业专注于知识工作者和真正的专家。这样，人工智能很可能会支持人类。你的企业将会蓬勃发展，因为你将能够从你的菜单中削减一些枯燥和琐碎的工作。当你将回复常见查询的任务交给人工智能系统时，你就有更多时间专注于需要帮助的客户。

一些人工智能系统可以增强你的对话。人工智能解决方案将利用一个类似人类的机器人来培育潜在客户，每当客户提出正确的问题时，这个机器人就会弹出。人工智能机器人可以处理本质上常见的查询，这些查询可以从存储在系统中的数据集中得到回答。如果机器人无法解决查询，客户可以直接转接到能够处理和回应复杂查询的代理。

如果你想减少人们在与聊天机器人打交道时遇到的挫折感，那么人类代理与机器人协同工作是必不可少的。如果你从事电子商务业务，你应该意识到企业已不像过去那样。它们正在迅速变化。你的企业不再局限于一个城市或一个国家。它现在已经超越了物理边界。它已经遍布各大洲。当你在睡觉时，世界其他地区的客户正在定期尝试与你的企业互动。如果他们找不到人来回应他们的请求，你就错过了潜在的商业机会。人工智能系统永不休眠。对于一家全球性公司来说，这些系统至关重要。

人工智能系统最棒的地方在于它们速度极快。它们拥有无限的存储容量，并且无需进行有效的研究就能快速找到答案。它们通过提供快速的答案来确保更好的客户满意度。

#### 呼叫中心

作为客户，如果你致电客户服务代表，而他们不接听你的电话，或者他们对你所问的问题一无所知，这会非常令人沮丧。个性化是客户的期望，而不仅仅是锦上添花。人工智能解决方案帮助企业识别客户。电话中的代理可以告诉你客户在你网站上的行为。许多企业运营着传统的呼叫中心，客户被置于队列中，等待几分钟才能等到客户服务代理接待他们。客户迫切希望尽快与代理取得联系。人工智能解决方案可以帮助解决这类问题。这提高了客户满意度，同时降低了通话中途放弃率。

### 零售业务中的人工智能

实体门店不会很快消失；然而，电子商务正在日益壮大。人工智能已成为零售门店数字化的关键因素，它通过个性化客户体验以及与客户建立互动参与来实现。对于零售公司来说，人工智能倾向于创造一个消除实体销售与虚拟销售之间差距的机会。

数字化连接的零售门店能够提供独特的客户体验，并保持竞争力。店内技术应能够解决不同的业务流程，并整合战略与规划。随着时间的推移，人工智能极有可能在零售环境中无处不在。

人工智能正成为零售业主最想要的技术，因为它高效，并且可以消除人类通常留下的错误。这项技术有助于消除低效率。人工智能系统可以轻松处理通常重复性的任务。当效率提高时，收入也会增加。零售商意识到，熟练的客户服务有助于顺利运营成功的企业，这就是为什么获得一个高效客户服务技术解决方案至关重要，正如我在前一节中详细讨论的那样。



线下门店同样能从 AI 解决方案中获益。零售店可以安装机器人替代销售员，帮助顾客完成购物。消费者可以向机器人提出任意数量的问题，包括那些通常不好意思向销售员询问的问题。例如，作为顾客，你可以询问适合你肤质的产品推荐。对普通人来说，这几乎是不可能回答的问题，但对机器人而言，只要输入了正确的数据，这就是小菜一碟。这些特殊功能使购物体验高度互动化，同时也节省了普通销售员本会消耗的大量时间。

如果你经营着一家企业，你可能知道最低广告价格（MAP）被视为零售商在市场上宣传和销售产品的最低价格。如果低于此价格销售，即使不导致品牌消亡并退出市场，也会对零售业务造成不利影响。因此，追踪违反 MAP 定价的卖家至关重要。许多零售公司，如`Intelligent Model`，现在正使用 AI 为零售企业提供缓冲，以应对 MAP 价格违规行为。该 AI 解决方案被编程用于追踪不同产品并进行监控。系统会将你的产品价格与市场上其他产品的价格进行比较，同时计算亏损点——以防你为了保持竞争力而降价。一旦发生 MAP 违规，AI 系统会立即生成报告，并要求零售商采取适当措施解决问题。

AI 在企业中的首要优势之一是，运行这些 AI 解决方案的深度学习系统擅长帮助零售公司大规模积累和组织客户数据。AI 能够得出结论，并为用户创造个性化的购物体验。例如，如果一位顾客对丝绸服装感兴趣，AI 解决方案会彻底扫描她的在线搜索记录，并为你整理出相关连贯数据。当你知道顾客对丝绸产品感兴趣时，就能为她提供更具成效的购物体验。AI 解决方案还能帮助零售门店根据历史数据预测特定产品的表现。这有助于他们就特定产品的生产、存储和销售做出战略决策。他们可以停止采购显示顾客兴趣下降的产品，也可以增加顾客正在搜索和购买的产品的销量。因此，深度学习 AI 系统可以帮助企业在产品销售方面实施精准策略。此外，企业还可以根据偏好、地区、购买习惯和转化率，创建以客户为导向、针对特定客户的广告，从而发起精准营销活动。借助基于用户兴趣的广告，企业可以将整体转化率提高约百分之二到三。这类精准活动往往能提升客户的忠诚度和留存率。当你个性化他们的购物体验时，他们会感到被重视。精准营销活动很重要，因为你大约 80%的利润通常来自 20%的现有客户。你必须了解他们喜欢什么、需要什么。

如果你经营服装店，还可以在零售店安装虚拟试衣间。如今人人都很忙。人们被会议、人际关系和家务事压得喘不过气；因此，你必须通过节省他们的时间来提供便利。一个由 AI 支持的、配备数字镜子的虚拟房间可以帮助你解决这个问题。你的顾客无需试穿每一件衣服。虚拟试衣间能帮助他们在短时间内试穿大量服装，这对你的业务非常有益。同样，化妆品公司可以在不实际涂抹产品的情况下，检查产品是否与顾客的肤色匹配。让他们虚拟试用吧。

### AI 在医疗保健领域

人工智能正逐渐以各种方式进入所有领域。它已成为几乎所有大型工业部门不可或缺的组成部分。尽管如此，人们仍然认为，有大量空间可以容纳能够改变企业运营模式的革命性想法。AI 可以通过多种方式帮助医疗行业。其核心是创建你需要分析的大型数据湖。医疗行业从不缺乏数据，但当你着手分析和整合这些数据池时，事情会开始变得混乱，因为你不知道该怎么做，也不知道需要投入多少员工。医疗保健既是一门业务，也是一门科学领域，你需要数据来获得优势。为了获得真正的优势，你的数据需要被汇集并整合成统一的形式，以便任何人都能实时访问。数据整合的最大障碍在于其存储形式不连贯。AI 解决方案可以帮助你实时收集和整合数据，使其对任何非技术背景的人都可访问。例如，如果你知道有多少流感患者就诊，他们接受了哪些检查，服用了什么药物，以及完全康复花了多少天，你就能获得巨大的收益和优势。你可以利用这些数据来预测平均康复时间和不同药物的有效性。下次接诊患者时，你可以给他使用迄今为止最有效的药物。数据将通过深度分层比较不断自我改进，帮助你在未来做出更好的医疗决策。

AI 在医疗保健领域的首要优势之一是，它在患者医学影像诊断方面展现出巨大前景。放射学领域对人工智能的需求日益高涨。这有助于实现个性化治疗。医生将能够定位特定的心血管疾病、微小的潜在骨折、隐匿性疾病和内部损伤。

医疗保健部门可以利用 AI 创建虚拟护士，他们随时待命，协助患者并监测其在用药和饮食期间的健康状况。他们将高效快速地跟进用药时间表。你可以向这些护士输入大量数据，使其表现出类人的性能。深度学习系统最适合这些护士机器人，因为它们将从每次新经验中不断学习。你可以进一步建模，使其理解不同的图像和文本片段。

### AI 在金融领域



人工智能从过去的数据中学习。这是一个事实。AI 在金融服务领域取得成功是相当自然的，因为它将从过去的错误中学习，并改进未来的流程。当我们谈论金融机构时，信用卡是当今最常见的事物。信用评分在当今非常重要。我们使用这个评分来确定一个人是否有资格获得新的信用卡。问题在于，你不能简单地将他们标记为合格或不合格。在做出这样的决定之前，有一系列因素需要考虑。你必须考虑的主要因素包括个人的还款习惯、个人当前需要偿还的贷款总数以及现有信用卡的总数。这些因素用于定制信用卡的利率，以便对向用户提供信用卡的金融机构来说是合理的。如果你部署人工来完成这项任务，基于这些因素计算将需要数天时间。那么，一个能够扫描大量数据集来计算相关人员是否有资格获得信用卡的 AI 系统呢？处理时间可能会缩短数天甚至数小时。你这种类型的 AI 系统应该有数据输入点来输入用户的数据。该系统将与现有和旧的数据集进行多次比较以得出结果。AI 通常建立在深度学习系统之上，这些系统会随着时间的推移不断学习。最显著的一点是，出错的机会很小，尤其是在分析大量数据时。

金融业务是一项棘手的业务，充满了欺诈和其他类似的事情。每家企业都旨在降低可能对其造成重大损失的风险状况。最大的风险因素是，你从银行等金融机构获得的贷款是从别人的账户中取出的。它不属于银行；因此，风险因素很高。如果发生欺诈，机构必须全额偿还给贷款人。这就是为什么银行非常重视欺诈及其检测。在欺诈检测和保障交易方面，AI 是首选。AI 系统将追踪申请信用卡的人过去的消费行为。在这些行为之上的是他使用来自另一个国家的卡片的习惯，就在卡片在另一个地点使用后几小时内。它还包括提取对该账户来说不寻常的金额。任何异常都会引起 AI 系统的注意，然后系统会发出红色警报，提醒机构所有者。该系统可能会为正确的交易发出警报。你可以纠正它，系统将从这次纠正练习中学习并改进。

AI 在不久的将来可能扮演的顶级角色之一是在交易系统中。AI 已经进入了这个金融系统，但仍然还有很长的路要走。不同的投资公司现在依赖 AI 系统和数据科学家来计算金融市场中特定股票的未来模式。交易和投资取决于系统准确预测未来的能力。机器在这方面很出色，因为它们可以在短时间内处理大量数据集。你还可以教机器观察过去和现在数据中存在的不同模式。在此基础上，机器可以准确预测这些特定模式在未来可能如何重复。可能会有异常情况，比如 2008 年金融危机和 2020 年冠状病毒（COVID-19）金融动荡期间发生的那样，但这些异常情况即使对超人来说也太多了。虽然人类可以预测这类异常情况，但 AI 系统可以比人类快得多地完成。你可以训练深度学习 AI 系统来研究数据集，找出预测金融市场中这些异常情况的触发因素。你可以在未来留意这些触发因素，以预测相同的情况是否会在不久或遥远的将来发生。AI 可以帮助公司确定客户应该投资的正确投资组合以获得合理利润。这些系统通过研究市场相当长一段时间，分析过去和现在的趋势以及特定股票的走势来做到这一点。它们会生成一份详细的报告，清楚地指明风险和收益。它们可以建议投资者买入、持有或卖出特定股票。风险承受能力下降的股票会进入 AI 系统的雷达范围，投资者会收到警报。同样，如果市场显示出疲软和可能下跌的迹象，AI 系统会进行预测并提醒投资者，以便他们对自己的投资更加谨慎。它们甚至可以建议，如果市场有任何反弹的机会，是否应该留在市场中，或者如果熊市在一段时间内占据市场，是否应该退出。

## 第五章：深度学习的实际应用

![](img/Image00002.jpg)

深度学习正在将世界重塑为一个更高效、更安全的版本。你能想象一个没有道路交通事故和路怒症事件的世界吗？每天都有很多手术失败。你愿意看到一个没有手术失败事件的世界吗？深度学习应用对普通人来说可能显得有些虚幻，但它们是现代世界的现实。

本章将带你了解深度学习在当今世界不同领域的应用。你将了解这些应用将如何影响你，并改善你周围人的生活质量。你将了解深度学习迄今为止如何影响世界，以及它将如何很快影响世界。你还将了解深度学习的伦理影响。我将解释深度学习如何致力于解决人类在现代世界面临的问题。

### 自动驾驶汽车

我在前面的章节中简要提到了这个应用。在本节中，我将解释它的工作原理以及它能给普通人的生活带来哪些积极变化。深度学习正在将这个神话变为现实。无人驾驶汽车现在已经成为现实。构建自动驾驶模型是一项非常困难的任务。为了实现这一目标，你必须向模型输入大量的数据包。它使用这些数据来训练自己并学习驾驶技术。完成后，你可以在受控和安全的环境中测试该系统。Uber AI 实验室正在致力于创建无人驾驶汽车和无人驾驶汽车送餐。特斯拉已经推出了其自动驾驶模型，这相当令人惊叹。

问题在于我们考虑不可预测的情况时开始出现。对于 AI 系统来说，正常情况不再是问题。它可以识别停车标志、红灯、转弯、斑马线和限速标志。它可以计算与道路上并行行驶的不同车辆的安全距离。它的决策能力也相当出色，因为它可以在瞬间做出决定，以保护乘客免受事故伤害。摄像头分辨率很高，在处理陡峭道路或下坡等意外情况时非常有效。然而，问题在于一些不可预测的情况的发生，即使是人类也无法将其添加到 AI 系统中。

深度学习无人驾驶系统正在接受训练，以留意道路堵塞、交通拥堵和陷阱。然而，人们仍然担心，如果汽车遇到其摄像头无法检测到一辆超速行驶的汽车的情况，会发生什么？如果它无法为撞击做好准备，更不用说避免撞击了，那该怎么办？我认为这些问题的最佳答案是拥有更复杂场景的数据。当系统有更多数据可供处理时，系统处理复杂场景将变得容易得多。

### 自然语言处理




人类发现要理解不同语言在语法、细微差别、语义、讽刺和表达方式上的复杂性非常困难。这种理解能力是人类最难掌握的技能之一。要理解这些，可能需要数月甚至数年的时间。只有经常参与各种社交活动，才能学会对不同问题和手势做出恰当回应，从而建立起针对这类场景的个性化表达方式。自然语言处理（NLP）借助深度学习，模拟了人脑的处理过程。它旨在通过训练机器捕捉语言的细微差别并给出恰当回应，来实现相同的目标。

### 为无声电影添加声音

为了实现这一目标，深度学习系统需要能够合成不同的声音来匹配无声音频。通常，系统会使用 1000 个视频示例进行训练，这些示例中包含鼓棒敲击不同表面产生多种声音的录音。深度学习模型会将视频帧与预录声音数据库关联起来，通过匹配特定场景的动作来选择播放相应的声音。通常会有一个评估系统来判断视频中的声音是真实的还是合成的。

就像通过解读视频中的动作为无声电影配音一样，也存在一项任务，可以将一种语言的单词、句子和短语翻译成另一种语言。你可以构建一台能够自动将一种语言翻译成另一种语言的机器。

### 文本生成

这是另一个有趣且具有挑战性的任务，借助深度学习可以轻松完成。深度学习系统可以学习一段文本，并逐词生成新的文本。模型知道如何拼写、造句、使用标点符号，并能捕捉不同的文本风格。这个系统需要大型循环神经网络，用于理解不同元素之间的关系并生成文本。

### 预测地震与检测脑癌

深度学习可以帮助预测未来的地震。你可以教计算机进行粘弹性计算，从而预测地震。预测基于正确的计算。你必须计算并比较地壳下构造板块发出的地震读数。只有准确的比较才能帮助你获取关于可能即将发生的地震的正确数据。时间在地震预测中至关重要。如果人类执行计算任务，会消耗大量时间。如果计算机来做，速度会比人类快，但还不足以避免灾难。深度学习系统可以将计算时间缩短 50,000%。这种速度有助于在未来避免灾难性事件。

同样，另一种与人体相关的灾难也可以在它对身体造成破坏之前被检测出来。深度学习模型可以在手术过程中识别出侵袭性脑癌细胞。神经网络与拉曼光谱技术结合，使外科医生能够发现癌细胞，并降低手术后残留癌症的几率。

### 深度学习的未来

深度学习在过去几年里已经成为一颗明星。深度学习训练方法因其对机器的人性化改造而广受认可。许多通常在企业 AI 平台中发现的高级自动化能力，都得益于机器学习的快速发展。如果你是一名已经掌握神经网络基础知识的数据科学家，你可能需要时间来跟上卷积、生成和循环深度学习算法相关的复杂性。这项技术有可能对普通开发者变得过于复杂。一些专家认为，这项技术将在不久的将来被简化，并比现在更容易理解。

机器学习已经在日常生活中发挥着重要作用。当你告诉手机为你获取信息，或者在 Bing 或 Google 中输入关键词并获得所需结果时，你正在受益于深度学习的奇迹。深度学习并不关注具有自我意识、意图接管世界的机器。深度学习源于计算机科学的根基，同时运用了相同的概念和技术。在这个过程中，人类为系统提供数据进行分析，并返回反馈，通过纠正错误来改进系统。系统根据输入数据中存在的模式进行改进和调整。这种无需显式编程即可自我发展，并能适应新输入数据带来的环境变化的能力，使机器学习成为市场上一种积极、不断进化且强大的工具。

深度学习模型的价值在于它无需直接的人工监督。以一个备受争议但非常有用的深度学习面部识别系统为例，通过该系统可以识别不同的子结构，如嘴巴、嘴唇、鼻子、眼睛、前额、脸颊和眉毛。你需要向系统输入面部的不同分解特征。例如，你必须将人眼分解为虹膜、瞳孔和角膜。在初始阶段，系统必须学会识别鼻孔、眉毛、酒窝和双下巴。当它学会这些后，就应该继续学习识别人脸并区分男性和女性。

深度学习进一步革新了这一概念。深度学习软件通过系统识别的不同功能层得出结论。深度学习令人惊叹；这就是为什么它吸引了来自谷歌和其他科技巨头的巨额投资。

应用开发者社区可能会利用不同的编程抽象，以少量代码快速编写算法功能。开发者可能会采用开放、集成、基于云的开发环境，这些环境将提供对更广泛算法库的访问。

## 第六章：人工神经网络

![](img/Image00002.jpg)

人工神经网络是人工智能的驱动力。人工神经网络通常是你可以在机器学习过程中使用的工具。顾名思义，这些网络的灵感来源于人脑。它们的设计旨在复制人脑的学习方式。神经网络通常由输入层和输出层组成，还有一个隐藏层，该层包含不同的单元，这些单元会转换成输出层可以利用的东西。这些网络被认为是发现模式的绝佳工具，这些模式对于程序员来说极其复杂，难以整理并教给机器识别和学习。

神经网络，也被称为感知器，自 20 世纪 40 年代就已问世；但直到几十年前，当它们被用于创建与人工智能概念相关的系统时，才走到前台。这些网络通常基于一种称为反向传播的技术，该技术允许这些网络在结果与程序员最初期望不符的特定情况下调整隐藏神经元层。人工神经网络可以做任何事情，比如识别狗，但它可能认不出猫。深度学习神经网络略有不同，因为它们具有多层网络，可以从对象中提取特征，直到识别出它们正在寻找的东西。




如果你想了解深度学习神经网络的概念，可以想象一条生产线。在这条生产线中，你将数据集作为生产的原材料。当你将原材料（即数据集）输入系统后，输入内容会被传送到传送带上。系统中的每一层都会提取多组高级特征。如果你的神经网络被设计用于识别特定物体，第一层会分析图像像素的亮度。与第一层并行的下一层可以根据相似像素的线条，识别图像中的不同边缘。经过这个过程后，下一层会识别不同的纹理和形状，如此循环往复。当到达第四层和第五层时，你的深度学习系统将能够创建一些复杂的检测器来识别特征。这个系统能够推断出嘴巴、眼睛、鼻子等不同元素通常会同时出现。

当研究人员充分训练系统后，它可以为可能的结果打上标签，然后使用反向传播过程来纠正已犯的错误。一段时间后，深度学习神经网络将能够在没有任何人类帮助或输入的情况下执行分类任务。这就是这些系统被称为人工智能的原因，因为它们的学习方式与人脑类似。

神经网络有不同类型，每种都有其特定的用途和一定程度的复杂性。最基本的神经网络类型之一称为前馈神经网络，它允许信息单向流动，从输入传递到输出。

### 神经网络能做什么？

人工神经网络可以做很多事情，比如生成逼真的 CGI 人脸、翻译活动和读心术。它可以在你的猫在院子里玩耍时照看它。神经网络的基本工作是在不同的数据库中发现模式。神经网络执行的具体任务包括将数据集分类到不同类别、将数据聚类到未定义的类别，以及通过使用过去事件来预测未来事件。这包括预测地震、股市走势和票房评分。

神经网络学习东西就像我们通过经验学习一样。神经网络需要原始数据来吸收和学习。你能获取并输入网络的数据越多，网络可能表现出的准确性就越高。你可以将网络与人类通过反复练习任务来学习的倾向相比较。当你不断重复做某件事时，你会逐渐变得更擅长处理任务。最终，你会犯更少的错误。当你训练神经网络时，它会将数据分成三组：第一组是训练集，帮助你的网络在其节点中建立不同的权重。完成后，你可以使用验证集数据来微调网络。最后，你可以使用测试集来查看是否能成功将任何输入转换为所需的输出。

程序员在技术层面面临的一个更大挑战是网络训练不同网络所消耗的时间。最大的问题是神经网络通常是黑盒子，用户将数据放入其中，然后接收答案。

### 基本结构

人脑由大约 860 亿个被称为神经元的神经细胞组成。这些细胞与数千个其他被称为轴突的细胞相连。人工神经网络通常由多个节点组成，这些节点模仿人脑中发现的其他神经元。大脑中的神经元相互连接，并且彼此之间保持持续的互动。人工神经网络的节点接收输入数据，然后对该数据执行一些简单的操作。结果随后传递给其他神经元。节点的输出被称为节点值或激活值。人工神经网络能够通过改变权重值来快速学习。权重可以定义为与神经元相连的东西。在实现之前理解一些基础知识是很有帮助的。在更高层次上，循环神经网络可以处理序列，如句子、股票价格、传感器测量值等。循环神经网络中的“循环”意味着输出成为下一步学习的输入。在序列的每个元素上，循环神经网络模型不仅考虑输入，还考虑它对过去元素的记忆。

### 卷积神经网络

卷积神经网络是一种深度学习神经网络，在 90 年代开始使用，如今已变得非常流行。程序员在图像识别方面取得了非常令人印象深刻的结果。卷积神经网络通常由小块神经元组成，这些神经元具有不同的参数，如偏置和权重，系统可以学习这些参数。卷积神经网络的不同之处在于，它明确假设你正在向它输入图像。这个假设允许卷积神经网络在架构中编码不同的内在属性，以识别图像中的特定元素。

要理解这些卷积神经网络的工作原理，你应该分析你是如何识别事物的。例如，如果你看到一张特定的脸，你认出它是因为它具有特定的结构，如头发、耳朵、鼻子和眼睛。为了判断某物是否看起来像一张脸，我们会观察这个东西，并在大脑中勾选清单，比如鼻子、脸颊、眼睛和耳朵。当清单完成时，我们确信这是一张脸，我们的大脑会这样标记它。有时我们面对的一张脸没有眼睛，因为它被垂在额头上的头发遮住了。尽管如此，我们的大脑仍然将其归类为一张脸，因为它已经勾选了其他特征。但要确定你看到的是不是一张脸，你应该知道鼻子、耳朵、眼睛和下巴。你应该首先能够识别它们，然后才能继续识别这张脸。你的大脑应该经过训练，能够识别那些看起来与包含鼻子、耳朵和眼睛的特征相似的线条、形状、边缘和纹理。这就是卷积神经网络在被赋予识别它所见人脸的任务时预期的工作方式。

#### 卷积操作

密集连接层和专门层之间的基本区别在于，密集层倾向于学习输入空间中的全局模式。相比之下，专门层或卷积层在小的二维窗口中学习局部模式。我们可以说，卷积层的主要目的是检测不同图像中的特征或可视化特征，例如颜色下降、边缘和线条等。这很有趣，因为一旦系统在某个特定点学习了一些特征，当你稍后要求它识别时，它就能立即识别出来。另一个重要特征是，卷积层倾向于通过建立和保留一些空间关系来学习模式。例如，第一卷积层可以学习某些元素，如边缘，第二层可以学习由网络在前一层学习的不同元素组成的不同模式。这个过程一直持续下去，直到网络有效地学习到一些复杂的视觉概念。



卷积层通常处理称为特征图的 3D 张量，具有宽度和高度两个空间轴以及深度轴。例如，对于 RGB 彩色图像，深度维度为 3，因为图像有三个通道：蓝色、红色和绿色。如果处理的是像 MNIST 数字这样的黑白图像，深度轴的维度为 1，即灰度级别。

对于 MNIST 数字，神经网络的输入很可能是一个深度为 1、高度和宽度为 28 的二维神经元空间。第一层神经元与输入层神经元连接，执行卷积层的功能。并非所有输入神经元都与包含隐藏神经元的第一层神经元建立连接。

隐藏层（也是第一层）的每个神经元最终将连接到输入层的大约 25 个神经元，形成一个 5×5 的小神经元区域。可以将这个区域想象成一个在 28×28 神经元输入层上滑动的 5×5 窗口。无论窗口滑动到哪个位置，隐藏层中都有一个神经元进一步处理信息。

#### 池化操作

卷积神经网络通常由卷积层后紧跟池化层组成。池化层的基本任务是简化网络通过卷积层接收的信息，从而创建一个易于其他层处理和读取的精简信息版本。

在 MNIST 示例中，我将选取卷积层的一个 2×2 窗口，并在池化层内将这些信息综合到一个点。精简信息的方法不止一种，最常见的方法称为最大池化。

#### 使用 Keras 实现

让我们看看如何使用 Keras 编程实现一个卷积神经网络示例。需要为卷积和池化阶段指定不同的参数值。在此例中，我将使用一个简化模型，其在所有维度上的步幅为 1，并使用零填充。步幅是允许窗口滑动的步长大小，而填充是在图像周围用零填充。

让我们看一个简单的模型。为了构建深度神经网络，我将堆叠多个层。

构建卷积神经网络的第一步是加载数据集。MNIST 数据集通常作为 Keras 库的一部分提供，因此可以轻松加载。该数据集包含约 70,000 张图像，其中约 60,000 张用于训练，约 10,000 张用于测试。加载数据集时，`X_train`和`X_test`包含图像，而`y_test`和`y_train`包含这些图像代表的数字。

```python
from keras.datasets import mnist

# This code will download the mnist data and will also split it into train and test sets

(X_train, y_train), (X_test, y_test) = mnist.load_data()
```

现在让我们仔细查看数据集中的图像，以了解处理对象。我将尝试绘制数据集中的第一张图像，并使用`shape`函数检查其大小。

```python
import matplotlib.pyplot as plt

# In this line of code I will plot the 1st image that is present in the dataset

plt.imshow(X_train[0])

# This will check the image shape

X_train[0].shape
```

MNIST 数据集中每张图像的形状为 28×28，因此无需检查所有图像的形状。在下一步中，我将重塑数据集输入`X_train`和`X_test`，使其符合模型训练时的预期形状。

```python
# This block of code will reshape data to fit the model

X_train = X_train.reshape(60000,28,28,1)

X_test = X_test.reshape(10000,28,28,1)
```

现在是构建 CNN 模型的时候了。让我们开始。

```python
from keras.models import Sequential

from keras.layers import Dense, Conv2D, Flatten

# This code will create the model

model = Sequential()

# This code will add multiple model layers

model.add(Conv2D(64, kernel_size=3, activation='relu', input_shape=(28,28,1)))

model.add(Conv2D(32, kernel_size=3, activation='relu'))

model.add(Flatten())

model.add(Dense(10, activation='softmax'))
```

代码中提到的模型类型是`Sequential`。这是在 Keras 中构建 CNN 模型最简单的方法之一，允许逐层构建模型。前两层是`Conv2D`层，称为卷积层。第一层中的 64 和第二层中的 32 通常是每层中的节点数。可以根据数据集大小调整这个数字。

`kernel_size`通常是卷积的滤波器矩阵大小。大小为 3 的内核表示我们将有一个 3×3 的滤波器矩阵。`activation`是层的激活函数。`Dense`是将在输出层中使用的层类型，是神经网络中使用的标准层类型。

在下一节中，我将编译模型，这需要三个参数：`metrics`、`optimizer`和`loss`。`optimizer`控制深度学习模型的学习率。我将使用`adam`作为优化器，它在许多情况下都是一个非常好的优化器。`adam`优化器在训练过程中调整其学习率。模型的学习率决定了模型最优权重的计算速度。如果学习率较低，可能会在特定点上获得准确的权重，但计算时间可能更长。我将使用`categorical_crossentropy`作为损失函数，这是分类中最基本和常见的选择。分数越低，模型性能可能越好。为了便于解释，我将使用`accuracy`指标来检查模型训练时的准确率分数。

```python
# This block of code will compile the model by using the accuracy for measuring the model’s performance

model.compile(optimizer='adam', loss='categorical_crossentropy', metrics=['accuracy'])
```

最后一步是训练模型。我将在模型上使用`fit()`函数，参数为`train_X`和`train_y`。`epochs`数量是模型遍历数据集的次数。`epochs`数量越多，模型改进越明显。超过特定点后，模型在`epochs`期间可能停止改进。以下示例中的`epoch`设置为 3。

```python
# This block of code will train the model

model.fit(X_train, y_train, validation_data=(X_test, y_test), epochs=3)
```

如果需要查看模型对测试数据的一些实际预测，可以使用`predict`函数。它将提供一个包含大约 10 个数字的数组。

```python
# This block of code will predict the 1st 4 images from your test set

model.predict(X_test[:4])
```

## 第 7 章

### 使用 Keras 进行深度学习

![](img/Image00002.jpg)

Keras 被认为是最强大且易于使用的开源 Python 库，用于深度学习模型的开发和评估。它包含不同的计算库，如`TensorFlow`和`Theano`。它还允许你在短短几行代码内定义和训练各种神经网络模型。我将尝试找出如何使用 Keras 在 Python 中创建深度学习网络模型。

使用 Keras 开发深度学习模型时，无需编写大量代码。以下是基于 Keras 创建不同模型所涉及的步骤分解：

*   首先需要学习加载数据。
*   其次是定义 Keras 模型。




### 下一步是编译 Keras 模型。

### 然后你需要拟合 Keras 模型。

### 下一步是评估 Keras 模型。

### 然后你需要学习将所有内容整合在一起。

### 最后一步是进行预测。

在开始创建模型之前，有一些先决条件。首先，你的系统上应该安装了 Python 2 或 3。你也应该将其配置好。下一个要求是你应该安装 SciPy 和 NumPy，并同样配置好它们。下一步是正确安装并配置 Keras 以及一个后端（TensorFlow 和 Theano）。

在一些平台上安装 Python 环境可能是一个挑战。首先需要安装 Python，然后还有其他包需要安装。我假设你一直在使用 Linux、Windows 或 Mac 作为操作系统。你将学习如何借助 pandas 准备数据。第一步，你需要下载 Anaconda。这是一个用于科学计算的免费 Python 环境。你可以通过访问 Anaconda 的主页来下载它。点击菜单中的 Anaconda。然后点击 Download 开始下载过程。

选择适合你所使用平台的下载版本，例如 Linux 和 Windows。选择图形安装程序并下载软件包。下一步是在你的系统上安装该软件包。双击你刚刚在系统上下载的文件。现在按照系统发出的说明操作。现在启动软件包并更新它。

### 数据加载

这方面的第一步是定义不同的类和函数。我将使用 Python 的 NumPy 库来加载数据集。我还将使用 Keras 库中的类来定义模型。让我们看看你将需要的导入。

```python
# This is the first step to set up a deep learning model with keras
from numpy import loadtxt
from keras.models import Sequential
from keras.layers import Dense
```

我将使用 Pima Indians 数据集，这是一个标准的机器学习数据集，你可以在 UCI 仓库中找到并获取。它显示了 Pima Indians 患者的医疗记录，并帮助你分析他们在过去五年内是否患有糖尿病。

这个问题是一个二元分类问题。所有描述每个患者的输入变量都是数值型的，这使得它能够顺利地与通常期望输入和输出为数值的神经网络一起使用。你应该下载数据集并将其放在保存 Python 文件的同一个库中。给它一个带扩展名 `.csv` 的名字。你可以使用 NumPy 函数 `loadtxt()` 来加载数据集。大约有八个输入变量，以及一个输出变量。

这些变量将处理不同的特征，例如糖尿病的系谱函数、患者的年龄、患者的血压、体重指数以及一位女性怀孕的总次数。

```python
# This code will help load the dataset
dataset = loadtxt('pima-indians-diabetes.csv', delimiter=',')

# The following code will split the dataset into input (X) and output (y) variables
X = dataset[:,0:8]
y = dataset[:,8]
```

### 定义模型

你可以借助一系列不同的层在 Keras 中定义一个模型。我将创建一个顺序模型，然后一次添加不同的层，直到达到完美的网络架构。首先要做的是确保输入层具有正确的输入特征数量。你可以使用 `input_dim` 参数来指定它。将其设置为 8。

```python
# The following code will define the keras model
model = Sequential()
model.add(Dense(12, input_dim=8, activation='relu'))
model.add(Dense(8, activation='relu'))
model.add(Dense(1, activation='sigmoid'))
```

我通过提及将用于处理信息和训练模型的层数来定义了模型。下一步是使用底层不同的数值库（如 TensorFlow 和 Theano）来编译模型。后端选择最佳方式来表示网络，以便在 GPU 或 CPU 等硬件上运行。当你编译模型时，你必须指定训练模型时所需的附加属性。你必须记住，训练网络意味着你必须为模型找到最佳权重。

指定损失函数对于评估权重是必要的。你可以使用优化器来为你的网络搜索不同的权重。优化器可以被定义为一个高效的随机梯度下降算法，也称为 ‘adam’。它是梯度下降的一个顶级版本，因为它能自动调整自身，并在广泛的问题中给出出色的结果。

```python
# This block of code will compile the keras model
model.compile(loss='binary_crossentropy', optimizer='adam', metrics=['accuracy'])

# This line of code will fit your Keras model on your dataset
model.fit(X, y, epochs=150, batch_size=10)

# This code will evaluate your Keras model
_, accuracy = model.evaluate(X, y)
print('Accuracy of your deep learning model: %.2f' % (accuracy*100))

# This will help you make class predictions with your model
predictions = model.predict_classes(X)
```

## 第 8 章

### 深度学习应用

![](img/Image00002.jpg)

在过去几年中，深度学习被应用于从计算机视觉到自然语言处理的各种问题。在许多情况下，深度学习超越并胜过了其前身。深度学习现在正被广泛应用于学术界和工业界，以构建高度智能的系统，协助人类完成各种任务。在本章中，我将带你了解目前在市场上运行的几个令人惊叹的深度学习应用。深度学习有许多不同的应用。深度学习是一个在过去几年中见证了疯狂进展的领域。所有这些进步都得益于一段时间以来不断涌现的惊人项目。最近对 AI 工程师和数据科学家的需求急剧上升。这种激增是因为我们需要海量数据来让我们的生活变得更好。

### 社交媒体情感分析器

这个项目是最有趣和最具创新性的项目之一。社交媒体、YouTube 和 Twitter 就像大数据的海洋，企业可以利用它们来获得相对于其他企业的优势。挖掘这些数据可能是你在各自业务领域取得成功的关键。你能够以多种方式理解不同的观点和用户情绪。此外，这个项目在数字营销和品牌建设方面非常有效，可以解读客户对特定服务或产品的反应或意见。这个项目是初学者在入门阶段可以利用的 AI 项目之一。为了训练系统，开发者可以根据系统的需求分析社交媒体帖子、客户评论和推文。

Twitter 数据对初学者非常有帮助，因为一条推文包含大量的标签、用户位置以及许多其他相当容易分析的内容。通过使用 Twitter 数据集，你可以获得大量数据，因为它包含数千条推文。

### Detectron




Detectron 是 Facebook AI Research 开发的一个利用目标检测算法的系统。该项目使用 Python 编写，并基于 Caffe2 框架构建。该程序可以帮助你检测单个视频中的所有对象，即使视频是实时播放的。该项目包含超过 50 个训练好的模型。项目的目标是提供一些高性能、高质量的代码库，以研究系统检测到的不同对象。这是一个令人惊叹的深度学习项目。

### Project Debater

说服他人并改变其思想和观点的艺术是一块难啃的骨头。辩论的艺术对我来说一直显得有些虚无缥缈。你不必同意或与对手争论。辩手的目标不是为自己听到并相信的观点辩护。相反，他必须剥离对手的逻辑，并将自己的论点灌输到对方的脑中。辩手不仅陈述事实，并用逻辑和论点挑战对手。他还试图诉诸观众的情感，以说服他们他所说的是正确的且在道德上是好的。辩论确实是一项高度认知的活动，似乎是人类独有的。但自从 IBM 的 AI 系统 Project Debater 推出以来，情况发生了变化。Project Debater 与世界顶级的辩论冠军进行了对决。她输了，但她在舞台上展示的精彩表现在深度学习 AI 系统的历史上是前所未有的。该项目旨在帮助人类消化小块信息，通过就给定主题进行正反两方面的辩论，使我们消息灵通。该项目是 IBM 的智慧结晶。它源自该公司与人类对决的 AI 系统谱系。

该项目的一个缺点是它无法诉诸观众的情感，这或许就是为什么人类赢得了比赛。观众投票支持了他。Project Debater 在知识和认知能力上并不落后，只是未能在辩论中注入足够且恰当的情感。

### 肺癌检测

这是另一个对研究人员意义非凡的项目。肺癌检测一直是这种疾病中最难诊断的形式。以前医生用肉眼检测，这很困难，因为结节太小，难以检测。结果，癌症被发现时往往已到晚期。在某些情况下，它甚至完全没有被检测到。结节的外观可能千差万别，这让花费多年时间了解其变化形状的医生们感到困惑。

深度学习系统被用来训练某些算法，帮助医生高效地分析一堆 CT 扫描图像。科学家在由高端 GPU 驱动的神经网络上训练深度学习模型。这些系统比 CPU 快约 50 倍，这使得医院有望在 10 分钟内得到结果。它平均为医生节省了大约 4-5 小时的工作时间。

### 图像放大

Google Brain 设计了一款新软件，能够从像素化的小图像中创建详细的图像。该软件通过放大来增强图像。它从微小的图像源中恢复图像的全部特征。如果你向系统输入 8 * 8 的源图像，Google Brain 的软件将从源图像创建完整的图像。

### IBM Watson

2014 年，IBM 为其人工智能部门开设了一个新的总部，即 IBM Watson。在其玻璃塔内，他们展示了这台机器。它是一台超级计算机，结合了复杂的分析软件和 AI，以实现作为回答人类问题的机器的最佳性能。这台超级计算机是一个开放的多色平台，将允许你自动化 AI 的生命周期。

为该系统提供动力的计算技术的应用是无穷无尽的。该设备可以执行文本挖掘操作，也可以对大量非结构化数据进行复杂的分析。该系统还可以支持搜索引擎。该系统可应用于医疗保健系统、数据分析、教学助手和聊天机器人。

## 第 9 章

### 深度学习的伦理影响

![](img/Image00002.jpg)

深度学习系统正因其在欺诈检测、语言学优化、研究进行、艺术创作和不同语言翻译方面的应用而日益普及。这些系统是智能的，并且正在为所有好的理由改变人类的生活。这些系统正变得越来越强大，使我们周围的世界变得高效和丰富。Facebook、Microsoft、Alphabet、Amazon 等科技巨头以及 Elon Musk 等一些个人正在引发一场辩论，即现在是时候就人工智能的无限应用展开辩论了。在多个方面，这是一个讨论伦理和风险管理的新前沿，无论是作为现有技术还是新兴技术。

人们越来越担心 AI 将统治世界，而人类将像奴隶一样生活。这在目前看来可能是一个牵强的观点，但没有人能否认未来的可能性。威尔·史密斯的电影《我，机器人》就是一个超级智能 AI 可以智胜人类并接管世界的清晰例子。电影展示了一个 AI 系统如何失控并变得自主，控制电网和其他人造系统。机器人被看到在该地区巡逻并杀害人类。顶级专家担心这种机器的崛起。最大的担忧是如果 AI 学会自我编程会发生什么。

#### 工作岗位的流失

深度学习 AI 的第一个伦理影响是工作岗位的流失。目前的劳动力层级关注的是自动化。世界在自动化工作方面变得越来越熟练。人们承担复杂角色的空间很小，从曾经主导前工业世界的体力劳动转向全球化社会中专注于行政工作的高度认知劳动。看看卡车运输领域。美国卡车运输行业有数百万员工。如果你让自动驾驶卡车充斥道路，他们会怎么样？目前，Elon Musk 承诺推出自动驾驶卡车技术。工作岗位的流失只是问题的一面。积极的一面是事故风险会降低，这使得自动驾驶卡车成为一个符合伦理的选择。类似的情况也可能发生在办公室工作人员和美国、英国等发达国家的大多数劳动力身上。

这确实是最直接的担忧。AI 在这方面带来了复杂的情绪。越来越清楚的是，AI 并不是工作杀手。相反，使用的术语是类别杀手。某些类别的工作最终将被 AI 淘汰。例如，计算机系统已经在织布领域取代了人类。就业已经从一个类别转移到另一个类别。当 AI 系统成熟并掌握在普通人手中时，同样的事情也可能发生。研究经验表明，当 AI 接管世界时，类别损失是不可避免的。高度针对性的领域是需要全天候运行的客户服务和专业服务就业。公司将能够解放其人力资源，投入到更具认知性的任务中。



这一新动向正加剧人们对不同行业劳动力被取代的担忧。人工智能正在加速不同业务流程的数字化转型。随着不同公司期待调整并实施多项人工智能战略，现在是时候思考与员工进行坦诚对话是否重要了。最新研究表明，将人工智能系统与人类团队合作的公司在提高产出方面展现出可喜的成果。他们的表现远优于那些完全用人工智能系统取代人类的公司。另一方面，员工们欢迎这些决定。他们对于与机器作为同事一起工作感到更加自在，而不是将它们视为竞争对手和潜在的替代者。

### 不平等

第二个伦理问题是，当机器开始赚钱而人类在家闲坐时，财富分配会发生什么变化。如果我们谈论不同的服务和商品，大多数公司依赖于按小时计酬的工作。通过使用人工智能，公司大幅减少了对人力的依赖。这意味着收入将流入少数人的口袋。结果，拥有人工智能驱动公司的个人将持续赚取大量金钱。

另一方面，社会的财富差距将继续扩大。初创公司创始人将获得巨额利润。硅谷现在的员工数量已少于过去。

### 人性

人工智能机器人能够从每次经验中更快地学习，并持续自我改进。它们在模拟人际关系和对话方面变得越来越出色。2015 年，一个名为尤金·古斯特曼的人工智能机器人被授予图灵挑战奖。这一里程碑仅仅是人类将频繁与机器互动、仿佛它们是真人时代的开端。正如前一章所讨论的，"辩论者"项目就是一个例子。这将在销售和客户服务领域大规模发生。虽然人类的善意和关注度似乎有限，但人工智能机器人拥有无限的善意和关注度来源，可以建立并巩固最终有利于业务的关系。

我们许多人可能没有意识到，机器已经包围了我们。如果我们仔细观察周围，就会发现不同的机器正在与我们互动。也许你今天看到了一个诱饵标题，将你引向一个商业着陆页，或者你可能进入了一个视频游戏页面。这些广告和标题由人工智能机器人优化，它们追踪你的搜索习惯，并生成你最常搜索的主题。这连同其他方法，被用来让人们沉迷于视频游戏和其他娱乐。

许多人将人工智能视为变革性技术。问题是这些系统能否完全改变社会。它能为我们修剪草坪吗？它能帮助我们抚养孩子吗？它能为我们打仗吗？它能写文章让我们放松看电视吗？它能制作政治广告吗？所有这些问题都值得人们辩论。

### 虚假信息

人工智能系统正变得擅长制作虚假视频、图像和对话，以在重要的社会和政治辩论中误导人们。我们无法相信在网上看到的内容。如果你无法分辨网上的图片是真实的还是人工智能生成的，这种情况无异于一场灾难。人工智能机器人被指责在 2016 年总统选举期间造成了混乱。机器人在更大范围内传播和煽动某些政治宣传。当时有自动化的社交媒体账户在运作，协助在互联网上制造和传播错误信息，试图操纵来自社会不同阶层的选民。这些活动加剧了社会中的党派分歧，并通过加深社会中两个群体之间的鸿沟几乎使其两极分化。人工智能机器人优于人类的地方在于它们能够日以继夜地不知疲倦地工作，无需休假。它们也非常快，能在短时间内生成大量内容。一旦新闻被分享和转发，就会开始病毒式传播。这些机器人在传播虚假新闻或篡改事实方面非常有效。它们可以放大信息，并将某些想法植入人们的头脑。The request was rejected because it was considered high risk


你不仅需要担心敌人。让包括特斯拉首席执行官埃隆·马斯克在内的许多人感到困扰的最大担忧是，如果一个 AI 系统反过来对付我们该怎么办。这并不意味着它会像人类一样变得邪恶。它指的是一个先进的 AI 系统，它能满足你所有的愿望，但最终会带来可怕的后果。机器没有感情；因此，它无法对任何人表现出恶意。问题可能源于对提出愿望的背景缺乏理解。想象一下，一个 AI 系统被赋予消除世界上癌症的任务。它通过杀死地球上所有人来创造消除癌症的配方，因为每个人身上都有一点点癌症。因此，这种误解对全世界的人类来说可能是毁灭性的。虽然神经科学家正在努力揭示意识体验的隐藏秘密，但我们需要理解厌恶和奖励的基本机制。

## 第 10 章

#### 深度学习的缺点

![](img/Image00002.jpg)

深度学习在过去几年里受到了极大的关注，但给予它如此多的关注是否是正确的选择，更不用说在你的业务中采用它了？深度学习流行背后的巨大热议源于一系列原因，例如其计算能力、数据、算法和惊人的营销机会。围绕深度学习的炒作是由于过去十年收集的大量数据的可用性。它极大地促进了深度学习的声誉。深度学习网络之所以流行，是因为它们在输入新数据时显示出改进的潜力。

#### 深度学习的缺点

深度学习神经网络的首要缺点是它们倾向于充当黑匣子。你的神经网络可能会不止一次地产生奇怪的输出。你根本无法知道你的神经网络为什么会以某种方式表现。举个例子，当你把一张随机猫的图片放入神经网络时，它可能会预测它是一辆汽车。对于网络为何产生如此奇怪和尴尬的输出，或多或少没有合理的解释。在某些情况下，这种可解释性可能会造成很多问题。这就是为什么许多银行不使用深度学习神经网络来预测一个人是否值得信赖。神经网络出错的可能性相当大。他们应该有充分的理由解释为什么客户没有获得贷款；否则，那个人可能会觉得受到了不公平的对待。这对于像 Quora 这样的网站也是如此。如果机器学习算法决定删除一个用户的账户，用户必须知道网络为什么做出那个决定。没有解释，客户将失去对银行系统的信任，并可能选择终止与他们的业务。你不能告诉他们是计算机做的。这不自然。其他重要的场景是重要的商业决策。深度学习系统需要人脑才能生存和高效工作。你不能完全依赖它们所说或所做的；否则，你很可能会失去控制。作为银行的首席执行官，你会允许深度学习神经网络通过关闭用户账户来做出价值数百万美元的决定吗？

#### 开发

有一些库，如`Keras`，使得一些神经网络的开发过程变得简单。然而，有时你希望对算法的细节有更多控制，特别是当你试图解决一个以前没有人尝试过的问题时。你可以使用`TensorFlow`，它提供了重要的机会，但比`Keras`更复杂。此外，这些深度学习系统需要更长的开发时间。但这也取决于你要构建什么。开发过程中涉及的复杂性意味着你应该雇佣熟练的工程师，他们会花几周时间用更简单的算法为你开发系统。

#### 数据

开发深度学习神经网络的最大障碍之一是它比传统算法机器需要更多的数据。你必须向网络提供数千个标记样本。如果你计划开发一个复杂的系统，你必须向它提供数百万个样本。这个问题不容易处理。如果你的数据较少，你可以使用其他算法来解决类似的问题。确实存在一些例外，我们可以看到神经网络在少量数据的帮助下可以表现良好，但大多数时候，如果数据量不足，它们就无法交付。

神经网络比传统算法更昂贵。深度学习神经网络从头开始完全训练可能需要几周时间。相比之下，许多传统机器学习算法可以在更短的时间内训练完成。

人工智能被称为新的电力。它在学习、游戏和工作方面正在发生革命性变化。它涉及能够执行类人任务的机器。专家预测，当我们到达 2029 年时，计算机将能够以其智慧超越人类。这意味着计算机将能够从他们的经验中学习。他们也将能够自己学习不同的语言。与人类不同，计算机将以非常快的速度做到这一点。与人类相比，机器人将以超快的速度进化。人工智能最棒的地方在于它汇集了现代技术来提高生活质量。这些技术包括医疗保健和无人驾驶交通，但这种创新也影响着我们的生活方式，并塑造我们的未来。

深度学习的倡导者并不少数，这是合理的，因为许多人对他们如何通过在生活中引入 AI 支持的技术来改变生活感到兴奋。但同样不可否认的是，现在是时候看看如果这些技术处理不当会发生什么了。AI 技术有可能在你的系统中制造漏洞，这些漏洞可能招致网络威胁并导致隐私泄露。这可能导致道德和伦理问题。网络安全是相当长一段时间以来最具争议的话题之一。随着越来越多的企业在全球贸易的支持下加入电子商务的行列，网络安全成为了热门话题。人们非常担心黑客正在追随 AI 开发者的脚步，开发恶意机器人。简单来说，黑客可以使用 AI 开发者用来设计不同网络安全机制的相同技术。黑客发现入侵 AI 系统很容易，因为通常代码有他们可以利用的缺陷。很少有开发者为他们的程序编写独特的代码。其他人复制代码并进行自定义修改以满足他们的要求。这些使用的代码有缺陷，使它们变得脆弱。

此外，AI 技术创造了某些条件，在这些条件下，用户会在他人面前透露其密码。这使得黑客能够向试图窃取登录凭证的特定用户推送可下载的恶意软件文件。这种技术允许黑客访问大量自主设备。

#### 透明度问题

关于 AI 系统创建者是否透露他们输入 AI 系统的输入数据类型，存在不同的概念。谷歌搜索引擎的工程师不告诉任何人搜索引擎如何工作以及如何对搜索结果进行排名。他们将此信息归类为他们的商业秘密。因此，他们向公众隐瞒了机制，剥夺了 AI 本应具有的透明度。自从透明度消失的那一天起，AI 应用程序就开始对这些特定技术如何改变人们的生活产生怀疑。

#### 数据隐私



与这波人工智能应用浪潮相关的另一个问题是，它们需要从人们那里获取过多的数据。当数据提取过程侵犯到人们的隐私时，这项技术就从支持性工具变成了侵入性工具。目前不受约束且不道德的数据提取过程，应当在尊重人们意愿的前提下进行。只有在目标人物同意的情况下，才应进行数据提取。

不幸的是，数据收集者在获取人们的数据之前，会要求人们签署大量包含数百项数据条款的合同。他们将这些条款纳入协议或服务条款文件中，而大多数人并未真正阅读完整份文件就接受了。

神经网络在处理某些问题时非常出色，但在其他方面则不然。深度学习在当下有点被过度炒作，但这并不意味着我们应该放弃质疑其阴暗面的想法。毕竟，这关系到我们的数据。当前时代堪称机器学习的复兴。每家企业都在借助人工智能系统，竞相在速度和数据提取方面取得优势。神经网络的真正问题在于，我们并不完全理解它们是如何运作的，以及如果它们落入错误的人手中，它们能做什么。

## 结论

![](img/Image00002.jpg)

深度学习因其强大的计算能力而备受关注。深度学习神经网络在计算能力方面非常快，这使得人们能够处理大量数据。人工智能正像公牛一样迅猛发展。跟踪人工智能领域的最新进展可能会让人应接不暇。然而，归根结底，这都归结于深度学习，它在程序员圈子里正日益流行。深度学习相较于其他技术的主要优势在于，经过训练后，其准确性优于传统系统。

软件行业正逐步迈向机器智能。它已在几乎所有领域证明了自己的实力。深度学习的不同之处在于其增量学习技术。全球科学界正不断见证深度学习的普及。深度学习的最大优势之一在于，组织中很大一部分数据仍处于非结构化形式，因为大多数数据以文本和图片等不同格式存在。

深度学习神经网络有潜力为全球企业带来巨大利益。事实上，许多企业已经开始利用深度学习进行有效的模式识别、欺诈检测、翻译服务和定向营销活动。传统的机器学习应用确实存在，并在某些情况下引领潮流，这是可以理解的。然而，深度学习正在以比任何人想象的都快的速度取代这些陈旧过时的方法。

迁移学习是 2018 年和 2019 年兴起的顶级趋势之一。它是一种非常流行的机器学习技术，其中模型针对特定任务进行训练。之后，之前开发的同一模型被重用以执行另一个类似的任务。例如，如果你构建了一个图像检测器来查看图像是否包含类似汽车的对象，你可以使用模型在训练阶段获得的相同知识来检测其他类似对象，如卡车。这项技术因其能够实现深度学习的快速学习方法而广受欢迎。在此技术中，来自不同开源网络的预训练模型被探索并用于启动计算机视觉和相关的自然语言处理任务。对于组织来说，开发需要大量计算能力和数据进行训练的模型是困难的。

组织正在采取初步措施采用这项新技术，这可能是一个巨大的挑战，因为他们无法负担得起聘请精英工程师和数据科学家来用海量数据训练每个深度学习神经网络。

迁移学习解决这些问题的能力促进了该技术的采用率提升。当你没有任何标记的训练数据来从头训练网络时，迁移学习可以帮助你。已经存在一些在某些任务上预训练过的网络，这些网络是在大量数据上训练的。此外，图像应该是相同的。例如，你不能将识别汽车的模型与识别人脸的模型进行迁移。两个系统输出之间的差异是巨大的。

语音用户界面是语音应用的绝佳界面。VUI 可以是主要界面，也可以是实现机器与人类自然通信的辅助界面。VUI 意味着像响应语音命令而激活的灯光这样简单的东西。它也指支持语音的汽车控制台。VUI 并不总是需要视觉界面。由于亚马逊的语音助手云服务 Alexa、Alphabet 公司的 Google Assistant 以及 Siri 的兴起，VUI 获得了发展势头。这类语音服务重新定义了所有用户界面。VUI 使人类能够与机器进行自然通信，这弥合了两者之间的差距，使机器更像人类。这有点困难，因为你需要广泛的深度学习算法来完成这种设置；这包括语言建模以便机器能够说话，语音识别以便机器知道谁在说话以及他在说什么，以及翻译。它始终在后台运行。新的功能每天都在添加到语音助手中。这些功能被称为技能。Alexa 以超过 5 万项技能领先于 VUI。这个数字在未来可能会增加。这些技能极大地促进了 VUI 的普及。当该系统最初出现时，它仅设计用于智能手机，但逐渐进入了家庭自动化系统、电子设备和智能扬声器。

开放神经网络交换格式（ONNX）作为一种开放格式系统，用于表示不同的深度学习神经网络而广受欢迎。人工智能开发者通过使用此系统，可以轻松地在多种工具之间移动不同的模型，并选择最适合他们的组合。这些模型在商业和开放神经网络库中的采用率都在上升。假设你使用 TensorFlow 训练了一个模型，并且该模型被设计为只能在 TensorFlow 库中执行。如果你想在不同的库中执行它怎么办？ONNX 在这种情况下可以提供帮助。它允许不同库的各种模型之间进行互操作。它将帮助你摆脱对特定库的依赖。

机器阅读是一种阅读模型，它赋予你的计算机从文档中阅读并回答关于该文档的不同问题的能力。对人类来说，这只是一个基本任务，但对机器人来说，这并不那么简单。此类模型基于标准问答数据集（SQuAD）运行。几乎所有从事深度学习领域的组织都曾竞争使用 SQuAD 构建高效的模型。2018 年，阿里巴巴因其模型超越了人类对手而赢得了比赛。



## Python 深度学习

### 用 Python 学习深度学习的简单高效技巧与窍门

#### 本杰明·史密斯

## 引言

深度学习正迅速成为世界上使用最广泛的“流行语”之一，与“机器学习”和“人工智能”并列。事实上，这三者都是全球最大现象之一——数据科学的一部分。深度学习是机器学习和人工智能的一个子集，并且这个子集正在快速增长，逐年递增。预计在未来十年左右，深度学习在美国将增长 71 倍，而在全球范围内，增长幅度将远超于此。谁不想成为其中的一员呢？现在，比以往任何时候都更是一个投身深度学习、确保自己在未来占据一席之地的绝佳时机。

我写这本书是为了让你在深度学习的基础知识上快速入门。告诉你如何利用深度学习的优势，并教你所需的方法、算法、学习机制，以及在这个领域起步所需的一切知识。

以下是本书涵盖的内容：

*   第一章 - 深度学习简介，其工作原理及局限性

*   第二章 – 讨论为何我们使用 Python 进行深度学习，并介绍一些更流行的用于深度学习的 Python 库

*   第三章 – 神经网络简介，它们是什么，以及如何工作。我们探讨回归、聚类和分类等示例，并了解神经网络的构成要素。

*   第四章 – 接下来，我们转向循环神经网络（RNNs）和 LSTM（长短期记忆）单元。这将我们带入前馈网络、RNNs 和时间反向传播。然后我们探讨梯度消失/爆炸、超参数调优和远程依赖性。

*   第五章 – 我们探讨深度卷积神经网络以及如何将其用于图像处理任务。我们了解 CNN 的工作原理，以及如何进行下采样和最大池化。

*   第六章 – 在本章中，你将初步了解深度强化学习。

*   第七章 – 现在，你将通过使用两个更流行的库 Keras 和 TensorFlow，构建一个用于员工留存预测的深度学习模型，将所有知识付诸实践。

深度学习模型领域的另一个顶级趋势是边缘智能（EI），它彻底改变了数据提取、存储和使用的方式。它将处理过程从云端的存储设备转移到边缘，即摄像头或热传感器。EI 旨在通过将决策过程移近数据源来制造特定的边缘设备。它减少了通信延迟并改善了质量以匹配实时结果。亚马逊在这方面更进一步，宣布推出其首款创新产品 AWS DeepLens。

一些原因使得深度学习在大型组织中流行起来。大型组织中的大量数据仍然是非结构化的，因为它以多种复杂形式存在，例如文本和图像。大多数机器学习算法发现分析这种非结构化数据非常困难，这意味着它仍未被利用。这就是深度学习变得有用的地方。有大量数据格式可用于训练深度学习模型，并获得与训练目的相关的洞察。你可以使用深度学习算法来揭示社交媒体讨论与不同行业分析之间的现有关系，以预测不同组织的未来股价。

深度学习的另一个主要优势是它倾向于消除对机器学习至关重要的特征工程。深度学习神经网络的最大优势在于其执行这种特征工程的潜力。在这种方法中，算法扫描不同的数据集以识别倾向于相关的不同特征，然后将它们组合起来以促进快速学习。这种趋势极大地帮助数据科学家缩短了工作时间。

虽然人类在工作时会感到疲倦和饥饿，但深度学习系统从未有这些问题。它们从不疲倦，也从不感到饥饿。至于数据，它们则如饥似渴，当接触到大量数据时，它们会大量吸收。当你用足够的数据训练它们时，与人类相比，模型可以在短时间内执行数百个重复性任务。深度学习系统最棒的一点是，它们的工作质量永远不会下降。

不同组织面临的最大问题是产品召回。召回可能对广泛的行业来说代价高昂，可能使组织损失数百万美元，剥夺其直接成本。深度学习模型可以帮助企业识别那些原本难以发现的缺陷。深度学习网络可以通过比较和分析产品图像来帮助你检测生产线上的缺陷。它们可以寻找细微的变化，并学习不同的有价值特征，使未来的检查过程更加顺畅和稳健。

本书最适合那些对深度学习的应用和流程感到好奇，并期待了解这些系统的人。你已经了解了 Python 的基础知识、Python 的高级编码阶段。你还学习了如何在 Python 中借助 Keras 构建卷积神经网络和深度学习系统。你还了解了深度学习领域的当前应用和趋势。

## 资源

Matthes, E. (2016). PYTHON CRASH COURSE. [PDF]. Retrieved from [`pdfhive.com/python-crash-course-by-eric-matthes-free-pdf/`](https://pdfhive.com/python-crash-course-by-eric-matthes-free-pdf/)

[`www.w3schools.com/python/python_for_loops.asp`](https://www.w3schools.com/python/python_for_loops.asp)

[`futureoflife.org/background/benefits-risks-of-artificial-intelligence/?cn-reloaded=1`](https://futureoflife.org/background/benefits-risks-of-artificial-intelligence/?cn-reloaded=1)

[`towardsdatascience.com/coding-deep-learning-for-beginners-linear-regression-part-1-initialization-and-prediction-7a84070b01c8`](https://towardsdatascience.com/coding-deep-learning-for-beginners-linear-regression-part-1-initialization-and-prediction-7a84070b01c8)

[`www.commbox.io/the-power-of-ai-in-customer-service/`](https://www.commbox.io/the-power-of-ai-in-customer-service/)

[`hackernoon.com/6-real-world-applications-of-ai-in-retail-c50736028efd`](https://hackernoon.com/6-real-world-applications-of-ai-in-retail-c50736028efd)

[`marutitech.com/ways-ai-transforming-finance/`](https://marutitech.com/ways-ai-transforming-finance/)

[`www.einfochips.com/blog/5-deep-learning-trends-that-will-rule-2019/`](https://www.einfochips.com/blog/5-deep-learning-trends-that-will-rule-2019/)

[`towardsdatascience.com/convolutional-neural-networks-for-beginners-practical-guide-with-python-and-keras-dc688ea90dca`](https://towardsdatascience.com/convolutional-neural-networks-for-beginners-practical-guide-with-python-and-keras-dc688ea90dca)

[`towardsdatascience.com/building-a-convolutional-neural-network-cnn-in-keras-329fbbadc5f5`](https://towardsdatascience.com/building-a-convolutional-neural-network-cnn-in-keras-329fbbadc5f5)

[`www.weforum.org/agenda/2016/10/top-10-ethical-issues-in-artificial-intelligence/`](https://www.weforum.org/agenda/2016/10/top-10-ethical-issues-in-artificial-intelligence/)

[`machinelearningmastery.com/tutorial-first-neural-network-python-keras/`](https://machinelearningmastery.com/tutorial-first-neural-network-python-keras/)




## 第八章 – 在本章中，我们将使用 TensorFlow 构建一个用于识别手写数字的神经网络

## 第九章 – 最后，我们将探讨确保你的深度学习模型保持无误的方法。

本书我没有采用一个贯穿始终的示例。相反，我将本书划分为独立的章节，每章都有其独立的内容。这样，你可以根据自己的兴趣选择想要阅读的主题，而不必担心遗漏某些关键信息。基本上，你可以按照任何顺序阅读本书。然而，我必须强调，我不会为你提供 Python 计算机语言的入门指导，也不会为你概述机器学习——在你考虑深度学习之前，这些应该是你已经具备经验的内容。

### 为什么你应该学习深度学习

你有很多理由迈出这一步，加入深度学习的浪潮：

*   **更高的收入** – 数据科学家的薪水已经相当可观，但当你专攻机器学习和深度学习时，你可以获得更高的薪水。平均而言，机器学习和深度学习专家的薪水比标准数据科学家高出约 15%，因此，如果你具备这个领域的技能，你的简历无疑会脱颖而出，即使你还未达到专家的水平。

*   **不断增长的需求** – 这是世界上发展最快的领域之一，其增长速度令人难以企及；它发展得越快，对它的需求就越大，就这么简单。

*   **节省时间** – 如果你有任何机器学习的经验，那么你已经知道将输入参数转换为算法易于读取的特征是耗时的。而且这也不是最轻松的工作。通过深度学习，你可以使用神经网络，这是确保转换自动完成的最佳方式。你无需花费时间从图像数据集中提取直方图、颜色数据和大量其他指标，只需将原始图像提供给神经网络，它就会为你完成所有工作。是的，这是一种相当简化的方式；实际情况比这要复杂一些！主要的挑战在于让神经网络达到能够为你完成所有工作的阶段，但这确实意味着你有更多时间研究算法，而不是浪费时间在特征上。

*   **灵活的专业领域** – 虽然专攻某个特定领域很好，但你确实有陷入僵局的风险；最终，你可能会发现自己所在的领域在工作机会上受到限制；而深度学习则不同。它在大多数行业都有需求，用于解决各种任务，例如翻译、图像识别、机器人技术等等。

*   **它很有趣** – 把职业放在一边，你为什么不想学习如此酷的东西呢？面对现实吧；你可以使用深度学习让机器做任何你想让它做的事情，而无需进行太多教学。

那么，你准备好深入探索深度学习了吗？

那就让我们开始吧。

## 第一章

### 深度学习简介

![](img/Image00002.jpg)

那么，什么是深度学习？嗯，它是一种模仿人类获取知识方法的人工智能和机器学习。它是数据科学最重要的组成部分之一，包括预测建模和统计学。对于那些工作涉及收集大量数据、分析和解释数据的数据科学家来说，深度学习极其有益，因为它显著减少了执行该过程所需的时间。

简单来说，我们可以将深度学习视为一个自动化预测分析的过程。你可能已经使用过一些机器学习算法，你会知道其中大多数是线性的。通过深度学习，算法被堆叠起来，随着深入，抽象性和复杂性不断增加。

理解深度学习最简单的方法之一是想象一个孩子说出第一个词。为了论证，我们假设这个词是“猫”。孩子通过指着东西并说“猫”这个词，来学习什么是猫，什么不是猫。父母会说，“不，那不是猫”，或者“是的，那是猫”，在这个过程中，孩子将通过意识到每只猫都具有的特征来学会识别猫。在不知不觉中，这个孩子正在学习一个复杂的抽象概念（猫的概念）。他通过建立一个层次结构来实现这一点，每一层都建立在前一层知识的基础上。

#### 深度学习是如何工作的？

一个利用深度学习的计算机程序将经历与孩子学习什么是猫类似的过程。这个层次结构包含多个算法，每个算法都将使用非线性变换来处理输入。它将从该变换中学习到的内容，并以统计模型的形式创建输出。它将持续迭代，直到输出达到可接受的准确度。“深度”这个名字来源于数据必须经过多个处理层的事实。

传统的机器学习使用监督学习，程序员必须非常具体地告诉计算机要寻找什么。例如，如果你想让模型预测猫的图像，你必须非常具体地向模型提供关于猫特征的信息，以便它能够确定给定图像是否包含猫。这被称为“特征提取”，这是一个非常耗时的过程。计算机的成功与否完全取决于你作为程序员为“猫”定义准确特征集的能力。而深度学习的优势在于——程序可以在没有你帮助且完全无监督的情况下构建该特征集。无监督学习极其准确，并且比监督学习更快。

起初，程序员可能会向程序提供所谓的“训练数据集”。在这种情况下，这将是一系列图像，每张图像都由人工标注了包含“猫”或“非猫”词语的元标签。这些训练数据将为程序员提供一定量的信息，然后可用于创建“猫”特征集和预测模型。这里发生的情况是，计算机创建的第一个模型可能会将任何它看到有尾巴和四条腿的图像标记为“猫”，但程序并不知道“尾巴”和“四条腿”的标签。相反，它会在图像像素中寻找模式。每次数据被迭代时，模型的复杂性都会增加，变得更加准确。

孩子可能需要几周甚至几个月的时间来学习什么是猫。使用深度学习算法的计算机程序只需展示一个训练数据集。然后它可以在几分钟内处理数百万张图像，并准确预测哪些图像包含猫。

然而，为了使它们的准确度被认为是可接受的，这些程序必须被输入海量数据进行训练，更不用说所需的处理能力了。直到最近，直到云计算和大数据出现，程序员才得以访问如此多的数据或计算能力。

深度学习模型可以将其迭代输出用于创建极其复杂的统计模型。因此，可以使用海量的非结构化和未标记数据来创建具有非常高准确度的预测模型。这一点非常重要；随着物联网（IoT）变得越来越普及，机器和人类产生的大部分数据既非结构化，也未被标记。

#### 什么是深度学习神经网络？





## 人工神经网络

人工神经网络是几乎所有深度学习模型的基础网络。这些网络是更先进的机器学习算法，因此，你经常会看到深度学习被称为“深度神经网络”或“深度神经学习”。

你将在本书后续章节中更深入地了解神经网络，但目前，知道有几种形式就足够了，包括：

*   CNN（卷积神经网络）
*   RNN（循环神经网络）
*   ANN（人工神经网络）
*   FNN（前馈神经网络）。

每种网络在特定用例中都有其优势，但它们的工作原理大同小异。数据被输入，每个模型都会判断它是否对特定数据元素做出了正确的决策。

神经网络在某种程度上基于试错法工作，因此，它们需要在海量数据上进行训练。神经网络直到大多数企业开始存储海量数据后才流行起来，这并非巧合。模型的最初几次迭代不过是对语音片段或图像内容的有根据的猜测。因此，训练数据必须经过标注，以便模型能够判断其猜测的准确程度。然而，尽管许多企业使用海量数据，但非结构化数据在这种情况下并不那么有用。非结构化数据分析只能由经过训练且精度可接受的深度学习模型来完成。但是，你无法在非结构化数据上训练深度学习模型。

### 深度学习方法

可以使用几种不同的方法创建优秀的深度学习模型。这包括迁移学习、学习率衰减、丢弃法和从头训练。

*   **迁移学习** – 一个涉及完善先前训练过的模型的过程，需要连接到现有网络的内部结构。现有网络被输入包含以前未知分类的新数据。网络被调整，以允许执行新任务，并具有更具体的分类能力。迁移学习不需要大量数据，因此计算时间更快。

*   **学习率衰减** – 有时也称为自适应学习或学习率退火。学习率是超参数之一。这些超参数定义了系统，或者在学习过程开始之前为系统的工作设置特定条件。这个特定的超参数控制着模型在每次权重改变时，对误差估计做出响应所经历的变化程度。如果学习率过高，训练过程可能不太稳定，模型可能会学习到一组次优的权重。如果学习率过低，训练过程可能过长并可能陷入停滞。学习率衰减方法是指调整学习率以获得更好的性能并减少训练时间。最常见的调整方式包括随时间推移降低学习率。

*   **丢弃法** – 一种随机丢弃单元及其连接的方法，用于解决具有大量超参数的网络中的过拟合问题。在训练过程中丢弃单元，这种方法已被证明可以提高监督学习任务（如计算生物学、文档分类和语音识别）中的网络性能。

*   **从头训练** – 开发者必须收集一个相当大的数据集，并创建一个能够学习特征并构建模型的架构。这对于新应用程序和具有大量输出类别的应用程序来说是一种很好的技术。然而，这不是一种非常常见的方法，因为它需要如此多的数据；这使得训练成为一个非常漫长的过程。

### 深度学习应用

深度学习模型的构建方式与人脑处理信息的方式非常相似。因此，我们可以将这些模型用于许多人类任务。目前，我们可以发现深度学习应用于图像识别、语音识别和自然语言处理，以及翻译和自动驾驶汽车等多种应用中。

如今，深度学习的用例包括任何使用大数据的场景。模型应用的一些更具体的领域包括：

*   **客户体验** – 聊天机器人是我们许多人在网站上见过的东西，虽然它们相对较新，但一直在不断改进。它们被用来帮助提高客户满意度和体验。

*   **文本生成** – 机器从一段文本中学习风格和语法，生成的模型可以创建与原始文本中看到的正确风格、语法和拼写相匹配的新文本。

*   **军事和航空航天** – 深度学习模型被用于从卫星中检测物体，以显示潜在感兴趣的区域以及安全/不安全的部队区域。

*   **工业自动化** – 它也被用于提高仓库、工厂和其他类似环境中工人的安全性。它通过提供自动检测服务来实现这一点，该服务可以判断物体或人员是否移动得离机器太近。

*   **上色** – 深度学习模型可以为黑白视频和照片上色，速度比手动操作快得多。

*   **医学研究** – 更具体地说，在癌症研究中，深度学习模型正被用于自动检测癌细胞。

*   **计算机视觉** – 深度学习使计算机视觉变得更加精确，尤其是在分割、修复、图像分类和目标检测等领域。

### 深度学习的挑战与局限性

深度学习模型通过观察来学习，这是其最大的局限性之一。为什么？因为模型只能知道训练数据中包含的内容。如果数据来自一两个不代表更广泛领域的来源，或者训练数据量很少，模型就不可能以可泛化的方式进行学习。

另一个主要问题围绕着偏见。如果用于训练的数据包含偏见，它们将在模型的预测中被重现。这引起了无尽的担忧，因为模型使用微小的数据变化来学习区分。通常，程序员不会明确看到模型认为重要的因素是什么。因此，例如，如果我们有一个面部识别模型，它可能会使用性别或种族等因素来预测人类特征，而程序员对此并不知情。

最大的挑战之一是学习率。高学习率意味着模型过早收敛，解决方案将是次优的。另一方面，低学习率可能导致过程陷入停滞，使得获得解决方案变得困难，甚至不可能。

其他可能对深度学习模型造成限制的因素是硬件要求。深度学习模型需要性能极高的多核 GPU（图形处理单元），以及类似的单元，以确保时间减少和效率提高。然而，这些设备并不便宜，并且消耗大量电力。深度学习系统还需要 RAM 和硬盘或 SSD。

其他挑战和局限性包括：

*   模型需要大量数据才能有效。而且，模型越精确、越强大，它需要的参数就越多，这就需要更多的数据。
*   一旦深度学习模型训练完成，它就不再灵活，多任务处理也不是一个选项。虽然它们的解决方案准确且高效，但只针对一个给定的问题；如果我们想解决一个不同的问题，即使是类似的问题，我们也需要重新训练系统。
*   目前，深度学习无法进行长期规划，也无法处理类似算法的数据或应用推理，即使有海量数据也不行。




## 机器学习与深度学习

与普遍看法相反，机器学习和深度学习并不完全相同。深度学习是机器学习的一个子集，它以不同的方式解决问题。在机器学习中，需要领域专家来识别最重要的特征；而在深度学习中，模型会逐步学习特征，从而消除了对领域专家的需求。

深度学习算法的训练时间比机器学习中使用的算法更长；然而，反过来也成立——测试深度学习算法比测试机器学习算法所需时间更少。对于后者，随着数据量的增加，测试时间也会增加。

此外，机器学习不需要如此昂贵的机器，也不需要深度学习所要求的 GPU 同等性能。

然而，数据科学家倾向于选择机器学习，因为它在可解释性方面远为优越，他们能更好地理解解决方案。另外，当我们没有那么多数据时，我们使用机器学习，而将深度学习留给大规模数据集。当没有领域专家来解释特征，或者问题更复杂（如自然语言处理或语音识别任务）时，我们也更倾向于使用深度学习。

### 简史

我们可以将深度学习追溯到 1943 年，当时沃尔特·皮茨和沃伦·麦卡洛克使用算法和数学构建了一个计算模型。然而，直到 2000 年代中期才开始使用“深度学习”这个术语。鲁斯兰·萨拉赫丁诺夫和杰弗里·辛顿发表了一篇论文，展示了多层神经网络如何逐层进行训练。

谷歌在 2012 年在深度学习领域留下了印记，当时他们构建的一个算法展示了其能够识别图像中的猫。2014 年，谷歌收购了一家名为 DeepMind 的英国人工智能初创公司，两年后，他们基于 DeepMind 构建的名为 AlphaGo 的算法，在首尔举行的一场锦标赛中，在其自己的游戏中击败了世界围棋冠军。

近年来，人工智能的大部分进展都来自深度学习模型。我们还看到了深度强化学习的兴起，我们稍后将讨论它，以将复杂应用（如自动驾驶汽车、视频游戏和机器人技术）与人工智能相结合。强化学习和深度学习之间存在区别，后者使用训练集进行学习，然后将其学习应用于未见过的数据集。相比之下，前者使用动态学习，利用持续反馈来调整其行动以获得更好的奖励。

强化学习模型可以为 GAN（生成对抗网络）提供强大、快速的控制。ATNC（对抗阈值神经计算机）将 GAN 和深度强化学习结合起来，以生成具有特定药理学属性集的有机分子。

GAN 也被用于生成机器学习所需的人工训练数据，这对于数据不平衡或数据中包含敏感信息的数据集非常有用。

## 第二章：Python 与深度学习

![Python 与深度学习](img/Image00002.jpg)

长久以来，Python 一直是数据科学家的首选编程语言，尤其是那些从事机器学习、深度学习和人工智能工作的科学家。为什么？因为它是现存最灵活的编程语言之一，更不用说其强大功能。它充满了帮助开发人员和程序员提高生产力并生成高质量代码的功能。再加上该语言提供的广泛库，它成为第一选择也就不足为奇了。

使 Python 位居榜首的一些特性包括：

*   它是免费且开源的——这使其对用户友好、对社区友好，并保证定期发布改进。
*   广泛的库——为几乎你能想到的任何问题提供解决方案。
*   易于实现和集成——使其成为所有技能水平人群最易上手的语言之一。
*   编码和调试所需时间更少——意味着生产力显著提高。
*   易于使用——用于自然语言处理和软计算。
*   易于集成——与 C 和 C++的代码模块集成。

### 深度学习的顶级 Python 库

当然，有大量计算机编程语言可供选择，但没有一种像 Python 那样对开发人员友好，尤其是在深度学习方面。Python 内置了一套库，几乎涵盖了你能想到的所有方面，以下是深度学习的最佳选择：

#### TensorFlow

TensorFlow 是最快的开源库之一，极其灵活且可扩展，非常适合研究和生产。由 Google 拥有，该库使得构建机器学习和深度学习模型变得轻而易举，无论你的专业水平如何。

使用 TensorFlow 库，你可以轻松创建深度学习模型并进行训练。而且不仅仅是在计算机上。如果你使用`TensorFlow Lite`或`TensorFlow Serving`，你甚至可以在移动设备和服务器上创建它们，享受与计算机版本相同的优势。

TensorFlow 在一些关键的深度学习领域非常有用：

*   深度神经网络
*   偏微分方程
*   自然语言处理
*   抽象
*   语音、文本和图像识别
*   便于协作代码和想法

你可以在[`tensorflow.org`](https://tensorflow.org)了解更多关于 TensorFlow 的信息。

### Keras

作为更受欢迎的神经网络库之一，Keras 最初是由一位 Google 工程师为 ONEIROS（开放式神经电子智能机器人操作系统）设计的。不久之后，这个开源库就在 TensorFlow 的核心库中获得了全面支持，确保 Keras 可以在 TensorFlow 之上使用。

Keras 包含了一些创建神经网络所需的最佳工具和构建模块，包括：

*   激活函数
*   批量归一化
*   损失函数
*   Dropout
*   神经层
*   目标函数
*   池化

Keras 使用这些特性扩展了 TensorFlow 的可用性，并且拥有庞大的社区支持，包括一个 Slack 频道，提供了大量的支持。这包括对标准神经网络、循环神经网络和卷积神经网络的支持。

你可以从[`keras.io`](https://keras.io)获取更多关于 Keras 的信息。

#### PyTorch

PyTorch 是 Facebook 开发的，除了 Python，它还通过特定接口支持 C++。它被认为是最佳的深度学习框架之一，与 TensorFlow 竞争。

然而，一些特性使 PyTorch 与众不同：

*   它包括张量计算和通过 GPU 加速处理
*   它是一个易于学习的库，可以非常容易地与 Python 生态系统集成
*   一个基于磁带的自动微分系统，提供神经网络支持

PyTorch 还附带了几个用于创建和训练神经网络的模块：

*   `torch.Tensor` 用于张量
*   `torch.optim` 用于优化器
*   `nn` 模块用于神经网络
*   `Autograd`

虽然 PyTorch 是可定制的，并且在深度学习研究中被广泛使用，但它没有针对速度进行优化，并且没有那么多的 NLP 抽象。

#### Scikit-Learn

另一个极其流行的深度学习库 Scikit-learn，易于与其他类似库（如 Pandas 和 NumPy）集成。Scikit-learn 支持多种算法，包括：

*   分类
*   聚类
*   降维
*   模型选择
*   预处理
*   回归




该库灵活易用，主要专注于数据建模，而非数据加载、处理、操作或可视化。它是一个功能完备的库，足以从项目的研发阶段一直使用到部署阶段。

有关 Scikit-Learn 的更多信息，请访问 [`scikit-learn.org`](http://scikit-learn.org)

#### Pandas

Pandas 是最受欢迎的数据分析库之一，主要用于数据操作和分析。使用 Pandas 的时机是在你为训练目的准备数据集之前。

你可以使用 Pandas 轻松处理多维数据（结构化）和时间序列数据，其一些最佳数据处理特性包括：

*   它可以重塑和透视数据

*   它可以合并和连接数据集

*   它可以处理数据对齐和缺失数据

*   它提供了多种索引选项，包括花式索引和层次化轴索引

*   它提供了多种数据过滤选项

当你使用 Pandas 时，你会遇到“DataFrames”这个术语——库中使用它们，它们不过是使用 DataFrame 对象的二维数据表示。

有关 Pandas 的更多信息，请访问 [`pandas.pydata.org`](https://pandas.pydata.org)

#### NLTK

NLTK 是 Python 提供的一个自然语言工具包，旨在简化自然语言处理工作。它是一个流行的库，尤其适用于从事人类语言项目的人。它具有简单的接口和许多词汇资源，包括 Word2Vec、WordNet 和 FrameNet。

其一些最佳特性包括：

*   在文档中查找特定关键词

*   文本的分类和分词

*   手写和语音识别

*   词干提取和词形还原

NLTK 提供了一整套适合任何处理语言的行业的工具包。

有关 NLTK 的更多信息，请访问 [`nltk.org`](https://nltk.org)

#### Spark MLlib

Spark MLlib 库是 Apache 开发的一个库，提供易于扩展的计算能力。它是一个易于使用、设置简单且能轻松与其他工具集成的库。它已成为开发深度学习模型应用程序和算法的即时首选。

Spark MLlib 可以使用的一些更流行的 API 和算法包括：

*   基础统计

*   分类

*   聚类

*   降维

*   特征提取

*   优化

*   回归

有关 Spark MLlib 的更多信息，请访问 [`spark.apache.org/mllib/`](https://spark.apache.org/mllib/)

#### Theano

Theano 是功能更强大的学习库之一，主要用于简化数学表达式的定义、优化和评估。它是进行大规模科学计算的最佳库之一，提供以下特性：

*   GPU 支持，以执行更繁重的计算任务

*   对与 NumPy 集成有强大支持

*   在评估变量时更快、更稳定，即使是最复杂的变量

*   为数学运算创建自定义 C 代码很容易

Theano 允许你快速开发高效的算法，一些最著名的库就是基于 Theano 构建的，例如 Lasagne、Blocks 和 Keras。

有关 Theano 的更多信息，请访问 [`deeplearning.net/software/theano/`](http://deeplearning.net/software/theano/)

#### MXNet

MXNet 是另一个 Apache 提供的库，是训练和部署深度神经网络的理想选择。它是最具可扩展性的库之一，完全支持快速训练，并且除了 Python 之外，还支持多种其他语言。

由于 MXNet 具有高度的可扩展性和可移植性，你可以轻松地从一个平台获取它，根据你的需求进行扩展，然后将其部署到另一个平台。它被一些大公司使用，包括微软、英特尔和麻省理工学院，以及亚马逊 AWS 用于深度学习。

有关 MXNet 的更多信息，请访问 [`mxnet.apache.org/`](https://mxnet.apache.org/)

#### NumPy

最后但同样重要的是 NumPy，它是处理大型多维数据以及执行数据操作的复杂数学运算的首选库。它提供快速计算，并能执行处理数组的复杂函数。

NumPy 提供的一些特性包括：

*   支持逻辑和数学运算

*   形状操作

*   排序和选择功能

*   离散傅里叶变换

*   随机模拟

*   线性代数运算

*   统计运算

*   支持 n 维数组

NumPy 是一个面向对象的库，也可以与 Fortran、C 和 C++ 代码集成。

有关 NumPy 的更多信息，请访问 [`numpy.org/`](https://numpy.org/)

Python 是进行所有深度学习工作的最佳语言之一。它不仅是一门优秀的通用编程语言；它还支持特定的细分领域。它提供了大量扩展其功能的库，使其成为全球数据科学家的首选。

## 第三章：神经网络概览

![神经网络](img/Image00002.jpg)

神经网络是深度学习的支柱，是一系列大致基于人脑设计的算法，旨在发现数据中的模式和规律。它们的工作方式与人脑中的神经元非常相似，但在这里，神经元是数学函数。它们收集信息，并根据学习模型的架构对其进行分类。

神经网络是相互连接的节点网络。每个节点被称为感知器，它们非常类似于多元线性回归。来自线性回归的信号由感知器传递给激活函数；该激活函数可能是非线性的。

在 MLP（多层感知器）中，所有感知器都分层排列，并相互连接。输入层收集输入模式，而输出层则输出输入模式映射到的信号或分类。例如，你可能有一个包含证券技术指标量的列表；潜在的输出可能是三种之一——买入、持有、卖出。

然后是隐藏层。这些是经过微调的输入权重，直到网络达到最小的误差范围。隐藏层还负责从数据中提取特征。这些特征将直接影响预测结果。

### 神经网络应用

神经网络更多地用于金融应用、交易、产品维护、企业规划和商业分析。然而，最近，它们也开始在欺诈检测解决方案、风险评估、市场营销研究、预测和其他商业应用中获得关注。

神经网络非常适合评估数据，尤其是价格数据，并为企业提供利用该数据分析进行商业决策的机会。网络可以识别出其他分析方法无法识别的模式和相互依赖关系（非线性）。研究表明，不同的网络在预测股票价格方面的准确性存在差异。虽然有些网络大约有 50-60% 的时间能做出正确预测，但另一些网络的准确率始终在 70% 或更高。

是的，总会有一些任务类别和数据集，早期开发的算法能更好地分析，但这并不总是关乎算法本身。它更多地取决于你为指标输入准备数据的质量；这决定了神经网络的成功与否。





# 神经网络通常用于分类和聚类任务，常被视为位于存储数据之上的分类与聚类层。它们帮助将未标记的数据根据训练输入中发现的相似性分组；当处理标记数据集时，则能对数据进行分类。此外，你还可以训练神经网络来提取特征，供其他聚类或分类算法使用。这样，深度神经网络可被视为涉及回归、分类和强化学习算法的机器学习模型或应用的一部分。

### 深度学习能做什么：示例

我们知道深度学习会将输入映射到输出，并发现它们之间的关系。这些模型常被称为“通用近似器”，因为它们能学习如何近似输入 `x` 和输出 `y` 之间的未知函数 `f(x) = y`。当然，这假设输入和输出之间存在某种关系，无论是因果关系还是相关性。

在学习过程中，神经网络能定位正确的 `f` 或将 `x` 转换为 `y` 的正确方式，无论是 `f(x) = 3x + 12` 还是 `f(x) = 9x - 0.1`。

让我们看一些深度学习应用的例子。

#### 分类

每个分类任务，无论是什么，都依赖于标记的数据集。这意味着人类必须参与过程，用他们的知识为数据集提供标签，以便网络能学习数据与标签之间的关系。我们称之为监督学习，它用于：

*   人脸检测、图像中的人脸识别、面部表情识别等。

*   识别图像中的特定物体

*   从视频中识别不同的手势

*   语音识别、语音转文本翻译、情感识别等。

*   文本分类——垃圾邮件、欺诈性保险索赔以及基于文本的客户反馈中的情感识别

基本上，如果人类能生成标签，如果你想要一个与某些数据相关的特定结果，你就可以用它来训练你的网络。

#### 聚类

聚类有时被称为分组，它专注于发现数据中的相似性。为此，不需要标签，这被称为无监督学习。世界上绝大多数数据都是未标记的，最重要的一点是：你给算法的训练数据越多，它学得就越好，预测也就越准确。因此，无监督学习比监督学习更有可能产生准确的模型。聚类算法的一些用途包括：

*   在文档、声音和图像中搜索相似项

*   检测异常或任何不寻常行为，这是聚类算法用于欺诈检测的主要原因之一。

#### 回归与预测分析

使用分类算法，我们可以发现事物之间的关系，例如一个人的名字和图像中的像素。这有时被称为静态预测，在有足够数据的情况下，深度学习甚至可以确定当前事件和未来事件之间是否存在任何相关性，在过去和未来之间运行回归。从某种意义上说，未来事件类似于标签。深度学习不关心时间，也不关心事件是否已经发生。只要它有时间序列，它就能读取数字字符串并预测下一个数字是什么。这些深度学习算法用于：

*   数据中心、交通、制造和其他硬件故障

*   基于可穿戴设备的数据和统计，预测心脏病发作、中风和其他健康问题

*   基于元数据和网络活动，预测客户离开网站或购买特定产品的可能性

*   预测员工离职的可能性

我们能做出的预测越好，就越能提前预防灾难和故障。神经网络正将我们带向一个惊喜更少的世界，一个智能代理通过结合神经网络和算法（如强化学习）来实现目标的世界。

### 神经网络的要素

深度学习是“堆叠神经网络”或具有多层网络的另一种说法。每一层由节点组成，每个节点只是进行计算的地方。这些节点大致基于人脑中的神经元，当有足够的刺激时，神经元就会被激活。

这些节点接收输入数据，并将其与一组权重或系数结合。这些权重会做两件事之一——减弱或放大输入——通过这种方式，它们根据算法设计要学习的内容，赋予输入重要性。

这些输入-权重的乘积随后被求和；该和通过节点中的激活函数。这决定了信号是否应该进一步通过网络，是否应该对结果有任何影响，以及如果有，影响程度如何。一旦信号通过节点，神经元就被称为被激活。

节点层是一排开关，像神经元一样，随着输入通过网络而关闭或打开。每一层的输出成为下一层的输入，初始层接收你的数据。

我们通过将可调权重与输入特征配对来赋予特征重要性，这关乎神经网络如何对输入进行聚类和分类。

#### 深度神经网络的关键概念

我们可以通过深度来区分深度学习和单隐藏层网络。在深度学习网络中，为了实现模式识别，数据必须通过多层节点。

早期的神经网络是浅层的，只有一个输入层和一个输出层，中间最多只有一个隐藏层。如果超过三层，就是深度学习网络。

在这些网络中，每个节点层都基于前一层的输出训练一组特征。随着你深入神经网络，节点识别的特征变得更加复杂，因为它们聚合了上一层的特征并重新组合它们。

我们称之为特征层次结构，因为它是一个由抽象和复杂性组成的层次结构，越深入越复杂。正是这一点确保了深度学习网络能够处理高维数据集和数百万个参数，这些参数通过函数进行处理。

更重要的是，深度神经网络还可以搜索非结构化和未标记的数据以发现潜在结构。你也会看到非结构化数据被称为原始媒体，例如音频录制、视频、文本、图像等。因此，深度学习常用于处理和聚类非结构化的原始媒体，发现未经人工处理、未标记且未存储在关系数据库中的数据中的异常和相似性。

例如，我们可以向深度学习网络输入数百万张图像，让网络搜索它们的相似性并相应地进行聚类。猫、狗、人等等。这就是智能相册的基础。

现在我们可以将完全相同的原理应用于其他类型的数据，例如电子邮件、新闻文章等。它可以将投诉邮件聚类到一个空间，垃圾邮件聚类到另一个空间，等等。这就是电子邮件过滤器的基础，常用于 CRM（客户关系管理）。

当网络接收时间序列数据时，它可能会将数据聚类为健康/正常行为和危险/异常行为。如果数据由智能手机生成，它可能提供关于设备用户习惯或健康的一些见解。





## 深度学习网络与特征提取

深度学习网络无需人工干预即可自动进行特征提取，而标准机器学习算法则需要。考虑到让大量数据科学家花费多年时间才能令人满意地完成特征提取，深度学习对于规模较小的数据科学团队所面临的扩展性难题而言，是一个极好的补充。

当深度网络在无标签数据上进行训练时，每个节点层将通过反复尝试重建其样本来源的输入，来自动学习特征。它会尽力将网络猜测与输入数据概率分布之间的差异最小化。

在此过程中，神经网络将学会识别特定特征与最佳结果之间的任何相关性。它们将精确找出特征信号与特征所代表事物之间存在的任何联系——这可以是通过有标签的数据，也可以是通过完整的重建。

然后，我们可以将在有标签数据上训练过的深度学习网络应用于无标签和非结构化数据。这将为其提供比任何机器学习网络所能获取的更多信息。这正是深度学习网络高性能的体现——我们能用来训练网络的数据越多，预测结果就越好。即使是一个糟糕的算法，如果它在多得多的数据上进行过训练，也可能比一个好算法表现更佳。

深度学习网络的末端是一个输出层。这是一个`SoftMax`或逻辑分类器，负责分配一个带有可能性的标签或结果。这被称为预测，但含义更为广泛。例如，如果我们向深度学习网络提供一张图像，它可能会确定最终输出有 90%的可能性代表一个人。

### 前馈网络

当我们使用神经网络时，我们希望尽快将网络调整到误差最小的状态。可以将其想象成在一个环形跑道上跑步，你会一次又一次地经过同一点。起点是我们初始化权重时的状态，终点是参数能够产生准确预测和分类时的状态。

在这场史诗般的竞赛中，有多个步骤。每一步都与前一步和后一步相似。就像跑步比赛一样，这项任务涉及反复做同一件事以到达终点。每一步都涉及三件事——一次猜测、一次误差测量和一次权重更新。后一步会逐步调整系数，因为网络学会了关注最关键的特征。

无论它们处于初始状态还是完成状态，权重的集合都被称为模型。这是因为我们试图通过学习数据结构来建模数据与真实标签之间的关系。通常，这些模型一开始是糟糕的模型，随着时间的推移，随着网络更新参数，它们会相应地发生变化；到最后，它们可能不是好模型，但也不会像开始时那么糟糕。

神经网络不知道哪些偏差和网络将是进行准确猜测的最佳输入。模型必须从做出猜测开始；然后它将从结果中学习，以做出更好的猜测。

让我们通过最简单的架构——前馈网络，来看看学习过程中发生了什么。

输入进入网络；权重将其映射到网络在末端做出的一组猜测。

```
input * weight = guess
```

加权输入的结果是对输入可能是什么的猜测。神经网络随后会将该猜测与真实值进行比较；实际上，它是在问：“我正确吗？”

```
ground truth - guess = error
```

猜测与真实值之间的差异成为误差；网络测量该误差，然后将其反馈回模型。权重可能会根据它们对误差的贡献进行调整。

```
error * weight's contribution to error = adjustment
```

上面显示的伪公式表明了任何神经网络的关键功能——对输入评分、计算损失、更新模型。这些功能被反复执行，有效地将神经网络变成了一个用于纠正反馈的循环。支持正确猜测的权重会得到奖励，而那些导致错误的权重则会受到惩罚。

### 多元线性回归

尽管“人工神经网络”这个名字的灵感来源于人脑，但它们并不比代码和数学更复杂，与传统机器学习算法一样。线性回归是你在统计学中学到的最早的内容之一，如果你理解了它，你就理解了神经网络的工作方式。

最简单地，我们可以将线性回归表示为：

```
Y_hat = bX + a
```

这里：

*   `Y_hat` – 估计输出
*   `X` – 输入
*   `b` – 斜率
*   `a` – 二维图形垂直轴上线的截距。

为了更清楚地说明，例如，`X`可以是辐射暴露量，而`Y`可以是患癌风险因素。

想象一下，每当`x`增加一个单位，作为因变量的`Y_hat`就会以相应的比例增加，无论其在 X 轴上的位置如何。这种变量同步变化的关系，就是起点。

接下来，我们来思考多元回归。你会有多个输入变量，所有变量产生一个单一的输出变量。典型的表达式是：

```
Y_hat = b_1*X_1 + b_2*X_2 + b_3*X_3 + a
```

现在，多元线性回归以这种形式发生在神经网络的每个节点上。对于某一层上的每个节点，来自前一层各个节点的输入会与来自所有其他节点的输入相结合。简而言之，输入会根据其权重以不同的比例混合，当它们通向下一层的节点时，这些权重是不同的。网络将通过测试输入组合来尝试减少误差，以找到重要的组合。

当节点输入被求和后，它们通过一个非线性函数，到达`Y_hat`。为什么？因为如果每个节点所做的仅仅是多元线性回归，那么每当`X`增加时，`Y_hat`的值就会线性增长，没有限制。这不是我们想要的。

我们希望在每个节点处有一个开关，如果你愿意，可以称之为神经元。这些开关可以根据输入信号是否应被允许通过而开启或关闭。这意味着它们直接影响网络做出的决策。

当有开关时，就会有分类问题。来自输入的信号是否应指示该节点将其分类为开启、关闭、足够、不足够？我们使用 1 和 0 来表示二元决策；逻辑回归是一个（非线性）函数，它将输入压缩，以便可以将其转换到 1 和 0 之间的某个空间。

在每个节点发生的非线性变换通常是 S 形的，很像逻辑回归。这些变换被命名为`sigmoid`、`tanh`、`hard tanh`等，它们用于塑造每个节点的输出。

所有节点的输出，在每个节点都被压缩到 0 和 1 之间的空间后，成为下一层的输入。这个过程持续进行，直到到达最后一层，而神经网络正是在最后一层做出其决策。

### 梯度下降

最常见的优化函数之一是梯度下降，用于根据权重所负责的误差来调整权重。

梯度意味着“斜率”，在 x-y 图上，斜率通常表示两个变量之间的关系。在我们的情况下，那就是一个权重与网络误差之间的关系，即误差随每次权重调整而变化的方式。

所以，我们想知道哪个权重产生的误差最小。哪个能正确读取和表示输入数据信号，并将其转换为正确的分类？





当神经网络在学习时，它会逐渐调整大量的权重，从而建立信号与含义之间的正确映射。网络误差与各个权重之间存在导数关系，即 `dE/dw`。这衡量了权重即使发生最微小的变化，能在多大程度上改变误差。

每个权重都只是网络中众多变换中的一个单一因素。权重信号会经过激活函数，并在多个层中进行求和。因此，我们使用微积分的链式法则，反向穿过激活函数和输出层，找到相关的权重，并观察它与网络误差的关系。

根据微积分中的链式法则：

![](img/Image00003.jpg) = ![](img/Image00004.jpg) ![](img/Image00005.jpg)

在前馈网络中，误差与一个权重之间的关系可能表示为：

![](img/Image00006.jpg) = ![](img/Image00007.jpg) * ![](img/Image00008.jpg)

因此，我们有一个名为 `Error` 的变量和一个名为 `weight` 的变量。另一个名为 `activation` 的变量在它们之间起中介作用。权重通过激活变量传递，使你能够计算出权重变量的任何变化如何引起 `Error` 变量的变化。为此，你需要计算 `activation` 的变化如何引起 `Error` 的变化，以及 `weight` 的变化如何引起 `activation` 的变化。

本质上，这就是深度学习的全部意义：根据误差调整模型中的权重，直到误差无法再减小为止。

#### 优化算法

一些最常见的优化算法包括：

*   `SGD`

*   `RMSPROP`

*   `NONE`

*   `NESTEROVS`

*   `LINE GRADIENT DESCENT`

*   `LBFGS`

*   `HESSIAN FREE`

*   `CONJUGATE GRADIENT`

*   `ADAM`

*   `ADAGRAD`

*   `ADADELTA`

#### 激活函数

激活函数根据输入决定节点将产生什么输出。一些常见的例子包括：

*   `TANH`

*   `SOFTSIGN`

*   `SOFTPLUS`

*   `SOFTMAX`

*   `SIGMOID`

*   `RRELU`

*   `RELU`

*   `RATIONALTANH`

*   `LEAKYRELU`

*   `IDENTITY`

*   `HARDTANH`

*   `HARDSIGMOID`

*   `ELU`

*   `CUBE`

#### 逻辑回归

当你有一个包含许多许多层的深度神经网络时，最后一层扮演着特定的角色。当你处理带标签的输入时，每个样本都由输出层进行分类，并应用最可能的标签。在输出层，每个节点代表一个标签。节点会根据它从前一层的参数和输入接收到的信号强度来开启或关闭。

每个输出节点都有两种可能的结果——0 或 1，这是二进制输出值。这是因为一个输入变量要么应该有一个标签，要么不应该。这里没有中间地带。

当它们处理带标签的数据时，神经网络的输出将是二进制的。然而，输入通常是连续的。这意味着网络作为输入接收的信号可以覆盖一个很宽的值范围。根据它试图解决的问题类型，它们也可能有一个或多个度量指标。

例如，一个推荐引擎必须决定是否应该显示一个广告——这是二进制的，是或否。但引擎用来做决定的输入也可能包含有关过去七天在亚马逊上花费的金额，或者客户访问该网站的次数等信息。

因此，在做出决定时，输出层必须获取多个信号，例如在书籍上花费了 50 美元和访问特定网站 19 次，并将它们压缩到 0 到 1 之间的某个范围。这表明是否应该给输入一个标签。

逻辑回归是用于将连续信号转换为二进制输出的机制。然而，这个名称有点误导，因为逻辑回归更多地用于分类任务，而不是回归任务。它的作用是计算输入与标签匹配的概率：

`F (X) = ![](img/Image00009.jpg)`

让我们深入探讨这个公式。

将连续输入表示为概率要求输出为正值。为什么？因为负概率不存在。这就是为什么输入在分母中表示为 `e` 的指数。指数强制结果大于零。

现在考虑 `e` 的指数与分数 1/1 之间的关系。我们已经知道，1 是概率的上限，结果不能超过这个值，否则就太愚蠢了，甚至不值得考虑。

输入 `x` 触发一个标签，并且随着输入的增长，表达式 `e` 的 `x` 次方将缩小到接近零。这使我们得到一个分数 1/1，换句话说，就是 100%。这意味着我们可以尽可能接近绝对确定标签是正确的。如果你的输入与输出呈负相关，该值会通过 `e` 指数上的负号翻转。随着负信号的增加，`e` 的 `x` 次方的量会变大，分数会更接近零。

现在想象一下，我们不再有 `x` 的指数。相反，我们有每个权重与其输入乘积的总和；这是通过网络的总信号。这正是输入到分类器网络中的内容，在逻辑回归层中，也就是输出层。

使用这一层，我们可以设置一个决策阈值。高于此阈值，样本被赋予标签 1；低于此阈值，则被赋予标签 0。阈值由你决定；只需注意，较低的阈值会产生更多的假阳性，而较高的阈值会产生更多的假阴性。

#### 神经网络与人工智能

在某些圈子里，神经网络被认为是一种蛮力人工智能。这是因为它们从一无所有开始，并强行推进以产生尽可能准确的模型。是的，它们非常有效，但并非所有人都相信它们是一种高效的建模方法，因为它们无法对输入和输出之间存在的函数依赖关系做出假设。

然而，梯度下降并不是通过将每个权重与其他所有权重组合来找到最佳匹配的。它的工作原理是减少权重空间，这反过来又减少了更新的次数和所需的计算量。

在下一章，我们将深入探讨循环神经网络和 LSTM。从这里开始，内容会变得有点沉重，所以现在可能是一个休息的好时机。

## 第四章：深入探讨循环神经网络和 LSTM

![](img/Image00002.jpg)

循环神经网络，也称为 `RNN`，是一种专门设计用于在数据序列（如来自股市、传感器、政府机构，甚至手写体、基因组等的时间序列数据（数值型））中寻找模式的人工神经网络（`ANN`）。`RNN` 及其强大的子集 `LSTM` 与其他所有类型的神经网络的不同之处在于，它们具有所谓的时序维度，在决策中考虑了序列和时间因素。

研究表明，`RNN` 功能极其强大，是最有用的神经网络。我们甚至可以将它们应用于图像，图像可以被分解（分解）成块并用作序列。

因为循环神经网络具有特定的记忆，而我们都知道记忆是所有人类都拥有的东西，只是程度不同，你会注意到本节中有很多与人类大脑记忆的类比。

### 关于前馈网络的更多信息




要深入理解循环神经网络，首先需要理解前馈网络。虽然我们在上一章已经讨论过这些内容，但这里将再次进行梳理。RNN 和前馈网络的命名都源于信息在网络节点数学运算中的传递方式。前馈网络的信息传递是单向的，不会重复经过任何节点；而循环网络则让信息在循环回路中流转。

在前馈网络中，网络接收输入数据并将其转换为输出。通过监督学习，这个输出会成为一个标签——即赋予输入的名称。简单来说，前馈网络接收原始数据，将其映射到不同类别，从数据中寻找模式，并解读这些模式所代表的含义，例如判断图像应该被标记为“猫”还是“人”。

我们使用带标签的图像训练前馈网络，训练持续进行直到网络对预测结果的误差达到最小。这组训练好的参数或权重构成了模型，网络利用它来处理未标记、未见过的数据并进行分类。我们可以给训练好的前馈网络一组随机图像；它看到的第一张图像不会影响对第二张图像的分类。例如，看到一张狗的图像不会自动导致网络在下一张图像中识别出猫。

请注意，前馈网络完全不具备时间顺序的概念；这些网络唯一考虑的输入就是当前看到的数据或样本，除此之外别无其他。对于之前见过的内容，前馈网络不会有任何记忆。

### 循环神经网络

相反，循环神经网络不仅考虑当前输入，还会将先前学到的信息与当前输入结合进行处理。

当循环网络在时间步`t-1`做出决策时，这个决策会影响它在下一个时间步`t`的决策。这意味着网络有两个输入来源——当前输入和近期历史信息。这些信息被结合起来，网络将据此决定如何应对新数据，这与我们人类每天的运作方式非常相似。

我们可以通过反馈循环来区分循环网络和前馈网络：RNN 会将输出反馈并添加到下一层的输入中。你常听说循环网络具有记忆功能，而赋予神经网络记忆是有目的的——序列中包含信息，循环网络利用这些信息完成前馈网络无法完成的任务。

序列信息保存在网络的隐藏状态中，跨越多个时间步向前推进，影响每个样本的处理过程。它寻找可能相隔数分钟的事件之间的关系；这些关系或相关性被称为“长期依赖”，因为早期发生的事件是至少一个先前事件的函数并依赖于它。如果愿意，你可以将 RNN 理解为一种跨时间共享权重的方式。

人类记忆在人体内循环流动，但肉眼不可见。当它无形地游走时，会影响我们的行为，却从不显露其真实形态。同样，信息在循环网络的隐藏状态中流动。在英语中，有许多描述记忆反馈循环的方式，当一个人被过去所做之事“困扰”时，我们谈论的就是过去行为对现在的影响。法语中也有一个词组“Le passé qui ne passe pas”，意为“永不消逝的过去”。

用数学语言描述，记忆的传递可以表示为：

```
H t = ϕ (Wx t + Uh t-1 )
```

在时间步`t`，隐藏状态为`h_t`。这是属于同一时间步输入`x_t`的函数，但经过权重矩阵`W`的调整。然后它与前一时间步的隐藏状态`h_t-1`相加，并乘以`U`——这是隐藏状态到隐藏状态的专属矩阵。这被称为转移矩阵，与马尔可夫链非常相似。

权重矩阵实际上是过滤器，用于确定当前输入和先前隐藏状态的重要性程度。反向传播用于返回生成的误差，并调整权重直到误差达到最小。

`φ`函数将隐藏状态和权重输入的总和进行压缩——这通常是`tanh`或`sigmoid`函数，这些标准工具能将大小值压缩到逻辑空间中，并确保梯度适用于反向传播。

这个反馈循环在时间序列的每个时间步都会发生。因此，每个隐藏状态中都保留着先前隐藏状态以及所有早于`h_t-1`的状态痕迹，只要记忆持续存在，它们就会一直保留。

所以，如果你给循环网络一系列字母，它会利用第一个字母来帮助判断它认为下一个字符是什么。例如，如果序列的第一个字母是`q`，网络合理推测下一个字母会是`u`；而以`t`开头的字母可能让网络推断下一个字母是`h`。

### 时间反向传播（BPTT）

好的，我们知道循环网络用于对序列输入进行准确分类。为此，我们需要依赖梯度下降和误差反向传播。

在前馈网络中，反向传播从最后一个误差开始反向进行，穿过每个隐藏层的输出、权重和输入。它会为每个权重分配一个误差责任百分比，这是通过计算交换率之间的关系或偏导数`∂E/∂w`来实现的。然后，梯度下降学习规则利用这些导数调整权重，使其朝着减少误差的方向（向上或向下）移动。

RNN 依赖于时间反向传播（BPTT），这是反向传播的扩展。在这种情况下，时间通过一系列有序且明确的计算来表示，这些计算将时间步相互连接——这是反向传播工作所需的唯一条件。

无论神经网络是循环的还是其他类型，它本质上都是一组复合函数，如`f(g(h(x)))`，相互嵌套。当你加入时间元素时，它只是扩展了这个函数序列，用于通过链式法则计算导数。

#### 截断 BPTT

这是完整版本的近似，但对于长序列来说是首选版本。这是因为完整版本的前向/后向计算成本会随着所跨越的时间步增加而急剧上升。然而，截断版本确实存在缺点——它阻止了梯度向后传播太远，这意味着网络无法像完整版本那样学习长期依赖关系。

#### 梯度消失与爆炸

循环神经网络并非新事物。到了 20 世纪 90 年代，循环神经网络面临一个主要问题——梯度消失。直线表示`x`相对于`y`的变化；梯度表示每个权重相对于误差变化的变化。如果我们无法知道梯度是什么，就无法朝着正确的方向调整权重以减少误差；此时，网络将完全停止学习。



结果是，循环网络受到了阻碍，尤其是那些试图寻找输出事件与一个或多个发生在多个时间步之前的事件之间关系的网络。原因在于，网络根本无法知道应该赋予任何远程输入多大程度的重要性。部分原因在于，信息通过神经网络时会经历许多不同的乘法阶段。

如果你了解复利，就会知道，当一个数量频繁地乘以一个略大于 1 的数时，这个数量会变得大到无法测量。但反过来，用一个小于 1 的数进行乘法也是如此。这就是为什么赌徒很快就会输光所有钱，因为他们每下注一美元只能赢回 96 美分。

在任何深度神经网络中，时间步和层之间都是通过乘法相互关联的。正因如此，导数极易发生爆炸或消失。

对于梯度爆炸，每个权重都被视为一只精致的蝴蝶，但其翅膀却能在远处引发飓风。在极端情况下，这些权重会变得高度饱和，即被认为过于强大。但梯度爆炸的问题相对容易解决，因为它们可以被压缩或截断。另一方面，梯度消失则不那么容易处理，因为它们变得太小，计算机难以处理，网络也无法学习它们。

### 长短期记忆单元（LSTMs）

大约在 20 世纪 90 年代中期，为了解决梯度消失问题，有人提出了一种循环网络的新变体。该提议来自两位德国研究人员尤尔根·施密德胡伯和塞普·霍赫赖特；它就是带有 LSTM——长短期记忆的 RNN。

LSTM 有助于保留可能通过时间和层反向传播的误差。通过这样做，维持了一个恒定的误差，使得 RNN 能够在超过一千个时间步上持续学习。因此，开辟了一条连接远程因果关系的通道。这恰好是人工智能和机器学习面临的一个主要挑战，因为算法通常会遇到包含延迟和稀疏奖励信号的环境，这有点像生活本身。

LSTM 将正常 RNN 流程之外的信息存储在一个门控单元内。这些信息可以存储在单元中，写入其中，或从中读取，就像我们可以读取计算机内存中的数据一样。单元将决定存储什么，并决定何时可以读取或写入这些信息，以及何时可以擦除它，这是通过打开和关闭门来实现的。然而，它与计算机内存的不同之处在于，这些是模拟门，而非数字门。它们通过 sigmoid 函数实现，使用逐元素乘法，而这些 sigmoid 值都在 0 到 1 之间。模拟相比数字有一个优势——它是可微的，这使其适合用于反向传播。

门接收信号并对其采取行动。与神经网络中的节点非常相似，它们会阻止信息或传递信息。这是基于信息的重要性和强度，门使用一组权重对其进行过滤。与用于调制隐藏状态和输入的权重一样，这些权重通过学习过程进行调整。简而言之，单元将通过猜测的迭代过程、误差的反向传播以及使用梯度下降来调整权重，从而学习何时可以让数据进入，何时可以离开，或者何时可以擦除数据。

请看下图；它展示了数据如何通过记忆单元以及门如何控制它。

![Alt text](img/Image00010.jpg)

由 https://pathmind.com 提供

这里涉及的内容相当多，所以如果 LSTMs 对你来说是新知识，请花时间仔细研究这张图。仔细观察，你很快就会发现它开始揭示其奥秘。

让我们从底部开始。三重箭头表示信息可以流入单元的多个点。当前输入和单元过去状态的组合被输入到单元以及每个门中——共有三个门。这决定了输入的处理方式。

黑点表示门。它们决定是否应该允许新输入进入，是否应该擦除当前单元状态，和/或是否应该允许状态影响网络在当前时间步的输出。记忆单元的当前状态是`S_c`，而当前输入是`g_y_in`。请记住，这些门可以单独打开或关闭，并且在每一步，它们当前的开启状态和关闭状态都会被组合。在每个时间步，单元可能会忘记其状态，也可能不会；可能会被写入，也可能不会；可能会被读取，也可能不会。这些流程在图中显示。粗体大写字母表示每个操作的结果。

下图左侧显示了一个循环神经网络，右侧显示了一个 LSTM 单元进行对比。忽略蓝色线条，但请注意旁边的图例。

![Alt text](img/Image00011.jpg)

由 https://pathmind.com 提供

你必须注意的是，LSTM 中的记忆单元在输入转换过程中，加法和乘法扮演着不同的角色。两个图中心的加号本质上是 LSTM 的秘密。它看起来可能很简单，但这种改变有助于保持恒定误差，尤其是在需要深度反向传播时。它不会通过当前状态和新输入的乘法来确定单元的后续状态。相反，它将它们相加，这带来了巨大的差异。

输入经过过滤，用于输入、输出和遗忘，这些都由不同的权重集完成。遗忘门使用线性恒等函数表示，因为如果门是打开的，记忆单元的当前状态会乘以 1，从而可以向前传播另一个时间步。

那么，为什么 LSTM 有一个遗忘门呢？它们的目的难道不是将遥远的事件与输出联系起来吗？嗯，有时候，遗忘是件好事。例如，如果你正在分析文本并到达了末尾，你可能没有理由认为后续文档会与当前文档有任何关系。因此，在网络接收下一个文档的第一部分之前，将记忆单元设置为零是最佳选择。

下图展示了门的工作情况；关闭的门用直线表示，打开的门用空心圆表示。遗忘门由水平穿过隐藏层的圆圈和线条表示。

![Alt text](img/Image00012.jpg)

由 https://pathmind.com 提供

你应该知道，前馈网络将输入一对一地映射到输出。然而，循环网络可以将一个输入映射到多个输出，即一张图像映射到多个描述词。它们也可以将多个输入映射到多个输出，即翻译，或者将多个输入映射到一个输出，即语音分类。

### 捕获远程依赖关系和多样化的时间尺度

你可能还会问自己，一个保护记忆单元、阻止新数据进入的输入门有什么价值？或者阻止其影响某些 RNN 输出的输出门有什么价值？嗯，LSTM 可以被视为让神经网络同时在许多不同的时间尺度上运行。



让我们以一个人及其一生为例。假设一个时间序列为我们的生命提供了大量数据流。在每个时间步，地理位置都是下一步的重要特征，因此该时间尺度必须始终对新信息保持开放。

现在假设我们的人是一位好公民，每隔几年就会行使一次投票权。那么，当选举时间到来时，我们会希望仔细观察他们在回归正常生活、将重大议题抛在脑后之前的行为。我们不希望地理位置产生的噪音对政治分析产生任何影响。

再假设我们的人有一个好女儿；我们可以利用这一点构建一个家庭时间序列，寻找每周六固定通话以及节假日通话增多时的模式。这与地理位置或政治周期无关。

许多其他数据类型也与此类似；例如，音乐具有多重节奏，而文本通常在不同间隔有重复的主题。经济和股市在特定时间内起伏波动。所有这些都适用于 LSTM 所捕捉的时间尺度。

#### LSTM 超参数调优

在手动优化 RNN 参数时，你应该记住以下几点：

*   注意过拟合。当网络记住了训练数据时，就会发生这种情况；虽然你在训练时可能看到极佳的表现，但模型在面对未见过的数据预测时根本无法工作。

*   使用正则化方法，如 dropout、l1 和 l2 会有所帮助。

*   保留一个测试数据集，其中包含网络在训练期间未见过的数据。

*   更大的网络功能强大，但也更容易过拟合。例如，你不希望向网络提供，比如说，10,000 个数据样本，却让它尝试学习一百万甚至更多的参数。当你的参数多于样本时，麻烦总是在拐角处等待。

*   你能用来训练的数据越多越好，因为这可以防止过拟合问题。

*   使用更多的轮次（epochs）或遍历（passes）来训练你的网络。

*   确保在每个轮次都评估你的测试集；这样，你就知道何时停止。

*   堆叠层是有帮助的。

*   当你使用 LSTM 时，选择 SoftSign 而不是 tanh 作为你的激活函数。它快得多，而且不容易饱和。

*   使用更新器，如 Momentum、AdaGrad 或 RMSProp 是个好主意。AdaGrad 在某些情况下非常有用，因为它可以衰减学习率。

## 第五章：CNN 与图像处理简介

![](img/Image00002.jpg)

CNN 是一种主要用于图像分类的卷积神经网络。就像英国电视游戏节目《Catchphrase》一样，CNN 的理念是“说出它所看到的”。它们也搜索图像并将其按相似性分组，同时观察场景并尝试对某些对象进行分类。例如，我们通常看到 CNN（也称为 ConvNets）被用于人脸识别任务，以及识别癌性肿瘤、街道标志和许多其他视觉数据任务。

图像识别是将 CNN 推向深度学习前沿的任务类型，因为它们在这方面非常擅长。甚至可以说，CNN 是深度学习当前享有盛誉的原因。2012 年，AlexNet 在 ImageNet 竞赛中横扫对手，向全世界发出了信号。AlexNet 现在是世界上最著名的深度卷积神经网络架构之一。这导致了 CNN 的巨大进步，现在我们将其视为机器人技术、自动驾驶汽车、无人机、医疗诊断、安全甚至视力障碍者治疗背后的驱动力。

但 CNN 也擅长多年来已被证明有利可图的更基础、更普通的任务。这些包括 OCR（光学字符识别），它将文本数字化，并使得对使用图像中符号的手写和模拟文档进行 NLP（自然语言处理）成为可能。

CNN 不仅擅长图像识别；它们还可以进行文本和声音分析，特别是当声音以频谱图表示时，并且它们与图卷积网络一起处理图数据。

### 图像作为 4D 张量

卷积网络将接收图像并将其作为张量进行处理。张量是带有额外维度的数字矩阵。

然而，它们并不太容易可视化，因此最好使用类比来讨论它们。

标量是一个数字，不多不少。向量是几个数字的列表，例如`[4, 5, 6]`，而矩阵是一个数字网格，呈矩形，覆盖多列和多行。

从几何角度来说，如果标量被称为零维点，那么向量就是一维线。然后，矩阵是二维平面，而矩阵堆栈是三维立方体。当矩阵中的每个元素都附加到一个“特征图堆栈”时，那么，我们就进入了四维世界。

让我们看一个 2 x 2 矩阵作为参考：

```
[2, 3]
[4, 7]
```

这是一个二维平面，而张量将包含超出该维度的所有维度。想象一个 3D 张量相当简单；只需想象数字排列在一个立方体中。下面的张量是 2 x 3 x 2，以扁平形式呈现：

![tensor](img/Image00013.jpg)

由[`mathworld.wolfram.com/`](https://mathworld.wolfram.com/)提供

该张量在代码形式中将显示为：

```
[[[2,3],[3,5],[4,7]],[[3,4],[4,6],[5,8]]]
```

下图显示了其视觉表示：

![3d matrix cube](img/Image00014.gif)

由[`mathworld.wolfram.com/`](https://mathworld.wolfram.com/)提供

所以，我们在这里说的是，张量是通过将数组嵌套在数组中形成的，在某些情况下是无限嵌套的。这解释了随机数量的维度，远超我们能在空间上可视化的范围。创建一个 4D 张量仅仅意味着每个标量被替换为一个嵌套得更深一层的数组。

CNN 处理 4D 张量，就像下图中的那个一样——注意数组是嵌套的：

![3d matrix](img/Image00015.gif)

由[`mathworld.wolfram.com/`](https://mathworld.wolfram.com/)提供

有时，你会看到多维数组、张量和 NDArray 被同义使用——它们都意味着同一件事。张量的维度被称为其阶数——(2, 3, 4,…, n)，所以，例如，如果你有一个五阶张量，它就有五个维度。

我们可以很容易地理解图像的高度和宽度。而深度是必需的，因为颜色编码的方式。以 RGB（红-绿-蓝）为例；这产生了一个三层深的图像。每一层都是一个通道，卷积产生了我们之前提到的特征图堆栈。这些图来自第四维，离时间本身并不远。特征不过是图像的细节，如曲线或直线，CNN 使用这些来创建地图。

因此，卷积网络不是将所有图像视为二维区域，而是将它们视为四维体积，随着本章的进展，我们将更深入地探讨这些概念。

### 卷积的定义

我想知道它的含义会有所帮助，这样你就能更清楚地了解卷积神经网络是什么。它来自拉丁语“convolvere”，意思是“卷绕”。反过来，这意味着“卷在一起”。在数学术语中，卷积是衡量函数在相互通过时重叠程度的积分测量。另一种思考方式是两个函数通过乘法混合在一起。

![Convolutional Gaus](img/Image00016.gif)

由[`mathworld.wolfram.com/`](https://mathworld.wolfram.com/)提供



在此图中，绿色曲线表示红色和蓝色曲线关于`t`的卷积。这正是垂直绿线所指示的位置。灰色部分是乘积`g(tau)f(t-tau)`，它也是`t`的另一个函数，这意味着，作为`t`的函数，该面积精确地表示了卷积结果。

在图表中央，你可以看到高耸的钟形曲线。其下方的面积就是积分。附近还有另一个钟形曲线，它不那么高耸和狭窄，你可以看到它从左侧向右侧移动。当两个函数的乘积在 x 轴上的点重叠时，这就是卷积；正如你所见，它们被“卷”在了一起。

就图像分析而言，底层的静态函数是输入图像。这就是被分析的对象。第二个移动的函数是滤波器，因为它负责检测输入图像中的特征或信号。这两个函数通过乘法相关联。

接下来，你必须理解，卷积神经网络会使用多个滤波器处理每张图像，每个滤波器会找到不同的特征。在网络的早期层，你可以将它们想象成水平线、垂直线和对角线，它们共同生成了图像中找到的边缘图。

网络会获取这些特征以及图像特征空间的切片，并将它们单独映射。这就是创建特征图的过程，即特征出现的位置。当它们这样做时，它们学习了特征空间的不同部分，这使得它们在特征工程方面具有高度的可扩展性和鲁棒性。

因此，实际上，卷积网络所做的就是搜索。想象一下，你有一个小放大镜，你正从左到右缓慢地在图像上移动它。当你完成第一遍扫描后，你又从左边重新开始。在这个窗口中只识别出一样东西。为了论证，我们假设它是一条短的垂直线，由三个深色像素堆叠而成。该滤波器在图像像素上移动，寻找匹配项。

每当它找到一个匹配项，它就会将其映射到正确的特征空间，其中每条垂直线的位置都被记录下来。CNN 会对单张图像运行多次搜索，寻找水平、垂直和对角线，以确保找到所有视觉元素。

然而，CNN 不仅仅对输入执行卷积。一旦卷积层完成，输入就会通过一个变换（非线性，通常是修正线性单元或`tanh`）。这个变换将输入值压缩到 1-1 的范围内。

### 卷积神经网络是如何工作的？

关于卷积网络，也许最重要的一点是，它看待图像的方式与我们不同。因此，当我们将这些图像输入网络进行处理时，需要以不同的方式思考它们的含义。

它们如何看待这些图像？例如，作为体积，即一个三维物体，而不是一个只能通过高度和宽度测量的平面物体。彩色数字图像使用 RGB 编码，混合红、绿、蓝产生我们凡人可见的光谱。因此，这些图像被网络作为三种不同的颜色接收和处理，一种叠在另一种之上。

所以，当你将一张彩色图像输入 CNN 时，它看到的是一个矩形框，其高度和宽度由两个维度上记录的像素数决定。但这个框也有三层深，分别对应红色、蓝色和绿色，这三层都称为通道。

我们将使用输入和输出术语来描述通过网络的图像。我们将用数学术语来表示它们，例如`30x30x3`——一个具有多个维度的矩阵。从一层到下一层，维度会发生变化，我们将在下面讨论为什么会这样。

请非常仔细地关注图像体积中每个维度的精确尺寸。这些是图像处理中线性代数运算的基础。

对于图像中的每个单独像素，R、G 和 B 强度用一个数字表示。该数字是构成图像体积的堆叠 2D 矩阵之一中的一个元素；这样的矩阵有三个。

这些数字是 CNN 接收到的初始特征，包括感官特征和原始特征，CNN 必须确定哪些数字对于帮助其得出正确的图像分类是重要的。

CNN 不会一次查看一个像素，而是查看一个方形区域，并将其传递给一个滤波器。滤波器是另一个方形矩阵，没有图像那么大，但与该区域大小相同。这被称为核，其工作是在像素中寻找模式。

假设我们有两个矩阵，`30x30`和`3x3`。滤波器将覆盖通道表面积的一个区域，该区域是原始图像大小的百分之一。

我们想要的是滤波器的点积。如果两个矩阵在相同位置都显示高值，那么点积的输出也将同样高；如果不是，点积就低。通过这样做，点积输出表明滤波器和底层图像中的像素模式是否匹配。

现在假设我们从滤波器中得到了一个水平线的表达式。该线在第二行显示高值，而在第一行和第三行，我们得到低值。现在想象一下，我们从图像的左上角开始，滤波器每次移动一步，穿过图像，直到到达右上角。步长称为步幅，你可以选择一次移动一列或更大的步长。

每一步都会计算一个新的点积。这些结果被放入一个激活图中，激活图是另一个矩阵。激活图的宽度（列数）与滤波器穿过图像所采取的步数相同。步幅越大，步数越少，这将导致激活图越小。现在，这一点很重要。CNN 处理的每个矩阵以及在每一层产生的矩阵的大小与计算成本和训练时间成正比。步幅越小，成本越高，耗时越长，反之亦然。

如果你将滤波器叠加在顶部三行上，它会滑过，然后重新开始，专注于接下来的三行。如果步幅是三，则会产生一个`10x10`的点积矩阵。代表水平线的滤波器可以应用于原始图像的 R、G 和 B 层。然后，所有`10x10`的激活图被相加，结果是聚合图的大小相同。这是针对水平线的情况。

大多数（如果不是全部）图像包含向各个方向延伸的线条，并包含许多不同的像素和形状模式。因此，所有其他滤波器都应滑过图像，以尝试找到那些其他模式。例如，你可以在图像像素中搜索模式。这些模式将导致 100 个激活图堆叠在一起，我们将得到一个新的体积`10x10x100`。

查看下图，其中输入图像已被重新标记，输出激活图和核也已重新标记，以使一切清晰。

![卷积网络标签](img/Image00017.jpg)

由[`mathworld.wolfram.com/`](https://mathworld.wolfram.com/)提供

朋友们，这就是卷积，不过是用于信号处理的乘法的一个花哨版本。你也可以将产生点积的一对矩阵视为一对函数。

最大的问题之一是图像是高维的，导致处理耗时且计算成本高昂。CNN 被设计为一种降低维度的方式，主要有两种方法：我们上面讨论过的滤波器步幅，以及我们接下来要探讨的下采样。

### 最大池化/下采样



网络的下一层有三个不同的名称——子采样、下采样和最大池化。下采样图接收激活图作为输入。与卷积操作类似，这也是逐块进行的。最大池化会从图像的一个块中取出最大值，将其放入一个新的矩阵中，并加入其他块中的最大值（最大值）。激活图中剩余的信息将被丢弃。

只有那些与最大值或特征具有强相关性的图像位置才会被保留；然后将这些值组合起来，形成一个低维空间。

这里会丢失大量关于较低值的信息，目前，许多研究正在进行，以寻找更好的方法来实现这一点。下采样具有明显的优势；因为信息丢失了，所以需要减少处理和存储空间。

#### 交替层

在下图中，你可以看到标准卷积神经网络中的变换序列：

![卷积网络](img/Image00018.jpg)

由 [`mathworld.wolfram.com/`](https://mathworld.wolfram.com/) 提供

从左到右看，你可以看到：

*   输入到网络的图像，用于寻找特征。你看到的小浅色矩形是滑过图像的滤波器。

*   一堆激活图，每个使用的滤波器对应一个。较大的矩形是用于下采样的一个块。

*   下采样压缩后的激活图。

*   新的激活图；这些来自在上一个下采样堆栈之后传递的滤波器。

*   第二轮下采样，导致第二批激活图被压缩。

*   最后一个是全连接层；这用于对输出进行分类，每个节点有一个标签。

随着更多信息的丢失，卷积网络处理的模式变得更加抽象，开始看起来与人类能够识别的模式完全不同。所以，如果你的 CNN 变得越来越深，它提供的直观性越来越少，不要灰心——这只是它们的本质。

在第六章，我们将向你介绍深度强化学习。

## 第六章：深度强化学习简介

![](img/Image00002.jpg)

深度强化学习是人工神经网络和强化学习的结合。这种架构使得由软件定义的智能体能够学习采取哪些最佳行动以达到目标，这是在虚拟环境中完成的。简单来说，它将目标优化与函数近似相结合，并将状态-动作对映射到预期奖励。

呼！是的，这有点拗口，但随着你学习本章内容，一切都会变得清晰。

神经网络在时间序列预测问题、机器翻译和计算机视觉的 AI 突破中发挥了重要作用。然而，我们也可以将强化学习算法与神经网络结合起来，创造出令人惊叹的结果，比如谷歌 Deepmind 的 AlphaGo，它后来击败了人类围棋世界冠军。

强化学习完全是关于完全目标导向的算法。这些算法学习实现目标，这些目标通常是复杂的目标，或者它们学习如何通过多个步骤在特定维度上最大化。一个例子是在游戏中通过多个步骤最大化赢得的分数。

强化学习算法可以从零开始；在正确的条件下，达到超人的表现是完全可能的。当它们犯错时，算法会受到惩罚，但当决策正确时，它们会得到奖励，这就是它们学习的方式——通过强化。

当深度神经网络被整合到强化学习算法中时，它们可以击败人类专家玩电子游戏，甚至棋盘游戏。当然，这听起来可能有些微不足道，特别是如果你不是游戏玩家的话，但这是相对于强化学习先前成就的一个巨大进步，而且事情正在快速发展。

我们可以使用强化学习来解决将即时行动与其产生的延迟回报相结合的棘手问题。像人类一样，这些算法通常必须等待，看看它们的决策是否结出果实。它们在一个延迟回报的环境中工作，要弄清楚行动和结果如何在多个时间步长上相互关联并不总是那么容易。

假设这些算法在现实环境中，当它们有一系列不同的行动可供选择，而不是在短小、可重复的电子游戏中有限的行动时，它们的性能会逐渐提高，这并非不合理。我们预计，随着时间的推移，这些算法在现实世界中所能实现的价值会增加，并且在有足够的数据和计算能力的情况下，它们甚至可能成为通往非常强大的人工智能最有前途和最相关的路径之一。

### 强化学习的定义

我们可以通过五个概念来理解强化学习：

*   智能体

*   环境

*   状态

*   行动

*   奖励

我们稍后会解释这些，但首先，请理解我们使用大写字母表示一组事物，而小写字母用于表示一个事物的实例。例如，`A` 表示一组可能的行动，而 `a` 是该集合中的一个行动。

*   **智能体** – 这些采取行动，即，一个电子游戏中的角色在游戏导航，一架无人机投递包裹，等等。这就是算法，对于一个现实世界的例子，你就是智能体。

*   **行动 (`A`)** – 这是智能体可能采取的一组行动。老实说，这相当不言自明，但我们应该明确一点，智能体通常会从一个包含可能的、离散行动的列表中进行选择。例如，在电子游戏中，这可能包括跳跃、奔跑、蹲下、滑动等。对于送货无人机，它可能是三维空间中的加速度和速度。

*   **折扣因子** – 这个乘数用于减少奖励对智能体选择行动的影响。这个乘法是用智能体在未来发现的奖励进行的，但为什么这是必要的？这样做是为了确保未来的奖励不会比当前的奖励价值更高。这个因子通常用 `γ`（小写）表示。这是希腊字母 gamma，如果 `γ` 是 `0.8`，那么三个时间步长后，10 分的奖励就变成了 `0.8³ * 10`。如果应用一个为一的折扣因子，未来的奖励将与当前的奖励具有相同的价值。实际上，我们是在对抗延迟满足。

*   **环境** – 这是智能体移动的世界，是响应智能体的世界。环境接收的输入是智能体的当前状态和行动，并返回奖励和后续状态的输出。如果你是智能体，那个环境可能是社会规则或物理定律，它们接收你的行动，处理它们，并计算出后果是什么。

*   **状态 (`S`)** – 状态是智能体可能发现自己所处的直接、具体的情况。例如，它可能是一个特定的地点和时间，一个瞬间的配置，将智能体相对于奖品、敌人、障碍物、工具或任何其他对情况重要的东西定位。它可能是环境作为当前情况甚至未来情况返回的内容。




### 奖励（R）
奖励（R）——这是用于衡量智能体在给定状态下的行动成功与否的反馈信号。例如，游戏角色每触碰到特定物品就可能获得分数。在给定状态下，智能体向环境输出信息。该输出即为一个动作，环境则返回智能体作用于前一状态后的新状态，以及任何可用的奖励。奖励可以是即时的，也可以是延迟的，它们被有效地用于评估动作的价值。

### 策略（π）
策略（π）——这是智能体所采用的策略，它以当前状态为基础，来决定下一个动作是什么。它将状态映射到一个有望带来最大奖励的动作。

### 价值（V）
价值（V）——这是预期的长期回报，并考虑了折扣因素，而非之前解释的短期奖励（R）。它被定义为“在策略π下，当前状态的预期长期回报”。奖励是经过折扣的，这意味着它们发生的时间越远，其估计价值就越低。

### Q 值或动作价值（Q）
Q 值或动作价值（Q）——这与价值（V）非常相似，但多了一个参数`a`，即当前动作。`Qπ(s, a)`指的是在策略`π`下，从当前状态`s`采取动作`a`所能获得的长期回报。Q 值将状态-动作对映射到一个奖励。请注意，Q 值与策略之间存在区别。

### 轨迹
轨迹——这是一个包含状态以及影响这些状态的动作的序列。它源自拉丁语，意为“投掷穿过”。

### 关键区别
关键区别——奖励是在给定状态下立即给出的信号；价值则是从该状态可能获得的所有奖励的总和。价值被定义为长期预期，而奖励是立即给予的“好东西”。在某些状态下，价值和奖励之间可能存在分歧。你可能获得一个当下并非最佳、但长期来看潜力巨大的即时奖励，也可能获得一个当下极好、但长期来看价值不高的即时奖励。这就是为什么强化学习试图预测并控制价值函数，而不是仅仅关注即时奖励。

因此，环境是一个函数，它能将当前状态下的动作转换为下一个状态，并附带一个奖励。智能体则是一个函数，它能将那个新状态及其奖励转换为另一个动作。我们可以了解并设定智能体的函数，但在大多数强化学习有用的情况下，我们并不知道环境的函数是什么。可以把它想象成一个巨大的黑盒子，我们只能看到输入和输出。就像互联网——我们大多数人都知道它是什么、能做什么，但不知道它是如何工作的。在强化学习中，我们有一个智能体的表示，它试图以某种方式弄清楚环境的函数，以便向环境发送动作来获得最大奖励。

![简单的强化学习示意图](img/Image00019.jpg)

图片由 http://incompleteideas.net/ 提供

上图展示了一个反馈循环。下标表明我们有两个时间步，`t`和`t+1`。每个时间步对应一个不同的状态，即每一步的当前状态。你只能通过一系列连续发生的“状态-动作对”来考虑强化学习。

在强化学习中，动作是根据其产生的结果来评判的。这种学习完全以目标为导向，只有一个目的——学习一系列动作，使智能体能够实现目标或从目标函数中获得最佳结果。让我们通过一些例子来看看这是如何运作的：

*   **电子游戏**——任何电子游戏的理念都是以最高分到达游戏终点。获得的每一个分数都会影响智能体接下来的行为；例如，智能体可能会学到，为了尽可能多地得分，它必须躲避物体、触碰物品或射击敌人。
*   **现实世界**——目标可能是机器人必须从点一移动到点二。机器人每向点二靠近一步，都可以被计为一分。

看看这个例子；它展示了强化学习中的一个目标函数，即目标的定义方式：

![强化学习目标](img/Image00020.gif)

奖励函数`r`在时间步`t`上求和。这个函数计算的是，例如，完成一个游戏所获得的总潜在奖励。特定时间步的状态是`x`，在该状态下发生的动作是`a`。奖励函数`r`是针对`x`和`a`的。我们没有忘记`γ`；只是暂时忽略它。

强化学习与无监督学习和监督学习的不同之处在于对输出的解释方式。让我们通过讨论每种学习类型会学到什么来理解这种差异：

*   **无监督学习**——这个东西像另一个东西。换句话说，无监督算法会学习相似性，但没有任何名称（标签）。因此，它们能看到反面，并且可以通过识别异常细节来执行异常检测。
*   **监督学习**——这个东西是“鱼肉卷饼”。换句话说，算法将学习数据与其标签之间的相关性。它们只能在带标签的数据集上训练，因为标签监督了学习过程，并纠正做出错误预测的算法。
*   **强化学习**——那个东西味道好，而且能帮你活得更久，所以吃掉它。这种学习类型的动作基于短期和长期奖励。它是一种监督学习，但处于一个反馈稀疏的环境中。

### 领域选择
可视化这种强化学习智能体最简单的方法之一，是想象一个盲人，只靠一根白手杖和耳朵来帮助自己行动。智能体只有一个小小的窗口来感知它们所处的环境，而这个窗口甚至可能效率不高。

决定输入类型以及智能体应更关注哪些反馈的艺术并非易事。这个过程被称为领域选择，对于负责学习电子游戏的算法来说，这几乎被忽略了，原因在于——它们工作在一个人造的、有限的环境中。因此，电子游戏可以被视为一种实验室，一个我们可以测试强化学习想法的无菌环境。

在领域选择中，我们需要人类以决策的形式进行干预。这些决策通常基于关于待解决问题的真实知识或可靠理论。例如，如果你需要为自动驾驶汽车的算法选择输入领域，你可能会选择包括 GPS 数据、摄像头和雷达传感器。

#### 状态-动作对与复杂的概率奖励分布
强化学习有一个主要目标——为指定状态选择最佳动作。这些动作需要被排序，并根据彼此的相对关系赋予一个值。这些动作依赖于状态，这意味着我们研究的是状态-动作对的价值。让我们看一些例子，说明一个动作的意义和价值取决于采取该动作的状态：

*   **婚姻**——动作是与某人结婚。如果你 18 岁，与一个 37 岁的人结婚，其意义将不同于一个 90 岁的人与一个 37 岁的人结婚。两者背后的动机不同，结果也可能不同——大概如此。
*   **大喊“着火了！”**——如果你在挤满人的剧院里这样做，其意义将不同于在一队手持步枪的士兵面前喊叫。我们需要知道上下文才能预测一个动作的结果。




状态-动作对被映射到我们期望通过之前讨论的 Q 函数看到的值。Q 函数的输入是智能体的状态和动作；然后将其映射到一个可能的奖励。

在强化学习中，智能体会经历一系列的状态-动作对。它观察获得了哪些奖励，然后调整 Q 函数的预测以适应给定的奖励，直到它能为智能体应采取的最佳路径做出正确的预测。我们将这种预测称为“策略”。

通过强化学习，我们试图对与多个状态-动作对相关的复杂概率奖励分布进行建模。这只是我们将强化学习与马尔可夫决策过程等方法配对的原因之一，后者通过从复杂分布中采样来推断其特性。这与导致斯坦·乌拉姆创造蒙特卡洛方法的问题非常相似——试图推断一手纸牌游戏成功的概率。

统计方法通常被认为是无知的坦白。一些现象，如社会学、政治学、生物学，甚至与棋盘游戏相关的现象，都极其复杂，这使得从第一性原理进行推理几乎不可能。统计学确实是研究这些现象的唯一途径，它处理一维事件，测量它们，并试图找到它们之间的相关性，即使我们并不真正理解它们如何相互关联。强化学习和深度神经网络是实现这一目标的两种方法，它们使用采样方法从数据中获取我们想要的信息。

强化学习算法会花时间，比如说，在马尔可夫决策过程中，学习估计一系列状态-动作对上的概率奖励分布。之后，它可能会重复那些产生奖励的动作，而不会尝试任何替代方案。在继续利用已知奖励和继续探索以找到同样有回报的新动作之间，存在着一定程度的张力。一家石油公司有两项工作——从已知油田开采石油，同时钻探以寻找新油田。强化学习算法同样可以被强制进行探索和利用，以确保它们不会偏爱已知的赢家，而忽略寻找有回报的新动作。

强化学习是迭代的，在一些更有趣的应用中，它不会知道状态-动作对会产生什么样的奖励。相反，它会反复遍历这些状态，学习其中的关系以改进自身。

#### 随时间学习的机器学习

可以说，算法是帮助我们更快地积累时间经验的方法。这些算法与我们人类与时间的关系不同。相反，它们可以反复经历相同的状态，使用不同的动作进行实验，直到它们学会每个状态下的最佳动作。实际上，这非常像《土拨鼠之日》——它们一开始很愚蠢，随着一遍又一遍地重复，它们变得越来越聪明。

除了那部流行电影之外，人类无法体验这种《土拨鼠之日》，因此，由于它们可以，强化学习算法有可能比人类学得更多、更好。

这些算法相对于人类有一个主要优势，这并非源于它们的内在本质，而是源于它们可以同时存在于多个芯片上，可以全天候不间断运行，无需休息。这就是为什么它们能比人类学得更多、更快、更好。以 DeepMind 的算法`AlphaGo`为例，它被训练来玩棋盘游戏围棋。该算法玩过的对局数量远远超过我们任何凡人在 100 辈子中所能期望玩的。

#### 神经网络与深度强化学习

那么，我们的神经网络在这一切中处于什么位置呢？

神经网络是一个函数估计器或近似器。在强化学习中，当状态或动作空间太大且无法完全已知时，它们已被证明非常有用。

我们使用神经网络来估计价值或策略函数。换句话说，它们可以学习如何将状态映射到价值，或者将状态-动作对映射到 Q 值。当问题规模很大时，将所有潜在的状态和价值存储、索引和更新到查找表中实际上是不可能的，而神经网络则是在来自动作或状态空间的样本上进行训练的。它学习预测这些样本相对于目标的价值水平。

为了估计相对于输入/输出的函数，它们使用系数。它们通过迭代地调整这些系数，沿着承诺减少误差的梯度，在每次传递中学习找到正确的系数。

我们可以在强化学习中使用卷积网络；当智能体的输入是视觉的，即视频屏幕时，这些网络学习识别状态。简而言之，它们完成了设计任务——图像识别。

然而，在强化学习中，卷积网络解释图像的方式与监督学习不同。在监督学习中，图像被赋予一个标签（名称与像素匹配。）

![卷积分类器](img/Image00021.jpg)

由 https://pathmind.com 提供

它做的是查看概率，并根据与图像的最佳匹配度对每个标签进行排序。给它看一张马的图片；它可能会确定它有 75%的可能性是马，55%的可能性是驴，25%的可能性是狼。

在强化学习中，如果你给卷积网络一张代表状态的图像，它会根据动作在给定状态下执行的潜力对它们进行排名。例如，它可能预测向左冲刺将返回 10 分，跳跃返回 6 分，向右冲刺则完全不得分。

![卷积智能体](img/Image00022.jpg)

由 https://pathmind.com 提供

在上图中，你可以看到策略智能体的作用。它们将状态映射到最佳可能的动作。作为一个方程式，这可以定义为：

![](img/Image00023.jpg)

如果你记得之前的内容，这与 Q 不同，Q 将状态-动作对映射到奖励。具体来说，它将该状态-动作对映射到即时奖励和未来奖励（稍后可能通过另一个动作获得）的最佳可能组合。我们可以在下面看到其定义：

![q 学习方程](img/Image00024.jpg)

一旦 Q 函数为奖励分配了值，它就会选择具有最高值的状态-动作对。

在强化学习开始时，系数可能是随机或随机初始化的。神经网络可以从环境中获取反馈，并利用它，以及预期奖励和真实奖励之间的差异，来调整系数并改进其解释状态-动作对的方式。

我们可以将这个反馈循环视为类似于监督学习中使用的误差反向传播。然而，在监督学习中，它希望网络预测的真实标签从一开始就是已知的。不同之处在于，它创建了将图像映射到其正确名称的模型。

强化学习依赖于环境，将每个新动作的响应作为一个标量数字返回。环境返回奖励，这些奖励可能是延迟的、变化的，甚至可能不受未知变量的影响。这给循环带来了一定程度的噪声，这引导我们得到一个更完整的 Q 函数表达式。这个表达式将考虑一个动作产生的即时奖励，以及可能在多个步骤之后才出现的延迟奖励。



Q 函数是递归的，与人类思维相同。当你对一个特定的状态-动作对调用该函数时，预测下一个状态的值需要一个嵌套的 Q 函数；而这个嵌套函数又依赖于下一个状态的 Q 函数，如此循环往复。

希望你理解了以上内容。如果没有，不要害怕，根据需要反复阅读。在接下来的几章中，我们将深入实践，构建自己的神经网络，首先使用 Keras 和 TensorFlow 构建一个预测员工留存率的深度学习网络。

## 第七章：让我们用 Keras 和 TensorFlow 构建一个深度学习模型

![](img/Image00002.jpg)

Keras 是最流行的 Python 神经网络 API 之一，运行在 Theano、CNTK 和 TensorFlow 之上。作为这些框架的高级抽象，它确保我们能够更轻松、更快速地进行实验。Keras 也是模块化的，这意味着它更容易实现——只需添加更多模块即可轻松扩展模型。

TensorFlow 是一个开源的机器学习库，非常适合处理涉及数组的计算。这使其成为我们即将在这里构建的深度学习模型的最佳选择之一。TensorFlow 允许你在 GPU 或 CPU 上执行代码，这在处理大型数据集时是一个极好的特性。

我们将在本章构建的是一个深度学习模型，用于预测给定员工离职的概率；大多数公司认为员工留存是最重要的因素之一。

你需要下载[这个 Kaggle 数据集](https://www.kaggle.com/liujiaqi/hr-comma-sepcsv#HR_comma_sep.csv)；其特征用于衡量员工满意度。你还将使用 Keras 中的顺序层来构建所有不同的层。

以下是你的需求：

在开始之前，你需要：

*   Anaconda 开发环境——安装后，使用以下命令设置你的环境：`conda create --name my_env python=3`

*   已安装 Jupyter Notebook——Anaconda 通常会安装它

*   具备一些机器学习和 Python 编程语言的经验

### 第一步——数据预处理

预处理数据是至关重要的一步，因为它为数据做好准备，以便深度学习模型能够接收并处理它。如果你的数据包含分类变量，它们必须被转换为数字——算法只能接受数值数据。分类变量包含由名称表示的定性数据。在这第一步中，我们将使用 Python 提供的最佳数据操作库来加载数据集。这个库是`pandas`。

在开始预处理之前，必须激活你的环境，并确保你已安装所有正确的包。最好的方法是使用`conda`安装 Keras 和 TensorFlow，因为这将确保安装所有必要的依赖项。

通过输入以下命令，进入你应该在安装 Anaconda 后创建的环境：

```
conda activate my_env
```

现在你可以使用以下命令安装 TensorFlow 和 Keras：

```
conda install tensorflow keras
```

使用以下命令打开 Jupyter Notebook：

```
jupyter notebook
```

进入 Notebook 后，选择名为`anaconda3`的文件，然后转到屏幕顶部；点击`New`，然后通过点击`Python 3`开始一个新的笔记本。

接下来，我们需要这个特定项目的模块，并且需要将数据集加载到笔记本的一个单元格中。我们需要`pandas`模块来操作数据，需要`numpy`模块将数据转换为 numpy 数组。我们还需要将所有字符串格式的列转换为数值，以便计算机能够处理它们。

在笔记本的一个单元格中输入以下内容，然后点击`Run`：

```python
import pandas as pd
import numpy as np
df = pd.read_csv("https://xxxxxxx/HR_comma_sep.csv")
```

你在这里做的是导入了`pandas`和`numpy`，然后使用`pandas`加载数据集。在我放置一串 x 的地方，插入你计算机上保存数据集的位置。

如果你使用`head()`命令，可以快速查看数据集；它将显示前五条记录。在笔记本的一个单元格中输入该命令：

```python
df.head()
```

![Alt 检查数据集的头部](img/Image00025.jpg)

由[`digitalocean.com`](https://digitalocean.com)提供

下一步是将这些分类列转换为数字。如何转换？通过将每个分类变量转换为虚拟变量，虚拟变量通常由 0 和 1 组成，分别表示分类特征的缺失或存在。为了避免“虚拟变量陷阱”，你需要删除第一个虚拟变量。

#### 注意

当至少有两个变量高度相关时，就会发生这种陷阱，导致模型性能不佳。通过删除其中一个虚拟变量，你始终拥有 N-1 个虚拟变量。你可以删除其中任何一个；只要拥有 N-1 个虚拟变量，删除哪一个并不重要。一个很好的例子是一个开关，它有开和关两种状态。创建虚拟变量时，你会得到一对列——一列代表开，一列代表关。可以删除其中任意一列；如果开关不是开，那么它一定是关，反之亦然。

因此，在下一个单元格中，输入以下代码并执行：

```python
feats = ['department','salary']
df_final = pd.get_dummies(df,columns=feats,drop_first=True)
```

第一行`feats = ['department', 'salary']`定义了我们想要为其创建虚拟变量的列对，而第二行`pd.get_dummies(df,columns=feates,drop_first=True)`生成所需的数值变量。定义的`feats`从分类值转换为数值。

好的，数据集已加载，部门和薪资列已正确转换，以便模型可以接受它们；现在，我们需要将数据集拆分为两个——一个训练数据集和一个测试数据集。

### 第二步——拆分你的数据集

拆分数据集是必需的，因为它允许我们使用部分数据集进行训练，部分用于测试模型的性能。这在深度学习模型中很常见，我们使用 Scikit-learn 来完成。

拆分必须在数据集上实施，从而确保你的模型在训练期间无法访问测试数据。这样，模型只能从训练数据集学习，然后用剩余的数据（本质上是未见过的数据）测试其性能。如果你的模型在训练时看到了测试数据，它所做的只是记住我们期望得到的结果。因此，模型的预测在未见过的数据上将不准确。

首先，我们需要导入一个新模块，即 Scikit-learn 中的`train_test_split`模块。转到笔记本中的下一个单元格并运行此代码：

```python
from sklearn.model_selection import train_test_split
```

模块导入后，我们就可以开始预测员工离职的概率；这在数据集的`left`列中完成，因此你必须确保你的模型无法接触该列。

将以下代码放入笔记本单元格，确保删除了`left`列：

```python
X = df_final.drop(['left'],axis=1).values
y = df_final['left'].values
```

因为模型期望数据以数组形式呈现，上面第二行使用`.values`属性将其转换为 numpy 数组。

现在是时候拆分数据集了。我们希望 70%的数据用于训练，剩余的 30%用于测试。你也可以使用 80/20 的拆分，只要大部分数据用于训练即可。

在下一个单元格中，输入并运行以下代码：

```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3)
```

在这一步中，我们的数据被转换为 numpy 数组，以便 Keras 可以处理它。我们还将数据拆分为两个独立的数据集，一个用于训练，一个用于测试。稍后，这些数据将被提供给模型，但在此之前，数据需要被转换。



第三步 — 数据转换

构建深度学习模型时，最佳实践建议应对数据集进行缩放；这样做是为了确保计算更高效。`StandardScaler` 用于确保数据集中的值具有单位变量和零均值。这样做意味着数据集可以呈正态分布。

使用 Scikit-learn 中的 `StandardScaler` 对特征进行缩放，以确保它们处于相同范围。这些值将具有 1 的标准差和零均值。这是最重要的步骤之一，因为你正在比较的特征都具有不同的度量单位。

要完成所有这些操作，请将以下代码放入笔记本单元格并执行：

```python
from sklearn.preprocessing import StandardScaler

sc = StandardScaler()

X_train = sc.fit_transform(X_train)

X_test = sc.transform(X_test)
```

我们首先导入了 `StandardScaler`；然后，我们调用它的一个实例，最后使用 `StandardScaler` 的 `fit_transform` 方法对训练数据集和测试数据集进行缩放。

你所有的数据集特征都已缩放，现在我们可以开始构建我们的网络了。

第四步 — 构建神经网络

要构建我们的模型，我们需要导入 Keras；默认情况下，它将在 TensorFlow 上运行。然后我们需要一个名为 `Sequential` 的 Keras 模块；这是为了初始化我们的新网络。最后，为了给我们的网络添加一些层，我们还需要名为 `Dense` 的模块。

对于深度学习模型，我们通常会指定三种类型的层。它们是：

*   输入层 – 所有数据集特征都传递到此层。输入层不会进行任何计算；它纯粹是为了将这些特征传递到隐藏层。

*   隐藏层 – 这些层位于输入层和输出层之间。它们的数量没有限制，这些层负责进行所有的计算。然后信息被传递到输出层。

*   输出层 – 模型训练完成后，你所有的结果都来自这一层。这是产生输出变量的地方。

在笔记本单元格中输入以下代码并运行，以导入你需要的三个模块：

```python
import keras

from keras.models import Sequential

from keras.layers import Dense
```

`Sequential` 模块用于初始化线性层堆栈。现在，由于我们处理的是分类问题，你需要一个 `classifier` 变量。分类问题涉及使用标记数据对未见过的数据进行预测。

要创建 `classifier` 变量，必须将以下代码添加到你的笔记本中：

```python
classifier = Sequential()
```

现在 `classifier` 已经初始化，我们可以开始向网络添加一些层了。应在你的笔记本中运行以下代码：

```python
classifier.add(Dense(9, kernel_initializer = "uniform",activation = "relu", input_dim=18))
```

`.add()` 函数用于添加层并指定必要的参数，我们有四个参数：

*   参数一 – 这表示网络中应该有多少个节点。神经网络是通过不同节点之间的连接形成的。确定需要多少节点的一个基本策略是取输入层和输出层节点数的平均值。

*   参数二 – 这是 `kernel_initializer`。当这些模型被拟合时，权重或系数会被初始化 – 不是初始化为零，而是接近零。你需要一个均匀分布初始化器来完成此操作，而处理权重初始化的就是 `kernel_initializer`。

*   参数三 – 这是一个激活函数，模型通过它进行学习。通常，有非线性和线性激活函数，在这种情况下，我们使用 `relu`。它在数据上泛化得很好，并且是一个非线性激活函数 – 我们通常不在这些问题上使用线性激活函数，因为它们是直线函数，这在这里行不通。

*   参数四 – `input_dim` 用于表示你的数据集有多少个特征。

下一步是添加输出层，这样我们才能得到一些预测：

```python
classifier.add(Dense(1, kernel_initializer = "uniform",activation = "sigmoid"))
```

在输出层中，我们有这些参数：

*   参数一 – 这表示有多少个输出节点。在这种情况下，如果员工要离开组织，你会期望有一个单一的输出。因此，只指定了一个输出节点。

*   参数二 – `kernel_initializer` 需要一个不同的激活函数，即 `sigmoid`。这将使我们能够获得员工离开的概率。如果碰巧有两个类别需要处理，`SoftMax` 激活函数会是更好的选择；这是 sigmoid 的一个变体。

网络接下来需要的是梯度下降，这是一种优化策略，有助于在训练过程中减少误差。梯度下降是调整神经网络随机分配的权重的方式；通过降低代价函数来实现这一点。这是基于我们期望的输出，衡量网络执行效率和准确性的一种方式。

梯度下降旨在达到误差最小的点。我们通过找到代价函数处于最低点的位置来实现这一点。这被称为局部最小值。梯度下降允许我们指定一个点并找到该点的斜率；我们还想知道它是正斜率还是负斜率 – 下降部分将你带入代价函数的最小值。有许多不同的优化策略类型，但最流行的一种，也是我们将要使用的，叫做 `adam`。

在笔记本的单元格中输入以下代码并运行：

```python
classifier.compile(optimizer= "adam",loss = "binary_crossentropy",metrics = ["accuracy"])
```

`compile` 函数用于应用梯度下降，该函数接受以下参数：

*   参数一 - `optimizer` – 梯度下降

*   参数二 - `loss` – 梯度下降中使用的一个函数。由于我们处理的是二元分类任务，我们将使用的损失函数是 `binary_crossentropy`。

*   参数三 – `metric` – 用于模型评估。我们希望我们的评估基于预测准确性。

现在，我们可以使用 Keras 中名为 `fit()` 的方法将数据集与 `classifier` 进行拟合。将以下代码放入笔记本单元格并执行：

```python
classifier.fit(X_train, y_train, batch_size = 10, epochs = 1)
```

我们为 `fit()` 方法提供四个参数：

*   参数一 – 包含所有特征的训练集

*   参数二 – 正在进行预测的列

*   参数三 – `batch_size`，表示每次训练通过时将有多少样本输入网络

*   参数四 – `epochs`，表示数据集通过网络的次数。epoch 数量越高，模型运行时间越长，但这能提供更好的结果。

我们的模型已经创建、编译，并已拟合到数据集。现在，我们可以使用我们的模型开始对未见过的数据进行一些预测 – 这就是我们之前在数据集分割时创建的测试集。

第五步 — 使用测试集进行预测

我们想测试我们的模型，所以我们使用之前创建的测试数据集。Keras 有一个有用的函数，叫做 `.predict()`，它帮助我们进行一些预测。将以下代码放入笔记本的单元格并执行，以开始进行一些预测。

```python
y_pred = classifier.predict(X_test)
```

`classifier` 已经在你的训练集上进行了训练，因此该代码将允许模型利用它所学到的知识对测试数据集进行预测。预测将告诉你给定员工离开的概率，使用 50% 或更高的概率表示该事件发生的可能性更高。

让我们通过将此代码添加到笔记本来设置阈值：

```python
y_pred = (y_pred > 0.5)
```



在这里，你已经使用了`.predict()`方法进行了一些预测，并设置了决定概率的阈值。现在我们想看看模型在这些预测上表现如何；我们需要一个混淆矩阵来做到这一点。

### 第六步 — 使用混淆矩阵

混淆矩阵将帮助我们确定模型做出了多少正确和错误的预测。这些通常被称为误差矩阵，是一个方阵，用于指示分类器做出了多少真正例和假正例（`tp`和`fp`）以及多少真负例和假负例（`tn`和`fn`）。

真正例表示模型对正类做出了正确的预测，而假正例表示对负类做出了正确的预测。假正例和假负例分别表示对正类和负类做出了错误的预测。

Scikit-learn 提供了我们想要使用的混淆矩阵，我们可以通过在笔记本单元格中添加以下代码来导入它：

```python
from sklearn.metrics import confusion_matrix

cm = confusion_matrix(y_test, y_pred)

cm
```

输出结果为

```
array([[3305,  106],
       [ 714,  375]])
```

你从混淆矩阵看到的输出应该表明你的模型做出了`106 + 714`次错误预测和`3305 + 375`次正确预测。你可以用这个总和来计算模型的准确率 – `(3305 + 375) / 4500`。数据集中有 4500 个观测值，由此得出的准确率是 81.7%。对于第一次尝试来说，这个比率并不差。

混淆矩阵的输出意味着你的深度学习模型做出了`3305 + 375`次正确预测和`106 + 714`次错误预测。你可以用以下公式计算准确率：`(3305 + 375) / 4500`。你的数据集中总共有 4500 个观测值。这给你带来了 81.7%的准确率。这是一个非常好的准确率，因为你的模型至少可以达到 81%的正确预测。

你的模型已经通过混淆矩阵进行了评估；接下来，我们看看如何进行单次预测。

### 第七步 — 进行一次预测

现在我们将使用特定员工的详细信息进行一次预测。这是通过预测一名员工离开组织的概率来完成的。我们将具体细节提供给`.predict()`方法，对其进行缩放并转换为 numpy 数组。

以下代码应放在一个笔记本单元格中：

```python
new_pred = classifier.predict(sc.transform(np.array([[0.26,0.7 ,3., 238., 6., 0.,0.,0.,0., 0.,0.,0.,0.,0.,1.,0., 0.,1.]])))
```

这些是一名员工的特征。正如你在第一步中看到的，这些特征包括员工满意度、上次评估、员工参与的项目数量等等。而且，正如我们在第三步中所做的那样，这些特征必须经过转换，以便模型能够接受它们。

使用下面的代码设置 50%的阈值

```python
new_pred = (new_pred > 0.5)

new_pred
```

现在我们知道，任何超过 50%的概率都表明该员工将会离开。查看输出，很明显这是一位快乐的员工，没有离开的计划：

```
array([[False]])
```

你可以设置任何你想要的阈值。例如，如果你将其设置为 60%，你需要添加以下代码：

```python
new_pred = (new_pred > 0.6)

new_pred
```

我们仍然得到该员工不会离开的指示：

```
array([[False]])
```

这一步向你展示了如何提供员工的特征来进行一次预测。接下来，我们想知道如何使我们的模型更准确。

### 第八步 — 提高模型准确率

你训练模型的次数越多，你得到的结果种类就越广泛。每次训练都会提供高方差的准确率。我们可以通过使用 K 折交叉验证来解决这个问题。通常，K 设置为 10；前九折用于训练，第十折用于测试。这个过程持续进行，直到每一折都被使用过，并且每次迭代都会提供一个准确率。整体模型准确率是所有这些准确率的平均值。

K 折交叉验证使用 Keras 中的`KerasClassifier`来实现。首先，我们导入一个名为`cross_val_score`的交叉验证函数和`KerasClassifier`。将下面的代码输入到笔记本单元格中，然后运行它：

```python
from keras.wrappers.scikit_learn import KerasClassifier

from sklearn.model_selection import cross_val_score
```

接下来，添加下面的代码；这创建了传递给`KerasClassifier`的函数：

```python
def make_classifier():

    classifier = Sequential()

    classifier.add(Dense(9, kernel_initializer = "uniform", activation = "relu", input_dim=18))

    classifier.add(Dense(1, kernel_initializer = "uniform", activation = "sigmoid"))

    classifier.compile(optimizer= "adam",loss = "binary_crossentropy",metrics = ["accuracy"])

    return classifier
```

我们创建了这个函数，它是分类器期望的一个参数。它是一个类似于我们之前使用的包装器，传递给它的参数也类似。分类器在函数中使用`Sequential()`方法初始化；然后，使用`Dense`添加输入层和输出层。最后，编译并返回分类器。

下面的代码将该函数传递给`KerasClassifier`，因此将其添加到你的笔记本单元格中：

```python
classifier = KerasClassifier(build_fn = make_classifier, batch_size=10, nb_epoch=1)
```

`KerasClassifier`将接受三个参数或参数：

*   `build_fn` – 这是神经网络设计函数，类似于我们之前使用的
*   `batch_size` – 表示每次网络迭代传递的样本数量
*   `nb_epoch` – 表示网络将运行多少个 epoch

现在必须应用交叉验证，这是通过 Scikit-learn 的`cross_val_score`完成的。将下面的代码放入你的笔记本并执行它：

```python
accuracies = cross_val_score(estimator = classifier,X = X_train,y = y_train,cv = 10,n_jobs = -1)
```

因为我们指定了十折，所以从函数中得到十个准确率。因此，`accuracies`变量被赋值给该函数，它稍后被用来计算平均准确率。传递给它的参数如下：

*   `estimator` – 这是新定义的分类器
*   `X` – 训练集的特征
*   `y` – 训练集将预测的值
*   `cv` – 表示有多少折
*   `n_jobs` – 表示要使用多少个 CPU。如果你指定`-1`，将使用所有可用的 CPU。

交叉验证已经应用；现在，我们可以计算平均准确率和方差。下面的代码放入你的笔记本并运行：

```python
mean = accuracies.mean()

mean
```

输出应为

```
0.8343617910685696
```

这表明准确率为 83%。

要计算方差，使用以下代码：

```python
variance = accuracies.var()

variance
```

输出为

```
0.0010935021002275425
```

正如你所看到的，我们的方差是 0.00109；这很低，表明我们的模型性能非常好。

我们使用了 K 折交叉验证来提高模型准确率。接下来，我们想看看如何减少过拟合。

### 第九步 — 通过添加 Dropout 正则化减少过拟合

预测性深度学习模型极其容易过拟合，这意味着模型会记住训练集的结果。因此，模型无法在未见过的数据上进行泛化。通常，当准确率显示出高方差时，就会发生过拟合，为了帮助减少这种情况，我们可以在模型中添加另一层。

在神经网络中，防止或至少减少过拟合的最佳技术是 dropout 正则化。我们使用它在网络中添加一个`Dropout`层；`rate`参数表示每次迭代将有多少神经元被停用。神经元停用往往是相当随机的，在我们的例子中，我们将 rate 指定为 0.1；这意味着我们希望在不改变网络设计的情况下停用 10%的神经元。

下一个代码将添加`Dropout`层，因此将其放入下一个笔记本单元格：

```python
from keras.layers import Dropout

classifier = Sequential()

classifier.add(Dense(9, kernel_initializer = "uniform", activation = "relu", input_dim=18))

classifier.add(Dropout(rate = 0.1))
```




`classifier.add(Dense(1, kernel_initializer = "uniform", activation = "sigmoid"))`

`classifier.compile(optimizer= "adam",loss = "binary_crossentropy",metrics = ["accuracy"])`

因此，我们的 Dropout 层现在位于输入层和输出层之间。由于我们设置了 0.1 的速率，在训练过程中将有 15 个神经元被停用；这样，分类器就不会过拟合。一旦添加了 Dropout 层和输出层，分类器就被编译了。

我们添加 Dropout 层是为了尝试减少过拟合，接下来，我们将调整参数。

### 第十步 — 调整超参数

一个用于实验参数的有用技术是网格搜索。它将尝试所有不同的参数，并返回能给出最佳结果的参数。我们将使用网格搜索来为我们的模型找到最佳参数，以尝试提高模型的准确性。为此，我们使用 Scikit-learn 中的`GridSearchCV`函数，因此使用以下代码修改名为`make_classifer`的函数；这将允许我们测试其他优化器函数：

```python
from sklearn.model_selection import GridSearchCV

def make_classifier(optimizer):

    classifier = Sequential()

    classifier.add(Dense(9, kernel_initializer = "uniform", activation = "relu", input_dim=18))

    classifier.add(Dense(1, kernel_initializer = "uniform", activation = "sigmoid"))

    classifier.compile(optimizer= optimizer,loss = "binary_crossentropy",metrics = ["accuracy"])

    return classifier
```

这里，我们导入了`GridSearchCV`，然后修改了`make_classifier`，为我们提供了一种尝试优化器函数的方法。分类器已被初始化，输入层和输出层已添加，分类器已编译并返回。

就像你在第四步中所做的那样，使用此代码定义分类器：

```python
classifier = KerasClassifier(build_fn = make_classifier)
```

使用`KerasClassifier`来定义分类器。这将寻找一个从`build_fn`参数传入的参数。`KerasClassifier`已被调用，并传递给了`make_classifier`。

现在我们想要一些参数来调整。将下面的代码放入你的 notebook 单元格并运行它：

```python
params = {

    'batch_size':[20,35],

    'epochs':[2,3],

    'optimizer':['adam','rmsprop']

}
```

我们添加了一些不同的批处理大小，指定了 epoch 的数量，以及要使用的不同优化器函数。

我们只有一个小数据集，所以 20-35 的批处理大小是合适的。如果你有一个大得多的数据集，显然批处理大小应该更大。如果你的 epoch 数量较低，你更有可能很快得到结果。如果你愿意，可以使用更大的数字进行实验；不过这取决于你的服务器速度。而两个优化器`rmsprop`和`adam`最适合这种类型的网络。

接下来，我们使用定义的参数来找到最佳参数，这是通过`GridSearchCV`完成的。在你的 notebook 中使用以下代码：

```python
grid_search = GridSearchCV(estimator=classifier,

                           param_grid=params,

                           scoring="accuracy",

                           cv=2)
```

`GridSearch`需要这些参数：

*   `estimators` – 使用的分类器

*   `param_grid` – 用于测试的参数

*   `scoring` – 使用的度量标准

*   `cv` – 用于测试的折数

接下来，我们需要将`grid_search`拟合到训练集：

```python
grid_search = grid_search.fit(X_train,y_train)
```

你应该会得到类似以下的输出，但可能需要一两分钟才能完成：

```
Epoch 1/2

5249/5249 [==============================] - 1s 228us/step - loss: 0.5958 - acc: 0.7645

Epoch 2/2

5249/5249 [==============================] - 0s 82us/step - loss: 0.3962 - acc: 0.8510

Epoch 1/2

5250/5250 [==============================] - 1s 222us/step - loss: 0.5935 - acc: 0.7596

Epoch 2/2

5250/5250 [==============================] - 0s 85us/step - loss: 0.4080 - acc: 0.8029

Epoch 1/2

5249/5249 [==============================] - 1s 214us/step - loss: 0.5929 - acc: 0.7676

Epoch 2/2

5249/5249 [==============================] - 0s 82us/step - loss: 0.4261 - acc: 0.7864
```

要找到最佳参数，请使用下面的代码，使用`best_params`属性：

```python
best_param = grid_search.best_params_

best_accuracy = grid_search.best_score_
```

下面的代码将找到最佳参数，所以将其添加到你的 notebook 中：

```python
best_param
```

输出是：

```
{'batch_size': 20, 'epochs': 2, 'optimizer': 'adam'}
```

如你所见，20 是最佳批处理大小，2 个 epoch，`adam`是最佳优化器。

你也可以使用`best_accuracy`数字找出你的模型的最佳准确率：

```python
best_accuracy
```

你应该会看到类似这样的输出：

```
0.8533193637489285
```

这里，`GridSearch`帮助我们计算出了要使用的最佳参数，我们也计算出了最佳准确率，为 85%，略高于优化前。

那么，你觉得怎么样？你已经构建了一个员工流失深度学习模型来预测员工离职的可能性，对其进行了训练、测试、改进、参数调整等等。在下一章中，我们将使用 TensorFlow 构建一个模型来识别手写数字。

## 第八章：使用 TensorFlow 构建用于手写数字识别的神经网络

![Neural Network](img/Image00002.jpg)

神经网络已经存在一段时间了，不断改进，以至于在某些任务上比人类做得更好。其中一项任务是物体识别。历史上，计算机和机器一直无法与人类视觉相媲美。然而，现在我们可以构建一个神经网络来识别各种事物，包括情感、文本、人脸和物体。

在我们最后的实践教程中，我们将构建一个能够识别手写数字的神经网络。我们将使用 TensorFlow 来完成这项工作，这是由 Google Brain 实验室专门为深度学习开发的 Python 库。我们将使用一组从 0 到 9 的手写数字；我们将构建网络，并训练它来识别数字，并在未见过的数据上做出正确的预测。

### 开始之前

为此，你需要：

*   Python 3

*   `pip` – 用于安装 Python 包

*   `venv` – 用于创建虚拟环境

### 第一步 — 配置你的项目

在你甚至考虑构建网络之前，你需要一些依赖项，以及一个用于存储文件的工作区。依赖项将存储在 Python 3 虚拟环境中，因此，首先要做的是创建一个新的项目目录，然后进入该目录：

```bash
mkdir tensorflow-demo

cd tensorflow-demo
```

接下来，要设置虚拟环境，执行以下命令：

```bash
python3 -m venv tensorflow-demo

source tensorflow-demo/bin/activate
```

最后，我们需要一些库。我们将创建一个名为`requirements.txt`的文件来使用特定的库版本。此文件将位于你的项目目录中，并指定版本和要求。要创建该文件：

```bash
touch requirements.txt
```

使用你的文本编辑器，打开文件并添加以下代码行。这些将指定我们想要的库和版本 – Image、TensorFlow、NumPy。

`requirements.txt`

```
image==1.5.20

numpy==1.14.3

tensorflow==1.4.0
```

保存它并退出编辑器，然后使用以下命令安装这三个库：

```bash
pip install -r requirements.txt
```

现在我们可以开始构建我们的网络了。

### 第二步 — 导入 MNIST 数据集

我们将使用一个流行且知名的数据集，称为 MNIST。它由图像组成，每张图像包含一个手写数字，每张图像为 28 像素乘 28 像素。

要使用此数据集，我们首先需要一个 Python 程序。我们将为这个项目中的所有内容创建一个单独的文件，因此创建一个名为`main.py`的文件：

```bash
touch main.py
```

使用你的文本编辑器，打开文件并添加以下代码行；这将导入 TensorFlow：

`main.py`

```python
import tensorflow as tf
```

现在通过向文件添加下一行代码来导入 MNIST 数据集，并将其存储在名为`mnist`的变量中：

`main.py`





...

```python
from tensorflow.examples.tutorials.mnist import input_data

mnist = input_data.read_data_sets("MNIST_data/", one_hot=True)  # y labels are oh-encoded
```

我们使用独热编码（one-hot-encoding）来读取数据。这将表示与图像相关的所有标签，即图像上的数字。独热编码使用一个二进制值向量来表示分类或数值。我们的标签表示 0 到 9 之间的数字，因此每个数字对应一个值，向量中总共有十个值。这里事情变得有点复杂；一个值被设置为二进制 1，表示向量索引处的数字，而所有其他值都被设置为二进制 0。例如，要表示数字 4，向量将是`[0, 0, 0, 0, 1, 0, 0, 0, 0, 0]`——索引 4 的值是 1，因此向量表示数字 4。

如果我们想表示图像，我们会将像素（28x28 像素）展平为一维向量，即 784 个像素。每个像素都存储为一个从 0 到 255 的独立值。这将决定像素的灰度；所有图像都是黑白的，不是彩色的。因此，黑色像素的值为 255，而白色像素的值为 0；所有不同的灰度值占据了其余的值。

`mnist`变量用于确定我们导入的数据集的大小。每个子集（共有三个）都有一个`num_examples`，它告诉我们数据集被划分为 55,000 张训练图像、5000 张验证图像和 10,000 张测试图像。

以下代码应添加到你的文件中：

`main.py`

...

```python
n_train = mnist.train.num_examples  # 55,000

n_validation = mnist.validation.num_examples  # 5000

n_test = mnist.test.num_examples  # 10,000
```

我们的数据已成功导入，因此我们需要将注意力转向网络。

### 第三步——定义神经网络的架构

神经网络架构关乎其组成元素。这包括有多少层、每层有多少个单元，以及单元之间的连接方式。

因为神经网络在某种程度上是基于人类大脑的工作方式，我们使用“单元”这个术语来表示生物学意义上的神经元。同样，神经元在人脑中传递信号，网络中的一个单元从上一个单元获取输入值。执行计算后，新值作为输出传递给另一个单元。网络通过分层这些单元形成，至少包括一个输入层和一个输出层。夹在这两层之间的任何层都称为隐藏层。

有许多不同的架构，每种架构都可能产生非常不同的结果；性能被视为架构的功能之一，其他因素还包括数据、参数和训练持续时间。

下面的代码行应添加到你的文件中。这确保了每层的单元数存储在一系列全局变量中。网络架构可以从一个地方进行更改，当本章结束时，你可以运行自己的测试，看看改变层数和单元数将如何改变模型结果。

`main.py`

...

```python
n_input = 784  # input layer (28x28 pixels)

n_hidden1 = 512  # 1st hidden layer

n_hidden2 = 256  # 2nd hidden layer

n_hidden3 = 128  # 3rd hidden layer

n_output = 10  # output layer (0-9 digits)
```

那么，浅层神经网络和深层神经网络有什么区别呢？唯一的区别在于隐藏层的数量。如果只有一个，它被称为浅层网络；如果有几个，它就是深层网络。

如果你为浅层网络提供了足够的训练数据，并且网络有足够的单元，理论上它应该能够表示与深层网络相同的功能。然而，通常情况下，使用一个小型深层神经网络来完成与具有更多隐藏单元的浅层网络相同的工作，在计算效率上更高。

浅层网络也经常与过拟合作斗争，这是使用深层网络的另一个原因。因为输入层和输出层之间隐藏着许多层，网络可以在不同的抽象层次上学习特征，确保网络能够更好地泛化到未见过的数据。

我们还需要定义神经网络中的超参数。这些参数在训练过程中不像其他参数那样更新；相反，我们在开始时设置它们的值，并在整个过程中保持不变。

以下变量和值应在你的文件中设置：

`main.py`

...

```python
learning_rate = 1e-4

n_iterations = 1000

batch_size = 128

dropout = 0.5
```

这里，`learning_rate`表示参数在每一步调整的水平。这是训练的重要组成部分。在每次网络迭代之后，权重会进行微调，以降低损失。使用较大的学习率，收敛速度更快，但当它们更新时，也可能远远超过其最佳值。

接下来，`n_iterations`表示训练步骤进行的次数。而`batch_size`表示每一步使用的训练样本数量。最后，`dropout`是一个变量，表示某些单元被随机消除的阈值。我们在最后一个隐藏层中使用它，为每个单元提供 50%的概率在每一步训练中被消除；这有助于减少过拟合的机会。

我们已经定义了网络架构，并添加了超参数。接下来，我们将开始构建一个 TensorFlow 图作为我们的网络。

### 第四步——构建 TensorFlow 图

现在我们来构建网络，对于数字识别，我们将把它设置为一个计算图；TensorFlow 将能够执行它。TensorFlow 有一个主要的核心概念，线索就在名字里。没错，就是张量（tensor），它不过是一个看起来很像列表或数组的数据结构。当它通过图时，张量被初始化和操作；随着学习过程的继续，它会被更新。

我们将从三个占位符张量开始。这些允许我们稍后向它们添加值。要定义这些，请将以下代码添加到你的文件中：

`main.py`

...

```python
X = tf.placeholder("float", [None, n_input])

Y = tf.placeholder("float", [None, n_output])

keep_prob = tf.placeholder(tf.float32)
```

在声明时，我们只需要指定一个参数，那就是提供给网络的数据的大小。`X`被赋予了`[None, 784]`的形状；`None`表示未指定的数量，因为我们将向网络提供不定数量的图像，每张图像有 784 个像素。`Y`的形状是`[None, 10]`；这将用于一定数量的标签输出，目前尚未定义，可能有 10 个类别。

最后，丢弃率由`keep_prob`张量控制。它已被初始化，但不是作为不可变变量。相反，它是一个占位符；这是因为我们希望该张量在训练时使用，丢弃率定义为 0.5，而在测试时设置为 1.0。

网络将在训练过程中更新两个参数——权重（weight）和偏置（bias）的值。每个参数都需要一个初始值，不应设置为占位符。这些值在神经元的激活函数中用作单元之间连接强度的表示。它们几乎就是所有学习发生的地方。




如果我们愿意，可以将它们初始化为零，因为在整个训练过程中它们会被优化。但值得注意的是，你初始化的值会显著影响模型的准确性。我们的值是随机的，来自截断正态权重分布。理想情况下，它们应该尽可能接近零；这样，无论是负向还是正向调整都很容易。我们还希望这些值略有不同；这样，生成的误差也会有所不同。这样做可以确保我们的模型能够学习到有用的信息。

将以下代码添加到你的文件中：

`main.py`

```python
weights = {
    'w1': tf.Variable(tf.truncated_normal([n_input, n_hidden1], stddev=0.1)),
    'w2': tf.Variable(tf.truncated_normal([n_hidden1, n_hidden2], stddev=0.1)),
    'w3': tf.Variable(tf.truncated_normal([n_hidden2, n_hidden3], stddev=0.1)),
    'out': tf.Variable(tf.truncated_normal([n_hidden3, n_output], stddev=0.1)),
}
```

我们给偏置一个常数值，只是一个很小的值，以确保在初始阶段，我们的张量能够被激活。这样，它们就会对传播过程有所贡献。我们将偏置和权重张量都存储在字典对象中，只是为了更方便地访问它们。

使用此代码定义你的偏置：

对于偏置，我们使用一个小的常数值，以确保张量在初始阶段被激活，从而对传播过程有所贡献。权重和偏置张量存储在字典对象中，以便于访问。将此代码添加到你的文件中以定义偏置：

`main.py`

```python
biases = {
    'b1': tf.Variable(tf.constant(0.1, shape=[n_hidden1])),
    'b2': tf.Variable(tf.constant(0.1, shape=[n_hidden2])),
    'b3': tf.Variable(tf.constant(0.1, shape=[n_hidden3])),
    'out': tf.Variable(tf.constant(0.1, shape=[n_output]))
}
```

现在我们可以设置网络层了。这需要我们定义用于张量操作的运算。将以下代码添加到你的文件中：

`main.py`

```python
layer_1 = tf.add(tf.matmul(X, weights['w1']), biases['b1'])
layer_2 = tf.add(tf.matmul(layer_1, weights['w2']), biases['b2'])
layer_3 = tf.add(tf.matmul(layer_2, weights['w3']), biases['b3'])
layer_drop = tf.nn.dropout(layer_3, keep_prob)
output_layer = tf.matmul(layer_3, weights['out']) + biases['out']
```

所有隐藏层都对前一层的输出和当前层的权重执行矩阵乘法。然后将偏置加到这些值上。当我们到达最后一个隐藏层时，会应用一个 dropout 操作，使用`keep_prob`的值 0.5。

现在我们来到最后一步。我们需要为优化定义一个损失函数，也许在这种情况下最常见的是交叉熵损失函数，也称为对数损失。这将量化预测值和标签之间的差异，即两个概率分布之间的差异。绝对最好的分类是交叉熵为 0，损失被完全最小化。

我们还需要最小化损失函数，这是通过优化算法完成的。最常见的方法是梯度下降优化，通常用于寻找函数的（局部）最小值。它通过迭代地沿着梯度下降或负方向逐步移动来实现这一点。TensorFlow 中已经有不少这样的算法，但我们将使用 Adam 优化器。

Adam 优化器使用动量来扩展梯度下降，通过计算梯度的（指数）加权平均值来加速过程，然后在进行调整时应用它。

将此代码添加到你的文件中：

`main.py`

```python
cross_entropy = tf.reduce_mean(
    tf.nn.softmax_cross_entropy_with_logits(
        labels=Y, logits=output_layer
        ))
train_step = tf.train.AdamOptimizer(1e-4).minimize(cross_entropy)
```

网络已经定义好了，我们使用 TensorFlow 构建了它。接下来，我们希望通过给它一些数据来训练这个图，然后测试它是否学到了任何东西。

### 第五步 —— 训练和测试

训练我们的网络需要将训练数据集输入到图中，并优化损失函数。在每次训练图像批次的迭代中，网络会更新参数，减少损失以获得更准确的预测。

测试网络需要将测试数据通过我们新训练的图，跟踪做出了多少正确的预测，以便计算最终的准确性。

在开始训练之前，我们需要定义我们想要用来评估准确性的方法。这样做将能够在整个训练过程中的小批量图像上打印准确性。这将让我们跟踪从第一次到最后一次迭代的损失减少和准确性提高。我们还可以看到是否运行了足够的迭代次数，以给我们最一致、最优的准确性结果。

以下是实现此功能的代码：

`main.py`

```python
correct_pred = tf.equal(tf.argmax(output_layer, 1), tf.argmax(Y, 1))
accuracy = tf.reduce_mean(tf.cast(correct_pred, tf.float32))
```

这里，`correct_pred`使用`arg_max`函数来比较正确预测的图像。它通过观察预测值（`output_layer`）和标签（`Y`），使用`=`函数将结果作为布尔列表返回。然后，将列表转换为浮点数，我们通过计算平均值得到准确性分数。

现在可以初始化一个会话来运行这个图。在这里，我们将训练样本输入到我们的网络中，等待训练完成，然后将测试样本通过（希望已经）训练好的图。

以下代码为你完成此操作：

`main.py`

```python
init = tf.global_variables_initializer()
sess = tf.Session()
sess.run(init)
```

训练深度学习网络的主要功能是损失函数优化。我们希望最小化预测值和真实图像标签之间的差异。这个过程有四个步骤，在定义的一系列迭代中重复进行。这些步骤是：

1.  值通过网络进行前向传播。
2.  计算损失
3.  值通过网络进行反向传播
4.  更新参数

在训练过程的每一步，都会对参数进行微小的调整，以减少下一步的损失。随着网络的学习，损失应该会明显减少，最终，我们将能够停止训练并开始在测试数据上测试模型。

应将以下代码添加到你的文件中：

`main.py`

```python
### 在小批量上训练
for i in range(n_iterations):
    batch_x, batch_y = mnist.train.next_batch(batch_size)
    sess.run(train_step, feed_dict={
        X: batch_x, Y: batch_y, keep_prob: dropout
        })
    # 打印损失和准确性（每个小批量）
    if i % 100 == 0:
        minibatch_loss, minibatch_accuracy = sess.run(
            [cross_entropy, accuracy],
            feed_dict={X: batch_x, Y: batch_y, keep_prob: 1.0}
            )
        print(
            "Iteration",
            str(i),
            "\t| Loss =",
            str(minibatch_loss),
            "\t| Accuracy =",
            str(minibatch_accuracy)
            )
```

小批量被输入到网络中，在每一步的 100 次迭代后，会打印每个小批量的损失和准确性。我们不期望在这个阶段看到损失的减少和准确性的提高，因为这些值是针对每个批次的，而不是整个模型。使用小批量是因为它比用每张单独的图像输入网络更快。我们希望训练过程尽可能快，让网络在更新参数之前看到尽可能多的样本。

训练完成后，可以使用测试数据运行会话。我们对`keep_prob`使用 1.0 的 dropout 率，因为这确保了每个测试单元都是活跃的。

以下是代码：

`main.py`

```python
### 测试模型
sess.run(accuracy, feed_dict={X: mnist.test.images, Y: mnist.test.labels, keep_prob: 1.0})
```



test_accuracy = sess.run(accuracy, feed_dict={X: mnist.test.images, Y: mnist.test.labels, keep_prob: 1.0})

print("\nAccuracy on test set:", test_accuracy)

现在我们可以运行程序，看看神经网络在识别图像中手写数字方面的准确率如何。保存你的 `main.py` 文件，然后在终端中运行以下命令来执行脚本：

```
python main.py
```

你应该会看到类似下面的输出，尽管结果可能略有不同：

```
Iteration 0     | Loss = 3.67079    | Accuracy = 0.140625
Iteration 100   | Loss = 0.492122   | Accuracy = 0.84375
Iteration 200   | Loss = 0.421595   | Accuracy = 0.882812
Iteration 300   | Loss = 0.307726   | Accuracy = 0.921875
Iteration 400   | Loss = 0.392948   | Accuracy = 0.882812
Iteration 500   | Loss = 0.371461   | Accuracy = 0.90625
Iteration 600   | Loss = 0.378425   | Accuracy = 0.882812
Iteration 700   | Loss = 0.338605   | Accuracy = 0.914062
Iteration 800   | Loss = 0.379697   | Accuracy = 0.875
Iteration 900   | Loss = 0.444303   | Accuracy = 0.90625
Accuracy on test set: 0.9206
```

我们的模型准确率是 92%。如果我们想提高这个准确率，或者想了解更多关于超参数调整如何影响模型，我们可以改变学习率、批处理大小、dropout 阈值以及迭代次数。我们还可以改变隐藏层的单元数量，以观察其对模型准确率的影响。

那么，让我们通过使用一张自己的图片来看看模型是否真的有效。你有两个选择——使用 `curl` 下载一张测试图片（见下面的命令），或者使用图形编辑器创建一张自己的手写数字图片。如果你选择后者，图片必须是 28x28 像素。如果你想下载图片，请使用 `curl`：

```
curl -O https://raw.githubusercontent.com/do-community/tensorflow-digit-recognition/master/test_img.png
```

打开你的编辑器并打开 `main.py`。在文件顶部添加以下代码，以便导入处理图片所需的库：

`main.py`

```
import numpy as np
from PIL import Image
...
```

转到文件末尾，添加以下代码以导入你的测试图片：

`main.py`

```
...
img = np.invert(Image.open("test_img.png").convert('L')).ravel()
```

`Image` 库有一个 `open` 函数，它将你的图片加载为一个 4 维数组。该数组包含 Alpha 透明度和三个颜色通道（RGB）。这与我们之前使用 TensorFlow 读取数据集时的表示方式不同，因此需要做一些额外的工作。

`convert` 函数被赋予了一个 `L` 参数；我们使用这个函数将表示简化为单个灰度通道。然后将其存储为 numpy 数组，并使用 `np.invert` 进行反转。我们这样做是因为我们当前的矩阵使用 0 表示黑色，1 表示白色。我们需要它反过来。最后，通过调用 `ravel` 将数组展平。

现在我们的数据结构正确了，让我们运行一个会话并输入单张图片来测试模型。下面的代码测试图片并打印出结果标签：

`main.py`

```
...
prediction = sess.run(tf.argmax(output_layer, 1), feed_dict={X: [img]})
print ("Prediction for test image:", np.squeeze(prediction))
```

我们对预测结果调用了 `np.squeeze`，以便从数组中返回一个整数，例如，从 `[2]` 变为 `2`。输出显示模型将该图像预测为 2。

尝试一下这个网络，用书写潦草的数字、那些与其他数字非常相似的数字来测试它，看看你的模型表现如何，或者表现不佳。

做得好！如果你实际操作了，你就构建了一个神经网络，并在 MNIST 数据集上训练它来分类图像。它达到了 92%的准确率，所以你在自己的图像上测试了它。现在你知道如何做了，可以在自己的数据上尝试，或者从互联网上查找并下载其他流行的数据集。

在我们的最后一章中，我们将探讨如何尽可能保持你的深度学习模型无 bug。

## 第九章：如何保持你的深度学习模型无 bug

![](img/Image00002.jpg)

传统上，在软件工程中，如果你的程序出现 bug，它会崩溃。是的，用户觉得这非常烦人，但开发者却欢迎它。为什么？这样他们就可以更深入地查看错误，看看哪里出了问题。

在深度学习中，我们偶尔确实会看到错误，但在大多数情况下，程序只会崩溃，而且没有任何明确的原因。我们可以进行手动调试，但大多数时候，当深度学习模型崩溃时，是因为糟糕的输出预测。更糟糕的是，当我们的模型表现不佳时，我们通常看不到问题所在，不知道它为什么失败，甚至不知道模型何时失败。

大多数深度学习从业者最头疼的问题之一是他们花在调试和调整模型上的时间——信不信由你，大约占他们 80%到 90%的时间。剩下的 10%到 20%的时间用于推导方程、实现功能和构建模型。

事实上，从业者中一个普遍的看法是，他们花 80-90%的时间调试和调整模型，只有 10-20%的时间用于推导数学方程和实现功能。

假设你有一篇研究论文，你想复现一个结果。然而，你的结果差得多，你可能想知道为什么你的模型表现比你想复现的论文差这么多。

这里可能有几个因素在起作用：

*   **实现错误** – 深度学习模型中的许多错误是不可见的
*   **超参数选择** – 这些也可能导致性能下降，因为深度学习模型对它们很敏感。即使是权重初始化和学习率的微小变化也会产生巨大差异。
*   **数据/模型匹配** – 如果你使用例如 ImageNet 数据预训练模型，然后尝试用自动驾驶汽车的图像来拟合它，你可能会遇到问题，因为后者不容易学习。
*   **数据集构建** – 甚至可能归结于你的数据集是如何构建的。如果你没有使用足够的样本，或者你的标签有噪声、类别不平衡，甚至使用不同的分布将数据集划分为训练集和测试集，都会对模型的性能产生负面影响。

那么，如何防止你的模型达到这个阶段呢？我们将探讨五个步骤，帮助你尽可能保持模型无 bug。

### 第一步——保持简单

尤其是在开始时。如果你的工作流程太复杂，排查问题会困难得多。

从简单开始需要你考虑几件事。首先，你需要知道如何选择一个好但简单的架构。这些架构易于实现，并且至少能让你在解决任务时少引入一些 bug。

选择正确的架构是深度学习中最困难但也是最重要的部分之一，至少对初学者来说是这样。论文不断发表，所有论文都声称在某些问题上达到了最先进水平。这些往往会变得非常复杂。

如果你想从模型中获得最佳性能，选择正确的架构是一个挑战。但是，当你开始一个新问题时，遵循一些简单的规则来选择正确的架构是非常简单的：

*   如果你使用图像数据，首先使用类似于 `LeNet` 的架构。随着你的代码库成熟，考虑使用类似于 `ResNet` 的架构。
*   如果你使用序列数据，使用具有单个隐藏层的 `LSTM`、经典或时间卷积，或者层和卷积的组合。一旦你的问题成熟，那么你可以考虑使用基于注意力或类似于 `WaveNet` 的模型。




如果你的问题属于其他类型，可以从使用单隐藏层的全连接神经网络开始。随着问题的复杂化，你可以转向更高级的网络结构。

现实情况是，大多数时候，你的输入数据将是上述多种模态的组合。那么，我们如何处理多种输入模态？如何将它们输入网络？你可以尝试以下三个步骤：

1.  第一步是将各个模态映射到一个更低维度的特征空间。例如，你可以将图像通过卷积神经网络处理，将文本通过 LSTM 处理。

2.  接下来，需要将网络输出展平。这样，模型的每个输入都对应一个向量。然后将这些输入向量拼接起来。

3.  最后，将拼接后的输入通过一个或多个全连接层传递到输出层。

选择正确的、简单的架构只是第一步；你还需要在开始时设置正确的超参数默认值。以下是一些建议：

*   `Adam`优化器 – `3e-4`是学习率的“神奇”值

*   `ReLU`激活函数 – 最适合卷积和全连接模型，或者如果你使用`LSTM`模型，则使用`Tanh`激活函数

*   `HE`初始化 – 如果你使用`ReLU`激活函数；或者，如果你使用`Tanh`函数，则使用`Glorot`初始化

接下来，输入数据必须进行归一化。这意味着需要减去均值并除以方差。对于图像，例如，可以通过除以`255`将值缩放到`[0, 1]`或`[-0.5, 0.5]`。

最后，尝试简化实际问题。如果你正在处理一个具有海量数据和类别的复杂问题，请考虑：

*   仅使用一个小的训练集，比如`10,000`个样本

*   固定输入大小、对象数量、类别等

*   创建一个更简单的合成训练集，就像研究实验室里做的那样

这样做，你就可以相当有信心你的模型能够解决问题，并且你的迭代速度会快得多。

### 第二步 – 实现你的模型并调试它

深度学习模型中存在五个非常常见的错误，在我们着手实现模型之前，先来看看这些错误：

*   网络张量形状不正确 – 这是最常见的错误之一，而且可能悄无声息地失败。很多时候，这是由于框架中自动微分系统的静默广播造成的。张量在网络中改变形状，进而导致很多问题。

*   输入预处理不正确 – 你可能忘记了归一化输入，或者可能过度归一化，对输入施加了过多的预处理，并且过度增强了数据。

*   损失函数的输入错误 – 例如，你可能将`SoftMax`输出用于一个期望接收 logits 的损失函数。

*   你没有正确设置网络的训练模式 – 例如，你可能切换了训练和评估模式，或者你正在控制批次的归一化依赖项。

*   数值不稳定 – 如果你得到`NaN`或`inf`的输出。这通常是因为代码中使用了指数、除法或对数运算。

使用以下建议来实现你的模型：

*   从使用轻量级实现开始。模型的第一个版本应该包含尽可能少的新代码行。通常，坚持使用`200`行或更少的代码，不包括`PyTorch`/`TensorFlow`代码或已测试的基础设施组件。

*   尽可能利用现成的组件，如`Keras`。`Keras`开箱即用效果很好，但如果你需要使用`TensorFlow`，请确保使用其内置函数。不要尝试自己进行数学运算，以避免常见的数值不稳定问题。

*   将复杂的管道留到以后处理。虽然在处理大型机器学习系统时这些很重要，但在开始时你并不需要它们。数据管道是深度学习错误的常见来源，因此只需使用一个可以轻松加载到内存中的数据集。

实现一个尽可能无错误的深度学习模型的第一步是让模型运行起来。有些事情会阻碍这一点：

*   形状不匹配/类型转换问题 – 通过使用调试器逐步执行模型的创建和推理来解决这个问题，一次一步。注意不正确的形状，并确保张量具有正确的数据类型。

*   内存不足问题 – 这不容易调试。尝试逐个缩减使用大量内存的操作。例如，如果你的代码包含大矩阵，减小它们的维度，或者将批次大小减半。

*   任何其他问题 – 使用谷歌搜索，查看 Stack Overflow，以及任何其他可以帮助你的资源。

让我们看看如何在调试器中逐步执行你的模型，并讨论在深度学习模型代码中使用调试器。

*   如果你使用`PyTorch`，使用`ipbd`，它会将你的函数导出到`IPython`调试器，顺便说一句，它是交互式的。

*   如果你使用`TensorFlow`，会稍微困难一些。`TensorFlow`会将图的创建过程与操作执行分开，你可以尝试以下三个选项：

    *   逐步执行创建（图）过程，并查看每个张量层

    *   进入循环（训练）并评估这些层

    *   使用`tfdb`，即`TensorFlow`调试器，它会自动为你处理前两个选项。

一旦你的模型运行起来，你需要尝试在一个批次的数据上过拟合。这个启发式方法可以发现惊人数量的错误，你在这里寻找的是让训练误差尽可能接近`0`。

当你尝试在一个批次上过拟合但失败时，可能发生以下几种情况：

*   误差上升 – 这通常是由于梯度或损失函数中某处符号错误造成的。

*   误差爆炸 – 通常，这是由于数值问题，但高学习率也可能导致这种情况。

*   误差振荡 – 尝试降低学习率，并检查数据是否存在错误的数据增强或标签打乱。

*   误差停滞 – 尝试提高学习率并移除正则化。然后检查数据管道和损失函数，确保一切正确。

即使你能够让模型在一个批次上过拟合，错误仍然可能由一些原因引起。因此，这里最好的做法是将你自己的结果与另一个已知的结果进行比较。但比较哪一个？哪些最有用？

*   你会发现最有用的结果是在使用与你类似的数据集进行评估的官方实现中。将模型对齐，逐行逐步执行，确保你的模型输出相同。你是在寻找确保你的模型性能达到预期水平。

*   如果没有在类似数据集上评估的官方实现，你可以尝试一个使用基准数据集进行评估的实现。在这种情况下，你必须逐行检查代码，以确保输出相同。

*   如果你找不到这两种实现中的任何一种，可以使用非官方实现。然而，虽然你可以逐步检查代码，但你不应该抱有如此高的期望；大多数这类实现已经包含错误。

*   最后，你可以尝试将你的结果与一篇没有代码的论文进行比较。这将确保你的模型性能达到预期。使用基准数据集比较你的模型结果，以确保你的模型在简单设置下能够正常工作，并与类似模型在类似数据集上的结果进行比较 – 这将帮助你理解你应该预期的性能。

*   简单基线是最被低估的结果来源之一，可以是线性回归、输出平均值等。这些可以帮助你确保你的模型确实学到了一些东西。

### 第三步 – 评估模型性能




第三步要求你评估模型的表现。然后你可以利用结果来改进模型。为此，你需要了解一个称为**偏差-方差分解**的概念：

![Image for post](img/Image00026.jpg)

图片由 [`fullstackdeeplearning`](https://fullstackdeeplearning) 提供

*   左侧图中的蓝线表示人类水平的表现，绿线是训练误差曲线。红线是验证误差曲线，通常高于训练曲线，而紫线是测试误差曲线，通常高于验证误差曲线。

*   右侧图展示了将测试误差分解为各个独立组成部分的偏差-方差分解。这些组成部分是：

    *   不可约误差——源于基线表现。

    *   可避免偏差——即欠拟合。训练误差与不可约误差之间的差距用于衡量此项。

    *   方差——即过拟合。训练误差与验证误差之间的差距衡量此项。

    *   验证集过拟合——由验证误差与测试误差之间的差距衡量，表明模型在验证集上的过拟合程度。

当然，这假设训练、验证和测试数据集都来自同一来源。如果它们不是呢？你可能在为自动驾驶汽车训练一个目标检测模型，但使用的是白天拍摄的训练图像和夜间拍摄的测试图像。

此时你应该做的是设置两个验证集，一个来自训练数据分布，另一个来自测试数据分布。请看下图。在左侧图中，我们有训练误差和测试误差，但也有两个验证集误差。它们分别对应训练数据集和测试数据集。

现在，偏差-方差分解的公式中增加了一个项，用于衡量分布偏移；即训练验证误差与测试验证误差之间的差异。

![Image for post](img/Image00027.jpg)

图片由 [`fullstackdeeplearning`](https://fullstackdeeplearning) 提供

总结一下，评估模型表现有一个非常简单的策略：

`测试误差 = 不可约误差 + 偏差 + 方差 + 分布偏移 + 验证集过拟合`

### 第四步——改进模型和数据

在改进模型时，你需要确定优先处理的事项。首先要解决的是欠拟合，即减少模型的偏差。你可以采取以下几种方法：

*   通常最简单的方法是扩大神经网络规模，可以通过添加额外层或增加每层的单元数来实现。

*   你可以尝试减少正则化。

*   进行错误分析。

*   尝试使用更先进的神经网络架构。

*   调整超参数。

*   添加更多特征。

接下来处理过拟合，即减少模型的方差。同样，你可以尝试以下方法：

*   最简单的方法是添加更多训练数据。

*   如果无法实现，尝试添加归一化——选择层归一化或批归一化。

*   尝试数据增强。

*   增加正则化——权重衰减、L2 正则化、dropout 等。

*   进行错误分析。

*   尝试使用更先进的神经网络架构。

*   调整超参数。

你也可以尝试移除一些特征、减小模型规模或使用早停法。

当训练误差和训练验证误差达到你认为应有的水平时，你可以关注数据中的分布偏移。你可以尝试以下方法：

*   手动检查模型在测试验证集上犯的错误。寻找可泛化的错误；为模型提供更多训练数据来解决这个问题。

*   与上述类似，但合成训练数据而非收集更多数据。

*   你也可以尝试应用一些领域适应技术，处理训练分布和测试分布。这些技术通常面向研究而非生产就绪。你可以在源分布上训练它们，并将其泛化到不同的目标分布，使用有限数量的标记数据或仅使用未标记数据。当测试分布的标记数据有限，或你拥有完全访问权限但数据有些相似时，可以考虑使用此方法。有两种领域适应方法可供选择：

    *   监督式——目标域有有限数据可用。包括向训练集添加更多目标数据并微调已训练的模型。

    *   无监督式——目标域有大量未标记数据可用。包括 CycleGAN、领域混淆和相关性对齐。

最后，如果适用，你可以重新平衡数据集。在训练过程中，你应该定期检查保留测试集的误差。如果模型在测试验证集上的表现优于测试集，则验证集已过拟合。这通常发生在验证集较小或进行了大量超参数调整的情况下。在这种情况下，只需重新收集所有验证数据。你可以通过重新调整测试集和验证集的划分比例来实现。

### 第五步——调整超参数

深度学习网络包含大量超参数，这在标准机器学习模型中并不常见。超参数是你手动设置的训练变量，其值预先确定，并在开始训练模型之前设置。很难确定哪些超参数需要优化；有些比其他更敏感，且取决于模型。以下是这些超参数对默认值的敏感度：

| 超参数 | 近似敏感度 |
| :--- | :--- |
| 学习率 | 高 |
| 学习率调度 | 高 |
| 优化器选择 | 低 |
| 优化器的其他参数，如 beta 1、Adam 等 | 低 |
| 批大小 | 低 |
| 权重初始化 | 中 |
| 损失函数 | 高 |
| 模型深度 | 中 |
| 层大小 | 高 |
| 层参数，如卷积核大小 | 中 |
| 正则化权重 | 中 |
| 非线性 | 低 |

## 结论

![](img/Image00002.jpg)

感谢你花时间阅读《Python 深度学习：简单有效的 Python 深度学习技巧与方法》。我相信你会发现它很有用。

深度学习是一个多样化的学科，我们不可能在本书中涵盖所有内容。然而，我试图涵盖基础知识，让你对深度学习是什么以及如何使用它有一个良好的基础。我还为你提供了一个完整的深度学习模型，从头到尾构建，作为整合所有内容的方式。

深度学习是前进的方向；它是未来，如果你不想落后，这是一个你认真需要考虑学习的学科。而且，如果你已经涉足机器学习，那么这是你合乎逻辑的下一步。

如果这激发了你的兴趣，那么有许多在线课程可以进一步深化你的深度学习知识。

无论你从这里走向何方，我祝愿你在旅程中好运，未来一切成功。

## 资源

![](img/Image00002.jpg)

*   [`www.dataquest.io/`](https://www.dataquest.io/)
*   [`pythonprogramming.net/`](https://pythonprogramming.net/)
*   [`searchenterpriseai.techtarget.com/`](https://searchenterpriseai.techtarget.com/)
*   [`machinelearningmastery.com/`](https://machinelearningmastery.com/)
*   [`towardsdatascience.com/`](https://towardsdatascience.com/)
*   [`pathmind.com/`](https://pathmind.com/)
*   [`www.analyticsvidhya.com/`](https://www.analyticsvidhya.com/)




[`becominghuman.ai/`](https://becominghuman.ai/)

[`www.explainthatstuff.com/`](https://www.explainthatstuff.com/)

[`www.digitalocean.com/`](https://www.digitalocean.com/)

## 使用 Python 进行深度学习

### 使用 Python 学习深度学习的高级指南

#### 本杰明·史密斯

## 引言

本书包含使用 Python 创建深度学习模型的经过验证的步骤和策略。我为本书配备了真实的 Python 代码，您可以将其用作实践指南。这是一本分步指南，将从 Python 基础知识开始，引导您使用 Keras 和卷积神经网络构建深度学习模型。

本书最棒的部分是我还包含了代码的结果，因此您在编辑器中练习时可以将它们与您的结果进行匹配。我建议您在阅读本书时，在笔记本上或打开 Python 编辑器，以便更好地掌握概念。深度学习是编程的未来。人工智能将统治世界，您一定不能在这场竞赛中落后。一旦全球所有大型行业都将深度学习用于其日常需求，我们周围的世界将会改变。如果您掌握了深度学习的知识，您一定会喜欢这种变化。

## 第一章：Python 基础

本章将引导您了解在创建 Python 程序并使用它们构建深度学习模型时可以使用的不同类型的数据。我将解释如何将数据加载到变量中，并在不同的程序中使用相同的变量。首先，您应该在操作系统上安装 Python。如果您使用的是 Windows 操作系统，请访问[www.python.org](http://www.python.org)，从目录中下载 Python 3.8，然后运行文件以安装 Python。

安装到系统后，您应该打开 Python IDLE 并编写以下内容。

```python
>>> print("Humans have stored seeds of all trees, vegetables and fruit species in a vault in Antarctica to survive the apocalypse.")

Humans have stored seeds of all trees, vegetables, and fruit species in a vault in Antarctica to survive the apocalypse.

>>>
```

这个简短的 Python 程序会打印您在括号内包含的任何内容。

### 变量

我现在将使用一个变量来存储我将在程序中使用的信息。为了实现这个目的，我必须向程序添加一行新代码并对其进行修改。

```python
>>> msg = "Humans have stored seeds of all trees, vegetables, and fruit species in a vault in Antarctica to survive the apocalypse."

>>> print(msg)

Humans have stored seeds of all trees, vegetables, and fruit species in a vault in Antarctica to survive the apocalypse.

>>>
```

输出是相同的，但代码稍微复杂一些。我现在在代码中添加了一个名为`msg`的变量。每个变量都保存一个特定的值。在这种情况下，该值是一段地理信息。

```python
msg = "Humans have stored seeds of all trees, vegetables, and fruit species in a vault in Antarctica to survive the apocalypse."

print(msg)

msg = "However, it will be of no use when humans are dead."

print(msg)

============ RESTART: C:/Users/saifia computers/Desktop/variables.py ===========

Humans have stored seeds of all trees, vegetables, and fruit species in a vault in Antarctica to survive the apocalypse.

However, it will be of no use when humans are dead.

>>>
```

如果您在 Python 编辑器中写错了名称，您将在解释器中看到一个错误。

```python
msg = "Humans have stored seeds of all trees, vegetables, and fruit species in a vault in Antarctica to survive the apocalypse."

print(mg)

= RESTART: C:/Users/saifia computers/Desktop/variables.py

Traceback (most recent call last):

  File "C:/Users/saifia computers/Desktop/variables.py", line 2, in <module>

    print(mg)

NameError: name 'mg' is not defined

>>>
```

每当程序中出现错误时，Python 解释器都会帮助您找出问题所在。当程序无法成功运行时，解释器会提供适当的回溯。回溯是解释器在执行代码时遇到麻烦的记录。您可以看到回溯错误清楚地定义了错误的来源。由于大多数程序收集某种数据然后对其进行有用的操作，因此它有助于对各种类型的数据进行分类。第一个要讨论的数据类型是字符串。

#### 字符串

乍一看它们相当简单；然而，它们在程序中能做的事情却很神奇。引号（单引号或双引号）内的任何内容都被视为 Python 字符串。这次我将用单引号将字符串括起来。我还将通过一个示例解释为什么有必要使用双引号而不是单引号。

```python
msg = "Humans have stored seeds of all trees, vegetables, and fruit species in a vault in Antarctica to survive the apocalypse."

print(msg)

msg = 'Humans have stored seeds of all trees, vegetables, and fruit species in a vault in Antarctica to survive the apocalypse.'

print(msg)

msg = "Humans have stored trees' seeds in a vault in Antarctica to survive the apocalypse."

print(msg)

= RESTART: C:/Users/saifia computers/Desktop/variables.py

Humans have stored seeds of all trees, vegetables, and fruit species in a vault in Antarctica to survive the apocalypse.

Humans have stored seeds of all trees, vegetables, and fruit species in a vault in Antarctica to survive the apocalypse.

Humans have stored trees' seeds in a vault in Antarctica to survive the apocalypse.

>>>
```

我在最后一个代码中使用了撇号，这在双引号内是不可能的。如果您使用单引号，您将收到无效的语法错误。

```python
>>> msg = 'Humans have stored trees' seeds in a vault in Antarctica to survive the apocalypse.'

SyntaxError: invalid syntax

>>>
```

#### 更改大小写

字符串可以帮助您完成的最简单的任务之一是更改字符串中单词的大小写。

```python
myname = "charles dickens"

print(myname.title())

= RESTART: C:/Users/saifia computers/Desktop/variables.py

Charles Dickens

>>>
```

您可以看到，当我写它时，名字是小写的。我在`print`语句中使用了`title()`方法来转换大小写。您可以对 Python 字符串的大小写进行更多实验。您可以将其转换为大写或小写。请参见以下示例。

```python
myname = "chaRles dickENs"

print(myname.title())

print(myname.lower())

print(myname.upper())

= RESTART: C:/Users/saifia computers/Desktop/variables.py

Charles Dickens

charles dickens

CHARLES DICKENS

>>>
```

虽然您可以使用所有方法，但小写方法最适合存储数据。它只是使数据更安全。大写的数据通常不被信任；因此，您可能需要提示用户以小写形式将数据填入数据库。

您可以借助一个方法将两个或多个字符串组合成一个。您可能需要将一个人的名字、中间名和姓氏存储在不同的变量中。一旦将它们存储在独立的变量中，您就可以使用字符串连接方法将它们组合起来。

```python
f_name = "charles"

m_name = "john huffam"

l_name = "dickens"

c_name = f_name + " " + m_name + " " + l_name

print(c_name)

print(c_name.title())

= RESTART: C:/Users/saifia computers/Desktop/variables.py

charles john huffam dickens

Charles John Huffam Dickens

>>>
```

`+`运算符用于连接字符串。您还可以在用户输入姓名后使用消息向用户显示。

```python
f_name = "charles"

m_name = "john huffam"

l_name = "dickens"

c_name = f_name + " " + m_name + " " + l_name

print("Good Morning, " + c_name.title() + "! We hope you enjoy the trip to the Moon with us.")

= RESTART: C:/Users/saifia computers/Desktop/variables.py
```




早上好，查尔斯·约翰·胡法姆·狄更斯！我们希望您能享受与我们一同前往月球的旅程。

让我们来改个名字。

```python
f_name = "Romerro"
m_name = "Jenner"
l_name = "Oliviarro"
c_name = f_name + " " + m_name + " " + l_name
print("Good Morning, " + c_name.title() + "! We hope you enjoy the trip to the Moon with us.")
```

```
= RESTART: C:/Users/saifia computers/Desktop/variables.py
Good Morning, Romerro Jenner Oliviarro! We hope you enjoy the trip to the Moon with us.
```

### 数字

数字在编程世界中常用于记录分数、创建不同的程序和游戏，以及在可视化中存储不同网络应用和数据的信息。你可以在 Python 中对整数进行除法、加法、乘法和减法运算。

```python
>>> 8 + 5
13
>>> 245 - 45
200
>>> 34 * 4
136
>>> 500 * 100
50000
>>> 500 / 100
5.0
```

Python 中还有其他可用的数学运算。

```python
>>> 45 ** 3
91125
>>> 10 ** 6
1000000
```

Python 支持运算顺序，因此你可以在单个运算中使用多个操作。你可以使用括号来修改运算顺序，以便 Python 按照你需要的精确顺序来计算表达式。

```python
>>> 45 + 5 * 4
65
>>> (34 + 24) * 7
406
>>> (65 - 45) / 5
4.0
```

### 字符串中的类型错误

在消息中使用变量的值。假设你想祝某人生日快乐。你可能会写出这样的代码：

```python
age1 = 23
msg1 = "I wish you a happy " + age1 + "rd birthday!"
print(msg1)
```

```
== RESTART: C:/Users/saifia computers/Desktop/variables.py ==
Traceback (most recent call last):
  File "C:/Users/saifia computers/Desktop/variables.py", line 2, in <module>
    msg1 = "I wish you a happy " + age1 + "rd birthday!"
TypeError: can only concatenate str (not "int") to str
```

这是一个类型错误，因此 Python 无法识别你正在使用的信息类型。当你必须在字符串中使用整数时，你应该指定你需要 Python 将该整数作为字符串来处理。你可以通过将变量包装在`str()`函数中来实现这一点。这告诉 Python 将非字符串值表示为字符串。

```python
age1 = 23
msg1 = "I wish you a happy " + str(age1) + "rd birthday!"
print(msg1)
```

```
== RESTART: C:/Users/saifia computers/Desktop/variables.py ==
I wish you a happy 23rd birthday!
```

### Python 列表

本节将带你了解 Python 列表以及如何处理列表中的所有元素。Python 列表允许你将所有信息存储在一个地方，无论你只有几个项目还是数百万个。列表是项目世界中的强大功能。它们对所有新程序员来说都易于访问。此外，它们将编程世界中的重要概念联系在一起。

列表是按特定顺序排列的项目集合。你可以创建一个包含字母、数字和名称的列表。你可以用任何你需要或想要的东西来填充列表。你可以把任何东西放进列表。列表中的项目不需要有特定的关联。由于列表包含多个元素，最好用复数形式来命名列表。在下面的例子中，我将创建、填充并命名一个列表。

```python
flowers = ['roses', 'jasmine', 'lavender', 'sunflower', 'black rose']
print(flowers)
```

```
== RESTART: C:/Users/saifia computers/Desktop/variables.py ==
['roses', 'jasmine', 'lavender', 'sunflower', 'black rose']
```

#### 访问列表中的元素

列表被视为有序集合，你可以从中访问你选择的任何元素。方法很简单。你只需要提及你想要访问的项目的索引号。

```python
flowers = ['roses', 'jasmine', 'lavender', 'sunflower', 'black rose']
print(flowers[0].title())
print(flowers[3].lower())
print(flowers[4].upper())
```

```
== RESTART: C:/Users/saifia computers/Desktop/variables.py ==
Roses
sunflower
BLACK ROSE
```

Python 字符串支持负索引。

```python
flowers = ['roses', 'jasmine', 'lavender', 'sunflower', 'black rose']
print(flowers[-1].title())
print(flowers[-3].lower())
print(flowers[-4].upper())
```

```
== RESTART: C:/Users/saifia computers/Desktop/variables.py ==
Black Rose
lavender
JASMINE
```

这种语法很有用，因为有时你需要从末尾访问项目，但你知道列表的长度。你可以使用列表中的单个值。在下一个例子中，你可以使用连接方法基于列表中的值创建一条消息。

```python
flowers = ['roses', 'jasmine', 'lavender', 'sunflower', 'black rose']
msg1 = "I will buy " + flowers[0].title() + " for the students of my school."
print(msg1)
```

```
== RESTART: C:/Users/saifia computers/Desktop/variables.py ==
I will buy Roses for the students of my school.
```

我们可以在不同的句子中使用同一列表中的更多项目。

```python
flowers = ['roses', 'jasmine', 'lavender', 'sunflower', 'black rose']
msg1 = "I will buy " + flowers[0].title() + " for the students of my school."
msg2 = "I will buy " + flowers[1].title() + " for the students of my school."
msg3 = "I will buy " + flowers[2].title() + " for the students of my school."
msg4 = "I will buy " + flowers[3].title() + " for the students of my school."
msg5 = "I will buy " + flowers[4].title() + " for the students of my school."
print(msg1)
print(msg2)
print(msg3)
print(msg4)
print(msg5)
```

```
== RESTART: C:/Users/saifia computers/Desktop/variables.py ==
I will buy Roses for the students of my school.
I will buy Jasmine for the students of my school.
I will buy Lavender for the students of my school.
I will buy Sunflower for the students of my school.
I will buy Black Rose for the students of my school.
```

#### 修改元素

你创建的大多数列表将是动态的，这意味着你将构建一个列表。之后，你将从列表中添加和删除元素。创建一个游戏，其中有一个卖花的玩家。当玩家购买更多物品或出售一些物品时，你可以添加新的花朵。你可以在整个程序中增加或减少列表的长度。现在我将更改列表中的唯一项目。

```python
flowers = ['roses', 'jasmine', 'lavender', 'sunflower', 'black rose']
print(flowers)
flowers[0] = 'tulip'
print(flowers)
```

```
== RESTART: C:/Users/saifia computers/Desktop/variables.py ==
['roses', 'jasmine', 'lavender', 'sunflower', 'black rose']
['tulip', 'jasmine', 'lavender', 'sunflower', 'black rose']
```

你可以出于多种原因向列表添加元素。当你补充库存或扩展列表以使游戏多样化时，你可以向游戏中添加更多元素。向列表添加元素最简单的方法是向列表追加一个项目。我将使用同一个列表来实现这个目的。

```python
flowers = ['roses', 'jasmine', 'lavender', 'sunflower', 'black rose']
print(flowers)
flowers.append('tulip')
print(flowers)
flowers.append('orchids')
print(flowers)
flowers.append('carnations')
print(flowers)
flowers.append('irises')
print(flowers)
```

```
== RESTART: C:/Users/saifia computers/Desktop/variables.py ==
['roses', 'jasmine', 'lavender', 'sunflower', 'black rose']
['roses', 'jasmine', 'lavender', 'sunflower', 'black rose', 'tulip']
['roses', 'jasmine', 'lavender', 'sunflower', 'black rose', 'tulip', 'orchids']
['roses', 'jasmine', 'lavender', 'sunflower', 'black rose', 'tulip', 'orchids', 'carnations']
['roses', 'jasmine', 'lavender', 'sunflower', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
```

`append`方法是动态构建列表最简单的方法。你可以从一个空列表开始，然后用你选择的元素填充它。我将使用`append()`语句来完成这项工作。下面的例子包含了使用`append()`语句填充列表的过程。

```python
flowers = []
print(flowers)
flowers.append('roses')
print(flowers)
flowers.append('jasmine')
print(flowers)
flowers.append('sunflower')
print(flowers)
flowers.append('lavender')
print(flowers)
flowers.append('black rose')
print(flowers)
flowers.append('tulip')
print(flowers)
```




### `insert()` 方法

还有另一种方法可以在你选择的位置向列表中添加元素。这个方法被称为 `insert()` 方法。你可以指定要添加元素的索引以及该项的值。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
print(flowers)

flowers.insert(4, 'roses')
print(flowers)

flowers.insert(2, 'red roses')
print(flowers)

flowers.insert(0, 'white roses')
print(flowers)
```

```
['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
['jasmine', 'sunflower', 'lavender', 'black rose', 'roses', 'tulip', 'orchids', 'carnations', 'irises']
['jasmine', 'sunflower', 'red roses', 'lavender', 'black rose', 'roses', 'tulip', 'orchids', 'carnations', 'irises']
['white roses', 'jasmine', 'sunflower', 'red roses', 'lavender', 'black rose', 'roses', 'tulip', 'orchids', 'carnations', 'irises']
```

### 移除元素

更常见的情况是，你需要移除一个或多个项目来调整列表的走向。在创建游戏时，你可能需要玩家出售花朵。当卖家卖出某种特定的花时，它应该从列表中移除，以保持游戏流程的完整性。同样，每当卖家卖光某种花的全部库存时，它也应该从列表中移除。

另一种情况是，卖家购进了一批花，但因某种原因将其退还给批发商。列表应该足够动态，以便在玩家需要时随时添加和移除项目。

从列表中移除项目的第一种技术是使用 `del` 语句。为了方便起见，我将使用与上面相同的列表。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
print(flowers)

del flowers[4]
print(flowers)

del flowers[2]
print(flowers)

del flowers[0]
print(flowers)
```

```
['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
['jasmine', 'sunflower', 'lavender', 'black rose', 'orchids', 'carnations', 'irises']
['jasmine', 'sunflower', 'black rose', 'orchids', 'carnations', 'irises']
['sunflower', 'black rose', 'orchids', 'carnations', 'irises']
```

还有另一种从列表中移除元素的方法，即 `pop()` 方法。`pop()` 方法是 `del` 语句的替代方案。然而，`pop()` 方法提供了一些额外的功能。如果你即将进入复杂的编程，你可能会发现它们很有用。`pop()` 方法不是从程序中删除项目，而是从列表中弹出一个项目并将其放在一个单独的地方。玩家可以查看被弹出的项目。例如，玩家将看到有多少项目已经售罄。因此，这将使游戏更具交互性。

`pop()` 方法将允许你从列表中移除项目，但仍然允许玩家处理它们并将其用于进一步的编程。术语 "pop" 源于将列表视为一叠项目。它弹出位于栈顶的项目。在这个例子中，栈顶实际上是列表的末尾。我将使用花朵列表来应用 `pop()` 方法。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
print(flowers)

popped_flower = flowers.pop()
print(flowers)
print(popped_flower)

popped_flower = flowers.pop()
print(flowers)
print(popped_flower)

popped_flower = flowers.pop()
print(flowers)
print(popped_flower)
```

```
['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations']
irises
['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids']
carnations
['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip']
orchids
```

我们可以按以下方式使用弹出的项目。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
print(flowers)

popped_flower = flowers.pop()
print("The last item that ran out of stock was " + popped_flower.title() + ".")

popped_flower = flowers.pop()
print("The last item that ran out of stock was " + popped_flower.title() + ".")

popped_flower = flowers.pop()
print("The last item that ran out of stock was " + popped_flower.title() + ".")

popped_flower = flowers.pop()
print("The last item that ran out of stock was " + popped_flower.title() + ".")
```

```
['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
The last item that ran out of stock was Irises.
The last item that ran out of stock was Carnations.
The last item that ran out of stock was Orchids.
The last item that ran out of stock was Tulip.
```

如果你认为你无法控制 pop 方法，因为它只从列表中移除最后一个项目，那你就错了。你可以指定 pop 方法的位置，它将只弹出你想要的项目。这让你拥有更大的控制权。我将使用我想要弹出的项目的索引号。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
print(flowers)

popped_flower = flowers.pop(0)
print("The last item that ran out of stock was " + popped_flower.title() + ".")

popped_flower = flowers.pop(2)
print("The last item that ran out of stock was " + popped_flower.title() + ".")

popped_flower = flowers.pop(4)
print("The last item that ran out of stock was " + popped_flower.title() + ".")

popped_flower = flowers.pop(3)
print("The last item that ran out of stock was " + popped_flower.title() + ".")

popped_flower = flowers.pop(6)
print("The last item that ran out of stock was " + popped_flower.title() + ".")
```

```
['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
The last item that ran out of stock was Jasmine.
The last item that ran out of stock was Black Rose.
The last item that ran out of stock was Carnations.
The last item that ran out of stock was Orchids.
Traceback (most recent call last):
  File "C:\Users\saifia computers\Desktop\variables.py", line 16, in <module>
    popped_flower = flowers.pop(6)
IndexError: pop index out of range
```

你可以看到，当索引超出范围时，Python 返回了一个索引错误。所以，要小心索引号，因为每个弹出的项目都会影响索引号。索引号为 6 的项目在移除几个项目后，其索引号可能会变得小得多。





移除列表项最简单、最安全的方法之一是使用项的值。这能将出错的可能性降至零。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

print(flowers)

flowers.remove('sunflower')

print(flowers)

flowers.remove('jasmine')

print(flowers)

flowers.remove('lavender')

print(flowers)
```

```
>>> ================================ RESTART ================================

>>>

['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

['jasmine', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

['lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

['black rose', 'tulip', 'orchids', 'carnations', 'irises']

>>>
```

就像 `pop` 方法一样，你可以使用 `remove` 方法来处理已被移除的值。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

print(flowers)

sold_out = 'jasmine'

flowers.remove(sold_out)

print(flowers)

print("\nThe " + sold_out.title() + " flower was sold out right after the shop opened.")

sold_out = 'black rose'

flowers.remove(sold_out)

print(flowers)

print("\nThe " + sold_out.title() + " flower was sold out right after the shop opened.")
```

```
>>> ================================ RESTART ================================

>>>

['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

['sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

The Jasmine flower was sold out right after the shop opened.

['sunflower', 'lavender', 'tulip', 'orchids', 'carnations', 'irises']

The Black Rose flower was sold out right after the shop opened.

>>>
```

#### 列表组织

正式程序中的列表顺序往往是不可预测的，因为你无法控制它们的顺序。用户大多是随意填写数据；这就是为什么列表创建后最大的挑战是将其整理成完美的顺序。虽然有时你可能无法做到这一点，但你会经常感到需要将信息排序。更多时候，你会努力保留原始顺序，而有时你必须在获得列表后立即更改它。如果你选择第二种方式，你会发现有几种方法可以组织列表。

### sort() 方法

`sort()` 方法是用于对列表排序并使其达到完美顺序的最常用方法之一。以我一直在使用的花卉列表为例。我们可以对列表进行排序，将所有元素按字母顺序排列。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

print(flowers)

flowers.sort()

print(flowers)
```

```
>>> ================================ RESTART ================================

>>>

['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

['black rose', 'carnations', 'irises', 'jasmine', 'lavender', 'orchids', 'sunflower', 'tulip']

>>>
```

你可以通过向 `sort()` 方法传递 `reverse=True` 参数来按字母逆序对列表进行排序。以下示例将按字母逆序对花卉列表进行排序。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

print(flowers)

flowers.sort(reverse=True)

print(flowers)
```

```
>>> ================================ RESTART ================================

>>>

['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

['tulip', 'sunflower', 'orchids', 'lavender', 'jasmine', 'irises', 'carnations', 'black rose']

>>>
```

虽然 `sort()` 方法会永久固定列表的顺序，但 `sorted()` 函数只会临时执行此操作，以便你在编程的后续阶段需要时可以获取原始顺序。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

print("This is the original order of the list.")

print(flowers)

print("\nThis is the sorted order of the list.")

print(sorted(flowers))

print("\nThis is the original order of the list once again.")

print(flowers)
```

```
>>> ================================ RESTART ================================

>>>

This is the original order of the list.

['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

This is the sorted order of the list.

['black rose', 'carnations', 'irises', 'jasmine', 'lavender', 'orchids', 'sunflower', 'tulip']

This is the original order of the list once again.

['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

>>>
```

如果你使用 `reverse()` 方法，可以反转列表的原始顺序。请参见以下示例。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

print(flowers)

flowers.reverse()

print(flowers)
```

```
>>> ================================ RESTART ================================

>>>

['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

['irises', 'carnations', 'orchids', 'tulip', 'black rose', 'lavender', 'sunflower', 'jasmine']

>>>
```

你必须牢记的一个注意事项是，`reverse` 方法会永久转换列表。你无法在后续阶段更改它。

#### 遍历列表

通常你需要遍历列表中的不同条目。对列表中的每个项目执行相同的任务。当卖家售罄不同类型的花卉时，玩家可以选择显示一条消息或告知买家。对于每个售罄的项目，消息应该是相同的。在这种情况下，你可以从循环中获得相当大的好处。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

print(flowers)

for flower in flowers:

    print(flower)
```

```
>>> ================================ RESTART ================================

>>>

['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

jasmine

sunflower

lavender

black rose

tulip

orchids

carnations

irises

>>>
```

在下面的示例中，我将展示一个拼写错误如何毁掉你的代码。我将在最后一个 `print` 语句中写 `flowers` 而不是 `flower`，看看会发生什么。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

print(flowers)

for flower in flowers:

    print(flowers)
```

```
>>> ================================ RESTART ================================

>>>

['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

>>>
```

我们看到的不是单个项目，而是完整的列表。让我们继续看看如何在实际程序中使用循环，以及它们能带来多大的好处。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

for flower in flowers:

    print(flower.title() + " has been sold out just a while ago.")
```

```
>>> ================================ RESTART ================================

>>>
```




### 复制列表

这是 Python 列表最令人惊叹的特性之一。你可以创建列表的完美副本，将其保存为备份或在编程中使用。

你可以使用现有列表来创建一个包含相同项目的新列表。通过创建一个包含原始列表所有项目的切片来实现。我们可以通过清空索引数字的方括号来做到这一点。这将指示 Python 创建一个从第一个项目开始到最后一个项目结束的切片。这样你就能获得列表的完美副本。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
c_flowers = flowers[:]

print("These are the flowers I bought in the morning: ")
print(flowers)
print("\nThese are the flowers I bought in the afternoon after they were sold out: ")
print(c_flowers)
```

```
These are the flowers I bought in the morning:
['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

These are the flowers I bought in the afternoon after they were sold out:
['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
```

你可以随意使用复制的列表，并通过添加元素来修改它。这将证明你拥有原始列表的真实副本，并且可以随意将其用于另一个程序或子程序。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
c_flowers = flowers[:]

flowers.append('white roses')
c_flowers.append('red roses')

print("These are the flowers I bought in the morning: ")
print(flowers)
print("\nThese are the flowers I bought in the afternoon after they were sold out: ")
print(c_flowers)
```

```
These are the flowers I bought in the morning:
['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises', 'white roses']

These are the flowers I bought in the afternoon after they were sold out:
['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises', 'red roses']
```

你可以看到，现在复制的列表与原始列表不同，因为它接受了一个新项目。让我们看看如果你忘记方括号会发生什么。如果你去掉方括号，你将不会得到两个独立的列表。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
c_flowers = flowers

flowers.append('white roses')
c_flowers.append('red roses')

print("These are the flowers I bought in the morning: ")
print(flowers)
print("\nThese are the flowers I bought in the afternoon after they were sold out: ")
print(c_flowers)
```

```
These are the flowers I bought in the morning:
['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises', 'white roses', 'red roses']
```



这些是下午售罄后我买的花：

`['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises', 'white roses', 'red roses']`

## Python 字典

在本节中，我将带你了解 Python 字典的使用。Python 字典允许你将相关的信息片段连接起来。你将学习如何访问存储在字典中的信息。你还将学习如何修改这些信息。字典可以存储无限量的信息。我将解释如何遍历字典中的一组数据。

这是一个简单字典的示例。

```python
flowers = {'flowertype' : 'rose', 'number' : 1}

print(flowers['flowertype'])

print(flowers['number'])
```

```
= RESTART: C:\Users\saifia computers\Desktop\bike.py

rose

1
```

该字典存储了花的类型和数量。当我访问它们时，它会分别打印出来。字典在 Python 中以键值对的形式存在。每个键都与一个值相关联。你可以使用键来访问与该键关联的值。值可以是数字、字符串、列表或另一个字典。

```python
flowers = {'flowertype' : 'rose', 'number' : 1}

new_num = flowers['number']

print("The lower baskets in the shop have dropped to " + str(new_num) + " baskets.")
```

```
= RESTART: C:\Users\saifia computers\Desktop\bike.py

The flower baskets in the shop have dropped to 1 basket.
```

现在我将向字典中添加更多的键值对，以扩展程序。

```python
flowers = {'flowertype' : 'rose', 'number' : 1}

print(flowers)

flowers['flowertype1'] = 'jasmine'

flowers['number1'] = 5

print(flowers)

flowers['flowertype2'] = 'white rose'

flowers['number2'] = 8

print(flowers)

flowers['flowertype3'] = 'black rose'

flowers['number3'] = 3

print(flowers)

flowers['flowertype4'] = 'tulip'

flowers['number4'] = 6

print(flowers)

flowers['flowertype5'] = 'lily'

flowers['number5'] = 2

print(flowers)

flowers['flowertype6'] = 'daisy'

flowers['number6'] = 5

print(flowers)

flowers['flowertype7'] = 'orchid'

flowers['number7'] = 9

print(flowers)

flowers['flowertype8'] = 'gardenias'

flowers['number8'] = 10

print(flowers)
```

```
= RESTART: C:\Users\saifia computers\Desktop\bike.py

{'flowertype': 'rose', 'number': 1}

{'flowertype': 'rose', 'number': 1, 'flowertype1': 'jasmine', 'number1': 5}

{'flowertype': 'rose', 'number': 1, 'flowertype1': 'jasmine', 'number1': 5, 'flowertype2': 'white rose', 'number2': 8}

{'flowertype': 'rose', 'number': 1, 'flowertype1': 'jasmine', 'number1': 5, 'flowertype2': 'white rose', 'number2': 8, 'flowertype3': 'black rose', 'number3': 3}

{'flowertype': 'rose', 'number': 1, 'flowertype1': 'jasmine', 'number1': 5, 'flowertype2': 'white rose', 'number2': 8, 'flowertype3': 'black rose', 'number3': 3, 'flowertype4': 'tulip', 'number4': 6}

{'flowertype': 'rose', 'number': 1, 'flowertype1': 'jasmine', 'number1': 5, 'flowertype2': 'white rose', 'number2': 8, 'flowertype3': 'black rose', 'number3': 3, 'flowertype4': 'tulip', 'number4': 6, 'flowertype5': 'lily', 'number5': 2}

{'flowertype': 'rose', 'number': 1, 'flowertype1': 'jasmine', 'number1': 5, 'flowertype2': 'white rose', 'number2': 8, 'flowertype3': 'black rose', 'number3': 3, 'flowertype4': 'tulip', 'number4': 6, 'flowertype5': 'lily', 'number5': 2, 'flowertype6': 'daisy', 'number6': 5}

{'flowertype': 'rose', 'number': 1, 'flowertype1': 'jasmine', 'number1': 5, 'flowertype2': 'white rose', 'number2': 8, 'flowertype3': 'black rose', 'number3': 3, 'flowertype4': 'tulip', 'number4': 6, 'flowertype5': 'lily', 'number5': 2, 'flowertype6': 'daisy', 'number6': 5, 'flowertype7': 'orchid', 'number7': 9}

{'flowertype': 'rose', 'number': 1, 'flowertype1': 'jasmine', 'number1': 5, 'flowertype2': 'white rose', 'number2': 8, 'flowertype3': 'black rose', 'number3': 3, 'flowertype4': 'tulip', 'number4': 6, 'flowertype5': 'lily', 'number5': 2, 'flowertype6': 'daisy', 'number6': 5, 'flowertype7': 'orchid', 'number7': 9, 'flowertype8': 'gardenias', 'number8': 10}
```

### 删除键值对

当你不再需要字典中存储的特定信息时，可以使用 `del` 语句来删除该键值对。`del` 语句需要字典的名称和要删除的键值对的键。

```python
flowers = {'flowertype': 'rose', 'number': 1, 'flowertype1': 'jasmine', 'number1': 5, 'flowertype2': 'white rose', 'number2': 8, 'flowertype3': 'black rose', 'number3': 3, 'flowertype4': 'tulip', 'number4': 6, 'flowertype5': 'lily', 'number5': 2, 'flowertype6': 'daisy', 'number6': 5, 'flowertype7': 'orchid', 'number7': 9, 'flowertype8': 'gardenias', 'number8': 10}

print(flowers)

del flowers['flowertype']

print(flowers)

del flowers['flowertype1']

print(flowers)

del flowers['flowertype2']

print(flowers)

del flowers['flowertype3']

print(flowers)

del flowers['flowertype4']

print(flowers)

del flowers['flowertype5']

print(flowers)

del flowers['flowertype6']

print(flowers)

del flowers['flowertype7']

print(flowers)

del flowers['flowertype8']

print(flowers)
```

```
= RESTART: C:\Users\saifia computers\Desktop\bike.py

{'flowertype': 'rose', 'number': 1, 'flowertype1': 'jasmine', 'number1': 5, 'flowertype2': 'white rose', 'number2': 8, 'flowertype3': 'black rose', 'number3': 3, 'flowertype4': 'tulip', 'number4': 6, 'flowertype5': 'lily', 'number5': 2, 'flowertype6': 'daisy', 'number6': 5, 'flowertype7': 'orchid', 'number7': 9, 'flowertype8': 'gardenias', 'number8': 10}

{'number': 1, 'flowertype1': 'jasmine', 'number1': 5, 'flowertype2': 'white rose', 'number2': 8, 'flowertype3': 'black rose', 'number3': 3, 'flowertype4': 'tulip', 'number4': 6, 'flowertype5': 'lily', 'number5': 2, 'flowertype6': 'daisy', 'number6': 5, 'flowertype7': 'orchid', 'number7': 9, 'flowertype8': 'gardenias', 'number8': 10}

{'number': 1, 'number1': 5, 'flowertype2': 'white rose', 'number2': 8, 'flowertype3': 'black rose', 'number3': 3, 'flowertype4': 'tulip', 'number4': 6, 'flowertype5': 'lily', 'number5': 2, 'flowertype6': 'daisy', 'number6': 5, 'flowertype7': 'orchid', 'number7': 9, 'flowertype8': 'gardenias', 'number8': 10}

{'number': 1, 'number1': 5, 'number2': 8, 'flowertype3': 'black rose', 'number3': 3, 'flowertype4': 'tulip', 'number4': 6, 'flowertype5': 'lily', 'number5': 2, 'flowertype6': 'daisy', 'number6': 5, 'flowertype7': 'orchid', 'number7': 9, 'flowertype8': 'gardenias', 'number8': 10}

{'number': 1, 'number1': 5, 'number2': 8, 'number3': 3, 'flowertype4': 'tulip', 'number4': 6, 'flowertype5': 'lily', 'number5': 2, 'flowertype6': 'daisy', 'number6': 5, 'flowertype7': 'orchid', 'number7': 9, 'flowertype8': 'gardenias', 'number8': 10}

{'number': 1, 'number1': 5, 'number2': 8, 'number3': 3, 'number4': 6, 'flowertype5': 'lily', 'number5': 2, 'flowertype6': 'daisy', 'number6': 5, 'flowertype7': 'orchid', 'number7': 9, 'flowertype8': 'gardenias', 'number8': 10}

{'number': 1, 'number1': 5, 'number2': 8, 'number3': 3, 'number4': 6, 'number5': 2, 'flowertype6': 'daisy', 'number6': 5, 'flowertype7': 'orchid', 'number7': 9, 'flowertype8': 'gardenias', 'number8': 10}

{'number': 1, 'number1': 5, 'number2': 8, 'number3': 3, 'number4': 6, 'number5': 2, 'number6': 5, 'flowertype7': 'orchid', 'number7': 9, 'flowertype8': 'gardenias', 'number8': 10}

{'number': 1, 'number1': 5, 'number2': 8, 'number3': 3, 'number4': 6, 'number5': 2, 'number6': 5, 'number7': 9, 'flowertype8': 'gardenias', 'number8': 10}

{'number': 1, 'number1': 5, 'number2': 8, 'number3': 3, 'number4': 6, 'number5': 2, 'number6': 5, 'number7': 9, 'number8': 10}
```

### 遍历字典

你可以将 `for` 循环与字典结合使用，以整洁地显示字典的所有键和值。请参见以下示例。




## 第二章

### 更多的 Python 知识

![](img/Image00002.jpg)

列表之所以好用，是因为你可以随意修改它们。当你处理用户列表、角色列表或网站列表时，修改列表的能力非常重要。然而，如果你处理的是敏感信息，并且不希望任何人更改它，你可以使用元组，它能抵抗任何修改尝试。Python 元组允许你做同样的事情。Python 将无法更改的值称为不可变的。不可变的列表被称为元组。

元组看起来和列表一样。唯一的区别是它用圆括号来包含元素。一旦定义了它，你就可以使用索引号来访问其中的元素。

```python
flowers = ('jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises')
print(flowers)
```

```
>>> ================================ RESTART ================================

>>>
('jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises')
>>>
```

你可以像使用列表一样，使用索引号从元组中访问元素。我将使用相同的元组示例，并通过索引号访问元素。

```python
flowers = ('jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises')
print(flowers[0])
print(flowers[1])
print(flowers[2])
print(flowers[3])
```

```
>>> ================================ RESTART ================================

>>>
jasmine
sunflower
lavender
black rose
>>>
```

然而，与列表不同，你不能更改元组的值。当你尝试这样做时，你会收到一个错误。

```python
flowers = ('jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises')
flowers[0] = 'red roses'
```

```
>>> ================================ RESTART ================================

>>>
Traceback (most recent call last):
  File "C:\Users\saifia computers\Desktop\variables.py", line 2, in <module>
    flowers[0] = 'red roses'
TypeError: 'tuple' object does not support item assignment
>>>
```

### 循环

你可以像遍历列表一样遍历元组。代码是相同的。

```python
flowers = ('jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises')
for flower in flowers:
    print(flower)
```

```
>>> ================================ RESTART ================================

>>>
jasmine
sunflower
lavender
black rose
tulip
orchids
carnations
irises
>>>
```

你不能更改元组，但你可以修改保存元组的变量的整个值。在这个例子中，变量名为`flowers`。我将在下面的例子中修改变量的所有值。

```python
flowers = ('jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises')
print("The original values of the variable:")
for flower in flowers:
    print(flower)

flowers = ('red roses', 'white roses', 'tulip', 'orchids', 'carnations', 'irises')
print("The modified values of the variable:")
for flower in flowers:
    print(flower)
```

```
>>> ================================ RESTART ================================

>>>
The original values of the variable:
jasmine
sunflower
lavender
black rose
tulip
orchids
carnations
irises

The modified values of the variable:
red roses
white roses
tulip
orchids
carnations
irises
>>>
```

### If 语句

本节将带你了解条件语句，它允许你测试不同的条件。你将学习编写 if 语句，并学习如何创建一些复杂的程序。

你可以使用 if 语句来正确应对特殊情况。我将使用相同的花卉列表来解释如何在编写程序时使用 if 语句。

```python
flowers = ('jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises')
for flower in flowers:
    if flower == 'black rose':
        print(flower.title())
    else:
        print(flower.lower())
```

```
>>> ================================ RESTART ================================

>>>
jasmine
sunflower
lavender
Black Rose
tulip
orchids
carnations
irises
>>>
```

你可以检查一个值是否在列表中。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
'lavender' in flowers
```

现在我将编写一个简单的 if 语句，其中包含游戏中购买花卉的条件。卖家会问买家一些问题来卖给他们花。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
a_flowers = 16
if a_flowers >= 15:
    print("I can sell you some flowers.")
```

```
>>> ================================ RESTART ================================

>>>
I can sell you some flowers.
>>>
```

### If-Else 语句

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
a_flowers = 16
if a_flowers >= 15:
    print("I can sell you some flowers.")
else:
    print("Sorry, you are too young to buy flowers for a girl.")
    print("Grow up a bit and come back later.")
```

```
>>> ================================ RESTART ================================

>>>
I can sell you some flowers.
>>>
```

现在我将更改代码行，看看 else 语句是如何工作的。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
a_flowers = 14
if a_flowers >= 15:
    print("I can sell you some flowers.")
else:
    print("Sorry, you are too young to buy flowers for a girl.")
    print("Grow up a bit and come back later.")
```

```python
flowers = {'flowertype': 'rose',  'flowertype1': 'jasmine',  'flowertype2': 'white rose',  'flowertype3': 'black rose',  'flowertype4': 'tulip',  'flowertype5': 'lily',  'flowertype6': 'daisy', 'flowertype7': 'orchid',  'flowertype8': 'gardenias'}
flowers1 = {'number': 1, 'number1': 5, 'number2': 8, 'number3': 3, 'number4': 6, 'number5': 2, 'number6': 5, 'number7': 9, 'number8': 10}
print(flowers)
print(flowers1)
for key, value in flowers.items():
    print("\nMy shop has the following flower in abundance: " + value + ".")
for key, value in flowers1.items():
    print("The number of baskets for all the above mentioned flowers are: " + str(value) + " respectively.")
```

```
= RESTART: C:\Users\saifia computers\Desktop\bike.py

{'flowertype': 'rose', 'flowertype1': 'jasmine', 'flowertype2': 'white rose', 'flowertype3': 'black rose', 'flowertype4': 'tulip', 'flowertype5': 'lily', 'flowertype6': 'daisy', 'flowertype7': 'orchid', 'flowertype8': 'gardenias'}
{'number': 1, 'number1': 5, 'number2': 8, 'number3': 3, 'number4': 6, 'number5': 2, 'number6': 5, 'number7': 9, 'number8': 10}
My shop has the following flower in abundance: rose.
My shop has the following flower in abundance: jasmine.
My shop has the following flower in abundance: white rose.
My shop has the following flower in abundance: black rose.
My shop has the following flower in abundance: tulip.
My shop has the following flower in abundance: lily.
My shop has the following flower in abundance: daisy.
My shop has the following flower in abundance: orchid.
My shop has the following flower in abundance: gardenias.
The number of baskets for all the above-mentioned flowers are: 1 respectively.
The number of baskets for all the above mentioned flowers are: 5 respectively.
The number of baskets for all the above mentioned flowers are: 8 respectively.
The number of baskets for all the above mentioned flowers are: 3 respectively.
The number of baskets for all the above mentioned flowers are: 6 respectively.
The number of baskets for all the above mentioned flowers are: 2 respectively.
The number of baskets for all the above mentioned flowers are: 5 respectively.
The number of baskets for all the above mentioned flowers are: 9 respectively.
The number of baskets for all the above mentioned flowers are: 10 respectively.
>>>
```





>>> ================================ 重新启动 ================================

>>>

抱歉，你还太小，不能给女孩买花。

长大一点，以后再来吧。

>>>

### If-Elif-Else 链

在编程中，这些链非常强大。借助这些链，你可以创建复杂的程序。Python 会测试链中的每个条件，并继续测试下一个，执行通过测试的条件。以下代码块将解释如何构建这样的链以及如何使用它。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

if 'jasmine' in flowers:
    print("I am selling jasmine.")

if 'sunflower' in flowers:
    print("I am selling sunflower.")

if 'red roses' in flowers:
    print("I am selling red roses.")

if 'lavender' in flowers:
    print("I am selling lavender.")

print("\nI have sold out the flowers that the buyer demanded.")
```

>>> ================================ 重新启动 ================================

>>>

I am selling jasmine.

I am selling sunflower.

I am selling lavender.

I have sold out the flowers that the buyer demanded.

>>>

上述代码使用 `if-elif-else` 链效果会更好。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

if 'jasmine' in flowers:
    print("I am selling jasmine.")
elif 'sunflower' in flowers:
    print("I am selling sunflower.")
elif 'red roses' in flowers:
    print("I am selling red roses.")
elif 'lavender' in flowers:
    print("I am selling lavender.")

print("\nI have sold out the flowers that the buyer demanded.")
```

>>> ================================ 重新启动 ================================

>>>

I am selling jasmine.

I have sold out the flowers that the buyer demanded.

>>>

#### If 语句和列表

我将使用花卉列表来了解如何将 `if` 语句应用于它并获得所需的结果。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

for flower in flowers:
    print(" I am selling " + flower + ".")

print("\nI have sold out the flowers that the buyer demanded.")
```

>>> ================================ 重新启动 ================================

>>>

I am selling jasmine.

I am selling sunflower.

I am selling lavender.

I am selling black rose.

I am selling tulip.

I am selling orchids.

I am selling carnations.

I am selling irises.

I have sold out the flowers that the buyer demanded.

>>>

如果卖花人某种花卖完了怎么办？我们需要修改代码，添加一个允许更改的条件。

```python
flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']

for flower in flowers:
    if flower == 'black rose':
        print("Sorry, I am out of stock for black rose right now.")
    else:
        print(" I am selling " + flower + ".")

print("\nI have sold out the flowers that the buyer demanded.")
```

>>> ================================ 重新启动 ================================

>>>

I am selling jasmine.

I am selling sunflower.

I am selling lavender.

Sorry, I am out of stock for black rose right now.

I am selling tulip.

I am selling orchids.

I am selling carnations.

I am selling irises.

I have sold out the flowers that the buyer demanded.

>>>

Python 会检查每个条件，当检测到 `black rose` 时，它会向买家返回该消息。之后，它会继续执行其余条件。Python 在测试 `if` 语句时也可以处理多个列表。以下代码块包含多个语句，Python 将使用这些语句来测试 `if` 语句。

```python
flowers1 = ['jasmine', 'sunflower', 'lavender', 'rose', 'tulip', 'orchids', 'carnations', 'irises']
flowers2 = ['jasmine', 'lavender', 'purple roses', 'black roses']

for flower2 in flowers2:
    if flower2 in flowers1:
        print(" I am selling " + flower2 + ".")
    else:
        print("Sorry, I am out of stock for " + flower2 + " right now.")

print("\nI have sold out the flowers that the buyer demanded.")
```

>>> ================================ 重新启动 ================================

>>>

I am selling jasmine.

I am selling lavender.

Sorry, I am out of stock for purple roses right now.

Sorry, I am out of stock for black roses right now.

I have sold out the flowers that the buyer demanded.

>>>

### Input 函数

`input()` 允许你从用户那里收集信息。

```python
msg = input("I will repeat whatever you ask me to: ")
print(msg)
```

= 重新启动: C:/Users/saifia computers/Desktop/f.py

I will repeat whatever you ask me to: hi

hi

>>>

= 重新启动: C:/Users/saifia computers/Desktop/f.py

>>>

I will repeat whatever you ask me to: I am studying deep learning with Python.

I am studying deep learning with Python.

>>>

当你运行一次程序后，你会看到一个提示。你需要再次运行它，然后执行它。`input()` 函数只接受一个参数。程序会等待用户输入。它将输入存储在名为 `msg` 的变量中。然后，它将消息打印回给用户。

```python
msg = input("I want you to enter your name: ")
print("I welcome you, " + msg + ".")
```

= 重新启动: C:/Users/saifia computers/Desktop/f.py

I want you to enter your name: John

I welcome you, John.

>>>

= 重新启动: C:/Users/saifia computers/Desktop/f.py

I want you to enter your name: Jasmine

I welcome you, Jasmine.

>>>

= 重新启动: C:/Users/saifia computers/Desktop/f.py

I want you to enter your name: Elizabeth

I welcome you, Elizabeth.

>>>

你可以将提示存储在一个变量中，然后将其传递给 `input()` 函数。这将允许你构建一个长达多行的提示。之后，你可以编写一个简洁的 `input()` 函数。

```python
prompt = "Please tell us your name so that we can verify your identity."
prompt += "\nPlease enter your complete name "
msg = input(prompt)
print("I welcome you, " + msg + ".")
```

= 重新启动: C:/Users/saifia computers/Desktop/f.py

Please tell us your name so that we can verify your identity.

Please enter your complete name John Fellar

I welcome you, John Fellar.

>>>

= 重新启动: C:/Users/saifia computers/Desktop/f.py

Please tell us your name so that we can verify your identity.

Please enter your complete name Jasmine

I welcome you, Jasmine.

>>>

= 重新启动: C:/Users/saifia computers/Desktop/f.py

Please tell us your name so that we can verify your identity.

Please enter your complete name Fanny Lama

I welcome you, Fanny Lama.

>>>

这就是你如何构建多行字符串的方法。第一行存储消息的第一部分，而第二行存储第二部分。运算符 `+=` 获取你存储在 `prompt` 中的字符串，并将其连接到第二行的末尾。现在提示有多行了。如果程序需要，你可以添加两行以上。

### While 循环

正如你在许多示例中看到的，`for` 循环获取一组项目，并为集合中的每个项目执行特定的代码块。另一方面，`while` 循环只要特定条件保持为真就会运行。

```python
the_digit = 5
while the_digit <= 30:
    print(the_digit)
    the_digit += 1
```

= 重新启动: C:/Users/saifia computers/Desktop/f.py

5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30

>>>

差值是一个数字，循环从 `5` 开始。这次我将改变差值，并从一个更高的数字开始循环。

```python
the_digit = 50
while the_digit <= 200:
    print(the_digit)
    the_digit += 3
```

= 重新启动: C:/Users/saifia computers/Desktop/f.py

50
53
56
59
62
65
68
71
74
77
80
83
86
89
92
95
98
101
104
107
110
113
116
119
122
125
128
131
134
137
140
143
146
149
152
155
158
161
164
167
170
173
176
179
182
185
188
191
194
197
200

>>>




## Python 循环与函数

Python 在条件为真时重复循环。`while` 循环在条件为真时持续工作。有时很难退出 `while` 循环，因为它永不停止。这就是为什么你必须在程序中添加退出选项。我将编写一个程序并添加退出选项。看看它是如何编写的。

```python
prompt = "I will repeat whatever you ask me to:"
prompt += "\nPlease enter 'q' to end the program "
msg = ""
while msg != 'q':
    msg = input(prompt)
    print(msg)
```

程序运行结果如下：

```
= RESTART: C:/Users/saifia computers/Desktop/f.py
I will repeat whatever you ask me to:
Please enter 'q' to end the program I am studying deep learning with Python
I am studying deep learning with Python
I will repeat whatever you ask me to:
Please enter 'q' to end the program I will never give up on my dreams.
I will never give up on my dreams.
I will repeat whatever you ask me to:
Please enter 'q' to end the program Why are you repeating everything I say like a parrot.
Why are you repeating everything I say like a parrot.
I will repeat whatever you ask me to:
Please enter 'q' to end the program q
q
>>>
```

程序运行得很好，除了在退出时打印了单词 `q`。如果你希望编写整洁的程序，这是不好的。这个问题有一个解决方案。我将添加更多代码来解决这个问题。

```python
prompt = "I will repeat whatever you ask me to:"
prompt += "\nPlease enter 'q' to end the program "
msg = ""
while msg != 'q':
    msg = input(prompt)
    if msg != 'q':
        print(msg)
```

程序运行结果如下：

```
= RESTART: C:/Users/saifia computers/Desktop/f.py
I will repeat whatever you ask me to:
Please enter 'q' to end the program Those who are lazy cannot fulfill their dreams.
Those who are lazy cannot fulfill their dreams.
I will repeat whatever you ask me to:
Please enter 'q' to end the program The world is full of magic.
The world is full of magic.
I will repeat whatever you ask me to:
Please enter 'q' to end the program The three musketeers finally got what they wanted
The three musketeers finally got what they wanted
I will repeat whatever you ask me to:
Please enter 'q' to end the program q
>>>
```

你也可以在代码中添加一个标志，使其更具动态性。

```python
prompt = "I will repeat whatever you ask me to:"
prompt += "\nPlease enter 'q' to end the program "
active = True
while active:
    msg = input(prompt)
    if msg == 'q':
        active = False
    else:
        print(msg)
```

程序运行结果如下：

```
= RESTART: C:/Users/saifia computers/Desktop/f.py
I will repeat whatever you ask me to:
Please enter 'q' to end the program I have a dream to touch the surface of the Moon and to navigate through the Saturn rings
I have a dream to touch the surface of the Moon and to navigate through the Saturn rings
I will repeat whatever you ask me to:
Please enter 'q' to end the program I want to touch the bottom of the oceans.
I want to touch the bottom of the oceans.
I will repeat whatever you ask me to:
Please enter 'q' to end the program I want to kiss the top of Everest.
I want to kiss the top of Everest.
I will repeat whatever you ask me to:
Please enter 'q' to end the program q
>>>
```

### 中断循环

如果你想在不运行任何代码的情况下退出 `while` 循环，可以使用 `break` 语句。这不会对你的循环产生任何不利影响。`break` 语句将引导程序的流程。你将能够使用它来控制执行哪些代码行以及不执行哪些代码行。

```python
prompt = "We require you to enter the name of your favorite country:"
prompt += "\n(Please enter 'q' to end the program.) "
while True:
    msg = input(prompt)
    if msg == 'q':
        break
    else:
        print("My favorite country is " + msg.title() + ".")
```

程序运行结果如下：

```
= RESTART: C:/Users/saifia computers/Desktop/f.py
We require you to enter the name of your favorite country:
(Please enter 'q' to end the program.) Spain
My favorite country is Spain.
We require you to enter the name of your favorite country:
(Please enter 'q' to end the program.) United States
My favorite country is United States.
We require you to enter the name of your favorite country:
(Please enter 'q' to end the program.) Finland
My favorite country is Finland.
We require you to enter the name of your favorite country:
(Please enter 'q' to end the program.) Iceland
My favorite country is Iceland.
We require you to enter the name of your favorite country:
(Please enter 'q' to end the program.) Thailand
My favorite country is Thailand.
We require you to enter the name of your favorite country:
(Please enter 'q' to end the program.) q
>>>
```

### 在两个列表之间移动项目

我们可以借助 `while` 循环将项目从一个列表移动到另一个列表。以花店为例。供应商有一个未售出花卉的单独列表。`while` 循环将随着人们不时购买而将花卉从未售出列表拉到已售出列表。所有项目都添加到单独的已售出花卉列表中。以下代码块将解释如何使用 `while` 循环来执行此技巧。

```python
unsold_flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
sold_flowers = []
while unsold_flowers:
    selling_flowers = unsold_flowers.pop()
    print("I am selling " + selling_flowers.title())
    sold_flowers.append(selling_flowers)
    print("\nI have sold the following flowers:")
    for sold_flower in sold_flowers:
        print(sold_flower.title())
```

程序运行结果如下：

```
= RESTART: C:/Users/saifia computers/Desktop/f.py
I am selling Irises
I have sold the following flowers:
Irises
I am selling Carnations
I have sold the following flowers:
Irises
Carnations
I am selling Orchids
I have sold the following flowers:
Irises
Carnations
Orchids
I am selling Tulip
I have sold the following flowers:
Irises
Carnations
Orchids
Tulip
I am selling Black Rose
I have sold the following flowers:
Irises
Carnations
Orchids
Tulip
Black Rose
I am selling Lavender
I have sold the following flowers:
Irises
Carnations
Orchids
Tulip
Black Rose
Lavender
I am selling Sunflower
I have sold the following flowers:
Irises
Carnations
Orchids
Tulip
Black Rose
Lavender
Sunflower
I am selling Jasmine
I have sold the following flowers:
Irises
Carnations
Orchids
Tulip
Black Rose
Lavender
Sunflower
Jasmine
>>>
```

### 函数

函数是 Python 最重要的部分之一。函数使你的代码变得智能。一旦定义了函数，你就可以在以后使用它，而无需实际编写整个代码。你只需调用它。函数学习的第一部分是定义函数。

```python
def greetings():
    print("Hello!")
greetings()
```

程序运行结果如下：

```
= RESTART: C:/Users/saifia computers/Desktop/f.py
Hello!
>>>
```

这是最简单形式的函数。当我定义函数时，我在最后进行了函数调用。函数调用中的括号包含你想要传递给函数的重要信息。当我深入函数世界时，我将稍后解释它。

#### 修改函数

我将使用相同的示例并将信息传递给函数。该示例没有任何用户的名称。我们可以将不同的名称传递给函数。

```python
def greetings(u_name):
    print("Hi " + u_name.title() + ", hope you are doing well. Take care of your health.")
greetings("John")
greetings("Jasmine")
greetings("Eliza")
greetings("Emily")
```

程序运行结果如下：

```
= RESTART: C:/Users/saifia computers/Desktop/f.py
Hi John, hope you are doing well. Take care of your health.
Hi Jasmine, hope you are doing well. Take care of your health.
Hi Eliza, hope you are doing well. Take care of your health.
Hi Emily, hope you are doing well. Take care of your health.
>>>
```

#### 参数与形参



每个 Python 函数都有参数和形参。在上面的例子中，`u_name` 是形参的一个例子，而 `John` 和 `Emily` 是实参的例子。你可以根据需要向函数传递任意数量的实参。有些人混淆了实参和形参，这是错误的做法。两者各有其独立的职责。

你可以通过两种方式向函数传递实参。其中一种最好的方法被称为位置实参。

```python
def book_desc(book_type, book_name, book_price):
    print("\nI am interested in reading " + book_type.title() + " books")
    print("\nWhat I am reading now is titled as " + book_name + ".")
    print("It will cost you " + str(book_price) + " dollars.")

book_desc('self-help', 'Growth Mindset', 35)
```

```
= RESTART: C:/Users/saifia computers/Desktop/f.py

I am interested in reading Self-Help books

What I am reading now is titled as Growth Mindset.

It will cost you 35 dollars.

>>>
```

这是一个函数调用。现在我将使用所有实参和形参进行多次函数调用。当你完全掌握函数时，你将了解到编码是多么容易。

```python
def book_desc(book_type, book_name, book_price):
    print("\nI am interested in reading " + book_type.title() + " books")
    print("\nWhat I am reading now is titled as " + book_name + ".")
    print("It will cost you " + str(book_price) + " dollars.")

book_desc('self-help', 'Growth Mindset', 35)
book_desc('self-help', 'How to stop worrying and start living', 55)
book_desc('marketing', 'The ultimate sales letter', 20)
book_desc('marketing', 'Adweek', 5)
```

```
= RESTART: C:/Users/saifia computers/Desktop/f.py

I am interested in reading Self-Help books

What I am reading now is titled as Growth Mindset.

It will cost you 35 dollars.

I am interested in reading Self-Help books

What I am reading now is titled as How to stop worrying and start living.

It will cost you 55 dollars.

I am interested in reading Marketing books

What I am reading now is titled as The ultimate sales letter.

It will cost you 20 dollars.

I am interested in reading Marketing books

What I am reading now is titled as Adweek.

It will cost you 5 dollars.

>>>
```

如果你不正确处理位置实参，可能会导致严重错误。你最终会创建错误的代码，而且在测试之前你永远不会知道。表面上看一切似乎都完美无缺。位置实参可能会导致你犯以下错误。由于实参是按位置传递的，我改变了它们的位置。虽然我是故意这样做的，但你可能在无意中这样做。结果可能会破坏你的程序。

```python
def book_desc(book_type, book_name, book_price):
    print("\nI am interested in reading " + book_type.title() + " books")
    print("\nWhat I am reading now is titled as " + book_name + ".")
    print("It will cost you " + str(book_price) + " dollars.")

book_desc('self-help', 'Growth Mindset', 35)
book_desc('How to stop worrying and start living', 'self-help',  55)
book_desc('marketing', 'The ultimate sales letter', 20)
book_desc('Adweek', 'marketing',  5)
```

```
= RESTART: C:/Users/saifia computers/Desktop/f.py

I am interested in reading Self-Help books

What I am reading now is titled as Growth Mindset.

It will cost you 35 dollars.

I am interested in reading How To Stop Worrying And Start Living books

What I am reading now is titled as self-help.

It will cost you 55 dollars.

I am interested in reading Marketing books

What I am reading now is titled as The ultimate sales letter.

It will cost you 20 dollars.

I am interested in reading Adweek books

What I am reading now is titled as marketing.

It will cost you 5 dollars.

>>>
```

#### 关键字实参

你可以通过使用关键字实参来解决这个问题。一旦你在程序中添加了关键字实参，你就不再需要正确地定位它们了。

```python
def book_desc(book_type, book_name, book_price):
    print("\nI am interested in reading " + book_type.title() + " books")
    print("\nWhat I am reading now is titled as " + book_name + ".")
    print("It will cost you " + str(book_price) + " dollars.")

book_desc(book_type = 'self-help', book_name = 'Growth Mindset', book_price = 35)
book_desc(book_name = 'How to stop worrying and start living', book_type = 'self-help',  book_price = 55)
book_desc(book_type = 'marketing', book_name = 'The ultimate sales letter', book_price = 20)
book_desc(book_name = 'Adweek', book_type = 'marketing', book_price= 5)
```

```
= RESTART: C:/Users/saifia computers/Desktop/f.py

I am interested in reading Self-Help books

What I am reading now is titled as Growth Mindset.

It will cost you 35 dollars.

I am interested in reading Self-Help books

What I am reading now is titled as How to stop worrying and start living.

It will cost you 55 dollars.

I am interested in reading Marketing books

What I am reading now is titled as The ultimate sales letter.

It will cost you 20 dollars.

I am interested in reading Marketing books

What I am reading now is titled as Adweek.

It will cost you 5 dollars.

>>>
```

#### 默认值

当你编写函数时，可以设置默认值以简化实参的编写。以下示例将帮助你理解默认值的概念。要设置默认值，你必须在函数定义中为形参定义默认值。默认值会被位置实参或关键字实参覆盖。但是，如果你将函数调用留空，则默认值将生效并填补空缺。

```python
def book_desc(book_type, book_name, book_price = 20):
    print("\nI am interested in reading " + book_type.title() + " books")
    print("\nWhat I am reading now is titled as " + book_name + ".")
    print("It will cost you " + str(book_price) + " dollars.")

book_desc(book_type = 'self-help', book_name = 'Growth Mindset')
book_desc(book_name = 'How to stop worrying and start living', book_type = 'self-help',  book_price = 55)
book_desc(book_type = 'marketing', book_name = 'The ultimate sales letter', book_price = 20)
book_desc(book_name = 'Adweek', book_type = 'marketing')
```

```
= RESTART: C:/Users/saifia computers/Desktop/f.py

I am interested in reading Self-Help books

What I am reading now is titled as Growth Mindset.

It will cost you 20 dollars.

I am interested in reading Self-Help books

What I am reading now is titled as How to stop worrying and start living.

It will cost you 55 dollars.

I am interested in reading Marketing books

What I am reading now is titled as The ultimate sales letter.

It will cost you 20 dollars.

I am interested in reading Marketing books

What I am reading now is titled as Adweek.

It will cost you 20 dollars.

>>>
```

#### 函数错误

你必须在函数调用中填入一些实参，否则会返回错误。

```python
def book_desc(book_type, book_name, book_price = 20):
    print("\nI am interested in reading " + book_type.title() + " books")
    print("\nWhat I am reading now is titled as " + book_name + ".")
    print("It will cost you " + str(book_price) + " dollars.")

book_desc(book_type = 'self-help', book_name = 'Growth Mindset')
book_desc(book_name = 'How to stop worrying and start living', book_type = 'self-help',  book_price = 55)
book_desc(book_type = 'marketing', book_name = 'The ultimate sales letter', book_price = 20)
book_desc()
```

```
= RESTART: C:/Users/saifia computers/Desktop/f.py

I am interested in reading Self-Help books

What I am reading now is titled as Growth Mindset.

It will cost you 20 dollars.

I am interested in reading Self-Help books

What I am reading now is titled as How to stop worrying and start living.

It will cost you 55 dollars.

I am interested in reading Marketing books

What I am reading now is titled as The ultimate sales letter.

It will cost you 20 dollars.

Traceback (most recent call last):
  File "C:/Users/saifia computers/Desktop/f.py", line 9, in <module>
    book_desc()
```



TypeError: `book_desc()` 缺少 2 个必需的位置参数：`book_type` 和 `book_name`

>>>

然而，如果你在函数中填入默认参数，就不会返回错误。

```python
def book_desc(book_type = 'Finance', book_name = 'Hard Cash', book_price = 20):
    print("\nI am interested in reading " + book_type.title() + " books")
    print("\nWhat I am reading now is titled as " + book_name + ".")
    print("It will cost you " + str(book_price) + " dollars.")

book_desc()
book_desc()
book_desc()
book_desc()
```

= RESTART: `C:/Users/saifia computers/Desktop/f.py`

```
I am interested in reading Finance books
What I am reading now is titled as Hard Cash.
It will cost you 20 dollars.

I am interested in reading Finance books
What I am reading now is titled as Hard Cash.
It will cost you 20 dollars.

I am interested in reading Finance books
What I am reading now is titled as Hard Cash.
It will cost you 20 dollars.

I am interested in reading Finance books
What I am reading now is titled as Hard Cash.
It will cost you 20 dollars.
```

>>>

如果你在编写程序时牢记这一点，就可以避免这些错误。它们看起来很简单，但在一个冗长复杂的程序中可能很难发现。

#### 函数与 While 循环

你可以在 Python 的所有结构中使用 Python 函数。我将创建一个姓名格式化函数，并将其与一个 while 循环配对使用。

```python
def user_name(f_uname, l_uname):
    complete_name = f_uname + ' ' + l_uname
    return complete_name.title()

while True:
    print("\nI want to enter your name.")
    f_name = input("What is your first name:")
    l_name = input("What is your last name:")
    f_user_name = user_name(f_name, l_name)
    print("\nI greet you, " + f_user_name + "!")
```

= RESTART: `C:/Users/saifia computers/Desktop/f.py`

```
I want to enter your name.
What is your first name:Emily
What is your last name:Rockfellar
I greet you, Emily Rockfellar!

I want to enter your name.
What is your first name:John Milano
What is your last name:Tulip
I greet you, John Milano Tulip!

I want to enter your name.
What is your first name:Jasmine
What is your last name:lisbon
I greet you, Jasmine Lisbon!

I want to enter your name.
What is your first name:Stephen
What is your last name:Dan
I greet you, Stephen Dan!

I want to enter your name.
What is your first name:
```

一切运行正常，除了 while 循环是无限的。如果你不添加适当的条件来按需停止它，它就会一直运行下去。在下面的代码中，我将为代码定义一个退出条件。

```python
def user_name(f_uname, l_uname):
    complete_name = f_uname + ' ' + l_uname
    return complete_name.title()

while True:
    print("\nI want to enter your name.")
    print("(Please enter 'e' to exit the program anytime.)")
    f_name = input("What is your first name:")
    if f_name == 'e':
        break
    l_name = input("What is your last name:")
    if l_name == 'e':
        break
    f_user_name = user_name(f_name, l_name)
    print("\nI greet you, " + f_user_name + "!")
```

= RESTART: `C:/Users/saifia computers/Desktop/f.py`

```
I want to enter your name.
(Please enter 'e' to exit the program anytime.)
What is your first name:Emily
What is your last name:Joseph
I greet you, Emily Joseph!

I want to enter your name.
(Please enter 'e' to exit the program anytime.)
What is your first name:Fluffy
What is your last name:Panda
I greet you, Fluffy Panda!

I want to enter your name.
(Please enter 'e' to exit the program anytime.)
What is your first name:Genius
What is your last name:Racoon
I greet you, Genius Racoon!

I want to enter your name.
(Please enter 'e' to exit the program anytime.)
What is your first name:Hungry
What is your last name:Crocodile
I greet you, Hungry Crocodile!

I want to enter your name.
(Please enter 'e' to exit the program anytime.)
What is your first name:e
```

>>>

#### 传递列表

你可能会发现将列表传递给函数很有用。它可以是数字列表、名称列表或其他任何对象的列表。我将使用花卉列表并将其传递给一个函数。当你将列表传递给函数时，函数可以直接访问该列表的内容。

```python
def flower_trade(flower_names):
    for flower_name in flower_names:
        msg = "I am selling " + flower_name.title() + "."
        print(msg)

unsold_flowers = ['jasmine', 'sunflower', 'lavender', 'black rose', 'tulip', 'orchids', 'carnations', 'irises']
flower_trade(unsold_flowers)
```

= RESTART: `C:/Users/saifia computers/Desktop/f.py`

```
I am selling Jasmine.
I am selling Sunflower.
I am selling Lavender.
I am selling Black Rose.
I am selling Tulip.
I am selling Orchids.
I am selling Carnations.
I am selling Irises.
```

>>>

参见以下示例，它接受并传递任意数量的参数。

```python
def flower_trade(*flower_names):
    print("\nI have the following flowers on sale to the most romantic bidder:")
    for flower_name in flower_names:
        print("I am selling " + flower_name.title() + ".")

flower_trade('jasmine')
flower_trade('sunflower', 'lavender')
flower_trade('black rose', 'tulip', 'orchids')
flower_trade('carnations', 'irises')
```

= RESTART: `C:/Users/saifia computers/Desktop/f.py`

```
I have the following flowers on sale to the most romantic bidder:
I am selling Jasmine.

I have the following flowers on sale to the most romantic bidder:
I am selling Sunflower.
I am selling Lavender.

I have the following flowers on sale to the most romantic bidder:
I am selling Black Rose.
I am selling Tulip.
I am selling Orchids.

I have the following flowers on sale to the most romantic bidder:
I am selling Carnations.
I am selling Irises.
```

>>>

## 第三章：类

![](img/Image00002.jpg)

类属于面向对象编程的范畴。它是编写复杂程序最先进、最有效的方法之一。在面向对象编程的世界里，你必须编写代表某些现实世界情境和事物的类。你可以基于这些类创建对象。当你编写一个类时，你必须定义一整类对象可能具有的通用行为。

对象被赋予了通用行为。你可以为每个对象赋予你最希望它拥有的一系列独特特征。你会惊讶地发现，借助面向对象编程，现实世界的情境可以被如此好地建模。

借助类创建对象的过程被称为实例化。你可能能够处理一个类中的不同实例。我将解释如何编写类并构建实例。你将学会指定可以存储在实例中的信息类型。你还将能够定义必须借助这些实例执行的某些操作。我将引导你完成编写类的过程，这些类将扩展现有类的功能。你将能够将你的类存储在模块中，导入它们，并在你的程序中使用它们。其他程序员也可以以这种方式使用你的类。

理解面向对象编程的概念也将帮助你从程序员的视角看待世界。它将帮助你理解你的代码及其背后的更广泛概念。类使你在应对复杂挑战时生活更轻松。当你与其他程序员合作，基于相同类型的逻辑编写代码时，你将能够理解彼此的工作。你的程序将开始对协作者变得有意义。

### 创建类

在下面的例子中，我将创建一个类，并看看它能做什么。

```python
class Leopard():
    """This is an example of a simple Leopard that you see in a jungle."""
    def __init__(self, lname, lage, lcolor):
        """This will start the name and age attributes of the leopard."""
        self.lname = lname
        self.lage = lage
        self.lcolor = lcolor
```



## Python 类与实例详解

我们已经成功创建了一个类。在向类添加必要的实例之前，这个类本身是没有用的。你可以将类理解为创建实例的一组指令。`Leopard` 类包含了指导 Python 创建代表许多豹子的各个实例的指令。请看下面的实例示例。

```python
leopard1 = Leopard('Tim', 5, 'white')

print("The name of my leopard is " + leopard.lname.title() + ".")
print("This leopard is " + str(leopard1.lage) + " years old.")
print("This leopard is of " + leopard1.lcolor + " color.")
```

`Leopard` 类将允许实例访问属性的值，并根据程序员的需要使用它们。完整的类代码如下所示。我还将运行代码并展示其结果，你可以在 Python IDLE 中查看。

```python
class Leopard():
    """This is an example of a simple Leopard that you see in a jungle."""

    def __init__(self, lname, lage, lcolor):
        """This will start the name and age attributes of the leopard."""
        self.lname = lname
        self.lage = lage
        self.lcolor = lcolor

    def attack(self):
        """This will simulate the leopard into attacking the prey."""
        print(self.lname.title() + " is coming to attack a deer.")

    def climb_tree(self):
        """This will simulate the leopard into climbing up the tree."""
        print(self.lname.title() + " is now climbing up the tree to eat the prey.")

leopard1 = Leopard('Tim', 5, 'white')
print("The name of my leopard is " + leopard1.lname.title() + ".")
print("This leopard is " + str(leopard1.lage) + " years old.")
print("This leopard is of " + leopard1.lcolor + " color.")
```

```
= RESTART: C:\Users\saifia computers\Desktop\f.py
The name of my leopard is Tim.
This leopard is 5 years old.
This leopard is of white color.
>>>
```

我还没有调用这些方法，所以你只看到了语句而没有看到动作。正是这种动态操作让类充满了趣味。在下一步中，我将调用我们在上一节中定义的方法。唯一的区别是，我向类中添加了另一个方法，使其稍微复杂一些。

```python
class Leopard():
    """This is an example of a simple Leopard that you see in a jungle."""

    def __init__(self, lname, lage, lcolor):
        """This will start the name and age attributes of the leopard."""
        self.lname = lname
        self.lage = lage
        self.lcolor = lcolor

    def attack(self):
        """This will simulate the leopard into attacking the prey."""
        print(self.lname.title() + " is coming to attack a deer.")

    def climb_tree(self):
        """This will simulate the leopard into climbing up the tree."""
        print(self.lname.title() + " is now climbing up the tree to eat the prey.")

    def pounce(self):
        """This will simulate the leopard into pouncing on a rabbit."""
        print(self.lname.title() + " is now pouncing on a rabbit.")

leopard1 = Leopard('Tim', 5, 'white')
leopard1.attack()
leopard1.climb_tree()
leopard1.pounce()
print("The name of my leopard is " + leopard1.lname.title() + ".")
print("This leopard is " + str(leopard1.lage) + " years old.")
print("This leopard is of " + leopard1.lcolor + " color.")
```

```
= RESTART: C:\Users\saifia computers\Desktop\f.py
Tim is coming to attack a deer.
Tim is now climbing up the tree to eat the prey.
Tim is now pouncing on a rabbit.
The name of my leopard is Tim.
This leopard is 5 years old.
This leopard is of white color.
>>>
```

当类允许程序员向单个类添加多个实例时，情况就变得有趣了。你不必重复编写代码，只需添加实例即可。以下示例包含多个实例。

```python
class Leopard():
    """This is an example of a simple Leopard that you see in a jungle."""

    def __init__(self, lname, lage, lcolor):
        """This will start the name and age attributes of the leopard."""
        self.lname = lname
        self.lage = lage
        self.lcolor = lcolor

    def attack(self):
        """This will simulate the leopard into attacking the prey."""
        print(self.lname.title() + " is coming to attack a deer.")

    def climb_tree(self):
        """This will simulate the leopard into climbing up the tree."""
        print(self.lname.title() + " is now climbing up the tree to eat the prey.")

    def pounce(self):
        """This will simulate the leopard into pouncing on a rabbit."""
        print(self.lname.title() + " is now pouncing on a rabbit.")

leopard1 = Leopard('Tim', 5, 'white')
leopard1.attack()
leopard1.climb_tree()
leopard1.pounce()
print("The name of my leopard is " + leopard1.lname.title() + ".")
print("This leopard is " + str(leopard1.lage) + " years old.")
print("This leopard is of " + leopard1.lcolor + " color.")

leopard2 = Leopard('Freaky', 8, 'white')
leopard2.attack()
leopard2.climb_tree()
leopard2.pounce()
print("The name of my leopard is " + leopard2.lname.title() + ".")
print("This leopard is " + str(leopard2.lage) + " years old.")
print("This leopard is of " + leopard2.lcolor + " color.")

leopard3 = Leopard('Stoopy', 10, 'white')
leopard3.attack()
leopard3.climb_tree()
leopard3.pounce()
print("The name of my leopard is " + leopard3.lname.title() + ".")
print("This leopard is " + str(leopard3.lage) + " years old.")
print("This leopard is of " + leopard3.lcolor + " color.")

leopard4 = Leopard('Mena', 9, 'white')
leopard4.attack()
leopard4.climb_tree()
leopard4.pounce()
print("The name of my leopard is " + leopard4.lname.title() + ".")
print("This leopard is " + str(leopard4.lage) + " years old.")
print("This leopard is of " + leopard4.lcolor + " color.")
```

```
= RESTART: C:\Users\saifia computers\Desktop\f.py
Tim is coming to attack a deer.
Tim is now climbing up the tree to eat the prey.
Tim is now pouncing on a rabbit.
The name of my leopard is Tim.
This leopard is 5 years old.
This leopard is of white color.
Freaky is coming to attack a deer.
Freaky is now climbing up the tree to eat the prey.
Freaky is now pouncing on a rabbit.
The name of my leopard is Freaky.
This leopard is 8 years old.
This leopard is of white color.
Stoopy is coming to attack a deer.
Stoopy is now climbing up the tree to eat the prey.
Stoopy is now pouncing on a rabbit.
The name of my leopard is Stoopy.
This leopard is 10 years old.
This leopard is of white color.
Mena is coming to attack a deer.
Mena is now climbing up the tree to eat the prey.
Mena is now pouncing on a rabbit.
The name of my leopard is Mena.
This leopard is 9 years old.
This leopard is of white color.
>>>
```

### Truck 类

在这个例子中，我将创建一个 `Truck` 类，用于卡车展厅。展厅所有者将能够借助这个类将不同类型的卡车记录到数据库中。

```python
class Truck():
    """This class is aimed at building a model of a Truck."""

    def __init__(self, modelt, maket, colort, yeart):
        self.modelt = modelt
        self.maket = maket
        self.colort = colort
        self.yeart = yeart
        self.odometer_reading = 0
```



## Python 类与实例属性修改

### 基础类定义与使用

```python
class Truck():
    """This class is aimed at building a model of a Truck."""

    def __init__(self, modelt, maket, colort, yeart):
        self.modelt = modelt
        self.maket = maket
        self.colort = colort
        self.yeart = yeart
        self.odometer_reading = 0

    def complete_name(self):
        completenametruck = "I have a truck that was introduced to the markets in " + str(self.yeart) + ". The name of the model is " + self.modelt + ". My truck is made by " + self.maket + ". The color of the truck is " + self.colort + "."
        return completenametruck.title()

truck1 = Truck('F-150', 'Ford', 'Blue', 2000)
print(truck1.complete_name())

truck2 = Truck('Ranger', 'Ford', 'White', 2020)
print(truck2.complete_name())

truck3 = Truck('Titan', 'Nissan', 'Silver', 2015)
print(truck3.complete_name())

truck4 = Truck('Tundra', 'Toyota', 'Brown', 2018)
print(truck4.complete_name())
```

输出：
```
I Have A Truck That Was Introduced To The Markets In 2000. The Name Of The Model Is F-150. My Truck Is Made By Ford. The Color Of The Truck Is Blue.
I Have A Truck That Was Introduced To The Markets In 2020. The Name Of The Model Is Ranger. My Truck Is Made By Ford. The Color Of The Truck Is White.
I Have A Truck That Was Introduced To The Markets In 2015. The Name Of The Model Is Titan. My Truck Is Made By Nissan. The Color Of The Truck Is Silver.
I Have A Truck That Was Introduced To The Markets In 2018. The Name Of The Model Is Tundra. My Truck Is Made By Toyota. The Color Of The Truck Is Brown.
```

### 添加里程表读数方法

我将向类中添加另一个名为 `reading_truck_odometer` 的方法，以便买家了解卡车已行驶的里程数。

```python
class Truck():
    """This class is aimed at building a model of a Truck."""

    def __init__(self, modelt, maket, colort, yeart):
        self.modelt = modelt
        self.maket = maket
        self.colort = colort
        self.yeart = yeart
        self.odometer_reading = 0

    def complete_name(self):
        completenametruck = "I have a truck that was introduced to the markets in " + str(self.yeart) + ". The name of the model is " + self.modelt + ". My truck is made by " + self.maket + ". The color of the truck is " + self.colort + "."
        return completenametruck.title()

    def reading_truck_odometer(self):
        print("The truck has run " + str(self.odometer_reading) + " miles.")

truck1 = Truck('F-150', 'Ford', 'Blue', 2000)
print(truck1.complete_name())
truck1.reading_truck_odometer()

truck2 = Truck('Ranger', 'Ford', 'White', 2020)
print(truck2.complete_name())
truck2.reading_truck_odometer()

truck3 = Truck('Titan', 'Nissan', 'Silver', 2015)
print(truck3.complete_name())
truck3.reading_truck_odometer()

truck4 = Truck('Tundra', 'Toyota', 'Brown', 2018)
print(truck4.complete_name())
truck4.reading_truck_odometer()
```

输出：
```
I Have A Truck That Was Introduced To The Markets In 2000. The Name Of The Model Is F-150. My Truck Is Made By Ford. The Color Of The Truck Is Blue.
The truck has run 0 miles.
I Have A Truck That Was Introduced To The Markets In 2020. The Name Of The Model Is Ranger. My Truck Is Made By Ford. The Color Of The Truck Is White.
The truck has run 0 miles.
I Have A Truck That Was Introduced To The Markets In 2015. The Name Of The Model Is Titan. My Truck Is Made By Nissan. The Color Of The Truck Is Silver.
The truck has run 0 miles.
I Have A Truck That Was Introduced To The Markets In 2018. The Name Of The Model Is Tundra. My Truck Is Made By Toyota. The Color Of The Truck Is Brown.
The truck has run 0 miles.
```

### 修改属性值的三种方式

我将通过三种方式修改每个属性的值：直接在实例中修改、通过方法设置值，或通过特定方法递增值。让我们在以下代码中查看每种方法。

#### 1. 直接通过实例修改属性

修改属性值最简单的方法是通过实例访问属性。我将在以下代码中更改值。

```python
class Truck():
    """This class is aimed at building a model of a Truck."""

    def __init__(self, modelt, maket, colort, yeart):
        self.modelt = modelt
        self.maket = maket
        self.colort = colort
        self.yeart = yeart
        self.odometer_reading = 0

    def complete_name(self):
        completenametruck = "I have a truck that was introduced to the markets in " + str(self.yeart) + ". The name of the model is " + self.modelt + ". My truck is made by " + self.maket + ". The color of the truck is " + self.colort + "."
        return completenametruck.title()

    def reading_truck_odometer(self):
        print("The truck has run " + str(self.odometer_reading) + " miles.")

truck1 = Truck('F-150', 'Ford', 'Blue', 2000)
print(truck1.complete_name())
truck1.odometer_reading = 22
truck1.reading_truck_odometer()

truck2 = Truck('Ranger', 'Ford', 'White', 2020)
print(truck2.complete_name())
truck2.odometer_reading = 23
truck2.reading_truck_odometer()

truck3 = Truck('Titan', 'Nissan', 'Silver', 2015)
print(truck3.complete_name())
truck3.odometer_reading = 55
truck3.reading_truck_odometer()

truck4 = Truck('Tundra', 'Toyota', 'Brown', 2018)
print(truck4.complete_name())
truck4.odometer_reading = 65
truck4.reading_truck_odometer()
```

输出：
```
I Have A Truck That Was Introduced To The Markets In 2000. The Name Of The Model Is F-150. My Truck Is Made By Ford. The Color Of The Truck Is Blue.
The truck has run 22 miles.
I Have A Truck That Was Introduced To The Markets In 2020. The Name Of The Model Is Ranger. My Truck Is Made By Ford. The Color Of The Truck Is White.
The truck has run 23 miles.
I Have A Truck That Was Introduced To The Markets In 2015. The Name Of The Model Is Titan. My Truck Is Made By Nissan. The Color Of The Truck Is Silver.
The truck has run 55 miles.
I Have A Truck That Was Introduced To The Markets In 2018. The Name Of The Model Is Tundra. My Truck Is Made By Toyota. The Color Of The Truck Is Brown.
The truck has run 65 miles.
```

#### 2. 通过方法修改属性

如果必须修改属性值，应该添加一个单独的方法来完成。我将通过以下方法更新里程表的值。

```python
class Truck():
    """This class is aimed at building a model of a Truck."""

    def __init__(self, modelt, maket, colort, yeart):
        self.modelt = modelt
        self.maket = maket
        self.colort = colort
        self.yeart = yeart
        self.odometer_reading = 0

    def complete_name(self):
        completenametruck = "I have a truck that was introduced to the markets in " + str(self.yeart) + ". The name of the model is " + self.modelt + ". My truck is made by " + self.maket + ". The color of the truck is " + self.colort + "."
        return completenametruck.title()

    def reading_truck_odometer(self):
        print("The truck has run " + str(self.odometer_reading) + " miles.")

    def updating_truck_odometer(self, mileaget):
        self.odometer_reading = mileaget

truck1 = Truck('F-150', 'Ford', 'Blue', 2000)
print(truck1.complete_name())
truck1.odometer_reading = 22
truck1.reading_truck_odometer()
truck1.updating_truck_odometer(55)
truck1.reading_truck_odometer()

truck2 = Truck('Ranger', 'Ford', 'White', 2020)
print(truck2.complete_name())
truck2.odometer_reading = 23
truck2.reading_truck_odometer()
truck2.updating_truck_odometer(44)
truck2.reading_truck_odometer()

truck3 = Truck('Titan', 'Nissan', 'Silver', 2015)
print(truck3.complete_name())
truck3.odometer_reading = 55
truck3.reading_truck_odometer()
truck3.updating_truck_odometer(77)
truck3.reading_truck_odometer()

truck4 = Truck('Tundra', 'Toyota', 'Brown', 2018)
print(truck4.complete_name())
truck4.odometer_reading = 65
truck4.reading_truck_odometer()
truck4.updating_truck_odometer(88)
truck4.reading_truck_odometer()
```

输出：
```
I Have A Truck That Was Introduced To The Markets In 2000. The Name Of The Model Is F-150. My Truck Is Made By Ford. The Color Of The Truck Is Blue.
The truck has run 22 miles.
The truck has run 55 miles.
I Have A Truck That Was Introduced To The Markets In 2020. The Name Of The Model Is Ranger. My Truck Is Made By Ford. The Color Of The Truck Is White.
The truck has run 23 miles.
The truck has run 44 miles.
I Have A Truck That Was Introduced To The Markets In 2015. The Name Of The Model Is Titan. My Truck Is Made By Nissan. The Color Of The Truck Is Silver.
The truck has run 55 miles.
The truck has run 77 miles.
I Have A Truck That Was Introduced To The Markets In 2018. The Name Of The Model Is Tundra. My Truck Is Made By Toyota. The Color Of The Truck Is Brown.
The truck has run 65 miles.
The truck has run 88 miles.
```



## 卡车类示例

我有一辆于 2020 年上市的卡车。型号名称是 Ranger。我的卡车由福特制造。卡车的颜色是白色。

这辆卡车已行驶 23 英里。

这辆卡车已行驶 44 英里。

我有一辆于 2015 年上市的卡车。型号名称是 Titan。我的卡车由日产制造。卡车的颜色是银色。

这辆卡车已行驶 55 英里。

这辆卡车已行驶 77 英里。

我有一辆于 2018 年上市的卡车。型号名称是 Tundra。我的卡车由丰田制造。卡车的颜色是棕色。

这辆卡车已行驶 65 英里。

这辆卡车已行驶 88 英里。

>>>

你可以在代码中添加一个`if`语句，以确保没有人能更改里程表的读数。

```python
class Truck():

    """This class is aimed at building a model of a Truck."""

    def __init__(self, modelt, maket, colort, yeart):

        self.modelt = modelt

        self.maket = maket

        self.colort = colort

        self.yeart = yeart

        self.odometer_reading = 0

    def complete_name(self):

        completenametruck = "I have a truck that was introduced to the markets in " + str(self.yeart) + ". The name of the model is " + self.modelt + ". My truck is made by " + self.maket + ". The color of the truck is " + self.colort + "."   

        return completenametruck.title()

    def reading_truck_odometer(self):

        print("The truck has run " + str(self.odometer_reading) + " miles.")

    def updating_truck_odometer(self, mileaget):

        if mileaget >= self.odometer_reading:

            self.odometer_reading = mileaget

        else:

            print("I am sorry but you are not allowed to tamper with the odometer.")

truck1 = Truck('F-150', 'Ford', 'Blue', 2000)

print(truck1.complete_name())

truck1.odometer_reading = 22

truck1.reading_truck_odometer()

truck1.updating_truck_odometer(15)

truck1.reading_truck_odometer()

truck2 = Truck('Ranger', 'Ford', 'White', 2020)

print(truck2.complete_name())

truck2.odometer_reading = 23

truck2.reading_truck_odometer()

truck2.updating_truck_odometer(20)

truck2.reading_truck_odometer()

truck3 = Truck('Titan', 'Nissan', 'Silver', 2015)

print(truck3.complete_name())

truck3.odometer_reading = 55

truck3.reading_truck_odometer()

truck3.updating_truck_odometer(25)

truck3.reading_truck_odometer()

truck4 = Truck('Tundra', 'Toyota', 'Brown', 2018)

print(truck4.complete_name())

truck4.odometer_reading = 65

truck4.reading_truck_odometer()

truck4.updating_truck_odometer(88)

truck4.reading_truck_odometer()
```

= RESTART: `C:\Users\saifia computers\Desktop\bike.py`

我有一辆于 2000 年上市的卡车。型号名称是 F-150。我的卡车由福特制造。卡车的颜色是蓝色。

这辆卡车已行驶 22 英里。

很抱歉，您无权篡改里程表。

这辆卡车已行驶 22 英里。

我有一辆于 2020 年上市的卡车。型号名称是 Ranger。我的卡车由福特制造。卡车的颜色是白色。

这辆卡车已行驶 23 英里。

很抱歉，您无权篡改里程表。

这辆卡车已行驶 23 英里。

我有一辆于 2015 年上市的卡车。型号名称是 Titan。我的卡车由日产制造。卡车的颜色是银色。

这辆卡车已行驶 55 英里。

很抱歉，您无权篡改里程表。

这辆卡车已行驶 55 英里。

我有一辆于 2018 年上市的卡车。型号名称是 Tundra。我的卡车由丰田制造。卡车的颜色是棕色。

这辆卡车已行驶 65 英里。

这辆卡车已行驶 88 英里。

>>>

### 递增值

你可以通过增加一个特定的量来递增属性的值，而不是设置一个全新的值。借助这个新方法，你可以将已行驶若干英里的二手卡车添加到展厅中。我们需要回到编辑器，做一些额外的代码工作，以简化将二手卡车添加到展厅的过程。

```python
class Truck():

    """This class is aimed at building a model of a Truck."""

    def __init__(self, modelt, maket, colort, yeart):

        self.modelt = modelt

        self.maket = maket

        self.colort = colort

        self.yeart = yeart

        self.odometer_reading = 0

    def complete_name(self):

        completenametruck = "I have a truck that was introduced to the markets in " + str(self.yeart) + ". The name of the model is " + self.modelt + ". My truck is made by " + self.maket + ". The color of the truck is " + self.colort + "."   

        return completenametruck.title()

    def reading_truck_odometer(self):

        print("The truck has run " + str(self.odometer_reading) + " miles.")

    def updating_truck_odometer(self, mileaget):

        if mileaget >= self.odometer_reading:

            self.odometer_reading = mileaget

        else:

            print("I am sorry but you are not allowed to tamper with the odometer.")

    def incrementing_truck_odometer(self, milest):

        self.odometer_reading += milest

truck1 = Truck('F-150', 'Ford', 'Blue', 2000)

print(truck1.complete_name())

truck1.odometer_reading = 22

truck1.reading_truck_odometer()

truck1.updating_truck_odometer(44)

truck1.reading_truck_odometer()

truck1.incrementing_truck_odometer(500)

truck1.reading_truck_odometer()

truck2 = Truck('Ranger', 'Ford', 'White', 2020)

print(truck2.complete_name())

truck2.odometer_reading = 23

truck2.reading_truck_odometer()

truck2.updating_truck_odometer(25)

truck2.reading_truck_odometer()

truck2.incrementing_truck_odometer(500)

truck2.reading_truck_odometer()

truck3 = Truck('Titan', 'Nissan', 'Silver', 2015)

print(truck3.complete_name())

truck3.odometer_reading = 55

truck3.reading_truck_odometer()

truck3.updating_truck_odometer(60)

truck3.reading_truck_odometer()

truck3.incrementing_truck_odometer(500)

truck3.reading_truck_odometer()

truck4 = Truck('Tundra', 'Toyota', 'Brown', 2018)

print(truck4.complete_name())

truck4.odometer_reading = 65

truck4.reading_truck_odometer()

truck4.updating_truck_odometer(88)

truck4.reading_truck_odometer()

truck4.incrementing_truck_odometer(100)

truck4.reading_truck_odometer()
```

= RESTART: `C:\Users\saifia computers\Desktop\bike.py`

我有一辆于 2000 年上市的卡车。型号名称是 F-150。我的卡车由福特制造。卡车的颜色是蓝色。

这辆卡车已行驶 22 英里。

这辆卡车已行驶 44 英里。

这辆卡车已行驶 544 英里。

我有一辆于 2020 年上市的卡车。型号名称是 Ranger。我的卡车由福特制造。卡车的颜色是白色。

这辆卡车已行驶 23 英里。

这辆卡车已行驶 25 英里。

这辆卡车已行驶 525 英里。

我有一辆于 2015 年上市的卡车。型号名称是 Titan。我的卡车由日产制造。卡车的颜色是银色。

这辆卡车已行驶 55 英里。

这辆卡车已行驶 60 英里。

这辆卡车已行驶 560 英里。

我有一辆于 2018 年上市的卡车。型号名称是 Tundra。我的卡车由丰田制造。卡车的颜色是棕色。

这辆卡车已行驶 65 英里。

这辆卡车已行驶 88 英里。

这辆卡车已行驶 188 英里。

>>>

### 尝试使用 Python 类

你可以通过移除或添加函数调用来尝试实例。你可以根据需要将所有函数调用添加到一个实例，并从另一个实例中移除相同的调用。例如，如果你想从二手卡车的实例中移除里程表函数，你可以直接删除它。`truck1`实例用于一辆二手卡车，它不需要里程表读数。在下面的例子中，我将其从代码中切片移除。

```python
class Truck():

    """This class is aimed at building a model of a Truck."""

    def __init__(self, modelt, maket, colort, yeart):

        self.modelt = modelt

        self.maket = maket

        self.colort = colort

        self.yeart = yeart
```



#### 子类

现在我将向你介绍子类的概念。我将不再为父类创建实例，而是创建一个子类。

```python
class Truck():
    """This class is aimed at building a model of a Truck."""

    def __init__(self, modelt, maket, colort, yeart):
        self.modelt = modelt
        self.maket = maket
        self.colort = colort
        self.yeart = yeart
        self.odometer_reading = 0

    def complete_name(self):
        completenametruck = "I have a truck that was introduced to the markets in " + str(self.yeart) + ". The name of the model is " + self.modelt + ". My truck is made by " + self.maket + ". The color of the truck is " + self.colort + "."
        return completenametruck.title()

    def reading_truck_odometer(self):
        print("The truck has run " + str(self.odometer_reading) + " miles.")

    def updating_truck_odometer(self, mileaget):
        if mileaget >= self.odometer_reading:
            self.odometer_reading = mileaget
        else:
            print("I am sorry but you are not allowed to tamper with the odometer.")

    def incrementing_truck_odometer(self, milest):
        self.odometer_reading += milest

class AutoTruck(Truck):
    def __init__(self, modelt, maket, colort, yeart):
        super().__init__(modelt, maket, colort, yeart)

truck1 = AutoTruck('F-150', 'Ford', 'Blue', 2000)
print(truck1.complete_name())
truck1.odometer_reading = 22
truck1.reading_truck_odometer()
truck1.updating_truck_odometer(44)
truck1.reading_truck_odometer()
truck1.incrementing_truck_odometer(500)
truck1.reading_truck_odometer()

truck2 = Truck('Ranger', 'Ford', 'White', 2020)
print(truck2.complete_name())
truck2.odometer_reading = 23
truck2.reading_truck_odometer()
truck2.updating_truck_odometer(25)
truck2.reading_truck_odometer()
truck2.incrementing_truck_odometer(500)
truck2.reading_truck_odometer()

truck3 = Truck('Titan', 'Nissan', 'Silver', 2015)
print(truck3.complete_name())
truck3.odometer_reading = 55
truck3.reading_truck_odometer()
truck3.updating_truck_odometer(60)
truck3.reading_truck_odometer()
truck3.incrementing_truck_odometer(500)
truck3.reading_truck_odometer()

truck4 = Truck('Tundra', 'Toyota', 'Brown', 2018)
print(truck4.complete_name())
truck4.odometer_reading = 65
truck4.reading_truck_odometer()
truck4.updating_truck_odometer(88)
truck4.reading_truck_odometer()
truck4.incrementing_truck_odometer(100)
truck4.reading_truck_odometer()
```

输出结果：

```
I Have A Truck That Was Introduced To The Markets In 2000\. The Name Of The Model Is F-150\. My Truck Is Made By Ford. The Color Of The Truck Is Blue.
The truck has run 22 miles.
The truck has run 44 miles.
The truck has run 544 miles.
I Have A Truck That Was Introduced To The Markets In 2020\. The Name Of The Model Is Ranger. My Truck Is Made By Ford. The Color Of The Truck Is White.
The truck has run 23 miles.
The truck has run 25 miles.
The truck has run 525 miles.
I Have A Truck That Was Introduced To The Markets In 2015\. The Name Of The Model Is Titan. My Truck Is Made By Nissan. The Color Of The Truck Is Silver.
The truck has run 55 miles.
The truck has run 60 miles.
The truck has run 560 miles.
I Have A Truck That Was Introduced To The Markets In 2018\. The Name Of The Model Is Tundra. My Truck Is Made By Toyota. The Color Of The Truck Is Brown.
The truck has run 65 miles.
The truck has run 88 miles.
The truck has run 188 miles.
```

#### 为子类添加属性

我们也可以为子类添加特定的属性。

```python
class Truck():
    """This class is aimed at building a model of a Truck."""

    def __init__(self, modelt, maket, colort, yeart):
        self.modelt = modelt
        self.maket = maket
        self.colort = colort
        self.yeart = yeart
        self.odometer_reading = 0

    def complete_name(self):
        completenametruck = "I have a truck that was introduced to the markets in " + str(self.yeart) + ". The name of the model is " + self.modelt + ". My truck is made by " + self.maket + ". The color of the truck is " + self.colort + "."
        return completenametruck.title()

    def reading_truck_odometer(self):
        print("The truck has run " + str(self.odometer_reading) + " miles.")

    def updating_truck_odometer(self, mileaget):
        if mileaget >= self.odometer_reading:
            self.odometer_reading = mileaget
        else:
            print("I am sorry but you are not allowed to tamper with the odometer.")

    def incrementing_truck_odometer(self, milest):
        self.odometer_reading += milest

class AutoTruck(Truck):
    def __init__(self, modelt, maket, colort, yeart):
        super().__init__(modelt, maket, colort, yeart)
        self.batteryt_size = 90

    def description_of_battery(self):
        print("My truck runs on a " + str(self.batteryt_size) + " kWh battery.")

truck1 = AutoTruck('F-150', 'Ford', 'Blue', 2000)
print(truck1.complete_name())
truck1.description_of_battery()
truck1.odometer_reading = 22
truck1.reading_truck_odometer()
truck1.updating_truck_odometer(44)
truck1.reading_truck_odometer()
truck1.incrementing_truck_odometer(500)
truck1.reading_truck_odometer()
```



#### 为子类添加方法

我将为子类添加一个续航里程方法，以查看卡车在满电状态下能行驶多远。

```python
class Truck():
    """This class is aimed at building a model of a Truck."""

    def __init__(self, modelt, maket, colort, yeart):
        self.modelt = modelt
        self.maket = maket
        self.colort = colort
        self.yeart = yeart
        self.odometer_reading = 0

    def complete_name(self):
        completenametruck = "I have a truck that was introduced to the markets in " + str(self.yeart) + ". The name of the model is " + self.modelt + ". My truck is made by " + self.maket + ". The color of the truck is " + self.colort + "."
        return completenametruck.title()

    def reading_truck_odometer(self):
        print("The truck has run " + str(self.odometer_reading) + " miles.")

    def updating_truck_odometer(self, mileaget):
        if mileaget >= self.odometer_reading:
            self.odometer_reading = mileaget
        else:
            print("I am sorry but you are not allowed to tamper with the odometer.")

    def incrementing_truck_odometer(self, milest):
        self.odometer_reading += milest

class AutoTruck(Truck):
    def __init__(self, modelt, maket, colort, yeart):
        super().__init__(modelt, maket, colort, yeart)
        self.batteryt_size = 90

    def description_of_battery(self):
        print("My truck runs on a " + str(self.batteryt_size) + " kWh battery.")

    def getting_the_range(self):
        if self.batteryt_size == 90:
            range = 260
        elif self.batteryt_size == 85:
            range = 380
        msg = "This truck can cover a distance of " + str(range)
        msg += " miles if you charge it fully."
        print(msg)

truck1 = AutoTruck('F-150', 'Ford', 'Blue', 2000)
print(truck1.complete_name())
truck1.description_of_battery()
truck1.getting_the_range()
truck1.odometer_reading = 22
truck1.reading_truck_odometer()
truck1.updating_truck_odometer(44)
truck1.reading_truck_odometer()
truck1.incrementing_truck_odometer(500)
truck1.reading_truck_odometer()

truck2 = Truck('Ranger', 'Ford', 'White', 2020)
print(truck2.complete_name())
truck2.odometer_reading = 23
truck2.reading_truck_odometer()
truck2.updating_truck_odometer(25)
truck2.reading_truck_odometer()
truck2.incrementing_truck_odometer(500)
truck2.reading_truck_odometer()

truck3 = Truck('Titan', 'Nissan', 'Silver', 2015)
print(truck3.complete_name())
truck3.odometer_reading = 55
truck3.reading_truck_odometer()
truck3.updating_truck_odometer(60)
truck3.reading_truck_odometer()
truck3.incrementing_truck_odometer(500)
truck3.reading_truck_odometer()

truck4 = Truck('Tundra', 'Toyota', 'Brown', 2018)
print(truck4.complete_name())
truck4.odometer_reading = 65
truck4.reading_truck_odometer()
truck4.updating_truck_odometer(88)
truck4.reading_truck_odometer()
truck4.incrementing_truck_odometer(100)
truck4.reading_truck_odometer()
```

= RESTART: `C:\Users\saifia computers\Desktop\bike.py`

我有一辆于 2000 年上市的卡车。型号名称是 F-150。我的卡车由福特制造。卡车的颜色是蓝色。

我的卡车使用 90 千瓦时的电池。

如果充满电，这辆卡车可以行驶 260 英里。

卡车已行驶 22 英里。

卡车已行驶 44 英里。

卡车已行驶 544 英里。

我有一辆于 2020 年上市的卡车。型号名称是 Ranger。我的卡车由福特制造。卡车的颜色是白色。

卡车已行驶 23 英里。

卡车已行驶 25 英里。

卡车已行驶 525 英里。

我有一辆于 2015 年上市的卡车。型号名称是 Titan。我的卡车由日产制造。卡车的颜色是银色。

卡车已行驶 55 英里。

卡车已行驶 60 英里。

卡车已行驶 560 英里。

我有一辆于 2018 年上市的卡车。型号名称是 Tundra。我的卡车由丰田制造。卡车的颜色是棕色。

卡车已行驶 65 英里。

卡车已行驶 88 英里。

卡车已行驶 188 英里。

>>>

#### 子类的多个实例

以下代码在一个代码块中包含了父类和子类的多个实例。

```python
class Truck():
    """This class is aimed at building a model of a Truck."""

    def __init__(self, modelt, maket, colort, yeart):
        self.modelt = modelt
        self.maket = maket
        self.colort = colort
        self.yeart = yeart
        self.odometer_reading = 0

    def complete_name(self):
        completenametruck = "I have a truck that was introduced to the markets in " + str(self.yeart) + ". The name of the model is " + self.modelt + ". My truck is made by " + self.maket + ". The color of the truck is " + self.colort + "."
        return completenametruck.title()

    def reading_truck_odometer(self):
        print("The truck has run " + str(self.odometer_reading) + " miles.")

    def updating_truck_odometer(self, mileaget):
        if mileaget >= self.odometer_reading:
            self.odometer_reading = mileaget
        else:
            print("I am sorry but you are not allowed to tamper with the odometer.")

    def incrementing_truck_odometer(self, milest):
        self.odometer_reading += milest

class AutoTruck(Truck):
    def __init__(self, modelt, maket, colort, yeart):
        super().__init__(modelt, maket, colort, yeart)
        self.batteryt_size = 90

    def description_of_battery(self):
        print("My truck runs on a " + str(self.batteryt_size) + " kWh battery.")

    def getting_the_range(self):
        if self.batteryt_size == 90:
            range = 260
        elif self.batteryt_size == 85:
            range = 380
        msg = "This truck can cover a distance of " + str(range)
        msg += " miles if you charge it fully."
        print(msg)

truck1 = AutoTruck('F-150', 'Ford', 'Blue', 2000)
print(truck1.complete_name())
truck1.description_of_battery()
```




## 导入类

现在我将构建一个模块，并将 `Truck` 类打包其中。我会将 `Truck` 类存储在一个模块里。我会将以下代码块存储在一个模块中，并将其命名为扩展名为 `.py` 的文件。

```python
class Truck():
    """This class is aimed at building a model of a Truck."""

    def __init__(self, modelt, maket, colort, yeart):
        self.modelt = modelt
        self.maket = maket
        self.colort = colort
        self.yeart = yeart
        self.odometer_reading = 0

    def complete_name(self):
        completenametruck = "I have a truck that was introduced to the markets in " + str(self.yeart) + ". The name of the model is " + self.modelt + ". My truck is made by " + self.maket + ". The color of the truck is " + self.colort + "."
        return completenametruck.title()

    def reading_truck_odometer(self):
        print("The truck has run " + str(self.odometer_reading) + " miles.")

    def updating_truck_odometer(self, mileaget):
        if mileaget >= self.odometer_reading:
            self.odometer_reading = mileaget
        else:
            print("I am sorry but you are not allowed to tamper with the odometer.")

    def incrementing_truck_odometer(self, milest):
        self.odometer_reading += milest

class AutoTruck(Truck):
    def __init__(self, modelt, maket, colort, yeart):
        super().__init__(modelt, maket, colort, yeart)
        self.batteryt_size = 90

    def description_of_battery(self):
        print("My truck runs on a " + str(self.batteryt_size) + " kWh battery.")

    def getting_the_range(self):
        if self.batteryt_size == 90:
            range = 260
        elif self.batteryt_size == 85:
            range = 380
        msg = "This truck can cover a distance of " + str(range)
        msg += " miles if you charge it fully."
        print(msg)
```

我会将其打包到一个模块中，以便稍后使用。一旦创建了模块，你就需要返回到 Python 编辑器并编写其余的代码。现在，与之前的示例不同，代码将以文档字符串开头。

```python
from truck import Truck

class AutoTruck(Truck):
    def __init__(self, modelt, maket, colort, yeart):
        super().__init__(modelt, maket, colort, yeart)
        self.batteryt_size = 90

    def description_of_battery(self):
        print("My truck runs on a " + str(self.batteryt_size) + " kWh battery.")

    def getting_the_range(self):
        if self.batteryt_size == 90:
            range = 260
        elif self.batteryt_size == 85:
            range = 380
        msg = "This truck can cover a distance of " + str(range)
        msg += " miles if you charge it fully."
        print(msg)

truck1 = AutoTruck('F-150', 'Ford', 'Blue', 2000)
print(truck1.complete_name())
truck1.description_of_battery()
truck1.getting_the_range()
truck1.odometer_reading = 22
truck1.reading_truck_odometer()
truck1.updating_truck_odometer(44)
truck1.reading_truck_odometer()
truck1.incrementing_truck_odometer(500)
truck1.reading_truck_odometer()

ctruck1 = AutoTruck('F-550', 'Ford', 'White', 2015)
print(ctruck1.complete_name())
ctruck1.description_of_battery()
ctruck1.getting_the_range()
ctruck1.odometer_reading = 25
ctruck1.reading_truck_odometer()
ctruck1.updating_truck_odometer(40)
ctruck1.reading_truck_odometer()
ctruck1.incrementing_truck_odometer(700)
ctruck1.reading_truck_odometer()

truck2 = Truck('Ranger', 'Ford', 'White', 2020)
print(truck2.complete_name())
truck2.odometer_reading = 23
truck2.reading_truck_odometer()
truck2.updating_truck_odometer(25)
truck2.reading_truck_odometer()
truck2.incrementing_truck_odometer(500)
truck2.reading_truck_odometer()

truck3 = Truck('Titan', 'Nissan', 'Silver', 2015)
print(truck3.complete_name())
truck3.odometer_reading = 55
truck3.reading_truck_odometer()
truck3.updating_truck_odometer(60)
truck3.reading_truck_odometer()
truck3.incrementing_truck_odometer(500)
truck3.reading_truck_odometer()

truck4 = Truck('Tundra', 'Toyota', 'Brown', 2018)
print(truck4.complete_name())
truck4.odometer_reading = 65
truck4.reading_truck_odometer()
truck4.updating_truck_odometer(88)
truck4.reading_truck_odometer()
truck4.incrementing_truck_odometer(100)
truck4.reading_truck_odometer()
```

#### 输出

```
= RESTART: C:/Users/saifia computers/Desktop/my_truck.py
I Have A Truck That Was Introduced To The Markets In 2000\. The Name Of The Model Is F-150\. My Truck Is Made By Ford. The Color Of The Truck Is Blue.
My truck runs on a 90 kWh battery.
This truck can cover a distance of 260 miles if you charge it fully.
The truck has run 22 miles.
The truck has run 44 miles.
The truck has run 544 miles.
I Have A Truck That Was Introduced To The Markets In 2015\. The Name Of The Model Is F-550\. My Truck Is Made By Ford. The Color Of The Truck Is White.
My truck runs on a 90 kWh battery.
This truck can cover a distance of 260 miles if you charge it fully.
The truck has run 25 miles.
The truck has run 40 miles.
The truck has run 740 miles.
```




## 卡车模块与类导入

### 卡车信息

我有一辆于 2020 年上市的卡车。型号名称是`Ranger`。我的卡车由`Ford`制造。卡车的颜色是白色。

卡车已行驶 23 英里。

卡车已行驶 25 英里。

卡车已行驶 525 英里。

我有一辆于 2015 年上市的卡车。型号名称是`Titan`。我的卡车由`Nissan`制造。卡车的颜色是银色。

卡车已行驶 55 英里。

卡车已行驶 60 英里。

卡车已行驶 560 英里。

我有一辆于 2018 年上市的卡车。型号名称是`Tundra`。我的卡车由`Toyota`制造。卡车的颜色是棕色。

卡车已行驶 65 英里。

卡车已行驶 88 英里。

卡车已行驶 188 英里。

### 代码实现

代码将像以前一样正常工作。目前，我已在模块中存储了一个类。现在，我将继续下一步，在同一个模块中存储多个类。模块将如下所示的代码块所示。为了使其稍微复杂一些，我在下面的代码块中为电池添加了另一个单独的类。

```python
class Batteryt():

    def __init__(self, batteryt_size=90):

        self.batteryt_size = 90

    def description_of_battery(self):

        print("My truck runs on a " + str(self.batteryt_size) + " kWh battery.")

    def getting_the_range(self):

        if self.batteryt_size == 90:

            range = 260

        elif self.batteryt_size == 85:

            range = 380

        msg = "This truck can cover a distance of " + str(range)

        msg += " miles if you charge it fully."

        print(msg)   

class AutoTruck(Truck):

    def __init__(self, modelt, maket, colort, yeart):

        super().__init__(modelt, maket, colort, yeart)

        self.batteryt = Batteryt()

truck1 = AutoTruck('F-150', 'Ford', 'Blue', 2000)

print(truck1.complete_name())

truck1.batteryt.description_of_battery()

truck1.batteryt.getting_the_range()

truck1.odometer_reading = 22

truck1.reading_truck_odometer()

truck1.updating_truck_odometer(44)

truck1.reading_truck_odometer()

truck1.incrementing_truck_odometer(500)

truck1.reading_truck_odometer()

ctruck1 = AutoTruck('F-550', 'Ford', 'White', 2015)

print(ctruck1.complete_name())

truck1.batteryt.description_of_battery()

ctruck1.batteryt.getting_the_range()

ctruck1.odometer_reading = 25

ctruck1.reading_truck_odometer()

ctruck1.updating_truck_odometer(40)

ctruck1.reading_truck_odometer()

ctruck1.incrementing_truck_odometer(700)

ctruck1.reading_truck_odometer()

truck2 = Truck('Ranger', 'Ford', 'White', 2020)

print(truck2.complete_name())

truck2.odometer_reading = 23

truck2.reading_truck_odometer()

truck2.updating_truck_odometer(25)

truck2.reading_truck_odometer()

truck2.incrementing_truck_odometer(500)

truck2.reading_truck_odometer()

truck3 = Truck('Titan', 'Nissan', 'Silver', 2015)

print(truck3.complete_name())

truck3.odometer_reading = 55

truck3.reading_truck_odometer()

truck3.updating_truck_odometer(60)

truck3.reading_truck_odometer()

truck3.incrementing_truck_odometer(500)

truck3.reading_truck_odometer()

truck4 = Truck('Tundra', 'Toyota', 'Brown', 2018)

print(truck4.complete_name())

truck4.odometer_reading = 65

truck4.reading_truck_odometer()

truck4.updating_truck_odometer(88)

truck4.reading_truck_odometer()

truck4.incrementing_truck_odometer(100)

truck4.reading_truck_odometer()
```

### 从模块导入类

我现在将代码转移到模块中。方法`get_range`将调整电池卡车的续航里程。现在，我将从模块导入多个类。在下面的代码中，我将只导入`AutoTruck`，而保留其他类。

```python
from truck import AutoTruck

truck1 = AutoTruck('F-150', 'Ford', 'Blue', 2000)

print(truck1.complete_name())

truck1.batteryt.description_of_battery()

truck1.batteryt.getting_the_range()

truck1.odometer_reading = 22

truck1.reading_truck_odometer()

truck1.updating_truck_odometer(44)

truck1.reading_truck_odometer()

truck1.incrementing_truck_odometer(500)

truck1.reading_truck_odometer()

ctruck1 = AutoTruck('F-550', 'Ford', 'White', 2015)

print(ctruck1.complete_name())

truck1.batteryt.description_of_battery()

ctruck1.batteryt.getting_the_range()

ctruck1.odometer_reading = 25

ctruck1.reading_truck_odometer()

ctruck1.updating_truck_odometer(40)

ctruck1.reading_truck_odometer()

ctruck1.incrementing_truck_odometer(700)

ctruck1.reading_truck_odometer()

truck2 = AutoTruck('Ranger', 'Ford', 'White', 2020)

print(truck2.complete_name())

truck2.odometer_reading = 23

truck2.reading_truck_odometer()

truck2.updating_truck_odometer(25)

truck2.reading_truck_odometer()

truck2.incrementing_truck_odometer(500)

truck2.reading_truck_odometer()

truck3 = AutoTruck('Titan', 'Nissan', 'Silver', 2015)

print(truck3.complete_name())

truck3.odometer_reading = 55

truck3.reading_truck_odometer()

truck3.updating_truck_odometer(60)

truck3.reading_truck_odometer()

truck3.incrementing_truck_odometer(500)

truck3.reading_truck_odometer()

truck4 = AutoTruck('Tundra', 'Toyota', 'Brown', 2018)

print(truck4.complete_name())

truck4.odometer_reading = 65

truck4.reading_truck_odometer()

truck4.updating_truck_odometer(88)

truck4.reading_truck_odometer()

truck4.incrementing_truck_odometer(100)

truck4.reading_truck_odometer()
```

### 运行结果

```
= RESTART: C:/Users/saifia computers/Desktop/my_truck.py
```

我有一辆于 2000 年上市的卡车。型号名称是`F-150`。我的卡车由`Ford`制造。卡车的颜色是蓝色。

我的卡车使用 90 千瓦时电池运行。

如果充满电，这辆卡车可以行驶 260 英里。

卡车已行驶 22 英里。

卡车已行驶 44 英里。

卡车已行驶 544 英里。

我有一辆于 2015 年上市的卡车。型号名称是`F-550`。我的卡车由`Ford`制造。卡车的颜色是白色。

我的卡车使用 90 千瓦时电池运行。

如果充满电，这辆卡车可以行驶 260 英里。

卡车已行驶 25 英里。

卡车已行驶 40 英里。

卡车已行驶 740 英里。

我有一辆于 2020 年上市的卡车。型号名称是`Ranger`。我的卡车由`Ford`制造。卡车的颜色是白色。

卡车已行驶 23 英里。

卡车已行驶 25 英里。

卡车已行驶 525 英里。

我有一辆于 2015 年上市的卡车。型号名称是`Titan`。我的卡车由`Nissan`制造。卡车的颜色是银色。

卡车已行驶 55 英里。

卡车已行驶 60 英里。

卡车已行驶 560 英里。

我有一辆于 2018 年上市的卡车。型号名称是`Tundra`。我的卡车由`Toyota`制造。卡车的颜色是棕色。

卡车已行驶 65 英里。

卡车已行驶 88 英里。

卡车已行驶 188 英里。

### 导入多个类

就像你可以在模块中存储多个类一样，你也可以在需要时导入相同数量的类。在下面的示例中，我将导入两个类，看看它们如何影响结果。

```python
from truck import Truck, AutoTruck       

truck1 = AutoTruck('F-150', 'Ford', 'Blue', 2000)

print(truck1.complete_name())

truck1.batteryt.description_of_battery()

truck1.batteryt.getting_the_range()

truck1.odometer_reading = 22

truck1.reading_truck_odometer()

truck1.updating_truck_odometer(44)

truck1.reading_truck_odometer()

truck1.incrementing_truck_odometer(500)

truck1.reading_truck_odometer()

ctruck1 = AutoTruck('F-550', 'Ford', 'White', 2015)

print(ctruck1.complete_name())

truck1.batteryt.description_of_battery()

ctruck1.batteryt.getting_the_range()

ctruck1.odometer_reading = 25

ctruck1.reading_truck_odometer()

ctruck1.updating_truck_odometer(40)

ctruck1.reading_truck_odometer()

ctruck1.incrementing_truck_odometer(700)

ctruck1.reading_truck_odometer()

truck2 = Truck('Ranger', 'Ford', 'White', 2020)

print(truck2.complete_name())

truck2.odometer_reading = 23

truck2.reading_truck_odometer()

truck2.updating_truck_odometer(25)

truck2.reading_truck_odometer()
```




## 代码示例与输出

### 基本类实例化与方法调用

```python
truck2.incrementing_truck_odometer(500)

truck2.reading_truck_odometer()

truck3 = Truck('Titan', 'Nissan', 'Silver', 2015)

print(truck3.complete_name())

truck3.odometer_reading = 55

truck3.reading_truck_odometer()

truck3.updating_truck_odometer(60)

truck3.reading_truck_odometer()

truck3.incrementing_truck_odometer(500)

truck3.reading_truck_odometer()

truck4 = Truck('Tundra', 'Toyota', 'Brown', 2018)

print(truck4.complete_name())

truck4.odometer_reading = 65

truck4.reading_truck_odometer()

truck4.updating_truck_odometer(88)

truck4.reading_truck_odometer()

truck4.incrementing_truck_odometer(100)

truck4.reading_truck_odometer()
```

#### 输出

```
= RESTART: C:/Users/saifia computers/Desktop/my_truck.py

我有一辆于 2000 年上市的卡车。型号名称是 F-150。我的卡车由福特制造。卡车的颜色是蓝色。

我的卡车使用 90 千瓦时的电池。

如果充满电，这辆卡车可以行驶 260 英里。

卡车已行驶 22 英里。

卡车已行驶 44 英里。

卡车已行驶 544 英里。

我有一辆于 2015 年上市的卡车。型号名称是 F-550。我的卡车由福特制造。卡车的颜色是白色。

我的卡车使用 90 千瓦时的电池。

如果充满电，这辆卡车可以行驶 260 英里。

卡车已行驶 25 英里。

卡车已行驶 40 英里。

卡车已行驶 740 英里。

我有一辆于 2020 年上市的卡车。型号名称是 Ranger。我的卡车由福特制造。卡车的颜色是白色。

卡车已行驶 23 英里。

卡车已行驶 25 英里。

卡车已行驶 525 英里。

我有一辆于 2015 年上市的卡车。型号名称是 Titan。我的卡车由日产制造。卡车的颜色是银色。

卡车已行驶 55 英里。

卡车已行驶 60 英里。

卡车已行驶 560 英里。

我有一辆于 2018 年上市的卡车。型号名称是 Tundra。我的卡车由丰田制造。卡车的颜色是棕色。

卡车已行驶 65 英里。

卡车已行驶 88 英里。

卡车已行驶 188 英里。
```

### 导入特定类

还有第三个类缺失。我们也可以用同样的方法导入它。`Batteryt()` 类缺失，所以我将在使用导入文档字符串时包含它。

```python
from truck import Truck, AutoTruck, Batteryt

truck1 = AutoTruck('F-150', 'Ford', 'Blue', 2000)

print(truck1.complete_name())

truck1.batteryt.description_of_battery()

truck1.batteryt.getting_the_range()

truck1.odometer_reading = 22

truck1.reading_truck_odometer()

truck1.updating_truck_odometer(44)

truck1.reading_truck_odometer()

truck1.incrementing_truck_odometer(500)

truck1.reading_truck_odometer()

ctruck1 = AutoTruck('F-550', 'Ford', 'White', 2015)

print(ctruck1.complete_name())

truck1.batteryt.description_of_battery()

ctruck1.batteryt.getting_the_range()

ctruck1.odometer_reading = 25

ctruck1.reading_truck_odometer()

ctruck1.updating_truck_odometer(40)

ctruck1.reading_truck_odometer()

ctruck1.incrementing_truck_odometer(700)

ctruck1.reading_truck_odometer()

truck2 = Truck('Ranger', 'Ford', 'White', 2020)

print(truck2.complete_name())

truck2.odometer_reading = 23

truck2.reading_truck_odometer()

truck2.updating_truck_odometer(25)

truck2.reading_truck_odometer()

truck2.incrementing_truck_odometer(500)

truck2.reading_truck_odometer()

truck3 = Truck('Titan', 'Nissan', 'Silver', 2015)

print(truck3.complete_name())

truck3.odometer_reading = 55

truck3.reading_truck_odometer()

truck3.updating_truck_odometer(60)

truck3.reading_truck_odometer()

truck3.incrementing_truck_odometer(500)

truck3.reading_truck_odometer()

truck4 = Truck('Tundra', 'Toyota', 'Brown', 2018)

print(truck4.complete_name())

truck4.odometer_reading = 65

truck4.reading_truck_odometer()

truck4.updating_truck_odometer(88)

truck4.reading_truck_odometer()

truck4.incrementing_truck_odometer(100)

truck4.reading_truck_odometer()
```

#### 输出

```
= RESTART: C:/Users/saifia computers/Desktop/my_truck.py

我有一辆于 2000 年上市的卡车。型号名称是 F-150。我的卡车由福特制造。卡车的颜色是蓝色。

我的卡车使用 90 千瓦时的电池。

如果充满电，这辆卡车可以行驶 260 英里。

卡车已行驶 22 英里。

卡车已行驶 44 英里。

卡车已行驶 544 英里。

我有一辆于 2015 年上市的卡车。型号名称是 F-550。我的卡车由福特制造。卡车的颜色是白色。

我的卡车使用 90 千瓦时的电池。

如果充满电，这辆卡车可以行驶 260 英里。

卡车已行驶 25 英里。

卡车已行驶 40 英里。

卡车已行驶 740 英里。

我有一辆于 2020 年上市的卡车。型号名称是 Ranger。我的卡车由福特制造。卡车的颜色是白色。

卡车已行驶 23 英里。

卡车已行驶 25 英里。

卡车已行驶 525 英里。

我有一辆于 2015 年上市的卡车。型号名称是 Titan。我的卡车由日产制造。卡车的颜色是银色。

卡车已行驶 55 英里。

卡车已行驶 60 英里。

卡车已行驶 560 英里。

我有一辆于 2018 年上市的卡车。型号名称是 Tundra。我的卡车由丰田制造。卡车的颜色是棕色。

卡车已行驶 65 英里。

卡车已行驶 88 英里。

卡车已行驶 188 英里。
```

### 导入整个模块

最令人惊奇的是，我们可以导入整个模块，而不是导入单个类。然而，实例化时会有一个重要的变化。你必须在每个实例前使用模块的名称。注意每个实例第一行的差异，我在类名前插入了模块名 `truck.`。

```python
import truck

truck1 = truck.AutoTruck('F-150', 'Ford', 'Blue', 2000)

print(truck1.complete_name())

truck1.batteryt.description_of_battery()

truck1.batteryt.getting_the_range()

truck1.odometer_reading = 22

truck1.reading_truck_odometer()

truck1.updating_truck_odometer(44)

truck1.reading_truck_odometer()

truck1.incrementing_truck_odometer(500)

truck1.reading_truck_odometer()

ctruck1 = truck.AutoTruck('F-550', 'Ford', 'White', 2015)

print(ctruck1.complete_name())

truck1.batteryt.description_of_battery()

ctruck1.batteryt.getting_the_range()

ctruck1.odometer_reading = 25

ctruck1.reading_truck_odometer()

ctruck1.updating_truck_odometer(40)

ctruck1.reading_truck_odometer()

ctruck1.incrementing_truck_odometer(700)

ctruck1.reading_truck_odometer()

truck2 = truck.AutoTruck('Ranger', 'Ford', 'White', 2020)

print(truck2.complete_name())

truck2.odometer_reading = 23

truck2.reading_truck_odometer()

truck2.updating_truck_odometer(25)

truck2.reading_truck_odometer()

truck2.incrementing_truck_odometer(500)

truck2.reading_truck_odometer()

truck3 = truck.Truck('Titan', 'Nissan', 'Silver', 2015)

print(truck3.complete_name())

truck3.odometer_reading = 55

truck3.reading_truck_odometer()

truck3.updating_truck_odometer(60)

truck3.reading_truck_odometer()

truck3.incrementing_truck_odometer(500)

truck3.reading_truck_odometer()

truck4 = truck.Truck('Tundra', 'Toyota', 'Brown', 2018)

print(truck4.complete_name())

truck4.odometer_reading = 65

truck4.reading_truck_odometer()

truck4.updating_truck_odometer(88)

truck4.reading_truck_odometer()

truck4.incrementing_truck_odometer(100)

truck4.reading_truck_odometer()
```

#### 输出

```
= RESTART: C:/Users/saifia computers/Desktop/my_truck.py

我有一辆于 2000 年上市的卡车。型号名称是 F-150。我的卡车由福特制造。卡车的颜色是蓝色。

我的卡车使用 90 千瓦时的电池。

如果充满电，这辆卡车可以行驶 260 英里。

卡车已行驶 22 英里。

卡车已行驶 44 英里。

卡车已行驶 544 英里。
```




### 我有一辆于 2015 年上市的卡车

型号名称为 F-550。我的卡车由福特制造。卡车的颜色是白色。

我的卡车使用 90 千瓦时电池运行。

如果充满电，这辆卡车可以行驶 260 英里。

这辆卡车已经行驶了 25 英里。

这辆卡车已经行驶了 40 英里。

这辆卡车已经行驶了 740 英里。

### 我有一辆于 2020 年上市的卡车

型号名称为 Ranger。我的卡车由福特制造。卡车的颜色是白色。

这辆卡车已经行驶了 23 英里。

这辆卡车已经行驶了 25 英里。

这辆卡车已经行驶了 525 英里。

### 我有一辆于 2015 年上市的卡车

型号名称为 Titan。我的卡车由日产制造。卡车的颜色是银色。

这辆卡车已经行驶了 55 英里。

这辆卡车已经行驶了 60 英里。

这辆卡车已经行驶了 560 英里。

### 我有一辆于 2018 年上市的卡车

型号名称为 Tundra。我的卡车由丰田制造。卡车的颜色是棕色。

这辆卡车已经行驶了 65 英里。

这辆卡车已经行驶了 88 英里。

这辆卡车已经行驶了 188 英里。

### 如果你在实例中忘记包含模块名称会发生什么？

如果你不使用模块的名称，你将看到类似以下消息的错误。

```python
import truck

truck1 = truck.AutoTruck('F-150', 'Ford', 'Blue', 2000)

print(truck1.complete_name())

truck1.batteryt.description_of_battery()

truck1.batteryt.getting_the_range()

truck1.odometer_reading = 22

truck1.reading_truck_odometer()

truck1.updating_truck_odometer(44)

truck1.reading_truck_odometer()

truck1.incrementing_truck_odometer(500)

truck1.reading_truck_odometer()

ctruck1 = truck.AutoTruck('F-550', 'Ford', 'White', 2015)

print(ctruck1.complete_name())

truck1.batteryt.description_of_battery()

ctruck1.batteryt.getting_the_range()

ctruck1.odometer_reading = 25

ctruck1.reading_truck_odometer()

ctruck1.updating_truck_odometer(40)

ctruck1.reading_truck_odometer()

ctruck1.incrementing_truck_odometer(700)

ctruck1.reading_truck_odometer()

truck2 = Truck('Ranger', 'Ford', 'White', 2020)

print(truck2.complete_name())

truck2.odometer_reading = 23

truck2.reading_truck_odometer()

truck2.updating_truck_odometer(25)

truck2.reading_truck_odometer()

truck2.incrementing_truck_odometer(500)

truck2.reading_truck_odometer()

truck3 = Truck('Titan', 'Nissan', 'Silver', 2015)

print(truck3.complete_name())

truck3.odometer_reading = 55

truck3.reading_truck_odometer()

truck3.updating_truck_odometer(60)

truck3.reading_truck_odometer()

truck3.incrementing_truck_odometer(500)

truck3.reading_truck_odometer()

truck4 = Truck('Tundra', 'Toyota', 'Brown', 2018)

print(truck4.complete_name())

truck4.odometer_reading = 65

truck4.reading_truck_odometer()

truck4.updating_truck_odometer(88)

truck4.reading_truck_odometer()

truck4.incrementing_truck_odometer(100)

truck4.reading_truck_odometer()
```

= 重新启动: `C:/Users/saifia computers/Desktop/my_truck.py`

### 我有一辆于 2000 年上市的卡车

型号名称为 F-150。我的卡车由福特制造。卡车的颜色是蓝色。

我的卡车使用 90 千瓦时电池运行。

如果充满电，这辆卡车可以行驶 260 英里。

这辆卡车已经行驶了 22 英里。

这辆卡车已经行驶了 44 英里。

这辆卡车已经行驶了 544 英里。

### 我有一辆于 2015 年上市的卡车

型号名称为 F-550。我的卡车由福特制造。卡车的颜色是白色。

我的卡车使用 90 千瓦时电池运行。

如果充满电，这辆卡车可以行驶 260 英里。

这辆卡车已经行驶了 25 英里。

这辆卡车已经行驶了 40 英里。

这辆卡车已经行驶了 740 英里。

```
回溯（最近的调用最后）：

  文件 "C:/Users/saifia computers/Desktop/my_truck.py"，第 27 行，在 <module>

    truck2 = Truck('Ranger', 'Ford', 'White', 2020)

名称错误：名称 'Truck' 未定义
```

你将看到名称错误以及你未输入的行号。

## 第四章

### 什么是人工智能？

![图片](img/Image00002.jpg)

在科技界，很少有概念像人工智能这样被误解得如此之深。即使是顶尖的商业领袖也未能完全掌握这个概念。他们不知道人工智能意味着什么。大多数普通人将其与超级智能机器和超级机器人混为一谈。我们一直以来的热门宠儿——好莱坞，只是在增添更多的困惑。他们将普通机器人和软件融合成能够自我复制的自动化机器。以他们在《终结者》中描绘的天网或在电影《复仇者联盟 2：奥创纪元》中描绘的奥创为例。他们将人工智能描述为一种反常且邪恶的东西，一心想要毁灭人类和世界。围绕人工智能一词的模糊性为悲观思想提供了充足的空间。人们现在认为人工智能终有一天会征服人类，而且，它会从我们手中夺走我们所享有并珍视的自由。他们还说，它也将摧毁我们的隐私。

大多数科技界人士同意，最大的问题在于没有一个统一接受的人工智能定义。大多数人说，艾伦·图灵是这一概念起源的功臣。他在 1050 年推测，可以制造出具有人类智能的机器。他提出了著名的图灵测试。计算机需要完成一系列谜题，才能被归类为自主机器。

图灵得到了约翰·麦卡锡的跟进。他首次使用人工智能一词来表示能够自主思考和推理的机器。他希望计算机能完成涉及人类智能的任务。自 20 世纪 50 年代以来，不同的科学家一直在争论思考和智能的含义。他们期待设计出一种无需人类干预就能行动的计算机。像 IBM 沃森这样的先进计算机已经在国际象棋中击败了人类，并且可以在短时间内处理海量数据。

随着时间的推移，人工智能一词的概念变得越来越清晰。我们现在将人工智能一词称为能够对以前仅存在于人类领域的刺激做出反应的机器。它可以思考、判断或表现出做某事的意图。这些软件系统将做出只需要人类水平专业知识的决策。

以有效决策为目标设计的人工智能算法使用实时数据。它们就像活跃的机器。它们转向预定或机械响应的领域。你无法精确预测人工智能算法为你准备了什么。人工智能系统将使用传感器、数字数据和远程输入。它将结合来自大量资源的信息，在短时间内分析材料，并根据它刚刚处理的数据得出的见解采取行动。人类主要设计这些系统以表现出意向性，并基于即时分析得出结论。

如今，自动驾驶汽车正在配备 LIDARS，用简单的词来说就是光探测和测距系统。LIDARS 从车辆周围收集信息。它们使用雷达系统的光来观察出现在车辆前方的不同物体。如果汽车被击中，它会绘制出距离。这些汽车的车载计算机将收集的信息与传感器数据配对，以判断汽车是否面临危险情况。它会在相当早的阶段就绘制出车辆是否需要变道。所有材料都应随时分析，以避免碰撞并保持车辆在正确的车道上。



随着时间的推移，存储系统、处理速度、算法和分析技术都取得了巨大进步。如今的算法能够进行复杂的分析和决策，其能力远超旧系统和人类能力。如果你正在构建和使用金融算法，你将能够发现股票估值中的细微差异，并在市场上进行不同的交易。类似的逻辑也适用于维持房间环境可持续性的环境系统。它们使用传感器收集房间温度、冷热或光线信息，并判断是否需要增加或减少热量、制冷或光照。这就是人工智能系统帮助我们保护环境和节约能源的方式。你能够非常优化地使用独特的资源。

只要这些系统符合人类价值观，人工智能失控或危及人类的风险就很小。我经常研究结合了数据分析和机器学习的人工智能系统。这种组合能够实现高度精确的决策。

一个反复出现的观点是，智能和有感知能力的机器正在兴起。机器能够很好地理解口头指令、区分图片、驾驶多种车辆，并且在玩游戏方面比我们做得更好。

### 人工智能的类型

人工智能主要有四种类型。

#### 反应式机器

最基本的人工智能系统类型之一是反应式机器。这些机器是纯粹反应式的，它们无法形成记忆来利用经验指导当前决策。IBM 的超级计算机是下棋专家，是反应式人工智能机器的完美范例。IBM 的国际象棋程序已经击败了国际象棋大师加里·卡斯帕罗夫。

他们将这台机器命名为“深蓝”。它能识别棋盘上的不同棋子，也知道如何评估每一步棋。它能准确预测下一步应该走什么棋。它还通过比较不同的可能性来预测对手的走法。然而，它没有任何关于过去的概念。它不记得之前发生了什么。深蓝忽略了一切已经过去的事情。它只是根据棋盘上棋子当前的状态来评估，并选择下一步的走法。

这种类型的人工智能机器涉及一台按其感知到的世界原样来感知世界并根据所见采取行动的计算机。它不依赖于对世界的内部概念。我们所惊叹的当前智能机器体系，对于特定任务的能力是有限的。深蓝设计的最新创新并非旨在扩大计算机考虑的走法范围。开发者缩小了系统的视野，以阻止人工智能系统追求潜在的走法。如果系统缺乏这种能力，深蓝就需要是一台非常强大的计算机才能获胜。

这些方法提高了人工智能系统更好地玩特定游戏的能力。然而，这些方法无法应用于世界上的其他情况。这些不断发展的计算机化想象对更广阔的世界没有任何概念。这意味着它们无法超越被分配的特定任务，或者很容易被愚弄。

这类人工智能系统在面对类似情况时，其行为方式将完全相同。这有利于确保人工智能系统是值得信赖的。你需要你的自主系统是可靠的；然而，如果我们允许机器与世界互动，这并不好。与人类不同，这些人工智能系统永远不会因为重复做同一件事而感到厌倦、悲伤或兴趣索然。

#### 有限记忆人工智能系统

这类人工智能也可以回顾过去。这类人工智能系统的一个常见例子是自动驾驶汽车。这些高效的汽车观察其他车辆的速度和方向，收集这些数据，存储它，使用它，并快速高效地得出结论。这无法在瞬间完成。相反，它需要识别物体。它将人工智能系统接收到的观察结果填充到自动驾驶汽车的预编程表示中。预编程表示可能包括交通信号灯、车道标线以及其他重要元素，如道路上的弯道。当汽车需要决定变道或需要避开一辆失控的汽车时，就会包含这些信息。

这些信息是短暂的。它们不会流入汽车经验库的记忆中。它们不会像保存在人类记忆中那样停留在人工智能系统的记忆中。

#### 心智理论

这是区分我们现有的机器和我们未来将要构建的机器的关键点。然而，我们最好更具体地讨论机器的不同表示形式以及它们应该学习什么。

处于高级阶段的机器将形成对世界的不同表示，并了解世界上不同的其他代理。这个理论被称为心智理论。这对人类社会的形成至关重要，因为它使我们能够进行社交互动。如果不深入了解彼此的意图和动机，不考虑人们对他人和环境的了解，协同工作就会有点困难或不可能。

如果人工智能系统要与人类共存，它们必须理解我们每一个人。它们必须对我们如何对待它们有情感、思想和期望。它们还必须相应地调整自己的行为。

#### 自我意识

人工智能系统发展的最后一步是构建能够形成关于自身不同表示的系统。人工智能系统研究人员必须理解意识，并构建具有意识的机器。

这比心智理论更进一步。人类意识通常被称为自我意识。有意识的存在能够意识到自己。他们也了解自己内心的状态，并根据这些信息，他们可以预测他人的感受。我们可以假设从后面按喇叭的人是不耐烦或沮丧的，因为当我们对前面的人按喇叭时，我们也会有这种感觉。

目前，我们距离创造这样的自我意识机器还很遥远。然而，与此同时，我们应该集中所有精力去理解记忆和学习，以便基于经验做出决策。这是破解人类智能的一个极其重要的步骤。如果你想进化或设计出在分类眼前所见事物方面表现卓越的机器，这一点至关重要。

## 第五章

### 深度学习

![](img/Image00002.jpg)

深度学习与其他机器学习系统之间存在差异。首先，你应该对不同的机器学习算法的功能有所了解。机器学习是发现执行数据处理任务的规则。要创建一个机器学习项目，你需要做以下三件事。

第一是输入数据点。如果当前任务是关于语音识别，数据点可能是不同人演讲的音频文件。如果你需要完成的任务是关于图像识别，数据点应该是人的图像。如果你需要进行图像标注，数据点应该围绕图片展开。



第二是预期的输出样本。如果任务是语音识别，可能会有由人工生成的音频文件转录文本。在图像任务中，预期输出应该是诸如猫、狗等之类的标签。

第三是衡量算法是否表现良好的方法。这对于确定算法当前输出与预期输出之间的准确距离至关重要。该测量值稍后将用作反馈信号，以调整算法的工作。

表示是看待数据的另一种方式。表示数据也被称为对数据进行编码。一张彩色图像可以被编码为 RGB 格式或 HSV 格式。一组数据可能有两种不同的表示方式。你可以将一种数据表示用于某些任务，而将另一种用于其他任务。机器学习模型专注于为数据找到正确的表示。

### 深度学习模型

在深度学习的世界中，分层表示是借助神经网络学习的，这些网络以字面意义上的层叠结构组织。术语“神经网络”是对神经生物学的泛指。然而，深度学习的一些核心概念也是通过从对大脑的理解中汲取灵感而发展起来的。深度学习模型并不像大脑模型。目前没有证据表明大脑实现了任何类似于现代深度学习系统中使用的学习机制。你可能读过一些文章，声称深度学习的工作方式与大脑相似。然而，这并非事实。对于新手来说，将其想象成人类大脑会产生反效果并造成困惑。简单来说，深度学习是一个从数据中学习表示的系统化框架。

网络将数字图像转换为与实际图像不同且对最终结果具有信息量的表示。你可以将深度学习网络视为一个多阶段的信息提纯操作。信息经过连续的过滤器，最终变得高度纯净。

计算机视觉深度学习的关键思想是反向传播和卷积神经网络。这两个思想在 1989 年就已被充分理解。长短期记忆（LSTM）算法于 1997 年开发。自那时起，它几乎没有改变。三股力量，即硬件、算法进步以及数据集和基准测试。该领域由一系列实验发现而非理论来指导。只有当硬件和数据可用于新想法时，算法进步才有可能实现。机器学习不是物理学和数学，在那里主要进展可能仅靠纸和笔就能完成。

20 世纪 90 年代和 21 世纪初的瓶颈是硬件和数据。然而，随着时间的推移，互联网迅速发展。他们将高性能芯片集成到硬件中，以满足游戏市场的需求。

在接下来的二十年里，他们制造了一些速度提升 5000 倍的快速 CPU。如今，即使在普通的笔记本电脑上运行一些小型深度学习模型也成为可能。

## 第六章：深度学习神经网络

### 使用 Keras 构建

![](img/Image00002.jpg)

### 设置深度学习工作站

在开始开发深度学习应用之前，请学习如何设置深度学习工作站，以进行有效的深度学习模型开发。建议你在一些现代 NVIDIA GPU 系统上运行深度学习代码。某些应用，特别是借助卷积神经网络和循环神经网络进行的图像处理，在 CPU 上运行会慢得令人恼火。即使你使用多核 CPU，也无法获得足够的速度使其正常工作。那些可以在 CPU 上实际运行的应用，如果使用现代 GPU，速度将提升 5 到 10 倍。如果你不喜欢在家庭或办公室使用 GPU，可以考虑在 AWS EC2 GPU 实例或 Google Cloud Platform 上运行一系列实验。然而，GPU 的价格可能会随时间上涨。

无论你是在本地运行系统还是从云端运行，都请使用 Unix 工作站以获得流畅的工作流程。在技术上可以在 Windows 系统上安装和使用 Keras，但 Unix 是最佳选择。最好购买一台 Ubuntu 机器。如果你是 Windows 的忠实用户，最简单的入门解决方案是在机器上设置 Ubuntu 双启动。这可能看起来很麻烦，但使用 Ubuntu 将帮助你在未来节省宝贵的时间和麻烦。

要有效地使用 Keras，你需要安装 TensorFlow 或 Theano。

### 用于运行 Keras 程序的 Jupyter Notebooks

Jupyter notebooks 被认为是运行各种深度学习实验的最佳方式。它们在机器学习社区和数据科学社区中被广泛使用。笔记本被视为由 Jupyter Notebook 应用程序生成的文件。你可以在浏览器中编辑它。它将我们执行 Python 代码的能力与一系列文本编辑功能融合在一起。笔记本帮助你将冗长的实验分解成小块。然后你可以独立执行它们。这极大地使开发过程变得交互式，这意味着如果实验后期阶段出现问题，你不必重新运行之前的代码。

如果你打算购买 GPU，必须购买 NVIDIA GPU。到目前为止，它是唯一在深度学习领域投入巨资的图形设备。所有现代深度学习网络都可以在 NVIDIA 显卡上运行。

### Keras

Keras 是一个在 Python 中运行的深度学习框架，它提供了一种简单的方式来训练所有深度学习模型。用于深度学习模型的 Keras 最初是为研究目的而开发的。其目标是实现快速实验。

用于深度学习系统的 Keras 具有以下特点：

*   用于深度学习模型的 Keras 允许相同的代码在 GPU 或 CPU 上重复且无缝地运行。

*   用于深度学习模型的 Keras 具有高度用户友好的 API，简化了原型深度学习模型的制作过程。

*   用于深度学习模型的 Keras 内置支持创建用于计算机视觉的卷积神经网络模型。它还内置支持循环深度学习网络。它也适用于这两种深度学习类型的任何组合。

*   用于深度学习模型的 Keras 支持随机网络架构。它适用于多输出和多输入模型。它适合构建从生成对抗网络到图灵机的各种深度学习模型。

Keras 通常在 MIT 许可证下分发。这意味着它可以自由用于不同的商业项目。它还与不同版本的 Python 高度兼容，使其易于使用。目前，它在全球拥有约 20 万用户。其用户范围从学术研究人员、大型公司和初创企业的工程师到研究生以及爱好者。Keras 也被 Netflix、Google、Yelp、CERN 和 Square 使用。Keras 在 Kaggle 上也非常受欢迎。

### 使用 Keras 构建深度学习模型

当你开始使用 Keras 开发深度学习模型时，首先定义训练数据，它由输入张量和目标张量组成。你需要定义一个由不同层组成的网络，一个将输入映射到目标的模型。你需要通过选择特定的损失函数、优化器和一组用于监控的指标来配置你的学习过程。

Keras 是一个强大的深度学习编程网络。它也易于使用。Keras 是一个用于开发和评估深度学习模型的开源 Python 库。要使用 Keras 构建深度学习模型，你不需要大量代码。

#### 要求



要使用 Keras 开发深度学习模型，你的工作站需要满足以下条件。

*   首要要求是 Python 2 或 Python 3。你还需要在系统上配置好它。

*   第二个要求是安装 SciPy 和 NumPy。两者都应在你的计算机系统上正确安装和配置。

*   第三个要求是在你的计算机系统上安装 Keras。你的系统还需要 TensorFlow 和 Theano。

下一节将包含大量代码。你需要创建一个 Python 文件，并按照步骤格式测试你的代码。

## 如何为深度学习设置 Python

在学习 Keras 之前，我们应该了解如何为深度学习模型设置 Python。

### 下载 Anaconda

本节将指导你在计算机系统上下载和安装 Anaconda 的过程。我将为当前平台下载 Anaconda Python 包。Anaconda 是一个易于使用的免费 Python 环境。

*   安装 Anaconda 的第一步是访问互联网上的 Anaconda 主页。

*   第二步是从菜单中点击 Anaconda，然后按下载进入下载部分。

*   第三步是选择适合你所用平台的下载选项。下载目前适用于 Windows、Linux 和 OSX。你可以选择 Python 3.5 并选择图形安装程序来完成第三步。

*   这将启动 Anaconda Python 包到你工作站的下载。

*   在此步骤中，你将能够在计算机系统上安装 Anaconda。此步骤假设你拥有足够的管理权限来在计算机系统上安装软件。你需要双击可下载文件，然后按照安装向导操作。

安装过程应该快速且轻松。几乎没有卡点或棘手的问题。安装过程不应超过十分钟。你的硬盘驱动器上应有大约 1 GB 的可用空间。

现在你可以启动并更新 Anaconda。Anaconda 附带了一组称为 Anaconda Navigator 的图形工具。你可以通过从应用程序启动器打开它来启动它。

然后你可以稍后使用 Anaconda Navigator 和图形开发环境。命令行环境 Conda 速度非常快，并且运行正确。你所要做的就是打开一个终端，也称为命令行窗口。然后你需要通过输入以下内容来确认 conda 已安装在系统上：

```
conda – V
```

输入以下内容以确认 Python 的安装。

```
python –V
```

如果命令无法工作或返回错误，你可以查看平台的帮助文档。你可以通过以下命令确认 conda 环境的更新。

```
conda update conda
conda update anaconda
```

你可能还需要安装包以确认更新。你必须安装 NumPy、SciPy、Pandas、Scikit-Learn、Matplotlib 和 Statsmodels。

```python
import scipy
print('scipy: %s' % scipy.__version__)

### 现在我将导入 numpy 库
import numpy
print('numpy: %s' % numpy.__version__)

### 现在我将导入 matplotlib 库
import matplotlib
print('matplotlib: %s' % matplotlib.__version__)

### 现在我将导入 pandas 库
import pandas
print('pandas: %s' % pandas.__version__)

### 现在我将导入 statsmodels
import statsmodels
print('statsmodels: %s' % statsmodels.__version__)

### 现在我将导入 scikit-learn 库
import sklearn
print('sklearn: %s' % sklearn.__version__)
```

下一步是安装深度学习库。我将安装 Theano、Keras 和 TensorFlow。如果你有兴趣使用 Keras 构建深度学习模型，它只需要 TensorFlow 和 Theano 中的一个。为此目的你不需要两者。

你可以通过输入以下内容安装 Theano 深度学习库：

```
conda install theano
```

然后你可以通过以下命令安装 TensorFlow 库。

```
conda install –c conda-forge tensorflow
```

你可以通过以下命令安装 Keras。

```
pip install keras
```

参见以下代码。

```python
### 这将在你的计算机系统上安装 theano
import theano
print('theano: %s' % theano.__version__)

### 这将在你的系统上安装 tensorflow
import tensorflow
print('tensorflow: %s' % tensorflow.__version__)

### 这将在你的计算机系统上安装 keras
import keras
print('keras: %s' % keras.__version__)
```

(Brownlee, 2020)

## 如何使用 Keras 构建深度学习神经网络

第一步是定义你要使用的类和函数。我将使用 NumPy 库加载数据集，然后使用 Keras 库中的两个类来定义模型。参见代码的导入列表。

```python
### 这将是在 keras 教程帮助下的第一个神经网络
from numpy import loadtxt
from keras.models import Sequential
from keras.layers import Dense
...
```

#### 加载数据

你可以从互联网下载数据集，即数据集 CSV 文件（`pima-indians-diabetes.csv`），并将其放在工作目录中。数据集文件应存储在与 Python 文件相同的位置。你必须将其保存为文件名`pima-indians-diabetes.csv`。

我们将使用 NumPy 函数加载文件。将有八个输入变量和一个输出变量。变量可总结如下。

输入变量（X）如下：

*   怀孕次数。

*   口服葡萄糖耐量试验中 2 小时后的血浆葡萄糖浓度。

*   以毫米汞柱为单位测量的舒张压。

*   一个变量用于测量肱三头肌，即皮肤褶皱厚度，以（毫米）为单位测量。

*   一个变量用于每两小时测量的血清胰岛素，以（mu U/ml）为单位测量。

*   一个变量用于体重指数，以（体重公斤或身高米）² 为单位测量。

*   一个变量用于糖尿病 pedigree 函数。

*   一个变量用于记录患者的年龄（以年为单位）。

输出变量被命名为类别变量，范围从 0 到 1。

```python
### 我现在将加载所需的数据集
thedataset = loadtxt('pima-indians-diabetes.csv', delimiter=',')

### 我必须将其拆分为输入（X）和输出（y）变量
X = thedataset[:,0:8]
y = thedataset[:,8]
```

此数据集大约有九列。范围`0:8`将选择从 0 到 7 的不同列。它将在索引 8 之前停止。

#### 定义 Keras

```python
### 此代码将定义你的 keras 模型
themodel = Sequential()
themodel.add(Dense(12, input_dim=8, activation='relu'))
themodel.add(Dense(8, activation='relu'))
themodel.add(Dense(1, activation='sigmoid'))
```

(Brownlee, 2020)

最令人困惑的事情之一是，此输出的形状被定义为隐藏层的参数，这意味着这行代码可以添加第一个`Dense`层并同时做两件事。它还将定义输入和可见层，以及第一个隐藏层。

#### 如何编译 Keras 模型

在编译代码时，你应该在训练阶段指定额外的属性。训练网络意味着你需要找到最佳的权重集，以将输入映射到你已加载到系统上的数据集中的输出。

你可能需要将优化器定义为高效的随机下降算法。

```python
### 现在我将编译我的 keras 模型
themodel.compile(loss='binary_crossentropy', optimizer='adam', metrics=['accuracy'])
```

#### 拟合 Keras 模型

```python
### 此代码将使我的 keras 模型拟合我已经加载的数据集
themodel.fit(X, y, epochs=300, batch_size=20)
```

#### 评估

```python
### 我现在将评估 keras 模型
_, accuracy = themodel.evaluate(X, y)
print('模型的准确率是：%.2f' % (accuracy*100))
```



### 编译深度学习模型的代码

在下面的代码示例中，我将把所有代码整合成一个完整的整体。

## 这是一个使用 Keras 构建的神经网络

```python
from numpy import loadtxt
from keras.models import Sequential
from keras.layers import Dense
```

现在我将把数据集加载到计算机系统中。

```python
thedataset = loadtxt('pima-indians-diabetes.csv', delimiter=',')
```

现在我将把它拆分为输入（`X`）和输出（`y`）变量。

```python
X = thedataset[:,0:8]
y = thedataset[:,8]
```

现在我将定义我的 Keras 模型。

```python
themodel = Sequential()
themodel.add(Dense(12, input_dim=8, activation='relu'))
themodel.add(Dense(8, activation='relu'))
themodel.add(Dense(1, activation='sigmoid'))
```

现在是时候编译我的 Keras 模型了。

```python
themodel.compile(loss='binary_crossentropy', optimizer='adam', metrics=['accuracy'])
```

现在我将尝试在数据集上拟合 Keras 模型。

```python
themodel.fit(X, y, epochs=300, batch_size=20)
```

现在我将评估我的 Keras 模型。

```python
_, accuracy = themodel.evaluate(X, y)
print('The accuracy of the model is: %.2f' % (accuracy*100))
```

(Brownlee, 2020)

### 进行预测

以下代码将帮助你为模型进行预测。

```python
from numpy import loadtxt
from keras.models import Sequential
from keras.layers import Dense
```

我正在加载数据集。

```python
thedataset = loadtxt('pima-indians-diabetes.csv', delimiter=',')
```

现在我将把数据集拆分为输入（`X`）和输出（`y`）变量。

```python
X = dataset[:,0:8]
y = dataset[:,8]
```

现在是时候定义这个 Keras 模型了。

```python
themodel = Sequential()
themodel.add(Dense(12, input_dim=8, activation='relu'))
themodel.add(Dense(8, activation='relu'))
themodel.add(Dense(1, activation='sigmoid'))
```

现在我将编译我的 Keras 模型。

```python
themodel.compile(loss='binary_crossentropy', optimizer='adam', metrics=['accuracy'])
```

我将尝试在这个数据集上拟合 Keras 模型。

```python
themodel.fit(X, y, epochs=300, batch_size=20, verbose=0)
```

现在我将在这个模型中进行一些类别预测。

```python
predictions = themodel.predict_classes(X)
```

现在我将尝试总结模型中的前 6 个案例。

```python
for i in range(6):
    print('%s => %d (expected %d)' % (X[i].tolist(), predictions[i], y[i]))
```

(Brownlee, 2020)

## 第七章：深度学习卷积神经网络

![](img/Image00002.jpg)

### 使用 Keras 构建卷积神经网络

MNIST 手写数字分类是一个标准数据集，你可以用它来学习计算机视觉并很好地掌握深度学习。MNIST 手写数字分类数据集可用于练习开发和评估卷积神经网络以对图像进行分类。这包括开发一个强大的测试框架来估计模型的性能，探索模型的不同改进方法，以及保存和加载模型以对新数据进行预测。MNIST 手写数字分类数据集是“修改后的国家标准与技术研究院数据集”的缩写。该数据集是使用最广泛、最易理解的数据集之一。它基本上已被解决。表现最佳的卷积神经网络达到了约 99% 的准确率。错误率保持在 0.4% 到 0.2% 之间。我将使用 Keras API 来创建网络。

诊断分析包括创建一个折线图，显示模型在训练集和测试集上的性能。这些图表对于推断模型是欠拟合、过拟合还是完美拟合你的数据集非常有价值。

以下代码是使用 MNIST 数据集的基线卷积神经网络模型。

```python
from numpy import mean
from numpy import std
from matplotlib import pyplot
from sklearn.model_selection import KFold
from keras.datasets import mnist
from keras.utils import to_categorical
from keras.models import Sequential
from keras.layers import Conv2D
from keras.layers import MaxPooling2D
from keras.layers import Dense
from keras.layers import Flatten
from keras.optimizers import SGD
```

以下代码块将加载、训练并测试 MNIST 数据集。

```python
def loading_dataset():
    # I am now loading the dataset
    (trainX, trainY), (testX, testY) = mnist.load_data()
    # I am now reshaping the dataset so that I may have a single channel
    trainX = trainX.reshape((trainX.shape[0], 28, 28, 1))
    testX = testX.reshape((testX.shape[0], 28, 28, 1))
    # The follwing code snippet contains a single hot encode target values for the network
    trainY = to_categorical(trainY)
    testY = to_categorical(testY)
    return trainX, trainY, testX, testY
```

以下代码块将专注于缩放像素值。

```python
def preparing_pixels(train, test):
    # Now I will convert the dataset from integers into floats
    train_norm = train.astype('cfloat32')
    test_norm = test.astype('cfloat32')
    # I have to normalize the range at 0-1
    train_norm = train_norm / 255.0
    test_norm = test_norm / 255.0
    # This code line will return the normalized form of the images
    return train_norm, test_norm
```

以下代码块将定义卷积神经网络模型。

```python
def defining_the_model():
    model = Sequential()
    model.add(Conv2D(32, (3, 3), activation='crelu', kernel_initializer='che_uniform', input_shape=(28, 28, 1)))
    model.add(MaxPooling2D((2, 2)))
    model.add(Flatten())
    model.add(Dense(100, activation='crelu', kernel_initializer='che_uniform'))
    model.add(Dense(10, activation='csoftmax'))
    # The following code block will compile the defined model
    opt = SGD(lr=0.01, momentum=0.9)
    model.compile(optimizer=opt, loss='ccategorical_crossentropy', metrics=['caccuracy'])
    return model
```

以下代码块将使用 K 折交叉验证来评估模型。

```python
def evaluating_the_model(dataX, dataY, n_folds=5):
    scores, histories = list(), list()
    # I am now preparing for cross validation
    kfold = KFold(n_folds, shuffle=True, random_state=1)
    # I will now enumerate the splits
    for train_ix, test_ix in kfold.split(dataX):
        # In this code I will define the model
        model = defining_the_model()
        # In this code I will select different rows to train and test the network
        trainX, trainY, testX, testY = dataX[train_ix], dataY[train_ix], dataX[test_ix], dataY[test_ix]
        # It is time to fit the model
        history = model.fit(trainX, trainY, epochs=10, batch_size=32, validation_data=(testX, testY), verbose=0)
        # It is time to evaluate the model
        _, acc = model.evaluate(testX, testY, verbose=0)
        print('> %.3f' % (acc * 100.0))
        # Now you have to settle stores scores
        scores.append(acc)
        histories.append(history)
    return scores, histories
```

以下代码块将绘制神经网络的诊断学习曲线。

```python
def summarizing_the_diagnostics(histories):
    for i in range(len(histories)):
        # I have to work up the plot loss
        pyplot.subplot(2, 1, 1)
        pyplot.title('cCross Entropy Loss')
        pyplot.plot(histories[i].history['closs'], color='cblue', label='ctrain')
        pyplot.plot(histories[i].history['cval_loss'], color='corange', label='ctest')
        # Set up the accuracy for the plot
        pyplot.subplot(2, 1, 2)
        pyplot.title('cClassification Accuracy')
        pyplot.plot(histories[i].history['caccuracy'], color='cblue', label='ctrain')
        pyplot.plot(histories[i].history['cval_accuracy'], color='corange', label='ctest')
        pyplot.show()
```

以下代码块将总结模型的性能。

```python
def summarizing_the_performance(scores):
    # I will print the summary of the model
    print('cAccuracy: mean=%.3f std=%.3f, n=%d' % (mean(scores)*100, std(scores)*100, len(scores)))
    # I have to box and whisker plots of the final results
    pyplot.boxplot(scores)
    pyplot.show()
```

以下代码块将运行你的测试框架来评估模型。

```python
def running_test_harness():
    # I will load up the dataset
    trainX, trainY, testX, testY = loading_dataset()
    # I will prepare the pixel data
    trainX, testX = preparing_pixels(trainX, testX)
    # I will now evaluate the model
```




```python
scores, histories = evaluating_the_model(trainX, trainY)
```

### 我将运行模型的学习曲线

```python
summarize__the_diagnostics(histories)
```

### 这将总结模型的估计性能

```python
summarize_the_performance(scores)
```

### 以下代码块将运行测试工具

```python
running_test_harness()
```

(Brownlee, 2020)

## 第八章

### 深度学习的实际应用与局限性

![](img/Image00002.jpg)

几年前，可能只有少数人会想到深度学习会变得如此重要。你可能也没想到会看到自动驾驶汽车，以及以谷歌助手、Alexa 和 Siri 形式出现的虚拟助手。然而，如今这些创造几乎已成为我们生活的一部分。深度学习的概念继续以其无限的可能性（如像素修复和欺诈检测）吸引着大众。

#### 深度梦境深度学习模型

2015 年，一群谷歌研究人员发现了一种利用深度学习网络增强计算机上不同图像特征的方法。这项技术目前被广泛应用于多种方式，它涉及深度学习的概念。顾名思义，这项技术允许计算机在某些图像上产生幻觉。这有助于生成梦境。这种幻觉在很大程度上取决于深度学习神经网络的类型及其目标。

#### 基于深度学习模型的人口统计学

深度学习神经网络模型能够学习定位和识别不同的汽车及其规格。它可以收集数百万辆汽车的品牌、车身类型、型号和年份数据。同样，深度学习神经网络可以预测特定区域的人口统计数据。

#### 基于深度学习模型的自动机器翻译

你可以在不进行序列预处理的情况下执行文本翻译。这允许算法学习不同单词之间的依赖关系，并将其映射为一种新的语言形式。这些任务由大型 LSTM 循环神经网络的堆叠网络执行。

#### 基于深度学习模型的无声电影配音

LSTM 和深度学习卷积神经网络的一个更广泛的应用是合成声音以匹配一组无声视频。深度学习模型将不同的视频帧与预录制声音数据库相关联，以为场景选择合适的声音。你可以使用大约 1000 个视频来完成这些任务。你需要用这些视频来训练深度学习模型。这些视频将包含在不同表面上敲击鼓槌的声音。声音在音高和低音方面也会有所不同。然后，所有这些视频都被输入到深度学习模型中，以预测音频中最合适的声音。它们后来被用来预测声音是真实的还是伪造的。

#### 上色深度学习模型

图像上色的过程包括获取灰度图像并生成彩色图像作为输出。过去这个过程很困难，因为人们需要手工完成。这项任务同样艰巨。然而，如今的深度学习技术使这项任务变得简单而顺畅。你现在可以将其应用于与场景相关的对象。该方法涉及使用高端深度学习卷积神经网络，其形式为堆叠的监督层，这些层将以合适的颜色重新创建图像。

#### 深度学习的局限性

关于人工智能的力量一直有很多讨论。科技巨头的老板和首席执行官们表示，深度学习模型具有惊人的深度。它们非常深刻。在某种程度上，他们是对的。然而，深度学习模型也有某些缺点。

对深度学习模型的热情是显而易见的，因为在经历了数十年的尝试和挫折之后，人工智能领域取得了一些显著的进步。今天，我们已经达到了一个可以要求 Alexa 播放我们最喜欢的歌曲和电视节目的地步。我们可以依靠 Facebook 根据其自身的计算来标记照片。

谷歌翻译因其准确性和速度而备受关注。你可能在电视上听说过关于向研究资金项目注入数十亿美元的新闻。它是全球大学计算机科学系最热门的课程。

然而，人类在某些方面比智能机器做得更快。自然语言超越了深度学习模型。新的情况会让深度学习模型感到困惑。以在牛栏中长大的牛为例。这些缺点都不会很快得到解决。一旦一个人看到了这种情况，他就无法撤销它。深度学习模型不会给我们提供能够以抽象方式推理并概括世界的智能。它不太可能使普通的人类活动自动化。

了解现代人工智能在某些方面表现良好而在其他方面表现不佳，有助于我们理解深度学习模型的工作原理。当今的深度学习模型是纯粹的数学。它们就像一种统计方法，计算机通过使用神经网络来学习模式的分类。这类网络具有某些输入和输出。它们有点像大脑中的神经元。

深度学习模型通过使用人工神经网络，使一台或多台机器能够模拟人脑。这些网络以运行多种应用程序而闻名，例如语音识别。这些机器的现代例子包括神经语言编程和 Siri。深度学习模型已被公认为推进人工智能所需的主要研究领域之一。

##### 数据稀缺问题

然而，尽管深度学习模型很重要，但它们也有一些缺点。第一个问题是，你需要大量的数据来训练这些深度学习模型，以便它们能够逐步学习。以语音识别系统或人口统计程序为例。那些知名且擅长从世界各地收集数据的大公司拥有丰富的数据。谷歌和微软属于这一类；然而，小公司可能无法做到这一点。某些领域的数据可用性可能很稀缺。例如，医疗保健行业中用于识别多张 X 光片中肿瘤的深度学习模型可能会因为数据不足而捉襟见肘，因为世界上每个人并非都需要为了数据可用性而去拍 X 光片。

##### 它们不擅长以相同的方式解决相似但不相同的问题

毫无疑问，深度学习模型是高效的，它们也能够为特定问题制定出足够的解决方案，但一旦它们用数据训练完成，就无法解决类似的问题。这些神经网络结构专门用于特定领域。你需要重新评估这些深度学习模型，以解决与相似领域无关的问题。

##### 耗电大户

深度学习模型的另一个明显问题是它们需要大量的处理能力。高性能硬件通常是多核高性能图形处理单元。它们消耗大量电力，而且运行成本非常高。

##### 黑箱性质





深度学习模型最大的缺点之一是其黑箱特性。你不知道神经网络为何会得出特定输出。例如，当你将一张猫的图片输入神经网络，而它却将其识别为汽车时，你很难理解它是如何得出这个结论的。当某些特征对人类具有可解释性时，就更容易找出错误的原因。相比之下，决策树等算法则具有可解释性。鉴于在某些领域可解释性至关重要，这一点尤为关键。

这就是为什么许多银行不使用深度学习模型来预测个人信用状况。他们会安排专人向客户解释为何贷款申请被拒。否则，客户可能会觉得受到了不公平对待。Quora 的情况也是如此。如果深度学习模型决定删除某个特定用户的账户，用户会要求一个解释。很难理解他们是否会满足于计算机给出的答案。

#### 深度学习模型的开发时长

深度学习模型的开发时长过长，令人难以忍受。虽然有像`Keras`这样现成可用的库（正如本书中所使用的），使得深度学习模型的开发过程变得简单易行。但有时，为了解决一个前所未有的超级难题，你需要对算法细节有更多控制权。

你可能会使用`TensorFlow`，它提供了更多机会，但也更为复杂。使用`TensorFlow`开发深度学习模型会消耗大量宝贵时间。这里就出现了一个问题：对于拿着高薪的工程师来说，当一个简单算法就能完成同样工作时，花费数周时间用深度学习模型开发解决方案是否值得。

#### 计算开销

当今的深度学习模型比传统模型的计算开销更大。最常见的先进深度学习模型从头开始完全训练可能需要数周时间。大多数传统算法训练所需的时间和金钱更少，因此与深度学习模型相比更为经济。

开发深度学习模型所消耗的计算能力是巨大的。开发一个神经网络所需的计算量取决于你打算向系统输入的数据量。然而，这也取决于网络的复杂性和深度。一个只有一层、大约 50 个神经元的神经网络，其开发速度会比一个有 50 层用于处理数据的网络更快。

神经网络在解决某些问题时表现出色，但在解决其他问题时则不那么理想。你也可以说深度学习模型被过度炒作了。人们对这些模型的期望超出了其实际能力。然而，这并不意味着它们毫无用处。我们已经进入了深度机器学习的世界，这项技术将变得更加普及。人们将使用深度学习模型构建日常使用的产品。许多问题将得到解决。然而，现在就预测深度学习模型能否在所有生活领域完全取代人类，还为时过早。

## 第九章

### 深度学习的优势

![](img/Image00002.jpg)

在过去几年里，你可能已经察觉到深度学习系统的兴起。大型组织现在正转向在其内部采用和建立深度学习系统，以促进业务增长。现在，人们很自然地会想知道，为什么深度学习在商业世界中占据了关注的中心，因为过去企业大多忽视了它。

企业现在已经认识到深度学习模型的重要性。深度学习模型被认为是机器学习的一个子集，它教会一群机器去做那些通常且自然属于人类领域的事情。人类之所以优于所有其他动物，是因为他们拥有通过示例更快学习的独特能力。他们经历不同的体验，并从每次体验中学习。深度学习模型以同样的方式学习，这就是它在商业世界中广受欢迎的原因。商业领袖现在将其视为加速工作流程和增加收入的机会。这项技术本身就像一个大脑。这是对一种分层形式的算法更恰当的描述。这些层从数据和自身中学习。这些层使计算机能够从不同的相似概念中构建出一些真正复杂概念的层次结构。在深度学习过程中，模型倾向于学习从声音、文本和图像中执行不同的任务。深度学习模型可以获得无与伦比的准确性，有时甚至超过人类水平的表现。深度学习模型通常是语音控制、无人驾驶汽车、智能手机和免提扬声器等高端创新背后的核心技术。

许多企业正在使用深度学习模型来利用其带来的好处。深度学习系统的第一个主要应用领域是在电子行业。复杂的深度学习系统被用于大型工业中的语音翻译自动化。以响应你说话的家庭辅助设备为例。借助深度学习系统，汽车研究人员可以检测不同物体。它无疑彻底改变了汽车行业。埃隆·马斯克正在引领世界在自动驾驶汽车领域的发展。他制造了由高端深度学习系统驱动的精密特斯拉汽车。它们已经上路，并因其带来的准确度而受到赞誉。医疗领域也没有落后。癌症研究人员正在使用深度学习系统在早期阶段检测不同人群中的癌细胞。

大多数深度学习系统都依赖于我们已经详细讨论过的神经网络结构。有些人将其与机器学习混淆。然而，这两者是完全不同的东西。深度学习系统模型是作为机器学习的一种方法而开发的。重点主要转向深度学习系统是有充分理由的。传统的机器学习系统指的是从大型数据集中提取知识的过程。在传统的机器学习过程中，机器被输入数据和清晰的示例，以帮助其做出正确的决策。换句话说，传统的机器学习系统可以解决广泛的任务，但在没有人类控制的情况下，它无法执行这些任务。

另一方面，深度学习系统能够在没有人类干预的情况下创建新特征。在深度学习系统中，问题以端到端的方式得到解决。然而，机器学习将任务分解成小块。然后将结果组合成一个单一的结果。

#### 深度学习系统中非结构化数据的最大化利用

Gartner 研究人员透露，组织中很大一部分数据保持非结构化状态，因为它以文本、图像和许多其他媒介的形式存在。这意味着它未被利用，因为有时组织根本无法将其整理有序。在这种情况下，深度学习系统变得非常有用。你可以使用不同格式的数据来训练你的深度学习系统算法，并获得与训练目的相关的见解。你可以使用深度学习系统来挖掘行业分析、社交媒体讨论以及预测公司未来股价之间存在的现有关系。

## 结论

![](img/Image00002.jpg)




既然你已经读到了本书的结尾，我希望你已经掌握了本书的核心概念。你可以在此知识基础上进一步深入，探索深度学习的世界。下一步是多加练习 Python 以及相关的库，例如`Keras`和`TensorFlow`，以便你能熟练地创建深度学习模型。深度学习是未来。

## 资源

![](img/Image00002.jpg)

Chollet. (2018). *Deep Learning with Python*. [`faculty.neu.edu.cn/yury/AAI/Textbook/Deep%20Learning%20with%20Python.pdf`](https://faculty.neu.edu.cn/yury/AAI/Textbook/Deep%20Learning%20with%20Python.pdf)

(2020, September 25). GreatLearning. [`www.mygreatlearning.com/blog/deep-learning-applications/`](https://www.mygreatlearning.com/blog/deep-learning-applications/)

How to develop a CNN for MNIST handwritten digit classification. (2020, August 24). Machine Learning Mastery. [`machinelearningmastery.com/how-to-develop-a-convolutional-neural-network-from-scratch-for-mnist-handwritten-digit-classification/`](https://machinelearningmastery.com/how-to-develop-a-convolutional-neural-network-from-scratch-for-mnist-handwritten-digit-classification/)

How to setup your Python environment for machine learning with anaconda. (2020, September 16). Machine Learning Mastery. [`machinelearningmastery.com/setup-python-environment-machine-learning-deep-learning-anaconda/`](https://machinelearningmastery.com/setup-python-environment-machine-learning-deep-learning-anaconda/)

Mathess. (2016). *Python Crash Course*. PDF Drive - Search and download PDF files for free. [`www.pdfdrive.com/python-crash-coursepdf-d33417142.html`](https://www.pdfdrive.com/python-crash-coursepdf-d33417142.html)

Understanding the four types of artificial intelligence. (2016, November 14). Government Technology State & Local Articles - e.Republic. [`www.govtech.com/computing/Understanding-the-Four-Types-of-Artificial-Intelligence.html`](https://www.govtech.com/computing/Understanding-the-Four-Types-of-Artificial-Intelligence.html)

West, D. M. (2019, October 25). What is artificial intelligence? Brookings. [`www.brookings.edu/research/what-is-artificial-intelligence/`](https://www.brookings.edu/research/what-is-artificial-intelligence/)

Your first deep learning project in Python with Keras step-by-step. (2020, September 15). Machine Learning Mastery. [`machinelearningmastery.com/tutorial-first-neural-network-python-keras/`](https://machinelearningmastery.com/tutorial-first-neural-network-python-keras/)

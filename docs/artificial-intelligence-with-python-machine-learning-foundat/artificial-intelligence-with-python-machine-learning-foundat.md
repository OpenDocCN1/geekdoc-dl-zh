

机器学习：基础、方法与应用

Teik Toe Teoh
Zheng Rong

## Python人工智能

![](img/fe95169249cfa7d2485028a094921a0b_0_0.png)

## 机器学习：基础、方法与应用

**丛书编辑**
Kay Chen Tan，香港理工大学计算系，中国香港

Dacheng Tao，悉尼科技大学，澳大利亚

本丛书出版的书籍聚焦于机器学习的理论与计算基础、先进方法论及实际应用，旨在将机器学习当代主题的数学严谨性处理与相关算法设计的具体示例及现实世界应用演示相结合。目标读者包括计算机科学、计算机工程、电气工程、数据科学及相关领域的研究学生和研究人员，他们寻求一种便捷的媒介来追踪机器学习在基础、方法论和应用方面取得的进展。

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

有关本丛书的更多信息，请访问 [https://link.springer.com/bookseries/16715](https://link.springer.com/bookseries/16715)

Teik Toe Teoh • Zheng Rong

## Python人工智能

![](img/fe95169249cfa7d2485028a094921a0b_3_0.png)

Teik Toe Teoh
南洋商学院
南洋理工大学
新加坡，新加坡

Zheng Rong
南洋理工大学
新加坡，新加坡

ISSN 2730-9908
机器学习：基础、方法与应用
ISBN 978-981-16-8614-6
https://doi.org/10.1007/978-981-16-8615-3

ISSN 2730-9916 (电子版)
ISBN 978-981-16-8615-3 (电子书)

© 编者（如适用）和作者，根据与Springer Nature Singapore Pte Ltd.的独家许可，2022年
本作品受版权保护。无论涉及材料的全部还是部分，所有权利均由出版商保留，特别是翻译、转载、插图重用、朗诵、广播、在微缩胶片或任何其他物理方式上复制，以及信息存储和检索、电子改编、计算机软件，或通过现在已知或将来开发的类似或不同方法进行传输的权利。
在本出版物中使用通用描述性名称、注册名称、商标、服务标志等，即使没有具体声明，也不意味着这些名称不受相关保护性法律法规的约束，因此可以自由使用。
出版商、作者和编辑有理由相信，本书中的建议和信息在出版之日是真实和准确的。出版商、作者或编辑均不对本文所含材料或可能存在的任何错误或遗漏提供任何明示或暗示的保证。出版商对已出版地图中的管辖权主张和机构隶属关系保持中立。

本Springer印记由注册公司Springer Nature Singapore Pte Ltd.出版。
注册公司地址为：152 Beach Road, #21-01/04 Gateway East, Singapore 189721, Singapore

## 前言

本书是Teik Toe Teoh博士撰写的Python编程与人工智能实用指南。它包含了Teoh博士在担任深度学习从业者和可信赖顾问期间，关于Python编程、人工智能和深度学习的许多文章、笔记和经验教训。

Teoh博士在大数据、深度学习、网络安全、人工智能、机器学习和软件开发领域从事研究已有25年以上。他的作品已在50多种期刊、会议论文集、书籍和书籍章节中发表。他的资格包括南洋理工大学计算机工程博士学位、纽卡斯尔大学工商管理博士学位、新加坡国立大学法学硕士学位、伦敦大学法学学士和硕士学位，以及CFA、ACCA和CIMA资格。他在数据挖掘、定量分析、数据统计、金融、会计和法律方面拥有超过15年的经验，并热衷于商业与技术之间的协同作用。他相信人工智能应该让所有人都能轻松理解，并渴望分享他在该领域的知识。

Zheng Rong是一位拥有4年经验的软件工程师。他拥抱数据的模糊性，并享受商业问题带来的挑战。他在数据挖掘和数据科学方面拥有3年的教学经验，并合著了三篇关于人工智能和深度学习的期刊论文。他有兴趣让人工智能编程和技术对所有人都易于理解，包括那些非技术背景的人。

人工智能领域非常广泛。它专注于创建能够执行需要某种形式人类智能的任务的系统。要开发良好的人工智能程序，需要对该领域有深入的了解和理解。自动驾驶汽车和亚马逊Alexa等虚拟助手所使用的概念可能看起来非常复杂且难以掌握。对于几乎没有或没有先前背景的初学者来说，进入人工智能和数据科学领域可能令人生畏，尤其是那些没有编程经验的人。

在他的职业生涯中，Teoh博士向来自各行各业的学生进行了许多关于人工智能的讲座。许多学生编程经验有限，并且开始时对人工智能一无所知。然而，在他的指导下，他们最终获得了编写自己的人工智能程序的信心。通过本书汇编的材料，他希望赋能更多渴望学习人工智能的初学者，并丰富他们的学习过程。因此，*Python人工智能*的目标是通过实践练习，让几乎没有编程经验的人也能轻松理解和掌握人工智能。通过学习本书涵盖的内容，新手将获得创建此类系统所需的知识，这些系统能够执行需要某种形式类人智能的任务。

本书将首先向读者介绍Python编程的各种主题和示例，以及人工智能的关键概念。我们将介绍Python，并在过程中传授编程技能。概念和代码片段将以循序渐进的方式涵盖，以指导初学者并灌输信心。深度学习和机器学习中的复杂主题将被分解为易于消化的内容和示例。在进入更高级的章节之前，将传授人工智能的基础知识，如分类和回归，为初学者打下坚实的基础。还将分享人工智能实现，使初学者能够生成自己的强化学习、风格迁移、聊天机器人以及语音和自然语言处理的人工智能算法。

新加坡，新加坡

Teik Toe Teoh
Zheng Rong

# 致谢

我们要感谢所有在我们这段旅程中给予支持的家人和朋友，以及所有帮助本书得以完成的人士。

我们的教程和代码汇编自多种来源。若没有参考文献中作者们的工作，本书将无法完成。Python安装部分的致谢归于`quantecon`和`pdflatex`。以下代码经过编译整理，旨在成为一份快速指南和参考。

# 目录

## 第一部分 Python

- 1 人工智能的Python语言
    - 1.1 常见用途
        - 1.1.1 相对流行度
        - 1.1.2 特性
        - 1.1.3 语法与设计
    - 1.2 科学编程
    - 1.3 为何选择Python进行人工智能开发
- 2 入门指南
    - 2.1 搭建Python环境
    - 2.2 Anaconda
        - 2.2.1 安装Anaconda
        - 2.2.2 后续安装步骤
        - 2.2.3 更新Anaconda
    - 2.3 安装软件包
    - 2.4 虚拟环境
    - 2.5 Jupyter Notebooks
        - 2.5.1 启动Jupyter Notebook
        - 2.5.2 Notebook基础
        - 2.5.3 使用Notebook
        - 2.5.4 共享Notebooks
- 3 入门示例
    - 3.1 概述
    - 3.2 任务：绘制白噪声过程
    - 3.3 我们的第一个程序
        - 3.3.1 导入
        - 3.3.2 直接导入名称
        - 3.3.3 随机抽样
    - 3.4 替代实现
        - 3.4.1 使用for循环的版本
        - 3.4.2 列表
        - 3.4.3 for循环
        - 3.4.4 关于缩进的说明
        - 3.4.5 while循环
    - 3.5 另一个应用
    - 3.6 练习
        - 3.6.1 练习1
        - 3.6.2 练习2
        - 3.6.3 练习3
        - 3.6.4 练习4
        - 3.6.5 练习5
    - 3.7 解答
        - 3.7.1 练习1
        - 3.7.2 练习2
        - 3.7.3 练习3
        - 3.7.4 练习4
        - 3.7.5 练习5
- 4 Python基础
    - 4.1 Hello, World!
    - 4.2 缩进
    - 4.3 变量与类型
        - 4.3.1 数字
        - 4.3.2 字符串
        - 4.3.3 列表
        - 4.3.4 字典
    - 4.4 基本运算符
        - 4.4.1 算术运算符
        - 4.4.2 列表运算符
        - 4.4.3 字符串运算符
    - 4.5 逻辑条件
    - 4.6 循环
    - 4.7 列表推导式
    - 4.8 异常处理
        - 4.8.1 集合
- 5 Python进阶
    - 5.1 函数
    - 5.2 类与对象
    - 5.3 模块与包
        - 5.3.1 编写模块
    - 5.4 内置模块
    - 5.5 编写包

目录

xi

- 5.6 闭包 76
- 5.7 装饰器 77

## 6 高级Python 81

- 6.1 Python魔术方法 81
  - 6.1.1 练习 84
  - 6.1.2 解答 84
- 6.2 推导式 85
- 6.3 函数式编程部分 86
- 6.4 可迭代对象 89
- 6.5 装饰器 90
- 6.6 面向对象编程进阶 93
  - 6.6.1 混入 93
  - 6.6.2 属性访问钩子 95
  - 6.6.3 可调用对象 97
  - 6.6.4 `_new_` 与 `_init_` 97
- 6.7 属性 99
- 6.8 元类 101

## 7 Python数据分析 107

- 7.1 伦理 108
- 7.2 数据分析 110
  - 7.2.1 Numpy数组 110
  - 7.2.2 Pandas 111
  - 7.2.3 Matplotlib 118
- 7.3 示例代码 119

## 第二部分 人工智能基础

## 8 人工智能导论 125

- 8.1 数据探索 126
- 8.2 数据问题 139
- 8.3 数据驱动叙事的语言与方法 141
- 8.4 示例：用数据讲故事 143

## 9 数据整理 149

- 9.1 处理缺失数据 150
  - 9.1.1 缺失数据 150
  - 9.1.2 移除缺失数据 150
- 9.2 转换 152
  - 9.2.1 重复值 152
  - 9.2.2 映射 153
- 9.3 异常值 154
- 9.4 排列 156
- 9.5 合并与连接 157
- 9.6 重塑与透视 159
- 9.7 宽格式转长格式 160

## 10 回归

- 10.1 线性回归
- 10.2 决策树回归
- 10.3 随机森林
- 10.4 神经网络
- 10.5 如何改进回归模型
  - 10.5.1 箱线图
  - 10.5.2 移除异常值
  - 10.5.3 移除NA值
- 10.6 特征重要性
- 10.7 示例代码

## 11 分类

- 11.1 逻辑回归
- 11.2 决策树与随机森林
- 11.3 神经网络
- 11.4 逻辑回归
- 11.5 决策树
- 11.6 特征重要性
- 11.7 移除异常值
- 11.8 使用前3个特征
- 11.9 支持向量机
  - 11.9.1 重要超参数
- 11.10 朴素贝叶斯
- 11.11 示例代码

## 12 聚类

- 12.1 什么是聚类？
- 12.2 K-均值
- 12.3 肘部法则

## 13 关联规则

- 13.1 什么是关联规则
- 13.2 Apriori算法
- 13.3 关联规则度量

## 第三部分 人工智能实现

## 14 文本挖掘

- 14.1 读取数据
- 14.2 日期范围
- 14.3 类别分布
- 14.4 用于分类的文本
- 14.5 向量化
- 14.6 CountVectorizer
- 14.7 TF-IDF
- 14.8 使用TF-IDF进行特征提取 234
- 14.9 示例代码 236

## 15 图像处理 239

- 15.1 加载依赖库 239
- 15.2 从URL加载图像 240
- 15.3 图像分析 243
- 15.4 图像直方图 244
- 15.5 轮廓 247
- 15.6 灰度转换 249
- 15.7 直方图均衡化 250
- 15.8 傅里叶变换 252
- 15.9 FFT中的高通滤波 253
- 15.10 模式识别 254
- 15.11 示例代码 258

## 16 卷积神经网络 261

- 16.1 卷积运算 262
- 16.2 池化 264
- 16.3 展平 264
- 16.4 练习 265
- 16.5 CNN架构 269
  - 16.5.1 VGG16 269
  - 16.5.2 Inception Net 269
  - 16.5.3 ResNet 271
- 16.6 微调 272
- 16.7 使用CNN的其他任务 273
  - 16.7.1 目标检测 274
  - 16.7.2 语义分割 274

## 17 聊天机器人、语音与自然语言处理 277

- 17.1 语音转文本 278
- 17.2 导入聊天机器人所需包 278
- 17.3 为聊天机器人预处理数据 279
  - 17.3.1 下载数据 279
  - 17.3.2 从文件读取数据 279
  - 17.3.3 为Seq2Seq模型准备数据 280
- 17.4 定义编码器-解码器模型 282
- 17.5 训练模型 283
- 17.6 定义推理模型 284
- 17.7 与我们的聊天机器人对话 285
- 17.8 示例代码 286

## 18 深度卷积生成对抗网络

- 18.1 什么是GANs？
- 18.2 设置
  - 18.2.1 加载并准备数据集
- 18.3 创建模型
  - 18.3.1 生成器
  - 18.3.2 判别器
- 18.4 定义损失函数和优化器
  - 18.4.1 判别器损失
  - 18.4.2 生成器损失
- 18.5 保存检查点
- 18.6 定义训练循环
  - 18.6.1 训练模型
  - 18.6.2 创建GIF

## 19 神经风格迁移

- 19.1 设置
  - 19.1.1 导入并配置模块
- 19.2 可视化输入
- 19.3 使用TF-Hub进行快速风格迁移
- 19.4 定义内容和风格表示
  - 19.4.1 用于风格和内容的中间层
- 19.5 构建模型
- 19.6 计算风格
- 19.7 提取风格和内容
- 19.8 运行梯度下降
- 19.9 全变分损失
- 19.10 重新运行优化

## 20 强化学习

- 20.1 强化学习类比
- 20.2 Q-learning
- 20.3 运行训练好的出租车

# 参考文献

# 索引

## 第一部分
Python

## 第1章
人工智能Python

![](img/fe95169249cfa7d2485028a094921a0b_15_0.png)

**摘要** Python是一种非常流行的编程语言，具有许多用于开发人工智能的优秀特性。世界各地的许多人工智能开发者都使用Python。本章将介绍Python编程语言，涵盖其历史和常见用途，并解释为什么它在人工智能开发者中如此受欢迎。

**学习成果：**

- 介绍Python编程语言。

> “Python已经变得足够强大，我们不再需要转向R了。抱歉，R的用户们。我曾经是你们中的一员，但我们不再转向R了。” – Chris Wiggins

Python是一种通用编程语言，由荷兰程序员Guido van Rossum于1989年构思。

Python是免费且开源的，其开发通过Python软件基金会进行协调。

Python在过去十年中迅速普及，现在已成为最常用的编程语言之一。

### 1.1 常见用途

Python是一种通用语言，几乎应用于所有应用领域，例如

- 通信
- Web开发（后续章节将介绍Flask和Django）
- CGI和图形用户界面
- 游戏开发
- 人工智能和数据科学（非常流行）

## 1.1.1 相对流行度

下图由 Stack Overflow Trends 生成，展示了 Python 相对流行度的一项衡量指标。

![](img/fe95169249cfa7d2485028a094921a0b_16_0.png)

该图不仅表明 Python 被广泛使用，还显示自 2012 年以来，Python 的采用率显著加速。这至少部分是由科学领域的采用推动的，尤其是在数据科学等快速增长的领域。例如，用于 Python 数据分析的库 pandas 的流行度急剧上升，如图所示。（为便于比较，图中也显示了 MATLAB 的相应时间路径。）

请注意，pandas 在 2012 年开始起飞，这与我们在第一幅图中看到的 Python 流行度开始飙升的年份相同。总体而言，很明显：

- Python 是[全球最受欢迎的编程语言之一](https://www.google.com)。
- Python 是科学计算的主要工具，在全球科学工作中所占份额迅速增长。

![](img/fe95169249cfa7d2485028a094921a0b_17_0.png)

## 1.1.2 特性

Python 是一种[高级语言](https://www.google.com)，适合快速开发。它拥有一个相对较小的核心语言，并由众多库支持。支持多种编程风格（过程式、面向对象、函数式等）。Python 是解释型语言，而非编译型语言。

## 1.1.3 语法与设计

Python 的一个优点是其优雅的语法——我们稍后会看到许多例子。优雅的代码听起来可能有些多余，但实际上它非常有益，因为它使语法易于阅读和记忆。记住如何从文件读取、对字典排序以及其他此类常规任务，意味着你无需中断思路去查找正确的语法。与优雅语法密切相关的是优雅的设计。迭代器、生成器、装饰器和列表推导式等特性使 Python 具有高度的表达力，让你能用更少的代码完成更多工作。命名空间通过减少错误和语法错误来提高生产力。

## 1.2 科学编程

Python 已成为科学计算的核心语言之一。它在以下领域是主导者或主要参与者：

- 机器学习与数据科学
- 天文学
- 人工智能
- 化学
- 计算生物学
- 气象学

它在经济学领域的流行度也开始上升。

## 1.3 为什么选择 Python 进行人工智能开发

Python 在人工智能开发者中非常受欢迎，原因如下：

1.  **易于使用**：
    - Python 易于使用，学习曲线平缓。新的数据科学家可以轻松学习 Python，其语法简单易用，理解性更好。
    - Python 还提供了许多数据挖掘工具，有助于更好地处理数据，例如 Rapid Miner、Weka、Orange 等。
    - Python 对数据科学家很重要，因为它有许多有用且易于使用的库，如 Pandas、NumPy、SciPy、TensorFlow 等，这些都是熟练的 Python 程序员必须熟练掌握的概念。

2.  **灵活性**：
    - Python 不仅让你创建软件，还能处理分析、数值和逻辑数据的计算以及 Web 开发。
    - Python 在 Web 上也已无处不在，通过 TurboGears、Django 和 Tornado 等 Web 开发框架驱动着众多知名网站。
    - 它非常适合具有应用和 Web 开发才能的开发者。难怪大多数数据科学家更喜欢它，而不是市场上其他可用的编程选择。

3.  **构建更好的分析工具**：
    - 数据分析是数据科学的必要组成部分。数据分析工具提供有关不同框架的信息，这些信息对于评估任何业务的性能至关重要。Python 编程语言是构建数据分析工具的最佳选择。
    - Python 可以轻松提供更好的知识、获取示例并关联大型数据集中的数据。Python 在自助服务分析中也很重要。Python 还帮助数据挖掘公司更好地为其处理数据。

4.  **对深度学习很重要**：
    - Python 有许多包，如 TensorFlow、Keras 和 Theano，它们正在帮助数据科学家开发深度学习算法。Python 在深度学习算法方面提供了卓越的支持。
    - 深度学习算法的灵感来源于人脑架构。它致力于构建模拟人类思维行为的人工神经网络。深度学习神经网络为不同的输入参数提供权重和偏置，并提供所需的输出。

5.  **庞大的社区基础**：
    - Python 拥有庞大的工程师和数据科学家社区，如 [Python.org](http://Python.org)、[Fullstackpython.com](http://Fullstackpython.com)、[realpython.com](http://realpython.com) 等。Python 开发者可以向社区分享他们的问题和想法。Python 包索引是探索 Python 编程语言不同领域的绝佳场所。Python 开发者不断改进语言，使其随着时间的推移变得更好。

# 第 2 章
入门

![](img/fe95169249cfa7d2485028a094921a0b_20_0.png)

**摘要** 为了有效地编写 Python 代码，本章将介绍各种软件开发工具，这些工具将有助于学习和开发过程。Jupyter Notebook 和 Anaconda 是非常有用的工具，它们将使学习者更轻松地进行 Python 编程，并且在行业中广泛使用。通过遵循我们的分步指南，设置你的开发环境将很简单。

在本章中，我们将重点介绍如何设置 Python 环境。

## 2.1 设置你的 Python 环境

在本讲中，你将学习如何：

1.  设置你自己的 Python 环境并使其运行起来。
2.  执行简单的 Python 命令。
3.  运行一个示例程序。
4.  安装我们课程所需的代码库。

## 2.2 Anaconda

[核心 Python 包](https://doi.org/10.1007/978-981-16-8615-3_2)易于安装，但**不是**你为这些课程应选择的。

我们需要某些库和科学编程生态系统，而：

- 核心安装（例如 Python 3.7）不提供这些。
- 逐个安装很痛苦（*包管理器的概念*）。

因此，我们将使用具有以下特性的发行版：

1.  核心 Python 语言**以及**
2.  最流行的科学库的兼容版本。

并且，我们使用 [Anaconda](https://anaconda.com/)。Anaconda 是：

-   非常流行
-   跨平台
-   全面
-   与 Nicki Minaj 的同名歌曲完全无关

Anaconda 还附带了一个很棒的包管理系统来组织你的代码库。

> *注意* 以下所有内容都假设你采纳了此建议。

### 2.2.1 安装 Anaconda

要安装 Anaconda，请[下载](https://www.anaconda.com/download/)二进制文件并按照说明操作。要点：

-   安装最新版本。
-   如果在安装过程中被问及是否希望将 Anaconda 设为默认的 Python 安装，请选择是。

### 2.2.2 进一步的安装步骤

选择与你的操作系统对应的版本（图 2.1）。选择 Python 3.6 或更高版本（用于较新版本；图 2.2）。

![](img/fe95169249cfa7d2485028a094921a0b_21_0.png)

图 2.1 Anaconda 安装页面

## 2.2 Anaconda

![](img/fe95169249cfa7d2485028a094921a0b_22_0.png)

图 2.2 Python 版本

![](img/fe95169249cfa7d2485028a094921a0b_22_1.png)

图 2.3 下载安装程序后

![](img/fe95169249cfa7d2485028a094921a0b_22_2.png)

图 2.4 继续安装

下载完成后打开安装程序。双击打开安装程序（图 2.3）。
点击下一步（图 2.4）。
接受条款并点击下一步（图 2.5）。
使用此设置（图 2.6）。
使用开始菜单并找到 Anaconda Prompt（图 2.7 和 2.8）。
恭喜！您已成功安装 Anaconda。

![](img/fe95169249cfa7d2485028a094921a0b_23_0.png)

图 2.5 继续安装

![](img/fe95169249cfa7d2485028a094921a0b_23_1.png)

图 2.6 继续安装

![](img/fe95169249cfa7d2485028a094921a0b_24_0.png)

图 2.7 使用开始菜单并找到 Anaconda Prompt

![](img/fe95169249cfa7d2485028a094921a0b_24_1.png)

图 2.8 Anaconda Prompt——用于安装包

### 2.2.3 更新 Anaconda

Anaconda 提供了一个名为 `conda` 的工具来管理和升级您的 Anaconda 包。

您应该定期执行的一个 `conda` 命令是更新整个 Anaconda 发行版的命令。

作为练习，请执行以下操作：

1.  打开一个终端。
2.  输入 `conda update anaconda`。

有关 `conda` 的更多信息，请在终端中输入 `conda help`。

## 2.3 安装包

打开 Anaconda Prompt。
使用开始菜单并找到 Anaconda Prompt（图 2.9）。
命令：`pip install <package-name>`

## 2.4 虚拟环境

虚拟环境是一个 Python 环境，其中安装的 Python 解释器、库和脚本与其他虚拟环境中安装的隔离（图 2.10）。
命令：`python -m venv <name of env>`
创建虚拟环境后，您可以激活它（图 2.11）。
在 Windows 上，运行：
`<name of env>\Scripts\activate.bat`
在 Unix 或 MacOS 上，运行：
`source <name of env>/bin/activate`
之后，我们可以使用上述命令 `pip install` 任何库。

![](img/fe95169249cfa7d2485028a094921a0b_25_0.png)

图 2.9 Anaconda Prompt——用于安装包

![](img/fe95169249cfa7d2485028a094921a0b_25_1.png)

图 2.10 创建虚拟环境

![](img/fe95169249cfa7d2485028a094921a0b_26_0.png)

图 2.11 激活虚拟环境

## 2.5 Jupyter Notebooks

Jupyter notebooks 是与 Python 和科学库交互的众多方式之一。
它们使用一个*基于浏览器*的 Python 接口，具有

-   编写和执行 Python 命令的能力。
-   在浏览器中格式化输出，包括表格、图形、动画等。
-   混合格式化文本和数学表达式的选项。

由于这些特性，Jupyter 现在是科学计算生态系统中的主要参与者（图 2.12）。
虽然 Jupyter 不是用 Python 编码的唯一方式，但它非常适合您希望

-   入门。
-   测试新想法或与小段代码交互。
-   与学生或同事分享科学想法。

### 2.5.1 启动 Jupyter Notebook

安装 Anaconda 后，您可以启动 Jupyter Notebook。可以

-   在应用程序菜单中搜索 Jupyter，或
-   打开一个终端并输入 `jupyter notebook`。
-   Windows 用户应将上一行中的“终端”替换为“Anaconda 命令提示符”。

![](img/fe95169249cfa7d2485028a094921a0b_27_0.png)

图 2.12 在浏览器中查看的 Jupyter Notebook

如果您使用第二个选项，您将看到类似这样的内容：
输出告诉我们笔记本正在 `http://localhost:8888/` 上运行。

-   `localhost` 是本地计算机的名称。
-   8888 指的是您计算机上的端口号 8888。

因此，Jupyter 内核正在我们本地计算机的 8888 端口上监听 Python 命令。
希望您的默认浏览器也已打开一个看起来像这样的网页：
您在这里看到的称为 Jupyter *仪表板*。
如果您查看顶部的 URL，它应该是 `localhost:8888` 或类似内容，与上面的消息匹配。
假设这一切都正常工作，您现在可以点击右上角的 `New` 并选择 `Python 3` 或类似选项。
这是我们机器上显示的内容：
笔记本显示一个*活动单元格*，您可以在其中输入 Python 命令。

### 2.5.2 Notebook 基础

让我们从如何编辑代码和运行简单程序开始。

#### 运行单元格

请注意，在上图中，单元格被绿色边框包围。
这意味着单元格处于*编辑模式*。
在此模式下，您输入的任何内容都会出现在带有闪烁光标的单元格中。
当您准备好执行单元格中的代码时，请按 `Shift-Enter` 而不是通常的 `Enter`。
（注意：还有用于运行单元格中代码的菜单和按钮选项，您可以通过探索找到。）

#### 模态编辑

关于 Jupyter Notebook 需要理解的下一点是它使用*模态*编辑系统。
这意味着键盘输入的效果**取决于您所处的模式**。
两种模式是

1.  编辑模式
    *   它由一个单元格周围的绿色边框加上闪烁的光标指示。
    *   您输入的任何内容都会原样显示在该单元格中。
2.  命令模式

![](img/fe95169249cfa7d2485028a094921a0b_29_0.png)

![](img/fe95169249cfa7d2485028a094921a0b_30_0.png)

![](img/fe95169249cfa7d2485028a094921a0b_31_0.png)

-   绿色边框被灰色（或灰色和蓝色）边框取代。
-   按键被解释为命令——例如，输入 `b` 会在当前单元格下方添加一个新单元格。

要切换到

-   从编辑模式到命令模式，按 `Esc` 键或 `Ctrl-M`。
-   从命令模式到编辑模式，按 `Enter` 或在单元格中单击。

当您习惯后，Jupyter Notebook 的模态行为非常高效。

#### 插入 Unicode（例如，希腊字母）

Python 支持 [unicode](https://en.wikipedia.org/wiki/Unicode)，允许在代码中使用 α 和 β 等字符作为名称。

在代码单元格中，尝试输入 `\alpha`，然后按键盘上的 `tab` 键。

#### 测试程序

让我们运行一个测试程序。
这里有一个我们可以使用的任意程序：http://matplotlib.org/3.1.1/gallery/pie_and_polar_charts/polar_bar.html。
在该页面上，您将看到以下代码：

```python
import numpy as np
import matplotlib.pyplot as plt
%matplotlib inline

# Fixing random state for reproducibility
np.random.seed(19680801)

# Compute pie slices
N = 20
θ = np.linspace(0.0, 2 * np.pi, N, endpoint=False)
radii = 10 * np.random.rand(N)
width = np.pi / 4 * np.random.rand(N)
colors = plt.cm.viridis(radii / 10.)

ax = plt.subplot(111, projection='polar')
ax.bar(θ, radii, width=width, bottom=0.0, color=colors, alpha=0.5)

plt.show()
```

现在不用担心细节——让我们运行它看看会发生什么。
运行此代码的最简单方法是将其复制并粘贴到笔记本中的一个单元格中。
希望您会得到类似的图表。

### 2.5.3 使用 Notebook

以下是使用 Jupyter Notebooks 的更多提示。

#### Tab 补全

在前面的程序中，我们执行了 `import numpy as np` 这一行。

-   NumPy 是一个我们将深入使用的数值库。
    执行此导入命令后，NumPy 中的函数可以通过 `np.function_name` 类型的语法访问。
-   例如，尝试 `np.random.randn(3)`。
    我们可以使用 Tab 键探索 np 的这些属性。

例如，这里我们输入 `np.ran` 并按 Tab。
Jupyter 提供了两个可能的补全选项，`random` 和 `rank`。
通过这种方式，Tab 键向您显示可用的补全选项，并可以减少所需的输入量。

#### 在线帮助

要获取 `np` 的帮助，例如，我们可以执行 `np?`。但是，请记住首先导入 `numpy`。

```python
import numpy as np
?np
```

文档出现在浏览器的分割窗口中，如下所示：
单击下方分割窗口的右上角可关闭在线帮助。

#### 其他内容

除了执行代码，Jupyter Notebook 还允许您在页面中嵌入文本、方程式、图形甚至视频。
例如，这里我们输入纯文本和 LaTeX 的混合而不是代码。
接下来，我们按 `Esc` 按钮进入命令模式，然后输入 `m` 表示我们正在编写 [Markdown](https://en.wikipedia.org/wiki/Markdown)，一种类似于（但比 LaTeX 简单）的标记语言。
（您也可以使用鼠标从菜单项列表下方的 `Code` 下拉框中选择 `Markdown`。）
现在我们 `Shift+Enter` 来生成这个：

### 2.5.4 共享 Notebooks

笔记本文件只是以 [JSON](https://en.wikipedia.org/wiki/JSON) 结构化的文本文件，通常以 `.ipynb` 结尾。
您可以像共享文件一样以通常的方式共享它们——或者使用 [nbviewer](https://nbviewer.jupyter.org/) 等网络服务。
您在该网站上看到的笔记本是**静态**的 HTML 表示。
要运行一个，请单击下载图标将其下载为 `.ipynb` 文件。
将其保存在某处，从 Jupyter 仪表板导航到它，然后如上所述运行。

## 2.5 Jupyter Notebooks

![](img/fe95169249cfa7d2485028a094921a0b_34_0.png)

![](img/fe95169249cfa7d2485028a094921a0b_35_0.png)

## 2.5 Jupyter Notebooks

```python
N = 20
theta = np.linspace(0.0, 2 * np.pi, N, endpoint=False)
radii = 10 * np.random.rand(N)
width = np.pi / 4 * np.random.rand(N)

ax = plt.subplot(111, polar=True)
bars = ax.bar(theta, radii, width=width, bottom=0.0)

# Use custom colors and opacity
for r, bar in zip(radii, bars):
    bar.set_facecolor(plt.cm.jet(r / 10.))
    bar.set_alpha(0.5)

plt.show()
```

![](img/fe95169249cfa7d2485028a094921a0b_36_0.png)

```python
In [7]: np.rank?
```

```python
In [ ]: If $\{A_n\}$ is pairwise disjoint, then
$$ \mu(\cup_n A_n) = \sum_n \mu(A_n) $$
```

```python
ax = plt.subplot(111, polar=True)
bars = ax.bar(theta, radii, width=width, bottom=0.0)

# Use custom colors and opacity
for r, bar in zip(radii, bars):
    bar.set_facecolor(plt.cm.jet(r / 10.))
    bar.set_alpha(0.5)

plt.show()
```

![](img/fe95169249cfa7d2485028a094921a0b_37_0.png)

```python
In [7]: np.rank?
```

如果 $\{A_n\}$ 是两两不相交的，那么
$$\mu(\bigcup_n A_n) = \sum_n \mu(A_n)$$

```python
In [ ]:
```

# 第3章
## 一个入门示例

**摘要** 本章提供了一些入门脚本，我们将分解标准Python脚本中编写的组件。本章将涵盖导入包、代码语法和变量名等入门概念。同时也会涉及列表、循环和条件等基本主题，以帮助没有Python编程经验的读者入门。

**学习成果：**

- 学习如何将文件和包导入Python。
- 了解Python中的列表。
- 学习如何在Python中使用各种循环。

## 3.1 概述

我们现在准备开始学习Python语言本身。
在本讲中，我们将编写并剖析一些小型Python程序。
目标是向您介绍基本的Python语法和数据结构。
更深入的概念将在后续讲座中介绍。
在开始本章之前，您应该已经阅读了关于Python入门的章节。

## 3.2 任务：绘制白噪声过程

假设我们想要模拟并绘制白噪声过程 $\epsilon_0, \epsilon_1, \dots, \epsilon_T$，其中每次抽取 $\epsilon_t$ 都是独立的标准正态分布。

换句话说，我们想要生成类似这样的图形：
（这里 $t$ 在水平轴上，$\epsilon_t$ 在垂直轴上。）
我们将用几种不同的方法来实现这一点，每次都会学到更多关于Python的知识。
我们首先运行以下命令，这有助于确保在您自己的机器上运行时，图形能显示在notebook中。

![](img/fe95169249cfa7d2485028a094921a0b_39_0.png)

## 3.3 我们的第一个程序

以下是几行代码，用于执行我们设定的任务：

```python
import numpy as np
import matplotlib.pyplot as plt

ε_values = np.random.randn(100)
plt.plot(ε_values)
plt.show()
```

让我们分解这个程序，看看它是如何工作的。

### 3.3.1 导入

程序的前两行从外部代码库导入功能。
第一行导入NumPy，这是一个非常受欢迎的Python包，用于处理以下任务：

- 处理数组（向量和矩阵）
- 常用数学函数，如 $\cos$ 和 $\sqrt{}$
- 生成随机数
- 线性代数等

执行 `import numpy as np` 后，我们可以通过 `np.attribute` 语法访问这些属性。
以下是另外两个示例：

```python
np.sqrt(4)
```

```python
np.log(4)
```

我们也可以使用以下语法：

```python
import numpy
numpy.sqrt(4)
```

但前一种方法（使用短名称 `np`）更方便，也更标准。

### 为什么需要这么多导入？

Python程序通常需要多个导入语句。
原因是核心语言被有意保持精简，以便于学习和维护。
当您想用Python做一些有趣的事情时，几乎总是需要导入额外的功能。

### 包

如上所述，NumPy是一个Python *包*。
包被开发者用来组织他们希望共享的代码。
实际上，一个包只是一个包含以下内容的目录：

1. 包含Python代码的文件——在Python术语中称为**模块**。
2. 可能还有一些可以被Python访问的编译代码（例如，从C或FORTRAN代码编译的函数）。
3. 一个名为 `__init__.py` 的文件，它指定了当我们输入 `import package_name` 时将执行什么。

事实上，如果您稍加留意，可以很容易地在您的计算机上找到并探索NumPy的目录。
在这台机器上，它位于

```
anaconda3/lib/python3.7/site-packages/numpy
```

### 子包

考虑这行代码 `epsilon_values = np.random.randn(100)`。这里 `np` 指的是NumPy包，而 `random` 是NumPy的一个**子包**。子包只是另一个包的子目录中的包。

### 3.3.2 直接导入名称

回顾我们之前看到的这段代码：

```python
import numpy as np

np.sqrt(4)
```

这是访问NumPy平方根函数的另一种方式

```python
from numpy import sqrt

sqrt(4)
```

这也是可以的。优点是如果我们在代码中经常使用 `sqrt`，可以减少输入。缺点是，在一个长程序中，这两行可能被许多其他行隔开。那么，如果读者想知道 `sqrt` 的来源，就更难了。

### 3.3.3 随机抽取

回到我们绘制白噪声的程序，导入语句之后的三行是

```python
epsilon_values = np.random.randn(100)
plt.plot(epsilon_values)
plt.show()
```

第一行生成100个（准）独立的标准正态分布值，并将它们存储在 `epsilon_values` 中。接下来的两行生成图形。我们可以在下面查看各种配置和改进此图形的方法。

## 3.4 替代实现

让我们尝试编写我们第一个程序的一些替代版本，该程序绘制了来自正态分布的独立同分布抽取。
下面的程序比原始程序效率低，因此有些人为设计。
但它们确实帮助我们在熟悉的环境中说明一些重要的Python语法和语义。

### 3.4.1 使用for循环的版本

这是一个说明for循环和Python列表的版本。

```python
ts_length = 100
e_values = []    # empty list

for i in range(ts_length):
    e = np.random.randn()
    e_values.append(e)

plt.plot(e_values)
plt.show()
```

简而言之，

- 第一行设置了所需的时间序列长度。
- 下一行创建了一个名为e_values的空列表，用于存储我们生成的e_t值。
- 语句 # empty list 是一个注释，会被Python解释器忽略。
- 接下来的三行是for循环，它重复抽取一个新的随机数e_t并将其附加到列表e_values的末尾。
- 最后两行生成图形并将其显示给用户。

让我们更详细地研究这个程序的某些部分。

### 3.4.2 列表

考虑语句 e_values = []，它创建了一个空列表。
列表是Python的原生数据结构，用于将一组对象分组。
例如，尝试

```python
x = [10, 'foo', False]
type(x)
```

x的第一个元素是整数，下一个是字符串，第三个是布尔值。

当向列表添加值时，我们可以使用语法 `list_name.append(some_value)`。

```python
x
```

```python
x.append(2.5)
x
```

这里 `append()` 是所谓的**方法**，它是“附加到”对象上的函数——在这个例子中，是列表x。

我们将在后面学习所有关于方法的知识，但为了给您一些概念，

- Python对象，如列表、字符串等，都有用于操作对象中包含数据的方法。
- 字符串对象有字符串方法，列表对象有列表方法，等等。

另一个有用的列表方法是 `pop()`

```python
x
```

```python
x.pop()
```

```python
x
```

Python中的列表是零索引的（如C、Java或Go），因此第一个元素通过 `x[0]` 引用。

```python
x[0]   # x的第一个元素
```

```python
x[1]   # x的第二个元素
```

### 3.4.3 for循环

现在让我们考虑上面程序中的for循环，它是

```python
for i in range(ts_length):
    e = np.random.randn()
    e_values.append(e)
```

Python在继续之前会执行这两行缩进的代码 `ts_length` 次。这两行被称为一个**代码块**，因为它们构成了我们正在循环的代码“块”。

与大多数其他语言不同，Python*仅从缩进*来识别代码块的范围。

在我们的程序中，缩进在 `e_values.append(e)` 这一行之后减少，这告诉 Python 该行标志着代码块的下限。

关于缩进的更多内容将在下文讨论——现在，让我们来看另一个 `for` 循环的例子

```python
animals = ['dog', 'cat', 'bird']
for animal in animals:
    print("The plural of " + animal + " is " + animal + "s")
```

上面的例子有助于说明 `for` 循环的工作原理：当我们执行如下形式的循环时

```python
for variable_name in sequence:
    <code block>
```

Python 解释器执行以下操作：

- 对于序列中的每个元素，它将名称 `variable_name` “绑定”到该元素，然后执行代码块。

`sequence` 对象实际上可以是一个非常通用的对象，我们很快就会看到。

### 3.4.4 关于缩进的说明

在讨论 `for` 循环时，我们解释了被循环的代码块是由缩进界定的。

事实上，在 Python 中，**所有**代码块（即那些出现在循环、if 子句、函数定义等内部的代码块）都是由缩进界定的。

因此，与大多数其他语言不同，Python 代码中的空格会影响程序的输出。

一旦你习惯了，这是一件好事。它

- 强制执行干净、一致的缩进，提高了可读性。
- 消除了杂乱，例如其他语言中使用的括号或结束语句。

另一方面，要正确做到这一点需要一点注意，所以请记住：

- 代码块开始之前的行总是以冒号结尾
  - `for i in range(10):`
  - `if x > y:`
  - `while x < 100:`
  - 等等。
- 代码块中的所有行**必须具有相同数量的缩进**。
- Python 的标准是 4 个空格，你应该使用这个标准。

### 3.4.5 While 循环

`for` 循环是 Python 中最常见的迭代技术。
但是，为了说明目的，让我们修改上面的程序，改用 while 循环。

```python
ts_length = 100
ε_values = []
i = 0
while i < ts_length:
    e = np.random.randn()
    ε_values.append(e)
    i = i + 1
plt.plot(ε_values)
plt.show()
```

请注意

- while 循环的代码块再次仅由缩进界定。
- 语句 `i = i + 1` 可以替换为 `i += 1`。

### 3.5 另一个应用

在转向练习之前，让我们再做一个应用。
在这个应用中，我们绘制银行账户余额随时间的变化。
在时间段内没有取款，该时间段的最后日期记为 $T$。
初始余额为 $b_0$，利率为 $r$。
余额从时期 $t$ 到 $t + 1$ 的更新遵循

> $b_{t+1} = (1 + r)b_t$

在下面的代码中，我们生成并绘制由 (3.1) 生成的序列 $b_0, b_1, \dots, b_T$。
我们不使用 Python 列表来存储这个序列，而是使用 NumPy 数组。

```python
r = 0.025           # interest rate
T = 50              # end date
b = np.empty(T+1)   # an empty NumPy array, to store all b_t
b[0] = 10           # initial balance

for t in range(T):
    b[t+1] = (1 + r) * b[t]

plt.plot(b, label='bank balance')
plt.legend()
plt.show()
```

语句 `b = np.empty(T+1)` 在内存中为 T+1 个（浮点）数字分配存储空间。
这些数字由 `for` 循环填充。
在开始时分配内存比使用 Python 列表和 `append` 更高效，因为后者必须反复向操作系统请求存储空间。
请注意，我们为图表添加了图例——这是一个你将在练习中被要求使用的功能。

### 3.6 练习

现在我们转向练习。在继续之前完成它们很重要，因为它们提出了我们将需要的新概念。

#### 3.6.1 练习 1

你的第一个任务是模拟并绘制相关时间序列

$$x_{t+1} = \alpha x_t + \epsilon_{t+1} \quad \text{其中} \quad x_0 = 0 \quad \text{且} \quad t = 0, \dots, T$$

假设冲击序列 $\{\epsilon_t\}$ 是独立同分布且标准正态的。
在你的解决方案中，将导入语句限制为

```python
import numpy as np
import matplotlib.pyplot as plt
```

设置 $T = 200$ 和 $\alpha = 0.9$。

#### 3.6.2 练习 2

从你对练习 2 的解决方案开始，绘制三个模拟的时间序列，分别对应 $\alpha = 0$、$\alpha = 0.8$ 和 $\alpha = 0.98$ 的情况。
使用 `for` 循环遍历 $\alpha$ 值。
如果可以，添加图例以帮助区分三个时间序列。
提示：

- 如果你在调用 `show()` 之前多次调用 `plot()` 函数，你生成的所有线条最终都会出现在同一个图形上。
- 对于图例，请注意表达式 `'foo' + str(42)` 的计算结果为 `'foo42'`。

#### 3.6.3 练习 3

与之前的练习类似，绘制时间序列

$x_{t+1} = \alpha |x_t| + \epsilon_{t+1}$ 其中 $x_0 = 0$ 且 $t = 0, \dots, T$

使用 $T = 200$、$\alpha = 0.9$ 和之前的 $\{\epsilon_t\}$。在线搜索一个可用于计算绝对值 $|x_t|$ 的函数。

#### 3.6.4 练习 4

几乎所有编程语言的一个重要方面是分支和条件。在 Python 中，条件通常使用 if-else 语法实现。这是一个例子，它为数组中的每个负数打印 $-1$，为每个非负数打印 $1$

```python
numbers = [-9, 2.3, -11, 0]
```

```python
for x in numbers:
    if x < 0:
        print(-1)
    else:
        print(1)
```

现在，为练习 3 编写一个新的解决方案，不使用现有函数来计算绝对值。用 if-else 条件替换这个现有函数。

#### 3.6.5 练习 5

这是一个更难的练习，需要一些思考和计划。任务是使用蒙特卡洛方法计算 $\pi$ 的近似值。除了以下内容外，不要使用任何导入

```python
import numpy as np
```

你的提示如下：

- 如果 $U$ 是单位正方形 $(0, 1)^2$ 上的二元均匀随机变量，那么 $U$ 落在 $(0, 1)^2$ 的子集 $B$ 中的概率等于 $B$ 的面积。
- 如果 $U_1, \dots, U_n$ 是 $U$ 的独立同分布副本，那么，随着 $n$ 变大，落在 $B$ 中的比例收敛到落在 $B$ 中的概率。
- 对于一个圆，$area = \pi * radius^2$。

### 3.7 解答

#### 3.7.1 练习 1

这是一个解决方案。

```python
a = 0.9
T = 200
x = np.empty(T+1)
x[0] = 0

for t in range(T):
    x[t+1] = a * x[t] + np.random.randn()

plt.plot(x)
plt.show()
```

#### 3.7.2 练习 2

```python
a_values = [0.0, 0.8, 0.98]
T = 200
x = np.empty(T+1)

for a in a_values:
    x[0] = 0
    for t in range(T):
        x[t+1] = a * x[t] + np.random.randn()
    plt.plot(x, label=f'$\alpha = {a}$')

plt.legend()
plt.show()
```

#### 3.7.3 练习 3

这是一个解决方案：

```python
a = 0.9
T = 200
x = np.empty(T+1)
x[0] = 0

for t in range(T):
    x[t+1] = a * np.abs(x[t]) + np.random.randn()

plt.plot(x)
plt.show()
```

#### 3.7.4 练习 4

这是一种方法：

```python
a = 0.9
T = 200
x = np.empty(T+1)
x[0] = 0

for t in range(T):
    if x[t] < 0:
        abs_x = - x[t]
    else:
        abs_x = x[t]
    x[t+1] = a * abs_x + np.random.randn()

plt.plot(x)
plt.show()
```

这是编写相同内容的更短方式：

```python
a = 0.9
T = 200
x = np.empty(T+1)
x[0] = 0

for t in range(T):
    abs_x = - x[t] if x[t] < 0 else x[t]
    x[t+1] = a * abs_x + np.random.randn()

plt.plot(x)
plt.show()
```

#### 3.7.5 练习 5

考虑嵌入在单位正方形中的直径为 1 的圆。
设 $A$ 为其面积，$r = 1/2$ 为其半径。
如果我们知道 $\pi$，我们可以通过 $A = \pi r^2$ 计算 $A$。
但这里的重点是计算 $\pi$，我们可以通过 $\pi = A/r^2$ 来实现。
总结：如果我们能估计直径为 1 的圆的面积，那么除以 $r^2 = (1/2)^2 = 1/4$ 就能得到 $\pi$ 的估计值。
我们通过采样二元均匀分布并查看落入圆中的比例来估计面积。

```python
n = 100000

count = 0
for i in range(n):
    u, v = np.random.uniform(), np.random.uniform()
    d = np.sqrt((u - 0.5)**2 + (v - 0.5)**2)
    if d < 0.5:
        count += 1

area_estimate = count / n

print(area_estimate * 4)  # dividing by radius**2
```

## 第4章
基础Python

**摘要** 基础Python编程始于理解该语言的基本变量、类型和运算符，以及如何处理错误。将介绍的基本类型包括数字、列表、字符串、集合和字典。不同的数据类型可以应用不同的操作。通过提供的练习，学习Python编程规则，并使用变量、类型和运算符执行简单任务。学习错误处理概念将有助于高效地捕获和响应异常。

**学习成果：**

- 编写你的第一行代码。
- 学习并应用核心的Python变量、数据类型和运算符。
- 在循环和逻辑条件中运用变量、数据类型和运算符来执行简单任务。
- 高效地捕获和响应异常。
- 使用集合从列表中提取唯一数据。

在第3章的简要介绍之后，让我们回顾一下本章所学的内容。我们将在下一章深入探讨Python的特性。
Python是一种解释型语言，语法非常简单。学习任何新语言的第一步都是输出“Hello, World!”。你将在Jupyter Notebook中打开一个新的笔记本：

![](img/fe95169249cfa7d2485028a094921a0b_51_0.png)

注意两件事：

- 下拉菜单项显示为`code`。
- 其下方的文本输入框布局（以`In []:`开头）。

这指定了该块用于代码。你也可以通过从菜单列表中选择`markdown`，将其用于像这样的结构化文本块。本教程不会教授markdown，但你可以在[这里](https://example.com)了解更多。

接下来的教程类似于[Learn Python的](https://example.com)，不过你将在自己的计算机上运行示例。

## 4.1 Hello, World!

现在，让我们从“Hello, World!”开始。在笔记本的代码块中输入以下文本，然后按`Ctrl-Enter`执行代码：
`print("Hello, World!")`

```
print("Hello, World!")
```

```
Hello, World!
```

你刚刚运行了你的第一个程序。看看Jupyter如何为你执行代码高亮，根据所用语法的性质改变文本的颜色。`print`是一个受保护的术语，会以绿色高亮显示。

这也展示了Jupyter Notebook的实用性。你可以像处理文档一样对待它，保存文件并将程序的输出存储在笔记本中。你甚至可以将此文件通过电子邮件发送给其他人，如果他们有Jupyter Notebook，他们就可以运行笔记本并查看你所做的内容。

从这里开始，我们将简单地通过Python编码教程，学习编码的语法和方法。

## 4.2 缩进

Python使用缩进来指示需要一起执行的代码部分。支持制表符和空格（通常每级四个），我的偏好是使用制表符。这是一个备受争议的话题，但不用担心。无论你决定怎么做都可以，但**无论如何——不要混合使用制表符缩进和空格缩进。**

在这个练习中，你将给一个变量赋值，检查比较是否为真，然后——根据结果——打印。

首先，在菜单栏上保存符号后面找到小的+符号。点击它，你将得到一个新的框来输入以下代码。完成后，按Ctrl-Enter或运行按钮。

```
x = 1
if x == 1:
    # 缩进... 注意Jupyter Notebook如何
    # 自动为你缩进
    print("x is 1")
```

```
x is 1
```

任何非受保护的文本术语都可以是变量。请注意Python变量的命名约定。x可以很容易地重写为你的名字。通常，最好尽可能描述性地命名我们的变量。这允许我们像阅读文本一样阅读算法/代码（即，代码描述了自身）。它也有助于其他人理解你编写的代码。

- 要给变量赋特定值，使用=。
- 要测试变量是否具有特定值，使用布尔运算符：
  - 等于：==
  - 不等于：!=
  - 大于：>
  - 小于：<
- 你还可以使用#符号为代码添加有用的注释。任何以#开头的行都不会被解释器执行。就我个人而言，我发现详细记录我的思考过程非常有用，因为通常当你稍后回来编写代码时，你不记得为什么这样做，做了什么，或者你的代码应该做什么。这在团队环境中尤其重要，因为不同的成员对同一个代码库有贡献。

## 4.3 变量和类型

Python不是“静态类型”的。这意味着你不必在使用所有变量之前声明它们。你可以随时创建新变量。Python也是“面向对象的”，这意味着每个变量都是一个对象。随着你经验的增加，这将变得更加重要。

让我们了解一下核心变量类型：

### 4.3.1 数字

Python支持两种数字数据类型：整数和浮点数。整数是整数（例如，7），而浮点数是小数（例如，7.321）。你也可以将整数转换为浮点数，反之亦然，但你需要意识到这样做的风险。

按照代码操作：

```
integer = 7
print(integer)
# 注意打印的类目前是int
print(type(integer))
```

```
7
<class 'int'>
```

```
float_ = 7.0
print(float_)
# 或者你可以转换你已经有的整数
myfloat = float(integer)
# 注意术语`float`是绿色的。它是一个受保护的术语。
print(myfloat)
```

```
7.0
7.0
```

```
# 现在看看当你将浮点数转换为整数时会发生什么
myint = int(7.3)
print(myint)
```

```
7
```

注意当你将浮点数转换为整数时精度丢失了吗？要小心，因为这可能是一扇门是否适合其框架与一扇门太小之间的区别。

### 4.3.2 字符串

字符串是Python中表示文本的术语。你可以用单引号或双引号定义它们。我将使用双引号（因为文本短语中经常使用单引号）。

尝试这些示例：

```
mystring = "Hello, World!"
print(mystring)
# 并演示如何在字符串中使用撇号
mystring = "Let's talk about apostrophes..."
print(mystring)
```

```
Hello, World!
Let's talk about apostrophes...
```

你还可以对变量应用简单的运算符或同时赋值多个变量。

```
one = 1
two = 2
three = one + two
print(three)

hello = "Hello,"
world = "World!"
helloworld = hello + " " + world
print(helloworld)

a, b = 3, 4
print(a, b)
```

```
3
Hello, World!
3 4
```

但是，请注意，混合变量数据类型会导致问题。

```
print(one + two + hello)
```

```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-8-a2961e4891f2> in <module>
----> 1 print(one + two + hello)

TypeError: unsupported operand type(s) for +: 'int' and 'str'
```

当你犯这样的错误时，Python会抛出一个错误，错误会尽可能详细地告诉你刚刚发生了什么。当你试图“调试”你的代码时，这非常有用。
在这种情况下，你被告知：TypeError: unsupported operand type(s) for +: 'int' and 'str'。
上下文应该清楚地表明你试图将两个整数变量与一个字符串组合。

你还可以将字符串与变量的占位符组合：

- 使用format将变量添加到字符串中，例如，"Variable {}".format(x)将用变量x的值替换字符串中的{}。
- 浮点数可能会失控（想象一下在字符串中包含一个有30位小数的数字），你可以使用"Variable {:10.4f}".format(x)来格式化它，其中10是分配给浮点数的空间量（如果你需要对齐一列数字，这很有用；你也可以省略它以包含所有有效数字），.4f是小数点后的位数。根据需要调整这些。

```
variable = 1/3 * 100
print("Unformated variable: {}%".format(variable))
print("Formatted variable: {:.3f}%".format(variable))
print("Space formatted variable: {:10.1f}%".format(variable))
```

```
Unformated variable: 33.33333333333333%
Formatted variable: 33.333%
Space formatted variable:         33.3%
```

### 4.3.3 列表

列表是任何类型变量的有序列表。你可以组合任意多的变量，它们甚至可以是多种数据类型。通常，除非你有特定的理由，否则列表将包含一种类型的变量。你也可以迭代列表（按顺序使用列表中的每个项目）。列表放在方括号之间：[]。

```
mylist = []
mylist.append(1)
mylist.append(2)
mylist.append(3)
# 列表中的每个项目都可以直接寻址。
# Python列表中的第一个地址从0开始
print(mylist[0])
# Python列表中的最后一个项目可以寻址为-1。
# 当你不知道列表可能有多长时，这很有帮助。
print(mylist[-1])
# 你也可以像这样选择列表中的数据子集
print(mylist[1:3])

# 你也可以使用`for`语句遍历列表。
# 注意`x`是一个新变量，它按顺序获取列表中每个项目的值。
```

for x in mylist:
    print(x)

```
1
3
[2, 3]
1
2
3
```

如果你尝试访问列表中不存在的项目，将会得到一个错误。

```
print(mylist[10])
```

```
---------------------------------------------------------------------------
IndexError                                Traceback (most recent call last)
<ipython-input-11-46c3ae90a572> in <module>
----> 1 print(mylist[10])

IndexError: list index out of range
```

让我们将这个概念与一个稍微复杂一点的例子结合起来。但首先，介绍一些新的语法：

- 使用 `isinstance` 检查变量的类型，例如，如果 `x` 是一个 `float`，那么 `isinstance(x, float)` 的结果将是 `True`。
- 你已经见过 `for` 循环，但你可以通过将列表包装在 `enumerate` 术语中来获取循环计数，例如，`for count, x in enumerate(mylist)` 将为你提供列表中每个项目的计数。
- 对列表进行数值或字母顺序排序可以使用 `sort` 完成。
- 获取列表中的项目数量就像询问 `len(list)` 一样简单。
- 如果你想计算某个特定变量在列表中出现的次数，可以使用 `list.count(x)`（其中 `x` 是你感兴趣的变量）。

自己试试看。

```python
# 让我们想象我们有一个无序的名称列表，其中
# 某种方式包含了一些随机数字。
# 在这个练习中，我们想要打印按字母顺序排列的名称列表，
# 不包含数字。
# 这不是完成这个练习的最佳方式，但它将
# 展示一系列技术。
names = ["John", 3234, 2342, 3323, "Eric", 234, "Jessica",
         734978234, "Lois", 2384]
print("Number of names in list: {}".format(len(names)))
# 首先，让我们去掉所有奇怪的整数。
new_names = []
for n in names:
    if isinstance(n, str):
        # 检查 n 是否是字符串
        # 注意我们现在如何缩进两次进入这个新组件
        new_names.append(n)
# 我们现在应该在新列表中只有名称了。让我们对它们进行排序。
new_names.sort()
print("Cleaned-up number of names in list: {}".format(len(new_names)))
# 最后，让我们打印它们。
for i, n in enumerate(new_names):
    # 在格式化字符串中同时使用 i 和 n
    # 将 i 加 1，因为列表从 0 开始
    print("{}. {}".format(i+1, n))
```

```
Number of names in list: 10
Cleaned-up number of names in list: 4
1. Eric
2. Jessica
3. John
4. Lois
```

## 4.3.4 字典

字典是 Python 中最有用和最通用的数据类型之一。它们类似于数组，但由键值对组成。存储在字典中的每个值都通过其键访问，值可以是任何类型的对象（字符串、数字、列表等）。
这允许你创建结构化记录。字典放在 {} 内。

```python
phonebook = {}
phonebook["John"] = {"Phone": "012 794 794",
                    "Email": "john@email.com"}
phonebook["Jill"] = {"Phone": "012 345 345",
                    "Email": "jill@email.com"}
phonebook["Joss"] = {"Phone": "012 321 321",
                    "Email": "joss@email.com"}
print(phonebook)
```

```
{'John': {'Phone': '012 794 794', 'Email': 'john@email.com'},
'Jill': {'Phone': '012 345 345', 'Email': 'jill@email.com'},
'Joss': {'Phone': '012 321 321', 'Email': 'joss@email.com'}}
```

请注意，你可以嵌套字典和列表。上面的例子展示了如何向现有字典添加值或创建带有值的字典。

你可以像遍历列表一样遍历字典，使用点号 `.items()`。在 Python 3 中，字典保持数据添加的顺序，但旧版本的 Python 不会。

```python
for name, record in phonebook.items():
    print("{}'s phone number is {}, and their email is {}".format(name, record["Phone"], record["Email"]))
```

```
John's phone number is 012 794 794, and their email is
john@email.com
Jill's phone number is 012 345 345, and their email is
jill@email.com
Joss's phone number is 012 321 321, and their email is
joss@email.com
```

你可以像上面那样添加新记录，也可以使用 `del` 或 `pop` 删除记录。它们各自有不同的效果。

```python
# 首先是 `del`
del phonebook["John"]
for name, record in phonebook.items():
    print("{}'s phone number is {}, and their email is {}".format(name, record["Phone"], record["Email"]))

# Pop 返回记录，并删除它
jill_record = phonebook.pop("Jill")
print(jill_record)
for name, record in phonebook.items():
    # 你可以看到系统中只剩下 Joss 了
    print("{}'s phone number is {}, and their email is {}".format(name, record["Phone"], record["Email"]))

# 如果你尝试删除字典中不存在的记录，
# 你会得到一个错误
del phonebook["John"]
```

```
Jill's phone number is 012 345 345, and their email is
jill@email.com
Joss's phone number is 012 321 321, and their email is
joss@email.com
{'Phone': '012 345 345', 'Email': 'jill@email.com'}
Joss's phone number is 012 321 321, and their email is
joss@email.com
```

```
---------------------------------------------------------------------------
KeyError                                  Traceback (most
recent call last)
<ipython-input-15-24fe1d3ad744> in <module>
     12 
     13 # If you try and delete a record that isn't in the
     14 # dictionary, you get an error
     15 del phonebook["John"]

KeyError: 'John'
```

需要养成的一个习惯是在假设变量具有你正在寻找的特性之前先测试它们。你可以测试一个字典，看看它是否有某个记录，如果没有，则返回一些默认答案。

你可以使用 `.get("key", default)` 术语来完成此操作。默认值可以是任何东西，包括另一个变量，或者简单地是 True 或 False。如果你将默认值留空（即 `.get("key")`），那么如果没有记录，结果将自动为 False。

```python
# False 和 True 是 Python 中的特殊术语，允许你设置测试
jill_record = phonebook.get("Jill", False)
if jill_record: # 即，如果你在上一步中得到了一个记录
    print("Jill's phone number is {}, and their email is {}".format(jill_record["Phone"], jill_record["Email"]))
else: # 替代方案，如果 `if` 返回 False
    print("No record found.")
```

No record found.

## 4.4 基本运算符

运算符是各种代数符号（如 +、-、*、/、% 等）。一旦你学会了语法，编程主要就是数学。

### 4.4.1 算术运算符

正如你所料，你可以对数字（整数和浮点数）使用各种数学运算符。

```python
number = 1 + 2 * 3 / 4.0
# 试着预测答案会是什么... Python 是否遵循运算顺序层级？
print(number)

# 取模 (%) 返回除法的整数余数
remainder = 11 % 3
print(remainder)

# 两个乘法等价于幂运算
squared = 7 ** 2
print(squared)
cubed = 2 ** 3
print(cubed)
```

```
2.5
2
49
8
```

### 4.4.2 列表运算符

```python
even_numbers = [2, 4, 6, 8]
# 我在学校的第一位老师之一说过："People are odd."
# Numbers are uneven."
# 他还说："Cecil John Rhodes always ate piles of"
# unshelled peanuts in parliament in Cape Town."
# "You'd know he'd been in parliament by the huge pile of"
# shells on the floor. He also never wore socks."
# "You'll never forget this." 我确实没忘。我不知道"
# 这是否属实。
uneven_numbers = [1, 3, 5, 7]
all_numbers = uneven_numbers + even_numbers
# 你认为会发生什么？
print(all_numbers)

# 你也可以重复列表序列
print([1, 2 , 3] * 3)
```

```
[1, 3, 5, 7, 2, 4, 6, 8]
[1, 2, 3, 1, 2, 3, 1, 2, 3]
```

我们可以将这些组合成一个小项目。

```python
x = object() # 一个通用的 Python 对象
y = object()

# 修改此代码以确保 x_list 和 y_list 各有
# 10 个重复对象
# 并且 concat_list 是 x_list 和 y_list 的连接
x_list = [x]
y_list = [y]
concat_list = []

print("x_list contains {} objects".format(len(x_list)))
```

print("y_list 包含 {} 个对象".format(len(y_list)))
print("big_list 包含 {} 个对象".format(len(concat_list)))

# 测试你的列表
if x_list.count(x) == 10 and y_list.count(y) == 10:
    print("快完成了...")
if concat_list.count(x) == 10 and concat_list.count(y) == 10:
    print("太棒了！")

```
x_list contains 1 objects
y_list contains 1 objects
big_list contains 0 objects
```

## 4.4.3 字符串运算符

你可以用字符串运算符完成很多令人惊讶的操作。

```python
# 你已经见过字符串的算术连接
helloworld = "Hello," + " " + "World!"
print(helloworld)

# 你也可以用乘法来创建重复序列
manyhellos = "Hello " * 10
print(manyhellos)

# 但别得意忘形。不是所有操作都有效。
nohellos = "Hello " / 10
print(nohellos)
```

```
Hello, World!
Hello Hello Hello Hello Hello Hello Hello
```

```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-20-b66f17ae47c7> in <module>
      8 
      9 # But don't get carried away. Not everything will work.
---> 10 nohellos = "Hello " / 10
     11 print(nohellos)

TypeError: unsupported operand type(s) for /: 'str' and 'int'
```

需要记住的一点是，字符串是字符的列表。这意味着你可以对字符串执行许多列表操作。此外，与列表相比，你还可以对字符串执行一些新的操作。

## 4.4 基本运算符

- 使用 `string.index("l")` 获取特定字母首次出现的索引，其中 l 是你要查找的字母。
- 与列表一样，使用 `string.count("l")` 计算特定字母的出现次数。
- 使用 `string[start:end]` 获取字符串的切片，例如 `string[3:7]`。如果你不确定字符串的末尾，记住可以使用负数从末尾开始计数，例如 `string[:-3]` 可以获取从第一个字符到倒数第三个字符的切片。
- 你也可以使用 `string[start:stop:step]` 在字符串中“步进”，例如 `string[2:6:2]`，这将跳过字符 2 和 5 之间的字符（即 6 是边界）。
- 你可以使用负数“步进”来反转字符的顺序，例如 `string[::-1]`。
- 你可以使用 `string.upper()` 和 `string.lower()` 将字符串转换为大写或小写。
- 测试字符串是否以子字符串开头或结尾：
  - `string.startswith(substring)` 返回 True 或 False
  - `string.endswith(substring)` 返回 True 或 False
- 使用 `in` 测试字符串是否包含子字符串，因此 `substring in string` 将返回 True 或 False。
- 你可以使用 `.split(s)` 将字符串拆分为真正的列表，其中 s 是用于拆分的特定字符，例如 s = "," 或 s = " "。你可以看到这对于拆分包含数字数据的文本可能很有用。

```python
a_string = "Hello, World!"
print("字符串长度: {}".format(len(a_string)))
# 你可以获取特定字母首次出现的索引
# 记住 Python 列表基于 0；第一个字母的索引是 0
# 还要注意双引号内使用单引号
print("第一个 'o' 的索引: {}".format(a_string.index("o")))
print("'o' 的计数: {}".format(a_string.count("o")))
print("第二个到第五个字符之间的切片: {}".format(a_string[2:6]))
print("从第三个到倒数第二个字符之间跳步: {}".format(a_string[3:-2:2]))
print("反转文本: {}".format(a_string[::-1]))
print("以 'Hello' 开头: {}".format(a_string.startswith("Hello")))
print("以 'Hello' 结尾: {}".format(a_string.endswith("Hello")))
print("包含 'Goodbye': {}".format("Goodbye" in a_string))
print("拆分字符串: {}".format(a_string.split(" ")))
```

```
字符串长度: 13
第一个 'o' 的索引: 4
'o' 的计数: 2
第二个到第五个字符之间的切片: llo,
从第三个到倒数第二个字符之间跳步: l,Wr
反转文本: !dlroW ,olleH
以 'Hello' 开头: True
以 'Hello' 结尾: False
包含 'Goodbye': False
拆分字符串: ['Hello,', 'World!']
```

## 4.5 逻辑条件

在 *缩进* 部分，你已经了解了 `if` 语句和一组布尔运算符，这些运算符允许你测试不同的变量。在布尔运算符列表的基础上，又增加了一组新的比较运算符：`and`、`or` 和 `in`。

```python
# 简单的布尔测试
x = 2
print(x == 2)
print(x == 3)
print(x < 3)

# 使用 `and`
name = "John"
print(name == "John" and x == 2)

# 使用 `or`
print(name == "John" or name == "Jill")

# 在列表上使用 `in`
print(name in ["John", "Jill", "Jess"])
```

```
True
False
True
True
True
True
```

这些可以用来创建使用 `if` 的细微比较。你可以使用 `if`、`elif` 和 `else` 进行一系列比较。记住代码必须正确缩进，否则你会得到意外的行为。

```python
# 意外的结果
x = 2
if x > 2:
    print("Testing x")
print("x > 2")
# 正确格式化
if x == 2:
    print("x == 2")
```

```
x > 2
x == 2
```

```python
# 演示更复杂的 if 测试
x = 2
y = 10
if x > 2:
    print("x > 2")
elif x == 2 and y > 50:
    print("x == 2 and y > 50")
elif x < 10 or y > 50:
    # 但是，记住，你不知道哪个条件为真
    print("x < 10 or y > 50")
else:
    print("Nothing worked.")
```

```
x < 10 or y > 50
```

两个特殊情况是 `not` 和 `is`。

- `not` 用于获取特定布尔测试的相反结果，例如 `not (False)` 返回 `True`。
- `is` 表面上看起来与 `==` 类似，但它测试的是实际对象是否相同，而不是对象反映的值是否相等。

快速演示：

```python
# 使用 `not`
name_list1 = ["John", "Jill"]
name_list2 = ["John", "Jill"]
print(not(name_list1 == name_list2))

# 使用 `is`
name2 = "John"
print(name_list1 == name_list2)
print(name_list1 is name_list2)
```

```
False
True
False
```

## 4.6 循环

循环遍历给定的序列，并且——在这里——确保缩进正确至关重要，否则你会得到意外的结果，不知道哪些代码在循环内部或外部。

- For 循环，`for`，遍历列表。在 `for` 循环中还有一些新的语法：
  - 在 *列表* 中你见过 `enumerate`，它允许你计算循环次数。
  - `range` 创建一个整数列表用于循环，`range(start, stop)` 创建一个介于 start 和 stop 之间的整数列表，或者 `range(num)` 创建一个从 0 到 num 的列表，或者 `range(start, stop, step)` 以 step 为增量遍历列表。
- While 循环，`while`，在特定条件为 `True` 时执行。`while` 的一些新语法是：
  - `while` 是一个条件语句（它需要一个测试返回 `True`），这意味着我们可以在 `while` 循环中使用 `else`（但不能在 `for` 中使用）。

```python
# For 循环
for i, x in enumerate(range(2, 8, 2)):
    print("{}. Range {}".format(i+1, x))

# While 循环
count = 0
while count < 5:
    print(count)
    count += 1 # count = count + 1 的简写
else:
    print("到达 while 循环末尾")
```

```
1. Range 2
2. Range 4
3. Range 6
0
1
2
3
4
到达 while 循环末尾
```

密切关注那个 `while` 循环中的缩进。如果 `count += 1` 在循环外部会发生什么？
如果你需要提前退出循环或跳过一步会发生什么？

- `break` 立即退出 `while` 或 `for` 循环。
- `continue` 跳过当前循环并返回到循环条件。

```python
# Break 和 while 条件
print("Break 和 while 条件")
count = 0
while True:
    # 你可能认为这会永远运行，但是...
    print(count)
    count += 1
    if count >= 5:
        break

# Continue
print("Continue")
for x in range(8):
    # 检查 x 是否为奇数
    if (x+1) % 2 == 0:
        continue
    print(x)
```

```
Break 和 while 条件
0
1
2
3
4
Continue
0
2
4
6
```

## 4.7 列表推导式

编码中的常见任务之一是遍历项目列表，编辑或应用某种形式的算法，然后返回一个新列表。
编写冗长的代码来完成这项工作既乏味又耗时。列表推导式是一种高效且简洁的方式来实现这一点。
例如，假设我们有一个句子，我们想计算每个单词的长度，但跳过所有的“the”：

```python
sentence = "for the song and the sword are birthrights sold to an usurer, but I am the last lone highwayman and I am the last adventurer"
words = sentence.split()
word_lengths = []
for word in words:
    if word != "the":
        word_lengths.append(len(word))
```

print(word_lengths)

# 使用列表推导式可以实现完全相同的功能
word_lengths = [len(word) for word in sentence.split(" ") if word != "the"]
print(word_lengths)

```
[3, 4, 3, 5, 3, 11, 4, 2, 2, 7, 3, 1, 2, 4, 4, 10, 3, 1, 2, 4, 10]
[3, 4, 3, 5, 3, 11, 4, 2, 2, 7, 3, 1, 2, 4, 4, 10, 3, 1, 2, 4, 10]
```

## 4.8 异常处理

在本节教程的剩余部分，我们将重点介绍一些更高级的语法和方法。

在[Python基础：字符串](02—Python basics.ipynb#Strings)中，你看到了使用 `+` 运算符连接字符串和整数的指令会导致错误：

```
print(1 + "hello")
```

```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-29-778236ccec55> in <module>
----> 1 print(1 + "hello")

TypeError: unsupported operand type(s) for +: 'int' and 'str'
```

在Python中，这被称为异常。这里的特定异常是TypeError。获取异常对于编码至关重要，因为它允许你修复语法错误、捕获传递错误变量或代码行为异常的故障。

然而，一旦你的代码投入生产，完全停止程序的错误会让用户感到沮丧。通常情况下，无法排除错误，有时发现某些问题的唯一方法就是尝试并查看函数是否会导致错误。

许多错误是完全预期的。例如，如果你需要用户输入一个整数，你希望防止他们输入文本，或者——在这个大规模黑客攻击的时代——你希望防止用户试图在文本字段中包含他们自己的代码。

当这种情况发生时，你需要一种方法来尝试执行你的代码，然后安全地捕获任何预期的异常。

- 使用 `try` 和 `except` 测试和捕获异常。
- 捕获特定错误，而不是所有错误，因为你仍然需要了解任何意外情况；否则，你可能会花费数小时试图找出一个被你的程序故意忽略的错误。
- 使用例如 `except (IndexError, TypeError):` 链接异常。这里是所有[常见异常](https://docs.python.org/3/library/exceptions.html)的链接。

```
# 当你尝试访问列表中不存在的索引时，会抛出 `IndexError`
# 在这个例子中，让我们捕获这个错误并做其他事情

def print_list(l):
    """
    对于给定的未知长度的列表 `l`，尝试打印出
    列表中的前10个项目。

    如果列表短于10，则用 `0` 填充剩余项目。
    """
    for i in range(10):
        try:
            print(l[i])
        except IndexError:
            print(0)

print_list([1,2,3,4,5,6,7])
```

```
1
2
3
4
5
6
7
0
0
0
```

你也可以使用 `raise` 故意触发异常。要更进一步编写自己的异常类型，请考虑[此解释](https://docs.python.org/3/tutorial/errors.html#user-defined-exceptions)。

```
def print_zero(zero):
    if zero != 0:
        raise ValueError("Not Zero!")
    print(zero)

print_zero(10)
```

```
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
<ipython-input-1-a5b85de8b30c> in <module>
      4     print(zero)
      5 
----> 6 print_zero(10)

<ipython-input-1-a5b85de8b30c> in print_zero(zero)
      1 def print_zero(zero):
      2     if zero != 0:
----> 3         raise ValueError("Not Zero!")
      4     print(zero)
      5 
ValueError: Not Zero!
```

### 4.8.1 集合

集合是没有重复条目的列表。你可能可以编写一个排序算法或字典来实现相同的目的，但集合更快、更灵活。

```
# 提取此句子中的所有唯一术语
print(set("the rain is wet and wet is the rain".split()))
```

```
{'rain', 'and', 'is', 'the', 'wet'}
```

- 使用set创建唯一的术语集。
- 要获取两个集合共有的成员，请使用set1.intersection(set2)。
- 获取一个集合和另一个集合的每个唯一成员，请使用set1.symmetric_difference(set2)。
- 要从请求集合（即调用点函数的集合）获取唯一成员，请使用set1.difference(set2)。
- 要获取两个列表的所有成员，请使用set1.union(set2)。

```
set_one = set(["Alice", "Carol", "Dan", "Eve", "Heidi"])
set_two = set(["Bob", "Dan", "Eve", "Grace", "Heidi"])

# 交集
print("集合一交集: {}".format(set_one.intersection(set_two)))
print("集合二交集: {}".format(set_two.intersection(set_one)))
```

```
# 对称差集
print("集合一对称差集: {}".format(set_one.symmetric_difference(set_two)))
print("集合二对称差集: {}".format(set_two.symmetric_difference(set_one)))

# 差集
print("集合一差集: {}".format(set_one.difference(set_two)))
print("集合二差集: {}".format(set_two.difference(set_one)))

# 并集
print("集合一并集: {}".format(set_one.union(set_two)))
print("集合二并集: {}".format(set_two.union(set_one)))
```

```
集合一交集: {'Dan', 'Heidi', 'Eve'}
集合二交集: {'Dan', 'Heidi', 'Eve'}
集合一对称差集: {'Carol', 'Grace', 'Alice', 'Bob'}
集合二对称差集: {'Grace', 'Carol', 'Alice', 'Bob'}
集合一差集: {'Alice', 'Carol'}
集合二差集: {'Bob', 'Grace'}
集合一并集: {'Carol', 'Grace', 'Heidi', 'Dan', 'Alice', 'Eve', 'Bob'}
集合二并集: {'Grace', 'Carol', 'Heidi', 'Dan', 'Alice', 'Eve', 'Bob'}
```

# 第5章
中级Python

**摘要** 基础Python中涵盖的代码通常限于简短的代码片段。中级Python将涵盖允许代码重用的概念，例如开发函数、类、对象、模块和包。函数是可调用的代码模块，编写时接收参数以执行任务并返回值。装饰器和闭包可用于修改函数行为。对象将变量和函数封装到一个单一实体中，这些实体在类中定义。Python中的模块是一组封装单一且相关任务的类或函数。包是收集在一起形成一个单一专注单元的一组模块。

**学习成果：**

- 通过将任务封装在函数中来开发和使用可重用代码。
- 将函数打包成灵活且可扩展的类。
- 将闭包和装饰器应用于函数以修改函数行为。

上一章（Python语法（基础））的代码仅限于简短的代码片段。解决更复杂的问题意味着更复杂的代码，跨越数百到数千行，并且——如果你想重用该代码——多次复制粘贴并不方便。更糟糕的是，任何错误都会被放大，任何更改都变得难以管理。

想象一下，你编写了一段代码，并且它已经在许多不同的文件中使用。当我们必须更改函数时，修改每个文件将很麻烦。如果使用的代码对应用程序至关重要，那么错过代码更改将是灾难性的。最好编写一个独立的模块来包含该任务，使其完全完美，并在需要解决相同问题或执行任务时随时调用它。

在软件中，将离散函数打包成自己的模块化代码的过程称为“抽象”。一个完整的软件系统由许多离散模块组成，这些模块相互作用以产生集成的体验。

在Python中，这些模块被称为 `functions`，围绕一组相关任务分组的一整套函数称为 `library` 或模块。库允许你继承由其他人开发和维护的各种强大的软件解决方案。

Python 是开源的，这意味着其源代码在许可证下发布，该许可证允许任何人出于任何目的研究、修改和分发该软件。许多最受欢迎的 Python 库也是开源的。有成千上万的共享库供你使用，也许当你足够自信时，还可以用你自己的代码为其做出贡献。

## 5.1 函数

函数是可调用的代码模块，有些带有参数或实参（你可以传递给函数的变量），它们执行一项任务并可能返回一个值。它们是将代码打包成离散块的一种便捷方式，使你的整个程序更具可读性、可重用性，并节省时间。
你也可以轻松地与他人共享你的函数，为他们节省时间。

- 你使用 `def` 来构建一个函数，如下所示：`def function_name(parameters): code return response`。
- `return` 是可选的，但它允许你将函数执行的任何任务的结果返回到调用该函数的地方。
- 要测试一个对象是否是函数（即可调用的），请使用 `callable`，例如，`callable(function)` 将返回 1。

```python
# 一个没有参数的简单函数
def say_hello():
    print("Hello, World!")

# 调用它就像这样简单
say_hello()

# 你可以测试它是否可调用
print(callable(say_hello))

# () <- 意味着调用一个函数，因此 callable 检查某物是否可调用
```

```
Hello, World!
True
```

参数可以是任何变量，例如整数、字符串、列表、字典，甚至是其他函数。这时你开始意识到在代码中留下注释和解释的重要性，因为你需要确保使用该函数的任何人都知道函数期望什么变量以及以什么顺序传递。
函数也可以执行计算并将结果返回给调用它们的任何对象。

```python
# 一个带有两个字符串参数的函数
def say_hello_to_user(username, greeting):
    # 返回对用户名的问候
    print("Hello, {}! I hope you have a great {}.".format(username, greeting))

# 调用它
say_hello_to_user("Jill", "day")

# 执行计算并返回结果
def sum_two_numbers(x, y):
    # 返回 x + y 的和
    return x + y

sum_two_numbers(5, 10)
```

```
Hello, Jill! I hope you have a great day.
15
```

你可以看到，在 `say_hello_to_user` 函数中交换 `username` 和 `greeting` 会令人困惑，但在 `sum_two_numbers` 中交换数字则不会引起问题。
你不仅可以从函数中调用函数，还可以创建本身就是函数或函数结果的变量。

```python
def number_powered(number, exponent):
    # 返回 number 的 exponent 次幂
    return number ** exponent

# Jupyter 会保留其他单元格中调用过的函数
# 这意味着 `sum_two_numbers` 仍然可用
def sum_and_power(number1, number2, exponent):
    # 返回两个数字的和，然后计算其指数
    summed = sum_two_numbers(number1, number2)
    return number_powered(summed, exponent)

# 调用 `sum_and_power`
print(sum_and_power(2, 3, 4))
```

```
625
```

通过仔细的命名和大量的注释，你可以看到如何使你的代码极具可读性和自解释性。
在函数中编写注释的一种更好的方式称为文档字符串。

- 文档字符串写在三组反引号之间的结构化文本中，例如，`""" This is a docstring """`。
- 你可以通过调用 `function.__doc__` 来访问函数的文档字符串。

```python
def docstring_example():
    """
    一个返回 `True` 的示例函数。
    """
    return True

# 打印文档字符串
print(docstring_example.__doc__)

# 调用它
print(docstring_example())
```

```
An example function which returns `True`.
True
```

## 5.2 类和对象

一个完整的 Python 对象是将变量和函数封装到一个单一实体中。对象从类中获取其变量和函数。
类是 Python 中大部分操作发生的地方，编码在很大程度上由生成和使用类来执行任务组成。
一个非常基本的类看起来像这样：

```python
class myClass:
    """
    一个演示类。
    """
    my_variable = "Look, a variable!"

    def my_function(self):
        """
        一个演示类函数。
        """
        return "I'm a class function!"

# 你通过创建一个新的类对象来调用一个类
new_class = myClass()

# 你可以通过点号调用来访问类变量或函数
# 如下所示
print(new_class.my_variable)
print(new_class.my_function())

# 访问类的文档字符串
print(myClass.__doc__)
print(myClass.my_function.__doc__)
```

```
Look, a variable!
I'm a class function!

    A demonstration class.

        A demonstration class function.
```

让我们解析一下新的语法。

- 你通过像 `class()` 这样调用它来实例化一个类。如果你只调用 `class`，而不带括号，你将获得对象本身。这很有用，因为你可以像传递变量一样传递类。
- 类的所有变量和函数都通过点号调用 `.function()` 或 `.variable` 来访问。你甚至可以向你创建的类添加新的函数和变量。但请记住，这些在你创建的新类中将不存在，因为你没有更改底层代码。
- 类中的函数需要一个基本参数，按照惯例，该参数被称为 `self`。关于为什么需要 `self` 有一个复杂的解释，但简而言之，可以将其视为对象本身的实例。因此，在类内部，`self.function` 是类调用其组件函数的方式。
- 你也可以像以前一样访问文档字符串。

```python
# 向类实例添加一个新变量
new_class1 = myClass()
new_class1.my_variable2 = "Hi, Bob!"
print(new_class1.my_variable2, new_class1.my_variable)

# 但是，尝试在 new_class 中访问 my_variable2 会导致错误
print(new_class.my_variable2)
```

```
Hi, Bob! Look, a variable!
```

```
---------------------------------------------------------------------------
AttributeError                            Traceback (most recent call last)
<ipython-input-6-544fecdbf014> in <module>()
      5 
      6 # But, trying to access my_variable2 in new_class causes an error
----> 7 print(new_class.my_variable2)

AttributeError: 'myClass' object has no attribute 'my_variable2'
```

类可以用一组可用的变量来初始化自身。这使得自引用更加明确，并且还允许你向类传递参数以设置初始值。

- 使用特殊函数 `def __init__(self)` 初始化一个类。
- 使用 `__init__(self, arguments)` 向你的函数传递参数。
- 我们还可以区分参数和关键字参数：
    - **参数**：这些以通常的方式传递，作为一个单独的项，例如，`my_function(argument)`。
    - **关键字参数**：这些以你想到字典的方式传递，例如，`my_function(keyword_argument = value)`。这也是一种用默认值初始化参数的方法。如果该参数有默认值时你省略了它，它将应用默认值而不会导致函数失败。
    - 函数通常需要传递许多参数和关键字参数，这可能会变得混乱。你也可以将参数列表视为一个列表，将关键字参数列表视为一个字典。处理这个问题的一种更整洁的方式是像这样引用你的参数和关键字参数，`my_function(*args, **kwargs)`，其中 `*args` 将作为有序列表对函数可用，`**kwargs` 作为字典可用。

```python
# 所有这些新概念的演示

class demoClass:
    """
    一个带有 __init__ 函数和一个接受 args 和 kwargs 的函数的演示类。
    """

    def __init__(self, argument = None):
        """
        当 demoClass 初始化时自动调用的函数。
        """
        self.demo_variable = "Hello, World!"
        self.initial_variable = argument

    def demo_class(self, *args, **kwargs):
        """
        一个演示类，它循环遍历提供的任何 args 和 kwargs 并打印它们。
        """
        for i, a in enumerate(args):
            print("Arg {}: {}".format(i+1, a))
        for k, v in kwargs.items():
            print("{} - {}".format(k, v))
        if kwargs.get(self.initial_variable):
            print(self.demo_variable)
```

## 5.3 模块与包

Python 中的模块是一组封装了单一且相关任务的类或函数。包则是一组模块的集合，它们被组织成一个集中的单元。包也可以被称为库。

创建模块非常简单，只需将你的类代码保存在扩展名为 `.py` 的文件中即可（就像文本文件以 `.txt` 结尾一样）。

### 5.3.1 编写模块

库中的一组模块有特定的要求。假设我们希望开发一个乒乓球游戏。我们可以将游戏逻辑放在一个模块中，而将绘制游戏的功能放在另一个模块中。这将导致一个具有以下文件结构的文件夹：

```
pingpong/
pingpong/game.py
pingpong/draw.py
```

每个文件中将包含一组函数。假设在 `draw.py` 中有一个名为 `draw_game` 的函数。如果你想将 `draw_game` 函数导入到 `game.py` 文件中，惯例如下：

```
import draw
```

这将导入 `draw.py` 文件中的所有内容。之后，你可以通过调用 `draw.draw_game` 等方式来访问该文件中的函数。
或者，你可以直接访问每个函数，并且只导入你需要的内容（因为有些文件可能非常大，你不一定希望导入所有内容）：

```
from draw import draw_game
```

你并不总是希望从解释器（如 Jupyter Notebook）运行程序。当你直接从命令行运行程序时，你需要一个名为 `main` 的特殊函数，然后按如下方式执行：

```
if __name__ == '__main__':
    main()
```

将这些内容整合在一起，从命令行调用 `game.py` 的语法将是：

- Python 函数和类可以保存到扩展名为 `.py` 的文件中以供重用。
- 你可以使用 `import filename`（不带 `.py` 扩展名）从这些文件导入函数，或者使用 `from filename import class, function1, function2` 从该文件导入特定的函数或类。
- 你可能会注意到，运行程序后，Python 会自动创建一个同名但扩展名为 `.pyc` 的文件。这是文件的编译版本，会自动发生。
- 如果你打算从命令行运行文件，必须插入一个 `main` 函数并按如下方式调用它：`if __name__ == '__main__': main()`。
- 如果一个模块包含大量你打算在自己的代码中使用的函数，那么你可以指定一个自定义名称来使用。例如，我们将在下一节学习的模块叫做 `pandas`。惯例是将其导入为 `import pandas as pd`。现在你将使用点表示法 `pd.function` 来访问 `pandas` 中的函数。
- 你还可以根据逻辑条件导入模块。如果你在相同的名称下导入这些选项，你的代码不会受到逻辑结果的影响。

将所有这些内容整合到一个伪代码示例中（即，此代码无法运行，因此请不要尝试执行它）：

```python
# game.py
# 导入 draw 模块
visual_mode = True
if visual_mode:
    # 在可视化模式下，我们使用图形进行绘制
    import draw_visual as draw
else:
    # 在文本模式下，我们打印文本
    import draw_textual as draw

def main():
    result = play_game()
    # 这可以是可视化的或文本的，取决于 visual_mode
    draw.draw_game(result)
```

```
---------------------------------------------------------------------------
ModuleNotFoundError                       Traceback (most recent call last)
<ipython-input-15-caaebde59de2> in <module>
      4 if visual_mode:
      5     # in visual mode, we draw using graphics
----> 6     import draw_visual as draw
      7 else:
      8     # In textual mode, we print out text

ModuleNotFoundError: No module named 'draw_visual'
```

使用以下伪代码，程序将会中断。但请注意，这展示了在 Jupyter Notebook 中尝试代码片段是多么“安全”。不会造成任何损害。

## 5.4 内置模块

内置模块种类繁多。Jupyter Notebook 附带了更多你可以探索的第三方模块列表。

- 导入模块后，`dir(module)` 可以让你查看该库中实现的所有函数列表。
- 你也可以使用 `help(module)` 阅读模块文档字符串中的帮助信息。

让我们探索一个你将在本课程的未来课程中使用和学习的模块：pandas。
我们将打印 pandas 文档字符串的前 1000 个字符。

```python
import pandas as pd

help(pd)
```

```
Help on package pandas:

NAME
    pandas

DESCRIPTION
    pandas - a powerful data analysis and manipulation library
    for Python

    ================================================================

    **pandas** is a Python package providing fast, flexible, and expressive data
    structures designed to make working with "relational" or "labeled" data both
    easy and intuitive. It aims to be the fundamental high-level building block for
    doing practical, **real world** data analysis in Python. Additionally, it has
    the broader goal of becoming **the most powerful and flexible open source data
    analysis / manipulation tool available in any language**. It is already well on
    its way toward this goal.

    Main Features
    -------------
    Here are just a few of the things that pandas does well:

      - Easy handling of missing data in floating point as well as non-floating
        point data.
      - Size mutability: columns can be inserted and deleted from DataFrame and
      higher dimensional objects
      - Automatic and explicit data alignment: objects can be explicitly aligned to a set of labels, or the user can simply ignore the labels and let `Series`, `DataFrame`, etc. automatically align the data for you in computations.
      - Powerful, flexible group by functionality to perform split-apply-combine operations on datasets, for both aggregating and transforming data.
      - Make it easy to convert ragged, differently-indexed data in other Python and NumPy data structures into DataFrame objects.
      - Intelligent label-based slicing, fancy indexing, and subsetting of large datasets.
      - Intuitive merging and joining datasets.
      - Flexible reshaping and pivoting of datasets.
      - Hierarchical labeling of axes (possible to have multiple labels per tick).
      - Robust IO tools for loading data from flat files (CSV and delimited), Excel files, databases, and saving/loading data from the ultrafast HDF5 format.
      - Time series-specific functionality: date range generation and frequency conversion, moving window statistics, date shifting and lagging.

PACKAGE CONTENTS
_config (package)
_libs (package)
_testing
_typing
_version
api (package)
arrays (package)
compat (package)
conftest
core (package)
errors (package)
io (package)
plotting (package)
testing
tests (package)
tseries (package)
util (package)
```

## 5.5 编写包

包是包含多个模块和文件的库。它们存储在目录中，并有一个重要要求：每个包都是一个目录，该目录**必须**包含一个初始化文件，其名称（毫不意外）为 `__init__.py`。
该文件可以完全为空，但它会随 `import` 函数一起被导入和执行。这允许你在包首次导入时设置一些规则或执行初始步骤。
你可能会担心——由于 Python 文件和代码的模块化特性——你可能会多次导入同一个库。Python 会进行跟踪，并且只会导入（并初始化）该包一次。
`__init__.py` 文件的一个有用之处在于，你可以使用命令 `from package import *` 来限制导入的内容。

```python
#__init__.py

__all__ = ["class1", "class2"]
```

这意味着 `from package import *` 实际上只导入 `class1` 和 `class2`。

接下来的两个部分是可选的，因为在你当前的开发实践阶段，你不太可能需要编写这种性质的代码，但了解 Python 如何以稍微更高级的方式使用可能会很有用。

## 5.6 闭包

Python 有作用域的概念。在类或函数内部创建的变量仅在该类或函数内部可用。变量在其被调用的作用域内可用。如果你想让变量在函数内部可用，你需要将它们作为参数传递（正如你之前所见）。

有时你希望有一个全局参数对所有函数可用，有时你希望一个变量对特定函数可用，而不被更广泛地使用。能够实现这一点的函数称为闭包，而闭包始于嵌套函数。

嵌套函数是在另一个函数内部定义的函数。这些嵌套函数可以访问在外部作用域中创建的变量。

```python
def transmit_to_space(message):
    """
    这是外部函数
    """
    def data_transmitter():
        """
        嵌套函数
        """
        print(message)
    # 现在外部函数调用嵌套函数
    data_transmitter()

transmit_to_space("Test message")
```

```
Test message
```

记住函数也是对象很有用，因此我们可以简单地将嵌套函数作为响应返回。

```python
def transmit_to_space(message):
    """
    这是外部函数
    """
    def data_transmitter():
        """
        嵌套函数
        """
        print(message)
    # 返回嵌套函数的对象（即不带括号）
    return data_transmitter

msg = transmit_to_space("Into the sun!")
msg()
```

```
Into the sun!
```

## 5.7 装饰器

闭包可能看起来有点深奥。为什么要使用它们？
从 Python 代码的模块化角度来思考。有时你希望在函数作用于参数之前对其进行预处理。你可能有多个不同的函数，但你希望每次以相同的方式验证数据。与其修改每个函数，不如将你的函数封装起来，只在闭包完成其任务后返回数据。
一个例子是在网站中。某些函数应该只在用户有权执行时才执行。在每个函数中测试这一点是乏味的。
Python 有将函数封装在闭包中的语法。这称为装饰器，其形式如下：

```python
@decorator
def functions(arg):
    return True
```

这等同于 `function = decorator(function)`，这与上一节中闭包的结构方式类似。
作为一个简单的例子，我们有

```python
def repeater(old_function):
    """
    一个闭包，用于任何作为 `old_function` 传递的函数，
    返回 `new_function`
    """
    def new_function(*args, **kwds):
        """
        一个演示函数，重复外部作用域中的任何函数。
        """
        old_function(*args, **kwds)
        old_function(*args, **kwds)
    return new_function

# 我们像这样使用 `repeater` 作为装饰器
@repeater
def multiply(num1, num2):
    print(num1 * num2)

# 并执行
multiply(6,7)
```

```
42
42
```

你可以修改输出以及输入。

```python
def exponent_out(old_function):
    """
    此修改适用于任何 args 和 kwargs 的组合。
    """
    def new_function(*args, **kwargs):
        return old_function(*args, **kwargs) ** 2
    return new_function

def exponent_in(old_function):
    """
    此修改仅在我们知道有一个参数时有效。
    """
    def new_function(arg):
        return old_function(arg ** 2)
    return new_function

@exponent_out
def multiply(num1, num2):
    return num1 * num2

print(multiply(6,7))

@exponent_in
def digit(num):
    return num

print(digit(6))

# 并且，让我们触发一个错误
@exponent_in
def multiply(num1, num2):
    return num1 * num2

print(multiply(6,7))
```

```
1764
36
```

```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
<ipython-input-15-2f68e5a397d0> in <module>()
     32     return num1 * num2
     33 
---> 34 print(multiply(6,7))

TypeError: new_function() takes 1 positional argument but 2 were given
```

你可以使用装饰器在运行函数之前检查参数是否满足某些条件。

```python
class ZeroArgError(Exception):
    pass

def check_zero(old_function):
    """
    检查传递给函数的参数以确保它不是零。
    """
    def new_function(arg):
        if arg == 0:
            raise ZeroArgError("Zero is passed to argument")
        old_function(arg)
    return new_function

@check_zero
def print_num(num):
    print(num)

print_num(0)
```

```
---------------------------------------------------------------------------
ZeroArgError                             Traceback (most recent call last)
<ipython-input-22-b35d37f4e5e4> in <module>
     16     print(num)
     17 
---> 18 print_num(0)
```

## 第6章 高级Python

**摘要** 高级Python将涵盖Python中的概念，以加深对其行为的理解。涵盖的主题包括魔法方法、推导式、函数式编程部分、可迭代对象、装饰器、面向对象编程、属性和元类。魔法方法是特殊方法，可以通过访问Python内置语法特性来丰富类设计。推导式、函数式编程部分、可迭代对象和装饰器是有用的特性，可以帮助编写更简洁、更清晰的代码。了解属性和元类的工作原理有助于使用面向对象编程范式编写结构更好的代码。

**学习成果：**

- 理解Python魔法方法以及什么是Pythonic代码。
- 学习并应用Python中的面向对象概念。
- 理解Python中MRO（方法解析顺序）是如何实现的。
- 探索高级技巧和窍门。

现在我们将尝试介绍该语言的一些高级特性。

## 6.1 Python魔法方法

在我们探讨魔法方法之前，这里快速概述一下不同的方法命名约定：

```
1. _method    : 防止因"from xyz
   ->import *"语句而自动导入。
2. __method   : 标记为私有方法。
3. method_    : 处理保留字
4. __method__ : 魔法函数，钩子，在
   ->各种内置运算符和函数上触发。
```

```python
class A(object):
    def __foo(self):
        print("A foo")
    def class_(self):
        self.__foo()
        print(self.__foo.__name__)
    def __doo__(self):
        print("doo")

a = A() # 实例化A并赋值给对象a
print(hasattr(a, '__foo')) # 这个属性去哪了？
a.class_()
a.__doo__()
```

```
False
A foo
__foo
doo
```

所以我们可以看到，在类外部无法访问私有方法，这是由于名称修饰。可以使用内置的`dir`方法来检查成员。

```python
print(dir(a))
```

```
['__A_foo', '__class__', '__delattr__', '__dict__', '__dir__',
'__doc__', '__doo__', '__eq__', '__format__', '__ge__',
'__getattribute__', '__gt__', '__hash__', '__init__',
'__init_subclass__', '__le__', '__lt__', '__module__', '__ne__',
'__new__', '__reduce__', '__reduce_ex__', '__repr__',
'__setattr__', '__sizeof__', '__str__', '__subclasshook__',
'__weakref__', 'class_']
```

正如我们所见，名称已更改为`_A_foo`，这就是它“私有”的唯一原因；如果我们通过其修饰后的名称显式调用它，它是完全可以访问的。

```python
a._A_foo()
```

```
A foo
```

值得注意的是，`__magic_method__`格式除非使用预定义的名称，否则不会做任何特殊的事情。还强烈建议您只覆盖内置的魔法方法，而不是像我之前那样重新定义自己的。

```python
class P(object):
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __add__(self, other):
        return P(self.x + other.x, self.y + other.y)

    def __gt__(self, other):
        # 如果x和y分量都大于另一个对象的x和y
        return (self.x > other.x) and (self.y > other.y)

    def __str__(self):
        return "x : %s, y : %s" % (self.x, self.y)

p1 = P(0,0)
p2 = P(3,4)
p3 = P(1,3)

print(p3 + p2)
print(p1 > p2)
print(p2 > p1)
```

```
x : 4, y : 7
False
True
```

你甚至可以添加像**切片能力**这样的功能。

```python
class Seq(object):
    def __getitem__(self, i):
        if type(i) is slice:
            # 这有边界情况问题，但只是演示！
            return list(range(i.start, i.stop))
        else:
            return i

s = Seq()
print(s[5])
print(s[-4])
print(s[2:5])
```

```
5
-4
[2, 3, 4]
```

*注意* 我们只涵盖了所有“魔法”函数中非常小的一部分。请务必查看官方Python文档以获取详尽的参考。

### 6.1.1 练习

在这个练习中，我们将练习如何在Python中使用魔法方法。
任务：新加坡元和欧元的汇率是1比1.8。用新加坡元和欧元进行一些算术运算。

- 将20新加坡元加到40欧元上，并以新加坡元给出答案。
- 从40欧元中减去20新加坡元，并以新加坡元给出答案。
- 从100新加坡元中减去20欧元，并以欧元给出答案。

```python
## 第一种方法

print(20 + 40 * 1.8)
print(40 * 1.8 - 20)
print(100/1.8 - 20)
```

```
92.0
52.0
35.55555555555556
```

答案看起来不太好。
一个更清晰、更易理解的方法是使用面向对象编程。
任务：使用类和面向对象编程实现以下任务。

### 6.1.2 解答

```python
exchange = {"SGD":{"Euro":1.8}}

class Money:
    def __init__(self, amount,currency):
        self.amt =amount
        self.currency = currency

    def __add__(self, money):
        if isinstance(money,self.__class__):
            if self.currency == money.currency:
                return Money(self.amount+money.amt,self.currency)
            else:
                converted_rate = exchange[self.currency][money.currency]*money.amt
                return Money(self.amt+converted_rate,self.currency)

    def __sub__(self,money):
        money.amt*=-1
        return self.__add__(money)

    def convert(self, currency):
        converted_rate = exchange[self.currency][currency] * self.amt
        return Money(converted_rate, currency)

    def __repr__(self):
        return "The amount is {} in {}".format(round(self.amt, 2), self.currency)
```

```python
Money(20, 'SGD') + Money(40, 'Euro')
```

```
The amount is 92.0 in SGD
```

```python
Money(20, 'SGD') - Money(10, 'Euro')
```

```
The amount is 2.0 in SGD
```

```python
m = Money(100, 'SGD') - Money(20, 'Euro')
m.convert('Euro')
```

```
The amount is 115.2 in Euro
```

## 6.2 推导式

Python推导式为我们提供了有趣的方式来填充内置数据结构，就像数学家那样使用表达式。推导式是从函数式语言借鉴而来的一种范式，提供了大量的语法糖。

```python
l = [i for i in range(0,5)]
l2 = [i*i for i in range(0,5)]
```

我们还可以使用if语句和嵌套循环来定义稍微复杂一些的表达式。

```python
l = [i for i in range(0,5) if i % 2 == 0]
print(l)
```

```
[0, 2, 4]
```

```python
# 获取所有x > y且x, y < 5的组合
xy = [ (x, y) for x in range (0,5) for y in range (0, 5) if x > y]
print(xy)
```

```
[[(1, 0), (2, 0), (2, 1), (3, 0), (3, 1), (3, 2), (4, 0), (4, 1), (4, 2), (4, 3)]]
```

```python
# 我们甚至可以调用函数
l = [x.upper() for x in "hello"]
print(l)
```

```
['H', 'E', 'L', 'L', 'O']
```

```python
# 创建列表的列表也很简单
gre = "hello how are you doing?"
[[s.lower(), s.upper(), len(s)] for s in gre.split()]
```

```
[['hello', 'HELLO', 5],
 ['how', 'HOW', 3],
 ['are', 'ARE', 3],
 ['you', 'YOU', 3],
 ['doing?', 'DOING?', 6]]
```

```python
# 嵌套推导式 - 我们可以这样做，但可能可读性不强
matrix = [[i+x for i in range(3)] for x in range(3)]
print (matrix)
```

```
[[0, 1, 2], [1, 2, 3], [2, 3, 4]]
```

```python
# 我们也可以有字典推导式
d = {x : x**2 for x in range(5)}
print (d)
```

```
{0: 0, 1: 1, 2: 4, 3: 9, 4: 16}
```

## 6.3 函数式编程部分

有很多从函数式语言借鉴的概念，使代码看起来更优雅。列表推导式只是冰山一角。我们有内置的辅助函数，如lambda、filter、zip、map、all、any，帮助我们编写更清晰的代码。除了内置组件，我们还有functools（我不会介绍），它甚至可以帮助我们处理偏函数和柯里化。

## 6.3 函数式部件

```python
# 当你需要将匿名函数定义为表达式时，可以使用 lambda
# 在这个例子中，你可以定义一个函数并传递给 foo，或者使用 lambda
# 在这种情况下，lambda 更简洁。
# lambda 可以接受任意数量的参数，其函数体是一个表达式，该表达式也是返回值

def foo(list_, func):
    l = []
    for i in list_:
        l.append(func(i))
    return l

def sq(i):
    return i**2

l = [i for i in range(5)]
print (foo(l, sq))
print (foo(l, lambda x : x**2))
```

```
[0, 1, 4, 9, 16]
[0, 1, 4, 9, 16]
```

```python
class P(object):
    def __init__(self, x,y):
        self.x = x
        self.y = y
    def __str__(self):
        return "x : %s" % self.x

l = [P(5,5), P(2,2), P(1,1), P(4,4), P(3,3)]
l.sort(key=lambda x: (x.x)**2 + (x.y)**2)
for p in l : print (p) # [str(p) for p in l]

# 使用 lambda 还有更多复杂和晦涩的方式（利用），
# 如果你感兴趣，可以在线搜索
# 查看带多个参数的 lambda
# lambda *x : sys.stdout.write(" ".join(map(str, x)))
```

```
x : 1
x : 2
x : 3
x : 4
x : 5
```

```python
# filter 是一个函数，它接受一个可迭代对象和一个可调用对象
# 将函数应用于每个元素，即 ret = func(element)
# 并返回一个列表，其中包含 'ret' 为真的元素

l = range(0,10)
l = filter(lambda x : x%2==0, l)
print (l, type(l))
```

```
<filter object at 0x000001EDD08B9548> <class 'filter'>
```

```python
# zip 用于将一堆可迭代对象缝合在一起
# 生成的列表大小是所有传入迭代器中最小的那个！

a = [1,2,3,4,5]
b = (0,4,6,7)
c = {1:'a', 7:'b', 'm':'v'}

print (zip(a,b,c))
```

```
<zip object at 0x000001EDD0755C48>
```

尽管 zip 看起来微不足道，但它对于数学算法——矩阵、曲线拟合、插值、模式识别等——来说是一个相当重要的操作。它在工程应用中也非常重要，比如数字信号处理，其中你做的大部分工作是组合多个信号或对它们应用线性变换——这两者都基于样本索引，因此，使用 zip。
每次重新实现它并处理所有边缘情况等会很麻烦。

```python
# map - 接受一个可迭代对象和一个可调用对象 - 将可调用对象应用于可迭代对象的每个元素
# 返回一个新列表，其中每个元素是 "callable(elem)" 的返回值

print (map(lambda x: x**2, range(10)))
```

```
<map object at 0x000001EDD0755108>
```

```python
# map 作为“应用”函数到可迭代对象的简写非常有用，
# 尤其是与 lambda 结合使用时
import sys
my_print = lambda *x : sys.stdout.write(" ".join(map(str, x)))
my_print("hello", "how are you", 1234)
```

```
hello how are you 1234
```

## 6.4 可迭代对象

列表、字典和元组都是可迭代对象。也就是说，我们可以“迭代”它们。任何支持迭代器协议的对象都是迭代器。迭代器协议规定对象应重写 `__iter__` 魔术方法，该方法返回一个具有 `.next()` 方法并引发 `StopIteration` 异常的对象。
创建可迭代对象有 4 种关键方式：

1.  迭代器 - 重写 `__iter__` 和 `next()` 的类
2.  生成器函数 - 使用 `yield` 的函数
3.  生成器表达式
4.  重写 `__getitem__` 魔术方法。

```python
# 1. 迭代器

class myitr:
    def __init__(self, upper_limit=5):
        self.limit=upper_limit
    def __iter__(self):
        self.index = 0
        return self
    def __next__(self):
        if self.index < self.limit:
            self.index += 1
            return self.index
        else:
            raise StopIteration

for i in myitr(5):
    print(i)
```

```
1
2
3
4
5
```

```python
# 2. 生成器

def gen(lim):
    i = 0
    while i < lim:
        yield i
        i = i + 1

for i in gen(5):
    print(i)
```

```
0
1
2
3
4
```

```python
# 3. 生成器表达式

def seq(num):
    return (i**2 for i in range(num))

for i in seq(5):
    print (i)
```

```
0
1
4
9
16
```

```python
# 4. 重写 __getitem__

class Itr(object):
    def __init__(self, x):
        self.x = x

    def __getitem__(self, index):
        if index < self.x:
            return index
        else:
            raise StopIteration

for i in Itr(5):
    print (i)
```

```
0
1
2
3
4
```

## 6.5 装饰器

在开始介绍装饰器之前，我们需要了解一点闭包的知识。闭包是一个函数对象，它记住其所在作用域中的值，无论这些作用域是否仍然存在于内存中。最常见的情况是，我们在一个函数内部定义另一个函数并返回内部函数。如果内部函数定义使用了外部函数中的变量/值，即使在返回后（并且不再处于外部函数的作用域中），它仍然保持对这些变量的引用。

```python
# 闭包示例 - raised_to_power 返回一个函数，该函数接受一个变量并将其提升到 'n' 次幂
# 'n' 只传递一次 - 在定义函数时！

def raised_to_power(n):
    def fn(x):
        return x**n
    return fn

p2 = raised_to_power(2)
p3 = raised_to_power(3)

print (p2(2), p2(3)) # 仍然记得 n=2
print (p3(2), p3(3)) # 仍然记得 n=3
```

```
4 9
8 27
```

```python
# 必须小心！

def power_list(n):
    '''返回一个函数列表，每个函数将其参数提升到 i 次幂，其中 i : 0 --> n'''
    fn_list = []

    def fn(x):
        return x**i

    for i in range(n):
        # 即使 fn 在这里定义也没关系
        fn_list.append(fn)

    return fn_list

for j in power_list(4):
    print (j(2)) # 打印 2 的 3 次幂，共 4 次
```

```
8
8
8
8
```

```python
# 装饰器只是定义闭包的一种更优雅的方式 - 更多的语法糖

def deco(fn):
    def new_fn(*args, **kwargs):
        print ("entering function", fn.__name__)
        ret = fn(*args, **kwargs)
        print ("exiting function", fn.__name__)
    return new_fn

@deco
def foo(x):
    print("x : ", x)

foo(4)
```

```
entering function foo
x :  4
exiting function foo
```

```python
# 另一个例子

def add_h1(fn):
    def nf(pram):
        return "<h1> " + fn(pram) + " </h1>"
    return nf

@add_h1
def greet(name):
    return "Hello {0}!".format(name)

print greet("Nutanix")
```

```
<h1> Hello Nutanix! </h1>
```

```python
# 带参数的装饰器

def add_h(num):
    def deco(fn):
        # 这是针对特定 'h' 的装饰器
        def nf(pram):
            return "<h%s> "%num + fn(pram) + " </h%s>"%num
        return nf
    return deco

@add_h(3)
def greet(name):
    return "Hello {0}!".format(name)
print (greet("Nutanix"))
```

```
<h3> Hello Nutanix! </h3>
```

```python
# 我们也可以有多个装饰器
@add_h(2)
@add_h(4)
def greet2(name):
    return "Hello {0}!".format(name)

print (greet2("Nutanix"))
```

```
<h2> <h4> Hello Nutanix! </h4> </h2>
```

## 6.6 面向对象编程进阶

让我们再看看 Python 中的类和面向对象。我们将从多重继承（或混入）开始。

### 6.6.1 混入

让我们从这个继承模型开始：

```
    A
   / \
  B   C
   \ /
    D
```

```python
class A(object):
    def __init__(self):
        print ("A.init")
    def foo(self):
        print ("A.foo")

class B(A):
    def __init__(self):
        print ("B.init")
    def foo(self):
        print ("B.foo")

class C(A):
    def __init__(self):
        print ("C.init")
    def foo(self):
        print ("C.foo")

class D(B, C):
    def __init__(self):
        print ("D.init")
    #def foo(self):
    #    print "D.foo"

class E(C, B):
    def __init__(self):
        print ("E.init")

d = D()
d.foo()

e = E()
e.foo()

# 我们看到函数查找的顺序是子类定义中父类的声明顺序。
```

```
D.init
B.foo
E.init
C.foo
```

如果混入稍微复杂一点呢？（注意，无论事情变得多复杂——它不应该——Python 永远不会让你创建循环依赖！）

```
        A
       / \
      B   C
      | / |
      D/  |
      |   |
      \   |
        E
```

```python
class A(object):
    def __init__(self):
        print ("A.init")
    def foo(self):
        print ("A.foo")

class B(A):
    def __init__(self):
        print ("B.init")
    def foo(self):
        print ("B.foo")
```

class C(A):
    def __init__(self):
        print("C.init")
    def foo(self):
        print("C.foo")

class D(C):
    def __init__(self):
        print("D.init")
    def foo(self):
        print("D.foo")

class E(D, C): # 你不能写成 (C, D) - 会引发 TypeError: Cannot
# create a consistent MRO
    def __init__(self):
        print("E.init")

e = E()
e.foo()
E.__mro__

# 那么什么是 mro - （在直播环节解释）

```
E.init
D.foo
```

```
(__main__.E, __main__.D, __main__.C, __main__.A, object)
```

注意，MRO 也是 `super()` 以特定方式被调用的原因。你需要类和对象两者来遍历 MRO 中的下一个父类。

## 6.6.2 属性访问钩子

接下来，让我们看看两个处理对象变量访问的魔术方法：`__getattr__` 和 `__setattr__`。`__getattr__` 方法返回对象的指定属性的值。如果未找到，则返回提供给该函数的默认值。当尝试进行属性赋值时，会调用 `__setattr__`。
这使我们能够方便地钩入属性的设置和赋值过程。

```python
class A(object):
    def __init__(self, x):
        self.x = x
    def __getattr__(self, val):
        print("getattr val :", val, type(val))
        return val

a = A(3)
print("X :", a.x) # 对于 x，getattr 不会被调用
ret = a.y
print("Y :", ret)
```

```
X : 3
getattr val : y <type 'str'>
Y : y
```

以下是一些用例。`__getattr__` 可以帮助我们重构和清理代码。这在很多地方都很方便，避免了将代码包裹在 try/except 块中。考虑以下情况：

```python
class settings:
    pass
try:
    foo = settings.FOO
except AttributeError:
    foo = None
```

这段代码可以被替换为
`foo = getattr(settings, 'FOO', None)`

```python
class A(object):
    def __init__(self, x):
        self.x = x
    def __getattr__(self, val):
        print("getattr")
        return val
    def __setattr__(self, name, val):
        print("setattr")
        if name == 'x':
            self.__dict__[name] = val

a = A(3)
print(a.x)
print(a.y)

# 对于两者，setattr 都会被调用
a.y = 5
a.x = 5
```

```
setattr
3
getattr
y
setattr
setattr
```

## 6.6.3 可调用对象

你可以通过重写魔术方法 `__call__` 来使一个对象可调用（一个函子）。你可以像调用函数一样调用该对象，而 `__call__` 方法将被调用。当你想要拥有更复杂的功能（比如状态）加上数据，但又想保持函数的语法糖/简洁性时，这很有用。

```python
class MulBy(object):
    def __init__(self, x):
        self.x = x
    def __call__(self, n):
        print("here!")
        return self.x * n

m = MulBy(5)
print(m(3))
```

```
here!
15
```

## 6.6.4 `__new__` 与 `__init__`

到目前为止，我们从未费心去了解 Python 对象是如何/何时被创建的。`__init__` 函数只处理对象的初始化，而实际的创建发生在 `__new__` 中，它可以被重写。
来自 Python 邮件列表的一段话：

> 当你需要控制一个新实例的创建时，使用 `__new__`。
> 当你需要控制一个新实例的初始化时，使用 `__init__`。

`__new__` 是实例创建的第一步。它首先被调用，负责返回你的类的一个新实例。相比之下，`__init__` 不返回任何东西；它只负责在实例被创建后对其进行初始化。

```python
class X(object):
    def __new__(cls, *args, **kwargs):
        print("new")
        print(args, kwargs)
        return object.__new__(cls)

    def __init__(self, *args, **kwargs):
        print("init")
        print(args, kwargs)

x = X(1,2,3,a=4)
```

```
new
(1, 2, 3) {'a': 4}
init
(1, 2, 3) {'a': 4}
```

这种方法对于工厂设计模式很有用。

```python
class WindowsVM(object):
    def __init__(self, state="off"):
        print("New windows vm. state : %s" %state)
    def operation(self):
        print("windows ops")

class LinuxVM(object):
    def __init__(self, state="off"):
        print("New linux vm. state : %s" %state)
    def operation(self):
        print("linux ops")

class VM(object):
    MAP = {"Linux" : LinuxVM, "Windows": WindowsVM}

    def __new__(self, vm_type, state="off"):
        # return object.__new__(VM.MAP[vm_type]) #--不会调用其他类的 init
        vm = object.__new__(VM.MAP[vm_type])
        vm.__init__(state)
        return vm

vm1 = VM("Linux")
print(type(vm1))
vm1.operation()
print()
```

```python
vm2 = VM("Windows", state="on")
print(type(vm2))
vm2.operation()
```

```
New linux vm. state : off
<class '__main__.LinuxVM'>
linux ops

New windows vm. state : on
<class '__main__.WindowsVM'>
windows ops
```

## 6.7 属性

属性是为实例变量访问添加行为的方式，即在访问变量时触发一个函数。这最常用于 getter 和 setter。

```python
# 简单示例
class C(object):
    def __init__(self):
        self._x = None

    def getx(self):
        print("getx")
        return self._x

    def setx(self, value):
        print("setx")
        self._x = value

    def delx(self):
        print("delx")
        del self._x

    x = property(getx, setx, delx, "I'm the 'x' property.")

c = C()
c.x = 5 # 所以当我们使用 C 对象的 'x' 变量时，getter 和 setter 被调用了！
print(c.x)
del c.x

#print(C.x) 错误
```

```
setx
getx
5
delx
```

```python
# 同样的属性也可以用装饰器的形式使用！
class M(object):
    def __init__(self):
        self._x = None

    @property
    def x(self):
        print("getx")
        return self._x

    @x.setter
    def x(self, value):
        print("setx")
        self._x = value

    @x.deleter
    def x(self):
        print("delx")
        del self._x

m = C()
m.x = 5
print(m.x)
del m.x
```

```
setx
getx
5
delx
```

那么这个魔法是如何发生的？属性是如何工作的？碰巧属性是数据描述符。描述符是具有 `__get__`、`__set__`、`__del__` 方法的对象。当作为成员变量被访问时，相应的函数会被调用。`property` 是一个实现了这个描述符接口的类，仅此而已。

```python
# 这是 property 的纯 Python 实现

class Property(object):
    "Emulate PyProperty_Type() in Objects/descrobject.c"

    def __init__(self, fget=None, fset=None, fdel=None, doc=None):
        self.fget = fget
        self.fset = fset
        self.fdel = fdel
        if doc is None and fget is not None:
            doc = fget.__doc__
        self.__doc__ = doc

    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        if self.fget is None:
            raise AttributeError("unreadable attribute")
        return self.fget(obj)

    def __set__(self, obj, value):
        if self.fset is None:
            raise AttributeError("can't set attribute")
        self.fset(obj, value)

    def __delete__(self, obj):
        if self.fdel is None:
            raise AttributeError("can't delete attribute")
        self.fdel(obj)

    def getter(self, fget):
        return type(self)(fget, self.fset, self.fdel, self.__doc__)

    def setter(self, fset):
        return type(self)(self.fget, fset, self.fdel, self.__doc__)

    def deleter(self, fdel):
        return type(self)(self.fget, self.fset, fdel, self.__doc__)

# 在直播环节，解释这如何映射到
# 之前装饰器版本的 property。
```

## 6.8 元类

元类是创建新类的类（或者更确切地说，是一个其实例本身就是类的类）。当你想要动态创建自己的类型时，它们很有用。例如，当你必须基于描述文件（XML）创建类时——就像在某些基于 WSDL 构建的库（如 PyVmomi）中，或者在你想要动态混合两种或多种类型的类以创建一个新类的情况下（例如，一个 VM 类型、一个 OS 类型和一个接口类型——用于自动化团队开发的 NuTest 框架中）。

另一个原因是在用户定义的类中强制执行某些检查/设置限制。就像抽象基类（ABCMeta）的情况一样。创建用户定义类的元类可以运行一些预检查（例如是否定义了某些函数等），并在需要时进行一些预处理（添加新方法等）。

```python
class MyMet(type):
    """Here we see that MyMet doesn't inherit 'object' but rather 'type' class - the builtin metaclass"""
    def __new__(cls, name, bases, attrs):
        """
        Args:
            name (str) : name of the new class being created
            bases (tuple) : tuple of the classes which are the parents of cls
            attrs (dict) : the attributes that belong to the class
        """
        print ("In new")
        print (name)
        print (bases)
        print (attrs)
        return super(MyMet, cls).__new__(cls, name, bases, attrs)

    def __init__(self, *args, **kwargs):
        print ("In init")
        print (self)
        print (args)
        print (kwargs)

class Me(object):
    __metaclass__ = MyMet

    def foo(self):
        print ("I'm foo")

m = Me()
m.foo()
```

```
I'm foo
```

在这种情况下，我们看到“m”作为“Me”的一个实例，其行为符合预期。这里我们使用元类只是为了打印出流程，但我们能做的远不止这些。另外，如果你注意到，我们会发现`__init__`的参数与`__new__`的参数相同，这也符合预期。

```python
class MyMet(type):
    """Here we see that MyMet doesn't inherit 'object' but rather 'type' class - the builtin metaclass"""
    def __new__(cls, name, bases, attrs):
        """
        Args:
            name (str) : name of the new class being created
            bases (tuple) : tuple of the classes which are the parents of cls
            attrs (dict) : the attributes that belong to the class
        """
        print ("In new")
        print (name)
        print (bases)
        print (attrs)
        def foo(self):
            print ("I'm foo")
        attrs['foo'] = foo
        return super(MyMet, cls).__new__(cls, name, bases, attrs)

    def __init__(self, name, bases, attrs):
        print ("In init")
        print (self) # actually the object being created
        print (name)
        print (bases)
        print (attrs)
        def bar(self):
            print ("I'm bar")
        setattr(self, "bar", bar)

    def test(self):
        print ("in test")

    #def __call__(self):
    #    print "self :", self
    # Note : If I override call here, then I have to explicitly call self.__new__
    #         otherwise it is completely skipped. Normally a class calls type's __call__
    #         which re-routes it to __new__ of the class
```

```python
class Me(object):
    __metaclass__ = MyMet

    def foo(self):
        pass

    def bar(self):
        pass
```

```python
print ("\n-----------------------------------\n")

m = Me()
print (type(Me)) # not of type 'type' anymore!
m.foo()
m.bar()
print (type(m))
```

```
-----------------------------------

<class 'type'>
<class '__main__.Me'>
```

注意，`__metaclass__`的作用是告诉解释器解析相关的类，获取名称、属性字典和基类，并使用一个“type”类型（在本例中是MyMet类）来创建它。在其最原始的形式中，这就是类被创建的方式，使用内置的“type”类。我们在NuTest中经常使用这种方法来动态混合类。

```python
class A(object):
    def __init__(self):
        print ("init A")
    def foo(self):
        print ("foo A")
    def bar(self):
        print ("bar A")

class B(object):
    def __init__(self):
        print ("init B")
    def doo(self):
        print ("doo B")
    def bar(self):
        print ("bar B")

def test(self):
    print ("Self : ", self)

Cls = type("C", (A,B), {"test": test})

c = Cls()
print (Cls)
print (Cls.__name__, type(Cls))
print (c)
```

## 6.8 元类

```
init A
<class '__main__.C'>
C <class 'type'>
<__main__.C object at 0x000002C3C0855448>
```

```python
c.foo()
c.bar()
c.doo()
c.test()
```

```
foo A
bar A
doo B
Self : <__main__.C object at 0x000002C3C0855448>
```

## 第7章
Python数据分析

**摘要** 本章将介绍算法开发中的伦理问题以及用于数据分析的常用工具。伦理是开发人工智能算法时的一个重要考量因素。计算机的输出源自作为输入提供的数据以及人工智能开发者开发的算法，这些开发者必须对其分析负责。本章涵盖了Numpy、Pandas和Matplotlib等工具，以辅助数据分析过程。Numpy是一套强大的工具集，用于高效处理完整的数据列表。Pandas是一个旨在使处理“关系型”或“标记”数据变得简单直观的软件包。最后，Matplotlib是一个强大的Python绘图库，用于数据可视化。

**学习成果：**

-   识别伦理推理中的概念，这些概念可能影响我们对数据的分析和结果。
-   学习并应用来自Numpy、Pandas和Matplotlib核心数据分析库的一套基本方法。

数据已成为我们这个时代最重要的语言，它为从自动化机器的智能到医疗诊断中的预测分析等一切事物提供信息。此类系统所需原始资源（数据、软件、分布式计算和传感器）成本的急剧下降和易于获取，正在推动数据驱动决策的采用和增长。

随着收集个人和系统数据变得越来越容易，各种从未接受过此类需求培训的专业人士，正努力应对分析和数据管理技能的不足，以及拥有和使用此类数据和工具所带来的伦理风险。

在我们继续进行技术培训之前，请考虑以下关于我们所使用数据的伦理问题。

## 7.1 伦理

计算机无法做出决策。它们的输出是所提供的输入数据以及应用于分析该输入的算法的绝对函数。计算机在决策中的辅助作用并不能取代人类的责任和问责。

应该期望数据和算法都能经得起审查，以证明其输出所做出的任何和所有决策是合理的。“计算机说不行”并非一个无可置疑的陈述。

我们作为数据科学家的行动，旨在说服人们根据我们分析的强度以及数据所提供的信息，以不同于他们当前的方式行动或思考。

我们审视和解释为何我们认为在人类行为的是非问题上正确或错误被认为是正确或错误的过程，属于伦理学的研究范畴。

案例研究：*Polygal*是一种由甜菜和苹果果胶制成的凝胶。给重伤病人服用，据称可以减少出血。为了验证这一假设，[西格蒙德·拉舍尔](https://en.wikipedia.org/wiki/Sigmund_Rascher)给人体受试者服用了一片药片，然后这些人被枪击或——在没有麻醉的情况下——被截肢。

在第二次世界大战期间，并在纳粹高级军官的指导下，对战俘和被纳粹政权视为非人的平民进行了极其暴力的医学实验。战后，二十名医生在1946年至1949年于纽伦堡举行的[医生审判](https://en.wikipedia.org/wiki/Doctors%27_Trial)中因战争罪和反人类罪受到审判。

1947年，库尔特·布洛姆——帝国卫生部副部长，一位高级纳粹科学家——在美国的干预下被宣判战争罪无罪。两个月内，他正在接受美国军方的询问，军方希望了解他所知道的关于生物战的一切。

你认为美国给予布洛姆免于起诉的豁免权以换取他所知道的信息，是“正确”还是“错误”的？

纳粹进行了许多引发伦理困境的实验，包括：将囚犯浸入冰水中以观察结果并测试低温复苏技术；高空压力和减压实验；用于治疗坏疽和其他细菌感染的磺胺类药物测试。

你认为在你的研究和分析中使用这些数据是“正确”还是“错误”的？

虽然我们所做的一切其他事情都可以描述人类行为的*实然*，但伦理提供了一个理论框架来描述世界的*应然*或*不应然*。它让我们能够全面描述一个理想的结果，并考虑我们所知道和不知道的所有可能阻碍或混淆我们期望结果的因素。

案例研究：一名尼日利亚男子前往美国参加会议。在一次会议结束后，他去洗手间洗手。电子自动皂液器在传感器下无法识别他的手。一名白人美国人看到了他的困惑，将手放在设备下方。皂液被分配。尼日利亚男子再次尝试。它仍然无法识别他。

像这样的事情怎么会发生？这是一个伦理问题吗？

当我们考量伦理结果时，会用*好*或*坏*来描述对人或事物的判断，并用*对*或*错*来指代特定行为的结果。但要明白，尽管对错有时可能显而易见，我们却常常陷入伦理困境。

我们如何判断一个行为是对是错，归根结底在于行为的意图与行为后果之间的张力。是只有意图重要吗？还是我们只应考虑结果？又或者，你希望在多大程度上评判这一链条：*正确*的动机，引向*正确*的意图，执行*正确*的行为，最终只产生*良好*的后果。我们该如何评估这一点，考虑到当时可能无法知晓的信息，即便这些信息在决策后会变得可用？

我们还需要考量好结果与坏结果中相互竞争的利益。对决策者个人而言的好结果，对众多他人来说可能是个坏决定。反之，一个利他主义者可能仅为他人利益行事，甚至不惜损害自身。

伦理问题并不总是需要诉诸事实来为特定决定辩护，但它们确实具有一些特征：

- *公开性*：我们达成伦理选择的过程对所有参与者都是已知的。
- *非正式性*：该过程无法像法律体系那样总是被编纂成法典。
- *理性*：尽管非正式，但所使用的逻辑必须是可理解且可辩护的。
- *公正性*：任何决定都不应偏袒任何群体或个人。

伦理并非强加一套必须遵守的具体规则，而是提供一个框架，让我们可以考量我们着手实现的目标是否符合我们的价值观，以及我们做出决定的过程是否能被他人验证和审视。

无论我们的自动化机器变得多么精密，除非我们的意图是构建一个“由机器、为机器”的社会，否则永远需要人来决定必须考虑哪些伦理因素。

分析所能达成的效果是有限的，而进行分析的个人有责任确保任何假设、疑虑和要求都与其结果一起被记录下来。至关重要的是，每个人也有个人责任去提出关于分析所用源数据的任何疑虑，包括个人数据是否被合法使用，源数据是否完全可信，以及用于处理这些数据并产生结果的算法。

## 7.2 数据分析

这将是对Python中数据分析所用一些工具的简要介绍。它不会深入探讨执行分析的方法，这些内容留待自学或本系列的其他模块。

### 7.2.1 Numpy 数组

数据分析通常涉及对大量数据列表执行操作。Numpy 是一套强大的工具，允许你快速轻松地处理完整的数据列表。我们将这些列表称为数组，并且——如果你熟悉数学中的术语——你可以将它们视为矩阵方法。

按照惯例，我们这样导入 Numpy：`import numpy as np`。

在这些练习中，我们还需要生成大量随机浮点数列表，手动编写很繁琐。让我们使用 random 模块让 Python 来为我们做这件事。

```python
import numpy as np
import random

def generate_float_list(lwr, upr, num):
    """
    返回一个包含 num 个随机小数浮点数的列表，范围在 lwr 和 upr 之间。

    Range(lwr, upr) 创建一个包含 lwr 和 upr 之间每个整数的列表。
    random.sample 从范围列表中随机选取 num 个整数。
    """
    int_list = random.sample(range(lwr, upr), num)
    return [x/100 for x in int_list]

# 创建两个列表
height = generate_float_list(100, 220, 10)
weight = generate_float_list(5000, 20000, 10)

# 将它们转换为 Numpy 数组
np_height = np.array(height)
np_weight = np.array(weight)

print(np_height)
print(np_weight)
```

```
[1.54 1.75 1.43 2.03 1.51 1.59 1.19 1.72 1.13 2.09]
[ 70.08 166.31 170.51 174.34  89.29  69.13 137.76  96.66 123.97  95.73]
```

Jupyter Notebook 内置了一个有用的计时函数。在任何代码行前加上 `%time`，你就能得到代码运行时间的输出。

在处理数据密集型操作时，这很重要，因为你想通过优化代码来榨取每一滴效率。

我们现在可以直接对这些 Numpy 数组中的所有值执行操作。以下是两种简单的使用方法。

- 逐元素计算：你可以像处理单个浮点数或整数一样处理 Numpy 数组。注意，它们必须具有相同的形状（即元素数量），或者你可以用单个浮点数或整数对数组中的每个项目执行按位操作。
- 过滤：你可以通过执行布尔操作快速过滤 Numpy 数组，例如 `np_array[np_array > num]`，或者，为了获得纯布尔响应，使用 `np_array > num`。

```python
# 根据数组中的身高和体重计算身体质量指数
# 计时...不会花很长时间
%time bmi = np_weight / np_height ** 2

print(bmi)

# 任何 BMI > 35 被认为是严重肥胖。让我们看看样本中谁有风险。

# 获取布尔响应
print(bmi > 35)

# 或者只打印高于 35 的 BMI 值
print(bmi[bmi > 35])
```

```
Wall time: 0 ns
[29.54967111 54.30530612 83.38305052 42.30629231 39.16056313
 27.34464618
 97.28126545 32.67306652 97.08669434 21.91570706]
[False  True  True  True  True False  True False  True False]
[54.30530612 83.38305052 42.30629231 39.16056313 97.28126545
 97.08669434]
```

### 7.2.2 Pandas

我们在[内置模块](03 - Python intermediate.ipynb#Built-in-modules)中曾简要尝试过 Pandas。

当时对 Pandas 的描述是：
**pandas** 是一个 Python 包，提供快速、灵活且富有表现力的数据结构，旨在使处理“关系型”或“标签化”数据变得简单直观。它旨在成为在 Python 中进行实际、**现实世界**数据分析的基础高级构建块。此外，它还有一个更宏大的目标，即成为**任何语言中最强大、最灵活的开源数据分析/操作工具**。

Pandas 由 [Wes McKinney](https://github.com/wesm) 开发，拥有一个出色且活跃的开发社区。Wes 偏好将 Pandas 写成小写（我会交替使用）。

Pandas 底层是 Numpy，因此它们关系密切且紧密集成。Pandas 允许你将数据作为 `Series`（类似于 Numpy，但增加了功能）或以表格形式（包含值行和命名列，类似于你可能想到的 Excel 电子表格）进行操作。

这种表格形式被称为 `DataFrame`。Pandas 与 Jupyter Notebook 配合良好，你可以输出格式精美的数据框（只需确保代码块的最后一行是数据框的名称）。

惯例是将 pandas 导入为 pd：`import pandas as pd`。

以下教程直接取自 [Pandas 文档](https://pandas.pydata.org/pandas-docs/stable/user_guide/10min.html)的“10分钟入门 Pandas”部分。注意，这不是完整的教程，你可以在那里继续学习。

#### Pandas 中的对象创建

以下代码将介绍 Pandas 中的对象创建。

通过传递一个值列表并让 pandas 创建默认整数索引来创建一个 `Series`。

```python
import pandas as pd
import numpy as np

s = pd.Series([1,3,5,np.nan,6,8])
s
```

```
0    1.0
1    3.0
2    5.0
3    NaN
4    6.0
5    8.0
dtype: float64
```

注意，`np.nan` 是 Numpy 表示“非数字”值的默认方式。例如，除以零会返回 `np.nan`。这意味着你可以相对安全地执行复杂操作，然后再处理问题。

通过传递一个 Numpy 数组、一个日期时间索引和标签列来创建一个 DataFrame。

```python
# 创建一个从 ISO 格式日期 (YYYYMMDD) 开始的日期范围
dates = pd.date_range('20130101', periods=6)
dates
```

## 7.2 数据分析

```python
DatetimeIndex(['2013-01-01', '2013-01-02', '2013-01-03', '2013-01-04',
               '2013-01-05', '2013-01-06'],
              dtype='datetime64[ns]', freq='D')
```

```python
# 使用我们上面创建的日期范围作为索引来创建一个数据框
df = pd.DataFrame(np.random.randn(6,4), index=dates, columns=list('ABCD'))
df
```

| | A | B | C | D |
|---|---|---|---|---|
| 2013-01-01 | 1.175032 | -2.245533 | 1.196393 | -1.896230 |
| 2013-01-02 | 0.211655 | -0.931049 | 0.339325 | -0.991995 |
| 2013-01-03 | 1.541121 | 0.709584 | 1.321304 | 0.715576 |
| 2013-01-04 | -0.180625 | -1.332144 | -0.503592 | -0.458643 |
| 2013-01-05 | 1.024923 | -1.356436 | -2.661236 | 0.765617 |
| 2013-01-06 | -0.209474 | -0.739143 | 0.076423 | 2.346696 |

我们也可以将文本和数值数据与自动生成的索引混合使用。

```python
dict = {"country": ["Brazil", "Russia", "India", "China", "South Africa"],
        "capital": ["Brasilia", "Moscow", "New Delhi", "Beijing", "Pretoria"],
        "area": [8.516, 17.10, 3.286, 9.597, 1.221],
        "population": [200.4, 143.5, 1252, 1357, 52.98] }

brics = pd.DataFrame(dict)
brics
```

| | country | capital | area | population |
|---|---|---|---|---|
| 0 | Brazil | Brasilia | 8.516 | 200.40 |
| 1 | Russia | Moscow | 17.100 | 143.50 |
| 2 | India | New Delhi | 3.286 | 1252.00 |
| 3 | China | Beijing | 9.597 | 1357.00 |
| 4 | South Africa | Pretoria | 1.221 | 52.98 |

表格左侧的数字称为索引。这允许你引用特定的行。然而，Pandas 允许你设置自己的索引，就像我们设置日期范围索引那样。你可以将现有列之一设置为索引（只要它由唯一值组成），或者你可以设置一个新的自定义索引。

```python
# 将 ISO 两个字母的国家代码设置为索引
brics.index = ["BR", "RU", "IN", "CH", "SA"]

brics
```

| | country | capital | area | population |
|---|---|---|---|---|
| BR | Brazil | Brasilia | 8.516 | 200.40 |
| RU | Russia | Moscow | 17.100 | 143.50 |
| IN | India | New Delhi | 3.286 | 1252.00 |
| CH | China | Beijing | 9.597 | 1357.00 |
| SA | South Africa | Pretoria | 1.221 | 52.98 |

Pandas 可以处理非常大的数据集，包括数百万行。展示这些数据会占用空间，而且如果你只想看看数据长什么样（因为大多数时候，你可以符号化地处理它），那可能会很痛苦。幸运的是，Pandas 提供了多种查看和审查数据的方法。

- 使用 `df.head()` 或 `df.tail(num)` 查看数据框的顶部和底部行，其中 `num` 是一个整数行数。
- 分别使用 `df.index`、`df.columns` 和 `df.values` 查看索引、列和底层的 Numpy 数据。
- 使用 `df.describe()` 获取数据的快速统计摘要。
- 使用 `df.T` 转置数据。
- 使用 `df.sort_index(axis=1, ascending=False)` 按轴排序，其中 `axis=1` 指列，`axis=0` 指行。
- 使用 `df.sort_values(by=column)` 按值排序。

```python
# Head
df.head()
```

| | A | B | C | D |
|---|---|---|---|---|
| 2013-01-01 | 1.175032 | -2.245533 | 1.196393 | -1.896230 |
| 2013-01-02 | 0.211655 | -0.931049 | 0.339325 | -0.991995 |
| 2013-01-03 | 1.541121 | 0.709584 | 1.321304 | 0.715576 |
| 2013-01-04 | -0.180625 | -1.332144 | -0.503592 | -0.458643 |
| 2013-01-05 | 1.024923 | -1.356436 | -2.661236 | 0.765617 |

```python
# Tail
df.tail(3)
```

| | A | B | C | D |
|---|---|---|---|---|
| 2013-01-04 | -0.180625 | -1.332144 | -0.503592 | -0.458643 |
| 2013-01-05 | 1.024923 | -1.356436 | -2.661236 | 0.765617 |
| 2013-01-06 | -0.209474 | -0.739143 | 0.076423 | 2.346696 |

```python
# Index
df.index
```

```python
DatetimeIndex(['2013-01-01', '2013-01-02', '2013-01-03', '2013-01-04',
               '2013-01-05', '2013-01-06'],
              dtype='datetime64[ns]', freq='D')
```

```python
# Values
df.values
```

```python
array([[ 1.17503197, -2.2455333 ,  1.19639255, -1.89623003],
       [ 0.21165485, -0.93104948,  0.33932534, -0.99199535],
       [ 1.54112107,  0.70958415,  1.32130367,  0.71557556],
       [-0.18062483, -1.33214427, -0.50359153, -0.45864285],
       [ 1.02492346, -1.35643648, -2.66123573,  0.76561735],
       [-0.20947413, -0.73914306,  0.07642315,  2.34669621]])
```

```python
# Statistical summary
df.describe()
```

| | A | B | C | D |
|---|---|---|---|---|
| count | 6.000000 | 6.000000 | 6.000000 | 6.000000 |
| mean | 0.593772 | -0.982454 | -0.038564 | 0.080170 |
| std | 0.749951 | 0.977993 | 1.457741 | 1.507099 |
| min | -0.209474 | -2.245533 | -2.661236 | -1.896230 |
| 25% | -0.082555 | -1.350363 | -0.358588 | -0.858657 |
| 50% | 0.618289 | -1.131597 | 0.207874 | 0.128466 |
| 75% | 1.137505 | -0.787120 | 0.982126 | 0.753107 |
| max | 1.541121 | 0.709584 | 1.321304 | 2.346696 |

```python
# Transpose
df.T
```

| | 2013-01-01 | 2013-01-02 | 2013-01-03 | 2013-01-04 | 2013-01-05 | 2013-01-06 |
|---|---|---|---|---|---|---|
| A | 1.175032 | 0.211655 | 1.541121 | -0.180625 | 1.024923 | -0.209474 |
| B | -2.245533 | -0.931049 | 0.709584 | -1.332144 | -1.356436 | -0.739143 |
| C | 1.196393 | 0.339325 | 1.321304 | -0.503592 | -2.661236 | 0.076423 |
| D | -1.896230 | -0.991995 | 0.715576 | -0.458643 | 0.765617 | 2.346696 |

```python
# Sort by an axis
df.sort_index(axis=1, ascending=False)
```

| | D | C | B | A |
|---|---|---|---|---|
| 2013-01-01 | -1.896230 | 1.196393 | -2.245533 | 1.175032 |
| 2013-01-02 | -0.991995 | 0.339325 | -0.931049 | 0.211655 |
| 2013-01-03 | 0.715576 | 1.321304 | 0.709584 | 1.541121 |
| 2013-01-04 | -0.458643 | -0.503592 | -1.332144 | -0.180625 |
| 2013-01-05 | 0.765617 | -2.661236 | -1.356436 | 1.024923 |
| 2013-01-06 | 2.346696 | 0.076423 | -0.739143 | -0.209474 |

```python
# Sort by values
df.sort_values(by="B")
```

| | A | B | C | D |
|---|---|---|---|---|
| 2013-01-01 | 1.175032 | -2.245533 | 1.196393 | -1.896230 |
| 2013-01-05 | 1.024923 | -1.356436 | -2.661236 | 0.765617 |
| 2013-01-04 | -0.180625 | -1.332144 | -0.503592 | -0.458643 |
| 2013-01-02 | 0.211655 | -0.931049 | 0.339325 | -0.991995 |
| 2013-01-06 | -0.209474 | -0.739143 | 0.076423 | 2.346696 |
| 2013-01-03 | 1.541121 | 0.709584 | 1.321304 | 0.715576 |

## 数据选择

数据分析的第一步通常是简单地过滤数据并获取你最感兴趣的切片。Pandas 有多种方法可以快速获取你想要的内容。

- 通过像字典一样访问数据框来选择单列，使用 `df[column]`，或者如果列名是单个单词，使用 `df.column`。这将返回一个序列。
- 像 Python 列表一样选择切片，使用 `df[]`，例如 `df[:3]`，或者通过切片索引，`df["20130102":"20130104"]`。
- 使用 `.loc` 按特定标签选择，例如：
  - 基于标签获取横截面，例如使用 `df.loc[index[0]]`。
  - 通过标签获取多轴数据，使用 `df.loc[:, ["A", "B"]]`，其中第一个 `:` 表示行的切片，第二个列表 `["A", "B"]` 表示列的列表。
- 就像使用 Numpy 一样，你可以获取基于布尔值的选择，例如使用 `df[df.A > num]`。

过滤和访问数据的方法还有很多，以及在数据框中设置数据的方法，但目前这些就足够了。

```python
# By column
df.A
```

```python
2013-01-01    1.175032
2013-01-02    0.211655
2013-01-03    1.541121
2013-01-04   -0.180625
2013-01-05    1.024923
2013-01-06   -0.209474
Freq: D, Name: A, dtype: float64
```

```python
# By slice
df["20130102":"20130104"]
```

| | A | B | C | D |
|---|---|---|---|---|
| 2013-01-02 | 0.211655 | -0.931049 | 0.339325 | -0.991995 |
| 2013-01-03 | 1.541121 | 0.709584 | 1.321304 | 0.715576 |
| 2013-01-04 | -0.180625 | -1.332144 | -0.503592 | -0.458643 |

```python
# Cross-section
df.loc[dates[0]]
```

```python
A    1.175032
B   -2.245533
C    1.196393
D   -1.896230
Name: 2013-01-01 00:00:00, dtype: float64
```

```python
# Multi-axis
df.loc[:, ["A", "B"]]
```

| | A | B |
|---|---|---|
| 2013-01-01 | 1.175032 | -2.245533 |
| 2013-01-02 | 0.211655 | -0.931049 |
| 2013-01-03 | 1.541121 | 0.709584 |
| 2013-01-04 | -0.180625 | -1.332144 |
| 2013-01-05 | 1.024923 | -1.356436 |
| 2013-01-06 | -0.209474 | -0.739143 |

```python
# Boolean indexing
df[df.A > 0]
```

| | A | B | C | D |
|---|---|---|---|---|
| 2013-01-01 | 1.175032 | -2.245533 | 1.196393 | -1.896230 |
| 2013-01-02 | 0.211655 | -0.931049 | 0.339325 | -0.991995 |
| 2013-01-03 | 1.541121 | 0.709584 | 1.321304 | 0.715576 |
| 2013-01-05 | 1.024923 | -1.356436 | -2.661236 | 0.765617 |

## 7.2.3 Matplotlib

在本节的最后，我们将认识 *Matplotlib*，一个相当普及且功能强大的 Python 绘图库。Jupyter Notebook 有一些“魔法”命令，我们可以使用 `%matplotlib inline` 这一行，它允许我们直接在笔记本中绘制图表。

Matplotlib、Numpy 和 Pandas 构成了数据分析中三个最重要且最常用的工具。

请注意，这只是对这些库功能的最简要介绍。

```python
import matplotlib.pyplot as plt
# This bit of magic code will allow your Matplotlib plots to
# be shown directly in your Jupyter Notebook.
%matplotlib inline

# Produce a random time series
ts = pd.Series(np.random.randn(1000), index=pd.date_range('1/1/2000', periods=1000))

# Get the cumulative sum of the random numbers generated to
# mimic a historic data series
ts = ts.cumsum()

# And magically plot
ts.plot()
```

<matplotlib.axes._subplots.AxesSubplot at 0x1f537de6860>

```python
# And do the same thing with a dataframe
df = pd.DataFrame(np.random.randn(1000, 4), index=ts.index,
                  columns=['A', 'B', 'C', 'D'])

df = df.cumsum()

# And plot, this time creating a figure and adding a plot and
# legend to it
plt.figure()
df.plot()
plt.legend(loc='best')
```

![](img/fe95169249cfa7d2485028a094921a0b_127_0.png)

```
<matplotlib.legend.Legend at 0x1f538166c50>
```

```
<Figure size 432x288 with 0 Axes>
```

## 7.3 示例代码

```python
print("hello")

a=1

print(a)

b="abc"

print(b)

print("Please input your name")
x = input()
print("Your name is : ", x)
```

```
hello
1
abc
Please input your name
Your name is :  tom
```

![](img/fe95169249cfa7d2485028a094921a0b_128_0.png)

```python
if a == 1:
    print("a is equal to 1")
else:
    print("a is not equal to 1")

for i in range (2,6):
    print(i)

# compute area
print("please input the radius : ")
x = float(input())
area = 3.142 * (x ** 2)
print("the area is ", area)

def cal_area(r):
    a = 3.142 * (r ** 2)
    return a

print("please input the radius : ")
radius = float(input())
area = cal_area(radius)
print("the area is ", area)
```

```
a is equal to 1
2
3
4
5
please input the radius : 
the area is  28.278
please input the radius : 
the area is  12.568
```

## 7.3 示例代码

```python
# Class
class Basic:
    x=3

y = Basic()
print(y.x)

class Computation:
    def area(self):
        return 3.142*self.radius**2
    def parameter(self):
        return 3.142*self.radius*2
    def __init__(self, radius):
        self.radius = radius

a = Computation(3)
print("Area is : ", a.area())

print("Parameter is : ", a.parameter())
```

```
3
Area is :  28.278
Parameter is :  18.852
```

```python
def adder(*num):
    sum = 0

    for n in num:
        sum = sum + n

    print("Sum:",sum)

adder(3,5)
adder(4,5,6,7)
adder(1,2,3,5,6)

def intro(**data):
    print("Data type of argument: ",type(data), "\n")

    for key, value in data.items():
        print("{} is {}".format(key,value))

intro(Firstname="Sita", Lastname="Sharma", Age=22, Phone=1234567890)
intro(Firstname="John", Lastname="Wood", Email="johnwood@nomail.com", Country="Wakanda", Age=25, Phone=9876543210)
```

```
Sum: 8
Sum: 22
Sum: 17
Data type of argument:  <class 'dict'>

Firstname is Sita
Lastname is Sharma
Age is 22
Phone is 1234567890
Data type of argument:  <class 'dict'>

Firstname is John
Lastname is Wood
Email is johnwood@nomail.com
Country is Wakanda
Age is 25
Phone is 9876543210
```

以上就是对 Python 及其在数据分析中应用的快速介绍。

# 第二部分
人工智能基础

# 第8章
人工智能简介

**摘要** 人类能够完成一些科学家仍在努力理解的任务，而这些任务很难编写算法。因此，人工智能程序的编写方式允许这些算法从数据中学习。这使得数据质量对算法的性能至关重要。数据探索和调查是人工智能开发人员必须做的，以识别合适的图表，呈现数据以可视化其核心特征，并讲述观察到的故事。

**学习成果：**

- 调查和操作数据以了解其元数据、形状和稳健性。
- 识别合适的图表并呈现数据以说明其核心特征。
- 使用 NumPy、Pandas 和 Matplotlib 聚合和呈现数据驱动的分析。

在 20 世纪 50 年代，人工智能被视为计算机科学中一个具有未来感的、理论性的部分。现在，由于计算能力的提高和对算法的广泛研究，人工智能已成为一个可行的现实。以至于我们日常使用的许多产品都内置了某种形式的人工智能。

人工智能是为机器编写的程序，以执行人类可以完成的任务。为人类可以完成的任务编写算法可能非常具有挑战性。人类思维可以做许多科学家无法理解，更不用说近似的事情。例如，我们如何为这些任务编写算法？

1. 一首歌在收音机里播放，大多数音乐听众可以快速识别其流派，也许是艺术家，也可能是歌曲。
2. 一位艺术评论家看到一幅他从未见过的画作，但他很可能能识别出时代、媒介，也可能是艺术家。
3. 婴儿在很小的时候就能认出她妈妈的脸。

简单的答案是你无法为这些任务编写算法。算法使用数学。完成这些任务的人无法从数学上解释他们是如何得出这些结论的。他们能够取得这些成果是因为他们随着时间的推移学会了做这些事情。人工智能旨在计算机上模拟人类学习。

事实上，在人工智能研究的早期阶段，研究人员从开发算法开始，试图近似人类的直觉。这段代码可以看作是一个巨大的 if/else 语句，用于产生答案。由于人类思维的复杂性，这被证明是一种效率极低的方法。规则非常死板，而且随着时间的推移和环境的变化，很可能会过时。

与其试图编程让机器像大脑一样工作，我们为什么不直接给它一堆数据，让它自己找出最佳算法呢？这就是机器学习算法发挥作用的地方。机器学习算法是几乎所有人工智能系统的引擎。

机器学习使智能系统变得更智能。这些算法旨在赋予人工智能自我教育的能力，并随着时间的推移从其不断接收的数据中学习，从而提高自身的准确性。这意味着人工智能总是在调整数据点之间的交互，随着数据质量的变化提供鲜活、动态的数据分析。

而且由于机器学习是一个迭代过程，数据质量，尤其是在早期，对性能至关重要。在包含异常或错误标记信息的数据集上训练的人工智能将导致误报和效率较低的机器学习。

因此，所使用的数据质量必须良好，才能创造出好的人工智能程序。人工智能工程师和数据科学家都必须非常精通数据处理。因此，所需的技能经常重叠。

人工智能工程师和数据科学家使用许多工具来理解和分析数据。我们将介绍这些工具，但其中一个基础就是简单地探索一个新数据集。

## 8.1 数据探索

通常，在数据课程中，你会得到一个干净整洁的数据集，然后在上面运行一些算法并得到一些答案。这对你没有帮助。除了你自己收集的数据，你不太可能知道从他人那里导入的数据集的形状和内容，无论他们的研究有多好。

特别是对于大型数据集，可能很难知道你可能要处理多少个唯一术语，以及它们之间如何相互关联。

打开你自己的 Jupyter Notebook 并跟随代码操作：

```python
# Comments to code are not executed and are flagged with this '#'
# symbol.
# First we'll import the pandas library.
# We use 'as' so that we can reference it as 'pd', which is
# shorter to type.
import pandas as pd
```

## 在Python中，我们可以通过简单地命名来声明变量，如下所示。'data_url'是变量名，而url是我们赋给它的文本引用。

```python
data_url = "https://docs.google.com/spreadsheets/d/1P0ob0sfz3xqG8u_dxT98YcVTMwzPSnya_qx6MbX-_Z8/pub?gid=0&single=true&output=csv"
```

我们使用这个简单的指令将数据导入为“数据框”。我怎么知道它是一个CSV文件？如果你看上面url的末尾，你会看到'output=csv'。Python中的变量可以是任何东西。这里我们的变量是Pandas数据框类型。

```python
data = pd.read_csv(data_url)
```

让我们看看它是什么样子的（我使用'[:10]'来限制打印的行数，Python是'0'索引的，意味着第一项从'0'开始）：

```python
data[:10]
```

| | 日期 | 省份 | 病例数 | 死亡数 | 病死率 (%) |
|---|---|---|---|---|---|
| 0 | 2018-02-18 | Amran | 103965 | 176 | 0.17 |
| 1 | 2018-02-18 | Al Mahwit | 62887 | 151 | 0.24 |
| 2 | 2018-02-18 | Al Dhale'e | 47136 | 81 | 0.17 |
| 3 | 2018-02-18 | Hajjah | 121287 | 422 | 0.35 |
| 4 | 2018-02-18 | Sana'a | 76250 | 123 | 0.16 |
| 5 | 2018-02-18 | Dhamar | 103214 | 161 | 0.16 |
| 6 | 2018-02-18 | Abyan | 28243 | 35 | 0.12 |
| 7 | 2018-02-18 | Al Hudaydah | 155908 | 282 | 0.18 |
| 8 | 2018-02-18 | Al Bayda | 30568 | 36 | 0.12 |
| 9 | 2018-02-18 | Amanat Al Asimah | 103184 | 71 | 0.07 |

| | 攻击率 (每1000人) | COD 省份英文名 | COD 省份阿拉伯文名 | COD 省份代码 |
|---|---|---|---|---|
| 0 | 89.582 | Amran | عمران | 29.0 |
| 1 | 86.122 | Al Mahwit | المحويت | 27.0 |
| 2 | 64.438 | Al Dhale'e | الضالع | 30.0 |
| 3 | 52.060 | Hajjah | حجة | 17.0 |
| 4 | 51.859 | Sana'a | صنعاء | 23.0 |
| 5 | 51.292 | Dhamar | ذمار | 20.0 |
| 6 | 49.477 | Abyan | أبين | 12.0 |
| 7 | 48.147 | Al Hudaydah | الحديدة | 18.0 |
| 8 | 40.253 | Al Bayda | البيضاء | 14.0 |
| 9 | 36.489 | Amanat Al Asimah | أمانة العاصمة | 13.0 |

这些是Pandas数据框的前十行。你可以将数据框想象成一个数据库表，允许你对整体数据进行批量操作、搜索和过滤。数据框顶部加粗的行包含描述每列数据的术语。并非所有这些术语都会熟悉，而且——即使熟悉——单位也可能不明显。这些*表头*是元数据的另一种形式。

关于整个数据集的数据称为*描述性元数据*。现在我们需要每个数据集内部数据的信息。这被称为**结构性元数据**，一种描述表格中数据结构和定义的语法。

有时你正在处理的数据没有更多信息，你需要用类似的数据进行实验来评估这些术语的含义，或者使用什么单位，或者填补缺失数据。有时有人可以询问。有时你会得到一个结构性元数据定义来使用。

这个研究数据集、探索和巨大挫折的过程，被称为*munging*或*data wrangling*。

在这种情况下，发布者已贴心地提供了另一个包含结构性元数据定义的表格。

```python
# 首先，我们设置元数据表的url
metadata_url = "https://docs.google.com/spreadsheets/d/1P0cb0sfz3xqG8u_dxT98YcVTMwzPSnya_qx6MbX-_Z8/pub?gid=771626114&single=true&output=csv"
# 从CSV导入它
metadata = pd.read_csv(metadata_url)
# 显示元数据：
metadata
```

| 列 | 描述 |
|---|---|
| 0 | 日期 | 数据报告的日期。 |
| 1 | 省份 | WHO流行病学报告中报告的省份名称... |
| 2 | 病例数 | 自...以来在该省记录的病例数。 |
| 3 | 死亡数 | 自...以来在该省记录的死亡数。 |
| 4 | 病死率 (%) | 自27...以来该省的病死率。 |
| 5 | 攻击率 (每1000人) | 自...以来该省每1,000人口的攻击率。 |
| 6 | COD 省份英文名 | 根据...的省份英文名称。 |
| 7 | COD 省份阿拉伯文名 | 根据...的省份阿拉伯文名称。 |
| 8 | COD 省份代码 | 根据...的省份PCODE名称。 |
| 9 | 公报类型 | 数据提取自的公报类型... |
| 10 | 公报URL | 数据提取自的公报URL... |

列宽太窄，无法阅读完整文本。有两种方法可以加宽它们。第一种是调整数据框的输出样式。第二种是从每个单元格中提取文本并遍历一个列表。第一种更容易（一行），但第二种是演示如何使用数据框的机会。

我们可以探索这些元数据术语中的每一个，但第2到5行似乎最相关。

```python
# 首先，单行解决方案
metadata[2:6].style.set_properties(subset=['Description'], **{
    'width': '400px', 'text-align': 'left'})
```

```
<pandas.io.formats.style.Styler at 0x1a22e3fbef0>
```

第二种方法需要两行代码，并需要一些新的编码技能。我们通过以下方式访问特定数据框列中的单个单元格：

```python
dataframe.column_name[row_number]
```

我们有四个术语，以这种方式输入每个感兴趣的术语会很繁琐，所以我们将使用一个循环。Python使用空白缩进来构建其代码。

```python
for variable in list:
    print(variable)
```

这将遍历你拥有的变量列表，将每个项目命名为`variable`。所有缩进的（使用制表符或四个空格缩进）内容将按顺序在循环中执行。在这种情况下，循环打印变量。我们还将使用另外两个代码术语：

- `'{}'.format(var1, var2)`—用于将变量添加到文本中；`{}`大括号将按变量提供的顺序替换
- `range`—一种创建数字列表的方法（例如，`range(2, 6)`创建一个像这样的整数列表`[2, 3, 4, 5]`）

```python
for i in range(2, 6):
    print('{} - {}'.format(i, metadata.Description[i]))
```

```
2 - 自2017年4月27日以来在该省记录的病例数。
3 - 自2017年4月27日以来在该省记录的死亡数。
4 - 自2017年4月27日以来该省的病死率。
5 - 自2017年4月27日以来该省每1,000人口的攻击率。
```

除非你在流行病学领域工作，否则“攻击率”可能仍然不熟悉。美国疾病控制与预防中心有一个[自学课程](https://www.cdc.gov/training/)，涵盖了流行病学原理，并包含这个定义：“在疫情背景下，术语攻击率通常用作风险的同义词。它是在特定时期内（例如疫情持续期间）患病的风险。”“攻击率（每1000人）”意味着特定人群中每1,000人的新感染率。

还有两件事需要弄清楚：也门有多少个省份，以及我们拥有哪个时间段的数据？

```python
# 从'Governorate'列获取唯一的省份：
# 注意我们访问列并调用'unique()'的方式
governorates = data.Governorate.unique()
print("Number of Governorates: {}".format(len(governorates)))
print(governorates)
```

```
Number of Governorates: 26
['Amran' 'Al Mahwit' "Al Dhale'e" 'Hajjah' "Sana'a" 'Dhamar'
 'Abyan'
 'Al Hudaydah' 'Al Bayda' 'Amanat Al Asimah' 'Raymah' 'Al Jawf'
 'Lahj'
 'Aden' 'Ibb' 'Taizz' 'Marib' "Sa'ada" 'Al Maharah' 'Shabwah'
 'Moklla'
 "Say'on" 'Al-Hudaydah' 'Al_Jawf' "Ma'areb" 'Al Mahrah']
```

```python
# 我们可以对日期做同样的事情，但我们还想知道
# 开始和结束日期
# 注意访问数据框列的另一种方式
date_list = data["Date"].unique()
print("Starting on {}, ending on {}; with {} periods.".
      format(min(date_list), max(date_list), len(date_list)))
```

```
Starting on 2017-05-22, ending on 2018-02-18; with 136 periods.
```

我们现在可以总结我们所学到的：数据涵盖了也门26个省份从2017年5月22日到2018年2月18日共131天的霍乱感染和死亡率每日更新。

这主要证实了HDX描述中的内容，但我们也有一些更新和额外数据需要考虑。

在我们进一步操作之前，检查呈现的数据是否符合我们预期的格式是有帮助的。那些整数和浮点数是按定义的方式定义的，还是被解释为文本（因为，例如，有人在数据中留下了逗号）？

```python
# 这将为我们提供数据的快速摘要，包括
# 值类型和具有有效数据的行数
data.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 2914 entries, 0 to 2913
Data columns (total 9 columns):
 #   Column              Non-Null Count  Dtype  
---  ------              --------------  -----  
 0   Date                2914 non-null   object 
 1   Governorate         2914 non-null   object 
 2   Cases               2914 non-null   object 
 3   Deaths              2914 non-null   int64  
 4   CFR (%)             2914 non-null   float64
 5   Attack Rate (per 1000) 2914 non-null   float64
```

我们立刻发现了一个问题。我们的“日期”列并非日期类型，“病例”列也不是整数。随着分析的深入，这会给我们带来麻烦。幸运的是，转换操作既快速又简单。

Pandas 会尝试识别每个值的对象类型并进行相应分配。如果无法识别，默认会将其转换为文本字符串。数字和日期的格式可能以多种令人困惑的方式呈现，其中整数最常见的混淆情况是包含了逗号。

通常——特别是如果我们打算下载这些数据的每次更新并定期使用该序列——我们可以在加载时指定转换。我们在开始时并不知道这些问题，因此现在直接修复。

这类转换——转换日期、整数和浮点数——是常见需求，在开始时掌握它们很有用。在后续模块中，我们将考虑更复杂的转换和缺失值填充。

```python
# 移除整列中的逗号并转换为整数
data["Cases"] = [int(x.replace(",","")) for x in data["Cases"]]
# 转换为日期类型则更简单
data["Date"] = pd.to_datetime(data["Date"])
# 再次检查概览信息
data.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 2914 entries, 0 to 2913
Data columns (total 9 columns):
 #   Column                  Non-Null Count  Dtype         
---   ------                  --------------   -----         
 0   Date                    2914 non-null   datetime64[ns]
 1   Governorate             2914 non-null   object        
 2   Cases                   2914 non-null   int64         
 3   Deaths                  2914 non-null   int64         
 4   CFR (%)                 2914 non-null   float64       
 5   Attack Rate (per 1000)  2914 non-null   float64       
 6   COD Gov English         2713 non-null   object        
 7   COD Gov Arabic          2713 non-null   object        
 8   COD Gov Pcode           2713 non-null   float64       
dtypes: datetime64[ns](1), float64(3), int64(2), object(3)
memory usage: 205.0+ KB
```

用于转换“病例”列的代码（等号右侧、方括号之间的部分）称为列表推导式。这种方式效率很高，执行时间很短。

目前只有2803行数据，代码运行时间不是主要问题，但一旦处理更大的数据集，这将成为关键因素，我们将在后续模块中解决。

我们的数据是时间序列，分析将聚焦于理解正在发生的事情及其发生地。我们继续探索数据的形态，并评估如何最好地呈现数据所承载的人道故事。

我们知道霍乱疫情正在恶化，因为自时间序列开始以来，有更多省被纳入统计。为了大致了解疾病和人道主义响应的进展，我们将表格限制在感兴趣的列，并创建序列起始和结束时的两个切片。

```python
# 首先，我们将原始数据限制为将要使用的列，
# 并按发病率排序表格：
data_slice = data[["Date", "Governorate", "Cases", "Deaths",
                   "CFR (%)", "Attack Rate (per 1000)"]].sort_values("Attack Rate (per 1000)",
                                                                  ascending=False)
# 现在创建两个切片，并将索引设为省名
ds_start = data_slice.loc[data_slice.Date == "2017-05-22"].set_index("Governorate")
ds_end = data_slice.loc[data_slice.Date == "2018-01-14"].set_index("Governorate")
# 打印结果
print(ds_start)
print(ds_end)
```

| 省份 | 日期 | 病例 | 死亡 | 病死率 (%) | 发病率 (每千人) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Al Mahwit | 2017-05-22 | 2486 | 34 | 1.4 | 3.27 |
| Sana'a | 2017-05-22 | 3815 | 39 | 1.0 | 3.05 |
| Amanat Al Asimah | 2017-05-22 | 9216 | 33 | 0.4 | 2.79 |
| Amran | 2017-05-22 | 3743 | 45 | 1.2 | 2.45 |
| Hajjah | 2017-05-22 | 4664 | 42 | 0.9 | 2.10 |
| Al Bayda | 2017-05-22 | 1498 | 6 | 0.4 | 1.95 |
| Al Dhale'e | 2017-05-22 | 1401 | 8 | 0.6 | 1.86 |
| Abyan | 2017-05-22 | 1068 | 10 | 0.9 | 1.75 |
| Raymah | 2017-05-22 | 549 | 4 | 0.7 | 0.87 |
| Dhamar | 2017-05-22 | 1617 | 33 | 2.0 | 0.76 |
| Taizz | 2017-05-22 | 1791 | 23 | 1.3 | 0.59 |
| Aden | 2017-05-22 | 489 | 12 | 2.5 | 0.51 |
| Ibb | 2017-05-22 | 1378 | 37 | 2.7 | 0.45 |
| Al-Hudaydah | 2017-05-22 | 1397 | 32 | 2.3 | 0.42 |
| Al Jawf | 2017-05-22 | 189 | 3 | 1.6 | 0.29 |
| Lahj | 2017-05-22 | 168 | 0 | 0.0 | 0.16 |
| Ma'areb | 2017-05-22 | 2 | 0 | 0.0 | 0.01 |
| Amran | 2018-01-14 | 102231 | 175 | 0.17 | 88.088 |
| Al Mahwit | 2018-01-14 | 61097 | 149 | 0.24 | 83.671 |
| Al Dhale'e | 2018-01-14 | 47132 | 81 | 0.17 | 64.432 |
| Hajjah | 2018-01-14 | 118468 | 420 | 0.35 | 50.850 |
| Sana'a | 2018-01-14 | 74103 | 123 | 0.17 | 50.398 |
| Dhamar | 2018-01-14 | 99766 | 160 | 0.16 | 49.579 |
| Abyan | 2018-01-14 | 28241 | 35 | 0.12 | 49.473 |
| Al Hudaydah | 2018-01-14 | 150965 | 280 | 0.19 | 46.620 |
| Al Bayda | 2018-01-14 | 28730 | 34 | 0.12 | 37.833 |
| Amanat Al Asimah | 2018-01-14 | 99452 | 70 | 0.07 | 35.169 |
| Al Jawf | 2018-01-14 | 15827 | 22 | 0.14 | 27.355 |
| Raymah | 2018-01-14 | 16403 | 120 | 0.73 | 27.033 |
| Lahj | 2018-01-14 | 24341 | 22 | 0.09 | 24.127 |
| Aden | 2018-01-14 | 20868 | 62 | 0.30 | 22.609 |
| Ibb | 2018-01-14 | 64536 | 286 | 0.44 | 21.824 |
| Taizz | 2018-01-14 | 62371 | 187 | 0.30 | 20.802 |
| Marib | 2018-01-14 | 7285 | 7 | 0.10 | 20.318 |
| Sa'ada | 2018-01-14 | 10703 | 5 | 0.05 | 11.825 |
| Al Maharah | 2018-01-14 | 1168 | 1 | 0.09 | 7.866 |
| Shabwah | 2018-01-14 | 1399 | 3 | 0.21 | 2.315 |
| Moklla | 2018-01-14 | 568 | 2 | 0.35 | 1.417 |
| Say'on | 2018-01-14 | 22 | 0 | 0.00 | 0.100 |

这里有大量数据需要处理，但最重要的是发病率呈指数级上升，霍乱已蔓延到更多地区。

然而，数据中也存在一些错误。注意*Al Jawf*出现了两次（作为“Al Jawf”和“Al_Jawf”）。必须记住，计算机是“傻瓜”。它们只能严格按照你的指令执行。单词的不同拼写，甚至不同的大小写，都会被视为不同的词。

你可能以为数据清洗部分已经完成，但我们仍需修复这个问题。我们还应考虑“Moklla”和“Say'on”的引入，它们是“Hadramaut”省的两个地区，这样我们才能只保留省份列表（如果你之前阅读过元数据中的注释，可能已经注意到了这一点）。

现在我们可以按需要修正的省份组来筛选数据框。这引入了Python的几个新概念。第一个是*函数*的概念。这类似于我们一直在使用的库，如Pandas。函数将一些代码封装成可重用的对象，这样我们就不必重复编写代码，可以随时调用它。

```python
def fix_governorates(data, fix_govs):
    """
    这是我们的函数 _fix_governorates_；注意我们必须
    传递两个变量：
        - data：我们想要修复的数据框；
        - fix_govs：我们需要修正的省份字典。

    该函数将执行以下操作：
        对于给定的数据框、日期列表和省份字典，
        循环遍历字典中的键，并将关联的
        省份列表合并到一个新的数据框中。
        返回一个新的、已修正的数据框。
    """
    # 为我们将要创建的每个新数据框创建一个空列表
    new_frames = []
    # 以及一个空列表，用于存放稍后需要移除的所有省份
    remove = []
    # 创建我们的日期列表
```

date_list = data["Date"].unique()
# 遍历我们需要修正的每个省
for key in fix_govs.keys():
    # 创建一个仅包含待修正省份的筛选数据框
    ds = data.loc[data_slice.Governorate.isin(fix_govs[key])]
    # 新数据框的新条目
    new_rows = {"Date": [],
                "Cases": [],
                "Deaths": [],
                "CFR (%)": [],
                "Attack Rate (per 1000)": []
               }
    # 用于计算平均值的除数（即可能需要修正的省份不止2个）
    num = len(fix_govs[key])
    # 将省份值添加到移除列表中
    remove.extend(fix_govs[key])
    # 为每个日期生成新值
    for d in date_list:
        # 数据框中的数据以时间戳值存储
        r = ds[ds["Date"] == pd.Timestamp(d)]
        new_rows["Date"].append(pd.Timestamp(d))
        new_rows["Cases"].append(r.Cases.sum())
        new_rows["Deaths"].append(r.Deaths.sum())
        new_rows["CFR (%)"]["Attack Rate (per 1000)"].append(r["Attack Rate (per 1000)"].sum()/num)
        # 从合并的数据创建新数据框
        new_rows = pd.DataFrame(new_rows)
        # 并将值赋给关键省份
        new_rows["Governorate"] = key
        # 将新数据框添加到我们的新数据框列表中
        new_frames.append(new_rows)
    # 从我们之前的数据获取反向筛选的数据框
    ds = data_slice.loc[~data_slice.Governorate.isin(remove)]
    new_frames.append(ds)
    # 返回一个包含所有修正数据的新连接数据框
    return pd.concat(new_frames, ignore_index=True)

现在我们可以在数据上运行我们的函数，并重现之前的两个表格。

fix = {"Hadramaut": ["Moklla","Say'on"],
       "Al Hudaydah": ["Al Hudaydah", "Al-Hudaydah"],
       "Al Jawf": ["Al Jawf", "Al_Jawf"],
       "Al Maharah": ["Al Maharah", "AL Mahrah"],
       "Marib": ["Marib", "Ma'areb"]}

# 使用 %time 查看此操作耗时
%time data_slice = fix_governorates(data_slice, fix).sort_values("Attack Rate (per 1000)", ascending=False)
# 现在我们重新创建两个切片，并将索引设置为省份
ds_start = data_slice.loc[data_slice.Date == "2017-05-22"].set_index("Governorate")
ds_end = data_slice.loc[data_slice.Date == "2018-01-14"].set_index("Governorate")
# 并打印
print(ds_start)
print(ds_end)

Wall time: 750 ms

              Attack Rate (per 1000)  CFR (%)  Cases
Date  Deaths Governorate
2017-05-22 34 Al Mahwit 3.270 1.40 2486
2017-05-22 39 Sana'a 3.050 1.00 3815
2017-05-22 33 Amanat Al Asimah 2.790 0.40 9216
2017-05-22 45 Amran 2.450 1.20 3743
2017-05-22 42 Hajjah 2.100 0.90 4664
2017-05-22 6 Al Bayda 1.950 0.40 1498
2017-05-22 8 Al Dhale'e 1.860 0.60 1401
2017-05-22 10 Abyan 1.750 0.90 1068
2017-05-22 4 Raymah 0.870 0.70 549
2017-05-22 33 Dhamar 0.760 2.00 1617
2017-05-22 23 Taizz 0.590 1.30 1791
2017-05-22 12 Aden 0.510 2.50 489
2017-05-22 37 Ibb 0.450 2.70 1378
2017-05-22 32 Al Hudaydah 0.210 1.15 1397
2017-05-22 0 Lahj 0.160 0.00 168
2017-05-22 3 Al Jawf 0.145 0.80 189
2017-05-22 0 Marib 0.005 0.00 2

| 省份 | 日期 | 死亡数 | 攻击率 (每千人) | 致死率 (%) | 病例数 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Hadramaut | 05-22 | 0 | 0.000 | 0.00 | 0 2017- |
| Al Maharah | 05-22 | 0 | 0.000 | 0.00 | 0 2017- |
| Amran | 01-14 | 175 | 88.0880 | 0.170 | 102231 2018- |
| Al Mahwit | 01-14 | 149 | 83.6710 | 0.240 | 61097 2018- |
| Al Dhale'e | 01-14 | 81 | 64.4320 | 0.170 | 47132 2018- |
| Hajjah | 01-14 | 420 | 50.8500 | 0.350 | 118468 2018- |
| Sana'a | 01-14 | 123 | 50.3980 | 0.170 | 74103 2018- |
| Dhamar | 01-14 | 160 | 49.5790 | 0.160 | 99766 2018- |
| Abyan | 01-14 | 35 | 49.4730 | 0.120 | 28241 2018- |
| Al Bayda | 01-14 | 34 | 37.8330 | 0.120 | 28730 2018- |
| Amanat Al Asimah | 01-14 | 70 | 35.1690 | 0.070 | 99452 2018- |
| Raymah | 01-14 | 120 | 27.0330 | 0.730 | 16403 2018- |
| Lahj | 01-14 | 22 | 24.1270 | 0.090 | 24341 2018- |
| Al Hudaydah | 01-14 | 280 | 23.3100 | 0.095 | 150965 2018- |
| Aden | 01-14 | 62 | 22.6090 | 0.300 | 20868 2018- |
| Ibb | 01-14 | 286 | 21.8240 | 0.440 | 64536 2018- |
| Taizz | 01-14 | 187 | 20.8020 | 0.300 | 62371 2018- |
| Al Jawf | 01-14 | 22 | 13.6775 | 0.070 | 15827 2018- |
| Sa'ada | 01-14 | 5 | 11.8250 | 0.050 | 10703 2018- |
| Marib | 01-14 | 7 | 10.1590 | 0.050 | 7285 2018- |
| Al Maharah | 01-14 | 1 | 3.9330 | 0.045 | 1168 2018- |
| Shabwah | 01-14 | 3 | 2.3150 | 0.210 | 1399 2018- |
| Hadramaut | 01-14 | 2 | 0.7585 | 0.175 | 590 2018- |

C:\Users\turuk\Anaconda3\envs\calabar\lib\site-packages\ipykernel_launcher.py:54: FutureWarning: Sorting because non-concatenation axis is not aligned. A future version of pandas will change to not sort by default.

To accept the future behavior, pass 'sort=False'.

To retain the current behavior and silence the warning, pass 'sort=True'.

我们还可以创建一个折线图来查看病例数随时间的变化。这将是我们第一次使用 *Matplotlib*，一个相当普遍且强大的 Python 绘图库。Jupyter Notebook 有一些“魔法”可以在行 `%matplotlib inline` 中使用，它允许我们直接在此笔记本中绘制图表。

# Matplotlib 用于额外的自定义
from matplotlib import pyplot as plt
%matplotlib inline

# 首先，我们创建一个我们希望绘制的数据的数据透视表。
# 这里只使用“Cases”，尽管你也应该尝试其他列。
drawing = pd.pivot_table(data_slice, values="Cases", index=["Date"], columns=["Governorate"])
# 然后我们设置绘图图形大小并绘制
drawing.plot(figsize=(20,15), grid=False)

<matplotlib.axes._subplots.AxesSubplot at 0x1a22efee4e0>

![](img/fe95169249cfa7d2485028a094921a0b_146_0.png)

这些图表或表格并不华丽。最后这个我称之为*意大利面条图*，因为线条纠缠在一起，难以追踪发生了什么。
然而，它们是调查数据告诉我们的内容以及将其置于数据背后的事件背景中有用的方法。
也许，考虑到我们目前的进展，你可能有信心开始拼凑出也门霍乱疫情中正在发生的故事？

## 8.2 数据问题

我们将探讨数据以及准确性问题。
坐在舒适的环境中——无论是在安静的办公室还是在你最喜欢的咖啡店的嘈杂和温暖中——很容易对一个整洁的数字和描述表格产生信心。你可能会有一种感觉，数据在某种程度上是*真实的*。
它们不是。
所有数据都是其收集时间、产生数据的方法以及该方法实施时所付出的关怀的反映。它是某个时刻的样本，本质上是不完美的。
通过采访患者志愿者产生的医学数据，依赖于自我报告的经历，而人们——即使他们试图诚实并报告一些无争议的事情——的记忆也是不完美的。血液或组织样本取决于这些样本获取的一致性，以及从患者、诊所、快递员、实验室到数据分析师的链条。任何事情都可能出错，从溢出到变质、污染、过热或冻结。

即使是通过传感器或计算采样自主生成的数据，也是基于人类认为重要的测量内容，并由必须解释收集什么指令并将其应用于手头工具的人来实施。传感器可能放置在错误的位置、指向错误的方向、校准错误，或者从一开始就基于错误的假设。

数据带有构建研究的人们的偏见，以及那些希望从中学习的人的希望。

数据本质上是不确定的，任何分析都必须绝对认识到这一点。这就是我们从伦理开始的原因。我们必须从一开始就对自己诚实。

在未来的课程中，我们将考虑评估数据不确定性的方法以及我们可以有多少信心。在本课程中，我们将对不确定性建立理论理解，并确定我们可以使用哪些数据来讲述也门正在发生的事件的故事。

在六个月内（从2017年5月到11月），也门的霍乱病例从35,000例增加到近100万例。现在每月死亡人数超过2000人，每千人的攻击率从平均1上升到30。这读起来像是一场失控的灾难。

然而与此同时，致死率已从1%降至0.2%。
那么，这是乐观的理由吗？医疗人员是否在某种程度上控制住了疾病，即使感染在蔓延？

考虑这些数据是如何收集的。考虑收集数据的环境。

**背景：** 阅读关于也门正在发生的事情（2017年12月）：

- 也门：联盟封锁危及平民——人权观察，2017年12月7日
- 也门正在发生什么，沙特空袭如何影响平民——Paul Torpey, Pablo Gutiérrez, Glenn Swann and Cath Levett, The Guardian, 2016年9月16日
- 沙特因袭击也门医院“应被列入黑名单”——BBC, 2017年4月20日
- 也门国家对话中的过程经验教训——Erica Gaston, USIP, 2014年2月。根据联合国儿童基金会的数据，截至2017年11月，“超过2000万人，包括超过1100万儿童，需要紧急人道主义援助。至少有1480万人无法获得基本医疗保健，霍乱疫情已导致超过90万疑似病例。”

霍乱发病率数据是在一个活跃的战区收集的，那里每天都在发生种族灭绝和侵犯人权的行为。医院工作人员捉襟见肘，许多人已被杀害。伊斯兰宗教法要求尽快埋葬尸体，这在冲突地区更为重要，以限制疾病的进一步传播。

很可能医疗人员不堪重负，生者和病患必须优先于死者。他们尽可能多地接诊病人，而且这些数据能够持续送达世界卫生组织和联合国儿童基金会，这证明了他们的奉献精神和专业素养。

这些数据背后是活生生的人。他们承受了巨大的苦难，才将这些数据带到我们面前。

换句话说，我们唯一能确定的是，病例数和死亡数是最低的可能值，而发病率和死亡率可能极不准确。死亡人数的低估可能会造成一种错觉，即死亡率相对于感染率正在下降，但人们不应对此抱有指望。

尽管有这些注意事项，人道主义组织仍必须利用这些数据来准备他们的救援响应。食物、药品和救援人员必须准备就绪，等待战斗强度降低到足以进入也门的那一刻。记者们希望利用这些数据来解释正在发生的事情，以此激发捐助国（以及那些未积极参与冲突的国家）的公众舆论。

我们正在撰写的故事必须接受这样一个事实：感染率是唯一能合理近似反映实际情况的数据，这些数据应被进一步开发以反映事件全貌。

一名优秀的人工智能工程师需要在广泛的专业领域内充满自信，并能应对快速变化的环境——在这个环境中，我们用于追求专业目标的工具和方法持续演变。我们所做的大部分工作都安全地隐藏在公众视野之外。

唯一能让外行公众意识到我们工作的领域，就是我们成果的呈现。这也是一个不断涌现新可视化工具和技术的领域。

这旨在强调，本课程中关于呈现的部分可能最快过时，你应该从中汲取呈现的原则和方法，而非特定的软件工具。

呈现涵盖了从为学术期刊撰写研究成果，到为企业撰写财务和市场报告，再到就复杂且快速变化的主题制作新闻报道，以及说服捐助者和人道主义机构认真对待特定的健康或环境威胁。

它首先关乎组织你的思绪，以讲述一个连贯且引人入胜的故事。

## 8.3 数据驱动叙事的语言与方法

正如马克·吐温所说，存在“谎言、该死的谎言和统计数据”。务必非常谨慎，讲述的是事实本身的故事，而非反映你个人偏见的故事。

根据耶鲁大学统计学教授爱德华·塔夫特的观点，图形展示应该：

-   展示数据
-   引导观众思考实质内容，而非方法论、图形设计、图形制作技术或其他方面
-   避免扭曲数据所要传达的信息
-   在有限空间内呈现大量数字
-   使大型数据集连贯一致
-   鼓励眼睛比较不同的数据片段
-   在多个细节层次上揭示数据，从宏观概览到精细结构
-   服务于一个相当明确的目的：描述、探索、制表或装饰
-   与数据集的统计和文字描述紧密结合

许多人对何为良好的视觉实践持有大量观点。马努埃尔·利马在他的“视觉复杂性”博客中，甚至提出了一个[信息可视化宣言](Information Visualization Manifesto)。

任何故事都有开头、中间和结尾。叙事形式可以变化，但最好、最令人难忘的故事都拥有引人入胜、易于复述的叙事。

将一堆数据随意扔进图表，指望其中某些能引起共鸣，这并不比随意敲击乐器更能促进参与感。

叙事不会自然发生。

> 孙子曰：“声不过五，五声之变，不可胜听也。”

这些是我们职业生涯中会用到的基本图表类型：

-   折线图
-   柱状图
-   堆叠图/面积图（柱状图和折线图的变体）
-   气泡图
-   文本图
-   分级统计区域图
-   树状图

此外，我们可以使用上述任何图表的“小多图”版本来增强比较效果。小多图是并排放置的简单图表，其布局方式鼓励分析，同时仍能讲述引人入胜的故事。坐标轴在整个系列中保持一致，并且去除了多余的图表辅助线（如图表之间的分隔线和垂直轴线）。简单的折线图以这种方式呈现时，既现代又信息密集。

存在许多特殊类型的图表（例如[切尔诺夫脸](Chernoff Faces)），但你的图表软件中不太可能实现这些。

以下是开发视觉叙事的一个简单方法：

-   为叙事编写一个流程图，将每个组成部分封装在一个模块中。
-   每个模块将封装一个单一的数据驱动*思想*，图表类型将由数据决定：
    -   时间序列可以用折线图呈现，或用其他图表的小多图呈现
    -   地理空间数据适合用分级统计区域图
    -   复杂的多元数据可以用树状图呈现
-   在所有事情上，都要以数据和常识为指引。
-   将这些模块排列成一系列插图。
-   根据前面几点的规则进行修订和编辑。

编写包含多个图表的叙事仪表板，可以参考乔治·奥威尔在《政治与英语语言》中提出的规则：

1.  永远不要使用饼图；改用表格。
2.  永远不要在简单图表能解决问题时使用复杂图表。
3.  永远不要用不必要的网格线、刻度、标签或细节使你的数据显得杂乱。
4.  如果移除一个图表不会损害你的故事，那就永远移除它。
5.  永远不要通过令人困惑或模棱两可的坐标轴或可视化来误导读者。
6.  宁可打破这些规则中的任何一条，也不要绘制任何彻头彻尾粗劣的东西。

## 8.4 示例：用数据讲述故事

我们的示例将是讲述也门一场流行病的故事。
我们在第一课中涵盖了很多内容，现在来到最后一节。在进一步之前，我们需要两个新的库。*GeoPandas* 与 Pandas 几乎相同，但允许我们处理地理空间数据（稍后会详细介绍）。*Seaborn* 类似于 Matplotlib（并且是 Matplotlib 的简化封装），但外观更好，专为统计数据设计，且更易于使用。
我们的第一步是改进在*初步探索*结束时绘制的折线图。我之前提到了*小多图*的概念，这里是我们绘制它的第一个机会。注意仅用几行代码就能实现多少效果，其中大部分（如下）是关于图表本身的格式化。

```python
# Seaborn for plotting and styling
import seaborn as sns

# Everything you need to know about Seaborn FacetGrid
# https://seaborn.pydata.org/generated/seaborn.FacetGrid.html
#seaborn.FacetGrid
sm = sns.FacetGrid(data_slice, col="Governorate", col_wrap=5,
    size=3, aspect=2, margin_titles=True)
sm = sm.map(plt.plot, "Date", "Cases")
```

```python
# And now format the plots with appropriate titles and font sizes
sm.set_titles("{col_name}", size=22).set_ylabel(size=20).set_yticklabels(size=15).set_xlabel(size=20).set_xticklabels(size=12)
```

```
C:\Users\turuk\Anaconda3\envs\calabar\lib\site-packages\seaborn\axisgrid.py:230: UserWarning: The `size` parameter has been renamed to `height`; please update your code.
  warnings.warn(msg, UserWarning)
```

```
<seaborn.axisgrid.FacetGrid at 0x1a22f3e5b70>
```

![](img/fe95169249cfa7d2485028a094921a0b_151_0.png)

请注意，即使采用这种紧凑的格式，仍然可以直观地理解正在发生的事情，并且整体展示构成了一个引人入胜的视觉效果。
不幸的是，除非你非常了解也门，否则这个故事是不完整的。很难看出这些变化发生在哪里，或者每个省在地理空间上与其他省的关系如何。为此，我们需要将数据绘制到地图上。

在地图上发布数据存在一些限制：

-   分级统计图实际上是一种条形图，其条形的高度在二维空间中通过颜色渐变来体现。
-   构成区域、地区（或省）的边界大小差异巨大，这可能会误导人们优先考虑面积大小而非颜色比例。

尽管存在这些限制，基于地图的图表对于将数据置于物理空间中非常有用。当与其他图表（如上文的折线图）结合使用时，可以构建一个完整的叙述。

要绘制地图，我们需要一个**shapefile**。这是根据Esri创建的标准开发的一组文件，包含由地理点、折线或多边形定义的形状信息，以及包含元数据或属性的附加文件。

HDX正好有我们需要的*也门—行政边界*数据。将shapefile压缩文件下载到一个文件夹并解压所有文件。

现在，我们将创建一个GeoPandas数据框来打开shapefile，然后将此数据框与我们现有的数据连接，以便绘制地图。

```
# Import our GeoPandas library
import geopandas as gpd
# Open the shapefile called "yem_admin1.shp" and note that
# if you're doing this on your home
# computer, you'll need to load the file from where-ever you
# saved it
shape_data = gpd.GeoDataFrame.from_file("data/yem_admin1.shp")
# We have no data for Socotra island, so we can drop this row
shape_data = shape_data.loc[~shape_data.name_en.isin(["Socotra"])]
# And now we can merge our existing data_slice to produce our
# map data
map_data = pd.merge(shape_data, data_slice, how="outer", left_on="name_en", right_on="Governorate", indicator=False)

# Let's draw a map

# First, define a figure, axis and plot size
fig, ax = plt.subplots(figsize=(25,14))
# We'll look at one specific date, the last entry in the series
md = map_data.loc[map_data.Date == "2018-01-14"]
# And plot
md.plot(ax=ax, column='Cases', cmap='OrRd')
```

```
<matplotlib.axes._subplots.AxesSubplot at 0x1cb20727cc0>
```

在这里，我们遇到了地图的一个根本性限制；如果能展示事件随时间推移的序列会更好。

嗯，还记得小多图吗？因此，作为第一课的结束，下面展示一个小多图地图的样子。

![](img/fe95169249cfa7d2485028a094921a0b_153_0.png)

```
# This is a bit more complex than you may expect ... but think of it like this:
# We're going to create a figure and then iterate over the time-series to progressively
# add in new subplots. Since there are 125 dates - and that's rather a lot - we'll
# deliberately limit this to the first date in each month, and the final date.

# Create a datetime format data series
dates = pd.Series([pd.Timestamp(d) for d in map_data["Date"].unique()])
# Sort dates in place
dates.sort_values(inplace = True)
dl = {}
for d in dates:
    # A mechanism to get the last day of each year-month
    k = "{}-{}".format(d.year, d.month)
    dl[k] = d
# Recover and sort the unique list of dates
dates = list(dl.values())
dates.sort()

# Create our figure
fig = plt.figure(figsize=(18,10))
# Set two check_sums, first_date and sub_count
first_date = 0
sub_count = 1
# Loop through the dates, using "enumerate" to count the number of times we loop
for i, d in enumerate(dates[:]):
    # Get a dataframe for the subplot at this date
    subplot = map_data.loc[map_data.Date == d]
    # Add the appropriate subplot in a frame structured as 3 items in 3 rows
    # If you get errors here, it's probably because Matplotlib was expecting
    # a different number of images that you are creating.
    # Check and adjust.
    ax = fig.add_subplot(3, 3, sub_count)
    # Increment the count
    sub_count+=1
    # Do some visual fixes to ensure we don't distort the maps,
    # and provide titles
    ax.set_aspect('equal')
    ax.set_axis_off()
    ax.title.set_text(d.date())
    # And plot
    subplot.plot(ax=ax, column='Cases', cmap='OrRd')
```

![](img/fe95169249cfa7d2485028a094921a0b_154_0.png)

![](img/fe95169249cfa7d2485028a094921a0b_154_1.png)

![](img/fe95169249cfa7d2485028a094921a0b_154_2.png)

![](img/fe95169249cfa7d2485028a094921a0b_154_3.png)

![](img/fe95169249cfa7d2485028a094921a0b_154_4.png)

![](img/fe95169249cfa7d2485028a094921a0b_154_5.png)

![](img/fe95169249cfa7d2485028a094921a0b_154_6.png)

![](img/fe95169249cfa7d2485028a094921a0b_154_7.png)

![](img/fe95169249cfa7d2485028a094921a0b_154_8.png)

至此，本课和本案例研究结束。你可以尝试修改代码，选择不同的列进行可视化（例如“死亡数”），并可以在相关库中了解更多关于如何呈现这些图表的知识。

## 第9章
数据整理

![](img/fe95169249cfa7d2485028a094921a0b_156_0.png)

**摘要** 通常，从数据源收集的数据是杂乱且不完整的，无法直接输入人工智能程序。需要数据整理技能来创建高效的ETL管道以获得可用数据。Pandas中有许多函数可以让我们处理各种情况。本章将说明如何处理缺失数据值、重复值、映射值、异常值、排列、合并与组合、重塑和透视。

**学习成果：**

-   学习如何使用pandas进行数据清洗和数据整理。
-   在实际案例中应用数据清洗和数据整理技术。

假设你正在做一个机器学习项目。你决定使用你最喜欢的分类算法，却发现训练数据集包含连续变量和分类变量的混合体，你需要将一些变量转换为合适的格式。你意识到，如果不进行一些操作，你拥有的原始数据无法用于分析——你很快就会知道这叫做数据整理。你需要清理这些杂乱的数据才能取得进展。

在数据科学项目中，你经常需要处理杂乱或不完整的数据，这是很常见的情况。我们从不同数据源获取的原始数据在开始时通常是不可用的。你对原始数据所做的所有使其“干净”到足以输入分析算法的活动，都称为数据整理或数据清洗。如果你想创建一个高效的ETL管道（提取、转换和加载）或创建漂亮的数据可视化，你应该准备好做大量的数据整理工作。

正如大多数统计学家、数据分析师和数据科学家所承认的，实施分析所花费的大部分时间都用于清理或整理数据本身，而不是用于编码或运行使用数据的特定模型。根据O'Reilly 2016年数据科学薪资调查，69%的数据科学家在日常工作中会花费大量时间进行基本的探索性数据分析，而53%的人会花时间清理数据。数据整理是数据科学角色的重要组成部分——如果你掌握了数据整理技能并变得熟练，你将很快被认可为能够为前沿数据科学工作做出贡献并能胜任数据专业人士角色的人。

在本章中，我们将实施并展示行业中使用的一些最常见的数据整理技术。但首先，让我们导入所需的库。

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

### 9.1 处理缺失数据

#### 9.1.1 缺失数据

```
string_data = pd.Series(['aardvark', 'artichoke', np.nan,
    'avocado'])
string_data
string_data.isnull()
```

```
0    False
1    False
2     True
3    False
dtype: bool
```

```
string_data[0] = None
string_data.isnull()
```

```
0     True
1    False
2     True
3    False
dtype: bool
```

#### 9.1.2 删除缺失数据

```
from numpy import nan as NA
data = pd.Series([1, NA, 3.5, NA, 7])
data.dropna()
```

```
0    1.0
2    3.5
4    7.0
dtype: float64
```

```
data[data.notnull()]
```

```
0    1.0
2    3.5
4    7.0
dtype: float64
```

```
data = pd.DataFrame([[1., 6.5, 3.], [1., NA, NA],
                     [NA, NA, NA], [NA, 6.5, 3.]])
cleaned = data.dropna()
print(data)
print(cleaned)
```

```
      0    1    2
0  1.0  6.5  3.0
1  1.0  NaN  NaN
2  NaN  NaN  NaN
3  NaN  6.5  3.0
      0    1    2
0  1.0  6.5  3.0
```

```
data.dropna(how='all')
```

```
      0    1    2
0  1.0  6.5  3.0
1  1.0  NaN  NaN
3  NaN  6.5  3.0
```

```
data[4] = NA
data
data.dropna(axis=1, how='all')
```

```
      0    1    2
0  1.0  6.5  3.0
1  1.0  NaN  NaN
2  NaN  NaN  NaN
3  NaN  6.5  3.0
```

```
df = pd.DataFrame(np.random.randn(7, 3))
df.iloc[:4, 1] = NA
df.iloc[:2, 2] = NA
df
```

df.dropna()
df.dropna(thresh=2)

| | 0 | 1 | 2 |
|---|---|---|---|
| 2 | -0.185468 | NaN | -1.250882 |
| 3 | -0.250543 | NaN | -0.038900 |
| 4 | -1.658802 | -1.346946 | 0.962846 |
| 5 | 0.439124 | -1.433696 | -0.169313 |
| 6 | 1.531410 | -0.172615 | 0.203521 |

## 9.2 数据转换

### 9.2.1 重复值处理

```python
data = pd.DataFrame({'k1': ['one', 'two'] * 3 + ['two'],
                    'k2': [1, 1, 2, 3, 3, 4, 4]})
data
```

| | k1 | k2 |
|---|---|---|
| 0 | one | 1 |
| 1 | two | 1 |
| 2 | one | 2 |
| 3 | two | 3 |
| 4 | one | 3 |
| 5 | two | 4 |
| 6 | two | 4 |

```python
data.duplicated()
```

| | |
|---|---|
| 0 | False |
| 1 | False |
| 2 | False |
| 3 | False |
| 4 | False |
| 5 | False |
| 6 | True |
| dtype: bool | |

```python
data.drop_duplicates()
```

| | k1 | k2 |
|---|---|---|
| 0 | one | 1 |
| 1 | two | 1 |

2 one 2
3 two 3
4 one 3
5 two 4

```python
data['v1'] = range(7)
data.drop_duplicates(['k1'])
```

k1 k2 v1
0 one 1 0
1 two 1 1

```python
data.drop_duplicates(['k1', 'k2'], keep='last')
```

k1 k2 v1
0 one 1 0
1 two 1 1
2 one 2 2
3 two 3 3
4 one 3 4
6 two 4 6

### 9.2.2 映射

```python
data = pd.DataFrame({'food': ['bacon', 'pulled pork', 'bacon',
                           'Pastrami', 'corned beef', 'Bacon',
                           'pastrami', 'honey ham', 'nova lox'],
                    'ounces': [4, 3, 12, 6, 7.5, 8, 3, 5, 6]})
data
```

food ounces
0 bacon 4.0
1 pulled pork 3.0
2 bacon 12.0
3 Pastrami 6.0
4 corned beef 7.5
5 Bacon 8.0
6 pastrami 3.0
7 honey ham 5.0
8 nova lox 6.0

```python
meat_to_animal = {
    'bacon': 'pig',
    'pulled pork': 'pig',
    'pastrami': 'cow',
    'corned beef': 'cow',
    'honey ham': 'pig',
    'nova lox': 'salmon'
}
```

```python
lowercased = data['food'].str.lower()
lowercased
data['animal'] = lowercased.map(meat_to_animal)
data
```

| | food | ounces | animal |
|---|---|---|---|
| 0 | bacon | 4.0 | pig |
| 1 | pulled pork | 3.0 | pig |
| 2 | bacon | 12.0 | pig |
| 3 | Pastrami | 6.0 | cow |
| 4 | corned beef | 7.5 | cow |
| 5 | Bacon | 8.0 | pig |
| 6 | pastrami | 3.0 | cow |
| 7 | honey ham | 5.0 | pig |
| 8 | nova lox | 6.0 | salmon |

```python
data['food'].map(lambda x: meat_to_animal[x.lower()])
```

| | |
|---|---|
| 0 | pig |
| 1 | pig |
| 2 | pig |
| 3 | cow |
| 4 | cow |
| 5 | pig |
| 6 | cow |
| 7 | pig |
| 8 | salmon |
| Name: food, dtype: object | |

## 9.3 异常值处理

```python
data = pd.DataFrame(np.random.randn(1000, 4))
data.describe()
```

| | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| count | 1000.000000 | 1000.000000 | 1000.000000 | 1000.000000 |
| mean | 0.046326 | 0.025065 | -0.020071 | 0.028721 |
| std | 0.998348 | 0.985165 | 0.995451 | 1.032522 |
| min | -3.422314 | -3.266015 | -2.954779 | -3.222582 |
| 25% | -0.589264 | -0.659314 | -0.667673 | -0.652942 |
| 50% | 0.022320 | 0.034156 | -0.019490 | 0.035827 |
| 75% | 0.705115 | 0.700335 | 0.615950 | 0.709712 |
| max | 3.455663 | 3.191903 | 2.767412 | 3.355966 |

```python
col = data[2]
col[np.abs(col) > 3]
```

```
Series([], Name: 2, dtype: float64)
```

```python
data[(np.abs(data) > 3).any(1)]
```

| | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 193 | -0.051466 | -1.147485 | 0.704028 | -3.222582 |
| 263 | 2.092650 | -3.266015 | 0.249550 | 1.422404 |
| 509 | -0.552704 | -1.032550 | -0.980024 | 3.355966 |
| 592 | 1.297188 | 3.191903 | -0.459355 | 1.490715 |
| 612 | -3.422314 | -1.407894 | -0.076225 | -2.017783 |
| 640 | -3.254393 | -0.378483 | -1.233516 | 0.040324 |
| 771 | 3.167948 | -0.128717 | -0.809991 | -1.400584 |
| 946 | 3.455663 | -1.112744 | -1.017207 | 1.736736 |
| 973 | 2.014649 | 0.441878 | -1.071450 | -3.103078 |
| 983 | -1.566632 | -3.011891 | 0.161519 | -0.468655 |

```python
data[np.abs(data) > 3] = np.sign(data) * 3
data.describe()
```

| | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| count | 1000.000000 | 1000.000000 | 1000.000000 | 1000.000000 |
| mean | 0.046380 | 0.025151 | -0.020071 | 0.028690 |
| std | 0.994186 | 0.983675 | 0.995451 | 1.030448 |
| min | -3.000000 | -3.000000 | -2.954779 | -3.000000 |
| 25% | -0.589264 | -0.659314 | -0.667673 | -0.652942 |
| 50% | 0.022320 | 0.034156 | -0.019490 | 0.035827 |
| 75% | 0.705115 | 0.700335 | 0.615950 | 0.709712 |
| max | 3.000000 | 3.000000 | 2.767412 | 3.000000 |

```python
np.sign(data).head()
```

| | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 0 | 1.0 | -1.0 | 1.0 | 1.0 |
| 1 | -1.0 | 1.0 | -1.0 | 1.0 |
| 2 | 1.0 | -1.0 | 1.0 | 1.0 |
| 3 | -1.0 | -1.0 | 1.0 | -1.0 |
| 4 | 1.0 | -1.0 | -1.0 | -1.0 |

## 9.4 随机重排与抽样

```python
df = pd.DataFrame(np.arange(5 * 4).reshape((5, 4)))
sampler = np.random.permutation(5)
sampler
```

```
array([2, 0, 3, 1, 4])
```

```python
df
df.take(sampler)
```

```
   0  1   2   3
2  8  9  10  11
0  0  1   2   3
3 12 13  14  15
1  4  5   6   7
4 16 17  18  19
```

```python
df.sample(n=3)
```

```
   0  1   2   3
3 12 13  14  15
1  4  5   6   7
0  0  1   2   3
```

```python
choices = pd.Series([5, 7, -1, 6, 4])
draws = choices.sample(n=10, replace=True)
draws
```

```
2   -1
0    5
3    6
3    6
2   -1
0    5
0    5
2   -1
0    5
1    7
dtype: int64
```

## 9.5 数据合并与连接

```python
df1 = pd.DataFrame({'key': ['b', 'b', 'a', 'c', 'a', 'a', 'b'],
                    'data1': range(7)})
df2 = pd.DataFrame({'key': ['a', 'b', 'd'],
                    'data2': range(3)})
df1
df2
```

key  data2
0    a      0
1    b      1
2    d      2

```python
pd.merge(df1, df2)
```

key  data1  data2
0    b      0      1
1    b      1      1
2    b      6      1
3    a      2      0
4    a      4      0
5    a      5      0

```python
pd.merge(df1, df2, on='key')
```

key  data1  data2
0    b      0      1
1    b      1      1
2    b      6      1
3    a      2      0
4    a      4      0
5    a      5      0

```python
df3 = pd.DataFrame({'lkey': ['b', 'b', 'a', 'c', 'a', 'a', 'b'],
                    'data1': range(7)})
df4 = pd.DataFrame({'rkey': ['a', 'b', 'd'],
                    'data2': range(3)})
pd.merge(df3, df4, left_on='lkey', right_on='rkey')
```

lkey  data1  rkey  data2
0     b      0     b      1
1     b      1     b      1
2     b      6     b      1
3     a      2     a      0
4     a      4     a      0
5     a      5     a      0

```python
pd.merge(df1, df2, how='outer')
```

| key | data1 | data2 |
|---|---|---|
| 0 | b | 0.0 | 1.0 |
| 1 | b | 1.0 | 1.0 |
| 2 | b | 6.0 | 1.0 |
| 3 | a | 2.0 | 0.0 |
| 4 | a | 4.0 | 0.0 |
| 5 | a | 5.0 | 0.0 |
| 6 | c | 3.0 | NaN |
| 7 | d | NaN | 2.0 |

```python
df1 = pd.DataFrame({'key': ['b', 'b', 'a', 'c', 'a', 'b'],
                   'data1': range(6)})
df2 = pd.DataFrame({'key': ['a', 'b', 'a', 'b', 'd'],
                   'data2': range(5)})
df1
df2
pd.merge(df1, df2, on='key', how='left')
```

| key | data1 | data2 |
|---|---|---|
| 0 | b | 0 | 1.0 |
| 1 | b | 0 | 3.0 |
| 2 | b | 1 | 1.0 |
| 3 | b | 1 | 3.0 |
| 4 | a | 2 | 0.0 |
| 5 | a | 2 | 2.0 |
| 6 | c | 3 | NaN |
| 7 | a | 4 | 0.0 |
| 8 | a | 4 | 2.0 |
| 9 | b | 5 | 1.0 |
| 10 | b | 5 | 3.0 |

```python
pd.merge(df1, df2, how='inner')
```

| key | data1 | data2 |
|---|---|---|
| 0 | b | 0 | 1 |
| 1 | b | 0 | 3 |
| 2 | b | 1 | 1 |
| 3 | b | 1 | 3 |
| 4 | b | 5 | 1 |
| 5 | b | 5 | 3 |
| 6 | a | 2 | 0 |
| 7 | a | 2 | 2 |
| 8 | a | 4 | 0 |
| 9 | a | 4 | 2 |

```python
left = pd.DataFrame({'key1': ['foo', 'foo', 'bar'],
                    'key2': ['one', 'two', 'one'],
                    'sdata': [1, 2, 3]})
```

```python
right = pd.DataFrame({'key1': ['foo', 'foo', 'bar', 'bar'],
                     'key2': ['one', 'one', 'one', 'two'],
                     'rval': [4, 5, 6, 7]})
pd.merge(left, right, on=['key1', 'key2'], how='outer')
```

key1 key2 lval rval
0 foo one 1.0 4.0
1 foo one 1.0 5.0
2 foo two 2.0 NaN
3 bar one 3.0 6.0
4 bar two NaN 7.0

```python
pd.merge(left, right, on='key1')
pd.merge(left, right, on='key1', suffixes=('_left', '_right'))
```

key1 key2_left lval key2_right rval
0 foo one 1 one 4
1 foo one 1 one 5
2 foo two 2 one 4
3 foo two 2 one 5
4 bar one 3 one 6
5 bar one 3 two 7

## 9.6 数据重塑与透视

```python
data = pd.DataFrame(np.arange(6).reshape((2, 3)),
                    index=pd.Index(['Ohio', 'Colorado'], name='state'),
                    columns=pd.Index(['one', 'two', 'three'],
                                     name='number'))
data
```

number one two three
state
Ohio 0 1 2
Colorado 3 4 5

```python
result = data.stack()
result
```

state number
Ohio one 0

## 9.7 宽格式转长格式

```
df = pd.DataFrame({'key': ['foo', 'bar', 'baz'],
                   'A': [1, 2, 3],
                   'B': [4, 5, 6],
                   'C': [7, 8, 9]})
df
```

```
key  A  B  C
0  foo  1  4  7
1  bar  2  5  8
2  baz  3  6  9
```

```
melted = pd.melt(df, ['key'])
melted
```

```
   key variable  value
0  foo        A      1
1  bar        A      2
2  baz        A      3
3  foo        B      4
4  bar        B      5
5  baz        B      6
6  foo        C      7
7  bar        C      8
8  baz        C      9
```

```
reshaped = melted.pivot('key', 'variable', 'value')
reshaped
```

```
variable  A  B  C
key
bar       2  5  8
baz       3  6  9
foo       1  4  7
```

```
reshaped.reset_index()
```

```
variable  key  A  B  C
0         bar  2  5  8
1         baz  3  6  9
2         foo  1  4  7
```

```
pd.melt(df, id_vars=['key'], value_vars=['A', 'B'])
```

```
   key variable  value
0  foo        A      1
1  bar        A      2
2  baz        A      3
3  foo        B      4
4  bar        B      5
5  baz        B      6
```

```
pd.melt(df, value_vars=['A', 'B', 'C'])
pd.melt(df, value_vars=['key', 'A', 'B'])
```

| variable | value |
|---|---|
| 0 | key foo |
| 1 | key bar |
| 2 | key baz |
| 3 | A 1 |
| 4 | A 2 |
| 5 | A 3 |
| 6 | B 4 |
| 7 | B 5 |
| 8 | B 6 |

# 第10章
回归

**摘要** 回归用于估计因变量与自变量之间的关系。线性回归是一种易于理解、流行的基础技术，它使用历史数据来生成输出变量。决策树回归通过对数据应用条件规则来得出估计值，逐步缩小可能的值，直到做出单一预测。随机森林是单个决策树的集合，通过多数投票选择来产生预测。神经网络是大脑的一种表示，通过调整权重来最小化预测误差，从而从数据中学习。适当的数据处理技术可以进一步提高模型的预测能力，例如特征重要性排序和异常值移除。

**学习成果：**

- 学习并应用使用 sklearn 和 keras 进行回归任务的基本模型。
- 学习数据处理技术以获得更好的结果。
- 学习如何使用简单的特征选择技术来改进我们的模型。
- 数据清洗以帮助提高模型的 RMSE

回归用于寻找变量之间的关系。例如，你可以观察某公司的几名员工，并试图理解他们的薪水如何取决于各种特征，如经验、教育水平、职位、工作所在的城市等。

这是一个回归问题，其中与每位员工相关的数据代表一个观测值。其假设是经验、教育、职位和城市是独立特征，而员工的薪水取决于这些特征。

同样，你可以尝试建立房屋价格与其面积、卧室数量、到市中心的距离等之间的数学依赖关系。

通常，在回归分析中，你通常会考虑一些感兴趣的现象，并拥有多个观测值。每个观测值有两个或更多特征。基于（至少）其中一个特征依赖于其他特征的假设，你试图在它们之间建立一种关系。

依赖特征被称为因变量、输出或响应。

独立特征被称为自变量、输入或预测变量。

回归问题通常有一个连续且无界的因变量。然而，输入可以是连续的、离散的，甚至是分类数据，如性别、国籍、品牌等。

通常用 x 表示输出，用 y 表示输入。如果有两个或更多自变量，它们可以表示为向量 $x = (x_1, \dots, x_r)$，其中 r 是输入的数量。

## 何时需要回归？

通常，你需要回归来回答某个现象是否以及如何影响另一个现象，或者多个变量之间如何相关。例如，你可以用它来确定经验或性别是否以及在多大程度上影响薪水。

当你想使用一组新的预测变量来预测响应时，回归也很有用。例如，你可以尝试根据室外温度、一天中的时间和该家庭的居民数量来预测家庭下一小时的用电量。

回归被用于许多不同的领域：经济学、计算机科学、社会科学等。随着大量数据的可用性和对数据实际价值认识的提高，其重要性与日俱增。

需要注意的是，回归并不意味着因果关系。很容易找到不相关的数据例子，这些数据在经过回归计算后，确实通过了各种统计检验。下面是一个流行的例子，说明了数据驱动的“因果关系”概念。

![](img/fe95169249cfa7d2485028a094921a0b_171_0.png)

人们常说相关性并不意味着因果关系，尽管我们有时会无意中犯错，假设两个遵循某种共同模式的变量之间存在因果联系。

## 数据集：“Alumni Giving Regression (Edited).csv”

你可以从以下链接获取数据集：

```
https://www.dropbox.com/s/veak3ugc4wj9luz/Alumni%20Giving%20Regression%20%28Edited%29.csv?dl=0.
```

此外，你可以在 google colab 中运行以下代码来下载数据集：

```
!wget https://www.dropbox.com/s/veak3ugc4wj9luz/Alumni%20Giving%20Regression%20%28Edited%29.csv?dl=0 -O --quiet "./Alumni Giving Regression (Edited).csv"
```

```
!wget https://www.dropbox.com/s/veak3ugc4wj9luz/Alumni%20Giving%20Regression%20%28Edited%29.csv?dl=0 -O -quiet "./Alumni Giving Regression (Edited).csv"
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

```
Using TensorFlow backend.
```

通常，我们将使用 pandas 导入结构化数据集的数据集。我们还将演示使用 NumPy 加载数据集的代码，以展示两个库之间的差异。这里，我们使用 pandas 中一个名为 read_csv 的方法，它接受 csv 文件的路径。CSV 中的“CS”代表逗号分隔。因此，如果你在 excel 中打开该文件，你会看到由逗号分隔的值。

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

在 pandas 中，处理数值数据非常方便。在进行任何建模之前，最好先查看一些数据集的统计信息，以“感受”一下数据。这里，我们可以简单地调用 df.describe，这是 pandas dataframe 中的一个方法。

```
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

此外，pandas 提供了一个有用的方法来计算两个变量之间的成对相关性。什么是相关性？
“相关性”一词指的是数量（数值）之间的相互关系或关联。在几乎任何业务中，用一个量与其他量的关系来表示该量都非常有帮助。我们之所以关注这一点，是因为业务计划和部门并非孤立存在！例如，当市场部门在广告上花费更多时，销售额可能会增加，或者客户在在线网站上的平均购买金额可能取决于他或她的特征。通常，相关性是理解这些关系并随后构建更好的业务和统计模型的第一步。
例如：“D”和“E”具有0.93的强相关性，这意味着当D向正方向移动时，E也可能向该方向移动。这里，请注意A与A的相关性为1。当然，A与A是完全相关的。

corr = df.corr(method='pearson')
corr

| | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| A | 1.000000 | -0.691900 | 0.414978 | -0.604574 | -0.521985 | -0.549244 |
| B | -0.691900 | 1.000000 | -0.581516 | 0.487248 | 0.376735 | 0.540427 |
| C | 0.414978 | -0.581516 | 1.000000 | 0.017023 | 0.055766 | -0.175102 |
| D | -0.604574 | 0.487248 | 0.017023 | 1.000000 | 0.934396 | 0.681660 |
| E | -0.521985 | 0.376735 | 0.055766 | 0.934396 | 1.000000 | 0.647625 |
| F | -0.549244 | 0.540427 | -0.175102 | 0.681660 | 0.647625 | 1.000000 |

通常，我们需要测试我们的模型。`train_test_split` 是 Sklearn 模型选择中的一个函数，用于将数据数组分割成两个子集：训练数据和测试数据。使用此函数，你无需手动划分数据集。你可以通过以下代码使用该函数 `sklearn.model_selection import train_test_split`。默认情况下，Sklearn 的 train_test_split 会为两个子集进行随机划分。但是，你也可以为该操作指定一个随机状态。

这里需要注意，我们需要将 X 和 Y 传递给该函数。X 指的是特征，而 Y 指的是数据集的目标变量。

```
Y_POSITION = 5
model_1_features = [i for i in range(0, Y_POSITION)]
X = df.iloc[:, model_1_features]
Y = df.iloc[:, Y_POSITION]
# create model
X_train, X_test, y_train, y_test = train_test_split(X, Y, test_size=0.20, random_state=2020)
```

## 10.1 线性回归

线性回归是一种基本的预测分析技术，它使用历史数据来预测输出变量。它因其易于理解且能用通俗语言解释而广泛应用于预测建模。

其基本思想是，如果我们能为观测数据拟合一个线性回归模型，那么我们就可以使用该模型来预测任何未来的值。例如，假设我们从历史数据中发现，房屋的价格（P）与其大小（S）呈线性关系——事实上，我们发现房屋的价格恰好是其大小的90倍。方程将如下所示：P = 90*S

有了这个模型，我们就可以预测任何房屋的成本。如果我们有一栋1500平方英尺的房子，我们可以计算出它的价格为：P = 90*1500 = $135,000

线性回归模型中有两种变量：

- 输入或预测变量是帮助预测输出变量值的变量。通常称为 X。
- 输出变量是我们想要预测的变量。通常称为 Y。

为了使用线性回归估计 Y，我们假设方程为：$Y_e = \alpha + \beta X$，其中 $Y_e$ 是基于我们的线性方程对 Y 的估计或预测值。我们的目标是找到参数 $\alpha$ 和 $\beta$ 的统计显著值，以最小化 Y 和 $Y_e$ 之间的差异。如果我们能够确定这两个参数的最佳值，那么我们将得到最佳拟合线，给定 X 的值，我们就可以用它来预测 Y 的值。那么，我们如何估计 $\alpha$ 和 $\beta$ 呢？我们可以使用一种称为普通最小二乘法的方法。

![](img/fe95169249cfa7d2485028a094921a0b_175_0.png)

最小二乘法的目标是找到 $\alpha$ 和 $\beta$ 的值，使 Y 和 $Y_e$ 之间差值的平方和最小。我们不会在本书中深入探讨最小二乘法的数学原理。

这里，我们注意到当 E 增加 1 时，我们的 Y 增加 0.175399。同样，当 C 增加 1 时，我们的 Y 减少 0.044160。

```
#Model 1 : linear regression

model1 = linear_model.LinearRegression()
model1.fit(X_train, y_train)
y_pred_train1 = model1.predict(X_train)
print("Regression")
print("=============================")
RMSE_train1 = mean_squared_error(y_train, y_pred_train1)

print("Regression Train set: RMSE {}".format(RMSE_train1))
```

```
print("========================================")
y_pred1 = model1.predict(X_test)
RMSE_test1 = mean_squared_error(y_test, y_pred1)
print("Regression Test set: RMSE {}".format(RMSE_test1))
print("========================================")

coef_dict = {}
for coef, feat in zip(model1.coef_, model_1_features):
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

## 10.2 决策树回归

决策树是通过向数据提出一系列问题来得出估计值，每个问题都缩小了我们可能的取值范围，直到模型足够确信可以做出单一预测。问题的顺序及其内容由模型确定。此外，所提出的问题都是是非题形式。

这有点难以理解，因为它不是人类自然的思维方式，也许展示这种差异的最佳方法是创建一个真实的决策树。在上述问题中，x1 和 x2 是两个特征，我们通过提出是非题来对目标变量 y 进行预测。

进行战略性分裂的决策极大地影响了树的准确性。分类树和回归树的决策标准不同。决策树回归通常使用均方误差（MSE）来决定将一个节点分裂成两个或多个子节点。假设我们正在构建一棵二叉树；算法将首先选择一个值，并将数据分成两个子集。对于每个子集，它将分别计算 MSE。树会选择产生最小 MSE 值的那个值。

让我们更详细地研究决策树回归器如何决定分裂。创建树的第一步是创建第一个二元决策。你将如何做？

![](img/fe95169249cfa7d2485028a094921a0b_177_0.png)

1. 我们需要选择一个变量和一个分裂值，使得两个组彼此尽可能不同。
2. 对于每个变量，对于该变量的每个可能值，看看它是否更好。
3. 取两个新节点的加权平均值（mse*num_samples）。

总结一下，我们现在有：

- 一个代表分裂好坏的数字，它是创建的两个组的均方误差的加权平均值。
- 一种找到最佳分裂的方法，即尝试每个变量并尝试该变量的每个可能值，看看哪个变量和哪个值能给我们带来最佳分数的分裂。

决策树回归器的训练将在满足某些停止条件时停止：

1. 当你达到请求的限制时（例如：max_depth）。
2. 当你的叶节点中只有一个项目时（无法进一步分裂，训练集的 MSE 将为零，但对于任何其他集合都会过拟合——这不是一个有用的模型）。

```
#Model 2 decision tree
model2 = tree.DecisionTreeRegressor()
model2.fit(X_train, y_train)
print("Decision Tree")
print("=============================")
y_pred_train2 = model2.predict(X_train)
RMSE_train2 = mean_squared_error(y_train, y_pred_train2)
print("Decision Tree Train set: RMSE {}".format(RMSE_train2))
print("=============================")
```

```
y_pred_test2 = model2.predict(X_test)
RMSE_test2 = mean_squared_error(y_test, y_pred_test2)
print("Decision Tree Test set: RMSE {}".format(RMSE_test2))
print("=============================")
```

```
Decision Tree
=============================
Decision Tree Train set: RMSE 1.4739259778473743e-36
=============================
Decision Tree Test set: RMSE 0.008496
=============================
```

## 10.3 随机森林

什么是随机森林？它与决策树有何不同？
随机森林背后的基本概念是一个简单但强大的理念——群体的智慧。用数据科学的术语来说，随机森林模型之所以如此有效，是因为：大量相对不相关的模型（树）作为一个委员会运作，将优于任何单个组成模型。

模型之间的低相关性是关键。就像低相关性的投资（如股票和债券）组合在一起形成一个大于其各部分之和的投资组合一样，不相关的模型可以产生比任何单个预测更准确的集成预测。这种奇妙效果的原因是，这些树相互保护，免受各自错误的影响（只要它们不总是都朝同一个方向出错）。虽然有些树可能是错误的，但许多其他树是正确的，因此作为一个整体，树能够朝着正确的方向移动。因此，随机森林表现良好的先决条件是：

1. 我们的特征中需要有一些实际的信号，以便使用这些特征构建的模型比随机猜测表现更好。
2. 单个树所做的预测（因此也是错误）彼此之间需要具有低相关性。

那么，随机森林如何确保每个单独树的行为与模型中任何其他树的行为不太相关呢？它使用以下两种方法：

1. Bagging（自助聚合）——决策树对其训练数据非常敏感——训练集的微小变化可能导致树结构的显著不同。随机森林利用这一点，允许每个单独的树从数据集中进行有放回的随机抽样，从而产生不同的树。这个过程被称为 bagging。

## 2. 特征随机性

在普通的决策树中，当需要分裂一个节点时，我们会考虑所有可能的特征，并选择能使左节点和右节点中的观测值分离度最大的那个特征。相比之下，随机森林中的每棵树只能从随机的特征子集中进行选择。这迫使模型中的树之间产生更多的差异，最终导致树之间的相关性降低，多样性增加。

由于随机森林实际上是决策树的集合，这使得该算法在实时预测时速度较慢且效率较低。通常，随机森林的训练速度可能很快，但一旦训练完成，进行预测却相当缓慢。这是因为它必须在每棵单独的树上运行预测，然后对它们的预测结果取平均值以生成最终预测。

随机森林中的每棵单独的树都会输出一个类别预测，得票最多的类别就成为我们模型的预测结果。决策树确实存在过拟合问题，而随机森林可以防止过拟合，从而在大多数情况下获得更好的预测效果。

```python
#Model 3 Random Forest
model3 = RandomForestRegressor()
model3.fit(X_train, y_train)
print("Random Forest Regressor")
print("=================================")
y_pred_train3 = model3.predict(X_train)
RMSE_train3 = mean_squared_error(y_train,y_pred_train3)
print("Random Forest Regressor TrainSet: RMSE {}".format(RMSE_train3))
print("=================================")
y_pred_test3 = model3.predict(X_test)
RMSE_test3 = mean_squared_error(y_test,y_pred_test3)
print("Random Forest Regressor TestSet: RMSE {}".format(RMSE_test3))
print("=================================")
```

```
Random Forest Regressor
=================================
Random Forest Regressor TrainSet: RMSE 0.0004964972448979589
=================================
Random Forest Regressor TestSet: RMSE 0.004843255999999997
=================================
```

## 10.4 神经网络

神经网络是我们对大脑的表征：神经元相互连接，形成一个网络。一个简单的信息在成为实际动作（如“移动手去拿起这支铅笔”）之前，会在许多神经元中传递。

一个完整神经网络的操作很直接：输入变量作为输入（例如，如果神经网络需要识别图像内容，输入就是一张图像），经过一些计算后，返回一个输出（例如，图像是猫的概率）。

![](img/fe95169249cfa7d2485028a094921a0b_180_0.png)

当向神经网络提供一个输入时，它会返回一个输出。在第一次尝试时，它无法自行得到正确的输出（除非运气好），这就是为什么在学习阶段，每个输入都附带其标签，解释神经网络应该猜出的输出是什么。如果选择正确，实际参数将被保留，并给出下一个输入。然而，如果获得的输出与标签不匹配，则会改变权重。这些是学习阶段唯一可以改变的变量。这个过程可以想象为多个按钮，每次输入猜错时都会被调整到不同的可能性。为了确定修改哪个权重更好，会执行一个称为“反向传播”的特定过程。

以下是在Python中创建简单神经网络的代码：
以下代码告诉Python向神经网络添加一层64个神经元。我们可以通过添加更多神经元层来堆叠模型，或者简单地增加神经元的数量。这可以看作是增加大脑中的“神经元”数量，从而提高学习能力。

```python
#Model 5: neural network
print("Neural Network")
print("=================================")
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

```
Neural Network
========================================
Neural Network TrainSet: RMSE 0.02496122448979592
========================================
Neural Network TestSet: RMSE 0.032824
========================================
```

## 10.5 如何改进我们的回归模型

### 10.5.1 箱线图

箱线图是一种基于五数概括（“最小值”、第一四分位数（Q1）、中位数、第三四分位数（Q3）和“最大值”）来显示数据分布的标准化方法。它告诉你关于异常值及其数值的信息。它还可以告诉你数据是否对称、数据分组有多紧密，以及数据是否偏斜以及如何偏斜。

![](img/fe95169249cfa7d2485028a094921a0b_181_0.png)

这是一张在箱线图上显示正态分布的图片：

![](img/fe95169249cfa7d2485028a094921a0b_182_0.png)

如图所示，箱线图是可视化数据集的好方法。现在，让我们尝试使用箱线图去除异常值。这可以使用pandas数据框轻松实现。但请注意，数据集必须是数值型的才能这样做。

箱线图的代码：

```python
boxplot = pd.DataFrame(dataset).boxplot()
```

```python
import seaborn as sns
import pandas as pd
boxplot = pd.DataFrame(dataset).boxplot()
```

![](img/fe95169249cfa7d2485028a094921a0b_183_0.png)

如图所示，第0列中存在异常值，这些值是极大或极小的值。这会使我们的数据集产生偏差。数据集中存在异常值的一个后果是，我们的模型无法学习到正确的参数。因此，这会导致预测效果变差。

### 10.5.2 移除异常值

以下代码移除了超过第99百分位数的异常值。接下来，让我们将其应用于低于第1百分位数的值。

```python
quantile99 = df.iloc[:,0].quantile(0.99)
df1 = df[df.iloc[:,0] < quantile99]
df1.boxplot()
```

```
<matplotlib.axes._subplots.AxesSubplot at 0x1af88e4f108>
```

这里，我们已成功从数据中移除了异常值。

```python
quantile1 = df.iloc[:,0].quantile(0.01)
quantile99 = df.iloc[:,0].quantile(0.99)
df2 = df[(df.iloc[:,0] > quantile1) & (df.iloc[:,0] < quantile99)]
df2.boxplot()
```

```
<matplotlib.axes._subplots.AxesSubplot at 0x1af8c38d308>
```

```python
df2.shape
```

![](img/fe95169249cfa7d2485028a094921a0b_184_0.png)

![](img/fe95169249cfa7d2485028a094921a0b_184_1.png)

```
(118, 6)
```

### 10.5.3 移除缺失值

要删除所有包含NaN值的行，你可以使用：

```python
df.dropna()
```

```python
df1 = df1.dropna()
```

## 10.6 特征重要性

除了数据清洗，我们还可以应用我们认为重要的变量。一种方法是通过随机森林树的特征重要性。在许多用例中，拥有一个准确且可解释的模型同样重要。通常，除了想知道模型的房价预测是多少，我们还想知道为什么它这么高/这么低，以及哪些特征在预测中最为重要。另一个例子可能是预测客户流失——拥有一个能成功预测哪些客户容易流失的模型非常好，但识别哪些变量重要可以帮助我们及早发现，甚至可能改进产品/服务。

了解机器学习模型指示的特征重要性可以从多个方面使你受益，例如：

- 1. 通过更好地理解模型的逻辑，你不仅可以验证其正确性，还可以通过只关注重要变量来改进模型。
- 2. 上述可用于变量选择——你可以移除那些不那么显著且具有相似或更好性能的变量，从而大大缩短训练时间。
- 3. 在某些业务场景中，为了可解释性而牺牲一些准确性是有意义的。例如，当银行拒绝贷款申请时，它必须有一个决策依据，这个依据也可以呈现给客户。

我们可以使用以下代码获取特征重要性：

```python
importances = RF.feature_importances_
```

然后，我们可以对特征重要性进行排序以进行排名和索引。

```python
indices = numpy.argsort(importances)[::-1]
```

```python
import numpy
RF = model3
importances = RF.feature_importances_
std = numpy.std([tree.feature_importances_ for tree in RF.estimators_],axis=0)
indices = numpy.argsort(importances)[::-1]

# Print the feature ranking
print("Feature ranking:")

for f in range(X.shape[1]):
    print("%d. feature (Column index) %s (%f)" % (f + 1, indices[f], importances[indices[f]]))
```

## 10.7 示例代码

特征重要性排序：
1. 特征（列索引）3 (0.346682)
2. 特征（列索引）1 (0.217437)
3. 特征（列索引）0 (0.174081)
4. 特征（列索引）4 (0.172636)
5. 特征（列索引）2 (0.089163)

让我们使用前3个特征重新训练另一个模型。这里，我们训练模型所用的时间更短，但由于特征数量减少，RMSE并未受到影响。

```python
indices_top3 = indices[:3]
print(indices_top3)
dataset=df
df = pd.DataFrame(df)

Y_position = 5
TOP_N_FEATURE = 3

X = dataset.iloc[:,indices_top3]
Y = dataset.iloc[:,Y_position]
# create model
X_train, X_test, y_train, y_test = train_test_split(X, Y, test_size=0.20, random_state=2020)
#Model 1 : linear regression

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

```python
import pandas as pd

df=pd.read_csv("C:/Users/User/Dropbox/TT Library/AI Model/Python/Treynor (Regression).csv")
print(df)
```

```python
df=df.dropna()
print(df)
```

```python
# Split X, Y

X=df.iloc[:,0:len(df.columns)-1]
Y=df.iloc[:,len(df.columns)-1]

print(X)
print(Y)
```

```python
#split train test

from sklearn.model_selection import train_test_split

X_train, X_test, Y_train, Y_test = train_test_split(X, Y, test_size=0.3)
```

```python
print(X_train)
print(X_test)
print(Y_train)
print(Y_test)
```

```python
from sklearn import linear_model
from sklearn.metrics import mean_squared_error

model=linear_model.LinearRegression()
model.fit(X_train, Y_train)
pred=model.predict(X_train)
print(mean_squared_error(pred, Y_train))

pred=model.predict(X_test)
print(mean_squared_error(pred, Y_test))
```

```python
model= linear_model.Ridge()
model.fit(X_train, Y_train)
pred=model.predict(X_train)
print(mean_squared_error(pred, Y_train))

pred=model.predict(X_test)
print(mean_squared_error(pred, Y_test))
```

```python
model= linear_model.Lasso()
model.fit(X_train, Y_train)
pred=model.predict(X_train)
print(mean_squared_error(pred, Y_train))

pred=model.predict(X_test)
print(mean_squared_error(pred, Y_test))
```

```python
from sklearn import tree

model=tree.DecisionTreeRegressor()
model.fit(X_train, Y_train)
pred=model.predict(X_train)
print(mean_squared_error(pred, Y_train))

pred=model.predict(X_test)
print(mean_squared_error(pred, Y_test))
```

# 第11章
## 分类

**摘要** 通常，分类是关于预测一个标签，而回归通常用于预测一个数量。分类模型近似一个从输入到输出的映射函数，以产生一个类别或分类。对于二元分类问题，使用逻辑回归而不是线性回归。它产生一个介于0到1之间的值，可以解释为事件发生的概率。决策树、随机森林和神经网络也可以用于分类任务，类似于回归。支持向量机计算一个超平面，以最大化类别之间的距离。朴素贝叶斯基于独立性假设，使用贝叶斯定理来预测类别。同样，数据处理技术也可以进一步提高分类性能。

**学习成果：**

- 了解分类和回归之间的区别。能够区分分类和回归问题。
- 学习并应用使用sklearn和keras进行分类任务的基本模型。
- 学习数据处理技术以获得更好的分类结果。

我们之前已经学习了回归。现在，让我们来看看分类。从根本上说，分类是关于预测一个标签，而回归是关于预测一个数量。

分类预测建模是近似一个从输入变量（X）到离散输出变量（y）的映射函数（f）的任务。输出变量通常被称为标签或类别。映射函数为给定的观测值预测类别或分类。

例如，一封电子邮件文本可以被分类为属于两个类别之一：“垃圾邮件”和“非垃圾邮件”。分类可以具有实值或离散的输入变量。

以下是不同类型的分类问题：

- 具有两个类别的问题通常称为二类或二元分类问题。
- 具有两个以上类别的问题通常称为多类分类问题。
- 一个样本被分配多个类别的问题称为多标签分类问题。

分类模型通常预测一个连续值作为给定样本属于每个输出类别的概率。这些概率可以被解释为给定样本属于每个类别的可能性或置信度。预测概率可以通过选择具有最高概率的类别标签转换为类别值。

例如，一个特定的电子邮件文本可能被分配为“垃圾邮件”的概率为0.1，为“非垃圾邮件”的概率为0.9。我们可以通过选择“非垃圾邮件”标签（因为它具有最高的预测可能性）将这些概率转换为类别标签。

有许多方法可以评估分类预测模型的能力，但最常见的可能是计算分类准确率。

分类准确率是正确分类的样本数占所有预测总数的百分比。

例如，如果一个分类预测模型进行了5次预测，其中3次正确，2次错误，那么仅基于这些预测的模型分类准确率将是

```
accuracy = correct predictions / total predictions * 100
accuracy = 3 / 5 * 100
accuracy = 60%
```

能够学习分类预测模型的算法称为分类算法。

数据集：“Diabetes (Edited).csv”

你可以从这个链接获取数据集 https://www.dropbox.com/s/ggxo241uog06yhj/Diabetes%20%28Edited%29.csv?dl=0

此外，你可以在google colab中运行以下代码来下载数据集：

```python
!wget https://www.dropbox.com/s/ggxo241uog06yhj/Diabetes%20%28Edited%29.csv?dl=0 -O --quiet "Diabetes (Edited).csv"
```

```python
from keras.models import Sequential
from keras.layers import Dense, Dropout
from sklearn.metrics import classification_report, confusion_matrix
from sklearn.model_selection import train_test_split
import numpy
from sklearn import linear_model
from sklearn import preprocessing
```

```python
from sklearn import tree
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
import pandas as pd
import csv
```

首先，我们将处理数据预处理。对于数值数据，我们通常通过缩放来预处理数据。在我们的例子中，我们应用标准缩放器，这是一种流行的预处理技术。

标准化是一种通过移除每个特征的均值来中心化数据，然后通过除以（非恒定）特征的标准差来缩放数据的转换。标准化后，均值将为零，标准差为一。

标准化可以显著提高模型的性能。例如，学习算法目标函数中使用的许多元素假设所有特征都以零为中心，并且具有相同数量级的方差。如果一个特征的方差比其他特征大几个数量级，它可能会主导目标函数，使估计器无法像预期那样从其他特征中正确学习。

以下是进行缩放的代码：

```python
scaler = preprocessing.StandardScaler().fit(X_train)
scaled_X_train = scaler.transform(X_train)
scaled_X_test = scaler.transform(X_test)
```

注意，我们使用在X_train上拟合的缩放器来转换X_test中的值。这是为了确保我们的模型不会从测试数据中学习。通常，我们会在应用缩放之前分割数据。在完整数据集上进行缩放是不好的做法。

除了标准缩放，我们还可以使用其他缩放器，例如MinMaxScalar。feature_range指的是缩放后的最高和最低值。默认情况下，“feature_range”是-1到1。然而，这个范围可能被证明太小，因为我们的变量的变化将被压缩到最大-1到1。

```python
from sklearn.preprocessing import MinMaxScaler
scaler = MinMaxScaler(feature_range=(-3,3))
scaled_X_train = scaler.transform(X_train)
scaled_X_test = scaler.transform(X_test)
```

```python
Y_position = 8

# fix random seed for reproducibility
numpy.random.seed(7)

df = pd.read_csv('Diabetes (Edited).csv')
print(df)
# summary statistics
```

print(df.describe())

X = df.iloc[:,0:Y_position]
Y = df.iloc[:,Y_position]

# 创建模型
X_train, X_test, y_train, y_test = train_test_split(X, Y, test_size=0.40, random_state=2020)

# 缩放到大约 -2 到 2 (Z)
scaler = preprocessing.StandardScaler().fit(X_train)
scaled_X_train = scaler.transform(X_train)
scaled_X_test = scaler.transform(X_test)

| | A | B | C | D | E | F | G | H | I |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 6 | 148 | 72 | 35 | 0 | 33.6 | 0.627 | 50 | 1 |
| 1 | 1 | 85 | 66 | 29 | 0 | 26.6 | 0.351 | 31 | 0 |
| 2 | 8 | 183 | 64 | 0 | 0 | 23.3 | 0.672 | 32 | 1 |
| 3 | 1 | 89 | 66 | 23 | 94 | 28.1 | 0.167 | 21 | 0 |
| 4 | 0 | 137 | 40 | 35 | 168 | 43.1 | 2.288 | 33 | 1 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 763 | 10 | 101 | 76 | 48 | 180 | 32.9 | 0.171 | 63 | 0 |
| 764 | 2 | 122 | 70 | 27 | 0 | 36.8 | 0.340 | 27 | 0 |
| 765 | 5 | 121 | 72 | 23 | 112 | 26.2 | 0.245 | 30 | 0 |
| 766 | 1 | 126 | 60 | 0 | 0 | 30.1 | 0.349 | 47 | 1 |
| 767 | 1 | 93 | 70 | 31 | 0 | 30.4 | 0.315 | 23 | 0 |

[768 行 x 9 列]

| | A | B | C | D | E | F | G | H | I |
|---|---|---|---|---|---|---|---|---|---|
| count | 768.000000 | 768.000000 | 768.000000 | 768.000000 | 768.000000 | 768.000000 | 768.000000 | 768.000000 | 768.000000 |
| mean | 3.845052 | 120.894531 | 69.105469 | 20.536458 | 79.799479 | 31.992578 | 0.471876 | 33.240885 | 0.348958 |
| std | 3.369578 | 31.972618 | 19.355807 | 15.952218 | 115.244002 | 7.884160 | 0.331329 | 11.760232 | 0.476951 |
| min | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.076000 | 21.000000 | 0.000000 |
| 25% | 1.000000 | 99.000000 | 62.000000 | 0.000000 | 0.000000 | 27.300000 | 0.243750 | 24.000000 | 0.000000 |
| 50% | 3.000000 | 117.000000 | 72.000000 | 23.000000 | 30.000000 | 32.000000 | 0.372500 | 29.000000 | 0.000000 |
| 75% | 6.000000 | 140.250000 | 80.000000 | 32.000000 | 127.000000 | 36.600000 | 0.626250 | 38.000000 | 1.000000 |
| max | 17.000000 | 199.000000 | 122.000000 | 99.000000 | 846.000000 | 67.100000 | 2.420000 | 81.000000 | 1.000000 |

| min | 0.078000 | 21.000000 | 0.000000 |
|---|---|---|---|
| 25% | 0.243750 | 24.000000 | 0.000000 |
| 50% | 0.372500 | 29.000000 | 0.000000 |
| 75% | 0.626250 | 41.000000 | 1.000000 |
| max | 2.420000 | 81.000000 | 1.000000 |

为了减少如回归章节中所见的代码重复，我们可以抽象模型并创建一个函数来帮助我们进行训练和预测。以下是代码的解释：

```
model.fit(scaled_X_train, y_train)
```

我们使用 `scaled_X_train` 训练模型，并提供其标签 `y_train`。

```
y_predicted = model3.predict(scaled_X_test)
```

我们在测试数据上预测模型，并将结果存储在变量 `y_predicted` 中。

```
cm_test = confusion_matrix(y_test, y_pred)
```

我们根据 `y_test` 和 `y_pred` 创建一个混淆矩阵。那么，什么是混淆矩阵呢？

混淆矩阵是一个 N x N 的矩阵，用于评估分类模型的性能，其中 N 是目标类别的数量。该矩阵将实际目标值与模型预测的值进行比较。这让我们能够全面了解分类模型的性能以及它正在犯哪些类型的错误。

-   期望值在侧面：矩阵的每一行对应一个预测类别。
-   预测值在顶部：矩阵的每一列对应一个实际类别。

```
acc_test = (cm_test[0,0] + cm_test[1,1]) / sum(sum(cm_test))
```

最后，这段代码为我们计算准确率。准确率是正确预测的数据点数量占所有数据点数量的比例。更正式地，它被定义为真正例和真负例的数量除以真正例、真负例、假正例和假负例的数量。这些值是混淆矩阵的输出。

在这里，我们假设这是一个二分类问题。对于多分类问题，我强烈建议使用 sklearn 的 accuracy 函数进行计算。

```
def train_and_predict_using_model(model_name="", model=None):
    model.fit(scaled_X_train, y_train)
    y_pred_train = model.predict(scaled_X_train)
    cm_train = confusion_matrix(y_train, y_pred_train)
    print(model_name)
    print("========================================")
    print("训练混淆矩阵: ")
    print(cm_train)
    acc_train = (cm_train[0,0] + cm_train[1,1]) / sum(sum(cm_train))
    print("训练集: 准确率 %.2f%%" % (acc_train*100))
    print("========================================")
    y_pred = model.predict(scaled_X_test)
    cm_test = confusion_matrix(y_test, y_pred)
    print(cm_test)
    acc_test = (cm_test[0,0] + cm_test[1,1]) / sum(sum(cm_test))
    print("测试集: 准确率 %.2f%%" % (acc_test*100))
    print("========================================")
```

## 11.1 逻辑回归

为什么不使用线性回归？
假设我们有一组肿瘤大小与其恶性程度的数据。由于这是一个分类问题，如果我们绘制图表，可以看到所有值都将落在 0 和 1 上。如果我们拟合最佳回归线，并假设阈值为 0.5，我们可以做得相当合理。

![](img/fe95169249cfa7d2485028a094921a0b_194_0.png)

我们可以决定 x 轴上的一个点，从该点开始，其左侧的所有值都被视为负类，其右侧的所有值都被视为正类。
但如果数据中存在一个离群点呢？事情会变得相当混乱。例如，对于 0.5 的阈值，
如果我们拟合最佳回归线，它仍然不足以决定一个可以区分类别的点。它会将一些正类样本放入负类。绿色虚线（决策边界）将恶性肿瘤与良性肿瘤分开，但这条线本应在黄色线的位置，该线清晰地分隔了正负样本。所以仅仅一个离群点

![](img/fe95169249cfa7d2485028a094921a0b_195_0.png)

就扰乱了整个线性回归的预测。这就是逻辑回归发挥作用的地方。

如前所述，为了处理离群点，逻辑回归使用 Sigmoid 函数。对逻辑回归的解释可以从对标准逻辑函数的解释开始。逻辑函数是一个 Sigmoid 函数，它接受任何介于零和一之间的实数值。它定义为

$$\sigma(t) = \frac{e^t}{e^t + 1} = \frac{1}{1 + e^{-t}}$$

如果我们绘制它，图形将是一条 S 曲线。
现在，当逻辑回归模型遇到离群点时，它会处理它。

另一种看待逻辑回归的方式：
考虑我们正在处理一个分类问题，而我们的输出是概率的情况。我们的输出是从 0 到 1，代表事件发生的概率。使用线性回归将导致输出从 1 到无穷大，当映射到 sigmoid 函数时，根据线性回归的输出，它能很好地映射到 0 到 1 之间。

```
# https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html
linear_classifier = linear_model.LogisticRegression(random_state=123)
linear_classifier.fit(scaled_X_train, y_train)
```

![](img/fe95169249cfa7d2485028a094921a0b_196_0.png)

![](img/fe95169249cfa7d2485028a094921a0b_196_1.png)

![](img/fe95169249cfa7d2485028a094921a0b_196_2.png)

![](img/fe95169249cfa7d2485028a094921a0b_197_0.png)

(接上一页)

```
python
y_pred_train1 = linear_classifier.predict(scaled_X_train)
cm1_train = confusion_matrix(y_train, y_pred_train1)
print("回归")
print("============================")
print(cm1_train)
acc_train1 = (cm1_train[0,0] + cm1_train[1,1]) / sum(sum(cm1_train))
print("回归 训练集: 准确率 %.2f%%" % (acc_train1*100))
print("============================")
y_pred1 = linear_classifier.predict(scaled_X_test)
cm1 = confusion_matrix(y_test, y_pred1)
print(cm1)
acc1 = (cm1[0,0] + cm1[1,1]) / sum(sum(cm1))
print("回归 测试集: 准确率 %.2f%%" % (acc1*100))
print("============================")
```

```
回归
============================
[[274  31]
 [ 62  93]]
回归 训练集: 准确率 79.78%
============================
[[172  23]
 [ 53  60]]
回归 测试集: 准确率 75.32%
============================
```

示例结果：

```
====================================
[[274  31]
 [ 62  93]]
回归训练集：准确率 79.78%
====================================
```

```
[[274  31]
 [ 62  93]]
```

这是一个用Python表示的混淆矩阵示例。

- 274 表示实际类别为真且预测类别为真。
- 31 表示实际类别为真但预测类别为假。
- 62 表示实际类别为假但预测类别为真。
- 93 表示实际类别为假且预测类别为假。

## 对我们代码的改进

还记得我们编写了一个辅助函数来帮助我们捕获训练模型、预测输出以及打印训练和测试准确率及混淆矩阵的逻辑吗？让我们在这里使用它！

```
train_and_predict_using_model('Logistic Regression', linear_classifier)
```

```
Logistic Regression
====================================
训练混淆矩阵：
[[274  31]
 [ 62  93]]
训练集：准确率 79.78%
====================================
[[172  23]
 [ 53  60]]
测试集：准确率 75.32%
====================================
```

我们成功地将多行代码缩减为一个简洁的函数调用。这在代码维护和代码变更方面是一个巨大的改进。如果我们需要更改任何代码，只需将其应用到我们的 `train_and_predict_using_model` 函数即可。

## 11.2 决策树与随机森林

决策树和随机森林背后的代码和直觉与回归模型类似。因此，我们将不会深入探讨这两个模型。

代码如下：

```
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
====================================
训练混淆矩阵：
[[274  31]
 [ 62  93]]
训练集：准确率 79.78%
====================================
[[172  23]
 [ 53  60]]
测试集：准确率 75.32%
====================================


Random Forest Classifier
====================================
训练混淆矩阵：
[[290  15]
 [ 96  59]]
训练集：准确率 75.87%
====================================
[[184  11]
 [ 80  33]]
测试集：准确率 70.45%
====================================
```

## 11.3 神经网络

最后，我们来看神经网络。与逻辑回归类似，我们需要将输出从负无穷到正无穷映射到0到1。这里，我们将需要添加一个带有sigmoid激活函数的Dense层。对于多分类问题，我们应该使用softmax激活函数。

```
model.add(Dense(1, activation='sigmoid'))
```

这里，我们添加了最后一层，映射到sigmoid函数。注意，这一层有1个神经元，因为我们希望得到1个预测结果。对于多分类问题，这可能不同，我们应该始终查阅文档。

```
model.compile(loss='binary_crossentropy', optimizer='Adamax', metrics=['accuracy'])
```

此外，我们需要告诉模型我们需要使用不同的损失函数。这里，对于二分类问题（是/否），binary_crossentropy是合适的选择。对于多分类问题，我们可能需要使用categorical_crossentropy作为损失函数。

```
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

predictions = model.predict(scaled_X_test)

y_pred = (predictions > 0.5)
y_pred = y_pred*1 #convert to 0,1 instead of True False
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

从上面可以看出，训练准确率为71%，这可能是欠拟合的情况。为了改进我们的模型，我们可以增加神经元/层数或增加训练轮次。

```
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
y_pred = y_pred*1 #convert to 0,1 instead of True False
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
====================================
====================================
Neural Network on testset confusion matrix
[[152  43]
 [ 43  70]]
Neural Network on TestSet: Accuracy 72.08%
```

现在，我们的训练准确率达到了99%。然而，测试准确率仍然较低。这可能是因为测试数据集与训练数据集不同，或者是过拟合。对于过拟合，我们将探讨一些正则化技术。目前，添加Dropout层和减少训练轮次就能很好地解决问题。

## 11.4 逻辑回归

- https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html

```
class sklearn.linear_model.LogisticRegression(penalty='l2', *, dual=False, tol=0.0001, C=1.0, fit_intercept=True, intercept_scaling=1, class_weight=None, random_state=None, solver='lbfgs', max_iter=100, multi_class='auto', verbose=0, warm_start=False, n_jobs=None, l1_ratio=None)
```

## 11.5 决策树

- https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html

```
class sklearn.tree.DecisionTreeClassifier(*, criterion='gini', splitter='best', max_depth=None, min_samples_split=2, min_samples_leaf=1, min_weight_fraction_leaf=0.0, max_features=None, random_state=None, max_leaf_nodes=None, min_impurity_decrease=0.0, min_impurity_split=None, class_weight=None, presort='deprecated', ccp_alpha=0.0)
```

## 11.6 特征重要性

```
RF = model13
importances = RF.feature_importances_
std = numpy.std([tree.feature_importances_ for tree in RF.estimators_],
                axis=0)
indices = numpy.argsort(importances)[::-1]

# Print the feature ranking
print("Feature ranking:")

for f in range(X.shape[1]):
    print("%d. feature (Column index) %s (%f)" % (f + 1, indices[f], importances[indices[f]]))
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

```
import seaborn as sns
import pandas as pd
boxplot = pd.DataFrame(dataset).boxplot()
```

## 11.7 移除异常值

```
df = pd.DataFrame(dataset)
quantile = df[4].quantile(0.99)
df1 = df[df[4] < quantile]
df.shape, df1.shape
```

```
((768, 9), (760, 9))
```

```
df1 = df1.dropna()
```

## 11.8 使用前3个特征

```python
indices_top3 = indices[:3]
print(indices_top3)

# 为可重复性固定随机种子
numpy.random.seed(7)
# 加载皮马印第安人数据集
dataset = numpy.loadtxt("Diabetes (Edited).csv", delimiter=",")

df = pd.DataFrame(dataset)

Y_position = 8
TOP_N_FEATURE = 3

X = dataset[:,indices_top3]
Y = dataset[:,Y_position]
# 创建模型
X_train, X_test, y_train, y_test = train_test_split(X, Y, test_size=0.20, random_state=2020)

# 缩放到大约 -2 到 2 (Z)
scaler = preprocessing.StandardScaler().fit(X_train)
scaled_X_train = scaler.transform(X_train)
scaled_X_test = scaler.transform(X_test)

# 模型1：线性回归
#https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html
#class sklearn.linear_model.LogisticRegression(penalty='l2', *, dual=False, tol=0.0001, C=1.0, fit_intercept=True, intercept_scaling=1, class_weight=None, random_state=None, solver='lbfgs', max_iter=100, multi_class='auto', verbose=0, warm_start=False, n_jobs=None, l1_ratio=None)

linear_classifier = linear_model.LogisticRegression(random_state=123)
linear_classifier.fit(scaled_X_train, y_train)
y_pred_train1 = linear_classifier.predict(scaled_X_train)
cm1_train = confusion_matrix(y_train,y_pred_train1)
print("回归")
print("================================")
print(cm1_train)
acc_train1 = (cm1_train[0,0] + cm1_train[1,1]) / sum(sum(cm1_train))
print("回归训练集：准确率 %.2f%%" % (acc_train1*100))
print("================================")
y_pred1 = linear_classifier.predict(scaled_X_test)
cm1 = confusion_matrix(y_test,y_pred1)
print(cm1)
acc1 = (cm1[0,0] + cm1[1,1]) / sum(sum(cm1))
print("回归测试集：准确率 %.2f%%" % (acc1*100))
print("================================")
print("================================")
print("================================")


# 模型2：决策树
#https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html
#class sklearn.tree.DecisionTreeClassifier(*, criterion='gini', splitter='best', max_depth=None, min_samples_split=2, min_samples_leaf=1, min_weight_fraction_leaf=0.0, max_features=None, random_state=None, max_leaf_nodes=None, min_impurity_decrease=0.0, min_impurity_split=None, class_weight=None, presort='deprecated', ccp_alpha=0.0)

clf = tree.DecisionTreeClassifier()
clf = clf.fit(scaled_X_train, y_train)
y_pred_train2 = clf.predict(scaled_X_train)
cm2_train = confusion_matrix(y_train,y_pred_train2)
print("决策树")
print("================================")
print(cm2_train)
acc_train2 = (cm2_train[0,0] + cm2_train[1,1]) / sum(sum(cm2_train))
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

# 模型3：随机森林
#https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html
#class sklearn.ensemble.RandomForestClassifier(n_estimators=100, *, criterion='gini', max_depth=None,
#min_samples_split=2, min_samples_leaf=1, min_weight_fraction_leaf=0.0, max_features='auto',
#max_leaf_nodes=None, min_impurity_decrease=0.0, min_impurity_split=None, bootstrap=True, oob_score=False,
#n_jobs=None, random_state=None, verbose=0, warm_start=False, class_weight=None, ccp_alpha=0.0, max_samples=None) [source]

model3 = RandomForestClassifier(n_estimators=100, max_depth=2, random_state=0)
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

print("========================================")

# 模型4：XGBoost

print("Xgboost")
print("========================================")
#class sklearn.ensemble.GradientBoostingClassifier(*, loss='deviance', learning_rate=0.1, n_estimators=100,
#subsample=1.0, criterion='friedman_mse', min_samples_split=2, min_samples_leaf=1, min_weight_fraction_leaf=0.0,
#max_depth=3, min_impurity_decrease=0.0, min_impurity_split=None, init=None, random_state=None, max_features=None,
#verbose=0, max_leaf_nodes=None, warm_start=False, presort='deprecated', validation_fraction=0.1,
#n_iter_no_change=None, tol=0.0001, ccp_alpha=0.0)[source]
#https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.GradientBoostingClassifier.html

model4 = GradientBoostingClassifier(random_state=0)
model4.fit(scaled_X_train, y_train)
y_pred_train4 = model4.predict(scaled_X_train)
cm4_train = confusion_matrix(y_train,y_pred_train4)
print(cm4_train)
acc_train4 = (cm4_train[0,0] + cm4_train[1,1]) / sum(sum(cm4_train))
print("Xgboost训练集：准确率 %.2f%%" % (acc_train4*100))
predictions = model4.predict(scaled_X_test)
y_pred4 = (predictions > 0.5)
y_pred4 =y_pred4*1 # 转换为0,1而不是True False
cm4 = confusion_matrix(y_test, y_pred4)
print("========================================")
print("Xgboost在测试集上的混淆矩阵")
print(cm4)
acc4 = (cm4[0,0] + cm4[1,1]) / sum(sum(cm4))
print("Xgboost在测试集上：准确率 %.2f%%" % (acc4*100))
print("========================================")

# 模型5：神经网络
#https://www.tensorflow.org/guide/keras/train_and_evaluate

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
y_pred5 = y_pred5*1 # 转换为0,1而不是True False
cm5 = confusion_matrix(y_test, y_pred5)
print("========================================")
print("========================================")
print("神经网络在测试集上的混淆矩阵")
print(cm5)

## 从混淆矩阵获取准确率
## 位置0,0和1,1是正确的预测
acc5 = (cm5[0,0] + cm5[1,1]) / sum(sum(cm5))
print("神经网络在测试集上：准确率 %.2f%%" % (acc5*100))
```

```
[1 7 0]
回归
========================================
[[361  46]
 [105 102]]
回归训练集：准确率 75.41%
========================================
[[82 11]
 [30 31]]
回归测试集：准确率 73.38%
========================================
========================================
========================================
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
```

# 随机森林

```
[[377  30]
 [128  79]]
随机森林 训练集：准确率 74.27%
```

```
[[87   6]
 [40  21]]
随机森林 测试集：准确率 70.13%
```

## Xgboost

```
[[389  18]
 [ 58 149]]
Xgboost 训练集：准确率 87.62%
```

```
Xgboost 在测试集上的混淆矩阵
[[80 13]
 [29 32]]
Xgboost 在测试集上的准确率：72.73%
```

```
20/20 [==============================] - 0s 1ms/step - loss: 0.5480 - accuracy: 0.7671
神经网络 训练集：
准确率：76.71%
```

```
神经网络 在测试集上的混淆矩阵
[[81 12]
 [29 32]]
神经网络 在测试集上的准确率：73.38%
```

# 11.9 支持向量机

```python
from sklearn import svm

clf = svm.SVC()
train_and_predict_using_model("SVM (Classifier)", clf)
```

```
SVM (Classifier)
==============================
训练混淆矩阵：
[[361  46]
 [101 106]]
训练集：准确率 76.06%
========================================
[[84  9]
 [31 30]]
测试集：准确率 74.03%
========================================
```

## 11.9.1 重要超参数

对于支持向量机，以下是一些需要注意的重要参数：

**核函数**
核函数通常将训练数据集进行变换，使得非线性决策面能够被转换为更高维空间中的线性方程。一些可能的参数如下：

- 径向基函数
- 多项式
- Sigmoid

以下是径向基函数核的示例使用。

![](img/fe95169249cfa7d2485028a094921a0b_210_0.png)

另一个重要参数是`class_weight`。这里，它主要用于不平衡数据集。

```python
rbf_svc = svm.SVC(kernel='rbf')
train_and_predict_using_model("SVM (RBF kernel)", rbf_svc)
```

```
SVM (RBF kernel)
========================================
训练混淆矩阵：
[[361  46]
 [101 106]]
训练集：准确率 76.06%
========================================
[[84  9]
 [31 30]]
测试集：准确率 74.03%
========================================
```

```python
rbf_svc = svm.SVC(kernel='poly')
train_and_predict_using_model("SVM (polynomial kernel)", rbf_svc)
```

```
SVM (polynomial kernel)
========================================
训练混淆矩阵：
[[393  14]
 [148  59]]
训练集：准确率 73.62%
========================================
[[89  4]
 [47 14]]
测试集：准确率 66.88%
========================================
```

```python
rbf_svc = svm.SVC(kernel='sigmoid')
train_and_predict_using_model("SVM (sigmoid kernel)", rbf_svc)
```

```
SVM (sigmoid kernel)
========================================
训练混淆矩阵：
[[320  87]
 [112  95]]
训练集：准确率 67.59%
========================================
[[68 25]
 [35 26]]
测试集：准确率 61.04%
========================================
```

```python
# 使用加权类别拟合模型并获取分离超平面
wclf = svm.SVC(kernel='linear', class_weight={1:2})
train_and_predict_using_model('SVM uneven class weight', wclf)
```

```
SVM uneven class weight
========================================
训练混淆矩阵：
[[316  91]
 [ 75 132]]
训练集：准确率 72.96%
========================================
[[71 22]
 [18 43]]
测试集：准确率 74.03%
========================================
```

# 11.10 朴素贝叶斯

这是一种基于贝叶斯定理的分类技术，假设预测变量之间相互独立。简单来说，朴素贝叶斯分类器假设一个类中某个特定特征的存在与任何其他特征的存在无关。

例如，一个水果如果它是红色的、圆形的、直径约3英寸，就可能被认为是苹果。即使这些特征相互依赖或依赖于其他特征的存在，所有这些属性都独立地贡献了这个水果是苹果的概率，这就是它被称为“朴素”的原因。

朴素贝叶斯模型易于构建，对于非常大的数据集特别有用。除了简单性，朴素贝叶斯已知甚至能超越高度复杂的分类方法。

贝叶斯定理提供了一种从 P(c)、P(x) 和 P(x|c) 计算后验概率 P(c|x) 的方法。

![](img/fe95169249cfa7d2485028a094921a0b_212_0.png)

$A, B$ = 事件
$P(A|B)$ = 在B为真的条件下A的概率
$P(B|A)$ = 在A为真的条件下B的概率
$P(A), P(B)$ = A和B的独立概率

```python
from sklearn.naive_bayes import GaussianNB

# 最大似然估计

gnb = GaussianNB()
train_and_predict_using_model("Naive Bayes", gnb)
```

```
Naive Bayes
==============================
训练混淆矩阵：
[[337  70]
 [ 93 114]]
训练集：准确率 73.45%
==============================
[[78 15]
 [28 33]]
测试集：准确率 72.08%
==============================
```

```python
import numpy as np
from sklearn.datasets import make_classification
from sklearn.naive_bayes import GaussianNB

X, y = make_classification(n_samples=1000, weights=[0.1, 0.9])
# 你的GNB估计器
gnb = GaussianNB()
gnb.fit(X, y)

print("模型先验概率 {} 接近你定义的先验概率 {}".format(gnb.class_prior_, [0.1,0.9]))
```

```
模型先验概率 [0.105 0.895] 接近你定义的先验概率 [0.1, 0.9]
```

## 11.11 示例代码

```python
import pandas as pd

df=pd.read_csv("C:/Users/User/Dropbox/TT Library/AI Model/Python/Treynor (Classification).csv")

print(df)

df=df.dropna()
print(df)
```

```python
for i in df.columns:
    df=df[pd.to_numeric(df[i], errors='coerce').notnull()]
# 转换为数值型，无法转换的变为NaN，然后移除NaN
print(df)
```

```python
import seaborn as sns

sns.barplot(x="Class", y="size_type", data=df)
```

```python
import matplotlib.pyplot as plt

df.hist()
plt.show()
```

```python
sns.barplot(x="Class", y= "Blend", data=df)
```

```python
import numpy as np
from scipy import stats

print(df)
z_scores = stats.zscore(df.astype(np.float))
print(z_scores)
abs_z_scores = np.abs(z_scores)
filtered_entries = (abs_z_scores < 3).all(axis=1)
print(filtered_entries)
df = df[filtered_entries]

print(df)
```

```python
df.describe()
```

```python
df.corr()
```

```python
import seaborn as sns

sns.heatmap(df.corr())
```

```python
# 分割X和Y

X=df.iloc[:,0:len(df.columns)-1]
print(X)
Y=df.iloc[:,len(df.columns)-1]
print(Y)
```

```python
dummy=pd.get_dummies(X["Blend"])
dummy.head()
```

```python
X=X.merge(dummy, left_index=True, right_index=True)
X.head()
```

```python
X=X.drop("Blend", axis="columns")
X.head()
```

```python
# 标准化

X["return_rating"]=stats.zscore(X["return_rating"].astype(np.float))

print(X)
```

```python
# 分割训练集和测试集

from sklearn.model_selection import train_test_split

X_train, X_test, Y_train, Y_test = train_test_split(X, Y, test_size=0.3)
print(X_train)
print(X_test)
print(Y_train)
print(Y_test)
```

```python
from sklearn import linear_model
from sklearn.metrics import confusion_matrix

model = linear_model.LogisticRegression(max_iter=1000)
model.fit(X_train, Y_train)
pred=model.predict(X_train)
cm=confusion_matrix(pred, Y_train)
print(cm)
```

```python
accuracy=(cm[0,0]+cm[1,1])/sum(sum(cm))
print(accuracy)
```

```python
pred=model.predict(X_test)
cm=confusion_matrix(pred, Y_test)
print(cm)
```

```python
accuracy=(cm[0,0]+cm[1,1])/sum(sum(cm))
print(accuracy)
```

```python
import statsmodels.api as sm
logit_model=sm.Logit(Y,X)
result=logit_model.fit()
print(result.summary2())
```

```python
from sklearn.tree import DecisionTreeClassifier

model = DecisionTreeClassifier()
model.fit(X_train, Y_train)
pred=model.predict(X_train)
cm=confusion_matrix(pred, Y_train)
print(cm)
accuracy=(cm[0,0]+cm[1,1])/sum(sum(cm))
print(accuracy)
```

```python
pred=model.predict(X_test)
cm=confusion_matrix(pred, Y_test)
print(cm)
accuracy=(cm[0,0]+cm[1,1])/sum(sum(cm))
print(accuracy)
```

```python
# 随机森林
from sklearn.ensemble import RandomForestClassifier
model=RandomForestClassifier()
model.fit(X_train,Y_train)
Y_predict=model.predict(X_train)
cm=confusion_matrix(Y_train, Y_predict)
print(cm)

accuracy=(cm[0,0]+cm[1,1])/sum(sum(cm))
print(accuracy)
pred=model.predict(X_test)
cm=confusion_matrix(pred, Y_test)
print(cm)
accuracy=(cm[0,0]+cm[1,1])/sum(sum(cm))
print(accuracy)
```

```python
from sklearn.ensemble import GradientBoostingClassifier

model=GradientBoostingClassifier()
model.fit(X_train, Y_train)
pred = model.predict(X_train)
cm=confusion_matrix(Y_train, pred)
print(cm)

accuracy=(cm[0,0]+cm[1,1])/sum(sum(cm))
print(accuracy)
pred=model.predict(X_test)
cm=confusion_matrix(Y_test, pred)
print(cm)

accuracy=(cm[0,0]+cm[1,1])/sum(sum(cm))
print(accuracy)
```

## 11.11 示例代码

```python
from keras.models import Sequential
from keras.layers import Dense, Dropout

model = Sequential()
model.add(Dense(10, input_dim=len(X_train.columns), activation='relu'))
model.add(Dropout(0.2))
model.add(Dense(10, activation="relu"))
model.add(Dropout(0.2))
model.add(Dense(1, activation='sigmoid'))

model.compile(loss='binary_crossentropy', optimizer='Adamax', metrics=['accuracy'])

model.fit(X_train, Y_train, epochs=100, batch_size=10, verbose=0)

score = model.evaluate(X_train, Y_train)
print(score[1])
score = model.evaluate(X_test, Y_test)
print(score[1])

pred = model.predict(X_train)
pred = np.where(pred > 0.5, 1, 0)
cm = confusion_matrix(pred, Y_train)
print(cm)
accuracy = (cm[0, 0] + cm[1, 1]) / sum(sum(cm))
print(accuracy)

pred = model.predict(X_test)
pred = np.where(pred > 0.5, 1, 0)
cm = confusion_matrix(pred, Y_test)
print(cm)
accuracy = (cm[0, 0] + cm[1, 1]) / sum(sum(cm))
print(accuracy)
```

## 第12章
## 聚类

**摘要** 监督算法使用带标签的数据作为输入来开发预测模型。然而，收集到的未标记数据量通常远超带标签的数据量。无监督算法，例如聚类算法，是能够利用这些未标记数据来提取有用见解的算法。一个例子是K均值算法，它将数据聚类成K个不同的簇。将使用肘部法则来选择合适的簇数，以确定K的值。

**学习成果：**

- 理解监督算法与无监督算法之间的区别。
- 学习并应用K均值算法，使用sklearn执行聚类任务。
- 学习肘部法则以选择合适的簇数。

## 12.1 什么是聚类？

聚类是将总体或数据点划分为若干组的任务，使得同一组内的数据点彼此之间比与其他组的数据点更为相似。聚类是无监督算法的一种形式。这意味着，与分类或回归不同，聚类不需要真实的带标签数据。此类算法能够发现未被明确标记的组别，并识别数据集中可能出现的潜在模式。最简单但有效的聚类算法之一是K均值算法。

![](img/fe95169249cfa7d2485028a094921a0b_219_0.png)

## 12.2 K均值

K均值用于多种场景，例如：

- 客户画像
- 市场细分
- 计算机视觉
- 地理统计学
- 天文学

K均值算法通过尝试将样本分离到方差相等的n个组中来对数据进行聚类，最小化一个称为惯性或簇内平方和的标准。K均值算法旨在选择能使惯性或簇内平方和标准最小化的质心：

$$\sum_{i=0}^{n} \min_{\mu_j \in C} (||x_i - \mu_j||^2)$$

K均值算法的步骤如下：

1.  询问用户希望有多少个簇（例如，k=5）。
2.  随机猜测k个簇中心的位置。
3.  每个数据点根据平方和标准确定哪个中心最近。（因此，每个中心“拥有”一组数据点。）
4.  通过最小化平方和标准来重新定位k个簇中心的位置。这可以通过将新位置设置为簇中所有点的平均值来实现。
5.  重复步骤3和4，直到所有簇中没有新的数据点被添加或移除，或者达到预定义的最大迭代次数。

## 12.3 肘部法则

如K均值算法的第一步所示，用户必须指定算法要使用的簇数。我们可以通过尝试不同K值的K均值，并使用肘部法则直观地选择K值来实现这一点。我们希望平方和误差较小，然而，随着k值的增加，平方和误差往往趋向于0。平方和会随着k的增加而趋向于0，因为当k等于数据点数量时，每个数据点自成一簇，它与簇中心之间将没有误差。

![](img/fe95169249cfa7d2485028a094921a0b_220_0.png)

![](img/fe95169249cfa7d2485028a094921a0b_220_1.png)

![](img/fe95169249cfa7d2485028a094921a0b_220_2.png)

![](img/fe95169249cfa7d2485028a094921a0b_220_3.png)

![](img/fe95169249cfa7d2485028a094921a0b_220_4.png)

![](img/fe95169249cfa7d2485028a094921a0b_220_5.png)

## 肘部法则

![](img/fe95169249cfa7d2485028a094921a0b_221_0.png)

以下代码示例展示了K均值算法和使用鸢尾花数据集的肘部可视化，数据集可从以下地址获取：[https://www.kaggle.com/uciml/iris](https://www.kaggle.com/uciml/iris)：

```python
import numpy as np
import pandas as pd

df = pd.read_csv("iris.csv")
print(df)
df["Species"].unique()
df = df.replace("Iris-setosa", 0)
df = df.replace("Iris-versicolor", 1)
df = df.replace("Iris-virginica", 2)

X = df.loc[:, ["SepalLengthCm", "SepalWidthCm", "PetalLengthCm",
    "PetalWidthCm"]]
Y = df['Species']
print(X)
print(Y)

from sklearn.cluster import KMeans
model = KMeans(n_clusters=3, random_state=2021)
model.fit(X, Y)
pred = model.predict(X)

from sklearn.metrics import confusion_matrix
cm = confusion_matrix(pred, Y)
print(cm)

accuracy = (cm[0, 0] + cm[1, 1] + cm[2, 2]) / sum(sum(cm))  #cm[行, 列]
print(accuracy)
```

```python
from yellowbrick.cluster import KElbowVisualizer

visualizer = KElbowVisualizer(model, k=(2, 15))

visualizer.fit(X)
visualizer.show()
```

| | 萼片长度 | 萼片宽度 | 花瓣长度 | 花瓣宽度 | 鸢尾花种类 |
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

| | 萼片长度 | 萼片宽度 | 花瓣长度 | 花瓣宽度 |
|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 |
| ... | ... | ... | ... | ... |
| 145 | 6.7 | 3.0 | 5.2 | 2.3 |
| 146 | 6.3 | 2.5 | 5.0 | 1.9 |
| 147 | 6.5 | 3.0 | 5.2 | 2.0 |
| 148 | 6.2 | 3.4 | 5.4 | 2.3 |
| 149 | 5.9 | 3.0 | 5.1 | 1.8 |

[150 行 x 4 列]

| | |
|---|---|
| 0 | 0 |
| 1 | 0 |
| 2 | 0 |
| 3 | 0 |
| 4 | 0 |
| ... | ... |
| 145 | 2 |
| 146 | 2 |
| 147 | 2 |
| 148 | 2 |
| 149 | 2 |

名称: Iris, 长度: 150, 数据类型: int64

```
[[50  0  0]
 [ 0 48 14]
 [ 0  2 36]]
0.8933333333333333
```

![](img/fe95169249cfa7d2485028a094921a0b_223_0.png)

```
<AxesSubplot:title={'center':'KMeans聚类的畸变分数肘部图'}, xlabel='k', ylabel='畸变分数'>
```

## 第13章
## 关联规则

![](img/fe95169249cfa7d2485028a094921a0b_224_0.png)

**摘要** 关联规则分析是一种技术，用于发现不同类型数据库中大型数据集内各种项目之间的关联，并可作为特征工程的一种形式。涵盖的Apriori算法用于挖掘数据库中的频繁项集和关联规则。支持度、提升度、确信度和置信度是代表关联强度的重要值。

**学习成果：**

- 了解关联规则挖掘的一般概念。
- 理解规则中的支持度、提升度和置信度概念。
- 学习用于关联规则挖掘的Apriori算法。

## 13.1 什么是关联规则

关联规则是“如果-那么”语句，有助于展示各种类型数据库中大型数据集内数据项之间关系的概率。

关联规则挖掘是将数据工程化为预测特征的过程，以满足需求或提高模型性能。Apriori算法是一种用于在结构化数据集上执行关联规则挖掘的算法。

关联规则中的概念：

- 交易记录。交易记录是一次交易中所有购买的记录。例如，来自NTUC超市的收据、手机合同的发票、软件购买的发票等。
- 交易数据二进制格式：
    - 每一行是一条交易记录。
    - 每一列代表一个唯一的项目。

- 每行记录一个0或1的序列（表示该列对应的商品是否被购买）。

注意：某些软件要求数据集采用事务数据二进制格式才能进行关联分析。SAS EM则不然。事务数据二进制格式示例如下：

![](img/fe95169249cfa7d2485028a094921a0b_225_0.png)

在上图中，每行（事务ID）显示该单次交易（即收据）中购买的商品。如果可能的商品种类很多，数据集很可能很稀疏，即包含大量零值或缺失值。

- 项集。项集是事务中一组商品的集合。大小为3的项集表示该集合包含3个商品。通常，除非另有说明，项集可以是任意大小。
- 关联规则
    - 形式：X => Y
    - X 与 Y 相关联。
    - X 是“前件”项集；Y 是“后件”项集。
    - X 或 Y 中可能包含多个商品。

## 13.2 Apriori 算法

Apriori 算法步骤

1. 仅使用上一轮扫描得到的频繁项集生成候选项集，不考虑数据库中的事务。
2. 将上一轮的频繁项集与自身连接，生成所有大小增加1的项集。
3. 删除所有包含非频繁子集的生成项集。剩余的项集即为候选项集。

![](img/fe95169249cfa7d2485028a094921a0b_226_0.png)

Apriori 算法假设频繁项集的所有子集都是频繁的。同样，对于任何非频繁项集，其所有超集也必须是非频繁的。

## 13.3 关联规则度量

为了从这个小业务场景的多种可能规则中选出有趣的规则，我们将使用以下度量：

- 支持度
- 置信度
- 提升度
- 确信度

1. 支持度表示商品在数据集中出现的频率。例如，某个产品在商店中的受欢迎程度。商品A和B组合的支持度为 P(AB)，单个商品A的支持度为 P(A)。
2. 置信度表示规则被发现为真的频率。它指示规则的可靠性。例如，某人购买牙刷时同时购买牙膏的可能性有多大。换句话说，置信度是在给定前件条件下后件的条件概率 P(B|A)，其中 P(B|A) = P(AB)/P(A)。
3. 提升度是一个度量指标，用于衡量如果商品在统计上独立，它们同时出现的置信度与随机出现的置信度之比。例如，在控制另一个商品受欢迎程度的情况下，购买某个商品时同时购买另一个商品的可能性。

提升度得分接近1表示前件和后件是独立的，前件的出现对后件的出现没有影响。提升度得分大于1表示前件和后件相互依赖，前件的出现对后件的出现有积极影响。提升度得分小于1表示前件和后件相互替代，即前件的存在对后件有负面影响，反之亦然。

考虑关联规则“如果A则B”。该规则的提升度定义为 P(B|A)/P(B)，也等于 P(AB)/(P(A)*P(B))。如公式所示，提升度是对称的，“如果A则B”的提升度与“如果B则A”的提升度相同。

4. 确信度得分是一个比率，表示在商品相互依赖的情况下，一个商品出现而另一个商品不出现的概率，与实际一个商品出现而另一个商品不出现的概率之比。它从统计独立性的角度衡量规则的隐含强度。例如，如果（橙子）→（苹果）关联的得分为1.5；那么如果两者之间的关联完全独立，该规则出错的频率将高出1.5倍（即高出50%）。

A -> B 的确信度得分定义为：(1-Support(B))/(1-Confidence(A -> B))

使用前面展示的数据集，我们可以计算规则的支持度、置信度和提升度。

例如，对于规则 {牛奶, 面包} => 黄油，我们可以计算以下度量：

- 支持度 ({牛奶}) = 2/5 = 0.4
- 支持度 ({牛奶, 面包}) = 2/5 = 0.4
- 置信度 ({牛奶, 面包} => 黄油) = 1/2 = 0.5
- 提升度 ({牛奶, 面包} => 黄油) = (1/2) / (2/5) = 1.25

我们生成了一个包含一小时内九笔交易的示例数据集。每笔交易是0和1的组合，其中0表示商品不存在，1表示商品存在。

我们可以从这个场景中找到多条规则。例如，在一笔包含牛奶和面包的交易中，如果购买了牛奶，那么顾客也会购买面包。

```python
transactions =  [["milk", "bread"],
                 ["butter"],
                 ["beer", "diapers"],
                 ["milk", "bread", "butter"],
                 ["bread"],
                 ["beer"],
                 ["beer", "diapers"],
                 ["diapers"],
                 ["beer", "diapers"]]

import pandas as pd
from mlxtend.preprocessing import TransactionEncoder

te = TransactionEncoder()
te_ary = te.fit(transactions).transform(transactions)
df = pd.DataFrame(te_ary, columns=te.columns_).astype(int)
df
```

| | beer | bread | butter | diapers | milk |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 | 0 |
| 2 | 1 | 0 | 0 | 1 | 0 |
| 3 | 0 | 1 | 1 | 0 | 1 |
| 4 | 0 | 1 | 0 | 0 | 0 |
| 5 | 1 | 0 | 0 | 0 | 0 |
| 6 | 1 | 0 | 0 | 1 | 0 |
| 7 | 0 | 0 | 0 | 1 | 0 |
| 8 | 1 | 0 | 0 | 1 | 0 |

```python
item = apriori(df, use_colnames=True, min_support=0.2)
print(item)
print("==========")
rules1 = association_rules(item, metric = 'confidence', min_threshold=0.7)
print(rules1)
```

```
   support          itemsets
0  0.444444            (beer)
1  0.333333           (bread)
2  0.222222          (butter)
3  0.444444         (diapers)
4  0.222222           (milk)
5  0.333333  (beer, diapers)
6  0.222222    (milk, bread)
==========
  antecedents consequents  antecedent support  consequent support   support      confidence      lift  leverage  conviction
0      (beer)   (diapers)            0.444444            0.444444  0.333333        0.75  1.6875  0.135802    2.222222
1   (diapers)      (beer)            0.444444            0.444444  0.333333        0.75  1.6875  0.135802    2.222222
2      (milk)     (bread)            0.222222            0.333333  0.222222        1.00  3.0000  0.148148         inf
```

# 第三部分
人工智能实现

# 第14章
文本挖掘

**摘要** 文本挖掘是利用机器学习和自然语言处理技术从非结构化文本文档中提取意义的过程。它使得将评论转化为可使用的具体建议成为可能。文本数据将通过将文本转换为数值表示来以结构化格式呈现。结构化的文本数据随后可以被人工智能算法用于各种任务，例如句子主题分类和关键词提取。

**学习成果：**

- 将文本数据表示为结构化且易于处理的格式，以便进行文本挖掘。
- 对文本数据执行句子分类任务。
- 识别用于句子分类的重要关键词。

文本挖掘结合了机器学习和自然语言处理（NLP）技术，从非结构化文本文档中提取意义。文本挖掘是商业分析师如何将50,000条酒店客人评论转化为具体建议、劳动力分析师如何提高生产力并降低员工流失率，以及公司如何使用聊天机器人实现流程自动化的驱动力。

该领域当前一个非常流行且主流的策略是向量化词频-逆文档频率（TF-IDF）表示法。事实上，谷歌搜索引擎在搜索某个词时也使用了这种技术。它基于无监督学习技术。TF-IDF将你的文档文本转换为词袋模型，然后为每个词分配一个权重。在本章中，我们将讨论如何使用文本挖掘技术从文本分类中获得有意义的结果。

## 14.1 读取数据

```python
import pandas as pd

# this assumes one json item per line in json file
df = pd.read_json("TFIDF_news.json", lines=True)
```

```python
df.dtypes
```

```
short_description          object
headline                   object
date              datetime64[ns]
link                       object
authors                    object
category                   object
dtype: object
```

```python
# number of rows (datapoints)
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
short_description  \n100659  The hardest battles are not fault in the stree...   
74559   Mizzou seems to have catalyzed years of tensio...   
48985              But also hilariously difficult.          

headline  \n100659  American Sniper Dials in on the Reality of War 2015-01-23   
74559   Campus Racism Protests Didn't Come Out Of Nowh... 2015-11-16   
48985   These People Took On Puerto Rican Slang And It... 2016-09-02   

link  \n100659  https://www.huffingtonpost.com/entry/american-...   
74559   https://www.huffingtonpost.com/entry/campus-ra...   
48985   https://www.huffingtonpost.com/entry/these-peo...   

authors  \n100659  Zachary Bell, Contributor United States Marine ...   

category  \n100659  ENTERTAINMENT   
```

| | authors | category |
| :--- | :--- | :--- |
| 74559 | Tyler Kingkade, Lilly Workneh, and Ryan Grenoble | COLLEGE |
| 48985 | Carolina Moreno | LATINO VOICES |

## 14.2 日期范围

文章的时间范围在2014年7月至2018年7月之间。

```python
df.date.hist(figsize=(12,6), color='#86bf91')
```

```
<matplotlib.axes._subplots.AxesSubplot at 0x1a695a80508>
```

![](img/fe95169249cfa7d2485028a094921a0b_233_0.png)

## 14.3 类别分布

在我们的数据中，总共有31个类别。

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
df['category'].value_counts().plot(kind='bar', color=rgba)
```

```
<matplotlib.axes._subplots.AxesSubplot at 0x1a6942753c8>
```

![](img/fe95169249cfa7d2485028a094921a0b_234_0.png)

## 14.4 用于分类的文本

在我们的示例中，我们将仅使用标题来预测类别。同时，为了简化，我们将只使用两个类别：体育和犯罪。请注意，我们使用的是数据集中的CRIME和COMEDY类别。

```python
df_orig = df.copy()
df = df_orig[df_orig['category'].isin(['CRIME','COMEDY'])]
print(df.shape)
df.head()
df = df.loc[:, ['headline','category']]
df['category'].value_counts().plot(kind='bar', color=['r','b'])
```

```
(6864, 6)
```

```
<matplotlib.axes._subplots.AxesSubplot at 0x1a695c76388>
```

![](img/fe95169249cfa7d2485028a094921a0b_235_0.png)

## 14.5 向量化

文本向量化是将文本转换为数值表示的过程。

- 二元词频
- 词袋模型（BoW）词频
- （L1）归一化词频
- （L2）归一化TF-IDF
- Word2Vec

### 二元词频

二元词频捕捉术语在文档中的存在（1）或不存在（0）。

### 词袋模型（BoW）词频

词袋模型（BoW）词频捕捉术语在文档中的频率。这与二元词频不同，后者仅捕捉术语是否在文档中。

以下代码是词袋模型词频的一个示例：

```python
from sklearn.feature_extraction.text import CountVectorizer

sample_doc = ["Hello I am a boy", "Hello I am a student", "My name is Jill"]
cv = CountVectorizer(max_df=0.85)
word_count_vector = cv.fit_transform(sample_doc)
word_count_vector_arr = word_count_vector.toarray()
pd.DataFrame(word_count_vector_arr, columns=sorted(cv.vocabulary_, key=cv.vocabulary_.get))
```

| | am | boy | hello | is | jill | my | name | student |
|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 |
| 2 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 0 |

一个重要的注意事项是，词汇表被放置在一个字典中，而Python字典是无序的。请注意，以下代码中的表头与第一个示例不同。

```python
## Wrong example
pd.DataFrame(word_count_vector_arr, columns=cv.vocabulary_)
```

| | hello | am | boy | student | my | name | is | jill |
|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 |
| 2 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 0 |

这是由于Python中的字典造成的。请看下面：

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

## 14.6 CountVectorizer

让我们继续看代码示例。现在，我们来看词汇表中的10个单词。我们还移除了在95%的文档中出现的单词。在文本分析中，这样的词（停用词）没有意义。理解移除停用词的一个直观方法是，在一个句子中，许多词的存在是由于语法规则，并不增加额外的内容或含义。忽略这些词将使我们能够提炼出文档和句子的关键精髓。很好，通过设置`max_df=0.95`移除停用词后，我们的关键词大多与犯罪和喜剧相关。

```python
from sklearn.feature_extraction.text import CountVectorizer
docs = df['headline'].tolist()
# create a vocabulary of words,
# ignore words that appear in 85% of documents,
# eliminate stop words
cv = CountVectorizer(max_df=0.95)
word_count_vector = cv.fit_transform(docs)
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

df['category_is_crime'] = df['category'] == 'CRIME'
X_train, X_test, y_train, y_test = train_test_split(word_count_vector, df['category_is_crime'], test_size=0.2, random_state=42)
```

哇，我们在标题分类上达到了95.19%的准确率。这对我们的机器来说是一个了不起的成就！

```python
modell = LogisticRegression()
modell.fit(X_train, y_train)

y_pred = modell.predict(X_test)
cm = confusion_matrix(y_test, y_pred)
print(cm)
acc = (cm[0,0] + cm[1,1]) / sum(sum(cm))
print('Accuracy of a simple linear model with CountVectorizer is .... {:.2f}%'.format(acc*100))
```

```
[[766  26]
 [ 40 541]]
Accuracy of a simple linear model with CountVectorizer is .... 95.19%
```

## 14.7 TF-IDF

我们对提供的词频实施L2归一化TF-IDF转换，如下例所示。

```python
tfidf_transformer = TfidfTransformer(smooth_idf=True, use_idf=True)
tfidf_x_train = tfidf_transformer.fit_transform(X_train)
modell = LogisticRegression()
modell.fit(tfidf_x_train, y_train)
tfidf_x_test = tfidf_transformer.transform(X_test)
y_pred = modell.predict(tfidf_x_test)
cm = confusion_matrix(y_test, y_pred)
print(cm)
acc = (cm[0,0] + cm[1,1]) / sum(sum(cm))
print('Accuracy of a simple linear model with TFIDF is .... {:.2f}%'.format(acc*100))
```

```
[[777  15]
 [ 57 524]]
Accuracy of a simple linear model with TFIDF is .... 94.76%
```

对于L1归一化词频，可以通过向`TfidfTransformer`传递`norm = 'l1'`、`use_idf = False`和`smooth_idf = False`来实现。

## 14.8 使用TF-IDF进行特征提取

除了文本分类，我们还可以使用TF-IDF来发现“重要”的关键词。这里有几个示例，展示了每个单词的重要性。这种技术简单易用。但需要注意的是，使用TF-IDF严重依赖于输入数据，文本的重要性与它在文档中以及整个数据中的频率密切相关。

```python
## Important keywords extraction using tfidf
print(df.iloc[1].headline)
vector = cv.transform([df.iloc[1].headline])
tfidf_vector = tfidf_transformer.transform(vector)
coo_matrix = tfidf_vector.tocoo()
tuples = zip(coo_matrix.col, coo_matrix.data)
sorted_tuple = sorted(tuples, key=lambda x: (x[1], x[0]), reverse=True)
[(cv.get_feature_names()[i[0]], i[1]) for i in sorted_tuple]
```

```
Rachel Dolezal Faces Felony Charges For Welfare Fraud
```

## 14.8 使用 TF-IDF 进行特征提取

```
[('welfare', 0.413332601468908),
 ('felony', 0.413332601468908),
 ('dolezal', 0.413332601468908),
 ('rachel', 0.3885287853920158),
 ('fraud', 0.3599880238280249),
 ('faces', 0.3103803916742406),
 ('charges', 0.2954500640160872),
 ('for', 0.15262948420298186)]
```

### 使用 tfidf 提取重要关键词

```
print(df.iloc[5].headline)
vector = cv.transform([df.iloc[5].headline])
tfidf_vector = tfidf_transformer.transform(vector)
coo_matrix = tfidf_vector.tocoo()
tuples = zip(coo_matrix.col, coo_matrix.data)
sorted_tuple = sorted(tuples, key=lambda x: (x[1], x[0]), reverse=True)
[(cv.get_feature_names()[i[0]],i[1]) for i in sorted_tuple]
```

男子在麦当劳对穆斯林学生亮出刀和电击枪后面临指控

```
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
```

```
comedy_1 = df[~df['category_is_crime']].iloc[0].headline
print(comedy_1)
```

特朗普新款“MAGA”主题泳装在推特上遇冷

### 使用 tfidf 提取重要关键词

```
vector = cv.transform([comedy_1])
tfidf_vector = tfidf_transformer.transform(vector)
coo_matrix = tfidf_vector.tocoo()
tuples = zip(coo_matrix.col, coo_matrix.data)
sorted_tuple = sorted(tuples, key=lambda x: (x[1], x[0]), reverse=True)
[(cv.get_feature_names()[i[0]],i[1]) for i in sorted_tuple]
```

```
[('swimwear', 0.4735563110982704),
 ('sinks', 0.4735563110982704),
 ('maga', 0.4735563110982704),
 ('themed', 0.37841071080711314),
 ('twitter', 0.2770106227768904),
 ('new', 0.22822300865931006),
 ('on', 0.17796879475963143),
 ('trump', 0.15344404805174222)]
```

## 14.9 示例代码

```
import requests
from bs4 import BeautifulSoup

page = requests.get("http://www.facebook.com")
soup = BeautifulSoup(page.content, "html.parser")

print(soup)
```

```
from nltk.tokenize import TweetTokenizer
tknzr = TweetTokenizer()
s0 = "This is a cooool #dummysmiley: :-) :-P <3 and some ->arrows < > -> <--"
tknzr.tokenize(s0)
```

```
from nltk.stem import PorterStemmer

ps = PorterStemmer()

sample_words = ["marketing", "markets", "marketed", "marketer"]

print(sample_words)

for each in sample_words:
    print("{:s} -> {:s}".format(each, ps.stem(each)))
```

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
import nltk
nltk.download('averaged_perceptron_tagger')
nltk.download("tagsets")
from nltk.tokenize import TweetTokenizer
tknzr = TweetTokenizer()
s0 = "This is a cooool #dummysmiley: :-) :-P <3 and some ->arrows < > -> <--"
tokens=tknzr.tokenize(s0)
tagged = nltk.pos_tag(tokens)
print(tagged)
```

```
import nltk.classify.util
from nltk.classify import NaiveBayesClassifier
from nltk.corpus import names

nltk.download("names")
def gender_features(word):
    return {'last_letter': word[-1]}

# Load data and training
names = ([(name, 'male') for name in names.words('male.txt')] +
         [(name, 'female') for name in names.words('female.txt')])

#we will be using the last letter of each name as a feature for training the model
featuresets = [(gender_features(n), g) for (n, g) in names]
train_set = featuresets
classifier = nltk.NaiveBayesClassifier.train(train_set)

print(names)
print("Anny")
print(classifier.classify(gender_features('Anny')))
```

# 第 15 章
图像处理

**摘要** 图像处理是对图像数据应用各种操作以提取有用信息或产生增强输出的过程。OpenCV、Scikit-image 和 Pillow 是使图像处理更简单的有用工具。涵盖的技术包括生成直方图、提取轮廓、灰度变换、直方图均衡化、傅里叶变换、高通滤波和模式识别。将展示一个模板匹配示例，用于查找和定位车牌上的数字和字母。

**学习成果：**

- 学习并应用基本的图像处理技术。
- 使用 Python 中的 OpenCV 编写图像处理流程。
- 通过模板匹配执行对象检测。

本章介绍了使用 OpenCV 计算机视觉库和 Python 中一些标准数据分析库的基本图像处理技术。

## 15.1 加载依赖项

本章需要以下库：**numpy, pandas, cv2, skimage, PIL, matplotlib**

```
import numpy as np
import pandas as pd
import cv2 as cv
#from google.colab.patches import cv2_imshow # for image display
from PIL import Image
import matplotlib.pylab as plt
from skimage import data
from skimage.feature import match_template
from skimage.draw import circle
from skimage import io
from skimage import color
```

## 15.2 从 URL 加载图像

在这一步中，我们将从 URL 读取图像，并使用 OpenCV 显示它们，请注意以 RGB 和 BGR 格式读取图像时的差异。OpenCV 的默认输入颜色通道是 BGR 格式。
以下代码允许我们在 Jupyter notebook 中显示图像，以下是每个步骤的简要说明：

- io.imread
  - 将图像读取为数值数组/矩阵
- cv.cvtColor
  - 将 BGR 转换为 RGB
  - OpenCV 加载的图像默认为 BGR 格式
- cv.hconcat
  - 显示图像（BGR 版本和 RGB 版本）并将它们水平拼接
- cv2_imshow（用于 google colab）。本地请使用 matplotlib
  - 在我们的屏幕上显示图像

```
# Create a list to store the urls of the images
urls = ["https://iiif.lib.ncsu.edu/iiif/0052574/full/800,/0/default.jpg",
        "https://iiif.lib.ncsu.edu/iiif/0016007/full/800,/0/default.jpg",
        "https://placekitten.com/800/571"]
# Read and display the image
# loop over the image URLs, you could store several image urls in the list

for n, url in enumerate(urls):
    plt.figure()
    image = io.imread(url)
    image_2 = cv.cvtColor(image, cv.COLOR_BGR2RGB)
    final_frame = cv.hconcat((image, image_2))
    plt.imshow(final_frame)
    print('\n')
    plt.savefig(f'image_processing/img{n}.png')
```

![](img/fe95169249cfa7d2485028a094921a0b_244_0.png)

![](img/fe95169249cfa7d2485028a094921a0b_244_1.png)

![](img/fe95169249cfa7d2485028a094921a0b_244_2.png)

![](img/fe95169249cfa7d2485028a094921a0b_245_0.png)

![](img/fe95169249cfa7d2485028a094921a0b_245_1.png)

![](img/fe95169249cfa7d2485028a094921a0b_245_2.png)

```
# Using Colab

# Create a list to store the urls of the images
urls = ["https://iiif.lib.ncsu.edu/iiif/0052574/full/800,/0/default.jpg",
        "https://iiif.lib.ncsu.edu/iiif/0016007/full/800,/0/default.jpg",
        "https://placekitten.com/800/571"]
# Read and display the image
# loop over the image URLs, you could store several image urls in the list

for n, url in enumerate(urls):
    plt.figure()
    image = io.imread(url)
    image_2 = cv.cvtColor(image, cv.COLOR_BGR2RGB)
    final_frame = cv.hconcat((image, image_2))
    # cv2_imshow(final_frame) // uncomment for colab
    print('\n')
plt.show()
```

![](img/fe95169249cfa7d2485028a094921a0b_246_0.png)

![](img/fe95169249cfa7d2485028a094921a0b_246_1.png)

![](img/fe95169249cfa7d2485028a094921a0b_246_2.png)

## 15.3 图像分析

在这里，我们将分析图像的轮廓和直方图。首先，让我们看看图像的一些数据。
注意到 RGB 图像是三维的吗？让我们理解它的形状以及这些数字代表什么。

```
# Check the image matrix data type (could know the bit depth of the image)
io.imshow(image)
print(image.shape)
print(image.dtype)
# Check the height of image
print(image.shape[0])
# Check the width of image
print(image.shape[1])
# Check the number of channels of the image
print(image.shape[2])
plt.savefig(f'image_processing/img3.png')
```

```
(571, 800, 3)
uint8
571
800
3
```

## 15.4 图像直方图

有时你想增强图像的对比度，或在特定区域扩展对比度，同时牺牲那些变化不大或不重要的颜色细节。寻找有趣区域的一个好工具是直方图。要创建图像数据的直方图，我们使用 `matplot.pylab` 的 `hist()` 函数。

显示彩色图像中所有像素的直方图。

```python
plt.hist(image.ravel(), bins = 256, range = [0,256])
plt.savefig(f'image_processing/img4.png')
```

显示 R、G、B 通道的直方图。我们可以观察到绿色通道在 255 处有许多像素，这代表了图像中的白色斑块。

```python
color = ('b','g','r')
for i,col in enumerate(color):
    histr = cv.calcHist([image],[i],None,[256],[0,256])
    plt.plot(histr,color = col)
    plt.xlim([0,256])
plt.savefig(f'image_processing/img5.png')
```

```python
gray_image = cv.cvtColor(image, cv.COLOR_BGR2GRAY)
plt.imshow(gray_image)
plt.savefig(f'image_processing/img6.png')
```

> 绘制灰度图像的直方图。我们可以观察到，图像直方图的频率大约减少到彩色图像直方图的 1/3。

```python
plt.hist(gray_image.ravel(), bins = 256, range = [0, 256])
plt.savefig(f'image_processing/img7.png')
```

## 15.5 轮廓

轮廓可以简单地解释为连接所有连续点（沿边界）的曲线，这些点具有相同的颜色或强度。轮廓是形状分析和物体检测与识别的有用工具。

这里介绍一种方法：使用 matplotlib 的轮廓功能。更多详情请参考 https://matplotlib.org/api/_as_gen/matplotlib.pyplot.contour.html。

注意，这里猫的边缘被高亮显示了。matplotlib 接收 NumPy 数组，并能够根据原点返回轮廓。

```python
plt.contour(gray_image, origin = "image")
plt.savefig(f'image_processing/img8.png')
```

另一种方法是使用 OpenCV 来寻找轮廓。在 OpenCV 中，寻找轮廓就像从黑色背景中寻找白色物体。所以请记住，要寻找的物体应该是白色的，背景应该是黑色的。

请注意，`cv.findContours()` 函数有三个参数：第一个是源图像，第二个是轮廓检索模式，第三个是轮廓近似方法。它输出一个修改后的图像、轮廓和层次结构。轮廓是图像中所有轮廓的 Python 列表。每个单独的轮廓是一个包含物体边界点 (x,y) 坐标的 NumPy 数组。

```python
ret, thresh = cv.threshold(gray_image,150,255,0)
contours, hierarchy = cv.findContours(thresh, cv.RETR_TREE, cv.CHAIN_APPROX_SIMPLE)
image = cv.drawContours(image, contours, -1, (0, 255, 0), 3)

result = Image.fromarray((image).astype(np.uint8))
result.save('image_processing/img9.png')
```

## 15.6 灰度变换

以下部分提供了一些对灰度图像进行数学变换的示例。

这是灰度图像的反相操作；你可以看到亮像素变暗，暗像素变亮。

```python
im2 = - gray_image + 255
result = Image.fromarray((im2).astype(np.uint8))
result.save('image_processing/img10.png')
```

另一种图像变换，在加上一个常数后，所有像素都变亮，并产生类似雾化的效果。

- 经过此步骤后，`gray_image` 的亮度级别降低了。

```python
im3 = gray_image + 50
result = Image.fromarray((im3).astype(np.uint8))
result.save('image_processing/img11.png')
```

## 15.7 直方图均衡化

本节演示对暗图像进行直方图均衡化。此变换使灰度直方图平坦化，以便所有强度尽可能均匀分布。变换函数是图像像素值的累积分布函数（cdf）（归一化以将像素值范围映射到所需范围）。此示例使用图像 4（im4）。

```python
def histeq(im, nbr_bins = 256):
    """ 灰度图像的直方图均衡化。 """
    # 获取图像直方图
    imhist, bins = np.histogram(im.flatten(), nbr_bins, [0, 256])
    cdf = imhist.cumsum() # 累积分布函数
    cdf = imhist.max()*cdf/cdf.max()  # 归一化
    cdf_mask = np.ma.masked_equal(cdf, 0)
    cdf_mask = (cdf_mask - cdf_mask.min())*255/(cdf_mask.max()-cdf_mask.min())
    cdf = np.ma.filled(cdf_mask,0).astype('uint8')
    return cdf[im.astype('uint8')]

# 将此函数应用于你的暗图像以增加对比度
# 我们可以观察到黑色背景的对比度增加了
im5 = histeq(im3)
plt.imshow(im5)
plt.show()
```

## 15.8 傅里叶变换

傅里叶变换用于寻找图像的频域。你可以将图像视为在两个方向上采样的信号。因此，在 X 和 Y 方向上进行傅里叶变换可以得到图像的频率表示。对于正弦信号，如果振幅在短时间内变化很快，可以说它是高频信号。如果变化缓慢，则是低频信号。边缘和噪声是图像中的高频内容，因为它们在图像中变化剧烈。

- 使用核大小为 10 的高斯滤波器模糊灰度图像
  - imBlur = cv.blur(gray_image, (5,5))
- 将图像转换到频域
  - f = np.fft.fft2(imBlur)
- 将零频率分量移到中心
  - fshift = np.fft.fftshift(f)
  - magnitude_spectrum = 30*np.log(np.abs(fshift))

```python
imBlur = cv.blur(gray_image, (5,5))
f = np.fft.fft2(imBlur)
fshift = np.fft.fftshift(f)
magnitude_spectrum = 30*np.log(np.abs(fshift))

plt.subplot(121),plt.imshow(imBlur, cmap = 'gray')
plt.title('Input Image'), plt.xticks([]), plt.yticks([])
plt.subplot(122),plt.imshow(magnitude_spectrum, cmap = 'gray')
plt.title('Magnitude Spectrum'), plt.xticks([]), plt.yticks([])
plt.show()
```

## 15.9 FFT 中的高通滤波

本节演示进行高通滤波以去除低频分量，从而得到包含边缘的锐化图像。这种技术使我们能够找到图像中的边缘。

```python
rows, cols = imBlur.shape
crow,ccol = round(rows/2) , round(cols/2)
# 使用大小为 10 的矩形去除低频
fshift[crow-10:crow+10, ccol-10:ccol+10] = 0
f_ishift = np.fft.ifftshift(fshift)
img_back = np.fft.ifft2(f_ishift)
img_back = np.abs(img_back)

plt.figure(figsize=([20, 20]))
plt.subplot(131),plt.imshow(imBlur, cmap = 'gray')
plt.title('Input Image'), plt.xticks([]), plt.yticks([])
plt.subplot(132),plt.imshow(img_back, cmap = 'gray')
plt.title('Image after HPF'), plt.xticks([]), plt.yticks([])
plt.show()
```

## 15.10 模式识别

在接下来的部分，我们将探讨模式匹配。请注意，下方是一个来自此网址的车牌号码：https://www.hdm-stuttgart.de/~maucher/Python/ComputerVision/html/_images/template.png。该图像的副本也可在Dropbox中找到。我们将尝试识别单个字母。一个已经广泛应用的常见用例是车牌号码追踪。

```python
from skimage import color
from skimage import io

full = color.rgb2gray(io.imread('./image_processing/platine.jpg'))
plt.imshow(full,cmap = plt.cm.gray)
plt.title("Search pattern in this image")
```

```
ipykernel_launcher:5: FutureWarning: Non RGB image conversion is now deprecated. For RGBA images, please use rgb2gray(rgba2rgb(rgb)) instead. In version 0.19, a ValueError will be raised if input image last dimension length is not 3.
```

```
Text(0.5, 1.0, 'Search pattern in this image')
```

以下代码裁剪出图像的一部分：`template = full[240:370,190:250]`。这些数字对应于图像的宽度和高度。我们正在绘制这个片段。其外观如下：

```python
template = full[240:370,190:250]
plt.imshow(template,cmap = plt.cm.gray)
plt.figure()
plt.subplot(1,2,1)
plt.imshow(full,cmap = plt.cm.gray)
plt.title("Search pattern in this image")
```

```
Text(0.5, 1.0, 'Search pattern in this image')
```

```python
correlation=match_template(full,template)

xcoords=[]
ycoords=[]
for row in range(correlation.shape[0]):
    for col in range(correlation.shape[1]):
        if correlation[row,col]>0.9:
            #print(row,col,correlation[row,col])
            xcoords.append(col)
            ycoords.append(row)
```

```python
plt.imshow(full,cmap = plt.cm.gray)
plt.title("Found patterns")
plt.plot(xcoords,ycoords,'om',ms=8,label="found matches")
plt.legend(loc=2,numpoints=1)
plt.legend()
plt.show()
```

请注意，图像中字母L的左上角有一个标记。这是因为字母L被移动到整个图像上，当匹配时它就会被捕获。你可以尝试通过旋转和调整大小来改变L的形状和大小。结果可能会因模板与原始图像之间的相关性不同而有所差异。

## 15.11 示例代码

```python
from skimage import io

image = io.imread("C:/Users/User/Dropbox/TT Library/AI Model/Image & CNN/Pug.jpg")

io.imshow(image)
image.shape
```

```python
import matplotlib.pylab as plt
plt.hist(image.flatten())
```

```python
from skimage import color

imageGray = color.rgb2gray(image)
io.imshow(imageGray)
```

```python
plt.contour(imageGray, origin = "image") #origin = "image", else inverted
```

```python
from skimage.transform import rescale

image_rescaled = rescale(imageGray, 0.25)
io.imshow(image_rescaled)
```

```python
from skimage import filters
edges = filters.sobel(imageGray)
io.imshow(edges)
io.show()
```

```python
import numpy as np

f = np.fft.fft2(imageGray)
# Bring the zero-frequency component to the center
fshift = np.fft.fftshift(f)
magnitude_spectrum = np.log(np.abs(fshift))

plt.imshow(imageGray, cmap = "gray")
```

```python
plt.imshow(magnitude_spectrum)
plt.show()
```

```python
import keras
from keras.datasets import mnist
from keras.models import Sequential
from keras.layers import Dense, Dropout, Flatten
from keras.layers import Conv2D, MaxPooling2D
import numpy as np

(x_train, y_train), (x_test, y_test) = mnist.load_data()

from skimage import io
io.imshow(x_train[0])

print(y_train[0])

print(x_train.shape)
print(x_train[0][0])
x_train = x_train.reshape(60000,28,28,1)
print("after", x_train[0][0])
x_test = x_test.reshape(10000,28,28,1)
```

```python
print(y_train)
y_train = keras.utils.to_categorical(y_train, 10)
print("after", y_train[0])
y_test = keras.utils.to_categorical(y_test, 10)
```

```python
model = Sequential()
model.add(Conv2D(32, (3,3), input_shape=(28,28,1)))
model.add(Conv2D(32, (3, 3)))
model.add(MaxPooling2D(pool_size=(2, 2)))
model.add(Dropout(0.25))
model.add(Flatten())
model.add(Dense(128))
model.add(Dense(10))
model.summary()
```

```python
model.compile(loss=keras.losses.categorical_crossentropy, metrics=['accuracy'])
```

```python
model.fit(x_train, y_train, batch_size=5000, epochs=1)
score = model.evaluate(x_train, y_train)
print(score)
score = model.evaluate(x_test, y_test)
print(score)
```

## 第16章
## 卷积神经网络

**摘要** 卷积神经网络是具有卷积层的神经网络，其执行的操作类似于图像处理滤波器。卷积神经网络应用于各种与图像相关的任务，如图像分类、目标检测和语义分割。流行的网络架构包括ResNet、GoogleNet和VGG。这些网络通常在非常大的数据集上进行训练，可以在Keras和Tensorflow中下载，之后可用于在其他任务上进行微调。

**学习成果：**

- 理解卷积、池化和平铺操作是如何执行的。
- 使用卷积神经网络执行图像分类任务。
- 熟悉著名的卷积神经网络架构。
- 理解迁移学习和微调。
- 通过对先前在单独任务上训练的卷积神经网络进行微调来执行图像分类任务。
- 接触卷积神经网络的各种应用。

全连接神经网络由一系列全连接层组成，这些层将一层中的每个神经元连接到另一层中的每个神经元。全连接神经网络的主要问题是，对于某些类型的数据，所需的权重数量非常大。例如，一张224x224x3的图像仅在第一个隐藏层就需要150528个权重，并且对于更大的图像，这个数量会迅速增长。你可以想象，一旦图像达到8K分辨率图像（7680×4320）这样的大尺寸，训练这样的网络将需要大量的时间和资源，计算强度会变得非常高。

然而，对于图像数据，重复的模式可能出现在不同的位置。因此，我们可以训练许多较小的检测器，使其能够在图像上滑动，以利用这些重复的模式。这将减少需要训练的权重数量。

卷积神经网络是一种具有一些卷积层（以及其他一些层）的神经网络。卷积层具有多个执行卷积操作的滤波器。

## 16.1 卷积操作

卷积操作与图像处理滤波器（如Sobel滤波器和高斯滤波器）非常相似。内核在图像上滑动，并将权重与每个对齐的像素进行逐元素相乘。之后，将偏置值添加到输出中。

有三个超参数决定了输出特征图的空间尺寸：

- 步幅（S）是我们每次滑动滤波器的步长。当步幅为1时，我们每次移动滤波器一个像素。当步幅为2（或不常见的3或更多，尽管这在实践中很少见）时，滤波器在滑动时每次跳跃2个像素。这将在空间上产生更小的输出体积。
- 填充（P）：输入将根据指定的值用边框填充。最常用的是零填充来填充这些位置。在神经网络框架（caffe、TensorFlow、PyTorch、MXNet）中，这种零填充的大小是一个超参数。零填充的大小也可以用来控制输出体积的空间大小。
- 深度（D）：输出体积的深度也是一个超参数；它对应于我们用于卷积层的滤波器数量。

给定W为输入宽度，F为滤波器宽度，P为填充，S为步幅，输出宽度将为：(W+2P−F)/S+1。通常，当步幅S=1时，设置P=(F−1)/2可确保输入体积和输出体积在空间上具有相同的大小。

对于一个输入尺寸为 $7 \times 7 \times 3$、输出深度为 2 的情况，我们将有 6 个卷积核，如下所示。其中 3 个用于第一个深度输出，另外 3 个用于第二个深度输出。每个滤波器的输出会被求和以生成输出特征图。

在下面的例子中，滤波器 W1 的每个卷积核的输出如下：
卷积核 1 的输出 = 1，卷积核 2 的输出 = −2，卷积核 3 的输出 = 2。
滤波器 W1 的输出 = 卷积核 1 的输出 + 卷积核 2 的输出 + 卷积核 3 的输出 + 偏置 = 1 − 2 + 2 + 0 = 1。

## 16.2 池化

如今，卷积神经网络总是利用大量的权重共享来减少模型的自由度。池化层有助于减少计算时间，并逐步建立空间和结构上的不变性。对于图像理解，池化层有助于提取更多的语义信息。最大池化层简单地返回其核操作所应用值中的最大值。下面的例子展示了在给定一个大小为 2、步幅为 2 的核的情况下，最大池化和平均池化操作的输出。

![](img/fe95169249cfa7d2485028a094921a0b_266_0.png)

## 16.3 展平

添加全连接层是一种（通常）廉价的方法，用于学习由卷积层输出所表示的高级特征的非线性组合。全连接层正在学习该空间中可能的非线性函数。

通过将图像展平为列向量，我们将输入图像转换为适合多层感知器的形式。展平后的输出被馈送到一个前馈神经网络，并在每次训练迭代中应用反向传播。经过一系列的训练周期，模型能够区分图像中的主要特征和某些低级特征，并使用 Softmax 分类技术对其进行分类。

![](img/fe95169249cfa7d2485028a094921a0b_267_0.png)

## 16.4 练习

我们将使用卷积层、最大池化层和 Dropout 层构建一个小型卷积神经网络，以预测图片中水果的类型。
我们将使用的数据集是 fruits 360 数据集。你可以通过此链接获取数据集：[https://www.kaggle.com/moltean/fruits](https://www.kaggle.com/moltean/fruits)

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
```

```python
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
print(image)
io.imshow(image)
```

```
(100, 100, 3)
[[[253 255 250]
  [255 255 251]
  [255 254 255]
  ...
  [255 255 255]
  [255 255 255]
  [255 255 255]]

 [[251 255 252]
  [253 255 252]
  [255 254 255]
  ...
  [255 255 255]
  [255 255 255]
  [255 255 255]]

 [[249 255 253]
  [251 255 254]
  [255 255 255]
  ...
  [255 255 255]
  [255 255 255]
  [255 255 255]]

 ...

 [[255 255 255]
  [255 255 255]
  [255 255 255]
  ...
  [255 255 255]
  [255 255 255]
  [255 255 255]]

 [[255 255 255]
  [255 255 255]
  [255 255 255]
  ...
  [255 255 255]
  [255 255 255]
  [255 255 255]]

 [[255 255 255]
  [255 255 255]
  [255 255 255]
  ...
  [255 255 255]
  [255 255 255]
  [255 255 255]]]
```

```
<matplotlib.image.AxesImage at 0x1543232f070>
```

![](img/fe95169249cfa7d2485028a094921a0b_269_0.png)

```python
Generator = ImageDataGenerator()
train_data = Generator.flow_from_directory(train_root, (100, 100), batch_size=batch_size)
test_data = Generator.flow_from_directory(test_root, (100, 100), batch_size=batch_size)
```

```
Found 67692 images belonging to 131 classes.
Found 22688 images belonging to 131 classes.
```

```python
num_classes = len([i for i in os.listdir(train_root)])
print(num_classes)
```

```
131
```

```python
model = Sequential()

model.add(Conv2D(16, (5, 5), input_shape=(100, 100, 3), activation='relu'))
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
model.compile(loss=keras.losses.categorical_crossentropy,
              optimizer=optimizers.Adam(), metrics=['accuracy'])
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
2269/2269 [==============================] - 34s 15ms/step - loss: 0.8411 - accuracy: 0.8114
[0.8410834670066833, 0.8113980889320374]
```

## 16.5 卷积神经网络架构

有多种网络架构被用于图像分类任务。VGG16、Inception Net (GoogLeNet) 和 Resnet 是其中一些比较著名的。

### 16.5.1 VGG16

VGG16 架构在 2014 年获得了广泛关注。它通过将大尺寸的卷积核（第一和第二卷积层中分别为 11 和 5）替换为多个堆叠的 3×3 卷积核，从而对其前身 AlexNet 进行了改进。

### 16.5.2 Inception Net

在全连接层（位于网络末端）之前，每次添加新层时，我们面临两个主要决策：

1.  决定是使用池化操作还是卷积操作；
2.  决定要通过前一层输出的滤波器的大小和数量。

谷歌研究人员开发的 Inception 模块允许我们在单个层中同时应用不同的选项。

Inception 模块的主要思想是并行运行多个操作（池化、卷积）和多种滤波器尺寸（3x3、5x5...），这样我们就不必面临任何权衡取舍。

![](img/fe95169249cfa7d2485028a094921a0b_272_0.png)

![](img/fe95169249cfa7d2485028a094921a0b_273_0.png)

### 16.5.3 ResNet

研究人员曾认为增加更多的层会提高模型的准确性。但与此相关存在两个问题。

1.  梯度消失问题——通过批归一化等正则化方法得到了一定程度的解决。随着网络变深，梯度变得越来越小，使得训练深层网络变得更加困难。
2.  作者观察到，增加更多的层并没有提高准确性。而且，这也不是过拟合，因为训练误差也在增加。

残差连接的基本直觉是，在每个卷积层，网络学习数据的一些特征 F(x)，并将剩余的误差进一步传递到网络中。因此，我们可以说卷积层的输出误差是 H(x) = F(x) - x。

这个解决方案也有助于缓解梯度消失问题，因为梯度可以通过残差连接流动。

![](img/fe95169249cfa7d2485028a094921a0b_273_1.png)

## 16.6 微调

神经网络通常以随机权重初始化。这些权重在经过一系列epoch的训练后会收敛到某些值，从而使我们能够正确地对输入图像进行分类。然而，我们不必进行随机初始化，而是可以将这些权重初始化为已经能够很好地对不同数据集进行分类的值。

迁移学习是训练一个在某项任务上已经表现良好的网络，使其执行不同任务的过程。微调是迁移学习的一个例子，我们使用另一个在更大规模数据集上训练过的网络来初始化，并简单地对其进行分类训练。在微调中，我们可以保留早期层的权重，因为观察发现早期层包含更通用的特征，如边缘、色块，并且对许多视觉任务更为常见。因此，我们只需微调那些更特定于类别细节的后期层。

通过迁移学习，与从头开始训练网络相比，我们不需要那么大的数据集。我们可以将所需的图像数量从数十万甚至数百万张减少到仅仅几千张。由于初始化的缘故，重新训练过程中的训练时间也得到了加速。

在下面的练习中，我们将对一个在ImageNet（超过1400万张图像，包含1000个类别）上预训练的ResNet50进行微调，用于相同的水果分类任务。为了加速训练过程，我们将冻结ResNet，只训练最后一个线性层。

```python
from tensorflow.keras.applications.resnet import ResNet50
resnet_model = ResNet50(include_top=False, weights='imagenet',
    input_shape=(100,100,3))
resnet_model.trainable = False

from tensorflow.keras.layers import Conv2D, MaxPooling2D,
    Flatten, Dense, Dropout, InputLayer, GlobalAveragePooling2D
from tensorflow.keras.models import Sequential
from tensorflow.keras import optimizers
model = Sequential()
model.add(resnet_model)
model.add(GlobalAveragePooling2D())
model.add(Dense(num_classes, activation='softmax'))
model.compile(loss=keras.losses.categorical_crossentropy,
    optimizer=optimizers.Adam(), metrics=['accuracy'])
```

```python
model.summary()
```

```
Model: "sequential_1"
_________________________________________________________________
```

| 层 (类型) | 输出形状 | 参数数量 |
|---|---|---|
| resnet50 (模型) | (None, 4, 4, 2048) | 23587712 |
| global_average_pooling2d_1 (全局平均池化2D) | (None, 2048) | 0 |
| dense_1 (全连接层) | (None, 131) | 268419 |
| 总参数: 23,856,131 | | |
| 可训练参数: 268,419 | | |
| 不可训练参数: 23,587,712 | | |

```python
model.fit(train_data, epochs=1)
```

```
6770/6770 [==============================] - 388s 57ms/step - loss: 0.1312 - accuracy: 0.9728
```

```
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

## 16.7 使用CNN的其他任务

除了图像分类，CNN还用于许多其他任务。

### 16.7.1 目标检测

分类任务只告诉我们图像中有什么，而不告诉我们物体在哪里。目标检测是在图像中定位物体的任务。CNN，如ResNets，通常用作目标检测网络的特征提取器。

![](img/fe95169249cfa7d2485028a094921a0b_276_0.png)

**真实标签：**
电视或显示器
电视或显示器 (2)
电视或显示器 (3)
人
遥控器
遥控器 (2)

### 16.7.2 语义分割

使用全卷积网络，我们可以生成输出图，告诉我们每个像素属于哪个类别。这个任务称为语义分割。

![](img/fe95169249cfa7d2485028a094921a0b_277_0.png)

![](img/fe95169249cfa7d2485028a094921a0b_277_1.png)

## 第17章
聊天机器人、语音与自然语言处理

**摘要** 聊天机器人是能够与人进行对话的程序，它们针对特定任务进行训练，例如为家长提供学校信息。本章将提供创建基本聊天机器人所需的技能，使其能够通过语音进行对话。语音转文本工具将用于将语音数据转换为文本数据。将使用长短期记忆单元训练一个编码器-解码器架构模型，用于对话中的问答任务。

**学习成果：**

- 探索Python中的语音转文本功能。
- 以结构化且易于使用的格式表示聊天机器人的文本数据。
- 熟悉编码器-解码器架构。
- 开发一个能够回答问题的聊天机器人。

在本章中，我们将探索Python的语音转文本功能，然后我们将使用Keras函数式API构建一个序列到序列的LSTM模型，创建一个能够回答所提问题的聊天机器人。你可以尝试将这两个程序集成在一起。但请注意，我们提供的代码并未集成这两个组件。

聊天机器人本身已经成为应用程序。你可以选择某个领域或方向，并收集关于各种问题的数据。我们可以为电子商务网站或学校网站构建一个聊天机器人，家长可以在那里获取学校信息。

像Allo这样的消息平台已经实现了聊天机器人服务来吸引用户。著名的[Google Assistant](https://assistant.google.com/)、[Siri](https://www.apple.com/siri/)、[Cortana](https://www.microsoft.com/en-us/cortana)和[Alexa](https://www.amazon.com/alexa)可能就是使用类似的模型构建的。

那么，让我们开始构建我们的聊天机器人吧。

## 17.1 语音转文本

```python
#pip install SpeechRecognition
#pip install pipwin
#pipwin install pyaudio
import speech_recognition as sr
import sys
r = sr.Recognizer()

print("please say something in 4 seconds... and wait for 4 seconds for the answer.....")
print("Accessing Microphone..")

try:
    with sr.Microphone() as source:
        r.adjust_for_ambient_noise(source, duration=2)
        # use the default microphone as the audio source, duration higher means environment noisier
        print("Waiting for you to speak...")
        audio = r.listen(source)  # listen for the first phrase and extract it into audio data

except (ModuleNotFoundError,AttributeError):
    print('Please check installation')
    sys.exit(0)

try:
    print("You said " + r.recognize_google(audio))  # recognize speech using Google Speech Recognition
except LookupError:  # speech is unintelligible
    print("Could not understand audio")

except:
    print("Please retry...")
```

以下代码需要SpeechRecognition、pipwin和pyaudio。请在运行代码前先安装它们。该代码会根据环境噪音进行调整，这有助于捕捉我们所说的话。如果出现错误，请尝试调整`adjust_for_ambient_noise`中的`duration`参数。现在我们已经成功地在`r.recognize_google(audio)`中捕捉到了所说的内容。我们将能够使用这个结果并将其传递给我们的聊天机器人。

## 17.2 导入聊天机器人所需的包

我们将导入TensorFlow和我们喜爱的Keras。同时，我们导入其他有助于定义模型层的模块。

```python
import numpy as np
import tensorflow as tf
import pickle
from tensorflow.keras import layers , activations , models , preprocessing
```

## 17.3 聊天机器人数据预处理

### 17.3.1 下载数据

该数据集来自Kaggle.com上的[chatterbot/english](https://www.kaggle.com/datasets/chatterbot/english)，由[kausr25](https://www.kaggle.com/kausr25)提供。它包含基于多个主题（如食物、历史、人工智能等）的问答对。

原始数据可以从这个仓库找到 -> [https://github.com/shubham0204/Dataset_Archives](https://github.com/shubham0204/Dataset_Archives)

```python
!wget https://github.com/shubham0204/Dataset_Archives/blob/master/chatbot_nlp.zip?raw=true -O chatbot_nlp.zip
!unzip chatbot_nlp.zip
```

### 17.3.2 从文件中读取数据

我们解析每个.yaml文件。

- 如果答案包含两个或更多句子，则将它们连接起来。
- 移除解析数据时产生的不需要的数据类型。
- 在所有答案后附加<START>和<END>。
- 创建一个Tokenizer并将整个词汇表（问题+答案）加载到其中。

```python
from tensorflow.keras import preprocessing , utils
import os
import yaml

dir_path = 'chatbot_nlp/data'
files_list = os.listdir(dir_path + os.sep)

questions = list()
answers = list()

for filepath in files_list:
    stream = open( dir_path + os.sep + filepath , 'rb')
```

docs = yaml.safe_load(stream)
conversations = docs['conversations']
for con in conversations:
    if len( con ) > 2 :
        questions.append(con[0])
        replies = con[ 1 : ]
        ans = ''
        for rep in replies:
            ans += ' ' + rep
        answers.append( ans )
    elif len( con )> 1:
        questions.append(con[0])
        answers.append(con[1])

answers_with_tags = list()
for i in range( len( answers ) ):
    if type( answers[i] ) == str:
        answers_with_tags.append( answers[i] )
    else:
        questions.pop( i )

answers = list()
for i in range( len( answers_with_tags ) ) :
    answers.append( '<START> ' + answers_with_tags[i] + ' <END>' )

tokenizer = preprocessing.text.Tokenizer()
tokenizer.fit_on_texts( questions + answers )
VOCAB_SIZE = len( tokenizer.word_index )+1
print( 'VOCAB SIZE : {}'.format( VOCAB_SIZE ))

## 17.3.3 为 Seq2Seq 模型准备数据

我们的模型需要三个数组，即 `encoder_input_data`、`decoder_input_data` 和 `decoder_output_data`。

对于 `encoder_input_data`：

- 对问题进行分词。将其填充到最大长度。

对于 `decoder_input_data`：

- 对答案进行分词。将其填充到最大长度。

对于 `decoder_output_data`：

- 对答案进行分词。从所有分词后的答案中移除第一个元素。这是之前添加的 `<START>` 元素。

## 17.3 为聊天机器人预处理数据 281

from gensim.models import Word2Vec
import re

vocab = []
for word in tokenizer.word_index:
    vocab.append( word )

def tokenize( sentences ):
    tokens_list = []
    vocabulary = []
    for sentence in sentences:
        sentence = sentence.lower()
        sentence = re.sub( '[^a-zA-Z]', ' ', sentence )
        tokens = sentence.split()
        vocabulary += tokens
        tokens_list.append( tokens )
    return tokens_list , vocabulary

#p = tokenize( questions + answers )
#model = Word2Vec( p[ 0 ] )

#embedding_matrix = np.zeros( ( VOCAB_SIZE , 100 ) )
#for i in range( len( tokenizer.word_index ) ) :
    #embedding_matrix[ i ] = model[ vocab[i] ]

# encoder_input_data
tokenized_questions = tokenizer.texts_to_sequences( questions )
maxlen_questions = max( [ len(x) for x in tokenized_questions ] )
padded_questions = preprocessing.sequence.pad_sequences(
    tokenized_questions , maxlen=maxlen_questions , padding='post' )
encoder_input_data = np.array( padded_questions )
print( encoder_input_data.shape , maxlen_questions )

# decoder_input_data
tokenized_answers = tokenizer.texts_to_sequences( answers )
maxlen_answers = max( [ len(x) for x in tokenized_answers ] )
padded_answers = preprocessing.sequence.pad_sequences(
    tokenized_answers , maxlen=maxlen_answers , padding='post' )
decoder_input_data = np.array( padded_answers )
print( decoder_input_data.shape , maxlen_answers )

# decoder_output_data
tokenized_answers = tokenizer.texts_to_sequences( answers )
for i in range(len(tokenized_answers)) :
    tokenized_answers[i] = tokenized_answers[i][1:]
padded_answers = preprocessing.sequence.pad_sequences(
    tokenized_answers , maxlen=maxlen_answers , padding='post' )
onehot_answers = utils.to_categorical( padded_answers , VOCAB_SIZE )
decoder_output_data = np.array( onehot_answers )
print( decoder_output_data.shape )

tokenized_questions[0],tokenized_questions[1]

padded_questions[0].shape

## 17.4 定义编码器-解码器模型

该模型将包含嵌入层、LSTM 层和全连接层。基本配置如下。

- 2 个输入层：一个用于 `encoder_input_data`，另一个用于 `decoder_input_data`。
- 嵌入层：用于将分词向量转换为固定大小的稠密向量。（**注意：不要忘记这里的 `mask_zero=True` 参数**）
- LSTM 层：提供对长短期记忆单元的访问。

工作原理：

1. `encoder_input_data` 进入嵌入层（`encoder_embedding`）。
2. 嵌入层的输出进入 LSTM 单元，产生 2 个状态向量（`h` 和 `c`，即 `encoder_states`）。
3. 这些状态被设置在解码器的 LSTM 单元中。
4. `decoder_input_data` 通过嵌入层输入。
5. 嵌入向量进入 LSTM 单元（该单元已具有状态）以生成序列。

图片来源：[Hackernoon](https://hackernoon.com)。

encoder_inputs = tf.keras.layers.Input(shape=( maxlen_questions , ))
encoder_embedding = tf.keras.layers.Embedding( VOCAB_SIZE, 200 , mask_zero=True )(encoder_inputs)
encoder_outputs , state_h , state_c = tf.keras.layers.LSTM( 200 , return_state=True )(encoder_embedding)
encoder_states = [ state_h , state_c ]

decoder_inputs = tf.keras.layers.Input(shape=( maxlen_answers , ))
decoder_embedding = tf.keras.layers.Embedding( VOCAB_SIZE, 200 , mask_zero=True)(decoder_inputs)
decoder_lstm = tf.keras.layers.LSTM( 200 , return_state=True , return_sequences=True )
decoder_outputs , _ , _ = decoder_lstm ( decoder_embedding , initial_state=encoder_states )
decoder_dense = tf.keras.layers.Dense( VOCAB_SIZE , activation=tf.keras.activations.softmax )

output = decoder_dense ( decoder_outputs )

model = tf.keras.models.Model([encoder_inputs, decoder_inputs],
    output )
model.compile(optimizer=tf.keras.optimizers.RMSprop(), loss=
    'categorical_crossentropy')

model.summary()

## 17.5 训练模型

我们使用 RMSprop 优化器和 categorical_crossentropy 损失函数训练模型若干个周期。

model.fit([encoder_input_data , decoder_input_data], decoder_
    output_data, batch_size=50, epochs=150, verbose=0 )
model.save( 'model.h5' )

output = model.predict([encoder_input_data[0,np.newaxis],
    decoder_input_data[0,np.newaxis]])

output[0][0]

np.argmax(output[0][0])

tokenizer_dict = { tokenizer.word_index[i]:i for i in
    tokenizer.word_index}
tokenizer_dict

tokenizer_dict[np.argmax(output[0][1])]

tokenizer_dict[np.argmax(output[0][2])]

output = model.predict([encoder_input_data[0,np.newaxis],
    decoder_input_data[0,np.newaxis]])
sampled_word_indexes = np.argmax(output[0],1)
sentence = ""
maxlen_answers = 74
for sampled_word_index in sampled_word_indexes:
    sampled_word = None
    sampled_word = tokenizer_dict[sampled_word_index]
    sentence += ' {}'.format( sampled_word )
    if sampled_word == 'end' or len(sentence.split()) > maxlen_
    answers:
        break
sentence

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
        sentence += ' {}'.format( sampled_word )
        if sampled_word == 'end' or len(sentence.split()) > maxlen_answers:
            break
    print(f"Model prediction: {sentence}")

print_train_result(4)

print_train_result(55)

print_train_result(32)

## 17.6 定义推理模型

我们创建推理模型来帮助预测答案。
**编码器推理模型：** 接收问题作为输入，并输出 LSTM 状态（h 和 c）。
**解码器推理模型：** 接收两个输入，一个是 LSTM 状态（编码器模型的输出），另一个是答案输入序列（不包含 `<start>` 标签的序列）。它将输出我们输入到编码器模型的问题的答案及其状态值。

def make_inference_models():
    encoder_model = tf.keras.models.Model(encoder_inputs, encoder_states)
    decoder_state_input_h = tf.keras.layers.Input(shape=( 200 ,))
    decoder_state_input_c = tf.keras.layers.Input(shape=( 200 ,))
    decoder_states_inputs = [decoder_state_input_h, decoder_state_input_c]

    decoder_outputs, state_h, state_c = decoder_lstm(
        decoder_embedding, initial_state=decoder_states_inputs)
    decoder_states = [state_h, state_c]
    decoder_outputs = decoder_dense(decoder_outputs)
    decoder_model = tf.keras.models.Model(
        [decoder_inputs] + decoder_states_inputs,
        [decoder_outputs] + decoder_states)

    return encoder_model, decoder_model

## 17.7 与我们的聊天机器人对话

首先，我们定义一个方法 `str_to_tokens`，它将字符串问题转换为带填充的整数分词。

def str_to_tokens(sentence: str):
    words = sentence.lower().split()
    tokens_list = list()
    for word in words:
        tokens_list.append(tokenizer.word_index[word])
    return preprocessing.sequence.pad_sequences([tokens_list],
        maxlen=maxlen_questions, padding='post')

1. 首先，我们接收一个问题作为输入，并使用 `enc_model` 预测状态值。
2. 我们将状态值设置在解码器的 LSTM 中。
3. 然后，我们生成一个包含 `<start>` 元素的序列。
4. 我们将此序列输入到 `dec_model` 中。
5. 我们用 `dec_model` 预测的元素替换 `<start>` 元素，并更新状态值。
6. 我们迭代执行上述步骤，直到遇到 `<end>` 标签或达到最大答案长度。

enc_model, dec_model = make_inference_models()

for _ in range(10):
    states_values = enc_model.predict(str_to_tokens(input('Enter question : ')))
    empty_target_seq = np.zeros((1, 1))
    empty_target_seq[0, 0] = tokenizer.word_index['start']

stop_condition = False
decoded_translation = ''
while not stop_condition :
    dec_outputs , h , c = dec_model.predict([ empty_target_seq ] + states_values )
    sampled_word_index = np.argmax( dec_outputs[0 , -1, :] )
    sampled_word = None
    for word , index in tokenizer.word_index.items() :
        if sampled_word_index == index :
            decoded_translation += ' {}'.format( word )
            sampled_word = word

    if sampled_word == 'end' or len(decoded_translation.split()) > maxlen_answers:
        stop_condition = True

    empty_target_seq = np.zeros( ( 1 , 1 ) )
    empty_target_seq[ 0 , 0 ] = sampled_word_index
    states_values = [ h , c ]

print( decoded_translation )

## 17.8 示例代码

```python
from IPython.display import Audio

#https://cloudconvert.com/m4a-to-wav
Path = "C:/Users/User/Dropbox/TT Library/AI Model/Speech & Chatbot & NLP/Recording.wav"

Audio(Path)
```

```python
import wave

audio = wave.open(Path)

from scipy.io import wavfile

fs, x = wavfile.read(Path)
print('Reading with scipy.io.wavfile.read:', x)
```

```python
import speech_recognition as sr

r = sr.Recognizer()
audio1 = sr.AudioFile(Path)
with audio1 as source:
    audio = r.record(source)
    print("Speech to text : " + r.recognize_google(audio))
```

# 第18章
深度卷积生成对抗网络

**摘要** 深度卷积生成对抗网络由两个模型组成，它们通过对抗过程同时进行训练。生成器网络学习生成看起来真实的图像，而判别器网络学习区分真实图像和伪造图像。这个过程训练生成器网络生成可能在原始数据集中找不到的真实图像。

**学习成果：**
- 理解生成模型和判别模型之间的区别。
- 理解生成器和判别器在GAN系统中的作用。
- 训练一个GAN来生成新图像。

## 18.1 什么是GAN？

生成对抗网络（GAN）是当今计算机科学中最有趣的想法之一。两个模型通过对抗过程同时进行训练。*生成器*（“艺术家”）学习创建看起来真实的图像，而*判别器*（“艺术评论家”）学习区分真实图像和伪造图像。

在训练过程中，*生成器*逐渐变得更擅长创建看起来真实的图像，而*判别器*则变得更擅长区分它们。当*判别器*无法再区分真实图像和伪造图像时，该过程达到平衡。

本笔记本在MNIST数据集上演示了这个过程。以下动画显示了*生成器*在训练50个周期后产生的一系列图像。图像从随机噪声开始，随着时间的推移越来越像手写数字。

要了解更多关于GAN的信息，我们推荐MIT的[深度学习入门](https://www.deeplearning.ai/)课程。

## 18.2 设置

以下代码代表了dcgan的设置阶段。

```python
import tensorflow as tf
```

```python
tf.__version__
```

```python
'2.3.0'
```

```python
# To generate GIFs
!pip install -q imageio
!pip install -q git+https://github.com/tensorflow/docs
```

```python
WARNING: You are using pip version 20.2.2; however, version 20.2.3 is available.
You should consider upgrading via the '/tmpfs/src/tf_docs_env/bin/python -m pip install --upgrade pip' command.
WARNING: You are using pip version 20.2.2; however, version 20.2.3 is available.
You should consider upgrading via the '/tmpfs/src/tf_docs_env/bin/python -m pip install --upgrade pip' command.
```

```python
import glob
import imageio
import matplotlib.pyplot as plt
import numpy as np
import os
import PIL
from tensorflow.keras import layers
import time

from IPython import display
```

### 18.2.1 加载和准备数据集

你将使用MNIST数据集来训练生成器和判别器。生成器将生成类似于MNIST数据的手写数字。

```python
(train_images, train_labels), (_, _) = tf.keras.datasets.mnist.load_data()
```

```python
train_images = train_images.reshape(train_images.shape[0], 28, 28, 1).astype('float32')
train_images = (train_images - 127.5) / 127.5 # Normalize the images to [-1, 1]
```

```python
BUFFER_SIZE = 60000
BATCH_SIZE = 256
```

```python
# Batch and shuffle the data
train_dataset = tf.data.Dataset.from_tensor_slices(train_images).shuffle(BUFFER_SIZE).batch(BATCH_SIZE)
```

## 18.3 创建模型

生成器和判别器都使用Keras Sequential API定义。

### 18.3.1 生成器

生成器使用tf.keras.layers.Conv2DTranspose（上采样）层从种子（随机噪声）生成图像。从一个以该种子作为输入的Dense层开始，然后多次上采样，直到达到所需的图像大小28x28x1。注意每层的tf.keras.layers.LeakyReLU激活函数，除了输出层使用tanh。

```python
def make_generator_model():
    model = tf.keras.Sequential()
    model.add(layers.Dense(7*7*256, use_bias=False, input_shape=(100,)))
    model.add(layers.BatchNormalization())
    model.add(layers.LeakyReLU())

    model.add(layers.Reshape((7, 7, 256)))
    assert model.output_shape == (None, 7, 7, 256) # Note: None is the batch size

    model.add(layers.Conv2DTranspose(128, (5, 5), strides=(1, 1), padding='same', use_bias=False))
    assert model.output_shape == (None, 7, 7, 128)
    model.add(layers.BatchNormalization())
    model.add(layers.LeakyReLU())

    model.add(layers.Conv2DTranspose(64, (5, 5), strides=(2, 2), padding='same', use_bias=False))
    assert model.output_shape == (None, 14, 14, 64)
    model.add(layers.BatchNormalization())
    model.add(layers.LeakyReLU())

    model.add(layers.Conv2DTranspose(1, (5, 5), strides=(2, 2),
        padding='same', use_bias=False, activation='tanh'))
    assert model.output_shape == (None, 28, 28, 1)

    return model
```

使用（尚未训练的）生成器创建一张图像。

```python
generator = make_generator_model()

noise = tf.random.normal([1, 100])
generated_image = generator(noise, training=False)

plt.imshow(generated_image[0, :, :, 0], cmap='gray')
```

```python
<matplotlib.image.AxesImage at 0x7f2729b9f6d8>
```

### 18.3.2 判别器

判别器是一个基于CNN的图像分类器。

```python
def make_discriminator_model():
    model = tf.keras.Sequential()
    model.add(layers.Conv2D(64, (5, 5), strides=(2, 2),
                            padding='same',
                            input_shape=[28, 28, 1]))
    model.add(layers.LeakyReLU())
    model.add(layers.Dropout(0.3))

    model.add(layers.Conv2D(128, (5, 5), strides=(2, 2),
                            padding='same'))
    model.add(layers.LeakyReLU())
    model.add(layers.Dropout(0.3))

    model.add(layers.Flatten())
    model.add(layers.Dense(1))

    return model
```

![](img/fe95169249cfa7d2485028a094921a0b_293_0.png)

使用（尚未训练的）判别器将生成的图像分类为真实或伪造。该模型将被训练为对真实图像输出正值，对伪造图像输出负值。

```python
discriminator = make_discriminator_model()
decision = discriminator(generated_image)
print (decision)
```

```python
tf.Tensor([[0.0003284]], shape=(1, 1), dtype=float32)
```

## 18.4 定义损失和优化器

为两个模型定义损失函数和优化器。

```python
# This method returns a helper function to compute cross_entropy loss
cross_entropy = tf.keras.losses.BinaryCrossentropy(from_logits=True)
```

### 18.4.1 判别器损失

此方法量化判别器区分真实图像和伪造图像的能力。它将判别器对真实图像的预测与一个全1数组进行比较，将判别器对伪造（生成）图像的预测与一个全0数组进行比较。

```python
def discriminator_loss(real_output, fake_output):
    real_loss = cross_entropy(tf.ones_like(real_output), real_output)
    fake_loss = cross_entropy(tf.zeros_like(fake_output), fake_output)
    total_loss = real_loss + fake_loss
    return total_loss
```

### 18.4.2 生成器损失

生成器的损失量化了它欺骗判别器的能力。直观地说，如果生成器表现良好，判别器会将伪造图像分类为真实（或1）。在这里，我们将判别器对生成图像的决策与一个全1数组进行比较。

```python
def generator_loss(fake_output):
    return cross_entropy(tf.ones_like(fake_output), fake_output)
```

判别器和生成器的优化器是不同的，因为我们将分别训练两个网络。

```python
generator_optimizer = tf.keras.optimizers.Adam(1e-4)
discriminator_optimizer = tf.keras.optimizers.Adam(1e-4)
```

## 18.5 保存检查点

本笔记本还演示了如何保存和恢复模型，这在长时间运行的训练任务被中断时会很有帮助。

```python
checkpoint_dir = './training_checkpoints'
checkpoint_prefix = os.path.join(checkpoint_dir, "ckpt")
checkpoint = tf.train.Checkpoint(generator_optimizer=generator_optimizer,
                                 discriminator_optimizer=discriminator_optimizer,
                                 generator=generator,
                                 discriminator=discriminator)
```

## 18.6 定义训练循环

```python
EPOCHS = 50
noise_dim = 100
num_examples_to_generate = 16

# 我们将重复使用这个种子（这样更容易）
# 在动画 GIF 中可视化进度）
seed = tf.random.normal([num_examples_to_generate, noise_dim])
```

训练循环从生成器接收一个随机种子作为输入开始。该种子用于生成一张图像。然后，判别器用于对真实图像（从训练集中抽取）和假图像（由生成器生成）进行分类。计算每个模型的损失，并使用梯度来更新生成器和判别器。

```python
# 注意 `tf.function` 的使用
# 此注解会导致函数被“编译”。
@tf.function
def train_step(images):
    noise = tf.random.normal([BATCH_SIZE, noise_dim])

    with tf.GradientTape() as gen_tape, tf.GradientTape() as disc_tape:
        generated_images = generator(noise, training=True)

        real_output = discriminator(images, training=True)
        fake_output = discriminator(generated_images, training=True)

        gen_loss = generator_loss(fake_output)
        disc_loss = discriminator_loss(real_output, fake_output)

    gradients_of_generator = gen_tape.gradient(gen_loss, generator.trainable_variables)
    gradients_of_discriminator = disc_tape.gradient(disc_loss, discriminator.trainable_variables)

    generator_optimizer.apply_gradients(zip(gradients_of_generator, generator.trainable_variables))
    discriminator_optimizer.apply_gradients(zip(gradients_of_discriminator, discriminator.trainable_variables))
```

```python
def train(dataset, epochs):
    for epoch in range(epochs):
        start = time.time()

        for image_batch in dataset:
            train_step(image_batch)

        # 在训练过程中为 GIF 生成图像
        display.clear_output(wait=True)
        generate_and_save_images(generator,
                                epoch + 1,
                                seed)

        # 每 15 个 epoch 保存一次模型
        if (epoch + 1) % 15 == 0:
            checkpoint.save(file_prefix = checkpoint_prefix)

        print ('Time for epoch {} is {} sec'.format(epoch + 1,
                                                    time.time()-start))

    # 在最后一个 epoch 之后生成
    display.clear_output(wait=True)
    generate_and_save_images(generator,
                            epochs,
                            seed)
```

生成并保存图像。

```python
def generate_and_save_images(model, epoch, test_input):
    # 注意 `training` 被设置为 False。
    # 这样所有层都以推理模式运行（批归一化）。
    predictions = model(test_input, training=False)

    fig = plt.figure(figsize=(4,4))

    for i in range(predictions.shape[0]):
        plt.subplot(4, 4, i+1)
        plt.imshow(predictions[i, :, :, 0] * 127.5 + 127.5, cmap='gray')
        plt.axis('off')

    plt.savefig('image_at_epoch_{:04d}.png'.format(epoch))
    plt.show()
```

### 18.6.1 训练模型

调用上面定义的 `train()` 方法来同时训练生成器和判别器。请注意，训练 GAN 可能比较棘手。重要的是生成器和判别器不要相互压制（例如，它们的训练速率应相似）。

在训练开始时，生成的图像看起来像随机噪声。随着训练的进行，生成的数字将看起来越来越真实。大约 50 个 epoch 后，它们类似于 MNIST 数字。在 Colab 的默认设置下，这可能需要大约一分钟/epoch。

```python
train(train_dataset, EPOCHS)
```

![](img/fe95169249cfa7d2485028a094921a0b_297_0.png)

恢复最新的检查点。

```python
checkpoint.restore(tf.train.latest_checkpoint(checkpoint_dir))
```

```
<tensorflow.python.training.tracking.util.CheckpointLoadStatus at 0x7f2729bc3128>
```

### 18.6.2 创建 GIF

```python
# 使用 epoch 号显示单个图像
def display_image(epoch_no):
  return PIL.Image.open('image_at_epoch_{:04d}.png'.format(epoch_no))
```

```python
display_image(EPOCHS)
```

![](img/fe95169249cfa7d2485028a094921a0b_298_0.png)

使用 imageio 使用训练期间保存的图像创建动画 gif。

```python
anim_file = 'dcgan.gif'

with imageio.get_writer(anim_file, mode='I') as writer:
    filenames = glob.glob('image*.png')
    filenames = sorted(filenames)
    for filename in filenames:
        image = imageio.imread(filename)
        writer.append_data(image)
    image = imageio.imread(filename)
    writer.append_data(image)
```

```python
import tensorflow_docs.vis.embed as embed
embed.embed_file(anim_file)
```

```
<IPython.core.display.HTML object>
```

## 最终输出

Epoch 0:

![](img/fe95169249cfa7d2485028a094921a0b_299_0.png)

Epoch 10:

![](img/fe95169249cfa7d2485028a094921a0b_300_0.png)

Epoch 30:

![](img/fe95169249cfa7d2485028a094921a0b_300_1.png)

Epoch 50:

![](img/fe95169249cfa7d2485028a094921a0b_301_0.png)

注意，在大约 40 个 epoch 后，模型学会了如何生成数字。

# 第 19 章
神经风格迁移

**摘要** 神经风格迁移接收一张内容图像和一张风格图像，将它们混合在一起，使得输出图像看起来像内容图像，但以参考图像的风格进行“绘制”。这可以通过使用先前训练好的网络中存在的特征和定义明确的损失函数来实现。定义了一个风格损失来表示图像在风格上与参考图像的接近程度。定义了内容损失以确保原始图像的重要特征得以保留。

**学习成果：**

- 熟悉神经风格迁移。
- 生成风格和内容表示。
- 执行风格迁移。
- 通过正则化减少高频伪影。

本教程使用深度学习将一张图像以另一张图像的风格进行合成（是否曾希望你能像毕加索或梵高那样绘画？）。这被称为*神经风格迁移*，该技术在《艺术风格的神经算法》（Gatys 等人）中概述。

注意：本教程演示了原始的风格迁移算法。它优化图像内容以适应特定风格。现代方法训练模型直接生成风格化图像（类似于 cycleGAN）。这种方法快得多（最高可达 1000 倍）。

有关风格迁移的简单应用，请查看此[教程](https://www.tensorflow.org/tutorials/generative/style_transfer)，了解如何使用来自 [TensorFlow Hub](https://www.tensorflow.org/hub) 的预训练[任意图像风格化模型](https://tfhub.dev/google/arbitrary-image-stylization/v1/256/2)，或如何使用 [TensorFlow Lite](https://www.tensorflow.org/lite/models/style_transfer/overview) 的风格迁移模型。

神经风格迁移是一种优化技术，用于获取两张图像——一张*内容*图像和一张*风格参考*图像（例如著名画家的艺术作品）——并将它们混合在一起，使得输出图像看起来像内容图像，但以风格参考图像的风格进行“绘制”。

这是通过优化输出图像以匹配内容图像的内容统计信息和风格参考图像的风格统计信息来实现的。这些统计信息是使用卷积网络从图像中提取的。

例如，让我们取一张这只狗的图像和瓦西里·康定斯基的《构成第七号》：
黄拉布拉多犬，来自维基共享资源，作者 Elf。许可 CC BY-SA 3.0
现在，如果康定斯基决定专门用这种风格画这只狗的图片，它会是什么样子？像这样？

## 19.1 设置

### 19.1.1 导入和配置模块

```python
import os
import tensorflow as tf
# 从 tensorflow_hub 加载压缩模型
os.environ['TFHUB_MODEL_LOAD_FORMAT'] = 'COMPRESSED'
```

```python
import IPython.display as display

import matplotlib.pyplot as plt
import matplotlib as mpl
mpl.rcParams['figure.figsize'] = (12,12)
mpl.rcParams['axes.grid'] = False

import numpy as np
import PIL.Image
import time
import functools
```

```python
def tensor_to_image(tensor):
  tensor = tensor*255
  tensor = np.array(tensor, dtype=np.uint8)
  if np.ndim(tensor)>3:
    assert tensor.shape[0] == 1
    tensor = tensor[0]
  return PIL.Image.fromarray(tensor)
```

下载图像并选择一张风格图像和一张内容图像：

```python
content_path = tf.keras.utils.get_file('YellowLabradorLooking_new.jpg', 'https://storage.googleapis.com/download.tensorflow.org/example_images/YellowLabradorLooking_new.jpg')
style_path = tf.keras.utils.get_file('kandinsky5.jpg','https://storage.googleapis.com/download.tensorflow.org/example_images/Vassily_Kandinsky%2C_1913_-_Composition_7.jpg')
```

## 19.2 可视化输入

定义一个函数来加载图像，并将其最大尺寸限制为512像素。

```python
def load_img(path_to_img):
    max_dim = 512
    img = tf.io.read_file(path_to_img)
    img = tf.image.decode_image(img, channels=3)
    img = tf.image.convert_image_dtype(img, tf.float32)

    shape = tf.cast(tf.shape(img)[:-1], tf.float32)
    long_dim = max(shape)
    scale = max_dim / long_dim

    new_shape = tf.cast(shape * scale, tf.int32)

    img = tf.image.resize(img, new_shape)
    img = img[tf.newaxis, :]
    return img
```

创建一个简单的函数来显示图像：

```python
def imshow(image, title=None):
    if len(image.shape) > 3:
        image = tf.squeeze(image, axis=0)

    plt.imshow(image)
    if title:
        plt.title(title)
```

```python
content_image = load_img(content_path)
style_image = load_img(style_path)

plt.subplot(1, 2, 1)
imshow(content_image, 'Content Image')

plt.subplot(1, 2, 2)
imshow(style_image, 'Style Image')
```

![](img/fe95169249cfa7d2485028a094921a0b_304_0.png)

![](img/fe95169249cfa7d2485028a094921a0b_304_1.png)

## 19.3 使用 TF-Hub 进行快速风格迁移

本教程演示了原始的风格迁移算法，该算法通过优化图像内容以匹配特定风格。在深入细节之前，让我们先看看 TensorFlow Hub 模型是如何实现的：

```python
import tensorflow_hub as hub
hub_model = hub.load('https://tfhub.dev/google/magenta/arbitrary-image-stylization-v1-256/2')
stylized_image = hub_model(tf.constant(content_image), tf.constant(style_image))[0]
tensor_to_image(stylized_image)
```

![](img/fe95169249cfa7d2485028a094921a0b_305_0.png)

## 19.4 定义内容和风格表示

使用模型的中间层来获取图像的*内容*和*风格*表示。从网络的输入层开始，前几层的激活值代表低级特征，如边缘和纹理。随着在网络中深入，最后几层代表更高级的特征——如*轮子*或*眼睛*这样的物体部件。在本例中，你使用的是VGG19网络架构，一个预训练的图像分类网络。这些中间层对于定义图像的内容和风格表示是必要的。对于输入图像，尝试在这些中间层匹配相应的风格和内容目标表示。

加载一个VGG19并在我们的图像上进行测试运行，以确保其正确使用：

```python
x = tf.keras.applications.vgg19.preprocess_input(content_image*255)
x = tf.image.resize(x, (224, 224))
vgg = tf.keras.applications.VGG19(include_top=True, weights='imagenet')
prediction_probabilities = vgg(x)
prediction_probabilities.shape
```

```
TensorShape([1, 1000])
```

```python
predicted_top_5 = tf.keras.applications.vgg19.decode_predictions(prediction_probabilities.numpy())[0]
[(class_name, prob) for (number, class_name, prob) in predicted_top_5]
```

```
Downloading data from https://storage.googleapis.com/download.tensorflow.org/data/imagenet_class_index.json
40960/35363 [==============================] - 0s 0us/step
```

```
[('Labrador_retriever', 0.49317262),
 ('golden_retriever', 0.23665187),
 ('kuvasz', 0.036357313),
 ('Chesapeake_Bay_retriever', 0.024182774),
 ('Greater_Swiss_Mountain_dog', 0.018646035)]
```

现在加载一个不带分类头的VGG19，并列出层名称

```python
vgg = tf.keras.applications.VGG19(include_top=False, weights='imagenet')

print()
for layer in vgg.layers:
    print(layer.name)
```

```
Downloading data from https://storage.googleapis.com/tensorflow/keras-applications/vgg19/vgg19_weights_tf_dim_ordering_tf_kernels_notop.h5
80142336/80134624 [==============================] - 2s 0us/step

input_2
block1_conv1
block1_conv2
block1_pool
block2_conv1
block2_conv2
block2_pool
block3_conv1
block3_conv2
block3_conv3
block3_conv4
block3_pool
block4_conv1
block4_conv2
block4_conv3
block4_conv4
block4_pool
block5_conv1
block5_conv2
block5_conv3
block5_conv4
block5_pool
```

从网络中选择中间层来表示图像的风格和内容：

```python
content_layers = ['block5_conv2']

style_layers = ['block1_conv1',
                'block2_conv1',
                'block3_conv1',
                'block4_conv1',
                'block5_conv1']

num_content_layers = len(content_layers)
num_style_layers = len(style_layers)
```

### 19.4.1 用于风格和内容的中间层

那么，为什么我们预训练图像分类网络中的这些中间输出能够让我们定义风格和内容表示呢？

从高层次来看，为了使网络能够执行图像分类（这是该网络被训练来做的），它必须理解图像。这需要将原始图像作为输入像素，并构建一个内部表示，将原始图像像素转换为对图像中存在的特征的复杂理解。

这也是卷积神经网络能够良好泛化的原因之一：它们能够捕捉到类别（例如猫与狗）中与背景噪声和其他干扰无关的不变性和定义性特征。因此，在原始图像被输入模型和输出分类标签之间的某个地方，模型充当了一个复杂的特征提取器。通过访问模型的中间层，你能够描述输入图像的内容和风格。

## 19.5 构建模型

tf.keras.applications 中的网络设计使得你可以使用 Keras 函数式 API 轻松提取中间层的值。
要使用函数式 API 定义模型，请指定输入和输出：
`model = Model(inputs, outputs)`
以下函数构建了一个 VGG19 模型，该模型返回一个中间层输出的列表：

```python
def vgg_layers(layer_names):
    """ Creates a vgg model that returns a list of intermediate
    output values."""
    # Load our model. Load pretrained VGG, trained on imagenet
    data
    vgg = tf.keras.applications.VGG19(include_top=False, weights=
    'imagenet')
    vgg.trainable = False

    outputs = [vgg.get_layer(name).output for name in layer_
    names]

    model = tf.keras.Model([vgg.input], outputs)
    return model
```

然后创建模型：

```python
style_extractor = vgg_layers(style_layers)
style_outputs = style_extractor(style_image*255)

#Look at the statistics of each layer's output
for name, output in zip(style_layers, style_outputs):
    print(name)
    print("  shape: ", output.numpy().shape)
    print("  min: ", output.numpy().min())
    print("  max: ", output.numpy().max())
    print("  mean: ", output.numpy().mean())
    print()
```

```
block1_conv1
  shape:  (1, 336, 512, 64)
  min:  0.0
  max:  835.5255
  mean:  33.97525

block2_conv1
  shape:  (1, 168, 256, 128)
  min:  0.0
  max:  4625.8867
  mean:  199.82687

block3_conv1
  shape:  (1, 84, 128, 256)
  min:  0.0
  max:  8789.24
  mean:  230.78099

block4_conv1
  shape:  (1, 42, 64, 512)
  min:  0.0
  max:  21566.133
  mean:  791.24005

block5_conv1
  shape:  (1, 21, 32, 512)
  min:  0.0
  max:  3189.2532
  mean:  59.179478
```

## 19.6 计算风格

图像的内容由中间特征图的值表示。

事实证明，图像的风格可以通过不同特征图上的均值和相关性来描述。通过计算特征向量在每个位置与其自身的外积，并在所有位置上对该外积取平均，可以计算出包含此信息的Gram矩阵。对于特定层，该Gram矩阵可以计算为

$$G_{cd}^l = \frac{\sum_{ij} F_{ijc}^l(x) F_{ijd}^l(x)}{IJ}$$

这可以使用 `tf.linalg.einsum` 函数简洁地实现：

```python
def gram_matrix(input_tensor):
    result = tf.linalg.einsum('bijc,bijd->bcd', input_tensor,
                             input_tensor)
    input_shape = tf.shape(input_tensor)
    num_locations = tf.cast(input_shape[1]*input_shape[2], tf.
                            float32)
    return result/(num_locations)
```

## 19.7 提取风格与内容

构建一个返回风格和内容张量的模型。

```python
class StyleContentModel(tf.keras.models.Model):
  def __init__(self, style_layers, content_layers):
    super(StyleContentModel, self).__init__()
    self.vgg = vgg_layers(style_layers + content_layers)
    self.style_layers = style_layers
    self.content_layers = content_layers
    self.num_style_layers = len(style_layers)
    self.vgg.trainable = False

  def call(self, inputs):
    "Expects float input in [0,1]"
    inputs = inputs*255.0
    preprocessed_input = tf.keras.applications.vgg19.preprocess_input(inputs)
    outputs = self.vgg(preprocessed_input)
    style_outputs, content_outputs = (outputs[:self.num_style_layers],
                                      outputs[self.num_style_layers:])

    style_outputs = [gram_matrix(style_output)
                     for style_output in style_outputs]

    content_dict = {content_name:value
                    for content_name, value
                    in zip(self.content_layers, content_outputs)}

    style_dict = {style_name:value
                  for style_name, value
                  in zip(self.style_layers, style_outputs)}

    return {'content':content_dict, 'style':style_dict}
```

当对图像调用此模型时，它会返回 `style_layers` 的格拉姆矩阵（风格）和 `content_layers` 的内容：

```python
extractor = StyleContentModel(style_layers, content_layers)

results = extractor(tf.constant(content_image))

print('Styles:')
for name, output in sorted(results['style'].items()):
  print("  ", name)
  print("    shape: ", output.numpy().shape)
  print("    min: ", output.numpy().min())
  print("    max: ", output.numpy().max())
  print("    mean: ", output.numpy().mean())

print()

print("Contents:")
for name, output in sorted(results['content'].items()):
    print("  ", name)
    print("    shape: ", output.numpy().shape)
    print("    min: ", output.numpy().min())
    print("    max: ", output.numpy().max())
    print("    mean: ", output.numpy().mean())
```

```
Styles:
  block1_conv1
    shape:  (1, 64, 64)
    min:  0.005522847
    max:  28014.559
    mean:  263.79025

  block2_conv1
    shape:  (1, 128, 128)
    min:  0.0
    max:  61479.49
    mean:  9100.949

  block3_conv1
    shape:  (1, 256, 256)
    min:  0.0
    max:  545623.44
    mean:  7660.9766

  block4_conv1
    shape:  (1, 512, 512)
    min:  0.0
    max:  4320501.0
    mean:  134288.86

  block5_conv1
    shape:  (1, 512, 512)
    min:  0.0
    max:  110005.38
    mean:  1487.0381

Contents:
  block5_conv2
    shape:  (1, 26, 32, 512)
    min:  0.0
    max:  2410.8796
    mean:  13.764152
```

## 19.8 运行梯度下降

有了这个风格和内容提取器，你现在可以实现风格迁移算法了。方法是计算图像输出相对于每个目标的均方误差，然后对这些损失进行加权求和。

设置你的风格和内容目标值：

```python
style_targets = extractor(style_image)['style']
content_targets = extractor(content_image)['content']
```

定义一个 `tf.Variable` 来包含要优化的图像。为了加快速度，用内容图像初始化它（`tf.Variable` 必须与内容图像形状相同）：

```python
image = tf.Variable(content_image)
```

由于这是一个浮点图像，定义一个函数将像素值保持在 0 到 1 之间：

```python
def clip_0_1(image):
    return tf.clip_by_value(image, clip_value_min=0.0, clip_value_max=1.0)
```

创建一个优化器。论文推荐使用 LBFGS，但 Adam 也可以：

```python
opt = tf.optimizers.Adam(learning_rate=0.02, beta_1=0.99, epsilon=1e-1)
```

为了进行优化，使用两种损失的加权组合来获得总损失：

```python
style_weight=1e-2
content_weight=1e4
```

```python
def style_content_loss(outputs):
    style_outputs = outputs['style']
    content_outputs = outputs['content']
    style_loss = tf.add_n([tf.reduce_mean((style_outputs[name]-style_targets[name])**2)
                           for name in style_outputs.keys()])
    style_loss *= style_weight / num_style_layers

    content_loss = tf.add_n([tf.reduce_mean((content_outputs[name]-content_targets[name])**2)
                             for name in content_outputs.keys()])
    content_loss *= content_weight / num_content_layers
    loss = style_loss + content_loss
    return loss
```

使用 `tf.GradientTape` 来更新图像。

```python
@tf.function()
def train_step(image):
    with tf.GradientTape() as tape:
        outputs = extractor(image)
        loss = style_content_loss(outputs)

    grad = tape.gradient(loss, image)
    opt.apply_gradients([(grad, image)])
    image.assign(clip_0_1(image))
```

现在运行几个步骤来测试：

```python
train_step(image)
train_step(image)
train_step(image)
tensor_to_image(image)
```

既然它能工作，就进行更长时间的优化：

```python
import time
start = time.time()

epochs = 10
steps_per_epoch = 100

step = 0
for n in range(epochs):
    for m in range(steps_per_epoch):
        step += 1
        train_step(image)
        print(".", end='')
    display.clear_output(wait=True)
    display.display(tensor_to_image(image))
    print("Train step: {}".format(step))

end = time.time()
print("Total time: {:.1f}".format(end-start))
```

```
Train step: 1000
Total time: 20.3
```

## 19.9 全变差损失

这个基本实现的一个缺点是它会产生很多高频伪影。通过在图像的高频分量上使用显式的正则化项来减少这些伪影。在风格迁移中，这通常被称为 *全变差损失*：

```python
def high_pass_x_y(image):
    x_var = image[:,1:,:,:] - image[:,:-1,:,:]
    y_var = image[:,:,1:,:] - image[:,:,:-1,:]

    return x_var, y_var
```

```python
x_deltas, y_deltas = high_pass_x_y(content_image)

plt.figure(figsize=(14,10))
plt.subplot(2,2,1)
imshow(clip_0_1(2*y_deltas+0.5), "Horizontal Deltas: Original")

plt.subplot(2,2,2)
imshow(clip_0_1(2*x_deltas+0.5), "Vertical Deltas: Original")

x_deltas, y_deltas = high_pass_x_y(image)

plt.subplot(2,2,3)
imshow(clip_0_1(2*y_deltas+0.5), "Horizontal Deltas: Styled")

plt.subplot(2,2,4)
imshow(clip_0_1(2*x_deltas+0.5), "Vertical Deltas: Styled")
```

这显示了高频分量是如何增加的。
此外，这个高频分量基本上是一个边缘检测器。例如，你可以从 Sobel 边缘检测器获得类似的输出：

```python
plt.figure(figsize=(14,10))

sobel = tf.image.sobel_edges(content_image)
plt.subplot(1,2,1)
imshow(clip_0_1(sobel[...,0]/4+0.5), "Horizontal Sobel-edges")
plt.subplot(1,2,2)
imshow(clip_0_1(sobel[...,1]/4+0.5), "Vertical Sobel-edges")
```

与此相关的正则化损失是值的平方和：

```python
def total_variation_loss(image):
    x_deltas, y_deltas = high_pass_x_y(image)
    return tf.reduce_sum(tf.abs(x_deltas)) + tf.reduce_sum(tf.abs(y_deltas))
```

```python
total_variation_loss(image).numpy()
```

```
149362.55
```

这演示了它的作用。但没有必要自己实现它，TensorFlow 包含一个标准实现：

```python
tf.image.total_variation(image).numpy()
```

```
array([149362.55], dtype=float32)
```

## 19.10 重新运行优化

为 `total_variation_loss` 选择一个权重：

```python
total_variation_weight=30
```

现在将其包含在 `train_step` 函数中：

```python
@tf.function()
def train_step(image):
  with tf.GradientTape() as tape:
    outputs = extractor(image)
    loss = style_content_loss(outputs)
    loss += total_variation_weight*tf.image.total_variation(image)

  grad = tape.gradient(loss, image)
  opt.apply_gradients([(grad, image)])
  image.assign(clip_0_1(image))
```

重新初始化优化变量：

```python
image = tf.Variable(content_image)
```

并运行优化：

```python
import time
start = time.time()

epochs = 10
steps_per_epoch = 100

step = 0
for n in range(epochs):
  for m in range(steps_per_epoch):
    step += 1
    train_step(image)
    print(".", end='')
  display.clear_output(wait=True)
  display.display(tensor_to_image(image))
  print("Train step: {}".format(step))

end = time.time()
print("Total time: {:.1f}".format(end-start))
```

## 第20章
强化学习

**摘要** 强化学习旨在开发一种能够通过奖励和惩罚来实现特定目标的算法。通过定义状态，使算法能够理解其当前环境，并选择可执行的特定动作。Q-learning是更新Q表以记录最大预期未来奖励的过程。算法在学习过程中需要在探索与利用之间取得平衡。

**学习成果：**

- 了解强化学习的基本理论。
- 探索Q-learning的工作原理。
- Q-learning之后的下一步是什么。

我们大多数人可能都听说过AI自行学习玩电脑游戏。一个非常著名的例子是Deepmind。当Deepmind的AlphaGo程序赢得围棋世界冠军时，震惊了世界。近年来，AI已经能够在策略游戏中击败人类玩家。其中一个例子是OpenAI的AlphaStar。这里的难度更大，因为这类游戏需要长期的战略规划。

> 职业星际争霸选手达里奥·“TLO”·温施评论道：“我发现AlphaStar的游戏玩法令人难以置信地令人印象深刻——该系统非常擅长评估其战略位置，并且确切地知道何时与对手交战或脱离接触。虽然AlphaStar拥有出色且精确的控制，但它并不感觉超人——当然不是人类理论上无法达到的水平。总体而言，它感觉非常公平——就像在玩一场‘真正的’星际争霸游戏。”

## 20.1 强化学习类比

考虑教狗新技巧的场景。狗不懂人类语言，所以我们无法告诉它该做什么。相反，我们可以创造一种情境或提示，狗会尝试以不同的方式做出反应。如果狗的反应符合预期，我们就用它们最喜欢的零食奖励它们。猜猜看，下次狗遇到相同情况时，它会以更大的热情执行类似动作，期待得到更多食物。这就像是从积极经验中学习“该做什么”。同样，当面对负面经验时，狗往往会学习不该做什么。例如，每当狗表现不佳时，我们就会责备它。这有助于狗理解并强化可取的行为。同时，狗会避免不可取的行为。

这正是强化学习在更广泛意义上的工作原理：

- 你的狗是一个暴露在环境中的“智能体”。环境可以是你的家，和你在一起。
- 它们遇到的情况类似于状态。状态的一个例子可以是你的狗站着，你在客厅用特定的语气说出特定的词语。
- 我们的智能体通过执行动作从一个“状态”过渡到另一个“状态”来做出反应，例如你的狗从站立变为坐下。过渡后，它们可能会收到奖励或惩罚作为回报。你给它们零食！或者用“不”作为惩罚。策略是在给定状态下选择动作以期望获得更好结果的策略。

以下是一些需要注意的点：

- 贪婪（追求当前奖励）并不总是好的。
  - 有些事情容易做，能带来即时满足感，而有些事情能提供长期奖励。目标不是贪婪地寻求快速的即时奖励，而是优化整个训练过程中的最大奖励。
- 序列在强化学习中很重要
  - 智能体的奖励不仅取决于当前状态，还取决于整个状态历史。与监督学习不同，这里的时间步长和状态-动作-奖励的序列很重要。

## 20.2 Q-learning

在下面的例子中，我们将使用OpenAI Gym的出租车环境。

```python
import sys
sys.tracebacklimit = 0
import gym
import numpy as np
import random
from IPython.display import clear_output
from IPython.display import Markdown, display
def printmd(string):
    display(Markdown(string))
```

```python
# 初始化 Taxi-V2 环境
env = gym.make("Taxi-v3").env

# 初始化任意值
q_table = np.zeros([env.observation_space.n, env.action_space.n])

# 超参数
alpha = 0.7 # 动量 0.2，当前 0.8 贪婪，0.2 用于减少波动和反复
gamma = 0.2 # 学习率 0.1 贪婪度为 10%
epsilon = 0.4 # 探索 10% 利用 90%

all_epochs = []
all_penalties = []
training_memory = []

for i in range(1, 50000):
    state = env.reset()

    # 初始化变量
    epochs, penalties, reward, = 0, 0, 0
    done = False

    # 训练
    while not done:
        if random.uniform(0, 1) < epsilon:
            # 检查动作空间
            action = env.action_space.sample() # 用于探索
        else:
            # 检查学习到的值
            action = np.argmax(q_table[state]) # 用于利用

        next_state, reward, done, info = env.step(action) # gym生成，环境已为你设置好

        old_value = q_table[state, action]
        next_max = np.max(q_table[next_state]) # 从q表中取最高值用于利用

        # 更新新值
        new_value = (1 - alpha) * old_value + alpha * \
            (reward + gamma * next_max)
        q_table[state, action] = new_value

        # 用于性能评估的惩罚
        if reward == -10:
            penalties += 1

        state = next_state
        epochs += 1

    if i % 100 == 0:
        training_memory.append(q_table.copy())
        clear_output(wait=True)
        print("Episode:", i)
        print("Saved q_table during training:", i)

print("Training finished.")
print(q_table)
```

```
Episode: 49900
Saved q_table during training: 49900
Training finished.
[[  0.           0.           0.           0.           0.
   0.        ]
 [ -1.24999956 -1.24999782 -1.24999956 -1.24999782 -1.
  -24998912
  -10.24999782]
 [ -1.249728   -1.24864    -1.249728   -1.24864    -1.2432
  -10.24864   ]
 ...
 [ -1.2432     -1.216      -1.2432     -1.24864   -10.2432
  -10.2432    ]
 [ -1.24998912 -1.2499456  -1.24998912 -1.2499456 -10.
  -24998912
  -10.24998912]
 [ -0.4        -1.08       -0.4         3.         -9.4
  -9.4        ]]]
```

**网格世界中有四个指定位置，分别用R（红）、B（蓝）、G（绿）和Y（黄）表示。当情节开始时，出租车从一个随机方格出发，乘客位于一个随机位置。出租车驶向乘客位置，接上乘客，驶向乘客的目的地（四个指定位置中的另一个），然后放下乘客。乘客放下后，情节结束。由于有25个出租车位置、5个可能的乘客位置（包括乘客在出租车内的情况）和4个目的地位置，因此共有500个离散状态。动作：有6个离散确定性动作：**

```
0: 向南移动
1: 向北移动
2: 向东移动
3: 向西移动
4: 接乘客
5: 放乘客
```

奖励：每个动作的奖励为-1，成功送达乘客的额外奖励为+20。非法执行“接乘客”和“放乘客”动作的奖励为-10。渲染：

```
蓝色：乘客
品红色：目的地
黄色：空出租车
绿色：满载出租车
其他字母：位置
```

状态空间由以下表示：(出租车行, 出租车列, 乘客位置, 目的地)。
这里，数组中的最高数字代表出租车智能体将采取的动作。

```python
# 在状态499，我肯定会向西移动
state = 499
print(training_memory[0][state])
print(training_memory[20][state])
print(training_memory[50][state])
print(training_memory[200][state])
```

```
[-1.008    -1.0682761 -1.1004    2.72055  -9.2274  -9.1  → ]
[-0.40000039 -1.07648283 -0.40000128  3.        -9.39958914 - →9.39998055]
[-0.4  -1.08 -0.4   3.   -9.4  -9.4 ]
[-0.4  -1.08 -0.4   3.   -9.4  -9.4 ]
```

```python
# 在状态77，我肯定会向东移动
state = 77
print(training_memory[0][state])
print(training_memory[20][state])
print(training_memory[50][state])
print(training_memory[200][state])
```

```
[-1.07999095 -1.008    3.        -1.08309178 -9.1  - →9.18424273]
[-1.08 -0.4   3.   -1.08 -9.4  -9.4 ]
[-1.08 -0.4   3.   -1.08 -9.4  -9.4 ]
[-1.08 -0.4   3.   -1.08 -9.4  -9.4 ]
```

```python
# 为了展示在状态393，动作是如何演变的
from IPython.display import Markdown, display
def printmd(string):
    display(Markdown(string))
```

```python
action_dict = {0: "向南移动"
,1: "向北移动"
```

## 20.3 运行训练好的出租车

```python
,2: "move east"
,3: "move west"
,4: "pickup passenger"
,5: "dropoff passenger"
}

ENV_STATE = env.reset()
print(env.render(mode='ansi'))
state_memory = [i[ENV_STATE] for i in training_memory]
printmd("For state **{}**".format(ENV_STATE))
for step, i in enumerate(state_memory):

    if step % 200==0:
        choice = np.argmax(i)
        printmd("for episode in {}, q table action is {} and it will ... **{}**".format(step*100, choice, action_dict[choice]))
        print(i)
        print()
```

```
+----------+
|R: | : :G|
| : | : : |
| : : : : |
| | : | : |
|Y| : |B: |
+----------+
```

对于状态 **369**
在第 0 轮训练中，Q 表选择的动作是 0，它将执行 ... **向南移动**。

```
[ -1.24999822  -1.24999945  -1.24999867  -1.24999849 -10.22355492
 -10.24977275]
```

在第 20000 轮训练中，Q 表选择的动作是 1，它将执行 ... **向北移动**。

```
[ -1.25  -1.25  -1.25  -1.25 -10.25 -10.25]
```

在第 40000 轮训练中，Q 表选择的动作是 1，它将执行 ... **向北移动**。

```
[ -1.25  -1.25  -1.25  -1.25 -10.25 -10.25]
```

这更清晰地展示了状态之间的转换以及将获得的奖励。请注意，对于训练好的模型，奖励始终很高。

## 20.3 运行训练好的出租车

```python
import time
def print_frames(frames):
    for i, frame in enumerate(frames):
        clear_output(wait=True)
        print(frame['frame'])
        print(f"Episode: {frame['episode']}")
        print(f"Timestep: {i + 1}")
        print(f"State: {frame['state']}")
        print(f"Action: {frame['action']}")
        print(f"Reward: {frame['reward']}")
        time.sleep(0.8)

total_epochs, total_penalties = 0, 0
episodes = 10 # Try 10 rounds
frames = []

for ep in range(episodes):
    state = env.reset()
    epochs, penalties, reward = 0, 0, 0

    done = False

    while not done:
        action = np.argmax(q_table[state]) # deterministic (exploit), not stochastic (explore), only explore in training env
        state, reward, done, info = env.step(action) #gym

        if reward == -10:
            penalties += 1

        # Put each rendered frame into dict for animation, gym-generated
        frames.append({
            'frame': env.render(mode='ansi'),
            'episode': ep,
            'state': state,
            'action': action,
            'reward': reward
            }
        )
        epochs += 1

    total_penalties += penalties
    total_epochs += epochs

print_frames(frames)

print(f"Results after {episodes} episodes:")
print(f"Average timesteps per episode: {total_epochs / episodes}")
print(f"Average penalties per episode: {total_penalties / episodes}")
```

```
+----------+
|R:  |  :G|
| :  | : : |
| : : : : |
| |  : | : |
|Y|  : |B: |
+----------+
(Dropoff)

Episode: 9
Timestep: 123
State: 475
Action: 5
Reward: 20
Results after 10 episodes:
Average timesteps per episode: 12.3
Average penalties per episode: 0.0
```

在这里，我们研究了 Q 表在 Q 学习中的应用。然而，由于我们处理的是有限状态，这只是一个基础示例。对于无限状态，我们将不得不依赖深度学习模型而不是表格。这被称为深度 Q 学习，此处不作介绍。

# 参考文献

1.  Brownlee J (2019) A gentle introduction to generative adversarial networks (gans). In: Machine learning mastery. https://machinelearningmastery.com/what-are-generative-adversarial-networks-gans/. Accessed 8 Oct 2021
2.  Chollet F (2017) The keras blog. In: The Keras Blog ATOM. https://blog.keras.io/a-ten-minute-introduction-to-sequence-to-sequence-learning-in-keras.html. Accessed 8 Oct 2021
3.  Chonyy (2020) Apriori: Association rule mining in-depth explanation and python implementation. In: Medium. https://towardsdatascience.com/apriori-association-rule-mining-explanation-and-python-implementation-290b42afdfc6. Accessed 8 Oct 2021
4.  Dugar P (2021) Attention seq2seq models. In: Medium. https://towardsdatascience.com/day-1-2-attention-seq2seq-models-65df3f49e263. Accessed 8 Oct 2021
5.  eastWillow (2016a) Feature detection and description. In: OpenCV. https://opencv24-python-tutorials.readthedocs.io/en/latest/py_tutorials/py_feature2d/py_table_of_contents_feature2d/py_table_of_contents_feature2d.html#py-table-of-content-feature2d. Accessed 8 Oct 2021
6.  eastWillow (2016b) Image processing in opencv. In: OpenCV. https://opencv24-python-tutorials.readthedocs.io/en/latest/py_tutorials/py_imgproc/py_table_of_contents_imgproc/py_table_of_contents_imgproc.html. Accessed 8 Oct 2021
7.  eastWillow (2016c) Python tutorials. In: OpenCV. https://opencv24-python-tutorials.readthedocs.io/en/latest/py_tutorials/py_tutorials.html. Accessed 8 Oct 2021
8.  eugeneh101 (2021) Eugeneh101/advanced-python: Code like a pro! In: GitHub. https://github.com/eugeneh101/Advanced-Python. Accessed 8 Oct 2021
9.  Folsom R (2019) But, what exactly is ai? In: Medium. https://towardsdatascience.com/but-what-exactly-is-ai-59454770d39b. Accessed 8 Oct 2021
10. Foundation PS (2021) The python standard library. In: The Python Standard Library - Python 3.10.0 documentation. https://docs.python.org/3/library/. Accessed 8 Oct 2021
11. Hurwitt S (2018) Classification in python with scikit-learn and pandas. In: Stack Abuse. https://stackabuse.com/classification-in-python-with-scikit-learn-and-pandas/. Accessed 8 Oct 2021
12. Inc A (2017) In: Conda. https://docs.conda.io/en/latest/. Accessed 8 Oct 2021
13. Inc A (2021) The world's most popular data science platform. In: Anaconda. https://www.anaconda.com/. Accessed 8 Oct 2021
14. Li S (2017) Solving a simple classification problem with python - fruits lovers' edition. In: Medium. https://towardsdatascience.com/solving-a-simple-classification-problem-with-python-fruits-lovers-edition-d20ab6b071d2. Accessed 8 Oct 2021
15. Madushan D (2017) Introduction to k-means clustering. In: Medium. https://medium.com/@dilekamadushan/introduction-to-k-means-clustering-7c0ebc997e00. Accessed 8 Oct 2021
16. Pietro MD (2021) Machine learning with python: classification (complete tutorial). In: Medium. https://towardsdatascience.com/machine-learning-with-python-classification-complete-tutorial-d2c99dc524ec. Accessed 8 Oct 2021
17. Rother K (2018) Krother advanced python: Examples of advanced python programming techniques. In: GitHub. https://github.com/krother/advanced_python. Accessed 8 Oct 2021
18. Saha S (2018) A comprehensive guide to convolutional neural networks the eli5 way. In: Medium. https://towardsdatascience.com/a-comprehensive-guide-to-convolutional-neural-networks-the-eli5-way-3bd2b1164a53. Accessed 8 Oct 2021
19. Scikit-Learn (2021a) 1. supervised learning. In: scikit. https://scikit-learn.org/stable/supervised_learning.html#supervised-learning. Accessed 8 Oct 2021
20. Scikit-Learn (2021b) 1.1. linear models. In: scikit. https://scikit-learn.org/stable/modules/linear_model.html#ordinary-least-squares. Accessed 8 Oct 2021
21. Scikit-Learn (2021c) 1.10. decision trees. In: scikit. https://scikit-learn.org/stable/modules/tree.html#classification. Accessed 8 Oct 2021
22. Scikit-Learn (2021d) 1.11. ensemble methods. In: scikit. https://scikit-learn.org/stable/modules/ensemble.html#forests-of-randomized-trees. Accessed 8 Oct 2021
23. Scikit-Learn (2021e) 1.11. ensemble methods. In: scikit. https://scikit-learn.org/stable/modules/ensemble.html#gradient-tree-boosting. Accessed 8 Oct 2021
24. Scikit-Learn (2021f) 1.13. feature selection. In: scikit. https://scikit-learn.org/stable/modules/feature_selection.html#feature-selection-as-part-of-a-pipeline. Accessed 8 Oct 2021
25. Scikit-Learn (2021g) 1.13. feature selection. In: scikit. https://scikit-learn.org/stable/modules/feature_selection.html#removing-features-with-low-variance. Accessed 8 Oct 2021
26. Scikit-Learn (2021h) 1.17. neural network models (supervised). In: scikit. https://scikit-learn.org/stable/modules/neural_networks_supervised.html#multi-layer-perceptron. Accessed 8 Oct 2021
27. Scikit-Learn (2021i) 1.4. support vector machines. In: scikit. https://scikit-learn.org/stable/modules/svm.html#classification. Accessed 8 Oct 2021
28. Scikit-Learn (2021j) 1.4. support vector machines. In: scikit. https://scikit-learn.org/stable/modules/svm.html#regression. Accessed 8 Oct 2021
29. Singh P (2020) Seq2seq model: Understand seq2seq model architecture. In: Analytics Vidhya. https://www.analyticsvidhya.com/blog/2020/08/a-simple-introduction-to-sequence-to-sequence-models/. Accessed 8 Oct 2021
30. Stojiljkovic M (2021) Linear regression in python. In: Real Python. https://realpython.com/linear-regression-in-python/. Accessed 8 Oct 2021
31. Tensorflow (2021a) Basic classification: Classify images of clothing : Tensorflow core. In: TensorFlow. https://www.tensorflow.org/tutorials/keras/classification. Accessed 8 Oct 2021
32. Tensorflow (2021b) Basic regression: predict fuel efficiency: tensorflow core. In: TensorFlow. https://www.tensorflow.org/tutorials/keras/regression. Accessed 8 Oct 2021
33. Tensorflow (2021c) Basic text classification: tensorflow core. In: TensorFlow. https://www.tensorflow.org/tutorials/keras/text_classification. Accessed 8 Oct 2021
34. Tensorflow (2021d) Classification on imbalanced data: tensorflow core. In: TensorFlow. https://www.tensorflow.org/tutorials/structured_data/imbalanced_data. Accessed 8 Oct 2021
35. Tensorflow (2021e) Deep convolutional generative adversarial network: Tensorflow core. In: TensorFlow. https://www.tensorflow.org/tutorials/generative/dcgan. Accessed 8 Oct 2021
36. Tensorflow (2021f) Neural style transfer: Tensorflow core. In: TensorFlow. https://www.tensorflow.org/tutorials/generative/style_transfer. Accessed 8 Oct 2021
37. Tensorflow (2021g) Overfit and underfit: tensorflow core. In: TensorFlow. https://www.tensorflow.org/tutorials/keras/overfit_and_underfit. Accessed 8 Oct 2021
38. Teoh TT (2021) Ai model. In: Dropbox. https://www.dropbox.com/sh/qi71g59s3caI94q/AACQqaB6mGVSz13PD42oiFzia/AI%20Model?dl=0&subfolder_nav_tracking=1. Accessed 8 Oct 2021
39. vansjaliya M (2020) Market basket analysis using association rule-mining. In: Medium. https://medium.com/analytics-vidhya/market-basket-analysis-using-association-rule-mining-64b4f2ae78cb. Accessed 8 Oct 2021

# 参考文献

40. Whittle M (2021) 使用Python进行商店订单分析。载于：Medium。https://towardsdatascience.com/tagged/association-rule?p=ff13615404e0。访问于2021年10月8日

41. Yin L (2019) 神经网络层总结。载于：Medium。https://medium.com/machine-learning-for-li/different-convolutional-layers-43dc146f4d0e。访问于2021年10月8日

# 索引

**A**
访问钩子, 95
激活函数, 193, 291
Adam, 313
智能体, 322, 325
AlexNet, 269
AlphaGo, 321
AlphaStar, 321
Anaconda, 9, 10, 12–15
前件, 220, 222, 224
Apriori算法, 219–221, 224
参数, 64, 68, 69, 76, 77, 80, 249
算术运算符, 50
关联规则, 219–222
自动导入, 81

**B**
反向传播, 173, 265
Bagging, 171
词袋模型, 227, 231
批归一化, 271
贝叶斯定理, 206
二分类, 183, 187, 194
二元词频, 231
模糊, 252
布尔值, 32, 43, 54, 55, 111, 116
布尔运算符, 43, 54, 111
箱线图, 174–176, 197
内置模块, 72, 111

**C**
可调用对象, 64, 88, 97
聊天机器人, 227, 277–279, 285
类, 63, 66–70, 93, 101, 102, 104, 183, 184, 187, 189, 272, 274, 308
分类, 149, 165, 169, 183, 184, 187–189, 206, 213, 227, 230, 234, 261, 265, 269, 272, 273, 306–308
分类准确率, 184
闭包, 63, 76, 77, 91
聚类, 213, 218
注释, 43, 64, 65, 134
置信度, 184, 219, 221, 222, 224
混淆矩阵, 187, 188, 192
后件, 220, 222, 224
内容表示, 303, 306, 308
轮廓, 243, 247–249
确信度, 221, 222, 224
卷积, 261–265, 269, 274, 289, 303, 308
卷积神经网络, 261, 264, 265, 273, 274, 289, 292, 303, 308
相关性, 164, 166, 171, 172, 257, 258, 310
交叉熵, 194, 196, 202, 211, 259, 268, 272, 283, 293
累积分布函数, 250, 251
CycleGAN, 303

**D**
数据分析, 4, 72, 107, 110, 112, 116, 118, 122, 126, 150, 239
数据清洗, 149, 150, 163, 178
数据类型, 41, 44–46, 48, 279
数据可视化, 149
数据整理, 128, 149, 150
DCGAN, 290
决策树, 170–172, 192, 193, 196, 203
决策树回归, 169, 170
解码器, 277, 280, 282–285
装饰器, 6, 63, 77, 79, 91, 93, 100
深度学习, 7, 165, 289, 303, 328
Deepmind, 321
深度Q学习, 328
全连接层, 269, 282
描述符, 100
字典, 48–50, 60, 68, 104, 116, 232
判别器, 289–296
文档字符串, 65, 67, 72
Dropout, 196, 265
重复项, 152, 153

**E**
边缘, 247, 252, 253, 272, 306
肘部法则, 215–217
嵌入, 281–283, 285
编码器, 277, 280–285
环境, 9, 14, 140, 141, 322, 324
训练轮次, 195, 196, 297
异常, 41, 58, 59

**F**
假阴性, 187
假阳性, 126, 187
特征重要性, 178, 197
微调, 261, 272
展平, 261, 264, 265
浮点数, 44, 50, 110, 111, 130, 131
傅里叶变换, 252
频域, 252
函数, 21, 28, 63–72, 74, 76, 77, 80, 83, 86, 95, 293

**G**
高斯滤波器, 252, 262
泛化, 308
生成对抗网络, 289, 296
生成器, 6, 89, 289–292, 294–296
获取器, 99, 101
格拉姆矩阵, 310, 311

**H**
表头, 127, 232
高频信号, 252
高通滤波器, 253
直方图均衡化, 250, 251
超参数, 262, 263

**I**
图像分类, 261, 269, 273, 292, 306, 308
图像直方图, 243–246
图像处理, 239, 262
Inception Net, 269
缩进, 32–34, 42, 43, 54, 56, 129
推理, 284–286, 296
整数, 44, 50, 56, 64, 111, 129–131
不变性, 264, 308
可迭代对象, 88, 89

**J**
Jupyter Notebook, 15, 17, 20–22, 41–43, 70–72, 111, 112, 118, 126, 138, 240

**K**
关键字参数, 68
关键词提取, 234, 235
K-means, 213–215

**L**
LBFGS, 196, 313
LeakyReLU, 291
提升度, 219, 221, 222, 224
线性回归, 167–169, 188, 189
列表推导式, 6, 57, 75, 86, 131
列表运算符, 51, 52
列表, 27, 31, 32, 41, 46, 48, 52, 53, 60, 64, 110
逻辑条件, 36, 41, 54, 71
逻辑回归, 188, 189, 192, 193, 196
长短期记忆网络, 277, 282–285
循环, 56, 85
损失函数, 194, 283, 293–295, 316
低频信号, 252

**M**
机器学习, 6, 126, 149, 187, 227, 233
魔法函数, 95
魔法方法, 82
魔法方法, 81
映射, 153, 183, 194
均方误差, 163, 169–172, 174, 179, 313
合并, 157
元类, 101, 102, 104
元数据, 125, 127–129, 134, 145
缺失数据, 72, 128, 150
混入类, 93, 94
模块, 29, 63, 64, 69–72, 74, 75, 110, 111, 131, 143, 278
多分类, 184, 187, 193, 194
多标签分类, 184
多重继承, 93

**N**
朴素贝叶斯, 206, 207
自然语言处理, 227, 277
嵌套函数, 76, 80
神经网络, 7, 172–174, 193–196, 202, 203, 261, 263, 265, 272, 308
神经网络架构, 7, 261, 269, 277, 306

**O**
目标检测, 239, 247, 274
面向对象编程, 81, 84, 93
对象, 31, 32, 55, 66, 76, 97, 100, 274
运算符, 41, 43, 45, 50–52, 54, 58
优化器, 283, 293, 294, 313
异常值, 154, 175, 176, 188, 189, 197
过拟合, 172, 196

**P**
包, 7, 13, 14, 27, 29, 30, 69, 75
填充, 263, 280, 285
参数, 7, 64, 168, 173, 176, 204, 262
模式识别, 254
惩罚, 322, 324
感知机, 265
排列, 156
透视, 159
绘图, 27, 118, 138, 144, 254
策略, 322
池化, 261, 264, 265, 269
私有方法, 81, 82
属性, 99, 100, 129, 206

**Q**
Q学习, 321, 322, 328
Q表, 328

**R**
随机森林, 171, 172, 178, 192, 193, 203, 211
回归, 163, 164, 167–169, 174, 183, 188, 189, 192, 193, 196, 213
正则化, 196, 271, 303, 315, 316
强化学习, 321, 322
保留字, 81
重塑, 159
残差连接, 271
Resnet, 269, 271, 272, 274
奖励, 322, 324–328
RMSprop, 196, 283

**S**
作用域, 76, 91
语义分割, 274
句子分类, 227
Seq2Seq, 277, 280
集合, 41, 60
设置器, 99–101
Sigmoid, 189, 193, 194
Sobel滤波器, 262, 316
Softmax, 193, 265
语音, 277
语音转文本, 277, 278
标准化, 185
状态, 167, 282, 284, 285, 322, 324–328
故事叙述, 141, 142
步幅, 263, 264
字符串运算符, 52
字符串, 32, 44, 46, 52, 53, 58, 64
风格表示, 303, 306, 308
风格迁移, 303, 306, 313, 315
子包, 30
子字符串, 53
有监督, 213, 322
支持度, 219, 221, 222, 224
支持向量机, 204–206

**T**
tanh, 291
模板匹配, 239
词频-逆文档频率, 227, 231, 234
文本分类, 227, 234
文本挖掘, 227
时间序列, 132, 143, 145
分词, 280–284, 286
全变差损失, 315, 318
事务数据二进制格式, 219, 220
事务记录, 219
迁移学习, 261, 272
真阴性, 187
真阳性, 187

**U**
欠拟合, 195
无监督, 213, 227
上采样, 291

**V**
梯度消失, 271
变量, 41, 43–46, 50, 54, 58, 64–68, 75, 76, 91, 129, 149, 163, 164, 168, 173, 178, 183
VGG, 269, 306, 307, 309
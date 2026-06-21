
![](img/Image00140.jpg)

# 使用 Python 进行自然语言处理

将深度学习架构应用于 NLP 应用的实践实验室

**萨钦·斯里瓦斯塔瓦**

# 使用 Python 进行自然语言处理

版权所有。未经作者和出版商事先书面许可，不得以任何形式或任何方式复制、存储在检索系统中或传播本书的任何部分，除非在评论文章或评论中嵌入简短引用。

在编写本书时，我们已尽一切努力确保所提供信息的准确性。然而，本书所含信息是按“原样”出售的，不附带任何明示或暗示的保证。作者、出版商或其经销商和分销商均不对因本书直接或间接造成的任何损害或声称造成的损害负责。

作者已尽力通过适当使用大写字母提供本书中提及的所有公司和产品的商标信息。然而，他无法保证这些信息的准确性。

## 前言

以语音转录、机器翻译、对话代理和情感分析形式存在的智能数字助手，被广泛应用于各个领域，以促进人机交互。聊天机器人正成为任何网站不可或缺的一部分；而虚拟助手在家庭和办公空间中也越来越受欢迎。因此，考虑到现有大量资源在**自然语言处理**（**NLP**）概念下涵盖了这些主题，一本涵盖基础和最新技术综合指南，并在此基础上包含使用最流行框架和工具包的实践示例的著作，实属难得。

当我第一次被邀请为本书撰写前言时，我非常高兴地传达了驱动作者们写作此书的热情程度，但同时也不确定如何最好地呈现这本关于**机器学习**（**ML**）用于 NLP 的、真正脱颖而出的最新知识综合指南和实用手册。

主要作者在 ML 领域的声誉无需赘述。Rajesh 和 Rajalingappa 都拥有世界顶尖大学的学术教育背景，并在 ML 开发领域拥有多年的领导经验，这证实了他们领导本书写作的资格。我不仅了解到他们是知识渊博的个人，而且是充满热情的教育者，能够用最简单的语言传达最复杂的概念。Raja 乐于帮助初创公司起步，并以开放的心态向年轻公司提供专业知识的精神令人钦佩。我相信，即使作为本书的读者，你也可以向他提出问题，并确信会得到令人信服的回答。

本书本身组织得非常好，写作目的明确。从解释基础知识的具体示例，到为具有不同深度学习背景的读者提供代码片段，各章节的结构旨在全程保持读者的全部注意力。你将发现最受欢迎的技术与文本处理和分类的最新方法之间令人兴奋的结合。

通过阅读本书，你可以学习如何执行常见的 NLP 任务，例如使用 Python 的自然语言工具包进行文本预处理和探索性分析。你将理解深度神经网络、Google 的 TensorFlow 框架以及**循环神经网络**（**RNN**）的构建模块，包括长短期记忆网络。你还将掌握词嵌入的概念，以实现上下文语义。

在教授了基础知识之后，本书进一步引导你为各种应用开发架构和深度神经网络模型，包括文本分类、文本生成与摘要、问答、语言翻译、语音识别和文本转语音。

本书最后介绍了在各种平台上部署用于 NLP 任务的训练模型的各种方法。在你阅读本书的过程中，你将学习 NLP 中的数据科学范式，并有望如作者所设想的那样，在生产环境中将深度学习模型部署到商业应用中。

萨钦·斯里瓦斯塔瓦

## 贡献者

### 关于作者

**萨钦·斯里瓦斯塔瓦**是一名 ML 开发者。此前，他在社会创新中心工作时，为智慧城市开发了 ML 解决方案，涉及公共交通系统客流分析和建筑能耗优化等领域。他在会议上发表过论文，并在存储和 ML 领域拥有待批专利。

***我要感谢我的父母：Vijay 和 Shobha，在我撰写本书期间给予的支持和理解。***

![](img/Image00000.jpg)

### 关于审稿人

**奥奇蒂亚·金奇**是一名副高级顾问。在他的职业生涯中，他在开发 ERP、使用 Python 的搜索引擎、**单页应用**（**SPA**）以及使用 Node.js、MongoDB 和 AngularJS 的移动应用方面发挥了积极作用。

他因对团队和公司的宝贵贡献而获得了多项奖项。

[**前言** [1]](XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX)

**第 1 章：入门** 8

**NLP 中的基本概念和术语** 8

文本语料库或语料库 9

段落 9

句子 9

短语和单词 10

N-gram 模型 10

词袋模型 10

**NLP 的应用** 11

情感分析 11

命名实体识别 12

实体链接 13

文本翻译 14

自然语言推理 16

语义角色标注 16

关系抽取 17

SQL 查询生成，或语义解析 17

机器理解 19

文本蕴含 21

共指消解 21

搜索 22

问答和聊天机器人 23

文本转语音 23

语音转文本 25

说话人识别 25

口语对话系统 26

其他应用 26

**总结** 27

**第 2 章：使用 NLTK 进行文本分类和词性标注** 28

**安装 NLTK 及其模块** 28

**文本预处理和探索性分析** 30

分词 30

词干提取 32

移除停用词 33

**文本的探索性分析** 34

**词性标注** 37

什么是词性标注？ 38

词性标注的应用 39

训练词性标注器 40

**训练用于电影评论的情感分类器** 44

**训练词袋分类器** 49

**总结** 51

**第 3 章：深度学习和 TensorFlow** 52

**深度学习** 52

感知器 53

激活函数 53

Sigmoid 函数 54

双曲正切函数 55

修正线性单元 55

神经网络 56

独热编码 57

Softmax 函数 57

交叉熵 58

训练神经网络 58

反向传播 58

梯度下降 59

随机梯度下降 60

正则化技术 60

Dropout 61

批量归一化 61

L1 和 L2 归一化 61

卷积神经网络 62

卷积核 62

最大池化 63

循环神经网络 63

长短期记忆网络 64

**TensorFlow** 64

通用图形处理单元 64

CUDA 65

cuDNN 66

安装 66

Hello world! 66

两个数相加 67

TensorBoard 68

Keras 库 69

**总结** 69

**第 4 章：使用浅层模型进行语义嵌入** 70

**词向量** 70

经典方法 71

Word2vec 72

CBOW 模型 74

skip-gram 模型 74

**[ ii ]**

skip-gram 和 CBOW 模型架构的比较 74

构建 skip-gram 模型 75

词嵌入的可视化 78

**从词嵌入到文档嵌入** 83

**Sentence2vec** 83

**Doc2vec** 85

文档嵌入的可视化 86

**总结** 89

**第 5 章：使用 LSTM 进行文本分类** 90

**用于文本分类的数据** 91

**主题建模** 91

主题建模与文本分类 95

**用于文本分类的深度学习元架构** 95

嵌入层 96



深度表示 96

全连接部分 96

**使用 RNN 识别 YouTube 视频评论中的垃圾信息** 97

**使用 CNN 按主题对新闻文章进行分类** 102

**使用 GloVe 词嵌入进行迁移学习** 107

**多标签分类** 111

二元相关性 111

用于多标签分类的深度学习 111

用于文档分类的注意力网络 113

**总结** 115

**第 6 章：使用 CNN 进行搜索和去重** 116

**数据** 117

数据描述 117

**训练模型** 117

文本编码 119

使用 CNN 建模 121

训练 123

推理 126

**总结** 127

**第 7 章：使用字符 LSTM 进行命名实体识别** 128

**使用深度学习进行 NER** 129

数据 129

模型 131

词嵌入 131

代码详解 132

输入 133

词嵌入 133

不同预训练词嵌入的效果 135

神经网络架构 137

**[ iii ]**

解码预测 139

训练步骤 140

改进空间 146

**总结** [147]

**第 8 章：使用 GRU 进行文本生成和摘要** 148

**使用 RNN 生成文本** 148

使用 GRU 生成 Linux 内核代码 149

**文本摘要** 155

抽取式摘要 156

使用 gensim 进行摘要 156

生成式摘要 158

编码器-解码器架构 158

编码器 158

解码器 158

使用 GRU 进行新闻摘要 159

数据准备 159

编码器网络 162

解码器网络 162

序列到序列 164

构建计算图 164

训练 165

推理 167

TensorBoard 可视化 168

最先进的生成式文本摘要 169

**总结** 172

**第 9 章：使用记忆网络进行问答和聊天机器人** 173

**问答任务** 173

问答数据集 174

**用于问答的记忆网络** 174

记忆网络流程概述 175

在 TensorFlow 中编写记忆网络[176]

类构造函数 176

输入模块 177

问题模块 178

记忆模块 178

输出模块 180

整合起来 181

**扩展记忆网络用于对话建模** 182

对话数据集 183

bAbI 对话数据集 183

原始数据格式 185

在 TensorFlow 中编写聊天机器人 186

加载 QA 格式的对话数据集 186

数据向量化 188

将记忆网络模型封装在聊天机器人类中 190

类构造函数 190

为词嵌入查找构建词汇表 191

训练聊天机器人模型 191

在测试集上评估聊天机器人 193

与聊天机器人交互 193

整合所有部分 194

交互式对话示例 195

关于记忆网络及相关文献 196

**总结** 197

**第 10 章：使用基于注意力的模型进行机器翻译** 198

**机器翻译概述** 198

统计机器翻译 199

使用 NLTK SMT 模型进行英法翻译 200

神经机器翻译 202

编码器-解码器网络 202

带注意力的编码器-解码器 204

使用注意力进行法英 NMT 205

数据准备 205

编码器网络 208

解码器网络 209

序列到序列模型 210

构建计算图 211

训练 212

推理 214

TensorBoard 可视化 217

**总结** 218

**第 11 章：使用 DeepSpeech 进行语音识别** 219

**语音识别概述** 219

**构建用于语音识别的 RNN 模型** 220

音频信号表示 220

用于语音数字识别的 LSTM 模型 222

TensorBoard 可视化 224

使用 DeepSpeech 架构进行语音转文本[226]

DeepSpeech 模型概述 226

语音录音数据集 227

预处理音频数据 228

创建模型 230

TensorBoard 可视化 235

语音识别的最新进展[236]

**总结** 238

**第 12 章：使用 Tacotron 进行文本转语音** 239

**文本转语音概述** 240

自然度与可懂度 240

如何评估 TTS 系统的性能？ 241

传统技术——拼接式和参数式模型 241

关于频谱图和梅尔刻度的一些提醒 242

**深度学习中的 TTS** 246

**[ v ]**

简述 WaveNet 246

Tacotron 247

编码器 248

基于注意力的解码器 251

基于 Griffin-Lim 的后处理模块 252

架构细节 252

局限性 252

**使用 Keras 实现 Tacotron** 253

数据集 254

数据准备 255

文本数据准备 256

音频数据准备 257

架构实现 260

预网络 260

编码器和后处理 CBHG 260

注意力 RNN 262

解码器 RNN 262

注意力机制 263

完整架构，带注意力 263

训练和测试 265

**总结** 266

**第 13 章：部署训练好的模型** 267

**提升性能** 267

量化权重 268

MobileNets 268

**TensorFlow Serving** 271

导出训练好的模型 273

提供导出的模型服务 273

**在云端部署** 274

亚马逊网络服务 274

谷歌云平台 278

**在移动设备上部署** 281

iPhone 281

Android 281

**总结** 282

**索引** 283

在深度学习出现之前，传统的**自然语言处理**（**NLP**）方法已被广泛应用于垃圾邮件过滤、情感分类和**词性**（**POS**）标注等任务。这些经典方法利用了序列的统计特征，如词频和共现，以及简单的语言特征。然而，这些技术的主要缺点是它们无法捕捉复杂的语言特征，例如上下文和词内依赖关系。

神经网络和深度学习的最新发展为我们提供了强大的新工具，以在 NLP 任务上达到人类水平的性能，并构建处理自然语言的产品。用于 NLP 的深度学习围绕着词嵌入或向量的概念，也称为 Word2vec，它将单词和短语的含义封装为密集的向量表示。词向量能够比传统的独热表示更好地捕捉单词的语义信息，当与一类称为**循环神经网络**（**RNNs**）的神经网络结合使用时，允许我们以直观的方式处理语言的时间特性。虽然 RNN 只能捕捉局部的词依赖关系，但最近提出的基于向量的注意力和词向量序列对齐操作，允许神经网络建模全局的词内依赖关系，包括上下文。由于其建模语言语法和语义的能力、强大的实证性能以及泛化到新数据的能力，神经网络已成为构建高度复杂商业产品的首选模型，例如搜索引擎、翻译服务和对话系统。

本书介绍了用于 NLP 的深度学习模型的基本构建模块，并探讨了近期文献中的前沿技术。我们采用基于问题的方法，将新模型作为各种 NLP 任务的解决方案进行介绍。我们的重点是提供 Python 中的实用代码实现，这些代码可以应用于您的用例，将人类能力带入您的应用程序。

### **本书适合谁**

本书面向希望利用 NLP 技术开发具有丰富人机交互界面的智能应用程序的开发者。本书假设读者具备**机器学习**（**ML**）或深度学习的入门知识以及中级 Python 编程技能。我们的目标是使用 TensorFlow 框架和 Python，介绍用于 NLP 任务的前沿技术，如情感检测、对话系统、语言翻译、语音转文本等等。



读者将从深度学习的基本概念出发，逐步了解处理自然语言的最先进算法和最佳实践。我们的重点在于使用真实数据实现应用，并将深度学习模型部署到生产环境中，为商业应用赋予人类能力。

### 本书涵盖的内容

第 1 章，*入门*，探讨了自然语言处理的基本概念及其试图解决的各种问题。我们还审视了一些实际应用，让读者感受到利用自然语言处理的广泛应用范围。

第 2 章，*使用 NLTK 进行文本分类和词性标注*，介绍了流行的`NLTK` Python 库。我们将使用`NLTK`来描述基本的自然语言处理任务，如分词、词干提取、标注和经典的文本分类。我们还探索了使用`NLTK`进行词性标注。本章为读者提供了准备数据以输入深度学习模型所需的工具和技术。

第 3 章，*深度学习与 TensorFlow*，介绍了深度学习的基本概念。本章还将帮助读者设置环境和工具，如`TensorFlow`。在本章结束时，读者将理解基本的深度学习概念，如`CNN`、`RNN`、`LSTM`、基于注意力的模型以及自然语言处理中的问题。

第 4 章，*使用浅层模型进行语义嵌入*，探讨了如何识别文档中单词之间的语义关系，并在此过程中获得语料库中单词的向量表示。本章描述了使用神经网络开发词嵌入模型，如`CBOW`。它还描述了开发神经网络模型以获取文档向量的技术。在本章结束时，读者将熟悉训练单词、句子和文档的嵌入；以及可视化简单的网络。

第 5 章，*使用 LSTM 进行文本分类*，讨论了文本分类的各种方法，其中一个具体应用是分类文档中单词或短语的情感。本章介绍了文本分类问题。随后，我们描述了使用`CNN`和`LSTM`开发深度学习模型的技术。本章还解释了使用预训练词嵌入进行文本分类的迁移学习。最后，读者将熟悉实现用于情感分类、垃圾邮件检测的深度学习模型，并使用预训练词嵌入进行自己的分类任务。

第 6 章，*使用 CNN 进行搜索和去重*，涵盖了搜索、匹配和去重文档的问题以及解决这些问题的方法。本章描述了为在语料库中搜索文本而开发深度学习模型。在本章结束时，你将学习实现一个基于`CNN`的深度学习模型，用于搜索和去重文本。

第 7 章，*使用字符 LSTM 进行命名实体识别*，描述了执行`命名实体识别`（`NER`）的方法和途径，这是信息提取的一个子任务，用于定位和分类文档文本中的实体。本章介绍了`NER`问题及其可以应用的领域。然后我们解释了使用基于字符的`LSTM`实现深度学习模型，以使用标记数据集训练识别命名实体。

第 8 章，*使用 GRU 进行文本生成和摘要*，涵盖了用于文本生成任务的方法，其扩展可用于从文本数据创建摘要。然后我们解释了实现用于生成文本的深度学习模型。接着描述了实现基于`GRU`的深度学习模型来总结文本。在本章结束时，读者将学习实现用于文本生成和摘要的深度学习模型的技术。

第 9 章，*使用记忆网络进行问答和聊天机器人*，描述了如何训练深度学习模型来回答问题，并将其扩展以构建聊天机器人。本章介绍了问答问题以及使用深度学习模型构建问答引擎的方法。然后我们描述了如何利用问答引擎构建一个能够像对话一样回答问题的聊天机器人。在本章结束时，你将能够实现一个交互式聊天机器人。

第 10 章，*使用基于注意力的模型进行机器翻译*，涵盖了将文本从一种语言翻译成另一种语言的各种方法，而无需学习任一语言的语法结构。本章介绍了传统的机器翻译方法，如基于`隐马尔可夫模型`（`HMM`）的方法。然后我们解释了实现一个带有注意力的编码器-解码器模型，将文本从法语翻译成英语。在本章结束时，读者将能够实现用于翻译文本的深度学习模型。

第 11 章，*使用 Deep Speech 进行语音识别*，描述了将语音转换为文本的问题，作为对话界面的开端。本章从语音数据的特征提取开始。接着简要介绍了 Deep Speech 架构。然后我们解释了`Deep Speech`架构的详细实现，将语音转录为文本。在本章结束时，读者将具备实现语音转文本深度学习模型的知识。

第 12 章，*使用 Tacotron 进行文本转语音*，描述了将文本转换为语音的问题。本章描述了实现`Tacotron`模型将文本转换为语音。最后，读者将熟悉基于`Tacotron`架构的文本转语音模型的实现。

第 13 章，*部署训练好的模型*，是总结性章节，描述了在各种云平台和移动平台上的模型部署。

### 充分利用本书

本书的先决条件是具备机器学习或深度学习的基础知识以及中级 Python 技能，尽管两者都不是强制性的。我们在第 1 章*入门*中简要介绍了深度学习，涉及多层感知机、`卷积神经网络`（`CNN`）和`RNN`等主题。如果读者了解一般的机器学习概念，如过拟合和模型正则化，以及经典模型，如线性回归和随机森林，将会有所帮助。在更高级的章节中，读者可能会遇到深入的代码演练，这至少需要基本的 Python 编程经验。

本书中的所有代码示例都可以从代码仓库下载，如下一节所述。示例主要利用开源工具和开放数据仓库编写，适用于 Python 3.5 或更高版本。本书中广泛使用的主要库是`TensorFlow`和`NLTK`。这些包的详细安装说明分别可以在第 1 章*入门*和第 2 章*使用 NLTK 进行文本分类和词性标注*中找到。虽然运行示例不需要 GPU，但建议使用配备 GPU 的系统。我们建议在 GPU 上训练本书后半部分的模型，因为更复杂的任务涉及更大的模型和更大的数据集。

### 使用的约定

本书中使用了许多文本约定。

`代码内文本`：表示文本中的代码词、数据库表名、文件夹名、文件名、文件扩展名、路径名、虚拟 URL、用户输入和 Twitter 账号。例如："可以使用`pip`安装程序来安装`NLTK`，并可选择安装`numpy`。"

代码块设置如下：

```
>>> large_words = dict([(k,v) for k,v in frequency_dist.items() if len(k)>3])

>>> frequency_dist = nltk.FreqDist(large_words)
```



```markdown
>>> frequency_dist.plot(50,cumulative=False)

所有命令行输入或输出均按如下格式书写：

```
import nltk

nltk.download()
```

**粗体**：表示新术语、重要词语或屏幕上出现的词语。例如，菜单或对话框中的词语在文本中会这样显示。示例如下：“导航至 **stopwords** 并安装以备后续使用。”

### 评论

请留下您的评论。在阅读并使用本书后，何不在您购买本书的网站上留下评论？潜在读者可以参考您客观的评价来做出购买决策，我们也能了解您对产品的看法，而作为作者，我可以看到您对本书的反馈。谢谢！

# 

### 入门

**自然语言处理**（**NLP**）是利用计算机理解人类语言的领域。它涉及使用计算机分析大量自然语言数据，以提取意义和价值，供现实世界应用使用。虽然 NLP 自 20 世纪 50 年代就已存在，但由于**机器学习**（**ML**）和深度学习的最新进展，该领域的实际应用已取得巨大增长。本书大部分内容将聚焦于 NLP 的各种实际应用，如**文本分类**，以及 NLP 的子任务，如**命名实体识别**（**NER**），并特别强调深度学习方法。在本章中，我们将首先介绍 NLP 的基本概念和术语。随后，我们将讨论一些当前利用 NLP 的应用。

### NLP 中的基本概念和术语

以下是 NLP 中一些重要的术语和概念，主要与语言数据相关。熟悉这些术语和概念将帮助读者快速理解本书后续章节的内容：

![](img/Image00001.gif)

文本语料库或语料库

![](img/Image00001.gif)

段落

![](img/Image00001.gif)

句子

![](img/Image00001.gif)

短语和单词

![](img/Image00001.gif)

N-gram

![](img/Image00001.gif)

词袋模型

我们将在以下各节中解释这些概念。

### 文本语料库或语料库

所有 NLP 任务所依赖的语言数据称为文本语料库，或简称语料库。语料库是一个大型文本数据集，可以是英语、法语等语言中的一种。语料库可以由单个文档或一组文档组成。文本语料库的来源可以是社交网络网站（如 Twitter）、博客网站、开放讨论论坛（如 Stack Overflow）、书籍等。在某些任务（如机器翻译）中，我们需要多语言语料库。例如，为了开发机器翻译模型，我们可能需要同一文档内容的英语和法语翻译。对于语音任务，我们还需要人类语音录音和相应的转录语料库。

在后续的大多数章节中，我们将使用从互联网或开源数据存储库获取的文本语料库和语音录音。对于许多 NLP 任务，语料库会被分割成块以进行进一步分析。这些块可以是段落、句子或单词级别。我们将在以下各节中讨论这些内容。

### 段落

段落是 NLP 任务处理的最大文本单元。段落级别的边界本身可能没有太大用处，除非将其分解为句子。尽管有时段落可能被视为上下文边界。一些 Python 库中提供了可以将文档分割成段落的分词器。我们将在后续章节中查看此类分词器。

### 句子

句子是语言数据的下一个词汇单元级别。句子封装了完整的意义、思想和上下文。它通常根据句号等标点符号确定的边界从段落中提取。句子也可能传达其中表达的观点或情感。通常，句子由**词性**（**POS**）实体组成，如名词、动词、形容词等。有分词器可以根据标点符号将段落分割成句子。

### 短语和单词

短语是句子中一组连续的单词，可以传达特定含义。例如，在句子 *Tomorrow is going to be a rainy day* 中，*going to be a rainy day* 部分表达了一个特定的思想。一些 NLP 任务从句子中提取关键短语，用于搜索和检索应用。下一个最小的文本单元是单词。常见的分词器根据空格和逗号等标点符号将句子分割成文本。NLP 的一个问题是相同单词在不同上下文中含义的歧义性。我们稍后在讨论词嵌入时将看到如何很好地处理这个问题。

### N-gram

字符或单词的序列构成一个 N-gram。例如，字符 unigram 由单个字符组成，bigram 由两个字符的序列组成，以此类推。同样，单词 N-gram 由*n*个单词的序列组成。在 NLP 中，N-gram 被用作文本分类等任务的特征。

### 词袋模型

与 N-gram 相比，词袋模型不考虑单词顺序或序列。它捕获文本语料库中单词的出现频率。词袋模型也被用作情感分析和主题识别等任务的特征。

在以下各节中，我们将概述 NLP 的以下应用：![](img/Image00001.gif)

情感分析

![](img/Image00001.gif)

命名实体识别

![](img/Image00001.gif)

实体链接

![](img/Image00001.gif)

文本翻译

![](img/Image00001.gif)

自然语言接口

![](img/Image00001.gif)

语义角色标注

![](img/Image00001.gif)

关系抽取

![](img/Image00001.gif)

SQL 查询生成或语义解析

![](img/Image00001.gif)

机器理解

![](img/Image00001.gif)

文本蕴含

![](img/Image00001.gif)

共指消解

![](img/Image00001.gif)

搜索

![](img/Image00001.gif)

问答和聊天机器人

![](img/Image00001.gif)

文本转语音

![](img/Image00001.gif)

语音转文本

![](img/Image00001.gif)

说话人识别

![](img/Image00001.gif)

口语对话系统

![](img/Image00001.gif)

其他应用

### NLP 的应用

在本节中，我们将概述 NLP 的主要应用。虽然这里列出的主题并不详尽，但它们将让读者感受到 NLP 应用的广泛范围。

### 情感分析

句子或文本中的情感反映了产生或消费该文本的人的整体积极、消极或中立的观点或思想。它表明一个人对描述文本的主题或上下文是高兴、不高兴还是中立。它可以量化为离散值，例如 1 表示高兴，-1 表示不高兴，0 表示中立；也可以量化为 0-1 的连续值尺度。因此，情感分析是从一段文本中提取该值的过程，这些文本可以来自不同的数据源，如社交网络、产品评论、新闻文章等。情感分析的一个实际应用是在社交网络数据中提取可操作的见解，如客户满意度、产品或品牌受欢迎程度、时尚趋势等。以下截图显示了情感分析的一个应用，用于捕捉关于 Google 的特定新闻文章的整体观点。读者可以参考 Google Cloud 的应用或 API，网址为 `https://cloud.google.com/natural-language/`：

前面的截图表明，情感数据是针对整个文档以及单个句子级别捕获的。

### 命名实体识别
```



命名实体识别（NER）是一种文本标注任务。在 NER 中，一段文本中的单词或标记被标注或分类到不同类别中，例如组织、地点、人物等。实际上，NER 将非结构化文本数据转换为结构化数据，以便后续进行进一步分析。以下截图来自 Google Cloud API 的可视化结果。读者可以通过前面小节提供的链接试用该 API：前面截图中的输出结果展示了 NER 如何从非结构化原始文本中自动提取不同的实体，例如`ORGANISATION`（`Google`）、`PERSON`（`Sundar Pitchai`）、`EVENT`（`CONSUMER ELECTRONICS SHOW`）等。输出还基于情感分析给出了每个标签或类别的情感倾向。读者可以使用之前提供的链接尝试不同的文本。当我们点击`Categories`标签时，可以看到以下内容：

![](img/Image00002.jpg)

前面的截图展示了系统如何利用文本中识别出的命名实体，将特定文本分类到`Computer & Electronics`、`News`等类别中。这种分类称为`主题建模`，是另一项重要的 NLP 任务，用于识别句子或文档的主要主题或话题。

### 实体链接

另一个实际应用是`实体链接`。一个很好的例子可以在 Microsoft Azure 文本分析 API 中找到，地址为`https://azure.microsoft.com/is-is/services/cognitive-services/text-analytics/`。以下截图展示了示例文本的输出：

前面的截图显示了系统如何自动将实体`Seattle`提取为地点。有趣的是，它还通过将`the Space Needle`与`Seattle`关联，正确地将其提取为地标。这表明在提取实体之间的有用关系时，命名实体链接功能非常强大。

### 文本翻译

机器翻译是将给定文本从一种语言翻译成另一种目标语言的任务。首先识别任务的语言，然后将其翻译成目标语言。Google 的翻译应用在旅行中非常实用，消除了语言障碍。最新技术大幅提高了翻译准确度。

以下是使用 Google 翻译（`https://cloud.google.com/translate/`）将`中文`翻译成`英文`的示例：

![](img/Image00003.jpg)

前面的截图还展示了当我们使用 Google 的翻译 API 服务（`https://cdn-images-1.medium.com/max/1600/1*3f4l4lrLFFhgvVsvjhNzAQ.jpeg`）时，翻译文本的 JSON 响应。

### 自然语言推理

`自然语言推理`（`NLI`）任务对前提和假设之间的关系进行分类。在推理过程中，前提和假设作为输入，输出假设在给定前提下是否为真。

### 语义角色标注

`语义角色标注`（`SRL`）确定给定句子与谓词（如动词）之间的关系。有时，推理以问题形式提供。角色的一个例子可能是：某事发生在哪里或何时？以下是来自`http://demo.allennlp.org/semantic-role-labeling`的可视化结果：

![](img/Image00004.jpg)

前面的可视化展示了语义标注，它在不同文本片段之间创建了语义关联，例如`The keys`被`needed`用于`to access the building`的目的。读者可以使用之前提供的 URL 链接尝试不同的示例。

### 关系抽取

`关系抽取`在提供文本和关系类型时预测关系。可能存在无法提取关系的情况。以下截图展示了基于谓词和宾语的关系抽取示例：

![](img/Image00005.jpg) 关系抽取示例

前面的示例展示了从示例文本中提取出的主语、谓词和宾语之间的关系。

### SQL 查询生成或语义解析

语义解析有助于将自然语言转换为 SQL 查询，以便查询数据库。以下截图展示了将自由文本查询转换为 DBpedia 数据库 SPARQL 查询的示例，SPARQL 与 SQL 非常相似：

![](img/Image00006.jpg)

前面的可视化展示了查询`Who is Tom Cruise`被转换为底部的 SPARQL 查询。你可以在`http://quepy.machinalis.com/`尝试其他查询。

### 机器阅读理解

`机器阅读理解`（`MC`）从段落中回答问题。这类似于学生做阅读理解测试。以下截图来自`http://demo.allennlp.org/machine-comprehension`，针对问题`Who stars in The Matrix?`的答案显示在截图中，连同段落一起：

![](img/Image00007.jpg)

我们还可以通过突出显示某些单词来查看模型工作方式的可视化：

![](img/Image00008.jpg)

### 文本蕴含

`文本蕴含`（`TE`）预测不同文本中的事实是否相同。以下是来自`http://demo.allennlp.org/textual-entailment`的可视化结果：

![](img/Image00009.jpg)

前提是：`If you help the needy, God will reward you.` 假设是：`Giving money to the poor has good consequences`。展示了`Entailment`、`Contradiction`和`Neutral`的概率。

### 共指消解

代词消解在有多个人物交互时解决文本中的代词问题。以下是来自`http://demo.allennlp.org/coreference-resolution`的可视化结果：

![](img/Image00010.jpg)

### 搜索

在网站上搜索信息是访问互联网的重要组成部分，也是 NLP 的应用之一。搜索服务由 Bing API 提供，来自`https://azure.microsoft.com/en-us/services/cognitive-services/bing-web-search-api/`：

![](img/Image00011.jpg) 显示优胜美地国家公园的搜索结果

搜索 API 可以与应用程序集成，以提供更好的用户体验。

### 问答系统和聊天机器人

对于问答系统，提供上下文和问题以生成答案。聊天机器人的架构如下截图所示，来自`https://aws.amazon.com/lex/details/`：

![](img/Image00012.jpg) 聊天机器人是特定于应用程序的，因为集成因应用程序而异。

### 文本转语音

有时，需要将文本转换为语音。这对于个人机器人向用户语音回复很有用。

让我们看看如何使用 AWS API 进行文本转语音 Amazon Polly。通过 API，你可以传递文本并将其转换为语音。音频文件可以流式传输或下载。

语音应该听起来自然，以与用户建立联系。Google 可以提供 30 种不同的声音，12 种不同的语言。速度和音调可以调整。访问`https://cloud.google.com/text-to-speech/`并尝试演示。以下截图显示了一个示例；所有参数都可以调整：

![](img/Image00013.jpg) 参数调整

请求可以从任何连接的设备发送，例如手机、汽车、电视等。它可用于客户服务、呈现教育文本或动画内容。

### 语音转文本

有时，需要将语音转换为文本。这是一个语音识别问题。Google 语音识别系统支持 120 种语言。音频可以流式传输，也可以发送预录制的视频。可以对不同类别进行格式化，例如专有名词和标点符号。以下示例来自`https://cloud.google.com/speech-to-text/`：

![](img/Image00014.jpg)



提供了不同的模型，适用于视频、电话和基于搜索的音频。即使在有背景噪音的情况下，这也能工作，并且系统可以过滤不当内容。

### 说话人识别

说话人识别是找出说话人姓名的任务。可以在 `https://azure.microsoft.com/en-us/services/cognitive-services/speaker-recognition/#identification` 查看演示：

![](img/Image00015.jpg) 可以通过音频片段识别多人的声音。

### 语音对话系统

家庭助手，如 Google Voice、Apple 的 Siri 和 Amazon 的 Alexa，都是语音对话系统的例子。所有这些应用，如聊天机器人、语音转文本、文本转语音、说话人识别和搜索，可以组合起来形成语音对话系统的体验。

### 其他应用

自然语言处理还有其他几种应用；以下是一些列表：![](img/Image00001.gif)

**检测垃圾邮件**：我们收到的电子邮件可以被分类为垃圾邮件或非垃圾邮件。

![](img/Image00001.gif)

**新闻分类**：根据几个类别对新闻项目进行分类可能很有用。

![](img/Image00001.gif)

**识别说话人、性别或年龄**：从一段文本中，可以检测出作者的性别和年龄。类似属性可以用语音数据标记。

![](img/Image00001.gif)

**发现主题**：可以识别文章的主题。

![](img/Image00001.gif)

**生成文本**：机器生成的文本有很多有趣的应用。

![](img/Image00001.gif)

**查找重复项**：Skype 推出了实时翻译功能，涉及语音转文本、机器翻译和文本转语音。

![](img/Image00001.gif)

**文本摘要**：摘要任务以文本作为输入，并输出该文本的摘要。摘要通常比原始文本短得多。例如，会议后，可以将会议记录文本进行摘要并发送给每个人。

![](img/Image00001.gif)

**理解段落**：段落理解是高中任务，即根据给定的散文回答问题。

![](img/Image00001.gif)

**成分句法分析**：成分句法分析预测句子的树状结构，将其分解为成分 `http://demo.allennlp.org/constituencyparsing`。

### 总结

在本章中，你学习了自然语言处理的基础知识，并看到了几个有用的应用。你看到了云提供商提供的一些用于访问自然语言处理应用的 API。在了解了云产品之后，你将在未来的章节中学习应用背后的科学。

在下一章中，我们将介绍 NLTK 库的基础知识。我们将涵盖基本的特征工程，并为文本分类编写一个简单的任务。

# 使用 NLTK 进行文本分类和词性标注

`自然语言工具包`（`NLTK`）是一个用于处理`自然语言处理`（`NLP`）任务的 Python 库，范围从分词或分句到执行高级任务，如语法解析和文本分类。`NLTK` 提供了多个模块和接口来处理自然语言，适用于文档主题识别、`词性`（`POS`）标注、情感分析等任务。为了实验各种自然语言处理任务，`NLTK` 还包括了广泛的文本语料库模块，从基本的文本集合到带标签和结构化的文本，如 `WordNet`。虽然 `NLTK` 库提供了大量的 API，但我们只涵盖在实际自然语言处理应用中常用的重要方面。

我们将在本章涵盖以下主题：

![](img/Image00001.gif)

安装 `NLTK` 及其模块

![](img/Image00001.gif)

文本预处理和探索性分析

![](img/Image00001.gif)

文本的探索性分析

![](img/Image00001.gif)

词性标注

![](img/Image00001.gif)

训练电影评论情感分类器

![](img/Image00001.gif)

训练词袋分类器

### 安装 NLTK 及其模块

在开始示例之前，我们将使用 `NLTK` 和其他依赖的 Python 库设置系统。可以使用 `pip` 安装程序来安装 `NLTK`，并可选择安装 `numpy`，如下所示：

```
sudo pip install -U nltk
sudo pip install -U numpy
```

`NLTK` 语料库和各种模块可以使用 Python 交互式 shell 或 Jupyter Notebook 中的通用 `NLTK` 下载器安装，如下所示：

```python
import nltk
nltk.download()
```

前面的命令将打开一个 `NLTK Downloader`，如下所示。选择所需的包或集合：

![](img/Image00016.jpg)

如前面的截图所示，可以选择并安装特定的集合、文本语料库、`NLTK` 模型或包。导航到 `stopwords` 并安装以备将来使用。以下是本章示例所需的模块列表：

| 序号 | 包名 | 描述 |
| :--- | :--- | :--- |
| 1 | `brown` | Brown 文本语料库 |
| 2 | `gutenberg` | Gutenberg 文本语料库 |
| 3 | `max_ne_chunker` | 文本分块模块 |
| 4 | `movie_reviews` | 电影评论情感极性数据 |
| 5 | `product_reviews_1` | 基本产品评论语料库 |
| 6 | `punkt` | 词和句子分词模块 |
| 7 | `treebank` | Penn Treebank 数据集样本 |
| 8 | `twitter_samples` | Twitter 消息样本 |
| 9 | `universal_tagset` | 通用词性标注映射 |
| 10 | `webtext` | 网络文本语料库 |
| 11 | `wordnet` | WordNet 语料库 |
| 12 | `words` | 单词列表 |

### 文本预处理和探索性分析

首先，我们将通过处理一些基本的自然语言处理任务，如文本预处理和探索性分析，来提供 `NLTK` 的实践概述。文本预处理步骤涉及诸如`分词`、`词干提取`和`停用词移除`等任务。可以对准备好的文本数据进行探索性分析，以了解其主要特征，如文本的主要主题和词频分布。

### 分词

词元是任何自然语言处理任务中涉及的基本文本单位。处理文本的第一步是将其分割成词元。`NLTK` 提供了不同类型的`分词器`来完成此操作。我们将看看如何对 `NLTK` 中 `twitter_samples` 语料库的 Twitter 评论进行分词。从现在开始，所有说明的代码都可以在命令行上使用标准 Python 解释器运行：

```python
>>> import nltk
>>> from nltk.corpus import twitter_samples as ts
>>> ts.fileids()
['negative_tweets.json', 'positive_tweets.json',
'tweets.20150430-223406.json']
>>> samples_tw = ts.strings('tweets.20150430-223406.json')
>>> samples_tw[20]
"@B0MBSKARE the anti-Scottish feeling is largely a product of Tory press scaremongering. In practice most people won't give a toss!"
>>> from nltk.tokenize import word_tokenize as wtoken
>>> wtoken(samples_tw[20])
['@', 'B0MBSKARE', 'the', 'anti-Scottish', 'feeling', 'is', 'largely', 'a', 'product', 'of', 'Tory', 'press', 'scaremongering', '.', 'In', 'practice', 'most', 'people', 'wo', "n't", 'give', 'a', 'toss', '!']
```

为了根据标点和空格分割文本，`NLTK` 提供了 `wordpunct_tokenize` 分词器。这也会对标点字符进行分词。以下代码演示了此步骤：

```python
>>> samples_tw[20]
"@B0MBSKARE the anti-Scottish feeling is largely a product of Tory press scaremongering. In practice most people won't give a toss!"
>>> wordpunct_tokenize(samples_tw[20])
['@', 'B0MBSKARE', 'the', 'anti', '-', 'Scottish', 'feeling', 'is', 'largely', 'a', 'product', 'of', 'Tory', 'press', 'scaremongering', '.', 'In', 'practice', 'most', 'people', 'won', "'", 't', 'give', 'a', 'toss', '!']
```

如你所见，与 `word_tokenize` 相比，连字符之间的一些单词以及其他标点符号也被分词了。我们可以使用 `NLTK` 的正则表达式分词器构建自定义分词器，如下所示：




>>> `from nltk import regexp_tokenize`

>>> `patn = '\w+'`

>>> `regexp_tokenize(samples_tw[20],patn)`

```
['B0MBSKARE', 'the', 'anti', 'Scottish', 'feeling', 'is', 'largely', 'a', 'product', 'of', 'Tory', 'press', 'scaremongering', 'In', 'practice', 'most', 'people', 'won', 't', 'give', 'a', 'toss']
```

在前面的代码中，我们使用了一个简单的正则表达式（`regexp`）来检测仅包含字母数字字符的单词。作为另一个例子，我们将使用一个能检测单词以及一些标点符号的正则表达式：

>>> `patn = '\w+|[!,\-,]'`

>>> `regexp_tokenize(samples_tw[20],patn)`

```
['B0MBSKARE', 'the', 'anti', '-', 'Scottish', 'feeling', 'is', 'largely', 'a', 'product', 'of', 'Tory', 'press', 'scaremongering', 'In', 'practice', 'most', 'people', 'won', 't', 'give', 'a', 'toss', '!']
```

通过将 `regexp` 模式更改为包含标点符号，我们能够对结果中的字符进行分词，这通过结果 Python 列表中出现的 `!` 和 `-` 这两个标记可以明显看出。

### 词干提取

词干提取是一项文本预处理任务，旨在将一个单词的相关或相似变体（例如 `walking`）转换为其基本形式（`to walk`），因为它们共享相同的意义。一种基本的词干提取转换操作是将复数单词还原为其单数形式：例如，`apples` 被还原为 `apple`。虽然这是一个非常简单的转换，但确实存在更复杂的转换。我们将使用马丁·波特（Martin Porter）开发的流行的 **Porter 词干提取器** 来说明这一点，如以下代码所示：

>>> `import nltk`

>>> `from nltk.stem import PorterStemmer`

>>> `stemming = PorterStemmer()`

>>> `stemming.stem("enjoying")`

```
'enjoy'
```

>>> `stemming.stem("enjoys")`

```
'enjoy'
```

>>> `stemming.stem("enjoyable")`

```
'enjoy'
```

在这种情况下，词干提取将单词的不同动词形式（`enjoying`、`enjoy`）和形容词形式（`enjoyable`）都还原为其基本形式 `enjoy`。词干提取器使用的波特算法利用各种特定语言的规则（此处为英语）来得到词干。其中一条规则是从单词中移除后缀，例如 `ing`，如前面的示例代码所示。词干提取并不总是产生一个本身就是一个单词的词干，如下例所示：

>>> `stemmer.stem("variation")`

```
'variat'
```

>>> `stemmer.stem("variate")`

```
'variat'
```

这里，`variat` 本身不是一个英语单词。`nltk.stem.snowball` 模块包含了用于其他不同语言（如法语、西班牙语、德语等）的 snowball 词干提取器。Snowball 是一种词干提取语言，可用于为不同语言创建标准的词干提取规则。就像分词器一样，我们可以使用以下正则表达式创建自定义词干提取器：

>>> `regexp_stemmer = RegexpStemmer("able$|ing$",min=4)`

>>> `regexp_stemmer.stem("flyable")`

```
'fly'
```

>>> `regexp_stemmer.stem("flying")`

```
'fly'
```

正则表达式模式 `able$|ing$` 会移除单词中出现的后缀 `able` 和 `ing`，而 `min` 指定了词干单词的最小长度。

### 移除停用词

英语中常用词，如 `the`、`is`、`he` 等，通常被称为 **停用词**。其他语言也有类似的常用词属于同一类别。**停用词移除** 是自然语言处理应用中另一个常见的预处理步骤。在此步骤中，我们移除那些对文档不表示任何重要性的词语，例如语法冠词和代词。这类词语的一些例子包括 `a`、`an`、`he` 和 `her`。这些词本身可能对自然语言处理任务（如文本分类或搜索）没有影响，因为它们在整个文本中频繁使用。让我们在以下代码中查看英语停用词的一个示例：

>>> `from nltk.corpus import stopwords`

>>> `sw_l = stopwords.words('english')`

>>> `sw_l[20:40]`

```
['himself', 'she', "she's", 'her', 'hers', 'herself', 'it', "it's", 'its', 'itself', 'they', 'them', 'their', 'theirs', 'themselves', 'what', 'which', 'who', 'whom', 'this']
```

前面的代码输出仅显示了英语中的一些停用词示例，因为我们只打印了前 20 个项目。我们将在以下代码中查看如何从文本中移除这些词语：

>>> `example_text = "This is an example sentence to test stopwords"`

>>> `example_text_without_stopwords=[word for word in example_text.split() if word not in sw_l]`

>>> `example_text_without_stopwords`

```
['This', 'example', 'sentence', 'test', 'stopwords']
```

如你所见，一些冠词，如 `an`、`is` 和 `to`，已被移除。除了此处示例中描述的英语停用词外，NLTK 还提供了 21 种语言的停用词语料库。作为另一个例子，我们也可以使用以下代码查看特定文本语料库中停用词的百分比：

>>> `from nltk.corpus import gutenberg`

>>> `words_in_hamlet = gutenberg.words('shakespeare-hamlet.txt')`

>>> `words_in_hamlet_without_sw = [word for word in words_in_hamlet if word not in sw_l]`

>>> `len(words_in_hamlet_without_sw)*100.0/len(words_in_hamlet)`

```
69.26124197002142
```

前面的例子表明，莎士比亚的《哈姆雷特》中很大一部分文本（约 30%）是由停用词组成的。在许多自然语言处理任务中，这些停用词没有太大的意义，因此可以在预处理阶段将其移除。

### 文本的探索性分析

一旦我们有了分词后的数据，通常执行的基本分析之一就是计算单词或标记及其在文档中的分布。这将使我们能够更多地了解文档中的主要主题。让我们从分析 NLTK 自带的网络文本数据开始：

>>> `import nltk`

>>> `from nltk.corpus import webtext`

>>> `webtext_sentences = webtext.sents('firefox.txt')`

>>> `webtext_words = webtext.words('firefox.txt')`

>>> `len(webtext_sentences)`

```
1142
```

>>> `len(webtext_words)`

```
102457
```

请注意，我们只加载了与 Firefox 论坛讨论相关的文本（`firefox.txt`），尽管网络文本数据还有其他数据（如广告和电影剧本文本）。前面的代码输出分别给出了整个文本语料库中的句子数和单词数。我们也可以通过将其传递给一个集合来获取词汇表的大小，如以下代码所示：

>>> `vocabulary = set(webtext_words)`

>>> `len(vocabulary)`

```
8296
```

要获取文本中单词的频率分布，我们可以利用 `nltk.FreqDist()` 函数，该函数获取文本中使用的高频词，从而对文本数据的主要主题有一个大致的了解，如以下代码所示：

>>> `frequency_dist = nltk.FreqDist(webtext_words)`

>>> `sorted(frequency_dist,key=frequency_dist.__getitem__, reverse=True)[0:30]`

```
['.', 'in', 'to', '"', 'the', "'", 'not', '-', 'when', 'on', 'a', 'is', 't', 'and', 'of', '(', 'page', 'for', 'with', ')', 'window', 'Firefox', 'does', 'from', 'open', ':', 'menu', 'should', 'bar', 'tab']
```

这给出了文本中使用的前 30 个单词，尽管很明显其中一些停用词（如 `the`）在英语中频繁出现。然而，我们也可以看到像 `Firefox` 这样的词出现，因为我们用于分析的文本来自关于 Firefox 浏览器的论坛讨论。我们也可以查看长度大于 3 的单词的频率分布，这将排除像 `the` 和 `is` 这样的词，使用以下代码：

>>> `large_words = dict([(k,v) for k,v in frequency_dist.items() if len(k)>3])`

>>> `frequency_dist = nltk.FreqDist(large_words)`

>>> `frequency_dist.plot(50,cumulative=False)`

这里，我们过滤了所有长度大于 3 的单词，并创建了一个单词-频率元组的字典。这将被传递给 NLTK 频率分布绘图函数。我们现在来看一下接下来的图表，它显示了单词的频率分布：




![](img/Image00017.jpg)

这展示了前 50 个词的频率计数分布。从频率分布中，我们可以生成一个词云，以直观地可视化文本中使用的词语。为此，我们需要安装`wordcloud` Python 包，如下所示：

```
pip install wordcloud
```

这将安装`wordcloud`包，该包可以通过将词语随机放置在画布上来生成词云，词语的大小与其在文本中的频率成正比。现在，我们将查看显示词云的代码：

```python
from wordcloud import WordCloud

wcloud = WordCloud().generate_from_frequencies(frequency_dist)
import matplotlib.pyplot as plt

plt.imshow(wcloud, interpolation='bilinear')
plt.axis("off")
plt.show()
```

在前面的代码中，我们传入了之前使用 NLTK 获得的词语频率分布。前面代码生成的词云如下图所示：

![](img/Image00018.jpg)

基于我们之前的示例，在停用词部分，我们将查看移除停用词后分布如何变化。移除停用词后，词云看起来更符合文本的主题：

![](img/Image00019.jpg)

在前面的词云中，像`when`、`with`、`from`等常见词已被移除。这可以直接在词频分布字典中验证，使用以下代码：

```python
words_in_webtext_without_sw = [word for word in webtext_words if word not in sw_l]

'when' in words_in_webtext_without_sw
# False

'from' in words_in_webtext_without_sw
# False
```

同样，我们可以检查其他在移除停用词前出现在词云中的词是否存在于频率分布字典`words_in_webtext_without_sw`中。

### 词性标注

我们已经分析了一些基本的 NLP 预处理任务，如分词、词干提取和停用词移除。我们还探索了如何确定和可视化文本语料库中的词分布。在本节中，我们将通过词性标注来深入了解 NLTK。

### 什么是词性标注？

词性标注是指将句子中的词语分类为特定的句法或语法功能。在英语中，主要的词性包括**名词**、**代词**、**形容词**、**动词**、**副词**、**介词**、**限定词**和**连词**。词性标注的任务是将这些类别之一附加到文本中的每个词语或标记上。NLTK 提供了一组带标签的文本语料库和一组用于创建自定义标注器的 POS 训练器。NLTK 中最常见的带标签数据集是**Penn Treebank**和**Brown Corpus**。Penn Treebank 包含来自期刊文章、电话对话等的解析文本集合。同样，Brown Corpus 包含来自 15 个不同类别文章（科学、政治、宗教、体育等）的文本。这些文本数据提供了非常细粒度的标注，而许多应用可能只需要以下通用标签集：

![](img/Image00001.gif)

`VERB`：动词（所有时态和语态）

![](img/Image00001.gif)

`NOUN`：名词（普通和专有）

![](img/Image00001.gif)

`PRON`：代词

![](img/Image00001.gif)

`ADJ`：形容词

![](img/Image00001.gif)

`ADV`：副词

![](img/Image00001.gif)

`ADP`：介词（前置词和后置词）

![](img/Image00001.gif)

`CONJ`：连词

![](img/Image00001.gif)

`DET`：限定词

![](img/Image00001.gif)

`NUM`：基数词

![](img/Image00001.gif)

`PRT`：小品词或其他功能词

![](img/Image00001.gif)

`X-other`：外来词、拼写错误、缩写

![](img/Image00001.gif)

`.`：标点符号

NLTK 还提供了从带标签语料库（如 Brown Corpus）到通用标签的映射，如下所示代码。Brown Corpus 的 POS 标签比通用标签集更细粒度。例如，标签`VBD`（过去时动词）和`VB`（动词原形）在通用标签集中仅映射为`VERB`：

```python
from nltk.corpus import brown

brown.tagged_words()[30:40]
# [('term-end', 'NN'), ('presentments', 'NNS'), ('that', 'CS'), ('the', 'AT'), ('City', 'NN-TL'), ('Executive', 'JJ-TL'), ('Committee', 'NN-TL'), (',', ','), ('which', 'WDT'), ('had', 'HVD')]

brown.tagged_words(tagset='universal')[30:40]
# [('term-end', 'NOUN'), ('presentments', 'NOUN'), ('that', 'ADP'), ('the', 'DET'), ('City', 'NOUN'), ('Executive', 'ADJ'), ('Committee', 'NOUN'), (',', '.'), ('which', 'DET'), ('had', 'VERB')]
```

在这里，你可以看到单词`City`被标记为`NP-TL`，这是 Brown Corpus 中出现在标题上下文（`TL`）中的专有名词（`NP`）。这在通用标签集中映射为`NOUN`。一些 NLP 任务可能需要这些细粒度的类别，而不是通用的通用标签。

### 词性标注的应用

词性标注在**命名实体识别**（**NER**）、情感分析、问答系统和词义消歧中都有应用。我们将在下面的代码中看一个词义消歧的例子。在句子`I left the room`和`Left of the room`中，单词`left`传达了不同的含义。POS 标注器将有助于区分单词`left`的两种含义。现在，我们将看看同一个词的这两种不同用法是如何被标注的：

```python
import nltk

text1 = nltk.word_tokenize("I left the room")
text2 = nltk.word_tokenize("Left of the room")

nltk.pos_tag(text1, tagset='universal')
# [('I', 'PRON'), ('left', 'VERB'), ('the', 'DET'), ('room', 'NOUN')]

nltk.pos_tag(text2, tagset='universal')
# [('Left', 'NOUN'), ('of', 'ADP'), ('the', 'DET'), ('room', 'NOUN')]
```

在第一个例子中，单词`left`是动词，而在第二个例子中它是名词。在 NER 中，POS 标注有助于根据标签识别人员、地点或位置。NLTK 提供了一个内置的训练分类器，可以识别文本中的实体，它基于 POS 标注的句子工作，如下所示代码：

```python
import nltk

example_sent = nltk.word_tokenize("The company is located in South Africa")
# example_sent
# ['The', 'company', 'is', 'located', 'in', 'South', 'Africa']

tagged_sent = nltk.pos_tag(example_sent)
# tagged_sent
# [('The', 'DT'), ('company', 'NN'), ('is', 'VBZ'), ('located', 'VBN'), ('in', 'IN'), ('South', 'NNP'), ('Africa', 'NNP')]

nltk.ne_chunk(tagged_sent)
# Tree('S', [('The', 'DT'), ('company', 'NN'), ('is', 'VBZ'), ('located', 'VBN'), ('in', 'IN'), Tree('GPE', [('South', 'NNP'), ('Africa', 'NNP')])])
```

`ne_chunk()`函数使用训练好的**命名实体分块器**，在示例句子中将`South Africa`识别为**地缘政治实体**（`GPE`）。到目前为止，我们已经看到了使用 NLTK 内置标注器的例子。在下一节中，我们将看看如何开发自己的 POS 标注器。

### 训练 POS 标注器

现在，我们将使用 NLTK 的带标签语料库和`sklearn`随机森林**机器学习**（**ML**）模型来训练我们自己的 POS 标注器。本节的完整 Jupyter Notebook 可在本书代码仓库的`Chapter02/02_example.ipynb`中找到。这将是一个分类任务，因为我们需要预测句子中给定词的 POS 标签。我们将利用带有 POS 标签的 NLTK treebank 数据集作为训练或标注数据。我们将提取词的前缀和后缀，以及文本中的前一个词和相邻词作为训练的特征。这些特征是将词语分类为不同词性的良好指标。以下代码展示了如何提取这些特征：

```python
def sentence_features(st, ix):
    d_ft = {}
    d_ft['word'] = st[ix]
    d_ft['dist_from_first'] = ix - 0
    d_ft['dist_from_last'] = len(st) - ix
    d_ft['capitalized'] = st[ix][0].upper() == st[ix][0]
    d_ft['prefix1'] = st[ix][0]
    d_ft['prefix2'] = st[ix][:2]
```




d_ft['prefix3'] = st[ix][:3]
d_ft['suffix1'] = st[ix][-1]
d_ft['suffix2'] = st[ix][-2:]
d_ft['suffix3'] = st[ix][-3:]
d_ft['prev_word'] = '' if ix==0 else st[ix-1]
d_ft['next_word'] = '' if ix==(len(st)-1) else st[ix+1]
d_ft['numeric'] = st[ix].isdigit()
return d_ft

函数 `sentence_features()` 将文本输入转换为一个特征字典 `d_ft`。每个句子（一个 Python 列表）与当前需要提取特征的单词的对应索引一起传入。这个索引 `ix` 用于获取相邻单词的特征以及前缀/后缀。在后面的示例中，我们将在训练后查看这些特征的重要性。现在，我们将使用树库标注的句子，其中包含我们在上一节中解释的通用标签，作为标注或训练数据：

```python
tagged_sentences = nltk.corpus.treebank.tagged_sents(tagset='universal')
```

为了简单起见，我们使用了通用标签，如传递给 `tagged_sents` 函数的 `tagset` 命名参数所指定。我们也可以使用细粒度的树库词性标签，这将导致大量的标签。现在，我们将为语料库中的每个标注句子提取特征以及训练标签。特征存储在 `X` 变量中，词性标签或标签存储在 `y` 变量中。我们将使用以下代码来提取特征：

```python
def ext_ft(tg_sent):
    sent, tag = [], []
    for tg in tg_sent:
        for index in range(len(tg)):
            sent.append(sentence_features(get_untagged_sentence(tg), index))
            tag.append(tg[index][1])
    return sent, tag

X, y = ext_ft(tagged_sentences)
```

在 `sklearn` 中，我们使用 `DictVectorizer` 将特征-值字典转换为训练向量或实例。需要注意的是，对于字符串值，`DictVectorizer` 会将其转换为独热编码向量。例如，如果 `suffix3` 特征的可能值数量为 50，那么输出中将有 50 个特征。我们将使用以下代码来应用 `DictVectorizer`：

```python
n_sample = 50000
dict_vectorizer = DictVectorizer(sparse=False)
X_transformed = dict_vectorizer.fit_transform(X[0:n_sample])
y_sampled = y[0:n_sample]
```

使用了大约 50,000 个句子的样本量以加快训练速度。训练实例进一步分为 80% 的训练集和 20% 的测试集（参见 Notebook）。使用 `sklearn` 中的 `RandomForestClassifier` 作为集成分类器，作为词性标注器模型，如以下代码所示：

```python
rf = RandomForestClassifier(n_jobs=4)
rf.fit(X_train, y_train)
```

训练后，我们可以用一个示例句子来验证词性标注器。在将其传递给 `predict()` 函数之前，我们将使用与用于 NLTK 标注数据相同的函数 (`sentence_features()`) 来提取特征，如以下代码所示：

```python
def predict_pos_tags(sentence):
    tagged_sentence = []
    features = [sentence_features(sentence, index) for index in range(len(sentence))]
    features = dict_vectorizer.transform(features)
    tags = rf.predict(features)
    return zip(sentence, tags)
```

我们使用 `sentence_features()` 函数将 `sentence` 变量（一个单词列表）转换为其对应的特征。从该函数提取的特征字典使用先前训练的 `dict_vectorizer` 进行向量化：

```python
test_sentence = "This is a simple POS tagger"
for tagged in predict_pos_tags(test_sentence.split()):
    print(tagged)
```

我们将测试句子作为单词列表传递给 `predict_pos_tags` 函数。这将输出句子中每个单词的标签。以下输出显示了示例句子的词性标签：

```
('This', 'DET')
('is', 'VERB')
('a', 'DET')
('simple', 'ADJ')
('POS', 'NOUN')
('tagger', 'NOUN')
```

输出看起来是合理的，因为它可以识别句子中的限定词、动词、形容词和名词。为了评估准确性，我们可以使用以下代码预测测试数据的词性标签：

```python
predictions = rf.predict(X_test)
accuracy_score(y_test, predictions)
```

输出：

```
0.94520000000000004
```

准确率（约 94%）看起来是合理的。我们还将查看混淆矩阵，以观察标注器在每个词性标签上的表现如何。我们将使用 `sklearn` 中的 `confusion_matrix` 函数，如以下代码所示：

```python
conf_matrix = confusion_matrix(y_test, predictions)
plt.figure(figsize=(10,10))
plt.xticks(np.arange(len(rf.classes_)), rf.classes_)
plt.yticks(np.arange(len(rf.classes_)), rf.classes_)
plt.imshow(conf_matrix, cmap=plt.cm.Blues)
plt.colorbar()
```

在绘制混淆矩阵的代码中，我们使用了随机森林分类器的类别作为 `x` 和 `y` 标签。这些标签是我们用于训练的数据中的词性标签。以下图表显示了混淆矩阵的图形表示：

![](img/Image00020.jpg)

看起来标注器在句子中的名词、动词和限定词方面表现相对较好，这可以从图中的深色区域看出。现在，我们将借助以下代码查看模型的最重要特征：

```python
feature_list = zip(dict_vectorizer.get_feature_names(), rf.feature_importances_)
sorted_features = sorted(feature_list, key=lambda x: x[1], reverse=True)
print(sorted_features[0:20])
```

随机森林特征重要性存储在 Python 的 `feature_importances` 列表中。我们将按特征重要性降序排序此列表，并使用以下代码打印前 20 个特征：

输出：

```
[('next_word=', 0.020920214730751722), ('capitalized', 0.01772036411509819), ('prefix1=,', 0.017100349286406635), ('suffix1=,', 0.013300188138108692), ('suffix2=ed', 0.012324641839199037), ('prefix1=*', 0.01184006667636649), ('suffix2=he', 0.010212280707210959), ('prefix2=th', 0.01012750927310713), ('suffix2=to', 0.010110760622078928), ('prefix3=the', 0.0094462675592230805), ('dist_from_first', 0.0093968467476374141), ('suffix1=f', 0.0092678798994399649), ('word=the', 0.0091584437614083847), ('dist_from_last', 0.0087969654754903419), ('prefix2=to', 0.0086095477647111125), ('suffix1=d', 0.0082316431932524976), ('word=a', 0.0077318882551946199), ('prefix2=an', 0.0074132280379715434), ('suffix1=s', 0.0067561700034315057), ('word=and', 0.0065749584774608179)]
```

你可以看到一些后缀特征获得了更高的重要性分数。例如，以 `ed` 结尾的单词通常是过去时态的动词。我们还发现一些标点符号，如逗号，会影响标注。虽然词性标注也是一种文本分类，但我们将探讨下一个最常见的 NLP 任务，即情感分类。

### 为电影评论训练情感分类器

现在，我们将探讨对 NLTK 中电影评论语料库的情感进行分类。此示例的完整 Jupyter Notebook 可在本书代码仓库的 `Chapter02/01_example.ipynb` 中找到。

首先，我们将根据情感类别（正面或负面）加载电影评论，使用以下代码：

```python
cats = movie_reviews.categories()
reviews = []
for cat in cats:
    for fid in movie_reviews.fileids(cat):
        review = (list(movie_reviews.words(fid)), cat)
        reviews.append(review)
random.shuffle(reviews)
```

`categories()` 函数返回 `pos` 或 `neg`，分别代表正面和负面情感。正面和负面类别各有 1,000 条评论。我们使用 Python 的 `random.shuffle()` 函数将分组的正面和负面评论转换为随机顺序。接下来，我们将选择评论中的高频词，并将其用作特征工程或提取的基础词汇表，使用以下代码：

```python
all_wd_in_reviews = nltk.FreqDist(wd.lower() for wd in movie_reviews.words())
top_wd_in_reviews = [list(wds) for wds in zip(*all_wd_in_reviews.most_common(2000))][0]
```




我们从评论中选取了出现频率最高的 2000 个词来生成特征。我们基于这些词在评论中是否出现，生成二元特征。因此，每个训练集将有 2000 个特征，在对应单词出现在评论中的位置为 1，否则为 0：

```python
def ext_ft(review, top_words):
    review_wds = set(review)
    ft = {}
    for wd in top_words:
        ft['word_present({})'.format(wd)] = (wd in review_wds)
    return ft
```

每条电影评论都会被传递给`ext_ft()`函数，该函数以字典形式返回二元特征。我们将把每条评论传递给`ext_ft()`函数，如以下代码所示：

```python
featuresets = [(ext_ft(d, top_wd_in_reviews), c) for (d, c) in reviews]
train_set, test_set = featuresets[200:], featuresets[:200]
```

我们还将带标签的数据分成了 80%的训练集和 20%的测试集。作为初步测试，我们将使用 NLTK 自带的简单朴素贝叶斯分类器，如以下代码所示：

```python
classifier = nltk.NaiveBayesClassifier.train(train_set)
print(nltk.classify.accuracy(classifier, test_set))
```

输出 `0.805`

即使使用简单的朴素贝叶斯分类器，我们也能在这个数据集上达到约 80%的准确率。我们还可以查看分类模型学到的最具信息量的特征。这里，我们将使用以下代码查看前 20 个最重要的特征：

```python
classifier.show_most_informative_features(10)
```

`show_most_informative_features`函数输出相关特征（参数为最重要的特征数量），如以下代码所示：输出：

```
Most Informative Features
word_present(seagal) = True neg : pos = 12.9 : 1.0
word_present(outstanding) = True pos : neg = 10.2 : 1.0
word_present(mulan) = True pos : neg = 7.0 : 1.0
word_present(wonderfully) = True pos : neg = 6.5 : 1.0
word_present(damon) = True pos : neg = 5.7 : 1.0
word_present(ridiculous) = True neg : pos = 5.6 : 1.0
word_present(awful) = True neg : pos = 5.6 : 1.0
word_present(lame) = True neg : pos = 5.5 : 1.0
word_present(era) = True pos : neg = 5.4 : 1.0
word_present(waste) = True neg : pos = 5.3 : 1.0
```

看起来模型学到的一些词，如`waste`、`awful`和`ridiculous`，传达了负面含义。同样，像`outstanding`、`wonderfully`和`era`这样的词则传达了积极的情感。

现在，我们将使用 sklearn 的随机森林分类器模型对电影评论数据进行评估。但在此之前，我们将使用`DictVectorizer`对特征进行向量化，就像我们在上一节训练 POS 标注器时所做的那样，如以下代码所示：

```python
d_vect = None

def get_train_test(tr_set, te_set):
    global d_vect
    d_vect = DictVectorizer(sparse=False)
    X_tr, y_tr = zip(*tr_set)
    X_tr = d_vect.fit_transform(X_tr)
    X_te, y_te = zip(*te_set)
    X_te = d_vect.transform(X_te)
    return X_tr, X_te, y_tr, y_te
```

`tr_set`和`te_set`是我们之前获得的训练集和测试集实例。`get_train_test`函数返回向量化后的特征，可以传递给 sklearn 的随机森林分类器，如以下代码所示：

```python
X_train, X_test, y_train, y_test = get_train_test(train_set, test_set)
rf = RandomForestClassifier(n_estimators=100, n_jobs=4, random_state=10)
rf.fit(X_train, y_train)
```

这里，我们使用了 100 个估计器（或决策树）作为分类器。`n_jobs`参数是并行作业的数量，用于加速训练和预测：

```python
preds = rf.predict(X_test)
print(accuracy_score(y_test, preds))
```

输出 `0.81`

准确率（约 81%）比朴素贝叶斯分类器略有提高。现在，我们将移除评论中的所有停用词，并再次训练分类器，以观察模型准确率是否有任何提升。我们利用 NLTK 的停用词语料库来移除停用词。和之前一样，我们将选择出现频率最高的 2000 个词，如以下代码所示：

```python
from nltk.corpus import stopwords
stopwords_list = stopwords.words('english')
all_words_in_reviews = nltk.FreqDist(word.lower() for word in movie_reviews.words() if word not in stopwords_list)
top_words_in_reviews = [list(words) for words in zip(*all_words_in_reviews.most_common(2000))][0]
```

`top_words_in_reviews`现在排除了停用词。同样，我们将使用这个作为词汇表来生成特征，并训练一个随机森林分类器：

```python
preds = rf.predict(X_test)
print(accuracy_score(y_test, preds))
```

输出 `0.76`

对于这个数据集，移除停用词并没有提高模型的准确率，实际上反而降低了。我们可以像查看朴素贝叶斯分类器那样，通过使用以下代码查看最具信息量的特征：

```python
features_list = zip(dict_vectorizer.get_feature_names(), rf.feature_importances_)
features_list = sorted(features_list, key=lambda x: x[1], reverse=True)
print(features_list[0:20])
```

和之前一样，我们根据随机森林分类器学到的特征重要性对特征进行了排序。我们将打印排序后的 Python 列表`features_list`中的前 20 个：

```
[('word_present(bad)', 0.012904816953952729), ('word_present(boring)', 0.006797056379259946), ('word_present(stupid)', 0.006742453545126172), ('word_present(awful)', 0.00605732124427093), ('word_present(worst)', 0.005618499631730539), ('word_present(waste)', 0.005091242651240423), ('word_present(supposed)', 0.005019844359438753), ('word_present(excellent)', 0.005002846831984908), ('word_present(mess)', 0.004735341799753426), ('word_present(wasted)', 0.004477280752464545), ('word_present(ridiculous)', 0.00435578373608493), ('word_present(lame)', 0.00404257877140679), ('word_present(also)', 0.003663095965733155), ('word_present(others)', 0.0035194019538410553), ('word_present(dull)', 0.003464806019875671), ('word_present(plot)', 0.0034406946286116035), ('word_present(nothing)', 0.0033285487918061265), ('word_present(performances)', 0.003286015291474251), ('word_present(outstanding)', 0.0032708132090801516), ('word_present(memorable)', 0.003265718932501386)]
```

与朴素贝叶斯分类器类似，我们可以找到传达积极和消极情感的词。虽然二元特征可能对基本的文本分类任务有用，但它们并不适合更复杂的文本分类应用。我们将在下一节探讨更好的特征提取技术。

### 训练词袋分类器

在上一节中，我们利用评论中单词的简单二元特征来学习积极和消极情感。一个更好的方法是使用潜在特征，例如文本中使用的单词频率。与单词出现或不出现的二元表示相比，单词计数可能更好地捕捉文本或文档的特征。**词袋**是文本的向量表示。向量的每个维度捕捉文本中单词的频率、出现与否或加权值。词袋表示不捕捉单词的顺序。

因此，上一节讨论的二元特征提取是文本的简单词袋表示。现在，我们将看一个使用更好的词袋表示对推文情感进行分类的例子。此示例的完整 Jupyter Notebook 可在本书代码仓库的`Chapter02/03_example.ipynb`中找到。我们将使用 NLTK 中提供的 Twitter 样本语料库。NLTK 的 Twitter 样本包含情感极性，就像`movie_reviews`语料库一样：

```python
pos_tweets = [(string, 1) for string in twitter_samples.strings('positive_tweets.json')]
neg_tweets = [(string, 0) for string in twitter_samples.strings('negative_tweets.json')]
pos_tweets.extend(neg_tweets)
comb_tweets = pos_tweets
random.shuffle(comb_tweets)
tweets, labels = zip(*comb_tweets)
```



和之前一样，我们从 JSON 文件中读取数据并附加情感标签。JSON 解析和文本提取由 NLTK 的`strings`函数完成。我们附加情感标签，1 表示正面情感，0 表示负面情感。我们还使用以下代码，在推文和情感标签元组的 Python 列表中打乱正面和负面情感的顺序：

```python
count_vectorizer = CountVectorizer(ngram_range=(1,2), max_features=10000)
X = count_vectorizer.fit_transform(tweets)
```

我们利用`sklearn`中的`CountVectorizer`来生成特征。我们将特征数量限制为 10000。我们同时使用一元语法和二元语法特征。*n*-gram 表示从文本中采样的*n*个连续的词特征。一元语法是通常的单个词特征，二元语法是文本中两个连续的词序列。由于二元语法是两个连续的词，它们可以捕捉文本中的短词序列或短语。在这个例子中，由于`ngram_range`是`(1, 2)`，`CountVectorizer`将从推文中提取一元语法和二元语法特征。

现在，我们将使用以下代码，将推文数据集划分为 80%的训练集和 20%的测试集，然后训练模型：

```python
rf = RandomForestClassifier(n_estimators=100, n_jobs=4, random_state=10)
rf.fit(X_train, y_train)

X_train, X_test, y_train, y_test = train_test_split(X, labels, test_size=0.2, random_state=10)
```

现在，我们将使用测试集评估模型以预测情感标签，并打印准确率分数和混淆矩阵：

```python
preds = rf.predict(X_test)
print(accuracy_score(y_test, preds))
print(confusion_matrix(y_test, preds))
```

输出

```
0.758
[[796 173] [311 720]]
```

该模型提供了约 75%的准确率。我们将使用`tfidf`向量化器测试该模型。`tfidf`类似于基于计数的*n*-gram 模型，不同之处在于计数现在被加权。它根据词语在所有文档或文本中的出现情况赋予其权重。这意味着，在文档中更常见的词语将获得较低的权重，而特定文档中出现的词语则权重较高：

```python
from nltk.corpus import stopwords
tfidf = TfidfVectorizer(ngram_range=(1,2), max_features=10000)
X = tfidf.fit_transform(tweets)
```

和之前一样，我们从文本中提取一元语法和二元语法特征。我们将基于测试数据评估此模型：

```python
preds = rf.predict(X_test)
print(accuracy_score(y_test, preds))
print(confusion_matrix(y_test, preds))
```

输出

```
0.756
```

在这种情况下，`TfidfVectorizer`并未提高模型的准确率。现在，我们将使用 NLTK 停用词库从推文中移除停用词：

```python
from nltk.corpus import stopwords
tfidf = TfidfVectorizer(ngram_range=(1,2), max_features=10000, stop_words=stopwords.words('english'))
X = tfidf.fit_transform(tweets)

preds = rf.predict(X_test)
print(accuracy_score(y_test, preds))
print(confusion_matrix(y_test, preds))
```

输出

```
0.736
```

对测试数据的评估显示模型准确率有所下降。移除停用词并不总能提高准确率，准确率也取决于训练数据。某些特定的停用词可能出现在一些常见的短语中，而这些短语是推文情感的良好指标。

### 总结

在本章中，我们介绍了常见的 NLP 任务，例如使用 NLTK 库进行文本预处理和探索性分析。现实世界数据的非结构化特性需要广泛的预处理，如分词、词干提取和停用词移除，以使其适合机器学习。正如你在示例中看到的，NLTK 为执行这些预处理步骤提供了非常广泛的 API。它提供了内置的包和模块，并支持灵活性以构建自定义模块，例如用户定义的词干提取器和分词器。

我们还讨论了使用 NLTK 进行词性标注，这是另一个常见的 NLP 任务，用于词义消歧和问答等问题。情感分类等应用因其研究和商业价值而被广泛使用。我们介绍了一些文本分类的基本示例，涉及使用 NLTK 语料库和`sklearn`对推文和电影评论进行情感分析。虽然这些可以用于简单的 NLP 应用，但使用深度学习的更复杂的文本分类将在后续章节中解释。

# 深度学习与 TensorFlow

由于采用了深度学习模型，利用**自然语言处理**（**NLP**）的应用程序在语言翻译、文本摘要和文本转语音等任务中已开始达到接近人类水平的准确率。这种广泛采用是由深度学习领域的两个关键发展推动的。其中之一是新型深度神经网络架构的快速发现，这得益于海量数据的可用性。与传统方法相比，此类架构可以实现卓越的性能。另一个发展是开源工具或库（如`TensorFlow`）的日益普及，这使得在实际或生产应用中轻松实现这些现代架构成为可能。本章的目的是为读者提供必要的深度学习和`TensorFlow`基础知识，以便能够自信地学习后续章节。

本章将涵盖以下主题：

- 深度学习中的各种概念和术语
- 常见深度学习架构概述，如 CNN 和 RNN
- `TensorFlow`的安装、设置和入门

### 深度学习

近年来，深度学习日益普及，并引发了**人工智能**（**AI**）应用的革命。尽管其中一些技术并非全新，但不断增长的数据量和廉价计算能力的可用性使得深度学习得以广泛采用。在本章中，你将学习本书其余部分所需的基本深度学习概念和词汇。

深度学习是一种使机器或计算机能够从原始数据中学习和进行预测的技术，这与传统的硬编码规则或算法方法形成对比。它是**机器学习**（**ML**）的一个分支，而机器学习又是 AI 的一个分支。深度学习技术在一定程度上受到神经科学的启发。

### 感知机

首先，我们将介绍感知机模型。感知机是最简单的神经网络模型。当在有标签的训练数据集上训练时，它可以学习基于输入和输出的线性映射。线性映射是一组输入变量（也称为**特征**）上权重的乘积之和。最终的总和通过一个阶跃函数传递，以在分类问题的情况下选择二进制值之一。下图表示一个感知机：

![](img/Image00021.gif)

权重是通过一个称为**学习**的过程从训练数据中得出的。学习过程将在本章后面解释。感知机使用单位阶跃函数进行输出预测。最终的激活输出可以是 0 或 1，对应于训练数据中的二进制类别。虽然单位阶跃函数是最简单的激活函数，但我们将在下一节中介绍在现代深度学习架构中广泛使用的其他类型的激活函数。

### 激活函数




神经网络的一个重要组成部分是**激活函数**。激活函数可以将神经网络节点的输入转换为非线性输出。这类激活函数使神经网络能够从数据中学习任意的非线性映射或模式。激活可以看作是节点触发的事件。如前所述，在单位阶跃函数的情况下，感知器要么被触发，要么不被触发，分别对应值 1 或 0。还有其他类型的激活函数，例如 Sigmoid、双曲正切和**修正线性单元**（**ReLU**），接下来将进行讨论。

## Sigmoid

Sigmoid 可以将任何输入转换为概率分布。它基本上将任意范围的值压缩或映射到 0 到 1 之间的值。Sigmoid 函数广泛应用于二元分类任务中，其输出可被视为类别的概率。下图显示了 Sigmoid 激活的图形：

![](img/Image00022.gif)

如上图所示，该函数类似于单位阶跃函数，但更平滑。这种平滑性确保了函数在整个范围内可微分，这在网络训练过程中是必要的，将在后续章节中讨论。

## 双曲正切

双曲正切激活将输入转换为-1 到 1 之间的值。以下是双曲正切函数的图形：

![](img/Image00023.gif)

如上图所示，该函数类似于 Sigmoid 函数，但*y*值在-1 到 1 之间变化。双曲正切函数的主要优点是，对于负的*x*值，其值不会衰减。与 Sigmoid 函数相比，双曲正切函数在其范围内还具有更高的梯度。该激活函数也称为 tanh 函数。

## 修正线性单元

ReLU 将负值截断为零，但其输出对于正值将等于输入值。它对正值具有恒定的梯度，对负值具有零梯度。以下是 ReLU 的图形：

![](img/Image00024.gif)

如图所示，ReLU 对于负值根本不触发。该激活函数的计算复杂度低于前面描述的函数；因此，预测速度更快。在下一节中，你将看到如何将多个感知器互连以形成深度神经网络。

### 神经网络

神经网络是相互连接的感知器网络。此类网络的一个示例如下图所示：

![](img/Image00025.gif)

在上图中，输入层接收输入数据，然后将其传递给隐藏层。隐藏层中的每个单元或节点根据输入计算激活值，然后将其传递给最终的输出节点。输出节点继而根据来自隐藏层的所有输入计算最终输出。尽管上图只显示了一个隐藏层，但给定网络可以有多个隐藏层。输出层中的激活函数可用于具有两个类别的分类数据。预测多标签类别需要一些额外的技术。我们将在以下章节中学习独热编码、Softmax 和交叉熵。

#### 独热编码

**独热编码**是一种用于标记数据，特别是分类数据的向量化技术。对于二元标签，目标变量将表示为`[0, 1]`、`[1, 0]`。对于三个类别，相同的表示将呈现为`[0, 0, 1]`、`[0, 1, 0]`、`[1, 0, 0]`。这种类型的表示可以支持任意数量的类别。独热编码的主要优点是它平等对待所有分类数据，这与任意的分类标签形成对比。例如，表示颜色（如红色、绿色和蓝色）的类别可能使用整数 0、1 和 2。尽管颜色没有内在顺序，但一些机器学习模型可能会将此类输入视为具有顺序。这在独热编码中可以避免，因为它不假设分类值有任何顺序，因为它们是二进制编码的。

#### Softmax

**Softmax**将任意值的向量归一化或压缩为 0 到 1 之间的概率分布。Softmax 输出的总和将等于 1。因此，它通常用于神经网络的最后一层，以预测可能输出类别的概率。以下是具有*j*个值的向量的 Softmax 函数的数学表达式：

![](img/Image00026.jpg)

这里*zj*表示第*j*个向量值，*K*表示类别数。我们可以看到，指数函数平滑了输出值，而分母将最终值归一化到 0 到 1 之间。

#### 交叉熵

**交叉熵**是分类任务训练过程中的损失。交叉熵的高级描述是它计算 Softmax 概率或预测与真实类别之间的差异程度。以下是二元分类的交叉熵表达式，其中输出由概率表示

![](img/Image00027.jpg)，真实值由*y*表示：

![](img/Image00028.jpg)

从上述表达式可以看出，当预测概率接近 1 而真实输出为 0 时，或者反之，交叉熵会增加或受到惩罚。相同的表达式可以扩展到*K*个类别。

### 训练神经网络

训练深度神经网络很困难，因为有多个**超参数**需要优化。定义网络结构及其训练方式的变量称为**超参数**。隐藏层的数量和要使用的激活函数是定义架构的超参数的几个例子。同样，学习率和训练数据的批量大小是与训练相关的超参数的例子。其他主要参数是网络权重和偏置，这些必须通过训练输入数据来获得。获取这些网络参数的机制或方法称为**训练**。

#### 反向传播

训练算法的目标是找到使某个损失函数最小化的网络权重和偏置，该损失函数取决于预测输出和真实标签或值。为此，在输出层计算损失函数相对于权重和偏置的梯度，并将误差向后传播，直到输入层。这些传播的误差继而用于计算所有中间层直到输入层的梯度。这种计算梯度的技术称为**反向传播**。在该过程的每次迭代中，输出预测中的当前误差通过网络向后传播，以计算相对于每层权重和偏置的梯度。

这种方法在下图中描述：

![](img/Image00029.gif) 称为**梯度下降**的训练算法利用反向传播来更新权重和偏置。接下来将解释该算法。

#### 梯度下降

梯度下降是一种优化技术，它利用从反向传播计算出的梯度来更新权重和偏置，朝着最小化损失的目标前进。如下图所示，通过沿着函数的斜率或梯度调整权重来最小化代价（或损失）函数：

![](img/Image00030.gif)




对于一个简单的感知机，这个代价函数相对于权重是线性的。但对于深度神经网络，代价函数通常是高维且非线性的。由于梯度下降需要沿着所有不同的维度进行遍历，可能难以在可接受的时间内达到全局最小值。为了避免这个问题并加快训练速度，神经网络通常采用随机梯度下降，接下来将对此进行解释。

## 随机梯度下降

`随机梯度下降`是梯度下降算法的一种变体，用于训练深度学习模型。其基本思想是，不使用整个数据集进行训练，而是使用一个子集。理论上，一个样本就足以训练网络。但在实践中，通常使用固定数量的输入数据或一个批次。与标准的梯度下降相比，这种方法能实现更快的训练。

## 正则化技术

过拟合是机器学习中的一个问题，即模型盲目地学习数据中的所有模式，包括噪声。由于存在大量参数，神经网络在训练过程中很容易过拟合。理论上，对于任何大小的输入数据，一个足够大的`人工神经网络`（`ANN`）都可以记住其中的所有模式，包括噪声。因此，必须对模型的权重进行正则化，以避免数据过拟合。

我们将介绍三种类型的正则化：

![](img/Image00001.gif)

Dropout

![](img/Image00001.gif)

批归一化

![](img/Image00001.gif)

L1 和 L2 归一化

### Dropout

Dropout 机制是一种正则化技术，在训练过程中会忽略一些神经元；因此，权重得到了正则化。下图右侧显示了一个应用了 Dropout 的神经网络，左侧是一个标准网络：

![](img/Image00031.gif)

实际上，Dropout 防止网络对任何单个节点或特征赋予过高的重要性，这可能导致过拟合。因此，权重值被分散到不同的节点上，从而正则化了输出。另一种作用于数据本身的正则化技术是批归一化，接下来将进行解释。

### 批归一化

批归一化对网络的输入和所有中间层输出进行重新缩放，使训练更平滑、更快。重新缩放的目的是使所有输入和输出的均值为 0，标准差为 1。这有助于神经网络更快地训练，并带来一定的正则化效果。

### L1 和 L2 归一化

L1 和 L2 归一化是常见的正则化技术，用于控制训练过程中网络权重的增长或收缩程度。其效果与 Dropout 类似，即不赋予特定特征过高的重要性。在 L1 正则化中，损失函数与权重的大小成正比增加，而在 L2 归一化中，损失函数与权重的平方成正比增加。

## 卷积神经网络

`卷积神经网络`（`CNN`）学习卷积核来转换数据。卷积使变换对平移具有不变性。随着层数的增加，特征的深度会根据分配的过滤器数量而变化；下图说明了这一点：

![](img/Image00032.jpg)

### 卷积核

卷积核是 CNN 用于在特征图上滑动的小窗口。如下图所示，卷积核以滑动窗口的方式移动，并生成输出特征图：

![](img/Image00033.gif)

卷积核可以是各种大小的矩形，并且可以以较长或较短的步长移动。

### 最大池化

最大池化从小窗口中选取最大值。这是一种子采样形式：

![](img/Image00034.gif)

在上图中，该机制从一个窗口中选取最大值。

## 循环神经网络

`循环神经网络`（`RNN`）可用于训练具有时间依赖性的模型，例如语言。它可以用于训练任何类型的序列数据。在 RNN 中，一个神经元的输出会反馈到自身。一个展开的 RNN 如下所示：

![](img/Image00035.gif)

由于其从先前时间步获取输入的性质，序列中很久以前发生的数据会丢失。

### 长短期记忆

`长短期记忆`（`LSTM`）可以通过使用`遗忘门`来记住很久以前的事情。LSTM（相对于 RNN）的优势在于它可以记住长时间跨度的信息。LSTM 中有几个门，例如遗忘门、输出门和输入门。每个门都有其特定的功能：

![](img/Image00036.gif)

在本节中，我们学习了几种深度学习技术。接下来，我们将学习 TensorFlow。

## TensorFlow

TensorFlow 是 Google 提供的一个用于机器学习的库。它快速且可扩展。TensorFlow 拥有各种用于可视化和部署的工具。它在开发者社区中广受欢迎，并已被多家组织使用。在本节中，你将了解硬件要求、安装以及几个简单的示例。

### 通用图形处理单元

`通用图形处理单元`（`GPGPU`）可以在很大程度上加速深度学习模型的训练和推理。深度学习的最新进展得益于大数据和廉价的计算。Nvidia 公司提供 GPU 和一些库来加速深度学习。拥有用于训练的 GPU 硬件很有用，但并非必需。

#### CUDA

Nvidia 提供的`计算统一设备架构`（`CUDA`）库将安装 GPU 所需的驱动程序。访问 `https://developer.nvidia.com/cudadownloads` 并进入以下屏幕：

![](img/Image00037.jpg)

根据你使用的环境，选择一个版本，并按照提供的说明进行安装。

#### cuDNN

`CUDA 深度神经网络`（`cuDNN`）库用于在使用 Nvidia 硬件时加速深度学习模型的训练和推理。可以从 `https://developer.nvidia.com/cudnn` 下载该库。

### 安装

在已安装 Python 的环境中，TensorFlow 的安装非常简单。根据你是否有 GPU，可以使用以下代码：

```
sudo pip install tensorflow
```

你也可以使用以下代码：

```
sudo pip install tensorflow-gpu
```

接下来，我们将看几个示例。

### Hello world!

让我们看一个使用 TensorFlow 的 Hello, world! 示例。我们将直接在 Python shell 中运行这个示例：

1.  进入 Python shell。
2.  使用以下命令导入 TensorFlow：

    ```
    >>>import tensorflow as tf
    ```
3.  当使用 `tf` 基础定义时，TensorFlow 可以理解常量、变量和操作。定义一个常量字符串如下：

    ```
    >>>hello_world = tf.constant("Hello, world!")
    ```
4.  创建一个会话：

    ```
    >>>sess = tf.Session()
    ```
5.  运行会话：

    ```
    >>>print(sess.run(hello_world))
    ```
6.  输出应如下所示：

    ```
    Hello, world!
    ```

恭喜！你已经使用 TensorFlow 编写了你的第一个程序。接下来，我们将介绍一些使用 TensorFlow 的概念。

### 两个数相加

我们将看一个使用 TensorFlow 将两个数相加的示例。占位符是 TensorFlow 图中的一个节点，在会话期间可以向其传递值。会话是图被初始化并准备处理值的时候：

1.  我们将定义两个占位符来接收两个整数值：

    ```
    a = tf.Placeholder(tf.int32)
    b = tf.Placeholder(tf.int32)
    ```
2.  将这两个变量相加并存储在一个变量中：

    ```
    c = a + b
    ```

    请注意，此操作只是定义了，尚未执行。
3.  创建一个值字典以加载到占位符中。键是占位符变量本身，如下所示：

    ```
    values = {a: 5, b: 3}
    ```



4\. 创建会话。一旦会话初始化完成，计算图就会被加载到内存中，准备好将值填充到占位符中并进行处理：

```python
sess = tf.Session()
```

5\. 通过向计算图传递值来运行会话。请求返回节点的输出，因此使用以下代码：

```python
print(sess.run([c], values))
```

输出应为`[8.0]`。此示例说明了如何将值馈送到计算图中并进行处理。

### TensorBoard

接下来，让我们使用 TensorBoard 来可视化计算图。我们将更新加法程序，以包含 TensorBoard 的指令。任何节点都可以被赋予一个名称，以便该节点可以在 TensorBoard 中以相应的名称呈现：

1\. 在以下代码片段中，名称`'a'`、`'b'`和`'c'`被分配给占位符：

```python
a = tf.Placeholder(tf.int32, name='a')
b = tf.Placeholder(tf.int32, name='b')
c = tf.add(a, b, name='add')
values = {a: 5, b: 3}
sess = tf.Session()
```

2\. 值被创建，会话按常规启动。然后，创建摘要写入器，并将文件路径作为参数。摘要所需的详细信息将存储在该文件中，并可用于显示 TensorBoard：

```python
summary_writer = tf.summary.FileWriter('/tmp/1', sess.graph)
```

3\. 运行会话，如前一节所述：

```python
sess.run([c], values)
```

4\. 程序运行后，您可以转到命令提示符并输入以下命令，将摘要文件的路径作为参数，如下所示：

```
tensorboard --logdir=/tmp/1
```

5\. 转到以下链接：

`http://localhost:6006/`

您将看到以下视图：![](img/Image00038.jpg) 在后续章节中，您将了解 TensorBoard 的其他用途。

### Keras 库

Keras 库是一个简化的 API，用于在后端使用多个深度学习库。Keras 因其简单性而在深度学习社区中广受欢迎。Keras 可以在其后端使用 TensorFlow 或 Torch 框架。在本书中，TensorFlow 和 Keras 被用作示例。TensorFlow 也有一个 Keras 版本，位于`tf.keras`模块下。

### 总结

在本章中，您学习了深度学习和 TensorFlow 的基础知识。本章涵盖的词汇将在全书中使用。CNN 和 LSTM 等概念是许多应用程序的基本构建块。

在下一章中，我们将使用 LSTM 训练一个深度学习模型，用于对文本进行分类以应用于各种场景。

# 使用浅层模型进行语义嵌入

在本章中，我们将讨论理解词语之间语义关系的动机，并讨论识别此类关系的方法。在此过程中，我们将获得词语的向量表示，这将使我们能够在文档级别构建向量表示。

我们将在本章涵盖以下主题：

![](img/Image00001.gif)

词嵌入，通过简单的浅层神经网络训练，将词语表示为向量

![](img/Image00001.gif)

**连续词袋**（**CBOW**）嵌入，使用类似的神经网络从源词预测目标词

![](img/Image00001.gif) 句子嵌入，通过对 Word2vec 取平均值

![](img/Image00001.gif) 文档嵌入，通过对整个文档取平均值

### 词向量

词向量是许多应用中有用的构建块。它们捕获并编码词语之间的语义关系。因此，它们将词语转换为一系列数字，形成一个密集的向量，非常适合训练深度学习模型。在本章中，我们将详细研究构建此类具有语义意义的词嵌入的各种方法。

### 经典方法

传统上，构建词语表示的方法使用诸如词袋模型之类的东西。在该模型中，词语表示认为单个词语彼此独立。因此，此类表示通常使用独热表示，该表示指示词语在句子中的存在或不存在，以生成句子或文档中的向量表示。然而，这种表示在现实世界的应用中很少有用，因为词语的含义会根据其周围的词语而变化。例如，让我们考虑以下句子：*猫坐在破墙上*，以及，*狗跳过了砖结构*。从这两个句子中可以明显看出，尽管它们讨论的是两个独立的事件，但句子的语义含义彼此相似。例如，*狗*类似于*猫*，因为它们共享一个称为*动物*的实体，而*墙*可以被视为类似于*砖*结构。因此，虽然句子讨论的是不同的事件，但它们在语义上是相关的。在使用词袋模型（词语在其自身维度中编码）对词语进行编码的经典方法中，编码这种语义相似性是不可能的。

让我们考虑以下句子：

![](img/Image00001.gif) TensorFlow 是一个开源软件库

![](img/Image00001.gif) Python 是一种开源解释型软件编程语言 如果我们将前面的两行文本视为单独的文档，我们可以构建两个词语列表：

![](img/Image00001.gif) `[TensorFlow, is, an, open, source, software, library]`

![](img/Image00001.gif) `[Python, is, an, open, source, interpreted, software, programming, language]`

以下文档的词汇表可以写为：`[TensorFlow, is, an, open, source, software, library, Python, interpreted, programming, language]`，长度为 11 个词。

因此，我们可以将第一个文档表示如下：

![](img/Image00001.gif)

`[1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0]`

![](img/Image00001.gif)

`[0, 1, 1, 1, 1, 1, 0, 1, 1, 1, 1]`

在前面的表示中，每个数字表示词汇表中该位置的词语在文档中重复出现的次数。因此，我们可以看到，当词汇表增大时，词汇表中的大多数词语不会出现在每个文档中，使其成为一个长且大部分为空（零）的向量表示。向量的大小将是词汇表的大小，无论它有多大。

经典方法丢失的另一个重要方面是词语在句子中出现的顺序。传统的词袋方法聚合文档中存在的文本的词汇表，以获得存在词语的表示。然而，这是一个上下文丢失的缺点；类似于前面讨论的编码，它假设文档中的词语彼此独立。这种方法的另一个陷阱是，这种表示会导致数据稀疏性，这将使训练统计模型变得困难。这构成了使用词语向量表示的基本动机，其中词语的语义被编码在表示中。

### Word2vec

词语的向量表示允许对语义相似的词语进行连续表示，其中彼此相关的词语被映射到高维空间中彼此接近的点。这种词语表示方法建立在这样一个事实之上：共享相似上下文的词语也共享语义含义。Word2vec 就是这样一个模型，它试图通过使用其邻居直接预测一个词，学习称为**嵌入**的小而密集的向量。Word2vec 也是一个计算效率高的无监督模型，它从原始文本中学习词嵌入。为了学习这些密集向量，Word2vec 有两种形式：**CBOW**模型和**skip-gram**模型（由 Mikolov 等人提出）。



Word2vec 是一个浅层的三层神经网络，其中第一层和最后一层分别构成输入层和输出层；中间层则构建潜在表示，将输入词转换为输出向量表示。

Word2vec 的词向量表示使得探索词向量之间有趣的数学关系成为可能，这也是对词语的一种直观表达。例如，我们可以通过词向量表示来计算这个表达式的值：

`king - man = queen - woman`

从数学角度看，这个表达式评估的是由表达式所评估的词向量潜在空间的等价性。另一方面，从直观上理解，我们可以认为从 `king` 中移除 `man` 并加上 `woman` 就会得到 `queen`。只有在理解词语上下文的情况下，才能建立这种关系，而这在利用词语的位置关系时是可能的。从语义上可以明显看出，单词 `king` 出现的位置与 `man` 相关，类似于单词 `queen` 和 `woman` 彼此共现的方式：

![](img/Image00039.jpg) 词向量的转换

前面的截图展示了从 `woman` 到 `queen` 的词向量转换，以及这与从 `man` 到 `king` 的转换的相似性。理解这种关系的过程是通过 Word2vec 实现的，它使用一个简单的三层神经网络来预测周围的单词（给定一个输入词），或者预测目标单词（给定周围的单词）。这两种方法都是 Word2vec 方法的变体。使用输入词预测周围单词的方法是 skip-gram 模型，而使用周围单词预测目标单词的方法是 CBOW 模型。

### CBOW 模型

Word2vec 的 CBOW 模型从一组源上下文词中预测目标词。这意味着，在句子 `The cat sat on the dirty mat` 中，CBOW 尝试使用上下文词 `the`、`cat`、`sat`、`on` 和 `dirty` 来预测目标词 `mat` 的词向量。为了实现这一点，CBOW 构建了一个上下文-目标词对的元组。因此，对于上下文词集（`the`、`cat`、`sat`、`on`、`dirty`），我们预测单词 `mat`，表示为（`the`、`mat`）、（`cat`、`mat`）、（`sat`、`mat`）、（`on`、`mat`）、（`dirty`、`mat`）。

### skip-gram 模型

另一方面，skip-gram 模型执行与 CBOW 相反的任务，使用目标词来预测上下文词。以我们之前讨论的例子为例，在句子 `The cat sat on the dirty mat` 中，skip-gram 尝试使用上下文词 `mat` 的词向量来预测目标词 `the`、`cat`、`sat`、`on` 和 `dirty` 的词向量。因此，对于上下文词 `mat`，我们预测目标词（`the`、`cat`、`sat`、`on`、`dirty`），表示为（`mat`、`the`）、（`mat`、`cat`）、（`mat`、`sat`）、（`mat`、`on`）、（`mat`、`dirty`）。

### skip-gram 和 CBOW 模型架构的比较

下图展示了 CBOW 和 skip-gram 模型架构的比较：

![](img/Image00040.jpg)

该图展示了 skip-gram 如何学习使用附近的单词来预测目标词。另一方面，CBOW 学习基于其上下文中的单词（表示为词袋模型）来预测目标词，这些单词存在于目标词周围的固定大小窗口中。

通常，当数据集更大时，skip-gram 方法往往能产生更好的词向量表示。因此，在本章的剩余部分，我们将专注于构建一个 skip-gram 模型。我们还将探讨如何使用 TensorBoard 可视化训练好的词嵌入。这种可视化将帮助我们理解词嵌入背后的直觉。下一节将逐步讲解代码并分析结果。

### 构建 skip-gram 模型

第一步，我们将导入示例所需的 Python 模块：

```python
from tensorflow.contrib.tensorboard.plugins import projector
import os
import numpy as np
import tensorflow as tf
```

TensorFlow 中的 `projector` 模块为我们提供了必要的方法，以便将词向量添加到 TensorBoard 进行可视化。随后，我们将创建一个包含所有模型参数的字典，用于训练我们的 Word2vec 模型：

```python
# 与模型训练相关的参数
model_params = {
    "vocab_size": 50000,  # 最大单词数
    "batch_size": 64,  # 每个训练步骤的批处理大小
    "embedding_size": 200,  # 词嵌入向量的维度
    "num_negatives": 64,  # 要采样的负样本单词数
    "learning_rate": 1.0,  # 训练的学习率
    "num_train_steps": 500000,  # 训练模型的步数
}
```

我们将定义一个 `Word2vecModel` 类，用于模型定义、训练和可视化例程。该类及其 `__init__` 方法如下所示：

```python
class Word2vecModel:
    """
    初始化 Word2vec 模型的变量
    """
    def __init__(self, data_set, vocab_size,
                 embed_size, batch_size, num_sampled, learning_rate):
        self.vocab_size = vocab_size
        self.embed_size = embed_size
        self.batch_size = batch_size
        self.num_sampled = num_sampled
        self.lr = learning_rate
        self.global_step = tf.get_variable('global_step',
                                           initializer=tf.constant(0), trainable=False)
        self.skip_step = model_params["skip_step"]
        self.data_set = data_set
```

我们将使用 `__init__` 方法来初始化 Word2vec 模型参数。如前所述，我们将使用初始化方法来初始化模型的学习率、批处理大小、词汇表大小和嵌入向量大小。然后，我们将使用生成器导入数据，为此我们使用 TensorFlow 的 `Dataset` API，如下所示：

```python
data_set = tf.data.Dataset.from_generator(generator, (tf.int32, tf.int32),
                                          (tf.TensorShape([model_params["batch_size"]]),
                                           tf.TensorShape([model_params["batch_size"], 1])))
```

我们使用 `Dataset` API 从 `generator` 生成样本，并使用数据集的 `from_generator` 方法生成由 `generator` 产生元素的数据。`generator` 参数应该是一个可调用对象，返回一个支持 `iter()` 协议的对象。这可以是一个生成器函数。`generator` 生成的元素必须与给定的 `output_types` 参数兼容，以及可选的 `output_shapes` 参数。我们可以编写一个 `generator` 方法，如下所示：

```python
def generator():
    yield from batch_generator(model_params["vocab_size"],
                               model_params["batch_size"],
                               model_params["skip_window"],
                               file_params["visualization_folder"])
```

我们将定义一个方法来导入数据，为此我们创建了 `generator`。我们将使用 TensorFlow 的 `name_scope`，以确保图结构定义清晰，用于定义 Python 操作：

```python
with tf.name_scope('nce_loss'):
    # 构造 NCE 损失的变量
    nce_weight = tf.get_variable('nce_weight',
                                 shape=[self.vocab_size, self.embed_size],
                                 initializer=tf.truncated_normal_initializer(
                                     stddev=1.0 / (self.embed_size ** 0.5)))
    nce_bias = tf.get_variable('nce_bias',
                               initializer=tf.zeros([model_params["vocab_size"]]))
    # 定义损失函数为 NCE 损失函数
    self.loss = tf.reduce_mean(
        tf.nn.nce_loss(weights=nce_weight,
                       biases=nce_bias,
                       labels=self.target_words,
                       inputs=self.embedding,
                       num_sampled=self.num_sampled,
                       num_classes=self.vocab_size),
        name='loss')
```

然后，我们将创建另一个 `name_scope`，用于初始化一个嵌入矩阵和一个嵌入查找，该查找可以检索数据集中任何给定单词的嵌入。接着，我们将创建另一个 `name_scope`，用于定义损失函数。我们将使用**噪声对比估计**（**NCE**）损失，它将多项分类问题（例如预测下一个单词时遇到的问题）转换为二元逻辑回归问题。



对于数据集中的每个训练样本，增强分类器会接收一个真实对（一个出现在中心词，另一个出现在中心词的上下文中）以及`k`个随机选择的负对（由中心词和一个随机选择的、不在所选词上下文中出现的词汇表单词组成）。通过学习区分真实对和负对，分类器学习到词向量。实际上，这种损失确保了优化后的分类器不是预测下一个词，而是预测一对词是好还是坏。下一步，我们将定义用于训练的优化器：

```python
self.optimizer = tf.train.GradientDescentOptimizer(self.lr).minimize(self.loss, global_step=self.global_step)
```

`GradientDescentOptimizer`是一种实现梯度优化算法的优化器方法，它允许设置学习率参数以及执行优化的步数。

最后，我们将使用损失值创建直方图和标量摘要，以便在训练期间监控损失。我们将合并所有摘要，以便它们可以在 TensorBoard 上显示：

```python
with tf.name_scope('summaries'):
    tf.summary.scalar('loss', self.loss)
    tf.summary.histogram('histogram loss', self.loss)
    self.summary_op = tf.summary.merge_all()
```

在这些步骤中，我们训练神经网络`train_steps`步并监控损失。通常，训练的目标是减少这个损失值。然而，如果训练数据量较少，训练更长时间并使用更高维度的词表示往往会导致过拟合。因此，我们需要确保模型不会过拟合训练数据，同时也要确保其泛化能力良好。

在下一节中，我们将通过将词嵌入投影到低维空间，在 TensorBoard 上进行可视化。

## 词嵌入的可视化

我们将训练好的词向量嵌入到 TensorBoard 中，并通过将它们投影到二维空间来可视化学习到的向量。对于这种投影，我们可以使用 TensorBoard 中提供的 t-SNE 或 PCA 等方法。以下截图显示了使用 PCA 投影在 TensorBoard 上的效果：

![](img/Image00041.jpg)

前面的可视化展示了 TensorBoard 如何在其投影器上显示嵌入。然而，这个可视化看起来没什么用，而且由于使用了 PCA 降维，查看时也没有意义。因此，我们将切换到使用 t-SNE 的可视化模式，这是另一种降维技术，非常适合可视化高维数据：

![](img/Image00042.jpg)

在 t-SNE 投影中，词嵌入似乎呈现出一些模式，这从投影不同区域出现的聚类中可以明显看出。为了理解这些聚类发现的主题，TensorBoard 允许选择性地放大区域并查看其中的底层数据。这个操作可以这样理解：当我们在 TensorBoard 上检查一个孤立的聚类时，很明显这些向量捕捉到了关于单词及其相互关系的一些通用语义信息。有趣的是，所选特定聚类中的单词都是英文字母表中每个仅由单个字符组成的字母。

接下来，我们将搜索一个特定的单词并查看其最近的邻居：

![](img/Image00043.jpg) 单词 Germany 的聚类板

在这个例子中，我们搜索了单词`germany`，发现与给定单词最接近的词是`russia`、`italy`、`britain`等等——都是国家名称。非常有趣的是，这些信息都没有以标签或任何形式提供给模型。

模型发现单词之间语义关系的另一个例子如下图所示：

![](img/Image00044.jpg) 单词 book 的聚类板

这个例子显示了与单词`book`最接近的词是`story`、`novel`和`album`。这种语义关系是由模型发现的，这是 Word2vec 即使在没有提供先验信息的情况下也能证明非常有用的一个例子。

### 从词嵌入到文档嵌入

Word2vec 提供了一种非常优雅的方法来生成良好的词向量。然而，句子或文档级别的向量表示并非词向量本身固有的，因为每个文档中的单词数量是可变的。因此，文献中提出的一种将词嵌入扩展到文档的最简单方法是，对文档中可用的单个词嵌入进行平均。

因此，文档嵌入现在可以表示如下：

![](img/Image00045.jpg)

在前面的等式中，由于我们对句子中的所有单词赋予相等的权重，

![](img/Image00046.jpg)

。因此，所有权重都被平均加权以获得最终的文档嵌入。然而，这种方法内在地假设文档中的所有单词在提供文档含义方面具有同等的重要性。

### Sentence2vec

我们之前讨论的（用于获取文档级别向量表示）方法的一个主要缺点是，文档中的单词被赋予了相等的权重。这种方法抑制了句子中某些实际上为文档含义增加价值的单词的重要性。让我们用一个具体的例子来讨论这一点，说明该方法如何构建文档级别的向量表示。看看这个句子，*Jack and Jill went up the hill to fetch a pail of water*。在这个句子中，提供最多关于正在发生动作的上下文信息的单词是*Jack*、*Jill*、*hill*、*fetch*、*pail*和*water*。然而，前面的方法在构建表示时，对句子中的每个单词都赋予了相等的权重。

一个有趣的方法是使用词向量的加权平均，而不是对单词进行等权重处理。计算单词权重的一种方法是使用文档中每个单词的 tf-idf 权重。这种方法背后的逻辑是，文档中频繁出现的单词并不传达太多信息。另一方面，在不同文档中频繁出现的单词传达了关于该单词重要性的更多信息。

tf-idf 加权可以用以下等式解释：

![](img/Image00047.jpg) 在前面的等式中，`tf-idf[t, d]`根据术语`t`和文档`d`给出一个权重分数，如下所示：

![](img/Image00001.gif)

如果术语`t`在语料库的少数文档中出现，则权重最高

![](img/Image00001.gif)

如果术语在文档中出现次数较少，或在语料库的太多文档中出现（导致该单词的相关性较低），则权重较低

![](img/Image00001.gif)

当术语`t`在所有文档中都出现，并且在每个文档中出现多次时，权重最低

因此，获得良好文档级表示的方法是将文档中单个单词的权重进行归一化，并根据归一化后的单词权重对单词进行加权。这种方法不仅在文档表示中有效，而且计算成本低，因为它忽略了权重非常低的单词。与前面的方法类似，我们可以将 sentence2vec 嵌入表示如下：

![](img/Image00048.jpg)

这里的主要区别在于，权重`wi`现在是不同的，并且是使用 tf-idf 计算的。因此，最终的嵌入是词嵌入向量的加权平均。



使用原始权重的替代方法包括对权重应用阈值，将其转换为二进制格式。因此，阈值越低，用于生成文档表示的单词数量就越多，所需的计算量也越大。另一方面，较高的权重阈值会显著减少用于表示文档的单词数量，从而降低计算成本，但这可能会忽略那些对文档表示有潜在价值的单词。

### Doc2vec

Mikilov 等人提出了一种 Word2vec 模型的简单扩展，应用于文档层面。在此方法中，为了获得文档向量，会在文档中附加一个唯一的文档 ID。它与文档中的单词一起训练，以生成词嵌入的平均值（或拼接值），从而生成文档嵌入。因此，在我们之前讨论的示例中，doc2vec 模型的数据将如下所示：

![](img/Image00001.gif) TensorFlow 是一个开源软件库

![](img/Image00001.gif) Python 是一种开源的解释型软件编程语言。与之前的方法相反，文档列表现在如下所示：![](img/Image00001.gif)

[DOC_01, TensorFlow, is, an, open, source, software, library]

![](img/Image00001.gif)

[DOC_02, Python, is, an, open, source, interpreted, software, programming, language]

这个 doc2vec 模型看起来与我们讨论过的 CBOW 方法非常相似。因此，每个文档的文档向量`D`与词向量`W`同时训练。这导致词向量和文档向量都被训练，并且在训练完成后我们可以访问它们。这种方法与 CBOW 相似的原因是，模型试图根据上下文词预测目标词。因此，在示例中，`DOC_01`、`TensorFlow`、`is`和`an`被用来预测`open`。这个模型被称为**段落向量分布式记忆**（**PV-DM**）。文档向量背后的思想是表示文档中讨论的主题的语义上下文。

与 Word2vec 类似，PV-DM 模型的一个变体是**段落向量–分布式词袋**（**PV-DBOW**），它类似于 Word2vec 的 skip-gram 模型。因此，在这个版本中，模型根据上下文词预测目标词向量。例如，`DOC_01`被用来预测单词`TensorFlow`、`is`、`an`和`open`。doc2vec 相对于 Word2vec 的一个潜在优势是，不需要存储词向量。

### 文档嵌入的可视化

与之前的可视化类似，让我们看看 doc2vec 如何训练文档，以及最终的文档嵌入如何帮助我们理解文档的底层主题：

![](img/Image00049.jpg)

在前面的可视化中，您可以看到在截图的左上角和底部有一些可见的聚类。这个可视化表明，我们可以在没有任何明确标签的情况下，找出文档的主题。然而，让我们看看这些聚类包含什么：

![](img/Image00050.jpg)

在前面的聚类中，我们可以看到 doc2vec 模型发现了一组讨论**恶意软件攻击**的文档。中间的可视化显示了聚类，而右侧的列表显示了文档及其与文档**这是政府试图破坏加密货币吗**的相似度分数。可以看到，尽管这个文档没有任何关于恶意软件或攻击的单词，但 doc2vec 通过使用其他文档中**勒索软件**出现的上下文，发现该文档正在讨论恶意软件攻击。让我们探索嵌入投影仪中存在的另一个聚类：

这个聚类显示了一组与语料库中其他文档完全分离的文档。这些文档讨论了它们被归档的 URL，并包含一个 URL 以及从文档中归档的单词。此聚类中的其余文档也是 URL 和文本，类似于聚类中的其他文档：

![](img/Image00051.jpg) ![](img/Image00052.gif)

前面的图比较了 doc2vec 与 Word2vec 的 CBOW 模型。该图清楚地展示了 Word2vec 向 doc2vec 模型的扩展，即从学习词向量扩展到文档向量。

### 总结

在本章中，我们讨论了 Word2vec 及其变体，然后通过代码实现了一个 skip-gram 模型来理解单词关系。接着，我们使用 TensorBoard 可视化了词嵌入，并查看了其各种投影如何提供非常有用的可视化。然后，我们讨论了 Word2vec 的逻辑扩展以生成文档表示，我们通过利用 tf-idf 权重对其进行了改进。最后，我们讨论了 doc2vec 及其变体，用于构建文档级别的向量表示。我们还了解了如何使用 TensorBoard 通过文档嵌入发现文档中存在的主题。

在下一章中，我们将探讨使用深度神经网络进行文本分类。我们将了解可用于构建文本分类器的不同神经网络，并讨论每种架构的优缺点。

# 使用 LSTM 进行文本分类

文本分类是将自然语言文本或非结构化文本标记为预定义类别之一的任务。识别产品评论中的正面-负面情感、对新闻文章进行分类，以及根据客户在社交媒体上关于产品的对话对客户进行细分，都是文本分类的一些应用。一个现实世界的例子是 Gmail 中使用**机器学习**（**ML**）进行自动垃圾邮件检测。本章的主要目标是让读者理解并熟悉用于文本分类的实践深度学习方法。

在前面的章节（第 2 章，*使用 NLTK 进行文本分类和词性标注*）中，我们简要介绍了使用经典 ML 方法、词袋模型以及 NLTK 和 sklearn 进行文本分类。在本章中，我们将深入探讨使用深度学习方法对文本进行分类。本章的重点将主要放在使用**循环神经网络**（**RNNs**），如**长短期记忆**（**LSTM**）和**门控循环单元**（**GRUs**）进行文本分类。然而，为了完整性，我们也将介绍**卷积神经网络**（**CNNs**）。为了涵盖这个主题的广度，我们还将介绍一种相关的无监督学习方法，称为**主题建模**。总结一下，本章将涵盖以下主要主题：

![](img/Image00001.gif)

主题建模

![](img/Image00001.gif)

使用 CNN 对文本进行分类

![](img/Image00001.gif)

用于文本分类的 RNN

![](img/Image00001.gif)

使用迁移学习进行文本分类

![](img/Image00001.gif)

文本分类的最先进深度学习方法简要总结

### 文本分类的数据

在深入探讨文本分类中的**机器学习**（**ML**）问题之前，我们将看看互联网上可用的不同开放数据集。许多分类任务可能需要大量带标签的文本数据。这些数据可以大致分为二元类、多类和多标签。以下是一些在研究和一些竞赛（如 Kaggle）中用于基准测试的流行数据集：

**数据集名称**

1 IMDb 电影数据集

Twitter 情感[2 分析数据集]

**类别类型**

二元类

二元类

3

YouTube 垃圾邮件

收集数据集

^(新闻 4) 聚合器数据集 5 Yelp 评论

二元类

多类

多标签 6 亚马逊评论数据集 多类



^(多语言) 7 路透社语料库 [标签/多分类]

**来源**

http://ai.stanford.edu/~amaas/data/sentiment/

http://thinknook.com/twitter-sentiment-22/

https://archive.ics.uci.edu/ml/datasets/YouTube+Spam+Collection

https://archive.ics.uci.edu/ml/datasets/News+Aggregator

https://www.yelp.com/dataset

http://jmcauley.ucsd.edu/data/amazon/

http://trec.nist.gov/data/reuters/reuters.html

上述部分数据集也将作为本章的示例使用。虽然前面的列表并非详尽无遗，但提供这些数据集是为了让读者能够开始尝试文本分类和主题分类任务。

完整的开放数据集列表也可以在 UCI 仓库 (https://archive.ics.uci.edu/ml/datasets.html) 和 Kaggle (https://www.kaggle.com/datasets) 上找到。

### 主题建模

当我们有一组文档，但不清楚其类别时，主题模型可以帮助我们大致找到分类。该模型将每个文档视为主题的混合，可能有一个主导主题。

例如，假设我们有以下句子：

![](img/Image00001.gif)

将水果作为零食是一种健康的习惯

![](img/Image00001.gif)

定期锻炼是健康生活方式的重要组成部分

![](img/Image00001.gif)

葡萄柚和橙子是柑橘类水果

这些句子的主题模型可能会输出以下内容：![](img/Image00001.gif)

**主题 A**：40% 健康，20% 水果，10% 零食

![](img/Image00001.gif)

**主题 B**：20% 葡萄柚，20% 橙子，10% 柑橘

![](img/Image00001.gif)

**句子 1 和 2**：80% 主题 A，20% 主题 B

![](img/Image00001.gif)

**句子 3**：100% 主题 B

从模型的输出中，我们可以猜测*主题 A*是关于健康的，*主题 B*是关于水果的。尽管这些主题是先验未知的，但模型输出了文档中与健康、锻炼和水果相关的词语的相应概率。

从这些例子可以清楚地看出，主题建模是一种无监督学习方法。当我们在进行文本分类时标签很少或没有标签时，它有助于发现文档中的结构或模式。最流行的主题建模算法是**潜在狄利克雷分配**（简称 **LDA**）。关于 LDA 的原始论文使用变分贝叶斯方法来估计词语属于不同主题的概率。该算法的详细信息可以在论文 *Latent Dirichlet Allocation* 中找到，因为这超出了本书的范围 (https://dl.acm.org/citation.cfm?id=944937)。我们现在将看一个使用 LDA 进行主题建模的例子。我们将使用 `gensim` 库构建 LDA 模型，以在 `nltk` `webtext` 语料库的示例文本中查找主题，该语料库我们在第 2 章 *使用 NLTK 进行文本分类和词性标注* 中介绍过。此示例的完整 Jupyter Notebook 可在本书代码仓库的 `Chapter05/01_example.ipynb` 目录下找到。首先，我们将为示例导入必要的 Python 模块：

```python
from nltk.corpus import webtext, stopwords
import gensim
import random
from pprint import pprint
import numpy as np
import logging
#logging.basicConfig(format='%(asctime)s : %(levelname)s : %(message)s', level=logging.INFO)
```

这里，我们导入了 `nltk`、`webtext` 和 `stopwords` 语料库。要使用 `gensim` 模块，我们通过 `pip` 安装器安装它：

```
pip install gensim
```

这将在系统上安装 `gensim`。接下来的代码从相应的文本语料库中读取句子：

```python
firefox = webtext.sents('firefox.txt')
wine = webtext.sents('wine.txt')
pirates = webtext.sents('pirates.txt')
```

`sents` 函数从各自的文本语料库中读取句子。来自 Firefox 论坛、电影 *加勒比海盗* 剧本和葡萄酒评论的句子被收集到一个列表中，如以下代码所示：

```python
all_docs = []
all_docs.extend(firefox)
all_docs.extend(pirates)
all_docs.extend(wine)
random.shuffle(all_docs)
```

这将把所有文本文档整理到一个 Python 列表中，我们将打乱该列表，将其转换为随机的文本集合。稍后，我们将使用以下代码验证主题模型是否能够区分我们从 NLTK `webtext` 语料库中选择的三个不同主题类别：

```python
docs = [[word for word in doc if word not in stopwords.words('english')] for doc in all_docs]
docs = [doc for doc in docs if len(doc) > 1]
```

在下面的代码中，我们使用 NLTK `stopwords` 语料库从文本中移除停用词。我们还丢弃所有长度或单词数少于 1 的文档：

```python
chunksize = len(docs)
dictionary = gensim.corpora.Dictionary(docs)
corpus = [dictionary.doc2bow(doc) for doc in docs]
model = gensim.models.LdaModel(corpus=corpus, id2word=dictionary, num_topics=3, passes=20)
```

我们使用 `gensim` 的 `Dictionary` 类将我们的文本集合 `docs` 转换为词袋表示，存储在 `corpus` 变量中。字典将文档转换为稀疏的词袋向量，每个词或标记都有对应的 ID。这与字典一起传递给 `LdaModel` 进行 ID 到词的映射训练。我们还将主题数量设置为 3，这与我们从 NLTK `webtext` 语料库中获得的主题数量相同。最后，模型的遍历次数设置为 20。接下来的代码从语料库中提取主要主题：

```python
top_topics = model.top_topics(corpus)
print("Topic 1: ")
print(top_topics[0][0])
print("Topic 2: ")
print(top_topics[1][0])
print("Topic 3: ")
print(top_topics[2][0])
```

以下输出显示了主题以及每个主题中词语出现的概率：

**主题 1：**

```
[(0.029538315, '.'), (0.025298702, '"'), (0.018974159, "'"), (0.017001661, ''), (0.0097839413, '('), (0.0089947991, 'page'), (0.0080595175, ')'), (0.0076006982, 'window'), (0.0075753955, 'Firefox'), (0.0061700493, 'open'), (0.0058493023, 'menu'), (0.0057583884, 'bar'), (0.005752211, ':'), (0.0057242708, 'tab'), (0.0054682544, 'new'), (0.0053855875, 'Firebird'), (0.0052021407, 'work'), (0.0050605903, 'browser'), (0.00455163, '0'), (0.0045419205, 'button')]
```

**主题 2：**

```
[(0.10882618, '.'), (0.048713163, ','), (0.033278842, '-'), (0.019521466, 'I'), (0.018609792, '***'), (0.011298033, 'fruit'), (0.010273052, 'good'), (0.0097078849, 'A'), (0.0089780623, 'wine'), (0.0089215562, "'"), (0.0087491088, 'bit'), (0.0080983331, 'quite'), (0.0072782212, 'Top'), (0.0061755609, '****'), (0.0060614017, '**'), (0.005842932, 'nose'), (0.0057750815, 'touch'), (0.0049686432, 'Bare'), (0.0048470194, 'Very'), (0.0047901836, 'palate')]
```

**主题 3：**

```
[(0.051035155, ','), (0.043318823, ':'), (0.037644491, '.'), (0.029482145, '['), (0.029230012, ']'), (0.023068342, "'"), (0.019555457, '!'), (0.012494524, 'Jack'), (0.011483309, '?'), (0.010315109, '*'), (0.008776715, 'JACK'), (0.008776715, 'SPARROW'), (0.0074223313, '-'), (0.0061529884, 'WILL'), (0.0061529884, 'TURNER'), (0.0060977913, 'Will'), (0.0055771996, 'I'), (0.0054870662, '...'), (0.0041205585, 'ELIZABETH'), (0.0041205585, 'SWANN')]
```

我们可以从模型的输出中看到一些基于每个主题词语出现的模式，尽管输出似乎甚至包括标点符号。主题 1 似乎是关于 Firefox 论坛的，主题 2 遵循葡萄酒评论的主题，主题 3 则来自 *加勒比海盗* 电影剧本。

### 主题建模与文本分类



正如我们在前一个示例中看到的，主题建模并非互斥，因为它将文档建模为主题混合体。例如，一个文档可以被归类为 70%的主题 A 和 30%的主题 B。另一方面，文本分类则将文档排他性地归入特定类别。然而，这需要可能并非总是可用的标注数据。也可以将主题模型的输出用作文本分类的特征，这可能会提高分类的准确性。主题模型还可以用于快速创建人工标注数据，随后可用于训练文本分类器。我们已经探讨了主题建模，并了解了它与文本分类的区别或互补关系。现在，让我们探索使用深度学习模型进行文本分类。

### 文本分类的深度学习元架构

深度学习文本分类模型架构通常由以下三个按顺序连接的组件组成：

![](img/Image00001.gif)

嵌入层

![](img/Image00001.gif)

深度表示组件

![](img/Image00001.gif)

全连接部分

我们将在接下来的主题中分别讨论它们。

### 嵌入层

给定一个词 ID 序列作为输入，嵌入层将其转换为一个稠密词向量的输出列表。正如我们在第 3 章《使用浅层模型的语义嵌入》中看到的，词向量捕获了词语的语义。在 TensorFlow 等深度学习框架中，这部分通常由嵌入查找层处理，该层存储一个查找表，将数字 ID 表示的词语映射到其稠密向量表示。

### 深度表示

深度表示以嵌入向量序列作为输入，并将其转换为压缩表示。压缩表示有效地捕获了文本中词语序列的所有信息。深度表示部分通常是一个**RNN**，尽管也可以使用**CNN**。对于 RNN，文本的压缩表示是最后一个时间步之后网络输出的最终隐藏状态。在 CNN 中，这将是最后一层的输出，通常是最大池化层。因此，RNN 和 CNN 的输出都捕获了文本输入的深度表示。

### 全连接部分

**全连接部分**接收来自 RNN 或 CNN 的深度表示，并将其转换为最终的输出类别或类别分数。该组件由全连接层以及批归一化层和可选的 dropout 层（用于正则化）组成。

我们现在了解了深度学习文本分类器的通用元架构。在接下来的章节中，我们将深入探讨文本分类器的实践示例，并在过程中融入这一架构。具体来说，我们将研究识别 YouTube 视频评论中的垃圾邮件和对新闻文章进行分类。

### 使用 RNN 识别 YouTube 视频评论中的垃圾邮件

作为第一个示例，我们将探讨识别 YouTube 视频评论中垃圾邮件的问题。此示例的完整 Jupyter Notebook 可在本书代码仓库的`Chapter05/02_example.ipynb`目录下找到。数据包含带有二元标签的评论，指定评论是真实评论还是垃圾邮件。以下代码将 CSV 格式的评论加载到 pandas DataFrame 中：

```python
comments_df_list = []

comments_df_list = []

comments_df_list = []

comments_df_list = []

Shakira.csv'] for f in comments_file:

df = pd.read_csv(f,header=0)

comments_df_list.append(df)

comments_df = pd.concat(comments_df_list)

comments_df = comments_df.sample(frac=1.0)

print(comments_df.shape)

comments_df.head(5)
```

以下输出显示了 YouTube 评论的样本及其各个字段：

```
COMMENT_ID

102z12dfr5irwr5chwm3232gvnq2laqcdezn04

117z133ibkihkmaj3bfq22rilaxmp2yt54nb

331_2viQ_Qnc68Qq98m0mmx4rlprYiD6aYgMb2x3bdupEM

322z13cedgolkfvw3xey22kcnzrfm3egjj0z

133 LneaDw26bFugQanw0UtVOqzEgWt6mBD0k6SsEV7u968 AUTHOR DATE CONTENT ^(**CLASS**) Carlos I am going to blow Rueda 2015-05-22T15:04:20.310000 my mind 0 Debora

Favacho 2015-05-21T14:08:41.338000 BEST SONG EVER 0 (Debora X3333333333

Sparkle)

Hidden 2013-08-01T09:19:56.654000 Hi. Check out and 1 Love share our songs. Rafael 2015-01-25T20:57:46.039000 Check out this 1 Diaz Jr video on YouTube:

You guys should Jacob

Johnson NaN

check out this

EXTRAORDINARY 1 w...
```

在这里，我们从五个流行的 YouTube 视频中加载`.csv`文件，并将它们加载到 pandas DataFrame 中。从输出中我们可以看到，它显示了有效评论和垃圾邮件。`CONTENT`列包含评论文本，`CLASS`列对于垃圾邮件设置为 1，否则为 0。我们将使用以下代码，将所有评论大小的平均值作为每条评论的最大大小。任何词数超过此值的评论将被截断，以保持训练数据长度固定：

```python
average_comments_size = int(sum([len(c) for c

in comments_df.CONTENT])/comments_df.shape[0])

print(average_comments_size)
```

我们利用`vocabulary_processor`来预处理所有评论，并将数据按 80%到 20%的比例分割为训练集和测试集，如以下代码所示：

```python
vocabulary_processor =

tf.contrib.learn.preprocessing.VocabularyProcessor(average_comments_size) X_transform = vocabulary_processor.fit_transform(comments_df.CONTENT) X_transform = np.array(list(X_transform))

y = comments_df.CLASS.values

X_train, X_test, y_train, y_test =

model_selection.train_test_split(X_transform,

y, test_size=0.2, random_state=42)

n_words = len(vocabulary_processor.vocabulary_)
```

在本示例和本章后续示例中，我们将利用 TensorFlow estimator API 来创建、训练和测试模型。TensorFlow 中的 Estimators 提供了一个易于使用的接口，用于构建图、初始化变量、创建检查点文件以及保存摘要以供 TensorBoard 查看。我们将使用以下代码来创建`estimator`：

```python
def get_estimator_spec(input_logits, out_lb, train_predict_m): preds_cls = tf.argmax(input_logits, 1)

if train_predict_m == tf.estimator.ModeKeys.PREDICT:

return tf.estimator.EstimatorSpec(

mode=train_predict_m,

predictions={

'pred_class': preds_cls,

'pred_prob': tf.nn.softmax(input_logits)

})

tr_l = tf.losses.sparse_softmax_cross_entropy(labels=out_lb, logits=input_logits)

if train_predict_m == tf.estimator.ModeKeys.TRAIN:

adm_opt = tf.train.AdamOptimizer(learning_rate=0.01) tr_op = adm_opt.minimize(tr_l,

global_step=tf.train.get_global_step())

return tf.estimator.EstimatorSpec(train_predict_m, loss=tr_l, train_op=tr_op)

eval_metric_ops = {'accuracy':

tf.metrics.accuracy(labels=out_lb, predictions=preds_cls)}

return tf.estimator.EstimatorSpec(train_predict_m, loss=tr_l, train_op=tr_op)
```

`AdamOptimizer`用于优化损失函数，我们使用`tf.losses.sparse_softmax_cross_entropy`函数。该函数根据两个类别的 logits 概率分布和真实标签计算交叉熵：

```python
def rnn_model_fn(features, labels, mode):

comments_wd_vec = tf.contrib.layers.embed_sequence(

features[COMMENTS_FT], vocab_size=n_words, embed_dim=EMBED_DIMENSION)

comments_word_list = tf.unstack(comments_wd_vec, axis=1) rnn_cell = tf.nn.rnn_cell.GRUCell(average_comments_size) _, comments_encoding = tf.nn.static_rnn(rnn_cell,

comments_word_list, dtype=tf.float32)

logits = tf.layers.dense(inputs=comments_encoding,

units=2, activation=None)

return get_estimator_spec(input_logits=logits,

out_lb=labels, train_predict_m=mode)
```



如前一节所述，关于模型的文本分类元架构，我们使用了一个嵌入层后接一个`GRUCell`。GRU 的输出被送入一个全连接层以计算`logits`。`logits`输出随后被传递到 softmax 层以计算类别预测。本示例中使用的 GRU 单元与 LSTM 类似，不同之处在于它输出隐藏状态而没有控制门。因此，LSTM 比 GRU 多一个门。此外，与 LSTM 不同，GRU 可能无法记住长期的词语关联。然而，对于这个特定任务，这些差异可能并不显著。你也可以在代码中尝试用 LSTM 替换 GRU 单元，如下所示：

```python
run_config = tf.contrib.learn.RunConfig()
run_config = run_config.replace(model_dir='/tmp/models/', save_summary_steps=10, log_step_count_steps=10)
classifier = tf.estimator.Estimator(model_fn=rnn_model_fn, config=run_config)
```

我们使用`RunConfig`将模型检查点文件存储在`/tmp/models`目录下。日志和摘要步骤频率也从其默认值 100 修改为 10，以便在 TensorBoard 中更好地可视化。你也可以在代码中相应地修改这些值。最后，我们使用以下代码训练模型 200 步：

```python
train_input_fn = tf.estimator.inputs.numpy_input_fn(
    x={COMMENTS_FT: X_train},
    y=y_train,
    batch_size=128,
    num_epochs=None,
    shuffle=True)
classifier.train(input_fn=train_input_fn, steps=200)
```

输出

```
INFO:tensorflow:Saving checkpoints for 200 into /tmp/models/model.ckpt.
INFO:tensorflow:Loss for final step: 0.000836024.
```

模型在测试数据上进行评估，我们获得了 94%的准确率，如以下代码所示：

```python
test_input_fn = tf.estimator.inputs.numpy_input_fn(
    x={COMMENTS_FT: X_test},
    y=y_test,
    num_epochs=1,
    shuffle=False)
preds = classifier.predict(input_fn=test_input_fn)
y_predicted = np.array(list(p['pred_class'] for p in preds))
y_predicted = y_predicted.reshape(np.array(y_test).shape)
acc = metrics.accuracy_score(y_test, y_predicted)
print('Accuracy: {0:f}'.format(acc))
```

以下是上述代码的输出：

```
INFO:tensorflow:Restoring parameters from /tmp/models/model.ckpt200
Accuracy: 0.905612
```

为了可视化图表和训练过程，启动 TensorBoard 时将`logdir`指向我们在`RunConfig`中使用的相同路径。将浏览器指向`localhost:6006`（默认）以查看图表和绘图。我们可以看到损失随着训练步骤稳步下降，如下图所示：

![训练损失和步骤/秒](img/Image00053.jpg)

模型图的可视化显示了输入、嵌入层、RNN 单元、全连接层和 softmax 输出：

![文本分类模型](img/Image00054.jpg)

在嵌入投影中，我们还可以看到词嵌入被清晰地分离成模型学习到的两个簇。以下截图显示了与垃圾邮件相关的词语和与真实评论相关的词语的示例。这表明模型如何将与这两个类别相关的词向量推入不同的簇：

![使用 PCA 的词向量可视化](img/Image00055.jpg)

我们已经了解了如何使用基于 RNN 的深度学习模型进行文本分类。如前所述，我们也可以使用 CNN 进行文本分类，接下来我们将探讨这一点。

### 使用 CNN 按主题分类新闻文章

在这个示例中，我们将使用由新闻聚合器收集的新闻网页引用数据集。数据集中有四个类别，分别属于科技、商业、娱乐和健康新闻。本示例的完整 Jupyter Notebook 可以在本书代码仓库的`Chapter05/03_example.ipynb`目录下找到。

我们将首先查看此数据集的数据样本：

```python
news_df = pd.read_csv('data/newsCorpora.csv', delimiter='\t', header=None, names=['ID','TITLE','URL','PUBLISHER','CATEGORY','STORY','HOSTNAME','TIMESTAMP'])
news_df = news_df.sample(frac=1.0)
news_df.head(5)
```

数据集以表格格式表示如下：

| ID | TITLE | CATEGORY |
|---|---|---|
| 225897 | Fed's Dudley sees *relatively slow* rate hike... | b |
| 26839 | L'Wren Scott's death officially ruled as suicide | e |
| 32332 | Idina Menzel Says She *Benefited* From John Tr... | e |
| 188058 | Weak earnings and the dark cloud of Ukraine co... | b |
| 22176 | Android Wear- Google's latest PLAY | t |

这里，我们只对`TITLE`和`CATEGORY`列感兴趣。`CATEGORY`列将被设置为新闻所属的四个类别之一。这由字符`t`、`b`、`e`和`m`分别表示科技、商业、娱乐和健康。与前面的示例一样，我们取`TITLE`的平均大小作为最大文档大小，以固定训练实例的长度。

TensorFlow 的`vocabulary_processor`用于将每个`TITLE`文本预处理为单词列表，列表长度固定为平均标题大小。如果单词数大于平均标题大小，则文本被截断。如果小于平均标题大小，则用零填充。这通过以下代码实现：

```python
lencoder = LabelEncoder()
voc_processor = tf.contrib.learn.preprocessing.VocabularyProcessor(average_title_size)
X_transform = voc_processor.fit_transform(news_df.TITLE)
X_transform = np.array(list(X_transform))
y = lencoder.fit_transform(news_df.CATEGORY.values)
X_train, X_test, y_train, y_test = model_selection.train_test_split(X_transform, y, test_size=0.2, random_state=42)
n_words = len(voc_processor.vocabulary_)
n_classes = len(lencoder.classes_)
```

与之前一样，使用带有稀疏 softmax 交叉熵的`AdamOptimizer`来训练模型。对于模型，我们将前一个示例中的`GRUCell`替换为一个卷积层后接最大池化层。过滤器数量设置为 5，过滤器高度设置为 3，宽度等于嵌入大小。因此，过滤器卷积每次处理三个单词，步长为 1，如步长参数中指定。卷积层数量设置为 1，以实现简单的架构和更快的训练。你可以尝试增加过滤器数量和卷积层数量。请注意，我们还将输入嵌入重塑为四维张量，最后一个通道维度为 1。以下代码展示了 CNN 模型的构建方式：

```python
filter_size = 3
num_filters = 5

def cnn_model_fn(features, labels, mode):
    news_word_vectors = tf.contrib.layers.embed_sequence(features[NEWS_FT], vocab_size=n_words, embed_dim=WORD_EMBEDDING_SIZE)
    news_word_vectors = tf.expand_dims(news_word_vectors, -1)
    filter_shape = [filter_size, WORD_EMBEDDING_SIZE, 1, num_filters]
    W = tf.Variable(tf.truncated_normal(filter_shape, stddev=0.1), name="W")
    b = tf.Variable(tf.constant(0.1, shape=[num_filters]), name="b")
    conv1 = tf.nn.conv2d(news_word_vectors, W, strides=[1, 1, 1, 1], padding="VALID", name="conv1")
    relu1 = tf.nn.relu(tf.nn.bias_add(conv1, b), name="relu")
    pool1 = tf.nn.max_pool(relu1, ksize=[1, average_title_size - 3 + 1, 1, 1], strides=[1, 1, 1, 1], padding='VALID', name="pool1")
    activations1 = tf.contrib.layers.flatten(pool1)
    logits = tf.contrib.layers.fully_connected(activations1, n_classes, activation_fn=None)
    return get_estimator_spec(input_logits=logits, out_lb=labels, train_predict_m=mode)
```

与之前一样，我们使用以下代码训练模型 200 步，并在测试数据上进行评估：

```python
run_config = tf.contrib.learn.RunConfig()
run_config = run_config.replace(model_dir='/tmp/models/', save_summary_steps=10, log_step_count_steps=10)
classifier = tf.estimator.Estimator(model_fn=cnn_model_fn, config=run_config)
train_input_fn = tf.estimator.inputs.numpy_input_fn(
    x={NEWS_FT: X_train},
```



y=y_train,
batch_size=len(X_train),
num_epochs=None,
shuffle=True)

`classifier.train(input_fn=train_input_fn, steps=100)`

以下是测试数据的输出结果：

```
INFO:tensorflow:Restoring parameters from /tmp/models/model.ckpt-27 Accuracy: 0.903094

[[20990 534 108 1559]
[ 410 29606 142 331]
[ 493 1432 5741 1381]
[ 1266 369 162 19960]]
```

我们可以看到准确率和混淆矩阵。准确率约为 93%，混淆矩阵的对角线列显示了文档类型的正确预测。我们可以在 TensorBoard 中可视化模型图和学习指标图表：

![](img/Image00056.jpg) 训练损失和步数/秒

我们可以看到训练损失随着训练步数的增加而减少。通过添加更多卷积层和增加过滤器数量，可以提高准确率，如下图所示：

![](img/Image00057.jpg) 用于文本分类的 CNN 模型

该图显示了输入、嵌入层、卷积层、最大池化、全连接层和 softmax 输出。

我们已经了解了如何将相同的神经网络元架构用于文本分类。两个示例之间的唯一区别在于，第一个使用 RNN 作为深度表示，而后者使用了 CNN。但在两个示例中，输入词嵌入都是从头开始使用训练数据学习的。在训练数据较少的情况下，我们可以转向其他方法，如迁移学习。在下一个示例中，我们将使用预学习的词嵌入进行文本分类。

### 使用 GloVe 嵌入的迁移学习

**全局向量**（`GloVe`）使用大型文本语料库中的全局词-词共现统计来获得词的密集向量表示。它是一种无监督学习方法，其目标是使学习到的向量的点积等于共现概率的对数。这转化为嵌入空间中向量的差异，因为对数比的比值等于对数的差值。

在这个示例中，我们将使用在 Twitter 数据上预训练的 GloVe 嵌入。该数据包含约 20 亿条推文，词汇量为 120 万。对于分类任务，我们使用亚马逊即时视频的用户评论或评分。首先，我们必须以 JSON 格式加载评论数据，并将其转换为 pandas DataFrame，如以下代码所示：

```python
json_data = []
with gzip.open('data/reviews_Amazon_Instant_Video_5.json.gz', 'rb') as json_file:
    for json_str in json_file:
        json_data.append(json.loads(json_str))
reviews_df = pd.DataFrame.from_records(json_data)
```

对于我们的分类任务，我们只关心`reviewText`字段和`overall`列，它们分别代表用户评论文本和评分。我们打印样本数据以查看评分和评论文本，如以下代码所示：

```python
reviews_df[['overall','reviewText']].head(5)
```

以下是上述代码的输出：

```
   overall                                         reviewText
9102     4.0  I enjoy this show because it shows old stuff t...
22551    5.0  I really enjoy these programs. I am a pretty g...
33811    3.0  Decent cast, but it seems a little formulaic...
8127     5.0  My kids love this show. It's one of my 3 year...
17544    5.0  How they keep coming up with the shenanigans t...
```

然后使用以下代码从 GloVe 嵌入文本文件加载词向量：

```python
def build_word_vector_matrix(vector_file):
    np_arrays = []
    labels_array = []
    with codecs.open(vector_file, 'r', 'utf-8') as f:
        for i, line in enumerate(f):
            sr = line.split()
            if(len(sr)<26):
                continue
            labels_array.append(sr[0])
            np_arrays.append(np.array([float(j) for j in sr[1:]]))
    return np.array(np_arrays), labels_array
```

文件中的每一行由一个词及其对应的向量表示组成。这被读入 numpy 数组`np_arrays`，对应的词被读入`labels_array`。调用`build_word_vector_matrix`时，返回词标记和词向量数组。像之前一样，我们使用 TensorFlow 的`vocabulary_processor`将评论数据转换为固定长度的句子，最大长度等于所有评论的平均大小。我们将评论 DataFrame 传递给`vocabulary_processor`以实现这一点，如以下代码所示：

```python
lencoder = LabelEncoder()
voc_processor = tf.contrib.learn.preprocessing.VocabularyProcessor(average_review_size)
voc_processor.fit(vocabulary)

X_transform = voc_processor.transform(reviews_df.reviewText)
X_transform = np.array(list(X_transform))

y = lencoder.fit_transform(reviews_df.overall.values)

X_train, X_test, y_train, y_test = model_selection.train_test_split(X_transform,
                                                                    y, test_size=0.2, random_state=42)
n_words = len(voc_processor.vocabulary_)
n_classes = len(lencoder.classes_)
```

估计器的模型函数使用 RNN，与我们之前的示例类似，只是我们为输入嵌入变量`word_embeddings`设置了`Trainable=False`。这确保了在模型训练期间，嵌入不会被再次学习。请注意，`word_embeddings`变量包含 GloVe 嵌入的查找表。以下代码展示了用于创建 RNN 模型的函数：

```python
def rnn_model_fn(features, labels, mode):
    em_plholder = tf.placeholder(tf.float32, [voc_size, WD_EMB_SIZE])
    Wt = tf.Variable(em_plholder, trainable=False, name='Wt')
    comments_word_vec = tf.nn.embedding_lookup(Wt, features[REVIEW_FT])
    comments_wd_l = tf.unstack(comments_word_vec, axis=1)

    rnn_cell = tf.nn.rnn_cell.GRUCell(WD_EMB_SIZE)
    _, comments_encoding = tf.nn.static_rnn(rnn_cell,
                                            comments_wd_l, dtype=tf.float32)

    dense = tf.layers.dense(comments_encoding,
                            units=512, activation=tf.nn.relu)
    dropout = tf.layers.dropout(inputs=dense,
                                rate=0.4, training=(mode==tf.estimator.ModeKeys.TRAIN))
    logits = tf.layers.dense(inputs=dropout, units=n_classes)
    return get_estimator_spec(input_logits=logits, out_lb=labels,
                              train_predict_m=mode,
                              embedding_placeholder=em_plholder)
```

像我们之前所做的那样，我们可以在 TensorBoard 中查看模型图和训练情况。我们可以看到学习率随着步数的增加而稳步下降：

![](img/Image00058.jpg) 训练损失和步数/秒

下图显示了具有`word_embedding`输入、RNN 层、全连接层和最终 softmax 输出的网络：

![](img/Image00059.jpg) 使用 GloVe 嵌入的模型

### 多标签分类

到目前为止，我们看到的问题都是需要将文本分类为一个类别或标签。存在一些文本分类问题，我们可能需要为同一文档附加多个类别。例如，在 Yelp 评论数据集中，评论者可能谈论餐厅的不同方面，如食物、氛围、服务质量等。在这种情况下，我们需要识别评论属于哪些类别，以便理解整体评论。我们现在将探讨一些针对此问题的现有方法。

### 二元相关性

识别文档*L*个标签的多标签分类可以转换为*L*个二元分类问题。在这种方法中，我们将一个文档传入*L*个二元分类器，每个分类器都经过训练以识别*L*个类别中的一个。*L*个分类器的输出被合并以产生文档所属的类别标签向量。即使是像决策树这样的简单模型，也可以用于二元分类器。

虽然这是最简单的方法，但缺点是它假设类别之间是相互独立的，而这并不总是如此。例如，在我们的 Yelp 评论示例中，氛围和服务类别可能是相关的。我们现在将探讨处理此问题的其他方法。

### 用于多标签分类的深度学习



在论文《*大规模多标签文本分类——神经网络再探*》（https://arxiv.org/abs/1312.5419）中，Nam 等人通过使用一个带有隐藏层和输出单元的深度`多层感知机`（`MLP`）来解决此问题，其输出单元为标签生成分数。他们使用一个标签预测器，该预测器基于排序损失函数，通过阈值处理将深度网络输出的标签分数转换为二元类别。该方法的详细信息可在上述论文中找到。

下图说明了这种方法：

![](img/Image00060.jpg) 多标签分类方法

在上图中，输出包含九个可能的标签，并对其应用了阈值处理。选择了能产生最高`F1`分数的阈值，即中间的那个。蓝色条形代表一个训练样本的相关标签。

虽然有许多针对多类问题的最先进深度学习文本分类方法，但它们也可以输出多标签的前 k 个类别预测（或者我们可以应用阈值处理）。我们将研究一些可用于多标签分类的多类别模型。一个近期流行的深度学习方法是 fastText，正如 A Joulin 等人在论文《*高效文本分类的技巧集*》（https://arxiv.org/abs/1607.01759）中所探讨的。在 fastText 中，一个文档通过平均文档中出现的单词的词嵌入向量来表示。然后，这个平均文档向量被传递到一个 softmax 层，该层输出类别概率。因此，这种方法没有考虑词序。在 Kim 等人论文《*用于句子分类的卷积神经网络*》（http://www.aclweb.org/anthology/D14-1181）中，使用了一个 CNN 处理文档词嵌入的拼接。多个滤波器应用于文档，其输出被馈送到一个最大时间池化层。随后是一个全连接层，其 softmax 输出对应于*L*个标签。这就是我们在一个使用 CNN 进行文本分类的示例中所采用的方法。在 Liu 等人的论文《*用于极端多标签文本分类的深度学习*》（https://dl.acm.org/citation.cfm?id=3080834）中，他们利用 XML-CNN 架构进行多标签分类。特别是，先前的方法在处理大量标签和/或标签分布不均时可能效果不佳。XML-CNN 架构试图解决这个问题。

下图说明了该架构：

![](img/Image00061.jpg)

在上图中，该模型使用了一个带有动态最大池化和全连接 sigmoid 输出的 CNN，用于处理大规模标签空间。文本分类中另一个近期的最先进方法是基于注意力的网络，与我们目前描述的所有方法相比，它显示出有希望的改进。我们将在下一个主题中探讨一篇关于此的近期论文。

### 用于文档分类的注意力网络

在论文《*用于文档分类的层次注意力网络*》（http://www.cs.cmu.edu/~./hovy/papers/16HLT-hierarchical-attention-networks.pdf）中，Yang 等人使用了一种层次化的深度学习架构来对文档进行分类。他们想法的主要直觉是，文档具有固有的层次结构，例如单词组成句子，句子组成文档。此外，并非文档的所有部分在捕捉回答特定查询所需的语义和意义上都同等重要。他们利用了两种类型的注意力，一种在单词级别，另一种在句子级别。除此之外，文本表示也被分为句子级别和文档级别。下图展示了网络的不同组成部分，这些部分捕捉单词级别和句子级别的深层表示以及相应的注意力机制：

注意力网络的组成部分

该论文中提出的模型的 Keras 实现可在 GitHub https://github.com/richliao/textClassifier 获取，TensorFlow 实现可在 https://github.com/ematvey/hierarchical-attention-networks 找到。

![](img/Image00052.gif)

### 总结

在本章中，我们探索了使用基于 LSTM、GRU 和 CNN 的网络进行文本分类的不同技术。我们还触及了主题建模，这是文本分类中的一个相关问题。介绍了一个使用 gensim 进行主题建模的简单示例。我们看到了一些使用真实世界数据集进行情感分类、评论评分预测和垃圾邮件检测的解决方案。这让我们概述了如何使用循环神经网络和卷积网络等深度学习技术来处理文本分类问题。还涵盖了一个使用预训练词嵌入进行迁移学习的例子。最后，我们讨论了最先进技术，如极端多标签分类和注意力网络，这些技术可应用于复杂的文本分类场景。

在下一章中，我们将探讨关于搜索和去重以识别相似文档的深度学习方法。

# 使用 CNN 进行搜索和去重

深度神经网络在提供大量数据点时已被证明工作得非常好。然而，对于大多数搜索引擎来说，构建大型搜索引擎的数据匮乏是一个主要问题。在文本数据中搜索的传统方法涉及领域理解和关键词映射。这些为搜索引擎提供了包含主题足够信息的知识图谱，以便引擎能够找到答案。然后，搜索引擎还能够通过获取主题之间的关系来扩展到新主题。

在本章中，我们将探索如何使用`机器学习`（`ML`）构建搜索引擎，并将其用于匹配和去重等任务。为了理解深度学习如何改进我们的搜索，我们将使用传统方法（如 TF-IDF 和潜在语义索引）构建基线方法。随后，我们将开发一个`卷积神经网络`（`CNN`），该网络学习识别重复文本。我们将比较传统方法与 CNN，以理解每种方法的优缺点。

我们将搜索任务视为理解句子语义的能力。在大型数据语料库中搜索文本需要获得文本的适当表示。我们将把去重任务作为分类器的扩展来处理。

### 数据

为了构建我们的搜索和检索系统，我们将使用相同的数据进行训练和测试。我们将使用`Quora`重复问题数据来构建我们的搜索和检索方法。Quora 重复问题对的任务是确定两对问题是否具有相同的意义。数据包含一对问题和一个由人类专家标记的真实标签，指出这对问题是否是重复的。提供的真实数据还提到这些标签是主观的，意味着并非所有人类专家都可能同意这对问题是否相似。因此，由于文本数据固有的主观性，数据应被视为*有参考价值的*，而非 100%准确。

### 数据描述



提供的数据以 `id`、`qid1`、`qid2`、`question1`、`question2` 和 `is_duplicate` 的形式呈现。其中，`id` 字段提供训练对的 ID，`qid1` 和 `qid2` 分别提供每个问题的 ID，`question1` 和 `question2` 是用于训练的每个问题的完整文本，而 `is_duplicate` 是一个布尔值或目标值，如果文本对是重复的（语义上相同）则设置为 1，如果不是重复的则设置为 0。我们将用于训练的数据包含大约 404,000 个问题对及其标签。

### 训练模型

我们将训练一个模型来匹配这些问题对。首先，导入相关库，如下所示：

```python
import sys
import os
import pandas as pd
import numpy as np
import string
import tensorflow as tf
```

以下是一个函数，它接受一个 pandas 文本序列作为输入。然后，该序列被转换为一个列表。列表中的每个项目都被转换为字符串，转换为小写，并去除周围的空格。整个列表被转换为一个 NumPy 数组，然后返回：

```python
def read_x(x):
    x = np.array([list(str(line).lower().strip()) for line in x.tolist()])
    return x
```

接下来是一个函数，它接受一个 pandas 序列作为输入，将其转换为列表，并作为 NumPy 数组返回：

```python
def read_y(y):
    return np.asarray(y.tolist())
```

下一个函数将数据分为训练集和验证集。验证数据有助于查看在训练数据上训练的模型在未见过的数据上的泛化能力。验证数据是通过随机打乱数据索引来选择的。该函数接受问题对及其对应的标签作为输入，以及分割比例：

```python
def split_train_val(x1, x2, y, ratio=0.1):
    indicies = np.arange(x1.shape[0])
    np.random.shuffle(indicies)
    num_train = int(x1.shape[0]*(1-ratio))
    train_indicies = indicies[:num_train]
    val_indicies = indicies[num_train:]
```

训练和验证的比例设置为 10%，相应地，通过切片数组将打乱的索引分为训练和验证。由于索引已经打乱，它们可以直接用于分割训练数据。输入数据有两个问题对，`x1` 和 `x2`，以及一个 `y` 标签，指示该对是否重复：

```python
    train_x1 = x1[train_indicies, :]
    train_x2 = x2[train_indicies, :]
    train_y = y[train_indicies]
```

类似于训练问题对和标签，验证数据也基于索引的 10% 比例分割进行切片：

```python
    val_x1 = x1[val_indicies, :]
    val_x2 = x2[val_indicies, :]
    val_y = y[val_indicies]
    return train_x1, train_x2, train_y, val_x1, val_x2, val_y
```

训练和验证数据是从打乱的索引中选取的，数据基于索引进行分割。

请注意，问题对必须从索引中选取，无论是训练还是测试。

### 文本编码

接下来，创建一个函数将字符串列表转换为向量。首先通过连接英文字符来构建字符集，并创建一个字典，以这些字符为键，整数为值：

```python
def get_encoded_x(train_x1, train_x2, test_x1, test_x2):
    chars = string.ascii_lowercase + '? ()=+-_~"`<>,./\|[]{}!@#$%^&*:;' + "'"
```

前面的示例只是英语语言中的一组字符。也可以包含其他语言字符，以使该方法适用于不同语言。请注意，此字符集可以从数据集中推断出来，以包含非英语字符。

接下来，在字符集和整数之间形成一个字符映射。字符映射以字典形式形成，如以下代码片段所示：

```python
    char_map = dict(zip(list(chars), range(len(chars))))
```

接下来，通过遍历每个问题从数据集中获取最大句子长度。首先，形成每个单独行的长度列表，并从中取最大值：

```python
    max_sent_len = max([len(line) for line in
                        np.concatenate((train_x1, train_x2, test_x1, test_x2))])
    print('max sentence length: {}'.format(max_sent_len))
```

我们需要预设所有问题的最大长度，以便将向量量化到该大小。每当一个问题长度较短（与最大长度相比）时，只需在文本后附加空格：

```python
    def quantize(line):
        line_padding = line + [' '] * (max_sent_len - len(line))
        encode = [char_map[char] if char in char_map.keys() else
                  char_map[' '] for char in line_padding]
        return encode
```

训练和测试问题对通过调用前面的 `quantize` 函数并将其转换为 NumPy 数组进行编码。每个问题都迭代量化，如下所示：

```python
    train_x1_encoded = np.array([quantize(line) for line in train_x1])
    train_x2_encoded = np.array([quantize(line) for line in train_x2])
    test_x1_encoded = np.array([quantize(line) for line in test_x1])
    test_x2_encoded = np.array([quantize(line) for line in test_x2])
    return train_x1_encoded, train_x2_encoded, test_x1_encoded,
           test_x2_encoded, max_sent_len, char_map
```

接下来是量化，其中每个字符在填充空格后使用字符映射进行分割和编码。然后，整数数组被转换为 NumPy 数组。下一个函数结合前面的函数来预处理数据。数据以 `.csv` 形式存在，用于训练和测试。问题 1 和问题 2 来自数据框的不同列，并相应地进行分割。数据是二元的，表示问题是否重复。

首先，使用 pandas 框架加载训练和测试数据集的 `.csv` 文件：

```python
def pre_process():
    train_data = pd.read_csv('train.csv')
    test_data = pd.read_csv('test.csv')
```

然后，将 pandas 数据框传递给开头定义的函数，将原始文本转换为 NumPy 数组，如下所示。问题 pandas 序列在传递给函数之前进行子集化：

```python
    train_x1 = read_x(train_data['question1'])
    train_x2 = read_x(train_data['question2'])
    train_y = read_y(train_data['is_duplicate'])
```

使用此处显示的相同函数将测试问题对转换为 NumPy 数组：

```python
    test_x1 = read_x(test_data['question1'])
    test_x2 = read_x(test_data['question2'])
```

接下来，将训练和测试数据的 NumPy 数组传递进行编码，并返回编码后的问题对、最大句子长度和字符映射：

```python
    train_x1, train_x2, test_x1, test_x2, max_sent_len, char_map = get_encoded_x(train_x1, train_x2, test_x1, test_x2)
    train_x1, train_x2, train_y, val_x1, val_x2, val_y = split_train_val(train_x1, train_x2, train_y)
    return train_x1, train_x2, train_y, val_x1, val_x2, val_y, test_x1, test_x2, max_sent_len, char_map
```

编码可以在训练过程中调用。

### 使用 CNN 建模

接下来，我们将构建一个基于字符的 CNN 模型。我们将从创建嵌入查找开始，维度为字符数量和 50。首先，从字符映射中获取字符集长度：

```python
def character_CNN(tf_char_map, char_map, char_embed_dim=50):
    char_set_len = len(char_map.keys())
```

每个卷积层都使用随机变量初始化权重和偏置。卷积层函数将在模型构建时被调用：

```python
def conv2d(x, W, b, strides=1):
    x = tf.nn.conv2d(x, W, strides=[1, strides, strides, 1], padding="SAME")
    x = tf.nn.bias_add(x, b)
    return tf.nn.relu(x)
```

每个层之后还跟有一个最大池化层，定义如下：

```python
def maxpool2d(x, k=2):
    return tf.nn.max_pool(x, ksize=[1, k, k, 1], strides=[1, k, k, 1], padding="SAME")
```

接下来，为输入创建一个嵌入，并用随机值初始化：

```python
with tf.name_scope('embedding'):
    embdded_chars = tf.nn.embedding_lookup(params=tf.Variable(tf.random_normal([char_set_len, char_embed_dim])), ids=tf_char_map, name='embedding')
    embedded_chars_expanded = tf.expand_dims(embdded_chars, -1)
```



最后，该层被展平。接着，创建了四层卷积层，其滤波器数量和步长逐渐增加。更大的步长用于捕捉文本中更长的时间维度：

```python
prev_layer = embedded_chars_expanded

with tf.name_scope('Character_CNN'):

    for idx, layer in enumerate([[3, 3, 1, 16], [3, 3, 16, 32], [3, 3, 32, 64], [3, 3, 64, 128]]):

        with tf.name_scope('Conv{}'.format(idx)):

            w = tf.Variable(tf.truncated_normal(layer, stddev=1e-1),

                            name='weights')

            b = tf.Variable(tf.truncated_normal([layer[

                1]], stddev=1e-1), name='bias')

            conv = conv2d(prev_layer, w, b)

            pool = maxpool2d(conv, k=2)

            prev_layer = pool

prev_layer = tf.reshape(prev_layer, [-1, prev_layer.shape[1]._value * prev_layer.shape[2].value * prev_layer.shape[3]._value])

return prev_layer
```

接下来，创建一个函数，为每个问题对构建并拼接两个前述的 CNN。然后，通过降低维度创建三个全连接层，以形成最终的激活输出：

```python
def model(x1_pls, x2_pls, char_map, keep_prob):

    out_layer1 = character_CNN(x1_pls, char_map)

    out_layer2 = character_CNN(x2_pls, char_map)

    prev = tf.concat([out_layer1, out_layer2], 1)
```

该模型类似于一个孪生网络，其中两个编码器同时进行训练：

```python
with tf.name_scope('fc'):

    output_units = [1024, 512, 128, 2]

    for idx, unit in enumerate(output_units):

        if idx != 3:

            prev = tf.layers.dense(prev,

                                   units=unit, activation=tf.nn.relu)

            prev = tf.nn.dropout(prev, keep_prob)

        else:

            prev = tf.layers.dense(prev, units=unit, activation=None)

            prev = tf.nn.dropout(prev, keep_prob)

    return prev
```

至此，模型构建完成，包含若干卷积层和最大池化层。

## 训练

接下来，创建一个函数来训练数据。为问题对及其标签创建占位符。将前述函数创建的模型输出通过交叉熵 softmax 作为损失函数。使用 Adam 优化器来优化模型权重，如下所示：

```python
def train(train_x1, train_x2, train_y, val_x1, val_x2, val_y, max_sent_len, char_map, epochs=2, batch_size=1024, num_classes=2):
    with tf.name_scope('Placeholders'):

        x1_pls = tf.placeholder(tf.int32, shape=[None, max_sent_len])
        x2_pls = tf.placeholder(tf.int32, shape=[None, max_sent_len])
        y_pls = tf.placeholder(tf.int64, [None])

        keep_prob = tf.placeholder(tf.float32) # Dropout
```

接下来，创建模型并计算 logit。计算 logit 与标签的 one-hot 编码之间的损失。使用学习率为 0.001 的 Adam 优化器优化损失。计算正确预测和准确率，如下所示：

```python
    predict = model(x1_pls, x2_pls, char_map, keep_prob)

    with tf.name_scope('loss'):

        mean_loss = tf.losses.softmax_cross_entropy(logits=predict,

                                                    onehot_labels=tf.one_hot(y_pls, num_classes))

    with tf.name_scope('optimizer'):

        optimizer = tf.train.AdamOptimizer(learning_rate=0.001)
        train_step = optimizer.minimize(mean_loss)

    with tf.name_scope('accuracy'):

        correct_prediction = tf.equal(tf.argmax(predict, 1), y_pls)
        accuracy = tf.reduce_mean(tf.cast(correct_prediction, tf.float32))

    saver = tf.train.Saver()
```

初始化所有权重的会话。对于每个 epoch，编码后的数据被打乱并输入模型。验证数据也遵循相同的流程：

```python
    with tf.Session() as sess:

        sess.run(tf.global_variables_initializer())

        train_indicies = np.arange(train_x1.shape[0])

        variables = [mean_loss, correct_prediction, train_step]
```

接下来，迭代 epoch，并在每个 epoch 内打乱训练数据，以提供稳健的训练：

```python
        iter_cnt = 0

        for e in range(epochs):

            np.random.shuffle(train_indicies)

            losses = []

            correct = 0
```

接下来，迭代并切分数据批次，如下所示。然后使用这些数据来训练和验证模型：

```python
            for i in range(int(math.ceil(train_x1.shape[0] / batch_size))):
                start_idx = (i * batch_size) % train_x1.shape[0]
                idx = train_indicies[start_idx:start_idx + batch_size]
```

接下来，组装 feed 字典并传递给会话，如下所示：

```python
                feed_dict = {x1_pls: train_x1[idx, :],

                             x2_pls: train_x2[idx, :],

                             y_pls: train_y[idx],

                             keep_prob: 0.95}

                actual_batch_size = train_y[idx].shape[0]

                loss, corr, _ = sess.run(variables, feed_dict=feed_dict)
```

接下来，使用计算出的损失和正确预测数来计算准确率：

```python
                corr = np.array(corr).astype(np.float32)

                losses.append(loss * actual_batch_size)

                correct += np.sum(corr)

                if iter_cnt % 10 == 0:

                    print("Minibatch {0}: with training loss = {1:.3g} and accuracy of {2:.2g}" \

                          .format(iter_cnt, loss, np.sum(corr) / actual_batch_size))

                iter_cnt += 1

            total_correct = correct / train_x1.shape[0]
            total_loss = np.sum(losses) / train_x1.shape[0]
            print("Epoch {2}, Overall loss = {0:.5g} and accuracy of

            {1:.3g}" \

                  .format(total_loss, total_correct, e + 1))
```

每五次迭代，准备验证数据并计算验证准确率，如下所示：

```python
            if (e + 1) % 5 == 0:

                val_losses = []

                val_correct = 0

                for i in range(int(math.ceil(val_x1.shape[0] /

                                             batch_size))):
                    start_idx = (i * batch_size) % val_x1.shape[0]

                    feed_dict = {x1_pls: val_x1[start_idx:start_idx + batch_size, :], x2_pls: val_x2[start_idx:start_idx + batch_size, :],

                                 batch_size], keep_prob: 1}

                    print(y_pls)

                    actual_batch_size = val_y[start_idx:start_idx +

                                             batch_size].shape[0]

                    loss, corr, _ = sess.run(variables,

                                             feed_dict=feed_dict)

                    y_pls: val_y[start_idx:start_idx +

                    corr = np.array(corr).astype(np.float32)
                    val_losses.append(loss * actual_batch_size)
                    val_correct += np.sum(corr)
```

接下来，计算匹配的准确率：

```python
                total_correct = val_correct / val_x1.shape[0]
                total_loss = np.sum(val_losses) / val_x1.shape[0]
                print("Validation Epoch {2}, Overall loss = {0:.5g} and

                accuracy of {1:.3g}" \

                      .format(total_loss, total_correct, e + 1))
                if (e+1) % 10 == 0:

                    save_path = saver.save(sess, './model_{}.ckpt'.format(e))
                    print("Model saved in path:{}".format(save_path))
```

模型被保存，可以用于后续的推理，如下一节所示。

## 推理

接下来，创建一个函数来对测试数据执行推理。模型在上一步中已存储为检查点，此处用于推理。定义了输入数据的占位符，并定义了一个 saver 对象，如下所示：

```python
def inference(test_x1, max_sent_len, batch_size=1024):

    with tf.name_scope('Placeholders'):

        x_pls1 = tf.placeholder(tf.int32, shape=[None, max_sent_len])
        keep_prob = tf.placeholder(tf.float32) # Dropout

    predict = model(x_pls1, keep_prob)

    saver = tf.train.Saver()

    ckpt_path = tf.train.latest_checkpoint('.')
```

接下来，创建一个会话并恢复模型：

```python
    with tf.Session() as sess:

        sess.run(tf.global_variables_initializer())
        saver.restore(sess, ckpt_path)

        print("Model restored.")
```

模型加载到会话后，分批输入数据，并存储预测结果：

```python
    prediction = []

    for i in range(int(math.ceil(test_x1.shape[0] / batch_size))):
        start_idx = (i * batch_size) % test_x1.shape[0]
        prediction

        += sess.run([tf.argmax(predict, 1)],

                    feed_dict={x_pls1:

                               test_x[start_idx:start_idx + batch_size, :], keep_prob:1})[0].tolist()
        print(prediction)
```

接下来，按顺序调用所有函数，以预处理数据、训练模型，并对测试数据执行推理：

```python
train_x1, train_x2, train_y, val_x1, val_x2, val_y, test_x1, test_x2, max_sent_len, char_map = pre_process()

train(train_x1, train_x2, train_y, val_x1, val_x1, val_y, max_sent_len, char_map, 100, 1024)

inference(test_x1, test_x2, max_sent_len)
```

一旦训练开始，你将看到训练过程和结果，如下所示：



验证轮次 25，总损失 = 0.51399，准确率为 1  
验证轮次 26，总损失 = 0.19037，准确率为 0.889  
验证轮次 27，总损失 = 0.15886，准确率为 1  
验证轮次 28，总损失 = 0.15363，准确率为 1  
验证轮次 29，总损失 = 0.098042，准确率为 1  
验证轮次 30，总损失 = 0.10002，准确率为 1  
`Tensor("Placeholders/Placeholder_2:0", shape=(?,), dtype=int64)`

经过 30 个轮次的训练后，模型在验证数据上能够达到 100% 的准确率。我们需要进一步研究如何训练一个模型来检测重复项，这里以 Quora 问题对为例。

### 总结

在本章中，我们学习了如何使用基于字符的 CNN，通过训练一个模型来搜索重复对。字符 CNN 为我们提供了灵活性，可以训练包含未知字符的模型，并且它比词级嵌入更具通用性。类似的网络可以用于搜索、匹配和去重。

在下一章中，我们将学习如何使用 LSTM 训练一个用于**命名实体识别**（**NER**）的模型。

### 使用字符 LSTM 进行命名实体识别

人类在处理重复性任务时，由于肌肉记忆和注意力分散，容易出错。注意力分散通常被称为**大脑疲劳**，在这种状态下，大脑倾向于以自动驾驶模式运行，无需思考行动和反应。因此，迫切需要改进传统的用户界面，从根本上改变我们与机器交互的方式，以确保在回答问题时不会丢失信息或出错。这类用户界面也是一个非常重要的研究领域，因为它们对客户服务、搜索界面和人机交互等多个应用领域都有重要影响。

为了开发这样的界面，一项基本任务是理解和解释用户输入的句子。这样的界面应该能够识别句子中的单词，以及它们对阅读句子的用户所传达的含义。这个过程被称为**命名实体识别**（**NER**），其目标是在文本中找到（并分类）命名实体。NER 属于信息检索的更广泛领域，通常也被称为**实体识别**、**实体分块**和**实体抽取**。

在 NER 中，实体是预定义的类别，例如人名、组织名、地点名、时间等。NER 允许计算机程序将句子 *I will meet you at Burj Khalifa for a cup of coffee at 7:30 PM tomorrow* 解释为 *I will meet you at (Burj Khalifa)[Location] for a cup of (coffee)[Food] at (7:30 PM)[Time] (tomorrow)[Date]*。在这个例子中，算法检测并分类了一个双标记的位置、一个单标记的食物项、一个时间表达式和一个日期。

NER 通常被认为是一个序列标注问题，使用的方法包括**隐马尔可夫模型**（**HMM**）、**决策树**、**最大熵**（**ME**）模型、**支持向量机**（**SVMs**）和**条件随机场**（**CRFs**）。然而，在最近的文献中，深度学习已被广泛用于识别命名实体。由于有大量数据可用于构建算法，深度学习已经证明它可以超越传统方法，同时在泛化其学习能力方面也表现出鲁棒性。

需要注意的是，最先进的英语 NER 系统已经达到了接近人类的性能。例如，最好的系统得分为 93.39% 的 F 值，而人类标注者大约为 97%。

### 使用深度学习进行 NER

深度学习提供了一个很好的机会，可以利用大量数据来提取 NER 的最佳特征。通常，NER 的深度学习方法使用**循环神经网络**（**RNN**），因为该问题被设定为一个序列标注任务。RNN 不仅能够处理可变长度的输入；这种神经网络的变体，称为**长短期记忆**（**LSTM**），具有长期记忆，这对于理解给定句子中单词之间非平凡的依赖关系非常有用。LSTM 的变体，称为**双向 LSTM**，不仅能够理解长期依赖关系，还能从句子的两侧理解句子中单词之间的关系。

在本章中，我们将使用深度学习和 LSTM 构建一个 NER 系统。然而，在我们尝试理解如何构建这样的系统之前，我们将先看看将用于我们深度学习模型的数据（以及我们将处理数据的格式）。

### 数据

最常用于测试和基准测试 NER 的数据是 CoNLL2003 数据集，这是一个与语言无关的 NER 共享任务。该数据集包含训练集、开发集和测试集文件，以及一个大型未标注数据文件。开发集文件用于调整学习方法的参数，而训练数据用于使用调整后的参数训练模型，并在测试集上进行测试。

CoNLL 数据被分为开发集和测试集，以避免在测试数据上调整系统。英语数据来自 1996 年 8 月至 1997 年 8 月的新闻报道，取自路透社语料库。CoNLL 数据集中的一个示例句子及其附带的实体标注如下所示：

```
Only RB B-NP O
France NNP I-NP B-LOC
and CC I-NP O
Britain NNP I-NP B-LOC
backed VBD B-VP O
Fischler NNP B-NP B-PER
's POS B-NP O
proposal NN I-NP O
..OO
```

CoNLL 数据的每一行包含四个字段：单词、单词的**词性**（**POS**）标签、单词的分块标签及其命名实体标签。标签 `O` 用于命名实体之外的单词。

为了处理包含两个标记的实体（例如 New York），使用了一种**标注方案**来区分不同的实体情况。当两个相同 `<entity>` 类型的实体相邻时，第二个实体的第一个单词被标记为 `B-<entity>`，以表示它开始了一个新的实体。CoNLL2003 任务提供的实体类型有 `LOC`、`PER`、`ORG` 和 `MISC`，分别代表地点、人物、组织和其他。

另一个常用于构建 NER 系统的数据集是**格罗宁根意义库**（**GMB**），它包含更多对构建 NER 系统任务有用的标注。然而，在本章中，我们将使用 CoNLL2003 数据进行实验和评估。

几个广泛使用的现成 NER 系统的开源框架是斯坦福的 NLTK 和 Explosion AI 的 spaCy。虽然这两个框架都为各种任务提供了出色的现成性能，但我们感兴趣的是为 NER 系统开发一个灵活的、最先进的深度学习模型。

### 模型

如前所述，我们可以将命名实体识别问题视为一个序列问题。大多数 NLP 系统采用的一种常见深度学习方法是使用 RNN。然而，在我们决定 RNN 模型的架构之前，我们需要考虑如何提供输入以及如何处理模型的输出。

由于我们的输入数据是单词形式，我们需要为每个单词提供一个密集向量表示，![](img/Image00062.jpg)。这种表示也被称为**词嵌入**；通常



目前，可用的预训练词嵌入包括 Word2vec、GloVe 和 fastText。这类预训练词向量为每个词提供了非常好的语义表示，无需为每个任务单独训练。由于存在不少没有预训练词向量的实体，我们可以提取字符级的向量表示，以考虑连字符单词或首字母大写等出现情况。这为模型提供了关于当前上下文中所讨论实体的宝贵信息。

既然我们决定使用 RNN 的变体（如 LSTM）来获取输入在其上下文中的语义表示，我们将为每个词获得一个向量表示，以便对实体进行预测。

#### 词嵌入

正如在词嵌入章节中所讨论的，我们希望构建一个密集向量，能够捕捉词语使用上下文的语义含义。然而，在本任务中，我们将把词嵌入构建为在词级提取的预训练嵌入与在字符级训练的嵌入的拼接。因此，词嵌入，![](img/Image00063.jpg)，由一个预训练的词级向量，![](img/Image00064.jpg)，和一个训练的字符级向量，![](img/Image00065.jpg)，组成。

虽然可以将字符级向量编码为独热编码或使用任何其他手工特征，但此类特征可能不易扩展到其他数据集和语言。一种稳健的编码字符级嵌入的方法是直接从数据中学习。在本章中，我们将利用双向 LSTM 来学习这种嵌入：

因此，单词`w = [c[1] , c[2] ,..., c[k] ]`中的每个字符`c[i]`都有一个关联的向量，![](img/Image00066.jpg)。需要注意的是，我们不对数据进行任何预处理来移除标点或将单词转换为小写，因为这些字符会影响单词在给定位置传达的含义。例如，句子`They had to get an Apple product to complete their tech eco-system`中的单词`Apple`指的是组织（ORG），而句子`They had to get an apple a day to keep the doctor away`中的单词`apple`指的是水果。当考虑单词的大写使用时，可以很容易地识别出单词之间的区别。字符级嵌入向量试图学习结构、单词，以达到它们被使用的最终形式。换句话说，字符级向量学习它所代表的单词的形态。

最后，我们将字符嵌入，![](img/Image00067.jpg)，与词嵌入，![](img/Image00068.jpg)，拼接起来，以获得词表示，![](img/Image00069.jpg)，其中`d = d1 + d2`。现在我们已经准备好了输入，我们将继续逐步讲解构建输入和模型的代码。

### 代码讲解

在本节中，我们将逐步讲解用于构建输入的 TensorFlow 代码。以下部分讨论了我们将逐步讲解的代码的不同部分。

#### 输入

由于我们希望动态提供输入，我们将使用 TensorFlow 的`placeholder`作为输入。由于数据具有确定的形状，即批处理大小和每个批处理可处理的单词数，我们需要首先对数据集中的句子进行填充，使它们具有相同的长度。因此，我们将定义两个占位符，如下所示：

```python
# Define input placeholder for the word indices of shape = (batch size, length of padded sentence)
word_indices = tf.placeholder(tf.int32, shape=[None, None])

# Placeholder for the sequence lengths of shape = (batch size)
sequence_lengths = tf.placeholder(tf.int32, shape=[None])
```

序列长度占位符允许计算图利用输入数据的实际长度，因为我们填充了初始输入以使其都具有相同的`max_length`。

#### 词嵌入

既然我们已经定义了输入占位符，我们将定义一个 TensorFlow 变量来保存数据中词汇表的预训练嵌入。在这种情况下，我们将采用的方法是一个索引数组，可以根据单词索引`i`获取对应的嵌入`pre_trained_embedding[i]`。由于我们希望从嵌入矩阵中查找，我们将把预训练的嵌入数组加载到 TensorFlow 变量中。TensorFlow 代码定义如下：

```python
# Define a lookup table using the pre-trained embedding matrix
lookup_word_mat = tf.Variable(embedding_matrix, dtype=tf.float, trainable=False)

# Define an embedding lookup using TensorFlow's in-built function
pre_trained_embedding = tf.nn.embedding_lookup(lookup_word_mat, word_indices)
```

在前面的代码块中，我们将 TensorFlow 变量定义为`trainable = False`，因为我们不希望算法进一步训练我们的嵌入。此块定义了词级的向量表示。

我们将使用类似的方法构建字符级向量表示，使用两个占位符，如下所示：

```python
# Define input placeholder for character indices of shape = (batch size, maximum length of sentence, maximum length of a word)
char_indices = tf.placeholder(tf.int32, shape=[None, None, None])

# Placeholder for the word lengths of shape = (batch size, maximum length of a sentence)
word_lengths = tf.placeholder(tf.int32, shape=[None, None])
```

如您所见，我们选择根据每次迭代期间正在处理的批处理中的可用数据动态设置句子和单词长度。在定义了如何使用字符构建词嵌入之后，我们现在将看看如何训练嵌入。

与之前的情况不同，我们在字符级没有预训练的嵌入可以在嵌入矩阵中查找。因此，我们将使用随机向量初始化字符嵌入，如下所示：

```python
# Define a variable lookup with default initialiser
lookup_char_mat = tf.get_variable(name="character_embeddings", dtype=tf.float32, shape=[num_characters, dim_character])

# Define a character embedding lookup using TensorFlow's in-built function
character_embedding = tf.nn.embedding_lookup(lookup_char_mat, char_indices)
```

如前图所示，我们将定义一个双向 LSTM，它接受每个批处理中可用数据中的字符作为输入：

```python
# Define the LSTM to accept characters for forward RNN
bi_dir_cell_fw = tf.contrib.rnn.LSTMCell(char_hidden_dim, state_is_tuple=True)

# Define the LSTM to accept characters for backward RNN
bi_dir_cell_bw = tf.contrib.rnn.LSTMCell(char_hidden_dim, state_is_tuple=True)

# Define the bidirectional LSTM which takes both the forward and backward RNNs, the inputs and the sequence lengths
_, ((_, out_fw), (_, out_bw)) = tf.nn.bidirectional_dynamic_rnn(bi_dir_cell_fw, bi_dir_cell_bw, character_embedding, sequence_length=word_lengths, dtype=tf.float32)
```

由于我们只需要输出向量，因此不会存储`bidirectional_dynamic_rnn`函数提供的其余返回语句。为了获得输出，我们将拼接产生的前向和后向输出，结果输出维度是原始字符隐藏维度大小的两倍。因此，我们将通过重塑拼接的输出来获得字符和单词的表示：

```python
# Concatenate the two output vectors of the forward and backward RNNs resulting in a vector of shape = (batch size x sentence, 2 x char_hidden_dim)
output_fw_bw = tf.concat([out_fw, out_bw], axis = -1)

# Obtain character embedding by reshaping the output vector in the previous step resulting in a vector of shape = (batch size, sentence length, 2 x char_hidden_dim)
char_vector = tf.reshape(output_fw_bw, shape=[-1,
```




tf.shape(character_embedding)[1], 2*char_hidden_dim])

# 最终的词向量是通过拼接预训练词向量和从双向 LSTM 中获得的字符向量得到的
word_embedding = tf.concat([pre_trained_embedding, char_vector], axis = -1)

### 不同预训练词向量的效果

有许多预训练词向量可供我们利用。实际上，这些是由不同研究团队制作的单词及其对应的 *n* 维词向量。著名的预训练词向量有 GloVe、Word2vec 和 fastText。在我们的工作中，我们使用预训练的 Word2vec 词向量，尽管上述任何一种词向量都应该有助于构建我们在本章中讨论的 NER 系统。这些预训练词向量模型的读取和处理方式会有所不同：

![](img/Image00070.jpg) TensorBoard 图

上图中的 TensorBoard 图展示了单词和字符嵌入如何作为双向 LSTM 的输入。

### 神经网络架构

既然我们已经通过字符-词嵌入拼接构建了词向量，我们将在词嵌入序列上运行一个双向 LSTM，以获得嵌入的语义表示，使用双向 LSTM 的拼接隐藏状态（前向和后向）。这在下图中展示：

![](img/Image00071.jpg)

使用 TensorFlow 实现这一点很直接，与我们之前实现字符级嵌入学习 LSTM 的方式非常相似。然而，与之前的情况不同，我们关注的是每个时间步的隐藏状态：

```python
bi_dir_cell_fw = tf.contrib.rnn.LSTMCell(hidden_state_size)

bi_dir_cell_cell_bw = tf.contrib.rnn.LSTMCell(hidden_state_size)

(out_fw, out_bw), _ =
tf.nn.bidirectional_dynamic_rnn(bi_dir_cell_fw, bi_dir_cell_bw, word_embedding, sequence_length=sequence_lengths, dtype=tf.float32)

semantic_representation = tf.concat([out_fw, out_bw], axis=-1)
```

因此，一个语义表示 *h* 捕获了每个可用单词 *w* 的含义，使用预训练词向量、字符以及这些单词在模型中可用的上下文。有了这样的向量，我们可以使用一个全连接神经网络来获得一个向量，其中向量中的每个元素对应于我们希望预测为实体的标签：

![](img/Image00072.jpg) 语义图表示

上图展示了双向 LSTM 的输出如何被输入到：

![](img/Image00073.jpg) 双向 LSTM

### 解码预测

假设我们希望将其分类为五类；我们将计算一个五维向量，

![](img/Image00074.jpg) 。这个五维向量可以被解释为表示每个类别的概率。这意味着 *s* 的第 *i* 个分量提供了给定单词 *w* 时，第 *i* 类的概率或分数。这个稠密向量可以在 TensorFlow 中计算如下：

```python
# 使用默认初始化器初始化权重矩阵
W = tf.get_variable("W", shape=[2 * hidden_state_size,
ntags], dtype=tf.float32)

# 使用零初始化器初始化偏置向量
b = tf.get_variable("b", shape=[ntags],
dtype=tf.float32, initializer=tf.zeros_initializer())

# 获取时间步数
num_time_steps = tf.shape(semantic_representation)[1]

# 使用展平（使用 reshape）的向量计算预测分数
prediction = tf.matmul(semantic_representatio_flatten, W) + b
```

鉴于我们可以计算一个稠密向量来提供给定单词属于第 *i* 类的分数，有两种方法可以用来进行预测。第一种方法是使用 softmax 激活将分数归一化为一个向量的明显方法，

![](img/Image00075.jpg) 。这种方法使用非线性激活，其中向量的元素计算如下：

![](img/Image00076.jpg)

第二种方法是标记单词的更聪明方式，通过使用通过可能类似于第一步的方法获得的相邻标签。例如，如果我们考虑单词 *New Delhi*，NER 系统可能基于它将附近的单词 *Delhi* 分类为地点的事实，将 *New* 分类为地点的开始。这种方法，也称为线性链**条件随机场**（**CRF**），定义了一个全局分数，该分数考虑了以给定标签开始或结束的代价。

### 训练步骤

在前面的章节中，我们讨论了输入、网络架构以及我们计划如何解码隐藏状态以预测输出向量。现在，我们将定义用于训练我们开发模型的目标函数。

在我们的情况下，交叉熵损失作为我们处理情况的损失效果很好。我们将使用第二种方法来解码输出状态，使用 CRF。然而，我们将依赖 TensorFlow 提供一个易于使用的函数来实现这样一个复杂的概念，如下所示：

```python
# 将标签定义为形状 = (批大小, 句子数) 的占位符
labels = tf.placeholder(tf.int32, shape=[None, None], name="labels")

log_likelihood, transition_params =
tf.contrib.crf.crf_log_likelihood( scores, labels, sequence_lengths)
```

CRF 的实现变得相当简单，TensorFlow 拯救了我们。我们最终可以使用我们刚刚计算的对数似然值来计算损失，如下所示：

```python
# 取对数似然值的负值以获得距离度量
loss = tf.reduce_mean(-log_likelihood)
```

实现 softmax 方法来计算损失值是获得分数的经典方法。然而，我们需要注意填充：

```python
loss_values =
tf.nn.sparse_softmax_cross_entropy_with_logits(logits=scores, labels=labels)

loss = tf.reduce_mean(loss_values)
```

训练最终完成，使用我们刚刚定义的任一损失函数。在我们的情况下，我们选择使用 `AdamOptimizer`（尽管也可以使用其他优化器）来最小化我们的损失值：

```python
opt = tf.train.AdamOptimizer(learning_rate)
training_op = opt.minimize(loss)
```

使用 CRF 方法，可以获得约 88 的 F1 分数，准确率约为 92%。当前方法的一个依赖项是预训练词向量。因此，我们将训练另一个网络，其中所有词向量都从头开始训练。这两种方法的训练损失在下面的截图中显示：

训练损失图

在这次训练中，我们运行了模型 100 个 epoch 并监控了训练损失。我们将监控验证集，如果验证准确率在固定数量的 epoch 内没有提高，则停止训练。当我们使用预训练词向量时，损失明显更低，并且训练在 35 个 epoch 时停止，因为性能没有提高。不使用预训练词向量进行训练最终准确率约为 69%。

前面显示的训练步骤使用了 300 维的词向量大小。然而，更大的词向量需要更大的存储需求，进而，在我们想要执行推理时需要更大的加载时间。因此，我们将使用 100 维的词向量重复前面的实验：

![](img/Image00077.jpg) 训练损失图




通过降低词嵌入维度，词语的表示变得更具挑战性，导致数据损失，尽管这减少了我们训练模型所需的模型（以及初始预训练词嵌入文件）规模。使用预训练词嵌入向量进行训练，能显著降低训练损失，最终测试准确率约为 74%，与 300 维的预训练词嵌入相比，降低了 14%。同样，不使用预训练词嵌入向量进行训练，准确率约为 64%，与使用 300 维词向量的训练相比，降低了 5%：

![](img/Image00078.jpg) 训练损失图

当我们比较 300 维训练和 100 维训练的性能时，可以更清楚地看到两种方法对模型性能的影响。使用 300 维的词嵌入大小时，模型显然能够提取比 100 维词嵌入大小多得多的信息。同样明显的是，使用预训练词嵌入能显著减少训练时间，并带来更好的模型性能：

![](img/Image00079.jpg) 训练损失图

当我们比较不同维度下表现最佳的模型性能时，显然使用 300 维词嵌入大小训练的模型表现要好得多。在第 34 个训练周期，使用 300 维训练的模型不仅损失值更低，而且训练速度也快得多，如前面展示训练日志的图所示。

我们可以进行的另一项评估是使用经典的 softmax 激活函数，而不是使用 CRF 进行最终评分。为了客观评估使用 CRF 的优势，我们将使用一个 300 维的预训练模型，这是之前运行中表现最佳的模型：

![](img/Image00080.jpg) 训练损失图

上图展示了两种方法的训练对比。基于 softmax 的方法达到了约 74%的准确率，仅训练了 20 个周期。然而，从训练完成后获得的准确率分数来看，基于 softmax 的方法在性能上不如基于 CRF 的模型强大。图表中反映的较低损失值是由于使用 CRF 和 softmax 时损失度量标准不同造成的。

### 改进空间

虽然本章讨论的框架在我们手头的数据上表现非常好，但如果数据集较小或数据不平衡，情况可能并非如此。

### 总结

在本章中，我们实现了一个基于字符级 LSTM 的神经网络，用于开发命名实体检测算法。我们展示了使用 TensorFlow 可以轻松实现复杂方法，并探讨了提高模型性能的方法。

在下一章中，我们将讨论如何开发用于文本生成的深度神经网络。

# 使用 GRU 进行文本生成与摘要

在本章中，我们将描述使用深度学习技术生成和摘要文本的方法。文本生成是基于上下文和范围，使用输入源文本自动生成文本的过程。涉及文本生成的一些应用包括自动生成天气报告、医疗报告生成，以及将给定的输入文本表示翻译成多种语言。文本摘要是一种相关技术，即从源文本生成摘要。一些示例任务包括生成新闻、产品评论和商业报告摘要。

本章的主要重点是为读者提供使用**循环神经网络**（**RNNs**）进行文本生成和摘要的方法。本章将涵盖以下主题：

![](img/Image00001.gif)

使用 RNNs 生成文本

![](img/Image00001.gif)

使用 RNNs 摘要文本

![](img/Image00001.gif)

文本生成与摘要的最新方法概述

### 使用 RNNs 生成文本

我们在前面的章节中使用了**长短期记忆**（**LSTMs**）和**门控循环单元**（**GRUs**）进行文本分类。除了用于预测任务外，RNNs 也可以用于创建生成模型。RNNs 可以从输入文本中学习长期依赖关系，因此可以生成全新的序列。这种生成模型可以是基于字符的，也可以是基于词的。在下一节中，我们将看一个简单的基于词的文本生成模型。

### 使用 GRU 生成 Linux 内核代码

我们现在来看一个简单而有趣的例子，使用 RNN 生成 Linux 内核代码。此示例的完整 Jupyter Notebook 可在本书代码仓库的`Chapter08`目录下找到。对于训练数据，我们将首先从 Linux 源代码中提取内核代码。您可以从内核归档网站`https://www.kernel.org/`下载最新（或早期）版本的 Linux 内核。

我们将解压 tar 文件，并仅使用源代码中`kernel/`目录下的核心内核。从内核树的根目录执行以下命令，从所有`*.c`文件中提取代码：

```
cd kernel
find . -name "*.c" -exec cat >> /tmp/kernel.txt {} \;
```

这将连接核心内核目录中的所有`*.c`文件，并将其写入`/tmp`下的`kernel.txt`文件。您可以使用`/tmp`目录以外的任何目录。首先，我们将从原始内核代码文件准备训练数据：

```python
with codecs.open('/tmp/kernel.txt', 'r', encoding='utf-8', errors='ignore') as kernel_file:
    raw_text = kernel_file.read()

kernel_words = re.split('(\-\>)|([\ \>+\=\<\/\&\|\(\)\:\*])', raw_text)
kernel_words = [w for w in kernel_words if w is not None]
kernel_words = kernel_words[0:300000]
kernel_words = set(kernel_words)

kword_to_int = dict((word, i) for i, word in enumerate(kernel_words))
int_to_kword = dict((i, word) for i, word in enumerate(kernel_words))
vocab_size = len(kword_to_int)

kword_to_int['<UNK>'] = vocab_size
int_to_kword[vocab_size] = '<UNK>'
vocab_size += 1

X_train = [kword_to_int[word] for word in kernel_words]
y_train = X_train[1:]
y_train.append(kword_to_int['<UNK>'])

X_train = np.asarray(X_train)
y_train = np.asarray(y_train)

X_train = np.expand_dims(X_train, axis=1)
y_train = np.expand_dims(y_train, axis=1)

print(X_train.shape, y_train.shape)
```

在代码中，正则表达式`re.split('(\-\>)|([\ \>+\=\<\/\&\|\(\)\:\*])', raw_text)`将包含一些 C 语言运算符（如指针、算术和逻辑运算符）的句子进行分割。虽然在使用字符级文本生成器时这不是必需的，但我们在这里使用它，因为我们在词级别生成文本。我们还将创建一个字典，将词语映射到整数 ID（反之亦然），分别存储在`kword_to_int`和`int_to_kword`变量中。numpy 变量`X_train`和`y_train`分别保存训练数据和标签。在`X_train`中，我们有一个从`kword_to_int`获取的词语 ID 列表，而`y_train`包含`X_train`中每个词语对应的下一个词。这些 numpy 数组使用`numpy.expand_dims`函数被重塑为单维的词语 ID 向量。

与前面的章节一样，我们将使用 TensorFlow estimator API 进行模型训练和验证：

1.  我们将查看模型函数的代码：

```python
def rnn_model_fn(features, labels, mode):
    embedding = tf.Variable(tf.truncated_normal([v_size, EMBED_DIMENSION],
                                                stddev=1.0/np.sqrt(EMBED_DIMENSION)),
                            name="word_embeddings")
    word_emb = tf.nn.embedding_lookup(embedding, features['word'])
    rnn_cell = tf.nn.rnn_cell.GRUCell(HIDDEN_SIZE)
    outputs, _ = tf.nn.dynamic_rnn(rnn_cell, word_emb,
                                   dtype=tf.float32)
```




outputs = `tf.reshape(outputs, [-1, HIDDEN_SIZE])` `flayer_op = tf.layers.dense(outputs, v_size, name="linear")` return `estimator_spec_for_generation(flayer_op, labels, mode)`

我们使用一个简单的网络，包含一个输入嵌入层，后接一个`GRUCell`和一个全连接层。

请注意，`EMBED_DIMENSION`和`HIDDEN_SIZE`分别定义为 50 和 256。你可以尝试使用不同的值来实验生成的输出。

2\. 全连接层的输出随后被送入在估算器规范函数中定义的优化器，我们接下来将探讨这个函数：

```
def estimator_spec_for_generation(flayer_op, lbls, md):
    preds_cls = tf.argmax(flayer_op, 1)

    if md == tf.estimator.ModeKeys.PREDICT:
        prev_op = tf.reshape(flayer_op, [-1, 1, v_size])[:, -1, :]
        preds_op = tf.nn.softmax(prev_op)
        return tf.estimator.EstimatorSpec(
            mode=md,
            predictions={
                'preds_probs': preds_op
            })

    trng_loss = tf.losses.sparse_softmax_cross_entropy(labels=lbls, logits=flayer_op)

    if md == tf.estimator.ModeKeys.TRAIN:
        optimizer = tf.train.AdamOptimizer(learning_rate=0.01)
        trng_op = optimizer.minimize(trng_loss,
                                     global_step=tf.train.get_global_step())
        return tf.estimator.EstimatorSpec(md,
                                          loss=trng_loss, train_op=trng_op)

    ev_met_ops = {'accy':
                  tf.metrics.accuracy(labels=lbls, predictions=preds_cls)}
    return tf.estimator.EstimatorSpec(md,
                                      loss=trng_loss, train_op=trng_op)
```

在训练过程中，我们使用`AdamOptimizer`来最小化`sparse_softmax_cross_entropy`损失，其中标签指定了序列中的下一个词。在预测阶段，我们取 softmax 输出作为下一个词的概率。这个 softmax 输出代表了在词汇表中所有词的列表中，下一个词的概率分布，其长度为`v_size`。

3\. 我们将创建用于训练的估算器，并设置训练配置：

```
run_config = tf.contrib.learn.RunConfig()
run_config = run_config.replace(model_dir='/tmp/models/', save_summary_steps=10, log_step_count_steps=10)
generator = tf.estimator.Estimator(model_fn=rnn_model_fn, config=run_config)
```

我们配置了日志记录步骤摘要，使其每 10 个训练步骤记录一次计数。然后，我们使用模型函数和配置创建了估算器。

4\. 我们现在将训练模型：

```
train_input_fn = tf.estimator.inputs.numpy_input_fn(
    x={'word': X_train},
    y=y_train,
    batch_size=1024,
    num_epochs=None,
    shuffle=True)
generator.train(input_fn=train_input_fn, steps=300)
```

5\. 我们创建一个训练输入函数`train_input_fn`，使用输入训练数据`X_train`和`y_train`。我们将批处理大小设置为 1024，并以 300 步的步数训练模型。执行后，我们将在输出中看到以下损失：

```
INFO:tensorflow:global_step/sec: 0.598131
INFO:tensorflow:Saving checkpoints for 300 into /tmp/models/model.ckpt.
INFO:tensorflow:Loss for final step: 0.0061470587.
```

6\. 最后，我们将使用训练好的模型逐词生成文本。为此，我们将使用`generator`在给定一个初始词的情况下预测下一个词。然后，预测的词将被用作预测后续词的下一个输入，依此类推。我们将所有这些预测的词连接起来作为最终生成的文本：

```
maxlen = 40
next_x = X_train[0:60]
text = "".join([int_to_kword[word] for word in next_x.flatten()])
for i in range(maxlen):
    test_input_fn = tf.estimator.inputs.numpy_input_fn(
        x={'word': next_x},
        num_epochs=1,
        shuffle=False)
    predictions = generator.predict(input_fn=test_input_fn)
    predictions = list(predictions)
    word = int_to_kword[np.argmax(predictions[-1]['preds_probs'])]
    text = text + word
    next_x = np.concatenate((next_x, [[kword_to_int[word]]]))
    next_x = next_x[1:]
```

我们应该选择一个随机的词序列作为初始文本。这里，我们选择了前 60 个词。你可以从原始内核代码中选择任何其他连续的词列表。我们将其存储在`next_x`变量中，以跟踪序列中的下一个词。在数据准备期间创建的`int_to_kword`字典用于将预测的 ID 转换为单词，并附加到`text`输出变量中。请注意，我们循环`maxlen`次迭代，在代码中设置为 40。这个值可以增加或减少，以实验生成文本中单词数量的增减。

我们现在可以查看生成的最终输出：

```
static int blk_trace_remove_queue Initialize POSIX timer handling for a thread group.

PAGE_SHIFT;

if !rb_threads[cpu]s, const struct pci_dev ;

check_mm the filter_hash does not exist or is empty,

return NULL;

memsetkexec_image; struct kimage ;

}

power_attr_rostruct hist_field module_add_modinfo_attrs Fake ip data; struct page

{ return arg ? GFP_ATOMIC PM_SUSPEND_ON goto fail_free_buffers;

ret sec; }

static struct ftrace_ops trace_ops __initdata into them directly. !is_sampling_eventholders_dir, mod MIN_NICE can be offsets in the

trace data.

to the buffer after this will fail and return NULL.

ring_buffer_record_enable_cpu {

area[pos] ;

#ifdef CONFIG_SUSPEND

ifhist_field_u16;

break;

case 1 representing a file path of format and ;

#endif ;

goto out; }

ftrace_graph_return Pipe buffer operations for a buffer. val; arch_spin_unlock If we fail, we do not register this tracer. return ret;

}
```

虽然前面的输出与内核代码非常相似，但它并没有太多意义。请注意，输出可能在每次运行时有所不同，在本书代码仓库中的 Notebook 中也可能不同。

模型似乎确实学习了一些经典的 Linux 内核惯用法，例如代码中`goto`的使用。通过使用字符级模型、更深的网络、双向 LSTM 等，可能可以生成更真实的内核代码。读者可以尝试这些方法以获得更好的结果。

我们现在将在 TensorBoard 中查看损失函数和模型图。我们先看模型图：

![TensorBoard 中的损失函数和模型图](img/Image00081.jpg)

该图显示了词嵌入的输入，后接 RNN 单元和全连接层。稀疏 softmax 层给出了输入词汇表中单词的最终输出概率。`AdamOptimizer`用于最小化损失函数，它以梯度作为输入。我们现在将查看损失函数在训练步骤中的变化：

![训练中变化的损失函数](img/Image00082.jpg)

如你所见，损失从大约 11 开始，下降到接近 0.1。

虽然这个例子本身并不实用，但其目标是向读者展示此类生成模型可用于学习输入文本的底层结构和本质。因此，创建这样的序列模型可以帮助我们理解给定领域文本的结构。我们在示例中使用的领域是操作系统代码。读者可以进一步探索其他文本和更深的模型。

### 文本摘要

文本摘要是将输入文档转换为简短摘要的过程，以帮助我们在短时间内理解文档的主要内容。从根本上说，有两种类型的摘要。一种是抽取式摘要，另一种是生成式摘要。我们将简要介绍这些摘要类型的描述。

### 抽取式摘要

在这种类型的摘要中，提取文档中的重要短语或关键词，并将它们连接起来以获得简短的摘要。

主要优点是简单且稳健，因为提取的文本直接来自文档。这种方法的缺点是我们可能无法获得新的转述，而这能为摘要带来清晰度。在下一节中，我们将简要介绍使用`gensim`进行抽取式摘要。

**使用 gensim 进行摘要**




Gensim 拥有一个基于 **TextRank** 算法改进版本的摘要生成器，该算法由 Rada Mihalcea 等人提出。这是一种基于图的算法，它将文档中的关键词作为顶点。关键词之间边的权重根据它们在文本中的共现情况来确定。一种类似于 **PageRank** 的算法被用来确定关键词的重要性。最后，通过排序包含高排名关键词的重要句子来提取摘要。从这个描述中可以清楚地看出，TextRank 是抽取式摘要生成器的一个例子。我们将使用 gensim 摘要生成器来看一个简单的例子。作为测试数据，我们将使用 nltk 产品评论语料库：

```python
from nltk.corpus import product_reviews_1
from gensim.summarization import summarizer
```

我们还导入了 gensim 摘要生成器。我们将用它来生成产品评论摘要：

```python
product_review_raw = product_reviews_1.raw('Apex_AD2600_Progressive_scan_DVD player.txt')
product_summary = summarizer.summarize(product_review_raw, word_count=100)
print("Raw Text Length: ", len(product_review_raw.split()))
print("Summary Length: ", len(product_summary.split()))
print("Summary: ", product_summary)
```

我们选择了 nltk 语料库中的一个产品（DVD 播放器）。我们将通过传递给 `summarize` 函数的 `word_count` 参数，将摘要限制在 100 个单词。我们将打印原始文本和摘要文本的单词长度，以查看两者之间的差异：

```
Raw Text Length: 13014
Summary Length: 88
Summary: player[+2]##i bought this apex 2600 dvd player for myself at christmas because it got good reviews as a good value for the money on a variety of different sites . remote[-2]##we 've purchased 3 universal remotes so far-all claiming to work " apex " dvd players and none worked . ##after having bought and been disappointed in another brand of dvd player , i purchased the apex ad2600 from amazon and first of all i should say it was delivered much more quickly than i had expected .
```

输出显示摘要文本大约有 88 个单词，而原始产品评论有 13014 个单词。我们还可以查看摘要生成器提取的关键词：

```python
from gensim.summarization import keywords
keywords(product_review_raw).split("\n")[0:20]
```

`keywords` 模块将提取文档中的主要关键词。我们将打印评论文本中前 20 个关键词：

```
['players',
'dvd player',
'dvds',
'play',
'playing',
'plays',
'apex',
'picture',
'pictures',
'pictured',
'remotes',
'work',
'works',
'working',
'worked',
'customer',
'customers',
'disks types played',
'problems',
'problem']
```

输出还显示一些关键词是同一个词的不同时态。接下来，我们将使用深度学习来探讨生成式摘要。

### 生成式摘要

这种类型的摘要可以生成包含原始文本中没有的单词或短语的输出摘要，同时保留输入文档的原始意图。这可以产生新颖的短语，从而生成自然的摘要。我们将首先概述使用深度学习方法的生成式文本摘要。在文本摘要中，由于输入和输出都是文本序列，实践中常用的深度学习模型是序列到序列模型。接下来我们将简要描述这种文本摘要方法。

#### 编码器-解码器架构

顾名思义，编码器-解码器架构由编码器和解码器组件组成。下图说明了这一点。**编码器**的功能是接收输入文本序列并将其转换为密集向量表示，也称为**思维向量**或**上下文向量**。思维向量本质上是一种内部表示，它捕获整个输入文本的上下文和含义。**解码器**接收原始完整文本的密集向量表示，并逐词生成输出摘要：

![](img/Image00083.jpg)

**编码器**

最常见的编码器类型使用双向 RNN，可以是 LSTM 或 GRU 单元。在这种情况下，编码器的输入是单词或词嵌入的分布式表示。

**解码器**

解码器是另一个双向 LSTM 或 GRU 网络。它接收编码器发出的输入文本的向量表示以及先前生成的摘要词，并生成下一个摘要词。

#### 使用 GRU 进行新闻摘要

在这个例子中，我们将研究使用 LSTM 对新闻文章进行摘要。本例的数据来自 CNN。本例的完整 Python Notebook 可以在本书代码仓库的 `Chapter08/02_example.ipynb` 中找到。除了前面描述的基本架构外，我们将使用一个额外的注意力层。从文本摘要研究工作中已经确定，具有注意力机制的模型比没有注意力机制的模型表现更好。

**数据准备**

首先，我们将原始新闻文件和摘要加载到 pandas `DataFrame` 中：

```python
titledata = []
artdata = []
with gzip.open('data/news.txt.gz') as artfile:
    for li in artfile:
        artdata.append(li)
with gzip.open('data/summary.txt.gz') as titlefile:
    for li in titlefile:
        titledata.append(li)
news = pd.DataFrame({'Text': artdata, 'Summary': titledata})
news = news.sample(frac=0.1)
news['Text_len'] = news.Text.apply(lambda x: len(x.split()))
news['Summary_len'] = news.Summary.apply(lambda x: len(x.split()))
```

我们将查看一些 `Text` 和 `Summary` 的样本：

```python
print(news['Text'].head(2).values)
print(news['Summary'].head(2).values)
```

输出：

```
[b'chinese president hu jintao said here monday that china will work with romania to promote bilateral trade and economic cooperation .\n' b'federal reserve policymakers opened a two-day meeting here tuesday to debate us monetary moves , a fed source reported .\n']
[b'chinese president meets romanian pm\n' b'federal reserve policymakers open two-day meeting\n']
```

对于词嵌入，我们将使用 `glove.6B` 向量语料库。我们将把它加载到一个嵌入矩阵中：

```python
def build_word_vector_matrix(vector_file):
    embedding_index = {}
    with codecs.open(vector_file, 'r', 'utf-8') as f:
        for i, line in enumerate(f):
            sr = line.split()
            if(len(sr) < 26):
                continue
            word = sr[0]
            embedding = np.asarray(sr[1:], dtype='float32')
            embedding_index[word] = embedding
    return embedding_index

embeddings_index = build_word_vector_matrix('/Users/i346047/prs/temp/glove.6B.50d.txt')
```

`embeddings_index` 包含单词到相应词向量的映射。接下来，我们将为新闻文本和摘要中的所有单词创建从单词到整数索引（反之亦然）的映射：

```python
word2int = {}
count_threshold = 20
value = 0
for word, count in word_counts_dict.items():
    if count >= count_threshold or word in embeddings_index:
        word2int[word] = value
        value += 1
special_codes = [TOKEN_UNK, TOKEN_PAD, TOKEN_EOS, TOKEN_GO]
for code in special_codes:
    word2int[code] = len(word2int)

int2word = {}
for word, value in word2int.items():
    int2word[value] = word
```

请注意，我们还包括了用于不在词汇表中的单词（`UNK`）、填充标记（`PAD`）、句子结束符（`EOS`）和起始标记（`GO`）的特殊代码。这些由代码中相应的常量定义。填充标记将用于将新闻文本和摘要中的句子填充到固定长度。在训练和推理过程中，句子的起始和结束标记将分别作为前缀和后缀添加到输入的新闻文本中。接下来，我们将新闻文本和摘要转换为整数 ID：

```python
def convert_sentence_to_ids(text, eos=False):
    wordints = []
    word_count = 0
    for sentence in text:
        sentence2ints = []
        for word in sentence.split():
            word_count += 1
            if word in word2int:
                sentence2ints.append(word2int[word])
            else:
```



sentence2ints.append(word2int[TOKEN_UNK]) if eos:

sentence2ints.append(word2int[TOKEN_EOS]) wordints.append(sentence2ints)

return wordints, word_count

请注意，对于词汇表中没有的单词，我们已分配了 UNK 词元 ID。同样，我们将在句子末尾添加 EOS 词元。接下来，我们将丢弃所有不在指定最小和最大句子长度范围内的输入文本和摘要。我们还将移除未知词元数量超过限制的句子：

```python
news_summaries_filtered = []

news_texts_filtered = []

max_text_length = int(news.Text_len.mean() +

news.Text_len.std()) max_summary_length =

int(int(news.Summary_len.mean() + news.Summary_len.std()))

min_length = 4

unknown_token_text_limit = 10

unknown_token_summary_limit = 4

for count,text in enumerate(id_texts):

unknown_token_text = unknown_tokens(id_texts[count])

unknown_token_summary = unknown_tokens(id_summaries[count]) text_len = len(id_texts[count])

summary_len = len(id_summaries[count])

if((unknown_token_text>unknown_token_text_limit) or

(unknown_token_summary>unknown_token_summary_limit)):

continue

if(text_len<min_length or summary_len<min_length or

text_len>max_text_length or summary_len>max_summary_length): continue

news_summaries_filtered.append(id_summaries[count])

news_texts_filtered.append(id_texts[count])
```

我们使用了输入文本和摘要平均长度的一个标准差范围内的最小和最大长度。读者可以通过更改变量 `max_summary_length`、`max_text_length`、`unknown_token_text_limit`、`unknown_token_summary_limit` 和 `min_length`，尝试使用不同的限制和未知词元数量。

现在，我们将探讨模型创建。

### 编码器网络

对于编码器组件，我们使用带有 GRU 单元的双向 RNN。我们也可以使用 LSTM 单元来替代 GRU 单元。读者可以尝试使用 LSTM，以观察模型性能的差异：

```python
def get_cell(csize,dprob):

rnc = GRUCell(csize)

rnc = DropoutWrapper(rnc, input_keep_prob = dprob)

return rnc

def encoding_layer(csize, len_s, nl, rinp, dprob):

for l in range(nl):

with tf.variable_scope('encoding_l_{}'.format(l)):

rnn_frnt = get_cell(csize,dprob)

rnn_bkwd = get_cell(csize,dprob)

eop, est = tf.nn.bidirectional_dynamic_rnn(rnn_frnt, rnn_bkwd,

rinp, len_s, dtype=tf.float32)

eop = tf.concat(eop,2)

return eop, est
```

请注意，我们已连接了编码器的输出，因为这是双向的。

### 解码器网络

与编码器类似，对于解码器网络，我们将使用带有 GRU 单元的 RNN。我们还将有 `nlyrs` 层 GRU 层，使用 `tf.contrib.rnn.DropoutWrapper` 包装类创建，并应用了 dropout。我们将利用 `BahdanauAttention` 机制，在编码器的输出上加入注意力：

```python
def decoding_layer(dec_emb_op, embs, enc_op, enc_st, v_size, txt_len, summ_len,mx_summ_len, rnsize, word2int, dprob,

batch_size, nlyrs):

for l in range(nlyrs):

with tf.variable_scope('dec_rnn_layer_{}'.format(l)): gru = tf.contrib.rnn.GRUCell(rnn_len)

cell_dec = tf.contrib.rnn.DropoutWrapper(gru,input_keep_prob =

dprob)

out_l = Dense(v_size, kernel_initializer =

tf.truncated_normal_initializer(mean = 0.0, stddev=0.1))

attention = BahdanauAttention(rnsize, enc_op,txt_len,

normalize=False, name='BahdanauAttention') cell_dec = AttentionWrapper(cell_dec,attention,rnn_len)

attn_zstate = cell_dec.zero_state(batch_size , tf.float32 ) attn_zstate = attn_zstate.clone(cell_state = enc_st[0])

with tf.variable_scope("decoding_layer"): tr_dec_op = trng_dec_layer(dec_emb_op, summ_len,

cell_dec,

attn_zstate, out_l,

v_size,

mx_summ_len) with tf.variable_scope("decoding_layer", reuse=True): inf_dec_op = infr_dec_layer(embs, word2int[TOKEN_GO], word2int[TOKEN_EOS], cell_dec,

attn_zstate,

out_l,

mx_summ_len,

batch_size)

return tr_dec_op, inf_dec_op
```

对于注意力和序列到序列的生成，我们将使用 TensorFlow 中 `seq2seq` 库的类。现在，我们可以看看训练期间如何执行解码：

```python
def trng_dec_layer(dec_emb_inp, summ_len, cell_dec, st_init, lyr_op, v_size, max_summ_len): helper = TrainingHelper(inputs=dec_emb_inp,sequence_length=summ_len,

time_major=False)

dec = BasicDecoder(cell_dec,helper,st_init,lyr_op) logits, _, _ =

dynamic_decode(dec,output_time_major=False,impute_finished=True, maximum_iterations=max_summ_len) return logits
```

我们使用 `tf.contrib.seq2seq.TrainingHelper` 类将真实的摘要作为解码器输入馈送到训练中。注意力状态也通过 initial_state 张量作为输入传递给解码器。最后，`tf.contrib.seq2seq.dynamic_decode` 函数对此输入执行解码。

## 序列到序列

接下来，我们将探讨将所有这些封装在一起的序列到序列高级函数。它接收输入文本句子的词嵌入，创建编码/解码层，并产生 logits 作为输出。`op_tr` 和 `op_inf` 对象分别代表训练和推理期间的预测：

```python
def seq2seq_model(data_inp, data_summ_tgt, dprob, len_txt, len_summ, max_len_summ,

v_size, rnsize, nlyrs, word2int, batch_size):

inp_emb = word_emb_matrix

word_embs = tf.Variable(inp_emb, name="word_embs")

inp_enc_emb = tf.nn.embedding_lookup(word_embs, data_inp) op_enc, st_enc = encoding_layer(rnsize, len_txt, nlyrs,

inp_enc_emb, dprob)

inp_dec = process_encoding_input(data_summ_tgt, word2int, batch_size) inp_dec_emb = tf.nn.embedding_lookup(inp_emb, inp_dec) op_tr, op_inf = decoding_layer(inp_dec_emb,

inp_emb,

op_enc,

st_enc,

v_size,

len_txt,

len_summ,

max_len_summ, rnsize,

word2int,

dprob,

batch_size, nlyrs)

return op_tr, op_inf
```

输出的训练 logits `op_tr`（连同真实的摘要）用于在训练期间计算损失。

我们现在将探讨构建计算图。

## 构建计算图

计算图使用高级的 `seq2seq_model` 函数构建。让我们看看构建计算图和优化器的代码：

```python
train_graph = tf.Graph()

with train_graph.as_default():

data_inp, tgts, lrt, dprobs, len_summ, max_len_summ, len_txt = model_inputs()

tr_op, inf_op = seq2seq_model(tf.reverse(data_inp, [-1]), tgts, dprobs, len_txt, len_summ, max_len_summ, len(word2int)+1, rnn_len, n_layers, word2int, batch_size)

tr_op = tf.identity(tr_op.rnn_output, 'tr_op')

inf_op = tf.identity(inf_op.sample_id, name='predictions') seq_masks = tf.sequence_mask(len_summ, max_len_summ,

dtype=tf.float32, name='masks')

with tf.name_scope("optimizer"):

tr_cost = sequence_loss(tr_op,tgts,seq_masks)

optzr = tf.train.AdamOptimizer(lrt)

grds = optzr.compute_gradients(tr_cost)

capped_grds = [(tf.clip_by_value(grd, -5., 5.), var) for grd, var

in grds

if grd is not None] train_op = optzr.apply_gradients(capped_grds) tf.summary.scalar("cost", tr_cost)

print("Graph created.")
```

我们使用了 `AdamOptimizer` 来最小化损失，该损失是根据训练 logits 和目标摘要词计算的。请注意，由于我们使用的是 RNN，我们对梯度进行了裁剪，以避免梯度爆炸问题。

## 训练

对于训练，我们将使用输入数据的一个切片，可以增加该切片以提高模型的性能：

```python
min_learning_rate = 0.0006

display_step = 20

early_stop_cnt = 0

early_stop_cnt_max = 3

per_epoch = 3

update_loss = 0 batch_loss = 0

summary_update_loss = []

news_summaries_train = news_summaries_filtered[0:3000]

news_texts_train = news_texts_filtered[0:3000]

update_check = (len(news_texts_train)//batch_size//per_epoch)1 checkpoint = logs_path + 'best_so_far_model.ckpt'

with tf.Session(graph=train_graph) as sess:

tf_summary_writer = tf.summary.FileWriter(logs_path, graph=train_graph) merged_summary_op = tf.summary.merge_all()

sess.run(tf.global_variables_initializer())

for epoch_i in range(1, epochs+1):

update_loss = 0

batch_loss = 0

for batch_i, (summaries_batch, texts_batch,
```



summaries_len, texts_len) in enumerate(
    get_batches(news_summaries_train, news_texts_train,
                 batch_size)):
    before = time.time()
    _,loss,summary = sess.run(
        [train_op, tr_cost,merged_summary_op],
        {data_inp: texts_batch,
         tgts: summaries_batch,
         lrt: lr,
         len_summ: summaries_len,
         len_txt: texts_len,
         dprobs: dr_prob})

训练用的批次数据由`get_batches`函数获取，该函数会为输入文本和摘要添加填充起始与结束标记。你可以调整参数，例如学习率、层数和丢弃概率，来试验模型的性能。也可以增加训练轮数，以提高模型的准确度。每当批次损失有所改善时，模型也会被保存。

我们现在可以查看训练的最终输出：

**无改进。**

**第 20 轮/共 20 轮，批次平均损失：1.383，正在保存模型**

**第 20 轮/共 20 轮，批次平均损失：1.353，第 20/1048 批次，损失：1.454，耗时：16.15 秒**

**第 40/1048 批次，损失：1.362，耗时：17.11 秒**

我们可以看到，损失从初始值 9.254 下降到了约 1.353。请注意，每次运行的结果可能会有所不同。

## 推理

我们现在将加载保存的模型文件，并使用模型未见过的输入文本样本数据进行测试。我们将从模型中加载`logits`张量，并用它来对未见过的或测试数据进行摘要文本预测输出的推理：

**信息：tensorflow：从 `/tmp/models/best_so_far_model.ckpt` 恢复参数**

**文本词 ID：[33, 687, 145, 2047, 33, 5800, 1133, 2016, 19, 526, 6626, 3, 6842, 526, 1716, 5573, 11024, 128, 526, 3591, 1607, 1272, 3024, 19, 81, 8167, 19, 774, 526, 594, 1716, 65, 10590, 11026]**

**输入词：a taiwan official gave a cautious welcome tuesday to the idea of having the olympic torch through the island if beijing were to be chosen to host the #### olympic games .**

**摘要词 ID：[687, 605, 19, 81, 39, 740] 响应词：taiwan launches to be &lt;unk&gt; wins 真实值：cautiously welcomes idea of allowing passage of olympic torch**

我们也会在训练数据上运行推理。虽然对未见过的输入文本的预测或摘要与真实值相去甚远，但对训练数据的预测却相当接近，如下输出所示。

**信息：tensorflow：从 `/tmp/models/best_so_far_model.ckpt` 恢复参数**

**文本词 ID：[10651, 1190, 910, 2324, 457, 178, 1203, 3909, 126, 7746, 909, 910, 29, 33, 4642, 745, 10903, 581, 13, 33, 911, 2796, 19, 2156, 115, 526, 11024, 1871, 10589, 5672, 702, 10590, 11026]**

**输入词：japanese share prices closed #.## percent higher thursday as easing oil prices and a weaker yen buoyed confidence in a market continuing to recover from the shock , dealers said .**

**摘要词 ID：[548, 492, 493, 457, 178, 457] 响应词：tokyo shares close #.## percent #.## 真实值：tokyo stocks close up #.## percent**

应该指出的是，模型在测试数据上表现不佳，可以归因于我们用于训练的数据集较小（训练样本量为 3,000）。读者可以使用相同的模型在更大的数据集上进行训练，可能需要在 GPU 上运行，以获得更好的结果。

## TensorBoard 可视化

我们现在将通过 TensorBoard 简要查看图表和损失函数。首先，我们将查看 TensorBoard 输出的图表：

![TensorBoard 上的图表输出](img/Image00084.jpg)

我们可以清楚地看到，编码层和解码层构成了模型的主要组成部分，而 Bahdanau 注意力机制作为解码层的另一个输入。输入嵌入首先被送入编码层，其输出被送入注意力机制以及解码层。最后，解码层提供预测作为输出。优化器接收解码层输出、注意力机制输出和目标值，以优化代价函数：

![代价函数优化](img/Image00085.jpg)

我们还发现，代价随着训练步数的增加而稳步下降。在下一节中，我们将看一些近期论文，这些论文描述了对这里描述的带有注意力机制的编码器-解码器模型的增强。

### 最先进的抽象式文本摘要

在本节中，我们将看两篇近期论文，它们描述了对我们上一节新闻文本摘要示例中所用模型的增强。

在第一篇论文《使用序列到序列 RNN 及更多方法的抽象式文本摘要》(https://arxiv.org/abs/1602.06023)中，来自 IBM 的 Ramesh Nallapati 等人将用于神经机器翻译的模型应用于文本摘要，并取得了比最先进系统更好的性能。该模型使用双向 GRU-RNN 作为编码器，单向 GRU-RNN 作为解码器。请注意，这与我们在新闻摘要示例中使用的模型架构相同。以下是他们提出的主要额外增强：

![增强](img/Image00001.gif)

除了词嵌入，他们还增强了输入特征，以包括词性标签、命名实体标签和词的 TF-IDF 统计信息。这有助于识别文档中的关键概念和实体，从而改进摘要文本。

![附加特征](img/Image00001.gif)

这些附加特征与现有的词向量连接后，被送入编码器。

下图说明了附加特征的使用——词嵌入（**W**）、词性（**POS**）、命名实体标签（**NER**）和词频、逆文档频率（**TF-IDF**）：

![附加特征图](img/Image00086.jpg)

为了处理测试数据中未见过的或**词汇表外**（**OOV**）的词，他们使用了一个生成器-指针网络，当激活时，可以从源文档位置复制单词。我们之前描述的新闻摘要示例简单地忽略了 OOV 词，并用`UNK`标记替换它们，这可能无法生成连贯的摘要。

包括指针-生成器网络在内的架构如下图所示：

![指针-生成器网络](img/Image00087.jpg)

对于具有长文档尺寸和许多句子的源数据集，识别应被用于摘要的关键句子也是必要的。为此，他们在编码端使用了一个分层网络，包含两个双向 RNN。一个用于词级别，另一个用于句子级别。关于这篇论文的更多细节可以在 https://arxiv.org/abs/1602.06023 找到。

在他们的论文《直指要点：使用指针-生成器网络的摘要》中，来自 Google 的 Abigail See 等人使用了一个指针-生成器网络，方法与 Ramesh Nallapati 等人采取的方法类似。但是，除了只处理 OOV 词外，他们还考虑了复制分布和词汇表分布。复制分布考虑了源文档中特定词的重复使用，除了其注意力之外。这提高了该词在摘要中被选中的概率。下图展示了词汇表分布和注意力分布如何结合以生成最终摘要。详细论文可在 https://arxiv.org/abs/1704.04368 找到：

### 总结

在本章中，我们专注于文本生成和文本摘要。使用 GRU 和 RNN，我们展示了一个可以生成 Linux 内核代码的示例文本生成模型。此类模型，当应用于不同领域或源输入文本时，可以帮助我们理解底层结构和上下文。接下来，我们描述了不同类型的文本摘要。我们解释了一种简单的抽取式摘要方法，使用`gensim`生成产品评论摘要。虽然抽取式摘要从源文本中复制词语，但抽象式摘要可以生成新颖且直观的摘要。



为了涵盖抽象式摘要，我们介绍了一种编码器-解码器模型，使用 GRU 和 RNN 来总结新闻文本。我们以 CNN 新闻文本作为输入数据，生成新闻的简短摘要。最后，我们探讨了一些先进的方法，以改进我们的基础编码器-解码器模型（带注意力机制）。你可以基于我们开发的基础模型，来整合这些增强功能。一个简单的增强方法是为输入文本的词嵌入添加额外特征，例如词性标注、命名实体识别和 TF-IDF。在下一章中，我们将探讨另一个有趣的话题：问答系统和聊天机器人。我们将开发一个问答模型，并使用生成式 RNN 模型构建一个聊天机器人。

# 使用记忆网络的问答系统与聊天机器人

**自然语言理解**（**NLU**）任务可以被视为一个涵盖多个研究领域的总称，这些领域涉及对文本进行句法和语义层面的推理，例如文本摘要、机器翻译和对话建模（即聊天机器人）。

一个有趣的**自然语言处理**（**NLP**）研究方向是将所有 NLU 任务分解为一个简单的**问答**（**QA**）框架，其中模型必须对输入文本（例如一篇关于狗的维基百科文章）进行推理，以回答诸如*最常见的狗品种是什么？文章的摘要是什么？翻译成法语是什么？*等问题。

在本章中，我们将理解问答任务，并介绍一类被称为**记忆网络**的深度学习模型来构建问答系统。然后，我们将学习端到端训练的聊天机器人模型的各个组成部分，并扩展记忆网络以构建对话式聊天机器人。

## 问答任务

表面上看，问答任务似乎很简单——给定一个问题和（可选的）一些相关事实，模型必须生成一个答案。传统的问答方法包括基于规则的模型或基于词重叠或 tf-idf 分数的信息检索方法。然而，由于自然语言固有的复杂性，训练一个模型在句法和语义上理解输入和事实可能具有挑战性。深度神经网络可以学习对这些复杂性进行建模，而无需手工设计或特征工程，并已成为这些任务的最先进网络。

## 问答数据集

问答数据集可能因所需响应或答案的形式而异。我们将简要总结一些流行的学术问答数据集及其主要特征：

| 数据集名称 | 描述 | 类别 | URL |
| :--- | :--- | :--- | :--- |
| bAbI | 这套包含 20 个合成生成任务的套件旨在测试 NLU 模型应具备的一些基本技能。每个任务训练模型根据一段描述环境中发生各种动作的段落，回答关于其环境状态的问题。 | 答案选择 | https://research.fb.com/downloads/babi/ |
| SQuAD | 斯坦福问答数据集包含与维基百科文章相关的问题，要求模型在文章本身中选择一个答案片段作为问题的答案。它是目前最流行的问答数据集。 | 答案片段选择 | https://stanford-qa.com/ |
| VQA | 视觉问答。在 VQA 中，需要推理的输入是图像而非文本。模型必须学习对像素进行推理，以选择关于图像的文本问题的答案。 | 答案选择 | http://www.visualqa.org/ |
| AI2 推理挑战 | ARC 数据集包含科学选择题，需要从中选择答案。它专门设计用于揭示最近声称在 SQuAD 和 bAbI 等简单数据集上进行语言理解的神经网络模型的不足！ | 多项选择 | http://data.allenai.org/arc/ |

## 用于问答的记忆网络

记忆网络是 Weston 等人于 2014 年在端到端训练的问答系统背景下引入的一类通用的神经网络模型，用于 NLU 任务。给定一个问题和一些支持事实或相关信息，任务是生成或选择一个合适的答案。模型将这些事实存储在持久性记忆中，并被训练基于这些事实进行推理以产生适当的响应。

关于这个主题的第一篇论文题为*Memory Networks*，作者是 Jason Weston、Sumit Chopra 和 Antoine Bordes，可以在 http://arxiv.org/abs/1410.3916 找到。

由于问答任务种类繁多，记忆网络提供了一个灵活且模块化的框架，其中存储在记忆中的事实可以从文本到图像不等，答案可以从一组候选中生成或检索。

## 记忆网络流程概述

一个通用记忆网络的架构可以分解为四个部分：**问题模块**、**输入模块**、**记忆模块**和**输出模块**。正如神经网络中的常见做法，信息通过密集向量/嵌入从一个模块传递到另一个模块，使得模型的参数可以通过梯度下降进行端到端训练：

![](img/Image00088.jpg) 该模型的工作原理如下：

![](img/Image00001.gif)

**输入模块**接收多个事实，并将每个事实编码为向量。

![](img/Image00001.gif)

**问题模块**与**输入模块**类似，负责将问题编码为向量。

![](img/Image00001.gif)

**记忆模块**接收编码后的事实（来自**输入模块**）和编码后的问题（来自**问题模块**），并对事实执行软注意力机制，以确定它们与问题的相关性。注意力的结果是一个针对给定问题的上下文向量，编码了问题以及回答它所需的所有上下文信息。

![](img/Image00001.gif)

**输出模块**接收上下文向量，并负责以所需格式生成答案。这可能意味着从候选集中选择合适的响应、预测答案片段，或生成逐个词元的响应。

## 在 TensorFlow 中编写记忆网络

在接下来的几节中，我们将深入探讨 Sukhbaatar 等人于 2015 年描述的简单记忆网络架构，用于构建基于检索的问答系统。我们将提供代码片段来构建一个通用的记忆网络类，并在此过程中解释模型的工作原理和细节。

关于该模型的详细信息可以在 Sainbayar Sukhbaatar、Arthur Szlam、Jason Weston 和 Rob Fergus 的论文*End-to-End Memory Networks*中找到，地址为 http://arxiv.org/abs/1503.08895。

### 类构造函数

我们将定义构造函数，用于初始化记忆网络的初始化器对象、优化器对象、小批量大小等。我们还将编写用于损失、预测和训练的高级 TensorFlow 操作。所有这些都依赖于`_inference`方法，我们将在接下来的几节中实现该方法：

```python
class MemoryNetwork(object):
    def __init__(self, sentence_size, vocab_size, candidates_size, candidates_vec, embedding_size, hops,
                 initializer=tf.random_normal_initializer(stddev=0.1),
                 optimizer=tf.train.AdamOptimizer(learning_rate=0.01),
                 session=tf.Session()):
        self._hops = hops
        self._candidates_vec = candidates_vec

        # Define placeholders for inputs to the model
        self._facts = tf.placeholder(
            tf.int32, [None, None, sentence_size],
            name="facts")
        self._questions = tf.placeholder(
            tf.int32, [None, sentence_size],
            name="questions")
        self._answers = tf.placeholder(
            tf.int32, [None], name="answers")

        # Define trainable variables used for inference
        with tf.variable_scope("MemoryNetwork"):
            # Word embedding lookup matrix for input facts and questions
```




self.word_emb_matrix = tf.Variable(initializer([vocab_size, embedding_size]), name="A")

# 用于推理过程中线性变换的矩阵

self.transformation_matrix = tf.Variable(initializer([embedding_size, embedding_size]), name="H") # 用于输出响应的词嵌入查找矩阵 self.output_word_emb_matrix = tf.Variable(initializer([vocab_size, embedding_size]), name="W")

# 计算推理预测的交叉熵误差 logits = self._inference(self._facts, self._questions) cross_entropy = tf.nn.sparse_softmax_cross_entropy_with_logits(
logits=logits, labels=self._answers, name="cross_entropy") cross_entropy_sum = tf.reduce_sum(
cross_entropy, name="cross_entropy_sum")

# 定义损失操作

self.loss_op = cross_entropy_sum

# 定义梯度计算流程

grads_and_vars = optimizer.compute_gradients(self.loss_op) # 定义训练操作

self.train_op = optimizer.apply_gradients(grads_and_vars,
name="train_op")

# 定义预测操作

self.predict_op = tf.argmax(logits, 1, name="predict_op")

# 加载会话并初始化所有变量 self._session = session

self._session.run(tf.initialize_all_variables())

## 输入模块

输入模块对每个输入事实中的所有词进行词嵌入查找，然后通过对时间维度求和（即对事实中每个词的词嵌入求和）为每个事实构建一个单一的嵌入向量：

```python
def _input_module(self, facts):
    with tf.variable_scope("InputModule"):
        facts_emb = tf.nn.embedding_lookup(self.word_emb_matrix, facts)
        return tf.reduce_sum(facts_emb, 2)
```

## 问题模块

问题模块执行与输入模块相同的嵌入查找和时间维度求和。两个模块共享嵌入矩阵，因此也共享词表：

```python
def _question_module(self, questions):
    with tf.variable_scope("QuestionModule"):
        questions_emb = tf.nn.embedding_lookup(
            self.word_emb_matrix, questions)
        return tf.reduce_sum(questions_emb, 1)
```

由于我们正在构建概念上尽可能简单的记忆网络，因此没有使用更复杂的句子表示模型，例如`循环神经网络`（`RNNs`）或`卷积神经网络`（`CNNs`）。该架构的模块化特性使得在此基础上进行进一步实验变得容易。

## 记忆模块

记忆网络模型的魔力在于其记忆模块的构建，该模块对事实嵌入执行软注意力机制。关于记忆网络和其他基于注意力的模型的文献介绍了许多不同类型的注意力机制，但它们都基于一个核心概念：两个向量之间进行逐元素点积后求和，作为衡量语义或句法相似性的操作。我们将其称为 reduce-dot 操作，它接收两个向量并返回一个表示相似度分数的单一数值。

我们的注意力机制构建如下：

1.  上下文向量用于编码产生输出所需的所有信息，并初始化为问题向量。
2.  每个事实向量与上下文向量之间的 reduce-dot 操作为我们提供每个事实向量的相似度分数。
3.  然后，我们对这些相似度分数进行 softmax 归一化，将其转换为 0 到 1 之间的概率值。
4.  对于每个事实向量，我们将向量的每个元素乘以该事实的相似度概率值。
5.  最后，我们对这些加权的事实向量进行逐元素求和，得到一个上下文表示，其中某些事实比其他事实具有更高的重要性。
6.  然后，通过将此上下文表示逐元素加到上下文向量上来更新上下文向量。
7.  更新后的上下文向量用于关注事实向量，并随后通过多次遍历事实（称为`跳数`）进一步更新。

这些步骤可以通过记忆模块的扩展视图来理解：

![](img/Image00089.jpg) 我们必须在 TensorFlow 中使用类似 NumPy 的原子操作来编写记忆模块，因为 API 中没有用于执行 reduce-dot 操作的高级封装：

```python
def _memory_module(self, questions_emb, facts_emb):
    with tf.variable_scope("MemoryModule"):
        initial_context_vector = questions_emb
        context_vectors = [initial_context_vector]
        # 对事实进行多跳注意力以更新上下文向量
        for hop in range(self._hops):
            # 执行 reduce_dot
            context_temp = tf.transpose(
                tf.expand_dims(context_vectors[-1], -1), [0, 2, 1])
            similarity_scores = tf.reduce_sum(
                facts_emb * context_temp, 2)
            # 计算相似度概率
            probs = tf.nn.softmax(similarity_scores)
            # 执行注意力乘法
            probs_temp = tf.transpose(tf.expand_dims(probs, -1), [0, 2, 1])
            facts_temp = tf.transpose(facts_emb, [0, 2, 1])
            context_rep = tf.reduce_sum(facts_temp*probs_temp, 2)
            # 更新上下文向量
            context_vector = tf.matmul(context_vectors[-1], self.transformation_matrix) \
                + context_rep
            # 添加到上下文向量列表中，以便在下一跳中使用
            context_vectors.append(context_vector)
        # 返回最后一跳的上下文向量
        return context_vector
```

每一跳可能关注事实的不同方面，使用这种多跳注意力机制可以产生更丰富的上下文向量。该机制允许模型以逐步的方式理解和推理事实，我们可以通过可视化每一跳的相似度概率值来看到这一点：

![](img/Image00090.jpg)

## 输出模块

输出模块通常取决于手头的任务。在这种情况下，它用于从一组候选中检索最合适的回复。它首先以与输入和问题模块相同的方式将每个候选转换为嵌入向量，然后计算每个候选嵌入向量与记忆模块上下文向量的点积。对于每个候选，我们得到一个与上下文向量的相似度或匹配分数。在推理时，我们对所有候选的相似度值应用 softmax 函数以选择最合适的一个：

```python
def _output_module(self, context_vector):
    with tf.variable_scope("OuptutModule"):
        candidates_emb = \
            tf.nn.embedding_lookup(self.output_word_emb_matrix,
                                   self._candidates_vec)
        candidates_emb_sum = tf.reduce_sum(candidates_emb, 1)
        return tf.matmul(context_vector,
                         tf.transpose(candidates_emb_sum))
```

如果任务需要生成响应而不是检索，则可以使用 `RNN` 以类似机器翻译任务的方式逐词生成答案。

## 整合

然后，我们可以编写一个推理方法，将各个模块整合到一个单一的流程中，用于读取输入和问题、获取上下文向量并产生输出：

```python
def _inference(self, facts, questions):
    with tf.variable_scope("MemoryNetwork"):
        input_vectors = self._input_module(facts)
        question_vectors = self._question_module(questions)
        context_vectors = self._memory_module(question_vectors,
                                              input_vectors)
        output = self._output_module(context_vectors)
        return output
```

最后，我们定义 fit 和 predict 函数，它们可用于训练和使用记忆网络作为更大流程的一部分进行预测。我们使用 `feed_dict` 将数据传递到初始化代码中定义的操作中，这些操作将依次运行 `_inference` 函数：

```python
def fit(self, facts, questions, answers):
    feed_dict = {self._facts: facts,
                 self._questions: questions,
                 self._answers: answers}
    loss, _ = self._session.run([self.loss_op, self.train_op], feed_dict=feed_dict)
    return loss

def predict(self, facts, questions):
    feed_dict = {self._facts: facts, self._questions: questions}
    return self._session.run(self.predict_op, feed_dict=feed_dict)
```

### 扩展记忆网络用于对话建模




我们将对话视为两个参与者（假设为 A 和 B）之间的轮次式交流，其中每一轮对话都包含 A 的一次发言，随后是 B 的回应。这样，我们就可以将每一轮回应的生成视为一个自然语言理解任务，即必须根据查询前的整个对话历史，为输入的查询选择或生成一个合适的回应。

我们已经讨论了如何构建一个基于记忆网络的问答模型，该模型以问题和一些相关事实作为输入，并通过推理事实来生成问题的回应。为了有效地将对话建模为该框架的一部分，对话中每一轮的发言将作为一个问题，而整个对话历史则作为事实，记忆网络将基于这些事实生成回应：

![](img/Image00091.jpg)

为了在下一轮继续对话，之前的发言和回应对必须被追加到对话历史中。然后，该模型将用于处理下一个发言并为其生成合适的回应，直到对话结束。在深入探讨记忆网络聊天机器人背后的代码之前，我们将介绍一些对话数据集，并特别讨论其中一个——来自 Facebook AI 研究的 bAbI 对话数据集。

### 对话数据集

对话任务通常分为两大类：开放式对话（也称为**闲聊**）和面向目标的系统。

**开放式对话系统**通常处理无限制主题的对话，并使用来自 Twitter 对话、Reddit 回复或类似论坛帖子的大规模语料库进行训练。由于大多数开放式任务需要生成回应，大多数模型使用类似于机器翻译或文本摘要的 seq2seq 框架，并使用翻译指标（如 BLEU 分数）和人工评估的组合进行评估。

构建这些神经对话模型的关键挑战，除了语言建模和生成之外，还包括缺乏一致的个性，因为模型是在许多不同说话者的对话上训练的，并且倾向于对每个发言都产生模棱两可的回答（例如“我不知道”）。

另一方面，**面向目标的对话系统**是为用户和机器人之间极其特定的交互而设计的，例如客户服务、餐厅预订、电影预订或其他礼宾服务。它们通常通过槽填充预测对话状态的能力，或在每一轮对话中选择最合适回应的能力来进行评估。

面向目标系统的关键挑战在于结合先验知识、对话历史和上下文来实现为其设定的目标。因此，最常见的架构涉及扩展问答模型以进行对话，正如前一节所讨论的。

### bAbI 对话数据集

bAbI 对话数据集（由 Bordes 等人于 2016 年提出）是最简单的面向目标对话数据集之一，旨在测试在餐厅预订领域进行端到端训练的系统。这些对话任务旨在补充之前描述的用于文本理解的 bAbI 任务。

关于 bAbI 对话数据集创建和使用的完整信息，可以在 Antoine Bordes、Y-Lan Boureau 和 Jason Weston 的论文*Learning End-to-End Goal-Oriented Dialog*中找到，网址为 http://arxiv.org/abs/1605.07683。数据可以从以下 URL 下载：https://research.fb.com/downloads/babi/。

该数据集设定在餐厅预订领域，这个合成生成的数据集将机器人与用户之间的对话分解为五个任务，以测试对话系统应具备的一些关键能力。给定一个包含餐厅及其属性（位置、菜系类型等）的**知识库**（**KB**），对话的目标是为用户预订一家餐厅。完整的对话被分为不同的阶段，每个阶段测试模型是否能够学习诸如隐式对话状态跟踪、在对话中使用 KB 事实以及处理训练集对话中未出现的新实体等能力。

下图将帮助您更好地理解这些任务：

![](img/Image00092.jpg)

对话由一个模拟器（使用固定的模板格式）基于一个包含所有餐厅及其属性的底层 KB 生成。每家餐厅由以下属性定义：菜系类型（例如，意大利菜、印度菜，共十种选择）、位置（例如，伦敦、东京，共十种选择）、价格范围（便宜、适中或昂贵）、用餐人数（2、4、6 或 8 人）以及评分（1 到 8 分）。每家餐厅还有一个地址和一个电话号码。对 KB 进行 API 调用会返回一个与满足四个参数（位置、菜系、价格范围和用餐人数）的所有餐厅相关的事实列表。除了用户和机器人的发言外，每个任务中的对话还包括 API 调用及其返回的事实。对话是在随机选择四个必需字段（位置、菜系、价格范围和用餐人数）后，使用自然语言模式生成的。用户有 43 种模式，机器人有 15 种模式（用户可以用多达四种不同的方式表达同一件事，而机器人只有一种）。

尽管这些任务被设计为一个框架，用于分析面向目标设置中对话系统的缺点，但我们将重点关注第五个任务：进行完整的对话。该任务将前四个任务的所有方面组合成完整的对话脚本，可用于训练一个用于餐厅预订的简单聊天机器人。

#### 原始数据格式

五个任务中的每一个都有 1,000 个用于训练、验证和测试的对话。每个任务的文件格式如下：

```
ID 用户发言 [tab] 机器人回应
...
```

给定对话的 ID 从 1 开始递增。当文件中的 ID 重置回 1 时，随后的句子就是新对话的开始。这是一个原始对话的示例：

```
1 hi hellowhat can i help you with today
2 can you make arestaurant reservation with french cuisine for four people in an expensive price range i'm on it
3 <SILENCE>
4 tokyo please
5 <SILENCE>
where should it be
ok let me look into some options for you
api_call french tokyo four expensive
```

模型必须学会为每个用户发言预测机器人的回应。回应可以是一个句子或一个 API 调用（以`api_call`开头）。

### 在 TensorFlow 中编写聊天机器人

在接下来的章节中，我们将介绍一个使用 bAbI 对话数据集训练和与记忆网络聊天机器人交互的流程：我们将加载数据，将其处理为与记忆网络框架兼容的格式，为之前描述的模型编写一个包装器，最后训练我们的聊天机器人。

#### 以 QA 格式加载对话数据集

如前一节所述，我们需要将对话数据从逐行对话轮次转换为每个对话轮次的（事实，问题，答案）元组格式。为此，我们需要编写一个方法，该方法将从原始对话语料库中读取行，并返回用于记忆网络范式训练的所需元组。

由于我们将使用词向量作为模型的输入，我们首先需要定义一个`tokenize`方法，该方法将用于将句子转换为单词列表（去除特殊符号和常用词）：

```python
def tokenize(sent):
    stop_words = {"a", "an", "the"}
    sent = sent.lower()
    if sent == '<silence>':
        return [sent]
    # Convert sentence to tokens
    result = [word.strip() for word in re.split('(\W+)?', sent)
              if word.strip() and word.strip() not in stop_words] # Cleanup
    if not result:
        result = ['<silence>']
    if result[-1]=='.' or result[-1]=='?' or result[-1]=='!':
        result = result[:-1]
    return result
```



接着，我们可以定义一个函数来读取 bAbI 对话数据集中的原始数据文件并进行处理。我们逐行解析文件中的文本，并跟踪数据中所有可能的（事实、问题、答案）元组。在从一行移动到下一行时，我们必须不断更新对话中的事实列表，并在遇到空行时重置事实列表。我们还必须注意那些不包含（话语，响应）对的行：

```python
def parse_dialogs_per_response(lines, candidates_to_idx):
    data = []
    facts_temp = []
    utterance_temp = None
    response_temp = None

    # Parse line by line
    for line in lines:
        line = line.strip()
        if line:
            id, line = line.split(' ', 1)
            if '\t' in line:  # Has utterance and response
                utterance_temp, response_temp = line.split('\t')
                # Convert answer to integer index
                answer = candidates_to_idx[response_temp]
                # Tokenize sentences
                utterance_temp = tokenize(utterance_temp)
                response_temp = tokenize(response_temp)
                # Add (facts, question, answer) tuple to data
                data.append((facts_temp[:], utterance_temp[:], answer))
                # Add utterance/response encoding
                utterance_temp.append('$u')
                response_temp.append('$r')
                # Add turn count temporal encoding
                utterance_temp.append('#' + id)
                response_temp.append('#' + id)
                # Update facts
                facts_temp.append(utterance_temp)
                facts_temp.append(response_temp)
            else:  # Has KB Fact
                response_temp = tokenize(line)
                response_temp.append('$r')
                response_temp.append('#' + id)
                facts_temp.append(response_temp)
        else:  # Start of new dialog
            facts_temp = []
    return data
```

一个需要注意的重要细节是，我们为数据中所有事实、问题和响应的分词版本添加了两个额外的符号（话语/响应编码和轮次计数编码）。这导致我们的模型将这些编码视为单词，并为它们构建词向量。话语/响应编码帮助模型区分用户和机器人说出的句子，而轮次计数编码则在模型中建立时间理解。

这里，`candidates` 字典是候选答案到整数索引的映射。我们需要进行这样的转换，因为我们的记忆网络将对 `candidates` 字典的整数条目执行 softmax 操作，然后可以指向我们选择的响应。`candidates` 字典可以直接从一个包含所有可能响应候选的文件中构建，该文件逐行包含响应候选及其分词版本，如下所示：

```python
candidates = []
candidates_to_idx = {}
with open('dialog-babi/dialog-babi-candidates.txt') as f:
    for i, line in enumerate(f):
        candidates_to_idx[line.strip().split(' ', 1)[1]] = i
        line = tokenize(line.strip())[1:]
        candidates.append(line)
```

接下来，我们可以使用 `candidates` 字典，通过我们刚刚定义的解析方法，以 QA 格式加载训练、验证和测试对话：

```python
train_data = []
with open('dialog-babi/dialog-babi-task5-full-dialogs-trn.txt') as f:
    train_data = parse_dialogs_per_response(f.readlines(), candidates_to_idx)

test_data = []
with open('dialog-babi/dialog-babi-task5-full-dialogs-tst.txt') as f:
    test_data = parse_dialogs_per_response(f.readlines(), candidates_to_idx)

val_data = []
with open('dialog-babi/dialog-babi-task5-full-dialogs-dev.txt') as f:
    val_data = parse_dialogs_per_response(f.readlines(), candidates_to_idx)
```

## 向量化数据

数据预处理的最后阶段是将我们的对话和候选答案向量化或量化。这涉及将每个单词或标记转换为一个整数值，这意味着任何单词序列现在都被转换为对应于每个单词的整数序列。

我们将首先编写一个方法来向量化候选文本。我们还必须记住每个向量化候选的固定单词长度（`sentence_size`）。因此，我们需要对那些长度小于所需句子大小的候选向量进行填充（用 0 填充，对应于空单词）：

```python
def vectorize_candidates(candidates, word_idx, sentence_size):
    # Determine shape of final vector
    shape = (len(candidates), sentence_size)
    candidates_vector = []
    for i, candidate in enumerate(candidates):
        # Determine zero padding
        zero_padding = max(0, sentence_size - len(candidate))
        # Append to final vector
        candidates_vector.append(
            [word_idx[w] if w in word_idx else 0 for w in candidate] + [0] * zero_padding)
    # Return as TensorFlow constant
    return tf.constant(candidates_vector, shape=shape)
```

接下来，我们将以类似的方式编写一个方法来向量化我们的对话数据。另一个我们需要关注的重要方面是确保我们用空记忆（`sentence_size` 大小的 0 向量）填充每个数据样本的事实向量，以达到固定的内存大小：

```python
def vectorize_data(data, word_idx, sentence_size,
                   batch_size, max_memory_size):
    facts_vector = []
    questions_vector = []
    answers_vector = []
    # Sort data in descending order by number of facts
    data.sort(key=lambda x: len(x[0]), reverse=True)
    for i, (fact, question, answer) in enumerate(data):
        # Find memory size
        if i % batch_size == 0:
            memory_size = max(1, min(max_memory_size, len(fact)))
        # Build fact vector
        fact_vector = []
        for i, sentence in enumerate(fact, 1):
            fact_padding = max(0, sentence_size - len(sentence))
            fact_vector.append(
                [word_idx[w] if w in word_idx else 0 for w in sentence] + [0] * fact_padding)
        # Keep the most recent sentences that fit in memory
        fact_vector = fact_vector[::-1][:memory_size][::-1]
        # Pad to memory_size
        memory_padding = max(0, memory_size - len(fact_vector))
        for _ in range(memory_padding):
            fact_vector.append([0] * sentence_size)
        # Build question vector
        question_padding = max(0, sentence_size - len(question))
        question_vector = [word_idx[w] if w in word_idx else 0 for w in question] \
                          + [0] * question_padding
        # Append to final vectors
        facts_vector.append(np.array(fact_vector))
        questions_vector.append(np.array(question_vector))
        # Answer is already an integer corresponding to a candidate
        answers_vector.append(np.array(answer))
    return facts_vector, questions_vector, answers_vector
```

我们强调要预先知道这些维度，因为我们将把这些向量发送到 TensorFlow 模型，该模型需要知道其输入的大小以构建模型图。

## 将记忆网络模型封装在聊天机器人类中

我们将把数据输入到一个通用的聊天机器人类中，并在其中调用向量化方法。我们将用它作为我们之前定义的记忆网络模型的包装器。理论上，该模型可以被任何其他基于 QA 的模型替换。

### 类构造函数

类构造函数允许我们加载数据和候选答案，然后构建词汇表，随后初始化我们的 TensorFlow 会话和记忆网络对象：

```python
class ChatBotWrapper(object):
    def __init__(self, train_data, test_data, val_data,
                 candidates, candidates_to_idx,
                 memory_size, batch_size, learning_rate,
                 evaluation_interval, hops,
                 epochs, embedding_size):
        self.memory_size = memory_size
        self.batch_size = batch_size
        self.evaluation_interval = evaluation_interval
        self.epochs = epochs
        self.candidates = candidates
        self.candidates_to_idx = candidates_to_idx
        self.candidates_size = len(candidates)
        self.idx_to_candidates = dict((self.candidates_to_idx[key], key)
                                      for key in self.candidates_to_idx)
        # Initialize data and build vocabulary
        self.train_data = train_data
        self.test_data = test_data
        self.val_data = val_data
        self.build_vocab(train_data + test_data + val_data, candidates)
        # Vectorize candidates
        self.candidates_vec = vectorize_candidates(
            candidates, self.word_idx, self.candidate_sentence_size)
        # Initialize optimizer
        optimizer = tf.train.AdamOptimizer(learning_rate=learning_rate)
        # Initialize TensorFlow session and Memory Network model
        self.sess = tf.Session()
        self.model = MemoryNetwork(
```



# 构建词汇表用于词嵌入查找

我们希望为事实、候选和问题中的每个单词创建词嵌入。因此，我们需要读取数据和候选词，以计算需要创建嵌入的单词数量以及最大句子长度。这些信息被传递给记忆网络模型，以初始化嵌入矩阵和输入占位符：

```python
def build_vocab(self, data, candidates):
    # 从所有数据和候选词中构建词汇表集合
    vocab = reduce(lambda x1, x2: x1 | x2,
                   (set(list(chain.from_iterable(facts)) + questions) for facts, questions, answers in data))
    vocab |= reduce(lambda x1, x2: x1 | x2,
                    (set(candidate) for candidate in candidates))
    vocab = sorted(vocab)

    # 为每个单词分配整数索引
    self.word_idx = dict((word, idx + 1) for idx, word in enumerate(vocab))

    # 计算各种数据大小数字
    max_facts_size = max(map(len, (facts for facts, _, _ in data)))
    self.sentence_size = max(
        map(len, chain.from_iterable(facts for facts, _, _ in data)))
    self.candidate_sentence_size = max(map(len, candidates))
    question_size = max(map(len, (questions for _, questions, _ in data)))

    self.memory_size = min(self.memory_size, max_facts_size)
    self.vocab_size = len(self.word_idx) + 1  # +1 用于空词
    self.sentence_size = max(question_size, self.sentence_size)
```

# 训练聊天机器人模型

我们可以将向量化的训练数据（使用我们在上一节中定义的方法）传递给聊天机器人，并调用记忆网络的`fit`方法，在训练数据的小批量上进行训练，同时在固定间隔评估模型在验证集上的性能：

```python
def predict_for_batch(self, facts, questions):
    preds = []
    # 遍历小批量
    for start in range(0, len(facts), self.batch_size):
        end = start + self.batch_size
        facts_batch = facts[start:end]
        questions_batch = questions[start:end]
        # 按批次预测
        pred = self.model.predict(facts_batch, questions_batch)
        preds += list(pred)
    return preds

def train(self):
    # 向量化训练和验证数据
    train_facts, train_questions, train_answers = vectorize_data(
        self.train_data, self.word_idx, self.sentence_size,
        self.batch_size, self.memory_size)
    val_facts, val_questions, val_answers = vectorize_data(
        self.val_data, self.word_idx, self.sentence_size,
        self.batch_size, self.memory_size)

    # 将训练数据分块成批次
    batches = zip(range(0, len(train_facts) - self.batch_size, self.batch_size),
                  range(self.batch_size, len(train_facts), self.batch_size))
    batches = [(start, end) for start, end in batches]

    # 开始训练循环
    for epoch in range(1, self.epochs + 1):
        np.random.shuffle(batches)
        total_cost = 0.0
        for start, end in batches:
            facts = train_facts[start:end]
            questions = train_questions[start:end]
            answers = train_answers[start:end]
            # 在批次上训练
            batch_cost = self.model.fit(facts, questions, answers)
            total_cost += batch_cost

        if epoch % self.evaluation_interval == 0:
            # 计算训练集和验证集的准确率
            train_preds = self.predict_for_batch(train_facts, train_questions)
            val_preds = self.predict_for_batch(val_facts, val_questions)
            train_acc = metrics.accuracy_score(train_preds, train_answers)
            val_acc = metrics.accuracy_score(val_preds, val_answers)
            print("Epoch: ", epoch)
            print("Total Cost: ", total_cost)
            print("Training Accuracy: ", train_acc)
            print("Validation Accuracy: ", val_acc)
            print("---")
```

# 在测试集上评估聊天机器人

然后，我们可以编写一个方法来预测测试数据集中每个对话的响应，并获得准确率分数：

```python
def test(self):
    # 在测试集上计算准确率
    test_facts, test_questions, test_answers = vectorize_data(
        self.test_data, self.word_idx, self.sentence_size,
        self.batch_size, self.memory_size)
    test_preds = self.predict_for_batch(test_facts, test_questions)
    test_acc = metrics.accuracy_score(test_preds, test_answers)
    print("Testing Accuracy: ", test_acc)
```

# 与聊天机器人交互

最后，我们可以按照前面章节描述的框架与聊天机器人进行交互。在每次用户发言后，我们要求记忆网络根据对话历史和发言预测一个响应。然后，发言和响应被附加到对话历史中，我们可以再次输入发言：

```python
def interactive_mode(self):
    facts = []
    utterance = None
    response = None
    turn_count = 1
    while True:
        line = input("==> ").strip().lower()
        if line == "exit":
            break
        if line == "restart":
            facts = []
            turn_count = 1
            print("Restarting dialog...\n")
            continue
        utterance = tokenize(line)
        data = [(facts, utterance, -1)]
        # 向量化数据并进行预测
        f, q, a = vectorize_data(data, self.word_idx,
                                  self.sentence_size, self.batch_size, self.memory_size)
        preds = self.model.predict(f, q)
        response = self.idx_to_candidates[preds[0]]
        # 打印预测的响应
        print(response)
        response = tokenize(response)
        # 添加轮次计数时间编码
        utterance.append("$u")
        response.append("$r")
        # 添加发言/响应编码
        utterance.append("#" + str(turn_count))
        response.append("#" + str(turn_count))
        # 更新事实记忆
        facts.append(utterance)
        facts.append(response)
        turn_count += 1
```

# 整合所有内容

要运行我们刚刚编写的所有代码，我们将定义模型超参数并实例化聊天机器人模型。然后，我们将开始训练模型 200 个周期，每 10 个周期评估其在验证集上的性能。训练后，我们可以按如下方式在测试数据上测试模型：

```python
chatbot = ChatBotWrapper(train_data, test_data, val_data,
                         candidates, candidates_to_idx, memory_size=50,
                         batch_size=32,
                         learning_rate=0.001,
                         evaluation_interval=10,
                         hops=3,
                         epochs=100,
                         embedding_size=50)
chatbot.train()
chatbot.test()
```

以下是输出：

```
Epoch: 10
Total Cost: 17703.9733608
Training Accuracy: 0.756870229008
Validation Accuracy: 0.729912770223
-----------------------------------------------
Epoch: 20
Total Cost: 7439.67566451
Training Accuracy: 0.903217011996
Validation Accuracy: 0.857127377147
-----------------------------------------------
Epoch: 30
Total Cost: 3179.78263753
Training Accuracy: 0.982769901854
Validation Accuracy: 0.939372595763
.
.
.
-----------------------------------------------
Epoch: 80
Total Cost: 1949.99280906
Training Accuracy: 0.980861504907
Validation Accuracy: 0.937747196186
-----------------------------------------------
Epoch: 90
Total Cost: 500.894205613
Training Accuracy: 0.995637949836
Validation Accuracy: 0.95400119196
-----------------------------------------------
Epoch: 100
Total Cost: 912.067172846
Training Accuracy: 0.995092693566
Validation Accuracy: 0.954813891748
-----------------------------------------------
Testing Accuracy: 0.958093271008
```

随着我们训练聊天机器人，我们可以评估其在验证数据上的性能，并应看到其损失减少和准确率增加。在训练结束时，我们最终得到一个在测试集上性能不错的模型，尽管如果我们采用更严格的正则化方案，如梯度裁剪、L2 范数正则化或丢弃法，它可能会更好。使用 TensorFlow 添加它们相当简单，留给读者作为练习。

# 交互式对话示例

我们还可以以交互模式运行我们训练好的聊天机器人，与其实时对话：

```python
chatbot.interactive_mode()
```

我们可以通过在提示符`==>`出现时输入文本来与聊天机器人交互：

```
==> good morning
hello what can i help you with today
==> i'd like to book a table for eight
i'm on it
==>
any preference on a type of cuisine
==> with italian cuisine
```



**应该在哪里**

==&gt; 在孟买

**您想寻找什么价位的餐厅**

==&gt; 我想找一家中等价位的餐厅 **好的，让我为您查找一些选项** ==&gt;

**api_call italian bombay eight moderate**

==&gt; 改为便宜价位可以吗 **当然，还有其他需要更新的吗**

==&gt; 实际上我更倾向于在伦敦 **当然，还有其他需要更新的吗**

==&gt; 没有了

**好的，让我为您查找一些选项** ==&gt;

**api_call italian london eight cheap**

==&gt;

.

.

.

通过尝试各种类型的交互，我们可以看到，我们简单的记忆网络已经学会了对大多数问题产生适当的回答，但在处理专有名词或命名实体（如餐厅以及存储在知识库中的相关事实）时可能会出错。处理此类实体本身就可以被视为一个研究方向，自然语言处理研究的许多子领域需要协同合作，才能构建出可部署到真实场景的聊天机器人。

### 关于记忆网络及相关研究的文献

对于更有好奇心的读者，这里列出了一些介绍与记忆网络相关或受其启发的新思想和架构的论文，用于自然语言理解：

**标题**

**动态记忆网络**（**DMNs**）和**动态描述**

由 Salesforce Research 在 Facebook 的记忆网络推出后不久提出，DMNs 使用更复杂的循环神经网络进行表示构建和情景记忆迭代。DCNs 是

**ArXiv URL**

https://arxiv.org/abs/1506.07285

https://arxiv.org/abs/1711.00106

**共注意力网络**（**DCNs**）Salesforce 最新的基于注意力的推理模型，采用了一种新颖的共注意力机制。

**神经图灵机**（**NTMs**）和**可微分神经计算机**（**DNC**）

DeepMind 的 NTMs 和 DNC 设定了更宏大的目标：制造能够读写外部存储器并执行计算机能执行的任何算法的神经网络。

https://arxiv.org/abs/1410.5401

https://www.nature.com/articles/nature20101

**序列到序列记忆网络**

微软研究院引入了一个用于对话生成的序列到序列模型，并为其添加了一个与记忆网络非常相似的记忆模块。

https://arxiv.org/pdf/1702.01932.pdf

**循环实体网络**

Facebook 最新的基于注意力的模型，能够动态构建记忆并进行推理，这与记忆网络中显式构建的方式不同。

https://arxiv.org/pdf/1612.03969.pdf

### 总结

我们快速浏览了作为自然语言理解问题的问答系统，并学习了如何为任何问答任务构建通用的记忆网络模型。接着，我们将对话建模问题视为一个问答任务，并将记忆网络扩展以训练一个目标导向的聊天机器人。

我们构建了一个简单的基于检索的聊天机器人，帮助用户根据他们的偏好预订餐厅。读者可以进一步探索的方面可能包括更复杂的注意力机制、更强大的句子表示编码器，以及使用生成模型代替检索方法。

在下一章中，我们将介绍使用编码器-解码器模型进行语言翻译，并引入更复杂的注意力机制用于序列对齐。

# 使用基于注意力的模型进行机器翻译

机器翻译系统将文本从一种语言转换为另一种语言的文本。一个这样的示例系统是谷歌翻译服务（`https://translate.google.com/`）。在本章中，我们将探讨这些系统的架构以及如何构建一个。虽然本章的重点是**神经机器翻译**（**NMT**），但我们将简要回顾传统方法，以理解机器翻译中的挑战。我们将主要关注以下主题：

- 机器翻译概述
- 神经机器翻译概述
- 开发和训练带有注意力机制的神经机器翻译模型

### 机器翻译概述

有不同类型的机器翻译方法在使用，但为了简洁起见，我们将探讨两种主要方法。一种是**统计机器翻译**（**SMT**），另一种是**神经机器翻译**（**NMT**），这也是本章的主题。我们将简要介绍这两种方法。

### 统计机器翻译

统计机器翻译将翻译模型与目标语言模型相结合，将源语言文本中的句子转换为目标语言中的句子。下图说明了这一点。翻译模型将源语言中的单词和短语映射到目标语言。语言模型捕捉了目标语言中单词跟随特定序列的可能性统计。因此，SMT 试图最大化选择作为源句子翻译的目标句子的概率。这些统计模型是从大量的源语言到目标语言的翻译语料库中推导出来的：

在 SMT 之前，机器翻译涉及由专家定义语言和句法规则来完成翻译。SMT 是自动机器翻译的一个进步，其中这些规则是从大量的双语数据中统计学习得到的。SMT 的一个主要困难是，它只能在翻译与训练语料库或领域相似的文本时表现良好。对于来自不同领域的新输入文本，SMT 可能翻译得不好。另一个缺点是，我们需要大量的双语训练数据，这对于稀有语言对来说可能很难获得。SMT 还需要为每种源语言和目标语言的翻译设置单独的专用流程。

### 使用 NLTK SMT 模型进行英语到法语的翻译

我们现在将探讨一个使用 NLTK 进行统计机器翻译的例子。我们将使用来自`https://wit3.fbk.eu/mt.php?release=2015-01`的 TED 演讲翻译作为我们的训练和测试数据集。该数据包含一些从法语翻译成英语的 TED 演讲。本例的完整代码和数据可在本书代码仓库的`Chapter10/`目录下找到。我们将使用 IBM 词法对齐模型，这是一种简单的统计翻译模型。这些模型接受源语言和目标语言之间的对齐对集合，并计算它们关联或对齐的概率。我们将使用基本的 IBM 模型 1，它执行源句子和目标句子之间的一对一对齐。因此，该模型为每个源单词生成一个目标单词，不考虑任何重排序或将一个源单词翻译成多个单词或省略单词的情况。

`nltk.translate`包提供了 IBM 对齐模型的实现。我们将首先导入这些模型，并定义一个函数来读取英语和相应的法语翻译数据：

```python
from nltk.translate.ibm1 import IBMModel1
from nltk.translate.api import AlignedSent
import dill as pickle
import random

def read_sents(filename):
    sents = []
    c=0
    with open(filename,'r') as fi:
        for li in fi:
            sents.append(li.split())
    return sents
```

`AlignedSent`类将用于在训练期间提供法语-英语对齐数据。`read_sents()`从输入文件中读取每一行，并将其转换为每个句子的标记列表。我们现在将创建对齐数据并训练模型：

```python
max_count=5000
eng_sents_all = read_sents('data/train_en_lines.txt')
fr_sents_all = read_sents('data/train_fr_lines.txt')
eng_sents = eng_sents_all[:max_count]
fr_sents = fr_sents_all[:max_count]
print("Size of english sentences: ", len(eng_sents))
print("Size of french sentences: ", len(fr_sents))
aligned_text = []
```




for i in range(len(eng_sents)):
    al_sent = AlignedSent(fr_sents[i], eng_sents[i])
    aligned_text.append(al_sent)
    print("Training smt model")

ibm_model = IBMModel1(aligned_text, 5)
print("Training complete")

我们使用大约 5,000 个句子（`max_count`）作为训练数据以加快收敛速度，尽管你可以更改此设置以在完整数据上进行训练。然后，我们将使用`AlignedSent`创建法语-英语句子对列表，用于模型训练。训练完成后，我们将查看模型在翻译任务中的表现：

```python
n_random = random.randint(0, max_count)
fr_sent = fr_sents_all[n_random]
eng_sent_actual_tr = eng_sents_all[n_random]
tr_sent = []
for w in fr_sent:
    probs = ibm_model.translation_table[w]
    if(len(probs) == 0):
        continue
    sorted_words = sorted([(k, v) for k, v in probs.items()], key=lambda x: x[1], reverse=True)
    top_word = sorted_words[1][0]
    if top_word is not None:
        tr_sent.append(top_word)
print("French sentence: ", " ".join(fr_sent))
print("Translated Eng sentence: ", " ".join(tr_sent))
print("Original translation: ", " ".join(eng_sent_actual_tr))
```

我们可以从法语句子列表中随机选取一个句子，并使用`translation_table`查找对应的英语单词。该表存储了给定法语单词与对应英语单词之间对齐的概率。我们使用这些对齐概率，选择更可能是给定法语单词翻译的英语单词。对原始句子中的所有法语单词执行此查找，以获得对应的英语短语`tr_sent`。最后，我们打印法语句子、SMT 翻译的句子和正确的翻译：

```
French sentence: On appelle ça l'accessibilit é financi ère.
Translated Eng sentence: suggests affordability. works. called called
Original translation: And it's called affordability.
```

我们可以看到，SMT 翻译可以正确翻译一些单词，例如`affordability`，但与原始翻译相比，其翻译结果并不通顺。这可以通过在整个数据集上运行训练并增加迭代次数来改进。但也应注意，我们使用了一个简单的模型，它没有考虑目标语言中的词序。更复杂的 IBM 模型，如 3、4 和 5，可以捕捉词序以及生育率（源语言单词与目标语言单词并非总是一一对应）。模型 5 使用`隐马尔可夫模型`（`HMM`）以及对齐信息来提供更好的翻译。

### 神经机器翻译

`神经机器翻译`（`NMT`）使用神经网络学习将文本从源语言翻译成目标语言。与 SMT 不同，NMT 的一个关键优势是它只需要一个模型就能端到端地将源语言翻译成目标语言。更重要的是，NMT 处理的是源文本的整个片段，而不是像 SMT 那样的块或短语。这是通过词嵌入学习上下文来实现的。因此，NMT 在翻译的同时也保留了原始文本的上下文。现在，我们将了解 NMT 中常用的一些深度学习架构。

#### 编码器-解码器网络

最常见的架构类型是编码器-解码器网络。这与我们在文本摘要章节中使用的网络类似。事实上，模型架构与我们之前使用的没有太大不同。源文本短语首先被输入编码器，编码器将其转换为一个表示该短语含义的思维向量。这个密集表示随后被输入解码器，在训练期间，还会输入目标语言中的原始翻译。它作为解码器的预处理条件，解码器根据训练时输入的原始翻译学习相应的翻译。

下图展示了 Luong 等人在论文《*Effective Approaches to Attention-Based Neural Machine Translation*》中描述的编码器-解码器网络。

在此图中，翻译是从源语言文本（英语）到目标语言文本（法语）：

![](img/Image00094.jpg)

编码器和解码器的常见选择是 RNN，因为输入和输出都具有序列特性。通常使用 LSTM 或 GRU，它们可以捕捉源文本和目标文本中的长期关联。编码器 RNN 逐词读取源语言短语并生成最终状态。这个最终状态以压缩向量表示的形式封装了短语的含义。通过将这个向量表示作为解码器的初始状态与目标短语一起输入，解码器学习翻译。

在推理过程中，编码器使用从源语言短语获得的解码器最终状态的压缩表示，逐词输出目标语言中的短语。在上图中，嵌入层将单词转换为密集表示，然后由解码器将其转换为目标词汇表中所有单词的投影。最终的翻译单词根据 softmax 概率从投影中选取。

#### 带注意力的编码器-解码器

上一节描述的编码器-解码器架构有一个主要缺点。由于编码器的最终状态是固定长度的，这可能导致信息丢失。虽然这对于短语来说可能不是问题，但对于较长的源语言输入，编码器可能无法捕捉长期依赖关系。这导致解码器无法输出良好的翻译。为了克服这个问题，Bahdanau 等人在其论文《*Neural Machine Translation by Jointly Learning to Align and Translate*》中引入了注意力机制。下图是该论文中架构的示意图：

![](img/Image00095.jpg)

注意力背后的主要思想是在学习翻译时，关注或聚焦于输入源文本的重要部分。注意力机制实际上通过训练过程中学习到的权重，在输入源文本和目标文本之间建立了快捷连接。这些连接增强了解码器翻译输入中较长短语的能力，从而带来更准确的翻译。

#### 使用注意力的法语到英语 NMT

在本节中，我们将使用与 SMT 中相同的数据集。我们将基于注意力机制构建网络。你还会发现，该网络与文本摘要章节中描述的架构相似。此示例的完整 Python 笔记本可在本书代码仓库的`Chapter10/02_example.ipynb`中找到。

### 数据准备

首先，我们将读取源文本和目标文本，它们分别是法语和英语：

```python
frdata = []
endata = []
with open('data/train_fr_lines.txt') as frfile:
    for li in frfile:
        frdata.append(li)
with open('data/train_en_lines.txt') as enfile:
    for li in enfile:
        endata.append(li)
mtdata = pd.DataFrame({'FR': frdata, 'EN': endata})
mtdata['FR_len'] = mtdata['FR'].apply(lambda x: len(x.split(' ')))
mtdata['EN_len'] = mtdata['EN'].apply(lambda x: len(x.split(' ')))
print(mtdata['FR'].head(2).values)
print(mtdata['EN'].head(2).values)
```

输出：

```
['Voici Bill Lange. Je suis Dave Gallo.\n'
 'Nous allons vous raconter quelques histoires de la mer en
vid éo.\n']
["This is Bill Lange. I'm Dave Gallo.\n"
 "And we're going to tell you some stories from the sea here in video.\n"]
```

由于我们将使用预训练的嵌入向量，我们将首先加载它们以创建一个单词到嵌入的字典索引，该索引将用于准备训练的输入文本数据：

```python
def build_word_vector_matrix(vector_file):
    embedding_index = {}
    with codecs.open(vector_file, 'r', 'utf-8') as f:
```





```python
for i, line in enumerate(f):
    sr = line.split()
    word = sr[0]
    embedding = np.asarray(sr[1:], dtype='float32')
    embedding_index[word] = embedding
return embedding_index

embeddings_index = build_word_vector_matrix('glove.6B.50d.txt')
```

由于编码器和解码器的输入是单词标识符，我们将创建单词到 ID 和 ID 到单词的映射，这些映射将在后续的训练和推理过程中使用。在训练时，我们将使用单词到 ID 的映射。ID 到单词的映射则用于在推理过程中获取翻译后的文本：

```python
def build_word2id_mapping(word_counts_dict):
    word2int = {}
    count_threshold = 20
    value = 0
    for word, count in word_counts_dict.items():
        if count >= count_threshold or word in embeddings_index:
            word2int[word] = value
            value += 1
    special_codes = [TOKEN_UNK, TOKEN_PAD, TOKEN_EOS, TOKEN_GO]
    for code in special_codes:
        word2int[code] = len(word2int)
    int2word = {}
    for word, value in word2int.items():
        int2word[value] = word
    return word2int, int2word
```

这将把输入单词和特殊标记 `TOKEN_UNK`、`TOKEN_PAD`、`TOKEN_EOS` 和 `TOKEN_GO` 转换为相应的数字标识符。它们分别被定义为字符串 `UNK`、`PAD`、`EOS` 和 `GO`。我们将对英文和法文文本都应用 `build_word2id_mapping()` 和 `build_embeddings()` 函数。请注意，我们只使用出现频率超过 `count_threshold` 的单词，该阈值在前面的代码中设置为 20：

```python
fr_word2int, fr_int2word = build_word2id_mapping(word_counts_dict_fr)
en_word2int, en_int2word = build_word2id_mapping(word_counts_dict_en)
fr_embeddings_matrix = build_embeddings(fr_word2int)
en_embeddings_matrix = build_embeddings(en_word2int)

print("Length of french word embeddings: ", len(fr_embeddings_matrix))
print("Length of english word embeddings: ", len(en_embeddings_matrix))
```

输出：

```
Length of french word embeddings: 19708
Length of english word embeddings: 39614
```

接下来，我们将定义一个函数，将源语言和目标语言的短语转换为数字标识符：

```python
def convert_sentence_to_ids(text, word2int, eos=False):
    wordints = []
    word_count = 0
    for sentence in text:
        sentence2ints = []
        for word in sentence.split():
            word_count += 1
            if word in word2int:
                sentence2ints.append(word2int[word])
            else:
                sentence2ints.append(word2int[TOKEN_UNK])
        if eos:
            sentence2ints.append(word2int[TOKEN_EOS])
        wordints.append(sentence2ints)
    return wordints, word_count
```

像之前一样，我们将对源文本和目标文本应用 `convert_sentence_to_ids()` 函数：

```python
id_fr, word_count_fr = convert_sentence_to_ids(mtdata_fr, fr_word2int)
id_en, word_count_en = convert_sentence_to_ids(mtdata_en, en_word2int, eos=True)
```

由于包含许多未知单词或标记的句子/短语对训练没有用处，我们将它们从数据集中移除：

```python
en_filtered = []
fr_filtered = []
max_en_length = int(mtdata.EN_len.max())
max_fr_length = int(mtdata.FR_len.max())
min_length = 4
unknown_token_en_limit = 10
unknown_token_fr_limit = 10

for count, text in enumerate(id_en):
    unknown_token_en = unknown_tokens(id_en[count], en_word2int)
    unknown_token_fr = unknown_tokens(id_fr[count], fr_word2int)
    en_len = len(id_en[count])
    fr_len = len(id_fr[count])
    if( (unknown_token_en > unknown_token_en_limit)
        or (unknown_token_fr > unknown_token_fr_limit)
        or (en_len < min_length)
        or (fr_len < min_length) ):
        continue
    fr_filtered.append(id_fr[count])
    en_filtered.append(id_en[count])

print("Length of filtered french/english sentences: ", len(fr_filtered), len(en_filtered))
```

输出：

```
Length of filtered french/english sentences: 200404 200404
```

请注意，我们移除了未知标记数量超过 `unknown_token_en_limit` 或 `unknown_token_fr_limit` 的句子，该限制在代码中设置为 10。同样，我们也移除了长度短于 4 个单词的句子。

### 编码器网络

我们现在将构建编码器网络，对概述部分描述的原始架构进行轻微修改。我们将使用双向 RNN 代替单向 RNN，从而同时捕捉输入中的前向和后向依赖关系：

```python
def get_rnn_cell(rnn_cell_size, dropout_prob):
    rnn_c = GRUCell(rnn_cell_size)
    rnn_c = DropoutWrapper(rnn_c, input_keep_prob=dropout_prob)
    return rnn_c

def encoding_layer(rnn_cell_size, sequence_len, n_layers, rnn_inputs, dropout_prob):
    for l in range(n_layers):
        with tf.variable_scope('encoding_l_{}'.format(l)):
            rnn_fw = get_rnn_cell(rnn_cell_size, dropout_prob)
            rnn_bw = get_rnn_cell(rnn_cell_size, dropout_prob)
            encoding_output, encoding_state = tf.nn.bidirectional_dynamic_rnn(rnn_fw, rnn_bw, rnn_inputs, sequence_len, dtype=tf.float32)
            encoding_output = tf.concat(encoding_output, 2)
    return encoding_output, encoding_state
```

我们使用 GRU 作为 RNN 的循环单元。`rnn_inputs` 编码器的输入将是输入句子的嵌入向量。`encoding_layer` 函数的其他参数是单元大小、序列长度和 dropout 概率。我们稍后会将序列长度设置为等于法文文本的最大长度。

请注意，我们连接了前向和后向 RNN 的编码输出。我们还使用了 `DropoutWrapper` 在编码层中引入 dropout。

### 解码器网络

解码器网络也是使用 **门控循环单元** (**GRU**) 单元创建的。`decoding_layer` 函数以编码器的输出和英文文本的单词嵌入作为输入。它产生一个大小等于英文文本词汇表大小的输出投影向量：

```python
def decoding_layer(decoding_embed_inp, embeddings, encoding_op, encoding_st, v_size, fr_len, en_len, max_en_len, rnn_cell_size, word2int, dropout_prob, batch_size, n_layers):
    for l in range(n_layers):
        with tf.variable_scope('dec_rnn_layer_{}'.format(l)):
            gru = tf.contrib.rnn.GRUCell(rnn_len)
            decoding_cell = tf.contrib.rnn.DropoutWrapper(gru, input_keep_prob=dropout_prob)
            out_l = Dense(v_size, kernel_initializer=tf.truncated_normal_initializer(mean=0.0, stddev=0.1))
            attention = BahdanauAttention(rnn_cell_size, encoding_op, fr_len, normalize=False, name='BahdanauAttention')
            decoding_cell = AttentionWrapper(decoding_cell, attention, rnn_len)
            attention_zero_state = decoding_cell.zero_state(batch_size, tf.float32)
            attention_zero_state = attention_zero_state.clone(cell_state=encoding_st[0])
    with tf.variable_scope("decoding_layer"):
        logits_tr = training_decoding_layer(decoding_embed_inp, en_len, decoding_cell, attention_zero_state, out_l, v_size, max_en_len)
    with tf.variable_scope("decoding_layer", reuse=True):
        logits_inf = inference_decoding_layer(embeddings, word2int[TOKEN_GO], word2int[TOKEN_EOS], decoding_cell, attention_zero_state, out_l, max_en_len, batch_size)
    return logits_tr, logits_inf
```

我们也在解码器中使用了 `DropoutWrapper` 来引入 dropout。`Dense` 层用于投影向量，而 `BahdanauAttention` 与 `AttentionWrapper` 一起用于捕捉编码器输出和解码器之间的注意力。请注意，我们在训练和推理时使用了不同的解码机制：

```python
def training_decoding_layer(decoding_embed_input, en_len, decoding_cell, initial_state, op_layer, v_size, max_en_len):
    helper = TrainingHelper(inputs=decoding_embed_input, sequence_length=en_len, time_major=False)
    dec = BasicDecoder(decoding_cell, helper, initial_state, op_layer)
    logits, _, _ = dynamic_decode(dec, output_time_major=False, impute_finished=True, maximum_iterations=max_en_len)
    return logits
```

在训练期间，我们使用 TensorFlow seq2seq 包中的标准 `TrainingHelper`，而在推理期间，我们使用 `GreedyEmbeddingHelper`：

```python
def inference_decoding_layer(embeddings, start_token, end_token, decoding_cell, initial_state, op_layer, max_en_len, batch_size):
    start_tokens = tf.tile(tf.constant([start_token], dtype=tf.int32), [batch_size], name='start_tokens')
```





`inf_helper` = `GreedyEmbeddingHelper(embeddings, start_tokens, end_token)`

`inf_decoder` = `BasicDecoder(decoding_cell, inf_helper, initial_state, op_layer)`

`inf_logits`, _, _ = `dynamic_decode(inf_decoder, output_time_major=False, impute_finished=True, maximum_iterations=max_en_len)`

return `inf_logits`

`GreedyEmbeddingHelper` 从编码器输出的投影向量中选择概率最大的单词。

## 序列到序列模型

现在我们将编码器和解码器组合起来，创建序列到序列模型：

```python
def seq2seq_model(input_data, target_en_data, dropout_prob, fr_len, en_len, max_en_len,
                  v_size, rnn_cell_size, n_layers, word2int_en, batch_size):
    input_word_embeddings = tf.Variable(fr_embeddings_matrix, name="input_word_embeddings")
    encoding_embed_input = tf.nn.embedding_lookup(input_word_embeddings, input_data)
    encoding_op, encoding_st = encoding_layer(rnn_cell_size, fr_len, n_layers, encoding_embed_input, dropout_prob)
    decoding_input = process_encoding_input(target_en_data, word2int_en, batch_size)
    decoding_embed_input = tf.nn.embedding_lookup(en_embeddings_matrix, decoding_input)
    tr_logits, inf_logits = decoding_layer(decoding_embed_input, en_embeddings_matrix,
                                           encoding_op, encoding_st, v_size, fr_len, en_len, max_en_len,
                                           rnn_cell_size, word2int_en, dropout_prob, batch_size, n_layers)
    return tr_logits, inf_logits
```

`seq2seq_model` 函数将源文本嵌入、编码器和解码器组合起来，并输出对数几率。输入是法语文本嵌入 `fr_embeddings_matrix`。编码器和解码器层使用之前定义的函数创建。

## 构建计算图

现在我们将之前创建的所有独立组件组合起来，构建完整的计算图：

```python
train_graph = tf.Graph()
with train_graph.as_default():
    input_data, targets, learning_rate, dropout_probs, en_len, max_en_len, fr_len = model_inputs()
    logits_tr, logits_inf = seq2seq_model(tf.reverse(input_data, [1]), targets, dropout_probs,
                                          fr_len, en_len, max_en_len,
                                          len(en_word2int)+1, rnn_len, n_layers, en_word2int, batch_size)
    logits_tr = tf.identity(logits_tr.rnn_output, 'logits_tr')
    logits_inf = tf.identity(logits_inf.sample_id, name='predictions')
    seq_masks = tf.sequence_mask(en_len, max_en_len, dtype=tf.float32, name='masks')
    with tf.name_scope("optimizer"):
        tr_cost = sequence_loss(logits_tr, targets, seq_masks)
        optimizer = tf.train.AdamOptimizer(learning_rate)
        gradients = optimizer.compute_gradients(tr_cost)
        capped_gradients = [(tf.clip_by_value(gradient, -5., 5.), var)
                            for gradient, var in gradients
                            if gradient is not None]
        train_op = optimizer.apply_gradients(capped_gradients)
        tf.summary.scalar("cost", tr_cost)
    print("Graph created.")
```

我们首先使用 `seq2seq_model` 函数创建带有注意力机制的编码器-解码器网络。我们使用 `seq2seq` TensorFlow 库的 `sequence_loss` 函数，根据输出的对数几率值计算损失。我们还在损失计算中屏蔽了填充部分。最后，我们使用 `AdamOptimizer` 作为损失函数的优化器。

## 训练

现在我们将在法语句子及其对应的英语翻译上训练我们的网络。在此之前，我们先看一下输出训练批次的函数：

```python
def get_batches(en_text, fr_text, batch_size):
    for batch_idx in range(0, len(fr_text)//batch_size):
        start_idx = batch_idx * batch_size
        en_batch = en_text[start_idx:start_idx + batch_size]
        fr_batch = fr_text[start_idx:start_idx + batch_size]
        pad_en_batch = np.array(pad_sentences(en_batch, en_word2int))
        pad_fr_batch = np.array(pad_sentences(fr_batch, fr_word2int))
        pad_en_lens = []
        for en_b in pad_en_batch:
            pad_en_lens.append(len(en_b))
        pad_fr_lens = []
        for fr_b in pad_fr_batch:
            pad_fr_lens.append(len(fr_b))
        yield pad_en_batch, pad_fr_batch, pad_en_lens, pad_fr_lens
```

`get_batches` 函数返回大小为 `batch_size` 的法语和英语句子批次。它还使用填充标记对句子进行填充。这使得所有句子的长度都等于批次中的最大长度。现在我们来看训练循环：

```python
min_learning_rate = 0.0006
display_step = 20
stop_early_count = 0
stop_early_max_count = 3
per_epoch = 3
update_loss = 0
batch_loss = 0
summary_update_loss = []
en_train = en_filtered[0:30000]
fr_train = fr_filtered[0:30000]
update_check = (len(fr_train)//batch_size//per_epoch)
checkpoint = logs_path + 'best_so_far_model.ckpt'

with tf.Session(graph=train_graph) as sess:
    tf_summary_writer = tf.summary.FileWriter(logs_path, graph=train_graph)
    merged_summary_op = tf.summary.merge_all()
    sess.run(tf.global_variables_initializer())
    for epoch_i in range(1, epochs+1):
        update_loss = 0
        batch_loss = 0
        for batch_i, (en_batch, fr_batch, en_text_len, fr_text_len) in enumerate(
                get_batches(en_train, fr_train, batch_size)):
            before = time.time()
            _, loss, summary = sess.run([train_op, tr_cost, merged_summary_op],
                                        {input_data: fr_batch,
                                         targets: en_batch,
                                         learning_rate: lr,
                                         en_len: en_text_len,
                                         fr_len: fr_text_len,
                                         dropout_probs: dr_prob})
            batch_loss += loss
            update_loss += loss
            after = time.time()
            batch_time = after - before
            tf_summary_writer.add_summary(summary, epoch_i * batch_size + batch_i)
            if batch_i % display_step == 0 and batch_i > 0:
                print('Epoch {:>3}/{} Batch {:>4}/{} Batch Loss: {:>6.3f}, seconds: {:>4.2f}'.format(
                    epoch_i, epochs, batch_i,
                    len(fr_filtered) // batch_size, batch_loss / display_step,
                    batch_time*display_step))
                batch_loss = 0
            if batch_i % update_check == 0 and batch_i > 0:
                print("Average loss:", round(update_loss/update_check, 3))
                summary_update_loss.append(update_loss)
                if update_loss <= min(summary_update_loss):
                    print('Saving model')
                    stop_early_count = 0
                    saver = tf.train.Saver()
                    saver.save(sess, checkpoint)
                else:
                    print("No Improvement.")
                    stop_early_count += 1
                if stop_early_count == stop_early_max_count:
                    break
                update_loss = 0
        if stop_early_count == stop_early_max_count:
            print("Stopping Training.")
            break
```

输出：

```
Epoch 5/20 Batch 440/3131 Batch Loss: 1.038, seconds: 170.97
Epoch 5/20 Batch 460/3131 Batch Loss: 1.154, seconds: 147.05
Average loss: 1.139
Saving model
```

代码的主要部分是训练循环，我们在这里获取批次数据并将其输入网络，跟踪损失，并在损失有所改善时保存模型。如果损失在 `stop_early_max_count` 次迭代内没有改善，训练就会终止。我们发现平均损失从 6.49 降低到了大约 1.139。

请注意，这个值每次运行可能会有所不同。完整的输出请参考笔记本。

## 推理

我们将从检查点文件加载模型，并在样本数据集上测试翻译：

```python
with tf.Session(graph=loaded_graph) as sess:
    loader = tf.train.import_meta_graph(checkpoint + '.meta')
    loader.restore(sess, checkpoint)
    input_data = loaded_graph.get_tensor_by_name('input_data:0')
    logits = loaded_graph.get_tensor_by_name('predictions:0')
    fr_length = loaded_graph.get_tensor_by_name('fr_len:0')
    en_length = loaded_graph.get_tensor_by_name('en_len:0')
    dropout_prob = loaded_graph.get_tensor_by_name('dropout_probs:0')
    result_logits = sess.run(logits, {input_data: [fr_text]*batch_size,
                                      en_length: [len(fr_text)],
                                      fr_length: [len(fr_text)]*batch_size,
                                      dropout_prob: 1.0})[0]
    pad = en_word2int[TOKEN_PAD]
    print('\nFrench Text')
    print(' Word Ids: {}'.format([i for i in fr_text]))
    print(' Input Words: {}'.format(" ".join([fr_int2word[i] for i in fr_text])))
    print('\nEnglish Text')
    print(' Word Ids: {}'.format([i for i in result_logits if i != pad]))
    print(' Response Words: {}'.format(" ".join([en_int2word[i] for i in result_logits if i != pad])))
    print(' Ground Truth: {}'.format(" ".join([en_int2word[i] for i in en_filtered[random]])))
```

我们将加载输入和输出预测张量，以便在测试数据上运行计算图。以下是我们模型输出的一些翻译结果：

### 未见过的测试数据

法语文本





词元 ID：[119, 67, 1003, 699, 11, 192, 13740]

输入词元：C'est environ 100 millions de ces plan ètes.

英文文本

词元 ID：[119, 61, 1004, 2467, 21, 193, 17860]

响应词元：It's about 100 million of these planets.

标准答案：It's about 100 million such planets. &lt;EOS&gt;

法语文本

词元 ID：[1255, 34, 21, 1263, 147, 1591, 609, 111, 1466, 3388, 21, 12253, 21, 22, 1673, 816]

输入词元：Qu'est-ce que les gens ont voulu donner au premier groupe, les 20% les plus pauvres ?

英文文本

词元 ID：[320, 227, 227, 1511, 8, 636, 77, 14, 257, 2010, 14, 5433, 21, 14, 5433, 39610]

响应词元：What guys guys wanted to give at the first group, the poorest of the poorest &lt;UNK&gt;

标准答案：What did people want to give to the first group, the bottom 20 &lt;UNK&gt; &lt;EOS&gt;INFO:tensorflow:Restoring parameters from `/tmp/models/best_so_far_model.ckpt`

法语文本

词元 ID：[31, 14982, 972, 33, 1043, 111, 2822, 131, 162, 4136, 11, 388, 94, 34, 7, 7499, 119, 413, 2973]

输入词元：La 2e étape est d'apprendre au chien à avoir envie de faire ce que vous voulez. C'est tr ès simple.

英文文本

词元 ID：[34, 1560, 989, 1, 793, 8, 96, 8, 391, 8, 391, 99, 132, 128, 2938, 39612]

响应词元：The second step is learning to have to do to do what you're familiar simple. &lt;EOS&gt;

标准答案：So the second stage in training is to teach the dog to want to do what we want him to do, and this is very easy. &lt;EOS&gt;

法语文本

词元 ID：[722, 4957, 873, 974, 6186, 24, 718, 816, 19704, 125, 1001, 375, 977]

输入词元：J'ai r épondu : « Bien, et pourquoi ? &lt;UNK&gt; un peu plus. » 英文文本

词元 ID：[52, 153, 2773, 29, 744, 897, 1609, 136, 215, 3141, 1111, 1124, 39610]

响应词元：I said, "Well, and why what? let's a little bit more more. &lt;UNK&gt;

标准答案：And I said, "Well, why? Tell me a little bit about it." &lt;EOS&gt;

我们可以观察到，尽管网络在训练期间未见过第一个示例短语，但其中一些翻译与之非常接近。我们还将测试一些训练数据：

## 训练数据

### 法语文本

词元 ID：[422, 53, 1668, 277, 29, 378, 19704, 131, 1937, 4373, 4374, 218, 369, 538, 204, 157, 396, 704, 1791, 817, 34, 129, 87, 2172, 704, 1791, 87, 2172, 704, 3681]

输入词元：Donc pour moi, c'est une chose &lt;UNK&gt; à faire, d'essayer d'atteindre l'autre c ôt é avant qu'il ne soit trop tard, parce que quand il sera trop tard, il sera trop tard.

### 英文文本

词元 ID：[420, 57, 1323, 83, 1, 136, 464, 39610, 8, 391, 678, 8, 566, 225, 223, 564, 564, 118, 563, 737, 4316, 178, 131, 118, 565, 737, 4317, 39612]

响应词元：So for me, this is a thing &lt;UNK&gt; to do try to start other side before before it doesn't too late, because when it will too late. &lt;EOS&gt;

标准答案：So to me, this is the courageous thing to do, to try to reach the other side before it's too late, because when it's going to be too late, it's going to be too late. &lt;EOS&gt;

### 法语文本

词元 ID：[1029, 33, 94, 625, 19704, 11, 3404, 735, 11, 19704, 131, 12, 5973, 816]

输入词元：Quel est ce besoin &lt;UNK&gt; de l'argent, puis de &lt;UNK&gt; à la philanthropie ?

### 英文文本

词元 ID：[2168, 83, 657, 21, 2853, 29, 319, 39610, 39610, 39612]

响应词元：What's this need of money, and then &lt;UNK&gt; &lt;UNK&gt; &lt;EOS&gt;

标准答案：Why the need for accumulating money, then doing &lt;UNK&gt; &lt;EOS&gt;

翻译质量与测试数据相比并无太大差异。请注意，尽管仅使用了 50%的数据进行训练，我们仍能获得不错的翻译结果。您可以使用全部数据进行训练，以获得更好的翻译效果。

## TensorBoard 可视化

我们现在将简要查看训练期间网络在 TensorBoard 中的图和损失：

![](img/Image00096.jpg) 训练期间网络的图和损失

我们可以看到，编码层和解码层分别接收源文本和目标文本的相应词嵌入。注意力机制通过记忆层权重将编码器输出与解码器耦合。您可以点击 TensorBoard 中的相应组件，以了解连接和张量维度的详细信息。我们现在来看一下训练期间代价函数的曲线图：

![](img/Image00097.jpg) 代价函数曲线图

### 总结

在本章中，我们描述了不同的常用机器翻译方法，特别关注了神经机器翻译。我们在词汇对齐模型的背景下简要描述了经典的统计机器翻译。我们展示了一个使用 NLTK 构建 SMT 对齐模型的简单示例。当我们拥有大型双语数据集时，可以使用 SMT。

此类模型的主要缺点是，它们无法很好地泛化到训练领域（或上下文*）*之外的领域。最近，深度神经网络已成为机器翻译的主流方法，主要是因为它们在产生接近人类水平的翻译方面非常有效。我们详细描述了如何使用带有注意力的 RNN 构建 NMT 模型。我们训练该模型，将法语短语从 TED 演讲的真实数据集翻译成英语。您可以使用类似的模型来解决您自己的机器翻译问题，而不仅仅是法语-英语翻译。您还可以通过使用不同的注意力机制或更深的编码器/解码器网络来改进我们开发的模型。

# 使用 DeepSpeech 进行语音识别

语音识别是机器或计算机将口语转换为文本的任务。一个很好的例子是 Google Docs 中的语音输入功能，它可以在您说话时将语音转换为文本。在本章中，我们将探讨如何使用深度学习模型构建此类系统。具体来说，我们将重点使用**循环神经网络**（**RNN**）模型，因为它们在实践中被证明对语音识别非常有效。这是因为 RNN 可以捕获语音数据中的时间依赖性，这对于将其转换为文本的任务非常重要。

以下是本章将涵盖的主题概述：![](img/Image00001.gif)

语音识别概述

![](img/Image00001.gif)

用于孤立词识别的 RNN 模型

![](img/Image00001.gif)

使用 DeepSpeech 模型进行连续语音识别

### 语音识别概述

语音识别是一项复杂的任务，因为它必须考虑数据中的多种变异来源。其中一些是说话者、词汇量大小、环境噪音、口音、说话者特征等方面的变异。例如，一个人说 *apple* 这个词的速度可能比另一个人快得多，而另一个人可能说得更慢，像 *app........le* 。

在这两种情况下，语音识别系统都应该输出单词 *apple* 。语音识别最常用的方法是使用**隐马尔可夫模型**（**HMM**），因为语音数据可以被视为随机或概率过程，并且在短时间内，切片可以被认为是时间独立的。HMM 模型可以在代表音素或单词的语音数据短切片上进行训练。然后，它可以预测下一个音素或单词，这些音素或单词可以组合在一起形成语音文本。




语音识别可进一步分为孤立词识别和连续语音识别。孤立词识别指的是转录发音清晰、边界分明的单个词语。另一方面，连续语音识别指的是我们日常说话时连续的词语流。显然，前者比后者更容易处理。孤立词通常发音清晰，边界易于识别，而连续语音在发音、停顿和词间依赖关系上可能存在大量变化。隐马尔可夫模型（HMM）已在这两类任务上应用了一段时间。HMM 模型假设语音数据具有特定结构，并且可以在较少数据上进行训练。最近使用双向长短期记忆网络（BiLSTMs）的模型可以进行端到端的语音识别，无需对数据结构做任何假设。该网络既能学习数据中的特征，也能捕捉时间依赖关系。一个简单的规则是：如果我们拥有更多数据，那么使用神经网络模型可能比 HMM 效果更好。接下来，我们将探讨如何构建用于孤立词识别的简单模型。

## 构建用于语音识别的 RNN 模型

我们将使用来自 `https://github.com/Jakobovski/free-spoken-digit-dataset/tree/master/recordings` 的免费语音数字音频数据集来构建基础模型。请将数据下载到您系统上的任意目录。在示例代码中，请将引用 `.wav` 文件的路径替换为您复制数据的实际路径。

请注意，我们已将数据划分为包含 1,470 个文件的训练集和包含 30 个文件的测试集。

在深入模型细节之前，我们先看看如何为训练准备数据。实践中最常用的预处理步骤是将原始音频数据转换为其频谱。频谱或功率谱就像是数据的指纹，它将原始音频分解为组成部分或频率。这种表示有助于识别信号中哪些频率（高音或低音）在功率或能量上占主导地位。现在，我们将探讨如何提取这种频率或功率谱表示。

## 音频信号表示

现在，让我们看看如何从语音数字数据集中提取频谱。该数据集包含以 `.wav` 文件形式录制的数字语音。我们将使用常用于音频数据分析的 `librosa` 库。首先，我们需要使用以下命令安装该库：

```
pip install librosa
```

有关安装此库的其他方法，您可以查看 `https://github.com/librosa/librosa`。我们将使用音频信号的梅尔频率倒谱系数（MFCC）特征。MFCC 是一种从信号的短时帧中获得的功率谱。其主要假设是，对于 20 毫秒到 40 毫秒量级的短时长，频谱变化不大。因此，信号被切分成这些短时间段，并为每个片段计算频谱。幸运的是，我们不必担心这些细节，因为 `librosa` 库可以为我们处理。我们使用以下函数来提取 MFCC 特征：

```python
def get_mfcc_features(fpath):
    raw_w, sampling_rate = librosa.load(fpath, mono=True)
    mfcc_features = librosa.feature.mfcc(raw_w, sampling_rate)
    if(mfcc_features.shape[1] > utterance_length):
        mfcc_features = mfcc_features[:, 0:utterance_length]
    else:
        mfcc_features = np.pad(mfcc_features, ((0, 0), (0, utterance_length - mfcc_features.shape[1])),
                               mode='constant', constant_values=0)
    return mfcc_features
```

`librosa.load` 函数加载 `.wav` 文件，输出原始波形数据 `raw_w` 和采样率 `sampling_rate`。通过在原始数据上调用 `librosa.feature.mfcc` 函数来获取 MFCC 特征。请注意，我们还将特征大小截断到代码中设置为 35 的 `utterance_length`。这是根据数字数据集中语音的平均长度设定的。如果需要，您可以尝试更高的值。更多详细信息，请查看本书代码仓库中 `Chapter11/01_example.ipynb` 下的 Jupyter Notebook。现在，我们将打印特征的形状并绘制它，以查看功率谱的样子：

```python
import matplotlib.pyplot as plt
import librosa.display
%matplotlib inline

mfcc_features = get_mfcc_features('../../speech_dset/recordings/train/5_theo_45.wav')
plt.figure(figsize=(10, 6))
plt.subplot(2, 1, 1)
librosa.display.specshow(mfcc_features, x_axis='time')
print("Feature shape: ", mfcc_features.shape)
print("Features: ", mfcc_features[:, 0])
```

输出：

```
Feature shape: (20, 35)
Features: [-5.16464322e+02  2.18720111e+02 -9.43628435e+01  1.63510496e+01
  2.09937445e+01 -4.38791200e+01  1.94267052e+01 -9.41531735e-02
 -2.99960992e+01  1.39727129e+01  6.60561909e-01 -1.14758965e+01
  3.13688180e+00 -1.34556070e+01 -1.43686686e+00  1.17119580e+01
 -1.54499037e+01 -1.13105764e+01  2.53027299e+00 -1.35725427e+01]
```

我们可以看到，频谱（此处为数字“五”的语音）由音频信号的 35 个时间切片的 20 个特征（librosa 默认值）组成。我们还可以看到第一个时间切片的 MFCC 特征值。现在，我们将可视化 MFCC 特征：

![](img/Image00098.jpg)

上图中趋向红色（深灰色）的区域表示 MFCC 系数的值较大，而趋向蓝色（浅灰色）的区域表示值较小。现在，我们将构建一个简单的模型来识别音频数据中的数字。

## 用于语音数字识别的 LSTM 模型

为简单起见，本例我们将使用 `tflearn` 包。可以使用以下命令安装 `tflearn` 包：

```
pip install tflearn
```

我们将定义读取 `.wav` 文件并为批量训练准备数据的函数：

```python
def get_batch_mfcc(fpath, batch_size=256):
    ft_batch = []
    labels_batch = []
    files = os.listdir(fpath)
    while True:
        print("Total %d files" % len(files))
        random.shuffle(files)
        for fname in files:
            if not fname.endswith(".wav"):
                continue
            mfcc_features = get_mfcc_features(fpath + fname)
            label = np.eye(10)[int(fname[0])]
            labels_batch.append(label)
            ft_batch.append(mfcc_features)
            if len(ft_batch) >= batch_size:
                yield ft_batch, labels_batch
                ft_batch = []
                labels_batch = []
```

在 `get_batch_mfcc` 函数中，我们读取 `.wav` 文件，并使用前面定义的 `get_mfcc_features` 函数提取 MFCC 特征。标签是针对从零到九的 10 个数字进行的独热编码。然后，该函数默认以 256 个为一批返回数据。接下来，我们将定义 **长短期记忆**（**LSTM**）模型：

```python
train_batch = get_batch_mfcc('../../speech_dset/recordings/train/')
sp_network = tflearn.input_data([None, audio_features, utterance_length])
sp_network = tflearn.lstm(sp_network, 128*4, dropout=0.5)
sp_network = tflearn.fully_connected(sp_network, ndigits, activation='softmax')
sp_network = tflearn.regression(sp_network, optimizer='adam', learning_rate=lr, loss='categorical_crossentropy')
sp_model = tflearn.DNN(sp_network, tensorboard_verbose=0)

while iterations_train > 0:
    X_tr, y_tr = next(train_batch)
    X_test, y_test = next(train_batch)
    sp_model.fit(X_tr, y_tr, n_epoch=10, validation_set=(X_test, y_test), show_metric=True, batch_size=bsize)
    iterations_train -= 1

sp_model.save("/tmp/speech_recognition.lstm")
```

该模型主要由一个 LSTM 层和一个全连接层组成。我们使用分类交叉熵作为损失函数，并采用 Adam 优化器。模型在来自 `get_batch_mfcc` 函数的批量输入上进行训练。经过 300 个训练周期后，我们得到以下输出：

```
Training Step: 1199  | total loss: 0.45749 | time: 0.617s
| Adam | epoch: 300 | loss: 0.45749 - acc: 0.8975 -- iter: 192/256
```

现在，我们将对测试集中的一个音频文件进行预测。该测试音频是数字“4”的语音：




`sp_model.load('/tmp/speech_recognition.lstm')`

`mfcc_features = get_mfcc_features('../../speech_dset/recordings/test/4_jackson_40.wav')`

`mfcc_features = mfcc_features.reshape((1,mfcc_features.shape[0],mfcc_features.shape[1]))`

`prediction_digit = sp_model.predict(mfcc_features)`

`print(prediction_digit)`

`print("Digit predicted: ", np.argmax(prediction_digit))`

输出：

```
INFO:tensorflow:Restoring parameters from /tmp/speech_recognition.lstm [[2.3709694e-03 5.1581711e-03 7.8898791e-04 1.9530311e-03 9.8459840e01 1.1394228e-03 3.0317350e-04 1.8992715e-03 1.6027489e-03 1.8592674e04]]

预测的数字：4
```

我们加载训练好的模型，并获取测试音频文件的特征。从输出可以看出，模型成功预测出了正确的数字。我们还可以看到 10 个数字的预测概率。接下来，我们将探讨如何在 TensorBoard 中进行模型可视化。

## TensorBoard 可视化

我们将首先查看训练过程中的准确率和损失。启动 TensorBoard，并指向日志目录`/tmp/tflearn_logs`（这是 tflearn 的默认目录）：

![](img/Image00099.jpg)

我们发现验证集和训练集的损失都随着时间步的增加而下降。请注意，我们使用的验证集与训练集相同，这只是一个快速的变通方法。你可以像我们为测试集所做的那样，从原始数据中单独划分出一个验证集。接下来，我们将在 TensorBoard 中查看模型的图，如下图所示：

![](img/Image00100.jpg) TensorBoard 中的模型图

如前所述，我们有一个输入层，它将 MFCC 音频特征张量馈送到 LSTM 层。LSTM 的输出随后被馈送到一个全连接层，该层输出预测结果。接下来，我们将探讨如何使用 DeepSpeech 架构创建语音转文本模型。

### 使用 DeepSpeech 架构进行语音转文本

DeepSpeech 是一种端到端架构，其中深度学习取代了传统的手工设计的语音转文本算法。该模型表现良好，且不依赖于说话人适配，因为它直接从数据中学习。我们将简要了解一下 DeepSpeech 的模型架构。

**DeepSpeech 模型概述**

该模型由一系列全连接隐藏层、一个双向 RNN 以及输出端的额外隐藏层组成。前三个非循环层充当 RNN 层的预处理步骤。一个额外的改进是使用了裁剪的`修正线性单元`（`ReLUs`），以防止激活值爆炸。输入音频特征是梅尔倒谱系数，非循环层在频谱图的时间切片中接收这些特征。除了常规的时间切片外，频谱数据还经过预处理以包含过去和未来的上下文。第四层是 RNN 层，它具有前向递归和后向递归。第五层接收前向和后向递归的拼接输出，并产生一个输出，该输出被馈送到最终的 softmax 层，该层预测字符概率。下图展示了原始论文中的模型架构。有关架构的更多详细信息，您可以查看 https://arxiv.org/abs/1412.5567。下图展示了隐藏层和双向递归层（由蓝色和红色箭头表示）：

![](img/Image00101.jpg)

上图还展示了带有上下文的音频输入以及时间切片的 MFCC 特征。我们现在将探讨如何在 TensorFlow 中实现此模型。完整的 Jupyter Notebook 可以在本书代码仓库的`Chapter11/02_example.ipynb`中找到。在此之前，我们将简要了解一下用于模型训练的数据。

**语音录音数据集**

我们将使用`语言数据联盟`（`LDC`）的语音录音，该数据集可从 Kaggle 获取。您可以在 Kaggle 上使用账户从 https://www.kaggle.com/nltkdata/timitcorpus 下载该数据集。数据由不同说话者的自由语音录音组成。虽然原始数据集非常庞大（数 GB），但 Kaggle 上的数据是一个较小的子集，我们可以在合理的时间内用于训练。请注意，语音转文本需要大量的转录音频数据，可能需要数小时或数天的训练才能获得具有良好、有意义转录的模型。您可以将我们在此构建的相同模型应用于更大的数据集，以实现更好的语音转文本准确率。有关本节的完整代码，请参阅本书代码仓库中`Chapter11/02_example.ipynb`下的 Jupyter Notebook。

**预处理音频数据**

MFCC 特征的提取方式与我们之前的示例相同。此外，我们还添加了原始论文中使用的上下文：

```python
def audiofile_to_vector(audio_fname, n_mfcc_features, nctx):
    sampling_rate, raw_w = wavfile.read(audio_fname)
    mfcc_ft = mfcc(raw_w, samplerate=sampling_rate, numcep=n_mfcc_features)
    mfcc_ft = mfcc_ft[::2]
    n_strides = len(mfcc_ft)
    dummy_ctx = np.zeros((nctx, n_mfcc_features), dtype=mfcc_ft.dtype)
    mfcc_ft = np.concatenate((dummy_ctx, mfcc_ft, dummy_ctx))
    w_size = 2*nctx+1
    input_vector = np.lib.stride_tricks.as_strided(mfcc_ft,
                                                  (n_strides, w_size,
                                                   n_mfcc_features,
                                                   (mfcc_ft.strides[0],
                                                    mfcc_ft.strides[0],
                                                    mfcc_ft.strides[1])),
                                                  writeable=False)
    input_vector = np.reshape(input_vector, [n_strides, -1])
    input_vector = np.copy(input_vector)
    input_vector = (input_vector - np.mean(input_vector))/np.std(input_vector)
    return input_vector
```

我们首先读取`.wav`文件并提取 MFCC 特征`mfcc_ft`。使用 NumPy 的`as_strided`函数，在每个时间切片的前后添加一个虚拟上下文。`audiofile_to_vector`函数最终返回带有过去和未来上下文的 MFCC 特征。接下来，我们将探讨如何从数据集中提取源音频和转录文本，用于批量训练：

```python
def get_wav_trans(fpath, X, y):
    files = os.listdir(fpath)
    for fname in files:
        next_path = fpath + "/" + fname
        if os.path.isdir(next_path):
            get_wav_trans(next_path, X, y)
        else:
            if fname.endswith('wav'):
                fname_without_ext = fname.split(".")[0]
                trans_fname = fname_without_ext + ".txt"
                trans_fname_path = fpath + "/" + trans_fname
                if os.path.isfile(trans_fname_path):
                    mfcc_ft = audiofile_to_vector(next_path, n_inp, n_ctx)
                    with open(trans_fname_path, 'r') as content:
                        transcript = content.read()
                    transcript = re.sub(regexp_alphabets, ' ', transcript).strip().lower()
                    trans_lbl = get_string2label(transcript)
                    X.append(mfcc_ft)
                    y.append(trans_lbl)
```

我们递归遍历提供的路径`fpath`，以提取所有`wav`文件的 MFCC 特征。前面描述的函数`audio_file_to_vector`提取我们找到的每个`wav`文件的 MFCC 特征，并从文本文件中读取相应的转录文本。正则表达式`regexp_alphabets`从转录文本中移除非字母字符。原始文本`transcript`被传递给`get_string2label`函数，该函数将文本转换为整数标签，我们将其用作模型训练的目标标签：

```python
regexp_alphabets = "[^a-zA-Z']+"
cnt=0

def get_label(ch):
    global cnt
    label = cnt
    cnt+=1
    return label

chr2lbl = {c:get_label(c) for c in list(chars)}
lbl2chr = {chr2lbl[c]:c for c in list(chars)}

def get_string2label(strval):
    strval = strval.lower()
    idlist = []
    for c in list(strval):
        if c in chr2lbl:
            idlist.append(chr2lbl[c])
    return np.array(idlist)

def get_label2string(lblarr):
    strval = []
    for idv in lblarr:
        strval.append(lbl2chr[idv])
    return ''.join(strval)
```

`get_string2label`函数基本上将字符串转换为整数标签列表，这些标签是通过`chr2lbl`字典获得的，该字典将`a-z`的字符（另外加上空格和撇号）映射到整数值。类似地，我们使用




`get_label2string`函数用于将标签列表（通过反向映射`lbl2chr`）转换为原始字符串。接下来，我们将探讨如何创建 DeepSpeech 模型。

## 创建模型

我们将复现原始 DeepSpeech 论文中描述的完全相同的模型。如前所述，该模型包含循环层和非循环层。现在，我们来看代码中的`get_layers`函数：

```python
with tf.name_scope('Lyr1'):
    B1 = tf.get_variable(name='B1', shape=[n_h],
                         initializer=tf.random_normal_initializer(stddev=0.046875))
    H1 = tf.get_variable(name='H1', shape=[n_inp + 2*n_inp*n_ctx, n_h],
                         initializer=tf.contrib.layers.xavier_initializer(uniform=False))
    logits1 = tf.add(tf.matmul(X_batch, H1), B1)
    relu1 = tf.nn.relu(logits1)
    clipped_relu1 = tf.minimum(relu1,20.0)
    Lyr1 = tf.nn.dropout(clipped_relu1, 0.5)

with tf.name_scope('Lyr2'):
    B2 = tf.get_variable(name='B2', shape=[n_h],
                         initializer=tf.random_normal_initializer(stddev=0.046875))
    H2 = tf.get_variable(name='H2', shape=[n_h,n_h],
                         initializer=tf.random_normal_initializer(stddev=0.046875))
    logits2 = tf.add(tf.matmul(Lyr1, H2), B2)
    relu2 = tf.nn.relu(logits2)
    clipped_relu2 = tf.minimum(relu2,20.0)
    Lyr2 = tf.nn.dropout(clipped_relu2, 0.5)

with tf.name_scope('Lyr3'):
    B3 = tf.get_variable(name='B3', shape=[2*n_h],
                         initializer=tf.random_normal_initializer(stddev=0.046875))
    H3 = tf.get_variable(name='H3', shape=[n_h,2*n_h],
                         initializer=tf.random_normal_initializer(stddev=0.046875))
    logits3 = tf.add(tf.matmul(Lyr2, H3), B3)
    relu3 = tf.nn.relu(logits3)
    clipped_relu3 = tf.minimum(relu3,20.0)
    Lyr3 = tf.nn.dropout(clipped_relu3, 0.5)
```

前三个隐藏层是非循环的。参数`H1`、`H2`、`H3`和`B1`、`B2`、`B3`分别是各层的权重和偏置。各层的输出通过一个截断的 ReLU 函数，以避免激活值爆炸。前三个隐藏层也都使用了 dropout。请注意，第一个隐藏层的权重形状为`[n_inp + 2*n_ip*n_ctx, n_h]`，这与带有上下文的 MFCC 输入形状相同。在以下代码中，我们将隐藏单元数`n_h`设置为 1024，MFCC 特征数`n_inp`设置为 26，上下文`n_ctx`设置为 9。接下来，我们将查看循环层：

```python
with tf.name_scope('RNN_Lyr'):
    fw_c = tf.contrib.rnn.BasicLSTMCell(n_h, forget_bias=1.0, state_is_tuple=True,
                                        reuse=tf.get_variable_scope().reuse)
    fw_c = tf.contrib.rnn.DropoutWrapper(fw_c,
                                         input_keep_prob=0.7, output_keep_prob=0.7,seed=123)
    bw_c = tf.contrib.rnn.BasicLSTMCell(n_h,
                                        forget_bias=1.0, state_is_tuple=True,
                                        reuse=tf.get_variable_scope().reuse)
    bw_c = tf.contrib.rnn.DropoutWrapper(bw_c,input_keep_prob=0.7, output_keep_prob=0.7, seed=123)
    Lyr3 = tf.reshape(Lyr3, [-1, X_batch_shape[0], 2*n_h])
    outs, out_states = tf.nn.bidirectional_dynamic_rnn(cell_fw=fw_c, cell_bw=bw_c,
                                                       inputs=Lyr3,dtype=tf.float32,
                                                       time_major=True, sequence_length=seq_len)
    outs = tf.concat(outs, 2)
    outs = tf.reshape(outs, [-1, 2 * n_h])
```

如前所述，循环层是一个带有 dropout 的双向 LSTM。前向和后向 LSTM 的拼接输出被输入到下一个隐藏层。现在，我们来看输出端的最后两个隐藏层：

```python
with tf.name_scope('Lyr4'):
    B4 = tf.get_variable(name='B4', shape=[n_h],
                         initializer=tf.random_normal_initializer(stddev=0.046875))
    H4 = tf.get_variable(name='H4', shape=[(2 * n_h), n_h],
                         initializer=tf.random_normal_initializer(stddev=0.046875))
    logits4 = tf.add(tf.matmul(outs, H4), B4)
    relu4 = tf.nn.relu(logits4)
    clipped_relu4 = tf.minimum(relu4,20.0)
    Lyr4 = tf.nn.dropout(clipped_relu4, 0.5)

with tf.name_scope('Lyr5'):
    B5 = tf.get_variable(name='B5', shape=[n_h],
                         initializer=tf.random_normal_initializer(stddev=0.046875))
    H5 = tf.get_variable(name='H5', shape=[n_h, n_chars],
                         initializer=tf.random_normal_initializer(stddev=0.046875))
    Lyr5 = tf.add(tf.matmul(Lyr4, H5), B5)
    Lyr5 = tf.reshape(Lyr5, [-1, X_batch_shape[0], n_chars])
```

与输入端的隐藏层类似，最后两个隐藏层分别有权重和偏置`H4`、`H5`和`B4`、`B5`。第四层的输出经过 ReLU 激活并截断，同时使用了 dropout。第五层最终输出`n_chars`（字母表数量加空白符）的概率，一次输出一个字符。接下来，我们将查看损失函数和优化器的定义：

```python
def get_cost(tgts,logits,len_seq):
    loss_t = ops.ctc_ops.ctc_loss(tgts, logits, len_seq)
    loss_avg = tf.reduce_mean(loss_t)
    return loss_avg

def get_optimizer(logits,len_seq,loss_avg):
    adm_opt = tf.train.AdamOptimizer(learning_rate=plr,beta1=pb1,beta2=pb2,epsilon=peps)
    adm_opt = adm_opt.minimize(loss_avg)
    dec, prob_log = ops.ctc_ops.ctc_beam_search_decoder(logits,
                                                         len_seq, merge_repeated=False)
    return adm_opt,dec
```

我们将使用**连接时序分类**（**CTC**）损失函数，该函数在`TensorFlow`的`tensorflow.python.ctc_ops.ctc_loss`中可用。它以 logits 和目标变量作为输入来计算损失。由此，`get_costs`函数计算出平均损失。这个平均损失在`get_optimizer`函数中使用`AdamOptimizer`进行最小化。现在，我们将查看用于训练模型的批量数据馈送器：

```python
class Batch:
    def __init__(self):
        self.start_idx = 0
        self.batch_size = 10
        self.audio = []
        self.transcript = []
        get_wav_trans("../../speech_dset/timit/",self.audio,self.transcript)

    def pad_seq(self,seqs):
        seq_lens = np.asarray([len(st) for st in seqs], dtype=np.int64)
        n_s = len(seqs)
        max_seq_len = np.max(seq_lens)
        s_shape = tuple()
        for s in seqs:
            if len(s) > 0:
                s_shape = np.asarray(s).shape[1:]
                break
        seqs_trc = (np.ones((n_s, max_seq_len) + s_shape) * 0.).astype(np.float32)
        for ix, s in enumerate(seqs):
            if len(s) == 0:
                continue
            trc = s[:max_seq_len]
            trc = np.asarray(trc, dtype=np.int64)
            if trc.shape[1:] != s_shape:
                raise ValueError("ERROR in truncation shape")
            seqs_trc[ix, :len(trc)] = trc
        return seqs_trc, seq_lens

    def get_sp_tuple(self,seqs):
        ixs = []
        vals = []
        for n, s in enumerate(seqs):
            ixs.extend(zip([n] * len(s), range(len(s))))
            vals.extend(s)
        ixs = np.asarray(ixs, dtype=np.int64)
        vals = np.asarray(vals, dtype=np.int32)
        shape = np.asarray([len(seqs), ixs.max(0)[1] + 1],
                           dtype=np.int64)
        return ixs, vals, shape

    def get_next_batch(self):
        src = self.audio[self.start_idx:self.start_idx+self.batch_size]
        tgt = self.transcript[self.start_idx:self.start_idx+self.batch_size]
        self.start_idx += self.batch_size
        if(self.start_idx>len(self.audio)):
            self.start_idx=0
        src,src_len = self.pad_seq(src)
        sp_lbls = self.get_sp_tuple(tgt)
        return src, src_len, sp_lbls
```

我们利用`get_wav_trans`从`.wav`和`.txt`文件中获取所有音频（MFCC 特征）和文本转录。`get_next_batch`函数返回大小为`batch_size`的源（音频）和目标（转录）。`pad_seq`函数将 MFCC 序列填充到特定批次内的最大序列长度。类似地，`get_sp_tuple`获取目标标签的稀疏表示。现在，我们将查看训练设置：

```python
def get_model():
    input_t = tf.placeholder(tf.float32, [None, None, n_inp + (2 * n_inp * n_ctx)], name='inp')
    tgts = tf.sparse_placeholder(tf.int32, name='tgts')
    len_seq = tf.placeholder(tf.int32, [None], name='len_seq')
    logits = get_logits(input_t,tf.to_int64(len_seq))
    return input_t, tgts, len_seq, logits
```

`get_model`函数为源（MFCC 特征）、目标（转录文本标签）和序列长度创建输入占位符张量。然后，它调用`get_logits`函数，该函数又调用前面描述的`get_layers`。这个函数从而创建了模型。现在，我们将查看模型训练循环：

```python
gr = tf.Graph()
with gr.as_default():
    input_t,tgts,len_seq,logits = get_model()
    loss_avg = get_cost(tgts,logits,len_seq)
    adm_opt, dec = get_optimizer(logits,len_seq,loss_avg)
    error_rate = get_error_rates(dec,tgts)
    sess = tf.Session()
```




writer = `tf.summary.FileWriter('/tmp/models/', graph=sess.graph)`
loss_summary = `tf.summary.scalar("loss_avg", loss_avg)`
sum_op = `tf.summary.merge_all()`

init_op = `tf.global_variables_initializer()`

`sess.run(init_op)`

for ep in range(epochs):
    train_cost = 0
    label_err_rate = 0
    batch_feeder = `Batch()`
    n_batches = `np.ceil(len(batch_feeder.audio)/batch_feeder.batch_size)`
    n_batches = int(n_batches)
    st = time.time()
    for batch in range(n_batches):
        src, len_src, labels_src = batch_feeder.get_next_batch()
        data_dict = {input_t: src, tgts: labels_src, len_seq: len_src}
        batch_cost, _, summ = `sess.run([loss_avg, adm_opt, sum_op], data_dict)`
        train_cost += batch_cost * batch_feeder.batch_size
        print("Batch cost: {0}, Train cost: {1}".format(batch_cost, train_cost))
        label_err_rate += `sess.run(error_rate, feed_dict=data_dict)` * batch_feeder.batch_size
        print('Label error: {}'.format(label_err_rate))
        writer.add_summary(summ, ep*batch_feeder.batch_size+batch)
    saver = `tf.train.Saver()`
    saver.save(sess, '/tmp/models/speech2txt.ckpt')
    decoded_val = `sess.run(dec[0], feed_dict=data_dict)`
    d_decoded_val = `tf.sparse_tensor_to_dense(decoded_val, default_value=-1).eval(session=sess)`
    d_lbl = decoded_val_to_text(labels_src)
    cnt = 0
    cnt_max = 4
    if cnt < cnt_max:
        for actual_val, decoded_val in zip(d_lbl, d_decoded_val):
            d_str = array2txt(decoded_val)
            print('Batch {}'.format(batch))
            print('Actual: {}'.format(actual_val))
            print('Predicted: {}'.format(d_str))
            cnt += 1
    time_taken = time.time() - st
    log = 'Epoch {}/{}, training_cost: {:.3f}, error_rate: {:.3f}, time: {:.2f} sec'
    print(log.format(ep, epochs, train_cost/len(batch_feeder.audio), (label_err_rate/len(batch_feeder.audio)), time_taken))

我们首先通过调用 `get_model`、`get_cost`、`get_optimizer` 和 `get_error_rates` 来设置图和训练过程，分别用于创建计算图、损失函数、优化器以及计算错误率。我们初始化 `batch_feeder` 以分批获取训练数据。前馈字典中填充了源数据 `src`、目标标签 `labels_src` 和源序列长度 `src_len`。每个批次完成后，我们会打印批次误差、标签错误率并保存模型。此外，在每个训练周期结束后，我们还会打印一个预测文本的示例。

## TensorBoard 可视化

现在，我们将使用 TensorBoard 来查看计算图和损失函数。启动 TensorBoard 并指向代码中定义的日志目录 `/tmp/models`，或者你为保存 TensorFlow 日志设置的任何其他路径。以下是计算图的可视化：

![TensorBoard 上的计算图可视化](img/Image00102.jpg)

我们可以快速发现这个模型与原始 DeepSpeech 论文中的模型架构有相似之处。我们有输入的非循环层，接着是 RNN 层和输出隐藏层。现在，我们来看看平均 CTC 损失如何随训练过程变化：

![训练步骤中的 CTC 损失](img/Image00103.jpg)

可以看到，CTC 损失随着训练步骤的增加而稳步下降。尽管我们的模型复现了 DeepSpeech 的架构，但我们只在小数据集上进行了训练。为了获得良好的转录准确率（词错误率、CTC 损失等，这些指标与说话人无关），我们可能需要在大数据集上进行训练。有关更多细节，你也可以查看另一个 DeepSpeech 实现，可以在 `https://github.com/mozilla/DeepSpeech` 找到。在那里，他们使用了数十 GB 的数据集，并在多个 GPU 上利用分布式训练。我们在此展示的实现目的是快速构建一个简单的模型和训练流程。

### 语音识别的最新技术

原始的 DeepSpeech 架构使用语言模型来纠正字符序列中的一些错误。它结合了 RNN 的输出和语言模型，以得出给定语音录音最可能的文本序列。由于基于注意力的方法在提高准确率方面比非注意力系统更有效，它们甚至被应用于语音领域。来自 Google 的论文 *Listen, Attend, and Spell: A Neural Network for Large Vocabulary Conversational Speech Recognition* (https://ai.google/research/pubs/pub44926) 就引入了注意力机制来转录语音录音。

该系统的主要优势在于它使用了基于注意力的模型，并且不假设序列中的字符是独立的。基于 CTC 的方法，包括 DeepSpeech，都假设序列中连续字符的概率分布是独立的。让我们简要看看下图所示的架构：

![LAS 模型架构](img/Image00104.gif)

该图展示了模型的主要组成部分：`Listener` 和 `Speller`。`Listener` 将输入的音频频谱 `x` 编码为高级特征表示 `h`。普通双向 LSTM 与 `Listener` 架构的主要区别在于它使用了金字塔结构。金字塔结构在每一层都降低了非常大的输入音频序列的时间分辨率。这实际上减少了 `Speller` 为生成转录而需要关注的有用音频信息量。`Speller` 使用 `Listener` 输出的最终高级表示来计算注意力上下文向量。在每个时间步，`Speller` 然后会基于注意力向量，根据之前看到的所有重要字符来计算下一个字符的概率。作者报告称，与基于神经网络和 HMM 的最先进模型相比，该模型在词错误率方面取得了良好的准确率。

### 总结

在本章中，我们描述了语音识别中的深度学习方法。我们概述了当前实践中使用的语音识别软件。我们展示了传统的基于 HMM 的方法可能需要结合特定的语言模型，而基于神经网络的方法可以完全从数据中学习端到端的语音转录。这是神经网络模型相对于 HMM 模型的一个主要优势。我们使用 TensorFlow 开发了一个基本的口语数字识别模型。然后，我们使用开放的口语数字数据集进行训练，并在测试集上进行预测。这个例子提供了语音识别系统中涉及任务的背景知识，例如从原始音频数据中提取频谱特征（如 MFCC），以及将文本转录转换为标签。接着，我们介绍了来自百度的 DeepSpeech 架构，这是语音转录领域近期流行的模型之一。然后，我们解释了 TensorFlow 中 DeepSpeech 模型的完整实现，并在 LDC 数据集的一个子集上进行了训练。为了进一步探索，读者可以调整模型参数并在更大的数据集上进行训练。

我们随后简要介绍了语音识别的最新技术，主要是基于注意力的模型。我们查看了 *Listen, Attend, and Spell* (LAS) 论文中描述的基于注意力的模型。虽然基于 CTC 的模型假设字符是独立的，但 LAS 模型没有这样的假设。正如作者所描述的，这是 LAS 相对于类似 DeepSpeech 模型的主要优势之一。感兴趣的读者可以在 `https://github.com/XenderLiu/ListenAttend-and-Spell-Pytorch` 查看该模型的 PyTorch 实现。

在下一章中，我们将探讨语音识别的逆向任务，即文本到语音。

## 使用 Tacotron 进行文本到语音合成

**文本到语音** (TTS) 是将文本转换为可理解且自然的语音的行为。在我们深入探讨处理 TTS 的深度学习方法之前，我们应该先问自己以下问题：TTS 系统的用途是什么？以及我们为什么首先需要它们？





嗯，TTS（文本转语音）有很多应用场景。最显而易见的一点是，它能让盲人“听”到书面内容。事实上，盲文书籍、设备或标识并非随处可得，盲人也不可能总有人为他们朗读。在不久的将来，可能会出现智能眼镜，能够向用户描述周围环境，并朗读城市标识和基于文本的指示。

许多人从小就受阅读障碍等学习困难的困扰。强大的 TTS 系统可以在日常生活中帮助他们，例如提高他们在学校或工作中的效率。

同样与学习领域相关的是，人们普遍认为，不同个体吸收知识的偏好方式各不相同。例如，有些人拥有出色的视觉记忆力，有些人更容易记住听到的信息，还有些人更依赖于动觉记忆（与身体动作相关的记忆）。TTS 系统可以帮助听觉型学习者利用这种特定的学习方式。

在我们这个节奏日益加快的世界里，多任务处理常常成为一种必需。我们不难看到有人一边在街上走，一边阅读智能手机上显示的内容。也可能有人一边做饭，一边在触摸屏设备上查看食谱说明。但是，如果缺乏视觉注意力导致了意外（在第一种情况下），或者如果沾满污渍和粘腻的手指让一位有抱负的厨师无法滑动屏幕阅读食谱的剩余部分（在第二种情况下），该怎么办呢？同样，TTS 是避免这些不便的自然解决方案。

正如你所看到的，TTS 应用有潜力提升我们日常生活的许多方面。

在本章中，我们将涵盖以下主题：![](img/Image00001.gif)

该领域的快速概览

![](img/Image00001.gif)

几种近期的 TTS 深度学习方法

![](img/Image00001.gif)

Tacotron——一个端到端的深度学习模型——的逐步实现

## 文本转语音概述

在这里，我们将提供一些关于 TTS 算法的通用信息。我们的目标并非彻底探讨该领域的不同组成部分，这是一项相当复杂的任务，需要语言学或信号处理等跨领域的知识。

我们将围绕以下高层次问题展开：是什么让一个 TTS 系统好或不好？如何评估它？有哪些传统技术，以及为什么该领域需要转向深度学习？我们还将通过提供一些关于频谱图的基本信息，为后续章节做准备。

### 自然度与可懂度

TTS 系统的质量传统上通过两个标准来评估：**自然度**和**可懂度**。这是基于这样一个事实：人们不仅对音频内容是什么敏感，也对内容的呈现方式敏感。基本上，我们希望 TTS 系统能够以类似人类的方式生成清晰的音频内容。更准确地说，可懂度关乎音频的*质量*或*清晰度*，而自然度则关乎以正确的发音、节奏和情感范围来传达信息。

在一个高度可懂的系统中，用户可以毫不费力地区分不同的单词。另一方面，当可懂度较低时，一些单词可能会与其他单词混淆或难以识别，单词之间的分隔也可能不清晰。在大多数情况下，可懂度是两者中更重要的参数。这是因为向用户传达清晰无误的信息通常是首要任务，无论听起来是否自然。如果用户无法理解生成的音频，那就是失败。因此，在尝试优化生成语音的自然度之前，有必要达到最低限度的可懂度。

当 TTS 算法具有高度的自然度时，生成的内容如此流畅，以至于用户感觉像是另一个人在与他们交谈。几乎不可能分辨出这段语音是人工生成的。另一方面，不连贯、单调且毫无生气的语调是不自然语音的典型特征。请注意，这些是相对主观的标准。因此，它们不是用客观指标来衡量的。事实上，由于问题的性质，TTS 系统只能由人类来评估。

### 如何评估 TTS 系统的性能？

一种主观的声音质量度量——**平均意见得分**（**MOS**）——是评估 TTS 算法性能最常用的测试之一。通常，会请几位母语者对自然度进行评分，从 1 分（质量差）到 5 分（质量优秀），这些分数的平均值就是 MOS。由专业人士录制的音频样本通常 MOS 在 4.55 左右，正如本章稍后将介绍的*WaveNet：原始音频的生成模型*论文（https://arxiv.org/abs/1609.03499）所示。

然而，这种对 TTS 算法进行基准测试的方式并不完全令人满意。例如，它不允许对不同论文中呈现的不同算法进行严格比较。实际上，算法 A 不一定与算法 B 由相同的听众样本进行评估。由于不同个体对于什么是自然声音的标准或多或少会有所不同，如果 A 的 MOS 得分为 4.2，B 的 MOS 得分为 4.1，这并不一定意味着 A 比 B 更好（除非它们在同一项研究中，由同一组个体进行评估）。此外，样本量以及听众样本的来源人群难以标准化，这可能会产生影响。

### 传统技术——拼接模型与参数模型

在深度学习兴起应用于 TTS 任务之前，使用的是拼接模型或参数模型。

要创建拼接模型，需要录制高质量的音频内容，将其分割成小块，然后重新组合这些小块以形成新的语音。对于参数模型，我们必须使用信号处理技术来创建特征，这需要一些额外的领域知识。

拼接模型往往可懂度较高，但缺乏自然度。它们需要一个庞大的数据集，以尽可能多地考虑人类生成的音频单元。因此，它们通常需要很长时间来开发。

总的来说，参数模型的表现不如拼接模型。它们可能缺乏可懂度，听起来也不特别自然。这是由于特征生成过程是基于我们人类对语音工作方式的理解。我们对语音的建模方式可能是有偏见和限制性的。然而，通过深度学习方法，对语音是什么几乎没有先入为主的观念。模型学习的是数据固有的特征。这就是深度学习的潜力所在。

### 关于频谱图和梅尔刻度的一些提醒

正如我们将在下一节中看到的，一些用于最先进 TTS 系统（基于深度学习或其他）的高效技术依赖于来自信号处理领域的技巧。例如，生成信号的频谱图而不是波形，然后应用转换算法，通常比直接预测波形更受青睐。这可以以更快的方式提供更好的结果。本节是对频谱图的快速回顾，它将帮助你理解本章稍后将提出的许多想法。





本质上，频谱图是一种表示音频信号强度的方式。它可以在二维图上展示，其中*x*轴代表时间，*y*轴代表信号的频率。第三个维度通过热力图表示，它告诉我们每个频率在特定时间的重要性。通常，冷色调用于表示较小的振幅，暖色调用于表示较大的振幅。

要计算给定数字信号的频谱图，首先需要使用**短时傅里叶变换**（**STFT**）。我们可以通过计算信号中连续帧的傅里叶变换来获得 STFT：

![](img/Image00105.jpg) 在上述公式中，*w*是所选的滑动窗口。

然后我们可以得到频谱图：

![](img/Image00106.jpg) 实际中，使用的是 STFT 的非平方幅度。

为了利用一种更接近人类感知声音方式的表示，有时会采用梅尔标度频谱图。梅尔标度的设计使得连续的梅尔频率在听者感知上是等间距的。其定义基于主观实验建立，实验中人们聆听不同频率的声音，然后根据他们对音高的感知来估计这些声音之间的距离。不同的实验导致了不同转换公式的定义。最流行（也是我们将使用的）公式之一如下：

![](img/Image00107.jpg) 对于喜欢可视化函数的人，以下是与该公式相关的图形，其中*x*轴代表频率，*y*轴代表梅尔频率：

![](img/Image00108.jpg)

基本上，频谱图的频率分量通过上述公式转换为梅尔分量。这种转换与**分箱**操作一起进行，其中将一个具有*k*个滤波器的三角滤波器组（滤波器根据梅尔标度间隔）应用于频谱图，从而提取有限数量的梅尔频率带。

以下是此类滤波器组的一个示例，包含*k=20*个三角滤波器：

![](img/Image00109.jpg)

此外，我们倾向于对频谱图和梅尔频谱图都使用分贝标度，因为人类对声音振幅的感知也是对数方式的：

![](img/Image00110.jpg)

我们可以用以下音频信号（采样率为 22,050 Hz）来说明这些概念：

![](img/Image00111.jpg)

当我们查看其频谱图（使用 2,048 点计算的 STFT 幅度）时，由于其对数特性，我们几乎无法区分振幅最重要的部分。这就是为什么我们使用分贝标度：

![](img/Image00112.jpg)

当我们使用分贝标度时，可视化更加清晰。可以很容易地看出哪些频率在时间上具有最大的振幅：

![](img/Image00113.jpg)

将梅尔标度应用于频率，并结合一个 80 频带的滤波器组，使我们能够获得频谱图更紧凑的表示，其优点是减小了频谱图矩阵的大小，并减少了任何后续处理步骤中的操作数量：

![](img/Image00114.jpg) 我们现在更有能力处理接下来的部分。

### 深度学习中的 TTS

在过去的几年里，TTS 领域受到了几次基于深度学习的突破的冲击。在这里，我们将介绍其中两个：WaveNet（可能是最著名的）和 Tacotron（其优势在于是一种端到端方法）。

### WaveNet 简介

WaveNet 论文于 2016 年发表，其结果显示其性能优于经典的 TTS 方法。基本上，WaveNet 是一个音频生成模型。它以一系列音频样本作为输入，并预测最可能的下一个音频样本。通过添加额外的输入，它可以被条件化以完成更多任务。例如，如果在训练期间额外提供音频转录，WaveNet 可以将其转变为 TTS 系统。

WaveNet 使用了许多有趣的想法来训练非常深的神经网络。主要概念涉及扩张因果卷积（请查阅论文以了解更多）。

在论文中，TTS 是众多任务之一，模型并非直接接收原始文本，而是接收需要额外领域知识的工程化语言特征。因此，WaveNet 不是一个端到端的 TTS 模型。此外，架构相当复杂，需要大量调参以及巨大的计算能力才能在合理的时间内获得不错的结果。

WaveNet 在北美英语和普通话中文数据集上进行了评估。给出了 MOS（平均意见得分），并与基于连接（HMM）和基于参数（LSTM）的系统进行了比较：

| | 北美英语 MOS | 普通话中文 MOS |
| :--- | :--- | :--- |
| **WaveNet** | 4.21 ± 0.081 | 4.08 ± 0.085 |
| **参数式** | 3.67 ± 0.098 | 3.79 ± 0.084 |
| **连接式** | 3.86 ± 0.137 | 3.47 ± 0.108 |

由于我们对端到端的 TTS 模型更感兴趣，我们将重点关注最受欢迎的模型之一：Tacotron。

### Tacotron

Tacotron (https://arxiv.org/abs/1703.10135) 是最早的端到端 TTS 深度学习模型之一。基本上，它是一个复杂的编码器-解码器模型，使用注意力机制来对齐文本和音频。解码器生成音频的频谱图，然后通过一种称为**Griffin-Lim 算法**的技术将其转换为相应的波形。

以下是整个架构的表示。我们将在接下来的段落中详细介绍：

![](img/Image00115.jpg) **编码器**

编码器以一系列字符作为输入，其中每个字符由一个独热向量表示。然后使用嵌入器将输入投影到连续空间中。请记住，由于其高维性和稀疏性，独热编码向量如果不使用利用这些特性的技术，可能会导致计算效率低下。嵌入器允许显著减小表示空间的大小。此外，使用嵌入器使我们能够学习词汇表中不同字符之间的关系。

嵌入层之后是一个预网络，它是一组非线性变换。基本上，它由两个连续的全连接层组成，具有**修正线性单元**（**ReLU**）激活和丢弃法。丢弃法 (http://jmlr.org/papers/v15/srivastava14a.html) 是一种正则化技术，在训练期间忽略一些随机选择的单元（或神经元），以避免过拟合。确实，在训练过程中，一些神经元可能会发展出相互依赖的关系，从而导致过拟合。通过丢弃法，神经网络倾向于学习更鲁棒的特征。

第二个全连接层的单元数是第一个的一半。它是一个**瓶颈**层，有助于收敛并提高泛化能力。

Tacotron 团队在预网络之上使用了一个名为**CBHG**的模块。该模块的名称来源于其构建模块：一个一维**卷积组**（**CB**），后接一个**高速公路网络**（**H**）和一个**双向 GRU**（**G**）。

*K*层一维卷积滤波器用于构成卷积组。索引为 K 的层包含*C[k]*个宽度为*k*（*k = 1, 2, ..., K*）的滤波器。通过这种结构，我们应该能够建模单字、双字等。

卷积组之后立即使用最大池化。这是一种在**卷积神经网络**（**CNN**）中常用的下采样技术。它的优点是使学习到的特征具有局部不变性。这里，它以步长为 1 使用，以保持时间分辨率。




*《批量归一化：通过减少内部协变量偏移来加速深度网络训练》* (https://arxiv.org/abs/1502.03167) 被 CBHG 中的所有卷积层所采用。它提升了神经网络的性能和稳定性。它通过修改层的输入，使得激活函数的输出均值为零，标准差为一。众所周知，这有助于网络更快收敛，允许在深度网络中使用更高的学习率（从而朝着一个好的最小值迈出更大的步伐），减轻网络对权重初始化的敏感性，并通过引入一些噪声来增加额外的正则化。

在最大池化层之后，使用了两个补充的一维卷积层（分别使用 ReLU 和线性激活函数）。一个残差连接 (https://arxiv.org/abs/1512.03385) 将初始输入与第二个卷积层的输出连接起来。深度网络能够捕捉数据中更多的复杂性，并且在给定任务上有可能比浅层网络表现得更好。但是，通常情况下，梯度在非常深的网络中会趋于消失。残差连接允许梯度更好地传播。

因此，它们显著改善了深度模型的训练：

![](img/Image00116.gif) CBHG 模块的下一个模块，一个高速公路网络 (https://arxiv.org/abs/1505.00387)，具有类似的作用。

为了完成 CBHG 模块以及编码器，使用了一个双向 GRU 来学习序列中的长期依赖关系，同时考虑前向和后向上下文。编码器的输出随后将被注意力层使用：

![](img/Image00117.gif) **基于注意力的解码器**

这里，解码器在编码器的输出上使用注意力机制，以生成梅尔频谱图帧。

对于每个小批量，解码器被给予一个**GO**帧，该帧仅包含零作为输入。然后，在每个时间步，先前预测的梅尔频谱图帧被用作输入。这个输入被送入一个与编码器预网络结构完全相同的预网络。

预网络之后是一个单层 GRU，其输出与编码器的输出连接，通过注意力机制产生上下文向量。然后，这个 GRU 的输出与上下文向量连接，以产生解码器 RNN 块的输入。

解码器 RNN 是一个两层残差 GRU，使用垂直残差连接，如 Wu 等人 (https://arxiv.org/abs/1609.08144) 所示。在他们的论文中，他们使用了一种比我们前几段介绍的稍微复杂一点的残差连接。实际上，我们不是简单地将最后一层的输出加到初始输入上，而是在每一层，我们将该层的输出加到该层的输入上，并将加法的结果作为下一层的输入：

![](img/Image00118.gif)

解码器 RNN 模块产生 *r* 个梅尔频谱图帧，并且在下一个时间步，预网络只使用最后一个帧。选择生成 *r* 帧而不是每个时间步生成一帧，其动机在于编码器输入中的一个字符通常对应多个帧。因此，通过输出一帧，我们迫使模型在多个时间步关注相同的输入元素，从而减慢训练期间的注意力速度。论文中提到了 *r = 2* 和 *r = 3* 的值。增加 *r* 也会减小模型大小并减少推理时间。

**基于 Griffin-Lim 的后处理模块**

后处理块的目的是将预测的梅尔频谱图帧转换为相应的波形。

在预测的梅尔频谱图帧之上使用了一个 CBHG 模块，以提取前向和后向特征（得益于末尾的双向 GRU），并纠正预测帧中的错误。因此，预测出了原始频谱图。

即使频谱图是表示语音的好方法，但它缺乏相位信息。幸运的是，我们有像 Griffin-Lim (https://ieeexplore.ieee.org/document/1164317/) 这样的信号处理算法，它可以通过从频谱图估计相位来推断可能的语音波形。它迭代地尝试找到其 STFT 幅度最接近生成频谱图的波形。

**架构细节**

Adam 优化器 (https://arxiv.org/abs/1412.6980) 与特定的学习率调度一起使用。实际上，学习率初始化为 0.001，然后在 50 万、100 万和 200 万全局步数后分别降低到 0.0005、0.0003 和 0.0001。一步是一次梯度更新。它不应与一个 epoch 混淆，后者是整个训练数据集上完整的一轮梯度更新。

预测梅尔频谱图的编码器-解码器和预测频谱图的后处理块都使用 L1 损失。

**局限性**

Tacotron 的主要贡献无疑是提供了一个端到端的、基于深度学习的、可理解且相当自然的 TTS 系统。实际上，Tacotron 的自然度通过 MOS 进行评估，并与最先进的参数系统和最先进的拼接系统（与 WaveNet 论文中相同）进行比较。尽管它仍然不如后者自然，但它击败了前者。请注意，MOS 是在北美英语数据集上评估的：

**北美英语 MOS**

| 系统 | MOS |
| :--- | :--- |
| **Tacotron** | 3.82 ± 0.085 |
| **参数系统** | 3.69 ± 0.109 |
| **拼接系统** | 4.09 ± 0.119 |

然而，重要的是要记住，Tacotron 的特点是许多简单化的设计选择。例如，Griffin-Lim 重建算法轻量且直接，但它也已知会导致伪影，从而对自然度产生负面影响。用更强大的技术替换此管道块可能会进一步提高 MOS。许多其他部分也可以调整和改进：模型的超参数、注意力机制、学习率调度、损失函数等等。

既然我们已经深入理解了 Tacotron 的工作原理，是时候动手实践并实现它了。

### 使用 Keras 实现 Tacotron

在本节中，我们将介绍如何在 TensorFlow 之上使用 Keras 实现 Tacotron。Keras 相对于原生 TensorFlow 的优势在于它允许更快的原型设计。这得益于其高度模块化。然而，在灵活性方面，TensorFlow 比 Keras 更有优势，尽管掌握它需要更多的努力。目前，TensorFlow 还提供了更多的内置功能（例如，注意力机制），其中一些将需要在这里重新实现。

我们将使用 Keras 2.1.5，以 TensorFlow 1.6.0 作为后端。

代码库组织如下：

![](img/Image00001.gif) `/data` 文件夹用于存放原始数据集，并将通过多个处理步骤进行增强。

![](img/Image00001.gif)

`/model` 文件夹包含以下内容：

![](img/Image00001.gif)

`building_blocks.py`，定义了 Tacotron 模型的所有基本单元

![](img/Image00001.gif)

`tacotron_model.py`，Tacotron 模型的创建发生在此处

![](img/Image00001.gif)

`/processing` 文件夹包含以下内容：

![](img/Image00001.gif)

`proc_audio.py`，提供音频处理函数，允许我们将波形转换为频谱图

![](img/Image00001.gif)

`proc_text.py`，允许将原始转录文本转换为更适合深度学习的格式

![](img/Image00001.gif)

`/results` 文件夹将包含训练好的模型及其记录的损失。

![](img/Image00001.gif)

`1_create_audio_dataset.py` 生成训练和测试音频数据（模型目标）。

![](img/Image00001.gif)

`2_create_text_dataset.py` 生成训练和测试文本数据（模型输入）。

![](img/Image00001.gif)



3_train.py 通过使用训练数据来训练模型，并将其及其记录的损失历史保存下来。

![](img/Image00001.gif)

4_test.py 在测试数据集的选定项目上测试最后训练好的模型。

![](img/Image00001.gif)

constants.py 包含所有必要的常量。

以下是本项目中使用的主要 Python 模块。我们没有提及不同的依赖项，因为它们应该在触发 `pip install` 时自动安装：

| 模块名称 | 描述 |
| :--- | :--- |
| pandas | 用于数据读取、处理和分析 |
| NumPy | 提供科学计算的数据结构和方法 |
| Scikit-learn | 包含许多机器学习相关的处理方法 |
| TensorFlow | 本章中用作 Keras 后端的深度学习框架 |
| Keras | 用于设计神经网络的简单、模块化的高级 API |
| Librosa | 提供音频分析的处理函数 |
| tqdm | 允许显示进度条以跟踪 for 循环的进展 |
| Matplotlib | 可用于可视化估计和真实的频谱图及波形 |

### 数据集

我们将使用 LJ Speech 数据集来完成此任务（ https://keithito.com/LJ-SpeechDataset/ ）。它包含 13,100 个 `.wav` 录音及其对应的转录文本。转录文本有原始和规范化两种格式。在规范化的转录文本中，数字以完整单词的形式书写。

这些录音由同一声音制作。音频内容的总长度约为 24 小时，样本时长从 1 到 7 秒不等。该数据集属于公共领域，使用不受任何限制。

请注意，从上述链接下载的 ZIP 文件解压后，数据集将占用硬盘约 3.8 GB 的空间。

数据集文件夹包含一个名为 `metadata.csv` 的 CSV 文件、一个 README 文件和一个包含 `.wav` 音频文件的 `/wavs` 文件夹。`metadata.csv` 由三列组成，每一行对应 13,100 个录音中的一个。第一列给出相应 `.wav` 文件的名称，另外两列分别给出原始和规范化的转录文本：

![](img/Image00119.jpg)

下载后，包含数据的 ZIP 文件应解压到 `/data` 文件夹中。

### 数据准备

为了能够训练 Tacotron，我们需要对该数据集应用几个预处理步骤。我们必须准备 `metadata.csv` 中的规范化文本数据，使其具有合适的形状，以便用作编码器的输入。此外，我们还应该提取梅尔频谱图和幅度频谱图，它们将分别由解码器和后处理 CBHG 模块输出。

数据可以使用 pandas 的 `read_csv` 加载。我们需要考虑到 CSV 文件不包含任何表头，使用管道符分隔列，并且包含未完全闭合的引号（转录文本不总是完整的句子）：

```python
metadata = pd.read_csv('data/LJSpeech-1.1/metadata.csv',
                        dtype='object', quoting=3,
                        sep='|', header=None)
```

我们决定使用 90% 的数据（11,790 万个项目）进行训练，保留剩余的 10% 用于测试（1,310 个项目）。这是一个任意的选择，我们将定义一个变量 `TRAIN_SET_RATIO`，读者可以对其进行调整：

```python
TRAIN_SET_RATIO = 0.9
```

#### 文本数据准备

正如自然语言处理任务中的典型做法，所有字符串都转换为小写。由于模型将考虑字符序列（而不是单词序列），我们通过获取数据集中使用的唯一字符集来获得训练词汇表。我们添加一个字符 `P`，对应填充，因为我们需要定义一个固定的输入长度 `NB_CHARS_MAX`，并填充小于此长度的字符串：

```python
list_of_existing_chars = list(set(texts.str.cat(sep=' ')))
vocabulary = ''.join(list_of_existing_chars)
vocabulary += 'P'  # 添加填充字符
```

然后，每个字符都与一个表示它的整数相关联：

```python
# 创建词汇表与 id 之间的关联
vocabulary_id = {}
i = 0
for char in list(vocabulary):
    vocabulary_id[char] = i
    i += 1
```

我们现在准备好转换文本数据了。我们定义一个函数 `transform_text_for_ml`，它接受一个字符串列表 `list_of_strings`（其中每个字符串是一个转录文本）；一个字典 `vocabulary_ids`，将词汇表中的字符映射到整数；以及每个转录文本的最大字符数 `max_length`。基本上，这个函数将每个转录文本转换为其字符列表（按出现顺序），并根据需要添加填充字符（使得总共有 `max_length` 个字符）：

```python
def transform_text_for_ml(list_of_strings, vocabulary_ids, max_length):
    transformed_data = []
    for string in tqdm(list_of_strings):
        list_of_char = list(string)
        list_of_char_id = [vocabulary_ids[char] for char in list_of_char]
        nb_char = len(list_of_char_id)
        # 为固定输入长度进行填充
        if nb_char < max_length:
            for i in range(max_length - nb_char):
                list_of_char_id.append(vocabulary_ids['P'])
        transformed_data.append(list_of_char_id)
    ml_input_training = np.array(transformed_data)
    return ml_input_training
```

我们现在可以应用这个处理函数了：

```python
text_input_ml = transform_text_for_ml(texts.values, vocabulary_id, NB_CHARS_MAX)
```

Python 脚本 `2_create_text_dataset.py` 加载文本数据，对其进行处理（如前所示），将结果划分为训练集和测试集，并将训练集和测试集都转储为 pickle 文件。将字符与其关联整数映射的词汇表字典也会被保存：

```python
# 划分为训练集和测试集
len_train = int(TRAIN_SET_RATIO * len(metadata))
text_input_ml_training = text_input_ml[:len_train]
text_input_ml_testing = text_input_ml[len_train:]

# 保存数据
joblib.dump(text_input_ml_training, 'data/text_input_ml_training.pkl')
joblib.dump(text_input_ml_testing, 'data/text_input_ml_testing.pkl')
joblib.dump(vocabulary_id, 'data/vocabulary.pkl')
```

#### 音频数据准备

在本节中，将使用许多信号处理领域的术语。我们将解释其中一些，并不期望读者了解其他术语。本书是关于深度学习本身的，我们鼓励好奇的读者自行研究未被彻底解释的信号处理概念。

我们将使用以下参数（它们来自论文）对 `.wav` 文件进行频谱分析和处理：

| 变量名称 | 描述 | 值 |
| :--- | :--- | :--- |
| `N_FFT` | 傅里叶变换点数 | 1024 |
| `PREEMPHASIS` | 预加重技术的参数，用于增强信号中的高频部分 | 0.97 |
| `SAMPLING_RATE` | 采样率 | 16000 |
| `WINDOW_TYPE` | 用于计算傅里叶变换的窗函数类型 | 'hann' |
| `FRAME_LENGTH` | 窗口长度 | 50 ms |
| `FRAME_SHIFT` | 时间偏移 | 12.5 ms |
| `N_mel` | 梅尔频带数 | 80 |
| `r` | 降采样因子 | 5 |

尽管音频信号的原始采样率为 22.05 kHz，但我们决定使用 16 kHz，以减少计算操作量。此外，论文中建议的傅里叶变换点数为 2,048。这里我们使用 1,024 点，以使任务更轻量、负担更小。

Tacotron 模型优化两个目标函数：一个用于解码器 RNN 输出的梅尔频谱图，另一个用于应用于梅尔频谱图的后处理 CBHG 给出的频谱图输出。因此，我们需要准备这两种类型的输出。

首先，根据 `.wav` 文件的文件路径，我们返回信号的频谱图和梅尔频谱图：

```python
def get_spectros(filepath, preemphasis, n_fft,
                 hop_length, win_length,
                 sampling_rate, n_mel,
                 ref_db, max_db):
    waveform, sampling_rate = librosa.load(filepath,
                                           sr=sampling_rate)
    waveform, _ = librosa.effects.trim(waveform)
    # 使用预加重来滤除低频
```




```python
frequencies waveform = np.append(waveform[0],
                                waveform[1:] - preemphasis * waveform[:-1])

# 计算短时傅里叶变换
stft_matrix = librosa.stft(y=waveform,
                           n_fft=n_fft,
                           hop_length=hop_length,
                           win_length=win_length)

# 计算幅度谱和梅尔频谱图
spectro = np.abs(stft_matrix)
mel_transform_matrix = librosa.filters.mel(sampling_rate, n_fft, n_mel, htk=True)
mel_spectro = np.dot(mel_transform_matrix, spectro)

# 使用分贝刻度
mel_spectro = 20 * np.log10(np.maximum(1e-5, mel_spectro))
spectro = 20 * np.log10(np.maximum(1e-5, spectro))

# 归一化频谱图
mel_spectro = np.clip((mel_spectro - ref_db + max_db) / max_db, 1e-8, 1)
spectro = np.clip((spectro - ref_db + max_db) / max_db, 1e-8, 1)

# 转置频谱图，使时间作为第一维度，频率作为第二维度
mel_spectro = mel_spectro.T.astype(np.float32)
spectro = spectro.T.astype(np.float32)

return mel_spectro, spectro
```

然后，如果频谱图的时间维度总长度不是 `r` 的倍数，我们会对其进行填充，使其成为 `r` 的倍数：

```python
def get_padded_spectros(filepath):
    filename = os.path.basename(filepath)
    mel_spectro, spectro = get_spectros(filepath)
    t = mel_spectro.shape[0]
    nb_paddings = r - (t % r) if t % r != 0 else 0  # 用于降采样
    mel_spectro = np.pad(mel_spectro,
                         [[0, nb_paddings], [0, 0]],
                         mode="constant")
    spectro = np.pad(spectro,
                     [[0, nb_paddings], [0, 0]],
                     mode="constant")
    return filename, mel_spectro.reshape((-1, N_mel * r)), spectro
```

`get_padded_spectros` 函数通过 `1_create_audio_dataset.py` 脚本应用于数据集的所有 `.wav` 文件。它随后生成所有的频谱图和梅尔频谱图作为数组，以及解码器的输入。这三个数组随后被分割成训练集和测试集，方法与处理文本数据时相同。

请注意，运行该脚本可能需要相当长的时间（长达数小时）。这就是为什么生成的数据也会被序列化存储，这样我们就不需要每次训练模型时都重新处理文件。

### 架构实现

现在数据已经准备就绪，我们可以构建模型了。我们将首先实现网络的构建模块，然后将它们组合起来。所有这些都在 `/model` 目录下完成。

#### Pre-net

我们将实现 pre-net 模块，它在编码器和解码器中都有使用，如论文中所述。Keras 的简洁性和模块化使得这部分实现相当直接：

```python
def get_pre_net(input_data):
    prenet = Dense(256)(input_data)
    prenet = Activation('relu')(prenet)
    prenet = Dropout(0.5)(prenet)
    prenet = Dense(128)(prenet)
    prenet = Activation('relu')(prenet)
    prenet = Dropout(0.5)(prenet)
    return prenet
```

#### 编码器和后处理 CBHG

为了准备 CBHG 模块的代码，我们首先实现它的两个主要基本单元——一维卷积组和高速公路网络：

```python
def get_conv1dbank(K_, input_data):
    conv = Conv1D(filters=128, kernel_size=1,
                  strides=1, padding='same')(input_data)
    conv = BatchNormalization()(conv)
    conv = Activation('relu')(conv)
    for k_ in range(2, K_ + 1):
        conv = Conv1D(filters=128, kernel_size=k_, strides=1, padding='same')(conv)
        conv = BatchNormalization()(conv)
        conv = Activation('relu')(conv)
    return conv
```

在 Keras 2 中，Keras 开发团队决定移除高速公路网络，可能是因为它们很少被使用，而且实现起来也相当容易。由于我们使用的是 Keras 2，我们需要显式地编写自己的高速公路层。我们定义了 `get_highway_output` 函数，基于之前引用的高速公路网络论文。给定一个输入张量 `highway_input`，它返回由 `nb_layers` 层、一个激活函数 `activation` 和 `initial_bias`（通常为 -1 或 -3，根据高速公路网络论文）定义的高速公路网络的输出：

```python
def get_highway_output(highway_input, nb_layers,
                       activation="relu", bias=-3):
    dim = K.int_shape(highway_input)[-1]  # 维度必须相同
    initial_bias = k_init.Constant(bias)
    for n in range(nb_layers):
        H = Dense(units=dim, bias_initializer=initial_bias)(highway_input)
        H = Activation("sigmoid")(H)
        carry_gate = Lambda(lambda x: 1.0 - x,
                            output_shape=(dim,))(H)
        transform_gate = Dense(units=dim)(highway_input)
        transform_gate = Activation(activation)(transform_gate)
        transformed = Multiply()([H, transform_gate])
        carried = Multiply()([carry_gate, highway_input])
        highway_output = Add()([transformed, carried])
    return highway_output
```

我们现在准备好实现 CBHG 模块了。编码器和后处理 CBHG 在架构上略有不同。尽管我们可以只写一个函数并添加额外的输入参数，但为了更好的可读性，我们决定编写两个不同的函数：

```python
def get_CBHG_encoder(input_data, K_CBHG):
    conv1dbank = get_conv1dbank(K_CBHG, input_data)
    conv1dbank = MaxPooling1D(pool_size=2, strides=1,
                              padding='same')(conv1dbank)
    conv1dbank = Conv1D(filters=128, kernel_size=3, strides=1, padding='same')(conv1dbank)
    conv1dbank = BatchNormalization()(conv1dbank)
    conv1dbank = Activation('relu')(conv1dbank)
    conv1dbank = Conv1D(filters=128, kernel_size=3,
                        strides=1, padding='same')(conv1dbank)
    conv1dbank = BatchNormalization()(conv1dbank)
    residual = Add()([input_data, conv1dbank])
    highway_net = get_highway_output(residual, 4, activation='relu')
    CBHG_encoder = Bidirectional(GRU(128, return_sequences=True))(highway_net)
    return CBHG_encoder

def get_CBHG_post_process(input_data, K_CBHG):
    conv1dbank = get_conv1dbank(K_CBHG, input_data)
    conv1dbank = MaxPooling1D(pool_size=2, strides=1,
                              padding='same')(conv1dbank)
    conv1dbank = Conv1D(filters=256, kernel_size=3, strides=1, padding='same')(conv1dbank)
    conv1dbank = BatchNormalization()(conv1dbank)
    conv1dbank = Activation('relu')(conv1dbank)
    conv1dbank = Conv1D(filters=80, kernel_size=3,
                        strides=1, padding='same')(conv1dbank)
    conv1dbank = BatchNormalization()(conv1dbank)
    residual = Add()([input_data, conv1dbank])
    highway_net = get_highway_output(residual, 4, activation='relu')
    CBHG_post_proc = Bidirectional(GRU(128))(highway_net)
    return CBHG_post_proc
```

#### 注意力 RNN

如前所述，注意力 RNN 是一个简单的单层 GRU。它包含 256 个单元，如论文中所定义。为它定义一个函数看起来有些多余，但它允许更好的可读性，特别是因为我们已经使用论文中的术语描述了架构：

```python
def get_attention_RNN():
    return GRU(256)
```

#### 解码器 RNN

解码器 RNN 是一个具有垂直残差连接的两层 GRU（如前所述）：

```python
def get_decoder_RNN_output(input_data):
    rnn1 = GRU(256, return_sequences=True)(input_data)
    inp2 = Add()([input_data, rnn1])
    rnn2 = GRU(256)(inp2)
    decoder_rnn = Add()([inp2, rnn2])
    return decoder_rnn
```

请注意，我们在定义第一个 GRU 层时必须使用 `return_sequences=True`。这样，对于每个输入时间步，都会返回一个输出，从而给定一个序列作为输入，第一个 GRU 会输出一个序列。如果我们不这样做，第一个 GRU 只会为整个输入序列返回一个输出，而第二个 GRU 期望一个序列作为输入。

#### 注意力机制

注意力上下文是通过首先将基于 CBHG 的编码器的双向 GRU 层生成的输出向量与注意力 RNN 的输出进行拼接来获得的。然后，得到的向量输入到一个 tanh 激活的全连接层，接着是另一个全连接层。一个 softmax 层允许通过与编码器输出向量的点积来获得给出注意力上下文的激活权重：

```python
def get_attention_context(encoder_output, attention_rnn_output):
    attention_input = Concatenate(axis=-1)([encoder_output,
                                            attention_rnn_output])
    e = Dense(10, activation="tanh")(attention_input)
    energies = Dense(1, activation="relu")(e)
    attention_weights = Activation('softmax')(energies)
    context = Dot(axes=1)([attention_weights,
```





encoder_output])

return context

**完整架构，包含注意力机制**

现在，让我们将之前定义的函数组合起来，形成完整的 Tacotron 模型。但首先，让我们定义一些表征网络的额外参数：`NB_CHARS_MAX = 200` # 输入文本的最大长度 `EMBEDDING_SIZE = 256`

`K1 = 16` # 编码器 CBHGH 中 1-D 卷积块的数量 `K2 = 8` # 后处理 CBHG 中 1-D 卷积块的数量 `BATCH_SIZE = 32`

请注意，该模型由两个输入对象和两个输出对象定义。

两个输入对象分别对应编码器输入和解码器输入。前者预期为输入文本。后者应为解码器在后处理 CBHG 之前预测的 *r* 帧中的最后一帧梅尔频谱图。解码器输入的第一帧全为零，如论文所示。

输出对应于解码器 RNN 预测的梅尔频谱图，以及后处理 CBHG 模块预测的频谱图：

```python
def get_tacotron_model(n_mels, r, k1, k2, nb_char_max,
                       embedding_size, mel_time_length,
                       mag_time_length, n_fft,
                       vocabulary):
    # Encoder:
    input_encoder = Input(shape=(nb_char_max,))
    embedded = Embedding(input_dim=len(vocabulary),
                         output_dim=embedding_size,
                         input_length=nb_char_max)(input_encoder)
    prenet_encoding = get_pre_net(embedded)
    cbhg_encoding = get_CBHG_encoder(prenet_encoding, k1)

    # Decoder-part1-Prenet:
    input_decoder = Input(shape=(None, n_mels))
    prenet_decoding = get_pre_net(input_decoder)
    attention_rnn_output = get_attention_RNN()(prenet_decoding)

    # Attention
    attention_rnn_output_repeated = RepeatVector(nb_char_max)(attention_rnn_output)
    attention_context = get_attention_context(cbhg_encoding, attention_rnn_output_repeated)

    context_shape1 = int(attention_context.shape[1])
    context_shape2 = int(attention_context.shape[2])
    attention_rnn_output_reshaped = Reshape((context_shape1,
                                            context_shape2))(attention_rnn_output)

    # Decoder-part2:
    input_of_decoder_rnn = concatenate([attention_context, attention_rnn_output_reshaped])
    input_of_decoder_rnn_projected = Dense(256)(input_of_decoder_rnn)

    output_of_decoder_rnn = get_decoder_RNN_output(input_of_decoder_rnn_projected)

    # mel_hat=TimeDistributed(Dense(n_mels*r))(output_of_decoder_rnn)
    mel_hat = Dense(mel_time_length * n_mels * r)(output_of_decoder_rnn)
    mel_hat_ = Reshape((mel_time_length, n_mels * r))(mel_hat)

    def slice(x):
        return x[:, :, -n_mels:]

    mel_hat_last_frame = Lambda(slice)(mel_hat_)
    post_process_output = get_CBHG_post_process(mel_hat_last_frame, k2)

    z_hat = Dense(mag_time_length * (1 + n_fft // 2))(post_process_output)
    z_hat_ = Reshape((mag_time_length, (1 + n_fft // 2)))(z_hat)

    model = Model(inputs=[input_encoder, input_decoder], outputs=[mel_hat_, z_hat_])

    return model
```

然后我们可以编译模型。由于定义了两个输出对象，我们需要两个损失函数。在论文中，选择了两个 *l1* 损失，并赋予相等的权重。我们决定采用相同的做法。此外，使用 `Adam` 作为优化器，并采用其默认参数。我们决定不遵循论文中使用的学习率调度，以保持简单。我们鼓励读者尝试更高级的设置：

```python
opt = Adam()
model.compile(optimizer=opt,
              loss=['mean_absolute_error','mean_absolute_error'])
```

### **训练与测试**

完成前述步骤后，可以通过 `3_train.py` 和 `4_test.py` 进行训练和测试。

第一个脚本在准备好的训练集上训练 Tacotron 模型，持续 `NB_EPOCHS` 个周期，然后将模型保存在 `/results` 文件夹中。

第二个脚本允许用户将之前保存的模型应用于测试数据集的任何转录文本。要预测的音频选择通过一个变量 `item_index` 完成，该变量应包含所需项目在测试数据集中的索引。

然后，估计的频谱图通过 Griffin-Lim 算法转换为波形。转换函数 `from_spectro_to_waveform` 定义在 `/processing/proc_audio.py` 文件中。

我们强烈鼓励读者更改代码库的默认设置，并尝试更高级的方法，以提高生成波形的质量或模型的收敛速度。

### **总结**

在本章中，我们概述了 TTS 领域。我们解释了一个好的 TTS 系统应遵循的标准。我们探索了传统 TTS 方法的冰山一角。

然后，我们介绍了一种最先进的端到端深度学习方法 Tacotron。其实现结束了本章，并提供了在适应此问题的开源数据集上实验模型的说明。

在本章的第三部分，我们看到了 Keras 如何简化构建看似复杂的神经网络的过程。然而，制作原型是一回事；扩展规模则是另一回事。事实上，即使一个概念验证在你的计算机上运行顺利，但由于许多原因（例如吞吐量），使其在不同平台（Web 和移动）上为大量用户正常工作可能具有挑战性。下一章将解决将深度学习模型部署到生产环境的问题。

# 部署训练好的模型

在本章中，你将学习如何将训练好的深度学习模型部署到各种平台（如云和移动）的生产环境中。对于云部署，延迟和吞吐量很重要。延迟必须尽可能低，吞吐量必须高。性能在很大程度上取决于模型和硬件。CPU 和 GPU 有多种优化方案可用。对于移动平台，速度和能耗很重要。

在本章中，你将通过以下主题学习实现部署目标的技术：

![](img/Image00001.gif)

通过更改模型来提高性能

![](img/Image00001.gif)

使用 TensorFlow serving 工具

![](img/Image00001.gif)

部署到云服务，如 AWS、GCP 和 Azure

![](img/Image00001.gif)

部署到移动设备，如 iPhone、Android 和 Tegra

![](img/Image00001.gif)

硬件对性能的影响

### **提高性能**

推理时间取决于使用硬件运行模型所需的**每秒浮点运算次数**（**FLOPS**）。FLOPS 受模型参数数量和涉及的浮点运算的影响。浮点运算主要是矩阵运算，如加法、乘法和除法。例如，卷积操作有几个表示核的参数，但由于操作必须在整个输入矩阵上执行，因此计算时间较长。对于全连接层，参数量巨大，但运行速度快。

模型的权重通常是双精度或高精度浮点值，对这些数字进行算术运算比对量化值进行运算成本更高。在下一节中，我们将说明量化权重如何影响模型的性能。

### **量化权重**

量化模型的权重会降低其浮点精度。尽管精度有所降低，但模型的权重仍能以合理的精度指标运行。现代硬件可以以较低的精度和较低的计算时间执行操作。

### **MobileNets**

Howard 等人提出了一种通过学习范式实现更快推理的解决方案。下图说明了各种模型的移动推理使用情况。使用此技术生成的模型也可用于云服务：

![](img/Image00120.jpg) 转载自 Howard 等人 - 各种模型的移动推理使用

有三种应用卷积的方式，如下图所示：![](img/Image00121.jpg) 普通卷积可以替换为深度可分离卷积，如下所示：




![](img/Image00122.jpg) 转载自 Howard 等人。

下图展示了准确率与执行操作次数之间的线性依赖关系：

![](img/Image00123.jpg)

下图展示了准确率对参数数量的依赖关系。参数以对数尺度绘制：

![](img/Image00124.jpg) 转载自 Howard 等人。

从前面的讨论可以清楚地看出，量化为模型推理带来了性能提升。在下一节中，我们将了解如何使用 TensorFlow Serving 在生产环境中部署模型。

### TensorFlow Serving

TensorFlow Serving 是 Google 的一个项目，用于将模型部署到生产环境。TensorFlow Serving 提供以下优势：

![](img/Image00001.gif)

高速推理，延迟低

![](img/Image00001.gif)

并发处理，吞吐量高

![](img/Image00001.gif)

模型版本管理，可在生产环境中无缝切换模型

这些优势使 TensorFlow Serving 成为部署到云端的绝佳工具。TensorFlow 由 gRPC 服务器提供服务。gRPC 是 Google 的远程过程调用系统。由于大多数生产环境运行在 Ubuntu 上，安装 TensorFlow Serving 最简单的方法是使用 `apt-get`，如下所示：

```
sudo apt-get install tensorflow-model-server
```

也可以在其他环境中从源代码编译。由于使用 Docker 进行部署非常普遍，将其构建为 Ubuntu 镜像会更容易。有关安装指南，请访问 https://www.tensorflow.org/serving/setup。

下图展示了 TensorFlow Serving 的架构图：

![](img/Image00125.gif)

模型经过训练和验证后，可以推送到模型仓库。根据版本号，TensorFlow Serving 将开始提供模型服务。客户端可以使用 TensorFlow Serving 客户端查询服务器。要从 Python 使用客户端，请安装 TensorFlow Serving API，如下所示：

```
sudo pip3 install tensorflow-serving-api
```

上述命令安装了 TensorFlow Serving 的客户端组件。然后可以使用它向服务器发起推理调用。

### 导出训练好的模型

训练好的模型可以使用 `tf.saved_model.builder.SavedModelBuilder` 保存为协议缓冲区对象。首先，我们创建构建器、输入和输出张量。以下伪代码用于说明该过程。你需要将 `<>` 中的相应变量替换为实际变量：

```
bldr = tf.saved_model.builder.SavedModelBuilder(<directory_to_export>)
tensor_inputs = tf.saved_model.utils.build_tensor_info(<inputs>)
tensor_outputs = tf.saved_model.utils.build_tensor_info(<outputs>)
```

`tf.saved_model.utils.build_tensor_info` 辅助函数帮助我们创建必要的输入和输出协议缓冲区。接下来，我们将为推理协议缓冲区创建签名：

```
inference_signature = (
    tf.saved_model.signature_def_utils.build_signature_def(
        inputs={'inputs': tensor_inputs},
        outputs={'predictions': tensor_outputs},
        method_name=tf.saved_model.signature_constants.PREDICT_METHOD_NAME
    )
)
```

`tf.saved_model.signature_def_utils.build_signature_def` 函数可用于创建签名定义协议缓冲区。创建推理签名后，我们将使用模型构建器的 `add_meta_graph_and_variables` 函数将其导出并保存：

```
bldr.add_meta_graph_and_variables(
    tflow_s,
    [tf.saved_model.tag_constants.SERVING],
    signature_def_map={'inference_results': inference_signature},
    legacy_init_op=<op_init>
)
bldr.save()
```

这将把模型作为协议缓冲区保存在导出目录中。

### 提供导出模型的服务

模型导出后，可以使用 `tensorflow_model_server` 启动或提供服务，命令如下：

```
tensorflow_model_server --port=9000 --model_name=<modelname> --model_base_path=<modelpath>
```

你可以将 `<>` 替换为相应的模型名称和模型导出的路径。

### 在云端部署

有许多云供应商可用于部署训练好的模型。在本节中，我们将了解使用 **Amazon Web Services** (**AWS**) 和 **Google Cloud Platform** (**GCP**) 的步骤。

### Amazon Web Services

AWS 提供多种产品和解决方案来支持 **机器学习** (**ML**)。首先，让我们看看如何使用 AWS 启动一个简单的机器，步骤如下：

1.  登录 AWS 后，你将看到以下屏幕：

    ![](img/Image00126.jpg)

2.  选择 **启动虚拟机** 选项。接下来，你将看到以下屏幕：

    ![](img/Image00127.jpg) AWS 入门屏幕

3.  点击 **开始使用** 进入下一个屏幕，如下所示：

    ![](img/Image00128.jpg) 输入你的实例身份名称

4.  输入一个名称（可能是你自己的名字）进入下一个屏幕：

    ![](img/Image00129.jpg) 选择操作系统

5.  选择用于部署的操作系统。Ubuntu 是一个不错的选择：

    ![](img/Image00130.jpg) 选择 Ubuntu 进行部署

6.  根据硬件需求选择实例类型：

    ![](img/Image00131.jpg)

7.  为了登录机器，出于安全考虑需要创建一个密钥对。为文件提供一个名称：

    ![](img/Image00132.jpg) 验证机器名称

8.  你应该看到状态为 **已完成**，如前面的截图所示。现在，你可以通过点击以下按钮切换到 EC2 控制台：

    ![](img/Image00133.jpg)

9.  启动实例会有一个短暂的等待时间。实例创建后，将出现一个用于登录的 IP：

    ![](img/Image00134.jpg)

10. 通过点击 **操作** 按钮并选择 **终止** 按钮，可以在需要时终止实例：

    ![](img/Image00135.jpg)

通过遵循上述步骤，可以创建具有所需硬件的实例，并部署 TensorFlow Serving 以供客户端查询推理。

### Google Cloud Platform

在 GCP 中，可以创建实例（类似于 AWS）并使用它们来提供模型服务。可以使用 Gmail 登录；访问 https://cloud.google.com/：

1.  点击以下按钮进入控制台：

    ![](img/Image00136.jpg)

2.  所有选项都可用于启动所需的实例。在 **Compute Engine** 下选择 **VM 实例**：

    在控制台上选择 VM 实例

3.  然后，点击 **创建实例**：

    ![](img/Image00137.jpg)

4.  现在，你可以指定所需的内核数和 CPU：

    ![](img/Image00138.jpg) 选择内核、内存和 GPU 的需求

5.  一段时间后，实例将可用：

    ![](img/Image00139.jpg)

可以通过浏览器或 SSH 客户端访问该实例，并可用于提供模型服务。

### 在移动设备上部署

在移动环境中部署模型具有多种优势，例如隐私性和零延迟，与云端相比。著名的移动平台，如 iPhone 和 Android，提供了许多 API，便于将模型部署到移动环境。

### iPhone

Apple 为 ML 相关应用引入了 CoreML2。更多详情请访问 https://developer.apple.com/machine-learning/。有一个专门的 **自然语言处理** (**NLP**) 框架。提供了用于分词、识别语言、**词性** (**POS**)、命名实体识别等的预构建 API。也可以训练自定义模型。CoreML 模型在 Apple 设备上使用速度很快。推理时数据无需离开设备。大多数 TensorFlow 模型都可以转换为 CoreML 模型。

### Android



Android 应用程序可以直接使用 TensorFlow 模型，无需进行大量修改。模型可以导出（类似于 TensorFlow Serving 中的导出）并在应用程序中使用。为了提高模型效率，可以使用 Graph Transform 工具提供的一套指令。这可以用来移除模型中用于训练的部分，从而减小模型大小。

### 总结

在本章中，我们探讨了部署用于 NLP 任务的训练模型的各种方法。首先，我们学习了通过量化来提高模型性能，并了解了更快的推理方法。接着，我们看到了如何使用 TensorFlow Serving 来部署模型，以实现更快且可扩展的推理。最后，我们解释了通过 AWS 和 GCP 进行云部署。我们以简要概述一些移动平台上的部署作为结束。

在最后一章中，我们概述了部署训练模型并在云中提供服务的方法。掌握了这些知识，你可以进一步探索如何将你自己的模型部署到生产环境中。

![](img/Image00052.gif)

### 留下评论 - 让其他读者了解你的想法

请在你购买本书的网站上留下评论，与他人分享你对本书的看法。如果你是从亚马逊购买的本书，请在本书的亚马逊页面上为我们留下诚实的评论。这至关重要，这样其他潜在读者才能看到并利用你公正的意见来做出购买决定，我们也能了解客户对我们产品的看法，作为作者，我也可以看到你对本书的反馈。这只会花费你几分钟的时间，但对其他潜在客户和我们的作者来说非常有价值。谢谢！

### 索引

**A**

`抽象式摘要`

关于 158

数据准备 159 , 160 , 161 解码器 158

解码器网络 162 编码器网络 162 编码器-解码器架构 158 构建图 164 推理 167

使用 GRU 进行新闻摘要 159

序列到序列 164

TensorBoard 可视化 168

训练 165

`激活函数`

关于 53

双曲正切 55 修正线性单元 (ReLU) 55 sigmoid

54

`Amazon Lex`

参考链接 23

`Amazon Web Services (AWS)`

关于 274

用于在云中部署训练模型 274 , 277

自然语言处理 (NLP) 应用程序，聊天机器人 23

指代消解 21

实体链接 13

机器理解 (MC) 19

命名实体识别 12 , 13

自然语言推理 (NLI) 16

问答 23 关系

抽取 17

语义解析 17

语义角色标注 (SRL) 16

情感分析 11

说话人识别 25

口语对话系统 26

SQL 查询生成 17

文本转语音 23 , 24

文本翻译 14

文本蕴含 (TE) 21

语音转文本 25

网站搜索 22

`人工智能 (AI)` 52

`音频信号表示` 221 , 222

**B**

`bAbI 对话数据集`

关于 183

原始数据格式 185

`反向传播` 58

`词袋分类器`

训练 49 , 50

`批归一化` 61

`双向 GRU (G)` 249

`双向 LSTM` 129

`大脑疲劳` 128

`Brown 语料库` 38

**C**

`CBOW 模型`

关于 74

与 skip-gram 模型比较 74

`聊天机器人`

数据向量化 188

以 QA 格式加载对话数据集 186 包装记忆网络模型 190 在 TensorFlow 中编写 186

`Cloud Natural Language`

参考链接 11

深度学习文本分类模型的组件

深度表示 96

嵌入层 96

全连接部分 96

`计算机统一设备架构`

`(CUDA) 库`

关于 65

参考链接 65

`条件随机场 (CRF)` 129

`连接时序分类 (CTC)` 232 成分句法分析

参考链接 27

`连续词袋 (CBOW)` 70 , 72 卷积池 (CB) 249

卷积池高速网络

双向 GRU (CBHG) 249

`卷积神经网络 (CNN)`

关于 62 , 90 , 116 , 178 , 249

卷积核 62

最大池化 63

用于按主题对新闻文章进行分类 102 ,

105 , 107

`指代消解`

参考链接 21

`CUDA 深度神经网络 (CU-DNN) 库` 参考链接 66

**D**

`数据准备`

关于 255

准备音频数据 257

准备文本数据 256

`数据`

关于 117

描述 117

用于文本分类 91

`决策树` 129 解码器 158

深度学习文本分类模型组件 95

`深度学习`

关于 52

激活函数 53

卷积神经网络 (CNN) 62 命名实体识别 (NER) 129 神经网络 56

训练神经网络 58

感知机 53

循环神经网络 (RNN) 63

`DeepSpeech 架构`

语音转文本 226

`DeepSpeech 模型`

关于 226

音频数据预处理 228 , 229

创建 230 , 232 , 235

语音录音数据集 227

TensorBoard 可视化 235 , 236

`对话数据集`

关于 183

bAbI 对话数据集 183

`doc2vec`

关于 85

文档嵌入可视化 86 , 87 , 89

文档嵌入 83 dropout 61

**E**

`嵌入` 72

`编码器` 158

`编码器-解码器架构` 158 实体分块 128

实体抽取 128

实体识别 128

实体链接 13

`探索性分析`

关于 30

文本分析 34 , 37

`抽取式摘要` 156

**F**

`每秒浮点运算次数 (FLOPS)` 使用 MobileNets 268 , 271 提高性能 267

权重量化 268

`遗忘门` 64

**G**

`门控循环单元 (GRU)`

关于 90 , 148 , 209

生成 Linux 内核代码 149 , 150 , 151 , 152 , 154

`通用处理-图形处理单元 (GPGPU)`

关于 64

计算机统一设备架构 (CUDA) 库 65

CUDA 深度神经网络 (CU-DNN) 库 66

`gensim 摘要器`

使用 156

`地缘政治实体 (GPE)` 40

`GloVe 嵌入`

用于迁移学习 107 , 109

`目标导向对话系统` 183

`Google Cloud Platform (GCP)`

关于 274

用于在云中部署训练模型 278 , 281

`Google Cloud Speech-to-Text`

参考链接 25

`Google Cloud Text-to-Speech`

参考链接 24

`Google Translate 服务`

参考链接 198

`梯度下降` 59

`Griffin-Lim 算法` 248

`Groningen Meaning Bank (GMB)` 130

**H**

`隐马尔可夫模型 (HMM)` 129 , 202 , 219 高速网络 (H) 249 双曲正切 55

`超参数` 58

**I**

`可懂度` 240

**K**

`Keras 库` 69

`Keras`

用于实现 Tacotron 253

`卷积核` 62

`知识库 (KB)` 184

**L**

`L1 和 L2 归一化` 61

`潜在狄利克雷分配 (LDA)` 92

`学习过程` 53

`语言数据联盟 (LDC)` 227 Linux 内核代码

使用 GRU 生成 149 , 150 , 151 , 154 使用 GRU 训练 152

`长短期记忆 (LSTM)` 64 , 90 , 129 , 148 , 223

`LSTM 模型`

用于口语数字识别 222 , 224

**M**

`机器理解 (MC)` 19

`机器学习 (ML)`

关于 8 , 52 , 90 , 116 , 274

参考链接 281

`机器翻译`

神经机器翻译 (NMT) 202

概述 198

统计机器翻译 (SMT) 199 最大池化 63

`最大熵 (ME) 模型` 129

`平均意见得分 (MOS)` 241

`梅尔频率倒谱系数特征` 221 记忆网络模型

训练聊天机器人模型 191

在测试集上评估聊天机器人 193

与聊天机器人交互 193 类

构造函数 190

实现 194

交互式对话示例 195 词

嵌入查找，词汇表构建 191

在聊天机器人类中包装 190

`记忆网络`

关于 173 , 196

在 TensorFlow 中编写聊天机器人 186

类构造函数 176 对话

数据集 183

扩展用于对话建模 182

用于问答 174

实现 181

输入模块 177

记忆模块 178

输出模块 180

流程概述 175

问题模块 178

在 TensorFlow 中编写 176 移动设备

Android 模型部署 281

iPhone 模型部署 281

模型部署 281

`模型`

CNN 建模 121

推理 126

文本编码 119

训练 117 , 123

`多标签分类`

关于 111

注意力网络 113

二元相关性 111

深度学习 111

多层感知机 (MLP) 111

**N**

`命名实体分块器` 40 命名

`实体识别 (NER)`

关于 8 , 39 , 128

使用 TensorFlow 编码 132 使用数据 129 , 130

改进 146 模型 131




# 预训练词嵌入，深度学习中的效果 135 与深度学习 129

# 词嵌入 131, 132 自然语言推理 (NLI) 16 自然语言处理 (NLP)

关于 8, 28, 52, 173, 281

应用 11, 26

词袋模型 10

概念 8

语料库 9

N-gram 10

段落 9

短语和单词 10

句子 9

术语 8

文本语料库 9

# 自然语言工具包 (NLTK)

关于 28

安装 28, 29

模块，安装 29

# 自然语言理解 (NLU) 173 自然度 240

# 神经机器翻译 (NMT)

关于 198, 202

注意力机制，使用 205

数据准备 205, 206, 207

解码器网络 209 编码器网络 208 编码器-解码器网络 202, 203

编码器-解码器，带注意力机制 204

图，构建 211

推理 214, 215, 216

序列到序列模型 210

TensorBoard，可视化 217

训练 212, 214

# 神经网络，训练

关于 58

反向传播 58

梯度下降 59

随机梯度下降 60

### 神经网络

关于 56

独热编码 57

# 新闻文章

按主题分类，使用 CNN 102, 105, 107 噪声对比估计 (NCE) 77

## **O**

独热编码 57 开放式对话系统 183

## **P**

PageRank 156

段落向量分布式记忆 (PV-DM) 85 段落向量 – 分布式词袋 (PVDBOW) 85

词性 (POS) 9, 28, 130, 281

宾夕法尼亚树库 38 感知机 53

占位符，Tensorflow 133 Porter 词干提取器 32 POS 标注器

训练 40, 42, 44

# POS 标注

关于 37, 38

应用 39

预训练词嵌入，命名实体识别 (NER)

效果 135

神经网络，架构 137, 138 预测，解码 139, 140 训练 140, 141, 145, 146

## **Q**

# 问答 (QA)

关于 173

数据集 174

用于 174 的记忆网络

任务 173

Quora 117

## **R**

修正线性单元 (ReLU) 53, 55, 226, 248 循环神经网络 (RNN) 关于 63, 90, 129, 148, 178, 219 长短期记忆 (LSTM) 64 用于生成文本 148

# 正则化

关于 60

批归一化 61

丢弃法 61

L1 和 L2 归一化 61 关系抽取 17 RNN 模型构建，用于语音识别 220

用于识别 YouTube 视频评论中的垃圾信息 97, 100, 102

## **S**

语义解析 17 语义角色标注 (SRL)

参考链接 16

sentence2vec 83, 84

# 情感分类器

训练，用于电影评论 44, 45, 46, 48 情感

分析 11

短时傅里叶变换 (STFT) 242, 252

sigmoid 54

### skip-gram 模型

关于 72, 74

构建 75, 76, 77, 78

比较，与 CBOW 模型 74

词嵌入，可视化 78, 79, 81, 82 垃圾信息

识别，使用 RNN 模型在 YouTube 视频评论中 97, 100, 102 说话人识别

参考链接 25

# 语音识别

关于 219

RNN 模型，为其构建 220 最先进的，使用 236

### 语音转文本

使用 DeepSpeech 架构 226 口语对话系统 26 口语数字识别 LSTM 模型，使用 222, 224 最先进的

用于，抽象文本摘要 169, 170, 171

用于，语音识别 236

# 统计机器翻译 (SMT)

关于 198, 199

使用 NLTK 200, 202

词干提取 32

随机梯度下降 60 停用词

关于 33

移除 33

# 摘要

使用 gensim 156

支持向量机 (SVMs) 129

## **T**

# Tacotron，架构

注意力机制 263

注意力 RNN 262

CBHG，后处理 260

解码器 RNN 262

编码器 260

参数，定义 263

预网络块 260

### Tacotron

关于 247

架构，实现 260

数据准备 255

数据集 254

实现，使用 Keras 253

测试 265

训练 265

标注方案 130

### TensorBoard

使用 68

可视化 224, 226

# TensorFlow 代码，命名实体识别 (NER) 输入，提供 133

词嵌入 133, 135

### TensorFlow Serving

关于 271

导出模型，服务 273

训练模型，导出 273

## TensorFlow

关于 64

示例 67

Hello world! 示例 66

安装 66

安装链接 272

Keras 库 69

# 文本分析

参考链接 13

文本预处理 30

### 文本摘要

关于 155

抽象摘要 158

抽取式摘要 156 最先进的，用于抽象文本摘要 169 最先进的，用于抽象文本摘要 171

# 文本转语音 (TTS)

关于 239

架构，细节 252

基于注意力的解码器 251

编码器 248

基于 Griffin-Lim 的后处理模块 252 在深度学习中 246

局限性 252

梅尔标度 242, 243, 245

自然度，与可懂度 240

概述 240

频谱图 242, 243, 245

系统，性能 241

Tacotron 247

传统技术 241

WaveNet 246

# 文本

探索性分析 34, 36, 37

生成，使用 RNNs 148

TextRank 算法 156

# 文本蕴含 (TE)

参考链接 21

思想向量 158

分词 30, 31

分词器 30

### 主题建模

关于 13, 90, 91, 94

与文本分类对比 95

### 训练模型

部署，在云端 274

部署，使用 Amazon Web Services (AWS) 在云端 274, 277

部署，使用 Google Cloud Platform (GCP) 在云端 278, 281

# 迁移学习

使用 GloVe 嵌入 107, 109

## **W**

WaveNet 247

词嵌入 131

词错误率 (WER) 238

### 词向量

关于 70

CBOW 模型 74

经典方法 71, 72

skip-gram 模型 74

Word2vec 72, 73

Word2vec 83


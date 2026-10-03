
# ChatGPT Java 编程实用指南

> 原文：[Practical Java Programming with ChatGPT:](https://annas-archive.org/md5/d2af62694cb06957b1167a35690c370a)
> 译者：[飞龙](https://github.com/wizardforcel)
> 协议：[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

![cover](img/practical-java-programming-with-chatgpt-cover.jpg)

![image](img/practical-java-programming-with-chatgpt-cover.jpg)

## 献给

*我深爱的妻子，Jenny*
*我的孩子们，Julie和Rosalie
和他们的家人*

## 关于作者

Alan S. Bluck是 ASB 软件开发有限公司的总监，同时也是系统架构师顾问，提供从高级技术设计到代码开发指导、FileNet 核心产品的安装和配置等一系列服务。

2022 年被提名为 IBM 冠军，并在 2023 年再次当选，作者已经出版了 5 本技术书籍和超过 30 篇 ResearchGate 论文，这些论文均可免费下载。

他负责现有和新 FileNet 系统的高级分析和配置。他还负责指导和解决高级系统和问题。

他在商业和科学系统中拥有超过 45 年的软件开发经验；作为项目经理/分析师开发人员有 5 年经验，作为 12 名软件工程师团队的软件开发经理有 11 年经验，作为技术顾问有 11 年经验，作为解决方案架构师有 20 年经验。

## 关于审稿人

吉尔·梅特卡夫拥有漫长而多样化的职业生涯，最初作为一名工业微生物学家在一家石油公司工作，参与有关重金属微生物采矿和废弃油井提高采收率的项目。此后，他在一家大型制药公司工作了多年，担任过多个角色，包括项目经理、开发团队领导和网络管理员。在这段时间里，他为临床试验管理开发了软件，以及医院用于管理癌症患者的关键工具。在他作为解决方案架构师在软件行业工作的许多年里，他在许多领域和行业中积累了丰富的经验，尤其是在金融技术领域，但也包括制造业、物流和能源市场。他对许多软件领域有深入的了解，包括与现代商业实践相关的领域。这些包括文档和内容管理、案例管理、业务流程管理和流程自动化、文档生命周期管理、身份管理和在线银行技术。他被认为是行业内的专家。与许多知名银行和机构合作，他带来了广泛的知识和对细节的敏锐洞察力，同时能够看到并理解更广泛的图景。这使得他能够成功地解决大型金融机构面临的难题。他的洞察力和创新方法已在许多案例和应用中得到应用，为整个行业带来了成功。

他现在是一名拥有超过 25 年软件行业经验的软件架构师。他在为许多知名企业设计和实施解决方案方面发挥了关键作用，并在过去十年里主要与金融科技解决方案合作。他在文档捕获、文档管理、业务自动化和身份管理领域拥有众多资质。他最近一直在研究移动银行应用程序的配置文件管理和无密码认证方法。吉尔认为，成功的软件架构的关键在于一系列基本技能；对软件的理解只是其中之一。同样重要的是一些更软性的能力，例如能够向非技术性受众（如用户和主管）解释复杂的软件概念，能够看到解决方案的全面图景（包括风险和陷阱），以及能够从往往是模糊的愿望清单中提炼出需求。他说，为解决方案设计做准备通常是“同时进行外推和内插的练习！”。他是多个专业协会的成员，包括英国特许信息系统协会、身份管理协会和国际软件架构师协会。

## 致谢

在我撰写这本书的过程中，有几个人我想要感谢他们持续和持续的支持。首先，我想要感谢我的妻子 Jenny，她不断地鼓励我写这本书——没有她的支持，我无法完成这本书。

我对 ResearchGate 网站的支持表示感谢，自 2019 年以来，该网站已保存了我超过 30 篇免费出版物，其中大部分我在本书中进行了引用。

我还要感谢 AVA Orange 团队的支持和奉献，这使我能够在如此短的时间内出版这本书，并在生产过程中更新材料，因为人工智能软件是一个快速发展的领域，涵盖了广泛的应用。

我还要感谢 Giles Metcalf，本书的技术审稿人，感谢他的勤奋和有益的建议。

## 前言

本书中的问题与 Java 程序软件开发相关，这些问题是针对 ChatGPT 安卓手机应用提出的。这些问题基于以前的发展（许多算法最初需要花费数天时间编写）。这些回应令人惊讶，并在几秒钟内出现！在这本书中，我们以 ChatGPT 提供的示例 Java 代码为例，使用最新的 Eclipse IDE 进行实现。我们还确定，ChatGPT 生成的所有基础代码均可免费使用！

ChatGPT 为 Java 程序员提供了加速代码编写的能力。软件开发人员、程序员和软件工程师可能需要花费数天时间编写应用程序的代码。在这本书中，我们通过示例描述了可用于 ChatGPT 来自动化 ChatGPT Java 代码生成过程的提示。

本书包含与软件开发相关的问题，这些问题（以粗体显示）是针对 ChatGPT 安卓手机应用提出的。然后我们描述了实现工作 Java 代码的详细步骤并验证结果。

本书分为13 章，旨在为 Java 程序员、IT 顾问、系统和解决方案架构师提供示例，他们拥有基本的通用 IT 知识。本书提供了使用 OpenAI ChatGPT 服务器系统和前端 AI 系统开发 Java 编程解决方案的工作模板，这些示例用于支持开发者开发用于数据处理、数学分析和文档管理程序，以及用于制造业、银行和保险公司的实施。

第一章涵盖了与软件开发相关的问题，这些问题（以粗体显示）是针对 ChatGPT 3.5 AskAI“手机应用”提出的。我们还涵盖了 ChatGPT 作为网络应用和安卓移动“手机应用”的安装。描述了响应的版权问题和 ChatGPT 的基本使用。

第二章讲述了用于测试 ChatGPT 对良好编程实践知识了解的 ChatGPT 提示。我们要求它定义它对“SOLID”原则的了解，它几乎立即就做到了。以下输出只是介绍：

“SOLID 是一组由罗伯特·C·马丁（也称为 Uncle Bob）提出的面向对象编程原则。这些原则旨在使软件设计更加健壮、灵活和易于维护。以下是 SOLID 原则的简要概述以及它们如何应用于 Java：”

第三章讲述了使用 OpenAI Java API 与 ChatGPT AI 系统接口所需的 Java 代码。ChatGPT 提供了一个使用 OkHttp 库向 API 发送请求的示例。为了使用 API，我们描述了获取 OpenAI API 密钥所需的方法。

第四章讲述了提出的问题，以提供一个用于使用二分查找的 Java 程序代码。二分查找方法接受一个整数排序数组和要搜索的目标整数。如果找到目标整数，则返回它在数组中的索引，如果没有找到，则返回-1。

第五章我们介绍了最新开源 Eclipse Java IDE（Eclipse IDE 2023-06 R – Eclipse IDE for Java Developers）的下载和安装，以及如何在 MS Windows 10 和 RedHat Enterprise Linux（RHEL 8.x）上逐步安装。然后，我们通过创建 Java BinarySearch 项目并检查 Java 程序输出，详细描述了二分查找程序的实现和验证。

第六章讲述了对 MP4 音乐文件的傅里叶分析，以分离乐器和人声。这是一个复杂任务，涉及多个步骤，如解码 MP4 文件、执行信号处理以及应用源分离技术。ChatGPT 提供了所需步骤的概述指南，并为每个步骤建议了一些库。ChatGPT 还提供了一个更简单的任务，即使用 Java 代码对正弦波的傅里叶分析，并为该任务提供了完整的可工作代码。

第七章介绍了 ChatGPT 生成的用于快速傅里叶变换（FFT）的 Java 代码。ChatGPT 被要求提供示例 Java 代码来演示快速傅里叶变换。显示了一个示例 Java 代码，它使用 Apache Commons Math 库演示了快速傅里叶变换（FFT）。

第八章讲述了 ChatGPT 生成的用于索引文档并输出关键词及其相关文档页码的 Java 代码示例。ChatGPT 提供的代码创建了一个文档及其相关关键词的索引，使用 Lucene 库。它还允许根据关键词搜索文档，并返回文档路径。

第九章描述了 ChatGPT 如何被提示提供一个 Java 代码，用于从测量不透明材料截面尺寸分布来计算粒子尺寸分布的 Saltikov 方法。ChatGPT 生成的代码提示用户输入测量的截面数量、每个截面的尺寸和曲线下的面积。然后它使用 Saltikov 方法计算粒子尺寸分布并打印结果。

第十章解释了 ChatGPT 如何生成 Java 代码来逆一个三角矩阵以获得多项式的系数。ChatGPT 被提示编写一个示例 Java 程序，其中包含逆三角矩阵以获得多项式系数的代码，作为一组多项式方程的结果。创建的 Java 代码提示用户输入多项式的次数和一组多项式方程的系数。然后它使用高斯消元法逆矩阵并获取多项式的系数。最后，它打印出多项式的系数。

第十一章讲述了如何使用 ChatGPT 生成示例 Java 代码，将文档存储在最新的 IBM FileNet 文档管理系统，使用 FileNet Java API。ChatGPT 生成的代码，在下载一些额外的库之后，建立了与 FileNet 服务器的连接，创建了一个新文档，设置了文档属性，添加了内容，保存了文档，并将其存入指定的对象存储文件夹。

第十二章讨论了 ChatGPT 在程序开发方面的结论和未来。我们描述了 ChatGPT 3.5 在 2021 年 9 月的知识截止点，以及 OpenAI 基金会随后为增强这个知识库和快速开发目前发布的 beta ChatGPT 4.0 所进行的持续发展。我们还为 ChatGPT 5.0 未来版本的路线图提供了一些指示。

第十三章提供了附录，包括参考文献和额外的 ChatGPT 问题，包括关于其他支持 AI 开发的 IBM 系统以及量子计算发展对 AI 处理的影响的信息。

## 下载代码

打包和彩色图像

请点击链接下载

书籍的代码打包：

[`github.com/OrangeAVA/Practical-Java-Programming-with-ChatGPT`](https://github.com/OrangeAVA/Practical-Java-Programming-with-ChatGPT)

书籍的代码打包和图像也托管在

[*https://rebrand.ly/6821ed*](https://rebrand.ly/6821ed)

如果代码有更新，它将在现有的 GitHub 仓库中更新。

## 错误清单

我们在 Orange Education Pvt Ltd 的工作中感到无比自豪，并遵循最佳实践以确保我们内容的准确性，为我们的订阅者提供令人愉悦的阅读体验。我们的读者是我们的镜子，我们利用他们的反馈来反思和改进在出版过程中可能发生的任何人为错误。为了让我们保持质量并帮助我们接触到可能因任何意外错误而遇到困难的读者，请通过以下方式与我们联系：

errata@orangeava.com

您的支持、建议和反馈非常受赞赏。

## 你知道吗？

你知道吗，Orange Education Pvt Ltd 提供每本书的电子书版本，包括 PDF 和 ePub 文件？您可以在[www.orangeava.com](http://www.orangeava.com)升级到电子书版本，并且作为印刷书客户，您有权获得电子书副本的折扣。想了解更多详情，请联系我们：info@orangeava.com。

在[www.orangeava.com](http://www.orangeava.com)，您还可以阅读一系列免费的技术文章，订阅各种免费通讯，并享受 AVA™书籍和电子书的独家折扣和优惠。

## 侵权

如果您在互联网上以任何形式发现我们作品的非法副本，如果您能提供位置地址或网站名称，我们将不胜感激。请通过info@orangeava.com与我们联系，并提供材料的链接。

## 您有兴趣与我们合作撰写书籍吗？

如果您在某个领域有专业知识，并且您有兴趣撰写或为书籍做出贡献，请通过business@orangeava.com与我们联系。我们正在努力帮助开发者和技术专业人士了解全球正在发生的科技发展和创新，并建立一个相信知识通过分享和学习他人而获得最佳效果的社区。请与我们联系，了解我们的受众需求以及您如何成为这一教育改革的一部分。我们也欢迎技术专家的想法，并帮助他们为其领域构建学习和发展的内容。

## 评论

请留下评论。一旦您阅读并使用了这本书，为什么不在您购买它的网站上留下评论呢？潜在的读者可以查看并使用您的客观意见来做出购买决定。Orange Education 的我们非常希望了解您对我们产品的看法，我们的作者也可以从您的反馈中学习。谢谢！

想了解更多关于 Orange Education 的信息，请访问[www.orangeava.com](http://www.orangeava.com)。

## 目录

1. ChatGPT 入门

简介

结构

AI 建议的书籍标题

AI 生成 Java 代码的版权法律

为免费 ChatGPT V. 3.5 创建账户

安装和使用 Android 手机应用，Ask AI

为订阅 ChatGPT-4 创建账户

结论

需要记住的要点

多项选择题

答案

问题

关键术语

2. Java 编程 - ChatGPT 所述的最佳实践

简介

结构

SOLID 原则

Java 代码缩进的最佳实践

SOLID 代码示例

单一职责原则 (SRP)

开放/封闭原则 (OCP)

Liskov 替换原则 (LSP)

接口隔离原则 (ISP)

依赖倒置原则 (DIP)

结论

需要记住的要点

多项选择题

答案

问题

关键术语

3. 开发用于利用 ChatGPT API 的 Java 代码

简介

结构

ChatGPT API 概述

验证建议的 API 代码

访问 ChatGPT 引用的 OkHttp Java 库 Jar 文件

访问 ChatGPT 秘密 API 密钥

使用 ChatGPT 模型 ID

结论

需要记住的要点

多项选择题

答案

问题

关键术语

4. 使用二分查找的 Java 程序

简介

结构

AI 提示和响应

使用 Eclipse Java 代码进行 Java 代码验证

结论

需要记住的要点

多项选择题

答案

问题

关键术语

5. 最新开源 Eclipse Java IDE 的安装

简介

结构

下载 Eclipse Java IDE

使用 Eclipse IDE 验证二分查找代码

困惑度

创建 Java BinarySearch 类

运行 Eclipse Java 程序

二分查找验证 Java 程序输出

结论

需要记住的要点

多项选择题

答案

问题

关键术语

6. ChatGPT 生成的傅里叶分析 Java 代码

简介

结构

MP4 傅里叶分析 Java 代码

根据 OpenAI ChatGPT 的 MP4 傅里叶分析 Java 代码

使用 Eclipse Java 程序项目验证 MP4 傅里叶分析的 Java 代码

ChatGPT 生成的用于正弦波傅里叶分析的 Java 代码

使用 Eclipse Java 验证正弦波傅里叶分析的 Java 代码

结论

需要记住的要点

多项选择题

答案

问题

关键词

7. ChatGPT 生成的用于快速傅里叶变换的 Java 代码

引言

结构

AI 快速傅里叶变换 Java 代码 ChatGPT 提示的 Java 程序

使用 Eclipse Java 程序项目验证快速傅里叶变换 Java 代码

结论

需要记住的要点

多项选择题

答案

问题

关键词

8. ChatGPT 生成的用于索引文档的 Java 代码

引言

结构

ChatGPT 生成的用于索引文档的关键词和页码的 Java 代码

使用 Eclipse Java 程序项目验证文档索引 Java 代码

结论

需要记住的要点

多项选择题

答案

问题

关键词

9. ChatGPT 生成的用于 Saltikov 粒子分布的 Java 代码

引言

结构

ChatGPT 生成的用于 Saltikov 确定粒子尺寸分布的 Java 代码

Saltikov 确定粒子的尺寸分布 - 使用新的 Eclipse IDE 项目验证 Java 代码

结论

需要记住的要点

多项选择题

答案

问题

关键词

10. ChatGPT 生成的用于求逆三角矩阵的 Java 代码

引言

结构

ChatGPT 生成的用于求逆三角矩阵以获得多项式系数的 Java 代码

通过逆三角矩阵求多项式系数 - 使用 Eclipse Java 程序项目验证 Java 代码

验证测试 1

验证测试 2

魔方阵示例

结论

需要记住的要点

多项选择题

答案

问题

关键词

11. ChatGPT 生成的用于在 IBM FileNet 系统中存储文档的 Java 代码

引言

结构

ChatGPT 生成的 Java 代码用于存储最新的 IBM FileNet 文档管理系统中的文档

在最新的 IBM FileNet 文档管理系统中存储文档 - 使用 Eclipse Java 程序项目进行 Java 代码验证

结论

要点

多项选择题

答案

问题

关键术语

12. 结论和 ChatGPT 在程序开发中的未来

引言

结构

结论和 ChatGPT 在程序开发中的未来

AI 和 ChatGPT 的未来

AI 偏见对响应的影响

ChatGPT 取代人们的职业

使用您自己的附加数据构建自定义 ChatGPT

使用 AI 迁移学习

IBM 和 Watsonx 生成式 AI

安全威胁和隐私问题

替代代码助手 AI 软件 - 自动编码程序的 ChatGPT 替代方案

Llama 2 代码 AI 免费使用

设置 Jupyter Notebook 环境

GPT4All 及其工作原理

GitHub Copilot

Google Duet AI

Codeium

CodeWhisperer

Falcon-180B

结论

要点

多项选择题

答案

问题

关键术语

13. 附录 - 额外问题的附录

引言

结构



# 附录 A – ChatGPT 的更多 AI 问题

# 附录 B - ChatGPT 常见问题及答案

## 常见问题解答（来自网站）

# 附录 C – ASB 软件开发有限公司出版物

## 分子生物学安装 - ASB 软件开发有限公司出版物

## IBM 安装 - ASB 软件开发有限公司出版物

## 联系方式

## 结论

## 要点

## 多项选择题

## 相关

## 答案

## 问题

## 关键术语

## 参考文献

## 索引

# 第一章

# 开始使用 ChatGPT

# 引言

本书包含与 Java 软件开发相关的问题，这些问题（**粗体**）是向 OpenAI 组织、AI 软件、ChatGPT 3.5、使用安卓手机应用 Ask AI 提出的。

这些问题基于我之前的发展（许多算法最初需要花费数天时间编写，而且大多数是用 Fortran IV 语言编写的）。

响应令人惊讶，并且几乎在瞬间出现！

在本章中，我们将介绍如何将 ChatGPT 作为网络应用程序安装，并使用安装在 Android 手机上的 Ask AI ChatGPT 前端界面应用程序。

我们还涵盖了当前响应的版权所有法律和 ChatGPT 的基本使用方法。

# 结构

在本章中，我们将讨论以下主题：

+   AI 建议的书籍标题

+   AI 生成 Java 代码的当前版权法律

+   为免费 ChatGPT 3.5 版本创建账户

+   为订阅版 ChatGPT-4 版本创建账户

# AI 建议的书籍标题

为了说明使用 ChatGPT 3.5（截止到 2021 年 9 月有一个互联网知识库）的 Ask AI 移动应用程序的提示和响应，以下问题被提出。（所有问题都用**粗体**表示，ChatGPT AI 的响应用*斜体*表示）

我想写一本关于使用 ChatGPT 帮助 Java 程序员的书籍。你能为我建议一个对他们有吸引力的书名吗？

*当然可以！以下是一些关于使用 ChatGPT 帮助 Java 程序员的书籍标题建议：*

1.  *"用 ChatGPT 掌握 Java：释放 AI 增强编程技能"*

2.  *"Java 程序员用 ChatGPT：革新您的编码体验"*

3.  *"AI 驱动 Java 开发者：释放 ChatGPT 的力量"*

4.  *"Java 编程变得更聪明：利用 ChatGPT 提高效率和生产力"*

5.  *"ChatGPT 伴侣：用 AI 辅助工具赋能 Java 程序员"*

6.  *"对话式编码：借助 ChatGPT 的智能指导掌握 Java"*

7.  *"利用 ChatGPT 增强 Java 开发：您的 AI 编程助手"*

8.  *"智能 Java 开发者：利用 ChatGPT 提高效率"*

9.  *"AI 辅助 Java 编程：与 ChatGPT 一起开拓新领域"*

10. *"在 AI 时代进行 Java 编程：利用 ChatGPT 取得成功"*

*请随意定制这些建议，或者告诉我你是否需要更多选项！*

**粗体**标题（由 Ask AI 应用提出的第七个标题）被选中。这个标题被选中是因为它强调了程序员的作用。应仔细验证由 AI 软件生成的代码。（已知其产生过有误的结果！）

# AI 生成 Java 代码的版权法律

媒体上对 ChatGPT 提供的响应的法律地位存在一些争议。目前有几个具体领域正在挑战 AI 响应的合法性，例如，一些作者认为他们的版权可能因 2021 年用于训练 ChatGPT 的网页“抓取”过程中获取的响应数据的复制而被侵犯。

当前英国版权法中 AI 软件输出的法律地位使得这一职位变得复杂：

“*根据英国法律，目前禁止人工智能拥有版权（甚至承认是人工智能创建的），因为它不是人类，因此不能根据版权、设计和专利法案被视为作者或所有者。鉴于英国政府对人工智能咨询的回应，这种立场在不久的将来不太可能改变。*”

参见：[`www.port.ac.uk/news-events-and-blogs/blogs/security-and-risk/chatgpt-what-the-law-says-about-who-owns-the-copyright-of-ai-generated-content`](https://www.port.ac.uk/news-events-and-blogs/blogs/security-and-risk/chatgpt-what-the-law-says-about-who-owns-the-copyright-of-ai-generated-content)

注意

*在许多其他网站上发现了讨论与版权相关的法律要求的文章，如下：*

世界知识产权组织（WIPO），目前（在许多其他声明和更多相关问题的背景下！）表示：

“*人工智能应用越来越能够生成文学和艺术作品。这种能力为版权制度提出了重大的政策问题，版权制度始终与人类的创造性精神以及尊重和奖励人类创造性的表达密切相关。关于将版权归因于人工智能生成作品的立场将触及版权制度存在的社会目的的核心。如果人工智能生成作品被排除在版权保护资格之外，版权制度将被视为鼓励和优先考虑人类创造力尊严而非机器创造力的工具。如果赋予人工智能生成作品版权保护，版权制度将倾向于被视为优先考虑消费者能够获得最大数量的创意作品，并将人类和机器创造力视为具有同等价值。*”

完整论文可以从世界知识产权组织（WIPO）免费下载，涵盖了人工智能知识产权的许多方面，并提出了更多附加的、非常有趣的问题。该文件可以作为 PDF 文件（`wipo_ip_ai_2_ge_20_1_rev.pdf`）下载，下载地址如下：

[`www.wipo.int/edocs/mdocs/mdocs/en/wipo_ip_ai_2_ge_20/wipo_ip_ai_2_ge_20_1_rev.pdf`](https://www.wipo.int/edocs/mdocs/mdocs/en/wipo_ip_ai_2_ge_20/wipo_ip_ai_2_ge_20_1_rev.pdf)

以下参考资料 [`sprintlaw.com.au/articles/chatgpt-copyright-issues/`](https://sprintlaw.com.au/articles/chatgpt-copyright-issues/) 中有关于澳大利亚版权法在人工智能生成内容方面的以下声明：

*"澳大利亚案例法已裁定，人工智能系统不能拥有知识产权（因为它不是自然人）。这一点在 Thaler 诉专利专员[2021]案中得到了广泛讨论——我们在这里对此案有更多介绍。*”

*因此，当涉及到版权时，一般规则是 AI 生成的内容不受版权法保护。*

智力财产权法律实践杂志在以下链接中有一篇文章：

见：(第 17 卷，第 3 期，2022 年 3 月，第 321-326 页，https://doi.org/10.1093/jiplp/jpac013)

同样，请参阅以下链接：https://academic.oup.com/jiplp/article/17/3/321/6550465

以下段落：

例如，欧洲专利局（EPO）最近在上诉中确认了 DABUS 申请 EP 18 275 163 和 EP 18 275 174 的拒绝。虽然该决定尚未公开，但欧洲专利局明确表示“只有人类发明者才能成为发明者”以及“机器不能将任何权利转让给申请人。”²³除非通过国际法寻求——并希望实现——协调，否则在国家层面的干预只会带来不一致的风险。相反，根据上诉法院在*Thaler v Comptroller General of Patents*²⁴案件中的判决，当前的英国立场是一种相对的法律确定性——我们知道 AI *不能* 被列为发明者，并且从经验上看，没有任何迹象表明有迫切需要改变这一点。”

要了解 AI 对版权问题的看法，向使用 ChatGPT 3.5 的 Ask AI 提出了关于将 AI 生成内容用于商业目的的意见。

我可以使用 ChatGPT 的输出进行商业用途吗？

使用 ChatGPT 3.5 的 Ask AI 移动应用程序给出了以下回应：

*“将 OpenAI 的 GPT 模型（如 ChatGPT）的输出用于商业目的可能受到某些限制，并需要从 OpenAI 获得适当的许可或许可。*

*OpenAI 的 GPT 模型受多个许可的约束，包括 Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)许可。*

*本许可允许在适当归属的情况下，非商业用途和分发由模型生成的输出，只要结果作品是在相同或类似许可下分发。*

*如果您打算将 ChatGPT 的输出用于商业目的，您应咨询 OpenAI 或法律专业人士，以确保您拥有适当的许可和权限。此外，您应了解与 AI 生成内容在商业应用中使用相关的任何潜在伦理或法律问题。*

CC BY-NC-SA 4.0 Creative Commons，Attribution-ShareAlike 4.0 许可允许他人修改和基于许可材料进行构建，甚至用于商业目的，只要作者得到认可，并且材料在相同条款下发布。这个许可实际上是“无版权”的，并且是一个开源软件许可。

# 为 Free ChatGPT V. 3.5 创建账户

既然 ChatGPT 输出的 Java 代码在英国法律和 OpenAI 组织看来是免费使用的，我们需要注册免费账户以访问 ChatGPT V3.5，因此采取了以下步骤：

1.  使用网络浏览器访问 ChatGPT 网站 [`chat.openai.com/auth/login`](https://chat.openai.com/auth/login)，以显示如图*图 1.1*所示的欢迎登录提示：![](img/practical-java-programming-with-chatgpt-Figure-1.01.jpg)

    图 1.1：ChatGPT 登录网页

2.  首先，我们需要点击如图*图 1.1*所示的突出显示的注册按钮。

3.  接下来，我们必须提供一个电子邮件地址，选择一个强密码，并接受服务条款，如图*图 1.2*和*1.3*所示。![](img/practical-java-programming-with-chatgpt-Figure-1.02.jpg)

    图 1.2：ChatGPT 账户创建网页

    需要一个有效的电子邮件地址，您能够访问，因为 OpenAI 使用双因素认证机制，这要求您点击发送到您邮箱的验证链接。必须输入如图*图 1.3*所示要求的强密码。

    ![](img/practical-java-programming-with-chatgpt-Figure-1.03.jpg)

    图 1.3：输入 ChatGPT 账户密码

    如前所述，您将被提示验证发送给您的电子邮件以完成账户创建，如图*图 1.4*所示：

    ![](img/practical-java-programming-with-chatgpt-Figure-1.04.jpg)

    图 1.4：ChatGPT 账户必须进行验证

4.  接下来，您需要检查您的电子邮件收件箱以获取验证消息，并点击链接来验证您的电子邮件地址，如图*图 1.5*所示。![](img/practical-java-programming-with-chatgpt-Figure-1.05.jpg)

    图 1.5：使用“验证电子邮件地址”按钮验证 ChatGPT 账户

    点击验证电子邮件地址按钮后，您将收到如图*图 1.6*所示的如下消息：

    ![](img/practical-java-programming-with-chatgpt-Figure-1.06.jpg)

    图 1.6：ChatGPT 账户验证已确认

    显示的网页如图*图 1.7*所示：

    ![](img/practical-java-programming-with-chatgpt-Figure-1.07.jpg)

    图 1.7：验证页面现在显示

5.  在注册页面上填写您的名字和姓氏，然后点击如图所示的`继续`按钮，*图 1.8*所示。![](img/practical-java-programming-with-chatgpt-Figure-1.08.jpg)

    图 1.8：现在显示登录页面以登录新账户

    新账户需要提供额外的 GDPR 保护（通用数据保护条例）的个人信息，如图*图 1.9*所示。

    ![](img/practical-java-programming-with-chatgpt-Figure-1.09.jpg)

    图 1.9：ChatGPT 账户提示输入更具体的信息

6.  为了验证您的电话号码，您必须输入一个 6 位数的 OTP（一次性密码）代码，该代码将被发送到您的手机。

    开发用于利用 ChatGPT API 的 Java 代码

    ![](img/practical-java-programming-with-chatgpt-Figure-1.10.jpg)

    图 1.10：ChatGPT 账户提示输入用户的手机号码

    您的移动电话应开启并连接到您的服务提供商，因为会向您输入的电话号码发送短信。请记住从下拉列表中选择您居住的国家。您收到的短信将包含您被提示输入的代码，如图*图 1.11*所示。

    ![图片](img/practical-java-programming-with-chatgpt-Figure-1.11.jpg)

    图 1.11：从短信文本输入 ChatGPT 账户，两步验证码。

7.  完成这些步骤后，您将成功注册 ChatGPT，并可以开始使用它，如图*图 1.12*所示。![图片](img/practical-java-programming-with-chatgpt-Figure-1.12.jpg)

    图 1.12：成功登录后显示的 ChatGPT 仪表板。

建议首先运行快速入门教程：

[`platform.openai.com/docs/quickstart`](https://platform.openai.com/docs/quickstart)

按照说明操作，您将能够成功创建账户并开始使用 ChatGPT。

使用游乐场：

[`platform.openai.com/playground/p/default-qa?model=gpt-3.5-turbo-0301`](https://platform.openai.com/playground/p/default-qa?model=gpt-3.5-turbo-0301)

注意

*我发现随着时间的推移，可用的模型（目前选择为`gpt-3.5-turbo-0301`）可能会改变，因此您可能需要从可用的下拉列表中选择另一个。*

![图片](img/practical-java-programming-with-chatgpt-Figure-1.13.jpg)

图 1.13：ChatGPT OpenAI 游乐场的问题。

因此，以下问题是用以下文本提出的：

“你有一个二分查找程序的 Java 代码方法吗？”

![图片](img/practical-java-programming-with-chatgpt-Figure-1.14.jpg)

图 1.14：二分查找 Java 代码的 ChatGPT 响应示例

或者，选择以下链接，带您进入 ChatGPT：

[`chat.openai.com/`](https://chat.openai.com/)

![图片](img/practical-java-programming-with-chatgpt-Figure-1.15.jpg)

图 1.15：显示输入消息窗口（默认包含发送消息）

`发送消息`灰色字体文本表示您需要输入问题的位置，如图*图 1.16*所示：

![图片](img/practical-java-programming-with-chatgpt-Figure-1.16.jpg)

图 1.16：可以像上面所示那样使用消息窗口，点击白色箭头图标。

点击白色箭头（如图*图 1.16*所示，背景为绿色），显示如图*图 1.17*所示：

![图片](img/practical-java-programming-with-chatgpt-Figure-1.17.jpg)

图 1.17：使用复制代码按钮复制的 ChatGPT 代码。

这将给出输出代码和文本描述（对于代码，请点击内嵌窗口右上角的复制代码，如图*图 1.17*所示。）生成的代码如下：

注意

实际生成的代码可能会随着时间的推移而改变。例如，我们已将早期响应中的一些新增内容加粗。

```
public class BinarySearch {

    /**
     * 二分查找方法用于在有序数组中查找目标元素。
     *
     * @param arr The sorted array to search in.
     * @param target The element to search for.
     * @return The index of the target element if found; otherwise, -1.
     */
    public static int binarySearch(int[] arr, int target) {
        int left = 0;
        int right = arr.length - 1;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            // 如果中间元素是目标，则返回其索引
            if (arr[mid] == target) {
                return mid;
            }

            // 如果目标在左侧，则丢弃右侧
            if (arr[mid] > target) {
                right = mid - 1;
            } else { // 如果目标在右侧，则丢弃左侧
                left = mid + 1;
            }
        }

        // 如果未找到目标元素，则返回 -1
        return -1;
    }
}
```



# 第二章

## Java 编程 – ChatGPT 阐述的最佳实践

### 引言

在本章中，我们提示 ChatGPT 测试其对良好编程实践的知识。我们要求它定义其所知的“SOLID”原则，它几乎立即就做到了，以下输出仅为引言：

“*SOLID 是一组由罗伯特·C·马丁（也称为鲍勃大叔）提出的面向对象编程的五项原则。这些原则旨在使软件设计更加健壮、灵活和可维护。以下是 SOLID 原则的简要概述及其在 Java 中的应用方式*：”

### 结构

在本章中，我们将讨论以下主题：

*   SOLID 原则
*   Java 代码缩进的最佳实践
*   SOLID 代码示例
    *   单一职责原则 (SRP)
    *   开闭原则 (OCP)
    *   里氏替换原则 (LSP)
    *   接口隔离原则 (ISP)
    *   依赖倒置原则 (DIP)

### SOLID 原则

当我们提出以下问题时，ChatGPT 关于使用面向对象编程的五项原则的回应编号如下：

“什么是用于 Java 程序开发的 SOLID 原则？”

1.  **单一职责原则 (SRP)**： 一个类应该只有一个引起变化的原因。这意味着一个类应该只负责一项职责或工作。如果一个类承担多项职责，它将变得难以更改、测试和维护。在 Java 中，您可以通过创建更小、更专注、只做好一件事的类来应用 SRP。
2.  **开闭原则 (OCP)**： 软件实体（类、模块、函数）应该对扩展开放，对修改关闭。这意味着您应该能够在不修改现有代码的情况下为程序添加新功能。在 Java 中，您可以通过使用接口和抽象类来应用 OCP，为客户端提供稳定的接口，同时允许实现细节变化。
3.  **里氏替换原则 (LSP)**： 子类型应该可以替换其基类型。这意味着任何子类都应该能够替代其父类使用而不会引发问题。在 Java 中，您可以通过遵循类之间的“is-a”关系并确保子类方法不违反其父类的契约来应用 LSP。
4.  **接口隔离原则 (ISP)**： 客户端不应该被迫依赖它们不使用的接口。这意味着您应该设计符合其客户端特定需求的接口。在 Java 中，您可以通过创建目的明确、仅包含与客户端相关方法的更小接口来应用 ISP。
5.  **依赖倒置原则 (DIP)**： 高层模块不应该依赖低层模块。两者都应该依赖抽象。抽象不应该依赖细节。细节应该依赖抽象。这意味着您应该设计代码，使高层模块与低层模块解耦，并且两者都依赖抽象。在 Java 中，您可以通过使用依赖注入来为对象提供其依赖项，并通过面向接口编程而非具体类来应用 DIP。

### Java 代码缩进的最佳实践

在以下问题中，我们使用了可通过基于网页的链接访问的 ChatGPT 3.5：

[`chat.openai.com/`](https://chat.openai.com/) :

您能描述一下 Java 代码缩进的最佳实践吗？

正确的代码缩进对于编写干净、可读和可维护的 Java 代码至关重要。一致且格式良好的代码可以提高开发人员之间的协作效率，并减少引入错误的机会。以下是 Java 代码缩进的一些最佳实践：

*   **使用一致的缩进风格**： 选择特定的缩进风格（例如，2 个空格、4 个空格或制表符），并在整个代码库中坚持使用。一致性是可读性的关键。
*   **块的缩进**： 缩进每个代码块（如类、方法、循环和条件语句），以直观地显示它们的层次结构。块的内容应进一步缩进一级。

![](img/practical-java-programming-with-chatgpt-Figure-2.1.jpg)

图 2.1： ChatGPT Java 代码缩进示例

*   **垂直对齐**： 垂直对齐相似元素以提高可读性。这对于赋值、方法调用或多个变量声明特别有用。

![](img/practical-java-programming-with-chatgpt-Figure-2.2.jpg)

图 2.2： ChatGPT Java 代码垂直对齐示例

*   **链式调用和方法调用**： 当进行链式方法调用时，对齐点号以提高清晰度。如果参数在一行内容纳不下，也可以对齐参数。

![](img/practical-java-programming-with-chatgpt-Figure-2.3.jpg)

图 2.3： ChatGPT Java 代码垂直对齐示例

*   **换行缩进**： 当一行过长并换行到多行时，后续行应缩进以表示其延续。

![](img/practical-java-programming-with-chatgpt-Figure-2.4.jpg)

图 2.4： ChatGPT Java 代码换行缩进示例

*   **嵌套结构的缩进**： 处理嵌套结构时，相应增加缩进级别以显示其嵌套层次。

![](img/practical-java-programming-with-chatgpt-Figure-2.5.jpg)

图 2.5： ChatGPT Java 代码嵌套结构缩进示例

*   **注释和注解**： 注释和注解通常应与其关联的代码保持相同的缩进级别。

![](img/practical-java-programming-with-chatgpt-Figure-2.6.jpg)

图 2.6： ChatGPT Java 代码注释和注解缩进示例

*   **对齐参数**： 对于具有多个参数的方法调用，考虑对齐参数以提高可读性。

![](img/practical-java-programming-with-chatgpt-Figure-2.7.jpg)

图 2.7： ChatGPT Java 代码对齐参数示例

*   **Switch 语句中的缩进**： 缩进 switch 语句中的 case 标签，并缩进每个 case 块内的代码。

![](img/practical-java-programming-with-chatgpt-Figure-2.8.jpg)

图 2.8： ChatGPT Java 代码 Switch 语句缩进示例

*   **使用 IDE 的格式化工具**： 大多数现代集成开发环境 (IDE) 都提供自动代码格式化工具。配置 IDE 设置以遵循您首选的缩进风格，并定期使用自动格式化功能。

通过遵循这些最佳实践，您可以创建易于阅读、理解和维护的 Java 代码，从而实现更高效和协作的开发过程。

### SOLID 代码示例

我们通过向 ChatGPT Ask AI 手机应用程序提出以下针对其列出的每项原则的问题，详细检查了面向对象编程的五项“SOLID”最佳实践 Java 编码原则，如下节所示：

#### 单一职责原则 (SRP)

您有说明 SOLID 单一职责原则的 Java 代码示例吗？

当然！单一职责原则 (SRP) 规定一个类应该只有一个引起变化的原因，意味着它应该只有一个职责。以下是一个演示 SRP 的 Java 代码示例：

```java
// UserService class responsible for user-related operations
public class UserService {
    public void registerUser(String username, String password) {
        // logic for registering a user
    }

    public void authenticateUser(String username, String password) {
        // logic for authenticating a user
    }

    public void resetPassword(String username) {
        // 重置用户密码的逻辑
    }

    // other user-related methods…
}

// EmailService class responsible for sending emails
public class EmailService {
    public void sendEmail(String recipient, String message) {
        // logic for sending an email
    }

    // other email-related methods…
}
```

在上面的示例中，我们有两个类：`UserService` 和 `EmailService`。`UserService` 类负责与用户相关的操作，如用户注册、身份验证和密码重置。它遵循 SRP，因为它只有一个管理用户相关操作的职责。

另一方面，`EmailService` 类负责发送电子邮件。它遵循 SRP，因为它只有一个管理电子邮件相关操作的职责。

通过将关注点分离到两个独立的类中，我们遵循了 SRP，并在代码中实现了更好的可维护性和灵活性。如果需要对用户相关操作进行更改，我们只需修改 `UserService` 类，而不会影响 `EmailService` 类，反之亦然。

#### 开闭原则 (OCP)

您有说明 SOLID 开闭原则的 Java 代码示例吗？

当然！开闭原则 (OCP) 规定类应该对扩展开放，对修改关闭。换句话说，您应该能够在不修改现有代码的情况下为类添加新功能。以下是一个演示 OCP 的 Java 代码示例：

```java
// Shape interface representing a geometric shape
public interface Shape {
    double calculateArea();
}

// Rectangle class implementing the Shape interface
public class Rectangle implements Shape {
    private double width;
    private double height;

    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    public double getWidth() {
        return width;
    }

    public double getHeight() {
        return height;
    }

    public double calculateArea() {
        return width * height;
    }
}

// Circle 类实现 Shape 接口
public class Circle implements Shape {
    private double radius;

    public Circle(double radius) {
        this.radius = radius;
    }

    public double getRadius() {
        return radius;
    }

    public double calculateArea() {
        return Math.PI * radius * radius;
    }
}

// AreaCalculator 类负责计算形状的总面积
public class AreaCalculator {
    public double calculateTotalArea(Shape[] shapes) {
        double totalArea = 0;
        for (Shape shape : shapes) {
            totalArea += shape.calculateArea();
        }
        return totalArea;
    }
}
```

在上面的示例中，我们有一个 `AreaCalculator` 类，它负责计算形状的总面积。它遵循 OCP，因为它对扩展是开放的。如果我们想添加一个新的形状，例如 `Triangle`，我们可以创建一个实现 `Shape` 接口的新类，而无需修改现有代码。

`Rectangle` 和 `Circle` 类是实现了 `Shape` 接口的形状示例。它们对修改是关闭的，因为在添加新形状时，它们的代码不需要更改。

通过遵循 OCP，我们可以通过创建实现 `Shape` 接口的新类来轻松引入新形状，而无需修改 `AreaCalculator` 类或现有的形状类。这促进了代码的可重用性和可维护性。

#### 里氏替换原则 (LSP)

ChatGPT Ask AI 对此问题的回答，使用了与前一节“开闭原则 (OCP)”中相同的示例 Java 代码作为基础，因此，我们在下面的回答中，以粗体斜体突出显示了新增的 Java 代码。

您有说明 SOLID 里氏替换原则的 Java 代码示例吗？

当然！里氏替换原则 (LSP) 规定，超类的对象应该可以被其子类的对象替换，而不会影响程序的正确性。以下是一个说明 LSP 的 Java 代码示例：

```java
// Shape 接口表示几何形状
public interface Shape {
    double calculateArea();
}

// Rectangle class implementing the Shape interface
public class Rectangle implements Shape {
    private double width;
    private double height;

    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    public double getWidth() {
        return width;
    }

    public void setWidth(double width) {
        this.width = width;
    }

    public double getHeight() {
        return height;
    }

    public void setHeight(double height) {
        this.height = height;
    }

    public double calculateArea() {
        return width * height;
    }
}

// Square class extending the Rectangle class
public class Square extends Rectangle {
    public Square(double sideLength) {
        super(sideLength, sideLength);
    }

    @Override
    public void setWidth(double width) {
        super.setWidth(width);
        super.setHeight(width);
    }

    @Override
    public void setHeight(double height) {
        super.setWidth(height);
        super.setHeight(height);
    }
}

// AreaCalculator class responsible for calculating the total area of shapes
public class AreaCalculator {
    public double calculateTotalArea(Shape[] shapes) {
        double totalArea = 0;
        for (Shape shape : shapes) {
            totalArea += shape.calculateArea();
        }
        return totalArea;
    }
}
```

在上面的示例中，我们有一个 `AreaCalculator` 类，它计算形状的总面积。`Shape` 接口表示一个几何形状，并包含一个 `calculateArea()` 方法。

`Rectangle` 类实现了 `Shape` 接口，表示一个具有宽度和高度的矩形。`Square` 类继承了 `Rectangle` 类，表示一个具有相等边长的正方形。

`Square` 类重写了 `Rectangle` 类中的 `setWidth()` 和 `setHeight()` 方法，以确保正方形的宽度和高度始终相同。虽然这与矩形的通常行为相矛盾，但它符合 LSP，因为 `Square` 类的对象可以替换 `Rectangle` 类的对象，而不会影响程序的正确性。

通过遵循 LSP，我们可以安全地用其子类（`Square`）的对象替换超类（`Rectangle`）的对象，而不会引入意外行为或破坏程序的功能。

#### 接口隔离原则 (ISP)

在以下问题中，我们使用了可通过基于网页的链接访问的 ChatGPT 3.5：

[`chat.openai.com/`](https://chat.openai.com/) :

您会注意到，在这个例子中，ChatGPT 举例说明了违反该原则的代码，以此作为描述该概念基础的方式。

您有说明 SOLID 接口隔离原则的 Java 代码示例吗？

当然！接口隔离原则 (ISP) 是 SOLID 原则之一，它规定一个类不应该被强制实现它不使用的接口。与其拥有一个庞大、单一的接口，您应该创建更小、更具体的接口，以满足各个类的需求。这促进了更好的关注点分离，并避免了不必要的依赖。

以下是一个说明接口隔离原则的 Java 代码示例：

```java
// Interface Segregation Principle Violation
// Suppose we have a monolithic interface that contains multiple methods.
interface Worker {
    void work();
    void eat();
    void sleep();
}

class Employee implements Worker {
    @Override
    public void work() {
        System.out.println("Employee is working.");
    }

    @Override
    public void eat() {
        System.out.println("Employee is eating.");
    }

    @Override
    public void sleep() {
        System.out.println("Employee is sleeping.");
    }
}

class Robot implements Worker {
    @Override
    public void work() {
        System.out.println("Robot is working.");
    }

    @Override
    public void eat() {
        // Robots don't eat, so this method is irrelevant and violates ISP.
        throw new UnsupportedOperationException("Robots don't eat.");
    }

    @Override
    public void sleep() {
        // Robots don't sleep, so this method is irrelevant and violates ISP.
        throw new UnsupportedOperationException("Robots don't sleep.");
    }
}

public class Main {
    public static void main(String[] args) {
        Worker employee = new Employee();
        employee.work();
        employee.eat();
        employee.sleep();

        Worker robot = new Robot();
        robot.work();
        robot.eat(); // 这个调用对 Robot 没有意义，可能导致错误。
        robot.sleep(); // 这个调用对 Robot 没有意义，可能导致错误。
    }
}
```

在这个例子中，`Worker` 接口违反了接口隔离原则，因为它强制所有实现类为像 `eat()` 和 `sleep()` 这样的方法提供实现，即使这些方法并非对所有类型的 worker（如机器人）都相关。

为了遵循接口隔离原则，您需要将庞大的 `Worker` 接口分解为更小、更专注的接口，基于每种 worker 类型的特定职责，例如 `Workable`、`Eatable` 和 `Sleepable`。这样，每个类只需要实现与其行为相关的接口。

#### 依赖倒置原则 (DIP)

在以下问题中，我们也使用了可通过基于网页的链接访问的 ChatGPT 3.5：

[`chat.openai.com/`](https://chat.openai.com/) :

您有说明 SOLID 依赖倒置原则的 Java 代码示例吗？

当然！依赖倒置原则 (DIP) 是 SOLID 原则之一，它规定高层模块不应该依赖低层模块。两者都应该依赖抽象。此外，抽象不应该依赖细节；细节应该依赖抽象。简单来说，这个原则鼓励使用接口或抽象类来定义高层结构和组件之间的关系，促进松耦合和灵活性。

以下是一个说明依赖倒置原则的 Java 代码示例：

在这个例子中，通过引入 `Switchable` 接口来演示依赖倒置原则。`LightBulb` 和 `Fan` 类都实现了 `Switchable` 接口。`Switch` 类依赖于 `Switchable` 抽象，而不是具体实现。这允许您轻松地在不同类型的设备（灯泡、风扇等）之间切换，而无需修改 `Switch` 类。

```java
// 依赖倒置原则示例
// 依赖抽象的高层模块。
class LightBulb {
    void turnOn() {
        System.out.println("LightBulb: 灯泡已打开。");
    }

    void turnOff() {
        System.out.println("LightBulb: 灯泡已关闭。");
    }
}

// Another high-level module that also depends on the same abstraction.
class Switch {
    private final Switchable device;

    Switch(Switchable device) {
        this.device = device;
    }

    void turnOn() {
        System.out.println("Switch: 正在打开…");
        device.turnOn();
    }

    void turnOff() {
        System.out.println("Switch: 正在关闭…");
        device.turnOff();
    }
}

// 抽象（接口），高层模块都依赖它。
interface Switchable {
    void turnOn();
    void turnOff();
}

// 实现抽象的低层模块。
class Fan implements Switchable {
    @Override
    public void turnOn() {
        System.out.println("Fan: 风扇已打开。");
    }

    @Override
    public void turnOff() {
        System.out.println("Fan: Fan turned off.");
    }
}

public class Main {
    public static void main(String[] args) {
        Switchable fan = new Fan();
        Switch fanSwitch = new Switch(fan);
        fanSwitch.turnOn();
        fanSwitch.turnOff();

        LightBulb bulb = new LightBulb();
        Switch bulbSwitch = new Switch(bulb);
        bulbSwitch.turnOn();
        bulbSwitch.turnOff();
    }
}
```

通过遵循依赖倒置原则，代码变得更加灵活、可维护且易于扩展。高层模块不紧密耦合到低层模块，低层模块的更改不会影响高层模块。

### 结论

在本章中，我们提示 ChatGPT 测试其对良好编程实践的知识。我们要求它定义其所知的“SOLID”原则，它几乎立即就做到了。AI 程序还提供了代码示例来说明 Java 代码缩进的最佳实践。（以下链接介绍了 ChatGPT AI 可能非常慢的原因：[`ecoagi.ai/topics/ChatGPT/why-is-chatgpt-slow`](https://ecoagi.ai/topics/ChatGPT/why-is-chatgpt-slow)）

在下一章中，我们尝试使用 OpenAI Java API 与 ChatGPT AI 系统进行交互。ChatGPT 提供了一个如何使用 OkHttp 库向 API 发出请求的示例。

我们还尝试了为 ChatGPT 提供的 REST API 服务以及新的 Whisper 语音转文本功能。

### 要点回顾

*   SOLID 是一组用于面向对象编程的五项原则，旨在使软件设计更加健壮、灵活和可维护。
*   正确的代码缩进对于编写干净、可读和可维护的 Java 代码至关重要。
*   利用 Java 集成开发环境 (IDE) 的自动格式化功能，配置为遵循您所在组织的缩进风格，以提供自动代码格式化。
*   一个 Java 类应该只有一个单一职责。
*   您应该能够在不修改现有代码的情况下向 Java 类添加新功能。
*   Java 超类的对象应该可以被其子类的对象替换，而不会影响程序的正确性。
*   创建更小、更具体的接口以满足各个类的需求，以促进更好的关注点分离并避免不必要的依赖。
*   高层 Java 模块不应依赖低层模块。两者都应依赖抽象。

### 多项选择题

1.  以下哪项是里氏替换原则 (LSP) 的最佳描述？
    1.  一个 Java 类应该只有一个单一职责。
    2.  您应该能够在不修改现有代码的情况下向 Java 类添加新功能。
    3.  Java 超类的对象应该可以被其子类的对象替换，而不会影响程序的正确性。
    4.  创建更小、更具体的接口以满足各个类的需求，以促进更好的关注点分离并避免不必要的依赖。
    5.  高层 Java 模块不应依赖低层模块。两者都应依赖抽象。
2.  以下哪项是接口隔离原则 (ISP) 的最佳描述？
    1.  一个 Java 类应该只有一个单一职责。
    2.  您应该能够在不修改现有代码的情况下向 Java 类添加新功能。
    3.  Java 超类的对象应该可以被其子类的对象替换，而不会影响程序的正确性。
    4.  创建更小、更具体的接口以满足各个类的需求，以促进更好的关注点分离并避免不必要的依赖。
    5.  高层 Java 模块不应依赖低层模块。两者都应依赖抽象。
3.  哪项建议最能描述链式调用和方法调用的缩进？
    1.  缩进 case 标签。
    2.  后续行应缩进以表示其延续。
    3.  对齐参数以提高可读性。
    4.  对齐点号以获得更好的清晰度。

### 答案

1.  c
2.  d
3.  d

### 问题

1.  描述三个不同的 Java 代码示例，展示 SOLID 原则的使用。
2.  您能想到使用基于网页的 OpenAI 链接 [`chat.openai.com/`](https://chat.openai.com/) 提供的 ChatGPT 3.5 AI 与通过 Ask AI 手机应用程序提供的 ChatGPT 3.5 AI 相比，有什么优势吗？
3.  与说明 SOLID 里氏替换原则的代码相比，说明 SOLID 开闭原则的 Java 代码示例中缺少了几个方法。您能描述一下这两个方法的用途吗？

### 关键术语

*   **AI**: 人工智能软件，模拟您可能期望从人类操作员那里得到的对问题的回答。
*   **OpenAI**: 是开发了 ChatGPT 的美国人工智能研究实验室，包括非营利组织 OpenAI 和其营利性子公司 OpenAI Limited。
*   **Ask AI**: 可用于访问 ChatGPT 3.5 的 Android 手机应用程序。
*   **SOLID**: 由罗伯特·C·马丁（也称为鲍勃大叔）提出的面向对象编程的五项原则。
*   **SRP**: 单一职责原则 – 列出的第一个原则。
*   **OCP**: 开闭原则 – 列出的第二个原则。
*   **LSP**: 里氏替换原则 – 列出的第三个原则。
*   **ISP**: 接口隔离原则 – 列出的第四个原则。
*   **DIP**: 依赖倒置原则 – 列出的第五个原则。
*   **ChatGPT**: ChatGPT 是由 OpenAI 开发的语言模型。它基于 GPT（生成式预训练 Transformer）架构，免费使用选项具体为 GPT-3.5。该模型旨在生成类似人类的文本响应，使其能够进行交互式和听起来自然的对话。ChatGPT 在来自互联网的大量多样化文本数据上进行了训练，使其能够获得对语言和上下文的广泛理解。它使用深度学习技术，特别是 transformers，使其能够有效地处理和生成文本。该语言模型具有广泛的应用，包括回答问题、提供解释、给出建议、提供创意写作协助、语言翻译和代码生成。它可以集成到各种软件操作系统和硬件平台中，并可用于创建软件应用程序，通过 ChatGPT API 接口为用户提供交互式和对话式体验。

# 第三章

## 开发用于调用 ChatGPT API 的 Java 代码

### 引言

本章描述了使用 OpenAI Java API 与 ChatGPT AI 系统进行交互。ChatGPT 提供了一个如何使用 OkHttp 库向 API 发出请求的示例。

### 结构

在本章中，我们将讨论以下主题：

*   ChatGPT API 概述
*   ChatGPT 的 AI 生成 Java 代码 API 示例
*   建议的 API 代码验证
    *   获取 ChatGPT 引用的 OkHttp Java 库 Jar 文件
    *   获取 ChatGPT 秘密 API 密钥
    *   使用 ChatGPT 模型 ID

### ChatGPT API 概述

在获得 OpenAI 账户后，可以通过以下链接找到 ChatGPT 和 OpenAI 组织系统的概述：

[`platform.openai.com/overview`](https://platform.openai.com/overview)

此网页上有一个面向开发者的“快速入门”链接：

[`platform.openai.com/docs/quickstart/build-your-application`](https://platform.openai.com/docs/quickstart/build-your-application)

最初，大多数 GPT 模型处理非结构化文本，以“tokens”序列的形式呈现给模型。ChatGPT 模型的操作方式不同，使用一系列消息以及元数据。虽然输入以“tokens”序列的形式呈现给模型进行处理，但使用的原始格式是 OpenAI 称之为聊天标记语言（“ChatML”）的格式。

OpenAI 使用按每 1,000 个 tokens 计费的即用即付系统。在使用的最初三个月内，他们为开发者提供 5 美元的免费信用额度。他们在其 javascript 代码示例中使用了 `text-davinci-003` 模型，但他们建议新的 `gpt-3.5-turbo` 模型可能最适合初始测试。稍后，您可以继续检查其他模型以比较响应的效率，因为不同的模型可能根据所需功能表现更好。

单个请求中处理的 tokens 总数（包括提示和完成）不能超过模型的最大上下文长度。对于大多数模型，这是 4,096 个 tokens，或大约 3,000 个单词（对于英文文本，1 个 token 大约相当于 4 个字符或 0.75 个单词）。

OpenAI 最近宣布，ChatGPT 现在可以通过 ChatGPT API 与其 Whisper 模型集成。

Whisper 模型提供对语言和语音转文本功能的访问。OpenAI 已为程序员提供了对其开源 Whisper `large-v2` 模型的完全访问权限，通过 API 提供了更快（且更高效的处理器）的结果。

OpenAI 开发了一个 REST API 端点来与其 ChatGPT 模型交互。

他们为此交互提供的示例代码模式如下：

```
curl https://api.openai.com/v1/chat/completions \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-3.5-turbo",
    "messages": [{"role": "user", "content": "What is the OpenAI mission?"}]
  }'
```

注意：ResearchGate 有一份免费下载的出版物（版权所有 ASB Software Development Limited），您可以使用它来安装免费的 RedHat RHEL 8.x Linux 操作系统，包括在 MS Windows 操作系统上运行的配套 VMware 虚拟服务器：https://doi.org/10.13140/RG.2.2.14590.95049

在 Linux 命令窗口中使用我们的 OpenAI 密钥发布后，此 REST URL 给出以下结果：

![](img/practical-java-programming-with-chatgpt-Figure-3.1.jpg)

图 3.1： OpenAI REST API 端点示例

`$OPENAI_API_KEY` 环境变量只需要设置一个唯一的密钥，如示例中（已编辑）所示。这涉及到使用 OpenAI 密钥，我们将在本章后面的“获取 ChatGPT 秘密 API 密钥”部分展示如何从您的 OpenAI 账户下载。

我用粗体突出显示了 ChatGPT AI 返回的 JSON 格式响应。

```
(base) [root@ECMUKDEMO6 ~]# export OPENAI_API_KEY=skxxxxxxxxxxxxxxxxxxxxxxxBlbkFJVAxxxxxxxxxxxxxxxxxx
(base) [root@ECMUKDEMO6 ~]# echo $OPENAI_API_KEY
skxxxxxxxxxxxxxxxxxxxxxxxBlbkFJVAxxxxxxxxxxxxxxxxxx
(base) [root@ECMUKDEMO6 ~]# curl https://api.openai.com/v1/chat/completions \
>  -H "Authorization: Bearer $OPENAI_API_KEY" \
>  -H "Content-Type: application/json" \
>  -d '{
>  "model": "gpt-3.5-turbo",
>  "messages": [{"role": "user", "content": "What is the OpenAI mission?"}]
>  }'
{
  "id": "chatcmpl-7kBI4h7I2KeQzzGMVnjjTqn7avwUU",
  "object": "chat.completion",
  "created": 1691240844,
  "model": "gpt-3.5-turbo-0613",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "The OpenAI mission is to ensure that artificial general intelligence (AGI) benefits all of humanity. AGI refers to highly autonomous systems that outperform humans at most economically valuable work. OpenAI aims to build safe and beneficial AGI directly or to aid others in achieving this outcome. OpenAI commits to using any influence it obtains over AGI’s deployment to ensure that it benefits everyone and avoids uses that harm humanity or unduly concentrate power. The organization also emphasizes the importance of long-term safety, conducting research to make AGI safe and driving its adoption in the AI community. OpenAI further pledges to cooperate with other research and policy institutions to create a global community working together towards AGI’s societal challenges."
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 14,
    "completion_tokens": 142,
    "total_tokens": 156
  }
}
(base) [root@ECMUKDEMO6 ~]#
```

Whisper 是语音转文本模型，由 OpenAI 于 2022 年 9 月发布，最近更新为可通过 Whisper API 使用的 `large-v2` 模型（此费用为 $0.006/分钟）。

Whisper API 目前接受以下声音文件格式：

`m4a`, `mp3`, `mp4`, `mpeg`, `mpga`, `wav`, `webm`

OpenAI 还为 Whisper AI 提供了一个示例代码模式：

```
curl https://api.openai.com/v1/audio/transcriptions \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: multipart/form-data" \
  -F model="whisper-1" \
  -F file="@/path/to/file/openai.mp3"
```

我们使用手机录制了一个 `.wav` 文件，并复制到 Linux 系统上使用。

（这个声音文件 `Recording9.wav` 被转换为文本（以粗体突出显示），准确率 100%！）

首先，我们将原始电子邮件文件（`Recording 9.wav`）复制到 Linux VMWare 服务器的 `/root` 目录，并使用 `mv` 命令重命名以移除文件名中的空格：

```
(base) [root@ECMUKDEMO6 ~]# cp /mnt/hgfs/Installs/Recording\ 9.wav .
(base) [root@ECMUKDEMO6 ~]# mv Recording\ 9.wav Recording9.wav
(base) [root@ECMUKDEMO6 ~]# pwd
/root
```

然后使用以下命令运行（密钥已设置在 `OPEN_API_KEY` 环境变量中）：

```
(base) [root@ECMUKDEMO6 ~]# curl https://api.openai.com/v1/audio/transcriptions \
>    -H "Authorization: Bearer $OPENAI_API_KEY" \
>    -H "Content-Type: multipart/form-data" \
>    -F model="whisper-1" \
>    -F file="@/root/Recording9.wav"
{"text":"This is a very short example file to show the availability of ChatGPT to translate a voice file into a text stream."}
(base) [root@ECMUKDEMO6 ~]#
```

![](img/practical-java-programming-with-chatgpt-Figure-3.2.jpg)

图 3.2： 使用 `whisper-1` 模型的 *OpenAI* REST *API* 端点示例

有关其他链接，请访问 [`openai.com/blog/introducing-chatgpt-and-whisper-apis`](https://openai.com/blog/introducing-chatgpt-and-whisper-apis)。

在此链接中，OpenAI 向开发者重申：

“简化我们的服务条款和使用政策，包括关于数据所有权的条款：用户拥有模型的输入和输出。”

### ChatGPT 的 AI 生成 Java 代码 API 示例

使用手机上的 Ask AI，我们要求 ChatGPT 提供一个使用 API 与基于服务器的 AI 交互的 Java 程序示例。

是否有与 ChatGPT AI 系统交互的 Java 程序代码示例？

*是的，您可以在 Java 中使用 OpenAI API 与 ChatGPT AI 系统交互。以下是使用 OkHttp 库向 API 发出请求的示例：*

```java
import okhttp3.*;
public class ChatGPTApi {
    private static final String API_KEY = "YOUR_API_KEY";
    private static final String MODEL_ID = "YOUR_MODEL_ID";
    private static final String API_URL = "https://api.openai.com/v1/engines/" + MODEL_ID + "/completions";

    public static String getResponseFromGPT(String prompt) throws Exception {
        OkHttpClient client = new OkHttpClient().newBuilder().build();
        MediaType mediaType = MediaType.parse("application/json");
        RequestBody body = RequestBody.create(mediaType, "{\"prompt\": \"" + prompt + "\",\"temperature\":0.7,\"max_tokens\":60}");
        Request request = new Request.Builder()
                .url(API_URL)
                .method("POST", body)
                .addHeader("Content-Type", "application/json")
                .addHeader("Authorization", "Bearer " + API_KEY)
                .build();
        Response response = client.newCall(request).execute();
        String responseJson = response.body().string();
        response.close();
        return responseJson;
    }

    public static void main(String[] args) throws Exception {
        String responseJson = getResponseFromGPT("Hello, how are you?");
        System.out.println(responseJson);
    }
}
```

*在此示例中，您需要将 `YOUR_API_KEY` 替换为您的实际 OpenAI API 密钥，并将 `YOUR_MODEL_ID` 替换为您要使用的 ChatGPT 模型的 ID。您可以在 OpenAI 仪表板中找到模型 ID。*

*`getResponseFromGPT` 方法接受一个提示字符串作为参数，并返回一个包含 ChatGPT 模型响应的 JSON 字符串。在此示例中，`main` 方法演示了如何使用 `getResponseFromGPT` 方法从 ChatGPT 模型获取响应。*

*请注意，使用 OpenAI API 要求您拥有 OpenAI API 密钥，您可以通过注册 OpenAI 账户并创建 API 密钥来获得。*

### 建议的 API 代码验证

我们现在必须测试 ChatGPT 创建的 Java 代码，以验证我们拥有可用的代码。因此，我们需要将此代码加载到合适的 Java 程序开发 IDE 中。在本书中，我们使用了最新的可用 Eclipse IDE。Eclipse IDE 2023-06 的下载和安装将在第 5 章“最新开源 Eclipse Java IDE 的安装”中逐步介绍。

ChatGPT 和许多其他基于 LLM 的 AI 系统一样，可能会给出不正确的结果（也可能存在 AI 幻觉生成的问题）。请参阅以下链接提供的免费 pdf 文件文章：[`assets.cureus.com/uploads/editorial/pdf/138667/20230219-28928-6kcyip.pdf`](https://assets.cureus.com/uploads/editorial/pdf/138667/20230219-28928-6kcyip.pdf)

在这篇关于 ChatGPT 响应进行医学诊断的文章中，他们引用了：

*ChatGPT 在以下部分定义了人工幻觉。“人工幻觉是指机器（例如聊天机器人）生成看似真实的感官体验，但不对应于任何现实世界输入的现象。这可以包括视觉、听觉或其他类型的幻觉。…… 在某些情况下，已经发现先进的 AI 系统，例如生成模型，在大量无监督数据上训练时会产生幻觉。”*

### 获取 ChatGPT 引用的 OkHttp Java 库 Jar 文件

这就提出了如何访问 ChatGPT 响应中引用的 Java 库 jar 文件（例如 OkHttp）的问题。所以，我问了 ChatGPT：

最好的 Java Jar 文件下载网站有哪些？

![](img/practical-java-programming-with-chatgpt-Figure3.3.jpg)

图 3.3： (a) ASK AI 手机应用问题 2 (b) 按住窗口区域进行复制

Android 手机 Ask AI 移动应用程序的响应（和问题）可以复制，如 *图 3.3 (b)* 所示，用手指按住问题或响应窗口区域，然后选择“复制消息”以获得以下响应：

*“作为一个 AI 语言模型，我可以为您提供一些流行的网站列表，您可以在其中下载 Java JAR 文件。以下是一些最广泛使用的：*

1.  *Maven Central Repository: Maven Central 是 Java 库和依赖项的主要存储库。您可以通过指定所需库的 group ID 和 artifact ID 来搜索 JAR 文件。请访问网站 [`mvnrepository.com/`](https://mvnrepository.com/)。*
2.  *GitHub: 许多开源 Java 项目在 GitHub 上托管其 JAR 文件。您可以搜索与您感兴趣的库相关的存储库，并在其 releases 或 downloads 部分找到 JAR 文件。主要的 GitHub 网站是 [`github.com/`](https://github.com/)。*
3.  *SourceForge: SourceForge 是托管开源软件（包括 Java 项目）的流行平台。您可以在项目的 files 部分搜索 Java 库并下载 JAR 文件。请访问 SourceForge：[`sourceforge.net/`](https://sourceforge.net/)。*
4.  *JCenter: JCenter 曾经是 Java 库的流行存储库，但已停止服务，不再推荐用于新项目。但是，现有项目可能仍可在 JCenter 上使用 JAR 文件。请访问网站 [`bintray.com/bintray/jcenter`](https://bintray.com/bintray/jcenter)。*
5.  *Apache Maven Repository: Apache Maven 也为 Java 库和依赖项托管一个存储库。您可以使用所需库的 Maven 坐标搜索 JAR 文件。Apache Maven Repository 的网站是 [`repository.apache.org/`](https://repository.apache.org/)。*

*请注意，从外部网站下载 JAR 文件时，务必验证文件的完整性和真实性，以确保它们来自受信任的来源。此外，请考虑使用 Maven 或 Gradle 等构建自动化工具，它们可以管理依赖项并自动从信誉良好的来源下载 JAR 文件。”*

我们使用了第一个选项，使用以下链接：

[`mvnrepository.com/`](https://mvnrepository.com/)

![](img/practical-java-programming-with-chatgpt-Figure3.4.jpg)

图 3.4： 使用 Maven 存储库搜索字段搜索 *okhttp.jar* 文件

搜索 `okhttp3` jar 给出：

[`mvnrepository.com/artifact/com.squareup.okhttp3/okhttp`](https://mvnrepository.com/artifact/com.squareup.okhttp3/okhttp)

注意

*我们最终不得不使用 3.2 版本，因为 `okhttp.jar` 文件的更高版本中删除了一些我们需要的功能。*

![](img/practical-java-programming-with-chatgpt-Figure3.5.jpg)

图 3.5： 显示 *OkHttp3 jar* 下载页面的 Maven 存储库网页

这给出了高亮显示的链接，如 *图 3.5* 所示。单击此链接会给出 Jar，通过 *图 3.6* 中高亮显示的链接选择。

![](img/practical-java-programming-with-chatgpt-Figure3.6.jpg)

图 3.6： 单击高亮显示的链接下载 *ChatGPT-* 引用的 *OkHttp3* jar

当此版本失败时，我们使用了更早的 3.2 版本，可在以下链接获得：

[`mvnrepository.com/artifact/com.squareup.okhttp3/okhttp/3.2.0`](https://mvnrepository.com/artifact/com.squareup.okhttp3/okhttp/3.2.0)

和

[`repo1.maven.org/maven2/com/squareup/okhttp3/okhttp/3.2.0/okhttp-3.2.0.jar`](https://repo1.maven.org/maven2/com/squareup/okhttp3/okhttp/3.2.0/okhttp-3.2.0.jar)

注意

*我们还发现必须将 Eclipse 项目的 JVM 从 Java 17 更改为 Java 11。*

Chrome 浏览器提示我们确认是否愿意下载一个 `.jar` 文件（该文件可能包含恶意软件）。我们选择了“保留”选项，如 *图 3.7* 所示。

![](img/practical-java-programming-with-chatgpt-Figure3.7.jpg)

图 3.7： Chrome 浏览器警告下载 jar 文件，我们选择了 *Keep*

### 获取 ChatGPT 秘密 API 密钥

我们接下来需要的是 OpenAI 账户中的秘密 API 密钥。步骤如下：

使用 [`platform.openai.com/`](https://platform.openai.com/) 登录

1.  登录后，单击您的个人资料名称或图标以打开菜单。

![](img/practical-java-programming-with-chatgpt-Figure3.8.jpg)

图 3.8： 选择 *View API keys* 下拉菜单项

2.  在 API Keys 页面上，您将看到现有秘密密钥的列表。

首次进入个人资料时，您需要选择“创建新秘密密钥”，如 *图 3.9* 中高亮所示。

![](img/practical-java-programming-with-chatgpt-Figure3.9.jpg)

图 3.9： 单击高亮显示的“创建新秘密密钥”链接

3.  然后，单击弹出页面上的绿色图标，将您的 OpenAI 秘密密钥复制到安全的地方，如 *图 3.10* 所示。

![](img/practical-java-programming-with-chatgpt-Figure3.10.jpg)

图 3.10： 单击 *Create secret key* 按钮

首先，选择 ![](img/practical-java-programming-with-chatgpt-78.jpg) 图标复制生成的密钥，如 *图 3.11* 所示。

![](img/practical-java-programming-with-chatgpt-Figure3.11.jpg)

图 3.11： 现在可以使用高亮显示的图标复制新密钥

接下来，我们需要将复制的密钥粘贴到合适的、安全的文本文件中，并保存以备在 Java 代码中使用。

在您拥有密钥的安全副本后，您可以单击“完成”。

![](img/practical-java-programming-with-chatgpt-Figure3.12.jpg)

图 3.12： 生成的密钥现已列出

可以通过单击绿色的“Authentication”链接访问 API 介绍教程的链接，如 *图 3.12* 所示。

（此链接指向 [`platform.openai.com/docs/api-reference/introduction`](https://platform.openai.com/docs/api-reference/introduction)）

OpenAI 网站上有一个链接，如下所示：

[`openai.com/blog/gpt-4-api-general-availability`](https://openai.com/blog/gpt-4-api-general-availability)

这显示了可访问的 ChatGPT 版本的状态。

### 使用 ChatGPT 模型 ID

ChatGPT 模型在链接 [`platform.openai.com/docs/models/overview`](https://platform.openai.com/docs/models/overview) 中有详细描述。

我们用于示例查询的模型是 `gpt-3.5-turbo`。Eclipse IDE 的安装将在 *第 5 章，最新开源 Eclipse Java IDE 的安装* 中逐步展示。

运行 ChatGPT API 代码示例，我们按照以下步骤在 Eclipse IDE 中创建一个项目，并单击“创建 Java 项目”链接，如 *图 3.13* 所示。

![](img/practical-java-programming-with-chatgpt-Figure3.13.jpg)

图 3.13： 在新的 Eclipse 安装中选择了“创建 Java 项目”

我们将 Eclipse IDE 项目名称输入为 `ChatGPTAPI_ExampleChapter3`，在 *图 3.14* 中高亮显示。

![](img/practical-java-programming-with-chatgpt-Figure3.14.jpg)

图 3.14： 项目名称输入为 *ChatGPTAPI_ExampleChapter3*

一旦我们单击“完成”按钮，新项目即创建完成，如 *图 3.15* 所示。

![](img/practical-java-programming-with-chatgpt-Figure3.15.jpg)

图 3.15： 单击 *Finish* 按钮在 IDE 中创建 Eclipse 项目

我们现在创建一个名为 `ChatGPTApi` 的新类，包名为 `com.asb`，如 *图 3.16* 中高亮所示。

![](img/practical-java-programming-with-chatgpt-Figure3.16.jpg)

图 3.16： 创建了一个名为 *ChatGPTApi* 的新 Java 类

单击“完成”按钮后，新的 `ChatGPTApi` Java 类会获得一个空的“骨架”结构，准备粘贴代码，如 *图 3.17* 所示。

![](img/practical-java-programming-with-chatgpt-Figure3.17.jpg)

图 3.17： 显示空代码结构

如 *图 3.18* 所示，加载的代码存在一些问题。首先，我们需要提供一个有效的 `okhttp3.jar` 文件版本，因为项目的类路径中缺少此文件。

![](img/practical-java-programming-with-chatgpt-Figure3.18.jpg)

图 3.18： 原始 ChatGPT 响应 Java 代码的初始加载

我们现在可以将从 Maven 网站下载的 `okhttp-4.11.0.jar` 文件复制到 Linux 服务器上的一个新 Eclipse 目录区域 `/root/eclipse/eclipse/AILibs`。这用于保存外部 `.jar` 文件库，以支持 ChatGPT API 依赖项。

![](img/practical-java-programming-with-chatgpt-Figure3.19.jpg)

图 3.19： 推荐的 *ChatGPT* jar 文件 *okhttp-4.11.0.jar* 被复制到 *Eclipse* 区域

选择项目属性以更新项目类路径，如 *图 3.20* 所示。

![](img/practical-java-programming-with-chatgpt-Figure3.20.jpg)

图 3.20： 选择项目属性以更新项目类路径

使用“添加外部 jar”选项更新类路径，如 *图 3.21* 所示。

![](img/practical-java-programming-with-chatgpt-Figure3.21.jpg)

图 3.21： 单击 *Add External JARs* 按钮

我们现在可以通过浏览我们创建的 Eclipse jar 区域来添加我们下载并复制的 jar 文件，如 *图 3.22* 所示。

![](img/practical-java-programming-with-chatgpt-Figure3.22.jpg)

图 3.22： 从目录 */root/eclipse/eclipse/AILibs* 中选择 *okhttp-4.11.0.jar* 文件

我们发现需要另一个支持 Java 库。在运行程序时，出现了一个错误：

“无法解析类型 `okio.ByteString`。它从必需的类型 `okhttp3.RequestBody` 中间接引用。`ChatGPTApi.java` /`ChatGPTAPI_ExampleChapter3`/`src`/`com`/`asb` 第 1 行 Java 问题”

我们搜索找到了链接：

[`stackoverflow.com/questions/35329028/okhttp-error-cannot-access-bytestring`](https://stackoverflow.com/questions/35329028/okhttp-error-cannot-access-bytestring)

所以，我们需要下载 `okio` jar 文件。我们使用了链接：[`mvnrepository.com/artifact/com.squareup.okio/okio`](https://mvnrepository.com/artifact/com.squareup.okio/okio)

这个 jar 有高亮显示的链接：

[`mvnrepository.com/artifact/com.squareup.okio/okio/2.8.0`](https://mvnrepository.com/artifact/com.squareup.okio/okio/2.8.0)

我们选择了最新的可用稳定版本，即 2.8（如博客错误响应中所示）。

注意

*后来的 *okio* jar 文件版本 3.4 和 3.5 不起作用（我们试过），而且体积也小得多。*

![](img/practical-java-programming-with-chatgpt-Figure3.23.jpg)

图 3.23： 从 */root/eclipse/eclipse/AILibs* 添加了 *okio-2.8.0.jar* 文件

第一次运行时，我们得到：

```
Exception in thread "main" java.lang.NoClassDefFoundError: kotlin/jvm/internal/markers/KMappedMarker
```

互联网搜索建议我们需要 `kotlin-stdlib-1.3.41.jar`。（这可以在页面找到：[`mvnrepository.com/artifact/org.jetbrains.kotlin/kotlin-stdlib-jdk7/1.3.41`](https://mvnrepository.com/artifact/org.jetbrains.kotlin/kotlin-stdlib-jdk7/1.3.41)）

然后，我们还使用以下 URL 链接添加了 `kotlin-runtime-1.2.71.jar`：

[`mvnrepository.com/artifact/org.jetbrains.kotlin/kotlin-runtime`](https://mvnrepository.com/artifact/org.jetbrains.kotlin/kotlin-runtime)

[`repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-runtime/1.2.71/kotlin-runtime-1.2.71.jar`](https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-runtime/1.2.71/kotlin-runtime-1.2.71.jar)

现在，我们收到错误消息：

```
Error caused by: java.lang.ClassNotFoundException: kotlin.collections.AbstractList
```

我们选择了以下链接以获取有关如何解决此问题的一些想法：

[`beginnersbook.com/2017/12/kotlin-in-eclipse-ide/`](https://beginnersbook.com/2017/12/kotlin-in-eclipse-ide/)

因此，我们意识到需要为 Eclipse 安装 Kotlin 插件框架以满足项目依赖项。我们选择了“帮助”下拉菜单，“Eclipse Marketplace…”菜单选项，如 *图 3.24* 所示。

![](img/practical-java-programming-with-chatgpt-Figure3.24.jpg)

图 3.24： 单击 *Help* 下拉菜单中的 *Eclipse Marketplace…* 菜单选项

我们在搜索结果中选择“Enhanced Kotlin for Eclipse”，如 *图 3.25* 所示，并选中所有复选框。

![](img/practical-java-programming-with-chatgpt-Figure3.25.jpg)

图 3.25： 显示 Kotlin 安装选项

选择所有 Kotlin 的支持包，如 *图 3.26* 所示。

![](img/practical-java-programming-with-chatgpt-Figure3.26.jpg)

图 3.26： 选中完整的 Kotlin 安装选项复选框

显示许可证文本，我们单击高亮显示的“我接受”单选按钮选项，如 *图 3.27* 所示。

![](img/practical-java-programming-with-chatgpt-Figure3.27.jpg)

图 3.27： 选择 *I accept* 选项并单击 *Finish* 按钮

下一个屏幕显示“信任机构”，我们可以选择允许更新，如 *图 3.28* 所示。

![](img/practical-java-programming-with-chatgpt-Figure3.28.jpg)

图 3.28： 需要选择 *Trust Authorities* 以允许按需更新

在 ChatGPT 建议的代码第一次（部分成功）运行时，我们得到：

```
{
  "error": {
    "message": "This is a chat model and not supported in the v1/completions endpoint. Did you mean to use v1/chat/completions?",
    "type": "invalid_request_error",
    "param": "model",
    "code": null
  }
}
```

上述消息说明了在几篇文章中描述的关于 ChatGPT API 支持的代码的“churn”（频繁变动）。不幸的是，API 参数一点也不稳定。模型引用名称和网页链接经常被 OpenAI 更改，导致 ChatGPT 响应中给出的示例 API 代码很快过时。

然而，即使有这个限制，对于更稳定的需求，例如我们在本书其余部分用作示例的 Java 代码算法，ChatGPT 的响应非常有用。

即使在更新了几个库的导入（如 *图 3.29* 所示）并为 Eclipse 使用 Kotlin 插件之后，前述问题仍然存在。

![](img/practical-java-programming-with-chatgpt-Figure3.29.jpg)

图 3.29： 允许运行代码的最终项目 jar 文件列表

为了走到这一步，我们必须遵循以下步骤：

1.  添加以下导入：
    ```
    package com.asb;

    import okhttp3.MediaType;
    import okhttp3.OkHttpClient;
    import okhttp3.Request;
    import okhttp3.RequestBody;
    import okhttp3.Response;
    ```
2.  然后使用 Eclipse Marketplace 运行 Enhanced Kotlin 插件安装。
3.  最后，我们拥有了运行程序代码所需的库，没有错误，但仍然没有有效的 JSON 结构。

我们最终得到：

```
Request=Request{method=POST, url=https://api.openai.com/v1/chat/completions, headers=[Authorization:Bearer sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxBlbkFJVAxxxxxxxxxxxxxxxxxxx, Content-Type:application/json, messages:[{"role": "user", "content": "What is the OpenAI mission?" }]}{"error": {"message": "We could not parse the JSON body of your request. (HINT: This likely means you aren't using your HTTP library correctly. The OpenAI API expects a JSON payload, but what was sent was not valid JSON. If you have trouble figuring out how to fix this, please contact us through our help center at help.openai.com.)", "type": "invalid_request_error", "param": null, "code": null}}
```

我们最终版本的代码，使用前述库，如下所示：

```java
package com.asb;

import okhttp3.MediaType;
import okhttp3.OkHttpClient;
import okhttp3.Request;
import okhttp3.RequestBody;
import okhttp3.Response;

public class ChatGPTApi {
    private static final String API_KEY = "sk-xxxxxxxxxxxxxxxxxxxxxxBlbkFJVAxxxxxxxxxxxxxxxxxx";
    private static final String MODEL_ID = "\"gpt-3.5-turbo\"";

    /*
     * ASB Software Development Addition and URL change we know the following URL works:
     *
     * https://api.openai.com/v1/chat/completions -H "Authorization: Bearer sk-xxxxxxxxxxxxxxxxxxxxxxBlbkFJVAxxxxxxxxxxxxxxxxxx" -H "Content-Type: application/json" -d '{"model": "gpt-3.5-turbo", "messages": [{"role": "user", "content": "What is the OpenAI mission?"}] }'
     *
     */
    // Original private static final String API_URL = "https://api.openai.com/v1/engines/" + MODEL_ID + "/completions";
    // NEW private static final String API_URL = "https://api.openai.com/v1/chat/completions/";
    private static final String API_URL = "https://api.openai.com/v1/chat/completions";

    public static String getResponseFromGPT(String prompt) throws Exception {
        OkHttpClient client = new OkHttpClient().newBuilder().build();
        MediaType mediaType = MediaType.parse("application/json");
        // ASB Original line gave the error "message": "you must provide a model parameter",
        //RequestBody body = RequestBody.create(mediaType, "{  \"prompt\": \"" + prompt + "\",\"temperature\":0.7,\"max_tokens\":60}");
        RequestBody body = RequestBody.create(mediaType, "{  \"\"model\"\":  \"" + MODEL_ID + "\",\"messages\": [{\"role\": \"user\", \"content\":" + prompt + "\",\"temperature\":0.7,\"max_tokens\":60}");
        Request request = new Request.Builder()
                .url(API_URL)
                .method("POST", body)
                .addHeader("Authorization", " Bearer " + API_KEY)
                .addHeader("Content-Type", "application/json")
                .addHeader("messages", " [{\"role\": \"user\", \"content\": \"What is the OpenAI mission?\" }") //}]
                .build();
        System.out.print("Request=" + request.toString());
        Response response = client.newCall(request).execute();
        String responseJson = response.body().string();
        response.close();
        return responseJson;
    }

    public static void main(String[] args) throws Exception {
        String responseJson = getResponseFromGPT("Hello, how are you?");
        System.out.println(responseJson); // ASB for debug output
    }
}
```

注意

*以下链接提供了一个更有用的示例：*

*[`www.infoworld.com/article/3697151/build-a-java-application-to-talk-to-chatgpt.html`](https://www.infoworld.com/article/3697151/build-a-java-application-to-talk-to-chatgpt.html)*

### 结论

我们在本章中从 ChatGPT 收到的示例 Java 代码说明了在几篇文章中描述的关于 ChatGPT API 支持的代码的“churn”（频繁变动）。

我们需要意识到，模型引用名称经常被 OpenAI 更改，因此响应中给出的示例 API 代码的 ChatGPT 响应很快就会过时。

然而，即使有这个限制，对于更稳定的需求，例如我们在本书其余部分用作示例的 Java 代码算法，响应非常有用。

即使在更新了几个库的导入之后，前述问题仍然存在。在下一章中，我们将研究关于二分搜索算法问题所获得的响应。我们将看到 ChatGPT 对此的响应要有用得多。

### 要点回顾

*   要使用 OpenAI API，您需要一个 OpenAI API 密钥，可以通过注册 OpenAI 账户获得。这允许创建 API 密钥以使用 ChatGPT API。
*   ResearchGate 有一份免费下载的出版物（版权所有 ASB Software Development Limited），可用于安装免费的 RedHat RHEL 8.x Linux 操作系统，包括在 MS Windows 操作系统上运行的配套 VMware 虚拟服务器：https://doi.org/10.13140/RG.2.2.14590.95049
*   我们最终不得不使用 `okhttp.jar` 文件的 3.2 版本，因为更高版本中删除了一些我们需要的功能。
*   在 Eclipse 中，我们还发现必须将 Eclipse 项目的 JVM 从 Java 17 更改为 Java 11 才能运行 OkHttp 系统。
*   后来的 `okio` jar 文件版本 3.4 和 3.5 不起作用（我们试过），而且比 2.8 版本小得多。还需要 `kotlin-stdlib-1.3.41.jar`。（这可以在页面找到：[`mvnrepository.com/artifact/org.jetbrains.kotlin/kotlin-stdlib-jdk7/1.3.41`](https://mvnrepository.com/artifact/org.jetbrains.kotlin/kotlin-stdlib-jdk7/1.3.41)）。

### 多项选择题

1.  哪个 ChatGPT 模型可以用于声音文件到文本的翻译？
    1.  `text-davinci-003`
    2.  `gpt-3.5-turbo`
    3.  `whisper-1`
    4.  `ChatML3`
2.  哪个支持 Java 库是 OkHttp 进行 I/O 操作所必需的？
    1.  `annotations-13.jar`
    2.  `kotlin-reflect.jar`
    3.  `okio-2.8.0.jar`
    4.  `kotlin-stdlib.jar`
3.  以下哪项是 Whisper 支持的当前声音文件扩展名列表？
    1.  `m4a`, `mp3`, `mp4`, `mpeg`, `mpga`, `wav`, `webm`
    2.  `mtm`, `ec3`, `sf2`, `midi`, `mpga`, `wav`, `webm`
    3.  `m4a`, `mp3`, `mp4`, `mpeg`, `mtm`, `ec3`, `sf2`
    4.  `vpw`, `sds`, `dct`, `vag`, `mp4`, `mpeg`, `mtm`
4.  哪个 Linux 命令可以通过重命名来移除文件名中的空格？
    1.  `pwd`
    2.  `cp`
    3.  `ls`
    4.  `mv`
5.  在本章中，我们使用了以下哪个 Java 下载网站来下载 ChatGPT Java 库文件？
    1.  GitHub
    2.  Maven Central Repository
    3.  SourceForge
    4.  JCenter

### 答案

1.  c
2.  c
3.  a
4.  d
5.  b

### 问题

1.  使用 ChatGPT 为其自身 API 接口开发 Java 代码的主要缺点是什么？
2.  为什么验证 ChatGPT 的响应很重要？“幻觉”一词是什么意思？
3.  描述您将用于验证从 ChatGPT 响应生成的 Java 代码的步骤。
4.  Eclipse 的 Kotlin 插件框架是做什么用的？在 Java 项目中使用这种语言有什么优势？

### 关键术语

*   **HTTP**: 超文本传输协议 (HTTP) 是一种互联网通信协议，用于 Web 浏览器或客户端程序与服务器之间以标准格式（XML、HTML 和 JSON）发布和获取数据，任何系统都可以解释这些格式。
*   **Eclipse IDE**: Eclipse 是一个集成开发环境 (IDE)，用于计算机编程，本章演示了它与 Java 和 Kotlin 语言的使用。它包含一个基础工作空间和一个可扩展的插件系统，该系统提供了 Kotlin 插件，我们也展示了如何安装。
*   **HTML**: 超文本标记语言。
*   **JSON**: JavaScript 对象表示法 (JSON) 是一种标准的嵌套文本格式，其标签类似于 XML，但使用花括号分隔符，而不是 XML 使用的尖括号；这两种标准都用于表示结构化数据。
*   **JVM**: Java 虚拟机运行 Java 类文件，这些文件随后被编译成特定于机器的 Java JVM 二进制代码，称为字节码，机器解释该代码，但也可以编译以加快执行速度。
*   **Kotlin**: Kotlin 是一种与 Java 非常相似的语言，可以与 Java 代码一起运行，因为它使用相同的 jar 文件结构。它是一种高级编程语言，旨在与 Java 完全互操作，Kotlin 标准库的 JVM 版本依赖于 Java 类库。据说它的编码行数比 Java 精简约 40%，因此效率更高。
*   **LLM**: 这代表大型语言模型 (LLM)，ChatGPT 和其他 AI 系统使用它来训练他们的知识数据库。它们几乎总是巨大的数据集，通常以 PB 为单位，用于生成和预测新内容。
*   **REST API**: REST API，有时称为“RESTful”API，是一种 API（应用程序编程接口），它将命令从程序或 Web 浏览器发布到基于 HTTP 的目标 Web 服务器，该服务器旨在处理数据并返回结果。REST 代表表述性状态转移。发送和返回的数据通常结构化为 XML 或 JSON 消息。我们在本章的示例中介绍了它的使用，用于基于 REST 的 ChatGPT AI API 接口。
*   **URL**: 统一资源定位符标识特定的 Web 服务器，通常是一个网页或可下载的文件或文档，并链接到在线内容，可以从浏览器或客户端程序访问。
*   **XML**: 可扩展标记语言 (XML) 是一种标记语言，其用途与 JSON 非常相似，用于保存结构化数据。XML 使用的尖括号允许轻松解析结构化数据，以便提取子集进行进一步处理。XML 用于一些较旧的 REST API 服务，但 JSON 是最常用的。

# 第四章

## 使用二分搜索的 Java 程序

### 引言

在本章中，我们提示 ChatGPT 提供一个使用二分搜索的 Java 程序。二分搜索方法接收一个已排序的整数数组和一个要搜索的目标整数。如果找到，它返回目标整数在数组中的索引，如果未找到，则返回 -1。该方法首先初始化两个变量 `left` 和 `right`，它们表示搜索空间的左右边界。最初，搜索空间是整个数组。然后，该方法进入一个循环，只要搜索空间未被耗尽，循环就会继续。

### 结构

在本章中，我们将讨论以下主题：

*   AI 提示与响应
*   使用 Eclipse Java 代码进行 Java 代码验证

### AI 提示与响应

我们首先向 Ask AI 手机应用程序提出了以下问题，并收到了如下响应（基于 ChatGPT 3.5）：

1.  您有用于二分搜索程序的 Java 代码方法吗？

    *“当然！这是一个二分搜索的 Java 代码方法示例：”*

    ```java
    public static int binarySearch(int[] array, int target) {
        int left = 0;
        int right = array.length - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (array[mid] == target) {
                return mid;
            } else if (array[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return -1;
    }
    ```

    *“此方法接收一个整数数组和一个要搜索的目标整数。如果找到，它返回目标整数在数组中的索引，如果未找到，则返回 -1。*

    *该方法首先初始化两个变量 `left` 和 `right`，它们表示搜索空间的左右边界。最初，搜索空间是整个数组。*

    *然后，该方法进入一个循环，只要搜索空间未被耗尽（即 `left <= right`），循环就会继续。在循环内部，它使用公式 `mid = left + (right - left) / 2` 计算当前搜索空间的中点。然后，它将数组中点的值与目标值进行比较。*

    *如果中点的值等于目标，该方法返回中点的索引。如果中点的值小于目标，该方法将 `left` 更新为 `mid + 1`，有效地将搜索空间缩小到当前搜索空间的右半部分。如果中点的值大于目标，该方法将 `right` 更新为 `mid - 1`，有效地将搜索空间缩小到当前搜索空间的左半部分。*

    *如果该方法完成循环而没有找到目标值，它返回 -1 以指示目标值不在数组中。”*

在前面的示例中，通过 Ask AI 手机应用程序访问的 ChatGPT 3.5 没有提供用于测试该算法的主 Java 程序方法。当我们向 ChatGPT 网页应用程序 ([`chat.openai.com/`](https://chat.openai.com/)）提出相同问题时，得到了以下代码，其中确实包含一个 `main` 方法，但描述要简单得多。

![](img/practical-java-programming-with-chatgpt-Figure-4.1.jpg)

图 4.1： 此处提供了 Main java 代码，但描述较短

注意

*实际生成的代码很可能随时间变化。例如，我加粗了本章所示二分搜索代码列表中早期响应的一些补充内容。*

```java
public class BinarySearch {
    /**
     * Binary search method to find the target element in a sorted array.
     *
     * @param arr The sorted array to search in.
     * @param target The element to search for.
     * @return The index of the target element if found; otherwise, -1.
     */
    public static int binarySearch(int[] arr, int target) {
        int left = 0;
        int right = arr.length - 1;
        while (left <= right) {
            // If the middle element is the target, return its index
            if (arr[mid] == target) {
                return mid;
            }
            // If the target is in the left half, discard the right half
            if (arr[mid] > target) {
                right = mid - 1;
            } else { // If the target is in the right half, discard the left half
                left = mid + 1;
            }
        }

        // If the target is not found, return -1
        return -1;
    }

    public static void main(String[] args) {
        int[] arr = {2, 5, 8, 12, 16, 23, 38, 45, 56, 72, 91};
        int target = 23;

        int index = binarySearch(arr, target);

        if (index != -1) {
            System.out.println("Element found at index: " + index);
        } else {
            System.out.println("Element not found in the array.");
        }
    }
}
```

我们可以向下滚动代码窗口以显示 ChatGPT AI 的描述，如下所示：

*在这个例子中，我们有一个已排序的数组 `arr`，我们使用 `binarySearch` 方法搜索目标元素。如果找到目标元素，该方法将返回其索引；否则，将返回 -1 表示数组中不存在该元素。提供的 `main` 方法演示了如何使用带有示例数组的 `binarySearch` 方法。*

### 使用 Eclipse Java 代码进行 Java 代码验证

为了完全验证二分查找算法，我们需要提供的一个要求是已排序的数组。因此，我们向 ChatGPT 网页应用程序（[`chat.openai.com`](https://chat.openai.com)）提出了这个问题。这个问题及其回应如下：

您有使用 Java 程序将整数值数组按升序数字顺序排序的高效排序算法示例吗？

我们得到的回应如下：

“当然！一种高效的排序算法是快速排序算法。它是一种分治算法，通过选择一个‘枢轴’元素并将数组划分为两个子数组，一个包含小于枢轴的元素，另一个包含大于枢轴的元素。然后递归地对子数组进行排序。

以下是一个实现快速排序算法将整数值数组按升序数字顺序排序的 Java 程序：

```java
public class QuickSort {
    public static void main(String[] args) {
        int[] arr = { 9, 7, 5, 11, 12, 2, 14, 3, 10, 6 };

        System.out.println("Original array:");
        printArray(arr);

        quickSort(arr, 0, arr.length - 1);

        System.out.println("Sorted array:");
        printArray(arr);
    }

    public static void quickSort(int[] arr, int low, int high) {
        if (low < high) {
            int pi = partition(arr, low, high);

            quickSort(arr, low, pi - 1);
            quickSort(arr, pi + 1, high);
        }
    }

    public static int partition(int[] arr, int low, int high) {
        int pivot = arr[high];
        int i = (low - 1);
        for (int j = low; j < high; j++) {
            if (arr[j] < pivot) {
                i++;
                int temp = arr[i];
                arr[i] = arr[j];
                arr[j] = temp;
            }
        }
        int temp = arr[i + 1];
        arr[i + 1] = arr[high];
        arr[high] = temp;

        return i + 1;
    }

    public static void printArray(int[] arr) {
        for (int num : arr) {
            System.out.print(num + " ");
        }
        System.out.println();
    }
}
```

在这个程序中，`quickSort` 方法是快速排序算法的主要驱动程序，`partition` 方法负责围绕枢轴重新排列元素。`printArray` 方法仅用于在排序前后显示数组。

*请记住，虽然快速排序平均效率很高，但在最坏的情况下其性能可能会下降。其他排序算法，如归并排序或 TimSort，可能更适合关注最坏情况性能的场景。”*

![](img/practical-java-programming-with-chatgpt-Figure-4.2.jpg)

图 4.2： ChatGPT 对我们排序算法问题的响应

如果我们想要获得最有效的排序，我们需要能够检查 ChatGPT 引用的其他排序算法，并让它提供额外的代码来提供计时。

所以，我们提出了如下问题：

您有使用 Java 程序实现归并排序算法的示例吗？该程序将整数值数组按升序数字顺序排序，并包含测量排序性能的代码？

*当然！以下是使用 Java 实现的归并排序算法示例，以及使用 `System.currentTimeMillis()` 方法测量排序性能的代码。归并排序是一种分治排序算法，它将未排序的列表分成更小的子列表，直到每个子列表包含一个元素。然后，它反复合并这些子列表以产生排序后的输出。*

```java
import java.util.Arrays;

public class MergeSortExample {

    public static void merge(int[] arr, int left, int mid, int right) {
        int n1 = mid - left + 1;
        int n2 = right - mid;

        int[] leftArray = new int[n1];
        int[] rightArray = new int[n2];

        System.arraycopy(arr, left, leftArray, 0, n1);
        System.arraycopy(arr, mid + 1, rightArray, 0, n2);

        int i = 0, j = 0, k = left;

        while (i < n1 && j < n2) {
            if (leftArray[i] <= rightArray[j]) {
                arr[k++] = leftArray[i++];
            } else {
                arr[k++] = rightArray[j++];
            }
        }

        while (i < n1) {
            arr[k++] = leftArray[i++];
        }

        while (j < n2) {
            arr[k++] = rightArray[j++];
        }
    }

    public static void mergeSort(int[] arr, int left, int right) {
        if (left < right) {
            int mid = left + (right - left) / 2;

            mergeSort(arr, left, mid);
            mergeSort(arr, mid + 1, right);

            merge(arr, left, mid, right);
        }
    }

    public static void main(String[] args) {
        int[] arr = {12, 11, 13, 5, 6, 7};

        System.out.println("Original array: " + Arrays.toString(arr));

        long startTime = System.currentTimeMillis();
        mergeSort(arr, 0, arr.length - 1);
        long endTime = System.currentTimeMillis();

        System.out.println("Sorted array: " + Arrays.toString(arr));
        System.out.println("Time taken: " + (endTime - startTime) + " milliseconds");
    }
}
```

在此示例中，`merge` 方法合并两个已排序的子数组，`mergeSort` 方法递归地将数组分成更小的部分。`main` 方法演示了如何使用这些方法对整数数组进行排序并测量排序过程所用的时间。请记住，要进行更精确的性能测量，您可以考虑使用 `System.nanoTime()` 而不是 `System.currentTimeMillis()`。

![](img/practical-java-programming-with-chatgpt-Figure-4.3.jpg)

图 4.3： ChatGPT 对归并排序问题的响应

我们还针对第一个 ChatGPT 响应中引用的 TimSort 算法提出了类似的问题：

您有使用 Java 程序实现 TimSort 算法的示例吗？该程序将整数值数组按升序数字顺序排序，并包含测量排序性能的代码？

当然！TimSort 是一种混合排序算法，源自归并排序和插入排序。自 Python 2.3 版本以来，它一直是 Python 的标准排序算法，也用于 Java 的 `Arrays.sort()` 和 `Collections.sort()` 方法。以下是在 Java 中使用 TimSort 对整数值数组进行排序的示例，包括测量排序性能的代码：

```java
import java.util.Arrays;

public class TimSortExample {

    public static void main(String[] args) {
        int[] arr = {12, 11, 13, 5, 6, 7};

        System.out.println("Original array: " + Arrays.toString(arr));

        long startTime = System.currentTimeMillis();
        Arrays.sort(arr);
        long endTime = System.currentTimeMillis();

        System.out.println("Sorted array: " + Arrays.toString(arr));
        System.out.println("Time taken: " + (endTime - startTime) + " milliseconds");
    }
}
```

在此示例中，`Arrays.sort()` 方法用于对输入数组执行 TimSort 算法。`main` 方法演示了如何使用此方法对整数数组进行排序并测量排序过程所用的时间。请记住，要进行更精确的性能测量，您可以考虑使用 `System.nanoTime()` 而不是 `System.currentTimeMillis()`。

![](img/practical-java-programming-with-chatgpt-Figure-4.4.jpg)

图 4.4： ChatGPT 对 TimSort 问题的响应

您会注意到，我们从 ChatGPT 获得的最后一个 Java 代码数组排序示例要简洁得多，并且还使用了 Java 中对数组进行排序的行业标准内置方法。

这说明了跟进进一步问题的重要性，也说明了 ChatGPT AI 不一定会在第一时间给出最佳响应！

现在，我们可以测试 ChatGPT 提供的每个排序算法，并使用 Eclipse IDE（安装将在下一章“最新开源 Eclipse Java IDE 的安装”中介绍）验证提供的用于对我们将要使用的数组进行排序的代码。

因此，首先，我们将通过创建一个新的 Java 项目 `QuickSortValidation_Chapter4` 来测试 ChatGPT 给出的第一个程序 QuickSort，如 *图 4.5* 所示：

![](img/practical-java-programming-with-chatgpt-Figure-4.5.jpg)

图 4.5： 在 *Eclipse IDE* 中创建了 *ChatGPT* *QuickSortValidation_Chapter4* 项目

单击“下一步>”按钮显示基本的 `src` 文件夹结构，如 *图 4.6* 所示：

![](img/practical-java-programming-with-chatgpt-Figure-4.6.jpg)

图 4.6： 显示 ChatGPT *QuickSortValidation_Chapter4* 项目文件夹结构

在 *图 4.6* 中单击“完成”按钮后，我们可以添加一个包名为 `com.asb` 的 Java 类 `QuickSort`，如 *图 4.7* 所示：

![](img/practical-java-programming-with-chatgpt-Figure-4.7.jpg)

图 4.7： 在我们的 *com.asb* 包下添加了 *ChatGPT* *QuickSort* 类

在 *图 4.7* 中单击“完成”按钮后，我们得到 *图 4.8* 中所示的“骨架”java，我们可以通过粘贴 ChatGPT 给出的 QuickSort 代码来更新它：

![](img/practical-java-programming-with-chatgpt-Figure-4.8.jpg)

图 4.8： 在粘贴 *ChatGPT* 代码之前，由 *IDE* 创建的 *QuickSort* 骨架代码

来自 ChatGPT 的 QuickSort 代码被粘贴到 Eclipse IDE 中，如 *图 4.9* 所示：

![](img/practical-java-programming-with-chatgpt-Figure-4.9.jpg)

图 4.9： ChatGPT

如 *图 4.9* 所示，粘贴到类中的 QuickSort Java 代码可以看到编译时没有语法错误，并作为 Java 应用程序运行，如 *图 4.10* 所示：

![](img/practical-java-programming-with-chatgpt-Figure-4.10.jpg)

图 4.10： 在 *Eclipse IDE* 中运行 ChatGPT *QuickSort* 示例 Java 代码

*图 4.10* 中的代码成功运行，给出 *图 4.11* 中的输出：

![](img/practical-java-programming-with-chatgpt-Figure-4.11.jpg)

图 4.11： ChatGPT *QuickSort* 运行输出，显示排序后的整数数组

我们现在可以重复上述从 *图 4.7* 创建 QuickSort 类开始的步骤，用于 MergeSort 和 TimSort 类。

我们对代码做了一个小改动，只是将类名从 `MergeSortExample` 改为 `MergeSort`，如 *图 4.12* 中高亮所示：

![](img/practical-java-programming-with-chatgpt-Figure-4.12.jpg)

图 4.12： ChatGPT *MergeSort* 运行输出，显示排序后的整数数组

我们还对代码做了一个类似的小改动，只是将类名从 `TimSortExample` 改为 `TimSort`，如 *图 4.13* 中高亮显示的代码运行所示：

![](img/practical-java-programming-with-chatgpt-Figure-4.13.jpg)

图 4.13： ChatGPT *TimSort* 运行输出，显示排序后的整数数组

我们只做了一个额外的测试，使用 ChatGPT 建议的将计时更改为 `System.nanoTime()`。

这给出了以下结果，如 *图 4.14* 所示：

![](img/practical-java-programming-with-chatgpt-Figure-4.14.jpg)

图 4.14： 代码更新为使用 *System.nanoTime();* 时的结果

将此更改改为使用 `System.nanoTime();` 对其他两个排序算法重复进行：

![](img/practical-java-programming-with-chatgpt-Figure-4.15.jpg)

图 4.15： MergeSort 的计时结果现在是纳秒

因此，在一个包含 6 个元素的短数组上，MergeSort 比 TimSort 快约 50 倍。

我们还做了另一个小改动，因为报告的时间差异应命名为纳秒。此外，值得多次重复运行以获得平均值。我们还需要使用更大的数组进行测试，以比较大数组对计时的影响。

对于 QuickSort，我们添加了计时代码并得到如下输出：

```
Original array:
9 7 5 11 12 2 14 3 10 6
Sorted array:
2 3 5 6 7 9 10 11 12 14
Time taken: 1829824 nanoseconds
```

因此，MergeSort 比 QuickSort 快 100 倍以上。

但您可能会注意到 QuickSort 测试数据中有 10 个元素，因此我们将其更改为与其他两个代码示例匹配，我们得到了。

```
Original array:
12 11 13 5 6 7
Sorted array:
5 6 7 11 12 13
Time taken: 1739028 nanoseconds
```

所以，它更快，但仍然比 MergeSort 慢 100 倍以上。

因此，在我们尝试的测试中，最快的算法是 MergeSort，它也是最长的算法，有 60 行；其次是 TimSort，虽然比 MergeSort 慢约 50 倍，但它的代码长度最短，为 21 行。最初建议的 QuickSort 代码是最慢的，使用了大约 50 行代码。

### 结论

在本章中，我们介绍了 ChatGPT 为二分搜索 Java 方法创建的算法。我们比较了基于网页的 ChatGPT 与 Ask AI 版本创建的不同代码。我们提出了额外的问题，要求对数组进行排序，作为二分搜索算法的输入，并发现 ChatGPT 的第一次响应并不总是最好的响应。

在 *第 5 章，最新开源 Eclipse Java IDE 的安装* 中，我们将介绍最新可用版本的 Eclipse Java IDE（Eclipse IDE 2023-06 R - Eclipse IDE for Java Developers），我们将下载它，并逐步介绍在 MS Windows 10 和 RedHat Enterprise Linux RHEL 8.x 上的安装。

### 要点回顾

*   ChatGPT 实际生成的代码很可能随时间变化。
*   跟进进一步问题很重要，因为 ChatGPT AI 不一定会在第一时间给出最佳响应！
*   建议测试 ChatGPT 提供的每个算法，并验证提供的代码及其效率。

### 多项选择题

1.  哪种排序算法使用的代码行数最少？
    1.  QuickSort
    2.  MergeSort
    3.  TimSort
    4.  partition
2.  哪种排序算法最有效？
    1.  QuickSort
    2.  MergeSort
    3.  TimSort
    4.  partition
3.  在 ChatGPT 给出的示例 QuickSort 程序中，哪个方法负责围绕枢轴重新排列元素？
    1.  `quickSort` 方法
    2.  `partition` 方法
    3.  `printArray` 方法
    4.  `main` 方法

### 答案

1.  c
2.  b
3.  b

### 问题

1.  您会使用哪种算法为我们正在测试的二分搜索程序预排序整数数组？
2.  您如何验证您选择的算法是最佳选择？
3.  您会向 ChatGPT 提出什么问题来确定您正在使用最快的排序算法？（您可以尝试一下，看看 AI 会给您什么响应）。

### 关键术语

*   **AI**: 人工智能软件，模拟您可能期望从人类操作员那里得到的对问题的回答。
*   **OpenAI**: 是开发了 ChatGPT 的美国人工智能研究实验室，包括非营利组织 OpenAI 和其营利性子公司 OpenAI Limited。
*   **Ask AI**: 可用于访问 ChatGPT 3.5 的 Android 手机应用程序。
*   **ChatGPT**: ChatGPT 是由 OpenAI 开发的语言模型。它基于 GPT（生成式预训练 Transformer）架构，免费使用选项具体为 GPT-3.5。该模型旨在生成类似人类的文本响应，使其能够进行交互式和听起来自然的对话。

# 第五章

## 最新开源 Eclipse Java IDE 的安装

### 引言

在本章中，我们介绍最新可用版本的 Eclipse Java IDE（Eclipse IDE 2023-06 R - Eclipse IDE for Java Developers），然后进行下载。随后，我们逐步介绍在 MS Windows 10 和 RedHat Enterprise Linux (RHEL 8.x) 上的安装过程。

### 结构

在本章中，我们将讨论以下主题：

*   下载 Eclipse Java IDE
*   Eclipse IDE 对二分搜索代码的验证
    *   Perplexity
    *   创建 Java BinarySearch 项目
    *   运行 Eclipse Java 程序
    *   二分搜索验证 Java 程序输出

### 下载 Eclipse Java IDE

最新可用版本的 Eclipse Java IDE（在 2023 年 6 月撰写本文时）从 Eclipse 组织网页下载，如下所示：

[`www.eclipse.org/downloads/`](https://www.eclipse.org/downloads/)

单击主页网页上的“Download x86_64”按钮，如 *图 5.1* 所示，打开 `eclipse-inst-jre-win64.exe` Windows 安装程序的网页链接，如 *图 5.2* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.1.jpg)

图 5.1： 选择主页上的 *Download x86_64* 按钮

如 *图 5.2* 所示，现在可以通过单击“下载”按钮获得 `eclipse-inst-jre-win64.exe` Windows 安装程序。镜像站点是随机选择的，例如，根据我们在欧洲地区的位置，选择了德国 – dogado GmbH。但是，如果需要，您可以通过单击“选择另一个镜像”链接并从列表中选择来更改服务器，如下所示：

**欧洲**

*   德国: dogado GmbH
*   捷克共和国: UPC Ceska republika, a.s.
*   俄罗斯联邦: Tomsk State Pedagogical University
*   德国: University of Applied Sciences Esslingen
*   瑞典: Academic Computer Club, Umea University
*   法国: CNRS IBCP
*   德国: University of Erlangen-Nuremberg
*   德国: RWTH Aachen University
*   意大利: Consortium GARR
*   荷兰: SNT, University of Twente
*   土耳其: Linux Kullanicilari Dernegi

**北美洲**

*   加拿大: Rafal Rzeczkowski
*   美国: Jevin Canders
*   美国: Clarkson University Open Source Institute
*   加拿大: University of Waterloo Computer Science Club
*   美国: University of Maryland
*   美国: XMission Internet
*   美国: OSU Open Source Lab

**亚洲**

*   韩国: Kakao Corp.
*   中国: Dalian Neusoft University of Information (大连东软信息学院)
*   塞浦路斯: University of Cyprus, Library
*   日本: Japan Advanced Institute of Science and Technology
*   日本: Yamagata University
*   日本: Yamagata University
*   中国: eScience Center, Nanjing University

**澳大利亚/大洋洲**

*   澳大利亚: Australian Academic Research Network

**南美洲**

*   巴西: C3SL - Federal University of Parana

![](img/practical-java-programming-with-chatgpt-Figure5.2.jpg)

图 5.2： 单击下载按钮获取 eclipse-inst-jre-win64.exe Windows 版本

可以在浏览器的状态栏窗口中查看 123 Mbyte 下载的进度，如 *图 5.3* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.3.jpg)

图 5.3： 可以查看 123 Mbyte 下载的进度

对于 Linux 安装，我们可以使用以下链接作为起点：

[`www.eclipse.org/downloads/packages/`](https://www.eclipse.org/downloads/packages/)

这将显示以下网页，如 *图 5.4* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.4.jpg)

图 5.4： 选择高亮显示的 *Linux x86_64* 为我们的 *RHEL 8.x* 服务器下载

通过单击高亮显示的“下载”按钮，可以获得 Linux tar 和 gzipped Eclipse 文件 `eclipse-java-2023-06-R-linux-gtk-x86_64.tar.gz`，如 *图 5.5* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.5.jpg)

图 5.5： 下载 Linux 文件 *eclipse-java-2023-06-R-linux-gtk-x86_64.tar.gz*

我们可以在浏览器的状态窗口中检查 326 Mbyte 下载的进度，如 *图 5.6* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.6.jpg)

图 5.6： 可以查看 326 Mbyte 下载的进度

下载的 `eclipse-java-2023-06-R-linux-gtk-x86_64.tar.gz` 文件从映射的 Windows Installs 目录区域复制到我们的 VMware RedHat Linux RHEL 8 服务器，然后解包，如 *图 5.7* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.7.jpg)

图 5.7： 解压下载的 *eclipse-java-2023-06-R-linux-gtk-x86_64.tar.gz* 文件

我们在 root 用户的 `/root` 文件夹下创建了一个 `eclipse` 目录，然后使用以下命令复制并解包 Eclipse IDE 程序：

```
mkdir eclipse
cp /mnt/hgfs/Installs/eclipse-java-2023-06-R-linux-gtk-x86_64.tar.gz .
tar -zxvf eclipse-java-2023-06-R-linux-gtk-x86_64.tar.gz
```

现在可以使用命令 `./eclipse` 从解包后的 `/root/eclipse/eclipse` 文件夹启动 eclipse 程序，如 *图 5.8* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.8.jpg)

图 5.8： 使用 *./eclipse* 从 */root/eclipse/eclipse* 启动 eclipse 程序

程序启动时显示 Eclipse 程序的启动画面，显示版本和加载进度状态栏，如 *图 5.9* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.9.jpg)

图 5.9： Eclipse 2023-06 版本启动画面

单击“启动”按钮（我们使用默认的 Eclipse 工作空间目录区域），如 *图 5.10* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.10.jpg)

图 5.10： 单击 *Eclipse* 程序 *Launch* 按钮（使用默认工作空间区域）

最后，为启动的 Eclipse IDE 程序显示欢迎页面，如 *图 5.11* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.11.jpg)

图 5.11： 为启动的 Eclipse IDE 程序显示欢迎页面

### Eclipse IDE 对二分搜索代码的验证

在之前的 *第 4 章，使用二分搜索的 Java 程序* 中，我们看到了几个版本的 Java 代码用于实现二分搜索算法。此外，我们深入研究了大量支持程序代码片段，以提供所需的已排序整数值数组，作为我们找到的二分搜索 Java 代码示例的输入。

在本节中，我们将探索另一个用于 ChatGPT AI 的前端客户端应用程序，它提供了一些之前书中演示的 Ask AI Android 手机应用程序所缺少的额外功能。

### Perplexity

还有另一个手机应用程序，其默认模式可以免费使用，它比我们一直在使用的 Ask AI 具有更有用的功能。

有一个比较网站列出了几个 AI 应用程序选项，如下所示：

[`sourceforge.net/software/product/Perplexity-AI/alternatives`](https://sourceforge.net/software/product/Perplexity-AI/alternatives)

尽管此链接信息丰富，但其比较表（如 *图 5.12* 所示）对于 Perplexity 来说已经过时，因为它没有 Android 手机应用程序或 Apple iPad 支持的复选框（我们将在 2023 年 8 月 12 日证明其完全支持）。

在 2023 年 3 月 31 日，以下链接有一篇关于 Perplexity 的评论，标题为

“*如何使用 Perplexity，唯一重要的 iPhone ChatGPT 应用程序 (bgr.com)”*：

[`bgr.com/entertainment/how-to-use-perplexity-the-only-iphone-chatgpt-app-that-matters/`](https://bgr.com/entertainment/how-to-use-perplexity-the-only-iphone-chatgpt-app-that-matters/)

然而，自 3 月份 Perplexity 发布以来，情况显然发生了变化。文章指出：

“*Perplexity AI 最好的部分是，与 iPhone 的 ChatGPT 客户端或 ChatGPT 网页体验不同，您无需设置账户。Perplexity AI 在您加载到浏览器或安装 iPhone 应用程序后即可使用。* *但 Perplexity 不会提供其他 ChatGPT 功能。它不会为您编写代码或文章。*”

第一个陈述是正确的：来自 Apple 商店的 Perplexity App 是免费的，不需要 Open AI 账户。陈述的最后一点显然是不真实的，至少在使用当前版本的 Perplexity 时是这样，我们将在本章的这一部分展示。

![](img/practical-java-programming-with-chatgpt-Figure5.12.jpg)

图 5.12： SourceForge 网站 (12/08/2023) 的 *Perplexity* 比较表

Perplexity AI 由一组 AI 软件工程师于 2022 年 8 月创立：Denis Yarats、Aravind Srinivas、Johnny Ho 和 Andy Konwinski。

Perplexity 应用程序现在可以在 iPhone、Android 和 iPad 上运行，并具有由 OpenAI 的 GPT 3.5 和 Microsoft Bing 提供支持的搜索界面，可以回答用户问题（目前使用 GPT 4）。

Perplexity 非常快，并且具有 Ask AI App 目前无法提供的非常有用的功能。它显示其所有响应的互联网搜索来源。此外，它还有一个 Copilot 模式选项，可以提供额外的澄清并总结搜索结果。

另一个真正有用的功能是，每个资源在生成的代码下方显示的描述性文本中都被标记为下标数字。

可以通过在 Apple 商店中搜索来安装 iPad 版本的 Perplexity，以显示以下屏幕，如 *图 5.13* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.13.jpg)

图 5.13： *Apple* 商店中为 *iPad* 下载的 *Perplexity App*

在 iPad 上选择“获取”按钮，如 *图 5.13* 所示，我们会得到弹出窗口，如 *图 5.14* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.14.jpg)

图 5.14： 可以使用键盘输入 *Apple* 商店的 *Touch ID* 或密码

提示输入 Apple ID 电子邮件密码以允许安装 Perplexity App，如 *图 5.15* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.15.jpg)

图 5.15： 提示输入 *Apple ID* 电子邮件密码进行登录

然后我们继续下载 Perplexity，并收到启动该 App 的提示，其中包含一系列身份验证机制，可以通过 Google 账户、现有的 Apple 账户或其他电子邮件地址进行选择，如 *图 5.16* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.16.jpg)

图 5.16： 选择 *Continue with email* 选项

输入电子邮件地址（已编辑），如 *图 5.17* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.17.jpg)

图 5.17： 输入电子邮件地址以启动 *Perplexity AI App* 提示屏幕

我们在 iPad 上新安装的 Perplexity App 上输入了最初向 Ask AI 和 Open AI ChatGPT 网页应用程序提出的问题，如 *图 5.18* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.18.jpg)

图 5.18： 在 *iPad* 上向 *Perplexity App* 提出的关于 *Binary Search* 示例的问题

Perplexity AI App 不仅在其响应页面中提供 OpenAI ChatGPT 的标准功能，而且还提供，如 *图 5.19* 所示，可用的进一步资源链接列表。

![](img/practical-java-programming-with-chatgpt-Figure5.19.jpg)

图 5.19： 向下滚动时，AI 响应中显示可用资源列表

单击 *图 5.19* 右侧显示的“+2 more”按钮，我们会在弹出窗口中看到来源列表及其详细信息，如 *图 5.20* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.20.jpg)

图 5.20： 互联网上关于 *Binary Search* 算法的更多详细信息链接列表

*图 5.20* 中显示的链接可以展开如下：

1.  Java 中的二分搜索 – Javatpoint：
    [`www.javatpoint.com/binary-search-in-java`](https://www.javatpoint.com/binary-search-in-java)
2.  Java 中的二分搜索算法 – 实现与示例 – Software Testing Help：
    [`www.softwaretestinghelp.com/binary-search-in-java/`](https://www.softwaretestinghelp.com/binary-search-in-java/)
3.  Java 中的二分搜索 – GeeksforGeeks：
    [`www.geeksforgeeks.org/binary-search-in-java/`](https://www.geeksforgeeks.org/binary-search-in-java/)
4.  实现二分搜索算法的 Java 程序 – Programiz：
    [`www.programiz.com/java-programming/examples/binary-search`](https://www.programiz.com/java-programming/examples/binary-search)
5.  Java 中的二分搜索是什么？如何实现？– Edureka：
    [`www.edureka.co/blog/binary-search-in-java/`](https://www.edureka.co/blog/binary-search-in-java/)
6.  Java 中的二分搜索 – 算法示例 – freeCodeCamp：
    [`www.freecodecamp.org/news/binary-search-in-java-algorithm-example/`](https://www.freecodecamp.org/news/binary-search-in-java-algorithm-example/)

导入 Perplexity 创建的代码后，我们可以运行它，如 *图 5.21* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.21.jpg)

图 5.21： 二分搜索算法初步验证

在下一节中，我们将展示如何使用已安装的 Eclipse IDE 逐步创建此初始二分搜索程序验证，如 *图 5.21* 所示。

### 创建 Java BinarySearch 类

![](img/practical-java-programming-with-chatgpt-Figure5.22.jpg)

图 5.22： 右键单击现有的 *com.asb* 包，选择 *New-> Class* 菜单

在输入类名后，在 `com.asb` 包下创建 `BinarySearch` 类，如 *图 5.23* 所示。

![](img/practical-java-programming-with-chatgpt-Figure5.23.jpg)

图 5.23： 通过选择 *Finish* 按钮创建 *BinarySearch* Java 类

### 运行 Eclipse Java 程序

将从 Perplexity App 复制的代码粘贴到 Eclipse Java IDE 后，我们需要测试运行该应用程序，如 *图 5.24* 所示。此测试的结果显示在 *图 5.21* 中：（*二分搜索算法初步验证*）

![](img/practical-java-programming-with-chatgpt-Figure5.24.jpg)

图 5.24： *BinarySearch* 验证程序的初始运行

### 二分搜索验证 Java 程序输出

我们可以对 BinarySearch 程序的初始输出进行改进。首先，您会注意到原始数组只有 5 个元素：

```java
int[] arr = {1, 2, 3, 4, 5};
```

要搜索的元素值在 `main` 程序的下一行中设置：

```java
int key = 3;
```

您可能会惊讶于程序的输出是：

```
Element found at index 2:
```

在 Java 语言中，您必须记住数组元素是从零开始索引的，第一个数组元素的索引为 0。

我们使用 Perplexity AI App 提出了额外的问题，看看它是否能提供额外的 Java 代码来提供一个更具挑战性的测试示例，以增强我们的 MergeSort 代码，然后可以将其用于 BinarySearch 以进行更稳健的验证：

您有使用 Java 程序从随机函数生成器获取数字来填充整数数组的示例吗？

这提供了以下 Java 代码示例

![](img/practical-java-programming-with-chatgpt-Figure5.25.jpg)

图 5.25： 我们向 Perplexity 请求的 *RandomArray* 类 Java 代码

Perplexity 生成的 Java 代码文本，如 *图 5.25* 所示，显示如下：

```java
package com.asb;

import java.util.Random;

public class RandomArray {
    public static void main(String[] args) {
        int[] arr = new int[10];
        Random rand = new Random();
        for (int i = 0; i < arr.length; i++) {
            arr[i] = rand.nextInt(100); // generate random integer between 0 and 99
        }
        // print the array
        for (int i = 0; i < arr.length; i++) {
            System.out.print(arr[i] + " ");
        }
    }
}
```

然后，从原始的 BinarySearch 代码手动更新了额外的代码，如下所示：

*   `RandomArray` 代码被合并到 `BinarySearch` 主程序中，以生成要使用新的 `BinarySearchValidation` 类排序的测试数组。
*   调用 `MergeSort` 代码对 `RandomArray` 代码创建的数组进行排序。
*   从 `BinarySearch` 主程序调用原始的 `binarySearch` 函数。

```java
package com.asb;

import java.util.Arrays;
import java.util.Random; //ASB New Import from the RandomArray code example
import com.asb.MergeSort; //ASB New Import from the MergeSort class created in Chapter 4

public class BinarySearchValidatiion {
    // public class BinarySearch { //ASB Original Class name changed: 13-08-2023
    public static int binarySearchValidation(int[] arr, int key) { //ASB method changed 13-08-2023
        int low = 0;
        int high = arr.length - 1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (arr[mid] == key) {
                return mid; // ASB We return here if the key is found
            } else if (arr[mid] < key) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        // int[] arr = {1, 2, 3, 4, 5};
        // int key = 3; //ASB see below, We want to ensure we find one of the actual elements
        // ASB -New Code added from Perplexity to populate a test array, start time and sort it
        long startTime = System.nanoTime(); //ASB We log the start time
        int[] arr = new int[10];
        Random rand = new Random();
        for (int i = 0; i < arr.length; i++) {
            arr[i] = rand.nextInt(100); // generate random integer between 0 and 99
        }
        // print the array
        int key = 0; //ASB We set the key starting at zero,
        //then we use the last Randomly generated element for the key
        for (int i = 0; i < arr.length; i++) {
            System.out.print(arr[i] + " ");
            key = arr[i]; //ASB this should give us the randomly selected last element
            //as the key to be searched
        }
        //ASB Now we use the MergeSort we created earlier in Chapter 4
        System.out.println("Original array: " + Arrays.toString(arr));
        System.out.println("Search key: " + Integer.toString(key)); //ASB we also print the key to be found
        MergeSort.mergeSort(arr, 0, arr.length - 1);
        System.out.println("Sorted array: " + Arrays.toString(arr));
        // ASB -New Code End
        int result = binarySearchValidation(arr, key); //ASB Original method name changed 13-08-2023
        long endTime = System.nanoTime(); //ASB We log the end time
        System.out.println("Time taken: " + (endTime - startTime) + " nanoseconds"); //ASB Changed to nanoseconds from milliseconds
        if (result == -1) {
            System.out.println("Element not found");
        } else {
            System.out.println("Element found at index " + result);
        }
    }
}
```

现在每次运行都会给出不同的测试数据集，第一次运行结果如下：

**第一次运行：**

```
28 97 40 16 44 97 76 55 89 16 Original array: [28, 97, 40, 16, 44, 97, 76, 55, 89, 16]
Search key: 16
Sorted array: [16, 16, 28, 40, 44, 55, 76, 89, 97, 97]
Time taken: 4188251 nanoseconds
Element found at index 1
```

请注意，在第一次运行中，我们定位到了排序后数组元素的第二个值（这仍然是正确的，因为它是 16）。

**第二次运行：**

```
87 68 89 90 12 86 92 99 88 75 Original array: [87, 68, 89, 90, 12, 86, 92, 99, 88, 75]
Search key: 75
Sorted array: [12, 68, 75, 86, 87, 88, 89, 90, 92, 99]
Time taken: 3934707 nanoseconds
Element found at index 2
```

这次随机生成的数组中没有重复值，索引值正确地定位了搜索键 75。

### 结论

在本章中，我们演示了下载当前可用的 Eclipse IDE，然后使用它来验证 BinarySearch 算法。我们还介绍了 Perplexity AI App，它可以在 Android 手机或 Apple iPad 上运行。

在下一章中，我们将介绍使用 ChatGPT 帮助我们创建用于正弦波傅里叶分析的 Java 代码。

### 要点回顾

*   有几个基于 ChatGPT 的客户端应用程序，它们运行的平台扩展速度非常快，以至于像 SourceForge 这样的参考比较网站无法跟上。
*   Perplexity AI App 具有列出其响应所使用的网站来源及其网页链接的额外功能。
*   在 Java 编程语言中，数组元素从零开始编号。
*   我们可以组合 ChatGPT 提供的代码片段以提供额外的功能。

### 多项选择题

1.  对于位于北美的用户，以下哪个镜像站点最适合下载 Eclipse？
    1.  Consortium GARR
    2.  Jevin Canders
    3.  Yamagata University
    4.  C3SL - Federal University of Parana
2.  以下哪个命令用于在 Linux 系统上解包 Eclipse 安装文件？
    1.  `cp /mnt/hgfs/Installs/eclipse-java-2023-06-R-linux-gtk-x86_64.tar.gz .`
    2.  `tar -zxvf eclipse-java-2023-06-R-linux-gtk-x86_64.tar.gz`
    3.  `./eclipse`
    4.  `mkdir eclipse`
3.  SourceForge 网站 (12/08/2023) 的 Perplexity 比较表显示支持以下哪个平台列表？
    1.  Mac, Linux, iPhone, iPad
    2.  SaaS/Web, iPhone, iPad, Android
    3.  iPhone, SaaS/Web
    4.  SaaS/Web, iPhone, iPad
4.  在最终版本的 BinarySearchValidation 程序中，以下哪个 Java 方法用于对待搜索的数组进行预排序？
    1.  QuickSort
    2.  RandomArray
    3.  TimSort
    4.  MergeSort

### 答案

1.  b
2.  b
3.  a
4.  d

### 问题

1.  列出 Perplexity AI 相对于 Ask AI 的当前优势。
2.  您如何修改示例 BinarySearch Validation Java 程序的最终版本，以在单次程序运行中尝试处理 10 个不同的数组？
    *(提示：只需添加两行 Java 代码即可实现)。*
3.  解释为什么当找到的键号是数组的第三个元素时，程序输出为“Element found at index 2:”。

### 关键术语

*   **Apple**: Apple Computer company 的简称，由 Steve Jobs 和 Steve Wozniak 于 1976 年 4 月 1 日创立。他们开发了 Apple Mac 台式电脑，随后生产了包括 iPhone 和 iPad 在内的其他公司产品。
*   **iPad**: Apple 制造的小型平板电脑的品牌名称，具有触敏屏幕和内置 Wi-Fi 连接，通常只有一个 USB 端口。
*   **Mirror**: 镜像站点或镜像是主网站副本。镜像站点的想法是为国家网络提供一个快速、地理上本地的服务器。它提供具有不同 URL 链接的 HTTP 和/或 FTP 服务，同时提供相同的内容供下载。
*   **MergeSort**: 归并排序是一种“分治”算法，由 John von Neumann 于 1945 年发明。在最坏的情况下，归并排序使用的比较次数比快速排序少约 39%。
*   **Perplexity**: 它是一个手机应用程序，其默认模式可以免费使用，它比 Ask AI 手机应用程序具有更有用的功能。Perplexity AI 由一组 AI 软件工程师于 2022 年 8 月创立：Denis Yarats、Aravind Srinivas、Johnny Ho 和 Andy Konwinski。Perplexity App 现在可以在 iPhone、Android 和 iPad 上运行，并具有由 OpenAI 的 GPT 3.5 和 Microsoft Bing 提供支持的搜索界面，可以回答用户问题（目前使用 GPT 4）。Perplexity 也有 Copilot 模式。
*   **QuickSort**: 快速排序是一种通用排序算法，由 Tony Hoare 于 1959 年在英国开发，并于 1961 年发表。
*   **RandomArray**: 本章使用此方法将一系列整数随机分配给整数元素数组，之后对该数组进行排序，作为本章开发的二分搜索示例代码的输入。
*   **TimSort**: TimSort 是一种稳定的排序算法，源自归并排序和插入排序。它由 Tim Peters 于 2002 年首次为 Python 编程语言实现。（因此得名！）

# 第六章

## ChatGPT 生成的傅里叶分析 Java 代码

### 引言

对 MP4 音乐文件执行傅里叶分析以分离乐器和人声是一项复杂的任务。它涉及多个步骤，如解码 MP4 文件、执行信号处理和应用源分离技术。ChatGPT 为所需步骤提供了大纲指南，并为每个步骤建议了一些库。

我们最终确实成功使用一个 Java 程序调用名为 Spleeter 的 python 库例程来分割一个 MP3 音乐文件。不幸的是，ChatGPT 提供的 Java 代码不正确，尽管它建议使用 Spleeter 是有帮助的。

此外，MP4 格式主要用于视频文件（尽管在 [`cloudconvert.com/mp4-to-mp3`](https://cloudconvert.com/mp4-to-mp3) 有一个 MP4 到 MP3 转换器）ChatGPT 没有将此标记为问题。

一个更简单的任务，ChatGPT 确实提供了完整的工作代码，是使用 Java 代码对正弦波进行傅里叶分析，并通过 Microsoft Bing 网络聊天提供了一个图形显示程序（这是使用 OpenAI GPT-4.5）。

### 结构

在本章中，我们将讨论以下主题：

*   MP4 傅里叶分析 Java 代码
    *   根据 OpenAI ChatGPT 的 MP4 傅里叶分析 Java 代码
    *   使用 Eclipse Java 程序项目验证 MP4 的傅里叶分析 Java 代码
*   ChatGPT 生成的正弦波傅里叶分析 Java 代码
*   使用 Eclipse Java 验证正弦波傅里叶分析 Java 代码

### MP4 傅里叶分析 Java 代码

是否有用于 MP4 音乐文件傅里叶分析以分离乐器和人声的 Java 代码？

（这是根据 Ask AI 的说法）

对 MP4 音乐文件执行傅里叶分析以分离乐器和人声是一项复杂的任务。它涉及多个步骤，如解码 MP4 文件、执行信号处理和应用源分离技术。虽然我不能给您一个完整的 Java 代码解决方案，但我可以指导您完成这些步骤，并为每个步骤建议一些库。

1.  **解码 MP4 文件**：要读取和解码 MP4 音乐文件，您可以使用像 Xuggler 这样的 Java 库 *(*[`www.xuggle.com/xuggler/`](http://www.xuggle.com/xuggler/) *)。*
2.  **执行傅里叶分析**：获得音频数据后，您可以对其进行傅里叶分析。为此，您可以使用 JTransforms 库提供的快速傅里叶变换 (FFT) 算法 *(*[`github.com/wendykierp/JTransforms`](https://github.com/wendykierp/JTransforms) *)。*
3.  **分离乐器和人声**：这是最具挑战性的部分。分离乐器和人声通常涉及源分离技术，例如非负矩阵分解 (NMF) 或像 U-Net 这样的深度学习方法。可能没有现成的 Java 库用于此步骤，您可能需要根据研究论文自己实现算法，或使用具有可用库的其他编程语言，如 Python。

    以下是代码可能看起来的高级概述：

    ```java
    import com.xuggle.mediatool.IMediaReader;
    import com.xuggle.mediatool.IMediaWriter;
    import com.xuggle.mediatool.ToolFactory;
    import com.xuggle.mediatool.event.IAudioSamplesEvent;
    import com.xuggle.mediatool.event.IVideoPictureEvent;
    import com.xuggle.xuggler.IContainer;
    // … other imports …

    public class MusicFileAnalyzer {
        public static void main(String[] args) {
            // Step 1: Decode MP4 file
            IMediaReader mediaReader = ToolFactory.makeReader("input.mp4");
            mediaReader.addListener(new AudioSampleListener());
            while (mediaReader.readPacket() == null) {
                // continue reading the file
            }
            // Step 2: Perform Fourier analysis using JTransforms
            // Step 3: Separate instruments and vocals using source separation techniques
        }
    }

    class AudioSampleListener extends MediaListenerAdapter {
        @Override
        public void onAudioSamples(IAudioSamplesEvent event) {
            // Process audio samples here
        }
    }
    ```

    *请记住，分离乐器和人声可能具有挑战性，并且可能无法产生完美的结果。如果您愿意使用 Python，则有更高级的库，如 Spleeter ([`github.com/deezer/spleeter`](https://github.com/deezer/spleeter))，可以帮助您获得更好的源分离结果。*

AI 以粗体给出的建议被证明是 ChatGPT 给出的最好（也是最简单）的建议。

### 根据 OpenAI ChatGPT 的 MP4 傅里叶分析 Java 代码

接下来，我们尝试了 Perplexity，因为 Ask AI 给出的骨架 Java 代码通常只是一个注释列表，它的响应如下：

![](img/practical-java-programming-with-chatgpt-Figure6.1.jpg)

图 6.1： iPad 上的 Perplexity App 给出了我们对这个问题的建议

然后我们打开了 Perplexity 提供的第二个相关线程，它给出的响应如 *图 6.2* 所示：

![](img/practical-java-programming-with-chatgpt-Figure6.2.jpg)

图 6.2： *iPad* 上的 *Perplexity App* 仍然没有提供任何代码

所以，我们尝试了第三个线程，如 *图 6.3* 所示：

![](img/practical-java-programming-with-chatgpt-Figure6.3.jpg)

图 6.3： *iPad* 上的 *Perplexity App* 提供了有趣的链接，但仍然没有代码

我们对 Ask AI 和 Perplexity Apps 没有为我们提供完整的 Java 代码感到有些失望，所以我们尝试了 [`chat.openai.com/`](https://chat.openai.com/) 的 OpenAI 网页应用程序，如 *图 6.4* 所示：

![](img/practical-java-programming-with-chatgpt-Figure6.4.jpg)

图 6.4： 在 [`chat.openai.com/response`](https://chat.openai.com/response) 的 OpenAI 网页应用程序

OpenAI 的完整响应如下：

对 MP4 音乐文件执行傅里叶分析以分离乐器和人声是一项复杂的任务，通常涉及不仅仅是基本的 Java 代码。它涉及数字信号处理技术、机器学习，以及潜在的深度学习方法。以下是您可能采取的步骤的高级概述，但请记住，这是一个非常高级的主题，需要对信号处理、音频处理和超出基本 Java 的编程技能有深入的了解。

1.  **加载和解码音频**：您需要从 MP4 文件中提取音频数据。这可以使用像 JavaZoom 的 JLayer 或 Java Sound API 这样的库来完成。
2.  **预处理**：执行任何必要的预处理步骤，例如将音频重采样到常见的采样率，或在必要时将其转换为单声道。
3.  **短时傅里叶变换 (STFT)**：STFT 是一种分析信号随时间频率内容的技术。您将对音频信号应用 STFT，将其转换为时频表示。
4.  **频谱源分离**：这是过程的核心。您可以使用不同的方法，包括：
    1.  **非负矩阵分解 (NMF)**：NMF 可用于将频谱图分解为基础组件（乐器/人声）及其对应的激活。
    2.  **深度学习模型**：使用在源分离任务上训练的深度学习模型，如卷积神经网络 (CNN) 或递归神经网络 (RNN)。
5.  **重建**：分离出不同的源（乐器和人声）后，您需要从处理后的频谱图数据中重建音频信号。这涉及逆 STFT 过程。
6.  **后处理**：清理分离和重建过程中引入的任何伪影或缺陷。

以下是如何使用 Java Sound API 和 JTransforms 库执行 STFT 的非常简化的示例：

```java
import javax.sound.sampled.*;
import org.jtransforms.fft.FloatFFT_2D;

public class AudioAnalysis {
    public static void main(String[] args) {
        try {
            AudioInputStream audioInputStream = AudioSystem.getAudioInputStream(new File("input.mp4"));
            AudioFormat format = audioInputStream.getFormat();

            // Read and process audio data in chunks
            int chunkSize = 2048; // Adjust as needed
            byte[] audioData = new byte[chunkSize];

            FloatFFT_2D fft = new FloatFFT_2D(chunkSize, 1);

            // Process each chunk of audio data
            while (audioInputStream.read(audioData) != -1) {
                float[] audioSamples = convertBytesToFloats(audioData);

                // Apply FFT
                float[] spectrum = new float[2 * chunkSize];
                System.arraycopy(audioSamples, 0, spectrum, 0, chunkSize);
                fft.realForwardFull(spectrum);

                // Process the spectrum data (e.g., separate sources)

                // Inverse FFT to reconstruct audio
                fft.realInverseFull(spectrum, true);

                // Process the reconstructed audio (e.g., post-processing)
            }

            audioInputStream.close();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    private static float[] convertBytesToFloats(byte[] bytes) {
        float[] floats = new float[bytes.length / 2];
        for (int i = 0; i < floats.length; i++) {
            floats[i] = (float) ((bytes[2 * i] & 0xFF) | (bytes[2 * i + 1] << 8));
        }
        return floats;
    }
}
```

请注意，此示例极其简化，并未执行任何实际的源分离或重建。现实世界的源分离需要复杂的算法，并且通常需要深度学习模型。

要获得更实用和稳健的解决方案，您可能需要探索专门用于音频源分离的现有库和工具，例如 Deezer 的 Spleeter，它是一个用于分离音乐录音中人声和伴奏的预训练模型。这可以通过 Python 使用，您可以使用适当的接口方法（例如从 Java 调用 Python 脚本）将其与您的 Java 应用程序集成。

所以，Java 代码再次只实现了工作程序的“骨架”。我们乐观地问：

ChatGPT 能否输入 MP4 音乐文件并分离乐器和人声？

其回应是：

“不，ChatGPT 无法直接处理或分析音频或视频文件，包括 MP4 音乐文件。它是一个基于文本的语言模型，没有能力直接处理音频或视频数据。从音频文件中分离乐器和人声需要复杂的信号处理和机器学习技术，这超出了像 ChatGPT 这样的基于文本模型的能力。

要执行音频源分离任务，例如从 MP4 音乐文件中分离乐器和人声，您需要使用专门为音频处理和源分离设计的工具、库和软件。这些工具通常涉及数字信号处理方法和机器学习算法的组合。像前面提到的 Spleeter 这样的库就是可以执行这种音频源分离的工具示例。

请记住，这些任务相当高级，可能需要一些音频处理和编程方面的专业知识才能获得有意义的结果。”

我们已突出显示上述文本，因为它的确表明 ChatGPT 对其之前给出的响应有一些记忆。

所以，我们尝试了一种不同的方法，这似乎更有希望。我们问：

您有调用 Spleeter python 库对 MP4 音频文件进行源分离的示例 Java 代码吗？

提出这个问题后，我们确实得到了一些 Java 代码，如 *图 6.5* 所示：

![](img/practical-java-programming-with-chatgpt-Figure6.5.jpg)

图 6.5： *OpenAI* 网页应用程序终于给了我们一些可以使用的 Java 代码

这给出了一个完整的方法示例，可以实现我们最初分离人声与乐器的目标，尽管不是直接使用傅里叶分析：

当然，您可以使用 Java 通过 `ProcessBuilder` 类调用 Python 代码来执行 Python 脚本。以下是如何从 Java 程序调用 Spleeter Python 库对 MP4 音频文件执行音频源分离的示例：

1.  **安装 Spleeter**：
    在继续之前，请确保您已安装 Spleeter。您可以使用终端中的以下命令安装它：

    ```
    pip install spleeter
    ```

2.  **创建 Java 类**：
    创建一个调用 Python 脚本的 Java 类。为简单起见，我们假设您有一个名为 `spleeter_separate.py` 的 Python 脚本，它使用 Spleeter 执行源分离。此脚本将输入音频文件路径和输出目录作为命令行参数。

    以下是如何构建 Java 类的示例：

    ```java
    import java.io.BufferedReader;
    import java.io.IOException;
    import java.io.InputStreamReader;

    public class SpleeterCaller {
        public static void main(String[] args) {
            try {
                String pythonScriptPath = "path/to/spleeter_separate.py"; // Replace with actual path
                String inputFile = "path/to/input.mp4"; // Replace with actual input file path
                String outputDirectory = "path/to/output/"; // Replace with desired output directory

                // 构造执行 Python 脚本的命令
                String[] command = {"python", pythonScriptPath, inputFile, outputDirectory};

                ProcessBuilder processBuilder = new ProcessBuilder(command);
                processBuilder.redirectErrorStream(true);

                Process process = processBuilder.start();

                // Read the output of the Python script
                BufferedReader reader = new BufferedReader(new InputStreamReader(process.getInputStream()));
                String line;
                while ((line = reader.readLine()) != null) {
                    System.out.println(line);
                }

                // 等待进程完成
                int exitCode = process.waitFor();
                System.out.println("Python script exited with code: " + exitCode);

            } catch (IOException | InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
    ```

*   **Python 脚本 (`spleeter_separate.py`)**：

    创建一个名为 `spleeter_separate.py` 的 Python 脚本，使用 Spleeter 库执行音频源分离。以下是该脚本的简化示例：

    ```python
    import sys
    from spleeter.separator import Separator

    def main():
        if len(sys.argv) != 4:
            print("Usage: python spleeter_separate.py input_audio output_directory")
            return

        input_audio = sys.argv[1]
        output_directory = sys.argv[2]

        separator = Separator('spleeter:2stems') # Use desired separation model
        separator.separate_to_file(input_audio, output_directory)

    if __name__ == "__main__":
        main()
    ```

请记住，根据您想要分离的源数量，将 `'spleeter:2stems'` 替换为适当的分离模型。您可以在 [官方 Spleeter 文档] ([`github.com/deezer/spleeter`](https://github.com/deezer/spleeter) ) 中找到有关 Spleeter 及其可用模型的更多信息。

请注意，此示例演示了从 Java 调用 Python 脚本以使用 Spleeter 执行源分离的基本过程。您可能需要根据您的具体用例调整代码，并更稳健地处理错误情况。此外，请确保您的 Java 和 Python 环境都已正确配置。

### 使用 Eclipse Java 程序项目验证 MP4 的傅里叶分析 Java 代码

因此，我们有几个独立的 Java 程序需要验证，包括对 python 库的 Java 调用。

首先，按照 ChatGPT 的建议，我们安装了 Spleeter python 库，它引用为：

1.  **安装 Spleeter**：

    我们使用了如下命令：

    ```
    pip install Spleeter
    ```

    我们后来注意到，大写的“S”似乎没有引起问题（我们应该使用小写“s”的 `spleeter`）。

    第一次尝试给出了：

    ```
    bash: pip: command not found…
    ```

    因此，我们意识到必须首先在我们的 RHEL 8.8 Linux 服务器上使用 Python pip 安装程序，这实际上被引用为 `pip2` 或 `pip3`，因为主要版本可以在 RHEL Linux 上共存。因此，可以使用其中任何一个，如下所示：

    ```
    [root@ECMUKDEMO22 eclipse]# pip3 --version
    pip 9.0.3 from /usr/lib/python3.6/site-packages (python 3.6)
    [root@ECMUKDEMO22 eclipse]# pip2 --version
    pip 9.0.3 from /usr/lib/python2.7/site-packages (python 2.7)
    [root@ECMUKDEMO22 eclipse]#
    ```

    然后我们使用了：

    ```
    pip3 install Spleeter
    ```

    这给出了一个错误，指示缺少一个名为 `tensorflow 2.5.0` 的依赖项，如 *图 6.6* 所示：

![](img/practical-java-programming-with-chatgpt-Figure6.6.jpg)

图 6.6： 第一次尝试使用 pip3 安装时出现关于 *tensorflow 2.5.0* 的错误

因此，我们首先安装它，使用：

```
pip3 install tensorflow
```

但是，这最终也给出了错误：

```
您在 RHEL/Fedora 上，尚未运行 `yum install python3-devel` 或
`dnf install python3-devel`（确保您也安装了 redhat-rpm-config）
```

因此，我们再次重复，使用：

```
yum install redhat-rpm-config
```

![](img/practical-java-programming-with-chatgpt-Figure6.7.jpg)

图 6.7： 安装了 *redhat-rpm-config*

然后我们需要按照建议安装 `python3-devel` 包：

```
yum install python3-devel
```

`python3-devel` 库的安装成功，如 *图 6.8* 所示：

![](img/practical-java-programming-with-chatgpt-Figure6.8.jpg)

图 6.8： 安装了 `python3-devel` 库

现在我们尝试安装缺失的 `tensorflow` 包库，如 *图 6.9* 所示。

```
pip3 install tensorflow
```

![](img/practical-java-programming-with-chatgpt-Figure6.9.jpg)

图 6.9： 使用 `pip3 install tensorflow` 命令并安装了库

这也安装了 `tensorflow-2.5.0`，如 *图 6.10* 所示：

![](img/practical-java-programming-with-chatgpt-Figure6.10.jpg)

图 6.10： 安装了 `tensorflow-2.5.0` 库

我们还需要运行 `pip3` 升级：

（这里有一个链接有帮助；[`qiita.com/palao/items/699f4148249481c64ad7`](https://qiita.com/palao/items/699f4148249481c64ad7) 尽管描述语言是日语！命令仍然可以遵循，因为它们是标准的 Linux 命令。）

```
cd /usr/local/lib64/python3.6/site-packages
pip3 install --upgrade pip
```

然后我们尝试运行 Spleeter 的安装，注意这里我们使用小写的 `spleeter` 名称。

```
pip3 install spleeter
```

然后，我们使用命令行过程获取一个测试 MP3 文件，如日语链接中所述，以尝试该包。

```
wget https://github.com/deezer/spleeter/raw/master/audio_example.mp3
```

接下来，我们还安装了以下库，如日语博客中所建议的：

```
pip3 install -U urllib3
```

这些安装如 *图 6.11* 所示，命令已高亮：

![](img/practical-java-programming-with-chatgpt-Figure6.11.jpg)

图 6.11： 下载了 `audio_example.mp3` 文件作为测试输入并安装了 `urllib3`

然后，我们尝试从 Linux 命令窗口运行 `spleeter` 命令：

```
spleeter separate -p spleeter:2stems -o output audio_example.mp3
```

首先，我们得到了错误：

```
[root@ECMUKDEMO22 site-packages]# spleeter separate -p spleeter:2stems -o output audio_example.mp3
ERROR:spleeter:ffmpeg binary not found
```

在 Google 中搜索该错误，我们从链接中获得了一个推荐：[`computingforgeeks.com/how-to-install-ffmpeg-on-centos-rhel-8/`](https://computingforgeeks.com/how-to-install-ffmpeg-on-centos-rhel-8/)

我们需要运行以下命令：

```
dnf -y install https://download.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm
```

因此，向上滚动日语博客，我也找到了这个的安装方法：

```
dnf install http://rpmfind.net/linux/epel/7/x86_64/Packages/s/SDL2-2.0.14-2.el7.x86_64.rpm
```

![](img/practical-java-programming-with-chatgpt-Figure6.12.jpg)

图 6.12： 我们需要安装 *EPEL* 包以支持 *Spleeter python* 程序

我们运行以下命令来安装推荐的 CRB 存储库，如 *图 6.12* 所推荐。

```
subscription-manager repos --enable codeready-builder-for-rhel-8-x86_64-rpms
```

该存储库按预期启用，如 *图 6.13* 所示：

![](img/practical-java-programming-with-chatgpt-Figure6.13.jpg)

图 6.13： 我们安装了推荐的 CRB 存储库

现在我们需要更新订阅 rpm 包文件，使用以下命令：

```
dnf install -y https://download1.rpmfusion.org/nonfree/el/rpmfusion-nonfree-release-8.noarch.rpm
```

在安装过程中，我们被提示导入两个 GPG 安全密钥，如 *图 6.14* 所示

（GPG 安全密钥用于公钥/私钥加密，以确保数据以加密格式安全传输）。

![](img/practical-java-programming-with-chatgpt-Figure6.14.jpg)

图 6.14： 我们确认使用两个 *GPG* 安全密钥，使用高亮行

运行此 rpm 包安装的输出如 *图 6.15* 所示：

![](img/practical-java-programming-with-chatgpt-Figure6.15.jpg)

图 6.15： 我们更新了订阅 rpm 包文件，如上高亮

然后我们运行推荐的 `ffmpeg` 和 `ffmpeg-devel` 包安装，如 *图 6.16* 所示：

```
yum install ffmpeg ffmpeg-devel
```

![](img/practical-java-programming-with-chatgpt-Figure6.16.jpg)

图 6.16： 我们使用 `yum install ffmpeg ffmpeg-devel` 安装了 29 个包库

我们需要的已安装 `ffmpeg` 包显示成功安装，如 *图 6.17* 所示：

![](img/practical-java-programming-with-chatgpt-Figure6.17.jpg)

图 6.17： 我们需要的已安装 *ffmpeg* 包显示成功安装

现在安装正常，因此我们重试命令，如 *图 6.18* 所示：

```
spleeter separate -p spleeter:2stems -o output audio_example.mp3
```

![](img/practical-java-programming-with-chatgpt-Figure6.18.jpg)

图 6.18： `spleeter separate -p spleeter:2stems -o output audio_example.mp3` 命令

现在运行没有任何错误，如 *图 6.18* 所示。

请注意，该程序使用了一个训练模型，它会下载该模型，如 ChatGPT 所示。

因此，最终我们取得了有效的结果，但我们必须付出大量额外的努力才能实现这一结果，而且我们不需要 Java 程序来完成它。

两个分割文件输出为 `accompaniment.wav` 和 `vocals.wav`，通过聆听原始的 `audio_example.mp3` 文件和输出的分割文件，可以听到原始声音的惊人分离（播放的 `.wav` 文件列在 *图 6.19* 中）。

![](img/practical-java-programming-with-chatgpt-Figure6.19.jpg)

图 6.19： 两个分割文件输出为 `accompaniment.wav` 和 `vocals.wav.`

然而，我们确实想要验证我们要求 ChatGPT 提供的 Java 程序，因此我们使用 Eclipse IDE 在 `com.asb` Java 包下创建了一个新类 `SpleeterCaller`，如 *图 6.20* 所示：

![](img/practical-java-programming-with-chatgpt-Figure6.20.jpg)

图 6.20： 在 `com.asb` 包下创建了 `SpleeterCaller` Java 类

首先，按照建议，我们创建了 `spleeter_separate.py` python 脚本文件，如 *图 6.21* 所示：

![](img/practical-java-programming-with-chatgpt-Figure6.21.jpg)

图 6.21： `spleeter_separate.py` python 脚本文件

在粘贴了 ChatGPT 建议的代码后，我们保存了类文件 `SpleeterCaller.java`，并运行了应用程序主 Java 类，如 *图 6.22* 所示：

![](img/practical-java-programming-with-chatgpt-Figure6.22.jpg)

图 6.22： 运行了 `SpleeterCaller.java` 主 Java 类应用程序

起初，我们遇到了与 python 相关的错误，我们尝试通过使用 `yum install python39` 命令升级到最新的 python 版本 3.9 来修复，如 *图 6.23* 所示：

![](img/practical-java-programming-with-chatgpt-Figure6.23.jpg)

图 6.23： 我们尝试使用 `yum install python39` 命令升级到最新的 Python 版本 3.9

我们最终发现 ChatGPT 给出的代码存在许多问题。最重要的问题是 ChatGPT 给出的命令行代码定义为 Java String 数组，这不起作用（至少对于用于启动 `spleeter` 程序 python 脚本的 `ProcessBuilder` 类而言）。第二个问题是对 python 脚本的调用，我们意识到这根本不需要，因为 `spleeter` 调用可以直接在命令行上进行。

因此，我们更新了代码，我们的第一次尝试按预期运行，如下所示，如 *图 6.24* 所示：

![](img/practical-java-programming-with-chatgpt-Figure6.24.jpg)

图 6.24： 第一次成功从 *Java* 代码程序运行 `spleeter` 程序

文件按预期分割，但是，在一个带有空格的奇怪目录路径中，如 *图 6.25* 所示。

![](img/practical-java-programming-with-chatgpt-Figure6.25.jpg)

图 6.25： 创建了两个 wav 输出文件，但位于意外的子文件夹路径中

代码已更新，如 *图 6.26* 中高亮所示，并重新运行程序：

![](img/practical-java-programming-with-chatgpt-Figure6.26.jpg)

图 6.26： 程序重新运行，现在在预期路径中创建分割文件

现在可以在预期路径中看到输出文件，如 *图 6.27* 所示：

![](img/practical-java-programming-with-chatgpt-Figure6.27.jpg)

图 6.27： 输出文件现在按预期出现在预期路径中

我们更新的最终工作代码现在如 *图 6.26* 所示，列出如下：

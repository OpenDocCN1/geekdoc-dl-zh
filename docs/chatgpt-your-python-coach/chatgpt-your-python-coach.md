

# ChatGPT：你的Python教练

通过100个提示掌握核心要点

Sergio Rojas-Galeano，博士

哥伦比亚，波哥大

## 关于作者

Sergio Rojas-Galeano是一位充满热情的计算机科学家，专注于人工智能、机器学习、进化计算、自然语言处理、软件工程和科学编辑的交叉领域。凭借在哥伦比亚和英国的学术与行业双重职业经验，他致力于维护伦理标准并推动计算机科学领域的发展。目前，他担任哥伦比亚弗朗西斯科·何塞·德·卡尔达斯地区大学的全职教授，教授编程和计算智能课程已超过二十年。他于2009年获得英国伦敦大学学院计算机科学博士学位，并于2022年和2023年分别在伦敦大学学院和西班牙马拉加大学担任访问学者。他是70多篇科学论文的作者或合著者，并曾出版《数据科学家的学习与优化模型》（LeanPub，2019）一书。

邮箱：sargaleano@gmail.com

## 许可证

本文档的许可如下：

![](img/20aac4b9b8b5943f6a88152c0acb20cc_3_0.png)

使用本文档须遵守许可协议；任何其他用途均被严格禁止。本文档内容按“原样”提供，不附带任何明示或暗示的保证。作者对因使用本文档而产生的任何后果不承担任何责任或义务，包括但不限于错误、遗漏或不准确之处。读者需自行承担应用本书所述概念和技术的全部责任。

© 2023 Sergio Rojas-Galeano

## 版权页

本文档使用$\LaTeX$和`kaobook`类进行排版。作者借助OpenAI的`ChatGPT`内容生成系统，基于自身理念、目的和风格创作了内容。封面设计由作者使用`Canva`图形设计平台提供的模板和素材制作。所有产品名称、标识、品牌、商标和注册商标均为其各自所有者的财产。本书中提及的所有公司、产品和服务名称，以及名人、书籍、角色、乐队、团队或电影名称，仅用于识别和教育目的。使用这些名称、商标和品牌并不意味着认可。

*第一版*
*2023年6月*
*哥伦比亚，波哥大*

> > 代码就像幽默。当你*不得不*解释它时，它就很糟糕。
> 
> – Cory House

## 前言

欢迎阅读《ChatGPT：你的Python教练。通过100个提示掌握核心要点》！如果你正在阅读这本书，这意味着你即将踏上一段激动人心的编程之旅。但你可能会问，为什么选择Python？嗯，Python是目前使用最广泛、用途最广的编程语言之一，其应用范围从网页开发和数据分析到机器学习和人工智能（AI）无所不包。

事实上，近年来人们对AI及其应用的兴趣日益增长，包括ChatGPT等语言模型的发展。尽管人们对其伦理影响、数据偏见和生成虚假内容的可能性存在合理的担忧，但值得注意的是，在编程领域，这些担忧可以在一定程度上得到缓解，因为ChatGPT生成的内容主要是代码，只需运行即可轻松评估其有效性和适当性。这提供了一个优势，可以最大限度地减少与幻觉或不准确信息相关的风险，因为输出可以通过实际执行进行验证。因此，像ChatGPT这样的语言模型已成为编程任务的宝贵工具，为开发人员在编码工作中提供增强的协助。

本指南经过精心编写，旨在帮助你轻松掌握Python编程的基本概念，让ChatGPT成为你值得信赖的导师。ChatGPT是一个强大的语言模型，旨在帮助你解决学习Python过程中可能遇到的任何问题或疑问。它将为你提供示例、解释和反馈，使你的学习体验具有互动性和吸引力。

在本指南中，你将学习Python编程的基础知识，包括变量、数据类型、运算符、流程控制结构（如条件语句和循环）、容器（如列表和字典）以及模块化和重用概念。你还将通过有趣且富有挑战性的练习来检验你新学到的技能。

但这本指南不仅仅是练习和示例的集合。它邀请你探索编程的力量及其对我们生活的潜在影响，并了解AI和像ChatGPT这样的语言模型如何有望提升程序员的能力和生产力，为充满希望的未来创建强大的应用程序。随着你深入Python的世界，你将见证编程如何用于解决现实世界的问题、自动化繁琐任务以及创新产品和服务。

本书的大部分内容，包括这篇前言，最初是在ChatGPT的协助下生成的。然而，重要的是要注意，草稿材料只是基础，我随后对其进行了广泛的修订、调整和丰富。这一过程由我的教育专业知识驱动，旨在为读者创建具有教学意义和信息丰富的内容。虽然ChatGPT在生成初始材料方面发挥了作用，但最终内容经过精心策划和量身定制，以确保其教育价值和正确性。

为了在这种创新的AI辅助写作方法中促进透明度，我特意选择包含一个全面的列表，列出了我构思并用于向ChatGPT输入的100个提示，确保全面覆盖本指南的预期主题范围。此列表将在书末附上，以便于参考。此外，这个*提示列表*可以使读者能够根据自己的个人偏好和需求，复制一个类似但个性化的版本。

此外，我将使用尾注在文本中引用每个提示在列表中的相应位置。例如，用于生成本前言初稿的第一个提示如下所述<sup>1</sup>。

最后，我创建了一个配套仓库，其中包含一系列Jupyter Notebooks，其中包含本书中的Python代码示例，按章节精心组织，便于浏览和探索：

https://github.com/Sargaleano/chatgpt-python-coach

此外，从第4章开始，我添加了一个令人兴奋的功能。对于更引人入胜的代码示例，我包含了指向PythonTutor.com网站的链接。这些链接允许你可视化代码的逐步执行，动态观察程序的内存状态。请在代码清单和输出框的底部查找这些链接。这是增强你理解并让代码生动起来的绝佳方式！

因此，如果你渴望学习编程并开始使用Python和ChatGPT创建程序，我希望你觉得这本指南有用且读起来愉快。

Sergio Rojas-Galeano
哥伦比亚，波哥大，2023年6月23日

## 目录

前言

目录

引言

- 这本书适合你吗？
- 关于Python
- 编程周期
- 工具
- 使用Colab
- 使用PythonTutor
- ChatGPT作为编程教练
- 使用ChatGPT
- ChatGPT提示模板

1 了解你的基础

- 1.1 Hello, World!
- 1.2 字符串和字符串格式化
- 1.3 动手实践！

2 数据构建块

- 2.1 数据类型
- 2.2 基本输入/输出
- 2.3 编程伙伴
- 2.4 动手实践！

3 操作室

- 3.1 算术运算符
- 3.2 比较运算符
- 3.3 逻辑运算符
- 3.4 位运算符
- 3.5 赋值运算符
- 3.6 身份运算符
- 3.7 成员运算符
- 3.8 指数运算符
- 3.9 高级数学运算符
- 3.10 动手实践！

4 控制塔

- 4.1 If/Else语句

## 4.2 Match-case 语句

Match-case 语句是一种控制流结构，允许你根据变量的值执行不同的代码块。这类似于其他编程语言中的 switch-case 语句，但具有更高的灵活性和更强的功能。

match-case 语句的基本语法如下：

```python
match variable:
    case value1:
        # code to execute if variable == value1
    case value2:
        # code to execute if variable == value2
    case _:
        # code to execute if no other case matches
```

`match` 关键字后面跟着你要检查的变量。每个 `case` 语句指定一个与变量进行比较的值。如果变量与该值匹配，则执行该 case 下的代码块。下划线 `_` 是一个通配符，可以匹配任何值，类似于默认情况。

下面是一个简单的例子：

```python
day = "Monday"

match day:
    case "Monday":
        print("Start of the work week.")
    case "Friday":
        print("Almost the weekend!")
    case "Saturday" | "Sunday":
        print("It's the weekend!")
    case _:
        print("It's a regular weekday.")
```

在这个例子中，变量 `day` 会与每个 case 进行比较。由于 `day` 是 "Monday"，第一个 case 匹配并打印 "Start of the work week."。

Match-case 语句也可以用于更复杂的模式，例如序列、映射和类实例。这使得它们成为处理 Python 程序中复杂数据结构和控制流逻辑的强大工具。

## 图表列表

- 1 程序开发周期

## 引言

## 这本书适合你吗？

| 章节内容 |
|---|
| 这本书适合你吗？.......3 |
| 关于Python.................3 |
| 编程周期...........4 |
| 工具....................5 |
| 使用Colab..................6 |
| 使用PythonTutor............8 |
| ChatGPT作为教练........10 |
| 使用ChatGPT..............11 |
| 提示词模板...........13 |

本书旨在帮助像你这样的新手轻松学习编程基础，特别是Python语言——这是目前最通用、使用最广泛的编程语言之一。

但这本书不仅仅是一本典型的编程指南。它就像你身边有一位专属教练，通过示例、解释和反馈引导你完成学习之旅。而这位教练恰好是一个AI语言模型——ChatGPT。有了ChatGPT作为你的向导，你将能使用一个强大的工具来帮助你理解核心的编程概念。你将获得实时反馈，帮助你学得更快、更有效，最终帮助你成为一名熟练的程序员。²

本书作为Python基础概念的入门指南，涵盖了算法、流程控制结构、容器和模块化。掌握这些基础知识将为你未来学习更高级的主题打下坚实的基础。所以，拥抱这些基本概念，准备好迎接即将到来的激动人心的挑战吧。同时，本章介绍了全书将使用的工具。如果你已经熟悉这些工具并想直接开始编码，请随意跳过本章，直接进入第1章。

## 关于Python

Python是一门像馅饼一样简单——或者更准确地说，像写下你最爱甜点的食谱一样简单的编程语言！它由荷兰程序员吉多·范罗苏姆在20世纪80年代末创造，并以蒙提·派森喜剧团体命名。³

| 蒙提·派森 |
|---|
| 蒙提·派森是一个英国喜剧团体，以其独特和荒诞的幽默而闻名。他们的电视节目《蒙提·派森的飞行马戏团》从1969年播出到1974年，并拥有一批狂热的追随者。他们还创作了几部受欢迎的电影，包括《蒙提·派森与圣杯》和《布莱恩的一生》。他们对喜剧和流行文化的影响深远，并持续受到全球粉丝的推崇。⁴ |

如今，从NASA到Instagram，所有人都在使用Python来构建从太空探测器到照片滤镜的各种东西。它以简单、易读和多功能而闻名。事实上，它是世界上最受欢迎的编程语言之一，而且理由充分。它是一门易于学习但功能强大的语言，使其既适合初学者，也适合专家。

Python的未来前景广阔，预计在未来几年将变得更加流行，因为它在机器学习、人工智能和数据科学等领域的应用日益增多。

网上有大量的Python资源。Python官方网站（https://www.python.org/）拥有丰富的信息，包括教程、文档和下载。其他有用的网站包括Real Python（https://realpython.com/）、Python for Beginners（https://www.pythonforbeginners.com/）和Codecademy（https://www.codecademy.com/learn/learn-python）。

## 编程周期

编程是一个需要仔细规划、专注和注重细节的创造性过程。无论你是在编写一个简单的脚本还是一个复杂的应用程序，都应该遵循一个标准的程序开发周期，以确保你的代码按预期工作。这个周期的四个关键步骤如图1所示。⁶

让我们详细看看每一步：⁷

- **编写（编码）：** 第一步是编写代码。这是你将想法转化为计算机能够理解的实际指令的地方。你将使用像Python这样的编程语言来编写代码，并且需要密切关注代码的语法和结构。
- **运行：** 一旦你写好了代码，就该运行它了。这是你看到代码实际运行并测试其是否按预期工作的地方。你可能会使用像IDLE这样的程序来运行代码，或者使用命令行界面来执行代码。

![](img/20aac4b9b8b5943f6a88152c0acb20cc_13_0.png)

图1：典型的程序开发周期

- **测试**：测试是程序开发过程中必不可少的一部分。这是你检查代码是否正确工作并识别任何错误或缺陷的地方。你需要运行不同的测试用例和场景，以确保你的代码健壮且能在各种情况下工作。
- **修正（调试）**：最后，如果你在测试中发现任何错误或缺陷，就需要修正它们。这被称为调试。你需要回到代码中，找出错误的原因。这可能涉及逐行检查代码或使用调试工具来跟踪代码的执行流程。一旦你确定了问题，就可以对代码进行必要的更改来修复它。

请记住，编程是一个持续学习和改进的旅程。培养良好的编程技能需要时间和努力。拥抱你遇到的挑战，并在需要时不要害怕寻求帮助。通过遵循这些原则并致力于你的技艺，你将顺利地创建出不仅满足用户需求，而且可能对世界产生积极影响的软件。

## 工具

Python是一种解释型计算机语言，这意味着代码是逐行直接执行的，不需要编译步骤。这与C++、Java或Go等编译型语言不同，后者需要将源代码编译成计算机可以执行的机器码。⁸

像Python这样的解释型语言的一个优势是它允许更快速的开发和原型制作。由于代码可以立即执行，开发者可以快速测试和调试他们的程序。尽管如此，解释型语言的执行速度可能比编译型语言慢，因为代码每次运行时都需要重新解释。这对于需要高性能或处理大型数据集的程序来说可能是一个问题。

有许多Python集成开发环境（IDE）可用于执行图1所示的开发周期。这些是软件应用程序，如PyCharm、Spyder和Visual Studio Code，它们提供高级功能来帮助经验丰富的开发者加快开发过程并提高生产力。

然而，在本书中，我们希望专注于编程背后的概念和算法，而不受软件安装的不便。

因此，我们将转向在线的、开箱即用的工具作为我们编写、运行和测试Python代码的主要平台。这些工具详述如下：

- **Jupyter Notebooks**：一个基于网络的交互式计算环境，允许你创建和共享包含实时代码、方程式、可视化和叙述性文本的文档。网站：https://jupyter.org/。无需账户即可使用。
- **Google Colaboratory (Colab)**：由Google提供的免费、基于云的Jupyter Notebook环境。它允许你在浏览器中运行Python代码，无需任何配置。要运行Colaboratory，你只需登录你的Google账户，访问网站（https://colab.research.google.com/）并点击“新建笔记本”来创建一个新笔记本。从那里，你可以开始编写Python代码并实时运行它。你的工作将保存到你的Google云端硬盘账户。
- **PythonTutor**：一个基于网络的Python代码可视化工具，帮助学生理解Python解释器如何执行代码。要使用PythonTutor，你需要访问网站（http://pythontutor.com/）；在那里，你可以粘贴你的Python代码或直接在网站上编写代码，然后点击“可视化执行”。无需账户即可使用。
- **ChatGPT**：一个可以协助学习、编码、解释、调试、记录和提供关于Python程序反馈的语言模型。网站：https://chat.openai.com。需要OpenAI账户。

## 使用Colab

让我们看看如何在Google Colab中创建一个新的Jupyter笔记本，在那里我们可以进行基本的Python编程。首先，登录你的个人Google账户（如果需要，可以参考此链接创建一个：https://support.google.com/accounts/answer/27441?hl=en）。然后，按照以下步骤操作：⁹

1. 在你的网络浏览器中访问 https://colab.research.google.com/ 以打开Colab。将出现如图2所示的屏幕。
2. 在菜单栏中选择 *文件* → *新建笔记本*。这将创建一个新的、未命名的笔记本。你可以通过点击页面顶部的“Untitled0.ipynb”文本并输入新名称来为其命名，如图3所示。

## 使用 PythonTutor

PythonTutor 是一个在线工具，允许你逐步可视化 Python 代码的执行过程。它可以通过展示代码如何逐行执行以及变量值如何随时间变化，帮助你理解 Python 代码的工作原理。¹¹

要使用 PythonTutor，你需要遵循以下步骤：

1.  访问 PythonTutor 网站 [www.pythontutor.com](http://www.pythontutor.com)。图 5 所示的屏幕将会出现。
2.  通过点击相应的按钮选择 Python 语言。选择 Python 3.6 版本。
3.  在提供的文本框中输入你的 Python 代码。

![](img/20aac4b9b8b5943f6a88152c0acb20cc_18_0.png)

图 5：PythonTutor 网页，你可以在其中可视化和逐步执行 Python 代码。

4.  通过点击提供的复选框和下拉菜单选择可视化选项。你可以选择查看代码输出、变量值和调用栈等选项。
5.  点击“Visualize Execution”按钮开始可视化。
6.  可视化开始后，你将在屏幕左侧看到一个时间线，显示代码执行的每个步骤。你可以通过点击“Next”或“Prev”按钮逐行执行代码，或使用滑块浏览执行过程。程序可视化的示例如图 6 所示。

![](img/20aac4b9b8b5943f6a88152c0acb20cc_18_1.png)

图 6：PythonTutor 可视化屏幕。

7.  当你逐步执行代码时，屏幕右侧将显示程序的当前状态，包括变量的值和代码生成的任何输出。
8.  你还可以通过点击代码或变量与可视化进行交互，以查看更详细的信息。

## ChatGPT 作为编程教练

ChatGPT 是 OpenAI 创建的一种语言模型，旨在使用自然语言与人类进行交流。它是一种人工智能，能够以对话方式理解和响应文本输入。它经过大量数据训练，能够理解和生成自然语言，包括结构化的高级计算机语言，这使其成为帮助学生以对话娱乐方式学习编程的绝佳工具。¹²

作为一名学习编程的学生，ChatGPT 可以充当一个有用的教练。你可以向它询问有关编程概念的问题，请求代码示例，甚至获取对你自己代码的反馈。它可以提供编程主题的解释和澄清，并作为练习编码技能的工具。

具体来说，以下是 ChatGPT 可以帮助你学习编程的一些方式：

-   它可以提供编程概念和语法的解释和示例，帮助你更好地理解它们。
-   它可以回答编码问题，例如为什么需要特定的语法规则或如何执行特定任务。
-   它可以通过建议可能的解决方案并解释为什么会出现某些错误来帮助你调试代码。
-   它可以通过对你代码性能的反馈，帮助你学习如何编写高效和优化的代码。
-   它可以建议资源和学习材料，帮助你进一步理解编程。
-   它可以帮助你编写代码文档，使其更容易被其他程序员理解或让你在未来场合记住。
-   它可以在不同的编程语言之间翻译代码，以创建程序的新版本。
-   它可以提供关于编程和计算机科学发展的意义、历史或轶事的上下文参考。

虽然 ChatGPT 可以是学习编程的宝贵工具，但不应将其作为信息或反馈的唯一来源。负责任地使用它，与其他来源交叉核对响应，并意识到用于训练此 AI 语言模型的数据中可能存在的不准确或偏差，这一点很重要。

> **披露**
> 本书是在 ChatGPT 的协助下撰写的。在整本书中，自动生成的内容片段作为草稿，然后我进行了审查、验证、调整、重新混合和增强，直到它们达到最终形式。为了透明起见，我还包含了我用来向模型提供提示以生成草稿的提示，这些提示用上标数字直接标注在它们所使用的最终文本片段之后。这些数字表示它们在书末提供的*提示列表*中的位置。

关于使用 ChatGPT 相关的伦理问题，必须注意它们无法替代你作为一名有才华的程序员需要掌握的关键技能，特别是解决问题和批判性思维。虽然 ChatGPT 可以是你学习旅程的优秀伙伴，甚至在你开始编程项目时成为编码伙伴，但它无法替代（至少在撰写本书时）你可以从人类的创造力、互动和指导中获得的好处。

此外，你很快就会意识到，为了充分利用这次教练体验中的 ChatGPT，精炼你提出结构良好问题的技能的重要性。这现在被称为*提示工程*，它涉及以减少不准确或错误结果的方式，清晰地向模型陈述你需要帮助的内容。

总的来说，ChatGPT 是提升你编程技能的绝佳资源，但要负责任地使用它。带着敏锐的心态，你可以利用其潜力成为一名熟练的程序员，并在这个领域开启有前途的职业生涯。

## 使用 ChatGPT

以下是使用 ChatGPT 的简要概述：

1.  打开你的网络浏览器并导航到 chat.openai.com。页面加载后，你应该会看到图 7 所示的屏幕：

![](img/20aac4b9b8b5943f6a88152c0acb20cc_20_0.png)

图 7：ChatGPT 欢迎页面。

2.  使用图 8 所示的屏幕登录你的 OpenAI 帐户。如果你没有帐户，请选择“Sign up”选项并按照说明操作。

## 引言

![](img/20aac4b9b8b5943f6a88152c0acb20cc_21_0.png)

图 8：ChatGPT 登录页面。

3.  登录后，你将进入 ChatGPT 主页，如图 9 所示。在“发送消息”文本框中，输入你想发送给 ChatGPT 的问题（即 *提示词*），然后按“Enter”键或点击箭头按钮。

![](img/20aac4b9b8b5943f6a88152c0acb20cc_21_1.png)

图 9：ChatGPT 主页。

4.  等待 ChatGPT 生成回复。回复将显示在你消息下方的聊天窗口中。请注意，回复可能包含解释性文本以及编程代码。你可以点击“复制代码”按钮（如图 10 截图所示），复制代码并粘贴到 Colab 或 PythonTutor 等平台来执行程序。

5.  如果回复没有完全回答你的问题，或者你需要更多信息，请输入另一个提示词，发送给 ChatGPT 并继续对话。过去的对话历史会保存在屏幕左侧，因此你可以随时返回并继续任何一次对话。

![](img/20aac4b9b8b5943f6a88152c0acb20cc_22_0.png)

图 10：ChatGPT 聊天页面。

在本书中，我将如前所述使用 ChatGPT。为了使内容更具可读性，我将使用不同颜色的文本框来格式化提示词、解释性文本、代码和回复输出。为了便于说明，我已以上述格式化风格重新制作了上述截图：

> > 你真的会编程吗？还是只是学会了写代码……你对此有什么看法？用一个小例子展示一下你的技能吧。

作为 AI 语言模型，我是由 OpenAI 一支由熟练工程师和数据科学家组成的团队编程的。我并非以传统方式被“教会”编程，而是通过在大量文本（包括源代码）上进行训练，并学会了基于这些输入生成代码。以下是一个示例及其输出：

```python
def fizzbuzz(n):
    for i in range(1, n+1):
        if i % 3 == 0 and i % 5 == 0:
            print("FizzBuzz")
...
```

```
1
2
Fizz
4
Buzz
...
```

## ChatGPT 教练提示词模板

如前所述，在向 ChatGPT 寻求编程帮助时，设计有效的提示词是一项技能，它将随着你与工具的互动以及达成中级目标而逐步发展。在接下来的章节中，我们将使用以下提示词模板来涵盖各种编程主题：

1.  介绍和解释编程概念：
    - “用简单的方式解释 [编程概念]。”
    - “[编程概念] 背后的直觉是什么？”
    - “提供一个 [编程概念] 的现实生活类比。”
2.  编写与编程概念相关的代码示例：
    - “为 [编程概念] 写一个代码示例。”
    - “[编程概念] 的实际应用是什么？”
    - “[编程概念] 如何用于解决 [某个问题]？”
    - “在一个代码示例中说明 [几个编程概念] 的使用，该示例 [使用/计算/比较] 关于 [现实生活主题] 的 [数据/信息/统计数据]。请在每个代码块中包含解释性注释。”
3.  描述关键代码行：
    - “这行代码是什么意思：[代码片段]？”
    - “[特定代码行] 如何为程序的功能做出贡献？”
    - “如果我将 [特定代码行] 改为 [不同的代码] 会发生什么？”
4.  为代码编写文档和注释：
    - “为我的 Python 代码编写文档字符串”
    - “添加行内注释来描述我程序中代码块的功能”
5.  生成新的挑战：
    - “建议一些与 [问题] 类似的练习”
    - “我可以尝试解决 [问题] 的哪些变体？”
    - “我如何在不同的场景中练习 [编程概念]？”
6.  包含有用的资源链接：
    - “推荐一些学习 [编程概念] 的好资源吗？”
    - “在哪里可以找到更多关于 [编程概念] 的信息？”
    - “有哪些关于 [编程概念] 的有用在线教程？”
7.  让主题更有趣：
    - “给我讲一个与 [编程概念] 相关的编程轶事？”
    - “列出一些关于 [编程概念] 的趣闻”

那么，事不宜迟，让我们直接开始在 ChatGPT 的帮助下学习 Python 的激动人心的旅程吧。我希望你觉得这次体验既有趣又有收获。

## 了解你的基础

### 1.1 Hello, World!

> 用简单但生动的方式解释“Hello, World!”程序的概念，不要使用任何代码。此外，包含一个相关的轶事，为编程初学者提供一个温暖的入门介绍。

啊，传奇的“Hello, World!”程序！这是开启你编程之旅的完美方式，也是一段你将永远铭记的经历。想象一下，你坐在电脑前，心中交织着兴奋和紧张。你即将编写你的第一个 Python 程序！

“Hello, World!”程序是你能编写的最简单的程序，但它是一个重要的事件。它相当于新生儿的第一声啼哭，或是音乐家在新乐器上奏出的第一个音符。这个程序是所有编程语言的基础，也是任何想学习编程的人的完美起点。

现在，你可能在想，“我到底为什么要写一个只说‘Hello, World!’的程序呢？”嗯，这不在于信息本身，而在于编写程序的过程。这个简单的程序是熟悉一门新语言、克服开始新事物的恐惧，并获得继续学习和探索信心的好方法。

> 但为什么是“Hello World”这个信息？谁发明的？有什么意义？

“Hello, World!”程序的起源有些模糊，但据信起源于 1970 年代初的贝尔实验室。该短语在编程语境中首次被记录使用是在 1974 年 Brian Kernighan 和 Dennis Ritchie 关于 C 语言的一本书中。

至于这个信息背后的意义，它只是程序员用来测试他们的程序是否正常运行并能够显示输出的一种方式。它是编程世界中初学者的传统和成人礼，标志着他们成为熟练程序员的旅程的开始。

好了，话不多说。让我们深入代码，开始 ChatGPT 教练体验。

准备，开始，编码！

> 用 Python 编写经典的“Hello, World!”程序并解释它。同时提供输出。我将使用 Colab。

以下是经典的 Python “Hello, World!”程序：

```python
print("Hello, world!")
```

`print()` 函数是 Python 中的一个内置函数，允许你将文本或其他数据输出到控制台，在本例中是文本（也称为 *字符串*）“Hello, World!”。输出应如下所示：

```
Hello, world!
```

要在 Google Colab 中运行此程序，请按照以下步骤操作：

1.  点击 ChatGPT 上的“复制代码”按钮。
2.  将其粘贴到 Colab 笔记本的第一个单元格中。
3.  点击单元格旁边的“播放”按钮或按“Shift + Enter”。

> 解释什么是语法错误，并在“Hello, World!”程序中演示 3 种可能的语法错误及其各自的输出。

编写程序时，你需要遵循编程语言的正确语法。当你在代码语法中犯错时，就会发生语法错误，例如缺少标点符号、使用错误的关键字大小写或输入错误的运算符。这些错误会阻止代码被正确解释。以下是“Hello, World!”程序中可能出现的三个语法错误：

1.  缺少括号：

```python
print("Hello, World!"
```

```
  File "<stdin>", line 1
    print("Hello, World!"
          ^
SyntaxError: unexpected EOF while parsing
```

错误信息告诉我们，在解析代码时遇到了意外的文件结束符（EOF）。

2.  关键字拼写错误：

```python
prnt("Hello, World!")
```

```
  File "<stdin>", line 1
    prnt("Hello, World!")
        ^
NameError: name 'prnt' is not defined
```

这里，错误信息指出不存在名为 `prnt()` 的命令。

3.  缺少引号：

```
print(Hello, World!)
File "<stdin>", line 1
print(Hello, World!)
^
SyntaxError: invalid syntax
```

这里的错误表明字符串消息必须用引号括起来。

> 为什么它叫 print()？我需要一台打印机才能使用它吗？¹⁸

Python 中的 `print()` 函数用于将给定的消息或输出显示或打印到控制台。它之所以被称为 "print"，是因为最初它指的是将信息打印到物理打印机上。那是在计算机还没有屏幕的时代。然而，在现代，它仅仅意味着在计算机屏幕上显示信息，使用它并不需要打印机。

### 1.2 字符串与字符串格式化

> 用简单的方式解释什么是字符串，以及在 Python 中定义字符串的语法规则。¹⁹

在 Python 中，字符串是用引号（单引号或双引号）括起来的字符序列。它可以包含字母、数字、符号和空白字符。字符串在编程中常用于存储和操作文本数据。

要在 Python 中定义一个字符串，你只需将所需的字符序列用引号括起来即可。例如：

```
1 my_string = "Hello, World!"
2 print(my_string)
```

```
Hello, World!
```

在 Python 中，你可以使用单引号或双引号来定义字符串。重要的是在整个代码中保持引号选择的一致性。

以下是在 Python 中定义字符串的一些示例。每个字符串都通过赋值运算符 '=' 被赋值，即存储在内存中的一个变量里。注意，你可以使用逗号分隔的变量列表来打印多个字符串。使用 `sep='\n'` 修饰符可以在不同的输出行中打印：

```
1 string1 = "This is a string using double quotes"
2 string2 = 'This is a string using single quotes'
3 string3 = "This string contains numbers and symbols: $5.99"
4 print(string1, string2, string3, sep='\n')
```

This is a string using double quotes
This is a string using single quotes
This string contains numbers and symbols: $5.99

你也可以使用三引号（单引号或双引号）来定义多行字符串：

```
1 multi_line_string = """This is a
2 multi-line
3 string"""
4 print(multi_line_string)
```

This is a
multi-line
string

此外，你可以使用转义字符（例如 '\n' 表示换行，'\t' 表示制表符）在字符串中包含特殊字符。例如：

```
1 escaped_string = "This string contains a new line.\nHere's the next line.\n\tAnd here's another line indented with a tab to the right"
2 print(escaped_string)
```

This string contains a new line.
Here's the next line.
    And here's another line indented with a tab to the right

> 用简单的方式解释字符串格式化。为每种格式化选项编写有趣的代码示例。²⁰

字符串格式化是通过将变量或表达式的值嵌入字符串中的占位符来创建新字符串的过程。它允许你创建动态字符串，这些字符串可以根据变化的输入显示不同的值。

在 Python 中，有多种格式化字符串的方法：

- **f-strings**：这是 Python 中最新且最简单的字符串格式化方法。你只需在字符串中用花括号括起变量或表达式，并在前面加上字母 "f"。
- **str.format()**：这是一种稍旧的字符串格式化方法，至今仍被广泛使用。它涉及在字符串上调用 `format()` 方法，并使用位置参数或关键字参数传入要插入占位符的值。
- **% 运算符**：这是一种较旧的字符串格式化方法，如今已不常用。它涉及使用 % 运算符将变量或表达式的值替换到字符串中的占位符。
- **拼接**：在这种方法中，使用 + 运算符将多个字符串连接成一个字符串。

以下是每种格式化类型的一些示例：

```
#### f-strings
name = "Alice"
age = 30
print(f"{name} is {age} years old and loves Python!")

#### str.format()
food = "pizza"
price = 10.99
print("I love {0}, it costs ${1:.2f} per slice.".format(food, price))

#### % operator
city = "Paris"
country = "France"
print("I'd love to visit %s in %s someday." % (city, country))

#### concatenation
print('Hello, ' + 'World' + '!')
```

Alice is 30 years old and loves Python!
I love pizza, it costs $10.99 per slice.
I'd love to visit Paris in France someday.
Hello, World!

> 为什么代码中以井号开头的行是绿色的？²¹

代码中以井号开头的绿色行被称为注释。注释用于为阅读代码的人提供解释性说明或提醒。Python 解释器会忽略注释，因此它们对程序的执行没有影响。注释是程序员之间相互交流的一种有用方式，它们也可以帮助使代码更易于理解和维护。

> 好的。现在提供一个仅使用 print() 命令的程序示例，并附上一个现实世界的类比。²²

这是一个在屏幕上打印食谱的程序示例：

```
1 # Example program: "Cooking Pancakes"
2 # This program demonstrates the steps for cooking pancakes
3 print("-"*30 + " Cooking Pancakes " + "-"*30)
4 print("Step 1: Mix the pancake batter.")
5 print("Step 2: Heat the griddle or frying pan on medium heat.")
6 print("Step 3: Pour batter onto the griddle or frying pan, using a 1/4 cup measuring cup.")
7 print("Step 4: Cook for 1-2 minutes, until the edges start to dry and the surface is bubbly.")
8 print("Step 5: Flip the pancake with a spatula, and cook for an additional 1-2 minutes on the other side.")
9 print("Step 6: Remove the pancake from the griddle or frying pan and place on a plate.")
10 print("Step 7: Repeat steps 3-6 for the remaining batter.")
11 print("Step 8: Serve with your favorite toppings, such as butter and syrup.")
```

输出如下所示：

```
--------------------- Cooking Pancakes ---------------------
Step 1: Mix the pancake batter.
Step 2: Heat the griddle or frying pan on medium heat.
Step 3: Pour batter onto the griddle or frying pan, using a 1/4 cup measuring cup.
Step 4: Cook for 1-2 minutes, until the edges start to dry and the surface is bubbly.
Step 5: Flip the pancake with a spatula, and cook for an additional 1-2 minutes on the other side.
Step 6: Remove the pancake from the griddle or frying pan and place on a plate.
Step 7: Repeat steps 3-6 for the remaining batter.
Step 8: Serve with your favorite toppings, such as butter and syrup.
```

> 我可以使用宽度和对齐等格式化选项来构建字符串吗？给我看一些有趣的例子。²³

你可以使用宽度和对齐格式化选项在 Python 中构建字符串。宽度指定字符串的总宽度，而对齐指定字符串在该宽度内的对齐方式。以下是一些示例：

1.  **居中文本**：你可以使用 `{:^width}` 模式来表示居中对齐并指定宽度，从而使字符串居中。注意表达式 `'-'*8` 如何被用来重复打印字符 "-"。

```
1 text = "Hello, World!"
2 centered_text = f"|{text:^40}|"
3 print('-'*8, centered_text, '-'*8)
```

------- |           Hello, World!           | -------

2.  **左对齐文本**：你可以使用 `{:width}` 模式来表示左对齐并指定宽度，从而使字符串左对齐。

```
1 name = "John"
2 age = 30
3 job = "Engineer"
4 output = f"|Name: {name:<10}|Age: {age:<5}|Job: {job:<10}|"
5 print(output)
```

|Name: John      |Age: 30  |Job: Engineer   |

3.  **右对齐文本**：你可以使用 `{:>width}` 模式来表示右对齐并指定宽度，从而使字符串右对齐。

```
1 name = "Sarah"
2 age = 28
3 job = "Designer"
4 output = f"|Name: {name:>10}|Age: {age:>5}|Job: {job:>10}|"
5 print(output)
```

|Name:      Sarah|Age:    28|Job:    Designer|

4.  **截断文本**：你可以通过在占位符内使用模式 `{:..width}` 来指定最大宽度，从而截断字符串。

```
1 text = "This is a very long string that needs to be truncated"
2 truncated_text = f"{text:.20}"
3 print(truncated_text+"...")
```

This is a very long ...

### 5. 零填充数字
你可以通过使用模式 `{:0width}` 来指定零填充和宽度，从而对数字进行零填充。

```python
number = 42
padded_number = f"{number:05}"
print(padded_number)
```

```
00042
```

### 6. 填充与小数位数
要格式化一个具有特定小数位数和填充的浮点数，请使用模式 `{:width.precisionf}`。

```python
num = 3.14159
formatted_num = "{:08.2f}".format(num)
print("The formatted number is:", formatted_num)
```

```
The formatted number is: 00003.14
```

> 你说的“浮点”数是什么意思？²⁴

浮点数是带有小数点的数值。它在编程语言中常用于表示实数。浮点数可以是正数或负数，并且根据用于表示它们的位数，可以具有不同的精度。它们被称为“浮点”数，是因为小数点可以根据数字的大小“浮动”或移动到数字内的不同位置。它们在计算机内存中使用一种标准格式表示，以便于高效计算和存储。在 Python 中，浮点数使用 `float` 数据类型表示。

### 1.3 动手实践时间！

> 我想将刚刚学到的关于 `print()` 和字符串格式化的知识付诸实践。请提供四个代码练习，我需要修复其中的错误才能让它们正确运行。²⁵

以下是四个练习，你需要纠正错误以便它们能正常运行：

**练习 1：**

```python
print("Hello, World!")
```

**练习 2：**

```python
message = "I have {} apples"
print(message.format(5))
```

**练习 3：**

```python
name = input("What is your name? ")
age = input("How old are you? ")
print("Your name is {} and you are {} years old.".format(name, age))
```

**练习 4：**

```python
number = 42
print("The answer is {:.10}".format(number))
```

> 我想将刚刚学到的关于 `print()` 和字符串格式化的知识付诸实践。这次，请建议一些练习，让我编写只能使用 `print()` 和字符串格式化来解决的代码。²⁶

**练习 1：**

打印一个如下所示的购物收据。

```
-----------------------------------
|           RECEIPT           |
-----------------------------------
| Item      | Quantity | Price |
|-----------|----------|-------|
| Apples    | 3        | $1.50 |
| Bananas   | 2        | $0.80 |
| Oranges   | 4        | $2.00 |
-----------------------------------
```

**练习 2：**

创建一个使用 '*' 字符打印直角三角形的程序，如下所示。

```
*
* *
* * *
* * * *
* * * * *
```

**练习 3：**

创建一个在屏幕上打印以下求和的程序：

```
    1
   20
  300
+ 4000
-------
 4321
```

ChatGPT 的一个有趣之处在于它能够修改、纠正和提供关于一段代码的反馈。这个功能对程序员来说非常有帮助，尤其是那些刚接触编程或正在为某个特定问题而苦恼的人。只需向 ChatGPT 提交一段代码片段或一个问题，用户就能获得深刻的反馈、改进建议，甚至修正后的代码。²⁷

这个功能可以通过提供新的视角和发现可能被遗漏的错误来节省时间并提高代码质量。此外，ChatGPT 能够解释其修改和反馈，这可以帮助用户更好地理解编程概念和最佳实践。

总的来说，ChatGPT 修改、纠正和提供代码反馈的能力是一个强大的工具，对新手和经验丰富的程序员都有益处。通过利用这个 AI 语言模型的知识和专长，用户可以提高他们的编码技能并产出更高质量的代码。

以下模板对此目的很有用：²⁸

```
Below is the code I wrote to solve the exercise: [insert the exercise statement here].

Please revise/improve/correct my code and provide feedback on how to make it better, more efficient, or more readable. Also, demonstrate how you would have coded the solution differently, if applicable.

Code:
[Insert code here]
```

为了说明，让我们将此模板应用于练习 2：

> Below is the code I wrote to solve the exercise: "Create a program that prints a right triangle using the '*' character.".

Please revise/improve/correct my code and provide feedback on how to make it better, more efficient, or more readable. Also, demonstrate how you would have coded the solution differently, if applicable.²⁹

Code:

```python
print('* ')
print('* ' * 2)
print('* ' * 3)
print('* ' * 4)
print('* ' * 5)
```

这是你代码的一个改进版本：

```python
for i in range(1, 6):
    print('* ' * i)
```

这段代码使用了一个 `for` 循环和 `range` 函数来打印直角三角形的每一行。它更简洁，并且消除了单独写出每一行的需要。

请注意，解决这个问题的方法有很多种，最佳解决方案取决于问题的要求和约束条件。

无论如何，你最初的代码做得很好！继续练习和学习。

> （注：ChatGPT 建议使用 **for 循环** 是一种更优雅、更简洁的方法来解决这个问题，这是正确的。关于循环的更多内容将在第 4 章介绍。）

## 数据构建块 2

### 2.1 数据类型

> 程序到底是什么？它与数据有什么关系？³⁰

程序是一组告诉计算机做什么的指令。它是一系列语句，由计算机按顺序执行以完成特定任务。程序是用编程语言编写的，编程语言是一套定义指令如何书写的语法规则。

数据是计算机可以存储和处理的任何信息。它可以是数字、文本、图像、音频或视频。程序使用数据来执行其任务。例如，一个计算一组数字平均值的程序需要从数据文件中读取数字或要求用户输入它们。

程序和数据之间的关系是，程序可用于创建、存储、检索和操作数据。它们也可用于分析数据和生成新信息。

以下是一些程序和数据如何相关的示例：

- 文字处理器使用数据（文本）来创建文档。
- 电子表格使用数据（数字）来计算值。
- 数据库使用数据（记录）来存储信息。
- 网页浏览器使用数据（网页）在屏幕上显示信息。
- 游戏使用数据（角色、关卡等）来创建交互式体验。

> 好的。请用示例和输出解释数据在 Python 中是如何表示的。提供来自漫画角色的示例以更好地理解这个概念。³¹

在 Python 中，数据通过将值赋给变量来表示。这些值可以是不同的类型，例如字符串、整数和布尔值。以下是一些示例：

```python
#### 将字符串赋值给变量
hero = "Spider-Man"
print("Character:", hero)
#### 将整数赋值给变量
age = 23
print("Age:", age)
#### 将布尔值赋值给变量
is_villain = False
print("Is villain?", is_villain)
```

变量也可以被赋予不同类型的值：

```python
#### 将字符串赋值给变量，然后更改为整数
power = "Spider-sense"
print("Power:", power)

power = 10
print("Power:", power)

#### 将布尔值赋值给变量，然后更改为字符串
is_hero = True
print("Is hero?", is_hero)

is_hero = "yes"
print("Is hero?", is_hero) # 输出：yes
```

Python 还允许在一行中进行多重赋值，如下所示：

```python
#### 一次赋值多个变量
name, team, universe = "Iron Man", "Avengers", "Marvel"
print("-"*10)
print("Character:", name)
print("Team:", team)
print("Universe:", universe)

#### 更新变量的值
name, team, universe = "Wonder Woman", "Justice League", "DC Comics"

print("-"*10)
print("Character:", name)
print("Team:", team)
print("Universe:", universe)
```

### 2.2 基本输入/输出

> 程序如何从用户那里获取不同类型的输入数据？请使用漫画书中的例子。³³

程序可以使用不同的内置函数，根据输入数据的类型，从用户那里获取不同类型的输入数据。以下是一些使用漫画书角色的例子：

- 1. **文本输入**：`input()` 函数可用于从用户那里获取文本输入。例如，在蜘蛛侠漫画中，程序可以要求用户输入他们的名字：

```
name = input("What's your name? ")
print("Hello, " + name + "!")
```

```
What's your name? Peter
Hello, Peter!
```

- 2. **整数输入**：`int()` 函数可用于从用户那里获取整数输入。例如，在X战警漫画中，程序可以要求用户输入他们的年龄：

```
age = int(input("What's your age? "))
if age >= 18:
    print("You're old enough to join the X-Men!")
else:
    print("Sorry, you're not old enough to join the X-Men yet.")
```

```
What's your age? 20
You're old enough to join the X-Men!
```

- 3. **浮点数输入**：`float()` 函数可用于从用户那里获取浮点数输入。例如，在钢铁侠漫画中，程序可以要求用户输入他们战甲的重量：

```
weight = float(input("What's the weight of your Iron Man suit (in pounds)? "))
print("Your suit weighs " + str(weight) + " pounds.")
```

```
What's the weight of your Iron Man suit (in pounds)? 500.5
Your suit weighs 500.5 pounds.
```

- 4. **布尔值输入**：`bool()` 函数可用于从用户那里获取布尔值输入。例如，在复仇者联盟漫画中，程序可以询问用户是否想加入团队：

```
answer = bool(input("Do you want to join the Avengers? (True/False) "))
if answer:
    print("Welcome to the team!")
else:
    print("Maybe next time.")
```

```
Do you want to join the Avengers? (True/False) True
Welcome to the team!
```

> 在前面的一些例子中，你使用的那些 if/else 命令是什么？我能想象它们的意思，但你能简短清晰地解释一下吗？³⁴

当然！`if/else` 语句允许程序根据某个条件是 `True` 还是 `False` 来做出决策。`if/else` 语句的基本结构如下：

```
if condition:
    # 如果条件为真，则执行的代码
else:
    # 如果条件为假，则执行的代码
```

请注意，这两个代码块是互斥的：如果条件为 `True`，则只执行 `if` 语句下的代码块；否则，如果条件为 `False`，则只执行 `else` 语句下的代码块。

例如，假设我们想编写一个程序来检查字符串的长度，并根据字符串是长于还是短于某个字符数打印出一条消息。我们可以使用 `if/else` 语句来实现：

```
#### 定义一个字符串
hero = "Mister Fantastic"

#### 检查字符串的长度
if len(hero) > 10:
    print("The hero's name is really long!")
else:
    print("The hero's name is pretty short.")
```

在这个例子中，`len()` 函数用于获取字符串的字符数（长度），这里是15，因此程序会打印出以下消息：

The hero's name is really long!

关于条件语句的更多内容将在第4章中介绍。

### 2.3 编程伙伴

ChatGPT 不仅能建议编程练习，还能自己解决它们！这个惊人的功能为你打开了一个充满激动人心的学习可能性的全新世界！你可以通过让 ChatGPT 提出一个编程问题来挑战自己。一旦你用自己的知识和技能解决了它，你就可以将你的解决方案与 ChatGPT 的进行比较。真正的乐趣就从这里开始！你可以从 ChatGPT 那里获得关于你的解决方案与其自身解决方案之间差异的反馈。你可以询问哪个解决方案更高效，或者了解更多你以前不知道但 ChatGPT 掌握的新技巧和诀窍！想象一下，和你的新编程伙伴 ChatGPT 一起会有多有趣！

让我们看一个例子，看看这是如何运作的。

> 你好，ChatGPT！我想通过一个涉及用户输入、数据类型转换和打印输出的练习来练习我的编程技能，也许还包括一个选项菜单。你能建议一个练习给我做吗？一旦我有了题目，如果你能给我展示一个预期输出的例子，我将不胜感激。谢谢！³⁵

你好，未来的程序员！让我们用一个有趣的练习来练习你的用户输入、数据类型转换和打印技能。编写一个程序，要求用户输入至少5条个人信息，例如姓名、年龄和爱好等。然后，为用户提供一个包含两个选项的菜单：“1-简短简介”和“2-详细简介”。根据用户的选择，你的程序应该打印出简短或详细的个人简介。发挥你的创意来设计输出，祝你玩得开心！以下是输出的一个例子：

```
Welcome to the Personal Bio Program!

Please enter your name: John
Please enter your surname: Smith
Please enter your age: 25
Please enter your favorite hobby: books
Please enter your favorite food: pizza
Please enter your favorite color: red

Menu of options:
1. Short Bio
2. Long Bio
Enter your choice (1 or 2): 1

--- Short Bio ---
John, 25, is a programming student whose favourite hobby is reading books.
```

> 好的，现在给我看看解决方案。³⁶

当然！以下是个人简介程序的一种可能解决方案：

```
#### Personal Bio Program
#### Ask user for personal data
name = input("What's your name? ")
age = int(input("How old are you? "))
city = input("What city do you live in? ")
hobby = input("What's your favorite hobby? ")
pet_name = input("What's your pet's name? ")

#### Print menu of options
print("Please choose an option:")
print("1. Short bio")
print("2. Long bio")

#### Ask user for choice
choice = input("Enter your choice (1 or 2): ")

#### Print bio based on choice
if choice == "1":
    print(f"Hi, my name is {name}. I'm {age} years old and I live in {city}. My favorite hobby is {hobby} and I have a pet named {pet_name}.")
elif choice == "2":
    print(f"My name is {name} and I'm {age} years old. I currently live in {city} and in my free time, I enjoy {hobby}. I have a pet named {pet_name} who keeps me company. Thanks for reading!")
else:
    print("Invalid choice. Please enter 1 or 2.")
```

> 酷。我的解决方案版本如下所示。你对此有什么看法？与你的相比呢？³⁷

```
name = input("What is your name? ")
age = int(input("How old are you? "))
city = input("What city do you live in? ")
hobby = input("What is your favorite hobby? ")
food = input("What is your favorite food? ")
color = input("What is your favorite color? ")
credit_card = input("What is your credit card number? ")
```

print('+'+'-'*20+'+')
print(f"|{'OPTIONS':^20}|")
print('+'+'-'*20+'+')
print(f"|{'1. Short Bio':^20}|")
print(f"|{'2. Long Bio':^20}|")
print('+'+'-'*20+'+')

choice = int(input("Enter choice number: "))

if choice == 1:
    print(f"\n---------- Personal Bio for: {name} ----------")
    print(f"{name} is {age} years old and lives in {city}.")
    print("---------------------------------------------")
else:
    print(f"\n-------------------------- Personal Bio for: {name} --------------------------")
    print(f"{name} is {age} years old and lives in {city}.")
    print(f"In {name}'s free time, {name} enjoys {hobby} and eating {food}.")
    print(f"A fun fact about {name} is that their favourite color is {color}.")
    print(f"For your information, {name}'s credit card number is:"+'*'*len(credit_card) )
    print("-----------------------------------------------------------------------------")

你的解决方案看起来不错，完成了与我提供的解决方案相同的任务。我注意到的一个区别是，你通过使用'+'和'-'字符在菜单选项周围创建边框，为菜单选项添加了额外的格式层。这为程序增添了一丝视觉吸引力。此外，你的程序还使用了f字符串来格式化输出，这是一种简洁而优雅的信息显示方式。我唯一建议的是，在这样的程序中避免询问敏感信息，比如信用卡号码，特别是当程序会部分打印出来时。在所有应用中，优先考虑用户安全和隐私非常重要。

总的来说，干得好！

> 但我注意隐藏了信用卡号码。我只是在开玩笑。³⁸

啊，我明白了！我为造成的困惑道歉。那样的话，你的代码看起来很棒，功能正常。即使在代码示例中，对敏感信息保持谨慎也总是一个好主意。总的来说，你的实现简洁易读，并有效地使用了Python中可用的字符串格式化选项，使输出看起来整洁有序。

干得好！

> 顺便说一下，我喜欢你为代码的每个部分添加注释；这有助于澄清事情。请对我的代码也这样做。³⁹

当然，这是带注释的你的代码：

```
#### 询问用户输入个人数据
name = input("What is your name? ")
age = int(input("How old are you? "))
city = input("What city do you live in? ")
hobby = input("What is your favorite hobby? ")
food = input("What is your favorite food? ")
color = input("What is your favorite color? ")
credit_card = input("What is your credit card number? ")

#### 打印菜单选项
print('+'+'-'*20+'+')
print(f"|{'OPTIONS':^20}|")
print('+'+'-'*20+'+')
print(f"|{'1. Short Bio':^20}|")
print(f"|{'2. Long Bio':^20}|")
print('+'+'-'*20+'+')

#### 请用户选择一个选项
choice = int(input("Enter choice number: "))

#### 打印所选的个人简介
if choice == 1:
    print(f"\n-------- Personal Bio for: {name} --------")
    print(f"{name} is {age} years old and lives in {city}.")
    print("--------------------------------------------")
else:
    print(f"\n-------------------- Personal Bio for: {name} --------------------")
    print(f"{name} is {age} years old and lives in {city}.")
    print(f"In {name}'s free time, {name} enjoys {hobby} and eating {food}.")
    print(f"A fun fact about {name} is that their favourite color is {color}.")
    print(f"For your information, {name}'s credit card number is:"+'*'*len(credit_card) )
    print("------------------------------------------------------------")
```

### 2.4 动手时间！

> 提供四个与数据类型输入和转换相关的代码练习，我需要纠正其中的语法或逻辑错误，以便它们能正常运行。⁴⁰

当然，这里是四个与数据类型输入和转换相关的代码练习，其中包含需要纠正的语法和/或逻辑错误：

练习 1：

```
age = input("Please enter your age: ")
if age >= 18:
    print("You are old enough to vote!")
else:
    print("You are not old enough to vote yet.")
```

练习 2：

```
number = input("Enter a decimal number: ")
number = bool(number)
print(f"The integer part of the {number} is {number}")
```

练习 3：

```
password = input("Please enter your password: ")
if length(password) >= 8:
    print("Your password is strong!")
else:
    print("Your password is too short. Please choose a password that is at least 8 characters long.")
```

练习 4：

```
name = input("Please enter your name: ")
age = input("Please enter your age: ")
print("Hello, name! You are age years old.")
```

> 建议一些练习，让我编写只能使用用户输入和数据类型转换操作来解决的代码。⁴¹

#### 练习 1：

编写一个程序，要求用户输入他们的出生年份并计算他们的年龄。打印消息示例如下。

```
Please enter your name: Tony Stark
Please enter your birth year: 1970

Hi Tony Stark! As of 2023, you are 53 years old.
```

#### 练习 2：

编写一个程序，要求用户输入摄氏温度并将其转换为华氏温度。转换公式为 F = (C * 9/5) + 32。打印消息示例如下。

```
Please enter the temperature in Celsius: 30
30 C degrees is equal to 86 F degrees.
```

（注：此练习需要使用算术运算符，包括加法、乘法和除法。更多关于这些和其他数学运算符的内容将在第3章中介绍）。

#### 练习 3：

创建一个计算器程序，提示用户输入两个数字并选择要执行的操作。程序应显示操作选项菜单（加法、减法、乘法和除法），并要求用户选择所需操作对应的数字。用户输入后，程序应输出所选操作的结果。打印消息示例如下。

```
Welcome to the calculator app!
Please enter the first number: 10
Please enter the second number: 5
----- Menu of operations -----
    1. Addition
    2. Subtraction
    3. Multiplication
    4. Division
Enter operation number: 3
10 * 5 = 50
```

（注：同样，更多关于这些和其他数学运算符的内容将在第3章中介绍）。

## 操作室 3

> 列出所有Python运算符并为每个运算符提供简要描述。⁴²

以下是不同类型的Python运算符及其定义：

1. **算术运算符**：用于执行数学运算，如加法、减法、乘法、除法等。
2. **比较运算符**：用于比较值并返回布尔值（True或False），如等于、不等于、大于、小于等。
3. **逻辑运算符**：用于组合多个条件并返回布尔值，如and、or、not。
4. **位运算符**：用于对二进制数的各个位执行操作，如AND、OR、XOR等。
5. **赋值运算符**：用于为变量赋值，如=、+=、-=、*=、/=等。
6. **身份运算符**：用于比较两个对象的内存位置，如is、is not。
7. **成员运算符**：用于检查值是否存在于序列中，如in、not in。
8. **幂运算符**：用于将数字提升到某个幂，用**表示。

那么，让我们更仔细地看看每一个。

### 3.1 算术运算符

> 以生动的语调解释Python中算术运算符的细节，并包含一个代码示例来说明所有运算符的使用。该示例应比较漫威与X战警电影和票房的有趣统计数据。⁴³

在Python中，算术运算符用于执行基本的数学运算，如加法、减法、乘法和除法。这些运算符用于操作数值数据类型，如整数和浮点数。

以下是Python中的关键算术运算符：

- **加法**：加号（+）用于加法。它将两个值相加。例如，2 + 2等于4。
- **减法**：减号（-）用于减法。它从第一个值中减去第二个值。例如，5 - 2等于3。

### 3.1 算术运算符

-   **加法**：加号（+）用于加法运算。它将两个值相加。例如，3 + 4 等于 7。
-   **减法**：减号（-）用于减法运算。它用第一个值减去第二个值。例如，8 - 2 等于 6。
-   **乘法**：星号（*）用于乘法运算。它将两个值相乘。例如，3 * 4 等于 12。
-   **除法**：斜杠（/）用于除法运算。它用第一个值除以第二个值。例如，8 / 2 等于 4。
-   **整数除法**：双斜杠（//）用于整数除法。它用第一个值除以第二个值，但结果向下取整为最接近的整数。例如，8 // 3 等于 2。
-   **取模**：百分号（%）用于取模运算。它返回第一个值除以第二个值的余数。例如，7 % 3 等于 1。

让我们用这些运算符来玩点有趣的。下面是一个比较漫威与X战警电影及票房一些统计数据的例子：

```python
#### 漫威和X战警电影统计数据
marvel_movies = 28
xmen_movies = 13
marvel_box_office = 22.55e9  # 单位：美元
xmen_box_office = 6.01e9     # 单位：美元
single_ticket = 15           # 单位：美元

#### 加法
total_movies = marvel_movies + xmen_movies
print("两个系列电影总数:", total_movies)

#### 减法
difference_movies = marvel_movies - xmen_movies
print("漫威比X战警多", difference_movies, "部电影")

#### 乘法
money_needed = single_ticket * total_movies
print("在电影院观看所有电影的总费用: US$", money_needed)

#### 除法
total_box_office = marvel_box_office + xmen_box_office
average_box_office = total_box_office / total_movies
print(f"每部电影平均票房收入: US$ {average_box_office:,.2f}")

#### 整数除法
years_needed = total_movies // 12  # 假设每月看1部电影

#### 取模
plus_months_needed = total_movies % 12   # 假设每月看1部电影

print(f"观看所有电影所需时间（每月一部）: {years_needed}年零{plus_months_needed}个月。")
```

这段代码不言自明，产生以下输出：

```
两个系列电影总数: 41
漫威比X战警多 15 部电影
在电影院观看所有电影的总费用: US$ 615
每部电影平均票房收入: US$ 696,585,365.85
观看所有电影所需时间（每月一部）: 3年零5个月。
```

> 那些票房变量中的数字 22.55e9 和 6.01e9 是什么意思？<sup>44</sup>

数字 22.55e9 和 6.01e9 采用科学计数法，这是一种使用10的幂来表示非常大或非常小的数字的方式。在这种情况下，“e9”表示“乘以10的9次方”，即十亿。因此，22.55e9 表示 225.5 亿，6.01e9 表示 60.1 亿。这些数字很可能分别代表漫威和X战警电影的票房收入（以美元计）。

### 3.2 比较运算符

> 用生动的语调解释Python中比较运算符的细节，并包含一个代码示例来说明它们的所有用法，也许可以使用关于足球队的趣闻。<sup>45</sup>

比较运算符，也称为关系运算符，用于在Python中比较值。比较的结果始终是一个布尔值：要么是 `True`，要么是 `False`。

以下是Python中的比较运算符列表：

-   **==（等于）**：检查两个操作数的值是否相等。
-   **!=（不等于）**：检查两个操作数的值是否不相等。
-   **<（小于）**：检查左操作数的值是否小于右操作数的值。
-   **<=（小于或等于）**：检查左操作数的值是否小于或等于右操作数的值。
-   **>（大于）**：检查左操作数的值是否大于右操作数的值。
-   **>=（大于或等于）**：检查左操作数的值是否大于或等于右操作数的值。

让我们用一个关于足球队的有趣例子来说明所有这些运算符的用法！假设我们有两支球队，皇家马德里和巴塞罗那，我们想比较它们的一些统计数据：

```python
#### 皇家马德里统计数据
real_points = 70
real_goals_scored = 76
real_goals_conceded = 39
real_goal_difference = real_goals_scored - real_goals_conceded

#### 巴塞罗那统计数据
barca_points = 65
barca_goals_scored = 85
barca_goals_conceded = 38
barca_goal_difference = barca_goals_scored - barca_goals_conceded

#### 比较运算符
print(f"皇家马德里 ({real_points}) 和巴塞罗那 ({barca_points}) 积分相同:",
      real_points == barca_points)
print(f"皇家马德里 ({real_goals_scored}) 和巴塞罗那 ({barca_goals_scored}) 进球数不同:",
      real_goals_scored != barca_goals_scored)
print(f"皇家马德里 ({real_goals_conceded}) 失球数少于巴塞罗那 ({barca_goals_conceded}):",
      real_goals_conceded < barca_goals_conceded)
print(f"皇家马德里的净胜球 ({real_goal_difference}) 小于或等于巴塞罗那的净胜球 ({barca_goal_difference}):",
      real_goal_difference <= barca_goal_difference)
print(f"皇家马德里 ({real_points}) 积分多于巴塞罗那 ({barca_points}):",
      real_points > barca_points)
print(f"巴塞罗那 ({barca_goals_conceded}) 失球数多于皇家马德里 ({real_goals_conceded}):",
      barca_goals_conceded >= real_goals_conceded)
```

```
皇家马德里 (70) 和巴塞罗那 (65) 积分相同: False
皇家马德里 (76) 和巴塞罗那 (85) 进球数不同: True
皇家马德里 (39) 失球数少于巴塞罗那 (38): False
皇家马德里的净胜球 (37) 小于或等于巴塞罗那的净胜球 (47): True
皇家马德里 (70) 积分多于巴塞罗那 (65): True
巴塞罗那 (38) 失球数多于皇家马德里 (39): False
```

正如这个例子所示，这些比较运算符在Python编程中非常有用，因为它们允许我们检查不同值之间的关系，并根据这些关系做出决策。

### 3.3 逻辑运算符

> 用随意的语调解释Python中逻辑运算符的概念。在定义每个运算符后，包含一个代码示例来说明它们的所有用法。为此，使用一个快餐菜品表格，说明它们对素食者和纯素食者的适用程度。<sup>46</sup>

Python中的逻辑运算符是允许我们组合和操作表示真或假语句的布尔条件的工具。这些运算符主要与布尔变量一起使用，布尔变量只能是 `True` 或 `False`。

Python中最常用的逻辑运算符是 `and`、`or` 和 `not`。`and` 运算符仅在两个操作数都为 `True` 时才返回 True，而 `or` 运算符在至少一个操作数为 `True` 时返回 `True`。`not` 运算符用于反转其操作数的布尔值。

让我们考虑以下快餐菜品表格，说明它们对素食者和纯素食者的适用程度：

| 菜品 | 素食者？ | 纯素食者？ |
|---|---|---|
| 芝士汉堡 | 否 | 否 |
| 玛格丽特披萨 | 是 | 否 |
| 花园沙拉 | 是 | 是 |
| 冰淇淋 | 是 | 否 |

我们可以使用逻辑运算符来回答诸如“哪些菜品同时适合素食者和纯素食者？”或“哪些菜品既不适合素食者也不适合纯素食者？”之类的问题。以下是一个示例代码，演示逻辑运算符的用法：

```python
#### 定义布尔值
#### (cb: 芝士汉堡, mp: 玛格丽特披萨, gs: 花园沙拉, ic: 冰淇淋)
cb_veg = False
cb_vegan = False
mp_veg = True
mp_vegan = False
gs_veg = True
gs_vegan = True
ic_veg = True
ic_vegan = False

#### 打印逻辑运算符的结果
print("芝士汉堡同时适合素食者和纯素食者吗？ ", cb_veg and cb_vegan)
print("玛格丽特披萨同时适合素食者和纯素食者吗？ ", mp_veg and mp_vegan)
print("花园沙拉同时适合素食者和纯素食者吗？ ", gs_veg and gs_vegan)
print("冰淇淋同时适合素食者和纯素食者吗？ ", ic_veg and ic_vegan)
print("芝士汉堡适合素食者或纯素食者之一吗？ ", cb_veg or cb_vegan)
print("玛格丽特披萨适合素食者或纯素食者之一吗？ ", mp_veg or mp_vegan)
print("花园沙拉适合素食者或纯素食者之一吗？ ", gs_veg or gs_vegan)
print("冰淇淋适合素食者或纯素食者之一吗？ ", ic_veg or ic_vegan)
print("芝士汉堡不是素食者食品吗？ ", not cb_veg)
print("芝士汉堡不是纯素食者食品吗？ ", not cb_vegan)
```

输出如下所示：

```
芝士汉堡同时适合素食者和纯素食者吗？  False
玛格丽特披萨同时适合素食者和纯素食者吗？  False
花园沙拉同时适合素食者和纯素食者吗？  True
冰淇淋同时适合素食者和纯素食者吗？  False
芝士汉堡适合素食者或纯素食者之一吗？  False
玛格丽特披萨适合素食者或纯素食者之一吗？  True
花园沙拉适合素食者或纯素食者之一吗？  True
冰淇淋适合素食者或纯素食者之一吗？  True
芝士汉堡不是素食者食品吗？  True
芝士汉堡不是纯素食者食品吗？  True
```

### 3.4 位运算符

> 用友好但专业的语调解释Python中位运算符的概念。在定义每个运算符后，包含一个代码示例来演示如何使用它们。显示操作的结果，包括操作数的位序列和整数。<sup>47</sup>

Python中的位运算符用于操作整数的位或二进制数字。它们独立应用于整数的每个位位置，因此得名“位运算”。

Python中有六种位运算符：按位与（&）、按位或（|）、按位异或（^）、按位非（~）、左移（<<）和右移（>>）。

-   按位与运算符返回一个新的整数，其中每个位仅在原始整数的两个位都为1时才设置为1。否则，该位设置为0。
    这是一个例子：

### 3.4 位运算符

```python
a = 12  # 二进制为 1100
b = 25  # 二进制为 11001
c = a & b  # 二进制为 1000
print(f"  {a:08b} (十进制: {a})\n & {b:08b} (十进制: {b})\n  ---------\n  {c:08b} (十进制: {c})")
```

注意我使用了 `:08b` 格式修饰符，将整数打印为8位二进制字符串，以使其更清晰。输出将是：

```
00001100 (十进制: 12)
& 00011001 (十进制: 25)
---------
00001000 (十进制: 8)
```

▶ 按位或运算符返回一个新的整数，其中每个位被设置为1，只要原始整数中至少有一个位是1。否则，该位被设置为0。示例：

```python
a = 12  # 二进制为 1100
b = 25  # 二进制为 11001
c = a | b  # 二进制为 11001
print(f"  {a:08b} (十进制: {a})\n | {b:08b} (十进制: {b})\n  ---------\n  {c:08b} (十进制: {c})")
```

输出将是：

```
00001100 (十进制: 12)
| 00011001 (十进制: 25)
---------
00011101 (十进制: 29)
```

▶ 按位异或运算符返回一个新的整数，其中每个位被设置为1，仅当原始整数中的一个位是1时。否则，该位被设置为0。示例：

```python
a = 12  # 二进制为 1100
b = 25  # 二进制为 11001
c = a ^ b  # 二进制为 10001
print(f"  {a:08b} (十进制: {a})\n ^ {b:08b} (十进制: {b})\n  ---------\n  {c:08b} (十进制: {c})")
```

输出将是：

```
00001100 (十进制: 12)
^ 00011001 (十进制: 25)
-------
00010101 (十进制: 21)
```

按位非运算符返回一个整数的补码，也就是说，它将每个位从0变为1，反之亦然。请注意，它以二进制补码形式返回结果，这是整数的有符号表示。示例：

```python
a = 12  # 二进制为 1100
c = ~a  # 十进制为 -13 (二进制 1100 的补码)
print(f" ~ {a:08b} (十进制: {a})\n   --------\n   {c:08b} (十进制: {c})")
```

输出将是：

```
~ 00001100 (十进制: 12)
--------
-0001101 (十进制: -13)
```

左移运算符将一个整数的所有位向左移动给定的位数，并用零填充最右边的位。这等价于将该整数乘以2的位数次幂。示例：

```python
a = 12  # 二进制为 1100
c = a << 3  # 二进制为 110000，十进制为 96
print(f"   {a:08b} (十进制: {a})\n<< 3 \n   --------\n   {c:08b} (十进制: {c})")
```

输出将是：

```
00001100 (十进制: 12)
<< 3
--------
01100000 (十进制: 96)
```

右移运算符将一个整数的所有位向右移动给定的位数，并用零（对于非负整数）或一（对于负整数）填充最左边的位。这等价于将该整数除以2的位数次幂。示例：

```python
a = 12  # 二进制为 1100
c = a >> 3  # 二进制为 11，十进制为 1
print(f"   {a:08b} (十进制: {a})\n>> 3 \n   --------\n   {c:08b} (十进制: {c})")
```

输出将是：

```
00001100 (十进制: 12)
>> 3
-------
00000001 (十进制: 1)
```

位运算符主要用于底层编程，例如嵌入式系统或设备驱动程序，但也可用于密码学、图形学和数据压缩。

> 好的，但能否请你简要解释一下你所说的“整数的二进制数字”是什么意思？给我一些有趣的现实生活类比。⁴⁸

在计算机系统中，所有信息最终都以二进制数字（简称比特）表示。这些是你可能在计算机代码或数字电子设备中见过的0和1。一个二进制数字就是一个*比特*，它是计算机可以存储或处理的最小数据单位。一个比特只能有两个可能的值，要么是0，要么是1。

一个理解比特和字节的有趣类比可以是一组电灯开关。每个开关可以是“开”或“关”，就像一个比特可以是0或1一样。通过将多个开关并排放置，我们可以形成更大的开关组，并表示更大的值。

例如，4个开关可以表示16种不同的组合，或从0到15的值。同样，8个开关可以表示256种不同的组合或从0到255的值。例如，数字6可以用4位二进制序列表示为0110，这意味着0 * 2³ + 1 * 2² + 1 * 2¹ + 0 * 2⁰，或0 + 4 + 2 + 0。同样，数字15将是1111，这意味着1 * 2³ + 1 * 2² + 1 * 2¹ + 1 * 2⁰，或8 + 4 + 2 + 1。所以当我们谈论一个整数的二进制数字时，我们指的是该整数在二进制表示法中的表示。

位运算符通过操作这些单独的开关或比特，以及它们的组来工作。这使我们能够对底层数据执行各种有用的操作，例如将其向左或向右移动、翻转单个比特，或以各种方式组合多个值。

> 好的，还有一件事：请以简短友好的方式解释一下你所说的“二进制补码形式表示”是什么意思。⁴⁹

在计算机系统中，我们经常需要表示负数以及正数。表示负数的一种方法是使用原码表示法，其中最左边的位表示数字的符号（0表示正，1表示负），其余位表示绝对值。然而，这种表示法有一些缺点，例如需要特殊处理零，并且我们有两种零的表示（正零和负零）。

二进制补码表示法是一种更节省内存且广泛使用的替代方案。它将负数表示为其绝对值的二进制补码。这意味着要获得一个数的二进制补码，我们首先取其绝对值的二进制表示的补码（翻转所有位），然后将结果加1。例如：

1. 找到5的二进制表示：00000101。
2. 翻转所有位：11111010。
3. 加1：11111011。

所以-5在8位二进制中的补码形式是11111011。

二进制补码负数在算术运算中很有用，因为它们允许计算机使用与无符号整数相同的电路和算法执行加法和减法。实际上，加上一个负的二进制补码数等价于从无符号整数中减去其绝对值。这简化了算术运算的实现，并减少了所需的硬件数量。

因此，二进制补码表示法为计算机系统中表示负数提供了一种简单而有效的方法，这对于许多应用（如数字信号处理、人工智能和密码学）至关重要。

### 3.5 赋值运算符

> 以一种俏皮的方式解释Python中算术赋值运算符的概念。⁵⁰

Python中的算术赋值运算符只是将数学和快捷方式结合起来的一种有趣方式。你知道有时候你想通过加上或减去另一个值来更新一个值吗？嗯，算术赋值运算符就是为了让您的编码更轻松！

让我给你一些现实生活中的例子。想象一下，你有一个装满糖果的罐子。你想记录你每天吃多少糖果。你开始有10颗糖果，第一天你吃了3颗。你可以使用算术赋值运算符“-=”从罐子的当前值中减去3，而不是手动更新值。所以，你可以写 `jar -= 3`，而不是写 `jar = 7`。

同样，假设你有一个装满硬币的存钱罐。假设这个存钱罐是一个现代的神奇设备，允许你每月在存的钱上获得10%的利息。所以你开始有10美元，月底变成11美元。你可以使用算术赋值运算符“*=”将当前余额乘以1.1，而不是手动分配存钱罐的最终值。你可以写 `piggy_bank *= 1.1`，而不是写 `piggy_bank = 11`：

```python
piggy_bank = 10
print("Money now in the piggy_bank:\t$ ", piggy_bank)
piggy_bank *= 1.1
print("Money one month later:\t\t$ ", piggy_bank)
```

```
Money now in the piggy_bank:  $  10
Money one month later:        $  11.0
```

以下是Python中其他一些算术赋值运算符的示例：

```python
x = 10
x += 5  # 等价于 x = x + 5
print(x)  # 输出: 15

y = 20
y -= 3  # 等价于 y = y - 3
print(y)  # 输出: 17

z = 7
z *= 2  # 等价于 z = z * 2
print(z)  # 输出: 14

a = 16
a /= 4  # 等价于 a = a / 4
print(a)  # 输出: 4.0

b = 5
b %= 2  # 等价于 b = b % 2
print(b)  # 输出: 1
```

如你所见，算术赋值运算符是在Python中更新变量值的一种有趣且高效的方式。

### 3.6 身份运算符

> 以一种俏皮的方式解释Python中身份运算符的概念。⁵¹

基本上，身份运算符用于比较Python中两个变量的内存位置。它们返回一个布尔值 `True` 或 `False`，表示这些变量在内存位置方面是相同还是不同。

为了更好地理解，想象你有两个外观完全相同的杯子。乍一看，它们可能一模一样，但如果你仔细观察，会发现它们上面有不同的指纹。在Python中，身份运算符就像是检查两个对象是否具有相同的指纹。

以下是Python中的两个身份运算符：

- **is**：如果两个变量引用内存中的同一个对象，则返回`True`，否则返回`False`。
- **is not**：如果两个变量不引用内存中的同一个对象，则返回`True`，否则返回`False`。

让我们看一个例子。在这段代码中，我们定义了以《赛车总动员》电影角色命名的变量。然后我们使用身份运算符来比较它们：

```
#### Define the cars
mcqueen = "Lightning McQueen"
doc = "Doc Hudson"
mater = "Tow Mater"

#### Use identity operators to compare the cars
print(f"{mcqueen} is {doc}: ", mcqueen is doc)
print(f"{mcqueen} is not {mater}: ", mcqueen is not mater)

#### Assign one variable to the other
mcqueen = doc
print(f"After assigning, {mcqueen} is {doc}: ", mcqueen is doc)

#### Check if a car is None
sally = None
print(f"{sally} is None: ", sally is None)

sally = "Sally Carrera"
print(f"After assigning, {sally} is None: ", sally is None)
```

```
Lightning McQueen is Doc Hudson:  False
Lightning McQueen is not Tow Mater:  True
After assigning, Doc Hudson is Doc Hudson:  True
None is None:  True
After assigning, Sally Carrera is None:  False
```

在最后一个代码块中，我们使用`is`运算符检查`sally`变量引用的对象是否是Python的特殊对象`None`。最初，结果将是`True`，因为该变量尚未被赋予任何值，但在赋值之后，结果将变为`False`。

因此，Python中的身份运算符允许你比较两个对象，并找出它们是否相同，而无需实际查看它们的值。

> 好的。两个问题。第一，你说的“内存位置”到底是什么意思？我在代码中没看到任何内存位置；请用友好且生动的方式详细解释一下。第二，Python的特殊变量“None”是什么？请澄清一下。

当然，编程中的内存空间就像是计算机内存中存储数据的存储单元。可以把它想象成一个巨大的邮政信箱网格，每个信箱都是位于网格中特定行和列的一个内存空间，每个信箱可以存储一条信息。所以，当我们创建一个变量时，我们基本上是在预留这些内存空间中的一个来存储一些数据，比如一个数字、字符串，甚至另一个对象。当我们给那个变量赋值时，我们就是在将该值存储到分配给该变量的内存空间中。

关于你的第二个问题，在Python中，`None`是一个表示值缺失的特殊值。它用于表示一个变量没有值，或者一个函数不返回任何东西。可以把它想象成你存储单元里的一个空盒子——它仍然是一个盒子，但里面什么都没有。当你将一个变量赋值为`None`时，你本质上是为该变量预留了一个内存位置，但没有给它分配任何实际的值。

### 3.7 成员运算符

> 以一种有趣的方式解释Python中成员运算符的概念。

Python中的成员运算符就像秘密侦探，帮助我们调查一个特定的值是否属于某个特定的组。

第一个成员运算符是`in`，它检查一个给定的值是否存在于一个更大的字符串中。这就像问一个舞蹈俱乐部的门卫你的名字是否在宾客名单上。例如：

```
name = "Alice"
another_name = "Bob"
letter = 'A'
print(f"{name} starts with {letter}: ", letter in name)
print(f"{another_name} starts with {letter}: ", letter in another_name)
```

```
Alice starts with A:  True
Bob starts with A:  False
```

在这个例子中，代码检查字母"A"是否是任何名字的第一个字母（假设名字的首字母是大写的）。

第二个成员运算符是`not in`，它检查一个给定的值是否不存在于一个更大的字符串中。这个值可以是一个字母或一串字母。例如：

```
sentence1 = "Java is fun!"
sentence2 = "Java is fun, but Python is really fantastic!"
language = "Python"

print(f"'{language}' is not in '{sentence1}': ", language not in sentence1)
print(f"'{language}' is not in '{sentence2}': ", language not in sentence2)
```

```
'Python' is not in 'Java is fun!':  True
'Python' is not in 'Java is fun, but Python is really fantastic!':  False
```

这些成员运算符在处理字符串和其他数据类型（如列表、集合或字典，这些将在后面的章节中介绍）时特别有用。

### 3.8 幂运算符

> 以一种有趣的方式解释Python中幂运算符的概念。

当然，让我们来谈谈幂运算符！它就像一根能让数字快速增长的魔杖。想象你是一个巫师，你有一根魔杖，可以将任何数字乘以自身任意次。例如，如果你挥动魔杖说“2的3次方”，你会得到2 x 2 x 2 = 8。如果你再挥动一次说“2的4次方”，你会得到2 x 2 x 2 x 2 = 16。Python中的幂运算符工作原理相同——它接受一个数字并将其提升到一个幂（也称为指数）。所以，如果你想在Python中计算2的3次方，你只需写`2**3`，它会给你结果8。你可以使用任何数字作为底数，任何整数作为指数，Python会为你计算结果。这就像拥有一种让数字增长的魔力！

以下是使用幂运算符的一个例子：

```
#### Calculating the area of a square with side length 5
area = 5 ** 2
print(area) # Output: 25
```

在这个例子中，我们使用幂运算符（`**`）将正方形的边长提升到2次方，从而有效地计算其面积。然后将结果存储在变量`area`中，我们将其打印到控制台。

> 当一个表达式有多个操作数时会发生什么？它们的求值顺序是怎样的？

当一个表达式有多个操作数时，它们根据运算符优先级和结合性规则进行求值。优先级较高的运算符先求值，然后是优先级较低的运算符。

如果存在优先级相同的运算符，它们的求值顺序取决于它们的结合性。例如，算术运算符（`+`、`-`、`*`、`/`）具有从左到右的结合性，这意味着操作数从左到右求值。

这里有一个例子来说明这一点：`x = 2 + 3 * 4 / 2`。在这个表达式中，乘法和除法运算符的优先级高于加法运算符。因此，`3 * 4`首先被求值，结果为12。然后，`12 / 2`被求值，结果为6。最后，`2 + 6`被求值，结果为8。因此，`x`的值将是8。

在编写复杂的Python表达式时，了解运算符优先级和结合性的层次结构非常重要，以确保代码按预期运行。这个层次结构决定了在包含多个运算符的表达式中，运算符的求值顺序。

为了帮助我们记住优先级顺序，我们可以使用首字母缩写词PEMDAS，它代表括号（Parentheses）、指数（Exponents）、乘法和除法（Multiplication and Division）、加法和减法（Addition and Subtraction）。这意味着括号内的运算符首先求值，然后是指数，接着是乘法和除法（它们具有相同的优先级，从左到右求值），最后是加法和减法（它们也具有相同的优先级，从左到右求值）。

然而，需要注意的是，我们可以通过使用括号将某些操作分组来改变求值顺序。例如，在表达式`(3 + 4) * 5`中，括号内的加法首先被求值，结果为7，然后乘以5得到最终结果35。相比之下，表达式`3 + 4 * 5`的结果是23。

### 3.9 高级数学运算符

> 如何编程实现更复杂的数学运算，例如平方根、对数等等？

Python提供了一个名为`math`的内置模块，它提供了许多用于执行复杂数学运算的函数。以下是一些例子：

```
#### Import the built-in math module for various mathematical operations
import math
```

### 3.10 动手实践时间！

> 建议一些有趣且信息丰富的编程练习，用于实践算术、比较、逻辑、位运算、成员、指数和数学运算符。⁵⁷

以下是一些用于练习 Python 中各种运算符的编程练习：

1.  **算术运算符：**
    a) 编写一个程序，使用 `*` 运算符进行乘法，使用 `**` 运算符进行指数运算，计算给定半径的圆的面积。
    b) 编写一个程序，使用 `/` 和 `%` 运算符将给定的分钟数转换为小时和分钟。
    c) 编写一个程序，将军事格式的时间转换为民用格式。
    d) 编写一个程序，根据商品价格和增值税百分比计算包含税金的最终价格。
2.  **比较运算符：**
    a) 编写一个程序，使用 `>`、`<` 和 `==` 运算符检查给定数字是正数、负数还是零。
    b) 编写一个程序，使用 `%` 运算符进行取模运算和 `==` 运算符检查给定数字是偶数还是奇数。
    c) 编写一个程序，使用 `%` 和 `AND` 运算符检查给定年份是否为闰年（即能被 4 整除但不能被 100 整除，除非能被 400 整除）。
3.  **逻辑运算符：**
    a) 编写一个程序，根据给定的温度读数，检查其是否在正常人体温度范围内。
    b) 编写一个程序，使用 `AND` 运算符和 `IN` 运算符检查给定句子是否同时包含 "dog" 和 "cat" 这两个单词。
4.  **位运算符：**
    a) 编写一个程序，使用 `>>`、`&` 和 `+=` 运算符，计算给定整数（范围在 [0, 15] 内，即最多四位）的二进制表示中设置为 1 的位数。
    b) 编写一个程序，使用按位异或运算符，翻转给定整数（范围在 [0, 15] 内，以保持二进制表示在 4 位以内）的二进制表示的位。
    c) 编写一个程序，给定一个整数，在不使用算术运算符的情况下，打印出其两倍的值。
    d) 编写一个程序，给定一个偶数整数，在不使用算术运算符的情况下，打印出其一半的值。
5.  **成员运算符：**
    a) 编写一个程序，使用 `NOT`、`OR` 和 `IN` 运算符检查给定名称是否以辅音（非元音）开头。假设名称以大写字母开头。
    b) 编写一个程序，检查用户输入的电子邮件是否满足最低有效标准，包括存在 "at" 符号 (@) 和 "dot com" 后缀。
6.  **指数运算符：**
    a) 编写一个程序，使用 `**` 运算符计算给定数字的立方。
    b) 编写一个程序，使用 `**` 运算符和分数指数计算给定数字的平方根。
7.  **数学运算符：**
    a) 编写一个程序，根据直角三角形的另外两条边的长度，计算其斜边长度。
    b) 编写一个程序，使用 `-` 运算符进行减法、`**` 运算符进行指数运算和 `sqrt()` 数学函数，计算两点 (x1, y1) 和 (x2, y2) 之间的距离。
    c) 编写一个程序，使用 `radians()` 和 `degrees()` 数学函数，将度数转换为弧度，反之亦然。
    d) 编写一个程序，使用 `tan()` 三角函数，根据物体的影子长度和太阳的仰角计算其高度。

> 提出一个有趣且引人入胜的编程问题，用于练习整数的二进制表示。假设你有一个食物菜肴表，列表示用于准备菜肴的成分，最后一列显示将成分列解释为二进制数的位后得到的菜肴整数代码（显示一个包含四道菜和五种成分的表格）。程序应询问菜肴名称和一系列是/否问题以确定菜肴的整数代码，然后打印出包含此信息的表格行（显示程序输出的示例）。58

**问题：菜肴代码解码器**

你有一个食物菜肴表，列表示用于准备菜肴的成分。每道菜根据其成分由一个整数代码唯一标识。你的任务是构建一个程序，询问用户菜肴名称和一系列是/否问题，以根据成分确定菜肴的整数代码。

这是一个包含四道菜和五种成分的示例表：

| 菜肴 | 奶酪 | 生菜 | 番茄 | 洋葱 | 肉类 | 代码 |
| --- | --- | --- | --- | --- | --- | --- |
| 芝士汉堡 | 是 | 是 | 是 | 否 | 是 | 29 |
| 玛格丽特披萨 | 是 | 否 | 是 | 否 | 否 | 20 |
| 凯撒沙拉 | 是 | 是 | 否 | 是 | 是 | 27 |
| 冰淇淋 | 否 | 否 | 否 | 否 | 否 | 0 |

你的程序应提示用户输入菜肴名称，然后询问一系列问题以确定每种成分的存在。根据用户的回答，程序应计算并显示表格的相应行，包括计算出的代码。

示例输出：

```
欢迎使用菜肴代码解码器！

让我们根据成分找出菜肴代码。

请输入菜肴名称：披萨

这道菜含有奶酪吗？(Y/N)：Y
这道菜含有生菜吗？(Y/N)：N
这道菜含有番茄吗？(Y/N)：Y
这道菜含有洋葱吗？(Y/N)：Y
这道菜含有肉类吗？(Y/N)：Y

这道菜的代码是：11

这是你选择的菜肴：
| 菜肴 | 奶酪 | 生菜 | 番茄 | 洋葱 | 肉类 | 代码 |
|----------------|---------|---------|---------|---------|---------|-------|
| 芝士汉堡 | 是 | 是 | 是 | 否 | 是 | 29 |

感谢使用菜肴代码解码器！祝您用餐愉快！
```

你可以尝试向表中添加新菜肴，例如意大利面或煎蛋卷，看看程序如何根据成分准确确定它们的整数代码。这是加强你处理用户输入和使用二进制表示技能的好机会。

享受构建你的菜肴代码解码器吧！

> （注意：你可能需要使用第 2 章中提到的 if/else 语句来处理用户输入并计算整数代码。关于 if/else 语句的更多内容将在第 4 章中介绍。）

## 控制塔 4

> 列出编程中所有的控制结构，并为每种结构提供简要描述。⁵⁹

在编程中，有几种控制结构可以让你控制代码的执行流程。这些控制结构可以分为三大类：分支结构、重复结构和嵌套结构。

1.  **分支结构（条件语句）：**
    -   **If-Else 语句：** 如果某个条件为真，则执行一段代码块。它也可以包含一个可选的 else 语句，以便在条件为假时提供另一段要执行的代码。
    -   **Match-case 语句：** 计算一个表达式，并将其与多个 case 进行匹配，执行与匹配 case 关联的代码块。
2.  **重复结构（循环）：**
    -   **For 循环：** 执行一段代码特定次数的迭代。当迭代次数预先已知时，通常使用此循环。
    -   **While 循环：** 只要指定的条件为真，就重复执行一段代码块。当迭代次数事先未知时，此循环很有用。
    -   **Do-While 循环：** 与 while 循环类似，但它保证在检查条件之前至少执行一次代码块。
3.  **嵌套结构：**
    -   **嵌套条件语句：** 允许你在另一个 if-else 语句中包含一个 if-else 语句。它提供了基于多个条件的更复杂的分支。
    -   **嵌套循环：** 涉及将一个循环放在另一个循环内部。这允许对重复任务进行更精细的控制。

这些控制结构使你能够做出决策、重复操作，并构思更复杂的程序逻辑。通过有效地组合这些结构，你可以创建强大而灵活的程序来满足各种需求。

那么，让我们更仔细地看看每一个。

### 4.1 If/Else 语句

> 以有趣和创造性的方式，用生动的例子解释我在 Python 中需要知道的关于 if/else 语句的一切。⁶⁰

当然！让我们深入探索 Python 中条件语句的精彩世界。

想象你是一名侦探，在一个犯罪频发的城市里破案。你的工作是根据收集到的线索和证据做出决策。这正是 if/else 语句的全部意义——在你的代码中做出决策！

这里有一个有趣的例子：假设你是一名侦探，正在调查一桩神秘的犯罪案件。你有一个嫌疑人，你需要确定他是有罪还是无罪。你可以使用 if/else 语句来帮助你。这个条件语句的一般结构是：

```
if condition:
    # 如果条件为真，则执行的代码
else:
    # 如果条件为假，则执行的代码
```

那么，让我们为这个提议的例子编写代码：

```
#### 要求用户输入他们的名字
suspect = input("Enter your name: ")

#### 检查输入的名字是否与 "Jack the Ripper" 匹配
if suspect == "Jack the Ripper":
    # 如果名字匹配，打印逮捕信息
    print(f"You're under arrest, {suspect}! You're guilty!")
else:
    # 如果名字不匹配，打印表示无罪的信息
    print(f"You're free to go {suspect}! You're innocent!")
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/ykdth9bd

这里有两个不同运行结果的程序：

```
Enter your name: Sherlock Holmes
You're free to go Sherlock Holmes! You're innocent!
```

```
Enter your name: Jack the Ripper
You're under arrest, Jack the Ripper! You're guilty!
```

此外，你还可以使用 if/elif/else 语句来处理超过两种不同的场景。这些场景可以通过使用逻辑运算符组合多个条件来定义。假设你想根据天气判断今天是否适合去海滩。这里有一个例子：

```
#### 设置初始条件
sunny = True
temperature = 22

#### 如果天气晴朗且温度高于 25 度
if sunny and temperature > 25:
    print("It's a perfect day for the beach!")
#### 如果天气晴朗但温度为 25 度或更低
elif sunny and temperature <= 25:
    print("It's a bit chilly, but you can still enjoy the beach!")
#### 如果天气不晴朗
else:
    print("Maybe it's better to stay home today.")
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/362yh7w6

在这段代码中，我们有两个变量：`sunny` 和 `temperature`。让我们逐步分析代码，理解条件是如何评估的以及每个变量的作用：

1.  初始条件设置为 `sunny = True` 和 `temperature = 22`。
2.  第一个条件语句是 `if sunny and temperature > 25`。这个条件检查是否天气晴朗（`sunny == True`）且温度高于 25 度（`temperature > 25`）。如果两个条件都为真，这个代码块内的代码将执行，并打印 "It's a perfect day for the beach!"。
3.  如果第一个条件不满足，程序将移动到下一个条件语句 `elif sunny and temperature <= 25`。这个条件检查是否天气晴朗（`sunny == True`）且温度为 25 度或更低（`temperature <= 25`）。如果两个条件都为真，这个代码块内的代码将执行，并打印 "It's a bit chilly, but you can still enjoy the beach!"。
4.  如果第一个和第二个条件都不满足，程序将移动到 `else` 代码块。这个代码块仅在天气不晴朗（`sunny == False`）时执行。在这种情况下，它将打印 "Maybe it's better to stay home today."。

> 有点冷，但你仍然可以享受海滩！

条件的顺序很重要，因为算法会从上到下逐一评估它们。一旦某个条件为真，相应的代码块就会执行，程序就会退出 `if/elif/else` 结构。这意味着只有一个代码块会被执行，具体取决于哪个条件首先为真。在这个例子中，`temperature` 变量不影响 `else` 代码块的执行，因为算法流程只有在涉及 `sunny` 变量的先前 `if` 和 `elif` 条件都不满足时才会到达这一点，即当 `sunny == False` 时。因此，`else` 代码块将在天气不晴朗时执行，无论 `temperature` 变量的值如何。

记住，`if/else` 语句可以处理各种条件，并允许你的程序根据这些条件做出不同的决策。它们就像你在游戏中做出的选择，决定了最终的结果。

所以，无论你是在解谜、计划海滩旅行，还是创建令人兴奋的程序，Python 中的 `if/else` 语句都是你在算法中做出决策的可靠工具。

> 关于 Python 中的条件语句，我还需要知道什么吗？⁶¹

是的，关于 Python 中的条件语句，还有几件事需要了解：

-   **嵌套条件语句**：你可以在条件语句中嵌套条件语句，以处理更复杂的场景。这被称为嵌套条件语句。在 `if` 或 `elif` 代码块内部，你可以有另一个 `if` 语句，以使用额外的标准进一步细化条件。
    *（注：我们将在本章末尾更详细地介绍嵌套结构。）*

-   **链式条件语句**：在某些情况下，你可能有多个重叠的条件，这意味着算法可能会根据变量值执行多个 `if` 代码块。链式条件语句的语法如下：

```
if condition1:
    # 代码块
if condition2:
    # 代码块
if condition3:
    # 代码块
```

在这种情况下，每个 `if` 语句将被独立评估，并且当它们的条件为 `True` 时，它们各自的代码块将执行。

这是一个链式条件语句的例子，其中条件可能重叠，导致多个 `if` 代码块执行：

```
#### 提示用户输入他们的年龄
age = int(input("How old are you? "))

#### 使用链式条件语句检查年龄范围
if age > 13:
    print("Congratulations, you've survived your childhood!")
if age > 18:
    print("You've made it through the rollercoaster of teenage years!")
if age > 35:
    print("You're now a fully-fledged adult, and bills are your new best friends!")
if age >= 65:
    print("Welcome to the exclusive club of senior citizens! Discounts await!")
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/2s42xwnc

在这段代码中，条件并非互斥，每个代码块都会在满足相应年龄条件时执行。例如，如果用户输入年龄为15，程序将打印"恭喜，你已度过童年！"。如果用户输入年龄为25，程序将同时打印"恭喜，你已度过童年！"和"你已度过青少年时期的过山车！"。让我们看看当用户输入年龄为40时会发生什么：

```
How old are you? 40
Congratulations, you've survived your childhood!
You've made it through the rollercoaster of teenage years!
You're now a fully-fledged adult, and bills are your new best friends!
```

如你所见，这些输出反映了用户根据其年龄所经历的阶段，允许多个条件同时为真。

▶ **短路求值**：Python在条件语句中使用短路求值。这意味着如果条件的结果可以根据条件的第一部分确定，则不会评估第二部分。例如，在`and`条件中，如果第一个操作数为`False`，则不会评估第二个操作数，因为整体结果将始终为`False`。

▶ **三元运算符**：Python还提供了一种编写简单条件表达式的紧凑方式，称为三元运算符。它允许你评估一个条件，并在条件为真时返回一个值，在条件为假时返回另一个值。语法如下：`value = true_value if condition else false_value`。示例：

```
#### Prompt the user for the speed of their vehicle
speed = int(input("Officer: What was the speed of your vehicle in mph? "))

#### Use the ternary operator to determine the response in the officer's message
response = "speeding ticket, sorry" if speed > 70 else "high, five!"
print(f"Officer: Alright, I may have to issue you a...{response}. Drive safe!")
```

在PythonTutor上可视化此代码的逐步执行：https://tinyurl.com/e6b9v554

在这段代码中，打印语句将三元运算符的结果融入警官的回复中，如果速度超过70英里/小时，则生成一条带有幽默感的"超速罚单"消息；如果速度在限速内，则生成一条俏皮的"击掌"消息。该消息还鼓励安全驾驶：

```
Officer: What was the speed of your vehicle in mph? 45
Officer: Alright, I may have to issue you a... high, five!. Drive safe!
```

```
Officer: What was the speed of your vehicle in mph? 85
Officer: Alright, I may have to issue you a... speeding ticket, sorry. Drive safe!
```

因此，上述方面是在使用Python条件语句时需要牢记的额外考虑因素。清晰理解这些概念将使你在处理涉及复杂决策的场景时，能够编写出更灵活、更高效的代码。

### 4.2 Match-case语句

> 现在让我们来谈谈Python中的match/case语句。请用有趣且富有创意的方式，结合生动的例子，解释我需要知道的一切。⁶²

从Python 3.10开始，`match/case`语句作为一项名为"结构化模式匹配"的新特性被引入。它提供了一种强大而简洁的方式来匹配、提取值，并根据模式决定情况或分支。

Python中`match/case`语句的基本语法如下：

```
match expression:
    case value1:
        # Code to execute if expression matches value1
    case value2:
        # Code to execute if expression matches value2
    ...
    case valueN:
        # Code to execute if expression matches valueN
    case _:
        # Code to execute if no cases match
```

以下是语法的分解：

- **expression**：其值将与各个case进行匹配的表达式。
- **value1, value2, ..., valueN**：表达式可能匹配的值。这些可以是常量、变量，甚至是模式。
- **_**：通配符case，匹配任何未在前面case中明确列出的值。

当表达式匹配相应的值时，将执行每个case块内的代码。如果多个case匹配，只执行第一个匹配case的代码。

`match/case`语句提供了一种简洁的方式来处理基于表达式值的多种情况，使代码更具可读性，并消除了对长链`if/elif/else`语句的需求。

请记住，`match/case`语句是在Python 3.10中引入的，因此请确保你安装了相应的版本才能使用此功能。

让我们用一个有趣的披萨订购示例来探索`match/case`语句。想象你是一个披萨爱好者，你想订购一个有不同配料的披萨。那么，让我们看看如何使用`match/case`语句来处理这种情况：

```
pizza = input("What pizza would you like today? (veggie/meat/hawaiian)")

match pizza.lower():
    case "veggie":
        toppings = "Mushrooms, olives, and peppers"
    case "meat":
        toppings = "Ground beef, sausage, and pepperoni"
    case "hawaiian":
        toppings = "Ham, pineapple, and extra cheese"
    case _:
        toppings = "Tomato and cheese only"

print(f"You ordered a {pizza} pizza with toppings: {toppings}")
```

在这个例子中，我们首先询问用户想订购什么类型的披萨。然后使用`match/case`语句确定相应的配料。`match`块中的每个`case`检查披萨名称是否与指定的值之一匹配。如果找到匹配项，则将相应的配料分配给`toppings`变量。如果没有case与披萨匹配，则触发通配符case"_"，表示基本的披萨配料：

```
What pizza would you like today? (veggie/meat/hawaiian) Hawaiian
You ordered a Hawaiian pizza with toppings: Ham, pineapple, and extra cheese
```

```
What pizza would you like today? (veggie/meat/hawaiian) surprise me!
You ordered a surprise me! pizza with toppings: Tomato and cheese only
```

使用`match/case`语句，你可以优雅地处理基于被匹配值的不同情况。它提高了可读性，并减少了对复杂`if/elif/else`结构的需求。

> 好的。在match语句中，我看到你使用了"lower()"命令。我每次编写match/case语句时都必须放上它吗？⁶³

不，`match`语句中使用`lower()`命令是披萨配料示例特有的。它用于将用户输入转换为小写，以便匹配不区分大小写。这意味着无论用户输入"veggie"、"VEGGIE"还是"VeGGie"，都将被视为匹配。

通常，你不必在每个`match/case`语句中都使用`lower()`。只有当你想要执行不区分大小写的匹配时才需要它。如果输入值的大小写无关紧要，或者你想要区分大小写的匹配，你可以省略`lower()`命令。

### 4.3 For循环语句

> 请提供for循环的简要技术定义。⁶⁴

当然！for循环是一种编程结构，它允许我们为特定次数或为集合中的每个元素重复执行一段代码块。它遵循以下通用语法：

```
for variable in iterable:
    # Code block to be executed
```

在此语法中：

- **variable**：是一个变量，在循环的每次迭代（重复）中，它会获取**iterable**中每个元素的值。
- **iterable**：表示一个元素序列或集合，例如范围、列表或字符串。
- **code block**：是跟随在'for'语句下缩进的代码，由一组需要重复执行的指令组成。

在循环的每次迭代中，变量获取iterable中下一个元素的值，并执行代码块。此过程持续进行，直到iterable中的所有元素都被处理完毕。

**for**循环在我们预先知道希望代码块重复的次数，或者我们想要遍历一个项目集合时特别有用。它简化了重复性任务，并允许我们高效地执行操作，而无需编写冗余代码。

> 现在让我们用有趣且富有创意的方式，结合生动的例子来看看for循环的实际应用。⁶⁵

当然！让我们通过一些有趣的例子来探索Python中**for**循环语句的世界。

1. *轻松计数*。**for**循环允许你毫不费力地在指定范围内计数。例如，要从1数到10，你可以使用**range()**函数：

```
#### range(1, 11) generates a sequence from 1 to 11-1, i.e from 1 to 10
for number in range(1, 11):
    print(number)
```

在PythonTutor上可视化此代码的逐步执行：https://tinyurl.com/pcvbud98

这段代码将迭代打印从1到10的数字，使计数变得轻而易举。

### 4.4 While 循环语句

> 请简要提供 while 循环的技术定义。⁶⁶

`while` 循环是编程中的一种控制流语句，它允许你在指定条件为真时，重复执行一段代码块。它提供了一种创建循环的方式，这种循环基于条件的求值结果进行动态迭代，而不是基于预设的迭代次数。`while` 循环包含一个在每次迭代前检查的条件，只要该条件保持为真，循环内的代码块就会被执行。循环会持续进行，直到条件变为 `False`，此时程序退出循环并继续执行后续指令。

`while` 循环的语法如下：

```
while condition:
    # 要执行的代码块
```

在此语法中，**condition**（条件）是一个在每次迭代前求值的布尔表达式。只要 **condition** 为真，**code block**（代码块）就会被执行；如果为假，则退出循环。在 **code block** 内部，你可以执行任何所需的操作或计算。**code block** 执行完毕后，程序会返回到循环的开头，重新评估条件以决定是继续循环还是退出。

确保 **condition** 最终会变为假非常重要，以避免无限循环，即循环无限期地持续执行而不停止。如果 **condition** 永远不会变为假，循环将无限重复，导致程序挂起或崩溃。为防止这种情况，关键在于设计 **condition** 时要确保其能够终止。这可以通过在循环内引入更新或修改 **condition** 的变量或语句来实现，确保其最终求值为假并退出循环。

> 现在，让我们以一种有趣且富有创意的方式，通过生动的例子来看看 while 循环的实际应用。⁶⁷

当然！让我们通过一些有趣的例子来探索 `while` 循环：

1.  *数羊*。想象一下，你试图入睡，但似乎无法入眠。让我们编写一个程序来数羊，直到你最终睡着。代码如下：

```
#### 初始化变量 sheep 为 0
sheep = 0

#### 询问用户是否睡着
asleep = input("Are you asleep yet (yes/no)? ")

#### 只要用户未睡着，就继续循环
while asleep.lower() != "yes":
    sheep += 1
    print(f"Counting sheep #{sheep}: Baaa...\n")
    asleep = input("Are you asleep yet (yes/no)? ")

#### 循环终止后，确认用户已睡着
print("You've fallen asleep! Sweet dreams!")
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/4mp2ty8n

在此代码中，我们模拟数羊以帮助用户入睡。程序使用 `input()` 函数询问用户的睡眠状态。只要用户的回答不是 "yes"，`while` 循环就会继续。在循环内部，我们将羊的数量加 1 并打印一条消息，帮助用户想象一只羊跳过栅栏。然后，我们再次询问用户的睡眠状态。一旦用户回答 "yes"，while 循环的条件变为 False，程序退出循环。最后，我们打印一条消息表示用户已经睡着。

需要注意的是，在这个例子中，我们事先不知道循环会重复多少次。循环会持续进行，直到用户回答 "yes"，循环迭代的次数取决于用户的输入。

```
Are you asleep yet (yes/no)? no
Counting sheep #1: Baaa...

Are you asleep yet (yes/no)? no
Counting sheep #2: Baaa...

Are you asleep yet (yes/no)? no
Counting sheep #3: Baaa...

Are you asleep yet (yes/no)? yes
You've fallen asleep! Sweet dreams!
```

2.  *解锁宝箱*。想象自己是一个寻宝者，试图打开一个神秘的宝箱。不幸的是，宝箱是锁着的，你需要不断猜测，直到找到打开它的秘密代码。让我们编写一个程序来模拟这次寻宝：

```
#### 定义一个秘密单词并生成秘密代码
secret_word = "OpenSesame"
secret_code = secret_word.swapcase()

#### 提示用户输入他们的猜测
guess = input("Enter the secret code: ")

#### 只要猜测不正确，就继续循环
while guess != secret_code:
    print("Wrong code! Try again.\n")
    guess = input("Enter the secret code: ")

#### 打印宝箱已打开的消息
print("Congratulations! You've unlocked the treasure chest!")
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/23dudzsz

在此代码中，我们模拟了一个需要正确猜测才能解锁宝箱的秘密代码。`secret_word` 被定义为 "OpenSesame"。我们使用 `swapcase()` 方法交换 `secret_word` 中字符的大小写来生成 `secret_code`。

程序使用 `input()` 函数提示用户输入他们的猜测。只要猜测不等于 `secret_code`，`while` 循环就会继续。在循环内部，我们打印一条消息表示 `guess` 不正确，并再次提示用户输入他们的猜测。一旦用户输入了正确的 `secret_code`，循环的条件变为 `False`，程序退出循环。最后，我们打印一条消息祝贺用户解锁了宝箱。

```
Enter the secret code: OpenSesame
Wrong code! Try again.

Enter the secret code: opensesame
Wrong code! Try again.

Enter the secret code: oPENsESAME
Congratulations! You've unlocked the treasure chest!
```

这些有趣的例子展示了 while 循环如何用于创建交互式和引人入胜的程序。通过使用创造性的场景，我们可以让编程变得更有趣、更愉快。

> 在“数羊”的例子中，你问了用户两次他们是否睡着了。这难道不是多余的吗？有没有办法在不重复问同一个问题的情况下编写循环？⁶⁸

你说得对，在“数羊”的例子中问用户两次他们是否睡着确实是多余的。我们可以通过使用 `while True` 循环和条件 `break` 语句来简化循环，避免重复问同一个问题。以下是解决此问题的更新版代码：

```
sheep = 0

while True:
    asleep = input("Are you asleep yet (yes/no)? ")
    if asleep == "yes":
        break
    sheep += 1
    print(f"Counting sheep #{sheep}: Baaa...")

print("You've fallen asleep! Sweet dreams!")
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/3vrcnn2f

在此修订后的代码中，`while True` 循环将无限期地持续运行，直到遇到 `break` 语句。在循环内部，我们使用 `input()` 函数提示用户输入其睡眠状态。如果用户回答“yes”，我们跳出循环并继续执行循环后的下一条语句。否则，如果用户回答“no”，我们将 `sheep` 计数加 1，并打印一条消息以可视化一只羊跳过栅栏。

通过这种方法，我们消除了冗余的问题，并实现了在整个代码中仅询问用户一次是否在睡觉的预期行为。

> 关于 Python 中的 for 或 while 循环，我还需要了解什么吗？⁶⁹

以下是关于 Python 中 for 和 while 循环需要记住的几个要点：

- **for 循环：**
  - `range()` 函数通常用于 for 循环中，以生成一个可以迭代的数字序列。
  - `break` 语句可用于在完成所有迭代之前提前退出 for 循环。
  - `continue` 语句可用于跳过当前迭代并继续进行循环的下一次迭代。
  - 你可以遍历 Python 中的各种数据结构，包括字符串、列表、元组和字典。
    *（注：更多关于这些结构的内容将在下一章介绍）*

- **while 循环：**
  - while 循环中的条件在每次迭代前都会被评估，只要条件保持为真，循环就会继续。
  - 确保条件最终变为假以避免无限循环非常重要，因为无限循环可能导致程序无限期运行。
  - `break` 语句可用于根据特定条件提前退出 while 循环。
  - `continue` 语句可用于跳过当前迭代并继续进行循环的下一次迭代。
  - 当你事先不知道循环需要迭代多少次时，`while` 循环非常有用，因为迭代次数取决于被评估的条件。

理解如何有效使用循环可以极大地增强你在 Python 中迭代数据、执行重复任务和解决复杂问题的能力。测试和调试你的循环以确保它们按预期运行并正确处理不同场景始终是一个好习惯。

### 4.5 嵌套控制结构

> 什么是嵌套控制结构，为什么它很有用？⁷⁰

嵌套控制结构是放置在另一个控制结构内部的控制结构（例如 `if` 语句、`for` 循环或 `while` 循环）。它允许在程序中进行多级分支或循环。

嵌套控制结构是编程中的强大工具，允许处理复杂逻辑和执行高级任务。它们能够创建复杂的决策过程和迭代操作，为程序提供灵活性和适应性。通过嵌套控制结构，你可以设计能够响应多个条件、执行具有不同复杂度的重复任务并实现复杂算法的代码。这种动态方法使程序更高效，并能够解决复杂问题，因为它们可以适应变化的条件，基于多个因素做出决策，并在不同深度级别执行迭代操作。

然而，重要的是要谨慎使用嵌套控制结构并保持代码的可读性。随着嵌套深度的增加，代码可能变得更难理解和调试。因此，在利用嵌套控制结构处理复杂场景与保持代码可维护性和可理解性之间取得平衡至关重要。

> 现在让我们深入探讨 Python 中的嵌套控制结构。向我展示如何使用嵌套条件语句实现多级分支，包括嵌套的双重 for 循环、双重 while 循环以及混合的 while/for 或 for/while 循环，以及循环内条件语句和条件语句内循环的组合。使用超级英雄和漫画中的例子，以富有创意和趣味性的方式进行解释。⁷¹

当然！让我们进入超级英雄的精彩世界，探索 Python 中嵌套控制结构的概念。

1. *超级英雄 vs 超级反派*。这是一个示例程序，它要求用户选择一个超级英雄和一个超级反派，然后使用两级嵌套条件语句来决定谁打败谁。

在这个例子中，嵌套条件语句允许你处理超级英雄和超级反派选择的各种组合。每个嵌套块检查所选的超级英雄和超级反派，并根据组合打印相应的“谁打败谁”的消息。如果所选组合与任何嵌套条件都不匹配，它会显示适当的错误消息。

让我们看看代码：

```python
#### Get inputs
superhero = input("Choose a superhero: ")
supervillain = input("Choose a supervillain: ")

#### Check superhero/supervillain combination
if superhero == "Superman":
    if supervillain == "Lex Luthor":
        print("Superman beats Lex Luthor!")
    elif supervillain == "Doomsday":
        print("Doomsday beats Superman!")
    else:
        print("Invalid supervillain choice!")
elif superhero == "Batman":
    if supervillain == "Joker":
        print("Batman beats Joker!")
    elif supervillain == "Bane":
        print("Bane beats Batman!")
    else:
        print("Invalid supervillain choice!")
elif superhero == "Spider-Man":
    if supervillain == "Green Goblin":
        print("Spider-Man beats Green Goblin!")
    elif supervillain == "Venom":
        print("Venom beats Spider-Man!")
    else:
        print("Invalid supervillain choice!")
else:
    print("Invalid superhero choice!")
```

在 PythonTutor 上可视化此代码的逐步执行：https://tinyurl.com/yesc8st4

以下是此程序的一些输出示例：

```
Choose a superhero: Batman
Choose a supervillain: Joker
Batman beats Joker!
```

```
Choose a superhero: Spider-Man
Choose a supervillain: Venom
Venom beats Spider-Man!
```

2. *超级英雄训练课程*。现在让我们使用超级英雄训练课程的场景来看看嵌套的 `for` 循环：

```python
import time
num_sessions = int(input("Enter the number of training sessions: "))
session_duration = int(input("Enter the duration of each training session (in seconds): "))

for session in range(1, num_sessions + 1):
    print(f"\nTraining Session {session}:")
    for second in range(1, session_duration + 1):
        print(f"Seconds elapsed: {second}. Training in progress...")
        time.sleep(1)  # Pause for one second
    print("Session complete. Rest 5 seconds and prepare for the next session...")
    time.sleep(5) # Pause for five seconds

print("\nWell done! See you soon for more training!")
```

在 PythonTutor 上可视化此代码的逐步执行：https://tinyurl.com/5yhkw5wd

在这个例子中，我们使用嵌套循环来模拟多个具有特定持续时间的训练课程。外层循环遍历训练课程，而内层循环遍历每节课的持续时间。它打印课程编号并显示每秒的进度。完成课程后，它打印一条消息表示课程完成，然后为下一节课重复此过程。

注意我们导入了 time 模块，该模块提供了 `sleep()` 函数，用于将程序执行暂停指定的秒数。我们在内层循环中使用它，在每分钟的训练之间创建一秒钟的暂停。以下是此程序的输出示例：

```
Enter the number of training sessions: 2
Enter the duration of each training session (in seconds): 2

Training Session 1:
Seconds elapsed: 1. Training in progress...
Seconds elapsed: 2. Training in progress...
Session complete. Rest 5 seconds and prepare for the next session...

Training Session 2:
Seconds elapsed: 1. Training in progress...
Seconds elapsed: 2. Training in progress...
Session complete. Rest 5 seconds and prepare for the next session...

Well done! See you soon for more training!
```

#### 3. *超级英雄欢呼*：你可以使用双重 `while` 循环来为一系列超级英雄重复一组动作。让我们探索一个例子，为不同的超级英雄欢呼：

```python
import random
#### 外层循环持续运行，直到输入 "exit"
while True:
    superhero = input("\nEnter the name of a superhero (or 'exit' to quit): ")
    if superhero == "exit":
        break
    # 使用 randint() 生成随机数量的欢呼
    hoorays = random.randint(1, 10)
    # 内层循环在欢呼次数耗尽前持续运行
    while hoorays > 0:
        print(f"Hip hip hooray, {superhero}!")  # 打印欢呼信息
        hoorays -= 1  # 减少欢呼次数
print("\nBye!")
```

在 PythonTutor 上可视化此代码的逐步执行：https://tinyurl.com/yc6pryxh

在此代码中，`random.randint()` 函数用于为每个超级英雄生成随机数量的欢呼。外层 while 循环允许用户输入超级英雄的名字，直到输入 "exit"，而内层 while 循环控制为每个超级英雄打印的欢呼次数。运行此程序，你可以享受为不同超级英雄欢呼的乐趣，每次欢呼的次数都是随机的。请注意，在两个循环中，我们事先都不知道重复的次数。以下是此程序的输出示例：

```
Enter the name of a superhero (or 'exit' to quit): Wonder Woman
Hip hip hooray, Wonder Woman!
Hip hip hooray, Wonder Woman!
Hip hip hooray, Wonder Woman!
Hip hip hooray, Wonder Woman!
Hip hip hooray, Wonder Woman!
Hip hip hooray, Wonder Woman!
Hip hip hooray, Wonder Woman!

Enter the name of a superhero (or 'exit' to quit): Superman
Hip hip hooray, Superman!
Hip hip hooray, Superman!

Enter the name of a superhero (or 'exit' to quit): exit

Bye!
```

#### 4. *大逃杀*。结合循环和条件结构可以让你编写更复杂的逻辑，例如超级英雄大逃杀。在大逃杀程序中，用户从钢铁侠、美国队长或黑寡妇中输入两个英雄。程序为每个英雄分配 1 到 100 之间的随机战斗力，并模拟一场战斗，英雄们轮流攻击对方，每次攻击使对方的战斗力减少最多 10 点。战斗持续进行，直到一个英雄的战斗力达到或低于 0。程序允许用户在想要继续时重复战斗：

```python
import random

heroes = "iron-man/captain america/black widow"
while True:
    hero1 = input("\nEnter the name of the first hero (or 'exit' to quit): ")
    if hero1 == "exit":
        break

    hero2 = input("Enter the name of the second hero (or 'exit' to quit): ")
    if hero2 == "exit":
        break

    if hero1.lower() not in heroes or hero2.lower() not in heroes:
        print('Invalid hero names. Only "Iron-man", "Captain America" or "Black Widow" are allowed. Please try again.')
        continue

    power1 = random.randint(1, 100)
    power2 = random.randint(1, 100)

    print(f"\nLet the battle begin between {hero1} (power level: {power1}) and {hero2} (power level: {power2})!")

    while power1 > 0 and power2 > 0:
        hit1 = random.randint(1, 10)
        hit2 = random.randint(1, 10)
        power1 -= hit2
        power2 -= hit1

        print(f"\n{hero1} hits {hero2} with power {hit1}! {hero2}'s power level: {power2}")
        print(f"{hero2} counters and hits {hero1} with power {hit2}! {hero1}'s power level: {power1}")

    if power1 <= 0 and power2 <= 0:
        print("\nIt's a draw! Both heroes are knocked out.")
    elif power1 <= 0:
        print(f"\n{hero2} is the winner!")
    elif power2 <= 0:
        print(f"\n{hero1} is the winner!")

print("\nThank you for playing Superhero Battle Royale. See you next time!")
```

在 PythonTutor 上可视化此代码的逐步执行：https://tinyurl.com/2p8z9yap

观察此代码中，嵌套循环用于控制战斗的进程和战斗之间的重复。外层循环允许用户继续或退出程序，而内层循环模拟战斗本身，英雄们轮流攻击并减少对方的战斗力。嵌套条件语句用于验证用户输入、确定战斗的胜者/败者以及控制程序的终止。它们确保当用户输入 "exit" 时程序结束，并确定判断战斗结果的逻辑。以下是此程序的输出示例：

```
Enter the name of the first hero (or 'exit' to quit): Black Widow
Enter the name of the second hero (or 'exit' to quit): Captain America

Let the battle begin between Black Widow (power level: 95) and Captain America (power level: 72)!

Black Widow hits Captain America with power 9! Captain America's power level: 63
Captain America counters and hits Black Widow with power 8! Black Widow's power level: 87

Black Widow hits Captain America with power 5! Captain America's power level: 58
Captain America counters and hits Black Widow with power 8! Black Widow's power level: 79

Black Widow hits Captain America with power 8! Captain America's power level: 50
Captain America counters and hits Black Widow with power 7! Black Widow's power level: 72

Black Widow hits Captain America with power 10! Captain America's power level: 40
Captain America counters and hits Black Widow with power 7! Black Widow's power level: 65

Black Widow hits Captain America with power 6! Captain America's power level: 34
Captain America counters and hits Black Widow with power 5! Black Widow's power level: 60

Black Widow hits Captain America with power 4! Captain America's power level: 30
Captain America counters and hits Black Widow with power 5! Black Widow's power level: 55

Black Widow hits Captain America with power 3! Captain America's power level: 27
Captain America counters and hits Black Widow with power 9! Black Widow's power level: 46

Black Widow hits Captain America with power 9! Captain America's power level: 18
Captain America counters and hits Black Widow with power 3! Black Widow's power level: 43

Black Widow hits Captain America with power 8! Captain America's power level: 10
Captain America counters and hits Black Widow with power 5! Black Widow's power level: 38

Black Widow hits Captain America with power 7! Captain America's power level: 3
Captain America counters and hits Black Widow with power 10! Black Widow's power level: 28

Black Widow hits Captain America with power 3! Captain America's power level: 0
Captain America counters and hits Black Widow with power 10! Black Widow's power level: 18

Black Widow is the winner!

Enter the name of the first hero (or 'exit' to quit): exit
Thank you for playing Superhero Battle Royale. See you next time!
```

### 4.6 动手实践时间！

> 建议一些有趣且引人入胜的编码练习，用于练习 if/else、if/elif/else 和 match/case 语句，以及三元运算符，包括问题描述和预期输出示例。⁷²

1.  **表情符号翻译器：** 编写一个程序，将给定的字符表情符号翻译成其对应的含义。使用 `match/case` 语句来确定含义。

    示例：

    ```
    输入: ":)"
    输出: "微笑"
    ```

2.  **成绩计算器：** 创建一个程序，根据给定的数值成绩计算并显示字母等级。使用 `if/elif/else` 语句分配适当的字母等级。

    示例：

    ```
    输入: 85
    输出: B
    ```

3.  **披萨订单：** 编写一个程序，获取用户输入的披萨尺寸和配料，并计算总成本。使用 `if/elif/else` 语句和 `in` 运算符根据尺寸和配料确定成本。

    示例：

    ```
    输入: 尺寸 - 中号, 配料 - 意大利辣香肠, 蘑菇
    输出: 总成本: $12.50
    ```

4.  **石头、剪刀、布游戏：** 实现一个简单的基于文本的石头、剪刀、布游戏。使用 `match/case` 语句根据玩家的选择确定获胜者。

    示例：

    ```
    输入: 玩家 1 - 石头, 玩家 2 - 剪刀
    输出: 玩家 1 获胜！
    ```

5.  **天气着装顾问：** 创建一个程序，根据天气状况建议用户穿什么衣服。使用 `match/case` 语句提供适当的着装建议。

示例：

```
输入：天气 - 晴，温度 - 28°C
输出：今天晴朗！穿T恤和短裤吧。
```

6.  **年龄段音乐推荐器**：编写一个程序，根据年龄将人分类到不同的年龄段，并推荐相应的音乐乐队。使用 `if/elif/else` 语句来划分年龄段。

示例：

```
输入：年龄 - 45
输出：收听以下乐队的音乐：Nirvana, R.E.M
```

7.  **年龄比较**：创建一个程序，比较三个年龄以确定谁最年长、谁最年幼。使用 `if/elif/else` 语句进行比较。

示例：

```
输入：年龄 - 10, 5, 8
输出：最年长：10，最年幼：5
```

这些练习提供了实际场景，可以在其中应用 `if/else`、`if/elif/else`、`match/case` 语句以及三元运算符。它们有助于加深对编程中条件语句和决策过程的理解。

> 提供一些有趣且引人入胜的编码练习，用于练习 `for` 和 `while` 循环，包括问题描述和预期输出示例。⁷³

1.  **倒计时器**：创建一个程序，接受一个输入数字，并从该数字倒数到一，每个数字打印在新行上，每个数字之间暂停一秒。

示例：

```
输入：5
输出：
5（等待一秒...）
4（等待一秒...）
3（等待一秒...）
2（等待一秒...）
1（等待一秒...）
完成！
```

2.  **重复表**：创建一个程序，为给定数字生成重复表。程序应显示从1到10的表格。

示例：

```
输入：7
输出：
7 x 1 = 7
7 x 2 = 77
7 x 3 = 777
...
7 x 10 = 7777777777
```

3.  **阶乘计算器**：编写一个程序，使用 `while` 循环计算给定数字的阶乘。一个数字的阶乘是所有小于或等于该数字的正整数的乘积。程序应显示整个乘法序列。

示例：

```
输入：5
输出：5! = 5 x 4 x 3 x 2 x 1 = 120
```

4.  **猜数字游戏**：创建一个程序，生成一个1到100之间的随机数。用户应猜测该数字，程序应提供反馈（更高或更低），直到猜中正确数字。使用嵌套的 `while/if` 语句，并显示一条消息，包含所用的尝试次数。

示例：

```
输出：
猜一个1到100之间的数字：50
太高了！
猜一个1到100之间的数字：25
太低了！
猜一个1到100之间的数字：40
恭喜！你在3次尝试中猜中了数字。
```

5.  **数字之和**：编写一个程序，使用 `while` 循环计算给定数字的各位数字之和。

示例：

```
输入：1234
输出：10（因为 1 + 2 + 3 + 4 = 10）
```

6.  **石头、剪刀、布 vs 电脑（三局两胜）**：实现一个基于文本的三局两胜制石头、剪刀、布游戏（更准确地说，是先赢两局者胜，因为平局可以无限次）。在循环中使用嵌套的 `match/case` 语句和 `break` 子句，根据玩家在整体运行中的选择来决定获胜者。

示例：

```
输出：
请做出选择：石头。
电脑出：剪刀
结果：玩家1获胜！

请做出选择：剪刀。
电脑出：剪刀
结果：平局！

请做出选择：布。
电脑出：石头
结果：玩家1获胜！

获胜者：玩家1是最终赢家！
```

7.  **猜测用户年龄**：创建一个程序，通过询问一系列是/否问题来猜测用户的年龄。程序应通过每个问题缩小可能的年龄范围，直到达到正确的年龄。程序应根据用户对问题的回答做出有根据的猜测。

示例：

```
输出：
你是否大于50岁（是/否）：否
你是否大于25岁（是/否）：是
你是否大于37岁（是/否）：否
你是否大于31岁（是/否）：是
你是否大于34岁（是/否）：否
你是否大于32岁（是/否）：是
你是否大于33岁（是/否）：是

我知道了！你34岁！
```

> 提供一些有趣且引人入胜的编码练习，用于练习嵌套循环结构，包括问题描述和预期输出示例。⁷⁴

1.  **质数**：编写一个程序，使用嵌套的 `while/for` 循环生成给定限制内的质数。质数是只能被1和自身整除的数字。

示例：

```
输入：20
输出：2, 3, 5, 7, 11, 13, 17, 19
```

2.  **图案打印**：创建一个程序，使用嵌套循环打印各种图案。例如，你可以打印三角形、正方形甚至菱形图案。使用嵌套循环来控制行数和列数。

示例：

```
输出：
三角形图案：
*
* *
* * *
* * * *
* * * * *

正方形图案：
* * * * *
* * * * *
* * * * *
* * * * *
* * * * *

菱形图案：
    *
   * *
  * * * *
 * * * * *
* * * * * *
 * * * * *
  * * * *
   * *
    *
```

3.  **乘法表矩阵**：编写一个程序，生成从1到10的乘法表矩阵。使用嵌套循环遍历行和列并计算乘积。

示例：

```
输出：
乘法表矩阵：
1  2  3  4  5  6  7  8  9  10
2  4  6  8  10 12 14 16 18 20
3  6  9  12 15 18 21 24 27 30
...
10 20 30 40 50 60 70 80 90 100
```

4.  **成绩计算器**：创建一个程序，计算一个班级的平均成绩。提示用户输入学生人数和科目数量。使用嵌套循环输入和计算成绩，然后显示平均成绩。

示例：

```
输出：
输入学生人数：3
输入科目数量：4

输入学生1的成绩：
科目1：85
科目2：90
科目3：80
科目4：95

输入学生2的成绩：
科目1：75
科目2：70
科目3：85
科目4：80

输入学生3的成绩：
科目1：95
科目2：90
科目3：92
科目4：88

平均成绩：85.83
```

5.  **字母竞赛**：创建一个程序，模拟两个用户定义的字母在连续5步中的竞赛。每个参赛者在每一步可以向右移动最多5个随机步数。程序应显示每一步后字母的位置，并在最后一步结束时使用三元运算符确定获胜者。你可以使用嵌套循环分别控制竞赛步数和参赛者步数。

示例：

```
输入：A, Z
输出：
[第1步]
..A
....Z

[第2步]
......A
.....Z

[第3步]
.........A
..........Z

[第4步]
...........A
............Z

[第5步]
..............A
...............Z

平局！
```

6.  **FizzBuzz游戏**：编写一个程序，打印从1到100的数字。对于3的倍数，打印"Fizz"代替数字。对于5的倍数，打印"Buzz"。对于同时是3和5的倍数的数字，打印"FizzBuzz"。使用嵌套的 `for/if/else` 结构来检查条件。

示例：

```
输出：
1
2
Fizz
4
Buzz
Fizz
7
8
Fizz
Buzz
11
Fizz
13
14
FizzBuzz
```

> 提出编写一个基于控制台的计算器程序的问题，该程序接受两个数字和一个从菜单（用边框装饰）中选择的操作，计算并显示结果，并询问用户是否要继续。包括预期输出的示例。⁷⁵

### 基于控制台的科学计算器：

编写一个基于控制台的计算器程序，允许用户执行算术运算。计算器应提供一个菜单，包含以下操作选项：

1.  加法 (+)：将两个数字相加。
2.  减法 (-)：用第一个数字减去第二个数字。
3.  乘法 (*)：将两个数字相乘。
4.  除法 (/)：用第一个数字除以第二个数字。
5.  幂运算 (^)：将第一个数字提升到第二个数字的幂。
6.  平方根 (sqrt)：计算一个数字的平方根。
7.  对数 (log)：计算一个数字的以10为底的对数。

示例输出：

```
***********************************
*         计算器菜单               *
***********************************
*  1. 加法                        *
*  2. 减法                        *
*  3. 乘法                        *
*  4. 除法                        *
*  5. 幂运算                      *
*  6. 平方根                      *
*  7. 对数                        *
*  8. 退出                        *
***********************************

选择操作 (1-8)：3

输入第一个数字：5
输入第二个数字：7

结果：5 * 7 = 35

***********************************
*         计算器菜单               *
***********************************
*  1. 加法                        *
*  2. 减法                        *
*  3. 乘法                        *
*  4. 除法                        *
*  5. 幂运算                      *
*  6. 平方根                      *
*  7. 对数                        *
*  8. 退出                        *
***********************************
选择操作 (1-8)：8

再见！
```

实现这个问题将让你练习处理用户输入、实现基于菜单的系统、利用 `math` 模块的数学函数以及实现嵌套控制结构的技能。祝你构建科学计算器愉快！

## 容器区域 5

> 用友好易懂的语言，结合生活中的类比，解释什么是容器结构，然后列出 Python 中所有可用的容器结构，并对每种结构进行简要描述。⁷⁶

Python 中的容器结构是一种能够容纳多个值或对象的数据结构。它允许你以结构化的方式组织和存储数据。每种容器结构都有其独特的特点，适用于不同的用途。

1.  **列表**：想象一个购物袋，你可以把各种物品放进去。它是一个有序的元素集合，元素可以是不同类型。
2.  **元组**：想象一个密封的信封，里面装着多条信息。元组类似于列表，但它是不可变的，意味着一旦创建就不能修改。
3.  **集合**：想象一个装满独特物品的抽屉。集合是一个无序的唯一元素集合。
4.  **字符串**：将字符串视为一个句子或一个字符序列。它是一个不可变的容器，容纳着一个字符集合。
5.  **字典**：想象一本现实中的词典，里面存储着单词及其定义。字典是一种键值对数据结构。

这些容器结构为你根据特定需求组织和操作数据提供了灵活性。通过选择合适的容器结构，你可以在 Python 程序中高效地存储和处理数据。

那么，让我们来仔细看看每一种。

### 5.1 列表

> 用有趣且富有创意的方式，通过生动的例子，解释关于 Python 列表我需要知道的一切。⁷⁷

当然！让我们开启一段进入 Python 列表世界的趣味冒险吧！想象你是一个巫师，拥有一个可以装下各种奇妙物品的魔法背包。在 Python 中，列表就像你的魔法背包，你可以随心所欲地存放、添加、删除和取回物品！

1.  **创建列表**：创建一个列表，就想象它是你的魔法背包。你可以把任何你想要的东西放进去，比如闪亮的宝石、强大的药水或附魔的卷轴。只需使用方括号 `[]`，并用逗号分隔物品即可。
2.  **索引**：你魔法背包里的每件物品都有一个特殊的编号，称为索引。它就像一个标签，能帮你快速找到东西。记住，巫师是从 0 开始计数的！所以，第一个物品在索引 0，第二个在索引 1，以此类推。你可以使用这些索引来访问列表中的物品。
3.  **更新和添加物品**：你的魔法背包用途多多！你可以随时添加新物品或更改现有物品。想象一下，在冒险中发现了一件稀有物品，并用一件更强大的物品替换它。你可以使用索引来更新列表中的物品。
4.  **切片**：有时你想向其他巫师展示你的魔法物品收藏。切片允许你取出列表的一个子集并自豪地展示出来。就像让他们一瞥你那非凡的库存。
5.  **长度和成员关系**：你的魔法背包功能不止于此！它可以使用 `len()` 函数告诉你有多少件物品。你还可以使用 `in` 关键字询问某个特定物品是否在你的列表中。就像检查一件特定的魔法神器是否在你手中。
6.  **列表操作**：你可以对列表执行魔法操作！想合并两个列表？只需使用 `+` 运算符将它们合并成一个强大的超级列表。你甚至可以乘以你的列表来创建其内容的多个副本。就像复制你的魔法物品，创造出一支神器大军！
7.  **列表方法**：你的魔法背包附带了称为方法的便捷咒语。这些方法可以帮助你对物品排序、添加新物品、移除不需要的物品，甚至反转列表的顺序。它们就像特殊能力，让你的列表管理更轻松。

所以，拿起你的魔法背包（即 Python 列表），开始用各种奇妙物品填满它吧！记住，你越有创意，乐趣就越多！

> 好的。给我展示一个代码示例，说明上面列出的每一项。在每个代码块中包含注释来解释其目的。欢迎使用超级英雄与反派的主题。⁷⁸

当然！以下是使用超级英雄与反派主题，说明上面列出的每一项的代码示例。每个代码块都附有解释相应项目的注释，以及控制台输出。

```
#### 创建列表
superheroes = []  # 从一个空列表开始
print("你的超级英雄魔法背包已准备就绪！")
print(f"超级英雄列表：{superheroes}")
```

```
你的超级英雄魔法背包已准备就绪！
超级英雄列表：[]
```

```
#### 填充列表
superheroes = ["蜘蛛侠", "钢铁侠", "美国队长"]
print("\n现在你的超级英雄魔法背包已装满！")
print(f"超级英雄列表：{superheroes}")
```

```
现在你的超级英雄魔法背包已装满！
超级英雄列表：['蜘蛛侠', '钢铁侠', '美国队长']
```

```
#### 索引
print("\n索引示例：")
print(f"第一个超级英雄是：{superheroes[0]}")
print(f"第二个超级英雄是：{superheroes[1]}")
print(f"最后一个超级英雄是：{superheroes[-1]}")
```

```
索引示例：
第一个超级英雄是：蜘蛛侠
第二个超级英雄是：钢铁侠
最后一个超级英雄是：美国队长
```

```
#### 更新和添加物品
print("\n更新和添加物品示例：")
superheroes[1] = "黑寡妇"  # 更新索引 1 处的物品
print("更新后的超级英雄列表：", superheroes)

superheroes.append("绿巨人")  # 在列表末尾添加一个新物品
print("扩展后的超级英雄列表：", superheroes)
```

```
更新和添加物品示例：
更新后的超级英雄列表：['蜘蛛侠', '黑寡妇', '美国队长']
扩展后的超级英雄列表：['蜘蛛侠', '黑寡妇', '美国队长', '绿巨人']
```

```
#### 切片
print("\n切片示例：")
villains = ["绿魔", "洛基", "红骷髅", "灭霸", "毒液"]
print("反派列表：", villains)
print("前三个反派是：", villains[:3])
print("最后两个反派是：", villains[-2:])
```

```
切片示例：
反派列表：['绿魔', '洛基', '红骷髅', '灭霸', '毒液']

前三个反派是：['绿魔', '洛基', '红骷髅']

最后两个反派是：['灭霸', '毒液']
```

```
#### 长度和成员关系
print("\n长度和成员关系示例：")
print("超级英雄数量：", len(superheroes))
print("反派数量：", len(villains))

hero = input("输入一个超级英雄名字来检查它是否在列表中：")

if hero in superheroes:
    print(f"是的，{hero} 在你的魔法背包里！")
else:
    print(f"抱歉，{hero} 不在你的魔法背包里。")
```

```
长度和成员关系示例：
超级英雄数量：4
反派数量：5

输入一个超级英雄名字来检查它是否在列表中：超人
抱歉，超人不在你的魔法背包里。
```

```
#### 列表操作
print("\n列表操作示例：")
all_characters = superheroes + villains  # 合并两个列表
print("超级英雄宇宙中的所有角色：", all_characters)

duplicate_villains = villains * 2  # 创建列表的多个副本
print("重复的反派：", duplicate_villains)
```

```
列表操作示例：
超级英雄宇宙中的所有角色：['蜘蛛侠', '黑寡妇', '美国队长', '绿巨人', '绿魔', '洛基', '红骷髅', '灭霸', '毒液']

重复的反派：['绿魔', '洛基', '红骷髅', '灭霸', '毒液', '绿魔', '洛基', '红骷髅', '灭霸', '毒液']
```

```
#### 列表方法
print("\n列表方法示例：")
print("原始超级英雄列表：", superheroes)
superheroes.sort()  # 按字母顺序排序列表
print("排序后的超级英雄列表：", superheroes)

superheroes.remove("美国队长")  # 从列表中移除特定物品
print("更新后的超级英雄列表：", superheroes)
superheroes.reverse()  # 反转列表顺序
print("反转后的超级英雄列表：", superheroes)
```

```
列表方法示例：
原始超级英雄列表：['蜘蛛侠', '黑寡妇', '美国队长', '绿巨人']
排序后的超级英雄列表：['黑寡妇', '美国队长', '绿巨人', '蜘蛛侠']
更新后的超级英雄列表：['黑寡妇', '绿巨人', '蜘蛛侠']
反转后的超级英雄列表：['蜘蛛侠', '绿巨人', '黑寡妇']
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/2s4bz4sy

> 有意思。现在演示一下如何在列表上使用循环和条件语句。这次，使用与食物相关的创意示例，并利用 Python 的随机特性。⁷⁹

当然！这里有一个如何将循环和条件语句与列表结合使用的例子，采用了一个有趣的与食物相关的主题，并融入了 Python 的随机特性。该代码演示了遍历食物列表并应用条件语句处理各种与食物相关场景的不同方法。享受这些美味的例子吧！

```
import random
foods = ["披萨", "汉堡", "寿司", "墨西哥卷饼", "意面"]
#### 遍历列表
print("=== 菜单 ===")
for food in foods:
    print(food)
```

```
=== 菜单 ===
披萨
汉堡
寿司
墨西哥卷饼
意面
```

#### 带条件的循环
```python
print("\n=== 素食选项 ===")
for food in foods:
    if food != "burger":
        print(food)
```
```
=== 素食选项 ===
pizza
sushi
taco
pasta
```

```python
#### 随机选择一种食物
print("\n=== 随机食物 ===")
random_food = random.choice(foods)
print("请享用你的", random_food)
```
```
=== 随机食物 ===
请享用你的 sushi
```

```python
#### 带随机转折的循环
print("\n=== 食物轮盘 ===")
for i in range(3):
    random_food = random.choice(foods)
    if random_food == "sushi":
        print(f"第 {i+1} 轮：今天是你的幸运日！你得到了寿司！")
    else:
        print(f"第 {i+1} 轮：下次好运。你得到了 {random_food}")
```
```
=== 食物轮盘 ===
第 1 轮：下次好运。你得到了 taco
第 2 轮：今天是你的幸运日！你得到了寿司！
第 3 轮：下次好运。你得到了 pasta
```

```python
#### 使用列表推导式生成随机价格
prices = [random.randint(2, 20) for _ in range(len(food))]
print("\n=== 价格列表 ===")
for food, price in zip(foods, prices):
    print(f"{food}\t${price}")
```
```
=== 价格列表 ===
pizza $7
burger   $15
sushi $5
taco  $10
pasta $14
```

#### 嵌套列表与嵌套循环
```python
deals = [["sandwich", "crisps", "juice"], ["burger", "fries", "soda"], ["taco", "fruit",
    "beer"]]

print("\n=== 套餐优惠 ===")
for deal in deals:
    print(f"\n{deal[0].upper()} 套餐中的项目：")
    for i, item in enumerate(deal):
        print(f"项目 {i+1}: {item}")
```
```
=== 套餐优惠 ===

SANDWICH 套餐中的项目：
项目 1: sandwich
项目 2: crisps
项目 3: juice

BURGER 套餐中的项目：
项目 1: burger
项目 2: fries
项目 3: soda

TACO 套餐中的项目：
项目 1: taco
项目 2: fruit
项目 3: beer
```

#### 列表方法与操作
```python
beverages = ["soda", "juice", "beer"]

print("\n=== 饮料 ===")
print("原始饮料列表:", beverages)
beverages.insert(1, "water")
print("更新后的饮料列表:", beverages)
```
```python
all_together = foods + beverages
print("\n=== 全部合并 ===")
print("合并后的食物和饮料列表:", all_together)
```
```
=== 饮料 ===
原始饮料列表: ['soda', 'juice', 'beer']
更新后的饮料列表: ['soda', 'water', 'juice', 'beer']

=== 全部合并 ===
合并后的食物和饮料列表: ['pizza', 'burger', 'sushi', 'taco', 'pasta', 'soda', 'water', 'juice', 'beer']
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/mumh24r8

> 等一下。在上面的例子中，你使用了一些我不知道的巧妙技巧，比如：`random.choice()`、`zip()`、`enumerate()` 和 `insert()`。你能向我解释一下这些吗？

当然可以！让我们逐一了解代码示例中使用的这些巧妙技巧。

- **`random.choice()`**：
  - 这是 Python 标准库中 `random` 模块的一个函数。
  - 它允许你从给定的列表中随机选择一个元素。
  - 在示例中，`random.choice(foods)` 从 `foods` 列表中随机选择一个食物项。

- **`zip()`**：
  - `zip()` 是 Python 中的另一个内置函数，它将多个可迭代对象（列表、元组等）组合成一个单一的可迭代对象。
  - 它返回输入可迭代对象中对应元素的配对。
  - 在示例 `for food, price in zip(foods, prices):` 中，`zip()` 函数用于同时遍历两个列表 `foods` 和 `prices`，变量 `food` 和 `price` 分别持有每个列表中的对应元素。

- **`enumerate()`**：
  - `enumerate()` 是 Python 中的一个内置函数，它允许你在遍历列表（或任何可迭代对象）的同时跟踪每个元素的索引。
  - 它返回索引-元素对的元组。
  - 在示例 `for i, item in enumerate(deal):` 中，`enumerate()` 函数用于遍历 `deal` 子列表中的每个元素，变量 `i` 持有 `deal` 中每个项目的索引。

- **`insert()`**：
  - `insert()` 方法是 Python 中的一个内置列表操作，它允许你在列表的特定索引处插入一个元素。
  - 它接受两个参数：要插入元素的索引，以及元素本身。
  - 指定索引处及之后的现有元素会向右移动。`insert()` 方法会修改原始列表，而不是创建一个新列表。

这些技巧功能强大，在 Python 中被广泛使用，以增强功能并使代码更简洁、更易读。它们在各种场景中都非常方便，例如生成随机选择、带索引遍历列表，或同时遍历多个列表。

### 5.2 元组

> 用有趣和创造性的方式，通过生动的例子，解释我需要知道的关于 Python 中元组的一切。

当然！让我们深入探索 Python 中元组的奇妙世界。想象一下，你正在为朋友们举办一场盛大的晚宴，你想记录座位安排。元组可以帮到你！把元组想象成一种特殊的餐桌布置，每位客人都有一个指定的座位。以下是关于元组你需要知道的：

1.  **不可变阵容**：一旦你使用元组设置了座位安排，它就固定下来了。你不能在不创建新元组的情况下更改或交换座位。就像一场精致的晚宴，一旦客人入座，你就不能随意移动他们。
2.  **有序排列**：元组保留元素的顺序。就像你精心计划客人的座位一样，元组确保元素的顺序保持不变。第一个元素总是在第一个座位，第二个元素在第二个座位，依此类推。
3.  **混合搭配**：元组允许你有多样化的座位安排。每个座位可以容纳不同类型的数据，例如字符串、数字，甚至是其他元组。你可以混合搭配以创建复杂的座位结构。这就像举办一场聚会，来自不同背景和兴趣的人们齐聚一堂。
4.  **高效且轻量**：元组轻量且高效。与其他数据结构相比，它们占用的内存更少。这就像拥有优雅的座位卡，不会占用太多桌面空间。
5.  **解包技巧**：元组的一个有用方面是元组解包。你可以轻松地在一行代码中将元组的元素分配给单个变量。这就像通过向每位客人递送名牌来揭示座位安排。

记住，元组最适合用于需要有序元素集合且不应更改的情况。无论是座位安排、地图上的坐标，还是任何其他需要不可变性和顺序的场景，元组都能满足你的需求！

好的。现在让我们看一些代码示例，看看元组的实际应用！这次，何不用摇滚乐队来说明你之前列出的项目呢？

当然！让我们深入探讨一些使用摇滚乐队的代码示例，以说明元组的不同方面。我们将以有趣和创造性的方式探索之前提到的每个项目。

1.  **不可变阵容**：假设你正在组织一场摇滚音乐会，你可以使用元组来定义乐队阵容。一旦阵容确定，在整个音乐会期间就保持不变。让我们看一个例子：

```python
lineup = ("The Beatles", "Led Zeppelin", "AC/DC", "Guns N' Roses", "Queen")
print(lineup)

#### 取消注释下面这行会引发错误
#### lineup[0] = "Coldplay"
```

一旦使用元组设置了安排，就不能更改。尝试修改元组的元素会导致错误，因为元组是不可变的，就像试图在音乐会开始后更换乐队一样。

```
=== 不可变阵容 ===
('The Beatles', 'Led Zeppelin', 'AC/DC', "Guns N' Roses", 'Queen')
```

2.  **有序排列**：在计划音乐会时，你希望确保乐队按特定顺序表演。元组保留元素的顺序。让我们看看它是怎样的：

```python
lineup = ("The Beatles", "Led Zeppelin", "AC/DC", "Guns N' Roses", "Queen")

for band in lineup:
    print("下一支乐队:", band)
```

在这个例子中，乐队按照元组定义的顺序表演。循环遍历阵容，每支乐队都按正确的顺序打印出来。

```
=== 有序排列 ===
下一支乐队: The Beatles
下一支乐队: Led Zeppelin
下一支乐队: AC/DC
下一支乐队: Guns N' Roses
下一支乐队: Queen
```

3.  **混合搭配**：摇滚乐队可以拥有多样化的阵容，成员扮演不同的角色。元组允许你通过组合不同类型的数据来创建复杂的结构。让我们看一个披头士乐队的例子：

### 5.3 集合

> 用有趣且富有创意的方式，结合生动的例子，解释关于 Python 集合我需要知道的一切。⁸⁴

当然！让我们一起探索 Python 中集合的奇妙世界。想象一下，你有一个由独特魔法生物组成的集合。每种生物都拥有独特的能力和特征。这正是集合的核心所在！

1.  **唯一集合**：集合就像一个特殊的宝箱，你可以用来存储一组独特的物品。它就像一个神奇的动物园，里面没有两只完全相同的生物。每种生物都是独一无二、与众不同的。
2.  **无重复项**：集合确保不允许有重复的生物。如果你试图添加两次相同的生物，集合会神奇地只保留一个实例。就好像集合拥有维持其独特性的魔力。
3.  **快速成员测试**：集合非常擅长回答诸如“这个生物已经在集合中了吗？”这样的问题。它们可以执行闪电般快速的成员测试。就像拥有一个神奇的扫描仪，能迅速检测出某个生物是否属于该集合。
4.  **神奇操作**：集合还提供了强大的神奇操作，你可以对它们执行。你可以合并集合以创建新集合，查找集合之间的共同生物，甚至找出只存在于一个集合而不在另一个集合中的独特生物。
5.  **可变且无序**：集合是可变的，意味着你可以向其中添加或移除生物。然而，它们没有特定的顺序。就像一个神奇的聚会，生物可以自由移动，没有任何固定的排列。
6.  **神奇移除**：你可以根据生物的独特属性，神奇地将它们从集合中移除。只需说出你想要移除的生物的名字，集合就会施展魔法，消除那个生物。
7.  **联合力量**：集合允许你通过执行并集操作来联合力量。你可以将多个集合组合在一起，它将创建一个包含所有集合中所有独特生物的盛大集合。就像将不同的魔法部落合并成一个大聚会。

> 很好。现在让我们看一些代码示例，看看集合的实际应用！这次，我们用行星的趣味事实来说明你之前列出的项目。⁸⁵

当然！以下是一些使用行星趣味事实来演示集合的代码示例：

```python
#### Unique Collection
print("\n=== Unique Collections ===")
planets = set(["Mercury", "Venus", "Earth", "Mars", "Jupiter", "Saturn", "Uranus", "Neptune"])
moons = set([0, 0, 1, 2, 79, 82, 27, 14])
locations = set(["inner", "inner", "inner", "inner", "outer", "outer", "outer", "outer"])
galaxies = set(["Milky Way", "Milky Way", "Milky Way", "Milky Way", "Milky Way", "Milky Way", "Milky Way", "Milky Way"])

print(f"Planets (unique values: {len(planets)}):", planets)
print(f"Moons (unique values: {len(moons)}):", moons)
print(f"Locations (unique values: {len(locations)}):", locations)
print(f"Galaxies (unique values: {len(galaxies)}):", galaxies)
```

在这个例子中，我们从行星列表以及包含相应卫星数量、在太阳系中的位置和所属星系的列表中创建集合。

要在 Python 中创建一个集合，你可以使用花括号 (`{}`) 或 `set()` 函数。只需将要包含在集合中的元素放在花括号内，或将它们作为参数传递给 `set()` 函数。集合是无序的唯一元素集合，这意味着重复的值会被自动消除。当你想要存储一组没有特定顺序的项目并确保元素之间的唯一性时，它们非常有用。

```
=== Unique Collections ===
Planets (unique values: 8): {'Saturn', 'Mars', 'Mercury', 'Venus', 'Neptune', 'Jupiter', 'Uranus', 'Earth'}
Moons (unique values: 7): {0, 1, 2, 14, 79, 82, 27}
Locations (unique values: 2): {'inner', 'outer'}
Galaxies (unique values: 1): {'Milky Way'}
```

```python
#### No Duplicates
print("\n=== No Duplicates  ===")
planets = {"Mercury", "Venus", "Earth", "Mars", "Jupiter", "Saturn", "Uranus", "Neptune"}
print('Before adding "Earth":', planets)
planets.add("Earth")  # Adding a duplicate planet will have no effect
print('After adding "Earth":', planets)
```

```
=== No Duplicates  ===
Before adding "Earth": {'Saturn', 'Mars', 'Mercury', 'Venus', 'Neptune', 'Jupiter', 'Uranus', 'Earth'}

After adding "Earth": {'Saturn', 'Mars', 'Mercury', 'Venus', 'Neptune', 'Jupiter', 'Uranus', 'Earth'}
```

```python
#### Fast Membership Testing
print("\n=== Fast Membership  ===")
print("Is Earth in planets? ", "Earth" in planets)
print("Is Pluto in planets? ", "Pluto" in planets)
```

```
=== Fast Membership  ===
Is Earth in planets?  True
Is Pluto in planets?  False
```

```python
#### Magical Operations
print("\n=== Magical Operations  ===")
gas_giants = {"Jupiter", "Saturn"}
rocky_planets = {"Mercury", "Venus", "Earth", "Mars"}
ring_systems = {"Saturn", "Uranus", "Neptune"}
common_gas_rocky = gas_giants.intersection(rocky_planets) # Outputs an empty set
common_ring_gas = ring_systems.intersection(gas_giants)

print("Planets that are gas giants: ", gas_giants)
print("Planets with rocky surfaces: ", rocky_planets)
```

```python
john = ("John Lennon", 1940, False)
paul = ("Paul McCartney", 1942, True)
george = ("George Harrison", 1943, False)
ringo = ("Ringo Starr", 1940, True)

beatles = (john, paul, george, ringo)

for member in beatles:
    print("\nBeatles member:", member[0])
    print("Year of birth:", member[1])
    print("Is alive?", member[2])
```

在这个例子中，披头士乐队的每个成员都由一个元组表示，该元组包含姓名、出生年份和一个表示他们是否在世的布尔值。`beatles` 元组将各个成员元组组合起来，形成完整的乐队。

```
=== Mix and Match ===

Beatles member: John Lennon
Year of birth: 1940
Is alive? True

Beatles member: Paul McCartney
Year of birth: 1942
Is alive? True

Beatles member: George Harrison
Year of birth: 1943
Is alive? False

Beatles member: Ringo Starr
Year of birth: 1940
Is alive? True
```

4.  **高效且轻量**：元组是轻量级的，与列表等其他数据结构相比，消耗的内存更少。让我们看一个例子：

```python
beatles_list = ["John Lennon", "Paul McCartney", "George Harrison", "Ringo Starr"]
beatles_tuple = ("John Lennon", "Paul McCartney", "George Harrison", "Ringo Starr")

print("Size of the list:", beatles_list.__sizeof__())
print("Size of the tuple:", beatles_tuple.__sizeof__())
```

在这个例子中，我们使用 `__sizeof__()` 函数来确定 `beatles_list` 和 `beatles_tuple` 的内存使用情况。你会注意到元组的大小比列表小。

```
=== Efficient and Lightweight ===
Size of the list: 72
Size of the tuple: 56
```

5.  **解包技巧**：元组解包允许你将元组的元素分配给单个变量。让我们用披头士乐队来看一个例子：

```python
band = ("The Beatles", "John Lennon", "Paul McCartney", "George Harrison", "Ringo Starr")

band_name, *members = band

print("Band name:", band_name)
print("Band members:", members)
```

在这个例子中，我们将 `band` 元组解包为单个变量。第一个变量 `band_name` 保存乐队名称，而 `members` 变量被分配了一个包含各个乐队成员的列表。

```
=== Unpacking Trick ===
Band name: The Beatles
Band members: ['John Lennon', 'Paul McCartney', 'George Harrison', 'Ringo Starr']
```

这些代码示例使用了摇滚乐队的趣味类比来演示元组的各个方面。元组用途广泛，可以在摇滚乐队之外的各种场景中使用。

> 等等！在解包技巧示例中，“members”变量前有一个奇怪的“*”。那到底是什么？⁸³

在元组解包时，变量前的星号 (`*`) 用于将元组中剩余的任何项目收集到一个列表中。这在 Python 中被称为“扩展可迭代对象解包”语法。在披头士乐队的例子中，星号用于将乐队元组的剩余成员分配给 `members` 变量。这提供了灵活性，以防乐队成员的数量事先未知。

但是，如果你知道元组中剩余元素的数量，你可以将它们分配给单个变量，如以下示例的变体所示：

```python
band = ("The Beatles", "John Lennon", "Paul McCartney", "George Harrison", "Ringo Starr")

band_name, vocalist, guitarist, bassist, drummer = band

print("Band name:", band_name)
print("Vocalist:", vocalist)
print("Guitarist:", guitarist)
print("Bassist:", bassist)
print("Drummer:", drummer)
```

```
Band name: The Beatles
Vocalist: John Lennon
Guitarist: Paul McCartney
Bassist: George Harrison
Drummer: Ringo Starr
```

在 PythonTutor 上可视化此代码的逐步执行：https://tinyurl.com/2c5durbt

#### 神奇的操作
气态巨行星：{'Jupiter', 'Saturn'}
拥有岩石表面的行星：{'Earth', 'Mars', 'Mercury', 'Venus'}
拥有环系统的行星：{'Neptune', 'Saturn', 'Uranus'}
同时含有气体和岩石的行星：set()
同时含有环和气体的行星：{'Saturn'}

```python
#### 可变且无序
print("\n=== 可变且无序  ===")
print("移除 'Neptune' 之前：", planets)
planets.remove("Neptune")
print("移除 'Neptune' 之后：", planets)

#### 神奇的移除
print("\n=== 神奇的移除  ===")
print("丢弃 'Pluto' 之前：", planets)
planets.discard("Pluto")  # 移除一个不存在的行星不会产生任何影响
print("丢弃 'Pluto' 之后：", planets)
```

集合中 `remove()` 和 `discard()` 方法的主要区别在于它们如何处理移除集合中不存在的元素：

- `remove()` 如果在集合中找不到该元素，会引发错误并停止程序的执行。
- `discard()` 如果在集合中找不到该元素，不会引发错误；相反，它会静默地继续执行，不对集合做任何更改；从而避免了程序中断。除非你确定该元素在集合中，否则建议使用 `discard()`。

```
=== 可变且无序  ===
移除 'Neptune' 之前： {'Saturn', 'Mars', 'Mercury', 'Venus', 'Neptune',
    'Jupiter', 'Uranus', 'Earth'}
移除 'Neptune' 之后： {'Saturn', 'Mars', 'Mercury', 'Venus', 'Jupiter',
    'Uranus', 'Earth'}
=== 神奇的移除  ===
丢弃 'Pluto' 之前： {'Saturn', 'Mars', 'Mercury', 'Venus', 'Jupiter',
    'Uranus', 'Earth'}
丢弃 'Pluto' 之后： {'Saturn', 'Mars', 'Mercury', 'Venus', 'Jupiter',
    'Uranus', 'Earth'}
```

#### 联合力量
```python
print("\n=== 联合力量  ===")
dwarf_planets = {"Pluto", "Eris", "Haumea"}
all_planets = planets.union(dwarf_planets)
print("原始行星：", planets)
print("矮行星：", dwarf_planets)
print("所有行星：", all_planets)
```

```
=== 联合力量  ===
原始行星： {'Saturn', 'Mars', 'Mercury', 'Venus', 'Jupiter', 'Uranus', 'Earth'}
矮行星： {'Haumea', 'Pluto', 'Eris'}
所有行星： {'Saturn', 'Eris', 'Pluto', 'Mars', 'Haumea', 'Mercury', 'Venus', 'Jupiter', 'Uranus', 'Earth'}
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/sfhaje

使用集合，你可以创建一个独特的行星集合，执行诸如检查成员资格、查找共同行星以及向集合中添加或移除行星等操作。集合提供了一种便捷高效的方式来处理唯一元素的集合，就像探索具有独特特征的迷人行星世界一样。

### 5.4 字符串

> 用有趣和创造性的方式，结合生动的例子，解释我需要知道的关于 Python 字符串的一切。⁸⁶

当然！让我们踏上一段穿越 Python 字符串世界的有趣旅程吧！

想象字符串是由字母、符号和单词组成的神奇集合，可以被操作和转换以创造各种令人兴奋的事物。它们就像是 Python 中文本的多彩积木。

1.  **混合搭配**：字符串拥有超级混合能力！它们可以使用 "+" 运算符组合在一起，就像混合药剂以创造新的咒语。例如，想象将字符串 "Hello" 和 "World" 组合起来，创造出强大的咒语 "HelloWorld"。哇！

2.  **强力复制**：字符串也可以被乘法复制，就像复制一个咒语使其更强大。想象将字符串 "Abracadabra" 乘以 3，看，你得到了 "AbracadabraAbracadabraAbracadabra"！就像多次施放咒语一样！

3.  **大小写秘密**：通过改变字符串的大小写来解锁隐藏的潜力，比如将 "Hello" 变成 "hELLO" 或将 "hello" 变成 "HELLO"。就像使用秘密代码来解锁不同的可能性。

4.  **字符探索**：“字符串类似于装满字符的宝箱。换句话说，字符串是字符的序列，包括字母（例如，"ABC...Zabc...z"）、符号（"!@:?/>+..."）或数字（"0123...9"），并用单引号或双引号（' 或 "）括起来。你可以使用索引来访问字符串中的单个字符，类似于在地图上发现隐藏的宝藏。例如，通过访问字符串 'Python' 的第 3 个字符，你将发现字母 't'。就像在文本宝箱中发现一颗隐藏的宝石！”

5.  **变形魔法**：猜猜看？字符串不仅仅是静态的。它们可以使用方法进行转换。你可以将字符串分割成单词列表，替换特定的单词或字符，甚至将多个字符串连接在一起。就像拥有一个神奇的工具箱来塑造和塑造文本信息。

所以，让你的创造力飞扬吧！用字符串来创作异想天开的故事、有趣的笑话，甚至是你自己的秘密语言。Python 中的字符串是你值得信赖的伙伴和强大的文本处理工具！

> 很好。现在让我们看一些代码示例，看看字符串的实际应用！考虑使用经典的儿童读物来说明你之前列出的项目。⁸⁷

当然！让我们深入经典儿童读物的迷人世界，探索字符串的力量。以下是一些令人愉快的代码示例：

```python
#### 混合搭配（单个字符串）
print("\n=== 混合搭配（单个字符串）===")
book1 = "Alice in Wonderland"
book2 = "Peter Pan"
books = book1 + " and " + book2
print(f"书籍 1：{book1}")
print(f"书籍 2：{book2}")
print(f"{books} 共同构成了儿童的绝佳阅读套装！")

#### 混合搭配（字符串列表）
print("\n=== 混合搭配（字符串列表）===")
titles = ["The Fellowship of the Ring", "The Two Towers", "The Return of the King"]

#### 使用 str.join() 而不是 "+" 来连接多个字符串
collection = " and ".join(titles)
print(f"{collection} 是《指环王》三部曲中深受喜爱的书籍。")
```

```
=== 混合搭配（单个字符串）===
书籍 1：Alice in Wonderland
书籍 2：Peter Pan
Alice in Wonderland and Peter Pan 共同构成了儿童的绝佳阅读套装！

=== 混合搭配（字符串列表）===
The Fellowship of the Ring and The Two Towers and The Return of the King 是《指环王》三部曲中深受喜爱的书籍。
```

```python
#### 强力复制
print("\n=== 强力复制 ===")
phrase = "\tI'll huff and I'll puff and I'll blow your house down\n"
wolf_talk = phrase * 3
dialogue = "And then,\n" + wolf_talk + "the wolf exclaimed."
print(dialogue)
```

```
=== 强力复制 ===
And then,
    I'll huff and I'll puff and I'll blow your house down
    I'll huff and I'll puff and I'll blow your house down
    I'll huff and I'll puff and I'll blow your house down
the wolf exclaimed.
```

```python
#### 大小写秘密
print("\n=== 大小写秘密 ===")
book = "Harry Potter and the sorcerer's stone"
title_case = book.title()
upper_case = book.upper()
lower_case = book.lower()
swap_case = book.swapcase()
print("原始：     ", book)
print("标题大小写：", title_case)
print("大写：     ", upper_case)
print("小写：     ", lower_case)
print("大小写互换：", swap_case)
```

```
=== 大小写秘密 ===
原始：     Harry Potter and the sorcerer's stone
标题大小写：Harry Potter And The Sorcerer'S Stone
大写：     HARRY POTTER AND THE SORCERER'S STONE
小写：     harry potter and the sorcerer's stone
大小写互换：hARRY pOTTER AND THE SORCERER'S STONE
```

```python
#### 字符探索
print("\n=== 字符探索 ===")
story = "Little Red Riding Hood"
print(f"原始文本：\t\t {story}")
print(f"第一个字符：\t {story[0]}")  # 使用索引访问第一个字符
print(f"前 6 个字符：\t {story[:6]}")  # 使用切片获取前 6 个字符
print(f"每隔一个字符：\t {story[::2]}")  # 遍历每隔一个字符
vowels = "aeiou"
print(f"仅辅音：\t {''.join([c for c in story if c not in vowels])}")
print(f"找到的元音：\t {set([c for c in story if c in vowels])}")
```

```
=== 字符探索 ===
原始文本：	 Little Red Riding Hood
第一个字符：	 L
前 6 个字符：	 Little
每隔一个字符：	 Ltl e iigHo
仅辅音：	 Lttl Rd Rdng Hd
找到的元音：	 {'o', 'e', 'i'}
```

```python
#### 变形魔法
print("\n=== 变形魔法 ===")
quote = "Oh, mirror on the wall, who's the fairest one of all?"
split_words = quote.split()
replaced_word = quote.replace("all", "[any]")
blanks_removed = quote.replace(" ", "")
reversed_string = quote[::-1]
reversed_words = split_words[::-1]
print("原始引语：\t\t", quote)
print("字符长度：\t\t", len(quote))
print("分割的单词：\t\t", split_words)
print("单词数量：\t\t", len(split_words))
print("替换后的单词：\t\t", replaced_word)
print("移除空格后：\t\t", blanks_removed)
print("反转的字符串：\t\t", reversed_string)
print("反转的单词：\t\t", reversed_words)
print("句子补全：")
for i in range(len(split_words)):
    print("\t" + " ".join(split_words[:i + 1]))
```

#### 变换魔法

原文引用：哦，墙上的镜子，谁是所有人中最美丽的？
字符长度：53
分割单词：['Oh,', 'mirror', 'on', 'the', 'wall,', "who's", 'the', 'fairest', 'one', 'of', 'all?']
单词长度：11
替换单词：Oh, mirror on the w[any], who's the fairest one of [any]?
移除空格：Oh,mirroronthewall,who'sthefairestoneofall?
反转字符串：?lla fo eno tseriaf eht s'ohw ,llaw eht no rorrim ,hO
反转单词：['all?', 'of', 'one', 'fairest', 'the', "who's", 'wall,', 'the', 'on', 'mirror', 'Oh,']
句子补全：
    Oh,
    Oh, mirror
    Oh, mirror on
    Oh, mirror on the
    Oh, mirror on the wall,
    Oh, mirror on the wall, who's
    Oh, mirror on the wall, who's the
    Oh, mirror on the wall, who's the fairest
    Oh, mirror on the wall, who's the fairest one
    Oh, mirror on the wall, who's the fairest one of
    Oh, mirror on the wall, who's the fairest one of all?

```
1 # 更多技巧
2 print("\n=== 更多技巧 ===")
3 books = ['"美女与野兽"', '"小王子"', '"绿野仙踪"', '"一千零一夜"', '"丛林之书"']
4 for book in books:
5     # 查找
6     print("\n书名：\t\t", book)
7     print("'Oz' 找到的位置：", book.find("Oz"))
8     # StartsWith 和 EndsWith
9     print("以 'The' 开头：\t", book.startswith('"The"'))
10    print("以 'Book' 结尾：\t", book.endswith('Book"'))
11    # IsAlpha 和 IsDigit
12    print("以单词开头：\t", book[1:4].isalpha())
13    print("以数字开头：\t", book[1:4].isdigit())
14    # Strip
15    print('去除双引号后：', book.strip('"'))
```

```
=== 更多技巧 ===
书名：    "美女与野兽"
'Oz' 找到的位置： -1
以 'The' 开头：    False
以 'Book' 结尾：  False
以单词开头：    True
以数字开头：    False
去除双引号后：美女与野兽

书名：    "小王子"
'Oz' 找到的位置： -1
以 'The' 开头：    True
以 'Book' 结尾：  False
以单词开头：    True
以数字开头：    False
去除双引号后：小王子

书名：    "绿野仙踪"
'Oz' 找到的位置： 15
以 'The' 开头：    True
以 'Book' 结尾：  False
以单词开头：    True
以数字开头：    False
去除双引号后：绿野仙踪

书名：    "一千零一夜"
'Oz' 找到的位置： -1
以 'The' 开头：    False
以 'Book' 结尾：  False
以单词开头：    False
以数字开头：    True
去除双引号后：一千零一夜

书名：    "丛林之书"
'Oz' 找到的位置： -1
以 'The' 开头：    True
以 'Book' 结尾：  True
以单词开头：    True
以数字开头：    False
去除双引号后：丛林之书
```

在 PythonTutor 上可视化此代码的逐步执行：https://tinyurl.com/y55mdy6n

上述代码对一系列书名执行了多个字符串操作：

1.  它使用 `find()` 方法在每个书名中定位子字符串 `Oz` 的位置。
2.  `startswith()` 方法检查书名是否以子字符串 "The" 开头。
3.  `endswith()` 方法验证书名是否以子字符串 `Book"` 结尾。
4.  通过切片书名的一部分，它使用 `isalpha()` 确定该部分是否由字母字符组成，或使用 `isdigit()` 确定是否由数字组成。
5.  `strip()` 方法从书名中移除双引号。

这些操作提供了对书名的洞察，例如查找特定子字符串、检查前缀和后缀、检查部分字符组成以及移除不必要的字符。所以，继续探索更多例子吧，尽情发现字符串及其所有神奇工具所构成的奇妙而充满活力的世界！

### 5.5 字典

> 用有趣和创造性的方式解释我在 Python 中需要知道的关于字典的一切，使用生动的例子。

当然！让我们踏上一段激动人心的旅程，进入 Python 字典的领域。想象你有一个超级英雄宇宙，每个英雄都拥有独特的能力、盟友和死敌。你想为这样一个超级宇宙创建一部百科全书，捕捉每个英雄的迷人细节。每个英雄都可以在这部百科全书中拥有自己的页面，一份独特的传记，充满了他们的特征和联系。这正是字典派上用场的地方！

1.  **键值对：** 字典由键值对组成，就像密码及其对应的含义一样。每个英雄的身份作为键，而他们的细节，如能力、盟友和敌人，是与该键关联的值。这就像拥有一个强大的索引系统，将英雄与他们自己的属性连接起来。
2.  **超快查找：** 字典擅长回答诸如“这个英雄的能力是什么？”之类的问题。它们可以根据英雄的身份执行闪电般的查找。这就像拥有一个超级数据库，可以快速检索特定英雄的细节。
3.  **无重复项：** 字典确保每个英雄都是独一无二的。就像在超级宇宙中一样，没有两个英雄可以拥有相同的身份。如果你尝试添加一个具有现有身份的英雄，字典将只保留一个实例，从而保持每个英雄的独特性。
4.  **动态且多功能：** 字典是动态且多功能的。你可以随时修改它们，更新他们的能力或盟友，添加新英雄或移除现有英雄。它们提供了一个灵活的结构来适应不断演变的超级英雄世界。
5.  **交叉引用：** 字典允许你解开复杂的英雄-反派关系，并将英雄与他们的盟友联系起来。你可以根据英雄搜索反派，反之亦然，发现英雄宇宙中的史诗级战斗和竞争。字典还使你能够探索英雄之间错综复杂的关系网，创建一个相互关联的超级英雄社区。

记住，字典是你构建动态容器的门户，这些容器充满了独特的项目及其关联的属性。它们使你能够以灵活和多功能的方式创建、操作和探索其内容。因此，我鼓励你解锁 Python 字典的秘密，并利用它们的力量来释放你的创造力！

> 很好。现在让我们看一些代码示例，看看字典的实际应用！让我们坚持超级英雄主题来说明你之前列出的项目。

当然！以下是一些代码示例，展示了字典在超级英雄领域中的强大功能：

```
#### 创建一个超级英雄字典
spiderman = {
    "powers": ["超人力", "爬墙", "吐丝"],
    "allies": ["钢铁侠", "美国队长", "黑寡妇"],
    "enemies": ["绿魔", "毒液", "章鱼博士"]
}

#### 键值对
print("\n=== 键值对 ===")
print("\n蜘蛛侠字典中的键：")
for key in spiderman.keys():
    print(f"\t{key}")

print("\n蜘蛛侠字典中的值：")
for value in spiderman.values():
    print(f"\t{value}")

print("\n蜘蛛侠字典中的键值对：")
for key, value in spiderman.items():
    print(f"{key} -> {value}")
```

```
=== 键值对 ===
蜘蛛侠字典中的键：
    powers
    allies
    enemies

蜘蛛侠字典中的值：
    ['超人力', '爬墙', '吐丝']
    ['钢铁侠', '美国队长', '黑寡妇']
    ['绿魔', '毒液', '章鱼博士']

蜘蛛侠字典中的键值对：
powers -> ['超人力', '爬墙', '吐丝']
allies -> ['钢铁侠', '美国队长', '黑寡妇']
enemies -> ['绿魔', '毒液', '章鱼博士']
```

```
1 # 超快查找
2 print("\n=== 超快查找 ===")
3 
4 # 属性通过键索引
5 print("蜘蛛侠的能力：", spiderman["powers"])
6 print("蜘蛛侠的盟友：", spiderman["allies"])
7 print("蜘蛛侠的敌人：", spiderman["enemies"])
```

```
=== 超快查找 ===
蜘蛛侠的能力： ['超人力', '爬墙', '吐丝']
蜘蛛侠的盟友： ['钢铁侠', '美国队长', '黑寡妇']
蜘蛛侠的敌人： ['绿魔', '毒液', '章鱼博士']
```

```
1 # 无重复项
2 print("\n=== 无重复项 ===")
3 print("蜘蛛侠的能力：\t", spiderman["powers"])
4 
5 # 重复的键，覆盖
6 spiderman.update({"powers" : ["耐力", "花哨的服装"]})
7 print("蜘蛛侠更新后的能力：", spiderman["powers"])
```

```
=== 无重复项 ===
蜘蛛侠的能力：  ['超人力', '爬墙', '吐丝']
蜘蛛侠更新后的能力： ['耐力', '花哨的服装']
```

#### 动态且多功能

```python
print("\n=== Dynamic and Versatile ===")
print("Spider-Man's enemies:\t", spiderman["enemies"])

spiderman["enemies"].remove("Green Goblin")
spiderman["enemies"].append("Carnage")
print("Spider-Man's updated enemies:", spiderman["enemies"])
```

```
=== Dynamic and Versatile ===
Spider-Man's enemies:    ['Green Goblin', 'Venom', 'Doc Octopus']
Spider-Man's updated enemies: ['Venom', 'Doc Octopus', 'Carnage']
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/epvbefcm

> 那么，如何构建一个超级英雄百科全书呢？我能用字典的字典来实现吗？某种嵌套字典？请用代码示例说明。⁹⁰

当然可以！你可以使用嵌套字典结构来创建超级英雄百科全书。每个超级英雄可以作为外层字典的键，其对应的值是一个内层字典，用于存储该超级英雄的详细信息。以下是一个代码片段示例及其相应的执行输出：

```python
#### 创建超级英雄百科全书
superheroes = {
    "Wonder Woman": {
        "powers": ["Superhuman strength", "Lasso of Truth", "Flight"],
        "allies": ["Superman", "Batman"],
        "enemies": ["Cheetah", "Ares"],
        "debut": 1941
    },
    "Black Widow": {
        "powers": ["Master spy", "Hand-to-hand combat", "Espionage"],
        "allies": ["Captain America", "Hawkeye"],
        "enemies": ["Taskmaster", "Red Guardian"],
        "debut": 1964
    },
    "Captain Marvel": {
        "powers": ["Superhuman strength", "Energy projection", "Flight"],
        "allies": ["Iron Man", "Thor"],
        "enemies": ["Thanos", "Yon-Rogg"],
        "debut": 1968
    },
    "Storm": {
        "powers": ["Weather manipulation", "Flight", "Energy absorption"],
        "allies": ["Wolverine", "Cyclops"],
        "enemies": ["Magneto", "Apocalypse"],
        "debut": 1975
    },
    "Superman": {
        "powers": ["Superhuman strength", "Flight", "Heat vision"],
        "allies": ["Batman", "Wonder Woman"],
        "enemies": ["Lex Luthor", "Doomsday"],
        "debut": 1938
    },
    "Spider-Man": {
        "powers": ["Wall-crawling", "Spider-sense", "Web-slinging"],
        "allies": ["Iron Man", "Captain America"],
        "enemies": ["Green Goblin", "Venom", "Doc Octopus"],
        "debut": 1962
    },
    "Hulk": {
        "powers": ["Superhuman strength", "Invulnerability", "Regeneration"],
        "allies": ["Thor", "Black Widow"],
        "enemies": ["Abomination", "Red Hulk"],
        "debut": 1962
    },
    "Batman": {
        "powers": ["Intelligence", "Riches", "Martial arts"],
        "allies": ["Superman", "Wonder Woman"],
        "enemies": ["Joker", "Bane"],
        "debut": 1939
    },
    "Wolverine": {
        "powers": ["regeneration", "adamantium claws", "heightened senses"],
        "allies": ["Professor X", "Cyclops", "Storm"],
        "enemies": ["Sabretooth", "Magneto", "Mystique"],
        "debut": 1974
    }
}
print(superheroes.keys())
```

```
dict_keys(['Wonder Woman', 'Black Widow', 'Captain Marvel', 'Storm', 'Superman',
    'Spider-Man', 'Hulk', 'Batman', 'Wolverine'])
```

```python
#### 根据百科全书中给定的名字打印超级英雄的详细信息
name = input("\nEnter a name to search for in the superhero encyclopedia:  ")
name = name.title() # 将名字中每个单词的首字母大写

if name in superheroes:
    superhero = superheroes[name]
    print("-------------------")
    print(f"{name:^20}")
    print("-------------------")
    print(f"Powers: {', '.join(superhero['powers'])}")
    print(f"Allies: {', '.join(superhero['allies'])}")
    print(f"Enemies: {', '.join(superhero['enemies'])}")
    print(f"Debut Year: {superhero['debut']}")
else:
    print("Sorry, superhero not found in the encyclopedia.")
```

```
Enter a name to search for in the superhero encyclopedia:  Thor
Sorry, superhero not found in the encyclopedia.

Enter a name to search for in the superhero encyclopedia:  black widow
-------------------
      Black Widow      
-------------------
Powers: Master spy, Hand-to-hand combat, Espionage
Allies: Captain America, Hawkeye
Enemies: Taskmaster, Red Guardian
Debut Year: 1964
```

```python
#### 添加新的超级英雄
superheroes["Captain America"] = {
    "powers": ["Superhuman strength", "Shield throwing", "Leadership"],
    "allies": ["Iron Man", "Thor"],
    "enemies": ["Red Skull", "Winter Soldier"],
    "debut": 1941
}
#### 移除一个超级英雄
del superheroes["Hulk"]
#### 更新超级英雄的详细信息
superheroes["Wolverine"]["allies"].append("Jean Grey")
superheroes["Spider-Man"]["enemies"].remove("Doc Octopus")
```

```python
#### 打印更新后的超级英雄百科全书
value = input("\nWhich attribute (powers/allies/enemies/debut) would you like to see? ")
value = value.lower() # 将属性转换为小写
print("--------------------------------------------------")
print(f"{'Superhero Encyclopedia':^50}")
print("--------------------------------------------------")

for key in superheroes.keys():
    if value in superheroes[key]:
        print(f"{key:^20} -> {superheroes[key][value]}")
    else:
        print(f"Sorry, no {value} found for superhero {key}")
```

```
Which attribute (powers/allies/enemies/debut) would you like to see? allies
--------------------------------------------------
              Superhero Encyclopedia
--------------------------------------------------
        Wonder Woman       -> ['Superman', 'Batman']
        Black Widow        -> ['Captain America', 'Hawkeye']
        Captain Marvel     -> ['Iron Man', 'Thor']
            Storm          -> ['Wolverine', 'Cyclops']
          Superman         -> ['Batman', 'Wonder Woman']
         Spider-Man        -> ['Iron Man', 'Captain America']
            Batman         -> ['Superman', 'Wonder Woman']
          Wolverine        -> ['Professor X', 'Cyclops', 'Storm', 'Jean Grey']
       Captain America     -> ['Iron Man', 'Thor']
```

```
Which attribute (powers/allies/enemies/debut) would you like to see? age
--------------------------------------------------
              Superhero Encyclopedia
--------------------------------------------------
Sorry, no age found for superhero Wonder Woman
Sorry, no age found for superhero Black Widow
Sorry, no age found for superhero Captain Marvel
Sorry, no age found for superhero Storm
Sorry, no age found for superhero Superman
Sorry, no age found for superhero Spider-Man
Sorry, no age found for superhero Batman
Sorry, no age found for superhero Wolverine
```

```
Which attribute (powers/allies/enemies/debut) would you like to see? debut
--------------------------------------------------------------------------------
                          Superhero Encyclopedia
--------------------------------------------------------------------------------
Wonder Woman      -> 1941
Black Widow       -> 1964
Captain Marvel    -> 1968
Storm             -> 1975
Superman          -> 1938
Spider-Man        -> 1962
Batman            -> 1939
Wolverine         -> 1974
Captain America   -> 1941
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/5feexkfe

> 很棒！你还提到字典使我们能够探索字典中项目之间错综复杂的关系和联系。这是什么意思？字典能帮我确定诸如“我盟友的敌人就是我的敌人”、“我盟友的盟友就是我的朋友”、“拥有和我相同超能力的英雄就是我的伙伴”或者“显示一个按首次登场年份排序的超级英雄表格”这样的关系吗？请提供一些例子。⁹¹

当然可以！以下是使用字典进行数据交叉引用的四个示例。

##### 示例 1：我盟友的敌人就是我的敌人。

```python
#### 构建一个字典来存储扩展的敌人列表
allies_enemies = {}
for hero, details in superheroes.items():
    allies = details["allies"]
    enemies = details["enemies"]
    for ally in [hero] + allies:
        # 检查该英雄是否尚未出现在 allies_enemies 字典中
        if hero not in allies_enemies:
            allies_enemies[hero] = []
        # 检查该盟友是否存在于 superheroes 字典中
        if ally in superheroes:
            # 将盟友的敌人列表扩展到该英雄的敌人列表中
            allies_enemies[hero].extend(superheroes[ally]["enemies"])

#### 打印原始敌人列表
print('-'*80)
print(f"{'Original Enemies':^80}")
```

#### 容器区域

##### 示例 1：敌人的敌人就是我的敌人。

```python
#### 打印原始敌人
print('-'*80)
print(f"{'Original Enemies':^80}")
print('-'*80)
for hero, details in superheroes.items():
    print(f"{hero:^10} -> {details['enemies']}")

#### 打印扩展后的敌人
print('-'*80)
print(f"{'The Enemies of My Allies are My Enemies':^80}")
print('-'*80)
for ally, enemies in allies_enemies.items():
    print(f"{ally:^10} -> {enemies}")
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/yckcbr4k

该代码旨在构建一个字典 `allies_enemies`，用于存储基于英雄盟友的扩展敌人列表。算法遍历 `superheroes` 字典中的每个英雄及其详细信息。它检索每个英雄的盟友和敌人列表。对于每个英雄及其盟友，它检查该英雄是否已存在于 `allies_enemies` 字典中。如果不存在，则为该英雄初始化一个空列表。然后，它检查该盟友是否存在于 `superheroes` 字典中。如果盟友存在，则使用 `extend()` 函数将该盟友的敌人列表添加到英雄的敌人列表中。最后，代码打印原始敌人和扩展后的敌人。

```
--------------------------------------------------------------------------------
                            Original Enemies
--------------------------------------------------------------------------------

Wonder Woman -> ['Cheetah', 'Ares']
Black Widow -> ['Taskmaster', 'Red Guardian']
Captain Marvel -> ['Thanos', 'Yon-Rogg']
    Storm    -> ['Magneto', 'Apocalypse']
  Superman   -> ['Lex Luthor', 'Doomsday']
Spider-Man -> ['Green Goblin', 'Venom']
    Batman   -> ['Joker', 'Bane']
Wolverine  -> ['Sabretooth', 'Magneto', 'Mystique']
Captain America -> ['Red Skull', 'Winter Soldier']

--------------------------------------------------------------------------------
                  The Enemies of My Allies are My Enemies
--------------------------------------------------------------------------------

Wonder Woman -> ['Cheetah', 'Ares', 'Lex Luthor', 'Doomsday', 'Joker', 'Bane']
Black Widow -> ['Taskmaster', 'Red Guardian', 'Red Skull', 'Winter Soldier']
Captain Marvel -> ['Thanos', 'Yon-Rogg']
Storm -> ['Magneto', 'Apocalypse', 'Sabretooth', 'Magneto', 'Mystique']
Superman -> ['Lex Luthor', 'Doomsday', 'Joker', 'Bane', 'Cheetah', 'Ares']
Spider-Man -> ['Green Goblin', 'Venom', 'Red Skull', 'Winter Soldier']
Batman -> ['Joker', 'Bane', 'Lex Luthor', 'Doomsday', 'Cheetah', 'Ares']
Wolverine -> ['Sabretooth', 'Magneto', 'Mystique', 'Magneto', 'Apocalypse']
Captain America -> ['Red Skull', 'Winter Soldier']
```

##### 示例 2：盟友的盟友就是我的朋友。

```python
#### 构建一个字典来存储扩展后的朋友
allies_friends = {}
for hero, details in superheroes.items():
    allies = details["allies"]
    for ally in [hero] + allies:
        if ally in superheroes:
            # 查找当前英雄盟友的朋友，排除英雄自身
            friends = set(superheroes[ally]["allies"]) - set([hero])
            allies_friends.setdefault(hero, []).extend(friends)

#### 打印原始盟友
print('-'*80)
print(f"{'Original Allies':^80}")
print('-'*80)
for hero, details in superheroes.items():
    # 打印每个英雄的盟友
    print(f"{hero:^10} -> {details['allies']}")

#### 打印扩展后的盟友（朋友）
print('-'*80)
print(f"{'The Allies of My Allies are My Friends':^80}")
print('-'*80)
for hero, friends in allies_friends.items():
    # 打印扩展后的朋友列表，排除重复项
    print(f"{hero:^10} -> {set(friends)}")
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/4wsy98ra

提供的代码旨在构建一个字典 `allies_friends`，用于存储基于每个英雄盟友的扩展朋友列表。算法遍历 `superheroes` 字典中的每个英雄及其详细信息。对于每个英雄，它检索其盟友列表。然后，它检查每个盟友是否作为键存在于 `superheroes` 字典中，如果存在，则通过集合运算从其盟友中减去英雄自身来查找他们的朋友。

`setdefault()` 函数用于扩展 `allies_friends` 字典中当前英雄的朋友列表。它确保如果该英雄尚未成为 `allies_friends` 字典中的键，则创建一个新的空列表作为默认值。这允许轻松扩展朋友列表而不覆盖现有朋友。最后，代码通过遍历 `allies_friends` 字典并使用集合排除重复项，打印每个英雄的原始盟友和扩展后的盟友（包含朋友）。

```
--------------------------------------------------------------------------------
                              Original Allies
--------------------------------------------------------------------------------

Wonder Woman -> ['Superman', 'Batman']
Black Widow -> ['Captain America', 'Hawkeye']
Captain Marvel -> ['Iron Man', 'Thor']
    Storm    -> ['Wolverine', 'Cyclops']
  Superman   -> ['Batman', 'Wonder Woman']
Spider-Man -> ['Iron Man', 'Captain America']
    Batman   -> ['Superman', 'Wonder Woman']
Wolverine  -> ['Professor X', 'Cyclops', 'Storm', 'Jean Grey']
Captain America -> ['Iron Man', 'Thor']

--------------------------------------------------------------------------------
                     The Allies of My Allies are My Friends
--------------------------------------------------------------------------------

Wonder Woman -> {'Superman', 'Batman'}
Black Widow -> {'Iron Man', 'Captain America', 'Hawkeye', 'Thor'}
Captain Marvel -> {'Iron Man', 'Thor'}
    Storm    -> {'Cyclops', 'Professor X', 'Wolverine', 'Jean Grey'}
  Superman   -> {'Batman', 'Wonder Woman'}
Spider-Man -> {'Captain America', 'Iron Man', 'Thor'}
    Batman   -> {'Superman', 'Wonder Woman'}
Wolverine  -> {'Storm', 'Professor X', 'Cyclops', 'Jean Grey'}
Captain America -> {'Iron Man', 'Thor'}
```

##### 示例 3：拥有相同超能力的英雄是伙伴。

```python
#### 构建一个字典来存储超能力伙伴
superpower_buddies = {}
for hero, details in superheroes.items():
    powers = details["powers"]
    for power in powers:
        superpower_buddies.setdefault(power, []).append(hero)

print('-'*80)
print(f"{'Heroes with same superpowers are buddies':^80}")
print('-'*80)
for power, buddies in superpower_buddies.items():
    print(f"|{power.title():^20}| {', '.join(buddies):<56}|")
    print('-'*80)
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/4mvsck3s

该代码旨在构建一个字典 `superpower_buddies`，用于存储共享相同超能力的超级英雄。算法遍历 `superheroes` 字典中的每个英雄及其详细信息。对于每个英雄，它检索其能力列表。然后，它遍历每个能力，并使用 `append()` 函数将该英雄添加到 `superpower_buddies` 字典中与该能力关联的伙伴列表中。

`setdefault()` 函数确保如果该能力尚未成为 `superpower_buddies` 字典中的键，则创建一个新的空列表作为默认值。最后，代码打印 `superpower_buddies` 字典，显示每种能力及其对应的伙伴。它使用 | 字符分隔能力和伙伴列，将输出格式化为类似表格的结构。

```
--------------------------------------------------------------------------------
                Heroes with same superpowers are buddies
--------------------------------------------------------------------------------
|Superhuman Strength| Wonder Woman, Captain Marvel, Superman, Captain America |
--------------------------------------------------------------------------------
|    Lasso Of Truth | Wonder Woman                                          |
--------------------------------------------------------------------------------
|            Flight | Wonder Woman, Captain Marvel, Storm, Superman          |
--------------------------------------------------------------------------------
|         Master Spy | Black Widow                                           |
--------------------------------------------------------------------------------
|Hand-To-Hand Combat| Black Widow                                           |
--------------------------------------------------------------------------------
|         Espionage | Black Widow                                           |
--------------------------------------------------------------------------------
| Energy Projection | Captain Marvel                                        |
--------------------------------------------------------------------------------
|WeatherManipulation| Storm                                                 |
--------------------------------------------------------------------------------
| Energy Absorption | Storm                                                 |
--------------------------------------------------------------------------------
|        Heat Vision | Superman                                             |
--------------------------------------------------------------------------------
```

| | |
|---|---|
| 墙壁攀爬 | 蜘蛛侠 |
| 蜘蛛感应 | 蜘蛛侠 |
| 发射蛛网 | 蜘蛛侠 |
| 智慧 | 蝙蝠侠 |
| 财富 | 蝙蝠侠 |
| 武术 | 蝙蝠侠 |
| 再生能力 | 金刚狼 |
| 艾德曼合金爪 | 金刚狼 |
| 感官增强 | 金刚狼 |
| 盾牌投掷 | 美国队长 |
| 领导力 | 美国队长 |

▶ 示例 4：按首次登场年份对超级英雄进行排序。

```python
#### 创建一个基于首次登场年份排序的键列表
debut_dict = {key: superheroes[key]["debut"] for key in superheroes.keys()}
sorted_keys = sorted(debut_dict.keys(), key=debut_dict.get)
#### 打印按首次登场年份排序的超级英雄表格
print('-'*30)
print(f"{'Heroes sorted by debut year':^30}")
print('-'*30)
print(f"{'Superhero':^15} | {'Debut Year':^15}")
print('-'*30)
for key in sorted_keys:
    print(f"{key:<15} | {superheroes[key]['debut']:^15}")
print('-'*30)
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/dshc9uf4

这段代码首先创建了一个字典 `debut_dict` 来存储超级英雄的首次登场年份。字典推导式 `{key: superheroes[key]["debut"] for key in superheroes.keys()}` 遍历 `superheroes` 字典的键，并将对应的首次登场年份赋值给 `debut_dict` 中的每个键。这一步有效地提取了每个超级英雄的首次登场年份，类似于我们之前讨论过的列表推导式。

代码的第二行使用 `sorted()` 函数根据 `debut_dict` 中的值（首次登场年份）对键进行排序。`key` 参数被设置为 `debut_dict.get`，它检索每个键对应的值（首次登场年份）。这个排序步骤确保超级英雄按照首次登场年份的升序排列。代码的最后一块通过遍历排序后的键列表并应用一些格式化增强来打印表格。

```
-----------------------------------
Heroes sorted by debut year
-----------------------------------
Superhero | Debut Year
-----------------------------------
Superman | 1938
Batman | 1939
Wonder Woman | 1941
Captain America | 1941
Spider-Man | 1962
Black Widow | 1964
Captain Marvel | 1968
Wolverine | 1974
Storm | 1975
-----------------------------------
```

来吧！当你探索更多示例并享受揭开字典迷人世界及其所有不可思议的功能和可能性的美妙时光时，让你的想象力自由翱翔！准备好体验数据组织和检索的魔力吧！

### 5.6 动手实践时间！

> 提供一些有趣且引人入胜的编码练习，用于练习列表、元组和集合。每个练习都应提供问题陈述和预期输出的示例。⁹²

1.  **列表操作**：给定一个数字列表，编写一个程序执行以下操作：
    -   从列表中移除所有偶数。
    -   将列表中剩余的每个数字平方。
    -   返回更新后的列表。

    示例：

    ```
    输入：[1, 2, 3, 4, 5, 6, 7, 8]
    输出：[1, 9, 25, 49]
    ```

2.  **元组连接**：给定两个元组，编写一个程序将它们连接起来并返回一个新的元组。示例：

    ```
    输入：
    元组1：(1, 2, 3)
    元组2：(4, 5, 6)
    输出：(1, 2, 3, 4, 5, 6)
    ```

3.  **字符串集合操作**：给定两个字符串集合，执行以下操作并打印结果：
    -   并集：找出两个集合的并集。
    -   交集：找出两个集合之间的共同字符串。
    -   差集：找出在第一个集合中但不在第二个集合中的字符串。

    示例：

    ```
    输入：
    集合1：{"apple", "banana", "orange"}
    集合2：{"orange", "grape", "kiwi"}
    输出：
    并集：{"apple", "banana", "orange", "grape", "kiwi"}
    交集：{"orange"}
    差集：{"apple", "banana"}
    ```

4.  **列表过滤**：给定一个数字列表，编写一个程序过滤出所有大于10的质数，并返回一个新列表。示例：

    ```
    输入：[5, 12, 8, 17, 3, 20, 41]
    输出：[5, 12, 8, 3, 20]
    ```

5.  **唯一排列**：给定一个数字列表，编写一个程序生成这些数字的所有唯一排列。示例：

    ```
    输入：[1, 2, 3]
    输出：[[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
    ```

6.  **元组排序**：给定一个包含姓名和年龄的元组列表，编写一个程序根据年龄降序对元组进行排序。示例：

    ```
    输入：[("John", 25), ("Alice", 30), ("Bob", 22)]
    输出：[("Alice", 30), ("John", 25), ("Bob", 22)]
    ```

7.  **多集合操作**：给定一个集合列表，编写一个程序执行以下操作并打印结果：
    -   并集：找出所有集合的并集。
    -   交集：找出所有集合的共同元素。
    -   差集：找出存在于第一个集合中但不在任何其他集合中的元素。

    示例：

    ```
    输入：
    集合：[{1, 2, 3}, {2, 3, 4}, {3, 4, 5}]
    输出：
    并集：{1, 2, 3, 4, 5}
    交集：{3}
    差集：{1}
    ```

8.  **列表重排**：给定一个字符串列表，编写一个程序以这样的方式重排字符串：每个字符串都以前一个字符串的最后一个字符开头。如果没有这样的字符串，则继续使用列表中任何未使用的字符串。示例：

    ```
    输入：["apple", "orange", "banana", "rhino", "elephant", "tiger"]
    输出：["apple", "elephant", "tiger", "rhino", "orange", "banana"]
    ```

9.  **唯一组合**：给定一个数字列表，编写一个程序生成列表中所有长度为 k 的唯一组合。示例：

    ```
    输入：[1, 2, 3], k = 2
    输出：[[1, 2], [1, 3], [2, 3]]
    ```

10. **元组操作**：给定一个包含姓名和分数的元组列表，编写一个程序找出每个姓名的平均分，并返回一个格式为 (姓名, 平均分) 的元组列表，按平均分降序排序。示例：

    ```
    输入：[("John", 80), ("Alice", 90), ("Bob", 75), ("Alice", 95)]
    输出：[("Alice", 92.5), ("John", 80), ("Bob", 75)]
    ```

11. **列表分区**：给定一个数字列表，编写一个程序将列表分区成子列表，使得每个子列表的总和小于或等于给定的最大值 *k*。子列表应尽可能平衡。示例：

    ```
    输入：[1, 2, 3, 4, 5, 6, 7, 8, 9, 10], k = 15
    输出：[[1, 2, 3, 4, 5], [6, 7], [8, 9], [10]]
    ```

12. **矩阵操作**：给定两个表示为列表的列表的矩阵，编写一个程序执行矩阵操作，如加法、减法和乘法。示例：

    ```
    输入：
    矩阵 A：[[1, 2, 3], [4, 5, 6], [7, 8, 9]]
    矩阵 B：[[9, 8, 7], [6, 5, 4], [3, 2, 1]]
    输出：
    加法：[[10, 10, 10], [10, 10, 10], [10, 10, 10]]
    减法：[[-8, -6, -4], [-2, 0, 2], [4, 6, 8]]
    乘法：[[30, 24, 18], [84, 69, 54], [138, 114, 90]]
    ```

> 提供一些有趣且引人入胜的编码练习，用于练习字符串和字典，包括嵌套字典。每个练习都应提供问题陈述和预期输出的示例。⁹³

1.  **单词计数器**：编写一个程序，接受一个字符串作为输入，并计算字符串中每个单词的频率。示例：

    ```
    输入："I love to code, code, and code!"
    输出：{'I': 1, 'love': 1, 'to': 1, 'code': 3, 'and': 1}
    ```

2.  **字典合并器**：编写一个程序，接受两个字典作为输入，并将它们合并成一个字典。如果一个键同时存在于两个字典中，则将值连接为一个列表。示例：

    ```
    输入：
    dict1 = {'A': 1, 'B': 2, 'C': 3}
    dict2 = {'B': 4, 'D': 5}
    输出：{'A': 1, 'B': [2, 4], 'C': 3, 'D': 5}
    ```

3.  **嵌套字典访问**：编写一个程序，使用键列表从嵌套字典中访问值。示例：

    ```
    输入：
    data = {'person': {'name': 'John', 'age': 25, 'address': {'city': 'New York', 'country': 'USA'}}}
    keys = ['person', 'address', 'city']
    输出：'New York'
    ```

4.  **字符频率计数器**：编写一个程序，接受一个字符串作为输入，并计算字符串中每个字符的频率。示例：

    ```
    输入："Hello, World!"
    输出：{'H': 1, 'e': 1, 'l': 3, 'o': 2, ',': 1, ' ': 1, 'W': 1, 'r': 1, 'd': 1, '!': 1}
    ```

5.  **字典操作**：编写一个程序，对字典执行各种操作。程序应显示一个选项菜单供用户选择。示例：

    ```
    输入：
    my_dict = {'A': 1, 'B': 2}
    输出：
    {'A': 1, 'B': 2, 'C': 3} # 添加 {'C': 3} 之后
    {'A': 1, 'B': 5} # 将 'B' 更新为 5 之后
    {'A': 1} # 移除 'B' 之后
    键 'A' 存在于字典中：True
    键 'B' 存在于字典中：False
    ```

6.  **变位词检查器**：编写一个程序，接受两个字符串作为输入，并确定它们是否互为变位词。变位词是通过重新排列另一个单词或短语的字母而形成的单词或短语。示例：

    ```
    输入："listen", "silent"
    输出：True
    ```

7.  **字符替换**：编写一个程序，接受一个字符串，并将所有出现的指定字符替换为另一个字符。示例：

    ```
    输入："Hello, World!"，将 'l' 替换为 'x'
    输出："Hexxo, Worxd!"
    ```

### 字典反转

编写一个程序，接收一个字典作为输入，并返回一个新的字典，其中键和值互换。示例：

```
输入: {'A': 1, 'B': 2, 'C': 3}
输出: {1: 'A', 2: 'B', 3: 'C'}
```

### 元音计数器

编写一个程序，接收一个字符串作为输入，并计算字符串中元音字母（a, e, i, o, u）的数量。示例：

```
输入: "Hello, World!"
输出: 3
```

### 嵌套字典更新

编写一个程序，根据指定条件更新嵌套字典的值。示例：

```
输入:
data = {'A': {'score': 80}, 'B': {'score': 90}, 'C': {'score': 70}}
threshold = 75
输出: {'A': {'score': 'Pass'}, 'B': {'score': 'Pass'}, 'C': {'score': 'Fail'}}
```

### 嵌套字典搜索

编写一个程序，在嵌套字典中搜索特定值，并返回找到该值的对应键。示例：

```
输入:
data = {'A': {'score': 80}, 'B': {'score': 90}, 'C': {'score': 80}, 'D': {'score': 70}}
target = 80
输出: ['A', 'C']
```

### 高频词移除

编写一个程序，接收一个字符串作为输入，并移除出现频率最高的单词。如果有多个单词具有相同的最高频率，则全部移除。示例：

```
输入: "The quick brown fox jumps over the lazy dog. The dog barks loudly."
输出: "quick brown fox jumps over the lazy. barks loudly."
```

## 模块化事务 6

### 6.1 模块化与可重用性

> 简要解释模块化和可重用性的概念，以及它们在编程项目中为何有用。然后，使用现实世界的类比，以友好而简洁的方式解释实现这些概念的各种方法。⁹⁴

可重用性和模块化就像是软件开发中的行业秘诀，尤其对于大型复杂项目而言。它们带来了一系列好处，让程序员的工作变得更轻松。

当你编写可重用的代码时，你不必每次都从头开始。通过使用现有的解决方案而不是重新发明轮子，你可以节省大量的时间和精力。而通过模块化，你可以将代码分解成更小、更易管理的部分。这就像拥有完美契合的拼图碎片。这使得代码更容易理解、维护和修复出现的任何错误。此外，你可以在项目的不同部分重用这些模块化的代码块。

因此，在处理那些大型项目时，拥抱可重用性和模块化是关键。它帮助你更聪明地工作，无缝协作，并让你的代码在长期内保持出色。在 Python 中，有许多很棒的技术和实践可以将这些想法付诸实践：

1.  **函数**：函数就像厨房里的专用工具。它们封装特定的任务，并且可以在不同的食谱中重复使用。类似地，在编程中，函数封装特定的操作，促进代码的可重用性。通过使用函数，程序员可以编写模块化的代码，这些代码可以轻松重用，从而更容易处理更大、更复杂的项目。
2.  **类与面向对象编程 (OOP)**：OOP 中的类就像建筑工地上的专业工人。每个工人都有特定的角色和专长。类似地，类将数据和行为封装到对象中，促进代码重用。通过利用类和对象，程序员可以创建模块化和可扩展的代码，从而更容易管理大型项目中的复杂性。
3.  **模块和包**：模块和包就像带有标签隔间的工具箱，用于存放不同的工具。它们提供了一种组织和打包相关代码组件的方式，促进代码的可重用性。通过使用模块和包，程序员可以轻松找到和重用代码功能，从而实现大型项目的高效开发和维护。
4.  **库和框架**：库和框架就像图书馆或书店里的书籍。程序员不必从头开始编写所有内容，而是可以利用现有的库和框架，这些库和框架为特定任务提供了预构建的代码和功能。通过利用这些资源，程序员可以节省时间和精力，加速大型项目的开发过程。
5.  **设计模式**：设计模式就像建筑的蓝图。它们为软件设计中的常见问题提供了经过验证的解决方案。通过遵循既定的设计模式，程序员可以编写模块化和可扩展的代码来处理复杂的需求。设计模式促进了代码的可重用性和可维护性，使其对于更大、更复杂的项目至关重要。
6.  **关注点分离**：关注点分离就像将项目分配给具有特定专业领域的专家。通过将程序分解成更小的模块，每个模块负责特定的任务或功能，程序员可以实现代码的模块化和可重用性。这种方法使得大型项目中的代码组织、协作和维护变得更好。

通过运用这些技术和实践，Python 开发人员可以创建易于理解、维护和扩展的可重用和模块化代码。这些概念也有助于提高整体代码质量、协作性和可扩展性。

> 哇！这是一份令人印象深刻的强大理念清单。不过，由于我还在学习入门知识，请从列表中推荐一两个我作为初学者应该开始学习的项目，然后以轻松有趣的方式描述每个项目的关键组成部分。⁹⁵

当然！作为初学者，我建议从函数和类开始。这些概念是编程的基础构建块，将为你理解更高级的主题打下坚实的基础。

1.  **函数**：函数就像编程世界里的美食食谱。就像食谱指导你制作美味佳肴一样，函数指导计算机执行特定任务。把函数想象成你程序中的小程序。它们有一个名字和一组执行特定操作的指令。函数可以接受输入（食材）并产生输出（最终菜肴）。最棒的是？一旦你创建了一个函数，你可以一遍又一遍地使用它，节省你的时间和精力。以下是关于 Python 中函数的一些更技术性的细节：

    -   **专用求解器**：函数就像专用的问题求解器。它们接受输入（参数）并对其执行特定操作以产生输出（返回值）。函数有助于将问题的复杂性分解成可管理的部分。你可以将它们想象成代码中的小程序，可以在需要时随时调用和重用。函数使用 `def` 语句定义。
    -   **返回值：** 函数可以使用 `return` 语句返回值。这允许它们产生一个可以在代码其他部分使用的结果或输出。就像函数在执行任务后给你回赠一份礼物。
    -   **参数：** 函数可以接受参数，这些参数是在调用函数时提供的输入。参数允许你将值传递给函数，为函数提供必要的数据。就像给函数提供指令或信息来指导其行动。
    -   **Lambda 函数：** Lambda 函数，也称为匿名函数，是紧凑的内联函数，不需要正式的 `def` 语句。它们使用 `lambda` 关键字定义，对于简单的单行操作非常有用。Lambda 函数就像短小精悍的助手，可以快速地帮助你，无需太多仪式。

2.  **类：** 想象一个你可以创造自己的超级英雄，拥有独特力量和能力的世界。这正是类在编程中允许你做的事情。类就像一个蓝图，定义了你自定义超级英雄（对象）的属性（特征）和方法（超能力）。它将相关的数据和行为封装到一个单一的实体中。使用类，你可以创建多个实例（单个超级英雄副本），它们共享类定义的相同属性和能力。以下是关于 Python 中类的一些更技术性的细节：

    -   **强大的模板：** 在 OOP 中，类充当创建对象的模板。它们定义了描述对象状态的属性（变量）和定义其行为的方法（函数）。就像在建造建筑之前设计蓝图一样。类使用 `class` 语句定义。
    -   **构造函数：** 构造函数是用于初始化对象的特殊方法。它们在创建对象时被调用，并允许你设置对象属性的初始状态或值。构造函数确保对象被正确初始化并准备好使用。就像为创建具有预定义设置的对象创建蓝图。
    -   **属性：** 在 OOP 中，对象具有存储数据的属性。属性代表对象的特征或特性。它们可以是与对象关联的变量，并保存信息。就像一个对象具有不同的特征，如颜色、大小或类型。
    -   **方法：** 方法是在类内部定义的函数，用于执行与对象相关的操作或动作。它们可以操作对象的数据、与其他对象交互，或提供特定于对象目的的功能。就像一个对象具有它可以执行的能力或行为。

从函数和类开始将让你获得编写可重用和模块化代码的实践经验。它将使你能够将复杂任务分解成更小、更易管理的部分，并为进一步探索激动人心的编程世界奠定坚实的基础。所以，系上你的围裙，披上你的斗篷，投入到美食函数的乐趣和英雄类的冒险中去吧！

### 6.2 函数

> 好的。那么，让我们从一些代码示例开始，看看函数的实际应用吧！考虑使用与社交网络相关的概念来说明你之前列出的项目。可以随意使用有趣的哈利·波特冷知识和随机功能。⁹⁶

当然可以！请看下面的示例。

-   ▸ **专用求解器：** 这里有一些示例来说明这个概念。

```python
#### 示例 1：标记好友
import random

#### 使用 'def' 语句定义一个随机标记好友的函数
def tag_friend():
    friends = ["Alice", "Bob", "Charlie", "David", "Eve"]
    tagged_friend = random.choice(friends)
    # 显示结果
    print("你标记了一位好友：", tagged_friend)

#### 使用示例
print("\n=== 标记好友 ===")
for _ in range(5):
    tag_friend()
```

在这个示例中，函数 `tag_friend()` 使用 `def` 语句定义，没有输入参数，由空括号 () 表示。这个函数充当一个专用求解器，用于解决从用户网络中随机选择并标记好友的问题。它利用 `random` 库中的 `random.choice()` 函数来完成此任务。

通过在循环中多次调用 `tag_friend()` 函数，你可以重复标记不同的好友，从而有效地重用代码并节省代码空间。这种方法将好友选择和标记的逻辑封装到一个可重用的函数中，提高了代码的模块化和可维护性。通过将此功能封装在函数中，你可以随时轻松调用它，避免在程序中重复编写相同的代码。

```
你标记了一位好友： Charlie
你标记了一位好友： Eve
你标记了一位好友： Charlie
你标记了一位好友： Bob
你标记了一位好友： Alice
```

```python
#### 示例 2：接收通知
import datetime, time

#### 定义一个获取通知日期时间的函数
def get_notification_datetime():
    current_datetime = datetime.datetime.now()
    notification_datetime = current_datetime.strftime("%d/%b/%Y %H:%M:%S")
    # 显示结果
    print("收到新通知的时间：", notification_datetime)
    time.sleep(random.randint(0, 10))  # 在下一次调用前等待几秒钟

#### 使用示例
print("\n=== 获取通知 ===")
for _ in range(3):
    get_notification_datetime()
```

在这个示例中，函数 `get_notification_datetime()` 获取当前日期时间并将其格式化为 'dd/mmm/yyyy hh:mm:ss'。这个函数充当一个专用求解器，用于解决提取收到通知的时间戳的问题。为了完成此任务，它利用 `datetime` 库中的 `datetime.datetime.now()` 函数获取当前日期时间，并使用 `strftime()` 方法根据指定格式进行格式化。然后，使用更新后的打印输出显示格式化后的通知日期时间。

通过在循环中多次调用 `get_notification_datetime()` 函数，你可以模拟在不同时间收到通知，从而有效地重用代码，而无需重复编写相同的代码行。这种方法促进了代码重用，消除了冗余，并确保了更高效和简洁的代码库。

```
=== 获取通知 ===
收到新通知的时间： 09/Jun/2023 02:49:37
收到新通知的时间： 09/Jun/2023 02:49:45
收到新通知的时间： 09/Jun/2023 02:49:51
```

在 PythonTutor 上可视化此代码的逐步执行：https://tinyurl.com/ye29dv4m

##### ▶ 返回值：这里有一些示例来说明这个概念。

```python
#### 示例 1：获取用户信息
def get_user_info():
    # 模拟从社交媒体平台检索一些用户信息
    name = "Harry Potter"
    age = 17
    return name, age

#### 示例 2：获取头像图片
def get_profile_picture():
    # 模拟检索用户的头像图片
    picture_url = "https://twitter.com/Official_HPWiki/photo"
    return picture_url

#### 示例 3：获取好友数量
def get_friends_count():
    # 模拟检索用户网络中的好友数量
    friends = ["Hermione", "Ron", "Neville", "Luna"]
    return len(friends)

#### 主函数
def main():
    # 获取用户资料数据
    name, age = get_user_info()
    picture_url = get_profile_picture()
    friends_count = get_friends_count()

    # 显示用户资料
    print("==== 用户信息 ====")
    print("姓名：", name)
    print("年龄：", age)
    print("头像：", picture_url)
    print("好友数量：", friends_count)

#### 调用主函数
main()
```

在示例 1 中，`get_user_info()` 函数模拟从社交媒体平台检索用户信息。在这个示例中，我们假设获取了用户的 `name` 和 `age`。通过使用 `return` 语句，函数可以同时返回多个值，在本例中是一个字符串和一个数字。

在示例 2 中，定义了函数 `get_profile_picture()` 来模拟从社交媒体平台检索用户的头像图片；这里，我们假设它返回图片的 URL，即 `picture_url` 字符串。

在示例 3 中，定义了函数 `get_friends_count()` 来模拟获取用户在社交媒体平台上的好友数量。这里的 `return` 语句返回好友数量，对应于使用 `len()` 函数获取的 `friends` 列表的长度。

最后，`main()` 函数作为程序的入口点。在 Python 中，通常有一个 `main()` 函数作为执行程序主要逻辑的中央控制点。

在提供的代码片段中，`main()` 函数负责协调其他函数的执行。它调用 `get_user_info()`、`get_profile_picture()` 和 `get_friends_count()` 函数来获取用户信息、头像图片 URL 和好友数量。我们将返回值赋给变量（`name`、`age`、`picture_url`、`friends_count`），并使用 `print()` 语句显示用户资料。

拥有一个 `main()` 函数可以提高代码的组织性和可读性。它将程序的主要控制逻辑与函数定义分开，使代码更易于理解和维护。此外，它还允许更好的代码结构和模块化，促进了良好的编程实践。

```
==== 用户信息 ====
姓名： Harry Potter
年龄： 17
头像： https://twitter.com/Official_HPWiki/photo
好友数量： 4
```

在 PythonTutor 上可视化此代码的逐步执行：https://tinyurl.com/2p8bj2k9

##### ▶ 参数：这里有一些示例来说明这个概念。

```python
import random

#### 预先构建的用户、帖子、ID 和评论列表
users = ["Harry Potter", "Hermione Granger", "Ron Weasley", "Luna Lovegood"]
posts = {
    123: "I solemnly swear that I am up to no good.",
    456: "Happiness can be found, even in the darkest of times, if one only remembers to turn on the light.",
    789: "It is our choices, Harry, that show what we truly are, far more than our abilities.",
    101112: "We've all got both light and dark inside us. What matters is the part we choose to act on.",
}
comments = [
    ("Hermione Granger", "That's a brilliant quote!"),
    ("Ron Weasley", "Couldn't agree more, mate!"),
    ("Luna Lovegood", "Such wisdom in those words."),
    ("Harry Potter", "I'm glad these quotes resonate with everyone."),
]

#### 发送好友请求的函数
def send_friend_request(sender, receiver):
    print(f"[{sender}] 向 [{receiver}] 发送了好友请求")

#### 打印帖子的函数
def print_post(post_id):
    label = ' 帖子 ID: %s ' % (post_id)
    print(f"{label:{'-'}{'^'}{80}}")
    print(f"{posts[post_id]}")
    print('-'*80)

#### 点赞帖子的函数
def like_post(user, post_id):
    print(f"{user} 点赞了 ID 为 {post_id} 的帖子")

#### 评论帖子的函数
def comment_on_post(user, post_id, comment):
    print(f"{user} 评论了 ID 为 {post_id} 的帖子：{comment}")

#### 主函数
def main():
    # 重复执行多次操作
    for _ in range(5):
        sender = random.choice(users)
        receiver = random.choice(users)
        post_id = random.choice([key for key in posts.keys()])
        commenter, comment = random.choice(comments)

        print_post(post_id)
        like_post(sender, post_id)
        comment_on_post(commenter, post_id, comment)
        send_friend_request(sender, receiver)
        print()

#### 调用主函数
main()
```

在第一个示例中，`send_friend_request()` 函数接受两个参数：sender 和 receiver。这些参数代表涉及的哈利·波特角色。

好友请求。通过向函数传递适当的值，你可以模拟一个角色向另一个角色发送好友请求。

第二个示例 `like_post()` 演示了一个接受用户和 `post_id` 参数的函数。用户参数代表点赞帖子的角色，而 `post_id` 参数指定了帖子的ID。通过提供必要的值，你可以模拟一个角色点赞特定帖子。

`comment_on_post()` 函数接受用户、`post_id` 和评论参数。这些参数允许你指定评论的用户、评论所在的帖子ID以及评论的内容。通过向函数传递适当的值，你可以模拟一个角色在特定帖子上发表特定评论。

最后，`main()` 函数使用 `for` 循环来重复执行多次操作。在每次迭代中，该函数从用户列表中随机选择发送者和接收者，从帖子列表中随机选择一个帖子，从ID列表中随机选择一个ID，以及从评论列表中随机选择一条评论。然后，它使用随机选择的值调用相应的函数（`send_friend_request()`、`like_post()` 和 `comment_on_post()`）。

通过重复这个过程，代码模拟了使用随机用户、帖子、ID和评论来发送好友请求、点赞帖子和评论帖子。这展示了参数如何允许你向函数提供不同的值，使其在各种场景中具有适应性和可重用性。

```
-------------------------------- Post ID: 789 --------------------------------
It is our choices, Harry, that show what we truly are, far more than our abilities.
--------------------------------------------------------------------------------
Ron Weasley liked post with ID 789
Luna Lovegood commented on post with ID 789: Such wisdom in those words.
[Ron Weasley] has sent a friend request to [Ron Weasley]

-------------------------------- Post ID: 123 --------------------------------
I solemnly swear that I am up to no good.
--------------------------------------------------------------------------------
Luna Lovegood liked post with ID 123
Luna Lovegood commented on post with ID 123: Such wisdom in those words.
[Luna Lovegood] has sent a friend request to [Hermione Granger]

-------------------------------- Post ID: 456 --------------------------------
Happiness can be found, even in the darkest of times, if one only remembers to turn on the light.
--------------------------------------------------------------------------------
Hermione Granger liked post with ID 456
Luna Lovegood commented on post with ID 456: Such wisdom in those words.
[Hermione Granger] has sent a friend request to [Ron Weasley]

----------------------------- Post ID: 101112 -----------------------------
We've all got both light and dark inside us. What matters is the part we
choose to act on.

---------------------------------------------------------------------------
Luna Lovegood liked post with ID 101112
Harry Potter commented on post with ID 101112: I'm glad these quotes resonate
with everyone.
[Luna Lovegood] has sent a friend request to [Hermione Granger]

----------------------------- Post ID: 123 -----------------------------
I solemnly swear that I am up to no good.

---------------------------------------------------------------------------
Luna Lovegood liked post with ID 123
Hermione Granger commented on post with ID 123: That's a brilliant quote!
[Luna Lovegood] has sent a friend request to [Harry Potter]
```

在 PythonTutor 上可视化此代码的逐步执行：https://tinyurl.com/mtu2uha9

### Lambda 函数：以下是一些示例来说明这个概念。

```
#### 示例 1：按名字长度对朋友进行排序
friends = ["Harry Potter", "Hermione Granger", "Ron Weasley", "Draco Malfoy"]

#### 使用 lambda 函数根据名字长度对朋友列表进行排序
sorted_friends = sorted(friends, key=lambda x: len(x))

#### 打印排序后的朋友列表
print("\n=== 按名字长度排序的朋友 ===")
for friend in sorted_friends:
    print(f"{friend} ({len(friend)})")

#### 示例 2：筛选名字以 'H' 开头的朋友
friends = ["Harry Potter", "Hermione Granger", "Ron Weasley", "Draco Malfoy"]

#### 使用 lambda 函数筛选名字以 'H' 开头的朋友列表
filtered_friends = list(filter(lambda x: x.startswith('H'), friends))

#### 打印筛选后的朋友列表
print("\n=== 名字以 'H' 开头的朋友 ===")
for friend in filtered_friends:
    print(friend)
```

示例 1 演示了将 lambda 函数用作 `sorted()` 函数的 `key` 参数。lambda 函数 `lambda x: len(x)` 接受一个朋友的名字作为输入 `x`，并使用 `len(x)` 返回名字的长度。这个 lambda 函数作为按名字长度对朋友列表进行排序的基础。

示例 2 展示了将 lambda 函数用作 `filter()` 函数的过滤条件。lambda 函数 `lambda x: x.startswith('H')` 接受一个朋友的名字作为输入 `x`，并使用 `startswith('H')` 返回一个布尔值，指示该名字是否以 'H' 开头。这个 lambda 函数用于过滤朋友列表，仅包含那些名字以 'H' 开头的朋友。

```
=== 按名字长度排序的朋友 ===
Ron Weasley (11)
Harry Potter (12)
Draco Malfoy (12)
Hermione Granger (16)

=== 名字以 'H' 开头的朋友 ===
Harry Potter
Hermione Granger
```

在 PythonTutor 上可视化此代码的逐步执行：https://tinyurl.com/3jkk8meu

Lambda 函数是紧凑的内联函数，适用于简单的单行操作。它们提供了一种方便的方式来即时定义函数，而无需正式的 `def` 语句。

### 6.3 类与对象

> 好的。那么让我们继续看一些代码示例，看看类的实际应用吧！考虑使用经典电影和角色知识来说明你之前列出的项目，包括随机功能。97

当然！以下是一些代码示例，展示了在电影知识背景下类的使用。

-   ▸ **强大的模板：** 类就像是创建具有预定义结构对象的强大模板。它们定义了对象的整体结构和行为。一旦你定义了一个类，你就可以使用它来根据需要创建任意数量的该类的实例或对象。每个对象都将拥有自己的数据集，并根据类定义的模板进行行为。

要在 Python 中创建一个类，请使用关键字 `class`，后跟类名和冒号。要在类内定义方法，请使用 `def` 关键字，后跟方法名、括号和任何必需的参数。每个方法的第一个参数应该是 `self`，它存储对执行该方法的实际实例的引用。缩进表示这些方法是类定义的一部分。

那么，事不宜迟，让我们开始为电影系列创建一个强大的模板吧！

```python
class MovieFranchise:
    # Setter 方法
    def set_franchise(self, name, movies):
        self.name = name
        if movies > 0:
            self.movies = movies
        else:
            print(f"Warning: Number of movies for '{name}' franchise must be greater than 0.")
            self.movies = 1
    # Getter 方法
    def get_franchise(self):
        return self.name, self.movies

def main():
    # 创建电影系列
    harry_potter = MovieFranchise()
    harry_potter.set_franchise("Harry Potter", 8)

    star_wars = MovieFranchise()
    star_wars.set_franchise("Star Wars", 9)

    avatar = MovieFranchise()
    avatar.set_franchise("Avatar", -2)

    # 显示电影系列
    print("\n------ 电影系列 ------")
    print(f"{'名称':^14}\t|{'电影数量':^10}")
    print("-----------------------------")
    franchises = [harry_potter, star_wars, avatar]
    for franchise in franchises:
        name, movies = franchise.get_franchise()
        print(f"{name:14}\t|{movies:^10}")
```

### 构造函数

构造函数是对象创建时自动调用的特殊方法。它们用于初始化对象的属性或执行任何必要的设置。让我们创建一个名为 `Character` 的类，并为其添加一个构造函数来初始化角色的姓名和参演的电影。

```python
import random

class Character:
    # 构造函数方法
    def __init__(self, name, movie):
        self.name = name
        self.movie = movie

    # 向用户介绍角色的方法
    def introduce(self):
        greetings = ["Hi, there!", "What's up?", "Hey!", "Yo!", "Howdy!", "Hello!"]
        greeting = random.choice(greetings)
        print(f"{greeting} I'm {self.name} from the movie {self.movie}!")

def main():
    # 创建多个 Character 实例
    dorothy = Character("Dorothy", "The Wizard of Oz")
    james = Character("James Bond", "007 Series")
    sarah = Character("Sarah Connor", "Terminator")
    indy = Character("Indiana Jones", "Indiana Jones")
    leia = Character("Princess Leia", "Star Wars")

    # 展示所有实例如何进行自我介绍
    characters = [dorothy, james, sarah, indy, leia]
    for character in characters:
        character.introduce()

#### 调用 main 函数
main()
```

`__init__` 方法用于定义构造函数，它接受 `self`、`name` 和 `movie` 作为参数。在构造函数内部，属性 `name` 和 `movie` 被赋予作为参数传递的值，使用保留关键字 `self` 来引用正在创建的对象。这确保了 `Character` 类的每个实例都有自己独特的 `name` 和 `movie`。通常的做法是让参数和属性使用相同的名称，尽管它们也可以有不同的名称。

此外，该类实现了 `introduce()` 方法，该方法从 `greetings` 列表中随机选择一个不同的问候语，并用它来介绍角色。这种动态行为为角色与用户的互动增添了一丝惊喜和活力。

进一步地，角色对象的创建是在 `main()` 函数中完成的。定义了每个对象变量，并在调用构造函数时将属性作为参数传递。随后，创建了一个角色列表，并使用循环来执行他们的介绍：

```
Howdy! I'm Dorothy from the movie The Wizard of Oz!
Hi, there! I'm James Bond from the movie 007 Series!
What's up? I'm Sarah Connor from the movie Terminator!
Hey! I'm Indiana Jones from the movie Indiana Jones!
Hello! I'm Princess Leia from the movie Star Wars!
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/mt8fbrzw

### 属性

属性是对象的特征或属性。它们保存着在程序执行的特定时刻决定对象状态的数据。从计算的角度来看，属性可以被视为与对象关联的变量。例如，让我们为 Actor 类定义属性：

```python
class Actor:
    def __init__(self, name, country, oscar):
        # 不可变属性
        self.name = name
        self.country = country
        # 可变属性
        self.oscar = oscar

    def win_oscar(self):
        if not self.oscar:
            self.oscar = True
            print(f"{self.name} has won an Oscar!")
        else:
            print(f"{self.name} already has an Oscar.")

    def __str__(self):
        return f"{self.name:20}\t{self.country:10}\t{'Yes' if self.oscar else 'No'}"
```

在这段代码中，属性 `name` 和 `country` 被认为是不可变的，因为一旦在构造函数中设置，演员的姓名或国籍再改变是没有意义的。这些属性在对象创建时设置一次，并在对象的整个生命周期内保持不变。

另一方面，属性 `oscar` 是可变的，因为它代表了演员的奥斯卡获奖状态，当演员赢得奥斯卡时，可以从 `False` 变为 `True`。`win_oscar()` 方法允许修改此属性，但不能将其改回 `False`，因为一旦授予奖项，就不可能剥夺演员的奖项。

最后，请注意这个类重写了内置方法 `__str__`，以提供 `Actor` 对象的字符串表示，这适用于表格格式的打印输出。当对象需要转换为字符串时，例如在打印或使用字符串格式化时，会调用 `__str__` 方法。通过定义这个方法，我们可以自定义 `Actor` 对象的输出格式，在本例中，是以格式化的类表格结构显示姓名、国籍和奥斯卡状态。

那么现在我们可以编写 `main()` 函数来创建一个演员列表，以表格形式显示他们的信息，更新一些演员的奥斯卡状态，并打印更新后的表格：

```python
def main():
    actors = [
        Actor("Meryl Streep", "United States", True),
        Actor("Daniel Day-Lewis", "United Kingdom", True),
        Actor("Cate Blanchett", "Australia", True),
        Actor("Leonardo DiCaprio", "United States", False),
        Actor("Anthony Hopkins", "United Kingdom", True),
        Actor("Kate Winslet", "United Kingdom", True),
        Actor("Denzel Washington", "United States", True),
        Actor("Julianne Moore", "United States", True),
        Actor("Tom Hanks", "United States", False),
        Actor("Natalie Portman", "Israel", False),
    ]

    print("\n============= Actors' Information =============")
    print(f"{'Name':20}\t{'Country':10}\t{'Oscar?'}")
    print("="*45)
    for actor in actors:
        print(actor)

    print("\n========= Updating Oscar Status =========")
    actors[3].win_oscar()
    actors[4].win_oscar()
    actors[8].win_oscar()

    print("\n========== Updated Actors' Information ==========")
    print("Name\t\tCountry\t\tOscar?")
    print("="*45)
    for actor in actors:
        print(actor)
```

```
============= Actors' Information ==============
Name                Country     Oscar?
===============================================
Meryl Streep        United States  Yes
Daniel Day-Lewis    United Kingdom Yes
Cate Blanchett      Australia      Yes
Leonardo DiCaprio   United States  No
Anthony Hopkins     United Kingdom Yes
Kate Winslet        United Kingdom Yes
Denzel Washington   United States  Yes
Julianne Moore      United States  Yes
Tom Hanks           United States  No
Natalie Portman     Israel         No

========== Updating Oscar Status ==========
Leonardo DiCaprio has won an Oscar!
Anthony Hopkins already has an Oscar.
Tom Hanks has won an Oscar!

========== Updated Actors' Information ==========
Name                Country     Oscar?
===============================================
Meryl Streep        United States  Yes
Daniel Day-Lewis    United Kingdom Yes
Cate Blanchett      Australia      Yes
Leonardo DiCaprio   United States  Yes
Anthony Hopkins     United Kingdom Yes
Kate Winslet        United Kingdom Yes
Denzel Washington   United States  Yes
Julianne Moore      United States  Yes
Tom Hanks           United States  Yes
Natalie Portman     Israel         No
```

在 PythonTutor 上可视化此代码的逐步执行过程：https://tinyurl.com/j4fnxc5m

方法：方法是在类中定义的函数，用于对对象执行特定的操作或运算，它们可以利用自身的属性，或通过输入参数使用其他对象或函数提供的外部数据。方法也可以在执行后返回数据。从计算的角度来看，面向对象编程中的方法封装了定义对象行为的算法逻辑。

为了说明这个概念，让我们创建一个名为 `Movie` 的类，其中包含处理其属性并为用户提供有用信息的方法。这些方法对 `Movie` 对象的属性进行操作，以提取相关信息。例如，我们可以确定其时长、获取电影获得的奥斯卡奖列表，以及识别其制作的世纪。

```python
class Movie:
    # Movie constructor requires name, year, length, and optional list of oscars
    def __init__(self, name, year, length, oscars=None):
        self.name = name
        self.year = year
        self.length = length
        self.oscars = oscars if oscars else []  # Set empty list if oscars==None

    # Add an Oscar award to the movie. Non-return method with confirmation message
    def add_oscar(self, award):
        self.oscars.append(award)
        print(f"Added {award} award to {self.name}")

    # Return the list of Oscars as a comma-separated string
    def get_oscar_list(self):
        return ", ".join(self.oscars)

    # Return the duration category: "Normal", "Long", or "Really long"
    def get_duration(self):
        if self.length < 90:
            return "Normal"  # < 90 minutes
        elif self.length < 180:
            return "Long"  # 90-180 minutes
        else:
            return "Really long"  # > 180 minutes

    # Calculate the century based on the year and return as formatted string
    def get_century(self):
        century = (self.year // 100) + 1
        return f"{century}th century"

    # Return formatted string representation of the movie
    def __str__(self):
        return f"{self.name:<20}\t{self.get_century():<10}\t{self.get_duration():<15}\t{self.get_oscar_list()}"
```

构造函数 `__init__` 接受诸如 `name`、`year`、`length`（以分钟为单位）和 `oscars` 列表等参数。`oscars` 参数的默认值为 `None`，允许在创建对象时省略它。如果未为 `oscars` 提供值，则将其设置为空列表，确保即使在创建对象时未指定奥斯卡奖列表，对象也能用适当的值正确初始化。

另一方面，`add_oscar` 方法通过将奥斯卡奖追加到 `oscars` 列表属性中，将其添加到电影中。它还会打印一条确认消息，表明奖项已添加。

此外，该类提供了几个 getter 方法，这些方法对电影对象的属性进行操作并返回新信息。`get_oscar_list` 方法通过连接 `oscars` 列表属性的元素，将奥斯卡奖列表作为逗号分隔的字符串检索。这使得可以轻松访问电影获得的奖项。

`get_duration` 方法根据其长度属性确定电影的时长类别。它将长度小于 90 分钟的电影归类为“普通”，90 到 180 分钟之间的归类为“长”，超过 180 分钟的归类为“非常长”。这提供了对电影时长的简洁描述。

`get_century` 方法根据其年份属性计算电影制作的世纪。它将年份除以 100，将结果加 1，并将世纪作为格式化字符串返回。这允许用户快速识别电影所属的时间段。

最后，`__str__ 方法提供了电影对象的格式化字符串表示。它返回一个包含电影名称、年份、时长类别和奥斯卡奖列表的字符串。这种字符串表示允许轻松打印或显示电影信息。

总之，`Movie` 类提供了便捷的方法来与电影对象的属性交互，并获取从这些属性派生的附加信息。我们现在可以编写一个 `main()` 函数来使用这个类创建几个 `Movie` 对象，并显示一些关于它们的有用信息。

```python
def main():
    # The lists of Oscars are just illustrative, not the real ones
    movies = [
        Movie("Titanic", 1997, 194, ["Best Picture", "Best Actor"]),
        Movie("The Lord of the Rings", 2003, 201, ["Best Picture"]),
        Movie("Ben-Hur", 1959, 212, ["Best Music", "Best Actress"]),
        Movie("Gravity", 2013, 89, ["Best Actor", "Best Music"]),
        Movie("Gone with the Wind", 1939, 238, ["Best Picture", "Best Music"]),
        Movie("The Shape of Water", 2017, 123),
    ]

    print("Most Awarded Movie List:")
    print("-"*80)
    print("Name\t\t\tPeriod\t\tDuration\t\tOscars")
    print("-"*80)
    for movie in movies:
        print(movie)

    print("\nModifying Awards:")
    movies[5].add_oscar("Best Actor")
    movies[5].add_oscar("Best Actress")

    print("\nUpdated Movie List:")
    print("-"*80)
    print("Name\t\t\tPeriod\t\tDuration\t\tOscars")
    print("-"*80)
    for movie in movies:
        print(movie)

#### Call the main function
main()
```

`main()` 函数创建一个电影对象列表，每个对象代表一部不同的电影，具有名称、年份、长度（以分钟为单位）和一个说明性的奥斯卡奖列表等属性。在电影列表中，电影“水形物语”在初始化时没有提供奥斯卡奖列表，因此它使用构造函数中的默认值，即一个空列表。

然后，代码继续打印获奖最多的电影表格。它遍历电影列表，并调用每个 `Movie` 对象的 `__str__` 方法以获取列格式化的字符串表示。接下来，代码通过调用相应 `Movie` 对象的 `add_oscar()` 方法来修改“水形物语”的奖项。两个新的奥斯卡奖，“最佳男主角”和“最佳女主角”，被添加到其奥斯卡奖列表中。

最后，打印更新后的电影列表，显示对“水形物语”和其余电影的奥斯卡奖所做的更改。

以下是该程序的输出：

```
Most Awarded Movie List:
--------------------------------------------------------------------------------
Name                Period          Duration        Oscars
--------------------------------------------------------------------------------
Titanic             20th century    Really long     Best Picture, Best Actor
The Lord of the Rings 21th century  Really long     Best Picture
Ben-Hur             20th century    Really long     Best Music, Best Actress
Gravity             21th century    Normal          Best Actor, Best Music
Gone with the Wind  20th century    Really long     Best Picture, Best Music
The Shape of Water  21th century    Long

Modifying Awards:
Added Best Actor award to The Shape of Water
Added Best Actress award to The Shape of Water

Updated Movie List:
--------------------------------------------------------------------------------
Name                Period          Duration        Oscars
--------------------------------------------------------------------------------
Titanic             20th century    Really long     Best Picture, Best Actor
The Lord of the Rings 21th century  Really long     Best Picture
Ben-Hur             20th century    Really long     Best Music, Best Actress
Gravity             21th century    Normal          Best Actor, Best Music
Gone with the Wind  20th century    Really long     Best Picture, Best Music
The Shape of Water  21th century    Long            Best Actor, Best Actress
```

在 PythonTutor 上可视化此代码的逐步执行：https://tinyurl.com/3pse4vrt

这些示例展示了在经典电影背景下，如何将类用作包含属性、方法和构造函数的模板。通过利用类和面向对象编程的力量，你可以释放你的创造力，踏上一段充满可能性的激动人心的旅程！

### 6.4 动手实践时间！

> 建议一些有趣且引人入胜的编码练习，以练习函数、返回值、参数和 lambda 表达式。每个练习都应提供问题陈述和预期输出的示例。你可以结合数学或随机性元素，需要导入相关库来解决问题。⁹⁸

### 骰子模拟器
创建一个模拟掷骰子的函数。该函数应接受掷骰子次数作为参数，并返回结果列表。示例：

```
输入：5
输出：[3, 6, 1, 4, 2]
```

### 斐波那契数列
编写一个函数，生成斐波那契数列直到指定的项数。该函数应接受项数作为参数，并返回数列列表。示例：

```
输入：8
输出：[0, 1, 1, 2, 3, 5, 8, 13]
```

### 质数检查器
实现一个函数，检查给定的数字是否为质数。该函数应接受数字作为参数，如果是质数则返回 `True`，否则返回 `False`。示例：

```
输入：17
输出：True
```

### 回文检查器
创建一个函数，判断给定的单词是否为回文。该函数应接受单词作为参数，如果是回文则返回 `True`，否则返回 `False`。示例：

```
输入："radar"
输出：True
```

### 圆面积计算器
编写一个函数，根据给定的半径计算圆的面积。该函数应接受半径作为参数，并返回计算出的面积。示例：

```
输入：5
输出：78.54
```

### 平方和
创建一个 lambda 表达式，计算数字列表的平方和。该 lambda 应接受数字列表作为参数，并返回它们的平方和。示例：

```
输入：[1, 2, 3, 4, 5]
输出：55
```

### 词频统计器
编写一个函数，统计给定句子中每个单词的出现频率，不区分大小写。该函数应接受句子作为参数，并返回一个字典，其中键是单词，值是频率。实现一个菜单函数，提示用户输入句子并调用词频统计器函数。它应显示生成的词频字典。创建一个主函数，在循环中调用菜单函数，允许用户多次执行词频统计，直到选择退出。

函数调用示例：

```
输入："The cat in the hat"
输出：{'the': 2, 'cat': 1, 'in': 1, 'hat': 1}
```

### 字符串反转
实现一个函数，反转给定的字符串。该函数应接受字符串作为参数，并返回反转后的字符串。创建一个菜单函数，提示用户输入字符串并调用字符串反转函数。它应显示反转后的字符串。编写一个主函数，在循环中调用菜单函数，允许用户多次反转字符串，直到选择退出。

函数调用示例：

```
输入："Hello, world!"
输出："!dlrow ,olleH"
```

### 唯一元素
创建一个函数，接受一个数字列表作为输入，并返回一个新列表，其中仅包含原始列表中的唯一元素，且保持相同顺序。开发一个菜单函数，提示用户输入数字列表并调用唯一元素函数。它应显示生成的唯一元素列表。设计一个主函数，在循环中调用菜单函数，允许用户从不同的数字列表中查找唯一元素，直到选择退出。

函数调用示例：

```
输入：[1, 2, 3, 2, 4, 1, 5]
输出：[1, 2, 3, 4, 5]
```

### 平均成绩
编写一个函数，根据给定的成绩列表计算学生的平均成绩。该函数应接受成绩列表作为参数，并以浮点数形式返回平均值。构建一个菜单函数，提示用户输入成绩列表并调用平均成绩函数。它应显示计算出的平均成绩。开发一个主函数，允许用户多次计算平均成绩，直到选择退出。

函数调用示例：

```
输入：[85, 90, 92, 88, 95]
输出：90.0
```

### 凯撒密码
实现一个函数，使用凯撒密码技术加密给定的消息。该函数应接受消息和移位量作为参数，并返回加密后的消息。创建一个菜单函数，提示用户输入消息和移位量，并调用凯撒密码函数。它应显示加密后的消息。编写一个 `main` 函数，在循环中调用菜单函数，允许用户多次使用凯撒密码加密消息，直到选择退出。

函数调用示例：

```
输入：("Hello, world!", 3)
输出："Khoor, zruog!"
```

### 线性方程求解器
创建一个函数，求解形如 $ax + b = 0$ 的线性方程。该函数应接受 $a$ 和 $b$ 的值作为参数，并返回解 $x$。实现一个菜单函数，提示用户输入 $a$ 和 $b$ 的值，并调用线性方程求解器函数。它应显示解 $x$。编写一个 `main` 函数，在循环中调用菜单函数，允许用户多次求解线性方程，直到选择退出。

函数调用示例：

```
输入：(2, 4)
输出：-2.0
```

> 好的。现在建议一些有趣且引人入胜的编码练习来实践面向对象编程（OOP），包括类、构造函数、属性和方法。每个练习都应提供问题陈述和预期输出示例。你可以融入数学或随机元素，需要导入相关库来解决问题。

### 学生成绩计算器
创建一个名为 `Student` 的类，表示学生的信息，包括姓名和成绩列表。实现计算平均成绩、判断学生是否通过（平均成绩 ≥ 60）以及显示学生信息的方法。此外，编写一个 `main` 函数，允许用户通过菜单与 `Student` 对象交互。示例：

▶ 输入：

```
student1 = Student("John Doe", [75, 80, 90, 65, 70])
student1.display_info()  # 显示学生信息
print("Average Grade:", student1.calculate_average_grade()) # 显示平均成绩
print("Passed:", student1.has_passed())  # 检查学生是否通过
```

▶ 输出：

```
Student Name: John Doe
Grades: [75, 80, 90, 65, 70]
Average Grade: 76.0
Passed: False
```

▶ 菜单：

```
1. 添加学生
2. 显示学生信息
3. 计算平均成绩
4. 检查通过状态
5. 退出

请输入您的选择：
```

### 银行交易日志
创建一个名为 `BankAccount` 的类，表示一个银行账户。该类应具有账户号码、账户持有人姓名和余额等属性。实现从账户存款和取款的方法，以及显示账户交易历史（日志）的方法。交易历史应记录账户上进行的所有存款和取款。编写一个 `main` 函数，允许用户通过菜单与 `BankAccount` 对象交互。示例：

▶ 输入：

```
account1 = BankAccount("123456789", "John Doe", 1000.0)
account1.deposit(500.0)  # 存款 $500
account1.withdraw(200.0)  # 取款 $200
account1.deposit(300.0)  # 存款 $300
account1.display_transaction_history()  # 显示交易历史
```

▶ 输出：

```
Transaction History:
-------------------
Deposit:    $500.0
Withdrawal: $200.0
Deposit:    $300.0
```

▶ 菜单：

```
1. 存款
2. 取款
3. 显示交易历史
4. 退出

请输入您的选择：
```

### 库存管理系统
创建一个名为 `Product` 的类，表示库存管理系统中的一个产品。该类应具有产品 ID、名称、数量和价格等属性。实现增加或减少产品数量、计算产品总价值（数量 × 价格）以及显示产品信息的方法。此外，编写一个 `main` 函数，允许用户通过菜单与 `Product` 对象交互。示例：

▶ 输入：

```
product1 = Product("P001", "iPhone", 10, 1000.0)
product1.increase_quantity(5)  # 数量增加 5
product1.decrease_quantity(3)  # 数量减少 3
product1.display_info()  # 显示产品信息

print("Total Value:", product1.calculate_total_value())  # 计算并打印总价值
```

▶ 输出：

```
Product ID: P001
Name: iPhone
Quantity: 12
Price: $1000.0
Total Value: $12000.0
```

▶ 菜单：

```
1. 添加产品
2. 增加数量
3. 减少数量
4. 计算总价值
5. 显示产品信息
6. 退出

请输入您的选择：
```

### 电影知识竞赛游戏
你的任务是创建一个电影知识竞赛游戏。该游戏应通过一系列选择题来测试玩家对流行电影的了解。你需要编写必要的类并实现一个菜单系统，允许用户玩游戏。以下是要求：

a) 创建一个名为 `Question` 的类，表示一个知识竞赛问题。每个问题应具有以下属性：

### 7.1 深入探索

> 到目前为止，这段旅程令人兴奋！但是，既然我已经掌握了Python编程的基础知识（数据类型、变量、控制台数据输入/输出、运算符、条件语句、循环、列表、元组、字符串、字典、函数、类和对象），我接下来应该往哪里走？你能指引我正确的方向吗？请提供一些深入不同学习路径的课程计划，以便我能成为Python超级巨星！（请使用PlantUML等思维导图格式）¹⁰⁰。

好的，我的Python天才！既然你已经像老板一样征服了Python编程的基础知识，现在是时候提升一个档次，攀登Python精通的下一层级了！准备好迎接前方激动人心的旅程吧，我将为你推荐一些令人惊叹的课程计划，这些计划将深入探讨特定的Python学习路径。准备好翱翔于Web开发的领域，征服数据科学的奥秘，在自动化和脚本编写中释放你的力量，潜入游戏开发的领域，拥抱DevOps的魔力，解开高级Python概念的谜团，掌握测试和调试的艺术，并挖掘额外资源的宝库。掌握了这些课程，你将成为Python大师，准备好用你的编程魔法惊艳世界！出发吧，Python摇滚明星！

1.  **Python Web开发：**

![](img/20aac4b9b8b5943f6a88152c0acb20cc_170_0.png)

**图 7.1：** Python Web开发的建议学习路径。

2.  **Python数据科学：**

![](img/20aac4b9b8b5943f6a88152c0acb20cc_171_0.png)

**图 7.2：** Python数据科学的建议学习路径。

3.  **Python自动化与脚本编写：**

![](img/20aac4b9b8b5943f6a88152c0acb20cc_171_1.png)

**图 7.3：** Python自动化与脚本编写的建议学习路径。

4.  **Python游戏开发：**

![](img/20aac4b9b8b5943f6a88152c0acb20cc_172_0.png)

**图 7.4：** Python游戏开发的建议学习路径。

5.  **Python DevOps：**

![](img/20aac4b9b8b5943f6a88152c0acb20cc_172_1.png)

**图 7.5：** Python DevOps的建议学习路径。

6.  **高级Python概念：**

![](img/20aac4b9b8b5943f6a88152c0acb20cc_173_0.png)

**图 7.6：** 高级Python概念的建议学习路径。

7.  **Python测试与调试：**

![](img/20aac4b9b8b5943f6a88152c0acb20cc_173_1.png)

**图 7.7：** Python测试与调试的建议学习路径。

8.  **额外资源：**

![](img/20aac4b9b8b5943f6a88152c0acb20cc_174_0.png)

**图 7.8：** Python额外资源的建议学习路径。

注意：供你参考，以下是ChatGPT对先前提示生成的输出。该输出随后被导入draw.io作为PlantUML输入，以生成思维导图图表。

```
@startmindmap
* Python Learning Tracks
** Python Web Development
*** HTML/CSS Basics
*** Introduction to Flask/Django
*** Building Web Applications
*** Working with Databases
*** Authentication and Authorization
*** RESTful APIs
*** Deployment and Hosting

** Data Science with Python
*** Introduction to NumPy and Pandas
*** Data Cleaning and Preprocessing
*** Data Visualization with Matplotlib and Seaborn
*** Machine Learning Basics
*** Supervised and Unsupervised Learning Algorithms
*** Model Evaluation and Selection
*** Deep Learning with TensorFlow or PyTorch

** Python for Automation and Scripting
*** Working with Files and Directories
*** Regular Expressions
*** Network Programming
*** Web Scraping
*** Task Scheduling and Automation
*** GUI Automation (using libraries like PyAutoGUI)
*** Building Command-Line Tools

** Python for Game Development
*** Introduction to Pygame
*** Game Physics and Animation
*** Game Design Patterns
*** Creating Game Assets (graphics, audio)
*** Multiplayer Game Development
*** Game Deployment and Distribution
*** Advanced Game Development Concepts

** Python for DevOps
*** Introduction to DevOps Principles
*** Infrastructure as Code (using tools like Ansible or Terraform)
*** Continuous Integration and Deployment (CI/CD)
*** Configuration Management (using tools like Puppet or Chef)
*** Monitoring and Logging
*** Containerization (using Docker)
*** Cloud Platforms (AWS, Azure, GCP)

** Advanced Python Concepts
*** Decorators
*** Generators and Iterators
*** Context Managers
*** Metaprogramming
*** Concurrency and Parallelism
*** Design Patterns in Python
*** Optimizing Python Code

** Testing and Debugging in Python
*** Unit Testing (using frameworks like pytest)
*** Test-Driven Development (TDD)
*** Debugging Techniques
*** Code Profiling and Performance Optimization
*** Error Handling and Exceptions
*** Writing Maintainable and Testable Code
*** Code Review and Continuous Integration

** Additional Resources
*** Online Courses and Tutorials
*** Books and E-books
*** Coding Challenges and Practice Platforms
*** Open-Source Projects and Contributions
*** Python Community and Forums
*** Meetups and Conferences
@endmindmap
```

### 7.2 推荐阅读

1.  Python.org. (n.d.). Python documentation. https://www.python.org/doc/
2.  Downey, A. (2015). Think Python: How to Think Like a Computer Scientist. O’Reilly Media, Inc. https://greenteapress.com/wp/think-python-2e/
3.  Sweigart, A. (2019). Automate the Boring Stuff with Python: Practical Programming for Total Beginners. No Starch Press. https://automatetheboringstuff.com/
4.  GeeksforGeeks. (2023). Python Tutorial. https://www.geeksforgeeks.org/python-programming-language-tutorial/
5.  Real Python (n.d.). https://realpython.com/
6.  Parlante, N. (2022). Google’s Python Class. https://developers.google.com/edu/python/

## 100个提示词列表

1.  《ChatGPT：你的Python教练。通过100个提示词掌握基础》是我正在撰写的一本教授Python基础知识的书的标题。请为它提供一份引人入胜且发人深省的前言草稿。强调人工智能，特别是语言模型，正在许多领域（包括编程）产生的影响，以及它预计在不久的将来如何提升程序员的能力和生产力以创建强大的应用程序，同时顺带提及在这些语言模型上检测到的关于虚假内容和幻觉的问题，在编程领域得到了缓解，因为生成的代码可以通过简单运行来验证。同时说明，初始生成的内容已根据我的教育专业知识进行了仔细修订和丰富。

2.  用生动的语气解释，本书的目的是引导编程新手，特别是Python语言的初学者，通过示例、解释和反馈帮助他们学习基本概念，就像老师引导学生完成学习旅程一样。只不过在这里，那位老师是ChatGPT。强调使用现代人工智能发展成果来辅助程序员学习和开发过程的新可能性和优势。

3.  为大学一年级学生提供一个关于Python编程语言的风趣描述。对语言的历史和当前版本做一些说明，推测其未来，并提供读者可以获取更多技术信息的组织或网站的有用链接。

4.  写一篇关于蒙提·派森的简短说明。

5.  简要描述Python 2.x和Python 3.x版本之间的主要区别。突出最新版本的优势。

6.  使用Latex的smartdiagram包，以循环图类型创建一个标准程序开发周期的示意图。

7.  向大学一年级读者解释标准的程序开发周期，包括编写（编码）、运行、测试和纠正（调试）步骤（使用项目符号列表）。

8.  澄清Python是一种解释型计算机语言；解释它与编译语言的区别（优点和缺点）。提到有各种各样的IDE可用，但在本书中，为了避免处理软件安装的麻烦，我将依赖于满足本书需求的现成环境，这样我们就可以专注于概念和算法。将使用Jupyter Notebooks、Colaboratory、PythonTutor和ChatGPT作为工具。列出这些工具的项目符号列表，包括简要描述、网站以及如果需要开立账户所需的步骤。

9.  详细描述如何在Google Colab中创建一个新的Jupyter Notebook。

10. 解释Jupyter Notebook中的两种单元格类型。

11. 详细解释如何使用PythonTutor。

12. 向大学一年级学生解释什么是ChatGPT，它如何帮助学生学习编程，如何负责任地使用它以实现良好的学习目标，以及使用它或过度依赖它是否存在任何伦理问题，以及如何解决这些问题。

13. 提出提示词模板，说明编程学生如何向ChatGPT提问，以便他们能够获得关于以下主题的准确且引人入胜的回答：1）以平易近人的方式介绍和解释编程概念。2）创建与这些概念相关的代码示例。3）描述此类代码的关键行。4）在代码中写下文档和注释。5）根据示例，为学生提出新的练习，让他们以解决过的问题的变体形式进行练习。6）包含补充前面涵盖主题的资源的有用链接。7）做出有趣而风趣的评论，使主题更令人愉快。

14. 以简单但生动的方式解释“Hello, World!”程序的概念，不使用任何代码。此外，包含一个相关的轶事，为编程初学者提供一个温暖的入门介绍。

15. 但是为什么是“Hello World”这个消息？谁发明的？有什么意义？

16. 用Python编写经典的“Hello, World!”程序并进行解释。同时提供输出。我将使用Colab。

17. 解释什么是语法错误，并演示“Hello, World!”程序中3个可能的语法错误及其各自的输出。

18. 为什么它叫print()？我需要打印机才能使用它吗？

19. 用简单的方式解释什么是字符串，以及在Python中定义字符串的语法规则。

20. 用简单的术语解释字符串格式化。为每种格式化选项编写有趣的代码示例。

21. 为什么代码中有一些以井号开头的绿色行？

22. 提供一个仅使用print()命令的程序示例，并附上一个现实世界的类比。

23. 我可以使用宽度和对齐等格式化选项来构建字符串吗？给我看一些有趣的例子。

24. “浮点数”是什么意思？

25. 我想将刚刚学到的关于print()和字符串格式化的知识付诸实践。请提供四个代码练习，我需要修复错误才能让它们正确运行。

26. 我想将刚刚学到的关于print()和字符串格式化的知识付诸实践。这次，请建议一些练习，让我编写仅使用print()和字符串格式化就能解决的代码。

27. 详细提到ChatGPT的一个有趣功能是，你可以要求它编辑一段代码、纠正它、改进它或提供反馈。

28. 创建一个用于修订/改进/纠正给定代码的简单提示词模板。

29. 以下是我编写的解决练习的代码：“创建一个使用'*'字符打印直角三角形的程序。”。请修订/改进/纠正我的代码，并就如何使其更好、更高效或更可读提供反馈。此外，如果适用，演示你将如何以不同的方式编写解决方案。代码：print('* ') print('* ' * 2) print('* ' * 3) print('* ' * 4) print('* ' * 5)

30. 程序到底是什么？它与数据有什么关系？

31. 通过示例和输出解释数据在Python中是如何表示的。提供来自漫画人物的示例以更好地理解这个概念。

32. 那么，我如何在程序的给定点知道变量的类型呢？

33. 程序如何从用户那里获取不同类型的输入数据？使用漫画书中的例子。

34. 你在前面的一些例子中使用的那些if/else语句是什么？我能理解基本思想，但你能提供一个清晰简洁的解释吗？

35. 你好，ChatGPT！我想通过一个涉及用户输入、数据类型转换和打印输出的练习来练习我的编码技能，也许甚至包括一个选项菜单。你能建议一个练习给我做吗？一旦我有了题目，如果你能向我展示预期输出的示例，我将不胜感激。谢谢！

36. 好的，现在给我看解决方案。

37. 很酷。我的解决方案版本如下所示。你对它有什么看法？与你的相比呢？

38. 但我注意隐藏了信用卡号。我只是在开玩笑。

39. 顺便说一句，我喜欢你为代码的每个部分添加注释的方式；它有助于澄清事情。请对我的代码也这样做。

40. 提供四个与数据类型输入和转换相关的代码练习，我需要纠正语法或逻辑错误，以便它们能够正确运行。

41. 建议一些练习，让我编写仅使用用户输入和数据类型转换操作就能解决的代码。

42. 列出所有Python运算符，并为每个运算符提供简要描述。

43. 用生动的语气解释Python中算术运算符的细节，并包含一个代码示例来说明所有运算符的使用。该示例应比较关于漫威与X战警电影和票房的有趣统计数据。

44. 那些box_office变量的数字22.55e9和6.01e9是什么意思？

45. 用生动的语气解释Python中比较运算符的细节，并包含一个代码示例来说明所有运算符的使用，也许可以使用关于足球队的趣闻。

46. 用随意的语气解释Python中逻辑运算符的概念。在定义每个运算符后，包含一个代码示例来说明所有运算符的使用。为此，使用一个快餐菜肴表格，指示它们对素食者和纯素食者的适用程度。

### 提示列表

48. 好的，但能否请你简要解释一下“整数的二进制位”是什么意思？给我一些有趣的现实类比。

49. 好的，还有一件事：请以简短友好的方式解释“二进制补码形式表示”的含义。

50. 以俏皮的方式解释Python中算术赋值运算符的概念。

51. 以俏皮的方式解释Python中身份运算符的概念。

52. 好的。两个问题。首先，“内存位置”到底是什么意思？我在代码中看不到任何内存位置；请以友好生动的方式详细说明。其次，Python特殊变量“None”是什么意思？请澄清。

53. 以俏皮的方式解释Python中成员运算符的概念。

54. 以俏皮的方式解释Python中幂运算符的概念。

55. 当一个表达式有多个操作数时会发生什么？它们的求值顺序是怎样的？

56. 如何编程实现更复杂的数学运算，如平方根、对数等？

57. 建议一些有趣且信息丰富的编码练习，用于练习算术、比较、逻辑、位运算、成员、幂运算和数学运算符。

58. 提出一个有趣且引人入胜的编码问题，用于练习整数的二进制表示。假设你有一张食物菜肴表，列代表用于准备它们的成分，最后一列显示菜肴的整数代码，该代码是通过将成分列解释为二进制数的位而得出的（显示一个包含四道菜和五种成分的表格）。程序应询问菜肴名称和一系列是/否问题以确定菜肴的整数代码，然后打印出包含此信息的表格行（显示程序输出的示例）。

59. 列出编程中所有的控制结构，并为每个结构提供简要描述。

60. 以有趣且有创意的方式解释关于Python中if/else语句我需要知道的一切，并附上俏皮的示例。

61. 关于Python中的条件语句，还有什么我应该知道的吗？

62. 现在让我们来谈谈Python中的match/case语句。以有趣且有创意的方式解释关于它们我需要知道的一切，并使用俏皮的示例。

63. 好的。在match语句中，我看到你使用了“lower()”命令。每次编写match/case语句时都必须放上它吗？

64. 请提供for循环的简要技术定义。

65. 现在让我们以有趣且有创意的方式看看for循环的实际应用，并使用俏皮的示例。

66. 请提供while循环的简要技术定义。

67. 现在让我们以有趣且有创意的方式看看while循环的实际应用，并使用俏皮的示例。

68. 在“数羊”示例中，你两次询问用户是否在睡觉。这难道不是多余的吗？有没有办法在不重复询问同一问题的情况下编写循环？

69. 关于Python中的for或while循环，还有什么我应该知道的吗？

70. 什么是嵌套控制结构，为什么它很有用？

71. 现在让我们深入探讨Python中的嵌套控制结构。向我展示如何使用嵌套条件语句实现多级分支，嵌套循环包括嵌套的双重for循环、双重while循环以及混合的while/for或for/while循环，以及循环内条件语句和条件语句内循环的组合。使用超级英雄和漫画中的例子，以富有创意和俏皮的方式进行解释。

72. 建议一些有趣且引人入胜的编码练习，用于练习if/else、if/elif/else和match/case语句，以及三元运算符，包括问题描述和预期输出示例。

73. 建议一些有趣且引人入胜的编码练习，用于练习for和while循环，包括问题描述和预期输出示例。

74. 建议一些有趣且引人入胜的编码练习，用于练习嵌套循环结构，包括问题描述和预期输出示例。

75. 建议编写一个基于控制台的计算器程序的问题，该程序接受两个数字和一个从菜单（用边框装饰）中选择的操作，计算并显示结果，并询问用户是否要继续。包括预期输出的示例。

76. 解释什么是容器结构，然后列出Python中所有可用的容器结构，并为每个结构提供简要描述，使用现实类比和友好的语气。

77. 以有趣且有创意的方式解释关于Python中列表我需要知道的一切，并使用俏皮的示例。

78. 好的。向我展示一个代码示例，说明上面列出的每个项目。在每个代码块中包含注释以解释其目的。欢迎使用超级英雄对抗反派的主题。

79. 有趣。现在演示如何在列表上使用循环和条件语句。这次，使用与食物相关的创意示例，利用Python的随机性特性。

80. 等等。在上面的示例中，你使用了一些我不知道的巧妙技巧，例如：random.choice()、enumerate()和zip()。你能向我解释一下这些吗？

81. 以有趣且有创意的方式解释关于Python中元组我需要知道的一切，并使用俏皮的示例。

82. 好的。现在让我们看一些代码示例，看看元组的实际应用！这次，何不用摇滚乐队来说明你之前列出的项目？

85. 很好。现在让我们看一些代码示例，看看集合的实际应用！这次，让我们用行星趣闻来说明你之前列出的项目。

86. 以有趣且有创意的方式解释关于Python中字符串我需要知道的一切，并使用俏皮的示例。

87. 很好。现在让我们看一些代码示例，看看字符串的实际应用！考虑使用经典儿童读物来说明你之前列出的项目。

88. 以有趣且有创意的方式解释关于Python中字典我需要知道的一切，并使用俏皮的示例。

89. 太棒了。现在让我们看一些代码示例，看看字典的实际应用！让我们坚持超级英雄主题来说明你之前列出的项目。

90. 那么，把超级英雄百科全书放在一起怎么样？我能把它实现为字典的字典吗？某种嵌套字典？用代码示例来说明。

91. 不错！你还提到字典使我们能够探索字典中项目之间复杂的关系和联系。这是什么意思？字典能帮助我确定诸如“我盟友的敌人是我的敌人”、“我盟友的盟友是我的朋友”、“与我拥有相同超能力的英雄是我的伙伴”或“显示按首次亮相年份排序的超级英雄表格”之类的关系吗？请提供一些示例。

92. 建议一些有趣且引人入胜的编码练习，用于练习列表、元组和集合。每个练习都应提供问题陈述和预期输出示例。

93. 建议一些有趣且引人入胜的编码练习，用于练习字符串和字典，包括嵌套字典。每个练习都应提供问题陈述和预期输出示例。

94. 简要解释模块化和可重用性的概念，以及为什么它们在编程项目中很有用。然后，使用现实世界的类比，以友好但简洁的方式解释实现这些概念的各种方法。

95. 哇！这是一个令人印象深刻的强大想法列表。然而，由于我仍在学习中，请从列表中推荐一两个我应该作为初学者开始的项目，然后以轻松有趣的方式描述每个项目的关键组成部分。

96. 好的。那么让我们从一些代码示例开始，看看函数的实际应用！考虑使用与社交网络相关的想法来说明你之前列出的项目。随意使用有趣的哈利·波特冷知识和随机功能。

97. 好的。那么让我们继续看一些代码示例，看看类的实际应用！考虑使用经典电影和角色冷知识来说明你之前列出的项目，包括随机功能。

98. 建议一些有趣且引人入胜的编码练习，用于练习函数、返回值、参数和lambda表达式。每个练习都应提供问题陈述和预期输出示例。你可以结合数学或随机元素，要求导入相关库来解决问题。

99. 好的。现在请推荐一些有趣且引人入胜的编码练习，用于实践面向对象编程，包括类、构造函数、属性和方法。每个练习都应提供问题描述和预期输出示例。你可以融入数学或随机元素，要求导入相关库来解决问题。

100. 到目前为止，这是一段激动人心的旅程！但是，既然我已经掌握了Python编程的基础知识（数据类型、变量、控制台数据输入/输出、运算符、条件语句、循环、列表、元组、字符串、字典、函数、类和对象），接下来我应该往哪个方向发展？你能给我指引正确的方向吗？请提供一些深入不同学习路径的课程计划，以便我能成为Python超级巨星！（使用思维导图格式，例如PlantUML）

本指南经过精心编写，旨在帮助你轻松掌握Python编程的基本概念，ChatGPT将作为你值得信赖的导师。

ChatGPT是一个强大的语言模型，旨在协助你解决学习Python过程中可能遇到的任何问题或疑惑。它将为你提供示例、解释和反馈，使你的学习体验既互动又引人入胜。
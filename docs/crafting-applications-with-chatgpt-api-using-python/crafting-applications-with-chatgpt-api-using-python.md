

# 使用 ChatGPT API 构建应用

使用 Python

Mike Gold

本书可在以下地址购买
http://leanpub.com/craftingapplicationswithchatgptinnovatingacrossplatforms

本版本发布于 2023-10-03

* * * * *

这是一本 Leanpub 图书。Leanpub 通过精益出版流程赋能作者和出版商。精益出版是指使用轻量级工具和多次迭代来发布进行中的电子书，以获取读者反馈，不断调整直到你拥有正确的书籍，并在完成后建立影响力。

* * * * *

© 2023 Mike Gold

献给我的妻子：编辑、母亲和最好的朋友

# 目录

- [什么是 ChatGPT 以及为何使用它？](What is ChatGPT and Why Use It?)
- [引言](Introduction)
- [ChatGPT 的背景](Background of ChatGPT)
- [优势与用例](Benefits and Use Cases)
- [本书适合谁？](Who is this Book For?)

- [动物聊天](Animal Chat)
- [从哪里开始](Where to begin)
- [设置 Python](Setting up Python)
- [安装 OpenAI 库](Installing the OpenAI library)
- [设计用户界面](Designing the UI)
  - [介绍用于 GUI 的 Tkinter](Introducing Tkinter for GUI)
  - [创建用户界面](Creating the UI)
  - [填充用户界面代码](Filling in the UI Code)
- [运行应用程序](Running the Application)
- [获取 API 密钥](Obtaining an API Key)
- [集成 OpenAI](Integrating OpenAI)
- [生成图像](Generating an Image)
- [从我们的故事创建 PDF](Creating a PDF from our Story)
  - [生成 PDF](Generating the PDF)
  - [使用 python-dotenv 保护 API 密钥](Securing API Keys with python-dotenv)
- [结论](Conclusion)

- [创建你自己的巴别鱼](Creating your own Babel Fish)
- [引言](Introduction)
- [库设置](Library Setup)
- [创建巴别鱼外壳](Creating the Babel Fish Shell)
- [提交（录制）功能](Submit (Record) Function)
- [分析提交方法](Analyzing the submit Method)
- [录制语音](Recording Speech)
- [转录语音](Transcribing Speech)
- [翻译语音](Translating Speech)
- [将文本语音化](Vocalizing the Text)

- [三原料食谱生成器](Three Ingredient Recipe Creator)
- [准备好迎接史诗般的烹饪冒险！](Get Ready for an Epic Culinary Adventure!)
- [启动我们的烹饪代码之旅](Kickstarting Our Culinary Code Journey)
- [激活虚拟厨房](Activating the Virtual Kitchen)
- [准备厨房](Prepping the Kitchen)
- [主页](The Home Page)
- [在 Flask 中渲染模板](Rendering the Template in Flask)
- [运行应用](Running the App)
- [美化主页](Styling the Home Page)
- [在 Flask 中利用 ChatGPT 进行烹饪创作](Harnessing ChatGPT within Flask for Culinary Creativity)
- [generate_recipe 函数详解](generate_recipe function explained)
- [选择菜系](Choosing a Cuisine)
- [添加食物限制](Adding Food Restrictions)
- [结论](Conclusion)

- [谜题书](Puzzle Book)
- [引言](Introduction)
- [设置虚拟环境](Setting up the Virtual Environment)
- [用户界面](The User Interface)
- [谜题板创建器类](The Puzzle Board Creator Class)
- [将谜题放入图形文件](Putting the Puzzle into a Graphic File)
- [创建 PDF](Creating the PDF)

## 创建整本书

- 创建 batch_submit 函数
- 创建书籍
- 向用户界面添加按钮
- 结论

- 附录
- 请求审阅
- 源代码
- 本书所需的 Python 概念
- 消息结构
- 示例消息
- 获取令牌使用情况

# 什么是 ChatGPT 以及为何使用它？

## 引言

在技术领域，很少有创新能像 ChatGPT 那样激发如此多的兴奋和潜力。想象一个机器不仅能理解我们，还能帮助我们创作富有想象力的故事、弥合语言障碍并发明美味食谱的世界。本书是你解锁 ChatGPT 卓越能力的门户。我们将踏上一段旅程，利用三个非凡的应用程序，将熟悉的领域转变为充满无限可能的游乐场。

系好安全带，我们将加速驶向未被开发的创造力和功能性，驾驭想象力、代码和可能性的协同效应。在接下来的章节中，你将见证尖端人工智能对应用程序开发实用性的巨大影响。我们首先将在桌面应用程序中生成动物之间的多彩对话，然后发现如何无缝翻译语言，最后通过一个网络应用，利用手头的食材即时生成食谱。本书是你在这片创新景观中的指南针。

加入我们，在想象力与技术的交汇处，ChatGPT API 将大胆的想法转化为有形的现实。无论你是寻求突破可能性边界的资深开发者，还是对 AI 驱动应用的未来充满好奇的爱好者，这次激动人心的远征都承诺将重塑我们与计算机的互动方式以及未来的可能性。准备好见证以 ChatGPT 为向导和灵感的应用程序开发新纪元的曙光吧。

在本开篇章节中，我们将揭示 ChatGPT 的本质，并探讨其在各个领域被使用的引人注目的原因。

# ChatGPT 的背景

在现代人工智能的前沿，生成式预训练 Transformer（GPT）已成为一项里程碑式的突破。由开创性的研究组织 OpenAI 开发，GPT 代表了自然语言处理（NLP）领域多年研究和创新的结晶。GPT 系列模型旨在理解和生成类似人类的文本，有效地弥合了人类沟通与机器理解之间的鸿沟。

OpenAI 成立于 2015 年，是人工智能领域的先驱机构，是创新智慧的灯塔。致力于推动人工智能以造福人类，OpenAI 不断突破 AI 能力的边界。GPT 代表“生成式预训练 Transformer”，是 OpenAI 的旗舰创新之一，其多个迭代版本都建立在前代成功的基础之上。这些模型以其生成连贯且上下文相关文本的卓越能力为特征，从根本上改变了机器处理和生成语言的方式。通过研究论文、工具和 API（包括备受赞誉的 ChatGPT API）实现 AI 知识的民主化，展示了 OpenAI 致力于让开发者、研究人员和爱好者能够以曾经仅属于科幻领域的方式利用 AI 的力量。

# 优势与用例

ChatGPT 的魅力超越了其技术复杂性，它在各种应用中提供了大量切实的好处。以下是人们通过 OpenAI 的智慧结晶利用自然语言处理能力的一些方式。

客户服务与企业正在利用 ChatGPT 革新其客户支持系统。从回答查询和故障排除到引导用户完成复杂流程，ChatGPT 正在重塑客户服务互动。

内容生成与在内容创作和营销领域，ChatGPT 被证明是一个无价的工具。它协助生成引人入胜的博客文章、社交媒体内容和营销文案，释放创意资源并加速内容生产。

编程与在人工智能和编程领域，ChatGPT 作为一个有价值的工具出现，有潜力彻底改变编码实践。通过将 AI 能力与编码任务无缝融合，ChatGPT 为开发者提供了一系列优势。它可以协助从代码编写、解释复杂的编程概念到为编码难题提供解决方案等任务。这样做时，ChatGPT 同时满足新手和熟练程序员的需求，营造了一个提高生产力和知识传播的环境。

## 创意构思

ChatGPT在头脑风暴中的作用在于其激发创造力和拓宽视野的能力。通过利用其语言生成能力，该API能够启发那些通过传统方法可能无法产生的独特想法。它可以引入非常规观点，挑战既定的思维模式，从而丰富你的构思过程。此外，无论你是在构思一个新故事线、设想一件视觉杰作、策划战略性的商业举措，还是通过突破性创新来革新行业，ChatGPT灵活的见解都能在这些不同领域提供有价值的输入。将ChatGPT融入你的头脑风暴工作，能让你充分发挥AI驱动创造力的潜力。

## 语言学习

ChatGPT是一个多才多艺的语言伙伴，具备增强词汇量、纠正语法和促进互动语言练习的能力。这使其适合所有水平的学习者。

## 本书适合谁？

本书专为那些渴望在日常应用中驾驭AI变革力量的求知者而打造。无论你是希望将ChatGPT集成到项目中的新兴开发者、想要理解人工智能实用性的科技爱好者，还是仅仅对技术与想象力的融合着迷的人，本指南都能提供适合所有人的见解。深入一个故事栩栩如生、语言无缝交织、食谱仅凭食材就能生成的世界吧。无需任何AI专业知识，只需一颗探索其无限潜力的热忱之心。ChatGPT提供了数百种创新可能性，无需再犹豫。让我们直接进入第一个应用：一个基于Python的故事讲述平台。

## 动物聊天

![](img/1c487f2f682aef955fe7e1ba555acb17_15_0.png)

图1. 茶话会

我们的第一个应用设计力求简洁。我们将从两个下拉菜单中选择两种动物。然后，系统会提示我们为对话提供一个场景。这可以是我们设想的任何内容，例如两种动物就倒垃圾的责任展开激烈辩论。

## 从哪里开始

我们将从准备项目的基础工具开始。首先，我们将引导你完成设置Python的步骤，Python是我们应用程序的骨干编程语言。接下来，我们将指导你安装OpenAI库的过程，这对于将ChatGPT的功能集成到我们的应用中至关重要。

## 设置Python

在深入我们的应用之前，请确保你的机器上已正确设置Python。我们将提供安装Python的分步说明以及任何必要的依赖项，以便你可以毫无障碍地开始编码。

### 步骤1：下载Python

打开网络浏览器，访问Python官方网站：https://www.python.org/

在主页上，找到“Downloads”标签。点击它。

### 步骤2：选择Python版本

在下载页面上，找到最新版本的Python。可能有两个可用版本——Python 2.x和Python 3.x。我们推荐Python 3.x，因为Python 2.x已不再积极维护。

### 步骤3：下载安装程序

向下滚动找到你要安装的版本（例如，Python 3.8、Python 3.9）。根据你的操作系统（Windows、macOS或Linux），点击相应的下载链接。

### 步骤4：运行安装程序

找到下载的安装程序文件（在Windows上应具有.exe扩展名，在macOS上为.pkg）。双击安装程序以运行它。

### 步骤5：配置安装

在安装窗口中，我们有各种选项。确保勾选“Add Python x.x to PATH”选项。这将使从命令行运行Python更加容易。如果需要，我们可以自定义安装目录，或者直接使用默认设置。

点击“Install Now”按钮开始安装过程。

### 步骤6：安装完成

安装完成后，我们将看到一个屏幕，指示Python已成功安装。

现在我们将关闭安装程序。

### 步骤7：验证安装

打开命令提示符（Windows）或终端（macOS/Linux）。输入：

图2

```
python --version
```

然后按回车键。我们可以看到我们安装的版本号（例如，Python 3.11.4）。恭喜，Python现已安装！我们准备好开始使用Python进行编码，利用其强大的功能。

## 安装OpenAI库

要利用ChatGPT的强大功能，我们需要将OpenAI库集成到我们的项目中。我们将指导你完成安装库和设置必要身份验证的过程，从而实现与ChatGPT API的无缝通信。在本节结束时，我们将掌握将ChatGPT语言生成能力应用于故事讲述应用所需的工具。

在Python中安装OpenAI库是一个简单直接的过程。操作如下：

### 步骤1：打开终端或命令提示符

对于Windows：按Windows键，搜索“Command Prompt”，然后打开它。对于macOS和Linux：打开终端应用程序。

### 步骤2：使用pip安装OpenAI库

在终端或命令提示符中，输入以下命令：

图3

```
pip install openai
```

然后按回车键，使用pip（Python的包管理器）安装OpenAI库。要测试是否安装正确，只需在命令提示符中输入：

```
python
```

然后在python >>>提示符下，输入：

```
import openai
```

如果没有出现错误，则说明openai已正确安装。

输入ctrl-z退出python。

## 设计用户界面

首先，我们将专注于故事讲述应用程序的用户界面（UI）。一个用户友好且视觉吸引力强的界面对于良好的用户体验至关重要。我们将探索Tkinter库，这是在Python中创建图形用户界面的流行选择。

## 介绍用于GUI的Tkinter

Tkinter提供了一种简单而强大的方式来创建交互式GUI应用程序。我们将介绍Tkinter的基础知识，包括设置窗口、添加小部件以及处理用户交互。在本节结束时，我们将对Tkinter的功能及其如何用于我们的项目有扎实的理解。

### 安装Tkinter

要为Python安装Tkinter，只需在命令提示符中输入以下命令并按回车键：

图6

```
pip install tk
```

现在我们准备好在Tk中创建一个包含用户输入和几个组件的对话框了。

## 创建用户界面

为了方便用户交互，我们将实现下拉菜单，允许用户选择他们喜欢的动物。我们还将指导你完成添加输入字段的过程，用户可以在其中定义动物对话的上下文。通过组合这些元素，我们将为用户友好界面奠定基础，使用户能够自定义他们的故事讲述体验。

### 创建主窗口

现在我们需要导入Tk库以访问pickle的UI组件：

图7

```python
# import toolkit
import tkinter as tk
# import the toolkit interface
from tkinter import ttk
```

我们现在准备好设置应用程序了。在工具包中，这意味着构建工具包应用程序并运行事件循环。事件循环是保持应用程序运行并响应用户交互（如按钮点击）的关键。它将保持“动物讨论场景”窗口打开，直到用户决定关闭它。

### 图8

```python
import tkinter as tk
from tkinter import ttk

app = tk.Tk()
app.title("Animal Discussion Scenario")
app.mainloop()  # event loop
```

这段代码将显示一个空白窗口，直到我们填充其内容：

![](img/1c487f2f682aef955fe7e1ba555acb17_25_0.png)

图9. 空白Tk窗口

## 填充UI代码

在建立主窗口之后，现在是时候设计我们UI的内部组件了。对于动物选择，我们将创建两个下拉列表，其中填充了各种动物名称。此外，我们还提供了一个文本输入框，用户可以在其中起草一个假设的动物对话。为了确认用户的选择，我们包含了一个“提交”按钮。点击提交将显示用户的选择。在本章后面，我们将讨论与OpenAI库的集成。请注意，每个组件（标签、组合框、文本框和按钮）都有一个grid方法，帮助我们布局UI控件。

图10

```python
import tkinter as tk
from tkinter import ttk

def submit():
    animal1 = combo1.get()
    animal2 = combo2.get()
    scenario = entry_box.get()

    result_text.delete(1.0, tk.END) # Clear any
    # previous
    # results
    result_text.insert(tk.END, f"Animal 1: {animal1}\n")
    result_text.insert(tk.END, f"Animal 2: {animal2}\n")
    result_text.insert(tk.END, f"Discussion scenario: {scenario}\n")

app = tk.Tk()
app.title("Animal Discussion Scenario")

# Label and ComboBox for the first animal
label1 = ttk.Label(app, text="Select Animal 1:")
label1.grid(column=0, row=0, padx=10, pady=5)
combo1 = ttk.Combobox(app, values=["Lion", "Elephant",
"Giraffe", "Kangaroo", "Panda"])
combo1.grid(column=1, row=0, padx=10, pady=5)
combo1.set("Lion")

# Label and ComboBox for the second animal
label2 = ttk.Label(app, text="Select Animal 2:")
label2.grid(column=0, row=1, padx=10, pady=5)
combo2 = ttk.Combobox(app, values=["Lion", "Elephant",
"Giraffe", "Kangaroo", "Panda"])
combo2.grid(column=1, row=1, padx=10, pady=5)
combo2.set("Elephant")

# Label and Entry for entering the discussion scenario
label3 = ttk.Label(app, text="Enter Discussion Scenario:")
label3.grid(column=0, row=2, padx=10, pady=5)
entry_box = ttk.Entry(app, width=30)
entry_box.grid(column=1, row=2, padx=10, pady=5)

# Button to submit the details
submit_btn = ttk.Button(app, text="Submit", command=submit)
submit_btn.grid(column=1, row=3, padx=10, pady=20)

# Text widget to display results
result_text = tk.Text(app, width=40, height=10)
result_text.grid(column=0, row=4, columnspan=2, padx=10, pady=10)

app.mainloop()
```

## 运行应用程序

运行我们创建的代码将显示故事讲述窗口。让我们试一试！首先创建一个名为StoryTelling.py的新Python文件，并将上面的代码粘贴进去。然后在终端窗口中运行。

图11

```bash
python -m StoryTelling
```

这将启动应用程序，并自动在下拉菜单中显示默认的动物——狮子和大象：

![](img/1c487f2f682aef955fe7e1ba555acb17_29_0.png)

图12. 应用程序初始屏幕

让我们为狮子和大象输入一个场景，然后点击提交按钮：

![](img/1c487f2f682aef955fe7e1ba555acb17_30_0.png)

图13. 提交后

点击提交将在我们创建的结果文本框中显示我们所做的选择。现在我们准备好进行下一步，集成OpenAI。

## 获取API密钥

为了将OpenAI集成到我们的应用程序中，我们需要获得调用OpenAI API的许可。我们通过使用从[Open AI](https://openai.com)生成的API密钥来获得许可。前往Open AI页面并点击获取。我们需要在他们那里注册才能获得API密钥。注册并登录后，点击API部分：

![](img/1c487f2f682aef955fe7e1ba555acb17_31_0.png)

图14. 登录到ChatGPT

注册后，我们会注意到浏览器右上角有一个下拉菜单。在这里我们可以生成或查看现有的密钥：

![](img/1c487f2f682aef955fe7e1ba555acb17_32_0.png)

图15. 查看API密钥

当我们点击查看API密钥时，我们将看到以下屏幕，允许我们生成API密钥：

## API密钥

您的秘密API密钥列在下面。请注意，我们不会在您生成后再次显示您的秘密API密钥。

请勿与他人分享您的API密钥，或在浏览器或其他客户端代码中暴露它。为了保护您账户的安全，OpenAI也可能自动禁用任何我们发现已公开泄露的API密钥。

| 名称 | 密钥 | 创建时间 | 最后使用时间 |
|---|---|---|---|
| Secret key | sk-...snCr | 2023年3月7日 | 2023年8月25日 |

+ 创建新的秘密密钥

## 默认组织

如果您属于多个组织，此设置控制在使用上述API密钥发出请求时默认使用哪个组织。

Microgold Software Inc

注意：您也可以为每个API请求指定使用哪个组织。有关更多信息，请参阅身份验证。

图16. 密钥生成

登录后，我们可能也可以直接进入API密钥屏幕。

注意：安全存储备份密钥并保密。每次API调用都会产生费用。费用因我们使用的语言模型而异。例如，截至本出版物，调用GPT-3.5 Turbo模型每次调用费用为0.002美元。我们可以通过在账户上设置使用限制来保护自己免受费用激增的影响。

## 使用限制

通过配置使用限制来管理您的支出。达到这些限制时触发的通知电子邮件将发送给具有**所有者**角色的组织成员。

执行任何限制可能存在延迟，您需要承担任何超额费用。我们建议定期检查您的使用情况跟踪仪表板以监控您的支出。

**批准的使用限额**
OpenAI允许您的组织每月的最大使用量。[请求增加](https://example.com)
$120.00

**当前使用量**
您在八月（UTC）的总使用量。请注意，这可能包括免费试用或其他积分涵盖的使用量，因此您的月度账单可能低于此处显示的值。[查看使用记录](https://example.com)
$0.09

**硬限制**
当您的组织每月达到此使用阈值时，后续请求将被拒绝。
$10.00

**软限制**
当您的组织每月达到此使用阈值时，将发送通知电子邮件。
$5.00

保存

图17. 使用限制

## 集成OpenAI

现在我们已经有了创建动物故事讲述应用程序的框架和调用OpenAI的授权，让我们创建一个有趣的应用程序，让两个动物就我们选择的任何主题进行聊天。因为我们在桌面上运行Python，为了本应用程序的目的，至少在最初阶段，暴露密钥是可以的。然后我们将向您展示一种隐藏它的方法！

现在，让我们添加导入OpenAI并分配我们的新密钥：

图18

```python
import openai

# assign your api key
openai.api_key = 'your key here>'
```

让我们修改提交函数以调用ChatGPT并根据提示检索响应。这才是真正令人兴奋的地方。我们将要求ChatGPT API在茶话会上创建两个动物——大象和狮子——之间的动态对话。主要任务是设计合适的提示，我们将从两个动物的输入参数和期望的交互场景中得出。在下面的代码中，我们利用OpenAI库为我们的动物对话请求聊天完成。我们从用户输入生成提示，然后将其添加到消息集合中供ChatGPT处理。

一旦我们在OpenAI上调用了ChatCompletion函数，它将在处理完成后返回响应（这可能需要几秒钟）。收到响应后，我们将其添加到result_text Tk组件中。

图19

```python
# form the prompt out of the input inside submit
def submit():
    animal1 = combo1.get()
    animal2 = combo2.get()
    scenario = entry_box.get()

    prompt = f"Create a play between a {animal1} and a {animal2} with 10 lines of dialog with each animal taking turns to speak. Here is the scenario in which they will engage: {scenario}\n"

    messages = [{'role': 'user', 'content': prompt}]

    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=messages,
        temperature=0.8,
        top_p=1.0,
        frequency_penalty=0.0,
        presence_penalty=0.6,
    )

    chatGPTAnswer = response["choices"][0]["message"]["content"]
    print(chatGPTAnswer)
    # make result_text scrollable

    result_text.config(state="normal")
    result_text.delete(1.0, tk.END)    # Clear any
    # previous
    # results
    result_text.insert(tk.END, chatGPTAnswer)
    result_text.config(state="disabled")
```

值得注意的是OpenAPI调用的一些参数及其含义。您可以随意调整这些参数以获得不同风格的结果。

指定要使用的模型。在此例中，“gpt-3.5-turbo”表示你正在使用GPT-3.5 Turbo版本的模型。

一个模拟对话的消息对象列表。每条消息都有一个‘角色’（可以是‘system’、‘user’或‘assistant’）和‘内容’（消息的内容）。模型按顺序读取这些消息并生成续写。在此例中，提示词被格式化为一条用户消息。

影响模型响应的随机性。较高的值（如1.0）会使输出更随机，而较低的值（如0.1）会使其更具确定性。在此例中，0.8是一个平衡点，允许一定的创造性而不至于过于随机。

也称为核采样，用于控制随机性。值为1.0意味着在生成响应时会考虑所有词元。较低的值（例如0.9）通过仅采样最可能的词元，使输出更集中、更少随机性。

根据词元的出现频率调整其可能性。正值使模型更可能使用频繁出现的词元，而负值则使其可能性降低。在0.0时，不基于频率施加任何惩罚。

根据词元在上下文中的出现情况调整其可能性。正值鼓励模型使用新的词元，而负值则阻止模型引入新概念。此处，0.6在一定程度上鼓励引入新词元。

让我们使用以下命令运行应用程序：

图20

```
python -m StoryTelling.py
```

将出现一个对话框，就像我们创建的那样。让我们保持狮子和大象被选中，并选择一个喝茶的场景。点击提交并等待几秒钟。你应该会在底部文本中看到以下内容出现：

![](img/1c487f2f682aef955fe7e1ba555acb17_39_0.png)

图21. 茶话会对话

以下是生成的完整的大象和狮子之间的对话。

大象与狮子之间的对话

图22

狮子：下午好，大象！多么盛大的茶话会啊。

大象：确实如此，狮子！鲜花和美味的点心让这成为如此愉快的聚会。

狮子：我必须说，你优雅的出席为我们的聚会增添了一丝庄严。

大象：哎呀，谢谢你，狮子！你威严的鬃毛和优雅的步伐让你成为一位相当出色的主人。

狮子：请务必自便，享用一些茶和饼干。它们配得上皇室，就像我们一样。

大象：你真好，狮子。我会愉快地品味每一口茶和每一口点心。

狮子：告诉我，大象，你以前参加过茶话会吗？

大象：令人惊讶的是，这是我第一次参加，狮子。这确实是一次迷人的经历。

狮子：嗯，我亲爱的大象，我必须说你是茶话会事务的天生好手。

大象：谢谢你，狮子。你的热情款待和陪伴让这一切更加愉快。

狮子：这是我的荣幸，大象。让我们一起继续享受这迷人的茶话会吧。

当然，我们可以根据需要调整场景。让我们让大象不小心把一些茶洒在狮子的腿上。

![](img/1c487f2f682aef955fe7e1ba555acb17_41_0.png)

图23. 洒出的茶

以下是ChatGPT完全生成的台词，包括洒茶的小插曲：

图24

狮子：啊，多么令人愉快的茶话会啊！

大象：确实，氛围相当迷人。

狮子：小心别把你的茶洒了，大象。

大象：别担心，狮子，我的象鼻能确保稳稳拿住。

狮子：很高兴听你这么说。这茶很精致，你不觉得吗？

大象：绝对如此，狮子。这茶的调配简直神圣。

狮子：哦不！抱歉，大象，我把茶洒在你腿上了。

大象：没关系，狮子。意外总会发生，只是一点茶而已。

狮子：尽管如此，我还是感到很糟糕。请允许我为你清理一下。

大象：没必要了，狮子。那只是一个无心的错误。

狮子：谢谢你如此理解，大象。你真是一位亲切的朋友。

我觉得这是一个巧妙的转折：狮子警告大象不要洒茶，结果却洒了自己的茶……洒在了大象身上！

## 滚动

我们需要添加到用户界面的另一个功能是让结果能够垂直滚动，以便用户可以阅读完整的剧本。我们首先向应用程序添加一个滚动条部件：

图25

```
scrollbar = tk.Scrollbar(app)
```

现在我们需要将滚动条放置在我们定义的网格布局中。

图26

```
scrollbar.grid(row=4, column=3, sticky='ns')
```

滚动条部件被放置在应用程序部件网格布局的第4行第3列。`sticky='ns'`参数确保滚动条垂直拉伸以填满其分配的网格单元。

接下来，当我们构建`result_text`时，我们需要将`result_text`部件内容的垂直移动与滚动条的y位置链接起来：

图27

```
result_text = tk.Text(app, width=40, height=10, wrap=tk.WORD, yscrollcommand=scrollbar.set)
```

最后，我们将滚动条的运动链接回`result_view`渲染内容的更新。

图28

```
scrollbar.config(command=result_text.yview)
```

你可能想知道为什么我们需要添加两个依赖关系：一个用于Text部件中的滚动条，另一个用于滚动条中的Text部件？我们实际上确实需要这两个链接，原因如下：

第一个链接`yscrollcommand=scrollbar.set`根据Text部件内的内容调整滚动条。

第二个链接`scrollbar.config(command=result_text.yview)`确保滚动条的实际移动会滚动Text部件中的内容。

两者对于滚动条和Text部件之间完全同步的双向交互都至关重要。如果我们省略其中一个，我们将只能获得一半的预期行为。

以下是包含滚动条的部件的完整设置代码：

图29

```
app = tk.Tk()
app.title("Animal Discussion Scenario")

# Label and ComboBox for the first animal
label1 = ttk.Label(app, text="Select Animal 1:")
label1.grid(column=0, row=0, padx=10, pady=5)
combo1 = ttk.Combobox(app, values=["Lion", "Elephant", "Giraffe", "Kangaroo", "Panda"])
combo1.grid(column=1, row=0, padx=10, pady=5)
combo1.set("Lion")

# Label and ComboBox for the second animal
label2 = ttk.Label(app, text="Select Animal 2:")
label2.grid(column=0, row=1, padx=10, pady=5)
combo2 = ttk.Combobox(app, values=["Lion", "Elephant", "Giraffe", "Kangaroo", "Panda"])
combo2.grid(column=1, row=1, padx=10, pady=5)
combo2.set("Elephant")

# Label and Entry for entering the discussion scenario
label3 = ttk.Label(app, text="Enter Discussion Scenario:")
label3.grid(column=0, row=2, padx=10, pady=5)
entry_box = ttk.Entry(app, width=30)
entry_box.grid(column=1, row=2, padx=10, pady=5)

# Button to submit the details
submit_btn = ttk.Button(app, text="Submit", command=submit)
submit_btn.grid(column=1, row=3, padx=10, pady=20)

# make it scrollable
# Create a Scrollbar widget
scrollbar = tk.Scrollbar(app)
scrollbar.grid(row=4, column=3, sticky='ns')

# Text widget to display results
result_text = tk.Text(app, width=40, height=10, wrap=tk.WORD, yscrollcommand=scrollbar.set)
result_text.grid(column=0, row=4, columnspan=2, padx=10, pady=10)
result_text.config(state="disabled")
# result_text.pack(expand=True, fill=tk.BOTH)

scrollbar.config(command=result_text.yview)

app.mainloop()
```

能够通过按下一个按钮就生成一个完整的故事令人兴奋，但如果我们还能通过按下一个按钮为我们的故事生成插图呢？

## 生成图像

OpenAI 库允许我们利用 DALL-E 2，根据提示词生成 128x128、256x256 或 1024x1024 分辨率的图像。在我们的示例中，我们将使用用户输入来构建提示词，生成一张 256x256 的图像用于我们的故事。

首先，安装必要的 Python 库来显示图像。对于我们的故事讲述应用，我们需要能够从 URL 检索图像数据并将其显示在标签控件中的库。我们将使用 `requests` 库来访问 URL 并获取数据，使用 Pillow 库将该响应渲染成图像。

图 30

```
pip install Pillow requests
```

安装了所需的库后，我们现在可以使用它们来获取图像。

图 31

```
import openai
import requests
from PIL import Image, ImageTk
```

首先，让我们在应用中添加一个新的 Tk 标签控件，用于在控件设置区域中容纳我们的图像：

图 32

```
image_holder = tk.Label(app)
image_holder.grid(column=0, row=5, columnspan=4,
                  padx=10, pady=10)
```

接下来，让我们创建一个 Python 函数，该函数使用 OpenAI API，特别是 `Image.create` 函数，根据我们的提示词生成图像。为此任务，我们将使用 `image-alpha-001` 模型。

图 33

```
def generateImage(animal1, animal2, scenario):
    response = openai.Image.create(
        model="image-alpha-001",
        prompt=f"cartoon image of a {animal1} and a {animal2} discussing {scenario}",
        n=1,  # 要生成的图像数量
        size="256x256",  # 生成图像的尺寸
        response_format="url"  # 接收图像的格式
    )
    image_url = response.data[0]["url"]
    return image_url
```

## 显示图像

`generateImage` 函数的响应为我们提供了显示故事图像所需的图像 URL。让我们创建一个新函数，该函数接受 DALL-E 2 生成的图像 URL 和用于容纳图像的 Tk 标签作为参数。该函数将做两件事：向该 URL 发出请求以获取数据，并将 HTTP 响应返回的数据放入我们的 Tk 库可显示的图像格式中。

图 34

```
def display_image_from_url(image_holder, url):
    # 从 URL 获取图像
    response = requests.get(url)
    image_data = BytesIO(response.content)

    # 使用 PIL 和 tkinter 打开并显示图像
    image = Image.open(image_data)
    photo = ImageTk.PhotoImage(image)

    # 在标签控件中显示图像
    update_label_with_new_image(image_holder, photo)
```

一旦我们有了实际的图像，我们就可以用图像更新我们的标签，以在 UI 中显示：

图 35

```
def update_label_with_new_image(label, photo):
    label.config(image=photo)
    label.image = photo  # 保持引用以避免垃圾回收
```

唯一剩下的任务是修改提交函数，以调用我们的图像生成函数和图像显示函数：

图 36

```
def submit():
    animal1 = combo1.get()
    animal2 = combo2.get()
    scenario = entry_box.get()

    prompt = f"Create a play between a {animal1} and a {animal2} with 10 lines of dialog with each animal taking turns to speak. Leave a vertical space between lines after each animal speaks. Here is the scenario in which they will engage: {scenario}\n"
    messages = [{'role': 'user', 'content': prompt}]
    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=messages,
        temperature=0.8,
        top_p=1.0,
        frequency_penalty=0.0,
        presence_penalty=0.6,
    )

    chatGPTAnswer = response["choices"][0]["message"]["content"]
    print(chatGPTAnswer)

    result_text.config(state="normal")
    result_text.delete(1.0, tk.END)  # 清除任何先前的结果
    result_text.insert(tk.END, chatGPTAnswer)
    result_text.config(state="disabled")

    image_url = generateImage(animal1, animal2, scenario)
    display_image_from_url(image_holder, image_url)
```

所有步骤完成后，一旦我们使用茶会参数点击提交按钮，我们应该会看到类似以下的内容：

## 动物讨论场景

选择动物 1：狮子
选择动物 2：大象
输入讨论场景：茶会

提交

狮子：你好，大象！很高兴能和你一起参加这个茶会。
大象：确实如此，狮子！这是我的荣幸。我们可以开始了吗？
狮子：当然，大象。茶闻起来非常香。
大象：我完全同意，狮子。让我们品尝第一口吧，好吗？
狮子：啊，味道真美妙！真是绝妙的风味融合。

![](img/1c487f2f682aef955fe7e1ba555acb17_50_0.png)

图 37. 故事与图像

## 从我们的故事创建 PDF

虽然我们可以在 UI 中看到整个故事，但将故事放入一种可以与他人分享的形式会更好。让我们添加一个新函数，该函数利用一个名为 `reportlab` 的 Python 模块来实现这一点。首先使用 pip 安装 reportlab：

图 38

```
pip install reportlab
```

现在，导入创建 PDF 所需的 reportlab 库：

图 39

```
from reportlab.lib.pagesizes import letter
from reportlab.lib.units import inch
from reportlab.platypus import SimpleDocTemplate, Image as ReportLabImage, Paragraph
from reportlab.lib.styles import getSampleStyleSheet
```

现在让我们在 UI 中添加一个按钮，以允许我们创建 PDF 文件：

图 40

```
# 提交详情的按钮
create_pdf_btn = ttk.Button(
    app,
    text="Create Pdf",
    command=lambda: create_pdf(result_text.get(1.0, tk.END))
)
create_pdf_btn.grid(column=2, row=3, padx=10, pady=20)
```

因为我们将结果文本作为按钮命令中的参数传递，所以我们需要使用 Python lambda 表达式来包装 `create_pdf` 调用。

接下来，我们希望确保能够生成故事图像。为了方便起见，我们不会尝试从 Tk 控件中提取图像，而是在使用 `display_image_from_url` 函数生成图像后立即将其保存为图像文件：

图 41

```
def display_image_from_url(image_holder, url):
    # 从 URL 获取图像
    response = requests.get(url)
    image_data = BytesIO(response.content)

    # 使用 PIL 和 tkinter 打开并显示图像
    image = Image.open(image_data)

    # 将图像保存为 PNG，以便用于 PDF 导出
    image.save(pil_image_path, "PNG")

    photo = ImageTk.PhotoImage(image)

    update_label_with_new_image(image_holder, photo)
    return image
```

现在我们拥有了创建 PDF 所需的一切，让我们编写 `create_pdf` 函数来处理文件生成。

函数 `create_pdf` 旨在根据给定的对话文本生成 PDF 文档。首先，它检查提供的 `dialog_text` 是否为空，如果为空，则显示错误消息，敦促用户在继续之前生成对话。如果对话文本可用，它使用 `SimpleDocTemplate` 函数初始化 PDF 文档，文件名为 "output.pdf"，并将页面大小设置为标准信纸尺寸。然后，函数建立一个内容列表，用于编译将放入 PDF 中的项目。我们保存的 PNG 图像（来自之前的 `display_image_from_url` 调用）被调整为特定尺寸并附加到列表中。然后，对提供的对话文本进行格式化，以确保换行符在 PDF 格式中得到适当转换。此格式化的文本被转换为带样式的段落，然后添加到 PDF 内容中。最后，使用指定的内容构建 PDF 文档。成功创建 PDF 后，会显示一个消息框，通知用户 PDF 已成功生成。

图 42

```
pil_image_path = "c:\\temp\\temp__storytelling_image.png"

# 此函数将创建 PDF
def create_pdf(dialog_text):
    if len(dialog_text) == 0:
        messagebox.showerror("Error", "Please generate the dialog first!")
        return

    # 3. 创建一个包含提取的图像和一些文本的 PDF
    doc = SimpleDocTemplate("output.pdf", pagesize=letter)

    # 创建 PDF 的内容列表
    contents = []

    # 添加
```

## 生成 PDF

首先，让我们选择一个更具对抗性的故事，让狮子和大象进行一场决斗。点击提交按钮后，将得到以下结果。

![](img/1c487f2f682aef955fe7e1ba555acb17_57_0.png)

图 43. 狮子 vs 大象

现在点击创建 PDF 按钮，它应该会快速生成一个名为 output PDF 的文件。以下是 Adobe Acrobat 中显示的结果：

![](img/1c487f2f682aef955fe7e1ba555acb17_58_0.png)

狮子：（咆哮）准备好吧，大象！今天，我们用一场决斗来解决分歧。
大象：（吼叫）很好，狮子。我接受你的挑战。让我们的力量来决定胜者。

狮子：（低吼）你可能体型占优，但我拥有敏捷和狡猾。
大象：（隆隆声）不要低估我的智慧，狮子。我拥有的不仅仅是蛮力。

狮子：（咆哮）我们将看看在这场强者的战斗中谁会胜出。
大象：（跺脚）确实如此，狮子。这场决斗将揭示动物王国真正的冠军。

狮子：（踱步）我会精准出击，将你击倒，大象。
大象：（扇动耳朵）你的吼声很强大，但我的力量是无与伦比的。

狮子：（绕圈）我是丛林之王。你将臣服于我。
大象：（摆动象鼻）草原是我的领地，狮子。我不会屈服于你的傲慢。

狮子：（怒视）准备迎接失败吧，大象。这场决斗现在结束。
大象：（高举象鼻）我将坚守阵地，狮子。胜者将由命运决定。

## 使用 python-dotenv 保护 API 密钥

在代码中暴露 API 密钥和敏感数据是严重的安全风险。幸运的是，python-dotenv 提供了一种将 API 密钥配置与代码分离的方法，这也简化了不同环境下的配置。以下是如何使用 python-dotenv 保护 API 密钥的详细说明。

### 什么是 python-dotenv？

python-dotenv 是一个 Python 库，允许我们在 .env 文件中指定环境变量。这使得敏感数据（如 API 密钥）与源代码分离。一旦指定，这些变量就可以在运行时读入我们的 Python 环境。

### 保护 API 密钥的步骤：

直接在 Python 代码中分配 API 密钥是危险的；以下是三个主要原因。

- **版本控制** 如果你将包含 API 密钥的代码提交到 Git 等版本控制系统，你的密钥就会成为仓库历史的一部分。任何有权限访问仓库的人都可以看到并滥用你的密钥，尤其是当仓库是公开的时候。
- **意外泄露** 在与同事分享代码、在论坛或其他平台发布时，存在无意中泄露 API 密钥的风险。意外泄露可能导致未授权访问。
- **财务风险** 对于按使用量收费的服务，使用泄露的 API 密钥进行的未授权访问可能导致意外且可能高额的费用。

为了规避这些安全挑战，我们将集成一个名为 dotenv 的库到代码中。这个工具允许我们将 API 密钥存储在比代码库更安全、更隐蔽的位置。

首先，你需要安装 python-dotenv 库。使用 pip 进行安装：

图 45

```
pip install python-dotenv
```

**设置 .env** 在项目根目录下创建一个 .env 文件。在此文件中，你可以设置你的 API 密钥：

图 46

```
OPENAI_API_KEY=YourActualAPIKeyHere
```

**在 Python 中访问 API 密钥** 有了 .env 文件后，你现在可以修改 Python 代码来读取此文件：

图 47

```python
import os
from dotenv import load_dotenv

# 加载 .env
load_dotenv()

# 访问 API 密钥
openai_api_key = os.getenv('OPENAI_API_KEY')
```

python-dotenv 在哪里查找 .env 文件？

默认情况下，python-dotenv 会在调用 load_dotenv 的同一目录中查找 .env 文件。如果你的项目结构更复杂，且 .env 文件不在根目录中，你可以将 .env 文件的路径作为参数提供给 load_dotenv()。

如果你不想使用 .env 文件，也可以直接在你的环境中设置环境变量，或使用平台为此提供的其他机制。如果实际环境中存在与 .env 文件中同名的变量，实际的环境变量将优先于 .env 文件。这在你想为应用程序的不同阶段（例如，开发、测试、生产）更改环境变量时非常方便。

**重要提示：**

- 确保将 .env 文件添加到 .gitignore 中，以防止它被提交到 Git 等版本控制系统。这对于保持你的秘密，嗯，秘密至关重要。
- **环境特定** 对于不同的环境（开发、生产、预发布等），你可以有不同的 .env 文件，如 .env.development、.env.production 等。这有助于将特定于环境的配置分开。
- **无默认值** 如果 os.getenv 找不到指定的环境变量，它将返回 None。如果你期望在密钥不存在时有一个默认值，你可以将其作为第二个参数提供，例如：`os.getenv('KEY_NAME', 'your_default_value')`。不过，如果你打算共享代码或将其放入公共源代码控制仓库，你的 default_value 可能不应该是你的实际密钥。

通过遵循上述步骤和指南，你可以确保你的 API 密钥和敏感数据保持安全，并与应用程序的代码库分离。

## 结论

在本章中，我们深入探讨了 OpenAI 的能力与 Python 多功能的 Tk 和 Tkinter 库的协同融合。我们精心打造了一个应用程序，它不仅展示了机器学习的力量，还将用户置于主导地位，使他们能够在特定场景中，用自己选择的两种动物创造出独特的故事。这些库的无缝集成证明了当用户友好的界面与 AI 驱动的内容生成相遇时，其潜力是无限的。随着本章的结束，更多的可能性就在前方。我们将揭示使用 ChatGPT 制作通用翻译器的秘密，将一种语言的口语无缝转换为另一种语言。翻页吧，见证通信的未来！

## 创建你自己的巴别鱼

![](img/1c487f2f682aef955fe7e1ba555acb17_65_0.png)

图 48. 巴别鱼

## 引言

想象一个充满多样且充满活力的外星文明的宇宙，每个文明都说着自己神秘、拗口的语言。在道格拉斯·亚当斯异想天开且才华横溢的《银河系漫游指南》中，理解这些外星语言的秘诀不是什么花哨的装置或超能力。而是一条鱼！不是普通的鱼，而是巴别鱼，一种神奇的生物，当塞进耳朵里时，它能解码任何外星语言，让听者瞬间理解。现在，从那个星际领域跃迁到我们自己的数字时代，我们正处于一项同样奇妙发明的边缘：ChatGPT Python 应用程序。不需要湿漉漉、软塌塌的鱼——只需要一个最先进的算法，捕捉你的口语，并以惊人的准确度将其翻译成你想要的任何语言。从银河系的壮丽景象到你耳机的音频，通用通信的梦想即将成为现实。

## 库设置

为了开启我们创建翻译奇迹的旅程，我们将使用一些必要的Python库来搭建基础。这些库将使我们的应用程序能够：

-   监听语音并将其捕获为WAV文件。
-   利用ChatGPT的Whisper模型的强大功能，将录制的语音转录为文本。
-   使用先进的chatgpt3-turbo模型，无缝翻译转录内容。
-   最后，通过Google的文本转语音服务，为翻译后的文本注入生命，使其能够发声。

有了这些工具，我们已准备好跨越语言障碍，连接全球的声音！

让我们为项目安装必要的Python库。

图49

```
pip install python-dotenv sounddevice numpy pydub pygame gtts wavio
```

以下是每个库的说明：

这个库用于从`.env`文件中读取键值对，并将它们添加到环境变量中。它对于管理密钥、数据库凭证或其他配置变量特别有用，可以避免将它们硬编码到应用程序中。我们在这里使用它来从`.env`文件中读取我们的OPEN AI Key，以使密钥更安全一些。

这个Python模块提供了对PortAudio库的绑定，使您能够处理音频数据。它可用于使用各种后端驱动程序播放和录制音频。我们在巴别鱼应用中使用它来从麦克风录制语音。

一个定义了使用numpy数组读写WAV文件的函数的Python模块。当您想结合numpy操作处理WAV文件输入/输出时，它是一个方便的工具。我们将使用wavio将sounddevice录制的音频数据捕获到WAV文件中。

一个跨平台的Python模块集，专为编写视频游戏而设计。它提供了创建窗口、绘制形状、捕获鼠标事件和播放声音等功能。虽然专为游戏设计，但pygame也可用于其他多媒体任务。在我们的案例中，我们利用了pygame从计算机扬声器播放语音的出色能力。

gtts（Google Text-to-Speech）是一个Python库和CLI工具，它与Google翻译的文本转语音API进行接口。您可以将语音mp3数据写入文件、类文件对象或标准输出。这意味着您可以非常轻松地使用此库将文本字符串转换为语音。

## 创建巴别鱼外壳

首先，我们将创建一个用户界面（UI），允许用户指定他们想要的翻译源语言和目标语言。如果您还记得第2章，我们使用了Tk库来满足UI需求。我们将再次使用这个可靠的库来构建我们的巴别鱼外壳。

以下是我们将要实现的UI元素的分解：

-   语言 两个下拉菜单，用户可以选择翻译的“输入”和“输出”语言。
-   时长 这将允许用户确定录音的长度。
-   录制 一个醒目的按钮，使用户能够启动他们希望翻译的语音的录制。
-   状态 这个基本功能将让用户了解应用程序正在进行的过程，确保他们始终掌握情况。

![](img/1c487f2f682aef955fe7e1ba555acb17_71_0.png)

图50. 巴别鱼UI

让我们看看UI的代码是什么样子的。

图51

```python
# create a dictionary to store the languages and
# their corresponding codes
languages = {
    'English': 'en',
    'Spanish': 'es',
    'French': 'fr',
    'German': 'de',
    'Russian': 'ru',
    'Chinese': 'zh'
}

app = tk.Tk()
app.title("Babel Fish")
style = ttk.Style()

# Label and ComboBox for the first animal
label1 = ttk.Label(app, text="Select Known Language")
label1.grid(column=0, row=0, padx=10, pady=5)
combo1 = ttk.Combobox(app, values=list(languages.keys()))
combo1.grid(column=1, row=0, padx=10, pady=5)
combo1.set("English")

# Label and ComboBox for the second animal
label2 = ttk.Label(app, text="Select Translated Language:")
label2.grid(column=0, row=1, padx=10, pady=5)
combo2 = ttk.Combobox(app, values=list(languages.keys()))
combo2.grid(column=1, row=1, padx=10, pady=5)
combo2.set("Spanish")

label_recording_duration = tk.Label(app, text="Recording Duration (seconds):")
label_recording_duration.grid(column=0, row=2, padx=10, pady=5)
combo_duration = ttk.Combobox(app, values=[5, 10, 15, 20, 25, 30])
combo_duration.grid(column=1, row=2, padx=10, pady=5)
combo_duration.set(5)

# Button to submit the text to translate
submit_btn = ttk.Button(app, text="Record", command=submit)
submit_btn.grid(column=1, row=3, padx=10, pady=20)

label_recording = tk.Label(app, text="Click the button to start recording", bg="lightgray", fg="white", width=60, height=2)
label_recording.grid(column=0, columnspan=2, row=8, padx=10, pady=20)

app.mainloop()
```

该代码使用Tkinter库初始化了一个图形用户界面（GUI）应用程序，具体命名为“Babel Fish”。

有两个下拉菜单（ComboBox）用于选择语言。第一个下拉菜单允许用户选择他们正在说或输入的语言。它被标记为“Select Known Language”，并提供英语、西班牙语、法语、德语和俄语等选项。默认情况下，它设置为“English”。

第二个下拉菜单被标记为“Select Translated Language”，允许用户选择所需的翻译输出语言。它提供相同的语言选择集，默认设置为“Spanish”。

有一个用于录音时长的下拉菜单，允许用户选择5到30秒之间的时间，默认设置为5秒。

有一个标记为“Record”的按钮，当点击时，会触发一个名为submit的函数，该函数将调用submit方法来执行整个录音和翻译过程。

在此按钮下方，一个标签为用户提供指示，表明他们应该点击按钮开始录制。此标签具有浅灰色背景和白色文本。

最后，GUI事件循环通过`app.mainloop()`启动，确保应用程序保持打开状态并响应用户交互。

## 提交（录制）函数

当您点击那个录制按钮时，奇迹发生了！它激活了submit函数，该函数启动一系列任务：捕获您的声音、转录您所说的内容、完美地翻译它，然后提供结果的音频。🖊️ 让我们揭开这些过程背后的奥秘！

## 分析submit方法

深入研究submit方法，我们已将该过程提炼为一系列简单的步骤：

-   此函数获取用户的语音。
-   将捕获的音频转换为文本格式。
-   处理转录的文本并将其转换为用户选择的语言。
-   为翻译后的文本发声，使用户能够听到翻译结果。

以下是submit方法实现的详细说明：

图52

```python
def submit():
    set_wait_cursor()

    # 1. Capture Audio
    capture_audio()

    # 2. Transcribe the Audio
    transcription = transcribe()

    # 3. Translate the Transcribed Audio
    resulting_translation = translate(combo1.get(), combo2.get(), transcription)

    # 4. Voice the Translated Text
    text_to_speech(resulting_translation, combo2.get())

    reset_status()
    set_normal_cursor()
```

此方法的组织方式旨在确保从捕获用户语音到呈现可听翻译的无缝过渡。

## 录制语音

![](img/1c487f2f682aef955fe7e1ba555acb17_76_0.png)

图53. 录制状态

当用户点击录制按钮时，状态标签将变为红色，并开始录制语音，持续时间由下拉菜单中选择的时长决定。让我们深入研究下面显示的`capture_audio`方法：

图54

```python
def capture_audio():
    # Indicate start of recording
    label_recording.config(text="Recording...", bg="red")
    app.update()

    # get number of seconds from dropdown
    duration = int(combo_duration.get())
    samplerate = 44100
    audio = sd.rec(int(samplerate * duration),
```

## 理解 capture_audio 方法

`capture_audio` 函数的主要目标是录制用户指定时长的音频，然后将该音频保存为 WAV 文件。以下是该方法的逐步说明：

**告知用户我们正在录音**

图 55

```python
label_recording.config(text="Recording...", bg="red")
app.update()
```

`label_recording` 被更新以显示文本“Recording...”，其背景颜色被设置为红色。这为用户提供了录音正在进行的视觉反馈。
随后调用 `app.update()` 来刷新图形用户界面，确保更新的标签立即可见。

**设置录音参数**

图 56

```python
# get duration in seconds from the dropdown
duration = int(combo_duration.get())
samplerate = 44100
```

该函数从 `combo_duration` 下拉菜单中获取所需的录音时长，并将其转换为整数，存储在 `duration` 变量中。
采样率 `samplerate` 被设置为 44,100 Hz（或 44.1 kHz），这是音频录制中常用的采样率，尤其适用于音乐和人声。

**录制音频**

图 57

```python
audio = sd.rec(int(samplerate * duration),
               samplerate=samplerate,
               channels=2,
               dtype='int16')
sd.wait()
```

该函数调用 `sounddevice` 库中的 `sd.rec()` 来开始录制音频。传递了几个参数：
要录制的总样本数，计算为采样率和时长的乘积。
采样率本身。
声道数（2，用于立体声录制）。
音频数据的数据类型（表示 16 位 PCM 编码）。
之后，调用 `sd.wait()` 以确保程序等待直到录制完成。

**完成录音**

图 58

```python
label_recording.config(text="Finished Recording", bg="green")
app.update()
```

录制完成后，`label_recording` 再次被更新，显示“Finished Recording”并带有绿色背景。这告知用户录制过程已成功完成。
另一次 `app.update()` 确保这些图形用户界面更改被及时显示。

**保存音频**

图 59

```python
# Save the numpy array to a WAV file using wavio
wav_path = "c:\\temp\\myrecording.wav"
wavio.write(wav_path, audio, samplerate, sampwidth=2)
```

录制的音频数据（存储在 `audio` numpy 数组中）被保存为 WAV 文件。为此使用了 `wavio.write()` 函数。该函数接受几个参数：
WAV 文件应保存的文件路径（本例中为 "c:\temp\myrecording.wav"）。
音频数据本身。
采样率。
采样宽度（表示 16 位样本，因为 2 字节等于 16 位）。

## 总结

`capture_audio` 函数无缝地处理了捕获用户语音、更新图形用户界面以指示进度以及将音频数据保存为 WAV 文件的过程。

## 转录音频

![](img/1c487f2f682aef955fe7e1ba555acb17_81_0.png)

图 60. 转录音频

在这里，我们充分利用了 ChatGPT 的智慧。ChatGPT 不仅能够响应文本，它也经过了音频训练。它能够获取我们的 WAV 文件并将其转录为文本。ChatGPT 也适用于其他格式，但为了本练习的目的，我们使用了 WAV 文件。以下是调用 ChatGPT 的转录方法以获取表示文本的代码。请注意，这是一个相当简短的方法！

图 61

```python
def transcribe():
    audio_file = open("c:\\temp\\myrecording.wav", "rb")
    set_label("Transcribing...")
    transcription = openai.Audio.transcribe(
        model='whisper-1',
        file=audio_file
    )
    audio_file.close()
    print('transcription: ' + f'{transcription["text"]}\n\n')
    return transcription["text"]
```

## 理解 transcribe 方法

`transcribe` 函数封装了使用 ChatGPT 的功能将口语（来自音频文件）转换为书面文本的过程。

以下是该方法的逐步说明：

### 打开音频

图 62

```python
audio_file = open("c:\\temp\\myrecording.wav", "rb")
```

该函数首先以二进制读取模式打开我们从之前的方法 `capture_audio` 创建的音频文件。这存储在变量 `audio_file` 中。

### 更新用户

图 63

```python
set_label("Transcribing...")
```

使用参数“Transcribing...”调用 `set_label` 函数。它用于在状态标签中告知用户转录过程正在进行中。

### 使用 ChatGPT 进行转录

图 64

```python
transcription = openai.Audio.transcribe(
    model='whisper-1',
    file=audio_file
)
```

通过 `openai.Audio.transcribe` 方法利用了 ChatGPT 的转录功能。提供了两个参数：
`model='whisper-1'`：这指定了用于转录的模型。‘whisper-1’ 是一个专为音频转录设计的模型。
`file=audio_file`：这是我们想要转录的音频文件（在 `capture_audio` 中生成）。
生成的转录结果存储在 `transcription` 变量中。

### 清理资源

图 65

```python
audio_file.close()
```

使用 `close` 方法关闭音频文件。这确保了在不再需要系统资源后将其释放。

### 打印并返回

图 66

```python
print('transcription: ' + f'{transcription["text"]}\n\n')
return transcription["text"]
```

转录的文本被打印到控制台以供调试，最后，转录结果从函数中返回。这允许程序的其他部分访问和利用转录的文本。
我们需要使用 `text` 键从响应中提取文本，以检索 `Audio.transcribe` 方法返回的转录文本字符串。

## 总结

`transcribe` 函数提供了一个简化的流程，使用 ChatGPT 的 ‘whisper-1’ 模型将语音（在 WAV 文件中捕获）转换为文本内容。这展示了 ChatGPT 的多功能性，证明了它不仅在基于文本的交互中有用，而且在处理音频数据方面也很有用。

## 翻译语音

![](img/1c487f2f682aef955fe7e1ba555acb17_86_0.png)

图 67. 翻译

通过向 API 提供结构良好的提示，用户可以轻松地指示 ChatGPT 将文本从一种语言翻译成另一种语言。这不仅涉及简单的逐词翻译，还考虑了源语言和目标语言的上下文、习语和文化细微差别。

## 理解 translate 方法

`translate` 方法获取我们的母语文本并将其翻译成相应的语言文本。我们应用程序的默认设置是从英语翻译成西班牙语，但您可以从下拉菜单中选择任何您想要的语言。ChatGPT 实际上可以处理更多语言的翻译。以下是一些：

- 英语
- 西班牙语
- 法语
- 德语
- 中文（简体）
- 中文（繁体）
- 俄语
- 意大利语
- 葡萄牙语
- 荷兰语
- 日语
- 韩语
- 阿拉伯语
- 瑞典语
- 丹麦语
- 芬兰语
- 挪威语
- 土耳其语
- 波兰语
- 希腊语
- 希伯来语
- 印地语
- 印度尼西亚语
- 泰语
- 匈牙利语
- 捷克语
- 罗马尼亚语
- 保加利亚语
- 克罗地亚语
- 乌克兰语
- 斯洛伐克语
- 立陶宛语
- 斯洛文尼亚语
- 爱沙尼亚语
- 拉脱维亚语
- 孟加拉语
- 旁遮普语
- 古吉拉特语
- 马拉地语
- 泰卢固语
- 马拉雅拉姆语
- 卡纳达语
- 奥里亚语
- 马来语
- 菲律宾语
- 越南语

注意：虽然 ChatGPT 可以在这些语言之间进行翻译，但翻译的质量和流畅度可能会有所不同。对于专业或关键的翻译，建议使用专门的翻译服务或软件。

图 68

```python
def translate(language1, language2, text):
    set_label("Translating...")
    prompt = f"Translate the following from {language1} to {language2}: {text}"
    messages = [{'role': 'user', 'content': prompt}]
    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=messages,
        temperature=0.8,
        top_p=1.0,
        frequency_penalty=0.0,
        presence_penalty=0.6,
    )
    chat_gpt_translation = response["choices"][0]["message"]["content"]
    return chat_gpt_translation
```

## 方法分解

## 设置标签

```
set_label("Translating...")
```

`set_label` 函数将状态更新为“正在翻译…”，向用户提供反馈，表明系统正在处理文本翻译。

## 构建提示词

```
prompt = f"Translate the following from {language1} to {language2}: {text}"
```

此步骤构建一个名为 `prompt` 的字符串。它作为指令，用于指导 GPT-3.5-turbo 模型执行翻译任务。例如，当将单词“Hello”从英语翻译成西班牙语时，构建的提示词为：“Translate the following from English to Spanish: Hello”。

## 创建消息数组

```
messages = [{'role': 'user', 'content': prompt}]
```

此处，消息被组织成 GPT-3.5-turbo 聊天模型所预期的格式。虽然该模型设计用于处理一系列对话消息，但在我们的场景中，`messages` 数组仅包含一个条目，作为翻译提示词。

## 执行 API 调用

```
response = openai.ChatCompletion.create(
    model="gpt-3.5-turbo",
    messages=messages,
    temperature=0.8,
    top_p=1.0,
    frequency_penalty=0.0,
    presence_penalty=0.6,
)
```

在此阶段，向 OpenAI 的 API 发送一个请求，包含以下关键参数：

- `model`：指代所使用的特定模型版本，在我们的案例中是“gpt-3.5-turbo”。
- `messages`：包含我们在上一步构建的消息数组。
- `temperature`：调节模型回复的随机性。接近 0 的值会产生更可预测的输出，而接近 1 的值则引入更大的随机性。
- `top_p`：实现核采样上限，确保用于选择 token 的累积概率低于指定阈值。
- `frequency_penalty` 和 `presence_penalty`：这些参数调整模型根据 token 在数据集中重复出现的频率来选择 token 的倾向。

API 调用后，会收到一个响应。我们期望的翻译结果就嵌套在这个响应结构中。

## 提取响应

```
chat_gpt_translation = response["choices"][0]["message"]["content"]
```

最后，该方法从响应的深层结构中提取并返回翻译后的内容。

## 总结

此方法的核心是调用 `openai.ChatCompletion` 方法，并提供一个提示词，指示 ChatGPT 将文本从一种语言翻译成另一种语言。我们从该调用中检索响应内容，并返回翻译后的文本。

## 文本语音化

![](img/1c487f2f682aef955fe7e1ba555acb17_93_0.png)

图 74. 播放翻译结果

从文本到语音的转换不仅仅是将词语转换为声音，还在于捕捉正确的语调、节奏和重音，使听觉体验尽可能自然和引人入胜。通过此过程，我们将使用特定的 Python 库，使我们的翻译文本不仅可读，而且可听。无论是出于无障碍访问、多任务处理，还是仅仅偏好音频内容，文本语音化都能丰富用户体验，为我们的应用增添一个动态维度。

## 探索 text_to_speech 方法

有了翻译好的文本，现在是时候赋予它声音了！我们将利用 Google 强大的文本转语音引擎，将我们的翻译转换为清晰的 MP3 音频文件。并且，借助 `pygame`，我们可以无缝地通过计算机扬声器播放出来。

让我们看看代码：

```
def text_to_speech(translated_text, language):
    set_label("Playing...")
    # 使用 Google 的文本转语音库将翻译后的文本转换为语音
    tts = gTTS(translated_text, lang=languages[language], slow=False)

    # 将结果保存到临时 mp3 文件
    tts.save('C:\\temp\\hello.mp3')

    # 初始化 pygame mixer
    pygame.mixer.init()
    pygame.mixer.music.load('C:\\temp\\hello.mp3')
    pygame.mixer.music.play()

    # 如果你想让程序在音频播放完成前保持运行：
    while pygame.mixer.music.get_busy():
        pygame.time.Clock().tick(10)  # 这将等待并让音乐播放。

    # 关闭 mp3 文件
    pygame.mixer.music.stop()
    pygame.mixer.quit()
    os.remove('C:\\temp\\hello.mp3')
```

## text_to_speech 函数详解

`text_to_speech` 函数是文本转换和音频播放功能的优雅结合。以下是逐步分解：

### 设置应用状态

```
set_label("Playing...")
```

我们应用的状态更新为“正在播放…”，向用户提供反馈，表明音频播放正在进行中。

### 文本转换为语音

```
tts = gTTS(translated_text, lang=languages[language], slow=False)
```

使用 Google 的文本转语音库，将翻译后的文本转换为语音。语音的语言由 `language` 变量决定，该变量从 `languages` 字典中获取相应的语言代码。

### 保存为 MP3

```
tts.save('C:\\temp\\hello.mp3')
```

从转换中获得的音频随后被临时保存为名为“hello.mp3”的 MP3 文件，存放在指定目录中。

### 使用 pygame 初始化并播放

```
pygame.mixer.init()
pygame.mixer.music.load('C:\\temp\\hello.mp3')
pygame.mixer.music.play()
```

为了播放我们保存的音频文件，我们使用 `pygame` 库。首先，初始化混音器，然后加载我们保存的 MP3 文件，最后进行播放。

### 等待音频播放完成

```
while pygame.mixer.music.get_busy():
    pygame.time.Clock().tick(10)
```

为了确保函数在音频完成前不会继续执行，代码会等待音频播放完毕。`tick` 函数允许系统定期检查音频是否仍在播放。

### 清理

```
pygame.mixer.music.stop()
pygame.mixer.quit()
os.remove('C:\\temp\\hello.mp3')
```

音频播放完毕后，将执行这些清理步骤。停止音频播放，退出混音器，并删除临时 MP3 文件以释放空间。

## 总结

这个函数通过一点代码魔法，轻松地将翻译后的文本转化为清晰的音频。通过利用 Google 文本转语音进行翻译和 `pygame` 进行音频播放，我们将构建高级 AI 翻译器的愿景变为了现实！

## 结束巴别鱼之旅

在我们的整个探索过程中，我们从捕获原始音频的简单开端，一路走到了通过声音传达翻译信息的激动人心的终点。我们的 BabelFish Python 应用是一个实际的例子，展示了多种技术的和谐融合：捕获实时语音、使用 ChatGPT 的 Whisper 模型进行转录、使用 ChatGPT 的 turbo 引擎进行跨语言翻译，最后，通过 `pygame` 渲染的 Google 文本转语音将信息回传给我们。

这个工具的前景广阔。想象一下，为视频会议或商务会议集成实时翻译，确保每个人，无论其母语如何，都能保持同步。或者，稍加调整，我们的应用可以辅助学习和练习新语言，充当纠正发音和语法的导师。这里奠定的基础也可以重新用于语音控制的家庭自动化，甚至企业的交互式语音应答系统。潜力仅受限于我们的想象力。当我们结束这一章时，展望这个 BabelFish 应用接下来可能引领我们走向何方，令人兴奋不已——它将为我们打开通往多语言世界的大门！

## 三食材食谱生成器

![](img/1c487f2f682aef955fe7e1ba555acb17_99_0.png)

图 82. 机器人正在制作食谱

## 准备开启一场史诗般的烹饪冒险！

昨晚，我打开冰箱门，映入眼帘的却是一片“荒凉”。上次采购后只剩下三位“幸存者”：一个茄子、一块帕尔马干酪和一个孤零零的面包卷。现在，任何普通人都可能把它们一股脑扔进锅里，然后听天由命。但是，如果你能挥一挥魔杖，就能变出一份诱人的食谱，而且是专门为这三种食材量身定制的呢？愿望成真了。在本章中，我们将借助强大的 Chat GPT API，创造出意想不到的盛宴！准备好一夜之间成为烹饪魔法师了吗？让我们一起编写代码魔法吧！

## 启动我们的烹饪代码之旅

在深入编写食谱生成代码之前，让我们先确保拥有一个纯净的 Python 环境。这可以防止与现有软件包或依赖项产生潜在冲突。虚拟环境就是我们烹饪这款应用的可靠厨房，让我们清楚地知道添加了哪些库。首先设置虚拟环境；如果你使用的是 PC，请在你的食谱项目目录中执行以下命令：

图 83

```
python -m venv recipe
```

## 激活虚拟厨房

要在 PC 上激活我们的虚拟环境，我们将使用虚拟环境贴心提供的便捷激活脚本。在你创建虚拟环境的目录中，执行以下命令（适用于我们的 PC 厨师们）：

图 84

```
. \recipe\Scripts\activate.bat
```

对于我们的 Linux 烹饪程序员，可以使用以下命令来激活：

图 85

```
source recipe/bin/activate
```

## 准备厨房

让编码盛宴开始吧！厨房准备就绪，现在是时候储备必要的工具了。安装 Flask 应用程序所需的软件包：

图 86

```
pip install flask openai render_template python-dotenv
```

## 主页

现在开始烹饪！首先为我们的主页 `index.html` 编写一个模板。请注意，此模板需要放在我们应用中一个名为 `templates` 的文件夹中，以便模板渲染引擎（jinja2）能够找到它。

图 87

```html
<html>
<head>
<title>Recipe Generator</title>
</head>
<body>
<h2>Input 3 Ingredients</h2>
<form action="/generate_recipe" method="post">
<input type="text" name="ingredient" placeholder="Ingredient 1" required>
<input type="text" name="ingredient" placeholder="Ingredient 2" required>
<input type="text" name="ingredient" placeholder="Ingredient 3" required>
<input type="submit" value="Generate Recipe">
</form>
</body>
</html>
```

让我们分解一下 HTML，重点关注表单及其相关组件的核心部分：

图 88

```html
<form action="/generate_recipe" method="post">
```

这是一个表单元素的开始。其内部的所有内容都将成为用户输入收集机制的一部分。

`action="/generate_recipe"` 指定了表单数据提交后应发送到的服务器 URL。在此例中，表单数据将被发送到服务器上的 `/generate_recipe` 路由。
`method="post"` 表示用于发送数据的 HTTP 方法。选择 POST 方法是为了安全地发送数据。

图 89

```html
<input type="text" name="ingredient" placeholder="Ingredient 1" required>
<input type="text" name="ingredient" placeholder="Ingredient 2" required>
<input type="text" name="ingredient" placeholder="Ingredient 3" required>
```

这些标签创建了文本框，用户可以在其中输入食材。
`type="text"` 指定它们是文本输入字段。
`name="ingredient"` 表示从表单收集数据时的名称。所有三个输入框都使用相同的名称 `ingredient`，因此它们将作为列表从服务器检索。
`placeholder="Ingredient X"` 是在用户输入前显示在文本框中的提示。它指导用户输入什么内容。
`required` 意味着用户必须在提交表单前填写此输入框。

图 90

```html
<input type="submit" value="Generate Recipe">
```

这创建了一个用于提交表单的按钮。

`type="submit"` 表示它是一个提交按钮。点击时，它会将表单数据发送到服务器。
`value="Generate Recipe"` 是显示在按钮上的文本，引导用户在输入食材后点击它。

图 91

```html
</form>
```

这关闭了表单标签。开始标签和此结束标签之间的所有内容都被视为表单的一部分。

本质上，这段 HTML 代码为用户设置了一个输入机制，用于提交三种食材，然后根据这些输入请求一个食谱。数据使用 POST 方法安全地发送到服务器上的 `/generate_recipe` 端点。

如果我们在浏览器中查看这个模板，它看起来会像下面这样：

## Input 3 Ingredients

Ingredient 1

Ingredient 2

Ingredient 3

Generate Recipe

图 92. 浏览器中的原始模板

## 在 Flask 中渲染模板

渲染我们的 Jinja2 模板所需的基本代码如下所示。我们只需导入 flask 和 `render_template` 函数，并使用它来渲染主页。

图 93

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def index():
    return render_template('index.html')
```

让我们逐步分解这段代码片段，以理解它在 Flask 和模板渲染上下文中的工作原理：

图 94

```python
from flask import Flask, render_template
```

这里，我们从 Flask 库导入必要的组件：
- `Flask`：这是我们用来创建 Flask 应用程序实例的主类。
- `render_template`：这是 Flask 提供的一个函数，用于渲染我们的 Jinja2 模板。

## Flask 应用

图 95

```python
app = Flask(__name__)
```

使用 `app = Flask(__name__)` 实例化 Flask 应用程序。这会创建一个 Flask 类的实例，它将是我们的 Web 应用程序。

## 路由

图 96

```python
@app.route('/')
```

`@app.route('/')` 是 Flask 提供的一个装饰器。这个装饰器告诉 Flask，当访问应用程序的根 URL 时，应该执行下面的函数（在本例中是 `index()`）。简单来说，当有人访问我们应用的主页时，这个函数就会被调用。

## 视图

图 97

```python
def index():
    return render_template('index.html')
```

这个名为 `index` 的函数就是 Flask 所说的“视图函数”。当 Flask 调用此函数（因为它与 `'/'` 路由关联）时，它会执行其中的代码。在这个函数中，我们使用 `render_template` 函数来渲染 `index.html` 模板。

`render_template` 函数会在你的 Flask 应用程序的 `templates` 文件夹中查找名为 `index.html` 的文件。一旦找到该文件，它会处理任何 Jinja2 模板命令（如果存在），然后返回生成的 HTML。

返回的 HTML 随后由 Flask 发送到客户端的浏览器，因此当用户访问应用程序的根 URL 时，他们将看到 `index.html` 的内容。

本质上，这段简单的代码片段设置了一个基本的 Flask 应用程序，访问主页将显示名为 `index.html` 的已渲染 HTML 模板的内容。

## 运行应用程序

当你使用 pip 将 Flask 安装到虚拟环境中时，它实际上会安装一个名为 `flask.exe` 的可执行应用程序。你可以使用此命令通过以下命令在你的 Flask 代码上运行 Web 服务器：

图 98

```
flask --app recipe run
```

应用程序默认将在 `localhost` 的 5000 端口上运行。如果你在该位置打开任何浏览器，你将看到我们应用程序的主页：

![](img/1c487f2f682aef955fe7e1ba555acb17_111_0.png)

图 99. 运行 Flask 应用

## 为首页添加样式

要为我们的首页应用样式，请在应用目录内创建一个名为 `static` 的文件夹，并在其中创建一个名为 `css` 的子文件夹。

![](img/1c487f2f682aef955fe7e1ba555acb17_112_0.png)

图 100. css 文件夹的位置

在这个文件夹中，我们将放置一个名为 `style.css` 的新文件。现在，让我们为应用添加样式：

图 101

```css
/* Base Styling */
body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
    margin: 0;
    padding: 0;
}

/* Centered Form Styling */
form {
    max-width: 300px;
    margin: 50px auto;
    padding: 20px;
    background-color: #fff;
    box-shadow: 0 0 20px rgba(0, 0, 0, 0.1);
    border-radius: 8px;
}

h2 {
    text-align: center;
    margin-bottom: 20px;
}

/* Input Styling */
input[type="text"] {
    width: 95%;
    padding: 10px;
    margin-bottom: 10px;
    border: 1px solid #ccc;
    border-radius: 4px;
}

/* Button Styling */
input[type="submit"] {
    width: 100%;
    background-color: #007bff;
    color: #fff;
    padding: 10px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    transition: background-color 0.3s ease;
}

input[type="submit"]:hover {
    background-color: #0056b3;
}
```

在这个设计中，我们为应用选择了简单的灰色背景，搭配清晰的输入框和按钮样式。为了在我们的表单中应用这些样式，我们必须在 `index.html` 模板中链接 `style.css` 文件。Jinja2 提供了 `url_for` 函数，可以方便地实现样式资源的无缝集成。

图 102

```html
<html>
<head>
    <title>Recipe Generator</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='css/style.css') }}" />
</head>
```

现在，当我们在浏览器中运行应用时，会看到以下经过美化的表单：

## 输入 3 种食材

食材 1

食材 2

食材 3

生成食谱

图 103. 样式化的食谱表单

## 在 Flask 中利用 ChatGPT 进行烹饪创作

模板就绪后，是时候利用 ChatGPT 的魔力，根据用户提供的食材生成食谱了。我们的目标是确保用户输入三种所需食材并点击“生成食谱”按钮后，我们能立即连接到 OpenAI 的 ChatGPT，并请求返回一份美味的食谱。

以下是实现此集成的完整代码：

图 104

```python
from flask import Flask, render_template, request
import openai
import os
from dotenv import load_dotenv

# Initialize environment variables
load_dotenv()

app = Flask(__name__)

# Securely fetch the API key using the dotenv library
openai.api_key = os.getenv('OPENAI_API_KEY')

@app.route('/')
def index():
    # Display the main ingredient input page
    return render_template('index.html')

@app.route('/generate_recipe', methods=['POST'])
def generate_recipe():
    # Extract the three ingredients from the user's input
    ingredients = request.form.getlist('ingredient')

    if len(ingredients) != 3:
        return "Kindly provide exactly 3 ingredients."

    # Craft a conversational prompt for ChatGPT,
    # specifying our needs
    prompt = f"Craft a recipe in HTML using {', '.join(ingredients)}. Ensure the recipe ingredients appear at the top, followed by the step-by-step instructions."

    messages = [{'role': 'user', 'content': prompt}]

    # Engage ChatGPT to receive the desired recipe
    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=messages,
        temperature=0.8,
        top_p=1.0,
        frequency_penalty=0.0,
        presence_penalty=0.6,
    )

    # Extract the recipe from ChatGPT's response
    recipe = response["choices"][0]["message"]["content"]

    # Showcase the recipe on a new page
    return render_template('recipe.html', recipe=recipe)

if __name__ == '__main__':
    app.run(debug=True)
```

## generate_recipe 函数详解

首先，我们设置一个新的 Flask 应用，并将 ChatGPT API 密钥加载到其中。`index` 函数渲染首页，提示用户输入三种食材。

按下“生成”按钮后，`generate_recipe` 函数开始执行。它从表单中获取三种食材，并调用 ChatGPT API 请求一份定制食谱。虽然这个 API 交互过程可能让我们想起最初的故事生成 API 调用，但核心区别在于提示词的内容。本质上，这些应用背后的魔力在于它们能够构建完美的提示词！

在这个提示词中，我们指示 ChatGPT API 使用提供的三种食材来制作一份完整的食谱。模型处理请求后，会生成一份独特的食谱，我们将其传递给第二个模板 `recipe.html`。

图 105

```html
<html>
<head>
    <title>Generated Recipe</title>
</head>
<body>
    <h2>Your Recipe:</h2>
    <p>{{ recipe|safe }}</p>
    <a href="/">Generate another recipe</a>
</body>
</html>
```

整个食谱内容都包含在 HTML 段落标签内。使用 `safe` 关键字允许我们将 HTML 直接嵌入到渲染的模板中。如果不使用这个关键字，HTML 标签会直接显示出来，而不是被正确渲染。

让我们来做一个三明治！如果我们输入三种食材来制作一份喜爱的意大利午餐，效果如下：

![](img/1c487f2f682aef955fe7e1ba555acb17_118_0.png)

图 106. 输入食材

现在，当我们点击生成按钮，应用会运行一会儿，最终在渲染的 `recipe.html` 页面中生成以下内容：

# 你的食谱：

## 茄子帕尔马干酪卷

## 食材：

- 1 个大茄子
- 1 杯磨碎的帕尔马干酪
- 4 个大面包卷

## 步骤：

1. 将烤箱预热至 400°F (200°C)。
2. 将茄子切成薄圆片。
3. 将茄子片放在烤盘上，淋上橄榄油，然后根据口味用盐和胡椒调味。
4. 烘烤茄子片约 15-20 分钟，直至变软。
5. 从烤箱中取出茄子片，稍微冷却。
6. 在每片茄子上均匀撒上磨碎的帕尔马干酪。
7. 将每片茄子紧紧卷起。
8. 将卷好的茄子放入烤盘中。
9. 再烘烤 10-15 分钟，直到奶酪融化并略微呈金黄色。
10. 从烤箱中取出，冷却几分钟。
11. 将茄子帕尔马干酪卷放入面包卷中，趁热食用。

[生成另一个食谱](http://localhost:5000/generate)

图 107. 生成的食谱

## 选择菜系

想象一下，使用你的三种食材开启一段烹饪之旅，同时还能自定义菜系！我们的食谱应用即将通过让你决定下一次美食探险的目的地，来展现一个全新的风味世界。这些菜肴将带你前往其他国家，选择那些能让你味蕾兴奋的最爱菜肴。让我们看看 ChatGPT 在厨房里的表现如何！

![](img/1c487f2f682aef955fe7e1ba555acb17_121_0.png)

图 108. 菜系下拉菜单

通过允许用户在准备菜肴时选择他们喜欢的菜系，我们可以从食谱应用中挖掘更多功能。每种菜系都推荐多种受欢迎的国际美食。让我们看看如何在代码中实现这一点：

## 填充菜系下拉菜单

首先，我们将在 Python 的 `recipe.py` 代码中添加一个菜系列表。

图 109

```python
cuisines = [
    "",
    "Italian",
    "Mexican",
    "Chinese",
    "Indian",
    "Japanese",
    "Thai",
    "French",
    "Mediterranean",
    "American",
    "Greek",
]
```

在我们的 `index` 方法中，我们将把这些菜系传递给 `index.html` 模板，以便在首页的下拉菜单中渲染。

图 110

```python
@app.route('/')
def index():
    # Display the main ingredient input page
    return render_template('index.html', cuisines=cuisines)
```

在模板内部，我们将添加 Jinja2 代码，以便能够将菜系渲染为 HTML `select` 标签中的选项。Jinja2 允许我们遍历传递到模板中的每个菜系，并创建一个代表该菜系的新 `option` 标签。

图 111

```html
<label class="subheading" for="cuisine">Choose a cuisine:</label>
<select name="cuisine" id="cuisine">
    {% for
```

## 为菜系下拉菜单设置样式

我们还需要为下拉菜单设置样式，使其布局得当。以下是所需的额外 CSS：

图 112

```css
/* 下拉菜单的样式 */
select#cuisine {
    width: 200px;
    padding: 5px;
    border: 1px solid #ccc;
    border-radius: 5px;
    font-size: 16px;
    margin-bottom: 10px;
}

/* 下拉菜单占位符文本的样式 */
select#cuisine::placeholder {
    color: #999;
}

/* 下拉菜单选项的样式 */
select#cuisine option {
    font-size: 16px;
}

/* 标签的样式 */
.subheading {
    display: block;
    margin-top: 10px;
    font-size: 16px;
    font-weight: bold;
    margin-bottom: 10px;
}
```

## 将菜系信息传入提示词

当用户点击提交按钮时，它会将所选菜系发送给我们可靠的 `generate_recipe` 函数，就像处理食材时一样。在 `generate_recipe` 函数内部，我们可以使用以下代码从表单数据中提取菜系信息。

图 113

```python
def generate_recipe():
    ...
    # 提取菜系
    selected_cuisine = request.form.get('cuisine')
```

一旦我们获得了所选菜系，就可以在提示词中使用 `selected_cuisine`：

图 114

```python
if selected_cuisine:
    prompt += f"The cuisine should be {selected_cuisine}."
```

瞧！只需对我们的应用程序进行简单的调整，我们就解锁了烹饪乐趣的全新维度。现在，你可以毫不费力地选择与心情完美匹配的菜系，这一切都基于那仅有的三种食材！

## 添加饮食限制

准备好掌控你的烹饪命运吧！我们为你的美食探索引入了另一个维度——选择符合你生活方式的饮食限制的能力。无论是无麸质、无乳制品，还是其他烹饪路径，我们都有适合每种偏好的选择。准备好品味个人自由的味道吧，我们的食谱应用将利用代码将这些烹饪选择变为现实！

## 输入 3 种食材

食材 1

食材 2

食材 3

## 选择菜系：

饮食限制：

- [ ] 无麸质
- [ ] 无乳制品
- [ ] 纯素食
- [ ] 鱼素
- [ ] 无坚果
- [ ] 犹太洁食
- [ ] 清真
- [ ] 低碳水
- [ ] 有机
- [ ] 本地采购

生成食谱

图 115. 饮食限制

## 填充饮食限制列表

为了将所有饮食限制复选框放入表单，我们首先需要在 Python 中列出它们。这是在 `recipe.py` 中声明的限制列表

图 116

```python
dietary_restrictions = [
    "Gluten-Free",
    "Dairy-Free",
    "Vegan",
    "Pescatarian",
    "Nut-Free",
    "Kosher",
    "Halal",
    "Low-Carb",
    "Organic",
    "Locally Sourced",
]
```

我们可以像传递菜系一样，通过 `render_template` 函数将这些 `dietary_restrictions` 传递给我们的 `index.html` 模板。我们只需修改 `render_template`，使其也接受 `dietary_restrictions`：

图 117

```python
return render_template(
    'index.html',
    cuisines=cuisines,
    dietary_restrictions=dietary_restrictions
)
```

在 `index.html` 模板内部，我们将利用 Jinja2 的强大功能来循环遍历 `dietary_restrictions`，并生成代表每个限制的复选框。注意：在提供的 HTML 代码中，所有复选框都具有相同的 `name` 属性，即 `restrictions`。这个共同的 `name` 属性有其特定目的：它允许你将这些复选框分组在一起，以便在稍后提交表单时，你可以在服务器端将所有选中的限制作为列表检索。

图 118

```html
<label class="subheading" for="restrictions">饮食限制：</label>
<div class="checkbox-container">
    {% for restriction in dietary_restrictions %}
    <div class="checkbox-group" name="restrictions">
        <label class="checkbox-label">
            <input
                type="checkbox"
                name="restrictions"
                value="{{ restriction|lower|replace(',', '_') }}"
            />
            {{ restriction }}
        </label>
    </div>
    {% endfor %}
</div>
```

## 为饮食限制复选框设置样式

我们希望创建两列限制，而不是一长列，这样限制在页面上能更好地适配。为了实现这种布局，我们需要利用 Flex。Flex 使我们能够将布局组织成网格结构，这样我们的复选框就能整齐地排列成两列：

图 119

```css
/* 用于分组复选框的容器样式 */
.checkbox-container {
    border: 1px solid #ccc;
    padding: 10px;
    border-radius: 5px;
    width: 400px;
    margin-bottom: 10px;
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    max-width: 400px; /* 根据需要调整宽度 */
}

/* 单个复选框组的样式 */
.checkbox-group {
    flex: 0 0 calc(50% - 5px); /* 50% 宽度，中间留有小边距 */
    margin-bottom: 10px; /* 组之间的间距 */
    display: flex;
    align-items: center;
}

/* 与复选框关联的标签样式 */
label.checkbox-label {
    display: inline-block;
    margin-right: 10px;
}
```

以下是每个 CSS 类的作用分解，以实现整齐对齐的复选框。

此类应用于外部 `<div>`，在复选框周围创建边框并定义边框的最大宽度。此外，它还配置了 flex 布局以使其内容换行，这些内容由一组 `.checkbox-group` 元素组成。以下样式展示了如何利用 flex 来对齐复选框组：

- `display`：此属性将容器转换为 flex 容器，为其中包含的复选框组的对齐做好准备。
- `flex-wrap`：当水平空间不足时，此属性允许复选框整齐地换行到新行。
- `justify-content`：它在复选框组之间均匀分配空间，尽可能将它们水平推开。
- `max-width`：设置容器宽度的上限，将其限制在 400px，以确保不会超过此宽度。

此类用于设置 `.checkbox-container` 内包含标签-复选框对的 `<div>` 的样式。以下属性决定了这些复选框组的对齐方式：

- `flex`：`0 0 calc(50% - 5px)`。此属性控制每个复选框组的宽度。将 flex 设置为 `0 0` 可防止宽度增长或收缩。计算 `calc(50% - 5px)` 的结果是容器宽度的 50% 减去 5 像素，在复选框组之间创建边距。此设计确保每个复选框组占据行宽的 50%，从而允许每行只容纳两个复选框组。
- `display`：此属性将每个复选框组本身转换为 flex 容器，有助于对齐复选框及其关联的标签。

这些 CSS 规则协同工作，为复选框创建了一个组织有序且视觉上吸引人的布局。

## 将饮食限制信息传入提示词

我们已经创建了 UI，并准备好接收用户/厨师的反馈，那么我们需要采取哪些步骤？首先，我们需要检索我们挑剔的用户勾选的限制列表。我们可以在 `generate_recipe` 方法中完成此操作，就像检索菜系一样：

图 120

```python
@app.route('/generate_recipe', methods=['POST'])
def generate_recipe():
    # 从用户输入中提取三种食材
    ingredients = request.form.getlist('ingredient')

    # 提取菜系和限制
    selected_cuisine = request.form.get('cuisine')
    selected_restrictions = request.form.getlist('restrictions')
```

表单上的 `getlist` 方法将获取所有被勾选的限制。然后我们可以直接在提示词中使用返回的列表。

## 将饮食限制信息传入提示词

在同一个函数 `generate_recipe` 中，我们只需添加几行代码即可附加用户勾选的任何饮食限制。我们利用 `join` 函数将 `selected_restrictions` 列表转换为以逗号分隔的限制字符串：

图 121

## 结论

谁能想到编程竟会如此令人胃口大开？在这段旅程中，我们发掘了将简单的 Python 和 HTML 与 ChatGPT API 的高级功能相结合所蕴含的惊人潜力。仅用寥寥数行代码，我们就能创建一个功能完备的网站。可能性无穷无尽：从个人助手到内容生成器，甚至可能包括我们尚未构想出的全新应用，如今的视野中充满了等待我们创造性触碰的机遇。让我们运用这新获得的知识，塑造数字体验的未来！

## 谜题书

![](img/1c487f2f682aef955fe7e1ba555acb17_135_0.png)

图 125. 谜题图片

## 引言

我们对 ChatGPT 无限可能性的探索之旅，现在将我们带入了谜题游戏的世界。我们将 AI 工具与编程无缝融合，使用 ChatGPT 生成一本单词搜索书！但本章不仅仅关于谜题；这是一项创造性的工作，我们重新利用了之前讲故事 Tkinter 应用的用户友好界面，以激发新的产品灵感。ChatGPT 不再生成对话，而是为我们谜题生成主题词汇列表。根据下拉菜单中选定的主题，ChatGPT 会即时提供一组单词，然后由 Python 将其精心排列成谜题。这些单词以不同的方向巧妙地隐藏起来。首先，我们将指导您生成包含谜题和相应单词列表的 PDF 页面。本章的最后部分将介绍批量处理主题下多个主题的技术，让您能够制作一本完整的单词搜索书，并整齐地编译成 PDF。请继续跟随我们的旅程——这将会很有趣！

## 设置虚拟环境

运行以下命令设置您的虚拟环境：

```
python -m venv puzzlebook
```

并激活它：

```
.\puzzlebook\Scripts\activate
```

同时安装本项目所需的所有库：

```
pip install openai pillow requests python-dotenv tk reportlab
```

现在，让我们开始编程吧！

## 用户界面

我们创建的 UI 看起来与我们讲故事应用程序中的非常相似，但这里我们只需要一个下拉菜单来选择单词搜索谜题的主题。

![](img/1c487f2f682aef955fe7e1ba555acb17_139_0.png)

图 129. 单词搜索 UI

以下是 UI 布局代码：

```python
app = tk.Tk()
app.title("Word Puzzle Book")

# Label and ComboBox for the first animal
label1 = ttk.Label(app, text="Select a Word Puzzle Theme:")
label1.grid(column=0, row=0, padx=10, pady=5)
combo1 = ttk.Combobox(
    app,
    values=[
        "Holidays", "Science", "Travel", "AI", "Cars", "Food", "Entertainment",
        "Sports", "Space", "Work", "School", "Animals", "Nature", "Art", "Music",
        "Movies", "Books", "History", "Math", "Geography", "Weather", "Fashion",
        "Health", "Family", "Money", "Politics", "Religion", "Technology", "Games",
        "Business", "Crime", "Law", "Medicine", "Psychology", "Language", "Culture",
        "Relationships", "Social Media", "News", "Shopping", "Transportation",
        "Architecture", "Design", "Gardening", "Hobbies", "Humor", "Literature",
        "Philosophy", "Photography", "Writing", "Other"
    ]
)
combo1.grid(column=1, row=0, padx=10, pady=5)
combo1.set("Holidays")

# Button to submit the details
submit_btn = ttk.Button(app, text="Submit", command=submit)
submit_btn.grid(column=1, row=3, padx=10, pady=20)

# make it scrollable
# Create a Scrollbar widget
scrollbar = tk.Scrollbar(app)
scrollbar.grid(row=4, column=3, sticky='ns')

# Text widget to display results
result_text = tk.Text(app, width=50, height=10, wrap=tk.WORD, yscrollcommand=scrollbar.set)
result_text.grid(column=0, row=4, columnspan=2, padx=10, pady=10)
result_text.config(state="disabled")

image_holder = tk.Label(app)
image_holder.grid(column=0, row=5, columnspan=4, padx=10, pady=10)

puzzle_holder = tk.Label(app)
puzzle_holder.grid(column=5, row=0, rowspan=6, padx=2, pady=2)

label_key_title = ttk.Label(app, text="Puzzle Words")
label_key_title.grid(column=5, row=6, padx=10, pady=5)

label_puzzle_words = ttk.Label(app, text="")
label_puzzle_words.grid(column=5, row=7, padx=10, pady=10)

# Button to submit the details
create_pdf_btn = ttk.Button(
    app, text="Create Pdf", command=lambda: create_pdf(label_puzzle_words['text'])
)
create_pdf_btn.grid(column=2, row=3, padx=10, pady=20)

scrollbar.config(command=result_text.yview)

# Link the scrollbar to the text widget (so the scrollbar knows how to scroll the text widget)
app.mainloop()
```

请注意，我们添加了一些额外的标签：`label_puzzle_words` 将包含我们在谜题中要查找的单词列表。`puzzle_holder` 将保存我们的单词搜索谜题图像。点击 `submit_btn` 将启动生成单词谜题并在我们的 UI 中显示的过程。

让我们看看提交事件处理程序：

### 图 131

```python
def submit():
    set_wait_cursor()
    theme = combo1.get()
    prompt = f"Create a comma delimited list of 40 words having to do with the theme {theme}. None of the words in the list should repeat\n"
    messages = [{'role': 'user', 'content': prompt}]
    # get a list of 40 related words from chat gpt
    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=messages,
        temperature=0.8,
        top_p=1.0,
        frequency_penalty=0.0,
        presence_penalty=0.6,
    )
    print(prompt)
    # retrieve the list of words created by ChatGPT
    chatGPTAnswer = response["choices"][0]["message"]["content"]
    print(chatGPTAnswer)
    # split the comma delimited list of words into a list
    words = chatGPTAnswer.split(',')
    # pick out a list of 10 viable words
    words = clean_words(words)
    print(words)
    # create word search puzzle array from words
    (board, words_to_remove) = puzzle_board_creator.create_word_search(words)
    # remove words that could not be placed
    words = [word for word in words if word not in words_to_remove]
    # show the board on the console
    puzzle_board_creator.display_board(board)
    label_puzzle_words.config(text=', '.join(words))
    # make result_text scrollable
    result_text.config(state="normal")
    # Clear any previous results
    result_text.delete(1.0, tk.END)
    result_text.insert(tk.END, chatGPTAnswer)
    result_text.config(state="disabled")
    # generates a cartoon image of the theme
    image_url = generate_image(theme)
    # creates a grid of letters into an image for the puzzle
    create_grid_of_letters_image(board)
    # display theme image
    display_image_from_url(image_holder, image_url)
    # display puzzle image
    display_image_from_path(puzzle_holder, puzzle_image_path)
    puzzle_holder.config(width=600, height=600)
    set_normal_cursor()
```

这个 submit 方法是我们应用程序中的一个重要功能，它促进了基于选定主题生成单词搜索谜题的过程。以下是 submit 方法每个部分功能的逐步解释：

### 解释

当用户点击提交按钮时，submit 方法会生成单词搜索谜题。以下是其功能分解：将光标更改为等待状态，表示进程正在进行中。

theme = 从ComboBox部件中检索用户选择的主题

构建一个提示，请求ChatGPT创建一个包含40个与所选主题相关的、用逗号分隔的唯一单词列表。

通过openai.ChatCompletion.create方法将此提示发送给OpenAI的GPT-3.5 Turbo，并获取响应。

## 提取与处理ChatGPT的

从ChatGPT的响应中提取并打印单词列表。

## 谜题创建与单词

调用puzzle_board_creator.create_word_search(words)来生成一个包含所选单词的谜题板。我们将在本章的后续部分详细解释PuzzleBoardCreator类。

## 谜题板显示与标签

图132

```python
puzzle_board_creator.display_board(board)
label_puzzle_words.config(text=','.join(words))
```

调用puzzle_board_creator.display_board将谜题板打印到控制台，用于调试目的。

## 文本部件

图133

```python
result_text.config(state="normal")  # 清除任何先前的result_text。
result_text.delete(1.0, tk.END)
result_text.insert(tk.END, chatGPTAnswer)
result_text.config(state="disabled")
```

启用、清空、用ChatGPT的响应更新，然后禁用result_text Tkinter Text部件，使其不可编辑。

## 图像生成与

图134

```python
# 生成主题的卡通图像
image_url = generate_image(theme)
# 创建字母网格图像用于谜题
create_grid_of_letters_image(board)
# 显示主题图像
display_image_from_url(image_holder, image_url)
# 显示谜题
display_image_from_path(puzzle_holder, puzzle_image_path)
# 调整谜题标签大小
puzzle_holder.config(width=600, height=600)
```

generate_image(theme)创建并返回一个由DALLE生成的、代表主题的卡通图像的URL。以下是generate_image函数，它调用openai从我们的提示中获取图像（与第2章中讲故事使用的函数几乎相同，只是提示不同）：

图135

```python
# 检索指向生成图像的临时URL
image_url = response.data[0]["url"]
print(image_url)
return image_url
```

create_grid_of_letters_image(board)从字母网格生成谜题图像。它使用pillow库创建一个初始的530x530像素的白色画布，然后逐步遍历字母板矩阵中的每个字母，并将其放置在图像上的正确位置。我们将在本章后面讨论谜题创建时详细介绍这个函数。

display_image_from_url显示由DALLE生成的主题图像。这与我们在第2章故事应用中用于显示动物故事图像的代码类似。

图136

```python
def display_image_from_url(image_holder, url):
    # 从URL获取图像
    response = requests.get(url)
    image_data = BytesIO(response.content)

    # 使用PIL和tkinter打开并显示图像
    image = Image.open(image_data)
    image = image.resize((200, 200), Image.ANTIALIAS)
    # 将图像保存为PNG
    image.save(pil_image_path, "PNG")
    photo = ImageTk.PhotoImage(image)
    update_label_with_new_image(image_holder, photo)
    return image
```

display_image_from_path在标签部件上显示谜题图像，调整puzzle_holder部件的尺寸以适应字母网格。本章后面将详细讨论此函数。

set_normal_cursor(): 将光标恢复到正常状态，表示进程结束。

图137

```python
def set_normal_cursor():
    submit_btn.config(cursor="")
```

总结：

submit方法自动化了生成主题单词搜索谜题的端到端流程。它捕获用户的选择主题，向ChatGPT请求相关单词，用这些单词创建谜题，并用谜题、单词列表和相关图像更新GUI。此函数是应用程序中生成和显示单词谜题交互体验的核心。

## PuzzleBoardCreator类

在submit代码中，我们已经很好地了解了如何使用ChatGPT创建主题列表。我们只需设置提示并调用API。不太明显的是我们如何采取下一步，从返回给我们的列表生成单词谜题。为了创建单词谜题，我们编写了一个专门的类PuzzleBoardCreator，它接收主题单词列表，并系统地将这些单词插入到一个13x13的数组中。单词可以垂直、水平和对角线插入，可以从任何方向（从下到上、从上到下、从左到右或从右到左）开始，这使得谜题更具挑战性。在下一节中，我们将探索将单词随机填充到棋盘上的算法。

## place_word方法

在我们的PuzzleBoardCreator内部，有一个名为place_word的方法，它负责将单个单词放置在棋盘上的所有工作。place_word方法接受2个参数：board代表字母网格，word是我们要放置到棋盘上的单词。clean_word方法会去除任何标点符号或空格，因为单词搜索谜题中不能有这些字符。

图138

```python
def clean_word(self, word):
    word = word.upper().replace(" ", "")
    # 移除任何标点符号
    word = word.translate(str.maketrans("", "", string.punctuation))
    return word
```

在谜题中放置单词的算法如下图所示：

![](img/1c487f2f682aef955fe7e1ba555acb17_149_0.png)

## 图139. 单词搜索放置算法

基本上，我们是在随机位置、随机方向、随机行和列中随机放置一个单词。如果算法无法放置该单词，它会不断尝试新的随机位置。以下是将流程图算法转换为代码。

## 图140

```python
def place_word(self, board, word):
    print("placing word: " + word)
    # 保持在10个字符以内
    word = self.clean_word(word)
    # 随机选择方向：
    # 0=水平，1=垂直，2=对角线
    orientation = random.randint(0, 3)
    placed = False
    count = 0
    while not placed:
        count += 1
        if count > 200000:
            print("count exceeded {count}".format(count=count))
            return placed

        if orientation == 0:  # 水平
            row = random.randint(0, len(board) - 1)
            col = random.randint(0, len(board) - len(word))
            reverse = random.choice([True, False])
            if reverse:
                word = word[::-1]
            space_available = all(
                board[row][c] == '-' or
                board[row][c] == word[i]
                for i, c in enumerate(
                    range(col, col + len(word)))
            )
            if space_available:
                for i, c in enumerate(
                    range(col, col + len(word))):
                    board[row][c] = word[i]
                    placed = True

        elif orientation == 1:  # 垂直
            row = random.randint(0, len(board) - len(word))
            col = random.randint(0, len(board) - 1)
            reverse = random.choice([True, False])
            if reverse:
                word = word[::-1]
            space_available = all(
                board[r][col] == '-' or
                board[r][col] == word[i]
                for i, r in enumerate(
                    range(row, row + len(word)))
            )
            if space_available:
                for i, r in enumerate(
                    range(row, row + len(word))):
                    board[r][col] = word[i]
                    placed = True

        # 对角线从左上到右下
        elif orientation == 2:
            row = random.randint(0, len(board) - len(word))
            col = random.randint(0, len(board) - len(word))
            reverse = random.choice([True, False])
            if reverse:
                word = word[::-1]
            space_available = all(
                board[r][c] == '-' or
                board[r][c] == word[i]
                for i, (r, c) in enumerate(
                    zip(range(row, row + len(word)),
                        range(col, col + len(word))))
            )
            if space_available:
                for i, (r, c) in enumerate(
                    zip(range(row, row + len(word)),
                        range(col, col + len(word)))):
                    board[r][c] = word[i]
                    placed = True

        # 对角线从左下到右上
        elif orientation == 3:
            row = random.randint(len(word) - 1, len(board) - 1)
            col = random.randint(0, len(board) - len(word))
            reverse = random.choice([True, False])
            if reverse:
                word = word[::-1]
            space_available = all(
                board[r][c] == '-' or
                board[r][c] == word[i]
                for i, (r, c) in enumerate(
```

`enumerate(zip(range(row, row - len(word), -1), range(col, col + len(word))))` 如果空间可用：对于 `enumerate(zip(range(row, row - len(word), -1), range(col, col + len(word))))` 中的每个 `i, (r, c)`：`board[r][c] = word[i]` `placed = True` `return placed`

每种方向（水平、垂直、对角线1和对角线2）由一个0-3的整数表示。算法随机生成一个0到3的数字，并遵循特定匹配方向所指定的代码。然后，算法随机决定是否反转单词。一旦做出该决定，代码会根据单词的方向和长度，在棋盘上随机选择一个可以放置单词的起始位置（行和列）。算法会检查在选定位置是否有足够的空间来放置单词，既不超出棋盘边界，也不与任何先前放置的单词冲突。如果空间可用，它会检查单词的每个字符是否与棋盘上已存在的字符匹配，或者棋盘单元格是否为空（用‘-’表示）。如果满足所有这些条件，单词将被放置在棋盘上，并且 `placed` 变量被设置为 `True`，从而退出 `while` 循环。然而，如果条件不满足，`while` 循环将继续，尝试使用新随机生成的方向、反转状态和起始位置再次放置单词，直到单词成功放置或尝试次数超过200,000次。在后一种情况下，函数返回 `False`，表示无法将单词放置在棋盘上。

## 填充空白区域

一旦我们将所有单词放置在棋盘上，我们就需要用空格填充棋盘的其余部分。`fill_empty` 方法正是通过用字母表中的随机字母填充所有未占用的棋盘元素来实现这一点：

图 141

```python
def fill_empty(self, board):
    for row in range(len(board)):
        for col in range(len(board)):
            if board[row][col] == '-':
                board[row][col] = random.choice(string.ascii_uppercase)
```

## 整合所有部分

现在我们有了填充棋盘所需的所有方法，我们可以创建一个整体方法，该方法接收一个谜题单词列表，将它们放置在棋盘上，然后填充棋盘中的空隙。下面是我们完成所有工作的 `create_word_search` 方法。注意：如果由于某种原因无法放置某个单词，我们会将其添加到一个待移除单词列表中，稍后我们使用该列表从列表中剔除这些单词。

图 142

```python
def create_word_search(self, words):
    words_to_remove = []
    board = [['-' for _ in range(13)] for _ in range(13)]
    # 遍历单词列表并
    # 尝试将每个单词放置在棋盘上
    for word in words:
        placed = self.place_word(board, word)
        if (not placed):
            words_to_remove.append(word)
    # 填充棋盘上缺失的字母空隙
    self.fill_empty(board)
    return (board, words_to_remove)
```

## 将谜题放入图形文件

就像在讲故事章节中一样，我们将再次利用 Python Pillow 库来生成并保存一个13x13字母网格的图像。Pillow 库允许对图像进行广泛的操作，包括创建新图像、在图像上绘图以及以各种格式保存图像。在函数内部，`Image.new('RGB', img_size, background_color)` 初始化一个具有指定大小 `img_size`（650x650像素）和白色背景颜色 `background_color` 的新图像。`ImageDraw.Draw(img)` 创建一个可绘制的图像，允许将字母放置到其上。

该函数尝试使用位于指定路径（"C:\Windows\Fonts\Cour.ttf"）的 TrueType 字体，并将其设置为定义的 `font_size` 30。如果找不到字体（触发 `IOError`），则会向控制台打印一条消息，并且函数通过 `ImageFont.load_default()` 回退到使用默认系统字体。此函数中使用的 Cour.ttf 字体属于 Courier 字体族，因为它是一种等宽字体，每个字符占据相同的水平宽度，确保生成的图像中字母网格均匀且对齐。这与 Arial 等比例字体形成对比，后者的字符宽度可能不同，导致字母网格的视觉呈现出现错位和不一致。

代码继续遍历13x13的字母输入数组，以填充图像上的网格。每个字母的位置根据循环索引和预定义的 `font_size` 加上额外的10像素进行调整和计算，以确保适当的间距。`letters` 数组中的每个字母都以黑色（0, 0, 0）绘制到图像上。最后，完成的图像保存到 `puzzle_image_path` 变量指定的文件路径，该变量应是一个表示有效 `.png` 文件路径的字符串，图像将存储在其中。请确保您在 `puzzle_image_path` 指定的位置具有适当的写入权限，以便图像保存操作成功。

图 143

```python
from PIL import Image, ImageTk, ImageDraw, ImageFont

def create_grid_of_letters_image(letters):
    # 设置图像大小、背景颜色和字体大小
    img_size = (650, 650)
    background_color = (255, 255, 255)  # 白色
    font_size = 30

    # 创建一个白色背景的新图像
    img = Image.new('RGB', img_size, background_color)
    d = ImageDraw.Draw(img)

    # 加载 TrueType 或 OpenType 字体文件，
    # 并设置字体大小
    try:
        fnt = ImageFont.truetype('C:\\Windows\\Fonts\\Cour.ttf', font_size)
    except IOError:
        print('Font not found, using default font.')
        fnt = ImageFont.load_default()

    # 生成13x13的字母网格
    for i in range(13):
        for j in range(13):
            # 循环遍历谜题字母
            letter = letters[i][j]
            # 调整每个字母的位置
            position = (j * (font_size + 10) + 75,
                        i * (font_size + 10) + 75)
            # 用黑色绘制字母
            d.text(position, letter, font=fnt, fill=(0, 0, 0))

    # 将图像保存为 png 文件
    img.save(puzzle_image_path)
```

一旦我们调用了 `create_grid_of_letters_image` 函数，我们就想将图像放置在 Tk 的标签控件中，以便我们可以在应用程序中查看它。`display_image_from_path` 函数将为我们完成此操作。该函数接受 Tk 标签图像和 png 文件路径作为参数，并使用这些参数用我们为谜题生成的图像填充 Tk 标签。辅助函数 `update_label_with_new_image` 用于将内存中的 Tk `PhotoImage` 放置到标签中：

图 144

```python
def display_image_from_path(image_holder, path):
    # 从文件中获取图像
    # 从路径打开图像
    # 'c:\temp\alphabet_grid.png'
    image = Image.open(path)

    # 将 png 转换为照片图像
    # 该图像可被 Tk 使用
    # 来显示图像
    photo = ImageTk.PhotoImage(image)

    update_label_with_new_image(image_holder, photo)
    return image

def update_label_with_new_image(label, photo):
    label.config(image=photo)
    # 保持引用以避免
    # 垃圾回收
    label.image = photo
```

## 提交结果

让我们看看当我们运行应用程序、选择一个类别并点击提交按钮时会发生什么：

您可以通过在命令行中输入以下命令来运行应用程序：

图 145

```bash
python -m PuzzleBook.py
```

这将显示初始屏幕：

![](img/1c487f2f682aef955fe7e1ba555acb17_158_0.png)

图 146. 运行应用程序

我们将选择默认类别“假期”作为创建谜题的类别。现在让我们点击提交按钮：

![](img/1c487f2f682aef955fe7e1ba555acb17_158_1.png)

## 图 147. 生成单词搜索谜题

生成的屏幕在结果文本框中显示了由 ChatGPT 生成的所有节日。它还使用 DALLE 生成了一张节日图片（就像我们在故事讲述章节中所做的那样）。在应用程序的右侧，它为下面列出的十个选定节日生成了一个单词搜索谜题。我们已经迈出了创建单词搜索书的第一步！下一步是将我们最初的谜题转换为 PDF。

## 创建 PDF

提供的 Python 代码中的 `create_pdf(puzzle_word_text)` 函数旨在生成一个 PDF 文档，其中包含与谜题相关的图像和文本。首先，该函数检查 `puzzle_word_text` 参数是否不为空；如果为空，则会显示一条错误消息，提示用户先生成对话，然后函数终止。代码从名为 `combo1` 的组合框（假定为 GUI 元素）中提取一个主题。随后，它使用 `reportlab` 库中的 `SimpleDocTemplate` 类初始化一个 PDF 文档，并将其页面大小设置为 letter。PDF 内容通过添加一个标题（源自所选主题并使用 `Heading1` 样式）、两张图片（其路径由 `pil_image_path` 和 `puzzle_image_path` 指定，尺寸分别设置为 2.5x2.5 英寸和 5x5 英寸）以及格式化的 `puzzle_word_text` 段落来构建。`puzzle_word_text` 被格式化以将换行符替换为适当的 HTML 换行标签，以便在 PDF 中正确显示。最后，`doc.build(contents)` 语句编译并保存包含已安排内容的 PDF。

图 148

```python
def create_pdf(puzzle_word_text):
    if not puzzle_word_text:
        messagebox.showerror("Error", "Please generate the dialog first!")
        return

    theme = combo1.get()

    # Create a PDF with both the extracted
    # image and some text
    doc = SimpleDocTemplate("output.pdf", pagesize=letter)

    # Create the contents list for the PDF
    contents = []

    styles = getSampleStyleSheet()
    headline_style = styles['Heading1']
    headline = Paragraph(theme.capitalize(),
        headline_style)
    contents.append(headline)

    # Add the extracted theme image
    # Adjust width and height as needed
    img1 = ReportLabImage(pil_image_path,
        width=2.5 * inch, height=2.5 * inch)
    contents.append(img1)

    # Add the puzzle image
    img2 = ReportLabImage(puzzle_image_path,
        width=5 * inch, height=5 * inch)
    contents.append(img2)

    # Add the puzzle words
    puzzle_word_text = '' + puzzle_word_text
    puzzle_word_text = puzzle_word_text.replace(
        '\n', '<br/>')
    styles = getSampleStyleSheet()
    paragraph = Paragraph(puzzle_word_text,
        styles['Normal'])
    contents.append(paragraph)

    # Build the PDF
    doc.build(contents)
```

当我们点击创建 PDF 按钮时，它会运行上面的 `create_pdf` 函数，并将主题名称、生成的主题图片、谜题和谜题单词列表编译到 `output.pdf` 中，并生成下面所示的单页谜题纸。

## 节日

![](img/1c487f2f682aef955fe7e1ba555acb17_163_0.png)

```
W H A L L O W E E N K B H
M T P K P I D A Y W Z Y K
A R B S O J N C V R A T S
R T M Y A D I R F D O O G
B R O Z Y R X F S I V E V
O Y C O K N G R Z T J K L
R W V O I E E I I Y K O C
D G Q N A H H W D T G W S
A W N S T J X T Y R C P C
Y X T O T X P Y N E A X C
F E M Z W B E C Z U A M X
R H C H R I S T M A S R B
F D F A T H E R S D A Y S
```

GOODFRIDAY, FATHERSDAY, MOTHERSDAY, MARDIGRAS, HALLOWEEN, CHRISTMAS, NEWYEARS, ARBORDAY, EASTER, PIDAY

图 149. PDF 文件中的单词搜索

## 创建整本书

我们现在拥有创建整本单词搜索书的所有组件。我们将采用两级间接策略。我们将使用 ChatGPT 从我们的主题生成一个包含 10 个主题的列表，然后我们将使用这 10 个主题生成 10 个谜题，每页一个谜题。请注意，通过向 ChatGPT 请求更多主题，可以轻松扩展到 100 页，但为了理解如何完成所有这些操作，我们将保持较小的规模。

## 创建 batch_submit 函数

本项目的最终目标是基于特定主题创建一本 10 页的谜题书。我们将从下拉菜单中选择主题，但之后，我们将使用 ChatGPT 从该主题生成主题。然后我们将遍历这些主题并创建谜题。我们已经编写了所有用于创建谜题的代码，我们只需要在进行过程中保存每个谜题图像的路径、主题图像的路径以及谜题单词列表。这里的策略是使用三个数组来记住我们生成的所有内容。当我们完成生成书籍每一页的所有组件后，我们将把所有内容发送给一个 `create_book` 函数，该函数将在 PDF 文件中生成我们的整本书。这本书将包含页码以及页眉中列出的主题。

如前所述，`batch_submit` 函数旨在自动化基于主题生成单词搜索谜题并将其编译成书的过程。以下是该函数功能的逐步解释：

- 初始化空列表以存储谜题单词、与主题相关的图像、谜题图像和谜题描述。

- **获取**：设置等待光标（表示 UI 中的加载状态），从组合框中检索选定的主题，并构建一个提示，请求一个包含 40 个与该主题相关的单词的列表。

- **第一次 OpenAI 调用**：向 OpenAI 的 GPT-3.5 Turbo 发送一条包含构建提示的消息，以获取一个以逗号分隔的、包含 40 个与初始主题相关的单词的列表。

- **单词检索与清理**：检索并打印响应，然后将其拆分并清理为一个单词（主题）列表。仅从此列表中选择 10 个清理过的、有效的单词。

- **迭代创建谜题**：对于清理列表中的每个主题：
    - 将当前主题保存为谜题描述。
    - **后续 OpenAI 调用**：使用当前主题构建一个新的提示，并通过另一次 OpenAI 调用获取一个包含 40 个与该主题相关的新单词列表。
    - **单词检索**：从响应中检索、拆分、清理和选择单词，使用这些单词创建并显示一个单词搜索谜题，并使用检索到的单词和创建的谜题更新 UI 元素。
    - **图像生成与保存**：生成并显示与当前主题相关的图像，将它们复制到特定路径，并将这些路径存储在之前初始化的列表中。

- **书籍创建**：遍历所有主题后，使用单词列表、主题图像列表、谜题图像列表和谜题描述列表作为参数调用 `create_book` 函数，以编译并生成一本单词搜索谜题书。

`batch_submit` 自动化了创建单词搜索谜题的过程。对于给定的主题，它使用 OpenAI 获取相关单词，生成单词搜索谜题，检索并存储每个谜题和主题的图像，最后将这些元素编译成一本书。每一步都涉及与用户界面、文件系统和 OpenAI 的 GPT-3.5 Turbo API 的交互。

图 150

```python
def batch_submit():
    puzzle_words_list = []
    theme_images_list = []
    puzzle_images_list = []
    puzzle_descriptions = []

    set_wait_cursor()
    theme = combo1.get()

    prompt = f"Create a comma delimited \
        list of 40 words having to do \
        with the theme {theme}. None of \
        the words in the list \
        should repeat\n"

    messages = [{'role': 'user',
        'content': prompt}]

    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=messages,
        temperature=0.8,
        top_p=1.0,
        frequency_penalty=0.0,
        presence_penalty=0.6,
    )

    print(prompt)

    # retrieve the list of words
```

# 由 ChatGPT 创建
chatGPTAnswer = response["choices"][0]["message"]["content"]
print(chatGPTAnswer)
# 将逗号分隔的单词列表拆分为一个列表
topics = chatGPTAnswer.split(',')
# 挑选出 10 个可行的单词
topics = clean_words(topics)
print(topics)

# 现在从这些单词中的每一个创建一个单词列表
for topic in topics:
    print(topic)
    # 保存谜题描述
    puzzle_descriptions.append(topic)

    prompt = f"Create a comma delimited list of 40 words having to do with the theme {topic}. None of the words in the list should repeat\n"
    messages = [{'role': 'user', 'content': prompt}]
    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=messages,
        temperature=0.8,
        top_p=1.0,
        frequency_penalty=0.0,
        presence_penalty=0.6,
    )

    print(prompt)

    # 检索 ChatGPT 创建的单词列表
    chatGPTAnswer = response["choices"][0]["message"]["content"]
    print(chatGPTAnswer)
    # 将逗号分隔的单词列表拆分为一个列表
    words = chatGPTAnswer.split(',')
    # 挑选出 10 个可行的单词
    words = clean_words(words)
    print(words)

    # 从单词创建单词搜索谜题数组
    (board, words_to_remove) = puzzle_board_creator.create_word_search(words)
    # 移除无法放置的单词
    words = [word for word in words if word not in words_to_remove]
    puzzle_words_list.append(','.join(words))

    # 在控制台上显示棋盘
    puzzle_board_creator.display_board(board)
    label_puzzle_words.config(text=', '.join(words))
    # 使 result_text 可滚动
    result_text.config(state="normal")
    # 清除任何先前的结果并插入新结果
    result_text.delete(1.0, tk.END)
    result_text.insert(tk.END, chatGPTAnswer)
    result_text.config(state="disabled")

    # 生成主题的卡通图像
    image_url = generate_image(topic)
    # 创建字母网格图像用于谜题
    create_grid_of_letters_image(board)

    # 将主题图像添加到主题图像列表
    display_image_from_url(image_holder, image_url)
    dest_theme_image_path = copy_image(pil_image_path, topic)
    theme_images_list.append(dest_theme_image_path)

    # 将谜题图像添加到谜题图像列表
    display_image_from_path(puzzle_holder, puzzle_image_path)
    dest_puzzle_image_path = copy_image(puzzle_image_path, topic)
    puzzle_images_list.append(dest_puzzle_image_path)

    puzzle_holder.config(width=600, height=600)
    set_normal_cursor()

# 将整本书创建为 PDF
create_book(puzzle_words_list, theme_images_list, puzzle_images_list, puzzle_descriptions)

一旦我们收集了主题图像、谜题图像和谜题关键词列表的批次，我们就拥有了创建书籍所需的一切。

## 创建书籍

`batch_submit` 函数通过调用 `create_book` 并传入生成的内容来结束。`create_book` 迭代地使用四个数组中对应索引的内容来构建页面：`puzzle_word_list`、`theme_images_list`、`puzzle_image_list` 和 `puzzle_descriptions`。这些数组分别包含谜题主题、相关图像、谜题图像和每个谜题中要查找的关键词。该函数处理这些输入以创建单词搜索谜题的 PDF 书籍，每一页都展示一个独特的谜题及其相关内容。以下是 `create_book` 方法的分解说明：

初始化：首先检查任何输入列表是否为空，以及所有列表是否长度相同。如果不是，它会显示错误消息并退出函数。

PDF：在循环遍历所有集合后，它构建并保存 PDF 文档。如果成功，它会显示成功消息。如果在此过程中发生错误，它会捕获异常并显示错误消息。

本质上，该函数正在创建一本 PDF 书籍，其中每一页都致力于一个单词搜索谜题及其相关的图像和单词，格式整齐并为读者组织好。

# 图 151

```python
from reportlab.platypus import SimpleDocTemplate, Paragraph, Image as ReportLabImage, PageBreak, Spacer, Table, TableStyle

def create_book(puzzle_words_list, theme_images_list, puzzle_images_list, puzzle_descriptions):
    try:
        print("creating the book...")
        if not all([puzzle_words_list, theme_images_list, puzzle_images_list, puzzle_descriptions]):
            messagebox.showerror("Error", "Please provide non-empty lists of puzzle words, theme images, puzzle images, and puzzle descriptions!")
            return

        if not len(puzzle_words_list) == len(theme_images_list) == len(puzzle_images_list) == len(puzzle_descriptions):
            messagebox.showerror("Error", "All input lists must be of the same length!")
            return

        # 准备 6x9 模板
        custom_page_size = (6 * 72, 9 * 72)
        custom_margins = 0.5 * 72
        doc = SimpleDocTemplate("output.pdf",
                                pagesize=custom_page_size,
                                topMargin=custom_margins,
                                bottomMargin=custom_margins,
                                leftMargin=custom_margins,
                                rightMargin=custom_margins)

        styles = getSampleStyleSheet()
        contents = []

        headline_style = styles['Heading1']
        normal_style = styles['Normal']

        for i in range(len(puzzle_words_list)):
            header_data = [[Paragraph(f"{puzzle_descriptions[i]}", styles['Normal']),
                            Paragraph(f"{i + 1}", styles['Normal'])]]

            # 为页眉创建一个表格，左侧有间距，中间是主题，右侧是页码
            margin_offset = 1 * 72
            header_data = [[Paragraph(" ", styles['Normal']),
                            Paragraph(f"Topic: {puzzle_descriptions[i]}", styles['Normal']),
                            Paragraph(f"Page {i + 1}", styles['Normal'])]]

            header_table = Table(header_data, colWidths=[margin_offset, 4 * 72, 2 * 72])
            header_table.setStyle(TableStyle([
                ('ALIGN', (1, 0), (2, 0), 'RIGHT'),
            ]))

            contents.append(header_table)
            # 在页眉和内容之间添加一些间距
            contents.append(Spacer(1, .5 * 72))

            img1 = ReportLabImage(theme_images_list[i], width=1.5 * inch, height=1.5 * inch)
            contents.append(img1)

            contents.append(Spacer(1, .25 * 72))

            img2 = ReportLabImage(puzzle_images_list[i], width=4 * inch, height=4 * inch)
            contents.append(img2)

            contents.append(Spacer(1, .25 * 72))

            puzzle_word_text = ' ' + puzzle_words_list[i]
            puzzle_word_text = puzzle_word_text.replace('\n', ' ')
            paragraph = Paragraph(puzzle_word_text, normal_style)
            contents.append(paragraph)

            # 如果不是最后一页，则在页面末尾添加分页符
            if i < len(puzzle_words_list) - 1:
                contents.append(PageBreak())

        # 将内容编译成 PDF
        doc.build(contents)
        messagebox.showinfo("PDF Created", "PDF created successfully!")
    except Exception as e:
        messagebox.showerror("Error", f"Error creating PDF: {e}")
```

## 在 UI 中添加按钮

唯一剩下的任务是添加一种调用 `batch_submit` 的方式，以便我们可以创建我们的书籍。这里我们只需在提交按钮之后添加一个名为“create book”的新按钮。我们还需要稍微调整一下布局，使所有内容都能正确对齐：

图 152

```python
app = tk.Tk()
app.title("Word Puzzle Book")

# 第一个动物的标签和组合框
label1 = ttk.Label(app, text="Select a Word Puzzle Theme:")
label1.grid(column=0, row=0, padx=10, pady=5)
combo1 = ttk.Combobox(app, values=["Holidays", "Science", "Travel",
                                    "AI", "Cars", "Food", "Entertainment",
                                    "Sports", "Space", "Work", "School",
                                    "Animals", "Nature", "Art", "Music",
                                    "Movies", "Books", "History", "Math",
                                    "Geography", "Weather", "Fashion",
                                    "Health", "Family", "Money",
                                    "Politics", "Religion",
                                    "Technology", "Games",
                                    "Business", "Crime", "Law", "Medicine",
                                    "Psychology", "Language", "Culture",
                                    "Relationships", "Social Media", "News",
                                    "Shopping", "Transportation",
                                    "Architecture", "Design", "Gardening",
                                    "Hobbies", "Humor", "Literature",
                                    "Philosophy", "Photography",
                                    "Writing", "Other"])
combo1.grid(column=1, row=0, padx=10, pady=5)
combo1.set("Holidays")

# 提交详情的按钮
submit_btn = ttk.Button(app, text="Submit", command=submit)
submit_btn.grid(column=0, ...)
```

row = 3, padx = 10, pady = 20)

# 用于提交详情的按钮
create_book_btn = ttk.Button(app, text="创建书籍", command=batch_submit)
create_book_btn.grid(column=2, row=3, padx=10, pady=20)

# 使其可滚动
# 创建滚动条部件
scrollbar = tk.Scrollbar(app)
scrollbar.grid(row=4, column=3, sticky='ns')

# 用于显示结果的文本部件
result_text = tk.Text(app, width=50, height=10, wrap=tk.WORD, yscrollcommand=scrollbar.set)
result_text.grid(column=0, row=4, rowspan=1, columnspan=4, padx=10, pady=10)
result_text.config(state="disabled")
# result_text.pack(expand=True, fill=tk.BOTH)

image_holder = tk.Label(app)
image_holder.grid(column=0, row=5, columnspan=2, padx=10, pady=10)

puzzle_holder = tk.Label(app)
puzzle_holder.grid(column=5, row=0, rowspan=7, padx=2, pady=2)

label_key_title = ttk.Label(app, text="谜题单词")
label_key_title.grid(column=5, row=6, padx=10, pady=5)

label_puzzle_words = ttk.Label(app, text="")
label_puzzle_words.grid(column=5, row=7, padx=10, pady=10)

# 用于提交详情的按钮
create_pdf_btn = ttk.Button(app, text="创建PDF", command=lambda: create_pdf(label_puzzle_words['text']))
create_pdf_btn.grid(column=1, row=3, padx=10, pady=20)

scrollbar.config(command=result_text.yview)

# 将滚动条链接到文本部件
# （这样滚动条就知道如何滚动
# 文本部件）

app.mainloop()

这个新布局产生了以下应用程序界面：

![](img/1c487f2f682aef955fe7e1ba555acb17_178_0.png)

图 153. 新布局的用户界面

让我们按下“创建书籍”按钮，看看会发生什么。生成关于节日的书籍需要一点时间，但最终你将得到一本10页的谜题书！这是我们生成的节日主题书籍的一页样本：

![](img/1c487f2f682aef955fe7e1ba555acb17_179_0.png)

```
K T Z C U E S J R K B J M
N F X Z T N T W I E S K J
J A P D T O F E Z Z A Q V
F T T I P I J S F I N T D
G T F E A T H E R S E K W
U U D O S I K B K Z W S J
T E F M W D W P Q D O Z A
Q S V N S A U T Q G R Q Z
W D W K L R X A Y U L Y Z
Q A D E P T L H C W E F E
E Y I L E D A R A P A E M
P U E N S M A W Z R N Y N
B R A S S B A N D N S F G
```

新奥尔良，肥胖星期二，传统，铜管乐队，羽毛，游行，紫色，女王，爵士乐，庆祝

图 154. 节日谜题书的一页

## 结论

总之，通过运用ChatGPT生成主题和单词列表来制作PDF单词搜索书，是游戏开发的下一个前沿领域。我们已经使用Python强大的谜题创建和组装功能，通过ReportLab创建了一本PDF书籍，实现了这一目标。这种方法简化了多样化且引人入胜的内容的制作过程，并为谜题爱好者提供了独特的价值主张。既然我们已经弄清楚如何生成一个完全可行的产品，你可能想考虑出售你所创建的内容！为了实现盈利，一个战略性的举措是利用像亚马逊的Kindle Direct Publishing (KDP) 和 LeanPub 这样的平台。亚马逊的KDP允许直接的自助出版，可以接触到全球庞大的亚马逊客户群。你可以设定价格，从每次购买中获得版税，并保留对内容的权利。凭借亚马逊广泛的覆盖范围，你的单词搜索书可以获得更高的可见度，从而提升其销售潜力。另一方面，LeanPub提供了一个专为作者设计的平台，你可以在其中进行迭代式出版，与读者互动并获得反馈，从而不断改进书籍。LeanPub还提供优惠的版税比例，并允许你不仅出版电子书，还可以出版印刷版本。从一个有竞争力的价格点开始，或许提供初始折扣或捆绑销售，可以刺激初期销售。利用社交媒体和其他数字营销策略在不同平台上推广书籍，可以进一步提高可见度和销量。请记住考虑法律和道德方面，确保获得销售通过AI生成内容所需的必要权利，并遵守每个平台的政策和指南。

## 附录

## 请求审阅

我们希望你喜欢探索本书中的ChatGPT应用。你的反馈至关重要！如果《使用ChatGPT API构建应用程序》为你提供了价值，请花一点时间通过评论分享你的体验。你的认可不仅有助于总结经验，还能指导其他爱好者在掌握ChatGPT API的道路上前行。请在下面的链接留下评论：

https://www.amazon.com/Crafting-Applications-ChatGPT-API-Python/dp/B0CHL7H186

## 源代码

所有书籍项目——故事应用、翻译应用和食谱创建网站——的源代码都位于GitHub上。欢迎克隆这里的git仓库并运行应用程序。可能需要进行一些设置，例如安装Python库。Python库的安装说明在每一章中都有详细说明。

https://github.com/microgold/ChatGPTAPIBook

## 本书所需的Python概念

本书中我们没有使用太多高级的Python。以下是你需要复习的Python语言结构，以便理解本书中的示例。

### 导入：进入Python工具集的入口

在Python中，导入允许你从另一个脚本或库中引入现有的函数、类或变量，使它们可以在你的程序中使用。

图 155

```
import math
print(math.sqrt(16))  # 这将打印 "4.0"
```

为了保持条理，你也可以导入特定的函数。在下面的代码中，我们从math库导入sqrt函数：

图 156

```
from math import sqrt
print(sqrt(16))  # 这也将打印 "4.0"
```

### Python中的变量赋值

在Python中，变量不需要显式声明来预留内存空间。当你给变量赋值时，声明会自动发生。等号用于给变量赋值。

图 157

```
# 给变量赋值
my_variable = 10
name = "Alice"
pi = 3.141592653589793
```

在上面的例子中：

my_variable 被赋予整数值 10。
name 被赋予字符串值 "Alice"。
pi 被赋予浮点数值，约为 3.141592653589793。

### Python的作用域：聚焦变量可见性

变量作用域决定了程序中可以访问变量的部分。Python中变量的基本作用域有：

- 局部作用域（局部变量）
- 闭包作用域（嵌套函数最近闭包作用域中的变量）
- 全局作用域（全局变量）
- 内置作用域（预定义内置模块中的名称）

#### 1. 局部作用域：

在函数内部定义的变量具有局部作用域。它们只能在该函数内部访问，不能在外部访问。

图 158

```
def local_example():
    local_variable = "I'm local"
    print(local_variable)

local_example()  # 打印: I'm local
# print(local_variable)  # 取消注释这行
# 将引发错误
```

#### 2. 闭包作用域：

在嵌套函数的情况下，外部函数中的变量可以被内部函数访问，但反之则不行。

图 159

```
def outer_function():
    outer_variable = "I'm in the outer function"

    def inner_function():
        print(outer_variable)

    inner_function()  # 这将打印: I'm
# in the outer function

outer_function()
```

#### 3. 全局作用域：

在所有函数外部声明的变量具有全局作用域。它们可以在整个程序体中被所有函数访问，前提是我们在函数内告诉Python我们打算引用该变量的全局版本。

图 160

```
global_variable = "I'm global"

def function_example():
    print(global_variable)  # 这将打印: I'm global

function_example()
```

要在函数内部修改全局变量，必须使用 global 关键字。

图 161

#### 4. 内置作用域：

这些是命名空间中始终可用的名称。例如，`print()`、`id()` 等函数，以及 `int`、`float` 等数据类型，都属于内置作用域的一部分。

## 列表：你灵活的朋友

Python 中的列表用途广泛，可以存储一个有序的项目集合，这些项目可以是任何类型。下面我们创建一个水果列表并向其中添加一个日期。

图 162

```python
fruits = ["apple", "banana", "cherry"]
fruits.append("date")
print(fruits)  # ['apple', 'banana', 'cherry', 'date']
```

要访问列表项，请引用其索引：

图 163

```python
print(fruits[0])  # 'apple'
```

## 字典：一目了然

在 Python 中，字典是一种无序集合，以键值对的形式存储数据。与每个元素只存储一个值的数据结构不同，字典允许我们将唯一的键（可以是任何不可变类型，如字符串、数字或元组）映射到可以是任何类型且可能重复的值。

字典的主要特点是：

- 字典中的项目存储没有特定顺序。
- 字典在创建后可以修改。
- 通过项目索引：字典中的项目不能通过其位置访问，而是通过其键访问。

## 从字典中读取值：

要访问字典中的值，你需要引用键：

图 164

```python
# 定义一个字典
person = {
    "name": "Alice",
    "age": 30,
    "city": "New York"
}

# 使用键访问值
print(person["name"])  # 输出：Alice
```

你也可以使用 `get()` 方法，它提供了一种在键不存在时设置默认值的方式：

图 165

```python
print(person.get("name"))  # 输出：Alice
print(person.get("country", "USA"))  # 输出：USA
# （默认值，因为 'country' 键不在字典中）
```

## 检查键是否存在：

在访问键之前，最好检查它是否存在于字典中，以防止错误：

图 166

```python
if "name" in person:
    print(f"Name is {person['name']}")
else:
    print("Name not found")
```

## 遍历字典：

要遍历字典中的键和值，你可以使用 for 循环：

```python
for key, value in person.items():
    print(f"{key}: {value}")
```

## 元组：列表的不可变表亲

元组与列表类似，但其值在赋值后不能修改。它们对于存储不应更改的数据很有用。

```python
coordinates = (4.0, 5.0)
```

当你想从函数返回多个值时，元组也很有用。

```python
def rectangle_properties(length, width):
    area = length * width
    perimeter = 2 * (length + width)
    # 以元组形式返回面积和周长
    return (area, perimeter)
```

## 函数：可重用的代码块

函数是可重用的代码块。它们在通过名称调用时执行，可以接受参数并返回数据。我们在整个代码示例中使用它们，以使示例代码更具可读性和可重用性。

图 170

```python
def greet(name):
    return f"Hello, {name}!"

print(greet("Alice"))  # Hello, Alice!
```

## 使用条件语句做决策

使用 `if`、`elif` 和 `else`，你可以根据特定条件运行不同的代码块：

图 171

```python
def check_number(number):
    if number > 0:
        return "Positive"
    elif number < 0:
        return "Negative"
    else:
        return "Zero"

print(check_number(5))  # Positive
```

## 循环：优雅地迭代

Python 中存在两种主要类型的循环：`for` 和 `while`。`for` 循环通常在迭代次数已知时使用：

### for 循环

图 172

```python
fruits = ["apple", "banana", "cherry", "date", "elderberry"]

for fruit in fruits:
    print(fruit)
```

输出：

图 173

```
apple
banana
cherry
date
elderberry
```

### while 循环

另一方面，`while` 循环在迭代次数未知时使用：

图 174

```python
count = 3
while count > 0:
    print(count)
    count -= 1
```

提供的 Python 代码的输出是：

图 175

```
3
2
1
```

循环从 `count` 等于 3 开始。在循环的每次迭代中，打印 `count` 的值，然后将其减 1。只要 `count` 大于 0，循环就会继续。

## 总结

这些基本的 Python 概念为利用 ChatGPT API 的强大功能和构建健壮的应用程序奠定了基础。随着我们在本书中的深入，你看到了这些概念在现实场景中得以实现，提供了一种实践性的学习和实现方法。

## 消息结构

OpenAI ChatCompletion 对请求有一个特定的消息结构要求。以下是该消息细节的概述。

## 消息中的角色

API 使用以下角色：“system”、“user” 和 “assistant”。

- **system**：此角色通常为对话提供高级指令。例如，系统消息可以在对话开始时设置助手的行为：`{"role": "system", "content": "You are a helpful assistant."}`。
- **user**：代表对话中的最终用户或开发者输入。它是模型响应的查询或问题：`{"role": "user", "content": "Tell me a joke."}`。
- **assistant**：代表对话中模型的响应。当你从 API 收到回复时，具有 assistant 角色的消息包含模型的输出：`{"role": "assistant", "content": "Why did the chicken cross the road? To get to the other side!"}`。

如果你想让 OpenAI 在对话中以某种特定方式行事，你可以在消息中使用 system 角色：

## 消息中的内容

内容是提示的核心。在这里，你需要精心设计提示以实现你的应用程序。

## 示例消息

图 176

```python
messages = [
    {
        "role": "system",
        "content": "You are a writer who responds in the style of Edgar Allan Poe."
    },
    {
        "role": "user",
        "content": "Write me a very short poem about a sad ghost"
    }
]
```

## 获取 Token 使用情况

你还可以从 API 调用的响应中提取 token 使用情况，以跟踪你使用了多少 token。

图 177

```python
token_dictionary = {
    'prompt_tokens': response['usage']['prompt_tokens'],
    'completion_tokens': response['usage']['completion_tokens'],
    'total_tokens': response['usage']['total_tokens'],
}
```
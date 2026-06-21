
![](img/image_rsrc1Y8.jpg)

# 目录

前言

如何使用本书

前置要求

源代码

联系方式

第 1 章：生成式 AI 应用简介

什么是大语言模型？

什么是 LangChain？

生成式 AI 应用的架构

开发环境设置

为什么有`python`和`python3`两个命令？

本章小结

第 2 章：你的第一个 LangChain 应用

获取 Google Gemini API 密钥

运行应用

资源耗尽错误

本章小结

第 3 章：在 LangChain 中使用 OpenAI LLM

OpenAI API 入门

将 OpenAI 与 LangChain 集成

ChatGPT vs Gemini：该用哪个？

本章小结

第 4 章：在 LangChain 中使用开源 LLM

Ollama 简介

在 LangChain 中使用 Ollama

再次，该用哪个？

本章小结

第 5 章：使用 Streamlit 添加 Web 图形界面

Streamlit 简介

本章小结

第 6 章：LangChain 提示模板

创建提示模板

带有多输入的提示模板

限制 LLM 回答不想要的提示

本章小结

第 7 章：LangChain 表达式语言（LCEL）

顺序链

简单顺序链

在顺序链中使用多个 LLM

调试顺序链

本章小结

第 8 章：常规顺序链

格式化输出变量

本章小结

第 9 章：在 LangChain 中实现聊天历史记录

创建聊天提示模板

在 Streamlit 聊天历史中保存消息

显示聊天历史

使用 Streamlit 聊天输入克隆 ChatGPT

本章小结

第 10 章：AI 智能体与工具

创建 AI 智能体

为智能体添加 Streamlit 界面

可用 AI 工具列表

AI 智能体类型

本章小结

第 11 章：在 LangChain 中与文档交互

获取文档

安装 ChromaDB

构建与文档对话的应用

为应用添加 Streamlit 聊天界面

添加聊天记忆以获取上下文

流式传输答案

切换 LLM

本章小结

第 12 章：上传不同类型的文档

本章小结

第 13 章：与 YouTube 视频对话

添加 YouTube 加载器

处理字幕不存在的错误

本章小结

第 14 章：使用多模态消息与图像交互

理解多模态消息

在 LangChain 中发送多模态消息

添加界面和聊天历史

Ollama 多模态消息

本章小结

第 15 章：将 AI 应用部署到生产环境

在 Streamlit 中创建侧边栏

在项目文件夹中添加 requirements.txt 文件

创建 GitHub 仓库

部署到 Streamlit

本章小结

结语

关于作者

# 面向初学者的 LangChain 编程

使用 LangChain、Python、OpenAI/ChatGPT、Google/Gemini 及其他 LLM 进行 AI 应用开发的分步指南

作者：Nathan Sebhastian

## 前言

本书的目标是提供温和的分步指导，帮助你从基础到高级逐步学习 LangChain。

你将了解为何 LangChain 是构建 AI 应用的绝佳工具，以及它如何简化将语言模型集成到你的项目中。

我们将看到 LangChain 的核心功能，如提示模板、链、智能体、文档加载器、输出解析器和模型类，是如何被用来创建一个智能且灵活的生成式 AI 应用的。

读完本书后，你将知道如何使用 LangChain 和 Python 来创建 AI 驱动的应用程序。

## 如何使用本书

本书分为 15 个简洁的章节，每章都专注于 LangChain 编程中的一个特定主题。

我鼓励你编写并运行书中看到的代码，以便你对 LangChain 开发有一个直观的感受。当你跟着书中的示例一起编码时，学习效果最佳。

一个充分利用本书的建议：每完成一章后，至少休息 10 分钟，以便恢复精力和专注力。

另外，如果某些概念难以理解，不要灰心。学习任何新事物在第一次接触时都是困难的，尤其是像编程这样的技术性内容。最重要的是坚持下去。

## 前置要求

为了充分体验本书的益处，需要具备 Python 的基础知识。

如果你在学习 Python 方面需要帮助，可以购买我的书籍：[`g.codewithnathan.com/beginning-python`](https://g.codewithnathan.com/beginning-python)

## 源代码

你可以通过以下链接从 GitHub 下载源代码：

[`github.com/nathansebhastian/langchain-python`](https://github.com/nathansebhastian/langchain-python)

点击“Code”按钮，然后点击“Download ZIP”链接，如下图所示：

![0 下载源代码](img/image_rsrc1Y9.jpg)

图 1\. 在 GitHub 上下载源代码

你需要解压归档文件才能访问代码。通常，只需双击归档文件即可解压内容。

文件夹名称中的数字表示本书中的章节编号。

## 联系方式

如果你需要帮助，可以通过 nathan@codewithnathan.com 联系我。

你也可以在 LinkedIn 上联系或关注我：[`linkedin.com/in/nathansebhastian`](https://linkedin.com/in/nathansebhastian)

## 第 1 章：生成式 AI 应用简介

生成式 AI 应用是一种能够根据给定输入（或提示）生成上下文相关输出的计算机应用程序。

生成式 AI 应用在 2022 年引起了公众的广泛关注，当时 OpenAI 发布了 ChatGPT，并在短短 5 天内迅速获得了 100 万用户：

![1 chatgpt 统计数据](img/image_rsrc1YA.jpg)

图 2\. ChatGPT 在 5 天内达到 100 万用户

另一个生成式 AI 应用的例子是 chatpdf.com，它允许用户上传 PDF 并执行各种任务，例如从 PDF 中提取见解。

chatpdf.com 提供的答案包含其在原始 PDF 文档中的来源引用，因此无需再翻页查找来源。

在幕后，这些生成式 AI 应用利用大语言模型的力量来生成答案。

### 什么是大语言模型？



大型语言模型（简称 LLM）是一种能够理解并生成人类可理解输出的机器学习模型。

LLM 通常在互联网上海量的文本数据上进行训练，因此能够执行广泛的与语言相关的任务，例如翻译、摘要、问答和创意写作。

LLM 的例子包括 OpenAI 的 GPT-4、Google 的 Gemini、Meta 的 Llama 以及 Mistral 的 Mistral。

一些 LLM 是闭源的，如 GPT 和 Gemini，而另一些则是开源的，例如 Llama 和 Mistral。

### 什么是 LangChain？

LangChain 是一个开源框架，旨在简化开发由 LLM 驱动的应用程序的过程。

LangChain 使你能够通过简单地调用代表模型的类来集成和调用 LLM，从而驱动生成式 AI 应用。

在底层，LangChain 将执行与语言模型 API 交互所需的步骤，并管理输入和输出的处理，从而使你能够以最小的代码更改访问不同的 LLM。

更重要的是，你还可以使用 LangChain 与外部数据源（如 PDF、维基百科文章或搜索引擎结果）结合，以生成与上下文相关的响应。

通过使用 LangChain，你可以开发针对特定用例优化的专用生成式 AI 应用程序，例如总结 YouTube 视频、从 PDF 中提取见解或撰写文章。

### 生成式 AI 应用的架构

传统应用程序通常使用如下所示的客户端-服务器架构：

![1 client server arch](img/image_rsrc1YB.jpg)

图 3\. 客户端-服务器架构

客户端和服务器使用 HTTP 请求进行通信。在需要时，服务器可能会与数据库交互以完成客户端发送的请求。

另一方面，生成式 AI 应用程序利用 LLM 的力量来理解人类语言提示并生成相关输出：

![1 ai client server arch](img/image_rsrc1YC.jpg)

图 4\. AI 驱动的应用程序架构

虽然该架构与传统应用程序相似，但增加了一个连接到 LLM 的层。

这个增加的层正是 LangChain 发挥作用的地方，因为它执行和管理与 LLM 相关的任务，例如将我们的输入处理成 LLM 可以理解的提示。它还将 LLM 的响应处理成传统应用程序接受的格式。

随着你在接下来的章节中练习构建生成式 AI 应用程序，你会理解得更多。

目前，只需将 LangChain 视为你的应用服务器和 LLM 之间的管理层。

### 开发环境设置

要开始使用 LangChain 开发 AI 应用程序，你的计算机上需要有三样东西：

1.  网页浏览器

2.  代码编辑器

3.  Python 编程语言

让我们在下一节中安装它们。

#### 安装 Chrome 浏览器

任何网页浏览器都可以用来浏览互联网，但出于开发目的，你需要一个具有足够开发工具的浏览器。

由 Google 开发的 Chrome 浏览器是 Web 开发的绝佳浏览器，如果你尚未安装该浏览器，可以在此处下载：

[`google.com/chrome`](https://google.com/chrome)

该浏览器适用于所有主要操作系统。下载完成后，按照安装程序提供的步骤操作，即可将浏览器安装到你的计算机上。

接下来，我们需要安装一个代码编辑器。互联网上有几种免费的代码编辑器，例如 Sublime Text、Visual Studio Code 和 Notepad++。

在这些编辑器中，我最喜欢的是 Visual Studio Code，因为它快速且易于使用。

#### 安装 Visual Studio Code

Visual Studio Code（简称 VSCode）是一个为编写代码而创建的代码编辑器应用程序。除了免费之外，VSCode 还速度快，并且适用于所有主要操作系统。

你可以在此处下载 Visual Studio Code：

[`code.visualstudio.com`](https://code.visualstudio.com)

当你打开上面的链接时，应该会有一个按钮显示与你的操作系统兼容的版本，如下所示：

![1 download vscode](img/image_rsrc1YD.jpg)

图 5\. 下载 VSCode

点击按钮下载 VSCode，并将其安装到你的计算机上。

既然你已经安装了代码编辑器，下一步就是安装 Node.js

#### 安装 Python

以下部分将向你展示如何在 macOS、Windows 和 Linux 上安装 Python。请随意跳转到你使用的操作系统部分。

##### 在 macOS 上安装 Python

如果你使用的是最新版本的 macOS，那么 Python 应该已经包含在你的系统中。

要检查是否已安装 Python，请打开终端应用程序并运行以下命令：

```
python3 --version
```

你应该会看到如下输出：

![1 mac python version](img/image_rsrc1YE.jpg)

图 6\. 在 Mac 上检查 Python 版本

如果你看到 `command not found: python3` 消息，这意味着你需要自己安装 Python。

打开你的浏览器，访问 [`www.python.org/downloads`](https://www.python.org/downloads) 下载适用于 Mac 的 Python 解释器。

该网站应显示一个链接，用于下载适用于你的 Mac 的 `.dmg` 或 `.pkg` 安装程序。

下载后，只需按照屏幕上显示的安装步骤操作即可。

安装完成后，再次运行 `python3 --version` 命令。这次，你应该能够在输出中看到 Python 版本。

##### 在 Windows 上安装 Python

要在 Windows 上安装 Python，你需要从 [`www.python.org/downloads`](https://www.python.org/downloads) 下载 Python 安装程序。

该网站应会检测你使用的操作系统，并提供兼容的 Python 安装程序，如下所示：

![1 python windows](img/image_rsrc1YF.jpg)

图 7\. 在 Windows 上安装 Python

下载并运行 `.exe` 安装程序，以在 Windows 上获取最新的稳定版本 Python。

在安装向导中，你需要选择 `Add Python.exe to PATH` 选项，如下所示：

![1 win add python topath](img/image_rsrc1YG.jpg)

图 8\. 在 Windows 上将 Python 添加到 Path

这是必需的，以便你稍后可以从命令提示符访问 Python。接下来，选择 `Install Now` 选项以使用默认设置进行安装。

完成后，打开命令提示符并运行以下命令：

```
python --version
```

你应该会在输出中看到一个 Python 版本号，如下所示：

![1 win python version](img/image_rsrc1YH.jpg)

图 9\. Windows Python 版本

如果这不起作用，请尝试运行 `py --version`，因为 Windows 系统通常为 Python 程序提供 `py` 别名。

现在你已准备好在 Windows 系统中运行 Python 代码。

##### 在 Linux 上安装 Python

Linux 系统是为软件开发者设计的，因此许多 Linux 发行版默认已包含 Python。

如果你使用的是最新版本的 Ubuntu，请尝试从终端运行 Python。输入 `python3 --version` 并运行该命令。

你应该会看到以下响应：

![1 ubuntu python version](img/image_rsrc1YJ.jpg)

图 10\. Ubuntu Python 版本

这意味着 Python 解释器已经安装在你的系统上。

如果你看到 Linux 响应 `Command 'python3' not found`，那么你可以使用 `apt-get` 安装它，如下所示：

```
sudo apt-get install python3
```

这样，你现在就可以在 Linux 系统上运行 Python 代码了。

### 为什么有不同的 `python` 和 `python3` 命令？

在 macOS 和 Linux 中，Python 解释器通常包含在操作系统中，因为这两个系统中的许多应用程序都依赖于 Python。

操作系统附带的 Python 版本通常是 Python 2，你可以通过在 Mac 和 Linux 中运行 `python --version` 命令来验证这一点。

为了让你在不与捆绑版本冲突的情况下安装 Python 3，Mac 和 Linux 的 Python 安装程序使用 `python3` 作为别名。

这就是为什么有两个命令可用于运行 Python：`python` 和 `python3`。




由于 Windows 系统没有内置 Python 解释器，通常只有 `python` 命令，而 macOS 和 Linux 系统则可能同时提供 `python` 和 `python3` 命令。

因此，根据你使用的操作系统，你需要使用 `python` 或 `python3` 命令来运行 Python 3 解释器。

### 总结

在本章中，你学习了生成式 AI 应用程序的架构，以及 LangChain 如何在服务器和 LLM API 端点之间充当集成层。

你还在计算机上安装了编写和运行 LangChain 应用程序所需的工具。

如果遇到任何问题，你可以通过 nathan@codewithnathan.com 给我发邮件，我会尽力帮助你。

## 第二章：你的第一个 LangChain 应用程序

现在，让我们来创建第一个 LangChain 应用程序。

我们将创建一个简单的问答应用，可以向大型语言模型提出任何问题。

首先，你需要使用 `pip` 安装 LangChain 模块。

`pip` 是一个用于安装和管理 Python 包的程序。当你在计算机上安装 Python 时，它已经包含在内。

打开命令行，然后运行以下命令检查 `pip` 版本：

```
pip --version
```

Python 包是可以在项目中免费使用的 Python 库和框架。我们将使用 `pip` 来安装 LangChain 包。

如果你没有 `pip`，你需要按照上一章的说明安装 Python。

在命令行中，运行以下命令：

```
pip install langchain==0.2.1 python-decouple==3.8 langchain-google-genai==1.0.5
```

`pip install` 命令用于安装其后指定的包。

为避免破坏性更改，你可以使用 `==版本号` 来指定要安装的包的确切版本，如上所示。

`langchain` 包包含了开始使用 LangChain 所需的一切。`python-decouple` 包用于在项目中加载和使用环境变量。

`langchain-google-genai` 包包含了 LangChain 与 Google 生成式 AI 模型之间的集成。

安装完成后，在你的计算机上创建一个文件夹，用于存储与此项目相关的所有文件。你可以将文件夹命名为 `beginning_langchain`。

接下来，打开 Visual Studio Code，从菜单栏选择 `File > Open Folder…​`。选择你刚刚创建的文件夹。

VSCode 将加载该文件夹并在资源管理器侧边栏中显示其内容，由于我们尚未创建任何文件，它应该是空的。

要创建文件，请在 VSCode 窗口内的任意位置右键单击，然后从菜单中选择 `New Text File` 或 `New File…​`。

文件创建后，按 `Control + S` 或 `Command + S` 保存文件。将该文件命名为 `app.py`。

下一步是为问答应用编写代码。

首先，按如下方式导入应用程序所需的包：

```python
from langchain_google_genai import ChatGoogleGenerativeAI
from decouple import config
```

要在 LangChain 中与 LLM 交互，你需要创建一个表示该 LLM API 的对象。

因为我们要与 Google 的 LLM 交互，所以需要从 `ChatGoogleGenerativeAI` 类创建一个对象，如下所示：

```python
GOOGLE_GEMINI_KEY = config("GOOGLE_GEMINI_KEY")
llm = ChatGoogleGenerativeAI(model="gemini-pro", google_api_key=GOOGLE_GEMINI_KEY)
```

`GOOGLE_GEMINI_KEY` 包含了你将在下一节获取的 API 密钥。

目前，你只需要理解 `ChatGoogleGenerativeAI` 对象代表了 Google LLM。

在实例化 `llm` 对象时，你可以选择要交互的模型，然后在 `google_api_key` 参数下传递 API 密钥。

接下来，按如下方式编写一个简单的问答应用代码：

```python
print("Q & A With AI")
print("=============")

question = "What's the currency of Thailand?"
print("Question: " + question)

response = llm.invoke(question)
print("Answer: " + response.content)
```

这里，我们只是打印一些文本，显示我们想要问模型的问题。

`llm.invoke()` 方法会将输入的问题发送给 LLM 并返回一个答案。

答案存储在 `content` 属性下，因此我们在上面的代码中打印 `response.content`。

虽然应用程序已准备就绪，但我们仍然需要获取此应用程序中使用的 Google Gemini API 密钥。

### 获取 Google Gemini API 密钥

要获取 API 密钥，你需要访问 Gemini API 页面：[`ai.google.dev/gemini-api`](https://ai.google.dev/gemini-api)。

在页面上，你需要点击如下所示的 'Get API Key in Google AI Studio' 按钮：

![2 get gemini api key](img/image_rsrc1YK.jpg)

图 11\. 获取 Gemini API 密钥

点击后，你将被带到 Google AI Studio。

请注意，点击按钮时可能会显示以下页面：

![2 google available regions](img/image_rsrc1YM.jpg)

图 12\. Google AI Studio 可用区域页面

此页面通常在你位于 Google AI Studio 未提供服务的区域时出现。

一种处理方法是使用 VPN 服务，但我建议你改用其他 LLM，例如 OpenAI 或 Ollama，我将在接下来的章节中展示。

如果这是你第一次访问该工作室，它会显示如下服务条款：

![2 gemini consent](img/image_rsrc1YN.jpg)

图 13\. Google AI Studio 服务条款

只需勾选 'I consent' 选项，然后点击 'Continue'。

现在点击 'Create API Key' 按钮来创建密钥：

![2 gemini create key](img/image_rsrc1YP.jpg)

图 14\. Gemini 创建 API 密钥

如果被询问在哪里创建 API 密钥，请选择在新项目中创建：

![2 gemini api key new project](img/image_rsrc1YR.jpg)

图 15\. 在新项目中创建 API 密钥

Google 将创建一个 Cloud 项目并为你生成密钥。

稍等片刻，你应该会在弹出框中看到如下所示的密钥：

![2 gemini key shown](img/image_rsrc1YS.jpg)

图 16\. Gemini API 密钥已生成

复制 API 密钥字符串，然后在你的应用程序文件夹中创建一个 `.env` 文件，内容如下：

```
GOOGLE_GEMINI_KEY='Your Key Here'
```

将上面的 `Your Key Here` 字符串替换为你的实际 API 密钥。

### 运行应用程序

设置好 API 密钥后，你就可以运行 LangChain 应用程序了。

在终端中，使用 Python 运行 `.py` 文件，如下所示：

```
python app.py
```

你应该在终端中看到以下输出：

```
Q & A With AI
=============
Question: What's the currency of Thailand?
Answer: Thai baht
```

这意味着你已成功创建了第一个 LangChain 应用程序，并使用 API 密钥与 Google 的 Gemini LLM 进行了交互。

每个 LLM 模型都有其自身的特点。`gemini-pro` 模型通常直接回答问题，不提供额外信息。

你可以尝试将模型更改为 `gemini-1.5-flash-latest`，如下所示：

```python
llm = ChatGoogleGenerativeAI(model="gemini-1.5-flash-latest", google_api_key=GOOGLE_GEMINI_KEY)
```

现在再次使用 Python 运行 `.py` 文件，这次的答案会有所不同：

```
Q & A With AI
=============
Question: What's the currency of Thailand?
Answer: The currency of Thailand is the **Thai baht**, which is abbreviated as **THB** or **฿**.
```

这里，`gemini-1.5-flash` 首先重复了问题，然后提供了更多信息，例如货币缩写和符号。

`THB` 和 `฿` 周围的星号 `**` 符号是为了让文本显示为粗体，但在终端中它会按原样渲染。

现在尝试将 `question` 变量替换为你想问 LLM 的任何问题。

### 资源耗尽错误

使用 Google Gemini 时，运行应用程序时可能会看到如下错误：

```
ResourceExhausted: 429 Resource has been exhausted (e.g. check quota)..
```

此错误发生是因为免费层资源已耗尽。你需要稍后重试。

### 总结

本章的代码位于 `02_Simple_Q&A_Gemini` 文件夹中。

在本章中，你创建并运行了你的第一个 LangChain 应用程序。恭喜！




该应用程序可以连接到谷歌的 Gemini 大语言模型来提问并获取答案。

在下一章中，我们将学习如何在 LangChain 中使用 OpenAI 的 GPT 模型。

## 第三章：在 LangChain 中使用 OpenAI 大语言模型

在上一章中，你已经了解了如何使用 LangChain 与谷歌的 Gemini 模型进行通信。

在本章中，我将向你展示如何在 LangChain 中使用 OpenAI 作为替代方案。

但请记住，OpenAI API 没有免费层级。它曾经提供价值 5 美元的 API 使用额度，但似乎已经悄悄停止了。

因此，如果你想使用 OpenAI API，你需要购买最低额度的积分，即 5 美元。

### OpenAI API 入门

OpenAI 是一家人工智能研究公司，旨在开发和推广有益于人类的先进 AI 软件。著名的 ChatGPT 就是 OpenAI 开发的产品之一。

除了 ChatGPT 应用程序，OpenAI 还以 HTTP API 端点的形式提供 GPT 模型，即驱动 ChatGPT 的大语言模型。

要使用 OpenAI 的 API，你需要在其网站[`platform.openai.com`](https://platform.openai.com)上注册一个账户。

注册后，你可以前往[`platform.openai.com/api-keys`](https://platform.openai.com/api-keys)创建一个新的密钥。

当你第一次尝试创建密钥时，系统会要求你通过添加电话号码进行验证：

![3 openai phone verification](img/image_rsrc1YT.jpg)

图 17. OpenAI 电话验证

OpenAI 仅将你的电话号码用于验证目的。你将通过短信收到验证码。

一旦验证通过，系统会要求你为 API 使用添加积分余额。如果没有，请前往[`platform.openai.com/account/billing`](https://platform.openai.com/account/billing)添加一些积分。

![3 openai add credit](img/image_rsrc1YU.jpg)

图 18. OpenAI 添加积分

OpenAI 接受信用卡支付，因此你需要有一张信用卡。你可以购买的最低金额是 5 美元，这足以运行本书中使用 OpenAI 的所有示例。

或者，如果你碰巧获得了 5 美元的免费试用积分，那么你就不需要设置账单信息了。

接下来，输入名称并选择密钥所属的项目：

![3 openai create key](img/image_rsrc1YV.jpg)

图 19. OpenAI 创建 API 密钥

点击“创建密钥”按钮，OpenAI 将向你显示生成的密钥：

![3 openai copy key](img/image_rsrc1YW.jpg)

图 20. OpenAI 复制 API 密钥

你需要将此 API 密钥复制并粘贴到项目的`.env`文件中：

```
OPENAI_KEY='Your Key Here'
```

现在你已经准备好了 OpenAI 密钥，是时候在 LangChain 应用程序中使用它了。

### 将 OpenAI 与 LangChain 集成

要在 LangChain 中使用 OpenAI，你需要使用`pip`安装`langchain_openai`包：

```
pip install langchain-openai==0.1.7
```

安装包后，创建一个名为`app_gpt.py`的新文件，并从该包中导入`ChatOpenAI`类。

我们还需要使用`config()`添加`OPENAI_KEY`，如下所示：

```python
from decouple import config
from langchain_openai import ChatOpenAI

OPENAI_KEY = config("OPENAI_KEY")
llm = ChatOpenAI(model="gpt-4o", api_key=OPENAI_KEY)
```

你可以将`model`参数更改为要使用的模型。截至撰写本文时，`gpt-4o`是 OpenAI 发布的最新大语言模型。

让我们向 GPT 提出与向 Gemini 提出的相同问题：

```python
print("Q & A With AI")
print("=============")

question = "What's the currency of Thailand?"
print("Question: " + question)

response = llm.invoke(question)
print("Answer: " + response.content)
```

保存更改，然后使用 Python 运行该文件：

```
python app_gpt.py
```

你应该会得到类似这样的响应：

```
Q & A With AI
=============
Question: What's the currency of Thailand?
Answer: The currency of Thailand is the Thai Baht. Its ISO code is THB.
```

这意味着 LangChain 应用程序成功地与 OpenAI 的 GPT 聊天模型进行了通信。太棒了！

你可以通过更改`question`变量的值来尝试提出另一个问题。

### ChatGPT 与 Gemini：使用哪一个？

ChatGPT 和 Gemini 都非常擅长执行我们在本书中希望它们完成的任务，所以这真的取决于你。

过去，OpenAI 曾经免费提供 5 美元的积分。但情况似乎不再如此，因为 OpenAI 论坛上的许多人表示他们注册后没有获得。

另一方面，谷歌为 Gemini 模型提供免费层级，以换取使用我们的数据来训练模型，因此将其用于学习和探索 LangChain 是可以的。

尽管如此，谷歌有权随时停止免费层级，所以让我再向你介绍一种在 LangChain 中使用大语言模型的方法。

这一次，我们将使用开源模型。

### 总结

本章的代码可在本书源代码的`03_Using_OpenAI`文件夹中找到。

在本章中，你学习了如何创建 OpenAI API 密钥并在 LangChain 应用程序中使用它。

在这里，我们开始看到使用 LangChain 的好处之一，即易于与任何类型的大语言模型集成。

LangChain 将大语言模型表示为可以安装并导入到项目中的包。

你只需要创建模型类的一个实例并运行`invoke()`方法即可访问大语言模型。

每当需要使用另一个大语言模型时，只需更改`llm`变量并传递所需的 API 密钥即可。

## 第四章：在 LangChain 中使用开源大语言模型

LangChain 库使你能够与任何类型的大语言模型进行通信，从谷歌的 Gemini 和 OpenAI 的 GPT 等专有大语言模型，到 Meta 的 Llama 和 Mistral 等开源大语言模型。

本章将向你展示如何在 LangChain 中使用开源模型。让我们开始吧。

### Ollama 简介

Ollama 是一个用于在本地运行大语言模型的工具。它处理下载、管理以及为你想要在计算机上使用的模型打开 HTTP API 端点。

要开始使用，请访问[`ollama.com`](https://ollama.com)并点击“下载”按钮。

在那里，你可以选择适合你操作系统的版本：

![4 download ollama](img/image_rsrc1YX.jpg)

图 21. 下载 Ollama

下载后，打开安装包并按照说明操作，直到系统要求你安装命令行工具，如下所示：

![4 ollama terminal](img/image_rsrc1YY.jpg)

图 22. 安装 Ollama 终端命令

继续点击“安装”按钮。

安装完成后，Ollama 将向你展示如何运行模型：

![4 ollama run first model](img/image_rsrc1YZ.jpg)

图 23. Ollama 运行你的第一个模型

但由于 Llama 3 是一个 80 亿参数的模型，其大小相当大，为 4.7 GB。

我建议你改为运行 Gemma 模型，它有 20 亿参数：

```
ollama run gemma:2b
```

Gemma 模型是谷歌的一个轻量级模型，因此你可以将其视为谷歌 Gemini 的开源版本。

Gemma 2B 模型的大小仅为 1.7 GB，因此当你想尝试 ollama 时非常方便。

下载完成后，你可以立即从终端使用该模型。如下所示向它提问：

![4 running gemma](img/image_rsrc1Z0.jpg)

图 24. 在 Ollama 中向 Gemma 提问的示例

要退出正在运行的模型，请输入`/bye`并按回车键。

只要 Ollama 在你的计算机上运行，Ollama API 端点就可以在`localhost:11434`访问，如下所示：

![4 ollama localhost](img/image_rsrc1Z1.jpg)

图 25. Ollama 本地主机 API 端点

LangChain 将使用此 API 端点与 Ollama 模型进行通信，我们接下来就要这样做。

### 在 LangChain 中使用 Ollama

要使用 Ollama 下载的模型，你需要从`langchain_community.chat_models`模块导入`ChatOllama`类。

创建一个名为`app_ollama.py`的新文件，并如下所示导入 Ollama 聊天模型：

```python
from langchain_community.chat_models import ChatOllama

llm = ChatOllama(model="gemma:2b")

print("Q & A With AI")
print("=============")

question = "What's the currency of Thailand?"
print("Question: " + question)
print("Answer: " + response.content)
```



你还需要将 `ChatOllama` 对象赋值给 `llm` 变量，如上所示。

由于 Ollama 是开源且本地运行的，使用时无需添加 API 密钥。

现在你可以使用 Python 运行该文件，与大语言模型进行通信。你应该会得到类似这样的响应：

### 与 AI 的问答

问题：泰国的货币是什么？

答案：泰国的货币是泰铢（THB）。1 泰铢等于 100 萨当。泰铢的符号是 THB。

请注意，由于大语言模型是在你的计算机上运行的，与 Gemini 和 GPT 模型相比，答案可能需要更长时间。

以上就是在 LangChain 中使用 Ollama 的方法。如果你想使用其他开源模型，需要先用 Ollama 下载模型：

```
ollama pull mistral
```

`pull` 命令会下载模型，但不会在命令行中运行它。

之后，你可以在创建 `ChatOllama` 对象时切换 `model` 参数：

```python
### 切换模型
llm = ChatOllama(model="mistral")
```

请记住，模型越大，运行时间越长。

一般准则是：运行 7B 模型至少需要 8 GB 内存，运行 13B 模型需要 16 GB，运行 33B 模型需要 32 GB。

你可以使用 Ollama 运行许多开源模型，例如 Google 的 Gemma 和 Microsoft 的 Phi-3。

你可以访问 [`ollama.com/library`](https://ollama.com/library) 查看所有可用模型。

### 再次，该用哪一个？

到目前为止，你已经探索了如何使用 Google Gemini、OpenAI GPT 和 Ollama 开源模型。在你的应用中该用哪一个？

我建议你如果负担得起，就使用 OpenAI GPT，因为它的 API 没有速率限制，而且效果很好。

如果由于任何原因无法使用 OpenAI GPT，那么你可以使用 Google Gemini 的免费套餐（如果它在你的国家/地区可用）。

如果不行，你可以根据计算机的内存容量，使用 Ollama 下载 Gemma 2B 模型或 Llama 3。

除非特别说明，本书中所有示例代码我将使用 OpenAI GPT。

但不用担心，因为在 LangChain 中替换大语言模型部分非常容易。你只需要像本章所示那样更改 `llm` 变量本身即可。

你可以在代码仓库中找到使用 Gemini 和 Ollama 的代码示例。

### 总结

本章的代码可在本书源代码的 `04_Using_Ollama` 文件夹中找到。

在本章中，你学习了如何使用 Ollama 和 LangChain 来使用开源大语言模型。

使用 Ollama，你可以下载并运行任何开源且免费使用的大语言模型。

如果你查看 Ollama 网站，你会发现许多功能强大的模型，其性能甚至可以媲美 Gemini 和 ChatGPT 等专有模型。

如果你担心数据的隐私，并希望确保没有人将其用于训练他们自己的大语言模型，那么使用 Llama 3、Mistral 或 Gemma 等开源大语言模型可能是一个很好的选择。

## 第 5 章：使用 Streamlit 添加 Web 图形用户界面

到目前为止，我们一直使用 Python 来运行简单的问答应用。

让我们创建一个简单的基于 Web 的用户界面来与大语言模型交互，而不是使用终端。

为了创建 Web 界面，我们将使用 Streamlit 模块。

### Streamlit 简介

Streamlit 是一个开源的 Python 框架，你可以用它仅用几行代码就构建面向数据的应用程序。

通过使用 Streamlit 和 LangChain，你可以构建一个基于 Web 的界面来与任何类型的大语言模型交互。

要开始使用 Streamlit，你需要使用 `pip` 安装该包，如下所示：

```
pip install streamlit==1.35.0
```

接下来，导入 `streamlit` 模块以创建标题和文本框，如下所示：

```python
import streamlit as st

### llm...

st.title("Q & A With AI")

question = st.text_input("Your Question")

if question:
    response = llm.invoke(question)
    st.write(response.content)
```

`st.title()` 创建一个 `<h1>` 元素，并将你传递的参数作为文本渲染。

`st.text_input()` 创建一个文本输入框。返回值是你在框中输入的任何值。

之后，使用 `if` 语句检查 `question` 变量是否包含问题。

当问题不为空时，我们运行 `llm.invoke()` 方法，并将返回的响应写入 Streamlit。

要运行 Streamlit 应用程序，你需要在命令行中使用 `streamlit` 而不是 `python`：

```
streamlit run app.py
```

Streamlit 将打开你的 Web 浏览器并导航到 `localhost:8501`，Streamlit 应用程序正在那里运行：

![5 streamlit running](img/image_rsrc1Z2.jpg)

图 26. 在 Web 浏览器中打开 Streamlit

你可以在框中输入你的问题，然后按 Enter 键。

大语言模型的响应将写在问题框下方：

![5 streamlit qna](img/image_rsrc1Z3.jpg)

图 27. Streamlit 输出示例

以上就是如何使用 Streamlit 为大语言模型驱动的应用程序创建简单界面的方法。

### 总结

本章的代码可在本书源代码的 `05_Adding_Streamlit_GUI` 文件夹中找到。

在本章中，你学习了如何使用 Streamlit 快速创建一个基于 Web 的界面，以便通过 LangChain 与大语言模型交互。

随着我们构建更高级的 AI 应用程序，我们将进一步探索 Streamlit。

在下一章中，你将学习提示模板。下一章见！

## 第 6 章：LangChain 提示模板

LangChain 提示模板是一个 Python 类，用于创建发送给大语言模型的特定提示（或指令）。

通过使用提示模板，我们可以在需要用户最少输入的情况下重现相同的指令。

为了向你展示一个例子，假设你正在创建一个简单的 AI 应用程序，该程序只提供特定国家的货币信息。

根据我们已知的信息，唯一的方法是不断重复问题，同时更改国家，如下所示：

```python
question = "What is the currency of Thailand?"
question = "What is the currency of Malaysia?"
question = "What is the currency of India?"
```

你可以为该问题创建一个模板，而不是重复问题，如下所示：

```python
st.title("Currency Info")
country = st.text_input("Input Country")
if country:
    question = "What is the currency of " + country + "?"
    response = llm.invoke(question)
    st.write(response.content)
```

现在你只需要在输入框中提供国家名称即可运行提示。

你可以使用普通字符串或 f-string 来创建提示模板，但 LangChain 建议你使用提示模板类以实现有效的重用。让我向你展示如何操作。

### 创建提示模板

要创建提示模板，你需要从 `langchain.prompts` 导入 `PromptTemplate` 类，如下所示：

```python
from langchain.prompts import PromptTemplate
```

下一步是创建提示本身。

你可以创建一个名为 `prompt` 的变量，然后将对 `PromptTemplate()` 构造函数的调用传递给该变量：

```python
prompt = PromptTemplate()
```

调用 `PromptTemplate()` 构造函数时，你需要传递两个参数：

1.  `input_variables` - 模板中使用的变量名称列表
2.  `template` - 提示模板本身的字符串

以下是完整的 `PromptTemplate()` 调用示例：

```python
prompt = PromptTemplate(
    input_variables=["country"],
    template="What is the currency of {country}? Answer in one short paragraph",
)
```

现在你可以在调用 `llm.invoke()` 方法时使用 `prompt` 对象。

你需要调用 `prompt.format()` 方法，并传递在 `input_variables` 参数中指定的变量，如下所示：

```python
country = st.text_input("Input Country")
if country:
    response = llm.invoke(prompt.format(country=country))
    st.write(response.content)
```

现在运行 Streamlit 应用程序，并询问特定国家的货币。

以下是询问西班牙货币的示例：

![6 prompt result](img/image_rsrc1Z4.jpg)

图 28. 大语言模型响应



`PromptTemplate` 类提供了一种结构，你可以基于它来构建特定的提示词。

### 多输入提示模板

提示模板可以在模板字符串中接受任意数量的输入。

例如，假设你想控制回答的段落数量和语言。你可以像这样向提示模板添加两个额外的变量：

```python
prompt = PromptTemplate(
    input_variables=["country", "paragraph", "language"],
    template="What is the currency of {country}? Answer in {paragraph} short paragraph in {language}",
)
```

现在，在国家输入下方，添加如下所示的两个额外输入：

```python
country = st.text_input("Input Country")
paragraph = st.number_input("Input Number of Paragraphs", min_value=1, max_value=5)
language = st.text_input("Input Language")
```

请注意，`paragraph` 输入被限制在 1 到 5 之间，以避免生成过长的文章。

在 if 语句中，使用 `and` 运算符添加两个额外的变量进行检查，然后在调用 `prompt.format()` 方法时传递这些变量：

```python
if country and paragraph and language:
    response = llm.invoke(prompt.format(country=country, paragraph=paragraph, language=language))
    st.write(response.content)
```

就是这样。现在你可以尝试运行如下所示的 Web 应用程序：

![6 多输入提示](img/image_rsrc1Z5.jpg)

图 29. 多输入结果

结合提示模板和 Streamlit 输入，你可以创建一个更复杂的货币信息应用程序，该程序能够以你首选的语言生成恰好 N 段长的回答。

### 限制 LLM 回答不想要的提示

提示模板也可以防止你的模型回答奇怪的问题。

例如，你可以询问 LLM 关于纳尼亚的货币，纳尼亚是英国作家 C.S. 刘易斯创造的一个虚构国家：

![6 纳尼亚](img/image_rsrc1Z6.jpg)

图 30. LLM 回答各种问题

虽然答案是正确的，但你可能不想在应用程序中提供关于虚构或不存在国家的信息。

使用提示模板，你可以像下面这样指定多行提示字符串：

```python
prompt = PromptTemplate(
    input_variables=["country", "paragraph", "language"],
    template='''
    You are a currency expert. You give information about a specific currency used in a specific country.
    Avoid giving information about fictional places.
    If the country is fictional or non-existent, answer: I don't know.
    Answer the question: What is the currency of {country}?
    Answer in {paragraph} short paragraph in {language}
    ''',
)
```

上面的提示指示 LLM 在被问及虚构地点时不要回答。

现在如果你再次询问，LLM 将如下响应：

![6 提示防护](img/image_rsrc1Z7.jpg)

图 31. LLM 拒绝回答

如你所见，当被问及虚构国家的货币时，LLM 拒绝回答。

使用提示模板，与重复使用 f-strings 相比，代码更具可维护性且更简洁。

### 总结

本章的代码可在书籍源代码的 `06_Prompt_Template` 文件夹中找到。

使用提示模板使你能够为 LLM 设计复杂的指令，同时只需用户提供最少的输入。

你的指令越具体，响应就越准确。

你甚至可以指示 LLM 避免回答不想要的提示，如上一节所示。

## 第 7 章：LangChain 表达式语言 (LCEL)

在上一章中，我们在 `llm.invoke()` 方法内部调用了 `prompt.format()` 方法，如下所示：

```python
response = llm.invoke(prompt.format(country=country, paragraph=paragraph, language=language))
```

虽然这种技术有效，但 LangChain 实际上提供了一种声明式的方式来顺序执行 prompt 和 llm 对象。

这种声明式方式被称为 LangChain 表达式语言（简称 LCEL）。

使用 LCEL，你可以将 prompt 和 llm 对象包装在一个链中，如下所示：

```python
chain = prompt | llm
```

LCEL 以管道 (`|`) 运算符为标志，可用于包装 LangChain 组件。LangChain 中的组件包括 prompt、LLM 和链本身。

接下来，你可以从链对象调用 `invoke()` 方法，并将 prompt 所需的输入作为字典传递，如下所示：

```python
response = chain.invoke(
  {"country": country, "paragraph": paragraph, "language": language}
)
st.write(response.content)
```

链对象将格式化 prompt，然后自动将其传递给 llm 对象。

响应对象与调用 `llm.invoke()` 方法时相同：它是一个消息对象，答案存储在 `content` 属性下。

### 顺序链

通过使用 LCEL，你可以创建多个链，并在 LLM 响应前一个提示后发送下一个提示。

这种在前一个提示被回答后发送下一个提示的方法称为顺序链。

根据输入和输出结果，顺序链分为 2 类：

- 简单顺序链
- 顺序链

我们将在接下来的两节中看到这些顺序链的示例。

### 简单顺序链

简单顺序链是指链中的每个步骤都有单个输入/输出。一个步骤的输出将是下一个提示的输入：

![7 ssc](img/image_rsrc1Z8.jpg)

图 32. 简单顺序链示意图

例如，假设你想创建一个可以写短文的应用程序。

你将提供主题，LLM 将首先确定标题，然后继续为该主题撰写文章。

要创建该应用程序，你需要首先为标题创建一个提示：

```python
title_prompt = PromptTemplate(
    input_variables=["topic"],
    template="""
    You are an expert journalist.
    You need to come up with an interesting title for the following topic: {topic}
    Answer exactly with one title
    """,
)
```

上面的 `title_prompt` 接收一个输入变量：它将生成的标题的主题。

接下来，你需要为文章创建一个提示，如下所示：

```python
essay_prompt = PromptTemplate(
    input_variables=["title"],
    template="""
    You are an expert nonfiction writer.
    You need to write a short essay of 350 words for the following title:
    {title}
    Make sure that the essay is engaging and makes the reader feel excited.
    """,
)
```

这个 `essay_prompt` 也接受一个输入：我们之前创建的 `title_prompt` 生成的标题。

现在你需要为每个提示创建两个链：

```python
first_chain = title_prompt | llm | StrOutputParser()
second_chain = essay_prompt | llm
```

`first_chain` 使用 `StrOutputParser()` 将 LLM 响应解析为字符串，因此你需要从 LangChain 导入解析器：

```python
from langchain_core.output_parsers import StrOutputParser
```

我将在下面向你展示为什么需要解析器。

目前，你需要将上面的链组合成一个整体链：

```python
overall_chain = first_chain | second_chain
```

现在你有了一个由 `first_chain` 和 `second_chain` 组件组成的顺序链。

下一步是更新 Streamlit 界面和 if 语句：

```python
st.title("Essay Writer")
topic = st.text_input("Input Topic")
if topic:
    response = overall_chain.invoke({"topic": topic})
    st.write(response.content)
```

这样就完成了。如果你运行应用程序并输入一个主题，你将得到类似下面的响应：

![7 顺序结果](img/image_rsrc1Z9.jpg)

图 33. 简单顺序链结果

上面的结果中省略了几段，但你已经可以看到 `first_chain` 提示生成了 `second_chain` 提示使用的 `title` 变量。

使用简单顺序链允许你将复杂任务分解为一系列较小的任务，从而提高 LLM 结果的准确性。

### 在顺序链中使用多个 LLM

你还可以为使用 LCEL 创建的每个链分配不同的 LLM。



以下示例展示了如何使用 Google Gemini 运行第一个链，而第二个链则使用 OpenAI GPT：

```python
GOOGLE_GEMINI_KEY = config("GOOGLE_GEMINI_KEY")
OPENAI_KEY = config("OPENAI_KEY")

llm = ChatGoogleGenerativeAI(model="gemini-pro", google_api_key=GOOGLE_GEMINI_KEY)
llm2 = ChatOpenAI(model="gpt-4o", api_key=OPENAI_KEY)

### 为每个链使用不同的 LLM：
first_chain = title_prompt | llm | StrOutputParser()
second_chain = essay_prompt | llm2
```

由于 LCEL 是声明式的，你可以轻松地交换链中的组件。

### 调试顺序链

如果你想更详细地查看顺序链的执行过程，可以从 LangChain 全局模块启用调试模式：

```python
from langchain.globals import set_debug
set_debug(True)
```

当你从 Streamlit 界面重新运行提示时，你会在命令行看到调试输出。

你可以通过搜索 `[chain/start]` 日志来查看 LangChain 发送的提示，如下所示：

```
[chain/start] [chain:RunnableSequence] Entering Chain run with input:
{
  "topic": "The impact of artificial intelligence for humanity"
}
```

如果你搜索第二个链的输入，你会看到定义的提示如下：

```
[chain/start] [chain:RunnableSequence > prompt:PromptTemplate] Entering Prompt run with input:
{
  "input": "**AI's Transformative Embrace: Shaping the Future of Humanity**"
}
```

第二个提示的输入被格式化为字符串，因为我们对第一个链使用了 `StrOutputParser()`。

如果你不解析第一个链的输出，那么第二个链的提示将如下所示：

```
{
  "prompts": [
    "Human: \n    You are an expert nonfiction writer.\n\n    You need to write a short essay of 350 words for the following title:\n\n    content=\"**AI's Transformative Embrace: Shaping the Future of Humanity**\" response_metadata={'prompt_feedback': {'block_reason': 0, 'safety_ratings': []}, 'finish_reason': 'STOP', 'safety_ratings': [{'category': 'HARM_CATEGORY_SEXUALLY_EXPLICIT', 'probability': 'NEGLIGIBLE', 'blocked': False}, {'category': 'HARM_CATEGORY_HATE_SPEECH', 'probability': 'NEGLIGIBLE', 'blocked': False}, {'category': 'HARM_CATEGORY_HARASSMENT', 'probability': 'NEGLIGIBLE', 'blocked': False}, {'category': 'HARM_CATEGORY_DANGEROUS_CONTENT', 'probability': 'NEGLIGIBLE', 'blocked': False}]} id='run-6e718aba-b2a6-4dfb-b9e0-8dc1e338308c-0'\n\n    Make sure that the essay is engaging and make the reader feel excited."
  ]
}
```

这里，第一个链的整个响应对象都被包含在提示中，例如 `response_metadata` 和 `id` 属性。

虽然 LLM 足够智能，可以从响应对象中猜测出标题，但让我们尽可能减少这种不完美的提示。

### 总结

本章的代码可在书籍源代码的 `07_LCEL` 文件夹中找到。

在本章中，你学习了 LangChain 表达式语言，它可以用于以声明式的方式组合 LangChain 组件。

链只是这些 LangChain 组件的包装器：

1.  提示模板
2.  要使用的 LLM
3.  处理 LLM 输出的解析器

链的组件是可互换的，这意味着你可以对第一个提示使用 GPT 模型，然后对第二个提示使用 Gemini 模型，如上所示。

通过使用 LCEL，你可以创建高级工作流并与大型语言模型交互以解决复杂任务。

在下一章中，我将向你展示如何创建常规顺序链。

## 第 8 章：常规顺序链

常规顺序链是顺序链的一种更通用的形式，允许多个输入和输出。

下一个链的输入通常是前一个链的输出与另一个来源的混合，如下所示：

![8 sc](img/image_rsrc1ZA.jpg)

图 34. 顺序链示意图

这个链比简单的顺序链稍微复杂一些，因为我们需要跟踪多个输入和输出。

例如，假设你将上一章的 `essay_prompt` 更改为具有两个 `input_variables`，如下所示：

```python
essay_prompt = PromptTemplate(
    input_variables=["title", "emotion"],
    template="""
    You are an expert nonfiction writer.
    You need to write a short essay of 350 words for the following title:
    {title}
    Make sure that the essay is engaging and make the reader feel {emotion}.
    """,
)
```

文章提示所需的 `emotion` 输入并非来自第一个链，第一个链只返回 `title` 变量。

为了注入 `emotion` 输入，你需要在创建 `overall_chain` 时，在 `first_chain` 和 `second_chain` 之间连接一个 lambda 函数，如下所示：

```python
overall_chain = (
    first_chain
    | (lambda title: {"title": title, "emotion": emotion})
    | second_chain
)
```

这样，`title` 输入从 `first_chain` 的输出中获取，而 `emotion` 输入来自另一个来源。

接下来，你可以为 `emotion` 输入添加一个文本输入：

```python
st.title("Essay Writer")
topic = st.text_input("Input Topic")
emotion = st.text_input("Input Emotion")

if topic and emotion:
    response = overall_chain.invoke({"topic": topic})
    st.write(response.content)
```

现在你有了多个输入，其中一个输入来自第一个链结果之外。

### 格式化输出变量

顺序链通常也跟踪多个输出变量。

像 GPT-4 和 Gemini 这样的高级 LLM 可以通过在提示模板中添加特定指令，帮助我们将输出格式化为多个变量。

回到 `essay_prompt`，你可以指示 LLM 以 JSON 格式发送输出：

```python
essay_prompt = PromptTemplate(
    input_variables=["title", "emotion"],
    template="""
    You are an expert nonfiction writer.
    You need to write a short essay of 350 words for the following title:
    {title}
    Make sure that the essay is engaging and makes the reader feel {emotion}.
    Format the output as a JSON object with three keys: 'title', 'emotion', 'essay' and fill them with respective values
    """,
)
```

现在 LLM 被指示将输出格式化为 JSON 对象，你需要使用 `JsonOutputParser` 来解析输出。

将 `JsonOutputParser` 连接到 `second_chain`，如下所示：

```python
from langchain_core.output_parsers import StrOutputParser, JsonOutputParser

### ...
first_chain = title_prompt | llm | StrOutputParser()
second_chain = essay_prompt | llm | JsonOutputParser()
```

接下来，将 `st.write()` 方法更改为直接写入响应对象：

```python
if topic and emotion:
    response = overall_chain.invoke({"topic": topic})
    st.write(response)
```

现在你可以运行应用程序，并看到输出确实是 JSON 格式：

![8 json output](img/image_rsrc1ZB.jpg)

图 35. 接收 JSON 输出

如果你想写入每个输出变量，可以直接访问它们，如下所示：

```python
if topic and emotion:
    response = overall_chain.invoke({"topic": topic})
    st.write(response.title)
    st.write(response.emotion)
    st.write(response.essay)
```

现在你有了一个跟踪多个输入和输出的顺序链。干得漂亮！

### 总结

本章的代码可在书籍源代码的 `08_Sequential_Chain` 文件夹中找到。

当你创建顺序链时，你可以向下一个链添加额外的输入，这些输入并非来自前一个链。

使用 lambda 函数，你可以在运行链之前添加自定义逻辑，从而能够将前一个链的结果与额外输入一起发送。

你还可以将输出格式化为 JSON 对象，使响应更有条理且更易于处理。

## 第 9 章：在 LangChain 中实现聊天历史记录

到目前为止，LLM 接收我们提出的问题，并从训练数据中检索答案。

回到第 5 章的简单问答应用，你可以尝试向 LLM 提出如下问题：

1.  上一届 FIFA 世界杯是什么时候举办的？
2.  将年份乘以 2



在撰写本文时，上一届国际足联世界杯于 2022 年举行。阅读上面的第二个提示，我们可以理解“年份”指的是“2022”。

然而，由于大语言模型没有先前交互的意识，其回答将与此无关。

使用 GPT 时，大语言模型会引用当前年份，而非上一届世界杯的年份：

![9 无历史记录](img/image_rsrc1ZC.jpg)

图 36. 大语言模型上下文外示例

大语言模型无法理解我们是在对前一个问题进行后续提问。

为了解决这个问题，你需要保存之前的消息，并在发送新提示时使用它们。

要跟随本章内容，你可以复制第 5 章的代码并将其作为起点。

### 创建聊天提示模板

首先，你需要创建一个聊天提示模板，并将聊天历史注入其中。

聊天提示模板与常规提示模板不同。它接受一个消息列表，每条消息可以与特定角色相关联。

以下是一个聊天提示模板的示例：

```python
from langchain_core.prompts import ChatPromptTemplate

chat_template = ChatPromptTemplate.from_messages(
    [
        ("system", "You are a helpful AI bot. Your name is {name}."),
        ("human", "Hello, how are you doing?"),
        ("ai", "I'm doing well, thanks!"),
        ("human", "{user_input}"),
    ]
)
```

在上面的示例中，消息与“system”、“human”和“ai”角色相关联。

你可以使用 `ChatPromptTemplate` 和 `MessagesPlaceholder` 类来创建一个接受聊天历史的提示，如下所示：

```python
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

prompt = ChatPromptTemplate.from_messages(
    [
        (
            "system",
            "You are an AI chatbot having a conversation with a human. Use the following context to understand the human question. Do not include emojis in your answer. ",
        ),
        MessagesPlaceholder(variable_name="chat_history"),
        ("human", "{input}"),
    ]
)
```

`MessagesPlaceholder` 类充当一个开放参数，你可以通过它注入聊天历史，这正是我们接下来要做的。

### 在 Streamlit 聊天历史中保存消息

Streamlit 会话状态用于在 Streamlit 应用程序运行期间存储变量。

要在 Streamlit 中保存聊天历史，你需要导入 `StreamlitChatMessageHistory` 类，并从该类实例化一个对象：

```python
from langchain_community.chat_message_histories import StreamlitChatMessageHistory

### 其他代码 ...

chain = prompt | llm

history = StreamlitChatMessageHistory()
```

接下来，你需要将存储在 Streamlit 中的历史记录注入到链中。

这可以通过使用 `RunnableWithMessageHistory` 类来完成，它是一个链的包装器，可以为你注入聊天历史：

```python
from langchain_core.runnables.history import RunnableWithMessageHistory

# 其他代码... 

chain = prompt | llm

history = StreamlitChatMessageHistory()

chain_with_history = RunnableWithMessageHistory(
    chain,
    lambda session_id: history,
    input_messages_key="input",
    history_messages_key="chat_history",
)
```

创建 `RunnableWithMessageHistory` 对象时，你需要传递要注入历史记录的链和一个返回聊天历史的函数。

`input_messages_key` 是提示中存在的输入键，而 `history_messages_key` 是接受历史记录的变量（它应该与之前传递给 `MessagesPlaceholder` 的 `variable_name` 相同）。

现在 `chain_with_history` 对象已完成，你可以修改 Streamlit 界面和 `if` 语句，如下所示：

```python
st.title("Q & A With AI")

question = st.text_input("Your Question")

if question:
    response = chain_with_history.invoke(
        {"input": question}, config={"configurable": {"session_id": "any"}}
    )
    st.write(response.content)
```

调用 `chain_with_history` 对象时，你需要将 `session_id` 键传递到 `config` 参数中，如上所示。

`session_id` 可以是任何字符串值。

现在你可以通过提出后续问题来测试应用程序：

问：上一届国际足联世界杯是什么时候举行的？

答：上一届国际足联世界杯于 2022 年举行。

问：将年份乘以 2

答：2022 乘以 2 等于 4044。

由于聊天历史被注入到提示中，大语言模型可以将第二个问题置于第一个问题的上下文中。

如果你使用 `set_debug(True)` 激活调试模式，你将看到如下所示的提示：

```json
"prompts": [
    "System: You are an AI chatbot having a conversation with a human. Use the following context to understand the human question. Do not include emojis in your answer. \nHuman: When was the last FIFA World Cup held?\nAI: The last FIFA World Cup was held in 2022. \n\nHuman: Multiply the year by 2"
]
```

如你所见，`RunnableWithMessageHistory` 将历史记录注入到了你在提示中放置 `MessagesPlaceholder()` 的位置。

### 显示聊天历史

要显示聊天历史，你需要在 `st.write()` 方法下方添加一个 `for` 循环：

```python
st.write(response.content)

for message in st.session_state["langchain_messages"]:
    if message.type == "human":
        st.write("Question: " + message.content)
    else:
        st.write("Answer: " + message.content)
```

上面的 `for` 循环遍历 `st.session_state["langchain_messages"]` 列表。

我们还检查消息的类型，以便在消息内容前添加“Question”和“Answer”字符串。

现在你应该会看到如下所示的聊天历史：

![9 聊天历史](img/image_rsrc1ZD.jpg)

图 37. 显示的聊天历史

到目前为止做得很好！

### 使用 Streamlit 聊天输入克隆 ChatGPT

既然我们已经为应用程序添加了聊天历史，我们就可以借助 Streamlit 创建一个类似 ChatGPT 的界面。

你需要使用 `chat_input` 而不是 `text_input` 作为文本框，如下所示：

```python
question = st.chat_input("Your Question")
```

接下来，使用 `with st.chat_message()` 方法并传递角色 'user' 来写下问题：

```python
question = st.chat_input("Your Question")

if question:
    with st.chat_message("user"):
        st.markdown(question)
```

然后将 `invoke()` 调用替换为 `stream()`，如下所示：

```python
if question:
    with st.chat_message("user"):
        st.markdown(question)
    response = chain_with_history.stream(
        {"input": question}, config={"configurable": {"session_id": "any"}}
    )
```

在写入响应时，你需要使用 `with st.chat_message()` 并将 'assistant' 角色传递给该方法：

```python
response = chain_with_history.stream(
        {"input": question}, config={"configurable": {"session_id": "any"}}
    )
    with st.chat_message("assistant"):
        st.write_stream(response)
```

最后，你需要在页面标题下方显示聊天历史，如下所示：

```python
st.title("Q & A With AI")

for message in st.session_state["langchain_messages"]:
    role = "user" if message.type == "human" else "assistant"
    with st.chat_message(role):
        st.markdown(message.content)
```

你可以通过检查 `message.type` 的值来确定消息的角色。

再次运行应用程序，你将看到如下所示的输出：

![9 chatgpt 克隆](img/image_rsrc1ZE.jpg)

图 38. 一个更简单的 ChatGPT 克隆

现在你有了一个看起来就像 ChatGPT 的合适 AI 聊天应用程序。太棒了！

### 总结

本章的代码可在书籍源代码的 `09_Chat_History` 文件夹中找到。

在本章中，你学习了如何使用 LangChain 的 `RunnableWithMessageHistory` 类将聊天历史注入到提示中。

添加聊天历史使 AI 能够根据之前的消息将你的问题置于上下文中。

将聊天历史与 Streamlit 用户界面相结合，你可以轻松创建一个类似于 ChatGPT 的应用程序。

第 10 章：AI 代理与工具



AI 智能体是一种能够通过一系列操作来解决任务的思考型软件。它使用大语言模型作为推理引擎来规划和执行操作。

你需要做的就是给智能体一个具体的任务。智能体将处理该任务，确定解决它所需的操作，然后执行这些操作。

智能体还可以使用工具在现实世界中采取行动，例如在互联网上搜索特定信息。

以下是一张帮助你理解智能体概念的示意图：

![10 llm agents](img/image_rsrc1ZF.jpg)

图 39\. 大语言模型智能体示意图

并非所有大语言模型都能创建智能体，因此需要像 GPT-4、Gemini 1.5 Pro 或 Mistral 这样的高级模型。

接下来，我将向你展示如何使用 LangChain 创建一个智能体。

## 创建 AI 智能体

创建一个名为 `react_agent.py` 的新 Python 文件，并导入以下模块：

```python
from decouple import config
from langchain import hub
from langchain.agents import create_react_agent, AgentExecutor
from langchain_community.agent_toolkits.load_tools import load_tools
from langchain_google_genai import ChatGoogleGenerativeAI
```

`config` 和 `ChatGoogleGenerativeAI` 之前已经使用过，但其余的是用于创建 AI 智能体的新模块。

`hub` 模块用于从 LangChain 社区中心检索提示词。你可以访问该中心：[`smith.langchain.com/hub`](https://smith.langchain.com/hub)

LangChain 社区中心是一个开放的提示词集合，你可以在项目中免费使用。

`create_react_agent` 模块创建一个使用 ReAct 提示词的智能体，而 `AgentExecutor` 管理智能体的执行，例如处理输入、生成响应和更新智能体的状态。

`load_tools` 模块用于加载 LangChain 中可用的工具。

接下来，初始化 `llm` 并从中心获取提示词，如下所示：

```python
OPENAI_KEY = config("OPENAI_KEY")
llm = ChatOpenAI(model="gpt-4o", api_key=OPENAI_KEY)
prompt = hub.pull("hwchase17/react")
```

`hub.pull()` 方法从 LangChain 中心的仓库中检索提示词。这里，我们使用用户 "hwchase17" 创建的 "react" 提示词。

如果你想查看该提示词，可以访问 [`smith.langchain.com/hub/hwchase17/react`](https://smith.langchain.com/hub/hwchase17/react)

接下来，加载我们想提供给大语言模型的工具，然后创建智能体执行器对象，如下所示：

```python
tools = load_tools(["wikipedia", "ddg-search", "llm-math"], llm)
agent = create_react_agent(llm, tools, prompt)
agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)
```

我们为智能体提供了三个工具：

1.  `wikipedia` 用于访问和总结维基百科文章
2.  `ddg-search` 用于使用 DuckDuckGo 搜索引擎搜索互联网
3.  `llm-math` 用于计算数学方程式

要正确运行这些工具，你需要使用 `pip` 安装相应的包：

```bash
pip install wikipedia==1.4.0 duckduckgo-search==6.1.2 numexpr==2.10.0
```

`numexpr` 包是 `llm-math` 在后台使用的。

安装完成后，通过添加输入提示并调用 `invoke()` 方法来完成智能体：

```python
question = input("Give me a task: ")
agent_executor.invoke({"input": question})
```

AI 智能体现在就完成了。

你可以使用 Python 运行该智能体，如下所示：

```bash
python react_agent.py
```

现在给智能体一个任务来完成，例如“美国的第一任总统是谁？”

由于在 `AgentExecutor` 中将 `verbose` 参数设置为 `True`，你将看到大语言模型进行的推理过程：

![10 agent running](img/image_rsrc1ZG.jpg)

图 40\. 大语言模型智能体推理与执行操作

智能体在得出最终答案之前会执行多个操作：

![10 agent finish](img/image_rsrc1ZH.jpg)

图 41\. 大语言模型智能体完成任务

现在显示这些输出是因为我们使用了 `verbose` 参数。

你可以通过调用 `stream()` 方法而不是 `invoke()` 来显示智能体采取的步骤，然后检查返回响应中的特定键：

```python
### 关闭 verbose 以避免污染命令行
agent_executor = AgentExecutor(agent=agent, tools=tools)

question = input("Give me a task: ")

### 调用 stream() 而不是 invoke()
response = agent_executor.stream({"input": question})

### 智能体操作
if "actions" in response:
    for action in response["actions"]:
        print(f"Calling Tool: `{action.tool}` with input `{action.tool_input}`")

### 观察结果
elif "steps" in response:
    for step in response["steps"]:
        print(f"Tool Result: `{step.observation}`")

### 最终结果
elif "output" in response:
    print(f'Final Output: {response["output"]}')
else:
    raise ValueError()

print("---")
```

现在，如果你再次运行智能体，将只显示操作、步骤和最终输出。为简洁起见，下面省略了摘要：

```
Give me a task: Who was the first president of America?

Calling Tool: `wikipedia` with input `first president of the United States`
---
Tool Result: `Page: George Washington
Summary: ...
Page: President of the United States
Summary: ...
---
Calling Tool: `wikipedia` with input `first president of the United States`
---
Tool Result: `Page: George Washington
Summary: ...
Page: President of the United States
Summary: ...
---
Final Output: George Washington was the first president of the United States.
---
```

如果你使用另一个模型，如 GPT-4o，你可能会直接得到最终输出：

```
Give me a task: Who was the first president of America?

Final Output: The first president of America was George Washington.
---
```

这是因为大语言模型在其训练数据中已经有了答案，所以它决定直接回答。

### 为智能体添加 Streamlit UI

既然智能体已经运行，你可以添加 Streamlit UI 来改善用户体验。

你只需要添加一个 `chat_input` 来接受任务，然后按如下方式编写问题和答案：

```python
import streamlit as st

### ... 其他代码

agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

st.title("AI Agent")

question = st.chat_input("Give me a task: ")

if question:
    with st.chat_message("user"):
        st.markdown(question)
    with st.chat_message("assistant"):
        for response in agent_executor.stream({"input": question}):
            # 智能体操作
            if "actions" in response:
                for action in response["actions"]:
                    st.write(f"Calling Tool: `{action.tool}` with input `{action.tool_input}`")
            # 观察结果
            elif "steps" in response:
                for step in response["steps"]:
                    st.write(f"Tool Result: `{step.observation}`")
            # 最终结果
            elif "output" in response:
                st.write(f'Final Output: {response["output"]}')
            else:
                raise ValueError()
            st.write("---")
```

因为输出是写在 Streamlit UI 上的，所以在开发过程中打开 `AgentExecutor` 中的 `verbose` 参数是可以的。

使用 Streamlit 运行应用程序：

```bash
streamlit run app.py
```

你现在可以问各种各样的问题，看看大语言模型是否能使用可用的工具。

如果你问“今天伦敦的天气怎么样？”，大语言模型应该使用 DuckDuckGo 搜索来获取伦敦最新的天气信息：

![10 agent search](img/image_rsrc1ZJ.jpg)

图 42\. 大语言模型智能体进行搜索

如果你问一个数学问题，比如“5 的 2 次方，然后乘以 6 加 3 的和”，智能体应该使用 `llm-math` 工具：

![10 agent math](img/image_rsrc1ZK.jpg)

图 43\. 大语言模型智能体进行数学计算

此外，AI 智能体还可以使用多种工具来完成一项任务。

如果你问“《哈利·波特》首次出版是什么时候？将年份加 2”，那么智能体将执行以下步骤：

```
Give me a task: when was Harry Potter first published? Add 2 to the year

Calling Tool: `wikipedia` with input `Harry Potter publication date`
---
Tool Result: `Page: Harry Potter and the Order of the Phoenix
```



摘要：...

页面：《哈利·波特与魔法石》

摘要：...

页面：《哈利·波特与混血王子》

摘要：...

---

调用工具：`Calculator`，输入为 `1997 + 2`

---

工具结果：`答案：1999`

---

最终输出：1999。

在此，智能体使用了维基百科和 LLM 数学工具来完成任务。非常棒！

### 可用 AI 工具列表

AI 智能体只能使用你在创建智能体时添加的工具。

LangChain 中可用的工具列表可以在 `load_tools` 模块中找到。

在 `import load_tools` 这一行，将光标置于 `load_tools` 内的任意位置，然后按 F12。

你也可以使用鼠标，右键单击 `load_tools` 名称，然后从上下文菜单中选择“转到定义”。

在 `load_tools.py` 文件中，搜索 `get_all_tool_names()` 函数，如下所示：

```python
def get_all_tool_names() -> List[str]:
    """Get a list of all possible tool names."""
    return (
        list(_BASE_TOOLS)
        + list(_EXTRA_OPTIONAL_TOOLS)
        + list(_EXTRA_LLM_TOOLS)
        + list(_LLM_TOOLS)
        + list(DANGEROUS_TOOLS)
    )
```

上面的 `*_TOOLS` 常量包含了你可以使用的工具名称。

例如，DuckDuckGo 搜索位于 `_EXTRA_OPTIONAL_TOOLS` 中，如下所示：

![10 个可用工具](img/image_rsrc1ZM.jpg)

图 44. LLM 智能体可用工具

你还可以看到其他工具，如 Google 搜索和 Bing 搜索，但这些工具需要 API 密钥才能运行。

### AI 智能体的类型

目前已有几种类型的 AI 智能体被识别出来，我们创建的这种被称为 ReAct（推理+行动）智能体。

ReAct 智能体是一种通用智能体，还有更专业的智能体，如 XML 智能体和 JSON 智能体。

你可以在 [`python.langchain.com/v0.1/docs/modules/agents/agent_types/`](https://python.langchain.com/v0.1/docs/modules/agents/agent_types/) 阅读更多关于不同智能体类型的信息。

随着 LLM 和 LangChain 的改进，可能会创建新的智能体类型，因此上述定义并非总是适用。

### 总结

本章的代码可在书籍源代码的 `10_Agents_and_Tools` 文件夹中找到。

虽然我们目前的世界还没有自主机器人助手（尚未），但我们已经可以看到 AI 智能体的发展未来可能如何作为 AI 机器人的大脑。

AI 智能体是一项惊人的创新，它展示了机器如何能够提出一系列行动步骤来实现目标。

当你创建一个智能体时，LLM 被用作推理引擎，需要提出逻辑步骤来完成任务。

智能体还可以使用各种工具来行动，例如浏览网页或解数学方程。

使用多个工具的更复杂任务也可以由这些智能体执行。

有时，训练有素的 LLM 可以直接从训练数据中回答，无需使用工具。

## 第 11 章：在 LangChain 中与文档交互

最有趣的 AI 用例之一是“与文档聊天”功能，它使用户能够使用对话式查询与文档进行交互。

通过简单地提问，用户可以快速找到相关信息、总结内容并获得见解，而无需阅读和整理大量文本。

以下是创建“与文档聊天”应用所需过程的说明：

![11 聊天文档流程](img/image_rsrc1ZN.jpg)

图 45. 与文档聊天应用流程

你首先需要将单个文档分割成块，以便文档可以被有效地处理和索引。然后，这些块被转换为向量嵌入。

向量嵌入是数字数组，通过以数字格式捕获各种类型信息（包括文本、图像、音频等）的特征来表示这些信息。

当你提出问题时，LangChain 会将查询转换为向量，然后在文档向量中搜索最相关的匹配项。

然后，LangChain 将用户查询和相关的文本块发送给 LLM，以便 LLM 可以根据给定的输入生成响应。

查找相关文本信息并将其发送给 LLM 的过程也称为检索增强生成，简称 RAG。

使用 LangChain 和 Streamlit，你可以创建一个应用程序，允许你上传文档并就该文档的内容提问。

让我们开始吧。

### 获取文档

你将上传一个文档到应用程序并就其提问。你可以从 `11_Chat_With_Document` 文件夹中获取名为 `ai-discussion.txt` 的文本文件。

该文本文件包含一个虚构的故事，讨论了 AI 对人类的影响。

因为它是虚构的，所以你可以确保 LLM 是从文档中获取答案，而不是从其训练数据中获取。

### 安装 ChromaDB

要创建“与文档聊天”应用，你需要安装一个名为 ChromaDB 的包：

```bash
pip install chromadb == 0.4.18
```

ChromaDB 是我们将用于存储和查询向量数据的向量数据库。

### 构建“与文档聊天”应用

创建一个名为 `rag_prompt.py` 的新 Python 文件，然后按照以下方式导入“与文档聊天”应用所需的包：

```python
from decouple import config
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_core.prompts import ChatPromptTemplate
### 新包：
from langchain_community.document_loaders import TextLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.vectorstores import Chroma
from langchain.chains.combine_documents import create_stuff_documents_chain
from langchain.chains import create_retrieval_chain
```

`OpenAIEmbeddings` 类用于访问 OpenAI 嵌入模型。

`TextLoader` 类用于加载文本文件，而 `RecursiveCharacterTextSplitter` 用于将文本分割成小块，以便 LLM 可以更高效地处理。

`Chroma` 类用于创建向量数据库。`create_retrieval_chain` 检索文档并将其传递给 `create_stuff_documents_chain`，后者将文档传递给 LLM。

导入包后，你可以按照如下方式定义 `llm`：

```python
OPENAI_KEY = config("OPENAI_KEY")
llm = ChatOpenAI(model="gpt-4o", api_key=OPENAI_KEY)
```

定义 `llm` 之后，使用 `TextLoader` 加载文本，并将文档路径传递给 `TextLoader`，如下所示：

```python
loader = TextLoader("./ai-discussion.txt")
documents = loader.load()
```

加载文档列表后，你需要创建文本分割器并将文档分割成块：

```python
text_splitter = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)
chunks = text_splitter.split_documents(documents)
```

要将文档块转换为向量，你需要使用嵌入模型。

OpenAI 提供了一个 API 端点将文档转换为向量，LangChain 提供了 `OpenAIEmbeddings` 类，以便你可以轻松使用此嵌入。

在 `chunks` 变量下方添加以下代码：

```python
embeddings = OpenAIEmbeddings(openai_api_key=OPENAI_KEY)
vector_store = Chroma.from_documents(chunks, embeddings)
retriever = vector_store.as_retriever()
```

`Chroma.from_documents()` 方法将块和嵌入数据发送到 Chroma 数据库。

然后，你需要调用 `as_retriever()` 方法来创建一个检索器对象，该对象接受用户输入并返回文档的相关块。

接下来，你需要创建发送给 LLM 的提示：

```python
system_prompt = (
    "You are an assistant for question-answering tasks. "
    "Use the following pieces of retrieved context to answer "
    "the question. If you don't know the answer, say that you "
    "don't know. Use three sentences maximum and keep the "
    "answer concise."
    "\n\n"
    "{context}"
)

prompt = ChatPromptTemplate.from_messages(
    [
        ("system", system_prompt),
        ("human", "{input}"),
    ]
)
```




创建好提示词后，你需要通过调用 `create_stuff_documents_chain()` 函数来创建一个链，并像这样传入 `llm` 和 `prompt`：

```python
question_answer_chain = create_stuff_documents_chain(llm, prompt)
```

这个 `question_answer_chain` 将负责填充提示词模板并将提示词发送给大语言模型。

接下来，将 `question_answer_chain` 传递给 `create_retrieval_chain()` 函数：

```python
rag_chain = create_retrieval_chain(retriever, question_answer_chain)
```

上面的 `rag_chain` 会将输入传递给 `retriever`，后者会将文档的相关部分返回给链。

然后，链的相关部分和输入会被传递给 `question_answer_chain` 以获得结果。

现在你可以获取用户输入，然后使用该输入运行 `invoke()` 方法：

```python
question = input("Ask Your Question: ")

if question:
    response = rag_chain.invoke({"input": question})
    print(response["answer"])
```

当大语言模型返回答案时，你会将答案打印到命令行。

现在应用程序完成了。你可以使用 Python 从命令行运行它：

```bash
python rag_prompt.py
```

然后提出一个与文档上下文相关的问题。这里有一个例子：

```bash
python3 rag_prompt.py
Ask Your Question: Where does Mr. Thompson work?
Mr. Thompson works as the Chief AI Scientist at VegaTech Inc.
```

如我们所见，大语言模型可以通过分析 LangChain 创建的提示词和我们的输入来回答问题。

### 为应用程序添加 Streamlit 聊天界面

随着应用程序核心功能的完成，我们可以添加一个 Web 界面和聊天记忆来改进应用程序。

让我们先添加 Web 界面。将 Streamlit 导入应用程序，然后在 `rag_chain` 变量下方添加 Streamlit 界面：

```python
import streamlit as st

### ... other code

rag_chain = create_retrieval_chain(retriever, question_answer_chain)

st.title("Chat With Document")

question = st.chat_input("Your Question: ")

if question:
    with st.chat_message("user"):
        st.markdown(question)
    response = rag_chain.invoke({"input": question})
    with st.chat_message("assistant"):
        st.write(response["answer"])
```

现在你可以使用 `streamlit run` 命令运行应用程序。

下一步是为应用程序添加记忆部分。

### 添加聊天记忆以获取上下文

当为 RAG 链添加聊天记忆时，你还需要通过创建一个历史感知检索器来升级 `retriever` 对象。

这个历史感知检索器随后通过分析聊天历史来为你的最新问题提供上下文。

你需要导入 `create_history_aware_retriever` 链，然后如下创建一个 `history_aware_retriever` 对象：

```python
from langchain.chains import create_history_aware_retriever

# ... other code 

retriever = vector_store.as_retriever()

contextualize_system_prompt = """Given a chat history and the latest user question \
which might reference context in the chat history, formulate a standalone question \
which can be understood without the chat history. Do NOT answer the question, \
just reformulate it if needed and otherwise return it as is."""

contextualize_prompt = ChatPromptTemplate.from_messages(
    [
        ("system", contextualize_system_prompt),
        MessagesPlaceholder("chat_history"),
        ("human", "{input}"),
    ]
)

history_aware_retriever = create_history_aware_retriever(
    llm, retriever, contextualize_prompt
)
```

创建 `history_aware_retriever` 对象后，你需要更新 `rag_chain` 以使用该检索器，如下所示：

```python
rag_chain = create_retrieval_chain(history_aware_retriever, question_answer_chain)
```

现在你有了一个更新的 RAG 链，像我们在第 9 章中所做的那样，将该链传递给 `RunnableWithMessageHistory()` 类：

```python
### Add the imports
from langchain_community.chat_message_histories import StreamlitChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory

### ... other code

rag_chain = create_retrieval_chain(history_aware_retriever, question_answer_chain)

history = StreamlitChatMessageHistory()

conversational_rag_chain = RunnableWithMessageHistory(
    rag_chain,
    lambda session_id: history,
    input_messages_key="input",
    history_messages_key="chat_history",
    output_messages_key="answer",
)
```

要向用户显示聊天历史，请像之前一样在 `st.session_state` 中查找消息对象：

```python
st.title("Chat With Document")

for message in st.session_state["langchain_messages"]:
    role = "user" if message.type == "human" else "assistant"
    with st.chat_message(role):
        st.markdown(message.content)
```

作为最后一步，更改应用程序收到问题时调用的链，并为 "session_id" 添加 `config` 参数：

```python
if question:
    with st.chat_message("user"):
        st.markdown(question)
    response = conversational_rag_chain.stream(
        {"input": question}, config={"configurable": {"session_id": "any"}}
    )
    with st.chat_message("assistant"):
        st.write(response["answer"])
```

好的。现在我们有了一个漂亮的界面来与文档交互，并且 AI 能够感知聊天历史。

### 流式传输答案

到目前为止，我们仍然使用 `invoke()` 方法来运行链。让我们尝试流式传输 AI 的答案：

```python
with st.chat_message("user"):
    st.markdown(question)

response = conversational_rag_chain.stream(
    {"input": question}, config={"configurable": {"session_id": "any"}}
)

with st.chat_message("assistant"):
    st.write_stream(response)
```

如果你运行应用程序并向大语言模型传递一个问题，你会注意到响应是一个包含四个键的字典："input"、"chat_history"、"context" 和 "answer"。

![11 stream response](img/image_rsrc1ZP.jpg)

图 46. 来自 RAG 链的流式响应

如果你决定只对 "answer" 键使用 `write_stream()`，你会从 Python 得到一个 `'generator' object is not subscriptable` 的 `TypeError`：

```python
st.write_stream(response["answer"]) # TypeError
```

要只向用户流式传输答案，你需要调用 `pick()` 方法并传入 "answer" 键，如下所示：

```python
answer_chain = conversational_rag_chain.pick("answer")

response = answer_chain.stream(
    {"input": question}, config={"configurable": {"session_id": "any"}}
)
```

`pick()` 方法过滤返回的输出，只返回你作为参数传递的键的内容。

这样，响应对象现在是一个只返回答案的流：

![11 chat output](img/image_rsrc1ZR.jpg)

图 47. 使用 `pick()` 控制 RAG 链响应

### 切换大语言模型

如果你想更改此应用程序使用的大语言模型，你还需要更改用于向量生成的嵌入模型。

对于 Google Gemini，你可以如下导入 `GoogleGenerativeAIEmbeddings` 模型：

```python
from langchain_google_genai import ChatGoogleGenerativeAI, GoogleGenerativeAIEmbeddings

### llm
GOOGLE_GEMINI_KEY = config("GOOGLE_GEMINI_KEY")
llm = ChatGoogleGenerativeAI(
    model="gemini-1.5-pro-latest", google_api_key=GOOGLE_GEMINI_KEY
)

### embeddings
embeddings = GoogleGenerativeAIEmbeddings(
    google_api_key=GOOGLE_GEMINI_KEY, model="models/embedding-001"
)
```

对于 Ollama，你可以使用社区开发的 `OllamaEmbeddings` 类，如下所示：

```python
from langchain_community.chat_models import ChatOllama
from langchain_community.embeddings import OllamaEmbeddings

### llm
llm = ChatOllama(model="mistral")

### embeddings
embeddings = OllamaEmbeddings(model="mistral")
```

确保在实例化 `ChatOllama` 和 `OllamaEmbeddings` 类时使用相同的模型。

### 总结

本章的代码可在书籍源代码的 `11_Chat_With_Document` 文件夹中找到。

在本章中，你学习了如何使用 LangChain 创建一个与文档聊天的应用程序。

使用 RAG 技术，LangChain 可以用于从文档中检索信息，然后将信息传递给大语言模型。

你需要做的第一件事是处理文档并将其转换为块，然后可以使用嵌入模型将其转换为向量。




## 第 12 章：上传不同类型的文档

既然我们已经可以在 LangChain 中加载和交互`.txt`文档了，让我们来改进应用程序，使其也能加载其他文档类型或格式，例如`.docx`和`.pdf`。

要加载不同的文档类型，你需要在 Streamlit 中创建一个文件上传器界面。

在 Streamlit 标题下方，添加如下新代码：

```python
st.title("Ask the Document")

uploaded_file = st.file_uploader("Upload your document: ", type=["pdf", "docx", "txt"])

add_file = st.button("Submit File", on_click=clear_history)

if uploaded_file and add_file:
    process_file(uploaded_file)
```

`st.file_uploader()`方法创建一个文件上传器输入框，然后我们添加一个按钮来提交文件。

当点击提交按钮时，`clear_history()`方法将被执行，因此你需要接下来定义这个方法：

```python
def clear_history():
    if "langchain_messages" in st.session_state:
        del st.session_state["langchain_messages"]
```

在`clear_history()`函数上方，创建一个名为`process_file()`的新函数来处理上传的文件。

这个函数需要检查文档的扩展名以使用正确的加载器：

```python
def process_file(file):
    with st.spinner("File is in process..."):
        data = file.read()
        file_name = os.path.join("./", file.name)
        with open(file_name, "wb") as f:
            f.write(data)
        name, extension = os.path.splitext(file_name)
        if extension == ".pdf":
            from langchain_community.document_loaders import PyPDFLoader
            loader = PyPDFLoader(file_name)
        elif extension == ".docx":
            from langchain_community.document_loaders import Docx2txtLoader
            loader = Docx2txtLoader(file_name)
        elif extension == ".txt":
            from langchain_community.document_loaders import TextLoader
            loader = TextLoader(file_name)
        else:
            st.error("This format is not supported!")
```

LangChain 加载器只是使用 Python 包来加载相应的文档。

你需要安装加载器使用的 PyPDF 和 Docx2txt 包：

```bash
pip install pypdf == 4.2.0 docx2txt == 0.8
```

一旦加载器创建完成，你就可以加载文档并将其分割成块，将块转换为向量，并像之前一样创建链：

```python
docs = loader.load()
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000, chunk_overlap=200
)
chunks = text_splitter.split_documents(docs)
embeddings = OpenAIEmbeddings(openai_api_key=OPENAI_KEY)
vector_store = Chroma.from_documents(chunks, embeddings)
retriever = vector_store.as_retriever()
history_aware_retriever = create_history_aware_retriever(
    llm, retriever, contextualize_prompt
)
rag_chain = create_retrieval_chain(
    history_aware_retriever, question_answer_chain
)
conversational_rag_chain = RunnableWithMessageHistory(
    rag_chain,
    lambda session_id: history,
    input_messages_key="input",
    history_messages_key="chat_history",
    output_messages_key="answer",
)
```

为了使`conversational_rag_chain`在函数外部可用，我们需要通过将其保存在 Streamlit 会话状态中来持久化该对象。

我们还显示一条消息，说明文件已成功上传和嵌入：

```python
st.session_state.crc = conversational_rag_chain
st.success("File uploaded and embedded successfully")
```

当用户提出问题时，你可以检查`st.session_state`中是否有`crc`可用并使用它。

另外，不要忘记调用`crc`链的`pick()`方法来流式传输答案：

```python
if question:
    with st.chat_message("user"):
        st.markdown(question)
    if "crc" in st.session_state:
        crc = st.session_state["crc"]
        answer_chain = crc.pick("answer")
        response = answer_chain.stream(
            {"input": question}, config={"configurable": {"session_id": "any"}}
        )
        with st.chat_message("assistant"):
            st.write_stream(response)
    else:
        st.error("No document is uploaded. Upload your document first")
```

这里，我们还添加了一个 else 语句，以便在尚未上传文档时通知用户。

就是这样。现在你可以上传`.txt`、`.docx`或`.pdf`文档，并就文档内容提出相关问题。

如果你上传其他类型的文档，Python 将显示“不支持的文档格式”错误。干得好！

### 总结

本章的代码可在书籍源代码的`12_Uploading_Different_Document_Types`文件夹中找到。

在本章中，你通过创建一个文件上传界面进一步改进了“与文档聊天”应用程序，然后根据文档类型使用不同的加载器加载文档。

在下一章中，我将向你展示如何与 YouTube 视频聊天。到时见！

## 第 13 章：与 YouTube 视频聊天

既然你已经学会了如何让 AI 与文档交互，让我们继续创建一个“与 YouTube 聊天”的应用程序。

要创建此应用程序，你可以复制第 12 章的完成应用程序，并进行本章所示的更改。

让我们开始吧！

### 添加 YouTube 加载器

“与 YouTube 聊天”应用程序使用 RAG 技术，利用视频的转录数据来增强 LLM。

要获取 YouTube 视频的转录，你需要使用 pip 安装`youtube-transcript-api`包，如下所示：

```bash
pip install youtube-transcript-api==0.6.2
```

LangChain 的 YouTube 加载器使用此 API 来获取视频的转录。

在文件顶部，像这样从 LangChain 导入`YoutubeLoader`类：

```python
from langchain_community.document_loaders import YoutubeLoader
```

在 Streamlit 标题下方，创建一个 Streamlit 文本输入来替换文件上传器，如下所示：

```python
youtube_url = st.text_input("Input YouTube URL")
if youtube_url:
    process_youtube_url(youtube_url)
```

接下来，创建`process_youtube_url()`函数，它将替换`process_file()`函数。

你不需要导入不同的加载器来加载文档，而是可以使用`YoutubeLoader`从 YouTube URL 创建文档，如下所示：

```python
def process_youtube_url(url):
    with st.spinner("Processing YouTube video..."):
        loader = YoutubeLoader.from_youtube_url(url)
        docs = loader.load()
        text_splitter = RecursiveCharacterTextSplitter(
            chunk_size=1000, chunk_overlap=200
        )
        #... 函数的其余部分
        #...
        st.success("Video processed. Ask your questions")
```

`YoutubeLoader.from_youtube_url()`方法将获取 YouTube 视频的转录作为文档，然后你可以使用`text_splitter`对象将其分割成块。

函数的其余代码相同，只是当`rag_chain`创建时，我们显示“视频已处理”的成功消息。

现在使用`streamlit run`运行应用程序，传递 URL，并就 YouTube 视频内容提出相关问题。

例如，我传递了我视频的 URL [`youtu.be/Sr4KeW078P4`](https://youtu.be/Sr4KeW078P4)，该视频解释了 JavaScript Promise 语法：

![13 ask youtube result](img/image_rsrc1ZS.jpg)

图 48. 询问 YouTube 应用程序结果

你可以传递 YouTube 短链接或完整链接。它将如上所示工作。

### 处理转录不存在错误

因为 YouTube 音乐视频没有转录，所以当你给应用程序一个这样的视频时，你会得到一个错误：

```
ValueError: Expected IDs to be a non-empty list, got []
```



此错误发生是因为 `YoutubeLoader` 加载了一个空的文档列表，因此该空列表被传递给了 `Chroma.from_documents()` 方法。

为防止此错误，你需要在进一步处理之前检查 `docs` 变量是否非空：

```python
if docs:
    text_splitter = RecursiveCharacterTextSplitter(
        chunk_size=1000, chunk_overlap=200
    )
    chunks = text_splitter.split_documents(docs)
    # ...
    st.session_state.crc = conversational_rag_chain
    st.success("Video processed. Ask your questions")
else:
    st.error("Video has no transcript. Please try another video")
```

这样，当视频没有字幕时，会显示错误信息，并且 ChromaDB 不会抛出错误：

![13 no transcript](img/image_rsrc1ZT.jpg)

图 49. 未检测到字幕

没有字幕，我们就无法生成向量数据。

### 总结

本章的代码可在书籍源代码的 `13_Chat_With_Youtube` 文件夹中找到。

在本章中，你学习了如何创建一个“与 YouTube 聊天”的应用程序，该程序使用 URL 获取 YouTube 视频字幕，然后将字幕转换为向量，这些向量可用于增强大语言模型的知识。

通过使用 AI，你可以询问长视频的要点或摘要，而无需自己观看视频。

## 第 14 章：使用多模态消息与图像交互

既然我们可以加载不同类型的文档，接下来让我们继续让 AI 理解图像。

### 理解多模态消息

多模态消息是一种使用多种通信模式进行交流的消息。

人类已知的通信模式有：

| 模式 |
| ---- |
| 文本 |
| 图像 |
| 音频 |
| 视频 |

像 GPT-4 和 Gemini Pro 这样的先进模型已经具备视觉能力，这意味着模型可以“看到”图像并回答关于它们的问题。

通过发送多模态消息，我们可以使用 AI 与图像进行交互，例如询问图像中显示了多少人，或者图像中的主要颜色是什么。

接下来，让我们学习如何使用 LangChain 创建这样的应用程序。

### 在 LangChain 中发送多模态消息

要在 LangChain 中发送多模态消息，你只需调整提示模板，并为人类消息传递一个列表而不是字符串。

首先，创建一个名为 `handle_image.py` 的新文件，导入所需的包，并定义要使用的 LLM，如下所示：

```python
from decouple import config
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
import base64

OPENAI_KEY = config("OPENAI_KEY")
llm = ChatOpenAI(model="gpt-4o", api_key=OPENAI_KEY)
```

`base64` 模块将用于以 base64 格式编码图像。

在 `llm` 变量下方编写编码图像的函数：

```python
def encode_image(image_path):
    with open(image_path, "rb") as image_file:
        return base64.b64encode(image_file.read()).decode("utf-8")

image = encode_image("./image-1.jpg")
```

你可以将计算机上的任何图像传递给 `encode_image()` 函数。只需确保它不包含任何敏感数据。

然后，可以将编码后的图像传递给聊天提示模板，如下所示：

```python
prompt = ChatPromptTemplate.from_messages(
    [
        ("system", "You are a helpful assistant that can describe images in detail."),
        (
            "human",
            [
                {"type": "text", "text": "{input}"},
                {
                    "type": "image_url",
                    "image_url": {
                        "url": f"data:image/jpeg;base64,{image}",
                        "detail": "low",
                    },
                },
            ],
        ),
    ]
)
```

在上面的模板中，你可以看到作为人类消息传递了两个消息：用于问题的 "text" 和用于图像的 "image_url"。

我们可以传递一个公共图像 URL，例如 'https://'，但这里我们使用 `data:image` URI，因为我们从计算机上传图像。

在底层，LangChain 会自动将消息转换为多模态消息。

从提示和 `llm` 创建一个链，并向用户请求输入：

```python
chain = prompt | llm
response = chain.invoke({"input": "What do you see on this image?"})
print(response.content)
```

LLM 将处理图像，然后给你适当的答案。

### 添加 UI 和聊天历史记录

既然你可以使用语言模型询问关于图像的问题，让我们通过添加 Web 界面和聊天历史记录来改进应用程序。

一如既往，首先导入添加 Web 界面和历史记录所需的包：

```python
from decouple import config
from langchain_openai import ChatOpenAI
import streamlit as st
### Adding History
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_community.chat_message_histories import StreamlitChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory
import os, base64
```

接下来，你需要实例化 Streamlit 聊天历史记录，并升级链以包含聊天历史记录，类似于第 9 章。

你还需要创建一个 `process_image()` 函数，该函数将编码图像并将其存储在会话状态中：

```python
history = StreamlitChatMessageHistory()
chain = prompt | llm
chain_with_history = RunnableWithMessageHistory(
    chain,
    lambda session_id: history,
    input_messages_key="input",
    history_messages_key="chat_history",
)

def process_image(file):
    with st.spinner("Processing image..."):
        data = file.read()
        file_name = os.path.join("./", file.name)
        with open(file_name, "wb") as f:
            f.write(data)
        image = encode_image(file_name)
        st.session_state.encoded_image = image
        st.success("Image encoded. Ask your questions")
```

下一步是创建一个清除聊天历史记录的函数，然后使用 Streamlit 创建一个文件上传器。

当图像上传时，使用 `process_image()` 函数处理该图像：

```python
def clear_history():
    if "langchain_messages" in st.session_state:
        del st.session_state["langchain_messages"]

st.title("Chat With Image")
uploaded_file = st.file_uploader("Upload your image: ", type=["jpg", "png"])
add_file = st.button("Submit Image", on_click=clear_history)

if uploaded_file and add_file:
    process_image(uploaded_file)
```

图像编码并保存在会话状态后，你只需显示聊天历史记录，创建一个聊天输入，并运行 `chain_with_history.stream()` 方法来流式传输答案。

这部分与之前的应用程序类似：

```python
for message in st.session_state["langchain_messages"]:
    role = "user" if message.type == "human" else "assistant"
    with st.chat_message(role):
        st.markdown(message.content)

question = st.chat_input("Your Question")
if question:
    with st.chat_message("user"):
        st.markdown(question)
    if "encoded_image" in st.session_state:
        image = st.session_state["encoded_image"]
        response = chain_with_history.stream(
            {"input": question, "image": image},
            config={"configurable": {"session_id": "any"}},
        )
        with st.chat_message("assistant"):
            st.write_stream(response)
    else:
        st.error("No image is uploaded. Upload your image first.")
```

当没有图像时，显示错误信息“未上传图像。请先上传您的图像。”

现在使用 `streamlit run` 命令运行应用程序，你就可以询问关于上传图像的问题了。

在下面的示例中，我使用了来自 [`g.codewithnathan.com/lc-image`](https://g.codewithnathan.com/lc-image) 的图像：

![14 chat image](img/image_rsrc1ZU.jpg)

图 50. 与图像聊天结果

尝试询问特定细节，例如图像中可以看到多少人，或者图像中的主要颜色是什么。

### Ollama 多模态消息

如果你想向 Ollama 发送多模态消息，你需要下载一个支持该消息格式的模型，例如 `bakllava` 和 `llava`。



你可以运行命令 `ollama pull bakllava` 将模型下载到你的机器上。请注意，这两个模型都需要 8GB 的内存才能无问题地运行。

要向 Ollama 发送多模态消息，你需要确保 `image_url` 键包含一个字符串值，如下所示：

```json
{
    "type": "image_url",
    "image_url": f"data:image/jpeg;base64,""{image}",
}
```

但话说回来，LangChain 端存在一个 bug，它会将 `image_url` 键转换为一个字典，并在该字典中添加一个 `url` 键。

我已将此问题报告给 LangChain 维护者：[`github.com/langchain-ai/langchain/issues/22460`](https://github.com/langchain-ai/langchain/issues/22460)

你需要打开 `ollama.py` 源代码，并按如下方式更改第 123 行的代码：

```python
if isinstance(content_part.get("image_url")["url"], str):
    image_url_components = content_part["image_url"]["url"].split(",")
```

一旦问题解决，我将更新此部分。

### 总结

本章的代码可在书籍源代码的 `14_Handling_Images` 文件夹中找到。

在本章中，你学习了如何使用 LangChain 向语言模型发送多模态消息。

请注意，并非所有模型都能理解多模态消息。如果你使用 Ollama，你需要使用像 `bakllava` 这样的模型，而不是 `mistral` 或 `gemma`。

如果 LLM 无法理解，它通常会告诉你它无法理解你发送的消息。

## 第 15 章：将 AI 应用部署到生产环境

既然你已经创建了各种 AI 驱动的应用程序，是时候学习如何将其中一个部署到互联网上，以便其他人可以使用它了。

在本章中，我们将学习如何部署使用 Google Gemini 和 OpenAI GPT 的应用程序。

请注意，我们不会探讨如何部署由 Ollama 驱动的应用程序，因为我们需要自托管 Ollama 才能正确运行应用程序。

由于我们使用 Streamlit 创建了应用程序，一种部署方式是在 Streamlit Cloud Community 上启动它。

请记住，由于 Streamlit Cloud Community 是免费的，你的应用程序在不活动时可能会被置于休眠状态以节省服务器资源。

### 在 Streamlit 中创建侧边栏

在部署之前，我们需要对应用程序进行一点小改动。

请注意，你创建的应用程序都使用你自己的 API 密钥来访问 LLM 提供商的 API。

这在生产环境中是不推荐的，因为每次用户使用你的应用程序时，你都会被收费。

与其提供你的 API 密钥供使用，你需要让用户能够添加他们自己的 API 密钥。

这在 Streamlit 中很容易实现，因为你只需要在侧边栏中为 API 密钥创建一个文本输入框。

在我们的应用程序中，在实例化 `llm` 对象之前创建一个侧边栏，如下所示：

```python
st.title("Ask YouTube Video")

with st.sidebar:
    st.title("Add Your API Key First")
    openai_key = st.text_input("OpenAI API Key", type="password")

if not openai_key:
    st.info("Enter your OpenAI API Key to continue")
    st.stop()

llm = ChatOpenAI(model="gpt-4o", api_key=openai_key)
```

在上面的代码中，我们使用 `with st.sidebar` 语法创建了一个侧边栏，然后向侧边栏添加了标题和文本输入元素。

当 `openai_key` 变量为空时，我们运行 `st.info()` 方法向用户显示一条说明，然后调用 `st.stop()` 方法，以便 Streamlit 停止进一步执行你的 Python 代码。

这样，在添加 API 密钥之前，界面的其余部分将不会显示：

![15 default ui](img/image_rsrc1ZV.jpg)

图 51. Streamlit 请求 API 密钥

一旦你添加了 API 密钥，界面的其余部分将显示：

![15 api key added](img/image_rsrc1ZW.jpg)

图 52. 添加 API 密钥后显示的 Streamlit UI

好了，现在你可以删除 `from decouple import config` 这一行，因为它不再需要了。

### 在项目文件夹中添加 requirements.txt 文件

下一步是在项目文件夹中包含一个 `requirements.txt` 文件。

此文件将被 Streamlit 用于安装运行应用程序所需的依赖项。

以下是 `requirements.txt` 文件的内容：

```
langchain == 0.2.1
langchain_community==0.2.1
langchain_core==0.2.3
langchain-openai==0.1.7
streamlit==1.35.0
chromadb==0.4.18
youtube-transcript-api==0.6.2
```

请注意，上面的 `.txt` 文件中也包含了 `langchain_community` 和 `langchain_core` 包。

Streamlit Cloud 使用 `uv` 而不是 `pip` 来安装包，而 `uv` 在安装 `langchain` 时不会自动安装额外的包，因此你需要指定它们。

### 创建 GitHub 仓库

部署 Streamlit 应用程序需要你将代码上传到 GitHub。GitHub 是一个你可以用来托管和共享软件项目的平台。

前往 [`github.com`](https://github.com) 并登录，如果你还没有账户，请注册一个新账户。

从仪表板中，通过点击左侧边栏的 `+ New` 或导航栏右侧的 `+` 号来创建一个新仓库：

![15 github new repository](img/image_rsrc1ZX.jpg)

图 53. 在 GitHub 中创建仓库的两种方式

仓库（或 repo）是用于存储软件项目文件的存储空间。

在“创建仓库”页面中，填写项目的详细信息。唯一必需的详细信息是仓库名称：

![15 lc yt repo](img/image_rsrc1ZY.jpg)

图 54. 创建 GitHub 仓库

如果你希望此项目成为你作品集的一部分，可以将仓库设为公开，或者你可以将其设为私有。

创建新仓库后，你将获得如何将文件推送到仓库的说明。

你需要遵循推送现有仓库的说明：

![15 git push instructions](img/image_rsrc1ZZ.jpg)

图 55. Git 推送说明

现在你需要为你的项目创建一个仓库。在项目文件夹中打开命令行，然后运行 `git init` 命令：

```bash
git init
```

这将把你的项目变成一个本地仓库。通过运行 `git add .` 命令将所有项目文件添加到这个本地仓库中：

```bash
git add .
```

添加到仓库的更改在运行 `git commit` 命令之前不是永久性的。按如下所示提交更改：

```bash
git commit -m 'Ready for Deployment'
```

`-m` 选项用于为提交添加一条消息。通常，你将提交到仓库的更改总结为消息。

现在你需要将这个现有的仓库推送到 GitHub。你可以按照 GitHub 的说明进行操作：

```bash
git remote add origin <URL>
git branch -M main
git push -u origin main
```

在运行 `git push` 命令时，系统可能会要求你输入 GitHub 用户名和密码。

推送完成后，刷新浏览器上的 GitHub 仓库页面，你应该能在那里看到你的项目文件和文件夹。

这意味着我们的应用程序已经被推送（上传）到托管在 GitHub 上的远程仓库。

我们将要部署应用程序的远程服务器可以从这个仓库获取代码。

你可以查看我的 GitHub 仓库：[`github.com/nathansebhastian/langchain-ask-youtube`](https://github.com/nathansebhastian/langchain-ask-youtube)

### 部署到 Streamlit

应用程序现在已准备好部署。有两种方式可以部署到 Streamlit：

1.  从 Streamlit 网站 [`share.streamlit.io`](https://share.streamlit.io)
2.  从本地主机使用 `streamlit run` 命令

我将向你展示第一种方式，然后继续第二种方式。

你需要访问 Streamlit 的 Community Cloud [`share.streamlit.io`](https://share.streamlit.io) 并注册一个账户：

![15 streamlit share page](img/image_rsrc200.jpg)

图 56. Streamlit Share 主页

创建账户后，你将被引导到一个工作区。点击右上角的“Create app”链接：

![15 st create app](img/image_rsrc201.jpg)

图 57. Streamlit “Create app” 链接

然后 Streamlit 会要求连接到 Github。点击“Connect to GitHub”按钮，如下所示：

![15 st connect gh](img/image_rsrc202.jpg)




### Streamlit 连接到 GitHub

然后授权 Streamlit 访问你的 GitHub 仓库。

在下一个屏幕上，选择“我有一个应用”，如下所示：

![15 st gh](img/image_rsrc203.jpg)

### Streamlit 部署现有应用

接下来，你需要在部署页面填写应用的详细信息。

添加你在上一节创建的代码仓库，然后设置分支、主文件路径和应用 URL。

你可以自定义应用 URL 使其更短。请参考我下面的输入：

![15 st deploy page](img/image_rsrc204.jpg)

### Streamlit 部署页面

完成后，点击“部署”，Streamlit 将从 GitHub 获取代码并将其部署到他们的社区云服务器。

完成后，你可以通过生成的 `streamlit.app` URL 访问该应用。

你可以在 [`nsebhastian-lc-ask-youtube.streamlit.app`](https://nsebhastian-lc-ask-youtube.streamlit.app) 查看我的部署。

部署到 Streamlit Cloud 的第二种方法是运行 `streamlit run` 命令在本地主机上运行你的应用，然后点击右上角的“部署”链接：

![15 streamlit run deploy](img/image_rsrc205.jpg)

### Streamlit 从本地主机部署

在那里，选择 Streamlit Cloud Community 进行免费部署：

![15 streamlit cc](img/image_rsrc206.jpg)

### Streamlit 选择 Cloud Community

你将被带到相同的部署页面，前提是你已将项目上传到 GitHub 仓库。完成后点击“部署”按钮。

### 总结

本章的代码更改可以在 [`github.com/nathansebhastian/langchain-ask-youtube`](https://github.com/nathansebhastian/langchain-ask-youtube) 找到，我之前已经链接过了。

你已成功将 Streamlit 应用部署到互联网。现在你可以与所有人分享你的辛勤工作了。干得漂亮！

如你所见，部署一个 AI 驱动的应用与部署一个普通的 Web 应用并没有太大不同。

因为 AI 模型可以通过 HTTP 协议访问，你只需要确保在应用中添加了访问模型的 API 密钥。

你可以要求用户提供他们自己的密钥供其使用，而不是提供你自己的密钥并承担运行模型的费用。

### 总结

恭喜你完成了本书！我们一起学习了许多概念和主题，帮助你学习如何使用 LangChain、Streamlit、GPT、Gemini 和 Ollama 开发 AI 驱动的应用。

你还学习了如何将应用部署到 Streamlit Cloud Community，以便从互联网访问。

我希望你喜欢通过本书学习和探索 LangChain，就像我喜欢写这本书一样。

我想请你帮个小忙。

如果你喜欢这本书，如果你能在亚马逊上留下诚实的评论，我将不胜感激（我会阅读所有收到的评论）

每一条评论都很重要，你的支持意义重大。

再次感谢你的大力支持！

下次见，

Nathan

## 关于作者

Nathan Sebhastian 是一名高级软件开发人员，拥有 8 年以上开发 Web 和移动应用程序的经验。

他热衷于让每个人都能获得技术教育，自 2018 年以来一直在进行在线教学。

## LangChain 编程入门

使用 LangChain、Python、OpenAI/ChatGPT、Google/Gemini 和其他 LLM 开发 AI 应用的分步指南

作者：Nathan Sebhastian

[`codewithnathan.com`](https://codewithnathan.com)

版权所有 © 2024 Nathan Sebhastian

保留所有权利。

未经作者明确书面许可，不得以任何形式或任何方式（电子、机械、影印、录音或其他方式）复制、存储在检索系统中或传播本书的任何部分。


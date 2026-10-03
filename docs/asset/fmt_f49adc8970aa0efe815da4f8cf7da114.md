
## 工具

+ **表格处理**：使用 `pandas DataFrame` 构建的 API 使语言模型能够在表格上执行数据分析和可视化任务。通过连接这些工具，模型可以为用户提供更流畅和自然的处理表格数据体验。

+ **知识图谱**：语言模型可以使用模拟人类查询过程的 API 查询知识图谱，例如查找候选实体或关系、发送 `SPARQL` 查询并检索结果。这些工具有助于基于知识图谱中存储的事实知识回答问题。

+ **搜索引擎**：通过利用 `Bing Search` 等搜索引擎 API，语言模型可以与搜索引擎互动，提取信息并回答实时查询。这些工具增强了模型从网络中收集信息并提供准确响应的能力。

+ **维基百科**：配备维基百科搜索工具的语言模型可以在维基百科页面上搜索特定实体，查找页面内的关键词，或消除具有相似名称的实体。这些工具有助于使用从维基百科检索的内容进行问答任务。

+ **在线购物**：将语言模型与在线购物工具连接起来，使其能够执行搜索商品、加载有关产品的详细信息、选择商品特性、浏览购物页面，并根据特定用户指令做出购买决策等操作。

其他工具包括 AI 绘画，允许语言模型使用 AI 图像生成模型生成图像；3D 模型构建，使语言模型能够使用先进的 3D 渲染引擎创建三维（3D）模型；化学性质，利用像 `PubChem` 这样的 API 解决关于化学性质的科学问题；数据库工具促进对数据库数据的自然语言访问，以执行 `SQL` 查询并检索结果。这些各种工具为语言模型提供了额外的功能和能力，以执行超出文本处理范围的任务。通过通过 API 连接这些工具，语言模型可以增强其在翻译、数学问题解决、基于位置的查询、天气预测、股市分析、幻灯片制作、表格处理和分析、图像生成、文本转语音转换以及许多其他专业任务领域的能力。所有这些工具都可以为我们提供先进的 AI 功能，工具几乎没有限制。我们可以轻松构建自定义工具来扩展 LLMs 的能力，正如我们将在下一章节 3 中看到的那样。使用不同的工具扩展了语言模型的应用范围，并使其能够更有效地处理各种现实世界任务。让我们总结一下！

## 总结

在当今世界，准确理解和处理语言对于开发智能应用程序以及创建个性化和有效的用户体验至关重要。因此，**大型语言模型**（**LLMs**）理想地适用于为应用程序提供这种能力。然而，正如我们在本章中讨论的那样，独立的 **LLMs** 存在其局限性。如果我们用工具补充 **LLMs**，我们可以克服其中一些限制，并大大增强它们的性能，创建 **LLM** 应用程序。这就是 `LangChain` 的作用所在，这是一个旨在为 AI 开发人员建立代理应用程序的框架 - 这些代理由计算实体组成，如 LLMs 和其他可以自主执行某些任务的工具。我们已经讨论了它的重要概念，首先是代理和链条的概念。总之，`LangChain` 是一个有价值的开源框架，旨在简化使用来自 `OpenAI` 和 `Hugging Face` 等提供商和平台的**大型语言模型**（**LLMs**）开发应用程序。这个框架在释放生成式 AI 的力量方面提供了巨大价值。在接下来的章节中，我们将通过构建 **LLM** 应用程序来进一步发展 **LangChain** 的核心原则。通过利用 **LangChain** 的能力，开发人员可以释放 **LLMs** 的全部潜力。在*第三章*，*开始使用 LangChain*中，我们将使用 **Langchain** 实现我们的第一个应用程序！让我们看看你是否记得本章的一些关键要点！

## 问题

请看看是否能回答这些问题。如果你对任何问题不确定，我建议你回到本章的相应部分查看：

1. LLMs 的局限性是什么？
2. 什么是 LLM 应用？
3. 什么是 LangChain，为什么你应该使用它？
4. LangChain 的主要特点是什么？
5. LangChain 中的代理是什么？
6. 什么是行动计划生成？
7. 什么是链？
8. 为什么 LangChain 应用需要记忆？
9. 有哪些可用的工具？
10. LangChain 是如何工作的？

# 三、使用 LangChain 入门

在本章中，我们将首先设置 **LangChain** 和本书所需的库，提供了关于常见依赖管理工具如 **Docker**、**Conda**、**Pip** 和 **Poetry** 的说明。然后我们将介绍可以使用的模型集成，如 **OpenAI** 的 **Chatgpt**，`Huggingface` 和 `Jina AI` 上的模型等。我们将依次介绍、设置和使用几个提供商。我们将获取 API 密钥令牌，然后进行一个简短的实际示例。这将为我们提供更多关于如何有效使用 **LangChain** 的上下文，并介绍使用它的技巧和窍门。作为最后一部分，我们将开发一个 **LangChain** 应用程序，这是一个实际示例，说明了在客户服务的实际业务用例中如何应用 **LangChain**。主要部分包括：

+ 如何设置 **LangChain**？
+ 模型集成
+ 客户服务助手

我们将从在您的计算机上设置 **LangChain** 开始本章。

## 如何设置 LangChain？

在本书中，我们谈论的是 `LangChain`。我们可以通过在终端中简单地输入 `pip install langchain` 来安装 `LangChain`，然而，在本书中，我们还将在几种不同的用例中使用各种其他工具和集成。为了确保所有示例和代码片段按预期工作，并且不仅仅在我的机器上工作，而是对于任何安装此软件的人都能工作，我提供了设置环境的不同方法。设置 Python 环境有各种方法。在这里，我们描述了四种安装相关依赖项的流行方法：`Docker`、`Conda`、`Pip` 和 `Poetry`。如果在安装过程中遇到问题，请参考各自的文档或在本书的 `Github` 存储库上提出问题。这些不同的安装在发布本书时已经经过测试，但是事情可能会发生变化，我们将在线更新 `Github` 自述文件，包括可能出现问题的解决方法。请在本书的存储库中找到一个用于 docker 的 `Dockerfile`，一个用于 pip 的 `requirements.txt`，一个用于 poetry 的 `pyproject.toml` 和一个用于 **Conda** 的 `langchain_ai.yml` 文件：[`github.com/benman1/generative_ai_with_langchain`](https://github.com/benman1/generative_ai_with_langchain) 让我们从 Python 开始设置我们的环境。

### Python 安装

在设置 Python 环境并安装相关依赖项之前，通常应该安装 Python 本身。我假设，大多数购买本书的人都已经安装了 Python，但是，为了确保，让我们来看看。您可以从 `python.org` 下载最新版本适用于您操作系统的版本，或者使用您平台的软件包管理器。让我们看看在 `MacOS` 使用 `Homebrew` 和在 `Ubuntu` 使用 `apt-get`。在 `MacOS` 上，使用 `Homebrew`，我们可以：

```py
brew install python
```

对于 `Ubuntu`，我们可以使用 `apt-get`：

```py
sudo apt-get update
sudo apt-get install python3.10
```

> **提示**：如果您是编程或 Python 的新手，建议在继续 `LangChain` 和本书中的应用之前先参考一些初学者级别的教程。

一个重要的工具，用于交互式地尝试数据处理和模型的是 `Jupyter` 笔记本和 lab。让我们现在来看看这个。

### Jupyter Notebook 和 JupyterLab

`Jupyter Notebook` 和 `JupyterLab` 是用于创建、共享和协作计算文档的开源基于 Web 的交互式环境。它们使用户能够在单个称为笔记本的文档中编写代码、显示可视化效果并包含解释性文本。两者之间的主要区别在于它们的界面和功能。

> **Jupyter Notebook** 的目标是支持像 `Julia`、`Python` 和 `R` 这样的各种编程语言 - 实际上，项目名称是对这三种语言的引用。`Jupyter Notebook` 提供了一个简单的用户界面，允许用户使用线性布局创建、编辑和运行笔记本。它还支持用于额外功能和自定义的扩展。

> **JupyterLab** 是 `Jupyter Notebook` 的增强版本。`JupyterLab` 于 2018 年推出，提供了一个更强大和灵活的环境，用于处理笔记本和其他文件类型。它提供了一个模块化、可扩展和可定制的界面，用户可以在其中并排排列多个窗口（例如笔记本、文本编辑器、终端），从而促进更高效的工作流程。

您可以像这样从终端在计算机上启动笔记本服务器：

```py
jupyter notebook
```

您应该看到您的浏览器打开一个新标签页，显示类似这样的 `Jupyter` 笔记本：

![图 3.1：带有 LangChain 代理的 Jupyter Notebook。](img/genai-lngch-file20.png)

图 3.1：带有 LangChain 代理的 Jupyter Notebook。

或者，我们也可以使用 `JupyterLab`，这是下一代带来显著改进的笔记本服务器。您可以像这样从终端启动 `JupyterLab` 笔记本服务器：

```py
jupyter lab
```

我们应该看到类似这样的东西：

![图 3.2：带有 LangChain 代理的 Jupyter Lab。](img/genai-lngch-file21.png)

图 3.2：带有 LangChain 代理的 Jupyter Lab。

`Jupyter notebook` 或 `JupyterLab` 中的任何一个都将为您提供一个**集成开发环境**（**IDE**），用于处理本书中将介绍的一些代码。安装 Python 和笔记本或实验室后，让我们快速探讨依赖管理工具（**Docker**、**Conda**、**Pip** 和 **Poetry**）之间的区别，并使用它们完全设置我们的环境，以便在 `LangChain` 项目中进行工作！

### 环境管理

在我们探索为在 **LangChain** 中使用生成模型设置 Python 环境的各种方法之前，了解主要依赖管理工具之间的区别是至关重要的：**Docker**、**Conda**、**Pip** 和 **Poetry**。这四个工具在软件开发和部署领域被广泛使用。

> **Docker** 是一个提供操作系统级虚拟化的开源平台，通过容器化自动化应用程序的部署。它在安装了 `Docker` 的任何系统上都可以一致地运行轻量级、可移植的容器内的应用程序。

> **Conda** 是一个跨平台的包管理器，擅长安装和管理来自多个渠道的软件包，不仅限于 Python。主要面向数据科学和机器学习项目，它可以强大地处理复杂的依赖关系树，满足具有大量依赖关系的复杂项目的需求。

> **Pip** 是 Python 最常用的包管理器，允许用户轻松安装和管理第三方库。然而，`Pip` 在处理复杂依赖关系时存在局限性，增加了在安装包时出现依赖冲突的风险。

> **Poetry** 是一个较新的包管理器，结合了 `Pip` 和 `Conda` 的最佳特性。拥有现代直观的界面、强大的依赖解析系统以及支持创建虚拟环境，`Poetry` 提供了额外的功能，如依赖隔离、锁定文件和版本控制。

`Poetry` 和 `Conda` 都简化了虚拟环境管理，而使用 `Pip` 通常涉及使用类似 `virtualenv` 的单独工具。这里推荐使用 `Conda` 进行安装。我们也会为 `Pip` 提供一个 requirements 文件以及 `Poetry` 的说明，但在某些情况下可能需要进行一些调整。我们将依次使用这些不同的工具进行安装。对于所有的说明，请确保您已经下载了本书的存储库（使用 `Github` 用户界面）或在您的计算机上克隆，并且已经切换到项目的根目录。以下是您在 `Github` 上找到下载选项的方法：

![图 3.3：Github 用户界面（UI）中的下载选项。](img/genai-lngch-file22.png)

图 3.3：Github 用户界面（UI）中的下载选项。

如果您是 git 的新手，您可以按下 **Download ZIP**，然后使用您喜欢的工具解压缩存档。或者，使用 git 克隆存储库并切换到项目目录，您可以输入以下命令：

```py
git clone https://github.com/benman1/generative_ai_with_langchain.git
cd generative_ai_with_langchain
```

现在我们在计算机上有了存储库，让我们从 `Docker` 开始吧！

#### Docker

`Docker` 是一个平台，使开发人员能够自动化部署、打包和管理应用程序。`Docker` 使用容器化技术，有助于标准化和隔离环境。使用容器的优势在于它保护您的本地环境免受您在容器内运行的任何 - 可能不安全的 - 代码的影响。缺点是镜像可能需要一些时间来构建，并且可能需要大约 10 千兆字节的存储容量。与其他环境管理工具类似，`Docker` 很有用，因为您可以为项目创建一个可重现的环境。您可以使用 `Docker` 创建一个包含您项目所需的所有库和工具的环境，并与他人共享该环境。要开始使用 `Docker`，请按照以下步骤进行：

1. 在您的计算机上安装 `Docker`。您可以在您的网络浏览器中转到 `Docker` 网站，并按照此处的安装说明进行操作：[`docs.docker.com/get-docker/`](https://docs.docker.com/get-docker/)

2. 在终端中运行以下命令构建 `Docker` 镜像（请注意：您需要在项目根目录中才能正常工作）。

```py
docker build -t langchain_ai
```

这将从 `Docker Hub` 拉取 `continuumio/miniconda3` 镜像，并构建镜像。

3. 使用创建的镜像交互式地启动 `Docker` 容器：

```py
docker run -it langchain_ai
```

这将在容器内启动我们的笔记本。我们应该能够从浏览器中导航到 `Jupyter Notebook`。我们可以在此地址找到它：`http://localhost:8080/` 接下来让我们看看 conda。

#### Conda

`Conda` 允许用户为不同项目管理多个环境。它适用于 Python、R 和其他语言，并通过维护与 Python 库相关的库列表来帮助安装系统库。开始使用 conda 的最佳方法是按照此链接中的说明安装 anaconda 或 miniconda：[`docs.continuum.io/anaconda/install/`](https://docs.continuum.io/anaconda/install/) 虽然 conda 环境占用的磁盘空间比 `Docker` 少，但从 anaconda 开始，完整环境仍然需要大约 2.5 千兆字节。miniconda 设置可能会节省一些磁盘空间。还有一个图形界面可以使用 `conda`，`Anaconda Navigator`，可以安装在 macOS 和 Windows 上，并且可以从终端安装任何依赖项以及 `conda` 工具。让我们继续使用 `conda` 工具并安装本书的依赖项。要创建一个新环境，请执行以下命令：

```py
conda env create --file langchain_ai.yml
```

`Conda` 允许我们创建具有许多不同库的环境，还可以使用不同版本的 Python。我们在本书中一直使用 Python 3.10。通过运行以下命令激活环境：

```py
conda activate langchain_ai
```

这就是全部，我们完成了。我们可以看到这应该是轻松和直接的。您现在可以在环境中启动 `jupyter notebook` 或 `jupyter lab`，例如：

```py
jupyter notebook
```

让我们来看一下 pip，这是 `conda` 的一个替代方案。

#### Pip

`Pip` 是 Python 的默认软件包管理器。它允许您轻松安装和管理第三方库。我们可以安装单个库，还可以维护完整的 Python 库列表。如果它尚未包含在您的 Python 发行版中，请按照 [`pip.pypa.io/`](https://pip.pypa.io/) 上的说明安装 pip。要使用 pip 安装库，请使用以下命令。例如，要安装 `NumPy` 库，您将使用以下命令：

```py
pip install numpy
```

您也可以使用 `pip` 来安装库的特定版本。例如，要安装 `NumPy` 库的 1.0 版本，您将使用以下命令：

```py
pip install numpy==1.0
```

为了设置一个完整的环境，我们可以从一个要求列表开始 - 按照惯例，这个列表在一个名为 `requirements.txt` 的文件中。我已经将这个文件包含在项目的根目录中，列出了所有必要的库。您可以使用以下命令安装所有库：

```py
pip install -r requirements.txt
```

请注意，正如前面提到的，`Pip` 不负责环境。`Virtualenv` 是一个可以帮助维护环境的工具，例如不同版本的库。让我们快速看一下这个：

```py
# create a new environment myenv:
virtualenv myenv
# activate the myenv environment:
source myenv/bin/activate
# install dependencies or run python, for example:
python
# leave the environment again:
deactivate
```

请注意，在 Windows 中，激活命令略有不同 – 您需要运行一个 shell 脚本：

```py
# activate the myenv environment:
myenv\Scripts\activate.bat
```

接下来让我们来看一下 `Poetry`。

#### Poetry

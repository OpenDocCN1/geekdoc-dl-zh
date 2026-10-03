
# 人工智能开发语言与工具概览

## 引言

在人工智能（AI）开发领域，选择合适的编程语言和相应的库至关重要。本章将介绍几种主流编程语言及其在AI开发中的常用库，并重点阐述本书将采用的Python语言及其开发环境。

## 2.1 C/C++ 库

C/C++ 以其高性能著称，常用于对计算效率要求极高的AI应用。以下是一些基于C/C++的著名库：

- Microsoft Cognitive Toolkit (CNTK) (https://docs.microsoft.com/en-us/cognitive-toolkit/)
- MLPACK Library (https://www.mlpack.org/)
- SHARK Library (https://github.com/Shark-ML/Shark)
- OpenNN (https://www.opennn.net/)

## 2.2 Java 库

Java是另一种流行的语言。安卓手机上的所有应用程序都是用Java编写的。要在人工智能开发中使用Java，你可以使用以下库：

- Weka (https://www.cs.waikato.ac.nz/ml/weka/)
- Deeplearning4j (https://deeplearning4j.org/)

## 2.3 C# 库

C#在开发Windows桌面图形用户界面（GUI）程序方面很受欢迎。使用C#，你可以使用以下库：

- Emgu CV (http://www.emgu.com/wiki/index.php/Main_Page)
- ML.NET (https://dotnet.microsoft.com/apps/machinelearning-ai/ml-dotnet)

## 2.4 Python 库与框架

Python可能是当今使用最广泛的编程语言。与C/C++和Java等编译型语言不同，Python是一种解释型编程语言。这意味着你不需要编译Python代码就可以运行它。Python代码是逐行执行的。因此，即使Python代码中存在错误，它也会执行错误之前的行，并仅在错误发生的位置停止。

要在人工智能开发中使用Python，你可以使用许多库，例如`Numpy`、`Pandas`、`Matplotlib`和`NLTK`。你也可以使用许多开源框架，例如以下：

- Scikit-Learn (https://scikit-learn.org/stable/)
- Keras (https://keras.io/)
- Google TensorFlow (https://github.com/tensorflow/tensorflow)
- Facebook's PyTorch (https://pytorch.org/)
- Caffe2 (https://caffe2.ai/)
- Baidu's Paddle (https://github.com/PaddlePaddle/Paddle)

## 第一部分 ■ 简介

### MATLAB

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

### R

R编程语言相对较新，广泛用于统计分析和图形。R是免费软件，由R统计计算基金会支持。它包括用于机器学习、线性回归、时间序列和统计推断的算法。更多详情，请访问此网站：

https://www.r-project.org/

### Julia

Julia编程语言也相对较新，专为高级、高性能、动态编程而设计。Julia非常适合数值分析和计算科学。更多详情，请访问此网站：

https://julialang.org/

### Go

Go编程语言由Robert Griesemer、Rob Pike和Ken Thompson于2007年在Google开发。它类似于C编程语言，旨在构建简单、可靠和高效的软件。Go编程语言的主要吸引力之一是你可以轻松地用它创建可执行文件。更多详情，请访问此网站：

https://golang.org/

### 编程语言趋势

图2.1展示了近年来各种编程语言的有趣趋势。传统上最常见的三种编程语言C/C++、C#和Java的使用率在下降，但仍然突出，而JavaScript和R保持停滞，Python则快速上升，开始超越C/C++、C#和Java。Julia和Go的使用率仍然相对较低。这个网络应用程序是使用Python和Streamlit (https://www.streamlit.io/) 开发的；我们将在本书后面向你展示如何开发此类应用程序。

![](img/0af3630b4fb74ae50fd5239700832216_60_0.png)

**图2.1：** 不同编程语言的流行趋势

（来源：https://share.streamlit.io/jcharis/streamlit-trend-app/main/app.py）

在本书中，我们将只关注Python，仅仅因为它是最流行的人工智能开发编程语言。

## 2.3 Python简介

Python由荷兰程序员Guido van Rossum于1980年代末在荷兰Centrum Wiskunde & Informatica (CWI) 开发。Python被创建为一种通用编程语言，并于1991年首次向公众发布。Van Rossum以1970年代著名的英国喜剧团体Monty Python的名字为Python命名。与MATLAB一样，Python易于使用，你不需要定义变量并担心变量的类型，Python可以自动确定最合适的变量类型。Python也是一种解释型高级编程语言。这与C/C++、Fortran和Java等其他编译型编程语言不同，后者要求你将源代码编译成二进制代码才能执行。使用Python和MATLAB，你的代码是逐行执行的。Python是机器学习和深度学习最流行的编程语言。

要使用Python，你必须首先在计算机上下载并安装Python。有两个主要版本，版本2和版本3。我们建议安装版本3。最新版本是3.9.7，但由于许多在线示例基于较旧版本，我们将在本书中使用Python 3.6.8。我们将依赖Windows操作系统。对于其他操作系统，如Mac和Unix/Linux，请相应调整。

对于Windows，默认安装程序`python-3.6.8.exe`是32位安装程序。除非你使用的是非常旧的计算机，否则你应该选择64位安装程序`python-3.6.8-amd64.exe`。值得注意的是，一些流行的人工智能框架，如`tensorflow`，只支持64位Python。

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

- **Spyder** 是一款免费的跨平台 Python IDE，具有语法高亮和自动补全等功能。它还集成了许多库，如 `Matplotlib`、`Numpy`、`IPython` 和 `Scipy`。它有一个变量资源管理器，类似于 MATLAB 的工作区，允许你查看变量的详细信息。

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

- 当我们谈论 Python 开发环境时，我们不得不提到 **Anaconda**。许多初学者对此感到困惑，但 Anaconda 只是一个用于 Python 和 R 编程语言的科学计算平台。它还旨在简化包管理和部署。它是跨平台的，并附带了一组库，如 `Matplotlib`、`Numpy`、`IPython` 和 `Scipy`，以及一组编辑器/IDE，如 Spyder、Jupyter、VS Code 等。Anaconda 基本上是一个一站式商店；它拥有 Python 开发所需的一切。因此，在许多 Python 教程中，你首先会被要求安装 Anaconda。从 Anaconda 的图形用户界面（如图 2.3 所示），你可以启动所有需要的工具。然而，Anaconda 体积相当大，需要大量的磁盘空间。因此，对于本书来说，它是可选的。

**图 2.3：** Anaconda 用户界面

（来源：https://upload.wikimedia.org/wikipedia/commons/f/f4/Anaconda.Starting_page.png）

> Anaconda 声称是世界上最受欢迎的 Python 发行平台，全球拥有超过 2000 万用户。

https://www.anaconda.com/

我们还需要谈谈 Python 虚拟环境。如果你编写的是简单的 Python 程序，你不需要这个。但如果你编写更复杂的 Python 程序并需要使用第三方软件，你会发现不同的软件使用不同版本的 Python 库和包。例如，一些软件代码适用于 Google TensorFlow 版本 1，而其他代码适用于 Google TensorFlow 版本 2。很快你就会发现自己面临许多版本冲突。解决这个问题的方法是使用 Python 虚拟环境，你可以为每个项目创建一个隔离的 Python 环境，这样你的计算机就可以运行需要不同版本 Python 库的多个项目。你可以使用 Anaconda 和 Virtualenv 创建 Python 虚拟环境。与 Anaconda 相比，Virtualenv 体积小得多且更易于使用。有关如何安装和使用 Python 虚拟环境，请参见附录 D。有关 Virtualenv 的更多详情，请访问此网站：

https://virtualenv.pypa.io/en/latest/

在本书中，我们将主要使用 Python 的 IDLE，以及 Jupyter、Kaggle 和 Google Colab 的混合。

## 2.4 Python入门

本书并非关于Python编程的，这方面已有大量优秀著作。我们无意重复造轮子。但为了内容的完整性，我们将在此提供一个简短的Python入门介绍。

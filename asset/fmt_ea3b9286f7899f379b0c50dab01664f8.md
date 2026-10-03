

# 在 Windows 上安装 OpenCV

> 原文：<https://pyimagesearch.com/2022/04/25/installing-opencv-on-windows/>

在本教程中，您将学习如何在 Windows 上安装 OpenCV。这包括使用预构建的二进制文件进行安装的完整指南。

完成这篇博文后，你就可以自己在 Windows 机器上安装 OpenCV 了。你也可以选择最适合你的方法。

**要了解如何在 Windows 上安装 OpenCV，继续阅读。**

## 在 Windows 上安装 OpenCV

大家好，欢迎来到今天的教程。如果你在这里，我假设你必须有一台 Windows 电脑，或者需要使用一台计算机视觉。首先，让我向你保证你可能产生了怀疑。

**是的**，在 **Windows 机器**上练习深度学习和计算机视觉是**可能的。我们 PyImageSearch 是民主化学习的坚定信仰者。**

你不需要一台昂贵的笔记本电脑来开始使用 OpenCV。

在本教程中，我们将指导您通过各种方法在 Windows 计算机上安装 OpenCV。

### 使用 Pip 安装 OpenCV

使用 `pip` 安装 OpenCV Python 相当容易。然而，在我们开始之前，有一些事情需要记住。

1. 这是一个为 Python 预先构建的 CPU 专用 OpenCV 包。如果您使用的是 GPU 驱动的计算机，则无法遵循这些步骤。
2. 这些是用于安装 OpenCV 的非官方预构建包。它们不是由 OpenCV.org 团队发布的官方 OpenCV 包。
3. 在开始之前，有必要在您的 Windows 机器上安装 Python 和 `pip`。如果您没有安装 Python，请从[这里](https://www.python.org/downloads/)下载并安装最新版本。

完成所有免责声明和先决条件后，让我们开始安装。这里有四个 OpenCV 包，它们可以通过 `pip` 安装在 PyPI 存储库上：

- [**opencv-python**](https://pypi.org/project/opencv-python/)：这个库包含**正好是 OpenCV 库的主要模块**。如果你是 PyImageSearch 阅读器，你不会想安装这个包。
- [**opencv-contrib-python**](https://pypi.org/project/opencv-contrib-python/)：`opencv-contrib-python` 库包含了**主模块和贡献模块**。这是我们建议您安装的库**，因为它包含了所有 OpenCV 功能。**
- [**opencv-python-headless**](https://pypi.org/project/opencv-python-headless/)：与 `opencv-python` 相同，但没有 GUI 功能。对无头系统有用。
- [**opencv-contrib-python-headless**](https://pypi.org/project/opencv-contrib-python-headless/)：与 `opencv-contrib-python` 相同，但没有 GUI 功能。对无头系统有用。

你不想同时安装 `opencv-python` 和 `opencv-contrib-python`。挑一个吧。

**第一步：**确保你已经安装了 Python 和 `pip`。`pip` 版本 19.3 是支持的最低版本。这意味着需要版本高于 19.3 的 `pip`。

要检查 `pip` 版本，打开您的命令提示符并键入：

```py
$ pip -V
```

这将让您知道您正在使用的 `pip` 版本。要将 `pip` 升级到最新版本类型：

```py
$ pip install --upgrade pip
```

**第二步（可选）：**创建一个虚拟环境，在那里安装 OpenCV。用 Python 创建虚拟环境是一个非常好的实践，我们强烈推荐它。你可以开发多个项目，而不用担心你的库会互相碰撞。这可以通过 `virtualenv` 和 `virtualenvwrapper` 以及 Anaconda 来实现。在本教程中，我们将使用 `virtualenv` 和 `virtualenvwrapper`。

```py
$ pip install virtualenv virtualenvwrapper
$ pip install virtualenvwrapper-win
```

您将看到一些设置了 `virtualenvwrapper` 的终端输出。您现在可以访问新的终端命令：

- 用 `mkvirtualenv` 创造一个环境。
- 用 `workon` 激活环境（或切换到不同的环境）。
- 使用 `deactivate` 停用环境。
- 用 `rmvirtualenv` 删除一个环境。

[阅读文档](https://virtualenvwrapper.readthedocs.io/en/latest/)以熟悉命令。

接下来，创建一个名为 `cv`（您可以随意命名）的虚拟环境来安装 OpenCV。

```py
$ mkvirtualenv cv -p python3
```

使用以下选项切换到此环境：

```py
$ workon cv
```

**第三步：**万事俱备，我们终于开始在你的 Windows 系统上安装 OpenCV 了。

```py
$ pip install opencv-contrib-python
```

要检查 OpenCV 是否安装正确，请打开一个新的命令提示符，并使用以下命令输入 Python shell：

```py
$ python

>> import cv2
>> print(cv2.__version__)
```

仅此而已。OpenCV 已成功安装在您的 Windows 计算机上。您已经准备好开始您的计算机视觉之旅。

我们建议您浏览一下我们关于 OpenCV 基础的[教程，以熟悉这个主题。](https://pyimagesearch.com/category/opencv/)

### 在配置开发环境时遇到了问题？

说了这么多，你是：

- 时间紧迫？
- 了解你雇主的行政锁定系统？
- 想要跳过与命令行、包管理器和虚拟环境斗争的麻烦吗？
- **准备好在您的 Windows、macOS 或 Linux 系统上运行代码**？

那今天就加入 [PyImageSearch 大学](https://pyimagesearch.com/pyimagesearch-university/)吧！

**获得本教程的 Jupyter 笔记本和其他 PyImageSearch 指南，这些指南是** ***预先配置的*** **，可以在您的网络浏览器中运行在 Google Colab 的生态系统上！**无需安装。

最棒的是，这些 Jupyter 笔记本可以在 Windows、macOS 和 Linux 上运行！

## 汇总

在本教程中，我们学习了如何从预构建的二进制文件中安装 OpenCV。我们还学习了要安装哪个包，以及如何创建一个虚拟环境来处理这个包。出于使用 Python 学习计算机视觉的所有目的，我们强烈建议使用预构建的二进制文件安装 `opencv-contrib-python`。

如果你想开始你的计算机视觉开发之旅，请查看我们在 OpenCV 上的[教程。](https://pyimagesearch.com/category/opencv/)

快乐学习🙂

### 参考文献

1. PyImageSearch: [Pip 安装 OpenCV 指南](https://pyimagesearch.com/2018/09/19/pip-install-opencv/)
2. Adam Hacks: [在 Windows 上安装 OpenCV](https://www.youtube.com/watch?v=x5EWlNQ6z5w)
3. PyPi: [Pip 安装 OpenCV](https://pypi.org/project/opencv-python/)

### 引用信息

**Raha，R.** “在 Windows 上安装 OpenCV”， *PyImageSearch* ，D. Chakraborty，P. Chugh，A. R. Gosthipaty，S. Huot，K. Kidriavsteva，A. Thanki，2022，[https://pyimg.co/b3q05](https://pyimg.co/b3q05)

```py
@incollection{Raha_2022_Installing-OpenCV-Windows,
  author = {Ritwik Raha},
  title = {Installing {OpenCV} on {W}indows},
  Booktitle = {PyImageSearch},
  editor = {Devjyoti Chakraborty and Puneet Chugh and Aritra Roy Gosthipaty and Susan Huot and Kseniia Kidriavsteva and and Abhishek Thanki},
  year = {2022},
  note = {https://pyimg.co/b3q05},
}
```


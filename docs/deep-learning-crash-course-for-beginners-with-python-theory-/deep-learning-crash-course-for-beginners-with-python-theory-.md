# Python 深度学习速成课 初学者指南：使用 TensorFlow 2.0 分步讲解理论与应用 附大量练习与实践项目






















## 第7章：自然语言处理的深度学习

### 7.1. 引言
- 7.1.1. *自然语言处理的应用*
- 7.1.2. *自然语言处理中的预处理任务*
- 7.1.3. *使用深度学习构建自然语言处理应用的步骤*

### 7.2. *深度学习的词嵌入*

### 7.3. *使用深度神经网络进行情感分析*

### 7.4. *使用卷积神经网络进行情感分析*

练习 7.1

练习 7.2

## 第8章：使用自编码器进行无监督学习

### 8.1. *什么是自编码器*
- 8.1.1. *自编码器的特性*
- 8.1.2. *自编码器的应用*

### 8.2. *用于图像压缩与重建的自编码器*

### 8.3. *用于异常检测的自编码器*

练习 8.1

练习 8.2

# 练习解答

- 练习 2.1
- 练习 2.2
- 练习 3.1
- 练习 3.2
- 练习 4.1
- 练习 4.2
- 练习 5.1
- 练习 5.2
- 练习 6.1
- 练习 6.2
- 练习 7.1
- 练习 7.2
- 练习 8.1
- 练习 8.2

# 前言

## 本书方法

本书遵循简单明了的方法，共分为八个章节。第1章提供了深度学习的快速入门，并解释了为实现本书中各种深度学习算法所需软件的安装步骤。同时，第1章包含了Python的速成课程。第2章解释了逻辑回归和线性回归，这是深度学习的先决条件。

第3章从头开始解释如何用Python构建神经网络。第4章介绍了TensorFlow Keras库。你将在第4章使用TensorFlow Keras库开发神经网络。第5章详细解释了卷积神经网络，而第6章则解释了如何使用循环神经网络来解决不同类型的序列问题。第7章简要介绍了自然语言处理与深度学习。第8章介绍了自编码器，这是一种无监督深度学习技术。

在每一章中，都从理论上解释了不同类型的深度学习技术，并辅以实践示例。每章还包含练习题，供学生评估对所学概念的理解程度。每一章的Python笔记本代码都在资源文件中提供。建议不要直接复制代码，而是自己动手编写代码；如果出现错误，可以将你的代码与相应的Python笔记本进行对比，找出并纠正错误。本书中使用的数据集要么在运行时自动下载，要么可在 *Resources/Datasets* 文件夹中找到。

## 数据科学与深度学习

数据科学和深度学习是两个不同但相互关联的概念。数据科学指的是提取和探索数据以发现可用于不同层面决策的模式的科学。深度学习是使用数据来训练算法的过程，这些算法可用于执行不同类型的分类、回归和聚类任务。

本书专注于深度学习，并解释了如何使用Python的TensorFlow Keras库，通过各种深度学习算法来执行不同类型的深度学习任务。建议您仅将本书用于深度学习目的，而非数据科学。若想了解深度学习在数据科学中的应用，请将本书与专门的数据科学书籍结合阅读。

## 本书适合谁？

本书使用Python的TensorFlow Keras库来解释不同的深度学习技术。本书主要面向深度学习的绝对初学者。虽然具备Python编程语言和特征工程的背景知识有助于加快学习速度，但本书第一章包含了Python编程语言的速成课程。因此，高效使用本书的唯一先决条件是拥有一台可联网的计算机，以及线性代数和微积分的基本知识。所有的代码和数据集均已提供。然而，要下载数据准备库，您将需要互联网连接。

## 如何使用本书？

正如我之前所说，本书中教授的深度学习技术和概念被分为多个章节。为了最大限度地利用本书，我建议您首先熟悉Python编程语言，特别是面向对象编程的概念。为此，您可以参加本书第一章的Python速成课程。同时，请尝试按顺序阅读本书的章节，因为后续章节教授的概念是基于前面章节的。在每一章中，请首先尝试理解不同类型深度学习技术背后的理论概念，然后再尝试执行示例代码。我再次强调，与其复制粘贴代码，不如自己动手编写代码；如果遇到任何错误，您可以将代码与本书提供的源代码以及资源文件夹中的Python笔记本进行对比。最后，请尝试回答每章末尾练习题中的问题。练习题的答案已在书末给出。

# 关于作者

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_17_0.png)

M. 乌斯曼·马利克（M. Usman Malik）拥有法国诺曼底大学计算机科学博士学位，主要研究领域是人工智能和机器学习。穆罕默德·乌斯曼·马利克在数据科学领域拥有超过五年的行业经验，曾与私营和公共部门组织合作。业余时间，他喜欢听音乐和打斯诺克。

## 下载彩色图片

我们请您在此处下载包含本书中使用的截图/图表彩色图片的PDF文件：

https://www.aispublishing.net/book-deep-learning

## 与我们联系

我们始终欢迎读者的反馈。

有关一般性反馈，请发送电子邮件至 contact@aispublishing.net，并在主题行中注明书名。

尽管我们已采取格外措施确保内容的准确性，但错误仍有可能发生。如果您在本书中发现错误，请尽早告知我们，我们将不胜感激。

如果您有兴趣成为AI Publishing的作者，并且您在某个主题上有专长，且有兴趣撰写或参与贡献一本书，请发送电子邮件至 author@aispublishing.net。

# 1

## 引言

### 1.1. 什么是深度学习？

随着海量数据的可用，越来越多的研究人员和行业专业人士正在寻找利用这些数据进行研究和获取商业利益的方法。机器学习和深度学习研究人员可能是海量数据和高性能计算硬件可用性的最大受益者。

“深度学习”一词经常与“神经网络”互换使用。事实上，深度学习涉及使用深度连接的神经网络来训练监督学习和无监督学习。尽管神经网络自20世纪50年代就已存在，但高性能计算硬件的缺乏阻碍了机器学习领域的研发进程。直到2010年之后，深度学习算法才得以普及。

深度学习应用现已应用于生活的方方面面。从Alexa到Siri，从自动驾驶汽车到家用助手机器人，几乎所有最新技术都涉及某种形式的人工智能。完成本书学习后，您也将具备足够的知识来开发非常简单的深度学习应用。

在本章中，您将了解如何设置运行各种深度学习所需的Python环境。本章还包含面向Python绝对初学者的Python速成课程。最后，概述了与深度学习相关的不同库。

### 1.2. 环境设置

1.2.1. Windows 设置



现在是时候使用集成开发环境（IDE）在Windows系统上安装Python了。事实上，在本书中，从安装Python到编写多线程代码，我们都将使用Anaconda。那么，让我们开始安装吧。

本节将说明如何在Windows系统上下载和安装Anaconda。

请按照以下步骤下载并安装Anaconda。

1.  在浏览器中打开以下网址。
    https://www.anaconda.com/distribution/

2.  浏览器将带您进入以下网页。选择最新版本的Python（撰写本书时为3.7版）。现在，点击*下载*按钮下载可执行文件。根据网速快慢，文件将在2-3分钟内下载完成。

3.  下载完成后运行可执行文件。您很可能在下载文件夹中找到该下载文件。文件名应类似于："Anaconda3-5.1.0-Windows-x86_64."。运行文件时，安装向导将打开，如下图所示。点击*下一步*按钮。

    ![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_21_0.png)

    ![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_22_0.png)

4.  现在，在*许可协议*对话框上点击*我同意*，如下所示。

    ![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_23_0.png)

5.  在*选择安装类型*对话框中，勾选*仅为我安装*单选按钮。点击*下一步*继续。

    ![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_24_0.png)

6.  现在，将显示*选择安装位置*对话框。您可以更改所需的位置，但建议使用默认位置。安装文件夹应至少为Anaconda提供GB的可用空间。点击*下一步*按钮。

    ![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_25_0.png)

7.  在*高级安装选项*对话框中，选择第二个选项，*将Anaconda注册为我的默认Python 3.7*。点击*安装*按钮。安装开始。然而，这可能需要一些时间才能完成。

    Anaconda3 5.1.0 (64-bit) 安装程序

    ## 高级安装选项

    自定义Anaconda与Windows的集成方式

    ANAICONDA

    高级选项

    将Anaconda添加到我的PATH环境变量

    不推荐。改为使用Windows开始菜单打开Anaconda，并选择"Anaconda (64-bit)"。此"添加到PATH"选项会使Anaconda在已安装软件之前被找到，但可能导致问题，需要您卸载并重新安装Anaconda。

    将Anaconda注册为我的默认Python 3.6

    这将允许其他程序（例如Python Tools for Visual Studio、PyCharm、Wing IDE、PyDev和MSI二进制包）自动检测Anaconda作为系统上的主要Python 3.6。

    Anaconda, Inc.

    < 返回

    安装

    取消

8.  安装完成后，点击下一步。

    ![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_27_0.png)

9.  在Microsoft Visual Studio Code安装对话框中，点击跳过。

    ![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_28_0.png)

10. 您已成功在Windows系统上安装Anaconda。做得很好。下一步是取消勾选对话框上的两个复选框。现在，点击该按钮。

    ![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_29_0.png)

## 1.2.2. Mac设置

Anaconda在Mac上的安装过程几乎相同。图形界面可能有所不同，但您将遵循与Windows相同的步骤。唯一的区别是您必须下载与Mac操作系统兼容的可执行文件。

本节将说明如何在Mac上下载和安装Anaconda。

请按照以下步骤下载并安装Anaconda。

1.  在浏览器中打开以下网址。
    https://www.anaconda.com/distribution/

2.  浏览器将带您进入以下网页。选择适用于Mac的最新版本的Python（撰写本书时为3.7版）。现在，点击*下载*按钮下载可执行文件。根据网速快慢，文件将在2-3分钟内下载完成。

    # Anaconda 2019.07 for macOS 安装程序

    ![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_30_0.png)

3.  下载完成后运行可执行文件。您很可能在下载文件夹中找到该下载文件。文件名应类似于"Anaconda3-5.1.0-Windows-x86_64."。运行文件时，安装向导将打开，如下图所示。点击*继续*按钮。

    ![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_30_1.png)

4.  现在，在*欢迎使用Anaconda 3安装程序*窗口上点击*继续*，如下所示。

    ![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_31_0.png)

5.  *重要信息*对话框将弹出。只需点击*继续*，即可进入默认版本，即Anaconda 3。

6.  在*软件许可协议*对话框上点击*继续*。

7.  必须阅读许可协议并点击同意按钮，然后才能再次点击继续按钮。

    ![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_33_0.png)

8.  在下一个窗口上，只需点击安装。

    ![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_34_0.png)

    系统会提示您输入密码。使用您登录Mac电脑时使用的相同密码。现在，点击*安装软件*。

    # 正在安装Anaconda3

    - 简介
    - 阅读我
    - 许可协议
    - 目的地选择
    - 安装类型
    - 安装
    - Microsoft VSCode
    - 摘要

    正在准备安装...

    ![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_35_0.png)

    安装程序正在尝试安装新软件。

    请输入密码以允许此操作。

    | 用户名: | Michael Galarnyk |
    |---|---|
    | 密码: |  |

9.  在下一个窗口上，点击*继续*。此时，您还可以选择安装Microsoft VSCode。

    ![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_36_0.png)

    下一个屏幕将显示安装已成功完成的消息。点击*关闭*以关闭安装程序。

    ![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_37_0.png)

    好了。您已成功在Mac电脑上安装Anaconda。现在，您可以在Jupyter和Spyder中编写Python代码，方式与在Windows中编写相同。

## 1.2.3. Linux设置

我们使用了Python的图形安装程序在Windows和Mac上进行安装。但是，我们将在Ubuntu或Linux上使用命令行来安装Python。Linux也更节省资源，并且软件安装尤其容易。

请按照以下步骤在Linux（Ubuntu发行版）上安装Anaconda。

1.  前往以下链接，从最新可用版本复制安装程序bash脚本。
    [https://www.anaconda.com/distribution/](https://www.anaconda.com/distribution/)

    ![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_38_0.png)

2.  第二步是下载安装程序bash脚本。登录您的Linux计算机并打开终端。现在，转到 /tmp 目录，并使用curl下载您从Anaconda主页下载的bash脚本。

    ```
    $ cd /tmp
    $ curl –o https://repo.anaconda.com/archive/Anaconda3-5.2.0-Linux-x86_64.sh
    ```

3.  您还应通过SHA-256校验和使用加密哈希验证来验证安装程序的完整性。

    ```
    $ sha256sum Anaconda3-5.2.0-Linux-x86_64.sh
    ```

    您将得到以下输出。

    ```
    09f53738b0cd3bb96f5b1bac488e5528df9906be2480fe61df40e0e0d19e3d48 Anaconda3-5.2.0-Linux-x86_64.sh
    ```

4.  第四步是运行Anaconda脚本，如下图所示。

    ```
    $ bash Anaconda3-5.2.0-Linux-x86_64.sh
    ```

    命令行将产生以下输出。您将被要求查看许可协议。一直按*Enter*键直到末尾。

    ```
    输出
    欢迎使用Anaconda3 5.2.0
    为继续安装过程，请查看许可协议。
    ```

    ```
    请按Enter键继续
    >>>
    ...
    您是否同意许可协议条款？[yes|No]
    ```

    当您到达许可协议底部时，输入Yes。

5.  同意许可协议后，安装程序将提示您选择安装位置。只需按*Enter*键选择默认位置。如果您愿意，可以指定其他位置。

    ```
    输出
    Anaconda3 现在将安装在此位置：
    /home/tola/anaconda3

    - 按 ENTER 键确认位置
    - 按 CTRL-C 键中止安装
    - 或在下方指定其他位置

    [/home/tola/anaconda3] >>>
    ```

    一旦您按*Enter*键，安装将继续。同样，您需要耐心等待，因为安装过程需要一些时间才能完成。

6.  安装完成后，您将收到以下结果。如果您想使用conda命令，请输入*Yes*。

    ```
    输出
    ...
    安装完成。
    您是否希望安装程序将Anaconda3安装位置添加到您的 /home/tola/.bashrc 路径中？
    [yes|no] [no]>>>
    ```

    此时，您还可以选择下载Visual Studio Code。输入*yes*或*no*分别表示安装或拒绝。

7.  使用以下命令激活您全新安装的Anaconda。

    ```
    $ source ~/.bashrc
    ```

8.  您还可以使用conda命令来测试安装。

    ```
    $ conda list
    ```

    恭喜。您已成功在Linux系统上安装了Anaconda。



## 1.2.4. 使用 Google Colab 云环境

除了 Anaconda 等本地 Python 环境外，您还可以在 Google Colab 上运行深度学习应用，这是 Google 提供的具有 GPU 支持的深度学习平台。本书中的所有代码都已在 Google Colab 上运行。因此，我建议您也使用 Google Colab。

要通过 Google Colab 运行深度学习应用，您只需要一个 Google/Gmail 账户。拥有 Google/Gmail 账户后，您只需访问：

[https://colab.research.google.com/](https://colab.research.google.com/)

接下来，点击“文件 -> 新建笔记本”，如下图所示。

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_40_0.png)

然后，要使用 GPU 运行代码，请从顶部菜单中选择“运行时 -> 更改运行时类型”，如下图所示：

| 运行时 | 工具 | 帮助 | 上次编辑时间 |
| :--- | :--- | :--- | :--- |
| 全部运行 | | | Ctrl+F9 |
| 运行当前之前 | | | Ctrl+F8 |
| 运行当前单元格 | | | Ctrl+Enter |
| 运行选中部分 | | | Ctrl+Shift+Enter |
| 运行当前之后 | | | Ctrl+F10 |
| 中断执行 | | | Ctrl+M I |
| 重启运行时... | | | Ctrl+M . |
| 重启并运行所有... | | | |
| 恢复出厂设置运行时 | | | |
| 更改运行时类型 | | | |
| 管理会话 | | | |
| 查看运行时日志 | | | |

您应该会看到以下窗口。在此处从下拉列表中选择“GPU”，然后点击 *保存* 按钮。

## 笔记本设置

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_42_0.png)

为确保您运行的是最新版本的 TensorFlow，请在 Google Colab 笔记本单元格中执行以下脚本。此脚本将更新您的 TensorFlow 版本。

```
pip install --upgrade tensorflow
```

要检查是否确实运行的是 TensorFlow 版本 > 2.0，请执行以下脚本。

```
import tensorflow as tf
print(tf.__version__)
```

使用 Google Cloud，您可以从 Google 云盘导入数据集。执行以下脚本，并点击出现的链接，如下所示：

```
from google.colab import drive
drive.mount('/gdrive')
```

在浏览器中访问此 URL：[https://accounts.google.com/o/oauth2/auth](https://accounts.google.com/o/oauth2/auth)

输入您的授权码：

系统将提示您允许 Google Colab 访问您的 Google 云盘。点击 *允许* 按钮，如下所示：

使用 Google 登录

## Google Drive File Stream 想要访问您的 Google 帐户

engr.m.usmanmalik@gmail.com

这将允许 **Google Drive File Stream**：

1.  查看、编辑、创建和删除您所有的 Google 云端硬盘文件
2.  查看您 Google 相册中的照片、视频和相册
3.  查看 Google 人员信息，例如个人资料和联系人
4.  查看、编辑、创建和删除您的任何 Google 云端硬盘文档

**请确保您信任 Google Drive File Stream**
您可能会与此网站或应用共享敏感信息。请查看其[服务条款](https://www.google.com)和[隐私政策](https://www.google.com)以了解 Google Drive File Stream 将如何处理您的数据。您可以随时在 [Google 帐号](https://www.google.com)中查看或移除访问权限。
[了解相关风险](https://www.google.com)

取消

允许

您将看到一个链接出现，如下图所示（此处链接已打码）。

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_45_0.png)

请复制此代码，切换到您的应用程序并粘贴到那里：
cIjijqzw

复制此链接。将其粘贴到 Google Colab 单元格中的字段中，如下所示：

```
from google.colab import drive
drive.mount('/gdrive')

Go to this URL in a browser: https://accounts.google.com/o/oauth2/auth

Enter your authorization code:
_____________
```

## 1.3. Python 速成课程

如果您熟悉 Python 编程语言的基础概念，可以跳过本节。对于 Python 的绝对初学者，本节提供了 Python 一些最基本概念的简要概述。Python 是一种非常庞大的编程语言，本节绝不能替代完整的 Python 书籍。但是，如果您想了解 Python 中各种操作和命令是如何执行的，欢迎您继续阅读本节的其余部分。

### 1.3.1. 编写您的第一个程序

Python 在您计算机上的安装已完成。您已通过 Anaconda 建立了一个独特的环境。现在，是时候编写您的第一个程序了，即 "Hello World"！

要在 Anaconda 中编写程序，您必须启动 Anaconda Navigator。在 Windows 搜索框中搜索 Anaconda Navigator。现在，点击 Anaconda Navigator 应用程序图标，如下图所示。

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_46_0.png)

点击应用程序后，Anaconda 的仪表板将打开。仪表板为您提供了多种编写代码的工具。我们将使用 *Jupyter Notebook*，这是这些工具中最流行的一种，在本书中用于编写和解释代码。

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_47_0.png)

Jupyter Notebook 位于仪表板顶部向下第二个位置。即使没有互联网访问权限，您也可以使用 Jupyter Notebook，因为它直接在您的默认浏览器中运行。打开 Jupyter Notebook 的另一种方法是在 Windows 搜索栏中输入 *Jupyter Notebook*。随后，点击 Jupyter Notebook 应用程序。该应用程序将在您浏览器的新标签页中打开。

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_48_0.png)

Jupyter Notebook 自身仪表板的右上角有一个 *新建* 按钮，您需要点击它来打开一个新文档。将出现一个包含多个选项的下拉菜单。点击 *Python 3*。

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_48_1.png)

一个新的 Python 笔记本将出现，供您编写程序。它看起来如下所示。

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_49_0.png)

如上图所示，Jupyter Notebook 由单元格组成，这使得其布局非常简单明了。您将在这些单元格内编写代码。让我们在 Jupyter Notebook 中编写我们的第一个 Python 程序。

### 1.3.1. 编写您的第一个程序

```
In [1]: print("Welcome to Data Visualization with Python")

Welcome to Data Visualization with Python
```

上述脚本基本上使用 **print()** 方法在输出中打印一个字符串值。**print()** 方法用于在控制台上打印传递给它的任何字符串。如果您看到以下输出，则表示您已成功运行了第一个 Python 程序。

**输出：**

Welcome to Data Visualization with Python

现在让我们从变量和数据类型开始，探索一些其他重要的 Python 概念。

## 要求 – Anaconda、Jupyter 和 Matplotlib

- 本书中的所有脚本都已通过 Jupyter notebook 执行。因此，您应该已安装 Jupyter notebook。
- 不用说，我们将使用 Matplotlib 库。
- 在本章之前，还应安装 Numpy 和 Pandas 库。

## 动手实践 – 源代码

本章所有脚本的所有 IPython notebook 源代码都可以在 Resources/Chapter 1.ipynb 中找到。我建议您自己编写本章中的所有代码，看看是否能得到与本章中提到的相同输出。

### 1.3.2. Python 变量和数据类型

编程语言中的数据类型是指该语言能够处理的数据类型。以下是 Python 支持的主要数据类型。

- a. 字符串
- b. 整数
- c. 浮点数
- d. 布尔值
- e. 列表
- f. 元组
- g. 字典

变量是存储实际数据的内存地址的别名。可以通过变量名访问和更新存储在内存地址中的数据或值。与 C++、Java 和 C# 等其他编程语言不同，Python 是动态类型的，这意味着您在创建变量时不必定义数据类型。相反，数据类型是在运行时评估的。

以下示例演示了如何创建不同的数据类型以及如何将它们存储在相应的变量中。该脚本还通过 **type()** 函数打印变量的类型。

**脚本 2：**

```
# A string Variable
first_name = "Joseph"
```



print(type(first_name))

# 一个整数变量
age = 20
print(type(age))

# 一个浮点数变量
weight = 70.35
print(type(weight))

# 一个布尔变量
married = False
print(type(married))

# 列表
cars = ["Honda", "Toyota", "Suzuki"]
print(type(cars))

# 元组
days = ("Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday")
print(type(days))

# 字典
days2 = {1:"Sunday", 2:"Monday", 3:"Tuesday", 4:"Wednesday", 5:"Thursday", 6:"Friday", 7:"Saturday"}
print(type(days2))

## 输出：
# ```
# <class 'str'>
# <class 'int'>
# <class 'float'>
# <class 'bool'>
# <class 'list'>
# <class 'tuple'>
# <class 'dict'>
# ```

## 1.3.3. Python 运算符

Python 编程语言包含以下类型的运算符：

- a. 算术运算符
- b. 逻辑运算符
- c. 比较运算符
- d. 赋值运算符
- e. 成员运算符

让我们简要回顾一下这些运算符类型。

## 算术运算符

这些运算符用于在 Python 中执行算术运算。下表总结了 Python 支持的算术运算符。假设 X = 20 且 Y = 10。

| 运算符名称 | 符号 | 功能 | 示例 |
|---|---|---|---|
| 加法 | + | 将两侧的操作数相加 | X + Y = 30 |
| 减法 | - | 将左侧操作数减去右侧操作数 | X - Y = 10 |
| 乘法 | * | 将两侧的操作数相乘 | X * Y = 200 |
| 除法 | / | 将左侧操作数除以右侧操作数 | X / Y = 2.0 |
| 取模 | % | 将左侧操作数除以右侧操作数并返回余数 | X % Y = 0 |
| 指数 | ** | 计算左侧操作数的右侧操作数次幂 | X ** Y = 1024e10 |

以下是带有输出的算术运算符示例：

脚本 3：

```
X = 20
Y = 10
print(X + Y)
print(X - Y)
print(X * Y)
print(X / Y)
print(X ** Y)
```

## 输出：
# ```
# 30
# 10
# 200
# 2.0
# 10240000000000
# ```

## 逻辑运算符

逻辑运算符用于在 Python 中执行逻辑 **AND**、**OR** 和 **NOT** 操作。下表总结了逻辑运算符。这里 **X** 是 **True**，**Y** 是 **False**。

| 运算符 | 符号 | 功能 | 示例 |
| :--- | :--- | :--- | :--- |
| 逻辑与 | and | 如果两个操作数都为真，则条件为真。 | (X and Y) = False |
| 逻辑或 | or | 如果两个操作数中任意一个为真，则条件为真。 | (X or Y) = True |
| 逻辑非 | not | 用于反转其操作数的逻辑状态。 | not(X and Y) = True |

以下是解释 Python 逻辑运算符用法的示例。

脚本 4：

```
X = True
Y = False
print(X and Y)
print(X or Y)
print(not(X and Y))
```

## 输出：
# ```
# False
# True
# True
# ```

## 比较运算符

顾名思义，比较运算符用于比较两个或多个操作数。根据操作数之间的关系，比较运算符返回布尔值。下表总结了 Python 中的比较运算符。这里，X 是 20，Y 是 35。

| 运算符 | 符号 | 描述 | 示例 |
| --- | --- | --- | --- |
| 等于 | == | 如果两个操作数的值相等，则返回真 | (X == Y) = False |
| 不等于 | != | 如果两个操作数的值不相等，则返回真 | (X != Y) = True |
| 大于 | > | 如果左侧操作数的值大于右侧操作数，则返回真 | (X > Y) = False |
| 小于 | < | 如果左侧操作数的值小于右侧操作数，则返回真 | (X < Y) = True |
| 大于或等于 | >= | 如果左侧操作数的值大于或等于右侧操作数，则返回真 | (X >= Y) = False |
| 小于或等于 | <= | 如果左侧操作数的值小于或等于右侧操作数，则返回真 | (X <= Y) = True |

比较运算符在以下示例中进行了演示：

脚本 5：

```
X = 20
Y = 35

print(X == Y)
print(X != Y)
print(X > Y)
print(X < Y)
print(X >= Y)
print(X <= Y)
```

## 输出：
# ```
# False
# True
# False
# True
# False
# True
# ```

## 赋值运算符

这些运算符用于将值赋给变量。下表总结了赋值运算符。这里，X 是 20，Y 等于 10。

| 运算符 | 符号 | 描述 | 示例 |
| --- | --- | --- | --- |
| 赋值 | = | 用于将右侧操作数的值赋给左侧。 | R = X + Y 将 30 赋给 R |
| 加并赋值 | += | 将两侧的操作数相加，并将结果赋给左侧操作数 | X += Y 将 30 赋给 X |
| 减并赋值 | -= | 将左侧操作数减去右侧操作数，并将结果赋给左侧操作数 | X -= Y 将 10 赋给 X |
| 乘并赋值 | *= | 将两侧的操作数相乘，并将结果赋给左侧操作数 | X *= Y 将 200 赋给 X |
| 除并赋值 | /= | 将左侧操作数除以右侧操作数，并将结果赋给左侧操作数 | X /= Y 将 2 赋给 X |
| 取模并赋值 | %= | 将左侧操作数除以右侧操作数，并将余数赋给左侧操作数 | X %= Y 将 0 赋给 X |
| 求幂并赋值 | **= | 计算左侧操作数的右侧操作数次幂，并将结果赋给左侧操作数 | X **= Y 将 1024e10 赋给 X |

查看脚本 6，了解 Python 赋值运算符的实际操作。

脚本 6：

```
X = 20; Y = 10
R = X + Y
print(R)

X = 20; Y = 10
X += Y
print(X)

X = 20; Y = 10
X -= Y
print(X)

X = 20; Y = 10
X *= Y
print(X)

X = 20; Y = 10
X /= Y
print(X)

X = 20; Y = 10
X %= Y
print(X)

X = 20; Y = 10
X **= Y
print(X)
```

## 输出：
# ```
# 30
# 30
# 10
# 200
# 2.0
# 0
# 10240000000000
# ```

## 成员运算符

成员运算符用于查找某个项目是否是项目集合的成员。有两种类型的成员运算符——**in** 运算符和 **not in** 运算符。以下脚本展示了 **in** 运算符的实际操作。

脚本 7：

```
days = ("Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday")
print('Sunday' in days)
```

## 输出：
# ```
# True
# ```

以下是 **not in** 运算符的示例。

脚本 8：

```
days = ("Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday")
print('Xunday' not in days)
```

## 输出：
# ```
# True
# ```

## 1.3.4. 条件语句

Python 中的条件语句用于在 Python 中实现条件逻辑。条件语句帮助你决定是否执行特定的代码块。Python 中有三种主要的条件语句类型：

- a. If 语句
- b. If-else 语句
- c. If-elif 语句

## IF 语句

如果你需要检查单个条件，并且不关心替代条件，你可以使用 **if** 语句。例如，如果你想检查 10 是否大于 5，并根据此打印一条语句，你可以使用 if 语句。**if** 语句评估的条件会返回一个布尔值。如果 **if** 语句评估的条件为真，则 **if** 语句之后的代码块将执行。需要提及的是，在 Python 中，一个新的代码块从新行开始，与外部块相比，从左边缩进一个制表符。

在下面的示例中，条件 10 > 5 被评估，返回真。因此，**if** 语句之后的代码块将执行，并在控制台上打印一条消息。

脚本 8：

```
# if 语句

if 10 > 5:
    print("Ten is greater than 5")
```

## 输出：
# ```
# Ten is greater than 5
# ```

## IF-Else 语句

当你想在 if 语句的条件返回假时执行替代代码时，**If-else** 语句就派上用场了。例如，在下面的示例中，条件 5 > 10 将返回假。因此，**else** 语句之后的代码块将执行。

脚本 9：

```
# if-else 语句

if 5 > 10:
    print("5 is greater than 10")
else:
    print("10 is greater than 5")
```

## 输出：
# ```
# 10 is greater than 5
# ```

## IF-Elif 语句

当你需要评估多个条件时，**if-elif** 语句就派上用场了。例如，在下面的示例中，我们首先检查 5 > 10，其评估结果为假。接下来，**elif** 语句评估条件 8 < 4，这也返回假。因此，最后一个 **else** 语句之后的代码块将执行。



## 1.3.5. 迭代语句

迭代语句，也称为循环，用于迭代执行某段代码。Python 中主要有两种迭代语句。

-   a. For 循环
-   b. While 循环

## For 循环

**for 循环**用于迭代执行一段代码固定次数。当你确切知道代码需要运行的迭代或重复次数时，应使用 **for 循环**。**for 循环**遍历一组项目。在以下示例中，我们使用 **range()** 方法创建了一个包含五个整数的集合。接着，**for 循环**迭代五次，并打印集合中的每个整数。

**脚本 11：**

```python
items = range(5)
for item in items:
    print(item)
```

**输出：**
```
0
1
2
3
4
```

## While 循环

**while 循环**会持续执行某段代码，直到评估条件变为假。例如，以下脚本中的 **while 循环**会持续执行，直到变量 c 大于 10。

**脚本 12：**

```python
c = 0
while c < 10:
    print(c)
    c = c + 1
```

**输出：**
```
0
1
2
3
4
5
6
7
8
9
```

## 1.3.6. 函数

在任何编程语言中，函数用于实现需要在代码不同位置多次执行的代码片段。在这种情况下，你无需反复编写冗长的代码，只需定义一个包含该代码片段的函数，然后就可以在代码中的任何地方调用该函数。

要在 Python 中创建函数，使用 `def` 关键字，后跟函数名称以及一对圆括号。

一旦定义了函数，你必须调用它才能执行函数体内的代码。要调用一个函数，只需指定函数名称，后跟一对圆括号。在下面的脚本中，我们创建了一个名为 **myfunc** 的函数，该函数使用 **print()** 方法在控制台上打印一条简单的语句。

**脚本 13：**

```python
def myfunc():
    print("This is a simple function")

### function call
myfunc()
```

**输出：**
```
This is a simple function
```

你也可以向函数传递值。值在函数调用的圆括号内传递。但是，你也必须在函数定义中指定参数名称。在下面的脚本中，我们定义了一个名为 **myfuncparam()** 的函数。该函数接受一个参数，即 **num**。在函数调用的圆括号中传递的值将存储在此 **num** 变量中，并由 **myfuncparam()** 方法内的 **print()** 方法打印出来。

**脚本 14：**

```python
def myfuncparam(num):
    print("This is a function with parameter value: " + num)

### function call
myfuncparam("Parameter 1")
```

**输出：**
```
This is a function with parameter value: Parameter 1
```

最后，函数还可以向函数调用返回值。为此，你只需使用 `return` 关键字，后跟你要返回的值。在下面的脚本中，**myreturnfunc()** 函数向调用函数返回一个字符串值。

**脚本 15：**

```python
def myreturnfunc():
    return "This function returns a value"
val = myreturnfunc()
print(val)
```

**输出：**
```
This function returns a value
```

## 1.3.7. 对象与类

Python 支持面向对象编程（OOP）。在 OOP 中，任何可以执行某些功能并具有一些属性的实体都以对象的形式实现。

例如，一辆汽车可以被实现为一个对象，因为汽车具有一些属性，如价格、颜色和型号，并且可以执行一些功能，如驾驶汽车、换挡、停车等。

同样，一个水果也可以被实现为一个对象，因为水果具有价格、名称，并且你可以吃水果、种植水果，并执行与水果相关的操作。

要创建对象，你首先必须定义一个类。例如，在下面的示例中，定义了一个名为 **Fruit** 的类。该类有两个属性 **name** 和 **price**，以及一个方法 **eat_fruit()**。接下来，我们创建一个 Fruit 类的对象 **f**，然后从 **f** 对象调用 **eat_fruit()** 方法。我们还访问 **f** 对象的 **name** 和 **price** 属性，并在控制台上打印它们。

**脚本 16：**

```python
class Fruit:
    name = "apple"
    price = 10

    def eat_fruit(self):
        print("Fruit has been eaten")

f = Fruit()
f.eat_fruit()
print(f.name)
print(f.price)
```

**输出：**
```
Fruit has been eaten
Apple
10
```

Python 中的类可以有一个特殊的方法，称为构造函数。Python 中构造函数方法的名称是 **\_\_init\_\_()**。每当创建类的对象时，构造函数就会被调用。请查看以下示例，了解构造函数的实际应用。

**脚本 17：**

```python
class Fruit:
    name = "apple"
    price = 10

    def __init__(self, fruit_name, fruit_price):
        Fruit.name = fruit_name
        Fruit.price = fruit_price

    def eat_fruit(self):
        print("Fruit has been eaten")

f = Fruit("Orange", 15)
f.eat_fruit()
print(f.name)
print(f.price)
```

**输出：**
```
Fruit has been eaten
Orange
15
```

> **延伸阅读 – Python [1]**

要学习更多关于 Python 的知识，请查看 [Python 3 官方文档](http://docs.python.org/3/)。请养成搜索和阅读此文档的习惯。它是一个极好的知识资源。

## 1.4. 深度学习的一些实用库

由于深度学习应用的蓬勃发展，人们开发了各种深度学习库，以加速深度学习和人工智能领域的研发。其中一些库将在下一节介绍。

## 1.4.1. TensorFlow

TensorFlow 是最常用的深度学习库之一。TensorFlow 由 Google 开发，提供了一个易于使用的 API，用于开发各种深度学习模型。TensorFlow 持续更新中，在撰写本书时，TensorFlow 2 是最新的主要版本。使用 TensorFlow，你不仅可以轻松开发深度学习应用，还可以凭借其部署功能轻松部署这些应用。

## 1.4.2. Keras

Keras 是一个高级 TensorFlow 库，它在底层实现了复杂的 TensorFlow 功能。如果你是深度学习新手，Keras 是你应该从开始使用以进行深度学习库开发的库。事实上，Keras 已被采纳为 TensorFlow 2.0 的官方深度学习库，现在所有 TensorFlow 应用都使用 Keras 抽象来训练深度学习模型。

## 1.4.3. Pytorch

Pytorch 是另一个著名的，也可能是唯一能与 TensorFlow 和 Keras 竞争的深度学习库。Pytorch 由 Facebook 开发，为各种深度学习模型提供了高级抽象。然而，在本书中，我们将不使用 Pytorch。相反，我们将使用 TensorFlow 和 Keras。

## 1.4.4. NumPy

NumPy 是数值和科学计算中最常用的库之一。NumPy 速度极快，并包含对多个数学领域的支持，如线性代数、几何等。如果你计划在数据科学和数据准备领域发展职业生涯，学习 NumPy 极其重要。

## 1.4.5. Scikit Learn

Scikit Learn（通常缩写为 Sklearn）是一个提供数据挖掘、数据分析和机器学习广泛工具的库。该库包含用于分类、回归、聚类、预处理、降维、模型选择和评估等的工具。在本书中，你将经常使用 Sklearn。因此，在开始使用本书编码之前，学习 sklearn 可能是一个极好的主意。

## 1.4.6. Matplotlib

数据可视化是数据准备的重要前提。在实际对数据应用数据准备技术之前，你应该了解数据的样子、某个特定变量的分布等。Matplotlib 是 Python 中静态数据可视化的事实标准。

## 1.4.7. Seaborn

Seaborn 库建立在 Matplotlib 库之上，包含了 Matplotlib 的所有绘图功能。然而，借助 Seaborn 的默认样式和调色板，你可以绘制出更赏心悦目、更具美感的图表。

## 1.4.8. Pandas

Pandas 库与 Seaborn 类似，基于 Matplotlib 库，并提供了可以在一行代码中用于绘制各种类型静态图的实用工具。使用 Pandas，你可以导入各种格式的数据，如 CSV（逗号分隔值）和 TSV（制表符分隔值），并可以通过这些数据源绘制各种数据可视化图表。

> **延伸阅读 – 数据准备库**
> 要学习更多关于 Python 数据准备库的知识，请查看以下链接：
> [Numpy [1]](https://numpy.org/)、[Scikit Learn [2]](https://scikit-learn.org/)、[Matplotlib [3]](https://matplotlib.org/)、[Seaborn [4]](https://seaborn.pydata.org/index.html) 和 [Pandas [5]](https://pandas.pydata.org/)

## 参考文献

1. [https://numpy.org/](https://numpy.org/)
2. [https://scikit-learn.org/](https://scikit-learn.org/)
3. [https://matplotlib.org/](https://matplotlib.org/)
4. [https://seaborn.pydata.org/index.html](https://seaborn.pydata.org/index.html)
5. [https://pandas.pydata.org/](https://pandas.pydata.org/)



## 2 深度学习预备知识：线性回归与逻辑回归

在深入第三章详细学习神经网络之前，理解线性回归和逻辑回归至关重要，因为本质上，一个全连接神经网络就是多个线性或逻辑回归单元的组合。

本章，你将学习如何用 Python 从零开始实现单变量和多变量线性回归。你还将看到如何扩展线性回归模型以实现逻辑回归，以及如何推导在 Python 中实现这两种回归所需的方程。

## 2.1 线性回归

线性回归是一种数学方法，用于寻找两个或更多输入变量与一个目标变量之间的关系。线性回归假设输入变量与目标变量之间存在线性关系。一个简单的例子是人的身高与体重之间的关系。在相同体质指数下，个子高的人通常比个子矮的人更重。同样，汽车的价格会随着车型更新而上涨。同一车型的新车比旧车更贵。

如果你绘制两个线性相关变量之间的关系图，你应该会看到一条与下图相似的直线。

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_68_0.png)

上图中的变量是正相关的。x轴上变量的增加会导致y轴上变量值的增加。如果变量之间存在负线性相关，你应该看到一条从左上向右下倾斜的直线。

需要强调的是，在线性回归中，输出是一个连续的数值，这意味着你可以使用线性回归来解决诸如房价预测、体重预测等问题。

线性回归可以分为两种类型：单变量线性回归和多变量线性回归。

### 2.1.1 单变量线性回归

在单变量线性回归中，你需要寻找一个输入变量和一个目标变量之间的关系。一个输入变量和一个目标变量之间的线性回归可以用一条直线来表示。换句话说，你需要找到一条直线，它穿过所有用于展示输入变量与目标变量关系的点。

这里的问题是，我们如何找到最佳直线，因为可能有多条直线可以穿过这些点。因此，最佳直线应该是使实际数据点与预测数据点之间的误差最小化的那条线。

看下面的图形。这里，蓝线是我们的回归线，红点是实际数据点。我们需要找到一条线，使得该线与红点之间的距离最小化。所有点到该线距离的平方和被称为误差或代价。我们的目标是最小化代价。在下一节中，你将看到我们如何通过数学方法来实现这一点。

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_69_0.png)

从代数中我们知道，一条直线的方程是：

$$y = ax + b$$ ------------------ (1)

其中 ax 是直线的斜率，b 是直线与 y 轴的交点。这里，x 指输入数据，y 代表输出。我们无法控制 x 和 y。我们唯一能控制的是变量 a 和 b 的值。思路是找到 a 和 b 的值，使得它们给我们一条直线或斜率，从而最小化该直线与实际数据点之间的距离。换句话说，我们需要最小化误差。

### 代价函数

第一步，让我们编写一个函数来计算误差。有多种误差函数，但线性回归中最常用的误差函数是均方误差，它可以通过计算我们的方程（斜率）预测值与实际值之差的平方和来求得。以下函数展示了如何找到误差或代价：

$$J = \frac{1}{m} \sum_{i=1}^{m} (\hat{y}_i - y_i)^2$$

**公式 2：** 均方误差代价函数

在公式 2 中，$\hat{y}$ 指预测值。预测值实际上等于：

$$\hat{y}_i = (ax_i + b_i)$$

**公式 3：** 预测方程

因此，我们可以将公式 3 代入公式 2，得到：

$$J = \frac{1}{m} \sum_{i=1}^{m} (ax_i + b_i - y_i)^2$$

**公式 4：** 最终代价函数

我们必须最小化误差。误差由代价函数 J 给出，这意味着我们必须最小化代价函数 J 关于变量 a 和 b 的值。或者换句话说，我们必须找到 a 和 b 的值，使得我们能获得最小的误差。我们可以借助梯度下降函数来实现。

### 梯度下降函数

通过梯度下降，你可以针对一个特定的输入变量找到函数的最小值。梯度函数的示意图如下：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_71_0.png)

在我们的例子中，权重是 a 和 b。

以下是我们代价函数 J 梯度下降所涉及的步骤：

- 1. 在梯度下降函数中，我们将从 a 和 b 的任意值开始。
- 2. 使用这些值，我们将对代价函数 J 关于变量 a 和 b 求导。导数将告诉我们，在当前 a 和 b 的值下，误差或代价是在增加还是减少。
- 3. 从 a 和 b 的当前值中减去导数。导数可以乘以一个学习率，该学习率定义了变量向下移动的步长或幅度。

让我们求代价函数 J 关于变量 a 和 b 的导数。

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_71_1.png)

**公式 5：** 代价函数关于变量 a 的导数

在上面的方程中，你可以忽略 2，因为它是一个常数。代价函数的导数就简化为所有误差乘以相应输入值的总和，再除以输入的数量。

同样地，代价函数关于偏置 b 的导数是（b 也被称为偏置）：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_72_0.png)

**公式 6：** 代价函数关于变量 b 的导数

这里的偏置值就是误差。同样，这里的常数 2 可以去掉。

要实现梯度下降，你现在需要做的就是反复地从 a 中减去 $\frac{J\Delta}{J(a)}$，并从 b 中减去 $\frac{J\Delta}{J(b)}$，如下列方程所示：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_72_1.png)

**公式 7：** 变量 a 的梯度下降方程

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_72_2.png)

**公式 8：** 变量 b 的梯度下降方程

在下一节中，你将看到如何用 Python 从零开始实现线性回归。

### 在 Python 中从零开始实现单变量线性回归

让我们首先创建一个虚拟的回归数据集，包含 1 个特征和 1 个目标变量。

**脚本 1：**

```python
from sklearn.datasets import make_regression
import matplotlib.pyplot as plt
import numpy as np
X, y= make_regression(n_samples=100, n_features=1, noise=1.0, bias=50)
y = y.reshape(y.shape[0],1)
```

以下脚本绘制了输入变量 X 与目标变量 y 之间的关系。

**脚本 2：**

```python
plt.scatter(X,y)
plt.rcParams["figure.figsize"] = [8 , 6]
```

**输出：**

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_73_0.png)

以上输出显示变量 X 和 y 是线性相关的，因为输出呈直线形式。

让我们检查一下数据集的形状。

**脚本 3：**

```python
print(X.shape)
print(y.shape)
```

**输出：**

```
(100, 1)
(100, 1)
```

我们的输入特征集由 100 行和 1 列组成。输出标签具有相同的维度。

现在，让我们创建一个函数，为我们的算法返回权重。记住，a 和 b 本质上是我们回归算法的权重。

**脚本 4：**

```python
def define_parameters(n_weights):
    a = np.random.randn( n_weights, 1)
    b = np.random.randn()
    return a, b
```

以下脚本定义了一个名为 `predictions` 的方法。该方法以权重和输入特征集作为输入，执行输入与权重之间的点积，然后将偏置加到结果上。**prediction()** 方法返回权重与输入特征的点积加上偏置。预测函数基本上实现了理论部分的公式 1。

**脚本 5：**

```python
def predictions(a, b , X):
    z = np.dot(X,a) + b
    return z
```

下面的脚本通过实现理论部分的公式 2 来找到代价函数。

**脚本 6：**

```python
def find_cost(z,y):
    m = y.shape[0]
    total_cost = (1/m)*np.sum(np.square(z - y))
    return total_cost
```



以下脚本实现了理论部分的方程5和6，并计算了损失函数对输入变量a和b的导数。计算得到的导数将返回给调用函数。

## 脚本 7：

```python
def find_derivatives(X, y, z):
    m = y.shape[0]
    dz = (1/m)*(z-y)
    da = np.dot(X.T, dz)
    db = np.sum(dz)

    return da, db
```

以下脚本实现了函数 **update_parameters()**，它基本上实现了方程7和8中解释的梯度下降函数。

## 脚本 8：

```python
def update_parameters(a, b, da, db, lr):
    a = a - lr * da
    b = b - lr * db

    return a, b
```

最后，以下脚本实现了回归函数。该函数接受输入特征、目标值、训练轮数（即希望应用梯度下降的次数）和学习率。学习率定义了你希望学习的快慢。当学习率过小时，会导致学习缓慢，而过大的学习率则可能导致梯度更新过度。

## 脚本 9：

```python
def linear_regression1(X, y, lr, epochs):
    error_list = []
    lenw = X.shape[1]
    a,b = define_parameters(lenw)
    for i in range(epochs):
        z = predictions(a, b, X)
        cost = find_cost(z,y)
        error_list.append(cost)
        da, db = find_derivatives(X, y, z)
        a, b = update_parameters(a, b, da, db, lr)
        if i % 50 == 0 :
            print(cost)

    return error_list
```

以下脚本调用 **linear_regression1()** 方法，执行梯度下降以减小误差。损失或误差值每50个训练轮次打印一次。

## 脚本 10：

```python
lr = 0.01
epochs = 1000
error_list = linear_regression1(X,y,lr,epochs)
```

## 输出：

```
5245.537901427559
2057.9130375799696
807.7254411472532
317.39503434318095
125.08257177225516
49.65495534839423
20.07093760954906
8.467484006886664
3.916342709698301
2.131269879574075
1.4311154909276216
1.1564945392812818
1.0487797705362227
1.006530583312928
0.989959046118921
0.9834591202843973
0.980909620200287
0.9799096143109023
0.9795173752216293
0.9793635243801215
```

以上输出显示，初始损失为5245，经过2000次迭代后降低至0.979。以下脚本绘制了误差曲线。

## 脚本 11：

```python
plt.plot(error_list)
```

## 输出：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_77_0.png)

输出显示，我们在大约200个训练轮次时达到了最小的误差值。

## 2.1.2. 多元线性回归

在多元线性回归中，输入特征的数量多于一个。例如，如果你想根据以下输入特征预测房屋价格（目标标签）：卧室数量、面积（平方米）、与市中心的距离等，这个问题就被归类为多元线性回归，因为它使用了多个输入特征来预测输出。

线性回归方程可以用一条直线表示。如果输入特征有两个，多元线性回归的斜率由一个平面表示；如果特征超过两个，则由一个超平面表示。

多元线性方程的斜率方程表示为：

$$ Y = w_1x_1 + w_2x_2 + w_3x_3 + .....w_nx_n + b \quad \text{------------ (9)} $$

在单变量线性回归中，我们有一个权重 a 和一个偏置 b。在多元线性回归的情况下，权重的数量等于输入特征的数量。在方程9中，权重由 w1, w2, w3 .... Wn 表示，其中 n 是总特征数。此时，损失函数为：

$$ J = \frac{1}{m} \sum_{i=1}^{m} ((w_1x_{i1} + w_2x_{i2} + \dots w_nx_{in} + b) - y_i)^2 $$

其中，

$$ \hat{y} = (w_1x_{i1} + w_2x_{i2} + \dots w_nx_{in} + b) $$

上述损失函数对权重 w1 的导数为：

$$ \frac{\partial J}{\partial (w1)} = \frac{1}{m} \sum_{i=1}^{m} 2(\hat{y} - y)(x_{i1}) $$

类似地，对于 w2，导数为：

$$ \frac{\partial J}{\partial (w2)} = \frac{1}{m} \sum_{i=1}^{m} 2(\hat{y} - y)(x_{i2}) $$

对于 wn：

$$ \frac{\partial J}{\partial (wn)} = \frac{1}{m} \sum_{i=1}^{m} 2(\hat{y} - y)(x_{in}) $$

对于 b，导数保持不变：

$$ \frac{\partial J}{\partial (b)} = \frac{1}{m} \sum_{i=1}^{m} 2(\hat{y} - y) $$

同样，你可以从所有导数中移除2，因为它是一个常数。

最后，以下是应用梯度下降或更新参数的方程：

$$ w_n = w_n - lr * \frac{\partial J}{\partial (w_n)} $$

**方程 10:** 权重 n 的梯度下降方程

$$ b = b - lr * \frac{\partial J}{\partial (b)} $$

**方程 11:** 偏置的梯度下降方程

## 从零开始在Python中实现多元线性回归

让我们首先创建一个包含三个特征和一个目标变量的虚拟回归数据集。特征可以视为面积、卧室数量和与市中心的距离，而输出变量可以视为房屋价格。

## 脚本 12：

```python
from sklearn.datasets import make_regression
import matplotlib.pyplot as plt
import numpy as np

X, y= make_regression(n_samples=100, n_features=3, noise=1.0, bias=50)

y = y.reshape(y.shape[0],1)
```

让我们检查一下我们数据集的形状。

## 脚本 13：

```python
print(X.shape)
print(y.shape)
```

## 输出：

```
(100, 3)
(100, 1)
```

## 脚本 14：

```python
def define_parameters(n_weights):
    a = np.random.randn( n_weights, 1)
    b = np.random.randn()
    return a, b
```

## 脚本 15：

```python
def predictions(a, b , X):
    z = np.dot(X,a) + b
    return z
```

## 脚本 16：

```python
def find_cost(z,y):
    m = y.shape[0]
    total_cost = (1/m)*np.sum(np.square(z - y))
    return total_cost
```

## 脚本 17：

```python
def find_derivatives(X, y, z):
    m = y.shape[0]
    dz = (1/m)*(z-y)
    da = np.dot(X.T, dz)
    db = np.sum(dz)

    return da, db
```

以下脚本实现了函数 **update_parameters()**，它基本上实现了梯度下降函数。

## 脚本 18：

```python
def update_parameters(a, b, da, db, lr):
    a = a - lr * da
    b = b - lr * db

    return a, b
```

最后，以下脚本实现了多元回归函数。

## 脚本 19：

```python
def linear_regressionm(X, y, lr, epochs):
    error_list = []
    lenw = X.shape[1]
    a,b = define_parameters(lenw)

    for i in range(epochs):
        z = predictions(a, b, X)
        cost = find_cost(z,y)
        error_list.append(cost)
        da, db = find_derivatives(X, y, z)
        a, b = update_parameters(a, b, da, db, lr)
        if i % 50 == 0 :
            print(cost)

    return error_list
```

以下脚本调用 **linear_regressionm()** 方法，执行梯度下降以减小误差。损失或误差值每50个训练轮次打印一次。

## 脚本 20：

```python
lr = 0.01
epochs = 1000
error_list = linear_regressionm(X,y,lr,epochs)
```

## 输出：

```
4258.8434264383095
1603.58908467736
619.2173625578864
244.46492480295782
98.59227478822515
40.75411570377304
17.46452050506384
7.962183740900001
4.040252102734546
2.404747368012195
1.7162433956490997
1.423845829033692
1.2986428348445043
1.2446152859915487
1.2211314116856382
1.2108542790746297
1.2063283089753056
1.204323491455997
1.2034307084182378
1.2030312134711993
```

## 脚本 21：

```python
plt.plot(error_list)
```

## 输出：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_82_0.png)

输出显示，我们在大约200个训练轮次时达到了最小的误差值。

## 2.2. 逻辑回归

逻辑回归是一种回归类型，其输出为0或1。逻辑回归可用于执行二元分类任务，例如学生是否通过考试或某个银行账户是否是虚假的等。将线性回归函数转换为逻辑回归非常简单。你只需将线性回归函数的输出作为输入传递给Sigmoid函数即可。Sigmoid函数将输入值压缩到0和1之间。如果权重和特征的点积值大于0.5，Sigmoid函数会将其压缩到接近1。如果值小于0.5，Sigmoid函数会将其压缩到接近0。Sigmoid函数看起来像这样：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_83_0.png)

现在，在进行预测时，你需要执行两个任务。首先，你必须计算输入特征和权重的点积。这类似于线性回归，如下所示：

$$ Z = w_1x_1 + w_2x_2 + \dots + w_nx_n + b $$

接下来，点积通过Sigmoid函数，如下所示。



## 从零开始实现逻辑回归（Python）

$$z = \frac{1}{1 + e^{-X.W}}$$

Sigmoid函数的导数为：

$$Sigmoid(x) * (1 – sigmoid(x))$$

这里，为了计算W的导数，需要应用链式法则：

$$\frac{d\_cost}{d\_w} = \frac{d\_cost}{d\_pred} * \frac{d\_pred}{d\_z} * \frac{d\_z}{d\_w}$$

在上式中，d_cost是关于预测值的总代价。

$$\frac{d\_cost}{d\_pred} = 2(predictions - observations)$$

接下来，一个预测值（即Sigmoid函数）对点积z求导。

$$\frac{d\_pred}{d\_z} = sigmoid(z) * (1 - sigmoid(z))$$

最后，点积z对权重向量求导。

$$\frac{d\_z}{d\_w} = X.T$$

对于b，其导数为：

$$\frac{d\_cost}{d\_w} = \frac{d\_cost}{d\_pred} * \frac{d\_pred}{d\_z}$$

## 在Python中从零开始实现逻辑回归

在本节中，我们将用Python从零开始应用逻辑回归，以预测一张纸币是否被认证。

以下脚本下载数据集。

**脚本22:**

```python
import pandas as pd
import numpy as np
dataset = pd.read_csv("https://raw.githubusercontent.com/Kuntal-G/Machine-Learning/master/R-machine-learning/data/banknote-authentication.csv")
```

**脚本23:**

```python
dataset.head()
```

**输出：**

|    | variance |   skew | curtosis | entropy | class |
|---|---|---|---|---|---|
| 0 | 3.62160 | 8.6661 | -2.8073 | -0.44699 | 0 |
| 1 | 4.54590 | 8.1674 | -2.4586 | -1.46210 | 0 |
| 2 | 3.86600 | -2.6383 | 1.9242 | 0.10645 | 0 |
| 3 | 3.45660 | 9.5228 | -4.0112 | -3.59440 | 0 |
| 4 | 0.32924 | -4.4552 | 4.5718 | -0.98880 | 0 |

可以使用以下脚本将数据划分为特征集和标签集。

**脚本24:**

```python
X = dataset.drop(['class'], axis=1).values
y = dataset['class'].values
```

接下来，我们定义一个返回权重的方法。

**脚本25:**

```python
def define_parameters(n_weights):
    w = np.random.randn( n_weights, 1)
    b = np.random.randn()

    return w, b
```

以下两个脚本定义了Sigmoid函数和返回Sigmoid函数导数的函数。

**脚本26:**

```python
def sigmoid(x):
    return 1/(1+np.exp(-x))
```

**脚本27:**

```python
def sigmoid_der(x):
    return sigmoid(x)*(1-sigmoid(x))
```

接下来，我们使用以下脚本进行预测。

**脚本28:**

```python
def predictions(w, b, X):
    XW = np.dot(X,w) + b
    z = sigmoid(XW)
    return z
```

使用脚本29计算代价。

**脚本29:**

```python
def find_cost(z,y):
    m = y.shape[0]
    total_cost = (1/m) * np.sum(np.square(z - y))
    return total_cost
```

以下脚本查找代价函数关于权重和偏置的导数。

**脚本30:**

```python
def find_derivatives(X,y,z):
    m = y.shape[0]
    dcost_dpred = (1/m)*(z-y)
    dpred_dz = sigmoid_der(z)
    z_delta = dcost_dpred * dpred_dz
    dz_dw = X.T
    dw = np.dot( dz_dw , z_delta)
    db = np.sum(z_delta)

    return dw, db
```

以下函数应用梯度下降并更新权重。

**脚本31:**

```python
def update_weights(w,b,dw,db,lr):
    w = w - lr * dw
    b = b - lr * db

    return w, b
```

最后，以下脚本定义参数并求导数。

**脚本32:**

```python
def multi_logistic_regression(X, y, lr, epochs):
    error_list = []
    lenw = X.shape[1]
    w,b = define_parameters(lenw)
    for i in range(epochs):
        z = predictions(w, b, X)
        cost = find_cost(z, y)
        error_list.append(cost)
        dw, db = find_derivatives (X,y,z)
        w, b = update_weights(w, b, dw, db, lr )
        if i % 50 == 0 :
            print(cost)

    return w, b, error_list
```

**脚本33:**

```python
lr = 0.05
epochs = 2000
w, b, error_list = multi_logistic_regression(X,y,lr,epochs)
```

**输出：**

```
0.5914464164844608
0.23501171678589697
0.16047066512276695
0.12764567820457426
0.10738836050004111
0.09296245321485669
0.08186579463576191
0.07299211908622301
0.06578114358499872
0.05988373318642627
0.05503233600626867
0.05100693904544516
0.04762955737485885
0.04476063559314789
0.04229306035055389
0.0401453770327655
0.03825566874984804
0.036576624658974474
0.03507178548883319
0.033712762529804485
```

**脚本34:**

```python
plt.plot(error_list)
```

**输出：**

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_89_0.png)

最后，让我们检查一下我们的逻辑回归算法在认证纸币方面的准确率：

**脚本35:**

```python
z = predictions(w, b, X)

y_pred = []
for i in z:
    if i > 0.5:
        y_pred.append(1)
    else:
        y_pred.append(0)

y_true = y.tolist()

correct = 0
for i in range(len(y_true)) :
    if y_true[i] == y_pred[i]:
        correct = correct + 1

print("Accuracy: " + str(correct/len(y_true) * 100))
```

**输出：**

```
100.00
```

我们的算法100%正确。太棒了！

## 练习2.1

### 问题1

在逻辑回归中，最后一步用于计算总误差的函数是：

1. 平均绝对误差
2. Sigmoid函数
3. 均方误差
4. 以上都不是

### 问题2

权重和偏置的数量应该是：

1. 等于数据中输入特征的数量
2. 多于输入特征的数量
3. 少于输入特征的数量
4. 比输入特征的数量多一个

### 问题3

梯度下降的目的是：

1. 最小化权重
2. 最小化偏置
3. 最大化代价
4. 最小化代价

## 练习2.2

使用以下数据集，应用逻辑回归函数来分类糖尿病患者和非糖尿病患者。同时打印准确率。你可以参考第2章的第2.2节。

```python
import pandas as pd
import numpy as np
dataset = pd.read_csv("https://raw.githubusercontent.com/npradaschnor/Pima-Indians-Diabetes-Dataset/master/diabetes.csv")
dataset.head()
```

## 3 从零开始实现神经网络（Python）

在上一章中，你了解了如何从零开始用Python实现线性和逻辑回归算法。在本章中，你将学习如何从零开始用Python实现神经网络。

### 3.1 逻辑/线性回归的局限

逻辑和线性回归的主要问题是，它们无法用于学习非线性边界。逻辑/线性回归给出的是一条直线，只能用于预测或分类线性数据。大多数现实世界的问题本质上是非线性的，如下图所示：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_92_0.png)

在上图中，你无法画一条直线来区分红点和蓝点。因此，逻辑回归不能用于解决上述问题。为了解决这个问题，你需要非线性边界。而神经网络正好能提供这一点。在接下来的几节中，你将了解如何实现具有单个输出的神经网络，然后了解如何实现具有多个输出的神经网络。

### 3.2 具有单个输出的神经网络

在本节中，你将从零开始实现一个具有单个输出的神经网络。你将学习如何找到一条非线性边界来分离两个类别。让我们定义我们的数据集：

**脚本1：**

```python
from sklearn import datasets
import numpy as np
import matplotlib.pyplot as plt
%matplotlib inline

np.random.seed(0)
X, y = datasets.make_moons(100, noise=0.10)
x1 = X[:,0]
x2 = X[:,1]

plt.figure(figsize=(10,7))
plt.scatter(x1, x2, c= y, cmap=plt.cm.coolwarm)
```

**输出：**

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_94_0.png)

我们的数据集有100条记录，包含两个特征和一个输出。你需要重塑输出，使其与输入特征具有相同的结构：

**脚本2：**

```python
y = y.reshape(y.shape[0],1)
```

我们现在可以检查输入特征和输出标签的形状：

**脚本3：**

```python
print(X.shape)
print(y.shape)
```

**输出：**

```
(100, 2)
(100, 1)
```

在我们继续之前，先定义我们神经网络的结构。我们的神经网络将如下所示：

## 3.2.1. 前向传播

在神经网络中，我们有一个输入层、一个或多个隐藏层，以及一个输出层。在我们的神经网络中，输入层有两个节点（因为输入有两个特征），一个包含四个节点的隐藏层，以及一个包含一个节点的输出层（因为我们正在进行二分类）。隐藏层的数量和每个隐藏层的神经元数量取决于你自己。

在上述神经网络中，x1 和 x2 是输入特征，ao 是网络的输出。这里，我们唯一能控制的是权重 w1, w2, w3, ..... w12。我们的目标是找到这些权重的值，使得预测输出 ao 与实际输出（标签）之间的差异最小化。

神经网络的工作分为两个步骤：
- 1. 前向传播
- 2. 反向传播

我将结合我们的神经网络来解释这两个步骤。

在前向传播步骤中，神经网络的最终输出被生成。让我们尝试找出我们神经网络的最终输出。

在我们的神经网络中，我们将首先计算 zh1 的值，其计算方法如下：

zh1 = x1w1 + x2w2 + b ----------- (1)

使用 zh1，我们可以求出 ah1 的值，即：

ah1 = sigmoid(zh1) ----------- (2)

同样地，你可以求出 ah2、ah3 和 ah4 的值。

为了求出 zo 的值，你可以使用以下公式：

zo = ah1w9 + ah2w10 + ah3w11 + ah4w12 ----------- (3)

最后，为了得到神经网络的输出 ao：

ao = sigmoid(zo) ----------- (4)

## 3.2.2. 反向传播

反向传播的目的是通过寻找权重的最佳值来最小化总体损失。本节使用的损失函数是均方误差，其在我们的情况下表示为：

$J = \frac{1}{m} \sum_{i=1}^{m} (ao_i - y_i)^2$

这里，ao 是我们神经网络的预测输出，y 是实际输出。

我们的权重分为两部分。我们有连接输入特征到隐藏层的权重，以及连接隐藏层到输出节点的权重。我们将连接输入到隐藏层的权重统称为 wh（w1, w2, w3 ...... w8），将连接隐藏层到输出的权重称为 wo（w9, w10, w11, w12）。

反向传播将包括两个阶段。在第一阶段，我们将求出 dcost_dwo（指总成本相对于 wo（输出层中的权重）的导数）。根据链式法则，dcost_dwo 可以表示为 dcost_dao * dao_dzo * dzo_dwo 的乘积。（这里的 d 指导数。）数学表达式为：

dcost_dwo = dcost_dao * dao_dzo * dzo_dwo ------ (5)

dcost_dao = 1/m (ao – y) -------- (6)

dao_dzo = sigmoid(zo) * ( 1 – sigmoid(zo)) ------- (7)

dzo_dwo = ah.T ------- (8)

同样地，你可以求出成本相对于输出层偏置的导数，即 dcost_dbo，其表达式为：

dcost_dbo = dcost_dao * dao_dzo

将方程 6、7 和 8 代入方程 5，我们可以得到成本相对于输出层权重的导数。

下一步是求出成本相对于隐藏层权重 *wh* 和偏置 *bh* 的导数。让我们先求出成本相对于隐藏层权重的导数：

dcost_dwh = dcost_dah * dah_dzh * dzh_dwh ..... (9)

dcost_dah = dcost_dao * dao_dzo * dzo_dah ....... (10)

dcost_dao 和 dao_dzo 的值可以分别从方程 6 和 7 计算得出。dzo_dah 的值由下式给出：

dzo_dah = wo.T ...... (11)

将方程 6、7 和 11 的值代入方程 11（*此处原文可能有误，应为代入方程10*），你可以得到方程 10 的值。

接下来，让我们求出 dah_dzh 的值：

dah_dzh = sigmoid(zh)*(1-sigmoid(zh) ..... (12)

以及，

dzh_dwh = X.T (13)

将方程 10、12 和 13 代入方程 9，你可以求出 dcost_dwh 的值。

## 3.2.3. Python 实现

在本节中，你将用 Python 从头开始实现我们之前看到的神经网络。

让我们定义一个函数来定义参数：

**脚本 4：**

```
def define_parameters(weights):
    weight_list = []
    bias_list = []
    for i in range(len(weights) - 1):

        w = np.random.randn(weights[i], weights[i+1])
        b = np.random.randn()

        weight_list.append(w)
        bias_list.append(b)

    return weight_list, bias_list
```

由于现在我们有多组权重，define_parameters 函数将返回一个权重列表，这些权重分别连接输入与隐藏层，以及隐藏层与输出层。

接下来，我们定义 Sigmoid 函数及其导数：

**脚本 5：**

```
def sigmoid(x):
    return 1/(1+np.exp(-x))
```

**脚本 6：**

```
def sigmoid_der(x):
    return sigmoid(x)*(1-sigmoid(x))
```

算法的前向传播部分由 **prediction()** 方法实现，如下所示：

**脚本 7：**

```
def predictions(w, b, X):
    zh = np.dot(X,w[0]) + b[0]
    ah = sigmoid(zh)

    zo = np.dot(ah, w[1]) + b[1]
    ao = sigmoid(zo)
    return ao
```

以下脚本定义了成本函数：

**脚本 8：**

```
def find_cost(ao,y):
    m = y.shape[0]
    total_cost = (1/m) * np.sum(np.square(ao - y))
    return total_cost
```

最后，为了实现反向传播，我们创建一个 **derivatives()** 函数，如下所示：

**脚本 9：**

```
def find_derivatives(w, b, X):

    zh = np.dot(X,w[0]) + b[0]
    ah = sigmoid(zh)

    zo = np.dot(ah, w[1]) + b[1]
    ao = sigmoid(zo)

    # 反向传播阶段 1
    m = y.shape[0]
    dcost_dao = (1/m)*(ao-y)
    dao_dzo = sigmoid_der(zo)
    dzo_dwo = ah.T

    dwo = np.dot(dzo_dwo, dcost_dao * dao_dzo)
    dbo = np.sum(dcost_dao * dao_dzo)

    # 反向传播阶段 2

    # dcost_wh = dcost_dah * dah_dzh * dzh_dwh
    # dcost_dah = dcost_dzo * dzo_dah

    dcost_dzo = dcost_dao * dao_dzo
    dzo_dah = w[1].T

    dcost_dah = np.dot(dcost_dzo , dzo_dah)
    dah_dzh = sigmoid_der(zh)
    dzh_dwh = X.T
    dwh = np.dot(dzh_dwh, dah_dzh * dcost_dah)
    dbh = np.sum(dah_dzh * dcost_dah)

    return dwh, dbh, dwo, dbo
```

为了通过减去梯度来更新权重，我们定义了 **update_weights()** 函数。

**脚本 10：**

```
def update_weights(w,b,dwh, dbh, dwo, dbo, lr):
    w[0] = w[0] - lr * dwh
    w[1] = w[1] - lr * dwo

    b[0] = b[0] - lr * dbh
    b[1] = b[1] - lr * dbo

    return w, b
```

以下是 **my_neural_network** 类，它通过实现前向传播和反向传播步骤来训练神经网络。

**脚本 11：**

```
def my_neural_network(X, y, lr, epochs):
    error_list = []
    input_len = X.shape[1]
    output_len = y.shape[1]
    w,b = define_parameters([input_len, 4, output_len])

    for i in range(epochs):
        ao = predictions(w, b, X)
        cost = find_cost(ao, y)
        error_list.append(cost)
        dwh, dbh, dwo, dbo = find_derivatives (w, b, X)
        w, b = update_weights(w, b, dwh, dbh, dwo, dbo, lr )
        if i % 50 == 0 :
            print(cost)

    return w, b, error_list
```

现在让我们训练我们的神经网络，看看误差在降低：

**脚本 12：**

```
lr = 0.5
epochs = 2000
w, b, error_list = my_neural_network(X,y,lr,epochs)
```

**输出：**

```
0.1980211046202944
0.14097327813016374
0.1199356196746553
0.10996149384567079
0.1046354602995857
0.10125014770369335
0.09877988582294377
0.09681954900387213
0.09519153134310644
0.09380667924462933
0.09261322597192048
0.09157694024355723
0.09067287831113126
0.0898816633148205
0.08918762513676567
0.08857775866745798
0.0880419781190082
0.08756818639880107
0.08715697414153263
0.08678240229725143
0.08645634002244419
0.08616743928189777
0.08591103380363199
0.08568305442008338
0.0854799559120146
0.08529865252129894
0.08513646055443663
0.08499104719247362
0.08486038495701591
0.08474271141085092
0.08463649370001301
0.08454039753494193
0.08445326019470517
0.08437406713419247
0.08430193178325884
0.08423607814745766
0.0841758258488823
0.08412057727921075
0.08406980657236514
0.08402305013908634
```

在输出中，很明显误差在减小。让我们在图表上绘制误差值：

**脚本 13：**

```
plt.plot(error_list)
```

**输出：**

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_102_0.png)

你可以看到误差随着每个周期的迭代而减少。

用 Python 从头开始实现一个具有单一输出的神经网络的过程与逻辑回归非常相似。然而，在这种情况下，我们必须更新两组权重，一组在隐藏层，一组在输出层。

## 3.3. 多输出神经网络



在上一节中，你进行了二元分类，预测一个点是红色还是蓝色。在大多数现实世界的应用中，你需要在两个以上的对象之间进行分类。例如，你可能会得到一张图像，你必须猜出图像中的单个数字。在这种情况下，可能的输出数量将是0-9 = 10。这类具有两个以上可能输出的问题被称为多分类问题。

为了实现多分类问题，你必须对具有单个输出的神经网络进行三项更改。更改如下：

1.  在输出层，节点数应等于可能的输出数。
2.  最终输出层应使用Softmax激活函数。
3.  为了减少成本，应使用负对数似然函数作为损失函数。

本章我们不会深入探讨Softmax和负对数似然函数。这里有一个非常好的博客来理解Softmax函数：
[https://medium.com/data-science-bootcamp/understand-the-softmax-function-in-minutes-f3a59641e86d](https://medium.com/data-science-bootcamp/understand-the-softmax-function-in-minutes-f3a59641e86d)

这里有一个非常好的博客来理解负对数似然：
[https://medium.com/deeplearningmadeeasy/negative-log-likelihood-6bd79b55d8b6](https://medium.com/deeplearningmadeeasy/negative-log-likelihood-6bd79b55d8b6)

在本章中，我们将开发一个具有三个可能输出的神经网络。让我们先为此创建数据集：

执行以下脚本：

# 脚本 14 :

```python
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(42)

cat1 = np.random.randn(800, 2) + np.array([0, -3])
cat2 = np.random.randn(800, 2) + np.array([3, 3])
cat3 = np.random.randn(800, 2) + np.array([-3, 3])

X = np.vstack([cat1, cat2, cat3])
labels = np.array([0]*800 + [1]*800 + [2]*800)

y = np.zeros((2400, 3))

for i in range(2400):
    y[i, labels[i]] = 1
```

让我们检查一下数据集的形状：

# 脚本 15 :

```python
print(X.shape)
print(y.shape)
```

## 输出：

```
(2400, 2)
(2400, 3)
```

输出显示我们的数据集中有2,400条记录。输入包含两个特征，输出包含三个可能的标签。（输出中的每一行包含三列，每列对应一个标签。）

接下来，我们将绘制数据集，以查看这三个类别：

# 脚本 16 :

```python
x1 = X[:,0]
x2 = X[:,1]

plt.figure(figsize=(10,7))
plt.scatter(x1, x2, c= y, cmap=plt.cm.coolwarm)
```

## 输出：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_105_0.png)

从输出中可以明显看出，我们的数据集记录可以用红点、绿点或蓝点来表示，这意味着我们输出中有可能的三个标签。此外，这些标签无法用一条直线分开。因此，我们将使用具有多个输出的神经网络。神经网络的结构将如下所示：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_106_0.png)

你可以看到，这个神经网络与我们之前看到的非常相似。只是现在，我们在输出中有三个节点，因此在输出层有更多的权重。让我们看看上述神经网络的前馈过程：

## 3.1.1. 前馈

让我们简要回顾一下具有多个步骤的神经网络的前馈步骤。为了

zh1 = x1w1 + x2w2 + b ---------- (14)

使用zh1，我们可以找到ah1的值，即：

ah1 = sigmoid(zh1) ---------- (15)

同样，你可以找到ah2、ah3和ah4的值。

要找到zo的值，你可以使用以下公式：

zo1 = ah1w9 + ah2w10 + ah3w11 + ah4w12 ---------- (16)

类似地，你可以计算zo2和zo3的值。输出将是一个形式为[3,1]的向量。这个向量将被传递给Softmax函数，该函数也返回一个[3,1]的向量，这将是我们的最终输出ao。

因此，

ao = softmax(vector [zo]) --------- (17)

## 3.1.2. 反向传播

在反向传播步骤中，你需要找到代价函数对不同层中权重的导数。让我们首先找到dcost_dwo：

dcost_dwo = dcost_dzo * dzo_dwo ----- (18)

负对数似然函数对zo向量中值的导数是：

dcost_dzo = ao – y --------- (19)

在等式19中，y是实际输出。类似地，我们可以如下找到dzo_dwo：

dzo_dwo = ah.T ----- (20)

将等式19和20代入等式18，你可以得到代价对输出层权重wo的导数。

类似地，dcost_dbo等于：

dcost_dbo = dcost_dzo ---- (21)

接下来，我们需要找到dcost_dwh，其由下式给出：

dcost_dwh = dcost_dah* dah_dzh * dzh_dwh ------ (22)

dcost_dah = dcost_dzo * dzo_dah ---- (23)

dzo_dah = wo.T --------- (24)

将等式19和24的值代入等式23，你可以得到dcost_dah的值。

接下来，

dah_dzh = sigmoid(zh) * (1- sigmoid(zh) ------- (25)

dzh_dwh = ah.T ------------ (26)

将等式23、25和26的值代入等式22，你可以找到dcost_dwh的值。

## 3.3.3. Python实现

现在让我们看看具有多个输出的神经网络的Python实现：

# 脚本 17:

```python
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(42)

cat1 = np.random.randn(800, 2) + np.array([0, -3])
cat2 = np.random.randn(800, 2) + np.array([3, 3])
cat3 = np.random.randn(800, 2) + np.array([-3, 3])

X = np.vstack([cat1, cat2, cat3])

labels = np.array([0]*800 + [1]*800 + [2]*800)

y = np.zeros((2400, 3))

for i in range(2400):
    y[i, labels[i]] = 1

def define_parameters(weights):
    weight_list = []
    bias_list = []
    for i in range(len(weights) - 1):
        w = np.random.randn(weights[i], weights[i+1])
        b = np.random.randn()
        weight_list.append(w)
        bias_list.append(b)
    return weight_list, bias_list

def softmax(X):
    expX = np.exp(X)
    return expX / expX.sum(axis=1, keepdims=True)

def sigmoid(x):
    return 1/(1+np.exp(-x))

def sigmoid_der(x):
    return sigmoid(x)*(1-sigmoid(x))

def predictions(w, b, X):
    zh = np.dot(X,w[0]) + b[0]
    ah = sigmoid(zh)
    zo = np.dot(ah, w[1]) + b[1]
    ao = softmax(zo)
    return ao

def find_cost(ao,y):
    total_cost = np.sum(-y * np.log(ao))
    return total_cost

def find_derivatives(w, b, X):
    zh = np.dot(X,w[0]) + b[0]
    ah = sigmoid(zh)
    zo = np.dot(ah, w[1]) + b[1]
    ao = softmax(zo)
    # 反向传播阶段 1
    dcost_dzo = (ao-y)
    dzo_dwo = ah.T
    dwo= np.dot(dzo_dwo, dcost_dzo)
    dbo = np.sum(dcost_dzo)
    # 反向传播阶段 2
    # dcost_wh = dcost_dah * dah_dzh * dzh_dwh
    # dcost_dah = dcost_dzo * dzo_dah
    dzo_dah = w[1].T
    dcost_dah = np.dot(dcost_dzo , dzo_dah)
    dah_dzh = sigmoid_der(zh)
    dzh_dwh = X.T
    dwh = np.dot(dzh_dwh, dah_dzh * dcost_dah)
    dbh = np.sum(dah_dzh * dcost_dah)
    return dwh, dbh, dwo, dbo

def update_weights(w,b,dwh, dbh, dwo, dbo, lr):
    w[0] = w[0] - lr * dwh
    w[1] = w[1] - lr * dwo
    b[0] = b[0] - lr * dbh
    b[1] = b[1] - lr * dbo
    return w, b

def my_multiout_neural_network(X, y, lr, epochs):
    error_list = []
    input_len = X.shape[1]
    output_len = y.shape[1]
    w,b = define_parameters([input_len, 4, output_len])
    for i in range(epochs):
        ao = predictions(w, b, X)
        cost = find_cost(ao, y)
        error_list.append(cost)
        dwh, dbh, dwo, dbo = find_derivatives (w, b, X)
        w, b = update_weights(w, b, dwh, dbh, dwo, dbo, lr )
        if i % 50 == 0 :
            print(cost)

    return w, b, error_list

lr = 0.0005
epochs = 1000
w, b, error_list = my_multiout_neural_network(X,y,lr,epochs)
```

## 输出：

```
4921.784443712775
115.05275654791413
69.7993977747567
43.422649664931626
34.38864651152795
29.785198170132094
26.38081266811703
23.942717399078127
22.107134982438154
20.67281284937415
19.519299319106253
18.570055076513714
17.774096074967886
17.09614091195548
16.51099321192574
16.000176100360964
15.549830828069574
15.149357906344129
14.790511529599819
14.466780088357714
```

输出显示误差在减小。让我们绘制误差与训练轮数的关系图：

# 脚本 18:



plt.plot(error_list)

## 输出:

[<matplotlib.lines.Line2D at 0x7f2893892908>]

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_111_0.png)

你可以清楚地看到误差最初下降很快，然后变得非常缓慢。

现在让我们尝试对一个单一数据点进行预测：

# 脚本 19:

```
pred = predictions(w, b, X[900].reshape(1,2))
print(np.argmax(pred))
print(np.argmax(y[900]))
```

在上面的脚本中，我们选取索引为900的数据点，将其与权重和偏置一起传递给 predictions() 方法，然后我们可以找到预测结果和实际输出的索引。如果两个索引匹配，我们就可以说我们的预测是正确的。

## 输出:

| 1 |
|---|
| 1 |

输出显示预测和实际输出的索引都是1。因此，我们的预测是正确的。

## 练习 3.1

### 问题 1:

在一个具有三个输入特征、一个包含五个节点的隐藏层和一个包含三个可能值的输出层的神经网络中，连接输入到隐藏层的权重维度将是多少？请记住，输入数据的维度是 (m,3)，其中 m 是记录的数量。

1. [5,3]
2. [3,5]
3. [4,5]
4. [5,4]

### 问题 2:

在多类分类问题中，你在输出层使用哪种激活函数：

1. Sigmoid
2. 负对数似然
3. Relu
4. Softmax

### 问题 3:

具有隐藏层的神经网络能够找到：

1. 线性边界
2. 非线性边界
3. 以上所有
4. 以上都不是

## 练习 3.2

尝试在Python中从零开始实现一个多类分类神经网络，对以下包含三个类别的数据集进行分类。

```
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(42)

cat1 = np.random.randn(800, 2) + np.array([0, -2])
cat2 = np.random.randn(800, 2) + np.array([2, 2])
cat3 = np.random.randn(800, 2) + np.array([-3, -3])

X = np.vstack([cat1, cat2, cat3])

labels = np.array([0]*800 + [1]*800 + [2]*800)

y = np.zeros((2400, 3))

for i in range(2400):
    y[i, labels[i]] = 1

x1 = X[:,0]
x2 = X[:,1]

plt.figure(figsize=(10,7))
plt.scatter(x1, x2, c= y, cmap=plt.cm.coolwarm)
```

<matplotlib.collections.PathCollection at 0x7f288732e6d8>

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_114_0.png)

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_115_0.png)

# TensorFlow 和 Keras 简介

## 4.1. 简介

在本章中，你将接触到 TensorFlow Keras API，通过它你将能够创建用于分类和回归任务的全连接神经网络。本章我们将使用 TensorFlow 2.0 和 Keras API 来实现我们的脚本。从 TensorFlow 2.0 开始，Google 已正式将 Keras 作为运行 TensorFlow 脚本的主要 API。

我们知道监督学习问题可以分为两个主要子类：分类和回归。在分类问题中，你必须为数据记录预测一个预定义的标签，而对于回归，你必须预测一个特定的值。让我们首先看看如何在 TensorFlow 2.0 中创建一个用于分类的神经网络。

## 4.2. TensorFlow 中用于分类（二元输出）的神经网络

根据输出，分类问题可以进一步分为两种类型：二元分类和多类分类。在二元分类问题中，只能有两种可能的输出。例如，预测一次抛硬币的结果可以是两种可能值之一，即正面或反面。在多类分类问题中，可以有超过两种可能的输出。例如，一天中的时间（早晨、下午、晚上），一周中的某一天，或颜色等。

在本节中，你将了解如何执行具有二元输出的分类。你将根据某些特征（如方差、偏度、峰度和几张纸币图像的熵）来预测一张纸币是否为真钞。让我们立即开始。

以下脚本升级了现有的 TensorFlow 版本。我总是建议这样做。

### 脚本 1:

```
pip install --upgrade tensorflow
```

要检查你是否确实在运行 TensorFlow 2.0，请执行以下命令。

### 脚本 2:

```
import tensorflow as tf
print(tf.__version__)
```

你应该在输出中看到 2.x.x，如下所示：

## 输出:

```
2.1.0
```

# 导入所需的库

让我们导入所需的库。

### 脚本 3:

```
import seaborn as sns
import pandas as pd
import numpy as np

from tensorflow.keras.layers import Dense, Dropout, Activation
from tensorflow.keras.models import Model, Sequential
from tensorflow.keras.optimizers import Adam
```

### 导入数据集

我们在此处使用的数据集可以从以下 GitHub 资源免费下载。该数据集也可在随书附带的*资源*文件夹中找到。

## 脚本 4:

```
banknote_data = pd.read_csv("https://raw.githubusercontent.com/AbhiRoy96/Banknote-Authentication-UCI-Dataset/master/bank_notes.csv")
```

以下脚本绘制数据集的前五行。

## 脚本 5:

```
banknote_data.head()
```

## 输出:

| variance | skewness | curtosis | entropy | Target |
| --- | --- | --- | --- | --- |
| 3.62160 | 8.6661 | -2.8073 | -0.44699 | 0 |
| 4.54590 | 8.1674 | -2.4586 | -1.46210 | 0 |
| 3.86600 | -2.6383 | 1.9242 | 0.10645 | 0 |
| 3.45660 | 9.5228 | -4.0112 | -3.59440 | 0 |
| 0.32924 | -4.4552 | 4.5718 | -0.98880 | 0 |

输出显示我们的数据集包含五列。让我们看看数据集的形状。

## 脚本 6:

```
banknote_data.shape
```

输出显示我们的数据集有1,372行和5列。

## 输出:

```
(1372, 5)
```

让我们绘制一个计数图，以查看数据相对于我们要预测的类中值的分布情况。

## 脚本 7:

```
sns.countplot(x='Target', data=banknote_data)
```

**输出:**

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_118_0.png)

输出显示伪钞（由1表示）的数量略少于真钞的数量。

任务是根据前四列的值来预测 *Target* 列的值。让我们将数据分为特征和目标标签。

**脚本 8:**

```
X = banknote_data.drop(['Target'], axis=1).values
y = banknote_data[['Target']].values

print(X.shape)
print(y.shape)
```

**输出:**

```
(1372, 4)
(1372, 1)
```

变量 X 包含我们的特征集，而变量 y 包含目标标签。

## 将数据划分为训练集和测试集

深度学习模型通常在一组数据上进行训练，在另一组数据上进行测试。用于训练深度学习模型的数据集称为训练集，用于评估训练好的深度学习模型性能的数据集称为测试集。

我们将把总数据划分为80%的训练集和20%的测试集。以下脚本执行此任务。

## 脚本 9:

```
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.20, random_state=42)
```

在训练你的深度学习模型之前，通常一个好的做法是对数据进行缩放。以下脚本对训练集和测试集应用标准缩放。

## 脚本 10:

```
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_train = sc.fit_transform(X_train)
X_test = sc.transform(X_test)
```

# 创建神经网络

要创建一个神经网络，你可以使用 **tensorflow.keras.models** 模块中的 **Sequential** 类。要向模型添加层，你只需调用 add 方法并将你的层传递给它。要创建一个全连接层，你可以使用 **Dense** 类。

**Dense** 类的第一个参数是全连接层中的节点数，第二个参数是输入的维度。激活函数可以通过将一个字符串值传递给 Dense 类的 activation 属性来定义。需要提到的是，输入维度只需要传递给第一个全连接层。后续的全连接层可以根据前一层的节点数自动计算输入维度。



## 4.3. TensorFlow中用于分类（多类别输出）的神经网络

在多类别分类中，目标标签的数量大于2。在TensorFlow Keras中使用神经网络进行二分类和多类别分类的过程非常相似。你需要对二分类代码进行三处修改：

- 1. 将最终密集层的节点数更改为输出中的目标类别数。
- 2. 将最终密集层的激活函数从 **sigmoid** 更改为 **softmax**。
- 3. 将模型的compile方法中的损失函数从 **binary_crossentropy** 更改为 **categorical_crossentropy**。

# § 导入所需的库

以下脚本导入所需的库。

```
import seaborn as sns
import pandas as pd
import numpy as np

from tensorflow.keras.layers import Dense, Dropout, Activation
from tensorflow.keras.models import Model, Sequential
from tensorflow.keras.optimizers import Adam
```

### 导入数据集

以下脚本导入数据集。该数据集是**Seaborn**库的内置数据集。因此，你无需下载它。

```
iris_data = sns.load_dataset('iris')
iris_data.head()
```

**输出：**

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | setosa |

我们的数据集包含鸢尾花植物的不同属性以及植物的种类。使用前四个属性，我们需要预测植物的种类。可能有三种输出：setosa、versicolor和virginica。由于目标标签的数量大于二，因此此问题被视为多类别分类问题。

让我们将数据分为特征集和标签集。需要提及的是，TensorFlow神经网络处理的是数字。每当遇到文本数据时，我们必须将其转换为数字。我们的输出标签是文本形式。我们可以使用 **pd.get_dummies()** 方法将输出转换为独热编码的数字，如下所示：

**脚本 20：**

```
X = iris_data.drop(['species'], axis=1)
y = pd.get_dummies(iris_data.species, prefix='output')
X.head()
```

输出显示了特征集：

**输出：**

| | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| **0** | 5.1 | 3.5 | 1.4 | 0.2 |
| **1** | 4.9 | 3.0 | 1.4 | 0.2 |
| **2** | 4.7 | 3.2 | 1.3 | 0.2 |
| **3** | 4.6 | 3.1 | 1.5 | 0.2 |
| **4** | 5.0 | 3.6 | 1.4 | 0.2 |

以下脚本打印独热编码的输出目标标签。

**脚本 21：**

```
y.head()
```

输出的维度应为 R X O，其中 R 是记录数，O 是可能的目标变量数，在我们的案例中是3。

**输出：**

以下脚本定义了一个方法 **create_model**。该模型接受两个参数：**learning_rate** 和 **dropout_rate**。在模型内部，我们创建了一个 **Sequential** 类的对象，并向模型中添加了三个密集层。这些层分别包含12、6和1个节点。在每个密集层之后，我们添加一个dropout率为0.1的dropout层。

在每层后添加dropout层可以避免过拟合。模型创建后，通过compile方法进行编译。compile方法接受损失函数、优化器和度量作为参数。记住，对于二分类，最终密集层中的激活函数将是 **sigmoid**，而compile方法中的损失函数将是 **binary_crossentropy**。

**脚本 11：**

```
def create_model(learning_rate, dropout_rate):
    model = Sequential()
    model.add(Dense(12, input_dim=X_train.shape[1], activation='relu'))
    model.add(Dropout(dropout_rate))
    model.add(Dense(6, activation='relu'))
    model.add(Dropout(dropout_rate))
    model.add(Dense(1, activation='sigmoid'))
    
    adam = Adam(lr=learning_rate)
    model.compile(loss='binary_crossentropy', optimizer=adam,
                  metrics=['accuracy'])
    return model
```

接下来，我们需要定义默认的dropout率、学习率、批大小和epoch数。epoch数指的是整个数据集用于训练的次数，而批大小指的是在更新权重之前处理的记录数。

```
dropout_rate = 0.1
epochs = 20
batch_size = 4
learn_rate = 0.001
```

以下脚本创建我们的模型。

**脚本 12：**

```
model = create_model(learn_rate, dropout_rate)
```

你可以通过 **tensorflow.keras.utils** 模块的 **plot_model()** 方法查看你的模型架构。

**脚本 13：**

```
from tensorflow.keras.utils import plot_model
plot_model(model, to_file='model_plot1.png', show_shapes=True, show_layer_names=True)
```

**输出：**

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_121_0.png)

从上面的输出可以清楚地看到，输入层包含4个节点，第一个密集层的输入是4，而输出是12。类似地，第二个密集层的输入是12，而输出是6。最后，在最后一个密集层中，输入是6个节点，而输出是1，因为我们正在做二分类。另外，你可以看到在每个密集层之后都有一个dropout层。

要训练模型，你需要在模型对象上调用fit方法。fit方法接受训练特征和目标作为参数，以及批大小、epoch数和验证集划分。验证集划分指的是在训练期间对训练数据的划分。

**脚本 14：**

```
model_history = model.fit(X_train, y_train, batch_size=batch_size, epochs=epochs, validation_split=0.2,
verbose=1)
```

最后五个epoch的结果如下所示：

**输出：**

```
Epoch 15/20
877/877 [==============================] - 1s 1ms/sample - loss: 0.0230 - accuracy: 0.9943 - val_loss: 0.0067 - val_accuracy: 1.0000
Epoch 16/20
877/877 [==============================] - 1s 1ms/sample - loss: 0.0209 - accuracy: 0.9954 - val_loss: 0.0051 - val_accuracy: 1.0000
Epoch 17/20
877/877 [==============================] - 1s 1ms/sample - loss: 0.0204 - accuracy: 0.9977 - val_loss: 0.0040 - val_accuracy: 1.0000
Epoch 18/20
877/877 [==============================] - 1s 1ms/sample - loss: 0.0136 - accuracy: 0.9977 - val_loss: 0.0040 - val_accuracy: 1.0000
Epoch 19/20
877/877 [==============================] - 1s 1ms/sample - loss: 0.0234 - accuracy: 0.9954 - val_loss: 0.0047 - val_accuracy: 1.0000
Epoch 20/20
877/877 [==============================] - 1s 1ms/sample - loss: 0.0176 - accuracy: 0.9943 - val_loss: 0.0030 - val_accuracy: 1.0000
```

我们的神经网络现在已经训练完成。最后一个epoch的 "val_accuracy" 为1.0，这表明在训练集上，我们的神经网络进行预测的准确率达到了100%。

### § 评估神经网络性能

我们现在可以通过在测试集上进行预测来评估其性能。要在测试集上进行预测，请将测试集传递给模型的evaluate()方法，如下所示：

**脚本 15：**

```
accuracies = model.evaluate(X_test, y_test, verbose=1)

print(<<Test Score:>>, accuracies[0])
print(<<Test Accuracy:>>, accuracies[1])
```

**输出：**

```
275/275 [==============================] - 0s 374us/sample - 
loss: 0.0040 - accuracy: 1.0000
Test Score: 0.00397354013286531
Test Accuracy: 1.0
```

输出显示在测试集上的准确率为100%。显示了损失值0.00397。记住，损失值越低，准确率越高。

现在让我们绘制训练集和测试集上的准确率曲线，以查看我们的模型是否存在过拟合。

**脚本 16：**

```
import matplotlib.pyplot as plt

plt.plot(model_history.history['accuracy'], label = 'accuracy')
plt.plot(model_history.history['val_accuracy'], label = 'val_accuracy')
plt.legend(['train','test'], loc='lowerleft')
```

**输出：**

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_124_0.png)

上面的曲线在接近1的地方汇合，然后变得稳定，这表明我们的模型没有过拟合。

类似地，测试集和训练集的损失值可以按如下方式绘制：

**脚本 17：**

```
plt.plot(model_history.history['loss'], label = 'loss')
plt.plot(model_history.history['val_loss'], label = 'val_loss')
plt.legend(['train','test'], loc='upperleft')
```

**输出：**

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_125_0.png)

以上就是全部内容。你已成功训练了一个用于二分类输出的神经网络。在下一节中，你将深入了解如何为多类别分类创建一个密集连接的神经网络。



| | output_setosa | output_versicolor | output_virginica |
|---|---|---|---|
| 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 |
| 2 | 1 | 0 | 0 |
| 3 | 1 | 0 | 0 |
| 4 | 1 | 0 | 0 |

下面的脚本将我们的特征和标签集转换为 NumPy 数组，因为 TensorFlow 期望输入数据以 NumPy 数组的形式呈现。

## 脚本 22：

```
X = X.values
y = y.values
```

## 将数据划分为训练集和测试集

下面的脚本将数据划分为训练集和测试集，然后对两个集合执行标准缩放。

## 脚本 23：

```
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.20, random_state=42)
```

### 脚本 24：

```
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_train = sc.fit_transform(X_train)
X_test = sc.transform(X_test)
```

# § 创建神经网络模型

正如我之前所说，神经网络将与我们为二分类创建的类似。然而，在这种情况下，最终全连接层的激活函数将是 **softmax**。最终全连接层的节点数将等于目标标签的数量。编译方法中的损失函数将是 **categorical_crossentropy**。执行以下脚本来定义创建神经网络的方法。

### 脚本 25：

```
def create_model_multiple_outs(learning_rate, dropout_rate):
    model = Sequential()
    model.add(Dense(12, input_dim=X_train.shape[1], activation='relu'))
    model.add(Dropout(dropout_rate))
    model.add(Dense(6, activation='relu'))
    model.add(Dropout(dropout_rate))
    model.add(Dense(y_train.shape[1], activation='softmax'))
    
    adam = Adam(lr=learning_rate)
    model.compile(loss='categorical_crossentropy', optimizer=adam, metrics=['accuracy'])
    return model
```

下面的脚本定义了丢弃率、学习率、周期数和批处理大小。你可以调整这些值，看看是否能得到更好的结果。

### 脚本 26：

```
dropout_rate = 0.1
epochs = 50
batch_size = 1
learn_rate = 0.001
```

下面的脚本通过调用我们在脚本 25 中创建的 **create_model_multiple_outs()** 来创建实际模型。该脚本还打印神经网络模型的结构，如下所示。

### 脚本 27：

```
model = create_model_multiple_outs(learn_rate, dropout_rate)
from tensorflow.keras.utils import plot_model
plot_model(model, to_file='model_plot1.png', show_shapes=True, show_layer_names=True)
```

## 输出：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_130_0.png)

下面的脚本通过调用 **fit** 方法来训练模型。

### 脚本 28：

```
model_history = model.fit(X_train, y_train, batch_size=batch_size, epochs=epochs, validation_split=0.2, verbose=1)
```

## 输出：

```
Epoch 45/50
96/96 [==============================] - 0s 4ms/sample - loss: 0.1804 - accuracy: 0.9375 - val_loss: 0.1126 - val_accuracy: 0.9583
Epoch 46/50
96/96 [==============================] - 0s 4ms/sample - loss: 0.1591 - accuracy: 0.9479 - val_loss: 0.0994 - val_accuracy: 0.9583
Epoch 47/50
96/96 [==============================] - 0s 4ms/sample - loss: 0.1393 - accuracy: 0.9583 - val_loss: 0.1094 - val_accuracy: 0.9583
Epoch 48/50
96/96 [==============================] - 0s 4ms/sample - loss: 0.1692 - accuracy: 0.9375 - val_loss: 0.1017 - val_accuracy: 0.9583
Epoch 49/50
96/96 [==============================] - 0s 4ms/sample - loss: 0.1428 - accuracy: 0.9375 - val_loss: 0.1001 - val_accuracy: 0.9583
Epoch 50/50
96/96 [==============================] - 0s 4ms/sample - loss: 0.1248 - accuracy: 0.9792 - val_loss: 0.1081 - val_accuracy: 0.9583
```

输出显示了最后五个周期的结果。结果表明，在训练集上达到了 95.83% 的最终准确率。

# 评估神经网络模型

下面的脚本评估模型在测试集上的性能。

### 脚本 29：

```
accuracies = model.evaluate(X_test, y_test, verbose=1)
print("Test Score:", accuracies[0])
print("Test Accuracy:", accuracies[1])
```

## 输出：

```
30/30 [==============================] - 0s 3ms/sample - loss: 0.0560 - accuracy: 1.0000
Test Score: 0.0560462586581707
Test Accuracy: 1.0
```

输出显示我们的模型在测试集上达到了 100% 的准确率。

现在让我们绘制 50 个周期的准确率。

### 脚本 30：

```
import matplotlib.pyplot as plt
plt.plot(model_history.history['accuracy'], label = 'accuracy')
plt.plot(model_history.history['val_accuracy'], label = 'val_accuracy')
plt.legend(['train','test'], loc='lowerleft')
```

## 输出：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_132_0.png)

结果显示，在训练集上，我们的模型在第 45 个周期左右收敛。最终的训练和测试准确率几乎相同。因此，我们可以说我们的模型没有过拟合。

下面的脚本绘制训练集和测试集的损失值。

### 脚本 31：

```
import matplotlib.pyplot as plt
plt.plot(model_history.history['loss'], label = 'loss')
plt.plot(model_history.history['val_loss'], label = 'val_loss')
plt.legend(['train','test'], loc='upperleft')
```

## 输出：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_133_0.png)

现在你知道如何为二分类和多分类任务创建全连接神经网络了。在下一节中，你将看到如何为回归任务创建全连接神经网络。

# **4.4. TensorFlow 中用于回归的神经网络**

在回归任务中，你必须预测一个连续值，例如房屋价格、学生在特定考试中的分数、葡萄酒的质量等。

为分类和回归任务创建神经网络非常相似。以下是主要区别：

+   1.  与分类任务不同（你使用 Sigmoid 或 Softmax 激活函数），无需为最终全连接层指定激活函数。
+   2.  使用的损失函数不应是二分类或多分类交叉熵。相反，你可以使用均方误差作为损失函数。你也可以使用随机梯度下降等。
+   3.  回归任务的评估指标不能是准确率。你应该使用均方误差、平均绝对误差或均方根误差来评估神经网络在回归任务上的性能。

# § 导入所需的库

下面的脚本导入所需的库。

### 脚本 32：

```
import seaborn as sns
import pandas as pd
import numpy as np

from tensorflow.keras.layers import Dense, Dropout, Activation
from tensorflow.keras.models import Model, Sequential
from tensorflow.keras.optimizers import Adam
```

# § 导入数据集

下面的脚本导入本节的数据集。

## 输出：

```
wine_quality = pd.read_csv("https://raw.githubusercontent.com/shrikant-temburwar/Wine-Quality-Dataset/master/winequality-white.csv", sep=';')
```

### 脚本 33：

```
wine_quality.head()
```

## 输出：

| | fixed acidity | volatile acidity | citric acid | residual sugar | chlorides | free sulfur dioxide | total sulfur dioxide | density | pH | sulphates | alcohol | quality |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 7.0 | 0.27 | 0.36 | 20.7 | 0.045 | 45.0 | 170.0 | 1.0010 | 3.00 | 0.45 | 8.8 | 6 |
| 1 | 6.3 | 0.30 | 0.34 | 1.6 | 0.049 | 14.0 | 132.0 | 0.9940 | 3.30 | 0.49 | 9.5 | 6 |
| 2 | 8.1 | 0.28 | 0.40 | 6.9 | 0.050 | 30.0 | 97.0 | 0.9951 | 3.26 | 0.44 | 10.1 | 6 |
| 3 | 7.2 | 0.23 | 0.32 | 8.5 | 0.058 | 47.0 | 186.0 | 0.9956 | 3.19 | 0.40 | 9.9 | 6 |
| 4 | 7.2 | 0.23 | 0.32 | 8.5 | 0.058 | 47.0 | 186.0 | 0.9956 | 3.19 | 0.40 | 9.9 | 6 |

该数据集包含关于白葡萄酒的记录。记录包含诸如固定酸度、挥发性酸度、残余糖等特征，以及 1 到 10 个等级的葡萄酒质量。任务是根据其余特征预测葡萄酒质量。

下面的脚本将数据划分为特征和目标标签。



脚本 34：

```
X = wine_quality.drop(['quality'], axis=1).values
y = wine_quality[['quality']].values
```

## 将数据划分为训练集和测试集

以下脚本将数据划分为训练集和测试集。

脚本 35：

```
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.20, random_state=42)
```

以下脚本执行数据规范化。

脚本 36：

```
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_train = sc.fit_transform(X_train)
X_test = sc.transform(X_test)
```

## 创建用于回归的神经网络模型

以下脚本定义了一个方法 **create_model_regression()**，它返回一个具有三个密集层的 Sequential 模型。该模型包含四个密集层。前三个层分别有 100、50 和 25 个节点，而最后一个密集层（也是输出层）只有一个神经元，因为我们正在预测单个回归值。compile 方法中的损失函数是 **mean_squared_error**，而我们使用的度量指标是平均绝对误差。

脚本 37：

```
def create_model_regression(learning_rate, dropout_rate):

    model = Sequential()
    model.add(Dense(100, input_dim=X_train.shape[1], activation='relu'))
    model.add(Dropout(dropout_rate))
    model.add(Dense(50, activation='relu'))
    model.add(Dropout(dropout_rate))
    model.add(Dense(25, activation='relu'))
    model.add(Dropout(dropout_rate))
    model.add(Dense(1))

    adam = Adam(lr=learning_rate)
    model.compile(loss='mean_squared_error', optimizer=adam, metrics=['mae'])
    return model
```

以下脚本定义了批量大小、轮次、丢弃率和学习率。

脚本 38：

```
dropout_rate = 0.1
epochs = 50
batch_size = 1
learn_rate = 0.001
```

最后，下面的脚本通过调用 **create_model_regression()** 方法创建用于回归的神经网络模型。模型的架构显示在输出中：

脚本 39：

```
model = create_model_regression(learn_rate, dropout_rate)
from tensorflow.keras.utils import plot_model
plot_model(model, to_file='model_plot1.png', show_shapes=True, show_layer_names=True)
```

输出：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_137_0.png)

要训练模型，我们同样需要调用 **fit** 方法，如下所示：

脚本 40：

```
model_history = model.fit(X_train, y_train, batch_size=batch_size, epochs=epochs, validation_split=0.2, verbose=1)
```

输出：

```
Epoch 45/50
3134/3134 [==============================] - 10s 3ms/sample - loss: 0.3416 - mae: 0.4475 - val_loss: 0.4684 - val_mae: 0.5139
Epoch 46/50
3134/3134 [==============================] - 10s 3ms/sample - loss: 0.3382 - mae: 0.4462 - val_loss: 0.4777 - val_mae: 0.5140
Epoch 47/50
3134/3134 [==============================] - 11s 3ms/sample - loss: 0.3407 - mae: 0.4439 - val_loss: 0.4795 - val_mae: 0.5140
Epoch 48/50
3134/3134 [==============================] - 11s 3ms/sample - loss: 0.3276 - mae: 0.4421 - val_loss: 0.4620 - val_mae: 0.5104
Epoch 49/50
3134/3134 [==============================] - 11s 4ms/sample - loss: 0.3359 - mae: 0.4404 - val_loss: 0.4764 - val_mae: 0.5217
Epoch 50/50
3134/3134 [==============================] - 10s 3ms/sample - loss: 0.3334 - mae: 0.4392 - val_loss: 0.4758 - val_mae: 0.5196
```

输出显示在训练集上达到了 0.51 的平均绝对误差。

## 评估神经网络性能

以下脚本评估我们回归模型的性能。

脚本 41：

```
accuracies = model.evaluate(X_test, y_test, verbose=1)

print("Test Score:", accuracies[0])
print("Test MAE:", accuracies[1])
```

输出：

```
980/980 [==============================] - 0s 169us/sample - loss: 0.5045 - mae: 0.5312
Test Score: 0.5045385690367952
Test MAE: 0.53124046
```

在测试集上获得了 0.53 的平均绝对误差值。

最后，我们可以绘制训练集和测试集的平均绝对误差值。

脚本 42：

```
import matplotlib.pyplot as plt

plt.plot(model_history.history['mae'], label='mae')
plt.plot(model_history.history['val_mae'], label='val_mae')
plt.legend(['train', 'test'], loc='lower left')
```

输出：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_139_0.png)

由于训练集的 MAE 值略低于测试集，我们可以说我们的模型存在过拟合。为了减少过拟合，可以尝试增加丢弃率。

## 练习 4.1

**问题 1：**

以下哪些损失函数可用于回归问题：

- 1. 二元交叉熵
- 2. 分类交叉熵
- 3. 对数似然
- 4. 以上都不是

**问题 2：**

我们说一个模型在以下情况下是过拟合的：

- 1. 测试集上的结果优于训练集上的结果
- 2. 测试集和训练集上的结果相似
- 3. 训练集上的结果优于测试集上的结果
- 4. 以上都不是

**问题 3：**

在输出层中，神经元的数量取决于：

- 1. 问题的类型
- 2. 可能的输出数量
- 3. 激活函数
- 4. 损失函数

## 练习 4.2

```
import seaborn as sns
import pandas as pd
import numpy as np

from tensorflow.keras.layers import Dense, Dropout, Activation
from tensorflow.keras.models import Model, Sequential
from tensorflow.keras.optimizers import Adam
diamond_data = sns.load_dataset('diamonds')
diamond_data.head()
```

|      | carat | cut    | color | clarity | depth | table | price | x    | y    | z    |
|------|-------|--------|-------|---------|-------|-------|-------|------|------|------|
| 0    | 0.23  | Ideal  | E     | SI2     | 61.5  | 55.0  | 326   | 3.95 | 3.98 | 2.43 |
| 1    | 0.21  | Premium| E     | SI1     | 59.8  | 61.0  | 326   | 3.89 | 3.84 | 2.31 |
| 2    | 0.23  | Good   | E     | VS1     | 56.9  | 65.0  | 327   | 4.05 | 4.07 | 2.31 |
| 3    | 0.29  | Premium| I     | VS2     | 62.4  | 58.0  | 334   | 4.20 | 4.23 | 2.63 |
| 4    | 0.31  | Good   | J     | SI2     | 63.3  | 58.0  | 335   | 4.34 | 4.35 | 2.75 |

使用上述钻石数据集中的所有其他特征来预测钻石的价格。

**提示：** 使用独热编码将分类变量转换为数值变量。

# 5. 卷积神经网络

## 5.1. 简介

在前面的章节中，你研究了如何为分类和回归任务开发简单的、全连接的神经网络。全连接神经网络是所有神经网络中最简单的，其中前一层的所有神经元都与下一层的所有神经元相连。当输入数据是表格数据时，这种神经网络很有用。然而，对于输入数据不是表格数据（例如图像、文本、语音笔记和序列数据）的更高级问题，已经开发出了更复杂的神经网络。卷积神经网络 (CNN) 就是这样一种神经网络。

CNN 是一种用于对空间数据进行分类的神经网络。例如，图像、序列等。在图像中，每个像素都以某种方式与其他像素相关。只看一个像素，你无法猜出图像内容。相反，你必须查看完整的图像才能猜出图像。CNN 正是这样做的。它使用内核或特征来检测图像中的特征。这些图像的组合形成了完整的图像，然后可以使用全连接的神经网络进行分类。卷积神经网络中涉及的步骤将在下一节中进行解释。

## 5.2. 使用 CNN 进行图像分类

在本章中，你将看到如何使用 CNN 进行图像分类。在我们继续了解使用卷积神经网络进行图像分类的步骤之前，我们首先需要了解计算机如何看到图像。

### 5.2.1. 计算机如何看到图像？

当人类看到图像时，他们会看到线条、圆形、正方形和不同的形状。然而，计算机以不同的方式看待图像。对于计算机来说，图像不过是按某种方式排列的二维像素集合。对于灰度图像，



## 5.2.2. 卷积运算

卷积运算是使用卷积神经网络进行图像分类的第一步。

在卷积运算中，你有一个图像和一个特征检测器。特征检测器的值是随机初始化的。特征检测器在图像上从左向右移动。特征检测器中的值与图像中相应的值相乘，然后将特征检测器中的所有值相加。得到的结果值被添加到特征图中。

例如，看下面的图片：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_143_0.png)

在上面的示意图中，我们有一个 7 x 7 的输入图像。特征检测器的大小为 3 x 3。特征检测器被放置在输入图像的左上角，然后特征检测器中的像素值与输入图像中的像素值相乘。然后将结果相加。接着，特征检测器向右移动 N 步。这里，N 指的是步幅。步幅基本上是特征检测器从左到右，然后从上到下移动的步数，以便为特征图找到一个新值。

实际上，存在多个特征检测器。如下图所示：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_143_1.png)

每个特征检测器负责检测图像中的特定特征。

## 5.2.3. ReLu 运算

在 ReLu 运算中，你只需对卷积运算生成的特征图应用 ReLu 激活函数。卷积运算给我们线性值。执行 ReLu 运算的目的是在图像中引入非线性。

在 ReLu 运算中，特征图中的所有负值都被替换为 0。所有正值保持不变。

假设我们有以下特征图：

| -4 | 2 | 1 | -2 |
| --- | --- | --- | --- |
| 1 | -1 | 8 | 0 |
| 3 | -3 | 1 | 4 |
| 1 | 0 | 1 | -2 |

当对特征图应用 ReLu 函数时，生成的特征图如下所示：

| 0 | 2 | 1 | 0 |
| --- | --- | --- | --- |
| 1 | 0 | 8 | 0 |
| 3 | 0 | 1 | 4 |
| 1 | 0 | 1 | 0 |

## 5.2.4. 池化运算

执行池化运算是为了在特征图中引入空间不变性。池化运算在卷积和 ReLu 运算之后进行。

让我们先理解什么是空间不变性。如果你看下面的三张图片，你可以很容易地识别出这些图片包含猎豹。

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_145_0.png)

尽管第二张图片方向错位，第三张图片变形，但我们仍然能够根据某些特征识别出所有三张图片都包含猎豹。

池化做的正是这件事。在池化中，我们有一个特征图，然后有一个可以是任意大小的池化过滤器。接下来，我们将池化过滤器在特征图上移动并应用池化运算。池化运算有很多种，如最大池化、最小池化和平均池化。在最大池化中，我们从池化过滤器中选择最大值。池化不仅引入了空间不变性，还减小了图像的大小。

看下面的图片。在第3行和第4行、第1列和第2列中，我们有四个值 1, 0, 1, 4。当我们对这四个像素应用最大池化时，将选择最大值，即你可以在池化特征图中看到 4。

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_145_1.png)

## 5.2.5. 展平与全连接层

为了从图像中找到更多特征，池化特征图被展平形成一个一维向量，如下图所示：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_146_0.png)

这个一维向量然后被用作你在第4章看到的密集或全连接神经网络层的输入。如下图所示：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_146_1.png)

## 5.2.6. 使用 TensorFlow Keras 实现 CNN

在本节中，你将看到如何在 TensorFlow Keras 中实现用于图像分类的 CNN。我们将创建一个 CNN，能够将时尚物品（如衬衫、裤子、长裤和凉鞋）的图像分类到10个预定义类别中的一个。那么，事不宜迟，我们开始吧。

执行以下脚本以确保你正在运行最新版本的 TensorFlow。

### 脚本 1:

```
pip install --upgrade tensorflow

import tensorflow as tf
print(tf.__version__)
```

## 输出:

```
2.2.0-rc1
```

以下脚本导入所需的库和类。

### 脚本 2:

```
import numpy as np
import matplotlib.pyplot as plt

from tensorflow.keras.layers import Input,Conv2D, Dense, Flatten, Dropout, MaxPool2D

from tensorflow.keras.models import Model
```

以下脚本下载 Fashion MNIST 数据集，该数据集包含不同时尚物品的图像及其标签。脚本将数据分为训练图像和训练标签，以及测试图像和测试标签。

### 脚本 3:

```
mnist_data = tf.keras.datasets.fashion_mnist

(training_images, training_labels), (test_images, test_labels) = mnist_data.load_data()
```

我们数据集中的图像是灰度图像，每个像素值在 0 到 255 之间。以下脚本将像素值标准化到 0 和 1 之间。

## 脚本 4:

```
training_images, test_images = training_images/255.0, test_images/255.0
```

让我们打印训练数据的形状。

## 脚本 5:

```
print(training_images.shape)
```

## 输出:

```
(60000, 28, 28)
```

上面的输出显示我们的训练数据集包含6万条记录（图像）。每张图像宽28像素，高28像素。

让我们从测试集中随机打印一张图像：

## 脚本 6:

```
plt.figure()
plt.imshow(test_images[9])
plt.colorbar()
plt.grid(False)
plt.show()
```

## 输出:

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_149_0.png)

输出显示我们测试集中的第9张图像是运动鞋的图像。

下一步是改变输入图像的维度。Keras 中的 CNN 期望数据格式为 宽度-高度-通道。我们的图像包含宽度和高度，但没有通道。由于图像是灰度的，我们将图像通道设置为1，如下脚本所示：

## 脚本 7:

```
training_images = np.expand_dims(training_images, -1)
test_images = np.expand_dims(test_images, -1)
print(training_images.shape)
```

## 输出:

```
(60000, 28, 28, 1)
```

下一步是找到输出类别的数量。这个数字将用于定义输出层中的神经元数量。

## 脚本 8:

```
output_classes = len(set(training_labels))
print("Number of output classes is: ", output_classes)
```

## 输出:

```
Number of output classes is: 10
```

正如预期的那样，我们数据集中的输出类别数量是10。

让我们打印训练集中单个图像的形状。

## 脚本 9:

```
training_images[0].shape
```

## 输出:

```
(28, 28, 1)
```

单个图像的形状是 (28, 28, 1)。这个形状将用于训练我们的卷积神经网络。以下脚本为我们的卷积神经网络创建模型。

## 脚本 10:

```
input_layer = Input(shape = training_images[0].shape )

conv1 = Conv2D(32, (3,3), strides = 2, activation= 'relu')(input_layer)

maxpool1 = MaxPool2D(2, 2)(conv1)

conv2 = Conv2D(64, (3,3), strides = 2, activation= 'relu')(maxpool1)

flat1 = Flatten()(conv2)

drop1 = Dropout(0.2)(flat1)

dense1 = Dense(512, activation = 'relu')(drop1)

drop2 = Dropout(0.2)(dense1)
```



output_layer = Dense(output_classes, activation='softmax')(drop2)

model = Model(input_layer, output_layer)

该模型包含一个输入层、两个卷积层、一个展平层、一个隐藏全连接层和一个输出层。第一个卷积层有32个滤波器，而第二个卷积层有64个。两个卷积层的核大小均为3x3，步幅为2。在第一个卷积层之后，还定义了一个大小为2x2、步幅为2的最大池化层。

需要指出的是，在定义模型层时，我们使用了Keras函数式API。使用Keras函数式API时，要将前一层与后一层连接，需要将前一层的名称传递在后一层末尾的括号内。

以下代码行用于编译模型。

## 脚本 11：

```
model.compile(optimizer='adam', loss='sparse_categorical_crossentropy', metrics=['accuracy'])
```

最后，执行以下脚本以打印模型架构。

## 脚本 12：

```
from tensorflow.keras.utils import plot_model
plot_model(model, to_file='model_plot1.png', show_shapes=True, show_layer_names=True)
```

## 输出：

![model_plot1](img/f06a4f1decb50a3b9ab18c5b52ec93bf_152_0.png)

以下脚本用于训练图像分类模型。

## 脚本 13：

```
model_history = model.fit(training_images, training_labels, epochs=20, validation_data=(test_images, test_labels), verbose=1)
```

最后五个训练周期的输出结果如下所示。

## 输出：

```
Epoch 16/20
1875/1875 [==============================] - 5s 2ms/step - loss: 0.2318 - accuracy: 0.9107 - val_loss: 0.3217 - val_accuracy: 0.8843
Epoch 17/20
1875/1875 [==============================] - 4s 2ms/step - loss: 0.2269 - accuracy: 0.9129 - val_loss: 0.3268 - val_accuracy: 0.8870
Epoch 18/20
1875/1875 [==============================] - 4s 2ms/step - loss: 0.2224 - accuracy: 0.9147 - val_loss: 0.3370 - val_accuracy: 0.8814
Epoch 19/20
1875/1875 [==============================] - 4s 2ms/step - loss: 0.2164 - accuracy: 0.9174 - val_loss: 0.3279 - val_accuracy: 0.8846
Epoch 20/20
1875/1875 [==============================] - 4s 2ms/step - loss: 0.2112 - accuracy: 0.9192 - val_loss: 0.3277 - val_accuracy: 0.8882
```

让我们绘制模型的训练准确率和测试准确率曲线。

## 脚本 14：

```
import matplotlib.pyplot as plt

plt.plot(model_history.history['accuracy'], label='accuracy')
plt.plot(model_history.history['val_accuracy'], label='val_accuracy')
plt.legend(['train','test'], loc='lower left')
```

以下输出显示训练准确率更高，而测试准确率在达到88%后开始趋于平稳。我们可以说我们的模型存在过拟合现象。

## 输出：

![accuracy_plot](img/f06a4f1decb50a3b9ab18c5b52ec93bf_154_0.png)

让我们对测试集中的其中一张图像进行预测。预测图像9的标签。我们知道图像9包含一只运动鞋，正如我们之前通过绘制图像所看到的。

## 脚本 15：

```
output = model.predict(test_images)
prediction = np.argmax(output[9])
print(prediction)
```

## 输出：

7

输出结果为数字7。由于深度学习算法仅处理数字，因此输出将始终是数字。这些数字对应以下标签。

- 0：T恤/上衣
- 1：裤子
- 2：套衫
- 3：连衣裙
- 4：外套
- 5：凉鞋
- 6：衬衫
- 7：运动鞋
- 8：包
- 9：短靴

上面的列表显示数字7对应运动鞋。因此，我们的CNN预测是正确的。

在本章中，你看到了卷积神经网络在图像分类中的应用。CNN也用于序列问题，如句子分类和股市预测。在第7章中，你将了解如何使用一维卷积神经网络进行文本评论的情感分类任务。

## 练习 5.1

### 问题 1

输入图像到卷积神经网络的输入形状应该是什么？

1. 宽度，高度
2. 高度，宽度
3. 通道数，宽度，高度
4. 宽度，高度，通道数

### 问题 2

池化层用于在以下情况下选择正确的特征：

1. 图像被反转
2. 图像被扭曲
3. 图像被压缩
4. 以上所有

### 问题 3

ReLU激活函数用于引入：

1. 线性
2. 非线性
3. 二次性
4. 以上都不是

## 练习 5.2

使用CFAR 10图像数据集执行图像分类以识别图像。数据集如下：

```
cifar_dataset = tf.keras.datasets.cifar10
```

![cifar10_dataset](img/f06a4f1decb50a3b9ab18c5b52ec93bf_157_0.png)

## 使用循环神经网络（RNN）进行序列分类

### 6.1. 什么是RNN和LSTM？

本节解释什么是循环神经网络（RNN），RNN存在什么问题，以及如何使用长短期记忆网络（LSTM）来解决RNN的问题。

#### 6.1.1. 什么是RNN？

循环神经网络，也标记为RNN，是一种用于处理本质上是序列数据的神经网络。序列数据是一种数据类型，其中时间步T的数据值依赖于小于T的时间步的数据值。例如，声波、文本句子、股票市场价格等。在股市价格预测问题中，给定日期的股票开盘价取决于前几天的股票开盘价。

循环神经网络与简单神经网络架构的区别如下图所示：

![RNN_vs_Simple_NN](img/f06a4f1decb50a3b9ab18c5b52ec93bf_157_1.png)

在循环神经网络中，每个时间步，神经元的先前输出也会通过权重向量与当前输入相乘。从上图可以清楚地看到，神经元的输出被循环反馈到下一个时间步。下图进一步阐明了这个概念：

![RNN_unfolded](img/f06a4f1decb50a3b9ab18c5b52ec93bf_158_0.png)

这里，我们有一个具有一个输入和一个输出的单个神经元。右侧展示了循环神经网络所遵循的过程展开。你可以看到，在时间步t，输入乘以权重向量U，而时间t-1的先前输出，即St-1，乘以权重向量W，输入向量XU与SW的和成为时间T的输出。这就是循环神经网络捕获序列信息的方式。

#### 6.1.2. RNN的问题

循环神经网络的一个问题是，虽然它可以捕获较短的序列，但它往往会遗忘较长的序列。

例如，预测以下句子中缺失的单词更容易，因为关键词“Birds”出现在同一个句子中。

“Birds fly in the ___.”

RNN可以很容易地猜出这里的缺失单词是“Clouds”。

*然而，RNN无法记住像下面这样的较长序列……*

“Mike grew up in France. He likes to eat cheese, he plays piano............and he speaks______fluently”.

在这里，RNN只有在记住第一个句子，即“Mike grew up in France”的情况下，才能猜出缺失的单词是“French”。

循环神经网络由多个循环层组成，这导致了梯度消失问题。梯度消失问题是指在循环层的反向传播过程中，早期层的梯度变得无限小，这实际上使得神经网络的初始层无法学习任何东西。

为了解决这个问题，已经开发出一种特殊类型的循环神经网络，即长短期记忆（LSTM）网络。

#### 6.1.3. 什么是LSTM？

LSTM是一种RNN，能够记忆较长的序列，因此是序列任务中最常用的RNN之一。

在LSTM中，循环单元中不是单个单元，而是有四个交互单元，即一个遗忘门、一个输入门、一个更新门和一个输出门。LSTM单元的整体架构如下图所示：

![LSTM_cell](img/f06a4f1decb50a3b9ab18c5b52ec93bf_159_0.png)

**LSTM：单输入 - 单输出**

让我们简要讨论LSTM的所有组成部分：

**单元状态**

LSTM中的单元状态负责记忆长序列。下图描述了单元状态：



单元状态包含了序列中所有先前单元的数据。LSTM能够向单元状态添加或移除信息。换句话说，LSTM告诉单元状态应该记住先前信息的哪一部分，以及应该忘记哪些信息。

## 遗忘门

遗忘门基本上告诉单元状态从上一步的信息中保留哪些信息，以及忘记哪些信息。遗忘门的工作原理和计算公式如下：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_160_1.png)

## 输入门

遗忘门用于决定记住或忘记哪些信息。输入门则负责更新或向单元状态添加任何新信息。输入门包含两个部分：一个输入层决定单元状态的哪一部分将被更新，以及一个tanh层实际创建一个新的值向量，该向量将被添加到单元状态中或用于替换其中的值。输入门的工作原理如下图所示：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_161_0.png)

## 更新门

遗忘门决定了忘记什么，输入门决定了向单元状态添加什么。下一步是实际执行这两个操作。更新门基本上用于执行这两个操作。更新门的功能和方程如下：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_161_1.png)

## 输出门

最后，你有输出门，它输出一个隐藏状态和一个输出，就像普通的循环神经网络一样。LSTM节点的额外输出是单元状态，它在序列的所有节点之间运行。输出门的方程和功能如下图所示：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_162_0.png)

在接下来的章节中，你将看到如何使用LSTM来解决不同类型的序列问题。

## 6.2. 序列问题的类型

序列问题可以大致分为四类：

- 1. 一对一序列问题
- 2. 一对多序列问题
- 3. 多对一序列问题
- 4. 多对多序列问题

下图区分了不同类型的序列问题。

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_162_1.png)

### 6.2.1. 一对一序列问题

在一对一序列问题中，输入只有一个时间步，而你需要预测输出的单个时间步。一对一序列问题的一个完美例子是图像标注，其中输入是一幅图像，你需要找到该图像的标签或名称。

让我们看一个使用Keras库通过LSTM解决一对一序列问题的简单例子。

我们将在本章中使用Google Colab笔记本运行脚本。如何通过Google Colab运行脚本的详细说明在第1章中给出。

我们要采取的第一个行动是通过执行以下脚本将TensorFlow库升级到最新版本。

#### 脚本1：

```
pip install --upgrade tensorflow
```

为了运行本章中的脚本，你必须拥有一个版本大于2.0的TensorFlow。你可以使用以下命令检查TensorFlow版本。

#### 脚本2：

```
import tensorflow as tf
print(tf.__version__)
```

## 输出：

```
2.2.0-rc3
```

接下来，我们将导入运行本节脚本所需的库。

#### 脚本3：

```
import numpy as np
import matplotlib.pyplot as plt
from tensorflow.keras.layers import Input, Activation, Dense,
Flatten, Dropout, Flatten, LSTM
from tensorflow.keras.models import Model
```

让我们创建我们的数据集。在我们的数据集中，输入特征集每个时间步只有一个时间步和两个特征。以下脚本创建了我们的特征集X和标签集y。

#### 脚本4：

```
X1 = list()
X2 = list()

X = list()
y = list()

X1 = [(x+1)*4 for x in range(25)]
X2 = [(x+1)*5 for x in range(25)]

y = [x1*x2 for x1,x2 in zip(X1,X2)]

y = np.array(y)
```

让我们打印我们的特征集和标签。

### 脚本5：

```
X = np.column_stack((X1, X2))
print(X)
print(y)
```

## 输出：

```
[[ 4 5]
 [ 8 10]
 [ 12 15]
 [ 16 20]
 [ 20 25]
 [ 24 30]
 [ 28 35]
 [ 32 40]
 [ 36 45]
 [ 40 50]
 [ 44 55]
 [ 48 60]
 [ 52 65]
 [ 56 70]
 [ 60 75]
 [ 64 80]
 [ 68 85]
 [ 72 90]
 [ 76 95]
 [ 80 100]
 [ 84 105]
 [ 88 110]
 [ 92 115]
 [ 96 120]
 [100 125]]
[ 20 80 180 320 500 720 980 1280 1620 2000 2420 2880 3380 3920 4500 5120 5780 6480 7220 8000
 8820 9680 10580 11520 12500]
```

你可以看到特征集中的每条记录都包含两个特征。第一个特征包含一个4的倍数，第二个特征包含一个5的倍数。输出标签则简单地包含这两个特征的乘积。

TensorFlow Keras库中的LSTM期望数据集具有三维形状，即记录数、每个记录的时间步数和每个时间步的特征数。我们的输入特征集有25条记录，每个记录有一个时间步，每个时间步有两个特征。以下脚本重塑了我们的输入特征集。

### 脚本6：

```
X = np.array(X).reshape(25, 1, 2)
X.shape
```

## 输出：

```
(25, 1, 2)
```

最后，现在我们可以创建我们的LSTM神经网络了。第一层是输入层，我们在这里指定每条记录的形状。每条记录由一个时间步和每个时间步的2个特征组成。

接下来，我们创建三个LSTM层，分别有100、50和25个节点。使用的激活层是ReLu层。最后，我们有一个包含10个节点的密集层和一个输出层，它也是一个密集层，只有1个节点，因为我们想预测单个值。

### 脚本7：

```
input_layer = Input(shape = (1,2))
lstm1 = LSTM(100, activation='relu', return_sequences=True)
(input_layer)
lstm2 = LSTM(50, activation='relu', return_sequences=True)
(lstm1)
lstm3 = LSTM(25, activation='relu') (lstm2)
dense1 = Dense(10, activation='relu')(lstm3)
output_layer = Dense(1)(dense1)
model = Model(input_layer, output_layer)
model.compile(optimizer='adam', loss='mse')
```

让我们绘制我们的神经网络。

### 脚本8：

```
from tensorflow.keras.utils import plot_model
plot_model(model, to_file='model_plot1.png', show_shapes=True, show_layer_names=True)
```

## 输出：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_166_0.png)

你可以看到输入有一个时间步和两个特征，而最后一层有一个单一的输出。以下脚本训练我们的模型。

### 脚本9：

```
model_history = model.fit(X, y, epochs=1000, verbose=1)
```

下面的输出显示了在第1000<sup>th</sup>个周期结束时的损失值。

## 输出：

```
Epoch 997/1000
1/1 [==============================] - 0s 3ms/step - loss: 3009.5291
Epoch 998/1000
1/1 [==============================] - 0s 1ms/step - loss: 2981.4268
Epoch 999/1000
1/1 [==============================] - 0s 784us/step - loss: 2954.3359
Epoch 1000/1000
1/1 [==============================] - 0s 1ms/step - loss: 2950.4763
```

我们也可以借助以下脚本绘制损失曲线：

### 脚本10：

```
import matplotlib.pyplot as plt

plt.plot(model_history.history['loss'], label = 'loss') plt.legend(['train'], loc='top right')
```

你可以看到损失在200<sup>th</sup>个周期之前下降，然后曲线变得平缓。

## 输出：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_168_0.png)

现在让我们在单条记录上进行预测。我们的测试记录有两个特征104和130。因此，实际输出应该是这两个数字的乘积，即13,520。

### 脚本11：

```
X_test = np.array([104,130]) # 13520
X_test = X_test.reshape((1, 1, 2))
y_pred = model.predict(X_test, verbose=0)
print(y_pred)
```

## 输出：

```
[[13229.459]]
```

输出显示我们的模型预测104和130的乘积为13,229，这与13,250非常接近。

### 6.2.2. 多对一序列问题

在多对一问题中，输入特征集有多个时间步，但输出只有一个值。文本分类是多对一问题的经典例子。



序列问题。例如，模型的输入是一个句子或一串词语，而输出是文本的情感，如快乐、悲伤、中性等。

让我们看一个如何使用Keras解决多对一序列问题的例子。首先，我们创建特征集。我们的输入数据集将包含两个特征。第一个特征是从4到160的4的倍数，而第二个特征是从5到200的5的倍数。

## 脚本 12：

```
X1 = np.array([x+4 for x in range(0, 160, 4)])
print(X1)

X2 = np.array([x+5 for x in range(0, 200, 5)])
print(X2)
```

## 输出：

```
[ 4 8 12 16 20 24 28 32 36 40 44 48 52 56 60 64 68 72 76 80 84 88 92 96 100 104 108 112 116 120 124 128 132 136 140 144 148 152 156 160]
[ 5 10 15 20 25 30 35 40 45 50 55 60 65 70 75 80 85 90 95 100 105 110 115 120 125 130 135 140 145 150 155 160 165 170 175 180 185 190 195 200]
```

接下来，我们将两个特征堆叠在一起。

## 脚本 13：

```
X = np.column_stack((X1, X2))
print(X)
```

## 输出：

```
[[  4  5]
 [  8 10]
 [ 12 15]
 [ 16 20]
 [ 20 25]
 [ 24 30]
 [ 28 35]
 [ 32 40]
 [ 36 45]
 [ 40 50]
 [ 44 55]
 [ 48 60]
 [ 52 65]
 [ 56 70]
 [ 60 75]
 [ 64 80]
 [ 68 85]
 [ 72 90]
 [ 76 95]
 [ 80 100]
 [ 84 105]
 [ 88 110]
 [ 92 115]
 [ 96 120]
 [100 125]
 [104 130]
 [108 135]
 [112 140]
 [116 145]
 [120 150]
 [124 155]
 [128 160]
 [132 165]
 [136 170]
 [140 175]
 [144 180]
 [148 185]
 [152 190]
 [156 195]
 [160 200]]
```

最后，我们重塑特征集，使每个记录包含两个时间步，每个时间步包含两个特征。

## 脚本 14：

```
X = np.array(X).reshape(20, 2, 2)
print(X)
```

## 输出：

```
[[[ 4 5]
  [ 8 10]]

 [[ 12 15]
  [ 16 20]]

 [[ 20 25]
  [ 24 30]]

 [[ 28 35]
  [ 32 40]]

 [[ 36 45]
  [ 40 50]]

 [[ 44 55]
  [ 48 60]]

 [[ 52 65]
  [ 56 70]]

 [[ 60 75]
  [ 64 80]]

 [[ 68 85]
  [ 72 90]]

 [[ 76 95]
  [ 80 100]]

 [[ 84 105]
  [ 88 110]]

 [[ 92 115]
  [ 96 120]]

 [[100 125]
  [104 130]]

 [[108 135]
  [112 140]]

 [[116 145]
  [120 150]]

 [[124 155]
  [128 160]]

 [[132 165]
  [136 170]]

 [[140 175]
  [144 180]]

 [[148 185]
  [152 190]]

 [[156 195]
  [160 200]]]
```

输出就是每个输入记录中两个时间步的两个特征之和。

## 脚本 15：

```
y = [sum(y) for y in [sum(x) for x in X]]
y = np.array(y)
print(y)
```

## 输出：

```
[ 27 63 99 135 171 207 243 279 315 351 387 423 459 495 531 567 603 639 675 711]
```

接下来，我们将创建神经网络。这个神经网络与我们在前一节中创建的神经网络非常相似。然而，这里的输入层形状不同，因为我们有两个输入步，而不是一个，每个输入步有两个特征。

## 脚本 16：

```
input_layer = Input(shape = (2,2))
lstm1 = LSTM(100, activation='relu', return_sequences=True)(input_layer)
lstm2 = LSTM(50, activation='relu', return_sequences=True)(lstm1)
lstm3 = LSTM(25, activation='relu')(lstm2)
dense1 = Dense(10, activation='relu')(lstm3)
output_layer = Dense(1)(dense1)
model = Model(input_layer, output_layer)
model.compile(optimizer='adam', loss='mse')
```

以下脚本展示了我们模型的架构。

## 脚本 17：

```
from tensorflow.keras.utils import plot_model
plot_model(model, to_file='model_plot1.png', show_shapes=True, show_layer_names=True)
```

输出：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_173_0.png)

最后，执行以下脚本来训练模型。

## 脚本 18：

```
model_history = model.fit(X, y, epochs=1000, verbose=1)
```

第1000个epoch结束时达到的损失值如下所示：

## 输出：

```
Epoch 996/1000
1/1 [==============================] - 0s 1ms/step - loss: 0.0318
Epoch 997/1000
1/1 [==============================] - 0s 811us/step - loss: 0.0316
Epoch 998/1000
1/1 [==============================] - 0s 892us/step - loss: 0.0315
Epoch 999/1000
1/1 [==============================] - 0s 782us/step - loss: 0.0314
Epoch 1000/1000
1/1 [==============================] - 0s 766us/step - loss: 0.0313
```

我们还可以使用以下脚本绘制损失值随epoch变化的曲线图。

## 脚本 19：

```
import matplotlib.pyplot as plt

plt.plot(model_history.history['loss'], label = 'loss')
plt.legend(['train'], loc='top right')
```

## 输出：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_174_0.png)

你可以看到，最小的误差值在大约第60个epoch时达到。

让我们测试我们的代码。我们有一个测试记录，包含两个时间步，每个时间步有两个特征。实际输出值是859。

## 脚本 20：

```
X_test = np.array([[200, 225],  # 859
                   [204, 230]])
X_test = X_test.reshape((1, 2, 2))
y_pred = model.predict(X_test, verbose=0)
print(y_pred)
```

我们的模型预测值为860.60，与859极为接近，这表明我们的模型运行得非常完美。

## 输出：

```
[[860.6011]]
```

### 6.2.3. 一对多序列问题

在一对多序列问题中，你拥有一个包含单个时间步的输入，而输出包含多个时间步。例如，图像到文本描述是一对多序列问题的完美示例，其中输入到LSTM的是图像，而输出是图像的描述。

让我们创建数据集并打印输入特征和输出标签。

## 脚本 21：

```
X1 = list()
X2 = list()

X = list()
y = list()

X1 = [(x+1)*6 for x in range(30)]
X2 = [(x+1)*7 for x in range(30)]

for x1, x2 in zip(X1, X2):
    output = list()
    output.append(x1-2)
    output.append(x2-3)
    y.append(output)

X = np.column_stack((X1, X2))
print(X)
```

## 输出：

```
[[  6   7]
 [ 12  14]
 [ 18  21]
 [ 24  28]
 [ 30  35]
 [ 36  42]
 [ 42  49]
 [ 48  56]
 [ 54  63]
 [ 60  70]
 [ 66  77]
 [ 72  84]
 [ 78  91]
 [ 84  98]
 [ 90 105]
 [ 96 112]
 [102 119]
 [108 126]
 [114 133]
 [120 140]
 [126 147]
 [132 154]
 [138 161]
 [144 168]
 [150 175]
 [156 182]
 [162 189]
 [168 196]
 [174 203]
 [180 210]]
```

## 脚本 22：

```
print(y)
```

## 输出：

```
[[4, 4], [10, 11], [16, 18], [22, 25], [28, 32], [34, 39], [40, 46], [46, 53], [52, 60], [58, 67], [64, 74], [70, 81], [76, 88], [82, 95], [88, 102], [94, 109], [100, 116], [106, 123], [112, 130], [118, 137], [124, 144], [130, 151], [136, 158], [142, 165], [148, 172], [154, 179], [160, 186], [166, 193], [172, 200], [178, 207]]
```

接下来，我们需要重塑输入特征集。

## 脚本 23：

```
X = np.array(X).reshape(30, 1, 2)
y = np.array(y)
```

最后，我们可以训练神经网络了。该神经网络与前一节中的神经网络相似。唯一的区别是，以下神经网络的输出层有两个节点，因为输出标签包含两个时间步。

### 脚本 24：

```
input_layer = Input(shape = (1,2))
lstm1 = LSTM(100, activation='relu', return_sequences=True)(input_layer)
lstm2 = LSTM(50, activation='relu', return_sequences=True)(lstm1)
lstm3 = LSTM(25, activation='relu')(lstm2)
dense1 = Dense(10, activation='relu')(lstm3)
output_layer = Dense(2)(dense1)
model = Model(input_layer, output_layer)
model.compile(optimizer='adam', loss='mse')
```

以下脚本打印我们神经网络的架构。

### 脚本 25：

```
from tensorflow.keras.utils import plot_model
plot_model(model, to_file='model_plot1.png', show_shapes=True, show_layer_names=True)
```

## 输出：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_178_0.png)

最后，要训练LSTM模型，请执行以下脚本。在1000<sup>th</sup>个epoch后达到的损失值已打印在输出中。

### 脚本 26：

```
model_history = model.fit(X, y, epochs=1000, verbose=1)
```

## 输出：

```
Epoch 996/1000
1/1 [==============================] - 0s 822us/step - loss: 0.0415
Epoch 997/1000
1/1 [==============================] - 0s 760us/step - loss: 0.0414
Epoch 998/1000
1/1 [==============================] - 0s 713us/step - loss: 0.0413
Epoch 999/1000
1/1 [==============================] - 0s 721us/step - loss: 0.0412
Epoch 1000/1000
1/1 [==============================] - 0s 743us/step - loss: 0.0411
```

要绘制损失值随epoch数量变化的曲线图，请运行以下脚本。

### 脚本 27：

```
import matplotlib.pyplot as plt

plt.plot(model_history.history['loss'], label = 'loss')
plt.legend(['train'], loc='top right')
```

## 输出：



![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_180_0.png)

输出显示，损失的最小值在大约 100 个周期后达到。

以下示例预测了一条测试记录的输出。实际输出为 298, 347。

## 脚本 28:

```python
X_test = np.array([300, 350])
X_test = X_test.reshape((1, 1, 2))
y_pred = model.predict(X_test, verbose=0)
print(y_pred)
```

## 输出:

```
[[296.53806 344.72116]]
```

预测输出为 296.54 和 344.72，与 298 和 347 非常接近。

## 6.2.4. 多对多序列问题

在多对多序列问题中，输入和输出都由多个时间步组成。多对多系统最常见的例子之一是聊天机器人。

聊天机器人的输入是一个由一系列单词组成的问题，而机器人的回答是另一个单词序列。

让我们看一个多对多序列问题的例子。以下脚本创建我们的数据集。我们的输入数据集中的每个时间步包含两个特征。

## 脚本 29:

```python
X = list()
y = list()
X1 = [x1 for x1 in range(6, 361, 6)]
X2 = [x2 for x2 in range(7, 421, 7)]
y = [y for y in range(36, 391, 6)]
```

以下脚本在重塑之前打印特征集和标签集。

## 脚本 30:

```python
X = np.column_stack((X1, X2))
y = np.array(y)
```

## 脚本 31:

```python
print(X)
```

## 输出:

```
array([[ 6, 7],
       [ 12, 14],
       [ 18, 21],
       [ 24, 28],
       [ 30, 35],
       [ 36, 42],
       [ 42, 49],
       [ 48, 56],
       [ 54, 63],
       [ 60, 70],
       [ 66, 77],
       [ 72, 84],
       [ 78, 91],
       [ 84, 98],
       [ 90, 105],
       [ 96, 112],
       [102, 119],
       [108, 126],
       [114, 133],
       [120, 140],
       [126, 147],
       [132, 154],
       [138, 161],
       [144, 168],
       [150, 175],
       [156, 182],
       [162, 189],
       [168, 196],
       [174, 203],
       [180, 210],
       [186, 217],
       [192, 224],
       [198, 231],
       [204, 238],
       [210, 245],
       [216, 252],
       [222, 259],
       [228, 266],
       [234, 273],
       [240, 280],
       [246, 287],
       [252, 294],
       [258, 301],
       [264, 308],
       [270, 315],
       [276, 322],
       [282, 329],
       [288, 336],
       [294, 343],
       [300, 350],
       [306, 357],
       [312, 364],
       [318, 371],
       [324, 378],
       [330, 385],
       [336, 392],
       [342, 399],
       [348, 406],
       [354, 413],
       [360, 420]])
```

## 脚本 32:

```python
print(y)
```

## 输出:

```
array([ 36, 42, 48, 54, 60, 66, 72, 78, 84, 90, 96, 102, 108, 114, 120,
       126, 132, 138, 144, 150, 156, 162, 168, 174, 180, 186, 192, 198,
       204, 210, 216, 222, 228, 234, 240, 246, 252, 258, 264, 270, 276,
       282, 288, 294, 300, 306, 312, 318, 324, 330, 336, 342, 348, 354,
       360, 366, 372, 378, 384, 390])
```

我们的输入将包含三个时间步，每个时间步有两个特征。输出也将包含三个时间步，每个时间步有一个特征。

## 脚本 33:

```python
X = np.array(X).reshape(20, 3, 2)
y = np.array(y).reshape(20, 3, 1)
```

输入的形状如下所示。

## 脚本 34:

```python
print(X)
```

你可以看到每个输入包含三个时间步，每个时间步有两个特征。

## 输出:

```
array([[[ 6, 7],
        [12, 14],
        [18, 21]],

       [[24, 28],
        [30, 35],
        [36, 42]],

       [[42, 49],
        [48, 56],
        [54, 63]],

       [[60, 70],
        [66, 77],
        [72, 84]],

       [[78, 91],
        [84, 98],
        [90, 105]],

       [[96, 112],
        [102, 119],
        [108, 126]],

       [[114, 133],
        [120, 140],
        [126, 147]],

       [[132, 154],
        [138, 161],
        [144, 168]],

       [[150, 175],
        [156, 182],
        [162, 189]],

       [[168, 196],
        [174, 203],
        [180, 210]],

       [[186, 217],
        [192, 224],
        [198, 231]],

       [[204, 238],
        [210, 245],
        [216, 252]],

       [[222, 259],
        [228, 266],
        [234, 273]],

       [[240, 280],
        [246, 287],
        [252, 294]],

       [[258, 301],
        [264, 308],
        [270, 315]],

       [[276, 322],
        [282, 329],
        [288, 336]],

       [[294, 343],
        [300, 350],
        [306, 357]],

       [[312, 364],
        [318, 371],
        [324, 378]],

       [[330, 385],
        [336, 392],
        [342, 399]],

       [[348, 406],
        [354, 413],
        [360, 420]]])
```

为了解决多对多序列问题，我们使用编码器-解码器模型。编码器是一个 LSTM，它接收输入序列。解码器对输入序列进行解码，并使用一个时间分布的全连接层来产生输出。重复向量用于连接编码器和解码器。我们使用时间分布的全连接层，是因为尽管输出中有三个时间步，但在同一时间，只会预测其中一个时间步。以下是我们神经网络模型的代码。

## 脚本 35:

```python
from tensorflow.keras.layers import RepeatVector
from tensorflow.keras.layers import TimeDistributed

input_layer = Input(shape=(3, 2))
lstm1 = LSTM(100, activation='relu')(input_layer)
rv = RepeatVector(3)(lstm1)
lstm2 = LSTM(100, activation='relu', return_sequences=True)(rv)
output_layer = TimeDistributed(Dense(1))(lstm2)
model = Model(input_layer, output_layer)
model.compile(optimizer='adam', loss='mse')
```

以下脚本绘制了我们神经网络的架构图。

## 脚本 36:

```python
from tensorflow.keras.utils import plot_model
plot_model(model, to_file='model_plot1.png', show_shapes=True, show_layer_names=True)
```

## 输出:

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_186_0.png)

最后，运行以下脚本来训练模型。

## 脚本 37:

```python
model_history = model.fit(X, y, epochs=1000, verbose=1)
```

## 输出:

```
Epoch 996/1000
1/1 [==============================] - 0s 782us/step - loss: 0.0136
Epoch 997/1000
1/1 [==============================] - 0s 818us/step - loss: 0.0172
Epoch 998/1000
1/1 [==============================] - 0s 745us/step - loss: 0.0162
Epoch 999/1000
1/1 [==============================] - 0s 821us/step - loss: 0.0119
Epoch 1000/1000
1/1 [==============================] - 0s 730us/step - loss: 0.0105
```

损失随周期数的变化可以通过以下脚本绘制。

## 脚本 38:

```python
import matplotlib.pyplot as plt

plt.plot(model_history.history['loss'], label='loss')
plt.legend(['train'], loc='top right')
```

## 输出:

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_187_0.png)

最后，你可以使用以下脚本预测一个新的测试点。

## 脚本 39:

```python
X1 = [600, 606, 612]
X2 = [700, 707, 714]

X_test = np.column_stack((X1, X2))
X_test = X_test.reshape((1, 3, 2))
y_pred = model.predict(X_test, verbose=0)
print(y_pred)
```

## 输出:

```
[[634.26917]
 [645.52606]
 [654.70337]]
```

## 6.3. 通过 Keras 中的 LSTM 预测未来股价

股价预测可能是多对一或多对多序列问题最常见的应用之一。

在本节中，我们将使用 Facebook 公司前 60 天的开盘价来预测其开盘价。训练集包含 Facebook 公司从 2015 年 1 月 1 日到 2019 年 12 月 31 日，即 5 年的股价数据。数据集可以从这个网站下载：[https://finance.yahoo.com/quote/FB/history?p=FB](https://finance.yahoo.com/quote/FB/history?p=FB)。

测试数据将包含 Facebook 公司 2020 年 1 月份的开盘价。训练文件 `fb_train.csv` 和测试文件 `fb_test.csv` 也可在本书配套资源的 Datasets 文件夹中找到。现在我们开始编码。

## 6.3.1. 训练股价预测模型

在本节中，我们将在训练集上训练我们的股价预测模型。

以下脚本导入训练文件。

## 脚本 40:

```python
import pandas as pd
import numpy as np
fb_complete_data = pd.read_csv('/content/fb_train.csv')
```

运行以下脚本将打印数据集的前五行。

## 脚本 41:

```python
fb_complete_data.head()
```

## 输出:

| Date | Open | High | Low | Close | Adj Close | Volume |
|---|---|---|---|---|---|---|
| 0 | 2015-01-02 | 78.580002 | 78.930000 | 77.699997 | 78.449997 | 78.449997 | 18177500 |
| 1 | 2015-01-05 | 77.980003 | 79.250000 | 76.860001 | 77.190002 | 77.190002 | 26452200 |
| 2 | 2015-01-06 | 77.230003 | 77.589996 | 75.360001 | 76.150002 | 76.150002 | 27399300 |
| 3 | 2015-01-07 | 76.760002 | 77.360001 | 75.820000 | 76.150002 | 76.150002 | 22045300 |
| 4 | 2015-01-08 | 76.739998 | 78.230003 | 76.080002 | 78.180000 | 78.180000 | 23961000 |

输出显示我们的数据集包含七列。然而，在本节中，我们只对 Open 列感兴趣。因此，我们将从数据集中选择 Open 列。运行以下脚本来执行此操作。

## 脚本 42:

```python
fb_training_processed = fb_complete_data[['Open']].values
```

接下来，我们将对数据集进行缩放。

## 脚本 43:

```python
from sklearn.preprocessing import MinMaxScaler
scaler = MinMaxScaler(feature_range=(0, 1))

fb_training_scaled = scaler.fit_transform(fb_training_processed)
```

如果你检查数据集的总长度，你会看到它有 1,257 条记录，如下所示：

## 脚本 44:

```python
len(fb_training_scaled)
```

## 输出:

```
1257
```

在继续之前，我们需要将数据分为特征和标签。我们的特征集将由包含 1 个特征的 60 个时间步组成。特征集基本上由过去 60 天的开盘价组成，而标签集将

由第61天的开盘股价组成。基于之前几天的开盘股价，我们将预测次日的开盘股价。

## 脚本 45：

```python
fb_training_features= []
fb_training_labels = []
for i in range(60, len(fb_training_scaled)):
    fb_training_features.append(fb_training_scaled[i-60:i, 0])
    fb_training_labels.append(fb_training_scaled[i, 0])
```

在将数据用作 Keras 的输入之前，我们需要将其转换为 Numpy 数组。以下脚本实现了这一点：

## 脚本 46：

```python
X_train = np.array(fb_training_features)
y_train = np.array(fb_training_labels)
```

让我们打印数据集的形状。

## 脚本 47：

```python
print(X_train.shape)
print(y_train.shape)
```

## 输出：

```
(1197, 60)
(1197,)
```

我们需要将输入特征重塑为三维格式。

## 脚本 48：

```python
X_train = np.reshape(X_train, (X_train.shape[0], X_train.shape[1], 1))
```

以下脚本创建了我们的 LSTM 模型。我们有四个 LSTM 层，每层有 100 个节点。每个 LSTM 层后面都有一个 Dropout 层以避免过拟合。最终的密集层有一个节点，因为输出是一个单一值。

## 脚本 49：

```python
import numpy as np
import matplotlib.pyplot as plt
from tensorflow.keras.layers import Input, Activation,
Dense, Flatten, Dropout, Flatten, LSTM
from tensorflow.keras.models import Model
```

## 脚本 50：

```python
input_layer = Input(shape = (X_train.shape[1], 1))
lstm1 = LSTM(100, activation='relu', return_sequences=True)
(input_layer)
do1 = Dropout(0.2)(lstm1)
lstm2 = LSTM(100, activation='relu', return_sequences=True)
(do1)
do2 = Dropout(0.2)(lstm2)
lstm3 = LSTM(100, activation='relu', return_sequences=True)
(do2)
do3 = Dropout(0.2)(lstm3)
lstm4 = LSTM(100, activation='relu')(do3)
do4 = Dropout(0.2)(lstm4)
output_layer = Dense(1)(do4)
model = Model(input_layer, output_layer)
model.compile(optimizer='adam', loss='mse')
```

接下来，我们需要将输出 y 转换为列向量。

## 脚本 51：

```python
print(X_train.shape)
print(y_train.shape)
y_train= y_train.reshape(-1,1)
print(y_train.shape)
```

## 输出：

```
(1197, 60, 1)
(1197,)
(1197, 1)
```

以下脚本在训练集上训练我们的股价预测模型。

## 脚本 52：

```python
model_history = model.fit(X_train, y_train, epochs=100, verbose=1, batch_size = 32)
```

你可以在输出中看到最后五个 epoch 的结果。

## 输出：

```
Epoch 96/100
38/38 [==============================] - 11s 299ms/step - loss: 0.0018
Epoch 97/100
38/38 [==============================] - 11s 294ms/step - loss: 0.0019
Epoch 98/100
38/38 [==============================] - 11s 299ms/step - loss: 0.0018
Epoch 99/100
38/38 [==============================] - 12s 304ms/step - loss: 0.0018
Epoch 100/100
38/38 [==============================] - 11s 299ms/step - loss: 0.0021
```

我们的模型已经训练完成。接下来，我们将在测试数据上测试我们的股票预测模型。

### 6.3.2. 测试股票预测模型

测试数据也需要转换为正确的形状以测试我们的股票预测模型。我们稍后会这样做。让我们先导入数据，然后只保留测试数据中的 **Open** 列，删除其他所有列。

## 脚本 53：

```python
fb_testing_complete_data = pd.read_csv(«/content/fb_test.csv»)
fb_testing_processed = fb_testing_complete_data[[‘Open’]]. values
```

让我们合并训练集和测试集。我们这样做是因为要预测测试集中的第一个值，输入将是过去 60 天的数据，这基本上是训练集中最后 60 天的数据。

## 脚本 54：

```python
fb_all_data = pd.concat((fb_complete_data[‘Open’], fb_testing_complete_data[‘Open’]), axis=0)
```

以下脚本创建了我们最终的输入特征集。

## 脚本 55：

```python
test_inputs = fb_all_data [len(fb_all_data ) - len(fb_testing_complete_data) - 60:].values
print(test_inputs.shape)
```

你可以看到输入数据的长度是 80。这里，前 60 条记录是训练数据中的最后 60 条记录，最后 20 条记录是测试文件中的 20 条记录。

## 输出：

```
(80,)
```

我们需要缩放数据并将其转换为列向量。

## 脚本 56：

```python
test_inputs = test_inputs.reshape(-1,1)
test_inputs = scaler.transform(test_inputs)
print(test_inputs.shape)
```

## 输出：

```
(80, 1)
```

与训练数据一样，我们需要将输入数据分为特征和标签。以下是实现这一点的脚本。

## 脚本 57：

```python
fb_test_features = []
for i in range(60, 80):
    fb_test_features.append(test_inputs[i-60:i, 0])
```

现在让我们打印特征集。

## 脚本 58：

```python
X_test = np.array(fb_test_features)
print(X_test.shape)
```

## 输出：

```
(20, 60)
```

我们的特征集目前是二维的。但 Keras 中的 LSTM 算法要求数据是三维的。以下脚本将我们的输入特征转换为三维形状。

## 脚本 59：

```python
X_test = np.reshape(X_test, (X_test.shape[0], X_test.shape[1], 1))
print(X_test.shape)
```

## 输出：

```
(20, 60, 1)
```

现在是在测试集上进行预测的时候了。以下脚本实现了这一点。

## 脚本 60：

```python
y_pred = model.predict(X_test)
```

由于我们缩放了输入特征，为了得到原始的输出值，我们需要在预测输出上应用 **scaler** 对象的 **inverse_transform()** 方法。

## 脚本 61：

```python
y_pred = scaler.inverse_transform(y_pred)
```

最后，为了比较预测输出与实际股价值，你可以通过以下脚本绘制这两个值：

## 脚本 62：

```python
plt.figure(figsize=(8,6))
plt.plot(fb_testing_processed, color='red', label='Actual Facebook Stock Price')
plt.plot(y_pred, color='green', label='Predicted Facebook Stock Price')
plt.title('Facebook Stock Prices')
plt.xlabel('Date')
plt.ylabel('Stock Price')
plt.legend()
plt.show()
```

## 输出：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_195_0.png)

输出显示我们的算法能够部分捕捉到 Facebook 数据未来开盘股价的趋势。

在下一章中，你将了解如何使用深度学习进行自然语言处理。我们将使用卷积神经网络和循环神经网络进行情感分类任务。

## 练习 6.1

### 问题 1：

传递给 LSTM 输入层的特征集形状应该是：

1.  记录数、特征数、时间步长
2.  时间步长、特征数、记录数
3.  特征数、时间步长、记录数
4.  记录数、时间步长、特征数

### 问题 2：

在多对多序列问题中，为了连接编码器和解码器层，使用哪个层：

1.  时间分布层
2.  重复向量层
3.  密集层
4.  Softmax 层

## 问题 3：

图像到文本描述是以下哪个的例子：

1.  一对一序列问题
2.  多对一序列问题
3.  多对多序列问题
4.  一对多序列问题

## 练习 6.2

使用数据集中提供的 Facebook 训练和测试数据，预测 Facebook 公司次日的收盘股价。

## 7. 用于自然语言处理的深度学习

### 7.1. 简介

人类使用英语、法语、西班牙语等自然语言相互交流。为了与计算机交流，设计了计算机语言。自然语言处理的目标是使用人类语言与计算机进行交流。大数据和高性能计算的出现重新激发了人们对自然语言处理的兴趣。

深度学习在自然语言处理中有多种应用。如今，深度学习正被用于各种自然语言应用，如文本生成、文本分类、主题建模、文本摘要等。

#### 7.1.1. 自然语言处理的应用

自然语言处理有各种应用。以下列举了其中一些应用：

1.  **文本分类：**
    NLP 技术用于自动将文本分类为不同的类别。例如，你可以使用 NLP 技术将短信分类为正常短信或垃圾短信。文本情感分析是 NLP 的另一个应用。

2.  **主题建模：**
    主题建模是指为各种文本文档分配主题。主题建模是一种无监督的深度学习任务，其中各种算法在各种未标记的文档上进行训练，具有相同主题的文档被分组在一起。

3.  **文本翻译**



深度学习技术在将文本从一种语言翻译成另一种语言的任务上，已超越了所有传统技术。

## 4. 文本摘要

文本摘要指的是将大量文本浓缩为少量词语。研究发现，深度学习技术在文本翻译方面也十分有用。

## 5. 文本生成

文本生成指的是使用图像、文本或其他任何数据类型作为输入来生成文本。深度学习算法通常用于文本生成任务。

## 7.1.2. 自然语言处理中的预处理任务

在真正使用文本数据执行各种深度学习任务之前，你需要对文本进行预处理。以下是一些最常用的预处理任务。

### 1. 分词

分词指的是将文档分割成单个词语的列表。你可以使用NLTK库中的 **word_tokenize()** 方法对文本进行分词，如下所示：

**示例：**

```python
import nltk
text = "Hello, this is a very useful book for deep learning"
tokens = nltk.word_tokenize(text)
print(tokens)
```

**输出：**

```python
['Hello', ',', 'this', 'is', 'a', 'very', 'useful', 'book', 'for', 'deep', 'learning']
```

### 2. 词干提取与词形还原

词干提取本质上意味着将一个词缩减为其词干形式。例如，单词 *computer*、*computed* 和 *computing* 的词干都是 **comput**。下面是如何使用NLTK库执行词干提取的示例。

**示例：**

```python
from nltk.stem import PorterStemmer
words = ["Compute", "Computer", "Computing", "Computed", "Computes"]
ps = PorterStemmer()
for word in words:
    stem = ps.stem(word)
    print(stem)
```

**输出：**

```python
Comput
Comput
Comput
Comput
comput
```

词形还原本质上意味着将一个词缩减为其在词典中找到的根形式。词形还原与词干提取不同。在词干提取中，即使词根没有意义，一个词也会被缩减为其根形式。另一方面，在词形还原中，一个词被缩减为其在词典中有意义的表示形式。以下脚本展示了如何使用NLTK库执行词形还原。

**示例：**

```python
import nltk
from nltk.stem import WordNetLemmatizer
wordnet_lemmatizer = WordNetLemmatizer()
words = ["acts", "acted", "smiles", "smile"]

for word in words:
    lemma = wordnet_lemmatizer.lemmatize(word)
    print(lemma)
```

**输出：**

```python
Act
Acted
Smile
smile
```

### 3. 停用词移除

停用词是诸如 *a*、*is*、*am*、*it*、*he* 和 *she* 之类的常用词。根据具体任务，这些词在训练深度学习算法时可能发挥作用，也可能不起作用。有时，停用词会完全从数据集中移除。以下脚本展示了如何从数据集中移除停用词。

**示例：**

```python
from nltk.corpus import stopwords
nltk.download('stopwords')
from nltk.tokenize import word_tokenize

text = "Hello, this is a very useful book for deep learning"
word_tokens = word_tokenize(text)

text_without_stopwords = [word for word in word_tokens if not word in stopwords.words()]

print(" ".join(text_without_stopwords))
```

**输出：**

```python
Hello , useful book deep learning
```

### 4. 词性标注

你经常需要找出句子中单词的词性。使用NLTK，你可以轻松地判断一个词是动词、名词、代词还是其他词性。以下脚本展示了如何使用NLTK进行词性标注。

**示例：**

```python
import nltk
text = "Hello, this is a very useful book for deep learning"
tokens = nltk.word_tokenize(text)
nltk.pos_tag(tokens)
```

**输出：**

```python
[('Hello', 'NNP'),
(',', '.'),
('this', 'DT'),
('is', 'VBZ'),
('a', 'DT'),
('very', 'RB'),
('useful', 'JJ'),
('book', 'NN'),
('for', 'IN'),
('deep', 'JJ'),
('learning', 'NN')]
```

### 5. 文本清洗

文本清洗指的是从文本中移除不需要的内容。例如，在将文本输入深度学习算法之前，你可能希望移除所有特殊字符和数字。你可以使用正则表达式来清洗文本。以下脚本导入了 `re` 模块，并从文本中移除了所有特殊字符和数字。

**示例：**

```python
import re

# 移除数字和特殊字符
text = "Hello, my cell number is 12121121 and my email is: abc@xyz"
cleaned_text = re.sub('[^a-zA-Z]', ' ', text)
print(cleaned_text)

# 将多个空格替换为一个空格
cleaned_text2 = re.sub(r'\s+', ' ', cleaned_text)
print(cleaned_text2)
```

**输出：**

```python
Hello my cell number is and my email is abc xyz
Hello my cell number is and my email is abc xyz
```

注意：要了解更多关于正则表达式的信息，请查看此链接：[https://www.w3schools.com/python/python_regex.asp](https://www.w3schools.com/python/python_regex.asp)

## 7.1.3. 使用深度学习构建自然语言处理应用的步骤

以下是使用深度学习算法开发自然语言处理应用所涉及的独特步骤。

- 1. 第一步是将文本数据导入你的应用程序。你可以使用平面文件，也可以将文本数据导入Pandas数据框。我倾向于将文本导入Pandas数据框进行预处理。
- 2. 第二步是预处理文本。根据任务不同，预处理可能包括通过移除数字和特殊字符来清洗文本、分词、词干提取和词性标注。
- 3. 下一步是将文本数据转换为数字表示形式。有多种方法可以实现，例如词袋模型方法、n-gram方法、词嵌入等。对于深度学习，推荐使用词嵌入方法。词嵌入方法将在下一节中解释。
- 4. 一旦文本被转换为数字，你就可以在文本上训练你的深度学习算法。根据任务不同，你可以执行分类、回归或聚类。
- 5. 深度学习算法的输出也是数字。在某些情况下，例如对于文本翻译或文本生成，你需要将深度学习算法预测的数字输出转换回文本。将数字转换回文本取决于用于将文本转换为数字数据的方法。

在本章中，你将学习如何使用深度学习算法（如全连接神经网络和卷积神经网络）来执行文本分类和情感分析。

下一节将解释词嵌入过程，该过程用于将文本数据转换为数字数据，以便这些数据可用于训练机器学习算法。

## 7.2. 用于深度学习的词嵌入

深度学习算法基于数学，而数学处理的是数字。因此，为了使用深度学习执行自然语言处理，你必须将文本转换为数字。将文本转换为数字的最简单方法是使用词嵌入。在本节中，你将学习如何使用TensorFlow Keras库执行词嵌入。那么，让我们直接开始吧。

像往常一样，我们将从导入所需的库开始：

**脚本 1：**

```python
import pandas as pd
import numpy as np
import re
import nltk
from nltk.corpus import stopwords

from numpy import array
from tensorflow.keras.preprocessing.text import one_hot
from tensorflow.keras.preprocessing.sequence import pad_sequences
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Activation, Dropout, Dense, Flatten, GlobalMaxPooling1D, Embedding, Conv1D, Input
from tensorflow.keras.models import Model
from sklearn.model_selection import train_test_split
from tensorflow.keras.preprocessing.text import Tokenizer
```

接下来，我们需要从NLTK（自然语言工具包）库下载各种模块。

**脚本 2：**

```python
import nltk
nltk.download('stopwords')
nltk.download('wordnet')
nltk.download('punkt')
nltk.download('averaged_perceptron_tagger')
```

查看此链接以了解更多关于NLTK的信息：https://www.nltk.org/

在以下脚本中，我们创建了一个句子列表。这些只是对一些电影的虚构评论。前八条评论是正面的，而后八条评论是负面的。我们将在本节中使用这些评论来解释词嵌入。

**脚本 3：**

```python
dataset = [
    'This movie is excellent',
    'I loved the movie'
```



['我不喜欢这部电影',
 '不推荐',
 '故事很糟糕'
]

以下脚本定义了我们评论的标签。你可以看到，前八个标签包含1（正面），而最后八个评论包含0（负面）。

## 脚本 4:

```
labels = np.array([1,1,1,1,1,1,1,1,0,0,0,0,0,0,0,0])
```

首先，我们需要将数据集中的句子或评论分割成单个单词。为此，你可以使用 **tensorflow.keras.preprocessing.text** 模块中的 **Tokenizer** 类。**Tokenizer** 类的 **fit_on_texts()** 方法会为语料库中的每个唯一单词分配一个整数值。

## 脚本 5:

```
tokenizer = Tokenizer()
tokenizer.fit_on_texts(dataset)
```

我们需要找出数据集中唯一单词的总数。我们可以通过以下脚本实现：

## 脚本 6:

```
vocabulary_length = len(tokenizer.word_index) + 1
```

接下来，我们希望将文本转换为数字。以下脚本执行此操作。

## 脚本 7:

```
integer_sentences = tokenizer.texts_to_sequences(dataset)
print(integer_sentences)
```

## 输出:

```
[[14, 3, 4, 15], [5, 16, 1, 3, 7, 8, 9],
[1, 2, 4, 10, 17, 18, 11], [19, 3], [20, 21, 1, 22, 23, 24],
[9, 2, 25, 11], [26, 3], [6, 27, 28, 4, 10], [12, 6], [29, 2]
[30, 6], [1, 2, 4, 31, 32], [5, 33, 34, 35],
[5, 36, 13, 37, 1, 2], [13, 38], [7, 8, 39, 12, 40]]
```

不同的句子可以有不同的长度。例如，从上面的输出中，你可以看到第一个句子有四个单词，而第二个句子有七个单词。Keras 中的神经网络期望输入句子具有相同的长度。我们在这里可以做的是找到最长句子的长度，然后在比最长句子短的句子右侧添加零。这个过程称为填充。以下脚本对我们数据集执行填充。

## 脚本 8:

```
from nltk.tokenize import word_tokenize

token_count = lambda sentence: len(word_tokenize(sentence))
max_sentence = max(dataset, key=token_count)
max_sentence_length = len(word_tokenize(max_sentence))

padded_reviews = pad_sequences(integer_sentences, max_sentence_length, padding='post')

print(padded_reviews)
```

## 输出:

```
[[14 3 4 15 0 0 0 0]
 [ 5 16 1 3 7 8 9 0]
 [ 1 2 4 10 17 18 11 0]
 [19 3 0 0 0 0 0 0]
 [20 21 1 22 23 24 0 0]
 [ 9 2 25 11 0 0 0 0]
 [26 3 0 0 0 0 0 0]
 [ 6 27 28 4 10 0 0 0]
 [12 6 0 0 0 0 0 0]
 [29 2 0 0 0 0 0 0]
 [30 6 0 0 0 0 0 0]
 [ 1 2 4 31 32 0 0 0]
 [ 5 33 34 35 0 0 0 0]
 [ 5 36 13 37 1 2 0 0]
 [13 38 0 0 0 0 0 0]
 [ 7 8 39 12 40 0 0 0]]
```

现在，在上面的输出中，你可以看到所有句子的长度都相等，并且在比最长句子短的句子的右侧追加了零。

对于词嵌入，你有两个选择。你可以自己训练词嵌入，也可以使用预训练的词嵌入。在预训练词嵌入中，对于每个单词，你都有一个预训练的向量表示。Glove 和 Stanford 是两种最常用的预训练词嵌入。我们将在本章中使用 Glove 词嵌入。

Glove 词嵌入可在此链接获取：

https://nlp.stanford.edu/projects/glove/

该链接包含各种大小的词嵌入。我们将使用 100 维的词嵌入。词嵌入文件也可在数据集文件夹中找到。以下脚本将 Glove 词嵌入导入到你的应用程序中。

## 脚本 9:

```
from numpy import array
from numpy import asarray
from numpy import zeros

embedd_dict = dict()
glove_embeddings = open('/gdrive/My Drive/datasets/glove.6B.100d.txt', encoding='utf8')
```

接下来，我们将设计一个字典，其中键是单词的名称，值是相应的词嵌入向量。

## 脚本 10:

```
for embeddings in glove_embeddings:
    embedding_tokens = embeddings.split()
    emb_word = embedding_tokens[0]
    emb_vector = asarray(embedding_tokens[1:], dtype='float32')
    embedd_dict[emb_word] = emb_vector

glove_embeddings.close()
```

最后，我们将创建一个矩阵，其中矩阵的行号对应于我们数据集中所有唯一单词的索引号，列包含来自 Glove 词嵌入的相应词嵌入矩阵。

## 脚本 11:

```
embedd_mat = zeros((vocabulary_length, 100))
for word, index in tokenizer.word_index.items():
    embedding_vector = embedd_dict.get(word)
    if embedding_vector is not None:
        embedd_mat[index] = embedding_vector
```

让我们看看嵌入矩阵的形状。

## 脚本 12:

```
embedd_mat.shape
```

由于我们的语料库中有 41 个唯一单词，矩阵的行数为 41，并且由于每个单词由 100 维向量表示，列大小为 100，如下所示：

## 输出:

```
(41, 100)
```

我们已经创建了包含我们语料库中单词的 Glove 词嵌入的嵌入矩阵。现在，我们可以在 Keras 中训练我们的神经网络模型。如果你想在神经网络模型中使用词嵌入，你必须在输入层之后、神经网络中的任何其他层之前使用 **Embedding()** 层。嵌入层的第一个参数是你的词汇表大小，第二个参数是输出向量的维度。此外，嵌入矩阵被传递给 **weights** 参数。最后，你必须将 **trainable** 属性设置为 **False**。输入层的形状将是最大句子长度。如果你想将 **Embedding** 层的输出直接连接到 **Dense** 层，你必须展平 Embedding 层的结果。

在以下脚本中，我们创建了一个简单的模型，包含一个输入层、一个嵌入层、一个展平层和一个全连接层。

## 脚本 13:

```
embedding_inputs = Input(shape=(max_sentence_length))
embedding_layer = Embedding(vocabulary_length, 100, weights=[embedd_mat], trainable=False)(embedding_inputs)
flatten_layer = Flatten()(embedding_layer)
output_layer = Dense(1, activation='sigmoid')(flatten_layer)
model = Model(inputs=embedding_inputs, outputs=output_layer)
```

以下脚本编译模型并打印其摘要。

## 脚本 14:

```
model.compile(optimizer='adam', loss='binary_crossentropy', metrics=['acc'])
print(model.summary())
```

## 输出:

Model: "model"

| 层（类型） | 输出形状 | 参数数量 |
|---|---|---|
| input_1 (InputLayer) | [(None, 8)] | 0 |
| embedding (Embedding) | (None, 8, 100) | 4100 |
| flatten (Flatten) | (None, 800) | 0 |
| dense (Dense) | (None, 1) | 801 |

总参数：4,901
可训练参数：801
不可训练参数：4,100

None

最后，以下脚本训练模型，然后在数据集本身上对其进行评估。你可以看到，训练模型的过程与任何其他神经网络类似。

## 脚本 15:

```
model.fit(padded_reviews, labels, epochs=100, verbose=1)
loss, accuracy = model.evaluate(padded_reviews, labels, verbose=0)

print('Accuracy: %f' % (accuracy*100))
```

这是最后五个轮次的输出。

## 输出:

```
Epoch 96/100
1/1 [==============================] - 0s 2ms/step - loss: 0.1339 - acc: 1.0000
Epoch 97/100
1/1 [==============================] - 0s 3ms/step - loss: 0.1322 - acc: 1.0000
Epoch 98/100
1/1 [==============================] - 0s 3ms/step - loss: 0.1307 - acc: 1.0000
Epoch 99/100
1/1 [==============================] - 0s 2ms/step - loss: 0.1291 - acc: 1.0000
Epoch 100/100
1/1 [==============================] - 0s 2ms/step - loss: 0.1276 - acc: 1.0000
Accuracy: 100.000000
```

结果显示，在数据集上经过 100 个轮次后，达到了 100% 的准确率，这令人印象深刻。

在下一节中，当我们对关于某航空公司的公开推文进行情感分析时，我们将看到一个更真实的文本分类示例。

## 7.3. 使用深度神经网络进行情感分析

在本节中，我们将对关于不同美国航空公司的公开推文进行文本情感分析。文本情感分析是指从一段文本中找出情感或观点，该文本可以是评论、推文、博客或任何其他文本。

我们本节使用的数据集可在此链接免费获取：

https://raw.githubusercontent.com/kolaveridi/kaggle-Twitter-US-Airline-Sentiment-/master/Tweets.csv

此外，数据也可在随本书提供的数据集文件夹中找到。

那么，我们不再废话，直接开始吧。我们首先导入所需的库。

## 脚本 16:

```
import pandas as pd
import numpy as np
import re
import nltk
from nltk.corpus import stopwords

from numpy import array
from tensorflow.keras.preprocessing.text import one_hot
from tensorflow.keras.preprocessing.sequence import pad_sequences
```



## 7.4. 使用卷积神经网络进行情感分析

在本节中，我们将使用卷积神经网络对 IMDB 电影评论进行情感分析。本节的数据集以“IMDB Dataset.csv”的名称，包含在本书附带的 Dataset 文件夹中。

我们首先导入所需的库。

### 脚本 35：

```
import pandas as pd
import numpy as np
import re
import nltk
from nltk.corpus import stopwords

from numpy import array
from tensorflow.keras.preprocessing.text import one_hot
from tensorflow.keras.preprocessing.sequence import pad_sequences
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Activation, LSTM, Dropout, Dense, Flatten, Input, Embedding, Conv1D, Input
from tensorflow.keras.models import Model
from sklearn.model_selection import train_test_split
from tensorflow.keras.preprocessing.text import Tokenizer
```

以下脚本导入数据集。

### 脚本 36：

```
imdb_data= pd.read_csv(“/gdrive/My Drive/datasets/IMDB Dataset.csv”)
imdb_data.head()
```

## 输出：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_210_0.png)

`airline_sentiment` 列包含推文的情感，`text` 列包含推文的文本内容。

让我们查看正面、负面和中性推文的数量。

## 脚本 18：

```
airline_data.airline_sentiment.value_counts()
```

## 输出：

```
negative    9178
neutral     3099
positive    2363
Name: airline_sentiment, dtype: int64
```

输出显示，大部分推文是负面的。

接下来，我们将数据划分为特征集和标签集。

## 脚本 19：

```
X = airline_data[“text”]
y = pd.get_dummies(airline_data.airline_sentiment, prefix=’sent’).values
```

让我们查看输出的形状。

## 脚本 20：

```
y.shape
```

## 输出：

```
(14640, 3)
```

由于有三种可能的标签，输出包含三列。

让我们定义一个清理文本的函数。

## 脚本 21：

```
def clean_text(doc):
    document = remove_tags(doc)
    document = re.sub(’[^a-zA-Z]’, ‘ ‘, document)
    document = re.sub(r’\s+[a-zA-Z]\s+’, ‘ ‘, document)
    document = re.sub(r’\s+’, ‘ ‘, document)
    return document
```

如果你的文本包含 HTML 内容，可以使用以下函数来移除文本中的 HTML 标签。

## 脚本 22：

```
TAG_RE = re.compile(r’<[^>]+>’)

def remove_tags(document):
    return TAG_RE.sub(”, document)
```

接下来，我们定义一个循环来清理所有的推文。

## 脚本 23：

```
X_sentences = []
reviews = list(X)
for rev in reviews:
    X_sentences.append(clean_text(rev))
```

最后，我们将数据集划分为训练集和测试集。

### 脚本 24：

```
X_train, X_test, y_train, y_test = train_test_split(X_sentences, y, test_size=0.20, random_state=42)
```

从这里开始，脚本将与 7.2 节类似。我们将对文本推文执行词嵌入操作。

以下脚本对文本进行分词，然后将文本转换为整数序列。

### 脚本 25：

```
tokenizer = Tokenizer(num_words=5000)
tokenizer.fit_on_texts(X_train)

X_train = tokenizer.texts_to_sequences(X_train)
X_test = tokenizer.texts_to_sequences(X_test)
```

以下脚本对长度小于 100 个字符（即最大句子长度）的推文进行后填充。

### 脚本 26：

```
vocab_size = len(tokenizer.word_index) + 1

maxlen = 100

X_train = pad_sequences(X_train, padding=’post’, maxlen=maxlen)
X_test = pad_sequences(X_test, padding=’post’, maxlen=maxlen)
```

接下来，我们需要导入 Glove 词嵌入。

### 脚本 27：

```
from numpy import array
from numpy import asarray
from numpy import zeros
embedd_dict= dict()
glove_embeddings = open(‘/gdrive/My Drive/datasets/glove.6B.100d.txt’, encoding=’utf8’)
```

以下脚本创建词嵌入字典。

### 脚本 28：

```
for embeddings in glove_embeddings:
    embedding_tokens = embeddings.split()
    emb_word = embedding_tokens [0]
    emb_vector = asarray( embedding_tokens[1:], dtype=’float32’)
    embedd_dict [emb_word] = emb_vector

glove_embeddings.close()
```

要创建嵌入矩阵，你可以执行以下脚本。

### 脚本 29：

```
embedd_mat= zeros((vocab_size, 100))
for word, index in tokenizer.word_index.items():
    embedding_vector = embedd_dict.get(word)
    if embedding_vector is not None:
        embedd_mat[index] = embedding_vector
```

嵌入矩阵的形状如下。

### 脚本 30：

```
embedd_mat.shape
```

## 输出：

```
(12085, 100)
```

我们的嵌入矩阵包含 12,085 个词，每个词由一个 100 维向量表示。

以下脚本创建我们的深度神经网络。

### 脚本 31：

```
embedding_inputs = Input(shape=(maxlen))
embedding_layer = Embedding(vocab_size, 100, weights=[embedd_mat], trainable=False)(embedding_inputs)
flatten_layer = Flatten()(embedding_layer)

dense1 = Dense(512, activation=’relu’)(flatten_layer)
do1 = Dropout(0.3)(dense1)

dense2 = Dense(512, activation=’relu’)(do1)
do2 = Dropout(0.3)(dense2)

dense3 = Dense(512, activation=’relu’)(do2)
do3 = Dropout(0.3)(dense3)

output_layer = Dense(y_train.shape[1], activation=’softmax’)(do3)
model = Model(embedding_inputs, output_layer)

model.compile(optimizer=’adam’, loss=’categorical_crossentropy’, metrics=[‘accuracy’])
```

要查看模型架构，请运行以下脚本。

### 脚本 32：

```
from tensorflow.keras.utils import plot_model
plot_model(model, to_file=’model_plot1.png’, show_shapes=True, show_layer_names=True)
```

## 输出：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_215_0.png)

最后，执行以下脚本来训练模型。

### 脚本 33：

```
history = model.fit(X_train, y_train, batch_size= 64, epochs=10, verbose=1, validation_split=0.2)

score = model.evaluate(X_test, y_test, verbose=1)
```

## 输出：

```
Epoch 1/10
147/147 [==============================] - 8s 55ms/step - loss: 0.7931 - accuracy: 0.6741 - val_loss: 0.6988 - val_accuracy: 0.7153
Epoch 2/10
147/147 [==============================] - 8s 54ms/step - loss: 0.6393 - accuracy: 0.7423 - val_loss: 0.6749 - val_accuracy: 0.7354
Epoch 3/10
147/147 [==============================] - 8s 54ms/step - loss: 0.5545 - accuracy: 0.7766 - val_loss: 0.6577 - val_accuracy: 0.7375
Epoch 4/10
147/147 [==============================] - 8s 54ms/step - loss: 0.4669 - accuracy: 0.8176 - val_loss: 0.6873 - val_accuracy: 0.7431
Epoch 5/10
147/147 [==============================] - 8s 54ms/step - loss: 0.3946 - accuracy: 0.8480 - val_loss: 0.7632 - val_accuracy: 0.7153
Epoch 6/10
147/147 [==============================] - 8s 54ms/step - loss: 0.3219 - accuracy: 0.8763 - val_loss: 0.7930 - val_accuracy: 0.7341
Epoch 7/10
147/147 [==============================] - 8s 54ms/step - loss: 0.2524 - accuracy: 0.9012 - val_loss: 1.0018 - val_accuracy: 0.7200
Epoch 8/10
147/147 [==============================] - 8s 53ms/step - loss: 0.2182 - accuracy: 0.9225 - val_loss: 0.9693 - val_accuracy: 0.7162
Epoch 9/10
147/147 [==============================] - 8s 54ms/step - loss: 0.1870 - accuracy: 0.9314 - val_loss: 1.0810 - val_accuracy: 0.7358
Epoch 10/10
147/147 [==============================] - 8s 54ms/step - loss: 0.1663 - accuracy: 0.9389 - val_loss: 1.1824 - val_accuracy: 0.7315
92/92 [==============================] - 1s 12ms/step - loss: 1.0841 - accuracy: 0.7408
```

在第 10 个训练周期结束时，我们在训练集上达到了 74.08% 的准确率。

以下脚本打印测试集上的损失和准确率。

### 脚本 34：

```
print(score[0])
print(score[1])
```

## 输出：

```
1.084073543548584
0.7407786846160889
```



| | 评论 | 情感 |
|---|---|---|
| 0 | 其中一位评论者提到…… | 积极 |
| 1 | 一部精彩的小制作。 <br /><br />该…… | 积极 |
| 2 | 我认为这是一种美妙的消遣方式…… | 积极 |
| 3 | 基本上，这是一个关于一个小男孩的家庭…… | 消极 |
| 4 | 佩特·马蒂的《金钱时代之爱》是…… | 积极 |

评论列包含文本评论，而情感列包含评论的情感倾向。让我们看看数据集中有多少种不同的情感。

## 脚本 37：

```
imdb_data.sentiment.value_counts()
```

## 输出：

```
positive  25000
negative  25000
Name: sentiment, dtype: int64
```

输出显示我们的数据集中有 25,000 条积极评论和 25,000 条消极评论。

以下脚本将数据划分为特征和标签集。

## 脚本 38：

```
X = imdb_data["review"]

y = pd.get_dummies(imdb_data.sentiment, prefix='sent', drop_first=True).values
```

接下来，我们定义 **clean_text()** 函数，该函数清理文本评论中的标点符号和特殊字符。

## 脚本 39：

```
def clean_text(doc):

    document = remove_tags(doc)

    document = re.sub('[^a-zA-Z]', ' ', document)

    document = re.sub(r'\s+[a-zA-Z]\s+', ' ', document)

    document = re.sub(r'\s+', ' ', document)

    return document
```

如果您的文本包含 HTML 内容，可以使用以下函数从文本中删除 HTML 标签。

## 脚本 40：

```
TAG_RE = re.compile(r'<[^>]+>')

def remove_tags(document):
    return TAG_RE.sub('', document)
```

接下来，我们定义一个循环来清理所有评论。

## 脚本 41：

```
X_sentences = []
reviews = list(X)
for rev in reviews:
    X_sentences.append(clean_text(rev))
```

最后，我们将数据集划分为训练集和测试集。

## 脚本 42：

```
X_train, X_test, y_train, y_test = train_test_split(X_sentences, y, test_size=0.20, random_state=42)
```

从这里开始，脚本将与第 7.2 节类似。我们将对文本评论执行词嵌入。

以下脚本对文本进行分词，然后将文本转换为整数。

## 脚本 43：

```
tokenizer = Tokenizer(num_words=5000)
tokenizer.fit_on_texts(X_train)

X_train = tokenizer.texts_to_sequences(X_train)
X_test = tokenizer.texts_to_sequences(X_test)
```

以下脚本对小于 100 个字符（即最大句子长度）的评论执行后填充。

## 脚本 44：

```
vocab_size = len(tokenizer.word_index) + 1

maxlen = 100

X_train = pad_sequences(X_train, padding='post', maxlen=maxlen)
X_test = pad_sequences(X_test, padding='post', maxlen=maxlen)
```

接下来，我们需要导入 Glove 词嵌入。

## 脚本 45：

```
from numpy import array
from numpy import asarray
from numpy import zeros

embedd_dict= dict()
glove_embeddings = open('/gdrive/My Drive/datasets/glove.6B.100d.txt', encoding='utf8')
```

以下脚本创建一个词嵌入字典。

## 脚本 46：

```
for embeddings in glove_embeddings:
    embedding_tokens = embeddings.split()
    emb_word = embedding_tokens [0]
    emb_vector = asarray( embedding_tokens[1:], dtype='float32')
    embedd_dict [emb_word] = emb_vector

glove_embeddings.close()
```

要创建嵌入矩阵，您可以执行以下脚本。

## 脚本 47：

```
embedd_mat= zeros((vocab_size, 100))
for word, index in tokenizer.word_index.items():
    embedding_vector = embedd_dict.get(word)
    if embedding_vector is not None:
        embedd_mat[index] = embedding_vector
```

最后，以下脚本创建用于情感分类的 CNN 模型。该模型包含一个输入层、一个嵌入层、两个卷积层、一个展平层和两个全连接层。此外，在展平层和全连接层之后添加了 dropout，以避免过拟合。

## 脚本 48：

```
embedding_inputs = Input(shape=(maxlen))
embedding_layer = Embedding(vocab_size, 100, weights=[embedd_mat], trainable=False)
(embedding_inputs )
conv1 = Conv1D(128, 3, strides = 2, activation= ‘relu’)(embedding_layer)
conv2 = Conv1D(64, 3, strides = 2, activation= ‘relu’)(conv1)
flat1 = Flatten()(conv2)
drop1 = Dropout(0.2)(flat1)
dense1 = Dense(512, activation = ‘relu’)(drop1)
drop2 = Dropout(0.2)(dense1)
output_layer = Dense(1, activation= ‘sigmoid’)(drop2)

model = Model(embedding_inputs, output_layer )

model.compile(optimizer=’adam’, loss=’binary_crossentropy’, metrics=[‘accuracy’])
```

以下脚本打印我们用于情感分类的 CNN 架构。

## 脚本 49：

```
from tensorflow.keras.utils import plot_model
plot_model(model, to_file=’model_plot1.png’, show_shapes=True, show_layer_names=True)
```

## 输出：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_222_0.png)

最后，要训练模型，请执行以下脚本：

## 脚本 50：

```
history = model.fit(X_train, y_train, batch_size= 64, epochs=10, verbose=1, validation_split=0.2)

score = model.evaluate(X_test, y_test, verbose=1)
```

## 输出：

```
Epoch 1/10
500/500 [==============================] - 19s 37ms/step - loss: 0.5289 - accuracy: 0.7250 - val_loss: 0.4257 - val_accuracy: 0.8040
Epoch 2/10
500/500 [==============================] - 19s 37ms/step - loss: 0.4055 - accuracy: 0.8146 - val_loss: 0.3895 - val_accuracy: 0.8164
Epoch 3/10
500/500 [==============================] - 18s 37ms/step - loss: 0.3660 - accuracy: 0.8346 - val_loss: 0.3856 - val_accuracy: 0.8250
Epoch 4/10
500/500 [==============================] - 19s 38ms/step - loss: 0.3135 - accuracy: 0.8631 - val_loss: 0.3936 - val_accuracy: 0.8267
Epoch 5/10
500/500 [==============================] - 19s 39ms/step - loss: 0.2682 - accuracy: 0.8841 - val_loss: 0.4436 - val_accuracy: 0.8109
Epoch 6/10
500/500 [==============================] - 19s 39ms/step - loss: 0.2238 - accuracy: 0.9066 - val_loss: 0.4731 - val_accuracy: 0.8177
Epoch 7/10
500/500 [==============================] - 19s 38ms/step - loss: 0.1810 - accuracy: 0.9257 - val_loss: 0.4826 - val_accuracy: 0.8154
Epoch 8/10
500/500 [==============================] - 19s 38ms/step - loss: 0.1494 - accuracy: 0.9402 - val_loss: 0.5777 - val_accuracy: 0.7960
Epoch 9/10
500/500 [==============================] - 19s 38ms/step - loss: 0.1180 - accuracy: 0.9534 - val_loss: 0.5960 - val_accuracy: 0.8106
Epoch 10/10
500/500 [==============================] - 19s 38ms/step - loss: 0.0979 - accuracy: 0.9623 - val_loss: 0.6725 - val_accuracy: 0.8056
313/313 [==============================] - 2s 7ms/step - loss: 0.6692 - accuracy: 0.8042
```

经过 10 个 epoch 后，我们在训练集上达到了 80.42% 的准确率。

要查看测试集上的损失和准确率，请执行以下脚本：

## 脚本 51：

```
print(score[0])
print(score[1])
```

输出：

```
0.6691895723342896
0.8041999936103821
```

在测试集上，我们的模型达到了 80.41% 的准确率，这与训练准确率（即 80.42%）几乎相同，这表明我们的模型没有过拟合。

本章展示了如何通过深度学习执行自然语言处理。在下一章中，您将学习自编码器，这是一种用于深度学习的无监督算法。

## 练习 7.1

问题 1

以下哪项不是预训练词嵌入？

- 1. Glove
- 2. Stanford
- 3. Peeking
- 4. 以上所有

问题 2

Keras 嵌入层的第一个参数应该是什么？

- 1. 输入向量维度
- 2. 输出向量维度
- 3. 词嵌入大小
- 4. 词汇表大小

问题 3

如果您想将嵌入层直接连接到全连接层，需要使用哪个层？

- 1. 将 return_sequence 设置为 False 的 LSTM 层
- 2. 带有最大池化的 CNN 层
- 3. 展平层
- 4. 以上都不是

## 练习 7.2

使用我们在第 7.4 节中用于情感分类的 IMDB 数据集，使用 RNN 执行情感分类。

看看使用 RNN 是否能获得比第 7.4 节中更好的结果。



## 8 使用自编码器的无监督学习

至此，本书一直聚焦于有监督的深度学习算法。在有监督的深度学习算法中，输出标签是给定的。这类算法的任务是找出输入特征与输出标签之间的关系。

而在无监督机器学习中，输出标签并未给出。算法接收的是没有输出标签的原始数据，然后自行发现数据中的模式。

在本书中，你将学习自编码器，这是最常用的无监督深度学习算法之一。

### 8.1 什么是自编码器？

自编码器是一种无监督深度学习算法，常用于降维、图像压缩与重建，以及图像去噪和异常检测。

实现自编码器的方式有多种，其中一种是使用神经网络。下图展示了一个最简单的自编码器，它包含一个输入层、一个隐藏的全连接层和一个输出层。

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_227_0.png)

上述架构与任何单层全连接神经网络非常相似。唯一的区别在于，输入层的节点（或神经元）数量与输出层相等。这是因为自编码器的输入和输出是相同的。

自编码器有两个主要组件：编码器和解码器。编码器的作用是将输入特征编码到更低维度的层中。解码器的作用则是将低维特征转换回原始输入。

让我们再看一个具有多个隐藏层的自编码器示例。在下图中，有一个输入层、两个编码层、一个隐藏层和两个解码层。第一个编码层将六个输入特征编码为三个特征，第二个编码层将这三个特征编码为隐藏层中的两个节点。第一个解码层的输入是隐藏层。第一个解码层将两个特征转换回三个，第二个解码层则将三个特征转换回六个，即输入的大小。

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_228_0.png)

隐藏层或瓶颈层实际上包含了降维后的信息，根据任务不同，它可以代表压缩后的图像、主成分等。输入和输出是相同的。编码层和隐藏层的权重是使用你在第2章和第3章已学过的梯度下降函数计算的。

### 8.1.1 自编码器的特性

自编码器有三个主要特性：

- 1. 由于自编码是一种降维或压缩算法，它依赖于其训练所用的数据。它只能压缩或解压用于训练该自编码器的那种类型的数据。
- 2. 压缩算法试图将高维数据编码到低维空间，因此会损失一些信息。这就是自编码器被称为有损算法的原因。
- 3. 自编码器利用前向传播、反向传播和梯度下降算法自动从数据中学习。

### 8.1.2 自编码器的应用

自编码器有多种应用，以下是一些例子：

- 1. 当数据集具有大量特征时，自编码器常用于降维。
- 2. 自编码器用于图像处理任务，如图像压缩、图像去噪、图像重建等。
- 3. 自编码器也常用于构建推荐系统。
- 4. 自编码器也被用于解决序列到序列的问题。
- 5. 自编码器还用于聚类任务，例如异常检测。

在接下来的章节中，你将看到自编码器的两个应用：图像压缩与重建，以及异常检测。

### 8.2 用于图像压缩与重建的自编码器

自编码器常用于图像压缩与重建任务。在本节中，你将构建一个非常简单的自编码器，包含一个编码层和一个解码层。你将构建的这个自编码器将执行图像压缩和重建任务。编码层用于压缩图像，而解码层则用于从压缩形式重建图像。

你将使用Keras内置的MNIST数据集，其中包含手写数字图像。任务是使用编码器压缩手写图像，然后使用解码器从其压缩形式重建图像，如下图所示：

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_229_0.png)

**注意**：上图取自Keras官方博客。

我们将遵循[Keras官方博客的一个示例](https://example.com)来创建我们的自编码器。

话不多说，我们马上开始。

第一步，我们将导入所需的库：

#### 脚本1：

```python
import pandas as pd
import numpy as np
import re

from numpy import array
from tensorflow.keras.preprocessing.text import one_hot

from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Activation, LSTM, Dropout, Dense, Flatten, Input, Embedding,
Conv1D, Input
from tensorflow.keras.models import Model
from sklearn.model_selection import train_test_split
from tensorflow.keras import regularizers
from sklearn.metrics import recall_score, classification_report, auc, roc_curve, accuracy_score
```

以下脚本导入数据集。从下面的脚本中可以看到，我们只下载训练图像和测试图像；我们没有下载对应的标签。这是因为在我们的案例中，自编码器的输入和输出是相同的，即训练图像和测试图像。同时，该脚本打印了图像的形状。

#### 脚本2：

```python
from keras.datasets import mnist
import numpy as np
(train_images, _), (test_images, _) = mnist.load_data()
print(train_images.shape)
print(test_images.shape)
```

输出显示，我们有60,000个形状为28 x 28的二维图像，以及10,000个相同维度的测试图像。

## 输出：

```
Using TensorFlow backend.

Downloading data from https://s3.amazonaws.com/img-datasets/mnist.npz
11493376/11490434 [==============================] - 2s 0us/step
(60000, 28, 28)
(10000, 28, 28)
```

由于我们只使用全连接层，我们需要将图像重塑为一维图像，即 28 x 28 = 784 个像素或输入特征。但在此之前，我们将通过将所有图像像素除以255来归一化图像。因为我们处理的是灰度图像，每个像素的值在0到255之间，所以可以通过除以255来归一化。

#### 脚本3：

```python
train_images = train_images.astype('float32') / 255.
test_images = test_images.astype('float32') / 255.

train_images = train_images.reshape((len(train_images), np.
prod(train_images.shape[1:])))

test_images = test_images.reshape((len(test_images), np.
prod(test_images.shape[1:])))

print(train_images.shape)
print(test_images.shape)
```

## 输出：

```
(60000, 784)
(10000, 784)
```

现在，我们准备好创建自编码器了，如下脚本所示。在以下脚本中，我们有一个包含784个输入特征的输入层。唯一的编码层将输入图像编码为32维。最终的解码层（同时也是输出层）将压缩图像转换回其原始大小。

#### 脚本4：

```python
from keras.layers import Input, Dense
from keras.models import Model

encoding_dim = 32

# the input layer with 784 features
input_layer = Input(shape=(784,))
# the only hidden layer or the encoded layer with 32 dimensions
encoder_layer1 = Dense(encoding_dim, activation='relu')(input_layer)
# the decoded layer with again 784 features
decoder_layer1 = Dense(784, activation='sigmoid')(encoder_layer1)

# this model maps an input to its reconstruction
```



autoencoder = Model(input_layer, decoder_layer1)
autoencoder.summary()

输出显示了模型摘要，清晰地表明我们的输入有784个维度，隐藏层有32个维度，输出层再次有784个维度。

## 输出:

```
Model: «model_1»

Layer (type)                Output Shape              Param #
=====================================================================
input_1 (InputLayer)        (None, 784)               0
_____________________________________________________________________
dense_1 (Dense)             (None, 32)                25120
_____________________________________________________________________
dense_2 (Dense)             (None, 784)               25872
=====================================================================
Total params: 50,992
Trainable params: 50,992
Non-trainable params: 0
```

接下来，我们将分别创建我们的编码器和解码器。编码器模型接受图像并将其编码成一个32维向量。解码器解码输入图像。编码器和解码器是分别开发的，以测试自编码器的性能，正如你稍后将看到的。

## 脚本 5:

```
encoder = Model(input_layer, encoder_layer1)
encoded_input = Input(shape=(encoding_dim,))
decoder_layer = autoencoder.layers[-1]
decoder = Model(encoded_input, decoder_layer(encoded_input))
```

以下脚本编译我们的自编码器模型。

## 脚本 6:

autoencoder.compile(optimizer='adadelta', loss='binary_crossentropy')

以下脚本训练自编码器模型。你可以看到，在Keras中编译自编码器的过程与任何其他神经网络类似。模型训练60个epoch，批量大小为256。你可以看到，训练时 **fit()** 方法的输入和输出都是训练图像。同样，对于验证，输入和输出都包含测试图像。这是因为自编码器是无监督的，训练时不需要训练标签。

## 脚本 7:

```
epochs = 60
batch_size = 256

autoencoder.fit(train_images, train_images,
                epochs=epochs,
                batch_size=batch_size,
                shuffle=True,
                validation_data=(test_images, test_images))
```

最后五个训练epoch的输出如下。

## 输出:

```
60000/60000 [==============================] - 2s 37us/step - loss: 0.1024 - val_loss: 0.1007
Epoch 57/60
60000/60000 [==============================] - 2s 38us/step - loss: 0.1022 - val_loss: 0.1004
Epoch 58/60
60000/60000 [==============================] - 2s 37us/step - loss: 0.1020 - val_loss: 0.1002
Epoch 59/60
60000/60000 [==============================] - 2s 38us/step - loss: 0.1017 - val_loss: 0.1000
Epoch 60/60
60000/60000 [==============================] - 2s 38us/step - loss: 0.1015 - val_loss: 0.0998
<keras.callbacks.callbacks.History at 0x7f2d631480f0>
```

我们的模型现在训练完成了。让我们使用我们之前创建的编码器和解码器来测试模型。记住，当你训练自编码器时，编码器和解码器所使用的编码层和解码层也被训练了。因此，编码器和解码器能够编码和解码图像。

## 脚本 8:

```
encoded_imgs = encoder.predict(test_images)
decoded_imgs = decoder.predict(encoded_imgs)
```

如果你检查encoded_imgs变量的形状，你会看到它包含10,000条记录，每条记录有32个维度，这意味着编码器已经通过 **predict()** 方法成功地将测试图像从784个维度压缩到32个维度。接下来，我们在解码器上调用 **predict()** 方法，并传入编码/压缩后的图像。解码器为每个压缩图像重建一个784维向量。

让我们打印测试集中的前五个原始图像，然后打印对应的重建图像，看看我们的自编码器表现如何。

## 脚本 9:

```
import matplotlib.pyplot as plt

n = 5 # how many digits we will display
plt.figure(figsize=(20, 4))
for i in range(n):
    # original images
    ax = plt.subplot(2, n, i + 1)
    plt.imshow(test_images[i].reshape(28, 28))
    plt.gray()
    ax.get_xaxis().set_visible(False)
    ax.get_yaxis().set_visible(False)
    # reconstructed images
    ax = plt.subplot(2, n, i + 1 + n)
    plt.imshow(decoded_imgs[i].reshape(28, 28))
    plt.gray()
    ax.get_xaxis().set_visible(False)
    ax.get_yaxis().set_visible(False)
plt.show()
```

## 输出:

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_234_0.png)

从输出中可以注意到，解码器已成功地从32维压缩图像表示中重建了784维图像。重建图像中发生了一些损失，正如你在数字1的顶部和数字4中看到的，但总体上，图像重建得相当完美。这就是自编码器用于图像压缩和重建的方式。在下一节中，你将详细研究自编码器如何用于异常检测。

### 8.3. 自编码器用于异常检测

数据集中的异常可以定义为与数据集中大多数记录表现的正常行为的偏差。自编码器可用于聚类，这意味着它们也可以用于检测异常，因为具有共同行为的记录会被聚集在一起。由于异常表现与大多数其他记录不同，它们将被分组在一起。

需要提及的重要一点是，自编码器不会标记聚类，即它们不能告诉你哪些记录是异常。自编码器只是将数据分成聚类。由你来决定哪个聚类代表异常，哪个聚类包含正常记录。

在本节中，你将开发一个能够发现钞票记录中异常的自编码器。自编码器将接收包含真实钞票信息（即非假钞）的输入特征。自编码器将返回一个阈值，可用于查找异常记录。

由于在训练集中，真实钞票记录中的异常记录将与假钞相似，因此该阈值随后可用于在测试集中做出关于哪些钞票是假的，哪些是真实的的决策。

让我们看一个简单的例子来看看这是如何工作的。

一如既往，第一步是导入所需的库。

## **脚本 10:**

```
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
```

以下脚本导入钞票数据集。该数据集也可在本书附带的Datasets文件夹中找到。

## 脚本 11:

banknote_data = pd.read_csv("https://raw.githubusercontent.com/AbhiRoy96/Banknote-Authentication-UCI-Dataset/master/bank_notes.csv ")

banknote_data.head()

## 输出:

| variance | skewness | curtosis | entropy | Target |
| --- | --- | --- | --- | --- |
| 0 | 3.62160 | 8.6661 | -2.8073 | -0.44699 | 0 |
| 1 | 4.54590 | 8.1674 | -2.4586 | -1.46210 | 0 |
| 2 | 3.86600 | -2.6383 | 1.9242 | 0.10645 | 0 |
| 3 | 3.45660 | 9.5228 | -4.0112 | -3.59440 | 0 |
| 4 | 0.32924 | -4.4552 | 4.5718 | -0.98880 | 0 |

该数据集包含四个特征：钞票的方差、偏度、峰度和熵。

接下来，我们将数据集分成特征和标签。记住，训练自编码器只需要特征，不需要标签。标签将稍后用于查看我们的自编码器如何创建聚类。

## 脚本 12:

```
X = banknote_data.drop(['Target'], axis=1)
y = banknote_data[['Target']]
```

让我们看看假钞和真钞之间的数据分布。

## 脚本 13:

banknote_data['Target'].value_counts()

## 输出:

```
0  762
1  610
Name: Target, dtype: int64
```

输出显示有762张真钞，而610张是假钞。让我们将数据分成训练集和测试集。

## 脚本 14:

```
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.3, random_state = 0)
```

## 脚本 15:

```
print(X_train.shape)
print(X_test.shape)
```

训练集包含960条记录，而测试集包含412条记录，因为我们以70%的训练集和30%的测试集将原始数据分开。

## 输出:

```
(960, 4)
(412, 4)
```

接下来，从测试集和训练集中，我们将移除假钞并只保留真钞。真钞是那些Target列包含0的记录。自编码器将检测具有真实记录的数据集中的异常记录。这些异常记录将不同于真钞。或者换句话说，我们可以说异常记录将类似于假钞的记录。利用这些信息，我们将在测试集中区分真钞和假钞。以下脚本从训练集中过滤出假钞。

## 脚本 16:

```
X_train_T = X_train.copy()
X_train_T['Target'] = y_train
X_train_T = X_train_T[X_train_T['Target']==0]
X_train_T = X_train_T.drop('Target', axis=1)
X_train_T = np.asarray(X_train_T).astype(np.float32)
```



X_test_T = X_test.copy()
X_test_T['Target'] = y_test
X_test_T = X_test_T[X_test_T['Target']==0]
X_test_T = X_test_T.drop('Target', axis=1)
X_test_T = np.asarray(X_test_T).astype(np.float32)

接下来，我们导入使用Keras创建自编码器所需的库。

## 脚本 17：

```python
import pandas as pd
import numpy as np
import re

from numpy import array
from tensorflow.keras.preprocessing.text import one_hot

from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Activation, LSTM, Dropout, Dense, Flatten, Input, Embedding, Conv1D, Input
from tensorflow.keras.models import Model
from sklearn.model_selection import train_test_split
from tensorflow.keras import regularizers
from sklearn.metrics import recall_score, classification_report, auc, roc_curve, accuracy_score
```

以下脚本为我们的自编码器创建神经网络模型。我们有一个编码层和一个解码层。编码层将4维输入特征编码为2维，解码层将2维压缩特征解码回4维。

## 脚本 18：

```python
epochs = 400
batch_size = 8
input_dim = X_train_T.shape[1]
encoding_dim = 2

input_layer = Input(shape=(input_dim, ))
## Encoder Layers
encoder_layer1 = Dense(encoding_dim, activation='relu')(input_layer)

decoder_output = Dense(input_dim, activation='linear')(encoder_layer1)

autoencoder = Model(inputs=input_layer, outputs=decoder_output)
autoencoder.summary()
```

## 输出：

```
Model: "model"

| Layer (type) | Output Shape | Param # |
| --- | --- | --- |
| input_1 (InputLayer) | [(None, 4)] | 0 |
| dense (Dense) | (None, 2) | 10 |
| dense_1 (Dense) | (None, 4) | 12 |

Total params: 22
Trainable params: 22
Non-trainable params: 0
```

以下脚本编译并训练模型。

## 脚本 19：

```python
autoencoder.compile(metrics=['accuracy'],
                   loss='mean_squared_error',
                   optimizer='adam')

history = autoencoder.fit(X_train_T, X_train_T,
                         epochs=epochs,
                         batch_size=batch_size,
                         shuffle=True,
                         validation_data=(X_test_T, X_test_T),
                         verbose=1)
```

最后五个轮次的输出如下所示。

## 输出：

```
Epoch 396/400
67/67 [==============================] - 0s 2ms/step - loss: 0.6606 - accuracy: 0.9660 - val_loss: 0.7477 - val_accuracy: 0.9871
Epoch 397/400
67/67 [==============================] - 0s 2ms/step - loss: 0.6607 - accuracy: 0.9660 - val_loss: 0.7467 - val_accuracy: 0.9871
Epoch 398/400
67/67 [==============================] - 0s 2ms/step - loss: 0.6601 - accuracy: 0.9660 - val_loss: 0.7477 - val_accuracy: 0.9871
Epoch 399/400
67/67 [==============================] - 0s 2ms/step - loss: 0.6606 - accuracy: 0.9660 - val_loss: 0.7471 - val_accuracy: 0.9871
Epoch 400/400
67/67 [==============================] - 0s 2ms/step - loss: 0.6612 - accuracy: 0.9660 - val_loss: 0.7506 - val_accuracy: 0.9871
```

接下来，我们希望在测试集上进行预测。我们可以使用 **predict()** 方法并传入测试集。

## 脚本 20：

```python
X_test_pred = autoencoder.predict(X_test)
```

X_test_pred变量包含了自编码器预测的测试记录的4维表示。下一步是找到实际测试记录值和预测测试记录值之间的均方误差。对于那些预测记录，如果其特征值与测试记录相似，均方误差会较小。

## 脚本 21：

```python
mean_seq_error = np.mean(np.power(X_test - X_test_pred, 2), axis=1)
```

接下来，为了找到异常记录，我们需要为均方误差找到一个阈值。然后，如果某个特定预测记录的均方误差大于该阈值，我们就会认为该记录是异常的，或者换句话说，该记录属于假钞，而不是真钞。我们可以使用ROC曲线来找到阈值均方误差值。ROC曲线返回均方误差的阈值值，然后可以用它来检测异常。关于ROC曲线的更多细节，请参见此链接。

https://towardsdatascience.com/understanding-auc-roc-curve-68b2303cc9c5

## 脚本 22：

```python
false_positive_rate, true_positive_rate, thresholds = roc_curve(y_test, mean_seq_error)
print('thresholds', np.mean(thresholds))
auc(false_positive_rate, true_positive_rate)
```

输出显示，均方误差值大于2.73的记录被认为是异常的，可能属于假钞记录。ROC值为0.97，这是一个非常好的值，因为完美的预测ROC值为1。

## 输出：

```
thresholds 2.731671437730215
0.9741139846743295
```

接下来，我们可以计算自编码器在测试集中对真钞和假钞进行聚类的准确率。在测试集中，那些预测均方误差大于阈值的记录被赋值为1，即假钞。否则，记录被赋值为0。接下来，你可以使用 **sklearn.metrics** 模块中的 **accuracy_score** 类来计算预测真钞和假钞的准确率。

## 脚本 23：

```python
final_threshold = np.mean(thresholds)
predicted_Values = [1 if i > final_threshold else 0 for i in mean_seq_error]
accuracy_score(y_test, predicted_Values)
```

## 输出：

```
0.9150485436893204
```

输出显示了高达91.50的惊人准确率，这表明我们的自编码器在对真钞和假钞进行聚类方面非常成功。

## 练习 8.1

### 问题 1：

在自编码器中，输入层的节点数量_____输出层的节点数量：

1. 小于
2. 大于
3. 小于或等于
4. 以上都不是

### 问题 2：

自编码器是以下哪种类型：

1. 强化学习算法
2. 监督学习算法
3. 无监督学习算法
4. 半监督学习算法

## 问题 3：

以下哪项是自编码器的应用？

1. 图像去噪
2. 推荐系统
3. 降维
4. 以上所有

## 练习 8.2

使用以下乳腺癌数据集，对患有乳腺癌的患者进行异常检测。将数据分为训练集和测试集。在训练集上学习检测异常的阈值，然后使用该阈值在整个测试集上进行预测。数据集可以通过以下脚本下载：

```python
import pandas as pd
from sklearn.datasets import load_breast_cancer
cancer = load_breast_cancer()

bc_data = pd.DataFrame(cancer.data, columns=cancer.feature_names)
bc_data['Target'] = pd.Series(cancer.target)
```

# 练习解答

## 练习 2.1

### 问题 1

在逻辑回归的最后一步，使用哪个函数来计算总误差：

1. 平均绝对误差
2. Sigmoid函数
3. 均方误差
4. 以上都不是

**答案：2**

### 问题 2

权重数量加偏置应该等于：

1. 数据中输入特征的数量
2. 多于输入特征的数量
3. 少于输入特征的数量
4. 比输入特征的数量多一个

**答案：4**

### 问题 3

梯度下降的目的是：

1. 最小化权重
2. 最小化偏置
3. 最大化代价
4. 最小化代价

**答案：4**

## 练习 2.2

使用以下数据集，应用逻辑回归函数对糖尿病患者和非糖尿病患者进行分类。同时打印准确率。你可以参考第2章第2.2节。

```python
import pandas as pd
import numpy as np

dataset = pd.read_csv("https://raw.githubusercontent.com/npradashnor/Pima-Indians-Diabetes-Dataset/master/diabetes.csv")
dataset.head()
```

### 解答：

```python
X = dataset.drop(['Outcome'], axis=1).values

y = dataset['Outcome'].values

y = y.reshape(y.shape[0], 1)

def define_parameters(n_weights):
    w = np.random.randn(n_weights, 1)
    b = np.random.randn()
    return w, b

def sigmoid(x):
    return 1 / (1 + np.exp(-x))

def sigmoid_der(x):
    return sigmoid(x) * (1 - sigmoid(x))

def predictions(w, b, X):
    XW = np.dot(X, w) + b
    z = sigmoid(XW)
    return z

def find_cost(z, y):
    m = y.shape[0]
    total_cost = (1 / m) * np.sum(np.square(z - y))
    return total_cost

def find_derivatives(X, y, z):
    m = y.shape[0]
```



## 练习 3.1

### 问题 1：

在一个包含三个输入特征、一个包含五个节点的隐藏层以及一个具有三个可能值的输出层的神经网络中，连接输入层和隐藏层的权重矩阵的维度是多少？请记住，输入数据的维度是 (m,3)，其中 m 是记录数。

- 1. [5,3]
- 2. [3,5]
- 3. [4,5]
- 4. [5,4]

**答案：2**

### 问题 2：

在多类别分类问题中，你在输出层使用哪个激活函数：

- 1. Sigmoid
- 2. 负对数似然
- 3. Relu
- 4. Softmax

**答案：4**

## 问题 3：

带有隐藏层的神经网络能够发现：

- 1. 线性边界
- 2. 非线性边界
- 3. 以上所有
- 4. 以上都不是

**答案：3**

## 练习 3.2

尝试通过用 Python 从零开始实现一个多类别分类神经网络，对以下具有三个类别的数据集进行分类。

```python
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(42)

cat1 = np.random.randn(800, 2) + np.array([0, -2])
cat2 = np.random.randn(800, 2) + np.array([2, 2])
cat3 = np.random.randn(800, 2) + np.array([-3, -3])

X = np.vstack([cat1, cat2, cat3])

labels = np.array([0]*800 + [1]*800 + [2]*800)

y = np.zeros((2400, 3))

for i in range(2400):
    y[i, labels[i]] = 1

x1 = X[:,0]
x2 = X[:,1]

plt.figure(figsize=(10,7))
plt.scatter(x1, x2, c= y, cmap=plt.cm.coolwarm)
```

![](img/f06a4f1decb50a3b9ab18c5b52ec93bf_248_0.png)

### 解答：

```python
def define_parameters(weights):
    weight_list = []
    bias_list = []
    for i in range(len(weights) - 1):
        
        w = np.random.randn(weights[i], weights[i+1])
        b = np.random.randn()
        
        weight_list.append(w)
        bias_list.append(b)
    
    return weight_list, bias_list

def softmax(X):
    expX = np.exp(X)
    return expX / expX.sum(axis=1, keepdims=True)

def sigmoid(x):
    return 1 / (1 + np.exp(-x))

def sigmoid_der(x):
    return sigmoid(x) * (1 - sigmoid(x))

def predictions(w, b, X):
    zh = np.dot(X, w[0]) + b[0]
    ah = sigmoid(zh)
    zo = np.dot(ah, w[1]) + b[1]
    ao = softmax(zo)
    return ao

def find_cost(ao, y):
    total_cost = np.sum(-y * np.log(ao))
    return total_cost

def find_derivatives(w, b, X):
    zh = np.dot(X, w[0]) + b[0]
    ah = sigmoid(zh)

    zo = np.dot(ah, w[1]) + b[1]
    ao = softmax(zo)

    # Backpropagation phase 1
    dcost_dzo = (ao - y)
    dzo_dwo = ah.T

    dwo = np.dot(dzo_dwo, dcost_dzo)
    dbo = np.sum(dcost_dzo)

    # Backpropagation phase 2
    dzo_dah = w[1].T
    dcost_dah = np.dot(dcost_dzo, dzo_dah)

    dah_dzh = sigmoid_der(zh)
    dzh_dwh = X.T
    dwh = np.dot(dzh_dwh, dah_dzh * dcost_dah)
    dbh = np.sum(dah_dzh * dcost_dah)

    return dwh, dbh, dwo, dbo

def update_weights(w, b, dwh, dbh, dwo, dbo, lr):
    w[0] = w[0] - lr * dwh
    w[1] = w[1] - lr * dwo

    b[0] = b[0] - lr * dbh
    b[1] = b[1] - lr * dbo

    return w, b

def my_multiout_neural_network(X, y, lr, epochs):
    error_list = []
    input_len = X.shape[1]
    output_len = y.shape[1]
    w, b = define_parameters([input_len, 10, output_len])

    for i in range(epochs):
        ao = predictions(w, b, X)
        cost = find_cost(ao, y)
        error_list.append(cost)
        dwh, dbh, dwo, dbo = find_derivatives(w, b, X)
        w, b = update_weights(w, b, dwh, dbh, dwo, dbo, lr)
        if i % 50 == 0:
            print(cost)
    return w, b, error_list

lr = 0.005
epochs = 1000
w, b, error_list = my_multiout_neural_network(X, y, lr, epochs)
```

## 练习 4.1

### 问题 1：

以下哪个损失函数可以用于回归问题：

- 1. 二元交叉熵
- 2. 分类交叉熵
- 3. 对数似然
- 4. 以上都不是

**答案：4**

### 问题 2：

当以下哪种情况发生时，我们说模型过拟合了：

- 1. 测试集上的结果优于训练集上的结果
- 2. 测试集和训练集上的结果相似
- 3. 训练集上的结果优于测试集上的结果
- 4. 以上都不是

**答案：3**

## 问题 3：

输出层中神经元的数量取决于：

- 1. 问题的类型
- 2. 可能的输出数量
- 3. 激活函数
- 4. 损失函数

**答案：2**

## 练习 4.2

```python
import seaborn as sns
import pandas as pd
import numpy as np

from tensorflow.keras.layers import Dense, Dropout, Activation
from tensorflow.keras.models import Model, Sequential
from tensorflow.keras.optimizers import Adam

diamond_data = sns.load_dataset('diamonds')

diamond_data.head()
```

| | carat | cut | color | clarity | depth | table | price | x | y | z |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 2 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| 3 | 0.29 | Premium | I | VS2 | 62.4 | 58.0 | 334 | 4.20 | 4.23 | 2.63 |
| 4 | 0.31 | Good | J | SI2 | 63.3 | 58.0 | 335 | 4.34 | 4.35 | 2.75 |

使用上方钻石数据集中的所有其他特征来预测钻石价格。

**提示：** 使用独热编码将分类变量转换为数值变量。

### 解答：

```python
diamond_data.shape
categorical_data = diamond_data.drop(['cut', 'color', 'clarity'], axis=1)

cut_1hot = pd.get_dummies(diamond_data.cut).iloc[:, 1:]
color_1hot = pd.get_dummies(diamond_data.color).iloc[:, 1:]
clarity_1hot = pd.get_dummies(diamond_data.clarity).iloc[:, 1:]

diamond_data = pd.concat([categorical_data, cut_1hot, color_1hot, clarity_1hot], axis=1)

X = diamond_data.drop(['price'], axis=1).values

y = diamond_data['price'].values

from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=40)

from sklearn.preprocessing import StandardScaler

sc = StandardScaler()
X_train = sc.fit_transform(X_train)
X_test = sc.transform(X_test)

def create_model(learning_rate, dropout_rate):
    model = Sequential()
    model.add(Dense(100, input_dim=X_train.shape[1], activation='relu'))
    model.add(Dropout(dropout_rate))
    model.add(Dense(50, activation='relu'))
    model.add(Dropout(dropout_rate))
    model.add(Dense(25, activation='relu'))
    model.add(Dropout(dropout_rate))
    model.add(Dense(1))
    adam = Adam(lr=learning_rate)
    model.compile(loss='mean_squared_error', optimizer=adam, metrics=['mae'])
    return model

dropout_rate = 0.1
epochs = 20
batch_size = 4
learn_rate = 0.001

model = create_model(learn_rate, dropout_rate)

model_history = model.fit(X_train, y_train, batch_size=batch_size, epochs=epochs, validation_split=0.2, verbose=1)

accuracies = model.evaluate(X_test, y_test, verbose=1)

print("Test Score:", accuracies[0])
print("Test MAE:", accuracies[1])
```

## 练习 5.1

### 问题 1



卷积神经网络输入图像的输入形状应该是什么？

-   1. 宽度，高度
-   2. 高度，宽度
-   3. 通道数，宽度，高度
-   4. 宽度，高度，通道数

答案：(4)

### 问题 2

即使在以下情况下，池化层也用于提取正确的特征：

-   1. 图像被反转
-   2. 图像被扭曲
-   3. 图像被压缩
-   4. 以上所有

答案：(4)

### 问题 3

ReLU 激活函数用于引入：

-   1. 线性
-   2. 非线性
-   3. 二次性
-   4. 以上都不是

答案：(2)

## 练习 5.2

使用 CFAR 10 图像数据集进行图像分类以识别图像。数据集如下：

```python
cifar_dataset = tf.keras.datasets.cifar10
```

## 解决方案：

```python
(training_images, training_labels), (test_images, test_labels) = cifar_dataset.load_data()

training_images, test_images = training_images/255.0, test_images/255.0

training_labels, test_labels = training_labels.flatten(), test_labels.flatten()
print(training_labels.shape)
print(training_images.shape)

output_classes = len(set(training_labels))
print("Number of output classes is: ", output_classes)

input_layer = Input(shape=training_images[0].shape)
conv1 = Conv2D(32, (3, 3), strides=2, activation='relu')(input_layer)

maxpool1 = MaxPool2D(2, 2)(conv1)

conv2 = Conv2D(64, (3, 3), strides=2, activation='relu')(maxpool1)

#conv3 = Conv2D(128, (3,3), strides=2, activation='relu')(conv2)

flat1 = Flatten()(conv2)

drop1 = Dropout(0.2)(flat1)

dense1 = Dense(512, activation='relu')(drop1)
drop2 = Dropout(0.2)(dense1)

output_layer = Dense(output_classes, activation='softmax')(drop2)

model = Model(input_layer, output_layer)

model.compile(optimizer='adam', loss='sparse_categorical_crossentropy', metrics=['accuracy'])
model_history = model.fit(training_images, training_labels, epochs=20, validation_data=(test_images, test_labels), verbose=1)
```

## 练习 6.1

### 问题 1：

传递给 LSTM 输入层的特征集的形状应该是：

-   1. 记录数，特征数，时间步数
-   2. 时间步数，特征数，记录数
-   3. 特征数，时间步数，记录数
-   4. 记录数，时间步数，特征数

答案：4

### 问题 2：

在多对多序列问题中，用于连接编码器和解码器层的是哪个层：

-   1. 时间分布层
-   2. 重复向量层
-   3. 全连接层
-   4. Softmax 层

答案：2

## 问题 3：

图像到文本描述是以下哪类问题的示例：

-   1. 一对一序列问题
-   2. 多对一序列问题
-   3. 多对多序列问题
-   4. 一对多序列问题

答案：4

## 练习 6.2

使用数据集中提供的 Facebook 训练和测试数据，预测 Facebook 公司第二天的收盘股价。

## 解决方案：

```python
import pandas as pd
import numpy as np
fb_complete_data = pd.read_csv("/content/fb_train.csv")

fb_training_processed = fb_complete_data[['Close']].values

from sklearn.preprocessing import MinMaxScaler
scaler = MinMaxScaler(feature_range=(0, 1))

fb_training_scaled = scaler.fit_transform(fb_training_processed)

fb_training_features = []
fb_training_labels = []
for i in range(60, len(fb_training_scaled)):
    fb_training_features.append(fb_training_scaled[i-60:i, 0])
    fb_training_labels.append(fb_training_scaled[i, 0])

X_train = np.array(fb_training_features)
y_train = np.array(fb_training_labels)

X_train = np.reshape(X_train, (X_train.shape[0], X_train.shape[1], 1))

import numpy as np
import matplotlib.pyplot as plt
from tensorflow.keras.layers import Input, Activation, Dense, Flatten, Dropout, LSTM
from tensorflow.keras.models import Model

input_layer = Input(shape=(X_train.shape[1], 1))
lstm1 = LSTM(100, activation='relu', return_sequences=True)(input_layer)
do1 = Dropout(0.2)(lstm1)
lstm2 = LSTM(100, activation='relu', return_sequences=True)(do1)
do2 = Dropout(0.2)(lstm2)
lstm3 = LSTM(100, activation='relu', return_sequences=True)(do2)

do3 = Dropout(0.2)(lstm3)
lstm4 = LSTM(100, activation='relu')(do3)
do4 = Dropout(0.2)(lstm4)

output_layer = Dense(1)(do4)
model = Model(input_layer, output_layer)
model.compile(optimizer='adam', loss='mse')

print(X_train.shape)

print(y_train.shape)
y_train = y_train.reshape(-1, 1)
print(y_train.shape)

model_history = model.fit(X_train, y_train, epochs=100, verbose=1, batch_size=32)

fb_testing_complete_data = pd.read_csv("/content/fb_test.csv")
fb_testing_processed = fb_testing_complete_data[['Close']].values

fb_all_data = pd.concat((fb_complete_data['Close'], fb_testing_complete_data['Close']), axis=0)

test_inputs = fb_all_data[len(fb_all_data) - len(fb_testing_complete_data) - 60:].values
print(test_inputs.shape)

test_inputs = test_inputs.reshape(-1, 1)
test_inputs = scaler.transform(test_inputs)
print(test_inputs.shape)

fb_test_features = []
for i in range(60, 80):
    fb_test_features.append(test_inputs[i-60:i, 0])

X_test = np.array(fb_test_features)
print(X_test.shape)

X_test = np.reshape(X_test, (X_test.shape[0], X_test.shape[1], 1))
print(X_test.shape)

y_pred = model.predict(X_test)
y_pred = scaler.inverse_transform(y_pred)

plt.figure(figsize=(8, 6))
plt.plot(fb_testing_processed, color='red', label='Actual Facebook Stock Price')
plt.plot(y_pred, color='green', label='Predicted Facebook Stock Price')
plt.title('Facebook Stock Prices')
plt.xlabel('Date')
plt.ylabel('Stock Price')
plt.legend()
plt.show()
```

## 练习 7.1

### 问题 1

以下哪项不是预训练的词嵌入？

-   1. Glove
-   2. Stanford
-   3. Peeking
-   4. 以上所有

答案：3

### 问题 2

Keras 嵌入层的第一个参数应该是什么？

-   1. 输入向量维度
-   2. 输出向量维度
-   3. 词嵌入大小
-   4. 词汇表大小

答案：4

### 问题 3

如果你想直接将嵌入层与全连接层连接，需要使用哪个层？

-   1. 将 `return_sequence` 设置为 False 的 LSTM 层
-   2. 带有最大池化的 CNN 层
-   3. 展平层
-   4. 以上都不是

答案：3

## 练习 7.2

使用我们在 7.4 节用于情感分类的 IMDB 数据集，使用 RNN 进行情感分类。

看看使用 RNN 是否能获得比 7.4 节更好的结果。

## 解决方案：

```python
import pandas as pd
import numpy as np
import re
import nltk
from nltk.corpus import stopwords

from numpy import array
from tensorflow.keras.preprocessing.text import one_hot
from tensorflow.keras.preprocessing.sequence import pad_sequences
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Activation, LSTM, Dropout, Dense, Flatten, Input, Embedding, Conv1D
from tensorflow.keras.models import Model
from sklearn.model_selection import train_test_split

from tensorflow.keras.preprocessing.text import Tokenizer
from google.colab import drive
drive.mount('/gdrive')
imdb_data = pd.read_csv("/gdrive/My Drive/datasets/IMDB Dataset.csv")

imdb_data.head()

embedding_inputs = Input(shape=(maxlen))
embedding_layer = Embedding(vocab_size, 100, weights=[embedd_mat], trainable=False)(embedding_inputs)
lstm1 = LSTM(128, activation='relu', return_sequences=True)(embedding_layer)
lstm2 = LSTM(64, activation='relu')(lstm1)

drop1 = Dropout(0.2)(lstm2)
dense1 = Dense(512, activation='relu')(drop1)
drop2 = Dropout(0.2)(dense1)
output_layer = Dense(1, activation='sigmoid')(drop2)

model = Model(embedding_inputs, output_layer)
model.compile(optimizer='adam', loss='binary_crossentropy', metrics=['accuracy'])
from tensorflow.keras.utils import plot_model
plot_model(model, to_file='model_plot1.png', show_shapes=True, show_layer_names=True)
history = model.fit(X_train, y_train, batch_size=128, epochs=10, verbose=1, validation_split=0.2)

score = model.evaluate(X_test, y_test, verbose=1)
print(score[0])
print(score[1])
```

## 练习 8.1

### 问题 1：

在自编码器中，输入层的节点数____输出层的节点数：

-   1. 小于
-   2. 大于
-   3. 小于或等于
-   4. 以上都不是

**答案：4**

### 问题 2：

自编码器是以下哪种类型：

-   1. 强化学习算法
-   2. 监督学习算法
-   3. 无监督学习算法



4. 半监督学习算法

**答案：3**

## 问题 3：

以下哪一项是自编码器的应用？

- 1. 图像去噪
- 2. 推荐系统
- 3. 降维
- 4. 以上全部

**答案：4**

## 练习 8.2

使用如下乳腺癌数据集，对患有乳腺癌的患者进行异常检测。将此数据划分为训练集和测试集。在训练集上学习检测异常的阈值，并使用该阈值对整个测试集进行预测。数据集可通过以下脚本下载：

```python
import pandas as pd
from sklearn.datasets import load_breast_cancer
cancer = load_breast_cancer()

bc_data = pd.DataFrame(cancer.data, columns=cancer.feature_names)
bc_data["Target"] = pd.Series(cancer.target)
```

**注意：** 以下解决方案仅为如何完成练习 8.2 任务的**基础方案**。你可以调整维度和神经网络层以获得更好的结果。

**解答：**

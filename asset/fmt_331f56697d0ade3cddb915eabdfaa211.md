

# Ubuntu 18.04：安装深度学习的 TensorFlow 和 Keras

> 原文：<https://pyimagesearch.com/2019/01/30/ubuntu-18-04-install-tensorflow-and-keras-for-deep-learning/>

![](img/b1bf2d77fcc5c7d93f7ec6e815585bd1.png)

在本教程中，您将学习如何使用 TensorFlow 和 Keras 配置您的 Ubuntu 18.04 机器进行深度学习。

在开始使用计算机视觉和深度学习时，配置深度学习装备是成功的一半。我以提供高质量的教程为荣，这些教程可以帮助您让您的环境为有趣的东西做好准备。

本指南将帮助你用必要的深度学习工具设置你的 Ubuntu 系统，用于 (1) 你自己的项目和 (2) 我的书，[*用 Python 进行计算机视觉的深度学习*](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)。

所需要的只是 Ubuntu 18.04，一些时间/耐心，以及*可选的*一个 NVIDIA GPU。

如果你是**苹果用户**，你可以按照我的 **[macOS Mojave 深度学习安装说明](https://pyimagesearch.com/2019/01/30/macos-mojave-install-tensorflow-and-keras-for-deep-learning/)！**

**要了解如何用 TensorFlow、Keras、mxnet 配置 Ubuntu 进行深度学习，*继续阅读*。**

## Ubuntu 18.04：安装深度学习的 TensorFlow 和 Keras

2019 年 1 月 7 日，我向现有客户（一如既往免费升级）和新客户发布了我的[深度学习书籍](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)的 2.1 版本。

伴随兼容性代码更新的是全新的预配置环境，消除了配置您自己的系统的麻烦。换句话说，我将汗水和时间投入到创建近乎完美的可用环境中，您可以在不到 5 分钟的时间内启动这些环境。

这包括更新的 (1) VirtualBox 虚拟机和 (2) Amazon machine instance (AMI)：

*   [深度学习虚拟机](https://pyimagesearch.com/2017/09/22/deep-learning-python-ubuntu-virtual-machine/)是独立的，可以在任何运行 VirtualBox 的操作系统中独立运行。
*   我的[深度学习 AMI](https://pyimagesearch.com/2017/09/20/pre-configured-amazon-aws-deep-learning-ami-with-python/) 其实是互联网上所有人都可以免费使用的（收费当然适用于 AWS 收费）。如果你在家里/工作场所/学校没有 GPU，而你需要使用一个或多个 GPU 来训练深度学习模型，这是一个很好的选择。这是我用 GPU 在云端深度学习时用的 ***一模一样的系统***。

虽然有些人可以使用 VM 或 AMI，但你已经到达这里，因为你需要在你的 Ubuntu 机器上配置你自己的深度学习环境。

配置你自己系统的过程不适合胆小的人，尤其是第一次。如果你仔细按照步骤操作，并额外注意*可选的* GPU 设置，我相信你会成功的。

如果你遇到困难，只需[给我发信息](https://pyimagesearch.com/contact)，我很乐意帮忙。DL4CV 客户可以使用配套的网站门户获得更快的响应。

我们开始吧！

### 步骤 1：安装 Ubuntu 依赖项

在我们开始之前，启动一个终端或 SSH 会话。SSH 用户可能会选择使用一个名为`screen`的程序（如果你熟悉它的话）来确保你的会话在你的互联网连接中断时不会丢失。

准备好之后，继续更新您的系统：

```py
$ sudo apt-get update
$ sudo apt-get upgrade
```

让我们安装开发工具、图像和视频 I/O 库、GUI 包、优化库和其他包：

```py
$ sudo apt-get install build-essential cmake unzip pkg-config
$ sudo apt-get install libxmu-dev libxi-dev libglu1-mesa libglu1-mesa-dev
$ sudo apt-get install libjpeg-dev libpng-dev libtiff-dev
$ sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
$ sudo apt-get install libxvidcore-dev libx264-dev
$ sudo apt-get install libgtk-3-dev
$ sudo apt-get install libopenblas-dev libatlas-base-dev liblapack-dev gfortran
$ sudo apt-get install libhdf5-serial-dev
$ sudo apt-get install python3-dev python3-tk python-imaging-tk
```

**CPU 用户：** 跳到 ***【第五步】***。

**GPU 用户：** CUDA 9 需要 gcc v6，但 Ubuntu 18.04 附带 gcc v7，因此我们需要安装 gcc 和 g++ v6：

```py
$ sudo apt-get install gcc-6 g++-6
```

### 步骤 2：安装最新的 NVIDIA 驱动程序（仅限 GPU）

[![](img/1c7619aaefe7f510080ce76ecb11b40c.png)](https://pyimagesearch.com/wp-content/uploads/2019/01/ubuntu1804_dl_install_gpu_only.jpg)

**Figure 1:** Steps 2-4 require that you have an NVIDIA CUDA-capable GPU. A GPU with 8GB memory is recommended. *If you do not have a GPU, just skip to **Step #5.***

此步骤仅针对 **GPU 用户**。

***注意：*** *这一节与我的 [Ubuntu 16.04 深度学习安装指南](https://pyimagesearch.com/2017/09/27/setting-up-ubuntu-16-04-cuda-gpu-for-deep-learning-with-python/)有相当大的不同，所以确保你仔细地遵循它**。***

让我们继续将 NVIDIA PPA 库添加到 Ubuntu 的 Aptitude 包管理器中：

```py
$ sudo add-apt-repository ppa:graphics-drivers/ppa
$ sudo apt-get update
```

现在，我们可以非常方便地安装我们的 NVIDIA 驱动程序：

```py
$ sudo apt install nvidia-driver-396
```

继续并重新启动，以便在机器启动时激活驱动程序：

```py
$ sudo reboot now
```

一旦您的计算机启动，您回到终端或重新建立了 SSH 会话，您将需要验证 NVIDIA 驱动程序是否已成功安装：

```py
$ nvidia-smi
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 396.54                 Driver Version: 396.54                    |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  Tesla K80           Off  | 00000000:00:1E.0 Off |                    0 |
| N/A   58C    P0    61W / 149W |      0MiB / 11441MiB |     99%      Default |
+-------------------------------+----------------------+----------------------+

+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID   Type   Process name                             Usage      |
|=============================================================================|
|  No running processes found                                                 |
+-----------------------------------------------------------------------------+
```

在第一个表格的顶行，我们有 NVIDIA GPU 驱动程序版本。

接下来的两行显示了您的 GPU 类型（在我的例子中是 Tesla K80）以及使用了多少 GPU 内存——这个空闲的 K80 使用了大约 12GB 的 0Mb。

`nvidia-smi`命令还将向您展示使用下表中的 GPU 运行的进程。如果您在 Keras 或 mxnet 正在训练时发出这个命令，您会看到 Python 正在使用 GPU。

这里一切看起来都很好，所以我们可以前进到 ***【步骤 3】***。

### 步骤 3：安装 CUDA 工具包和 cuDNN（仅限 GPU）

这一步是针对 **GPU 用户**的。

前往 NVIDIA 开发者网站下载 CUDA 9.0。您可以通过此直接链接访问下载内容：

[https://developer.nvidia.com/cuda-90-download-archive](https://developer.nvidia.com/cuda-90-download-archive)

***注意：*** TensorFlow v1.12 需要 CUDA v9.0（除非你想从我不推荐的源码构建 TensorFlow）。

NVIDIA 尚未正式支持 Ubuntu 18.04，但 Ubuntu 17.04 驱动程序仍将工作。

从 CUDA Toolkit 下载页面进行以下选择：

1.  *"Linux"*
2.  *"x86_64"*
3.  *"Ubuntu"*
4.  *【17.04】*（也适用于 18.04）
5.  *run file*（本地）

...就像这样：

![](img/75dfe14e07415ef55c4038703101d7c0.png)

**Figure 2:** Downloading the NVIDIA CUDA Toolkit 9.0 for Ubuntu 18.04.

您可能只想将链接复制到剪贴板，并使用 `wget` 命令下载运行文件：

```py
$ wget https://developer.nvidia.com/compute/cuda/9.0/Prod/local_installers/cuda_9.0.176_384.81_linux-run
```

请务必复制完整的 URL：

`https://developer.nvidia.com/compute/cuda/9.0/Prod/local_installers/cuda_9.0.176_384.81_linux-run`

从那里开始安装，让我们继续安装 CUDA 工具包。这要求我们首先通过`chmod`命令给脚本*可执行文件*权限，然后我们使用超级用户的凭证（可能会提示您输入 root 密码）：

```py
$ chmod +x cuda_9.0.176_384.81_linux-run
$ sudo ./cuda_9.0.176_384.81_linux-run --override
```

***注意：*** 需要 `--override` 开关，否则 CUDA 安装程序会抱怨 gcc-7 还在安装。

在安装过程中，您必须：

*   使用*"空格"*向下滚动并接受条款和条件
*   选择 `y` 为*"在不支持的配置上安装"*
*   选择 `n` 为*"为 Linux-x86_64 384.81 安装 NVIDIA 加速图形驱动？"*
*   保留所有其他默认值（有些是`y`，有些是`n`）。对于路径，只需按下*"回车"*。

现在我们需要更新我们的 `~/.bashrc` 文件，使其包含 CUDA 工具包：

```py
$ nano ~/.bashrc
```

nano 文本编辑器非常简单，但是您可以随意使用您喜欢的编辑器，如 vim 或 emacs。滚动到底部并添加以下行：

```py
# NVIDIA CUDA Toolkit
export PATH=/usr/local/cuda-9.0/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda-9.0/lib64
```

[![](img/828b93658da736ea83ac42f4808612b1.png)](https://pyimagesearch.com/wp-content/uploads/2019/01/ubuntu1804_dl_install_bashrc_cuda.jpg)

**Figure 3:** Editing the `~/.bashrc` profile for the CUDA Toolkit. CUDA allows you to use your GPU for deep learning and other computation.

用 nano 保存和退出，只需按*"ctrl+o"*，然后按*"回车"*，最后按*"ctrl+x"*。

保存并关闭 bash 概要文件后，继续重新加载文件：

```py
$ source ~/.bashrc
```

从这里您可以确认 CUDA 工具包已经成功安装：

```py
$ nvcc -V
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2017 NVIDIA Corporation
Built on Fri_Sep__1_21:08:03_CDT_2017
Cuda compilation tools, release 9.0, V9.0.176
```

### 步骤 4：安装 cuDNN（CUDA 深度学习神经网络库）（仅限 GPU）

对于这一步，您需要在 NVIDIA 网站上创建一个帐户 + 下载 cuDNN。

以下是链接：

[https://developer.nvidia.com/cudnn](https://developer.nvidia.com/cudnn)

当您登录到该页面后，继续进行以下选择：

1.  *"下载 cuDNN"*
2.  登录并检查*"我同意 cuDNN 软件许可协议的服务条款"*
3.  *"存档的 cuDNN 版本"*
4.  ***"cuDNN v7.4.1（2018.11.8）for CUDA 9.0"***
5.  ***【cuDNN Linux 库】***

您的选择应该使您的浏览器页面看起来像这样：

[![](img/0ad8360f81279aa735c1db2a1449f391.png)](https://pyimagesearch.com/wp-content/uploads/2019/01/ubuntu1804_dl_install_cudnn.jpg)

**Figure 4:** Downloading cuDNN from the NVIDIA developer website in order to set up our Ubuntu system for deep learning.

一旦文件驻留在您的个人计算机上，您可能需要将它们放置到您的 GPU 系统中。您可以使用以下命令将文件 SCP 到您的 GPU 机器上（如果您使用 EC2 密钥对）：

```py
$ scp -i EC2KeyPair.pem ~/Downloads/cudnn-9.0-linux-x64-v7.4.1.5.tgz \
	username@your_ip_address:~
```

在 GPU 系统上（通过 SSH 或在桌面上），以下命令会将 cuDNN 安装到 Ubuntu 18.04 系统的正确位置：


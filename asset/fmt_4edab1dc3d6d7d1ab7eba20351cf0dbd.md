
# 如何在 Ubuntu 上安装 TensorFlow 2.0

> 原文：<https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-ubuntu/>

[![](img/560b127cde99feaa961383f79edf4808.png)](https://pyimagesearch.com/wp-content/uploads/2019/12/tensorflow2_install_ubuntu_header.jpg)

在本教程中，您将学习在 Ubuntu 系统上安装 TensorFlow 2.0，无论有无 GPU。

TensorFlow 2.0 中有许多重要的更新，包括急切执行、自动微分和更好的多 GPU/分布式训练支持，**但最重要的更新是 Keras 现在是 TensorFlow 的官方高级深度学习 API。**

简而言之——在训练自己的深度神经网络时，你应该使用 TensorFlow 2.0（即`tf.keras`）内的 Keras 实现。官方的 Keras 包仍然会收到错误修复，但是所有的新特性和实现都将在`tf.keras`中。

**Francois Chollet（Keras 的创建者）以及 TensorFlow 的开发者和维护者都建议您使用`tf.keras`继续前进。**

此外，如果你有我的书《用 Python 进行计算机视觉的深度学习》的副本，你应该使用这个指南在你的 Ubuntu 系统上安装 TensorFlow 2.0。

在本教程中，您将学习如何在 Ubuntu 上安装 TensorFlow 2.0。

或者，[点击此处获取我的 **macOS + TensorFlow 2.0** 安装说明](https://pyimagesearch.com/2019/12/09/how-to-install-tensorflow-2-0-on-macos)。

**要了解如何在 Ubuntu 上安装 TensorFlow 2.0，继续阅读。**

## 如何在 Ubuntu 上安装 TensorFlow 2.0

在本教程的第一部分，我们将讨论预配置的深度学习开发环境，这是我的书《用 Python 进行计算机视觉的深度学习》的一部分。

从那里，您将了解为什么应该使用 TensorFlow 2.0，包括 TensorFlow 2.0 中的 Keras 实现。

然后我们将在我们的 Ubuntu 系统上配置和安装 TensorFlow 2.0。

我们开始吧。

### 预先配置的深度学习环境

[![](img/8af9f77b92646857ea2edd80832c4997.png)](https://pyimagesearch.com/wp-content/uploads/2017/09/deep_learning_vm_header.png)

**Figure 1:** My deep learning Virtual Machine with TensorFlow, Keras, OpenCV, and all other Deep Learning and Computer Vision libraries you need, pre-configured and pre-installed.

当谈到使用深度学习和 Python 时，我强烈推荐使用基于 Unix 的环境。

深度学习工具可以更容易地配置和安装在 Linux 上，允许您快速开发和运行神经网络。

当然，配置自己的深度学习 + Python + Linux 开发环境可能是一项非常繁琐的任务，尤其是如果您是 Linux 新手，是命令行/终端的初学者，或者是手动编译和安装包的新手。

为了帮助您快速启动深度学习 + Python 教育，我创建了两个预配置的环境：

1. [**预配置 VirtualBox Ubuntu 虚拟机（VM）**](https://pyimagesearch.com/2017/09/22/deep-learning-python-ubuntu-virtual-machine/) 拥有成功所需的所有必要深度学习库（包括 *Keras*、*TensorFlow*、*scikit-learn*、*scikit-image*、*OpenCV* 等）***预配置*** 和 ***预安装***。
2. [**预先配置的深度学习亚马逊机器映像（AMI）**](https://pyimagesearch.com/2017/09/20/pre-configured-amazon-aws-deep-learning-ami-with-python/)，它运行在亚马逊网络服务（AWS）的弹性计算（EC2）基础设施上。互联网上的任何人都可以免费使用这个环境，不管你是否是我的 DL4CV 客户（需要支付云/GPU 费用）。深度学习库是 ***预装的***，除了 *TFOD API*、*Mask R-CNN*、*RetinaNet*、*mxnet* 之外还包括 #1 中列出的两个。

我 ***强烈敦促*** 如果您正在阅读我的书籍，请考虑使用我预先配置的环境。使用预先配置好的环境不是欺骗——**他们只是让你专注于学习，而不是系统管理员的工作。**

如果你更熟悉微软 Azure 的基础设施，一定要[看看他们的数据科学虚拟机（DSVM），包括我对环境的评论](https://pyimagesearch.com/2018/03/21/my-review-of-microsofts-deep-learning-virtual-machine/)。Azure 团队为你维护了一个很好的环境，我不能说他们提供了足够高的支持，同时我确保我所有的深度学习章节都在他们的系统上成功运行。

也就是说，预配置环境并不适合所有人。

在本教程的剩余部分，我们将作为“深度学习系统管理员”在我们的裸机 Ubuntu 上安装 TensorFlow 2.0。

### 为什么是 TensorFlow 2.0，Keras 在哪里？

[![](img/bb3f5b929ec41c38767fb9af456ec427.png)](https://pyimagesearch.com/wp-content/uploads/2019/10/keras_vs_tfdotkeras_relationship.png)

**Figure 2:** Keras and TensorFlow have a complicated history together. When installing TensorFlow 2.0 on Ubuntu, keep in mind that Keras is the official high-level API built into TensorFlow.

Twitter 上似乎每天都在进行一场关于最佳深度学习框架的战争。问题是这些讨论对每个人的时间都是适得其反的。

我们*应该*谈论的是你的新模型架构，以及你如何应用它来解决问题。

也就是说，我使用 Keras 作为我的日常深度学习库和这个博客的主要教学工具。

如果你能学会 Keras，你将在 TensorFlow、PyTorch、mxnet 或任何其他类似的框架中得心应手。它们只是你工具箱中不同的棘轮扳手，可以完成相同的目标。

Francois Chollet（Keras 的主要维护者/开发者）在 2015 年 3 月 27 日将他的第一个 Keras 版本提交到了他的 GitHub 上。此后，该软件经历了多次更改和迭代。

2019 年早些时候，TensorFlow v1.10.0 中引入了`tf.keras`子模块。

现在有了 TensorFlow 2.0，Keras 是 TensorFlow 的官方高级 API。

从现在开始，`keras`包将只接收错误修复。如果现在想用 Keras，需要用 TensorFlow 2.0。

要了解更多关于 Keras 和 TensorFlow 的婚姻，一定要阅读[我之前的文章](https://pyimagesearch.com/2019/10/21/keras-vs-tf-keras-whats-the-difference-in-tensorflow-2-0/)。

TensorFlow 2.0 具有一系列新功能，包括：

* 通过`tf.keras`将 Keras 集成到 TensorFlow 中
* 会话和急切执行
* 自动微分
* 模型和层子类化
* 更好的多 GPU/分布式培训支持
* 面向移动/嵌入式设备的 TensorFlow Lite
* TensorFlow 扩展用于部署生产模型

**长话短说——如果你想使用 Keras 进行深度学习，那么你需要安装 TensorFlow 2.0。**

### 配置您的 TensorFlow 2.0 + Ubuntu 深度学习系统

在计算机上安装 TensorFlow 2.0 的以下说明假设：

* 您拥有系统的管理权限
* 您可以打开一个终端，或者您有一个到目标机器的活动 SSH 连接
* 你知道如何操作命令行。

我们开始吧！

#### 第一步：安装 Ubuntu + TensorFlow 2.0 深度学习依赖项

此步骤针对**GPU 用户和非 GPU 用户。**

我们的 Ubuntu 安装说明假设你使用的是 Ubuntu 18.04 LTS 版。这些说明将于 2003 年 4 月 18 日进行测试。

我们将首先打开一个终端并更新我们的系统：

```py
$ sudo apt-get update
$ sudo apt-get upgrade
```

从那里我们将安装编译器工具：

```py
$ sudo apt-get install build-essential cmake unzip pkg-config
$ sudo apt-get install gcc-6 g++-6
```

然后我们将安装`screen`，这是一个用于同一个窗口中多个终端的工具——我经常用它进行远程 SSH 连接：

```py
$ sudo apt-get install screen
```

从那里我们将安装 X windows 库和 OpenGL 库：

```py
$ sudo apt-get install libxmu-dev libxi-dev libglu1-mesa libglu1-mesa-dev
```

以及图像和视频 I/O 库：

```py
$ sudo apt-get install libjpeg-dev libpng-dev libtiff-dev
$ sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
$ sudo apt-get install libxvidcore-dev libx264-dev
```

接下来，我们将安装优化库：

```py
$ sudo apt-get install libopenblas-dev libatlas-base-dev liblapack-dev gfortran
```

和用于处理大型数据集的 HDF5：

```py
$ sudo apt-get install libhdf5-serial-dev
```

我们还需要我们的 Python 3 开发库，包括 TK 和 GTK GUI 支持：

```py
$ sudo apt-get install python3-dev python3-tk python-imaging-tk
$ sudo apt-get install libgtk-3-dev
```

**如果你有 GPU**，继续**步骤 #2**。

否则，**如果你没有 GPU**，跳到**步骤 #3**。

#### 第 2 步（仅限 GPU）：安装 NVIDIA 驱动程序、CUDA 和 cuDNN

[![](img/cc07a078fc2156d808053d220fcd38af.png)](https://pyimagesearch.com/wp-content/uploads/2019/12/tensorflow2_install_ubuntu_gpu_only.png)

**Figure 3:** How to install TensorFlow 2.0 for a GPU machine.

此步骤 ***仅针对*** **GPU 用户**。

在这一步中，我们将在 Ubuntu 上为 TensorFlow 2.0 安装 NVIDIA GPU 驱动程序、CUDA 和 cuDNN。

我们需要添加一个 apt-get 存储库，以便我们可以安装 NVIDIA GPU 驱动程序。这可以在您的终端中完成：

```py
$ sudo add-apt-repository ppa:graphics-drivers/ppa
$ sudo apt-get update
```

继续安装您的 NVIDIA 显卡驱动程序：

```py
$ sudo apt-get install nvidia-driver-418
```

然后发出 reboot 命令，等待系统重新启动：

```py
$ sudo reboot now
```

回到终端/SSH 连接后，运行`nvidia-smi`命令查询 GPU 并检查其状态：

```py
$ nvidia-smi
Fri Nov 22 03:14:45 2019
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 430.50       Driver Version: 430.50       CUDA Version: 10.1     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  Tesla V100-SXM2...  Off  | 00000000:00:1E.0 Off |                    0 |
| N/A   41C    P0    39W / 300W |      0MiB / 16160MiB |      0%      Default |
+-------------------------------+----------------------+----------------------+
+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID   Type   Process name                             Usage      |
|=============================================================================|
|  No running processes found                                                 |
+-----------------------------------------------------------------------------+
```

`nvidia-smi`命令输出有助于查看您的 GPU 的健康状况和使用情况。

让我们继续**下载 CUDA 10.0**。从现在开始，我推荐 CUDA 10.0，因为它现在非常可靠和成熟。

以下命令将从你的终端下载和安装 CUDA 10.0：

```py
$ cd ~
$ mkdir installers
$ cd installers/
$ wget https://developer.nvidia.com/compute/cuda/10.0/Prod/local_installers/cuda_10.0.130_410.48_linux
$ mv cuda_10.0.130_410.48_linux cuda_10.0.130_410.48_linux.run
$ chmod +x cuda_10.0.130_410.48_linux.run
$ sudo ./cuda_10.0.130_410.48_linux.run --override
```

***注意：** 当你执行这些命令时，注意长 URLs 文件名引起的换行。*

系统将提示您接受最终用户许可协议（EULA）。在此过程中，您可能会遇到以下错误：

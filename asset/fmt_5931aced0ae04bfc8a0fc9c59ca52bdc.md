
# 基于 Movidius NCS 的树莓派实时目标检测

> 原文：<https://pyimagesearch.com/2018/02/19/real-time-object-detection-on-the-raspberry-pi-with-the-movidius-ncs/>

![Real-time object detection on the Raspberry Pi + Movidius NCS GIF](img/f22b29f675d1e70eec26912184bf6fb5.png)

今天的帖子是受丹妮尔的启发，丹妮尔是一位 PyImageSearch 的读者，她上周给我发了一封电子邮件，问我：

> 嗨阿德里安，
>
> 我很喜欢你的博客，我尤其喜欢上周关于英特尔 Movidius NCS 的[图像分类的帖子](https://pyimagesearch.com/2018/02/12/getting-started-with-the-intel-movidius-neural-compute-stick/)。
>
> 我仍在考虑为个人项目购买一台英特尔 Movidius NCS。
>
> 我的项目包括使用 Raspberry Pi 进行对象检测，在这里我使用了自己定制的 Caffe 模型。您提供的用于在 Pi 的 CPU 上应用对象检测的[基准脚本](https://pyimagesearch.com/2017/10/16/raspberry-pi-deep-learning-object-detection-with-opencv/)太慢了，我需要更快的速度。
>
> NCS 对我的项目来说是个好选择吗？它能帮助我实现更高的 FPS 吗？

问得好，丹妮尔。谢谢你的关心。

简短的回答是肯定的，你可以使用 Movidius NCS 和你自己定制的 Caffe 模型进行物体检测。如果您正在处理直播或录制的视频，您甚至可以获得高帧速率。

但是有一个条件。

我告诉 Danielle，她需要在她的(Ubuntu 16.04)机器上安装成熟的 Movidius SDK。我还提到从 Caffe 模型生成图形文件并不总是简单明了的。

在今天的帖子中，你将学习如何：

- 在您的机器上安装 Movidius SDK
- 使用 SDK 生成对象检测图形文件
- 为 Raspberry Pi + NCS 编写一个实时对象检测脚本

看完这篇文章后，你会对 Movidius NCS 有一个很好的了解，并且知道它是否适合你的 Raspberry Pi + 对象检测项目。

**要开始在 Raspberry Pi 上进行实时物体检测，*继续阅读。***

***弃用声明：*** *本文使用 Movidius SDK 和 APIv1/APIv2，API v1/API v2 现已被 Intel 的 OpenVINO 软件取代，用于使用 Movidius NCS。[在这篇 PyImageSearch 文章](https://pyimagesearch.com/2019/04/08/openvino-opencv-and-movidius-ncs-on-the-raspberry-pi/)中了解更多关于 OpenVINO 的信息。*

## 树莓派上的实时目标检测

今天的博文分为五个部分。

首先，我们将安装 Movidius SDK，然后学习如何使用 SDK 来生成 Movidius 图形文件。

在此基础上，我们将编写一个脚本，使用英特尔 Movidius Neural compute stick 进行实时对象检测，该计算棒可用于 Pi（或稍加修改的替代单板计算机）。

接下来，我们将测试脚本并比较结果。

在之前的帖子中，我们学习了如何使用 CPU 和 OpenCV DNN 模块在 Raspberry Pi 上执行[实时视频对象检测](https://pyimagesearch.com/2017/10/16/raspberry-pi-deep-learning-object-detection-with-opencv/)。我们实现了大约 0.9 FPS，这是我们的基准比较。今天，我们将看看与 Pi 配对的 NCS 如何与使用相同模型的 Pi CPU 进行比较。

最后，我收集了一些常见问题（FAQ）。请经常参考这一部分——我希望随着我收到的评论和电子邮件的增多，这一部分会越来越多。

### 安装英特尔 Movidius SDK

[![](img/131b9fe73964f0b63b5421080cb08e98.png)](https://pyimagesearch.com/wp-content/uploads/2018/02/ncs-workflow.png)

**Figure 1:** The Intel Movidius NCS workflow (image credit: [Intel](https://qconsf.com/sf2017/system/files/presentation-slides/qconf_presentation.pdf))

***弃用声明：*** *本文使用 Movidius SDK 和 APIv1/APIv2，API v1/API v2 现已被 Intel 的 OpenVINO 软件取代，用于使用 Movidius NCS。[在这篇 PyImageSearch 文章](https://pyimagesearch.com/2019/04/08/openvino-opencv-and-movidius-ncs-on-the-raspberry-pi/)中了解更多关于 OpenVINO 的信息。*

上周，我回顾了 Movidius 的工作流程。该工作流程有四个基本步骤：

1. 使用全尺寸机器训练模型
2. 使用 SDK 和 NCS 将模型转换成可部署的图形文件
3. 编写一个 Python 脚本来部署图形文件并处理结果
4. 将 Python 脚本和图形文件部署到配有英特尔 Movidius NCS 的单板计算机上

在本节中，我们将学习如何安装 SDK，其中包括 TensorFlow、Caffe、OpenCV 和英特尔的 Movidius 工具套件。

要求：

- **独立的**机器或虚拟机。我们会在上面安装 **Ubuntu 16.04 LTS**
- 根据下载速度和机器性能，需要 30-60 分钟
- NCS USB stick 移动器

我强调了*“单机”*，因为这台机器*仅*用于 Movidius 开发非常重要。

换句话说，**不要在“日常开发和生产力使用”的机器**上安装 SDK，那里可能已经安装了 Python 虚拟环境和 OpenCV。安装过程并不是完全孤立的，它可能会改变系统中现有的库。

然而，还有一种选择：

使用 VirtualBox 虚拟机（或其他虚拟化系统）并在虚拟机中运行独立的 Ubuntu 16.04 操作系统。

VM 的优点是你可以把它安装在日常使用的机器上，并且仍然保持 SDK 的独立性。缺点是你不能通过虚拟机访问 GPU。

Danielle 想要使用 Mac，而 VirtualBox 在 Mac 上运行良好，所以让我们沿着这条路走下去。请注意，您也可以在 Windows 或 Linux 主机上运行 VirtualBox，这可能会更容易。

在我们开始之前，我想提醒大家注意我们将要进行的非标准虚拟机设置。我们将配置 USB 设置，这将允许 Movidius NCS 保持正常连接。

据我从论坛上看，这些是 Mac 专用的 VM USB 设置（但我不确定）。请在评论区分享你的经历。

#### 下载 Ubuntu 和 Virtualbox

让我们开始吧。

首先，下载 Ubuntu 16.04 64 位 `.iso` 图片。你可以从[官方 Ubuntu 16.04.3 LTS 下载页面](http://releases.ubuntu.com/16.04/)获取。你可以直接抓取 `.iso` 文件，或者使用种子以获得更快的下载速度。

在 Ubuntu 下载的时候，如果你没有 Oracle VirtualBox，就抓取适合你操作系统的安装程序（我运行的是 macOS）。你可以[在这里](https://www.virtualbox.org/wiki/Downloads)下载 VirtualBox。

**非虚拟机用户：**如果你不打算在虚拟机上安装 SDK，那么你可以跳过下载/安装 Virtualbox。相反，向下滚动到“安装操作系统”，但忽略关于虚拟机和虚拟光驱的信息——你可能会使用 USB 拇指驱动器进行安装。

当你下载了 VirtualBox，而 Ubuntu `.iso` 还在继续下载时，可以安装 VirtualBox。通过向导安装非常容易。

从那里，因为我们将使用 USB 直通，我们需要扩展包。

#### 安装扩展包

让我们导航回 [VirtualBox 下载页面](https://www.virtualbox.org/wiki/Downloads)并下载 Oracle VM 扩展包（如果您还没有的话）。

扩展包的版本必须与您正在使用的 Virtualbox 的版本相匹配。如果您有任何正在运行的虚拟机，您会想要关闭它们以便安装扩展包。安装扩展包轻而易举。

#### 创建虚拟机

一旦下载了 Ubuntu 16.04 映像，启动 VirtualBox，并创建一个新的虚拟机：

[![](img/a62a48955916b66f4d62fdd59b299210.png)](https://pyimagesearch.com/wp-content/uploads/2018/02/pi_ncs_objectdetection_create_vm.jpg)

**Figure 2:** Creating a VM for the Intel Movidius SDK.

为您的虚拟机提供合理的设置：

- 我暂时选择了 2048MB 的内存。
- 我选择了 2 个虚拟 CPU。
- 我设置了一个 40Gb 的动态分配 VDI（Virtualbox 磁盘映像）。

前两个设置很容易在以后更改，以获得主机和来宾操作系统的最佳性能。

至于第三个设置，为操作系统和 SDK 提供足够的空间是很重要的。如果空间不足，您可以随时“连接”另一个虚拟磁盘并装载它，或者您可以扩展操作系统磁盘（仅限高级用户）。

#### USB 直通设置

根据定义，虚拟机实际上是作为软件运行的。本质上，这意味着它没有访问硬件的权限，除非您特别授予它权限。这包括相机、USB、磁盘等。

这是我必须在英特尔表单上做一些挖掘的地方，以确保 Movidius 可以与 MacOS 一起工作（因为最初它在我的设置上不工作）。

Ramana @ Intel 在论坛上提供了关于如何设置 USB 的[“非官方”指导](https://ncsforum.movidius.com/discussion/140/mac-os-x#latest)。您的里程可能会有所不同。

为了让虚拟机访问 USB NCS，我们需要更改设置。

转到虚拟机的*“设置”*，编辑*“端口”>“USB”*，以反映一个*“USB 3.0 (xHCI)控制器”*。

您需要为 Movidius 设置 USB2 和 USB3 设备过滤器，以无缝保持连接。

为此，点击*“添加新 USB 过滤器”*图标，如图所示：

[![](img/e7be9ccbb4b2deab9b20b92dc2547ffc.png)](https://pyimagesearch.com/wp-content/uploads/2018/02/pi_ncs_objectdetection_vm_usbfilter.jpg)

**Figure 3:** Adding a USB Filter in VirtualBox settings to accommodate the Intel Movidius NCS on MacOS.

在那里，您需要创建两个 USB 设备过滤器。大多数字段可以留空。我只是给了每个人一个名字，并提供了供应商 ID。

1. **名称：** *Movidius1*，**厂商 ID：** *03e7*，**其他字段：** *空白*
2. **名称：** *Movidius2*，**厂商 ID：** *040e*，**其他字段：** *空白*

下面是第一个例子：

[![](img/d3365e0617c6d44146cf375ebf508f21.png)](https://pyimagesearch.com/wp-content/uploads/2018/02/pi_ncs_objectdetection_vm_usbfilterdetails.jpg)

**Figure 4:** Two Virtualbox USB device filters are required for the Movidius NCS to work in a VM on MacOS.

请务必保存这些设置。

#### 安装操作系统

要安装操作系统，请“插入” `.iso` 镜像到虚拟光驱中。为此，请转到*“设置”*，然后在*“存储”*下选择*“控制器：IDE > 空”*，并点击磁盘图标（用红框标出）。然后找到并选择你新下载的 Ubuntu `.iso` 文件。

[![](img/b3af2353c73cfd3ff9415fb74d4d4103.png)](https://pyimagesearch.com/wp-content/uploads/2018/02/pi_ncs_objectdetection_vm_insertdisk.jpg)

**Figure 5:** Inserting an Ubuntu 16.04 .iso file into a Virtualbox VM.

验证所有设置，然后启动您的机器。

按照提示进入*“安装 Ubuntu”*。如果您的互联网连接速度很快，您可以选择“安装 Ubuntu 时下载更新”。我*没有*选择*“安装第三方软件……”*选项。

下一步是*“擦除磁盘并安装 Ubuntu”*——这是一个安全的操作，因为我们刚刚创建了空的 VDI 磁盘。在那里，设置系统名称和用户名+密码。

一旦指示您重新启动并移除虚拟光盘，您就差不多准备好了。

首先，让我们更新我们的系统。打开终端并键入以下内容来更新您的系统：

```py
$ sudo apt-get update && sudo apt-get upgrade
```

#### 安装来宾附件

**非虚拟机用户：**您应该跳过这一部分。

从这里开始，因为我们将使用 USB 设备（Intel NCS），所以让我们安装来宾附件。Guest additions 还支持虚拟机和主机之间的双向复制/粘贴，以及其他不错的共享工具。

可以通过转到虚拟箱的设备菜单并点击*“插入来宾附件 CD 映像……”*来安装来宾附件：

[![](img/6567c96e471c51253436bdbcda2205e4.png)](https://pyimagesearch.com/wp-content/uploads/2018/02/pi_ncs_objectdetection_vm_guestadditions.jpg)

**Figure 6:** Virtualbox Guest Additions for Ubuntu has successfully been installed.

按照提示按*“返回关闭此窗口……”*完成安装。

#### 拍快照

**非虚拟机用户：**您可以跳过这一部分，或者通过您喜欢的方法备份您的*台式机/笔记本电脑*。

从那里开始，我喜欢**重启**，然后**拍摄我的虚拟机的“快照”**。

重启很重要，因为我们刚刚更新并安装了很多软件，希望确保更改生效。

此外，如果我们在安装过程中出现任何错误或问题，快照将允许我们进行回滚——正如我们将发现的那样，在安装过程中会遇到一些问题，可能会让您被 Movidius SDK 绊倒，因此这是一个值得的步骤。

一定要花时间给你的系统拍快照。进入 VirtualBox 菜单栏，按下*“机器 > 拍摄快照”*。

您可以为快照命名，如*“已安装的操作系统和来宾添加项”*，如下所示：

[![](img/60760a562c7c3db21c8c6e393ed18546.png)](https://pyimagesearch.com/wp-content/uploads/2018/02/pi_ncs_objectdetection_vm_snapshot.jpg)

**Figure 7:** Taking a snapshot of the Movidius SDK VM prior to actually installing the SDK.

#### 在 Ubuntu 上安装英特尔 Movidius SDK

本节假设你（a）按照上面的说明在虚拟机上安装了 Ubuntu 16.04 LTS，或者（b）正在台式机/笔记本电脑上使用全新安装的 Ubuntu 16.04 LTS *。*

英特尔使安装 SDK 的过程变得非常简单。为此干杯！

但是就像我上面说的，我希望有一种先进的方法。我喜欢简单，但我也喜欢控制我的电脑。

让我们从终端安装 Git：

```py
$ sudo apt-get install git
```

从那里开始，让我们非常紧密地遵循英特尔的指示，这样就不会有任何问题。

打开一个终端并跟随：

```py
$ cd ~
$ mkdir workspace
$ cd workspace
```

现在我们在工作区中，让我们克隆出 **NCSDK** 和 **NC App Zoo**：

```py
$ git clone https://github.com/movidius/ncsdk.git
$ git clone https://github.com/movidius/ncappzoo.git
```

从那里，您应该导航到`ncsdk`目录并安装 SDK：

```py
$ cd ~/workspace/ncsdk
$ make install
```

你可能想出去呼吸点新鲜空气，或者给自己拿杯咖啡（或者啤酒，看时间了）。这个过程大约需要 15 分钟，取决于您的主机性能和下载速度。

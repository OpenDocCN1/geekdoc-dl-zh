
### 步骤 #4.b：为 GPU 模式安装 mxnet

这一步只针对 **GPU 用户**。如果您的计算机上没有 GPU，请参考上面的纯 CPU 说明。

首先，我们需要准备我们的系统，用 NVIDIA CUDA 驱动程序替换默认驱动程序：

```py
$ sudo apt-get install linux-image-generic linux-image-extra-virtual
$ sudo apt-get install linux-source linux-headers-generic
```

我们现在将安装 [CUDA 工具包](https://developer.nvidia.com/cuda-toolkit)。安装的这一部分要求您注意所有说明，并注意系统警告和错误。

首先，通过创建一个新文件来禁用新内核驱动程序：

```py
$ sudo nano /etc/modprobe.d/blacklist-nouveau.conf
```

然后将以下几行添加到文件中，然后保存+退出：

```py
blacklist nouveau
blacklist lbm-nouveau
options nouveau modeset=0
alias nouveau off
alias lbm-nouveau off
```

如果您使用的是 `nano`，您的屏幕应该是这样的，但是您可以随意使用其他终端文本编辑器：

[![](img/1335b0f866065fa93a5dcbe7af629c32.png)](https://pyimagesearch.com/wp-content/uploads/2017/11/mxnext_install_gpu_blacklist.png)

**Figure 4：** 在安装支持 GPU 的 mxnet 深度学习之前，已创建 `blacklist_noveau.conf` 文件。

不要忘记我们更新初始 RAM 文件系统并重启机器的关键步骤：

```py
$ echo options nouveau modeset=0 | sudo tee -a /etc/modprobe.d/nouveau-kms.conf
$ sudo update-initramfs -u
$ sudo reboot
```

如果您通过 SSH 连接，您的会话将会结束，您需要等待一段时间才能重新连接。

#### 安装 CUDA

现在让我们从 NVIDIA CUDA Toolkit 网站获取 CUDA Toolkit v8.0 版：

[https://developer.nvidia.com/cuda-80-ga2-download-archive](https://developer.nvidia.com/cuda-80-ga2-download-archive)

然后，您应该为您的系统选择合适的下载。我假设你用的是 Ubuntu 16.04，所以你的浏览器应该是这样的：

[![](img/6effaaf2c374ea59500a86147003f1f7.png)](https://pyimagesearch.com/wp-content/uploads/2017/11/mxnet_install_gpu_cuda_download.png)

**Figure 5：** 为运行 Ubuntu 16.04 的 GPU 机器选择 CUDA 8.0 下载。

注意我是如何选择 `Linux => x86_64 => Ubuntu => 16.04 runfile (local)` 的。

从该屏幕下载文件名为 `cuda_8.0.61_375.26_linux-run` 或类似名称的 `-run` 文件。

为此，只需右击复制下载链接，并使用 `wget` 回到您的终端下载文件：

```py
wget https://developer.nvidia.com/compute/cuda/8.0/Prod2/local_installers/cuda_8.0.61_375.26_linux-run
```

**重要提示：** 在撰写本文时，NVIDIA 网站上有一个小的出入。如 **图 5** 所示，在“基础安装程序”下载下，文件名（如所写）以 `.run` 结尾。实际可下载的文件以 `-run` 结尾。你现在应该可以复制我的 `wget` + URL 命令了，除非 NVIDIA 再次更改文件名。

**注意：** 您需要点击上面代码块工具栏中的 < = > 按钮来展开代码块。这将使您能够将**的完整 URL** 复制到 `-run` 文件中。

从这里开始，您需要做的就是解压 `-run` 文件：

```py
$ chmod +x cuda_8.0.61_375.26_linux-run
$ mkdir installers
$ sudo ./cuda_8.0.61_375.26_linux-run -extract=`pwd`/installers
```

执行 `-run` 脚本大约需要一分钟。

现在让我们安装 NVIDIA 内核驱动程序：

```py
$ cd installers
$ sudo ./NVIDIA-Linux-x86_64-375.26.run
```

在此步骤中，您需要遵循屏幕上的提示，其中之一是接受 EULA。

然后，我们可以将 NVIDIA 可加载内核模块添加到 Linux 内核中：

```py
$ modprobe nvidia
```

最后，安装 CUDA 工具包和示例：

```py
$ sudo ./cuda-linux64-rel-8.0.61-21551265.run
$ sudo ./cuda-samples-linux-8.0.61-21551265.run
```

您需要接受许可并再次按照提示进行操作。当它要求您指定安装路径时，您可以按下 `<enter>` 接受默认值。

既然已经安装了 NVIDIA CUDA 驱动程序和工具，让我们更新 `~/.bashrc` 以包含使用 nano 的 CUDA 工具包：

```py
$ nano ~/.bashrc
```

将这些行附加到文件的末尾：

```py
# NVIDIA CUDA Toolkit
export PATH=/usr/local/cuda-8.0/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda-8.0/lib64/
```

接下来，重新加载 `~/.bashrc` 并通过编译+运行 `deviceQuery` 示例程序来测试 CUDA 工具包的安装：

```py
$ source ~/.bashrc
$ cd /usr/local/cuda-8.0/samples/1_Utilities/deviceQuery
$ sudo make
$ ./deviceQuery
deviceQuery, CUDA Driver = CUDART, CUDA Driver Version = 8.0, CUDA Runtime Version = 8.0,
 NumDevs = 1, Device0 = Tesla K80
Result = PASS
```

从这里开始，如果你有一个 `Result = PASS`，那么我们准备安装 cuDNN。

#### 安装 cuDNN

对于这一步，你需要[在 NVIDIA](https://developer.nvidia.com/accelerated-computing-developer-program) 创建一个免费账户，并[下载 cuDNN](https://developer.nvidia.com/cudnn)。

对于本教程，请务必下载用于 Linux 的 cuDNN v6.0**，这是 TensorFlow 所需要的（假设你想在你的深度学习机器上安装 TensorFlow 和 mxnet）*。

NVIDIA **需要认证才能访问下载**，因此你将无法使用 `wget` 下载文件。

如果你在本地机器上，你可以通过浏览器下载 cuDNN 文档。

然而，如果您在一台*远程机器*上（即，SSH'ing 到一台机器上），您将希望首先将文件下载到您的*本地机器*和*，然后*使用 `scp` 来传输文件（当然，同时用您适当的值替换 `username` 和 `your_ip_address`）：

```py
$ scp -i EC2KeyPair.pem ~/Downloads/cudnn-8.0-linux-x64-v6.0.tgz \
	username@your_ip_address:~
```

现在文件已经在你的远程 GPU 机器上了（在我的例子中是 EC2），解压文件，然后将结果文件分别复制到 `lib64` 和 `include` 中，使用 `-P` 开关保留符号链接：

```py
$ cd ~
$ tar -zxf cudnn-8.0-linux-x64-v6.0.tgz
$ cd cuda
$ sudo cp -P lib64/* /usr/local/cuda/lib64/
$ sudo cp -P include/* /usr/local/cuda/include/
$ cd ~
```

这就是安装 cuDNN 的方法——这一步相当简单，只要你保存了符号链接，你就可以开始了。

#### 用 CUDA 安装 mxnet

让我们用 Python 克隆已经过 [*计算机视觉深度学习测试的 mxnet 库和检出分支 `0.11.0`*](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)：

```py
$ cd ~
$ git clone --recursive https://github.com/apache/incubator-mxnet.git mxnet --branch 0.11.0
```

然后我们可以编译 mxnet：

```py
$ cd mxnet
$ make -j4 \
	USE_OPENCV=1 \
	USE_BLAS=openblas \
	USE_CUDA=1 \
	USE_CUDA_PATH=/usr/local/cuda \
	USE_CUDNN=1
```

最后，我们需要将 mxnet 符号链接到我们的 `dl4cv` 环境：

```py
$ cd ~/.virtualenvs/dl4cv/lib/python3.5/site-packages/
$ ln -s ~/mxnet/python/mxnet mxnet
$ cd ~
```

**注意：** 务必**不要**删除你 home 文件夹里的 mxnet 目录。我们的 Python 绑定在那里，我们还需要 `~/mxnet/bin` 中的文件来创建序列化的图像数据集。

### 步骤 #5：验证安装

最后一步是测试 mxnet 是否已经正确安装：

```py
$ workon dl4cv
$ python
>>> import mxnet
>>>
```

[![](img/af706fdcfa9733596a2d651269e153ba.png)](https://pyimagesearch.com/wp-content/uploads/2017/11/mxnet_install_validating_install.png)

**Figure 6：** 验证我们的 mxnet 深度学习安装成功完成。

如果 mxnet 导入没有错误，那么恭喜你——你已经成功安装了用于深度学习的 mxnet。

### 接下来是什么？我推荐 [PyImageSearch 大学](https://pyimagesearch.com/pyimagesearch-university/?utm_source=blogPost&utm_medium=bottomBanner&utm_campaign=What%27s%20next%3F%20I%20recommend)。

**课程信息：**

60+ 总课时，64+ 学时点播代码演练视频，最后更新：2022 年 12 月

★★★ 4.84（128 评分），15800+ 学员报名人数

**我强烈**

你是否认为学习计算机视觉和深度学习必须是耗时的、势不可挡的、复杂的？还是必须涉及复杂的数学和方程？还是需要计算机科学的学位？

那是*而不是*的情况。

要掌握计算机视觉和深度学习，你需要的只是有人用*简单、直观的*术语向你解释事情。*而这正是我做的*。我的使命是改变教育和复杂的人工智能主题的教学方式。

如果你是认真学习计算机视觉的，你的下一站应该是 PyImageSearch 大学，最全面的计算机视觉、深度学习以及今天在线的 OpenCV 课程。在这里，你将学习如何成功地将计算机视觉应用到你的工作、研究和项目中。和我一起掌握计算机视觉。

**PyImageSearch 大学里面你会发现：**

*   ✓ **60+ 课程** 关于基础计算机视觉、深度学习和 OpenCV 主题
*   ✓ **60+ 完成证书**
*   ✓ **64+ 小时** 点播视频
*   ✓ **新课程*将定期发布*** 以确保你能跟上最新技术
*   ✓ **预配置的 Jupyter notebook 在 Google Colab 中**
*   ✓ 在您的网页浏览器中运行所有代码示例——适用于 Windows、macOS 和 Linux（无需配置开发环境！）
*   ✓ 访问 PyImageSearch
*   ✓ 在**所有 500+ 教程的集中代码仓库中**，**轻松点击下载**代码、数据集、预训练模型等
*   ✓ **访问** 手机、笔记本、台式机和其他设备

**[点击这里加入 PyImageSearch 大学](https://pyimagesearch.com/pyimagesearch-university/?utm_source=blogPost&utm_medium=bottomBanner&utm_campaign=What%27s%20next%3F%20I%20recommend)**

## 摘要

在今天的博客文章中，你学习了如何在你的 Ubuntu 机器上安装 mxnet 进行深度学习，包括*纯 CPU*和*基于 GPU 的*培训。

一旦你开始使用 mxnet，你会发现它：

*   包括 **Caffe-like 二进制文件** 来帮助你构建高效的备份图像记录文件（这将为你*节省大量*磁盘空间）。
*   提供了一个类似 Keras 的 API 来构建深度神经网络（尽管 mxnet 肯定比 Keras 更冗长）。

现在，你已经配置好了你的深度学习环境，我建议你采取下一步，看看我的新书，《用 Python 进行计算机视觉的深度学习》。

在书中，你将从**学习深度学习的基础**开始，然后逐步学习更高级的内容，包括从零开始在具有挑战性的 ImageNet 数据集上训练网络的**。

你还会发现我的**个人蓝图/最佳实践**，我用它来决定*在面临新问题时应用哪种深度学习技术*。

要了解更多关于用 Python 进行计算机视觉深度学习的*、*、**、[只需点击这里](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)、**、*。

否则，请务必*在下面的表格*中输入您的电子邮件地址，以便在 PyImageSearch 上发布新的博客文章时得到通知。

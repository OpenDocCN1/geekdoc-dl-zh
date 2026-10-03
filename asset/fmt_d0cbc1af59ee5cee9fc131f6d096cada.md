
```bash
$ source ~/.bashrc
```

接下来，创建您的 **Python 3 虚拟环境**：

```bash
$ mkvirtualenv cv -p python3
```

这里我们使用 Python 3 创建了一个名为`cv`的 Python 虚拟环境。展望未来，我推荐 Python 3 和 OpenCV 4+。

**注意：** Python 2.7 将于 2020 年 1 月 1 日到达生命的尽头，所以我**不**推荐使用 Python 2.7。

您可以随意命名虚拟环境，但是我在 PyImageSearch 上使用`cv`作为标准命名约定。

如果你的 RPi 上有一个 Raspberry Pi 相机模块，你现在也应该安装 **PiCamera API**：

```bash
$ pip install "picamera[array]"
```

### 步骤#4(a 或 b)：决定你想要 1 分钟的快速安装还是 2 小时的完整安装

从这里开始，您需要决定安装的其余部分。有两个选择。

1. **步骤#4a：pip 安装 OpenCV 4**：如果你决定 pip 安装 OpenCV，你将在几秒钟内完成。这是迄今为止安装 OpenCV 最快、最简单的*方法*。这是我向 90%的人推荐的方法——尤其是初学者。在此步骤之后，您将*跳到* **步骤#5** 来测试您的安装。

2. **步骤#4b：从源代码编译 OpenCV 4**：这个方法给你 OpenCV 4 的**完全安装**。根据您的 Raspberry Pi 中的处理器，这将需要 2-4 个小时。

如上所述，我强烈建议您使用 pip 说明。它们速度更快，可以为你 90%的项目工作。此外，专利算法只能用于教育目的（专利算法也有很多很好的替代品）。

### 步骤 4a：pip 安装 OpenCV 4

在几秒钟内，你可以将 OpenCV 安装到虚拟环境中：

```bash
$ pip install opencv-contrib-python==4.1.0.25
```

**2019-11-21 更新：** 读者反映，通过 pip 安装的 OpenCV 4 的某些版本在树莓 Pi 上无法正常工作。如果您没有使用上面代码块中提到的 OpenCV 的特定版本，当您从 Python 中执行`import cv2`时，您可能会遇到一个“**未定义的符号：__atomic_fetch_add8**”错误，表示`libatomic`错误。

如果你观察终端输出，你会看到安装的是 OpenCV 3.4 而不是 OpenCV 4？

怎么回事？

在撰写本文时，PiWheels 还没有用 Raspbian Buster 的预编译 OpenCV 4 二进制文件进行更新。PiWheels 通常会稍微落后于 OpenCV 的最新版本，这可能是为了确保主要 Raspbian 版本之间的兼容性。**一旦 OpenCV 4 为 PiWheels 发布，我将更新这一部分。**

这就是事情的全部。您现在可以跳到**步骤#5** 来测试您的安装。

### 步骤 4b：从源代码编译 OpenCV 4

此选项安装 OpenCV 的完整安装，包括专利（“非自由”）算法。

**注意：** 如果您遵循了步骤 4a，请不要遵循步骤 4b。

让我们继续下载 OpenCV 源代码，包括 [opencv](https://github.com/opencv/opencv) 和 [opencv_contrib](https://github.com/opencv/opencv_contrib) 库，然后解包：

```bash
$ cd ~
$ wget -O opencv.zip https://github.com/opencv/opencv/archive/4.1.1.zip
$ wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/4.1.1.zip
$ unzip opencv.zip
$ unzip opencv_contrib.zip
$ mv opencv-4.1.1 opencv
$ mv opencv_contrib-4.1.1 opencv_contrib
```

对于这篇博文，我们将使用 OpenCV 4.1.1；但是，随着 OpenCV 新版本的发布，您可以更新相应的版本号。

#### 增加您的交换空间

在你开始编译之前，你必须 ***增加你的交换空间***。增加交换空间将使你能够用树莓派*的全部四个核心* 编译 OpenCV（而不会因为内存耗尽而导致编译挂起）。

继续打开您的`/etc/dphys-swapfile`文件：

```bash
$ sudo nano /etc/dphys-swapfile
```

…然后编辑`CONF_SWAPSIZE`变量：

```bash
# set size to absolute value, leaving empty (default) then uses computed value
#   you most likely don't want this, unless you have an special disk situation
# CONF_SWAPSIZE=100
CONF_SWAPSIZE=2048
```

注意，我将交换空间从 100MB 增加到了 **2048MB**。这对于在 Raspbian Buster 上用多核编译 OpenCV 至关重要。

**2019-11-21 更新：** 我们的测试表明，在 OpenCV 编译时，2048MB 的交换对于防止锁定是最有效的。

通过`ctrl + x`、`y`、`enter`保存并退出。

如果你不增加 SWAP，你的 Pi 很可能会在编译过程中挂起。

从那里，重新启动交换服务：

```bash
$ sudo /etc/init.d/dphys-swapfile stop
$ sudo /etc/init.d/dphys-swapfile start
```

**注意：** 增加交换空间是烧坏你的 Raspberry Pi microSD 卡的好方法。基于闪存的存储可以执行的写入次数有限，直到卡基本上无法再容纳 1 和 0。我们只会在短时间内启用大规模互换，所以这没什么大不了的。无论如何，一定要在安装 OpenCV + Python 后备份你的`.img`文件，以防你的卡意外提前死亡。你可以在本页的[阅读更多关于大容量交换损坏存储卡的信息](https://www.bitpi.co/2015/02/11/how-to-change-raspberry-pis-swapfile-size-on-rasbian/)。

#### 在 Raspbian Buster 上编译并安装 OpenCV 4

我们现在准备在 Raspberry Pi 4 上编译和安装完整的、优化的 OpenCV 库。

使用`workon`命令确保您处于`cv`虚拟环境中：

```bash
$ workon cv
```

然后，将 NumPy（一个 OpenCV 依赖项）安装到 Python 虚拟环境中：

```bash
$ pip install numpy
```

并从那里配置您的构建：

```bash
$ cd ~/opencv
$ mkdir build
$ cd build
$ cmake -D CMAKE_BUILD_TYPE=RELEASE \
    -D CMAKE_INSTALL_PREFIX=/usr/local \
    -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib/modules \
    -D ENABLE_NEON=ON \
    -D ENABLE_VFPV3=ON \
    -D BUILD_TESTS=OFF \
    -D INSTALL_PYTHON_EXAMPLES=OFF \
    -D OPENCV_ENABLE_NONFREE=ON \
    -D CMAKE_SHARED_LINKER_FLAGS=-latomic \
    -D BUILD_EXAMPLES=OFF ..
```

我想提请大家注意四个 CMake 标志：

- **(1)** 霓虹灯和 **(2)** VFPv3 优化标志已启用。这几行代码可以确保你在 Raspberry Pi 上为 ARM 处理器编译出最快、最优化的 OpenCV（**第 7 行和第 8 行**）。
  - **注：** *树莓 Pi Zero W* 硬件不兼容 NEON 或 VFPv3。如果你正在编译一个 Raspberry Pi Zero W，一定要删除**第 7 行和第 8 行**。
- **(3)** 专利“非自由”算法给你 OpenCV 的完整安装（**第 11 行**）。
- 并且通过深入 OpenCV 的源代码，确定了我们需要 **(4)** `-latomic`共享链接器标志（**第 12 行**）。

现在我想花一点时间让大家意识到初学者的一个常见陷阱：

- 在上面的端子板中，您将目录更改为`~/opencv/`。
- 然后在其中创建一个`build/`目录，并在其中更改目录。
- **如果您试图在不在`~/opencv/build`目录中的情况下执行 CMake，CMake 将会失败。** 试着运行`pwd`看看在运行`cmake`之前*你在哪个工作目录*。

在为编译准备和配置 OpenCV 时，`cmake`命令将需要大约 3-5 分钟的时间来运行。

当 CMake 完成时，一定要检查 Python 3 部分下 CMake 的输出：

请注意`Interpreter`、`Libraries`、`numpy`和`packages`路径变量是如何正确设置的。这些都是指我们的`cv`虚拟环境。

现在继续操作，**向上滚动**以确保**“非自由算法”**被设置为已安装：

如你所见，OpenCV 4 的“非自由算法”将被编译+安装。

现在我们已经为 OpenCV 4 编译做好了准备，是时候使用所有四个内核启动编译过程了：

```bash
$ make -j4
```

[![](img/2dcd84d79d47c19f92eeadea25e4b5d0.png)](https://pyimagesearch.com/wp-content/uploads/2019/09/install_opencv4_buster_make_complete.jpg)

**Figure 9：** We used Make to compile OpenCV 4 on a Raspberry Pi 4 running Raspbian Buster.

运行`make`可能需要 1-4 个小时，这取决于你的 Raspberry Pi 硬件（本教程与 Raspberry Pi 3B、3B+和 4 兼容）。在撰写本文时，Raspberry Pi 4 是最快的。

假设 OpenCV 编译没有错误（如我上面的截图所示），您可以在您的 Raspberry Pi 上安装您的 OpenCV 优化版本：

```bash
$ sudo make install
$ sudo ldconfig
```

#### 重置您的交换

***别忘了回去*** 给你的`/etc/dphys-swapfile`文件还有：

1. 将`CONF_SWAPSIZE`重置为 100MB。
2. 重新启动交换服务。

#### Sym-link 你的 OpenCV 4 在树莓 Pi 上

符号链接是一种从一个目录指向系统中其他位置的文件或文件夹的方式。对于这一子步骤，我们将把`cv2.so`绑定符号链接到您的`cv`虚拟环境中。

让我们继续创建我们的符号链接。确保[对以下所有路径使用“tab-completion”](https://www.howtogeek.com/195207/use-tab-completion-to-type-commands-faster-on-any-operating-system/)（而不是盲目复制这些命令）：

```bash
$ cd /usr/local/lib/python3.7/site-packages/cv2/python-3.7
$ sudo mv cv2.cpython-37m-arm-linux-gnueabihf.so cv2.so
$ cd ~/.virtualenvs/cv/lib/python3.7/site-packages/
$ ln -s /usr/local/lib/python3.7/site-packages/cv2/python-3.7/cv2.so cv2.so
```

请记住，确切的路径可能会改变，您应该[使用“tab-completion”](https://www.howtogeek.com/195207/use-tab-completion-to-type-commands-faster-on-any-operating-system/)。

### 步骤 5：测试 OpenCV 4 Raspberry Pi BusterOS 安装

作为快速检查，访问`cv`虚拟环境，启动 Python shell，并尝试导入 OpenCV 库：

```bash
$ cd ~
$ workon cv
$ python
>>> import cv2
>>> cv2.__version__
'4.1.1'
>>>
```

**恭喜你！** 您刚刚在您的 Raspberry Pi 上安装了 OpenCV 4。

如果你正在寻找一些有趣的项目来使用 OpenCV 4，一定要看看我的 [Raspberry Pi 档案](https://pyimagesearch.com/tag/raspberry-pi/)。

### 常见问题（FAQ）

**问：当我遇到与`libatomic.so`相关的`"undefined symbol: __atomic_fetch_add8"`错误时，我该怎么办？**

答：自 OpenCV 4.1.1（大约在 2019 年 11 月的时间框架内）以来，pip 安装一直给读者带来麻烦。确保安装版本`4.1.0.25`：

```bash
$ pip install opencv-contrib-python==4.1.0.25
```

## 下一步是什么？

[![](img/ed478dcc527884fe993795f86ad158be.png)](https://pyimagesearch.com/raspberry-pi-for-computer-vision/)

准备好让您的 Raspberry Pi 和 OpenCV 安装工作了吗？

我全新的书， [*计算机视觉的树莓派*](https://pyimagesearch.com/raspberry-pi-for-computer-vision/)，有**超过 40 个嵌入式计算机视觉和物联网（IoT）应用的计算机视觉和深度学习项目**。你可以利用书中的项目来解决你的家庭、商业甚至是客户的问题。**每个项目都强调：**

- 做中学
- 卷起你的袖子
- 在代码和实现中动手
- 使用 Raspberry Pi 构建*实际的、真实的项目*

**几个突出显示的项目包括：**

- 日间和夜间野生动物监测
- 交通计数和车速检测
- 资源受限设备上的深度学习分类、对象检测和实例分割
- 手势识别
- 基本机器人导航
- 安全应用
- 课堂出勤率
- 还有更多！

这本书还涵盖了使用**谷歌 Coral** 和**英特尔 Movidius NCS** 协处理器以及**英伟达 Jetson Nano** 主板的深度学习。

如果你对研究计算机视觉和嵌入式设备上的深度学习感兴趣， [***你不会找到比这本书更好的书了！***](https://pyimagesearch.com/raspberry-pi-for-computer-vision/)

[Pick up your copy of *Raspberry Pi for Computer Vision* today!](https://pyimagesearch.com/raspberry-pi-for-computer-vision/)

## 摘要

在今天的教程中，您学习了如何通过两种方法在运行 Raspbian Buster 操作系统的 Raspberry Pi 4 上安装 OpenCV 4：

- 简单的 **pip 安装**（快速简单）
- **从源代码**编译（花费更长时间，但是给你完整的 OpenCV 安装/优化）

安装 OpenCV 4 的 pip 方法*是迄今为止安装 OpenCV 最简单的方法*（也是我*为 90%的项目推荐的方法*）。这对初学者来说也是非常棒的。

如果您需要 OpenCV 的完整安装，您必须从源代码编译。从源代码编译可以确保您拥有完整的安装，包括带有专利（“非免费”）算法的“contrib”模块。

虽然从源代码编译既（1）更复杂，又（2）更耗时，但这是目前访问 OpenCV 所有特性的唯一方法。

我希望你喜欢今天的教程！

如果你准备好让你的 RPi 和 OpenCV 安装工作，一定要看看我的书， **[*用于计算机视觉的树莓 Pi*](https://pyimagesearch.com/raspberry-pi-for-computer-vision/)**——在这本书里，你将学习如何在树莓 Pi、Google Coral、Movidius NCS 和 NVIDIA Jetson Nano 上构建实用的、真实世界的计算机视觉和深度学习应用。

**当未来的教程在 PyImageSearch 博客上发布时会得到通知（并下载我的免费 17 页简历和 DL 资源指南 PDF），*只需在下面的表格中输入您的电子邮件地址！***

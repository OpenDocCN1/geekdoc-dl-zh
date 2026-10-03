
# 通过 Homebrew 在 macOS 上安装 OpenCV 3 和 Python 绑定

首先，让我们查看可用的 OpenCV 3 安装选项：

```
$ brew info opencv3
...
--32-bit
	Build 32-bit only
--c++11
	Build using C++11 mode
--with-contrib
	Build "extra" contributed modules
--with-cuda
	Build with CUDA v7.0+ support
--with-examples
	Install C and python examples (sources)
--with-ffmpeg
	Build with ffmpeg support
--with-gphoto2
	Build with gphoto2 support
--with-gstreamer
	Build with gstreamer support
--with-jasper
	Build with jasper support
--with-java
	Build with Java support
--with-libdc1394
	Build with libdc1394 support
--with-opengl
	Build with OpenGL support (must use --with-qt5)
--with-openni
	Build with openni support
--with-openni2
	Build with openni2 support
--with-python3
	Build with python3 support
--with-qt5
	Build the Qt5 backend to HighGUI
--with-quicktime
	Use QuickTime for Video I/O instead of QTKit
--with-static
	Build static libraries
--with-tbb
	Enable parallel code in OpenCV using Intel TBB
--with-vtk
	Build with vtk support
--without-eigen
	Build without eigen support
--without-numpy
	Use a numpy you've installed yourself instead of a Homebrew-packaged numpy
--without-opencl
	Disable GPU code in OpenCV using OpenCL
--without-openexr
	Build without openexr support
--without-python
	Build without Python support
--without-test
	Build without accuracy & performance tests
--HEAD
	Install HEAD version
```

对于那些好奇的人来说，自制公式（即用于安装 OpenCV 3 的实际命令）可以在[这里](https://github.com/Homebrew/homebrew-science/blob/master/opencv3.rb)找到。如果您想要添加任何附加的 OpenCV 3 特性，请使用上面的参数和安装脚本作为参考。

我们现在已经准备好通过自制程序在你的 macOS 系统上安装 OpenCV 3 和 Python 绑定。根据您已经安装或尚未安装的依赖项，以及您的系统速度，这种编译可能需要几个小时，所以您可能想在开始安装过程后出去走走。

## 通过自制程序安装带有 Python 3 绑定的 OpenCV 3

要启动 OpenCV 3 安装过程，只需执行以下命令：

```
$ brew install opencv3 --with-contrib --with-python3 --HEAD
```

这个命令将通过 Homebew 在您的 macOS 系统上安装 OpenCV 3，同时使用 Python 2.7 和 Python 3 绑定。我们还将编译 OpenCV 3 的最新、最前沿版本（以避免任何 QTKit 错误）以及启用的 `opencv_contrib` 支持。

---

**更新—2017 年 5 月 15 日：**

最近有一个用于在 macOS 机器上安装 OpenCV 的家酿公式的更新，可能会导致两种类型的错误。

理想情况下，家酿公式将在未来更新，以防止这些错误，但在此期间，如果您遇到下面的*或*错误：

- `opencv3: Does not support building both Python 2 and 3 wrappers`
- `No such file or directory 3rdparty/ippicv/downloader.cmake`

那么一定要参考[这篇更新的博文](https://pyimagesearch.com/2017/05/15/resolving-macos-opencv-homebrew-install-errors/)，我在那里提供了两个错误的解决方案。

---

正如我提到的，这个安装过程需要一些时间，所以考虑在 OpenCV 安装的时候出去走走。然而，当你离开时，确保你的电脑不会进入睡眠/关机状态！如果是这样，安装过程将会中断，您必须重新启动它。

假设 OpenCV 3 安装没有问题，您的终端输出应该与下面的类似：

![Figure 5: Compiling and installing OpenCV 3 with Python bindings on macOS with Homebrew.](img/6989bc77186a5fc7a0de3a371f4d022f.png)

**Figure 4:** Compiling and installing OpenCV 3 with Python bindings on macOS with Homebrew.

然而，我们还没有完全完成。

您会在安装输出的底部注意到一个小注释：

```
If you need Python to find bindings for this keg-only formula, run:
  echo /usr/local/opt/opencv3/lib/python2.7/site-packages >> /usr/local/lib/python2.7/site-packages/opencv3.pth
```

这意味着我们的 **Python 2.7 + OpenCV 3 绑定**现在安装在`/usr/local/opt/opencv3/lib/python2.7/site-packages`中，这是 OpenCV 编译的自制路径。我们可以通过`ls`命令验证这一点：

```
$ ls -l /usr/local/opt/opencv3/lib/python2.7/site-packages
total 6944
-r--r--r--  1 admin  admin  3552288 Dec 15 09:28 cv2.so
```

然而，我们需要将这些绑定放入`/usr/local/lib/python2.7/site-packages/`，这是 Python 2.7 的`site-packages`目录。我们可以通过执行以下命令来实现这一点：

```
$ echo /usr/local/opt/opencv3/lib/python2.7/site-packages >> /usr/local/lib/python2.7/site-packages/opencv3.pth
```

上面的命令创建了一个`.pth`文件，它告诉 Homebrew 的 Python 2.7 install 在`/usr/local/opt/opencv3/lib/python2.7/site-packages`中寻找附加包——本质上，`.pth`文件可以被认为是一个“美化的符号链接”。

至此，您已经安装了 OpenCV 3 + Python 2.7 绑定！

然而，我们还没有完全完成…对于 Python 3，我们还需要采取一些额外的步骤。

## 处理 Python 3 问题

还记得我们提供给`brew install opencv3`的`--with-python3`选项吗？

嗯，这个选项确实起作用了（虽然看起来不像）——我们确实在我们的系统上安装了 Python 3 + OpenCV 3 绑定。

**注：** 非常感谢 [Brandon Hurr](https://twitter.com/bhive01) 指出这一点。很长一段时间，我认为这个开关根本不起作用。

然而，有一个小问题。如果你检查一下`/usr/local/opt/opencv3/lib/python3.5/site-packages/`的内容，你会发现我们的`cv2.so`文件有一个有趣的名字：

```
$ ls -l /usr/local/opt/opencv3/lib/python3.5/site-packages/
total 6952
-r--r--r--  1 admin  admin  3556384 Dec 15 09:28 cv2.cpython-35m-darwin.so
```

我不知道为什么 Python 3 + OpenCV 3 绑定没有像它们应该的那样被命名为`cv2.so`，但是跨操作系统也是如此。你会在 macOS、Ubuntu 和 Raspbian 上看到同样的问题。

幸运的是，修复很容易——您需要做的只是将`cv2.cpython-35m-darwin.so`重命名为`cv2.so`：

```
$ cd /usr/local/opt/opencv3/lib/python3.5/site-packages/
$ mv cv2.cpython-35m-darwin.so cv2.so
$ cd ~
```

从那里，我们可以创建另一个`.pth`文件，这次是为了 Python 3 + OpenCV 3 安装：

```
$ echo /usr/local/opt/opencv3/lib/python3.5/site-packages >> /usr/local/lib/python3.5/site-packages/opencv3.pth
```

至此，你已经通过自制软件在 macOS 系统上安装了 Python 2.7 + OpenCV 3 和 Python 3 + OpenCV 3。

## 验证 OpenCV 3 是否已安装

下面是我用来验证 OpenCV 3 和 Python 2.7 绑定在我的系统上工作的命令：

```
$ python
Python 2.7.12 (default, Oct 11 2016, 05:20:59) 
[GCC 4.2.1 Compatible Apple LLVM 8.0.0 (clang-800.0.38)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> import cv2
>>> cv2.__version__
'3.1.0-dev'
>>>
```

下面的屏幕截图显示了如何将 OpenCV 3 绑定导入到 Python 3 shell 中：

![Figure 6: Confirming that OpenCV 3 with Python 3 bindings have been successfully installed on my macOS system via Homebrew.](img/bf239e793eeb4b6756290705ec1829f8.png)

**Figure 5:** Confirming that OpenCV 3 with Python 3 bindings have been successfully installed on my macOS system via Homebrew.

**恭喜你，你已经通过 Homebrew 在 macOS 系统上安装了带 Python 绑定的 OpenCV 3！**

但是如果你是这个博客的长期读者，你应该知道我广泛使用 Python 虚拟环境——你也应该这样做。

## 步骤 5：设置 Python 虚拟环境（可选）

你会注意到，与我之前的许多 OpenCV 3 安装教程不同，自制软件没有利用 Python 虚拟环境，这是 Python 开发的最佳实践。

虽然**步骤 #5-#7** 是可选的，但是**我强烈建议您执行这些步骤**，以确保您的系统配置与我之前的教程相同。你会在 PyImageSearch 博客上看到许多教程利用了 Python 虚拟环境。虽然它们确实是可选的，但从长远来看，你会发现它们让你的生活更轻松。

### 安装 virtualenv 和 virtualenvwrapper

[virtualenv](https://virtualenv.pypa.io/en/latest/) 和 [virtualenvwrapper](https://virtualenvwrapper.readthedocs.org/en/latest/) 包允许我们为*我们正在进行的每个*项目创建单独、独立的 Python 虚拟环境。我在这个博客上已经多次提到 Python 虚拟环境，所以我不会重复已经说过的话。相反，如果你不熟悉 Python 虚拟环境、**它们如何工作**，以及**我们为什么使用它们**，请参考这篇博文的[前半部分](https://pyimagesearch.com/2016/05/02/accessing-rpi-gpio-and-gpio-zero-with-opencv-python/)。我还推荐 RealPython.com 博客上的[这篇优秀教程](https://realpython.com/blog/python/python-virtual-environments-a-primer/)，它对 Python 虚拟环境进行了更深入的探究。

要安装`virtualenv`和`virtualenvwrapper`，只需使用`pip`：

```
$ pip install virtualenv virtualenvwrapper
```

两个包成功安装后，您需要再次更新您的`~/.bash_profile`文件：

```
$ nano ~/.bash_profile
```

将下列行追加到文件中：

```
# Virtualenv/VirtualenvWrapper
source /usr/local/bin/virtualenvwrapper.sh
```

更新后，您的`~/.bash_profile`应该与我的类似：

![Figure 7: Update your .bash_profile file to include virtualenv/virtualenvwrapper.](img/8c1b2441922765ee6ebb09ad563fedf3.png)

**Figure 6:** Update your *.bash_profile* file to include virtualenv/virtualenvwrapper.

一旦您确认您的`~/.bash_profile`已经创建，您需要使用`source`命令刷新您的 shell：

```
$ source ~/.bash_profile
```

该命令只需要执行一次。假设您的`~/.bash_profile`已经被正确更新，它将在您每次打开新的 shell、登录等时自动加载并`source`d。

### 创建您的 Python 虚拟环境

我们现在准备使用`mkvirtualenv`命令创建一个名为`cv`（用于*“计算机视觉”*）的 Python 虚拟环境。

**对于 Python 2.7，使用以下命令：**

```
$ mkvirtualenv cv -p python
```

**对于 Python 3，使用这个命令：**

```
$ mkvirtualenv cv -p python3
```

`-p`开关控制使用哪个 Python 版本来创建您的虚拟环境。请注意，每个虚拟环境都需要用唯一的名字命名，所以如果你想创建两个独立的虚拟环境，一个用于 Python 2.7，另一个用于 Python 3，你需要确保每个环境都有一个独立的名字——两个都不能命名为“cv”。

`mkvirtualenv`命令只需要执行一次。要在创建完`cv` Python 虚拟环境后访问它，只需使用`workon`命令：

```
$ workon cv
```

为了直观地验证您是否在`cv`虚拟环境中，只需检查您的命令行。如果你在提示前看到文本`(cv)`，那么你**在`cv`虚拟环境中是**：

![Figure 8: Make sure you see the "(cv)" text on your prompt, indicating that you are in the cv virtual environment.](img/1008eb2f3ec9a43b9bb424b13f432a87.png)

**Figure 7:** Make sure you see the *“(cv)”* text on your prompt, indicating that you ***are*** in the *cv* virtual environment.

否则，如果你**没有**看到`cv`文本，那么你**在`cv`虚拟环境中就不是**：

![Figure 9: If you do not see the “(cv)” text on your prompt, then you are not in the cv virtual environment and you need to run the "workon" command to resolve this issue before continuing.](img/fb685e6be3879eeba8fb83cd91761792.png)


# 在 macOS 上编译并安装 OpenCV 3 + Python 3.5 绑定

## 步骤 7：配置 OpenCV 3 的 CMake 构建

在开始编译之前，我们需要使用 CMake 配置 OpenCV 3 的构建。以下是一个模板命令，其中包含一些需要您自行填写的占位符：

```
$ cmake -D CMAKE_BUILD_TYPE=RELEASE \
    -D CMAKE_INSTALL_PREFIX=/usr/local \
    -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib/modules \
    -D PYTHON3_LIBRARY=YYY \
    -D PYTHON3_INCLUDE_DIR=ZZZ \
    -D PYTHON3_EXECUTABLE=$VIRTUAL_ENV/bin/python \
    -D BUILD_opencv_python2=OFF \
    -D BUILD_opencv_python3=ON \
    -D INSTALL_PYTHON_EXAMPLES=ON \
    -D INSTALL_C_EXAMPLES=OFF \
    -D BUILD_EXAMPLES=ON ..
```

看着这个模板，我想向你指出几件事：

1. `BUILD_opencv_python2=OFF`：这个开关表示我们*不想*构建 Python 2.7 绑定。这需要在 CMake 命令中明确声明。当我们实际运行 CMake 时，不这样做可能会导致问题。

2. `BUILD_opencv_python3=ON`：我们希望 OpenCV 3 + Python 3.5 绑定能够建立起来。此指令向 CMake 表明应该构建 Python 3.5 绑定，而不是 Python 2.7。

3. `PYTHON3_LIBRARY=YYY`：这是***第一个***值，需要自己填写。您需要用您的`libpython3.5.dylib`文件的路径替换`YYY`。在下一节中，我将帮助您找到这个值的路径。

4. `PYTHON3_INCLUDE_DIR=ZZZ`：这是您需要填写的***秒***值。您需要用到您的`Python.h`头的路径替换`ZZZ`。再说一遍，我会帮你确定这条路。

### 确定您的 Python 3.5 库和包含目录

我们将从配置您的`PYTHON3_LIBRARY`值开始。这个开关应该指向您的`libpython3.5.dylib`文件。该文件位于`/usr/local/Cellar/python`的多个嵌套子目录中。要找到`libpython3.5.dylib`文件的*确切路径*，只需使用带有通配符的`ls`命令（自动制表符结束也可以）：

```
$ ls /usr/local/Cellar/python3/3.*/Frameworks/Python.framework/Versions/3.5/lib/python3.5/config-3.5m/libpython3.5.dylib
/usr/local/Cellar/python3/3.5.2_3/Frameworks/Python.framework/Versions/3.5/lib/python3.5/config-3.5m/libpython3.5.dylib
```

请注意这个命令的输出—***这是您的`libpython3.5.dylib`文件的完整路径，将替换上面 CMake 模板中的`YYY`。***

让我们继续确定`PYTHON3_INCLUDE_DIR`变量。这个路径应该指向用于生成实际 OpenCV 3 + Python 3.5 绑定的 Python 3.5 的`Python.h`头文件。

同样，我们将使用相同的`ls`和通配符技巧来确定正确的路径：

```
$ ls -d /usr/local/Cellar/python3/3.*/Frameworks/Python.framework/Versions/3.5/include/python3.5m/
/usr/local/Cellar/python3/3.5.2_3/Frameworks/Python.framework/Versions/3.5/include/python3.5m/
```

`ls -d`命令的输出是我们到`Python.h`头的完整路径。***该值将替换 CMake 模板中的`ZZZ`。***

### 填写 CMake 模板

现在我们已经确定了`PYTHON3_LIBRARY`和`PYTHON3_INCLUDE_DIR`的值，我们需要更新 CMake 命令来反映这些路径。

在我的机器上，配置我的 OpenCV 3 + Python 3.5 版本的*full* CMake 命令如下所示：

```
$ cmake -D CMAKE_BUILD_TYPE=RELEASE \
    -D CMAKE_INSTALL_PREFIX=/usr/local \
    -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib/modules \
    -D PYTHON3_LIBRARY=/usr/local/Cellar/python3/3.5.2_3/Frameworks/Python.framework/Versions/3.5/lib/python3.5/config-3.5m/libpython3.5.dylib \
    -D PYTHON3_INCLUDE_DIR=/usr/local/Cellar/python3/3.5.2_3/Frameworks/Python.framework/Versions/3.5/include/python3.5m/ \
    -D PYTHON3_EXECUTABLE=$VIRTUAL_ENV/bin/python \
    -D BUILD_opencv_python2=OFF \
    -D BUILD_opencv_python3=ON \
    -D INSTALL_PYTHON_EXAMPLES=ON \
    -D INSTALL_C_EXAMPLES=OFF \
    -D BUILD_EXAMPLES=ON ..
```

*但是，请不要复制和粘贴我的 CMake 命令*——确保您已经使用了上面的说明来正确地确定您的`PYTHON3_LIBRARY`和`PYTHON3_INCLUDE_DIR`值。

一旦您填写了这些值，执行您的`cmake`命令，您的 OpenCV 3 + Python 3.5 构建将被配置。

例如，看看我的配置中的`Python 3`部分的输出：

![Figure 7: Ensuring that Python 3.5 will be used when compiling OpenCV 3 for macOS.](img/028ad825bec1ef4ed2551401a2037ad2.png)

**Figure 7:** Ensuring that Python 3.5 will be used when compiling OpenCV 3 for macOS.

特别是，您需要确保：

1. `Interpreter`指向您的`cv`虚拟环境中的 Python 二进制文件。

2. `Libraries`指向你的`libpython3.5.dylib`文件。

3. 正在使用的`numpy`版本是您在`cv`虚拟环境中安装的版本。

## 步骤 8：在 macOS 上编译并安装 OpenCV 3

在研究了您的`cmake`命令并确保它没有错误地退出（并且`Python 3`部分被正确配置）之后，您现在可以编译 OpenCV：

```
$ make -j4
```

在这种情况下，我提供了`-j4`来使用我机器上的所有四个内核编译 OpenCV。您可以根据您拥有的处理器/内核数量来调整该值。

OpenCV 可能需要一段时间来编译，大约 30-90 分钟，这取决于您的系统规格。我会考虑在编译的时候出去散散步。

成功的编译将以 100% 的完成结束：

![Figure 9: Successfully compiling OpenCV 3 from source with Python 2.7 bindings on macOS.](img/a4a5e5d67326f10bbc724551d02ba5a6.png)

**Figure 8:** Successfully compiling OpenCV 3 from source with Python 3.5 bindings on macOS.

假设 OpenCV 编译无误，您现在可以在 macOS 系统上安装它了：

```
$ sudo make install
```

## 步骤 9：重命名并符号化链接你的 OpenCV 3 + Python 3.5 绑定

运行`sudo make install`之后，您的 OpenCV 3 + Python 3.5 绑定应该位于`/usr/local/lib/python3.5/site-packages`中。您可以使用`ls`命令来验证这一点：

```
$ cd /usr/local/lib/python3.5/site-packages/
$ ls -l *.so
-rwxr-xr-x  1 root  admin  3694564 Nov 15 11:28 cv2.cpython-35m-darwin.so
```

自从 OpenCV 3 发布以来，我一直对这种行为感到困惑，但出于某种原因，当编译 OpenCV 并启用 Python 3 支持时，输出`cv2.so`绑定的名称不同。实际的文件名会根据您的系统架构而有所不同，但是它看起来应该类似于`cv2.cpython-35m-darwin.so`。

同样，我不知道为什么会发生这种情况，但这很容易解决。我们需要做的就是将文件重命名为`cv2.so`：

```
$ cd /usr/local/lib/python3.5/site-packages/
$ mv cv2.cpython-35m-darwin.so cv2.so
$ cd ~
```

将`cv2.cpython-35m-darwin.so`重命名为`cv2.so`后，我们需要将 OpenCV 绑定符号链接到 Python 3.5 的`cv`虚拟环境中：

```
$ cd ~/.virtualenvs/cv/lib/python3.5/site-packages/
$ ln -s /usr/local/lib/python3.5/site-packages/cv2.so cv2.so
$ cd ~
```

## 步骤 10：验证你的 OpenCV 3 在 macOS 上的安装

要验证您在 macOS 上安装的 OpenCV 3 + Python 3.5 是否正常工作，您应该：

1. 打开一个新的终端。

2. 执行`workon`命令来访问`cv` Python 虚拟环境。

3. 尝试导入 Python + OpenCV 绑定。

以下是您可以用来测试安装的具体步骤：

```
$ workon cv
$ python
Python 3.5.2 (default, Oct 11 2016, 04:59:56) 
[GCC 4.2.1 Compatible Apple LLVM 8.0.0 (clang-800.0.38)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> import cv2
>>> cv2.__version__
'3.1.0-dev'
>>>
```

***注：***记下`cv2.__version__`中的`-dev`。这表明我们使用的是 OpenCV 的开发版本，而不是带标签的版本。一旦 OpenCV 3.2 发布，这些指令可以被更新，只需下载一个带标签版本的 .zip 文件，而不必克隆整个存储库。

我还在下面附上了一个利用这些相同步骤的截图。如您所见，我可以从 Python 3.5 shell 访问我的 OpenCV 3 绑定：

![Figure 9: Ensuring that I have successfully installed my OpenCV 3 + Python 3.5 bindings on macOS.](img/c0c96ad1308534176ecab95d4c00f256.png)

**Figure 9:** Ensuring that I have successfully installed my OpenCV 3 + Python 3.5 bindings on macOS.

***恭喜你，你已经在 macOS 系统上安装了带 Python 3.5 绑定的 OpenCV！***

## 那么，下一步是什么？

恭喜你。你现在在 macOS 系统上有了一个全新的 OpenCV 安装——我敢肯定你只是渴望利用你的安装来构建一些很棒的计算机视觉应用程序…

…但我也愿意打赌*你刚刚开始学习计算机视觉和 OpenCV*，可能会对到底从哪里开始感到有点困惑和不知所措。

就我个人而言，我是**以身作则**的忠实粉丝，所以好的第一步是找点乐子，[读读这篇关于在图像/视频中发现猫的博文](https://pyimagesearch.com/2016/06/20/detecting-cats-in-images-with-opencv/)。本教程旨在*非常实用*，演示如何（快速）构建一个 Python + OpenCV 应用程序来检测图像中猫的存在。

如果你真的对提升你的计算机视觉技能感兴趣，你绝对应该看看我的书《实用 Python 和 OpenCV +案例研究》*。我的书不仅*涵盖了计算机视觉和图像处理的基础知识*，还教你如何解决现实世界的计算机视觉问题包括***图像和视频流中的人脸检测******视频中的物体跟踪******手写识别***。

[![curious_about_cv](img/6fa29241fe0988a4a1d316803daddd0e.png)](https://pyimagesearch.com/practical-python-opencv/)

因此，让我们在 macOS 系统上充分利用 OpenCV 3 新安装程序。

## 摘要

在本教程中，您学习了如何在 macOS Sierra 上编译和安装 OpenCV 3 和 Python 3.5 绑定。

为此，我们使用 CMake 实用程序手工配置和编译 OpenCV 3。虽然这不完全是最“有趣”的体验，但它*确实*给了我们*对安装的完全和总的控制*。

如果你正在寻找一种更简单的方式将 OpenCV 安装到你的 Mac 系统上，请不要忘记关注下周的博客文章，在这篇文章中，我将演示如何只用自制软件在 macOS 上安装 OpenCV。

为了在这篇博文发布时得到通知，请在下面的表格中输入您的电子邮件地址，我会在教程发布时通知您。

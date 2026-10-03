
**更新 2018-12-20:** 一定要设置`OPENCV_ENABLE_NONFREE=ON`标志，这样你就可以访问我们有时在这个博客上回顾的专利算法（并在 [PyImageSearch Gurus](https://pyimagesearch.com/pyimagesearch-gurus/) 中深入讨论）。同样，一定要更新虚拟环境的路径，以便使用正确的`PYTHON_EXECUTABLE`（注意路径中的`cv`，因为我们的虚拟环境名称是`cv`）。

我总是建议您滚动 CMake 输出，查看是否有任何异常。你不会看到每个设置旁边都标有“是”，这是正常的。确保您没有看到任何错误，否则您的编译可能会失败（警告是可以的）。

[![](img/096621b05dc4534a68314acced801b0f.png)](https://pyimagesearch.com/wp-content/uploads/2018/05/install_opencv-1804-cmake-output-zoomout.jpg)

**Figure 3:** To compile OpenCV for Ubuntu 18.04, we make use of CMake. The CMake tool will configure settings prior to compilation.

花点时间注意一下**图 3** 中 Ubuntu 18.04 上的 CMake 输出中只显示了*“Python 3”*部分。这是故意的，因为我们只编译支持 Python 3 的 OpenCV。

**更新 2018-12-20:** 另外，向上滚动大约 20 行，确保**“非自由算法”**设置为**“是”**。

**注意:** 如果您在本教程的`cmake`或`make`阶段遇到与`stdlib.h: No such file or directory`相关的问题，您还需要在 CMake 中包含以下选项：`-D ENABLE_PRECOMPILED_HEADERS=OFF`。在这种情况下，我建议删除您的构建目录，重新创建它，然后重新运行包含上述选项的`cmake`。这将解决`stdlib.h`错误。

#### 在 Ubuntu 18.04 上编译 OpenCV

让我们用`make`来编译 OpenCV。

根据处理器/内核的数量，您可以通过改变命令中的标志来减少编译时间。我的计算机有 4 个内核，所以我使用的是`-j4`标志。您可以更新数字或完全关闭标志：

```
$ make -j4
```

[![](img/c2ab0935a930945ba42475d09004d9c6.png)](https://pyimagesearch.com/wp-content/uploads/2018/05/install_opencv-1804-compile-finished.jpg)

**Figure 4:** To compile OpenCV with Python 3 on Ubuntu 18.04, we use `make`. Using make compiles OpenCV from source and is preferred over using package managers for installing OpenCV.

这个过程可能需要 30 分钟或更长时间，所以如果可以的话，去散散步吧。

如果您的编译受阻并挂起，这可能是由于线程竞争情况。如果您遇到这个问题，只需删除您的`build`目录，重新创建它，并重新运行`cmake`和`make`。这次不包括`make`旁边的旗帜。

#### 安装和验证 OpenCV

成功完成 100% 的编译后，您现在可以安装 OpenCV：

```
$ sudo make install
$ sudo ldconfig
```

为了验证安装，有时我喜欢在终端中输入以下命令：

```
$ pkg-config --modversion opencv
3.4.4
```

### 步骤 5：完成 Python+ OpenCV + Ubuntu 18.04 的安装

我们已经到达比赛的最后一圈，所以坚持下去。

**更新 2018-12-20:** 以下路径已更新。以前版本的 OpenCV 在不同的位置（`/usr/local/lib/python3.6/site-packages`）安装了绑定，所以一定要仔细看看下面的路径。

此时，OpenCV 的 Python 3 绑定应该位于以下文件夹中：

```
$ ls /usr/local/python/cv2/python-3.6
cv2.cpython-36m-x86_64-linux-gnu.so
```

让我们简单地将它们重命名为`cv2.so`：

```
$ cd /usr/local/python/cv2/python-3.6
$ sudo mv cv2.cpython-36m-x86_64-linux-gnu.so cv2.so
```

**专业提示：** 如果您同时安装 OpenCV 3 和 [OpenCV 4](https://pyimagesearch.com/2018/08/15/how-to-install-opencv-4-on-ubuntu/) ，而不是将文件重命名为`cv2`，那么您可以考虑将其命名为`cv2.opencv3.4.4.so`，然后在下一个子步骤中适当地将该文件 sym-link 到`cv2.so`。

我们的最后一个子步骤是将 OpenCV `cv2.so`绑定符号链接到我们的`cv`虚拟环境中：

```
$ cd ~/.virtualenvs/cv/lib/python3.6/site-packages/
$ ln -s /usr/local/python/cv2/python-3.6/cv2.so cv2.so
```

### 步骤 6：在 Ubuntu 18.04 上测试 OpenCV 3 的安装

比赛结束了，但是让我们来验证一下我们是否已经开足马力了。

为了验证我们的 OpenCV + Ubuntu 安装是否完成，我喜欢启动 Python，导入 OpenCV，并查询版本（如果您也安装了多个版本的 OpenCV，这对于保持理智很有用）：

```
$ cd ~
$ workon cv
$ python
Python 3.6.5 (default, Apr 1 2018, 05:46:30)
[GCC 7.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import cv2
>>> cv2.__version__
'3.4.4'
>>> quit()
```

下面是它在我的系统上的样子：

[![](img/b37ef5963a40ae2990ea95e49adcd90b.png)](https://pyimagesearch.com/wp-content/uploads/2018/05/install_opencv-1804-verify.jpg)

**Figure 5:** To verify that OpenCV is correctly installed and configured in our Python 3 virtual environment, I like to run the Python interpreter in the terminal. From there you can import OpenCV (`cv2`) and verify the version number matches what you intended to install.

**更新 2018-12-20:** 我今天更新期间没有更新截图。版本应该反映您安装的 OpenCV 版本。

或者，此时，您可以安全地删除您的个人文件夹中的 zip 和目录：

```
$ cd ~
$ rm opencv.zip opencv_contrib.zip
$ rm -rf opencv opencv_contrib
```

## 安装疑难解答（常见问题）

在这一节中，我将解决在 Ubuntu 18.04 LTS 上安装 OpenCV 3 和 Python 3 时出现的一些常见问题。

**问：** Ubuntu 18.04 上 Python 2.7 在哪？

**答：** Python 3 是默认，Ubuntu 18.04 自带。Python 2.7 用户可以在**步骤 #1:** 结束时手动安装 Python 2.7

```
$ sudo apt-get install python2.7 python2.7-dev
```

从那里，当您在**步骤 #3** 中创建您的虚拟环境时，首先安装 Python 2.7 的 pip：

```
$ sudo python2.7 get-pip.py
```

然后（也是在**步骤 #3** 中）当您创建虚拟环境时，只需使用相关的 Python 版本标志：

```
$ mkvirtualenv cv -p python2.7
```

从那以后，一切都应该是一样的。

**问：** 为什么我不能直接 pip 安装 OpenCV？

**答：** 根据您的操作系统和架构，OpenCV 有许多可安装 pip 的版本。您可能遇到的问题是，它们可能在没有各种优化、图像 I/O 支持、视频 I/O 支持和`opencv_contrib`支持的情况下编译。使用它们——但是使用它们要自担风险。本教程旨在让你在 Ubuntu 18.04 上完全安装 OpenCV，同时让你完全控制编译。

**问：** 执行`mkvirtualenv`或`workon`时，遇到“命令未找到错误”。

**答：** 你会看到这个错误消息的原因有很多，都来自于**步骤 #3:**

1. 首先，确保你已经使用`pip`软件包管理器正确安装了`virtualenv`和`virtualenvwrapper`。通过运行`pip freeze`进行验证，确保在已安装包列表中看到`virtualenv`和`virtualenvwrapper`。

2. 您的`~/.bashrc`文件可能有错误。查看您的`~/.bashrc`文件的内容，查看正确的`export`和`source`命令是否存在（检查**步骤 #3** 中应该附加到`~/.bashrc`的命令）。

3. 你可能忘记了你的`~/.bashrc`。确保编辑完`source ~/.bashrc`后运行它，以确保你可以访问`mkvirtualenv`和`workon`命令。

**问：** 当我打开一个新的终端，注销或者重启我的 Ubuntu 系统时，我无法执行`mkvirtualenv`或者`workon`命令。

**答：** 见上一题的 **#2**。

**问：** 当我尝试导入 OpenCV 时，遇到了这个消息：`Import Error: No module named cv2`。

发生这种情况有多种原因，不幸的是，很难诊断。我推荐以下建议来帮助诊断和解决错误：

1. 使用`workon cv`命令确保您的`cv`虚拟环境处于活动状态。如果这个命令给你一个错误，那么请看这个 FAQ 中的第一个问题。

2. 尝试在您的`cv`虚拟环境中研究`site-packages`目录的内容。根据您的 Python 版本，您可以在`~/.virtualenvs/cv/lib/python3.6/site-packages/`中找到`site-packages`目录。确保（1）在`site-packages`目录中有一个`cv2.so`文件，并且（2）它被正确地符号链接到一个有效的文件。

3. 一定要检查位于`/usr/local/lib/python3.6/site-packages/`的 Python 的系统安装的`site-packages`（甚至`dist-packages`）目录。此外，请检查`/usr/local/python/cv2`。理想情况下，您应该在其中一个位置有一个`cv2.so`文件。

4. 作为最后一招，检查 OpenCV 构建的`build/lib`目录。那里的*应该是*那里的`cv2.so`文件（如果`cmake`和`make`都执行无误）。如果`cv2.so`文件存在，*手动将其*复制到系统`site-packages`目录以及`cv`虚拟环境的`site-packages`目录中。

## 摘要

今天我们在 Ubuntu 18.04 LTS 上安装了 OpenCV 3 和 Python 3 绑定。

我希望这些说明对你用 OpenCV 3 配置你自己的 Ubuntu 18.04 机器有帮助。

如果您有兴趣了解关于 OpenCV、计算机视觉和图像处理的更多信息，请务必在下面的表格中输入您的电子邮件地址，以便在新的博客帖子和教程发布时收到通知！

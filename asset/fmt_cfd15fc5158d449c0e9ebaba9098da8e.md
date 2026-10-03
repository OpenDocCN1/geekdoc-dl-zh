
在任何一种情况下，如果您**没有**看到这些变量路径中的`dl4cv`虚拟环境，那么**几乎肯定是因为您在运行 CMake 之前不在`dl4cv`虚拟环境中！**

如果是这种情况，使用`workon dl4cv`访问`dl4cv`虚拟环境，并重新运行上面概述的命令（我还建议删除`build`目录并重新创建它）。

### 编译 OpenCV

现在，我们已经准备好用 4 个内核编译 OpenCV：

```py
$ make -j4
```

**注意：** 你可以尝试一个版本的`-j4`标志对应你的 CPU 的核心数来实现编译时加速。在这种情况下，我使用了`-j4`，因为我的机器有四个内核。如果遇到编译错误，您可以运行命令`make clean`，然后在没有并行标志`make`的情况下编译。

从那里，你需要做的就是安装 OpenCV 3.3，然后如果你愿意的话，释放一些磁盘空间：

```py
$ sudo make install
$ sudo ldconfig
$ cd ~
$ rm -rf opencv-3.3.0 opencv.zip
$ rm -rf opencv_contrib-3.3.0 opencv_contrib.zip
```

编译完成后，您应该会看到类似如下的输出：

[![](img/6f04f71ed785a192201e36ee70513a6d.png)](https://pyimagesearch.com/wp-content/uploads/2017/09/dl4cv_compiled.png)

**Figure 4:** OpenCV compilation is complete.

### 将 OpenCV 符号链接到您的虚拟环境

要将 OpenCV 绑定符号链接到`dl4cv`虚拟环境中，发出以下命令：

```py
$ cd ~/.virtualenvs/dl4cv/lib/python3.5/site-packages/
$ ln -s /usr/local/lib/python3.5/site-packages/cv2.cpython-35m-x86_64-linux-gnu.so cv2.so
$ cd ~
```

注意，在这个例子中，我使用的是 *Python 3.5*。如果您使用的是 *Python 3.6*（或更新版本），您将需要更新路径以使用您的 Python 版本。

其次，您的`.so`文件（也就是实际的 OpenCV 绑定）可能是上面显示的一些变体，所以一定要通过仔细检查路径来使用合适的文件。

### 测试您的 OpenCV 3.3 安装

现在我们已经安装并链接了 OpenCV 3.3，让我们做一个快速的健全性测试来看看事情是否正常：

```py
$ python
>>> import cv2
>>> cv2.__version__
'3.3.0'
```

在启动 Python（`workon dl4cv`）之前，确保您处于`dl4cv`虚拟环境中。当您打印出版本时，它应该与您安装的 OpenCV 版本相匹配（在我们的例子中，OpenCV `3.3.0`）。

就这样——假设您没有遇到导入错误，您就可以继续进行**步骤 #4** 了，我们将在这里安装 Keras。

## Step #4: Install Keras

对于这一步，通过发出`workon dl4cv`命令，确保您处于`dl4cv`环境中。然后安装我们的各种 Python 计算机视觉、图像处理和机器学习库：

```py
$ pip install scipy matplotlib pillow
$ pip install imutils h5py requests progressbar2
$ pip install scikit-learn scikit-image
```

Next, install Tensorflow：

```py
$ pip install tensorflow
```

注意我们是如何使用 TensorFlow 的 **CPU 版本** 的。我将在单独的教程中介绍 **GPU 版本**。

安装 Keras 非常简单，这要归功于`pip`：

```py
$ pip install keras
```

同样，在`dl4cv`虚拟环境中执行此操作。

您可以从 Python shell 测试我们的 Keras 安装：

```py
$ python
>>> import keras
Using TensorFlow backend.
>>>
```

您应该看到 Keras 已经被正确导入 **并且** TensorFlow 后端正在被使用。

在您结束安装教程之前，花点时间熟悉一下`~/.keras/keras.json`文件：

```py
{
    "image_data_format": "channels_last",
    "backend": "tensorflow",
    "epsilon": 1e-07,
    "floatx": "float32"
}
```

确保`image_data_format`设置为`channels_last`并且`backend`为`tensorflow`。

**恭喜你！** 你现在已经准备好用 Python 开始你的 [*计算机视觉深度学习*](https://pyimagesearch.com/deep-learning-computer-vision-python-book/) 之旅了。

## 摘要

在今天的博客文章中，我演示了如何在 Ubuntu 机器上仅使用 CPU 来设置深度学习环境。在学习新技术、算法和库时，配置开发环境是成功的一半。

如果你有兴趣更详细地研究深度学习，一定要看看我的新书， *[用 Python 进行计算机视觉的深度学习](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)*。

本系列接下来的几篇博客文章将涵盖包括 macOS 和 Ubuntu（有 GPU 支持）在内的替代环境。

当然，如果你对 *预配置的* 深度学习开发环境感兴趣，看看我的 [Ubuntu 虚拟机](https://pyimagesearch.com/2017/09/22/deep-learning-python-ubuntu-virtual-machine/)和[亚马逊 EC2 实例](https://pyimagesearch.com/2017/09/20/pre-configured-amazon-aws-deep-learning-ami-with-python/)。

如果您有兴趣了解更多关于计算机视觉和深度学习的知识，**请务必在下面的表格中输入您的电子邮件地址，以便在新的博客帖子+教程发布时收到通知！**

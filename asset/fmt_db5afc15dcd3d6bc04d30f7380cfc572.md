

# OpenCV 和 Python 的多重处理

> 原文：<https://pyimagesearch.com/2019/09/09/multiprocessing-with-opencv-and-python/>

[![](img/724596c3a761882c9317340f44541ce0.png)](https://pyimagesearch.com/wp-content/uploads/2019/09/multiprocessing_opencv_header.jpg)

在本教程中，您将学习如何使用 OpenCV 和 Python 的多重处理来执行特征提取。您将了解如何使用 OpenCV 的多处理功能来并行处理系统总线上的特征提取，包括计算机上的所有处理器和内核。

今天的教程是受 PyImageSearch 阅读器 Abigail 的启发。

阿比盖尔写道：

> 嗨，阿德里安，我刚刚读了你的关于 OpenCV 图像哈希的教程，非常喜欢。
>
> 我正在尝试将图像哈希应用到我在大学的研究项目中。
>
> 他们为我提供了大约 750 万张图片的数据集。我用你的代码来执行图像哈希**，但是处理整个数据集需要很长时间。**
>
> 我能做些什么来加速这个过程吗？

阿比盖尔问了一个很好的问题。

她所指的[图像哈希帖子](https://pyimagesearch.com/2019/08/26/building-an-image-hashing-search-engine-with-vp-trees-and-opencv/)是单线程的，这意味着只使用了处理器的一个内核— **如果我们改用*多线程/进程*，我们就可以*显著加快哈希过程。***

但是我们实际上如何利用 OpenCV 和 Python 的多重处理呢？

我将在本教程的剩余部分向您展示。

**要了解如何在 OpenCV 和 Python 中使用多重处理，*继续阅读*。**

## OpenCV 和 Python 的多重处理

在本教程的第一部分，我们将讨论单线程与多线程应用程序，包括为什么我们可能选择使用 OpenCV 的多处理来加快给定数据集的处理。

我还将讨论为什么*立即*转向大数据算法、工具和范例（如 Hadoop 和 MapReduce）是*错误的*决定— **相反，你应该首先*跨系统总线*并行化。**

从这里，我们将实现我们的 Python 和 OpenCV 多处理函数，以方便快捷地处理大型数据集。

最后，我们将把所有部分放在一起，比较处理数据集需要多长时间：

1. 只有一个**单核**处理器
2. 并将负载分布在处理器的所有核心上

我们开始吧！

### 为什么要使用多重处理来处理图像数据集？

您已经实现的绝大多数项目和应用程序（很可能）都是单线程的。

当您启动 Python 项目时，`python`二进制文件会启动一个 Python 解释器（即“Python 进程”）。

实际的 Python 进程本身如何分配给 CPU 内核取决于操作系统如何处理（1）进程调度和（2）分配系统和用户线程。

有*整本书*致力于多进程、操作系统以及进程如何被调度、分配、移除、删除等。通过操作系统；然而，**为了简单起见，我们假设：**

1. 我们启动我们的 Python 脚本。
2. 操作系统将 Python 程序分配给处理器的单个内核。
3. 然后，操作系统允许 Python 脚本在处理器内核上运行，直到完成。

这一切都很好，但是我们只利用了我们真正处理能力的*一小部分*。

要了解我们是如何利用处理器的，请看下图：

[![](img/6a7e88eab31aa0fc64ed6c3e8faf2aa9.png)](https://pyimagesearch.com/wp-content/uploads/2019/09/multiprocessing_opencv_20cores.png)

**Figure 1:** Multiprocessing with OpenCV and Python. By default, Python scripts use a single process. This 3GHz Intel Xeon W processor is being underutilized.

此图旨在展示我的 iMac Pro 上的 3 GHz 英特尔至强 W 处理器— **请注意该处理器总共有 20 个内核。**

现在，让我们假设我们启动了 Python 脚本。操作系统会将进程分配给这些内核中的一个：

[![](img/79fda6ba709a1c4019d689f2cc802d81.png)](https://pyimagesearch.com/wp-content/uploads/2019/09/multiprocessing_opencv_1core_assigned.png)

**Figure 2:** Without multiprocessing, your OpenCV program may not be efficiently using all cores or processors available on your machine.

Python 脚本将运行至完成。

但是你看到这里的问题了吗？

我们只使用了真正处理能力的 5%！

因此，为了加速我们的 Python 脚本，我们可以利用**多重处理。**在引擎盖下，Python 的`multiprocessing`包为处理器的每个内核旋转出一个新的`python`进程。每个`python`进程都是独立的，与其他进程分开（也就是说，没有共享的变量、内存等等。）。

然后，我们将数据集处理工作负载的一部分分配给每个单独的`python`流程：

[![](img/e9d9b320cd415bb8d78dff73b2ef2160.png)](https://pyimagesearch.com/wp-content/uploads/2019/09/multiprocessing_opencv_20cores_assigned.png)

**Figure 3:** By multiprocessing with OpenCV, we can harness the full capability of our processor. In this case, an Intel Xeon 3GHz processor has 20 cores available and each core can be running an independent Python process.

注意每个进程是如何被分配数据集的一小部分的。

每个进程*独立地*咀嚼分配给它的数据集的子集，直到整个数据集被处理。

现在，我们不再只使用处理器的一个内核，而是使用所有内核！

***注意：**记住，这个例子有点简化。操作系统将管理进程分配，因为在您的系统上运行的不仅仅是您的 Python 脚本，还有更多进程。一些内核可能负责多个 Python 进程，其他内核不负责 Python 进程，而其余内核负责 OS/系统例程。*

### 为什么不用 Hadoop、MapReduce 等大数据工具呢？

当尝试并行处理大型数据集时，您的第一想法是应用大数据工具、算法和范例，如 Hadoop 和 MapReduce — ***，但这将是一个很大的错误。***

**处理大型数据集的黄金法则是：**

1. 首先通过系统总线*并行化*。
2. 如果性能/吞吐量不够，那么，*并且只有在*之后，开始跨多台机器（包括 Hadoop、MapReduce 等）进行并行化。

我认为计算机科学家犯的最大的多重处理错误是立即投入大数据工具。

不要那样做。

相反，将数据集处理分散到您的系统总线*上，首先是*。

如果您没有在系统总线*上获得您想要的吞吐速度，那么只有*才应该考虑跨多台机器并行化并引入大数据工具。

如果您发现自己需要 Hadoop/MapReduce，[报名参加 **PyImageSearch 大师**课程](https://pyimagesearch.com/pyimagesearch-gurus/)，了解使用 Hadoop 的流 API 进行高吞吐量 Python + OpenCV 图像处理！

### 我们的示例数据集

[![](img/00c50327f7e3050c4181428e74ec0d27.png)](https://pyimagesearch.com/wp-content/uploads/2019/08/image_hashing_search_engine_caltech101.jpg)

**Figure 4:** The CALTECH-101 dataset consists of 101 object categories. Will generate image hashes using OpenCV, Python, and multiprocessing for all images in the dataset.

我们将在多重处理和 OpenCV 示例中使用的数据集是 [CALTECH-101](http://www.vision.caltech.edu/Image_Datasets/Caltech101/) ，这是我们在构建[图像哈希搜索引擎](https://pyimagesearch.com/2019/08/26/building-an-image-hashing-search-engine-with-vp-trees-and-opencv/)时使用的数据集。

该数据集由 9，144 幅图像组成。

我们将使用多重处理将图像哈希提取分散到处理器的所有内核中。

你可以从他们的[官方网页](http://www.vision.caltech.edu/Image_Datasets/Caltech101/)下载加州理工学院-101 数据集，或者你可以使用下面的`wget`命令：

```py
$ wget http://www.vision.caltech.edu/Image_Datasets/Caltech101/101_ObjectCategories.tar.gz
$ tar xvzf 101_ObjectCategories.tar.gz
```

### 项目结构

让我们检查一下我们的项目结构：

```py
$ tree --dirsfirst --filelimit 10
.
├── pyimagesearch
│   ├── __init__.py
│   └── parallel_hashing.py
├── 101_ObjectCategories [9,144 images]
├── temp_output
└── extract.py
```

在`pyimagesearch`模块中是我们的`parallel_hashing.py`助手脚本。这个脚本包含了我们的散列函数、分块函数和我们的`process_images`工具。

`101_ObjectCatories/`目录包含来自 CALTECH-101 的图像的 101 个子目录（通过上一节下载）。

许多中间文件将临时存储在`temp_output/`文件夹中。

我们多重处理的核心在于`extract.py`。这个脚本包括我们的预多处理开销、跨系统总线的并行化和后多处理开销。

### 我们的多重处理辅助功能

在我们利用 OpenCV 的多重处理来加速数据集处理之前，让我们首先实现一组用于促进多重处理的辅助工具。

打开目录结构中的`parallel_hashing.py`文件，插入以下代码：

```py
# import the necessary packages
import numpy as np
import pickle
import cv2

def dhash(image, hashSize=8):
    # convert the image to grayscale
    gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

    # resize the input image, adding a single column (width) so we
    # can compute the horizontal gradient
    resized = cv2.resize(gray, (hashSize + 1, hashSize))

    # compute the (relative) horizontal gradient between adjacent
    # column pixels
    diff = resized[:, 1:] > resized[:, :-1]

    # convert the difference image to a hash
    return sum([2 ** i for (i, v) in enumerate(diff.flatten()) if v])
```

我们从导入 NumPy、OpenCV 和`pickle`（**第 2-5 行**）开始。

从那里，我们定义我们的差分散列函数，`dhash`。图像哈希算法有很多种，但最流行的一种叫做 [**差分哈希**](https://pyimagesearch.com/2017/11/27/image-hashing-opencv-python/) ，它包括四个步骤：

1. **步骤#1：** 将输入图像转换成灰度（**第 8 行**）。
2. **步骤#2：** 将图像调整到固定尺寸，*N + 1 x N*，忽略长宽比。通常我们设置 *N=8* 或 *N=16*。我们使用 *N + 1* 作为行数，这样我们可以计算图像中相邻像素（**行 12**）之间的差异（因此为*“差异散列”*）。
3. **第三步：** 计算差值。如果我们设置 *N=8*，那么每行有 9 个像素，每列有 8 个像素。然后我们可以计算相邻列像素之间的差异，产生 *8* 差异。*8 个*行的 8 个差值（即 *8×8*）产生 *64 个*值（**行 16**）。
4. **第四步：** 最后，我们可以建立散列。在实践中，我们实际需要执行的只是一个比较列的“大于”运算，产生二进制值。这些 *64* 二进制值被压缩成一个整数，形成我们的最终散列（**第 19 行**）。

**通常，图像哈希算法用于在大型数据集中找到*个近似重复的图像*。**

要全面了解差异散列法，请务必阅读以下两篇博文：

* [*用 VP-Trees 和 OpenCV*](https://pyimagesearch.com/2019/08/26/building-an-image-hashing-search-engine-with-vp-trees-and-opencv/) 构建图像哈希搜索引擎
* [*用 OpenCV 和 Python 哈希图像*](https://pyimagesearch.com/2017/11/27/image-hashing-opencv-python/)

接下来，我们来看看`convert_hash`函数：

```py
def convert_hash(h):
    # convert the hash to NumPy's 64-bit float and then back to
    # Python's built in int
    return int(np.array(h, dtype="float64"))
```

当我第一次为图像哈希搜索引擎教程编写代码时，我发现 VP-Tree 实现在内部将点转换为 NumPy 64 位浮点。那没问题；然而，散列必须是整数，如果我们将它们转换成 64 位浮点数，它们就变成了不可散列的数据类型。为了克服 VP-Tree 实现的限制，我想到了`convert_hash` hack：

* 我们接受一个输入散列，`h`。
* 该散列然后被转换成 NumPy 64 位浮点数。
* 然后将 NumPy 浮点数转换回 Python 内置的整数数据类型。

这种方法确保了哈希在整个哈希、索引和搜索过程中得到一致的表示。

为了利用多处理，我们首先需要将数据集分成大小相等的 *N* 个块（每个处理器内核一个块）。

现在让我们定义我们的`chunk`生成器：

```py
def chunk(l, n):
    # loop over the list in n-sized chunks
    for i in range(0, len(l), n):
        # yield the current n-sized chunk to the calling function
        yield l[i: i + n]
```

`chunk`发生器接受两个参数：

* `l`：元素列表（本例中为文件路径）。
* `n`：要生成的 *N* 大小的块的数量。

在函数内部，我们将列表`l`和`yield` *N* 大小的块循环到调用函数。

我们终于到了多处理实现的**主力——`process_images`函数：**


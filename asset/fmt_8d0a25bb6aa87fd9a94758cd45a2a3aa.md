
本文是帮助您从头到尾设置完成 Fast.ai 课程所需的一切的系列文章的一部分。它包含在教科书每章末尾提供问卷答案的指南。它还包含使用术语和命令的定义、说明和屏幕截图一步一步地浏览代码的指南。

```
**Linux:**
01\. [Install the Fastai Requirements](https://medium.com/p/116415a9df22)
02\. [Fastai Course Chapter 1 Q&A](https://medium.com/p/735f932def0a)
03\. [Fastai Course Chapter 1](https://medium.com/p/d69df3db69a7)
04\. [Fastai Course Chapter 2 Q&A](https://medium.com/p/af9dab3ce8c6)
05\. [Fastai Course Chapter 2](https://medium.com/p/42d7a406349)
06\. [Fastai Course Chapter 3 Q&A](https://medium.com/p/2df7f3a9711)
07\. Fastai Course Chapter 3
08\. [Fastai Course Chapter 4 Q&A](https://medium.com/p/90d2ccb6eaa9)
```

## 其他资源

本文是帮助您设置开始使用人工智能、机器学习和深度学习所需的一切的系列文章的一部分。它包含扩展的指南，提供术语和命令的定义，帮助您了解正在发生的事情。它还包含简明指南，提供说明和屏幕截图，帮助您更快获得结果。

```
**Linux:**
01\. [Install and Manage Multiple Python Versions](https://medium.com/p/916990dabe4b)
02\. [Install the NVIDIA CUDA Driver, Toolkit, cuDNN, and TensorRT](https://medium.com/p/cd5b3a4f824)
03\. [Install the Jupyter Notebook Server](https://medium.com/p/b2c14c47b446)
04\. [Install Virtual Environments in Jupyter Notebook](https://medium.com/p/1556c8655506)
05\. [Install the Python Environment for AI and Machine Learning](https://medium.com/p/765678fcb4fb)

**WSL2:**
01\. [Install Windows Subsystem for Linux 2](https://medium.com/p/cbdd835612fb)
02\. [Install and Manage Multiple Python Versions](https://medium.com/p/1131c4e50a58)
03\. [Install the NVIDIA CUDA Driver, Toolkit, cuDNN, and TensorRT](https://medium.com/p/9800abd74409)
04\. [Install the Jupyter Notebook Server](https://medium.com/p/7c96b3705df1)
05\. [Install Virtual Environments in Jupyter Notebook](https://medium.com/p/3e6bf456041b)
06\. [Install the Python Environment for AI and Machine Learning](https://medium.com/p/612240cb8c0c)
07\. [Install Ubuntu Desktop With a Graphical User Interface](https://medium.com/p/95911ee2997f) (Bonus)

**Windows 10:**
01\. [Install and Manage Multiple Python Versions](https://medium.com/p/c90098d7ba5a)
02\. [Install the NVIDIA CUDA Driver, Toolkit, cuDNN, and TensorRT](https://medium.com/p/55febc19b58)
03\. [Install the Jupyter Notebook Server](https://medium.com/p/e8f3e9436044)
04\. [Install Virtual Environments in Jupyter Notebook](https://medium.com/p/5c189856479)
05\. [Install the Python Environment for AI and Machine Learning](https://medium.com/p/23c34b2baf12)

**MacOS:**
01\. [Install and Manage Multiple Python Versions](https://medium.com/p/ca01a5e398d4)
02\. [Install the Jupyter Notebook Server](https://medium.com/p/2a276f679e0)
03\. [Install Virtual Environments in Jupyter Notebook](https://medium.com/p/e3de97491b3a)
04\. [Install the Python Environment for AI and Machine Learning](https://medium.com/p/2b2353d7bcc3)
```

## 词汇表

Jupyter Notebook 是一个用于创建、修改和分发包含代码、等式、可视化和叙述性文本的笔记本的程序。它提供了一个在 web 浏览器中运行的交互式编码环境。它也已经成为机器学习和数据科学的首选工具。

[ [返回](#a82d)

*Python* 是一种面向对象的语言，以其简单的语法、代码可读性、灵活性和可伸缩性而闻名。它主要用于开发 web 和软件应用程序。它也已经成为人工智能、机器学习和数据科学最流行的语言之一。

[返回](#7e86)

牛津-IIIT 宠物数据集是一个包含 7349 张猫狗图片的数据集，代表了 37 个品种的大约 200 张图片。它包括从社交媒体网站、Flickr 和 Google 下载的不同比例、姿势和光线的图片。它还包括地面实况数据，并附有品种、头部位置和像素分割的注释。

[ [返回](#e8e0)

*Untar Data* 是 Fastai 中使用的一个功能，用于下载归档文件并将文件提取到目的地。它可以指定下载归档文件的 url，或者使用来自`URLs`类的 URL 之一。它还可以指定一个自定义位置来提取文件或使用默认的下载位置。

[ [返回](#e8e0)

`URLs`是 Fastai 中使用的一个类，用于存储数据集和模型的 URL。它包含图像分类、图像分割、音频分类和自然语言处理的流行数据集。它还可以使用`URLs`类中的`path`方法创建保存数据集的本地路径。

[ [返回](#e8e0)

*图像数据加载器*是 Fastai 中使用的一个类，用于创建用于图像分类的[数据加载器](#b4c6)对象。它包含从文件路径、文件和子目录名称或 CSV 文件中的文本提取数据集标签的方法。它还可以指定具有默认值的可选参数。

[ [返回](#b728)

*数据加载器*是 PyTorch 中使用的一个类，用于将数据集中的数据预处理成模型需要的格式。它指定要加载的数据集，并定制数据集的加载方式。它还主要用于批处理数据、混排数据和并行加载数据。

[ [回车](#fb5e)

*随机种子*是一个在机器学习中用来初始化随机数生成器的数字。它使随机数生成器能够产生具有相同数字序列的权重。它还允许用户使用相同的代码、数据和权重来训练模型，以产生相似的结果。

[返回](#b728)

`CNN学习器`是 Fastai 中使用的一个类，用于执行图像分类的迁移学习。它主要扩展了`[Learner](#e163)`类来微调模型，用为新数据集定制的层替换最终层。它还可以指定具有默认值的可选参数。

[回车](#2299)

*Learner* 是 Fastai 中用来训练模型的类。它指定了训练模型和执行迁移学习所需的数据加载器和模型对象。它还可以指定优化器函数、损失函数和其他已经有默认值的可选参数。

[ [返回](#247a)

*残差神经网络(ResNet)* 是一种卷积神经网络，用于对图像进行分类。它可以训练数百甚至数千层，并达到最先进的性能。它还使用残余块来解决消失和爆炸梯度问题，该问题将每一层馈入下一层，并直接馈入前面两三层的层。

[ [返回](#2299)

*微调*是 Fastai 用来进行迁移学习的一种方法。它规定了在最后一层被替换，除最后一层之外的所有层都被[冻结](#5b01)，最后一层被训练了一个时期，冻结层被解冻后，训练模型的时期数。它还可以指定具有默认值的可选参数。

[ [返回](#4b27)

*冻结*是迁移学习中用来进行微调的一个过程。它保护除最后一层之外的所有层在模型根据新数据训练时不被改变。它还只在训练过程的反向传递期间训练最后一层，这提高了速度和准确性。

[ [回车](#348d)

*Read Eval Print Loop (REPL)* 是一个编程环境，提供了[解释器](#50e7)的交互部分。它读取输入，对其求值，打印结果，然后返回读取下一个输入。通过在虚拟机上运行解释器，它也可以在所有编译语言上使用。

[返回](#e25a)

*解释器*是一个程序，它读取以人类可读编程语言编写的指令，并从上到下执行这些指令。它将每条指令翻译成硬件能够理解的机器语言，执行它，然后继续下一条指令。

[ [返回](#7f6b)

*Site-Packages* 是位于 Python 环境的安装目录中的子目录。它表示包管理器用来安装 Python 包的默认位置。它还表示 Python 用来导入已经安装的 Python 包的子目录。

[ [返回](#ebfb)

*Python 图像库(PIL)* 是一个在 Python 中使用的库，用于向 Python 解释器添加图像编辑功能。它提供了从文件中加载图像、处理图像以及以不同文件格式创建新图像的功能。也是 2011 年停产，正式换成抱枕。

[返回](#90a8)

*剑桥驾驶标记视频数据库*是一个数据集，包含 701 张捕捉汽车视角的图像。它包括由一个人手动指定的每像素语义分割，并由另一个人检查和确认其准确性。它还包括地面真实数据，用 32 个语义类别之一来标记每个像素。

[ [返回](#4ed6)

*分割数据加载器*是 Fastai 中使用的一个类，用于创建图像分割的数据加载器对象。它包含一个从文件路径和文件名中的文本提取数据集标签的方法。它还可以指定具有默认值的可选参数。

[ [回车](#7a43)

*U Net Learner* 是 Fastai 中使用的一个类，用于执行图像分割的迁移学习。它主要扩展了`Learner`类来微调模型，用为新数据集定制的层替换最终层。它还可以指定具有默认值的可选参数。

[ [回车](#df84) ]

*文本数据加载器*是 Fastai 中用于创建自然语言处理的数据加载器对象的一个类。它包含从子目录名称、dataframe 或 CSV 文件中的文本提取数据集标签的方法。它还可以指定具有默认值的可选参数。

[返回](#142e)

*文本分类器学习器*是 Fastai 中使用的一个类，用于执行文本分类的迁移学习。它扩展了`Learner`类来微调模型，用为新数据集定制的层替换最终层。它还可以指定具有默认值的可选参数。

[返回](#3e59)

*成人数据集*是从 1994 年人口普查局数据库中提取的数据集。它包含 32，561 行和 15 列数据，代表样本总体的属性。它还包含 16 岁以上、调整后总收入为 100 美元或以上、最终体重为 1 或以上、每周工作 1 小时或以上的人的记录。

[ [返回](#6954)

*表格数据加载器*是 Fastai 中用于创建表格数据回归和分类的数据加载器对象的类。它包含从 dataframe 或 CSV 文件中提取数据集的表格数据的方法。它还可以指定具有默认值的附加可选参数。

[返回](#462e)

*表格学习器*是 Fastai 中用来训练模型执行回归和分类的类。它扩展了`Learner`类来训练表格模型，而不使用从头开始训练模型的迁移学习。它还可以指定具有默认值的可选参数。

[ [返回](#6b65)

*MovieLens 样本数据集*是一个包含电影分级的数据集。它包含 6031 行和 4 列数据，表示对电影进行评级的用户、电影的 id、用户给出的评级以及给出评级的时间。它还包括 100 名用户对大约 100 部电影的评级，这些电影是以半星的增量在五星的尺度上制作的。

[回车](#18f8)

*Collab Data Loaders* 是 Fastai 中使用的一个类，用于为协作过滤创建 Data Loaders 对象。它包含从 dataframe 或 CSV 文件中提取数据集的表格数据的方法。它还可以指定已经有默认值的附加可选参数。

[返回](#e183)

*Collab Learner* 是 Fastai 中用来训练模型执行协作过滤的类。它扩展了`Learner`类来训练表格模型，而不使用从头开始训练模型的迁移学习。它还可以指定已经有默认值的可选参数。

[回车](#0e3f)

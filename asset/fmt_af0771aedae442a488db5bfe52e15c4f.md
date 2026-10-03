
**Figure 8:** This is an example of a misclassification. Our elementary neural network built with Keras has room for improvement as it is only 67% accurate. To learn how to improve the model, check out [*DL4CV*](https://pyimagesearch.com/deep-learning-computer-vision-python-book/).

多。我们网认为这只狗是猫有 61% 的把握。显然这是一个**错误分类**。

怎么可能呢？嗯，我们的网络只有 **67%** 的准确性，就像我们上面演示的那样。经常会看到一些错误的分类。

我们的最后一张照片是 `test_images` 文件夹中最可爱的小猫之一。我给这只小猫取名为辛巴。但是根据我们的模型，辛巴是猫吗？

[![](img/9302d8d48c85cfab2828919e7237cbb0.png)](https://pyimagesearch.com/wp-content/uploads/2016/09/simple_neural_network_kaggle_dogscats_result06.jpg)

**Figure 9:** Our simple neural network built with Keras (TensorFlow backend), misclassifies a number of images such as of this cat (it predicted the image contains a dog). Deep learning requires experimentation and iterative development to improve accuracy.

唉，我们的网络辜负了我们，但仅仅是 3.29%。我几乎可以肯定我们的网络会把辛巴分类正确，但是我错了。

别担心——我们可以做出一些改进，在**狗狗大战猫咪挑战赛的**前 25 名**排行榜上排名。**

在我的新书《用 Python 进行计算机视觉的深度学习[](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)*中，我演示了如何做到这一点。事实上，我甚至可以说，凭借你在书中学到的东西，你很可能会获得**前 5 名**的位置。*

 *要拿起你的文案，只需使用这个链接: [***深度学习用 Python 进行计算机视觉***](https://pyimagesearch.com/deep-learning-computer-vision-python-book/) 。

## 摘要

在今天的博文中，我演示了如何使用 Python 和 Keras 训练一个简单的神经网络。

然后，我们将我们的神经网络应用于 Kaggle Dogs vs. Cats 数据集，并仅利用图像的*原始像素强度*获得了 **67.376%的准确度**。

从下周开始，我将开始讨论优化方法，如梯度下降和随机梯度下降(SGD)。我还将包括一个关于反向传播的教程，来帮助你理解这个重要算法的内部工作原理。

在你离开之前，请务必在下面的表格中输入你的电子邮件地址，以便在未来的博客文章发表时得到通知——你不会想错过它们的！***

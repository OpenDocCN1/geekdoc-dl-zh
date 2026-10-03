
```py
$ python test_siamese_network.py --input examples
[INFO] loading test dataset...
[INFO] loading siamese model...
```

**注：** 你得到的是与`TypeError: ('Keyword argument not understood:', 'groups')`相关的错误吗？如果是这样，请记住本教程“下载”部分中包含的**预训练**模型是使用 **TensorFlow 2.3** 训练的。因此，在运行`test_siamese_network.py`时，您应该使用 TensorFlow 2.3。**如果您更喜欢使用 TensorFlow 的不同版本，只需运行** `train_siamese_network.py` **来训练模型并生成一个新的** `siamese_model` **序列化到磁盘。从那里你就可以无误地运行`test_siamese_network.py`。**

**上面的图 4** 显示了我们的图像相似性结果的蒙太奇。

对于第一个图像对，一个包含一个*“7”*，而另一个包含一个*“1”*——显然这不是同一个图像，相似度得分较低，为 42%。**我们的暹罗网络已经*正确地*将这些图像标记为属于*不同的*类。**

下一个图像对由两个*“0”*数字组成。我们的暹罗网络已经预测到*非常高的*相似性分数为 97%，**表明这两幅图像属于*相同的*类。**

您可以在图 4 的**中看到所有其他图像对的相同模式。具有高相似性分数的图像属于*相同*类，而具有低相似性分数的图像对属于*不同*类。**

由于我们使用 sigmoid 激活层作为我们的暹罗网络（其输出值在范围*【0，1】*）中的最后一层，一个好的经验法则是使用相似性截止值`0.5`（50%）作为阈值：

*   如果两个图像对的图像相似度为 *<= 0.5* ，那么它们属于*不同的*类。

*   相反，如果对的预测相似度为 *> 0.5* ，那么它们属于*相同的*类。

当使用暹罗网络计算图像相似性时，您可以在自己的项目中使用这条经验法则。

## **总结**

在本教程中，你学习了如何比较两幅图像的相似性，更具体地说，它们是属于同一个类别还是属于不同的类别。我们使用 siamese 网络以及 Keras 和 TensorFlow 深度学习库完成了这项任务。

这篇文章是我们介绍暹罗网络的三部分系列的最后一部分。为了便于参考，下面是该系列中每个指南的链接：

*   **第一部分：** *[用 Python 为连体网络构建图像对](https://pyimagesearch.com/2020/11/23/building-image-pairs-for-siamese-networks-with-python/)*

*   **第二部分：** *[用 Keras、TensorFlow、深度学习训练暹罗网络](https://pyimagesearch.com/2020/11/30/siamese-networks-with-keras-tensorflow-and-deep-learning/)*

*   **第三部分：** *使用暹罗网络、Keras 和 TensorFlow 比较图像的相似性*（本教程）

在不久的将来，我将报道更多关于暹罗网络的高级系列，包括：

*   图像三元组

*   对比损失

*   三重损失

*   用暹罗网络进行人脸识别

*   用连体网络进行一次性学习

敬请关注这些教程；你不想错过他们！

**要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），*只需在下面的表格中输入您的电子邮件地址！***


```py
$ python fashion_mnist.py
Using TensorFlow backend.
[INFO] loading Fashion MNIST...
[INFO] compiling model...
[INFO] training model...
Epoch 1/25
1875/1875 [==============================] - 7s 4ms/step - loss: 0.5265 - accuracy: 0.8241 - val_loss: 0.3284 - val_accuracy: 0.8847
Epoch 2/25
1875/1875 [==============================] - 7s 4ms/step - loss: 0.3347 - accuracy: 0.8819 - val_loss: 0.2646 - val_accuracy: 0.9046
Epoch 3/25
1875/1875 [==============================] - 6s 3ms/step - loss: 0.2897 - accuracy: 0.8957 - val_loss: 0.2620 - val_accuracy: 0.9056
...
Epoch 23/25
1875/1875 [==============================] - 7s 4ms/step - loss: 0.1728 - accuracy: 0.9366 - val_loss: 0.1905 - val_accuracy: 0.9289
Epoch 24/25
1875/1875 [==============================] - 7s 4ms/step - loss: 0.1713 - accuracy: 0.9372 - val_loss: 0.1933 - val_accuracy: 0.9274
Epoch 25/25
1875/1875 [==============================] - 7s 4ms/step - loss: 0.1705 - accuracy: 0.9376 - val_loss: 0.1852 - val_accuracy: 0.9324
[INFO] evaluating network...
              precision    recall  f1-score   support

         top       0.89      0.88      0.89      1000
     trouser       1.00      0.99      0.99      1000
    pullover       0.89      0.92      0.90      1000
       dress       0.92      0.94      0.93      1000
        coat       0.90      0.90      0.90      1000
      sandal       0.99      0.98      0.99      1000
       shirt       0.81      0.77      0.79      1000
     sneaker       0.96      0.98      0.97      1000
         bag       0.99      0.99      0.99      1000
  ankle boot       0.98      0.96      0.97      1000

    accuracy                           0.93     10000
   macro avg       0.93      0.93      0.93     10000
weighted avg       0.93      0.93      0.93     10000
```

[![](img/47af3a46bdf10bf795a54eb7fefde8c7.png)](https://pyimagesearch.com/wp-content/uploads/2019/02/plot.png)

**Figure 3:** Our Keras + deep learning Fashion MNIST training plot contains the accuracy/loss curves for training and validation.

这里你可以看到我们的网络在测试集上获得了 93%的准确率。

该模型对“裤子”类的分类 100%正确，但对“衬衫”类的分类似乎有点困难(准确率约为 81%)。

根据我们在**图 3** 中的绘图，似乎很少有过度拟合。

具有[数据增强](https://pyimagesearch.com/2018/12/24/how-to-use-keras-fit-and-fit_generator-a-hands-on-tutorial/)的更深层次架构可能会带来更高的准确性。

下面我列举了一些时尚分类的例子:

[![](img/09d38404a8251c6c3428e45722f8ddb5.png)](https://pyimagesearch.com/wp-content/uploads/2019/02/fashion_mnist_results.jpg)

**Figure 4:** The results of training a Keras deep learning model (based on VGGNet, but smaller in size/complexity) using the Fashion MNIST dataset.

正如你所看到的，我们的网络在时尚识别方面表现很好。

### 该模型适用于时尚 MNIST 数据集之外的时尚图片吗？

[![](img/0e344f469dc1877fa59c0ec71791c286.png)](https://pyimagesearch.com/wp-content/uploads/2018/05/keras_multi_output_header.png)

**Figure 5:** In a previous tutorial I’ve shared a separate fashion-related tutorial about using [Keras for multi-output deep learning classification](https://pyimagesearch.com/2018/06/04/keras-multiple-outputs-and-multiple-losses/) — be sure to give it a look if you want to build a more robust fashion recognition model.

在这一点上，你很想知道我们刚刚在时尚 MNIST 数据集上训练的模型是否会直接适用于时尚 MNIST 数据集之外的图像？

简短的回答是*“不，不幸的是没有。”*

更长的答案需要一点解释。

首先，请记住，时尚 MNIST 数据集旨在替代 MNIST 数据集，这意味着*我们的图像已经过处理*。

每张图片都被:

*   转换成*灰度*。

*   *分段*，使所有背景像素为黑色，所有前景像素为某种灰色，非黑色像素强度。

*   *调整尺寸*为 28×28 像素。

对于真实世界的时装和服装图像，您必须以与时装 MNIST 数据集相同的方式对数据进行预处理。

此外，即使您*可以*以完全相同的方式预处理您的数据集，该模型仍然可能无法转移到真实世界的图像。

相反，您应该在示例图像上训练 CNN，这些示例图像将模仿 CNN 在部署到真实世界情况时“看到”的图像。

为此，您可能需要利用多标签分类和多输出网络。

有关这两种技术的更多详细信息，请务必参考以下教程:

1.  *[带 Keras 的多标签分类](https://pyimagesearch.com/2018/05/07/multi-label-classification-with-keras/)*

2.  *[Keras:多输出多损耗](https://pyimagesearch.com/2018/06/04/keras-multiple-outputs-and-multiple-losses/)*

## 摘要

在本教程中，您学习了如何使用 Keras 在时尚 MNIST 数据集上训练一个简单的 CNN。

时尚 MNIST 数据集旨在替代标准 MNIST 数字识别数据集，包括:

*   60，000 个培训示例

*   10，000 个测试示例

*   10 节课

*   28×28 灰度图像

虽然时尚 MNIST 数据集比 MNIST 数字识别数据集稍具挑战性，但不幸的是，它不能直接用于现实世界的时尚分类任务，除非您以与时尚 MNIST 完全相同的方式预处理您的图像(分割、阈值、灰度转换、调整大小等)。).

在大多数真实世界的时尚应用中，模仿时尚 MNIST 预处理步骤几乎是不可能的。

您可以而且应该使用时尚 MNIST 作为 MNIST 数字数据集的直接替代品；然而，**如果你对实际识别现实世界图像中的时尚物品感兴趣，你应该参考以下两个教程:**

1.  *[带 Keras 的多标签分类](https://pyimagesearch.com/2018/05/07/multi-label-classification-with-keras/)*

2.  *[Keras:多输出多损耗](https://pyimagesearch.com/2018/06/04/keras-multiple-outputs-and-multiple-losses/)*

上面链接的两个教程将指导你建立一个更强大的时尚分类系统。

我希望你喜欢今天的帖子！

**要下载这篇文章的源代码，并在 PyImageSearch 上发布未来教程时得到通知，*只需在下面的表格中输入您的电子邮件地址！***

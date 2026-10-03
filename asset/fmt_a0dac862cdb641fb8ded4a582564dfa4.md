
# Keras 模型子类化结果

我们最后的实验评估了使用 Keras 的模型子类化的实现。

我们在这里使用的模型是 VGGNet 的一个变体，这是一个本质上连续的模型，由 *3×3* CONVs 和 *2×2* max-pooling 组成，用于减少卷维度。

我们在这里使用 Keras 模型子类化（而不是顺序 API）作为一个简单的例子，说明如何将现有的模型转换成子类化的架构。

**注意：** 为模型子类化 API 实现你自己的定制层类型和训练程序超出了这篇文章的范围，但是我会在以后的指南中介绍它。

要查看 Keras 模型子类化的运行情况，请确保您已经使用了本指南的 **“下载”** 部分来获取代码——从那里您可以执行以下命令：

```
$ python train.py --model class --plot output/class.png
[INFO] loading CIFAR-10 dataset...
[INFO] using model sub-classing...
[INFO] training network...
Epoch 1/60
Epoch 58/60
390/390 [==============================] - 30s 77ms/step - loss: 0.9100 - accuracy: 0.6799 - val_loss: 0.8620 - val_accuracy: 0.7057
Epoch 59/60
390/390 [==============================] - 30s 77ms/step - loss: 0.9100 - accuracy: 0.6792 - val_loss: 0.8783 - val_accuracy: 0.6995
Epoch 60/60
390/390 [==============================] - 30s 77ms/step - loss: 0.9036 - accuracy: 0.6785 - val_loss: 0.8960 - val_accuracy: 0.6955
[INFO] evaluating network...
              precision    recall  f1-score   support

    airplane       0.76      0.77      0.77      1000
  automobile       0.80      0.90      0.85      1000
        bird       0.81      0.46      0.59      1000
         cat       0.63      0.36      0.46      1000
        deer       0.68      0.57      0.62      1000
         dog       0.78      0.45      0.57      1000
        frog       0.45      0.96      0.62      1000
       horse       0.74      0.81      0.77      1000
        ship       0.90      0.79      0.84      1000
       truck       0.73      0.89      0.80      1000

    accuracy                           0.70     10000
   macro avg       0.73      0.70      0.69     10000
weighted avg       0.73      0.70      0.69     10000
```

[![](img/73e1073b70c25710eae11eb6918b2302.png)](https://pyimagesearch.com/wp-content/uploads/2019/10/class.png)

**Figure 7:** Using TensorFlow 2.0’s Keras Subclassing (one of the 3 ways to create a Keras model with TensorFlow 2.0), we have trained MiniVGGNet on CIFAR-10.

在这里，我们获得了 73% 的准确率，没有我们的 MiniGoogLeNet 实现那么好，但是它仍然是一个如何使用 Keras 的模型子类化特性来实现架构的例子。

**一般情况下，*我不推荐*使用 Keras 的模型子类：**

*   比较难用。
*   它增加了代码的复杂性。
*   更难调试。

**…但是*确实*给了你对模型的完全控制权。**

通常，我只推荐你使用 Keras 的模型子类化，如果你是：

*   深度学习研究员实现定制层、模型和训练程序。
*   深度学习实践者试图复制一个研究人员/论文的结果。

大多数深度学习实践者不需要 Keras 的模型子类化功能。

# 总结

在本教程中，您学习了使用 Keras 和 TensorFlow 2.0 实现神经网络架构的三种方法：

*   **顺序：** 用于实现简单的逐层架构，没有多输入、多输出或层分支。通常是开始使用 Keras 时使用的第一个模型 API。
*   **功能：** 最流行的 Keras 模型实现 API。允许顺序 API 中的一切，但也有助于*实质上*更复杂的架构，其中包括多个输入和输出、分支等。最棒的是，Keras 的功能 API 的语法是*干净*和*易于使用*。
*   **模型子类化：** 当深度学习研究者/实践者需要*完全控制*模型、层和训练过程实现时使用。代码冗长，更难编写，更难调试。大多数深度学习实践者不需要使用 Keras 对模型进行子类化，但如果你在做研究或定制实现，*如果你需要，模型子类化就在那里！*

如果您有兴趣了解更多关于顺序、函数和模型子类化 API 的信息，请务必参考我的书，*[使用 Python 的计算机视觉深度学习](https://pyimagesearch.com/deep-learning-computer-vision-python-book/)*，在那里我会更详细地介绍它们。

我希望你喜欢今天的教程！

**要下载这篇文章的源代码，并在 PyImageSearch 上发布未来教程时得到通知，*只需在下面的表格中输入您的电子邮件地址！***

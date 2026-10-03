
```py
$ time python train.py --tuner bayesian --plot output/bayesian_plot.png
[INFO] loading Fashion MNIST...
[INFO] instantiating a bayesian optimization tuner object...
[INFO] performing hyperparameter search...

Search: Running Trial #1

Hyperparameter    |Value             |Best Value So Far
conv_1            |64                |?
conv_2            |64                |?
dense_units       |512               |?
learning_rate     |0.01              |?

Epoch 1/50
1875/1875 [==============================] - 143s 76ms/step - loss: 0.7434 - accuracy: 0.7723 - val_loss: 0.5290 - val_accuracy: 0.8095
...
Epoch 12/50
1875/1875 [==============================] - 50s 27ms/step - loss: 0.2210 - accuracy: 0.9223 - val_loss: 0.4138 - val_accuracy: 0.8693

Trial 1 Complete [00h 11m 45s]
val_accuracy: 0.9136999845504761

Best val_accuracy So Far: 0.9136999845504761
Total elapsed time: 00h 11m 45s
```

在我们的第一次试验中，我们击中了![\approx](img/efc44d3feeb891408f5038a6a5a7c926.png "\approx")91% accuracy.

在最后的试验中，我们略微提高了精确度:

```py
Search: Running Trial #10

Hyperparameter    |Value             |Best Value So Far   
conv_1            |64                |32
conv_2            |96                |96
dense_units       |768               |768
learning_rate     |0.001             |0.001

Epoch 1/50
1875/1875 [==============================] - 64s 34ms/step - loss: 0.5743 - accuracy: 0.8140 - val_loss: 0.3341 - val_accuracy: 0.8791
...
Epoch 16/50
1875/1875 [==============================] - 62s 33ms/step - loss: 0.0757 - accuracy: 0.9721 - val_loss: 0.3104 - val_accuracy: 0.9211

Trial 10 Complete [00h 16m 41s]
val_accuracy: 0.9251999855041504

Best val_accuracy So Far: 0.9283000230789185
Total elapsed time: 01h 47m 01s
```

我们现在获得![\approx](img/efc44d3feeb891408f5038a6a5a7c926.png "\approx")92% accuracy.

通过贝叶斯优化找到的最佳超参数如下:

```py
[INFO] optimal number of filters in conv_1 layer: 32
[INFO] optimal number of filters in conv_2 layer: 96
[INFO] optimal number of units in dense layer: 768
[INFO] optimal learning rate: 0.0010
```

以下列表对超参数进行了细分:

*   我们的第一个 CONV 层有`32`个节点(相对于超波段的`64`和随机的`96`)
*   第二 CONV 层有`96`个节点(超波段选择`128`和随机搜索`64`)
*   完全连接的层有`768`个节点(超波段和随机搜索都选择了`512`)
*   我们的学习率是`1e-3`(这三个超参数优化器都同意)

现在让我们在这些超参数上训练我们的网络:

```py
[INFO] training the best model...
Epoch 1/50
1875/1875 [==============================] - 49s 26ms/step - loss: 0.5764 - accuracy: 0.8164 - val_loss: 0.3823 - val_accuracy: 0.8779
...
Epoch 14/50
1875/1875 [==============================] - 47s 25ms/step - loss: 0.0915 - accuracy: 0.9665 - val_loss: 0.2669 - val_accuracy: 0.9214
[INFO] evaluating network...
              precision    recall  f1-score   support

         top       0.82      0.93      0.87      1000
     trouser       1.00      0.99      0.99      1000
    pullover       0.86      0.92      0.89      1000
       dress       0.93      0.91      0.92      1000
        coat       0.90      0.86      0.88      1000
      sandal       0.99      0.99      0.99      1000
       shirt       0.81      0.72      0.77      1000
     sneaker       0.96      0.98      0.97      1000
         bag       0.99      0.98      0.99      1000
  ankle boot       0.98      0.96      0.97      1000

    accuracy                           0.92     10000
   macro avg       0.93      0.92      0.92     10000
weighted avg       0.93      0.92      0.92     10000

real    118m11.916s
user    740m56.388s
sys     18m2.676s
```

这里的精确度有所提高。我们现在处于 **![\pmb\approx](img/e36579093a0fcb827143090e30c2b0c2.png "\pmb\approx")93%的准确率**使用贝叶斯优化(超波段和随机搜索都有报道![\approx](img/efc44d3feeb891408f5038a6a5a7c926.png "\approx")92% accuracy).

### 我们如何解释这些结果？

现在让我们花点时间来讨论这些结果。既然贝叶斯优化返回了最高的精度，这是否意味着您应该*总是*使用贝叶斯超参数优化？

不，不一定。

相反，我建议对每个超参数优化器进行一些试验，这样您就可以了解跨几种算法的超参数的“一致程度”。如果所有三个超参数调谐器都报告了相似的超参数，那么你可以有理由相信你找到了最佳的。

说到这里，下表列出了每个优化器的超参数结果:

**虽然在 CONV 滤波器的数量和 FC 节点的数量上有一些分歧，** ***三者都同意 1e-3 是最佳学习速率。***

这告诉我们什么？

假设其他超参数有变化，但所有三个优化器的学习率是相同的，**我们可以得出结论，学习率对准确性有最大的影响**。其他参数没有简单地获得正确的学习率重要。

## 总结

在本教程中，您学习了如何使用 Keras Tuner 和 TensorFlow 轻松调整神经网络超参数。

Keras Tuner 软件包通过以下方式使您的模型超参数的调整变得非常简单:

*   只需要一次进口
*   允许您在您的模型架构中定义值和范围
*   *直接与 Keras 和 TensorFlow 接口*
*   *实施最先进的超参数优化器*

当训练你自己的神经网络时，我建议你至少花一些时间来调整你的超参数，因为你很可能能够在精度上从 1-2%的提升(低端)到 25%的提升(高端)。同样，这取决于你项目的具体情况。

**要下载这篇文章的源代码(并在未来教程在 PyImageSearch 上发布时得到通知)，** ***只需在下面的表格中输入您的电子邮件地址！*****

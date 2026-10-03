
**第 66-68 行**将我们的训练准确性/损失历史序列化到一个`.pickle`文件中。我们将使用*单独的* Python 脚本中的训练历史来绘制损耗曲线，包括一个显示半个纪元偏移的图。

继续使用本教程的 ***【下载】*** 部分下载源代码。

从那里，打开一个终端并执行以下命令:

```py
$ python fashion_mnist.py --history training.pickle
[INFO] loading Fashion MNIST...
[INFO] compiling model...
[INFO] training model...
Train on 60000 samples, validate on 10000 samples   
Epoch 1/25
60000/60000 [==============================] - 200s 3ms/sample - loss: 0.5433 - accuracy: 0.8181 - val_loss: 0.3281 - val_accuracy: 0.8815
Epoch 2/25
60000/60000 [==============================] - 194s 3ms/sample - loss: 0.3396 - accuracy: 0.8780 - val_loss: 0.2726 - val_accuracy: 0.9006
Epoch 3/25
60000/60000 [==============================] - 193s 3ms/sample - loss: 0.2941 - accuracy: 0.8943 - val_loss: 0.2722 - val_accuracy: 0.8970
Epoch 4/25
60000/60000 [==============================] - 193s 3ms/sample - loss: 0.2717 - accuracy: 0.9017 - val_loss: 0.2334 - val_accuracy: 0.9144
Epoch 5/25
60000/60000 [==============================] - 194s 3ms/sample - loss: 0.2534 - accuracy: 0.9086 - val_loss: 0.2245 - val_accuracy: 0.9195
...
Epoch 21/25
60000/60000 [==============================] - 195s 3ms/sample - loss: 0.1797 - accuracy: 0.9340 - val_loss: 0.1879 - val_accuracy: 0.9324
Epoch 22/25
60000/60000 [==============================] - 194s 3ms/sample - loss: 0.1814 - accuracy: 0.9342 - val_loss: 0.1901 - val_accuracy: 0.9313
Epoch 23/25
60000/60000 [==============================] - 193s 3ms/sample - loss: 0.1766 - accuracy: 0.9351 - val_loss: 0.1866 - val_accuracy: 0.9320
Epoch 24/25
60000/60000 [==============================] - 193s 3ms/sample - loss: 0.1770 - accuracy: 0.9347 - val_loss: 0.1845 - val_accuracy: 0.9337
Epoch 25/25
60000/60000 [==============================] - 194s 3ms/sample - loss: 0.1734 - accuracy: 0.9372 - val_loss: 0.1871 - val_accuracy: 0.9312
[INFO] evaluating network...
              precision    recall  f1-score   support

         top       0.87      0.91      0.89      1000
     trouser       1.00      0.99      0.99      1000
    pullover       0.91      0.91      0.91      1000
       dress       0.93      0.93      0.93      1000
        coat       0.87      0.93      0.90      1000
      sandal       0.98      0.98      0.98      1000
       shirt       0.83      0.74      0.78      1000
     sneaker       0.95      0.98      0.97      1000
         bag       0.99      0.99      0.99      1000
  ankle boot       0.99      0.95      0.97      1000

    accuracy                           0.93     10000
   macro avg       0.93      0.93      0.93     10000
weighted avg       0.93      0.93      0.93     10000

[INFO] serializing training history...
```

检查工作目录的内容，您应该有一个名为`training.pickle`的文件——该文件包含我们的培训历史日志。

```py
$ ls *.pickle
training.pickle
```

在下一节中，我们将学习如何绘制这些值，并将我们的训练信息向左移动半个历元，从而使我们的训练/验证损失曲线看起来更相似。

#### 转移我们的培训损失值

我们的`plot_shift.py`脚本用于绘制来自`fashion_mnist.py`的训练历史输出。使用这个脚本，我们可以研究如何将我们的训练损失向左移动半个历元，使我们的训练/验证图看起来更相似。

打开`plot_shift.py`文件并插入以下代码:

```py
# import the necessary packages
import matplotlib.pyplot as plt
import numpy as np
import argparse
import pickle

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-i", "--input", required=True,
	help="path to input training history file")
args = vars(ap.parse_args())
```

**第 2-5 行**导入`matplotlib`(用于绘图)、NumPy(用于简单的数组创建操作)、`argparse` ( [命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/))和`pickle`(用于加载我们的序列化训练历史)。

**第 8-11 行**解析`--input`命令行参数，该参数指向我们在磁盘上的`.pickle`训练历史文件。

让我们继续加载我们的数据并初始化我们的曲线图:

```py
# load the training history
H = pickle.loads(open(args["input"], "rb").read())

# determine the total number of epochs used for training, then
# initialize the figure
epochs = np.arange(0, len(H["loss"]))
plt.style.use("ggplot")
(fig, axs) = plt.subplots(2, 1)
```

**第 14 行**使用`--input`命令行参数加载我们的序列化训练历史`.pickle`文件。

**第 18 行**为我们的 *x* 轴腾出空间，该轴在训练历史中的跨度从 0 到数字`epochs`。

**第 19 行和第 20 行**将我们的绘图图设置为同一图像中的两个堆叠图:

*   顶部的**图**将按原样包含损耗曲线。
*   另一方面，**底部图**将包括训练损失的偏移(但不包括验证损失)。正如奥雷连恩的推文中所说，训练损失将向左移动半个时代。然后我们将能够观察到这些图是否排列得更紧密。

让我们生成我们的**顶部图:**

```py
# plot the *unshifted* training and validation loss
plt.style.use("ggplot")
axs[0].plot(epochs, H["loss"], label="train_loss")
axs[0].plot(epochs, H["val_loss"], label="val_loss")
axs[0].set_title("Unshifted Loss Plot")
axs[0].set_xlabel("Epoch #")
axs[0].set_ylabel("Loss")
axs[0].legend()
```

然后画出我们的**底图:**

```py
# plot the *shifted* training and validation loss
axs[1].plot(epochs - 0.5, H["loss"], label="train_loss")
axs[1].plot(epochs, H["val_loss"], label="val_loss")
axs[1].set_title("Shifted Loss Plot")
axs[1].set_xlabel("Epoch #")
axs[1].set_ylabel("Loss")
axs[1].legend()

# show the plots
plt.tight_layout()
plt.show()
```

请注意第 32 行的**处的 ***培训损失被移至`0.5`时代的左侧*——本例的中心。****

现在让我们分析我们的训练/验证图。

打开终端并执行以下命令:

```py
$ python plot_shift.py --input training.pickle
```

[![](img/52ec29e1982af0fadd53e79e050032ab.png)](https://pyimagesearch.com/wp-content/uploads/2019/10/train_val_shifted_plot.png)

**Figure 4:** Shifting the training loss plot 1/2 epoch to the left yields more similar plots. Clearly the time of measurement answers the question, *“Why is my validation loss lower than training loss?”.*

正如您所观察到的，将训练损失值向左移动半个历元(*底部*)使得训练/验证曲线与未移动(*顶部*)的曲线更加相似。

### 原因 3:验证集可能比训练集更容易(或者可能有漏洞)

[![](img/917d8f1391803a99867489b843a20ea2.png)](https://pyimagesearch.com/wp-content/uploads/2019/10/train_val_tweet03.png)

**Figure 5:** Consider how your validation set was acquired/generated. Common mistakes could lead to validation loss being less than training loss. ([image source](https://twitter.com/aureliengeron/status/1110839534013472769?s=20))

验证损失低于训练损失的最后一个最常见的原因是由于数据分布本身。

**考虑您的验证集是如何获得的:**

*   您能保证验证集是从与定型集相同的分布中取样的吗？
*   你确定验证示例和你的训练图像一样具有挑战性吗？
*   你能保证没有“数据泄漏”(例如，训练样本偶然混入验证/测试样本)？
*   您确信您的代码正确地创建了训练、验证和测试分割吗？

**每一个深度学习从业者在职业生涯中都至少犯过一次以上的错误*。***

 *是的，当这种情况发生时会很尴尬——但这就是问题的关键——这种情况*确实会发生，所以现在花点时间研究一下你的代码。*

### 额外收获:你训练的够努力吗？

[![](img/bc49ddfb5a9461101305638e5fe0cfd1.png)](https://pyimagesearch.com/wp-content/uploads/2019/10/train_val_train_harder.jpg)

**Figure 6:** If you are wondering why your validation loss is lower than your training loss, perhaps you aren’t “training hard enough”.

奥雷连恩在他的推文中没有提到的一个方面是**“足够努力地训练”**的概念。

当训练深度神经网络时，我们最大的担忧几乎总是过拟合——为了克服过拟合，我们引入了**正则化技术**(在上面的*原因#1* 中讨论过)。我们以下列形式应用正则化:

*   拒绝传统社会的人
*   L2 重量衰减
*   降低模型容量(即，更浅的模型)

我们还倾向于在学习率上更保守一点，以确保我们的模型不会超出损失景观中损失较低的区域。

这一切都很好，但有时我们最终会 ***过度规范*我们的模型。**

如果你经历了验证损失低于上述训练损失的所有三个原因，你可能过度规范了你的模型。通过以下方式开始放松你的正规化约束:

*   降低你的 L2 重量衰减强度。
*   减少你申请退学的数量。
*   增加您的模型容量(即，使其更深)。

你也应该尝试用更大的学习率来训练，因为你可能已经变得太保守了。

### Summary

今天的教程很大程度上受到了作者 Aurélien Geron 的以下推文的启发。

在帖子中，Aurélien 专业而简洁地解释了在训练深度神经网络时，验证损失可能低于训练损失的三个原因:

1.  **原因#1:** 正则化在训练期间应用，但不在验证/测试期间应用。如果您在验证/测试期间添加正则化损失，您的损失值和曲线将看起来更相似。
2.  **原因#2:** 训练损失在每个历元期间测量*，而验证损失在每个历元*之后测量*。平均而言，训练损失是在 1/2 个时期之前测量的。如果你把你的训练损失曲线向左移动半个纪元，你的损失会对齐得更好。
3.  **原因#3:** 你的验证集可能比你的训练集容易*或者*你的数据有漏洞/你的代码有 bug。确保您的验证集相当大，并且是从与您的训练集相同的分布(和难度)中取样的。
4.  **奖励:**你可能过度规范了你的模型。尝试减少您的正则化约束，包括增加您的模型容量(即，使用更多参数使其更深)，减少压差，减少 L2 权重衰减强度等。

希望这有助于澄清为什么您的验证损失可能会低于您的培训损失的任何困惑！

当我第一次开始学习机器学习和神经网络时，这对我来说肯定是一个令人挠头的问题，直到我上了大学才明白这到底是为什么——而且*当时没有一个解释像奥雷连恩的解释那样清晰简洁。*

我希望你喜欢今天的教程！

**要下载源代码(并在 PyImageSearch 上发布未来教程时得到通知)，*只需在下表中输入您的电子邮件地址！*****

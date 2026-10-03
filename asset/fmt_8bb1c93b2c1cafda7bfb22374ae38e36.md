
```py
def on_batch_end(self, batch, logs):
    # grab the current learning rate and add log it to the list of
    # learning rates that we've tried
    lr = K.get_value(self.model.optimizer.lr)
    self.lrs.append(lr)

    # grab the loss at the end of this batch, increment the total
    # number of batches processed, compute the average average
    # loss, smooth it, and update the losses list with the
    # smoothed value
    l = logs["loss"]
    self.batchNum += 1
    self.avgLoss = (self.beta * self.avgLoss) + ((1 - self.beta) * l)
    smooth = self.avgLoss / (1 - (self.beta ** self.batchNum))
    self.losses.append(smooth)

    # compute the maximum loss stopping factor value
    stopLoss = self.stopFactor * self.bestLoss

    # check to see whether the loss has grown too large
    if self.batchNum > 1 and smooth > stopLoss:
        # stop returning and return from the method
        self.model.stop_training = True
        return

    # check to see if the best loss should be updated
    if self.batchNum == 1 or smooth < self.bestLoss:
        self.bestLoss = smooth

    # increase the learning rate
    lr *= self.lrMult
    K.set_value(self.model.optimizer.lr, lr)
```

我们将使用这个方法作为 Keras 回调，因此我们需要确保我们的函数接受 Keras 期望看到的两个变量— `batch`和`logs`。

**第 50 行和第 51 行**从我们的优化器中获取当前的学习率，然后将其添加到我们的学习率列表中(`lrs`)。

**第 57 行和第 58 行**在批次结束时抓取损失，然后增加我们的批次号。

**第 58-61 行**计算平均损失，平滑它，然后用`smooth`平均值更新`losses`列表。

**第 64 行**计算我们的最大损失值，它是目前为止我们找到的`stopFactor`和`bestLoss`的函数。

如果我们的`smoothLoss`已经长得比`stopLoss`大，那么我们就停止训练(**第 67-70 行**)。

**第 73 行和第 74 行**检查是否找到了新的`bestLoss`，如果是，我们更新变量。

最后，**行 77** 增加我们的学习率，而**行 78** 设置下一批的学习率值。

我们的下一个方法`find`，负责自动找到我们训练的最优学习率。当我们准备好找到我们的学习率时，我们将从我们的驱动程序脚本中调用这个方法:

```py
def find(self, trainData, startLR, endLR, epochs=None,
    stepsPerEpoch=None, batchSize=32, sampleSize=2048,
    verbose=1):
    # reset our class-specific variables
    self.reset()

    # determine if we are using a data generator or not
    useGen = self.is_data_iter(trainData)

    # if we're using a generator and the steps per epoch is not
    # supplied, raise an error
    if useGen and stepsPerEpoch is None:
        msg = "Using generator without supplying stepsPerEpoch"
        raise Exception(msg)

    # if we're not using a generator then our entire dataset must
    # already be in memory
    elif not useGen:
        # grab the number of samples in the training data and
        # then derive the number of steps per epoch
        numSamples = len(trainData[0])
        stepsPerEpoch = np.ceil(numSamples / float(batchSize))

    # if no number of training epochs are supplied, compute the
    # training epochs based on a default sample size
    if epochs is None:
        epochs = int(np.ceil(sampleSize / float(stepsPerEpoch)))
```

我们的`find`方法接受许多参数，包括:

*   `trainData`:我们的训练数据(数据的 NumPy 数组或者数据生成器)。

*   `startLR`:初始，开始学习率。

*   `epochs`:训练的时期数(如果没有提供值，我们将计算时期数)。

*   `stepsPerEpoch`:每个历元的批量更新步骤总数。

*   `batchSize`:我们优化器的批量大小。

*   `sampleSize`:找到最佳学习率时使用的来自`trainData`的样本数。

*   `verbose`:Keras '`.fit`方法的详细度设置。

**第 84 行**重置我们特定于类的变量，而**第 87 行**检查我们是否在使用数据迭代器或原始 NumPy 数组。

在我们使用数据生成器并且没有提供`stepsPerEpoch`变量的情况下，我们抛出一个异常，因为我们不可能从生成器中确定`stepsPerEpoch`(参见[本教程](https://pyimagesearch.com/2018/12/24/how-to-use-keras-fit-and-fit_generator-a-hands-on-tutorial/)了解为什么这是真的更多信息)。

否则，如果我们没有使用数据发生器，我们从`trainData`中获取`numSamples`，然后通过将数据点的数量除以我们的`batchSize` ( **第 97-101 行**)来计算`stepsPerEpoch`的数量。

最后，如果没有提供时期的数量，我们通过将`sampleSize`除以`stepsPerEpoch`的数量来计算训练时期的数量。*我个人的偏好*是让周期数最终在 3-5 的范围内——足够长以获得可靠的结果，但又不会长到浪费我数小时的训练时间。

让我们转到自动学习率查找算法的核心:

```py
# compute the total number of batch updates that will take
# place while we are attempting to find a good starting
# learning rate
numBatchUpdates = epochs * stepsPerEpoch

# derive the learning rate multiplier based on the ending
# learning rate, starting learning rate, and total number of
# batch updates
self.lrMult = (endLR / startLR) ** (1.0 / numBatchUpdates)

# create a temporary file path for the model weights and
# then save the weights (so we can reset the weights when we
# are done)
self.weightsFile = tempfile.mkstemp()[1]
self.model.save_weights(self.weightsFile)

# grab the *original* learning rate (so we can reset it
# later), and then set the *starting* learning rate
origLR = K.get_value(self.model.optimizer.lr)
K.set_value(self.model.optimizer.lr, startLR)
```

**第 111 行**计算当发现我们的学习率时将发生的批量更新的总数。

使用`numBatchUpdates`我们导出学习率倍增因子(`lrMult`)，该因子用于指数增加我们的学习率(**第 116 行**)。

第 121 行和第 122 行创建了一个临时文件来存储我们的模型的初始权重。当我们的学习率查找器完成运行后，我们将恢复这些权重。

接下来，我们获取优化器的初始学习率(**第 126 行**)，将其存储在`origLR`中，然后指示 Keras 为优化器设置初始学习率(`startLR`)。

让我们创建我们的`LambdaCallback`，它将在每次批处理完成时调用我们的`on_batch_end`方法:

```py
# construct a callback that will be called at the end of each
# batch, enabling us to increase our learning rate as training
# progresses
callback = LambdaCallback(on_batch_end=lambda batch, logs:
    self.on_batch_end(batch, logs))

# check to see if we are using a data iterator
if useGen:
    self.model.fit(
        x=trainData,
        steps_per_epoch=stepsPerEpoch,
        epochs=epochs,
        verbose=verbose,
        callbacks=[callback])

# otherwise, our entire training data is already in memory
else:
    # train our model using Keras' fit method
    self.model.fit(
        x=trainData[0], y=trainData[1],
        batch_size=batchSize,
        epochs=epochs,
        callbacks=[callback],
        verbose=verbose)

# restore the original model weights and learning rate
self.model.load_weights(self.weightsFile)
K.set_value(self.model.optimizer.lr, origLR)
```

**第 132 行和第 133 行**构造了我们的`callback`——每当一个批处理完成时，就会调用`on_batch_end`方法来自动更新我们的学习速率。

如果我们使用数据生成器，我们将使用`.fit_generator`方法(**第 136-142 行**)来训练我们的模型。否则，我们的整个训练数据以 NumPy 数组的形式存在于内存中，所以我们可以使用`.fit`方法(**第 145- 152 行**)。

训练完成后，我们重置初始模型权重和学习率值(**行 155 和 156** )。

我们的最后一种方法`plot_loss`，用于绘制我们的学习率和随时间的损失:

```py
def plot_loss(self, skipBegin=10, skipEnd=1, title=""):
    # grab the learning rate and losses values to plot
    lrs = self.lrs[skipBegin:-skipEnd]
    losses = self.losses[skipBegin:-skipEnd]

    # plot the learning rate vs. loss
    plt.plot(lrs, losses)
    plt.xscale("log")
    plt.xlabel("Learning Rate (Log Scale)")
    plt.ylabel("Loss")

    # if the title is not empty, add it to the plot
    if title != "":
        plt.title(title)
```

这种精确的方法生成了您在图 2 中看到的图。

稍后，在本教程的*“使用 Keras 找到我们的最佳学习率”*部分，您将发现如何使用我们刚刚实现的`LearningRateFinder`类来自动使用 Keras 找到最佳学习率。

### 我们的配置文件

在我们实现实际的训练脚本之前，让我们创建我们的配置。

打开`config.py`文件并插入以下代码:

```py
# import the necessary packages
import os

# initialize the list of class label names
CLASSES = ["top", "trouser", "pullover", "dress", "coat",
    "sandal", "shirt", "sneaker", "bag", "ankle boot"]

# define the minimum learning rate, maximum learning rate, batch size,
# step size, CLR method, and number of epochs
MIN_LR = 1e-5
MAX_LR = 1e-2
BATCH_SIZE = 64
STEP_SIZE = 8
CLR_METHOD = "triangular"
NUM_EPOCHS = 48

# define the path to the output learning rate finder plot, training
# history plot and cyclical learning rate plot
LRFIND_PLOT_PATH = os.path.sep.join(["output", "lrfind_plot.png"])
TRAINING_PLOT_PATH = os.path.sep.join(["output", "training_plot.png"])
CLR_PLOT_PATH = os.path.sep.join(["output", "clr_plot.png"])
```

我们将使用[时尚 MNIST](https://pyimagesearch.com/2019/02/11/fashion-mnist-with-keras-and-deep-learning/) 作为这个项目的数据集。**第 5 行和第 6 行**为时尚 MNIST 数据集设置分类标签。

我们的循环学习率参数在**第 10-15 行**中指定。`MIN_LR`和`MAX_LR`将在下面的*“用 Keras 找到我们的最佳学习率”*一节中找到，但是为了完整起见，我们将它们包含在这里。如果需要复习这些参数，请参考[上周的帖子](https://pyimagesearch.com/2019/07/29/cyclical-learning-rates-with-keras-and-deep-learning/)。

我们将输出三种类型的图，路径通过**行 19-21** 指定。其中两个图将采用与上周相同的格式(培训和 CLR)。新类型是“学习率查找器”图。

### 实施我们的学习率查找器培训脚本

我们的学习率查找脚本将负责以下两个方面:

1.  使用我们在本指南前面实现的`LearningRateFinder`类自动找到我们的初始学习率

2.  采用我们找到的学习率值，然后在整个数据集上训练网络。

让我们开始吧！

打开`train.py`文件并插入以下代码:

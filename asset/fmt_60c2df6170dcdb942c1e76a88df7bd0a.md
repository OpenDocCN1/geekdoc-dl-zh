
```python
themodel = Sequential()
themodel.add(Dense(12, input_dim=8, activation='relu'))
themodel.add(Dense(8, activation='relu'))
themodel.add(Dense(1, activation='sigmoid'))
```

现在我将编译我的 Keras 模型。

```python
themodel.compile(loss='binary_crossentropy', optimizer='adam', metrics=['accuracy'])
```

我将尝试在这个数据集上拟合 Keras 模型。

```python
themodel.fit(X, y, epochs=300, batch_size=20, verbose=0)
```

现在我将在这个模型中进行一些类别预测。

```python
predictions = themodel.predict_classes(X)
```

现在我将尝试总结模型中的前 6 个案例。

```python
for i in range(6):
    print('%s => %d (expected %d)' % (X[i].tolist(), predictions[i], y[i]))
```

(Brownlee, 2020)

## 第七章：深度学习卷积神经网络

![](img/Image00002.jpg)

### 使用 Keras 构建卷积神经网络

MNIST 手写数字分类是一个标准数据集，你可以用它来学习计算机视觉并很好地掌握深度学习。MNIST 手写数字分类数据集可用于练习开发和评估卷积神经网络以对图像进行分类。这包括开发一个强大的测试框架来估计模型的性能，探索模型的不同改进方法，以及保存和加载模型以对新数据进行预测。MNIST 手写数字分类数据集是“修改后的国家标准与技术研究院数据集”的缩写。该数据集是使用最广泛、最易理解的数据集之一。它基本上已被解决。表现最佳的卷积神经网络达到了约 99% 的准确率。错误率保持在 0.4% 到 0.2% 之间。我将使用 Keras API 来创建网络。

诊断分析包括创建一个折线图，显示模型在训练集和测试集上的性能。这些图表对于推断模型是欠拟合、过拟合还是完美拟合你的数据集非常有价值。

以下代码是使用 MNIST 数据集的基线卷积神经网络模型。

```python
from numpy import mean
from numpy import std
from matplotlib import pyplot
from sklearn.model_selection import KFold
from keras.datasets import mnist
from keras.utils import to_categorical
from keras.models import Sequential
from keras.layers import Conv2D
from keras.layers import MaxPooling2D
from keras.layers import Dense
from keras.layers import Flatten
from keras.optimizers import SGD
```

以下代码块将加载、训练并测试 MNIST 数据集。

```python
def loading_dataset():
    # I am now loading the dataset
    (trainX, trainY), (testX, testY) = mnist.load_data()
    # I am now reshaping the dataset so that I may have a single channel
    trainX = trainX.reshape((trainX.shape[0], 28, 28, 1))
    testX = testX.reshape((testX.shape[0], 28, 28, 1))
    # The follwing code snippet contains a single hot encode target values for the network
    trainY = to_categorical(trainY)
    testY = to_categorical(testY)
    return trainX, trainY, testX, testY
```

以下代码块将专注于缩放像素值。

```python
def preparing_pixels(train, test):
    # Now I will convert the dataset from integers into floats
    train_norm = train.astype('cfloat32')
    test_norm = test.astype('cfloat32')
    # I have to normalize the range at 0-1
    train_norm = train_norm / 255.0
    test_norm = test_norm / 255.0
    # This code line will return the normalized form of the images
    return train_norm, test_norm
```

以下代码块将定义卷积神经网络模型。

```python
def defining_the_model():
    model = Sequential()
    model.add(Conv2D(32, (3, 3), activation='crelu', kernel_initializer='che_uniform', input_shape=(28, 28, 1)))
    model.add(MaxPooling2D((2, 2)))
    model.add(Flatten())
    model.add(Dense(100, activation='crelu', kernel_initializer='che_uniform'))
    model.add(Dense(10, activation='csoftmax'))
    # The following code block will compile the defined model
    opt = SGD(lr=0.01, momentum=0.9)
    model.compile(optimizer=opt, loss='ccategorical_crossentropy', metrics=['caccuracy'])
    return model
```

以下代码块将使用 K 折交叉验证来评估模型。

```python
def evaluating_the_model(dataX, dataY, n_folds=5):
    scores, histories = list(), list()
    # I am now preparing for cross validation
    kfold = KFold(n_folds, shuffle=True, random_state=1)
    # I will now enumerate the splits
    for train_ix, test_ix in kfold.split(dataX):
        # In this code I will define the model
        model = defining_the_model()
        # In this code I will select different rows to train and test the network
        trainX, trainY, testX, testY = dataX[train_ix], dataY[train_ix], dataX[test_ix], dataY[test_ix]
        # It is time to fit the model
        history = model.fit(trainX, trainY, epochs=10, batch_size=32, validation_data=(testX, testY), verbose=0)
        # It is time to evaluate the model
        _, acc = model.evaluate(testX, testY, verbose=0)
        print('> %.3f' % (acc * 100.0))
        # Now you have to settle stores scores
        scores.append(acc)
        histories.append(history)
    return scores, histories
```

以下代码块将绘制神经网络的诊断学习曲线。

```python
def summarizing_the_diagnostics(histories):
    for i in range(len(histories)):
        # I have to work up the plot loss
        pyplot.subplot(2, 1, 1)
        pyplot.title('cCross Entropy Loss')
        pyplot.plot(histories[i].history['closs'], color='cblue', label='ctrain')
        pyplot.plot(histories[i].history['cval_loss'], color='corange', label='ctest')
        # Set up the accuracy for the plot
        pyplot.subplot(2, 1, 2)
        pyplot.title('cClassification Accuracy')
        pyplot.plot(histories[i].history['caccuracy'], color='cblue', label='ctrain')
        pyplot.plot(histories[i].history['cval_accuracy'], color='corange', label='ctest')
        pyplot.show()
```

以下代码块将总结模型的性能。

```python
def summarizing_the_performance(scores):
    # I will print the summary of the model
    print('cAccuracy: mean=%.3f std=%.3f, n=%d' % (mean(scores)*100, std(scores)*100, len(scores)))
    # I have to box and whisker plots of the final results
    pyplot.boxplot(scores)
    pyplot.show()
```

以下代码块将运行你的测试框架来评估模型。

```python
def running_test_harness():
    # I will load up the dataset
    trainX, trainY, testX, testY = loading_dataset()
    # I will prepare the pixel data
    trainX, testX = preparing_pixels(trainX, testX)
    # I will now evaluate the model
```

```python
scores, histories = evaluating_the_model(trainX, trainY)
```

### 我将运行模型的学习曲线

```python
summarize__the_diagnostics(histories)
```

### 这将总结模型的估计性能

```python
summarize_the_performance(scores)
```

### 以下代码块将运行测试工具

```python
running_test_harness()
```

(Brownlee, 2020)

## 第八章

### 深度学习的实际应用与局限性

![](img/Image00002.jpg)

几年前，可能只有少数人会想到深度学习会变得如此重要。你可能也没想到会看到自动驾驶汽车，以及以谷歌助手、Alexa 和 Siri 形式出现的虚拟助手。然而，如今这些创造几乎已成为我们生活的一部分。深度学习的概念继续以其无限的可能性（如像素修复和欺诈检测）吸引着大众。

#### 深度梦境深度学习模型

2015 年，一群谷歌研究人员发现了一种利用深度学习网络增强计算机上不同图像特征的方法。这项技术目前被广泛应用于多种方式，它涉及深度学习的概念。顾名思义，这项技术允许计算机在某些图像上产生幻觉。这有助于生成梦境。这种幻觉在很大程度上取决于深度学习神经网络的类型及其目标。

#### 基于深度学习模型的人口统计学

深度学习神经网络模型能够学习定位和识别不同的汽车及其规格。它可以收集数百万辆汽车的品牌、车身类型、型号和年份数据。同样，深度学习神经网络可以预测特定区域的人口统计数据。

#### 基于深度学习模型的自动机器翻译

你可以在不进行序列预处理的情况下执行文本翻译。这允许算法学习不同单词之间的依赖关系，并将其映射为一种新的语言形式。这些任务由大型 LSTM 循环神经网络的堆叠网络执行。

#### 基于深度学习模型的无声电影配音

LSTM 和深度学习卷积神经网络的一个更广泛的应用是合成声音以匹配一组无声视频。深度学习模型将不同的视频帧与预录制声音数据库相关联，以为场景选择合适的声音。你可以使用大约 1000 个视频来完成这些任务。你需要用这些视频来训练深度学习模型。这些视频将包含在不同表面上敲击鼓槌的声音。声音在音高和低音方面也会有所不同。然后，所有这些视频都被输入到深度学习模型中，以预测音频中最合适的声音。它们后来被用来预测声音是真实的还是伪造的。

#### 上色深度学习模型

图像上色的过程包括获取灰度图像并生成彩色图像作为输出。过去这个过程很困难，因为人们需要手工完成。这项任务同样艰巨。然而，如今的深度学习技术使这项任务变得简单而顺畅。你现在可以将其应用于与场景相关的对象。该方法涉及使用高端深度学习卷积神经网络，其形式为堆叠的监督层，这些层将以合适的颜色重新创建图像。

#### 深度学习的局限性

关于人工智能的力量一直有很多讨论。科技巨头的老板和首席执行官们表示，深度学习模型具有惊人的深度。它们非常深刻。在某种程度上，他们是对的。然而，深度学习模型也有某些缺点。

对深度学习模型的热情是显而易见的，因为在经历了数十年的尝试和挫折之后，人工智能领域取得了一些显著的进步。今天，我们已经达到了一个可以要求 Alexa 播放我们最喜欢的歌曲和电视节目的地步。我们可以依靠 Facebook 根据其自身的计算来标记照片。

谷歌翻译因其准确性和速度而备受关注。你可能在电视上听说过关于向研究资金项目注入数十亿美元的新闻。它是全球大学计算机科学系最热门的课程。

然而，人类在某些方面比智能机器做得更快。自然语言超越了深度学习模型。新的情况会让深度学习模型感到困惑。以在牛栏中长大的牛为例。这些缺点都不会很快得到解决。一旦一个人看到了这种情况，他就无法撤销它。深度学习模型不会给我们提供能够以抽象方式推理并概括世界的智能。它不太可能使普通的人类活动自动化。

了解现代人工智能在某些方面表现良好而在其他方面表现不佳，有助于我们理解深度学习模型的工作原理。当今的深度学习模型是纯粹的数学。它们就像一种统计方法，计算机通过使用神经网络来学习模式的分类。这类网络具有某些输入和输出。它们有点像大脑中的神经元。

深度学习模型通过使用人工神经网络，使一台或多台机器能够模拟人脑。这些网络以运行多种应用程序而闻名，例如语音识别。这些机器的现代例子包括神经语言编程和 Siri。深度学习模型已被公认为推进人工智能所需的主要研究领域之一。

##### 数据稀缺问题

然而，尽管深度学习模型很重要，但它们也有一些缺点。第一个问题是，你需要大量的数据来训练这些深度学习模型，以便它们能够逐步学习。以语音识别系统或人口统计程序为例。那些知名且擅长从世界各地收集数据的大公司拥有丰富的数据。谷歌和微软属于这一类；然而，小公司可能无法做到这一点。某些领域的数据可用性可能很稀缺。例如，医疗保健行业中用于识别多张 X 光片中肿瘤的深度学习模型可能会因为数据不足而捉襟见肘，因为世界上每个人并非都需要为了数据可用性而去拍 X 光片。

##### 它们不擅长以相同的方式解决相似但不相同的问题

毫无疑问，深度学习模型是高效的，它们也能够为特定问题制定出足够的解决方案，但一旦它们用数据训练完成，就无法解决类似的问题。这些神经网络结构专门用于特定领域。你需要重新评估这些深度学习模型，以解决与相似领域无关的问题。

##### 耗电大户

深度学习模型的另一个明显问题是它们需要大量的处理能力。高性能硬件通常是多核高性能图形处理单元。它们消耗大量电力，而且运行成本非常高。

##### 黑箱性质

深度学习模型最大的缺点之一是其黑箱特性。你不知道神经网络为何会得出特定输出。例如，当你将一张猫的图片输入神经网络，而它却将其识别为汽车时，你很难理解它是如何得出这个结论的。当某些特征对人类具有可解释性时，就更容易找出错误的原因。相比之下，决策树等算法则具有可解释性。鉴于在某些领域可解释性至关重要，这一点尤为关键。

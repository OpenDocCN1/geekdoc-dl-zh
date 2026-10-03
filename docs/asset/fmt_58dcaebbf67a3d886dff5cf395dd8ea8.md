
# 使用传统神经网络

加载必要的模块后，我们加载数据本身，并像处理经典模型那样进行缩放。接下来，我们通过使用两个隐藏层（分别有512和128个节点）来构建模型，然后调用`fit`进行训练。

`MLPClassifier`构造函数有一个新的关键字参数`solver`，设置为`lbfgs`。这是新的。*Solver*是sklearn中对优化器的称呼。如果未指定，默认为Adam。这里我将`solver`设置为使用L-BFGS算法。训练集很小，只有6400个向量，当使用SGD或Adam时，这对于传统神经网络学习任何东西来说都不够。在这些情况下，最终的测试集准确率是10%，纯属随机猜测。

标签`lbfgs`代表*有限内存BFGS*，而*BFGS*代表*Broyden–Fletcher–Goldfarb–Shanno*。众所周知，标准的机器学习优化器使用梯度，即导数的多变量版本；可以将其视为曲线上某点的斜率。仅基于梯度的优化算法被称为*一阶算法*，如第6章所述。SGD和Adam都是一阶算法。

理想情况下，优化利用了我们可能称之为*梯度的梯度*——即关于梯度本身在某点附近如何变化的信息。这是二阶导数，因此使用此信息的算法被称为*二阶*优化算法。BFGS算法就属于这一类。“有限内存”部分近似了二阶信息，使得该算法适用于高维空间，例如本例中我们处理的882维向量。因此，我们可能期望L-BFGS算法比SGD或Adam表现更好。不幸的是，我们的期望虽然正确，但并不值得夸耀；即使使用L-BFGS，我们能达到的最佳准确率也只有19.1%，这使得传统神经网络在目前测试的模型中接近垫底。

## 使用卷积神经网络

经典模型和传统神经网络都不够好。我们不应该太惊讶，但尝试它们很容易。让我们继续前进，将一维卷积神经网络应用于此数据集，看看它是否表现更好。

我们还没有处理过一维CNN。除了输入数据的结构外，唯一的区别是我们将`Conv2D`和`MaxPooling2D`的调用替换为`Conv1D`和`MaxPooling1D`的调用。

清单12-9展示了我们将尝试的第一个模型的代码。

```python
import tensorflow.keras as keras
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, Dropout, Flatten
from tensorflow.keras.layers import Conv1D, MaxPooling1D
import numpy as np

batch_size = 32
num_classes = 10
epochs = 16
nsamp = (882, 1)

x_train = np.load("../data/audio/ESC-10/esc10_raw_train_audio.npy")
y_train = np.load("../data/audio/ESC-10/esc10_raw_train_labels.npy")
x_test = np.load("../data/audio/ESC-10/esc10_raw_test_audio.npy")
y_test = np.load("../data/audio/ESC-10/esc10_raw_test_labels.npy")

x_train = (x_train.astype('float32') + 32768) / 65536
x_test = (x_test.astype('float32') + 32768) / 65536
y_train = keras.utils.to_categorical(y_train, num_classes)
y_test = keras.utils.to_categorical(y_test, num_classes)

model = Sequential()
model.add(Conv1D(32, kernel_size=3, activation='relu',
                input_shape=nsamp))
model.add(MaxPooling1D(pool_size=3))
model.add(Dropout(0.25))
model.add(Flatten())
model.add(Dense(512, activation='relu'))
model.add(Dropout(0.5))
model.add(Dense(num_classes, activation='softmax'))

model.compile(loss=keras.losses.categorical_crossentropy,
              optimizer=keras.optimizers.Adam(),
              metrics=['accuracy'])

history = model.fit(x_train, y_train,
                    batch_size=batch_size,
                    epochs=epochs,
                    verbose=1,
                    validation_data=(x_test, y_test))

score = model.evaluate(x_test, y_test, verbose=0)
print('Test accuracy:', score[1])
```

清单 12-9：Keras中的一维CNN

这个模型像之前一样加载和预处理数据集。这个架构，我们称之为*浅层*架构，有一个卷积层，包含32个滤波器，核大小为3。我们将以与尝试MNIST模型不同二维核大小相同的方式来改变这个核大小。`Conv1D`层之后是一个最大池化层，池化核大小为3。接下来是Dropout和Flatten层，然后是一个包含512个节点的Dense层，并带有dropout。最后，一个softmax层完成了整个架构。

我们将使用32的批量大小训练16个epoch。我们将保存训练历史，以便可以检查损失和验证性能随epoch的变化。我们有1600个测试样本，并使用所有这些样本来监控（但不改变）训练过程并进行性能测试。最后，我们将`Conv1D`的核大小从3变化到33，试图找到一个与训练数据配合良好的核大小。

让我们定义另外四个架构。我们将它们称为*中等*、*深层0*、*深层1*和*深层2*。在没有处理此数据的经验的情况下，尝试多种架构是合理的。目前，无法提前知道新数据集的最佳架构。我们所拥有的只是我们之前的经验。

清单12-10列出了具体的架构，用注释分隔。

```python
# 中等
model = Sequential()
model.add(Conv1D(32, kernel_size=3, activation='relu',
                input_shape=nsamp))
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(MaxPooling1D(pool_size=3))
model.add(Dropout(0.25))
model.add(Flatten())
model.add(Dense(512, activation='relu'))
model.add(Dropout(0.5))
model.add(Dense(num_classes, activation='softmax'))

# 深层0
model = Sequential()
model.add(Conv1D(32, kernel_size=3, activation='relu',
                input_shape=nsamp))
```

## 深度学习模型架构

```python
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(MaxPooling1D(pool_size=3))
model.add(Dropout(0.25))
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(MaxPooling1D(pool_size=3))
model.add(Dropout(0.25))
model.add(Flatten())
model.add(Dense(512, activation='relu'))
model.add(Dropout(0.5))
model.add(Dense(num_classes, activation='softmax'))
```

### deep1

```python
model = Sequential()
model.add(Conv1D(32, kernel_size=3, activation='relu',
                input_shape=nsamp))
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(MaxPooling1D(pool_size=3))
model.add(Dropout(0.25))
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(MaxPooling1D(pool_size=3))
model.add(Dropout(0.25))
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(MaxPooling1D(pool_size=3))
model.add(Dropout(0.25))
model.add(Flatten())
model.add(Dense(512, activation='relu'))
model.add(Dropout(0.5))
model.add(Dense(num_classes, activation='softmax'))
```

### deep2

```python
model = Sequential()
model.add(Conv1D(32, kernel_size=3, activation='relu',
                input_shape=nsamp))
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(MaxPooling1D(pool_size=3))
model.add(Dropout(0.25))
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(MaxPooling1D(pool_size=3))
model.add(Dropout(0.25))
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(Conv1D(64, kernel_size=3, activation='relu'))
model.add(MaxPooling1D(pool_size=3))
model.add(Dropout(0.25))
model.add(Flatten())
model.add(Dense(512, activation='relu'))
model.add(Dropout(0.5))
model.add(Dense(num_classes, activation='softmax'))
```

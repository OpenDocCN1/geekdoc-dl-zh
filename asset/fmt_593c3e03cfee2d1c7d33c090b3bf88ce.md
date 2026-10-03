
# 第六章 情感分析

在下面的第 40 到 45 行，我们将输入一条新的评论（一条不在 `X_train` 或 `X_test` 中的评论），以便我们查看网络输出正确情感的能力。

```python
40 review = [' It bored me.']
```

在第 40 行，我创建了一个列表（一系列字符），这是一条新评论。列表类似于数组，只是列表可以包含不同类型的元素（数字、字符等），而数组只包含一种数据类型。

```python
#vectorizing the review by the pre-fitted tokenizer instance
41 review = tokenizer.texts_to_sequences(review)
```

第 41 行将评论中的每个单词转换为一个数字。分配给每个单词的数字将根据我们之前在第 17 到 19 行创建的字典，该字典如清单 6.2 所示。请注意，根据该字典，“It” 等于 2，“bored” 等于 8，“me” 等于 25。以下命令未包含在代码中，但是，如果我们输入并运行代码：`print(review)` 在第 41 行之后，我们的输出将是 `[[2, 8, 25]]`。分配给每个单词的数字将根据我们之前在第 17 到 19 行创建的字典，因为分词器对象是在这些行定义的。

分词器对象的 `texts_to_sequences` 函数将列表中名为“review”的每个单词转换为一个整数。所以它基本上获取“review”中的每个单词，并用第 19 行 `word_index` 字典中对应的整数替换它。

```python
#padding the list to have exactly the same shape as embedded
#layer input
42 review = pad_sequences(review, maxlen=10,
    dtype='int32', value=0)
```

我们在第 24 行创建了一个模型，它接受一个 `input_length = X.shape[1]` 的数组。这意味着数组长度是 `X` 数组的列数。你可以数一下清单 6.4 中的列数。你会注意到 `X` 数组有十列。因此，我们需要确保任何作为输入输入到我们神经网络的评论都是一个长度为 10 的列表。回想一下，keras 库中的填充函数就是做这个的。`pad_sequences` 作为参数，接受评论（此时是一个数字列表 `[[2, 8, 25]]`）并在开头放置零（默认情况下，但我们也可以指定在末尾）。如果我们在第 42 行之后运行 `print(review)`，我们将收到以下输出：`[[ 0 0 0 0 0 0 0 2 8 25]]`。注意列表的开头是如何用零“填充”的，足以使列表中总共有十个条目。记住，我们需要列表中有十个条目的原因是因为在第 24 行我们指定了我们神经网络第一层的输入大小是 `X.shape[1]`，即 `X` 包含的列数，也就是 10。这就是为什么在第 42 行的括号中我们指定 `maxlen=10`。用于填充的输出类型指定为 `dtype='int32'`，这意味着一个具有 32 位内存的整数，这是默认值。括号中的最后一个参数 `value=0` 代表用于填充列表的值。我们想使用零而不是其他任何数字，因为我们不想影响预测的确定。使用任何其他数字都会影响评论预测过程。例如，如果我们使用 `value=8`，意味着用一堆 8 来填充列表，这将使评论偏向负面，因为数字 8 代表单词“bored”，正如你在清单 6.2 中看到的。

```python
43 sentiment = model.predict(review,batch_size=1,
verbose = 2)[0]
```

在第 43 行，我们使用模型的 `predict` 函数创建一个包含两个数字的数组，并将该数组称为“sentiment”。我们将我们的新评论（它是一个包含 10 个数字的列表形式）插入到 `predict` 函数中。

通过使用 `predict` 函数，我们基本上是将列表 `[[ 0 0 0 0 0 0 0 2 8 25]]` 的所有十个数字输入到我们的神经网络中。在它经过每个节点/神经元内的所有激活函数，并且数值乘以网络中的不同权重后，网络输出一个包含两个数字的数组。这个名为“sentiment”的数组的第一个数字是评论为负面的概率，第二个数字是评论为正面的概率。你可以通过输入并运行代码来查看这个数组的样子：在运行整个程序直到第 43 行后输入 `print(sentiment)`。回想一下我们之前提到的 Spyder IDE 有一个特殊功能，你可以高亮代码块并从“运行”菜单中选择“运行选择或当前行”。对第 1 到 43 行执行此操作。然后输入：`print(sentiment)`，高亮它并从“运行”菜单中选择“运行选择或当前行”。Jupyter Notebook 也有类似的功能，我之前解释过。你将看到以下输出：`[0.6836481 0.31635183]`。这告诉我们，评论 `[' It bored me.']` 有 68% 的概率是负面评论，31% 的概率是正面评论。我们都知道这绝对是一条负面评论，但是，记住我们正在训练我们的计算机来确定它是什么类型的评论。这并不总是一门精确的科学，特别是当你刚开始创建神经网络时。我们可以看到我们的神经网络并不完美。如果它是完美的，我们将看到以下输出：`[1 0]`。这意味着评论 `[' It bored me.']` 有 100% 的概率是负面评论，0% 的概率是正面评论。我们可以做很多事情来改进我们的神经网络，以便更好地预测情感。我在文本末尾的附录 A 中解释了它们。

你可能会问，为什么 `predict` 函数输出一个包含两个数字的数组？回想下面的第 27 行：

```python
27 model.add(Dense(2,activation='softmax'))
```

第 27 行添加了一个具有两个神经元的密集层。“2”（作为第一个参数）告诉了我们这一点。第二个参数指定激活函数是 `softmax` 激活函数。回想一下，激活函数被添加到神经网络中是为了帮助网络从输入数据中学习。softmax 激活函数用于输出层以输出概率分布。第 27 行是我们神经网络模型的最后一层。这是输出层。所以本质上，第 27 行告诉我们，在输入一条评论后，神经网络将输出两个数字，代表两个概率。正如我们之前所说，第一个数字是评论为负面的概率，第二个数字是评论为正面的概率。记住，网络是这样设置的，因为我们使用我们的 `Y` 数组训练了网络，该数组是一个二维数组（它有 19 行和 2 列）。这个二维数组包含“虚拟”变量（1 和 0）。观察清单 6.5 看看这是什么样子。用这个 `Y` 数组训练网络后，我们的网络不一定给我们一个 1 和一个 0 作为输出。它将输出两个概率分布。概率分布最高的地方将是网络对我们输入的评论类型（正面或负面）的估计。例如，我们之前提到，如果我们运行 `print(sentiment)` 函数，我们将看到以下输出：`[0.6836481 0.31635183]`，这告诉我们评论为负面的概率更大，因为在名为“sentiment”的数组的第一个位置有 68%。

我们可能不想只显示两个概率分布。也许我们希望在我们的程序中有更“用户友好”的输出。我们可以编写一些代码，输出两个句子中的一个。要么：“这是一条负面评论”，要么“这是一条正面评论”，这取决于 sentiment 数组中最高概率分布的位置。我们可以通过下一页第 44 行的以下代码来实现这一点。注意第 44 行由四行代码组成。我称这四行代码为“第 44 行”，因为所有四行都是连接的。`np.argmax(sentiment)` 代表我们 sentiment 数组中的最大数字。对于之前提到的输出 `[0.6836481 0.31635183]`，这将是 .6836481。这是我们数组中最大的数字，因为它大于 .31635183。numpy 函数 `argmax` 找到名为“sentiment”的数组中的最大数字，将数组作为参数放入括号中，并返回其索引。第 44 行的意思是，如果 sentiment 数组中的最大数字在“0”索引处，则打印“这是一条负面评论。”索引 0 是 sentiment 数组中的第一个位置。索引 1 是数组中的第二个位置。对于我们输入的评论：“It bored me”，你会记得我们收到了以下 sentiment 数组作为输出：`[0.6836481 0.31635183]`。sentiment 数组中的最大数字在“0”索引处吗？是的，因为 .6836481 大于 .31635183，并且它在零索引处（第一个位置）。记住，数组总是从零开始作为第一个索引，而不是“一”。

第44行的其余部分有一个`elif`语句。elif是“else if”的缩写。它允许我们检查多个表达式。因此，如果情感数组中的最大值不在“0”索引处，那么“elif”语句就会生效，如果情感数组中的最大值在“1”索引处（第二位），代码将打印“这是一条正面评论。”注意，“==”运算符用于表示索引。它由两个等号组成。也就是说，“==”运算符比较两个对象的值或相等性。第44行的第一部分实际上是在说，如果数组中最大值的`index`是零，则打印“这是一条负面评论。”所以第44行的第一部分是在将数组中最大值的`index`与零进行比较。跟踪第44行的含义可能很繁琐。然而，如果你像其他章节一样多次阅读解释，你会发现你对代码的理解会大大提高。此外，在阅读解释时，手头有一份代码副本非常有帮助。注意`elif`语句没有缩进，并且与`if`语句处于同一边距。如果`elif`语句像`if`语句下的print语句那样缩进，你将收到以下错误：**SyntaxError**：无效语法。这是因为通过将elif语句缩进在`if`语句下，你是在告诉程序仅在“if np.argmax(sentiment) == 0”时考虑elif语句，而我们不希望这样。此外，python认为这不是正确的`syntax`，它将生成上述错误。你需要记住，python编码依赖缩进来控制其结构，而其他编程语言如C、C++、Perl和Java使用花括号。

```python
44 if(np.argmax(sentiment) == 0):
    print("This is a negative review.")

elif (np.argmax(sentiment) == 1):
    print("This is a positive review.")
```

# 第七章 语音/音频识别与分类

神经网络可用于识别人类语音，并对语音或声音进行分类。例如，我们可以构建一个神经网络来识别语音，从而允许个人进入计算机网络或系统。人工智能和语音/音频识别的应用似乎无穷无尽，例如通过语音识别实现计算机安全、利用音频分类进行野生动物研究、音乐分类，甚至利用犯罪现场捕获的音频来打击犯罪。

本章创建的项目将尝试识别和分类两个人的语音。该项目可以轻松扩展到超过两个人；但为了简单起见，我们将保持为两个人。

我们将为此项目使用卷积神经网络。我们将使用一种称为频谱图的图形来表示音频文件。我们选择CNN用于此项目的原因是，它们可以区分不同的频谱图模式。CNN能够获取并识别在不同图形（或我们这里的频谱图）上显示的跨时间和频率的模式。即使音频被外部噪声掩盖，它们也能做到这一点。我们将在项目中用少量数据训练网络，但当你编写自己的原创代码时，不要让这限制你。我们保持数据量较小，以便训练网络所需的时间较少。由于我们使用少量数据（少量音频文件），模型的准确性不会是最佳的。如果你用更多的音频文件训练模型，准确性将会提高。

该程序将使用来自两个文件夹的音频文件进行训练。第一个文件夹将保存一个名为Eva的人的音频文件。每个音频文件将包含该人说出不同单词或词语的语音录音。第二个文件夹将包含另一个名为Joe的人的音频文件。每个音频文件将包含这第二个人说出不同单词或词语的语音录音。换句话说，每个文件夹将包含两个人中一个人的音频文件。如果一个人的音调比另一个人高，CNN将更有效。网络将能够区分一个人的语音和另一个人的语音。在此基础上，你可以扩展代码，创建一个在识别特定个人语音后访问某些软件的程序。随着你对Python和编程知识的增加，你可以修改和增强代码以创建众多应用。

快速通读以下完整代码，然后仔细阅读随后对每行代码的描述。我使用了Spyder IDE。我还使用了Jupyter Notebook来运行代码。你可以使用任何基于计算机（非云）的IDE来运行以下代码，因为我们将访问保存在你计算机上的文件。如果你使用基于云的Google Colab，你需要将文件上传到你的远程Google云端硬盘（参见本书末尾的附录B）。

```python
from keras.layers import Activation, Dense, Dropout,
Conv2D,Flatten, MaxPooling2D
from keras.models import Sequential
import librosa
import librosa.display
import numpy as np
import random
```

```python
##### 一个用于存储我们将用于测试和
##### 训练模型的数据的列表

D = []
```

```python
##### 用音频矩阵和对应的数字（1代表Eva，2代表Joe）
##### 填充名为D的列表

for x in range(40):

    y, sr = librosa.load('C:/audio files/folderEva/' +\
    str(x)+'.wav', duration=2.95)

    ps = librosa.feature.melspectrogram(y=y, sr=sr)

    if ps.shape != (128, 128): continue
    D.append( (ps, 1) )
```

```python
for x in range(40):

    y, sr = librosa.load('C:/audio files/folderJoe/' +\
    str(x)+'.wav', duration=2.95)

    ps = librosa.feature.melspectrogram(y=y, sr=sr)
    if ps.shape != (128, 128): continue
    D.append( (ps, 2) )
```

```python
random.shuffle(D)
```

```python
train = D[:40]
test = D[40:]
x_train, y_train = zip(*train)
x_test, y_test = zip(*test)
```

```python
print(y_train)
print(y_test)
print(x_train)
print(x_test)
```

```python
##### 我们需要为CNN输入重塑数据，以便将其输入到
##### 模型中

x_train = np.array([x.reshape( (128, 128, 1) ) for x in
x_train])
x_test = np.array([x.reshape( (128, 128, 1) ) for x in
x_test])
```

```python
y_train = np.array(y_train)
y_test = np.array(y_test)
```

```python
model = Sequential()
input_shape=(128, 128, 1)
model.add(Conv2D(30, (5, 5), strides=(1, 1),
input_shape=input_shape))
model.add(MaxPooling2D((2, 1), strides=(1, 1)))
model.add(Activation('relu'))
```

```python
model.add(Conv2D(50, (5, 5), padding="valid"))
model.add(MaxPooling2D((2, 1), strides=(1, 1)))
model.add(Activation('relu'))
```

```python
model.add(Conv2D(50, (2, 2), padding="valid"))
model.add(Activation('relu'))

model.add(Flatten())
model.add(Dropout(rate=0.2))

model.add(Dense(80))
model.add(Activation('relu'))
model.add(Dropout(rate=0.5))

model.add(Dense(1))
model.add(Activation('softmax'))
model.compile(
    optimizer="Adam",
    loss="categorical_crossentropy",
    metrics=['accuracy'])
model.fit(
    x=x_train,
    y=y_train,
    epochs=10,
    batch_size=5,
    validation_data= (x_test, y_test))

score = model.evaluate(
    x=x_test,
    y=y_test)

print('Test loss:', score[0])
print('Test accuracy:', score[1])
```

```python
#使用预测函数，看看在我们输入一个全新的
##### Eva语音样本的频谱图矩阵后，网络是否会输出
##### 一个“1”

y, sr = librosa.load('C:/audio files/New_Eva.wav',
    duration=2.97)

ps = librosa.feature.melspectrogram(y=y, sr=sr)

ps = np.array([ps.reshape( (128, 128, 1) )])

voice_pred=model.predict(ps, verbose = 0)
print (voice_pred)
```

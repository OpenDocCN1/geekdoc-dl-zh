
你会注意到`x_train`的形状是`(10, 190, 150, 3)`，这意味着数组中有10张图像。每张图像高190像素，宽150像素，并且由于我们处理的是彩色图像（RGB），每张图像有3个通道。记住，`x_train`中只有图像。`y_train`中是1和0。当我们运行第30行时，应该得到`(10,)`，这意味着名为`y_train`的数组中有十个数字。每个数字是1或0，取决于`x_train`数组中对应索引的图像是什么。

现在我们已经将所有训练数据和测试数据放入numpy数组中，我们可以创建CNN模型，使用`x_train`和`y_train`训练模型，并使用`x_test`和`y_test`评估模型。回想一下我们在本章开头的讨论，图像中的每个像素都有一个特定的值，正是这些值训练CNN识别特定物品的图像。

```
#Build the model

31 CNN_model = models.Sequential()

32 CNN_model.add(layers.Conv2D(50, (2, 2), activation='relu', input_shape=(190,150,3)))

33 CNN_model.add(layers.MaxPooling2D((3, 3)))

34 CNN_model.add(layers.Flatten())

35 CNN_model.add(layers.Dense(50, activation='relu'))

36 CNN_model.add(layers.Dropout(.1))
```

```
#The last layer has two neurons since one is for 0 or airplane
#and the other is for 1 or automobile. The network will output
#two values later on when we use the "predict" function. These
#values function as probabilities. So the neuron with the highest
#probability value will be our prediction, either the first
#neuron or 0 (which corresponds to airplane) or the second neuron
##### or 1 (which corresponds to auto)

37 CNN_model.add(layers.Dense(2, activation='softmax'))

38 optimizer = tf.optimizers.Adam(learning_rate = .005)
39 CNN_model.compile(optimizer=optimizer,
                    loss=tf.keras.losses.SparseCategoricalCrossentropy
                    (from_logits=False),metrics=['accuracy'])

#train the model and evaluate the model using the test set
40 history = CNN_model.fit(x_test, y_test,
                          epochs=5,validation_data=(x_test, y_test))
```

上面的第31到38行与我在本章开头展示的先前CNN示例中使用的行相同，因此我将不再解释它们。然而，有两个不同之处。第一个在第32行。这里CNN的输入形状是`(190,150,3)`。这些数字告诉我们，输入到网络中的图像（位于`x_train`和`x_test`中）高度为190像素，宽度为150像素，并且由于每张都是彩色图像，每张图像有3个通道：红色、绿色、蓝色。另一个不同之处是，在第37行，输出层有两个神经元，一个用于标记为零的飞机图像，另一个神经元用于标记为数字一的汽车图像。我们网络的输出将是一个概率数组。概率最高的索引将是我们的预测。例如，如果我们输入一张图像到网络后，输出是`(20%, 75%)`，这意味着我们的预测/分类是该图像是汽车，因为第二个索引（索引1）的概率更高，为75%。对应飞机的第一个索引（索引0）概率较低，为20%。

回想一下我们在本章展示的第一个程序中，输出层有十个神经元，因为有10种不同类型的图像。在我们的示例中，只有两种不同类型的图像（飞机和汽车），因此输出层只有2个神经元，对应于输出数组中的两个位置：索引0的位置和索引1的位置。

第39和40行与我们在本章前面构建的第一个CNN模型中使用的行类似。请参考它们以获取解释。第40行基本上是使用`x_train`和`y_train`训练我们的CNN，并使用`x_test`和`y_test`评估它。

我们可以使用第41到45行来预测或分类我们输入到网络中的单张图像。

```
#Predict the classification of one image, the 8th image since we
#begin at index 0. So from 0 to 7, makes image 7 the 8th image

41 output = CNN_model.predict(x_train)

42 prediction = np.argmax(output[7])

43 print(prediction)
```

第41行将使用`predict`函数对`x_train`数组中的每张图像进行分类，并将每个分类放入名为`output`的数组中。记住，每个分类将显示为两个数字。第一个位置的数字是图像是飞机的概率，第二个位置的数字是图像是汽车的概率。概率最高的位置将是我们的预测。你可以通过运行以下代码来验证`output`的样子：`print(output)`。当我运行这段代码（在运行所有其他代码之后），我得到了以下输出：

```
tf.Tensor(
[[1. 0.]
 [1. 0.]
 [1. 0.]
 [1. 0.]
 [0. 1.]
 [0. 1.]
 [1. 0.]
 [0. 1.]
 [1. 0.]
 [0. 1.]], shape=(10, 2), dtype=float32)
```

这显示了`x_train`数组中十张图像的每一对"预测"。你可以看到，在第一对中，"1"表示图像是飞机的概率为100%，因为"1"在第一个位置（索引0）。从上往下数第五对在第二个位置（索引1）显示为1（或100%），这意味着第5张图像是汽车的概率为100%。

在第42行，我们选择第8张图像。我们使用7来指代第8张图像，因为我们从索引0开始。因此，从0到7，使得图像#7成为第8张图像。第42行使用了numpy的`argmax`函数。这个函数将返回数字最大的索引。看看我们之前显示的输出。注意，对于我的图像，第八对是`(0,1)`。当我们对这对应用`argmax`函数时，它将返回包含最大值的索引。在这种情况下，那对中的最大值是"1"，它位于索引号1。索引0表示这对中的第一个数字，即零。因此，对于第八对，具有最高值的索引是"1"。所以第42行会将"1"放入名为`prediction`的变量中。

第43行将打印这个预测。也就是说，它将打印数字"1"。然而，这不太友好。让我们看看是否可以编写一些代码来实际告诉我们图像是飞机还是汽车。这就是我们在第44和45行所做的。第44行指示计算机打印："The image is a picture of an airplane,"（图像是飞机的图片），如果名为`prediction`的变量值为0。第45行使计算机打印："The image is a picture of an automobile,"（图像是汽车的图片），如果`prediction`的值为1。注意，在两行中都使用了"=="来表示"等于"。在第45行使用了`elif`，意思是"否则如果"。

```
44 if prediction == 0:
    print ('The image is a picture of an airplane.')
```

## 第六章

### 自然语言处理与深度学习

自然语言处理（NLP）是人工智能/深度学习的一个分支，其目标是让计算机理解、解释、分类或预测人类语言。NLP 还有其他功能。但它们都归结为让计算机在处理输入的语言后提供某种类型的输出。这种语言可以是英语，也可以是任何其他语言。然而，许多与 NLP 相关的库都是为英语设计的。

NLP 不一定必须涉及深度学习或神经网络。NLP 可以通过机器学习和其他计算机编程方法来实现。在本章中，我们将讨论使用深度学习和神经网络的 NLP。特别是，我们将使用 LSTM，这在前面关于 RNN 的章节中已经讨论过。

本章的代码将构建一个神经网络应用程序，该程序将接受用英语书写的书评作为输入，分析和处理文本，并将评论分类为负面评论或正面评论。

对于本课程，你应该使用一个 Python 集成开发环境（IDE），例如 Spyder 或你计算机上的其他 IDE。不要使用 Google Colab 或任何位于外部服务器上的 IDE。原因是，你需要一套与本章所示不同的代码来上传我们将用于该应用程序的 CSV 文件（有关将文件上传到 Google Colab，请参见附录 B）。

在 IDE 中输入代码之前，你需要创建一个所谓的 CSV 文件或逗号分隔值文件。最简单的方法是在 Microsoft Excel 中创建一个 DataFrame。你应该使用我在下面图 6.1 中显示的相同数据。然后，在你完成练习并成功运行程序之后，如果你愿意，可以更改数据，或者使用来自亚马逊等供应商网站上任何产品评论的真实数据。打开一个空白的 Excel 表格，并完全按照你在下面图 6.1 中看到的方式输入数据和标题。

#### 图 6.1

| date | name | sentiment | text |
|---|---|---|---|
| 10/1/2020 | Bob | Neutral | It was ok. Few good parts. |
| 10/20/2020 | Jeff | Negative | I was bored to tears. I could not read anymore. |
| 12/3/2020 | Mary | Negative | The book was bad. I was really bored. |
| 12/4/2020 | Julio | Negative | One of the worst books I ever read. |
| 12/5/2020 | Kareem | Neutral | Nothing really exciting. |
| 12/16/2020 | Ania | Positive | I loved it ! |
| 12/17/2020 | Conner | Negative | # I hated it. |
| 1/8/2021 | Bill | Negative | Really bad. |
| 1/9/2021 | Jack | Negative | A real disappointment. |
| 1/10/2021 | William | Negative | It bored me. |
| 1/13/2021 | Steve | Positive | I liked it a lot ! |
| 1/18/2021 | Maria | Negative | The worst. |
| 2/15/2021 | Betty | Positive | I enjoyed it. I loved it ! |
| 6/16/2021 | Jackie | Positive | Excellent ! |
| 7/19/2021 | Alex | Negative | Boring. |
| 8/20/2021 | Hulugu | Positive | I loved it so much ! |
| 9/27/2021 | Geoffrey | Negative | The absolute worst book I ever read. |
| 10/22/2021 | Tammy | Positive | A real thrill. Loved it. |
| 11/28/2021 | Latisha | Negative | A waste of money. |
| 12/21/2021 | Sammy | Positive | Please write more books ! |
| 12/25/2021 | Jim | Positive | One of the best books I've read. |

#### 图 6.2 Excel 中 CSV 文件的实际图像

![](img/8164a0c4afbd9b42ecbe8383497511c3_176_0.png)

图 6.2 显示了实际 Excel 文件的图像。图 6.1 是为了清晰起见而展示的，以便准确输入标题和文本。请注意，标题是小写的。请务必准确输入你在图中看到的文本。在你确保你的 Excel 表格准确反映了图 6.1 和图 6.2 中的内容后，将文件保存为"book reviews"。"book"和"reviews"之间留一个空格。在"另存为类型"字段中选择"CSV（逗号分隔）"。导航到你的 C 盘，并将文件保存到名为"AI"的文件夹中。你必须严格遵循这些说明，这一点非常重要，因为代码将完全按照我在这里描述的方式引用该文件及其位置。

CSV 或逗号分隔值文件就是如此。它是一个数据用逗号分隔的文件。如果你转到 C 盘中新创建的"AI"文件夹，右键单击你刚刚保存的名为"book reviews"的文件，选择"打开方式"，然后选择"记事本"，你将看到图 6.3。

#### 图 6.3

```
date,name,sentiment,text
10/1/2020,Bob,Neutral,It was ok. Few good parts.
10/20/2020,Jeff,Negative,I was bored to tears. I could not read anymore.
12/3/2020,Mary,Negative,The book was bad. I was really bored.
12/4/2020,Julio,Negative,One of the worst books I ever read.
12/5/2020,Kareem,Neutral,Nothing really exciting.
12/16/2020,Ania,Positive,I loved it !
12/17/2020,Conner,Negative,# I hated it.
1/8/2021,Bill,Negative,Really bad.
1/9/2021,Jack,Negative,A real disappointment.
1/10/2021,William,Negative,It bored me.
1/13/2021,Steve,Positive,I liked it a lot !
```

```python
45 elif prediction == 1:
    print('The image is a picture of an automobile.')
```

在第 44 和 45 行运行代码后，我的 CNN 预测该图像是一辆汽车。当然，你的结果可能不同，因为你加载的是自己的图像，并且当你在第 20 行使用`shuffle`函数时，它们的混合方式可能不同。

最后，让我们打印出第八张图像的图片，看看 CNN 的预测/分类是否正确。我们使用第 46 和 47 行的代码来完成此操作。第 46 行的代码可能足以使用从`pyplot`模块访问并应用于`x_train`数组中第 8 张图像的`imshow`函数来显示图像。但是，某些 IDE 可能需要第 47 行才能显示图像。我使用 Jupyter Notebook 运行此代码，我不需要第 47 行。当我运行它时，我收到了一张汽车的图像。因此，我的 CNN 正确预测或分类了该图像。但是，请记住，由于用于训练模型的图像不多，它很可能不是一个好的模型。你需要使用数百张甚至数千张图像来正确训练模型。

```python
#show the image to see if you classified it correctly
46 pyplot.imshow(x_train[7])
47 pyplot.show()
```

最后，请记住关于此处呈现的代码的一个注意事项。我们可以用以下内容替换第 37 行：

```python
37 CNN_model.add(layers.Dense(1, activation='sigmoid'))
```

这将在输出层保留一个神经元，并输出一个数字，0 表示飞机，1 表示汽车。所示的`sigmoid`激活函数是合适的，因为它将使输出在 0 到 1 的范围内。

我们还需要用以下修订后的第 39 行替换我们原来的第 39 行：

```python
39 CNN_model.compile(optimizer='adam',
    loss=tf.keras.losses.binary_crossentropy,
    metrics=['accuracy'])
```

我们需要使用我们修订后的第 39 行中所示的`binary_crossentropy`损失函数，因为它是为二元（0 或 1）分类应用而设计的。

我们不需要`argmax`函数，因为我们输出的是一个数字 1 或 0，因此第 41、42 和 43 行将如下所示：

```python
41 output = CNN_model(x_train)
42 prediction = output[7]
43 print(prediction)
```

原来的第 44 和 45 行仍然适用：

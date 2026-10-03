
`fig, ax = plt.subplots(figsize=(20,10))`

```
# plot
all_plot = sns.barplot(x=pd_files_dict.index,
    y = pd_files_dict.values, ax=ax, palette = "Set2")
plt.xticks(rotation = 90)
plt.show()
```

```
# [('ENTY', 1250), ('HUM', 1223), ('ABBR', 1162),
#  ('LOC', 896), ('NUM', 835), ('DESC', 86)]
```

虽然这段代码以文本输出的形式打印出每个类别的文本数量，但将总数显示为条形图也非常有帮助。我们可以使用图形库来创建此图表：

![图14.1 – TREC数据中的粗粒度类别计数](img/10b3d9354e73ea80e65217f606b07a92_279_0.png)

如图14.1所示，`DESC`类别比其他类别小得多，该类别可能会出现准确性问题。有办法解决这种情况，这是本章的主要主题之一，但目前，在我们看到这确实导致问题之前，我们不会做任何更改。

### 进行初始评估

完成此初始探索后，我们将尝试为数据训练一个或多个初始模型，并使用我们在第13章中学到的一些技术来评估它们。

对于这次探索，我们将使用第13章中介绍的基于BERT的训练过程，因此我们不会在这里重复。然而，由于我们现在处理的是一个分类问题（六个类别），而不是一个二元分类问题（两个类别），模型需要进行一些更改，值得指出这些更改。我们可以在以下代码中看到新的模型定义：

```python
def build_classifier_model():
    text_input = tf.keras.layers.Input(shape=(),
                                       dtype=tf.string, name='text')
    preprocessing_layer = hub.KerasLayer(
        tfhub_handle_preprocess, name='preprocessing')
    encoder_inputs = preprocessing_layer(text_input)
    encoder = hub.KerasLayer(tfhub_handle_encoder,
```

### 检查弱类别

模型定义中针对分类任务需要进行的两处修改位于最终层：该层有六个输出，对应六个类别，并使用`softmax`激活函数，这与我们用于二元问题的`sigmoid`激活函数不同。

针对分类数据所需的其他修改体现在损失函数和评估指标上，如下代码所示：

```
loss="sparse_categorical_crossentropy"
metrics = tf.metrics.CategoricalAccuracy()
```

此处，我们将定义分类损失和评估指标函数。虽然还有其他可用的评估指标，但这里我们只关注准确率。

训练完模型后，如同我们在*第13章*中所做的那样，可以查看最终得分。如果模型未能达到使用所选评估指标的应用程序的整体性能预期，你可以尝试不同的超参数设置，或者尝试其他模型。这正是我们在*第13章*中遵循的流程，当时我们比较了三个不同模型在电影评论数据上的性能。

请记住，更大的模型可能具有更好的性能，你可以尝试增加模型的规模。这种策略存在一个限制——在某个点上，更大的模型会变得非常缓慢且笨重。你可能还会发现，随着模型越来越大，其带来的收益会变小，性能趋于平稳。这可能意味着增加模型规模并不能解决问题。

探索不同的超参数设置有许多可能性。总体而言，这是一个巨大的搜索空间，无法被完全探索，但有一些启发式方法可以帮助你找到可能改善结果的设置。观察损失和准确率随训练周期变化的训练历史图表，应该能让你很好地判断额外的训练周期是否可能有益。还可以探索不同的批处理大小、学习率、优化器和`dropout`层。

诊断系统性能的另一个策略是查看数据本身。

我们可以进行的一项初步评估是更细致地检查弱类别，通过查看数据集中大量项目的分类概率。我们将在下一节中探讨这一点。

某类项目的低概率表明系统无法以高置信度对项目进行分类，并且很可能出错。为了检查这一点，我们可以使用模型预测数据子集的分类，并查看平均得分，如下代码所示：

```
import matplotlib.pyplot as plt
import seaborn as sns

scores = [[], [], [], [], [], []]

for text_batch, label_batch in train_ds.take(100):
    for i in range(160):
        text_to_classify = [text_batch.numpy()[i]]
        prediction = classifier_model.predict(
            text_to_classify)
        classification = np.max(prediction)
        max_index = np.argmax(prediction)
        scores[max_index].append(classification)

averages = []
for i in range(len(scores)):
    print(len(scores[i]))
    averages.append(np.average(scores[i]))
print(averages)
```

这段代码遍历TREC训练数据的一个子集，预测每个项目的类别，将预测的类别保存在`classification`变量中，然后将其添加到对应预测类别的`scores`列表中。

代码的最后一步是遍历`scores`列表，并打印每个类别的长度和平均得分。结果显示在*表14.1*中：

| 类别 | 项目数量 | 平均得分 |
| :--- | :--- | :--- |
| ABBR | 792 | 0.9070532 |
| DESC | 39 | 0.8191106 |
| HUM | 794 | 0.8899161 |
| ENTY | 767 | 0.9638871 |
| LOC | 584 | 0.9767452 |
| NUM | 544 | 0.9651737 |

表14.1 – 每个类别的项目数量和平均得分

从*表14.1*可以看出，各类别的项目数量和平均预测概率差异很大。正如你从*图14.1*中的计数所回忆的那样，我们已经对`DESC`类别感到担忧，因为它相对于其他类别来说太小了。我们可以通过以下代码查看每个类别中各个项目的预测分类，来进一步研究这一点：

```
def make_histogram(score_data, class_name):
    sns.histplot(score_data, bins = 100)
    plt.xlabel("probability score")
    plt.title(class_name)
    plt.show()

for i in range(len(scores)):
    make_histogram(scores[i], class_names[i])
```

让我们看看`DESC`和`LOC`类别的直方图，它们处于平均得分范围的两端。`LOC`类别如*图14.2*所示：

![](img/10b3d9354e73ea80e65217f606b07a92_282_0.png)

从*图14.2*中我们可以看到，不仅平均概率非常高（我们在*表14.1*中也看到了这一点），而且`LOC`类别中低于`0.9`的概率也非常少。这个类别在部署的应用程序中很可能非常准确。

表现出*图14.2*中模式的类别还有第二个不太明显的优势。在部署的交互式应用程序中，我们不希望系统给出它不太确定的答案给用户。这是因为这些答案更可能是错误的，从而误导用户。因此，开发者应该定义一个*阈值*概率分数，答案必须超过这个阈值，系统才会将其提供给用户。

如果概率低于阈值，系统应该回复用户它不知道答案。阈值的值必须由开发者根据向用户提供错误答案的风险与过于频繁地说*我不知道*而惹恼用户的风险之间的权衡来设定。在*图14.2*中，我们可以看到，如果我们将阈值设置为`0.9`，系统将不必经常说*我不知道*，这将提高用户对系统的满意度。

让我们将*图14.2*与`DESC`类别的直方图进行对比，如*图14.3*所示：

![](img/10b3d9354e73ea80e65217f606b07a92_283_0.png)

图14.3 – DESC类别的概率分数分布

*图14.3*显示了许多低于`0.9`的概率分数，如果我们把*不知道*的阈值设置为`0.9`，那么*不知道*的回答将会非常频繁。正如你从*图14.1*所回忆的，这个类别也比其他类别小得多，这可能是导致这些低分的原因。显然，`DESC`类别在部署时会存在问题。

混淆矩阵，例如我们在*第13章*中回顾过的那个，也可以帮助检测表现不佳的类别。我们可以使用以下代码为TREC数据生成混淆矩阵：

```
y_pred = classifier_model.predict(x_test)
y_pred = np.where(y_pred > .5, 1, 0)
print(y_pred)
print(y_test)

predicted_classes = []
for i in range(len(y_pred)):
    max_index = np.argmax(y_pred[i])
    predicted_classes.append(max_index)

# View the results as a confusion matrix
from sklearn.metrics import confusion_matrix,ConfusionMatrixDisplay,f1_score,classification_report
conf_matrix = confusion_matrix(y_test,predicted_classes,
    normalize=None)
```

这段代码从测试数据生成预测类别（由`predicted_classes`变量表示），并将其与真实类别（由`y_test`变量表示）进行比较。我们可以使用scikit-learn的`confusion_matrix`函数来显示混淆矩阵，如下所示：

```
# Displaying the confusion matrix
import matplotlib.pyplot as plt
plt.rcParams.update({'font.size': 12})
disp = ConfusionMatrixDisplay(confusion_matrix =
    conf_matrix, display_labels = class_names)
print(class_names)
disp.plot(xticks_rotation=75,cmap=plt.cm.Blues)
plt.show()
```

我们可以在图14.4中看到生成的混淆矩阵。混淆矩阵告诉我们每个类别被预测为每个其他类别（包括自身）的频率：

![](img/10b3d9354e73ea80e65217f606b07a92_284_0.png)

正确的预测结果位于主对角线上。例如，`ABBR`被正确预测了137次。我们还可以看到每个类别的预测错误。最常见的错误是将`ENTY`错误分类为`ABBR`，共发生11次。在这个特定示例中，我们没有看到太多证据表明特定类别之间容易相互混淆，尽管`ENTY`确实有与`ABBR`混淆的倾向。

最后，我们可以查看分类报告，了解每个类别的`精确率`、`召回率`和`F1`分数，以及整个测试集的总体平均值。分类报告中`DESC`和`ENTY`的召回率分数低于其他召回率分数，这反映了一个事实：这些类别中的一些项目被错误地识别为`ABBR`：

```
print(classification_report(y_test, predicted_classes, target_names = class_names))

['ABBR', 'DESC', 'ENTY', 'HUM', 'LOC', 'NUM']
              precision    recall  f1-score   support

        ABBR      0.90      0.99      0.94       138
        DESC      1.00      0.78      0.88         9
        ENTY      0.97      0.80      0.88        94
         HUM      0.97      0.97      0.97        65
         LOC      0.96      0.98      0.97       113
         NUM      0.94      0.96      0.95        81

    accuracy                          0.94       500
   macro avg      0.96      0.91      0.93       500
weighted avg      0.94      0.94      0.94       500
```

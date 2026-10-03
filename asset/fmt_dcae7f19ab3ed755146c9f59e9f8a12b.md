
```py
# encode the labels, converting them from strings to integers
le = LabelEncoder()
labels = le.fit_transform(labels)

# partition the data into training and testing splits, using 75%
# of the data for training and the remaining 25% for testing
print("[INFO] constructing training/testing split...")
(trainData, testData, trainLabels, testLabels) = train_test_split(
	np.array(data), labels, test_size=0.25, random_state=42)

# train a Stochastic Gradient Descent classifier using a softmax
# loss function and 10 epochs
model = SGDClassifier(loss="log", random_state=967, n_iter=10)
model.fit(trainData, trainLabels)

# evaluate the classifier
print("[INFO] evaluating classifier...")
predictions = model.predict(testData)
print(classification_report(testLabels, predictions,
	target_names=le.classes_))
```

我们还使用`log`损失函数（第 75 行和第 76 行）来训练我们的`SGDClassifier`。使用`log`损失函数确保我们将在测试时获得每个类标签的*概率估计值*。

第 79-82 行然后为我们的分类器显示一个格式良好的准确性报告。

为了检查一些实际的*概率*，让我们循环几个随机抽样的训练示例，并检查分类器返回的输出概率：

```py
# to demonstrate that our classifier actually "learned" from
# our training data, randomly sample a few training images
idxs = np.random.choice(np.arange(0, len(trainData)), size=(5,))

# loop over the training indexes
for i in idxs:
	# predict class probabilities based on the extracted color
	# histogram
	hist = trainData[i].reshape(1, -1)
	(catProb, dogProb) = model.predict_proba(hist)[0]

	# show the predicted probabilities along with the actual
	# class label
	print("cat={:.1f}%, dog={:.1f}%, actual={}".format(catProb * 100,
		dogProb * 100, le.inverse_transform(trainLabels[i])))
```

**注意：** 我从*训练数据*而不是*测试数据*中随机抽样，以证明每个类别标签的概率之间应该有明显的巨大差距。每个分类是否正确是另一回事——但是即使我们的预测是错误的，我们仍然应该看到某种差距，这表明我们的分类器实际上正在从数据中学习。

第 93 行通过`.predict_proba`函数计算随机采样数据点的概率。

猫和狗类的预测概率随后显示在我们屏幕的第 97 和 98 行上。

### Softmax 分类器结果

一旦你：

1. 使用本教程底部的 ***“下载”*** 表单将源代码下载到这个博客。
2. 下载了 [Kaggle 狗对猫数据集](https://www.kaggle.com/c/dogs-vs-cats/data)。

您可以执行以下命令从我们的数据集中提取特征并训练我们的分类器：

```py
$ python softmax.py --dataset kaggle_dogs_vs_cats
```

训练完我们的`SGDClassifier`，你应该会看到下面的分类报告：

![Figure 5: Computing the accuracy of our SGDClassifier with log loss -- we obtain 65% classification accuracy.](img/1b782ab0de8854b5d08067c372e26b07.png)

**Figure 5:** Computing the accuracy of our SGDClassifier with log loss — we obtain 65% classification accuracy.

请注意，我们的分类器已经获得了 **65%的准确度**，比在我们的[线性分类柱](https://pyimagesearch.com/2016/08/22/an-intro-to-linear-classification-with-python/)中使用线性 SVM 时的 **64%的准确度**有所提高。

要调查给定数据点的单个类别概率，请查看其余的`softmax.py`输出：

![Figure 6: Investigating the class label probabilities for each prediction.](img/0004de166a69833346adcb6d0e1e93a5.png)

**Figure 6:** Investigating the class label probabilities for each prediction.

对于每一个随机采样的数据点，我们被给定了“狗”和“猫”的分类标签概率*，以及*实际地面实况标签。

基于这个样本，我们可以看到我们获得了 *4 / 5 = 80%* 的准确率。

但更重要的是，注意在类别标签概率之间有一个特别大的差距。如果我们的 Softmax 分类器预测到“狗”，那么与“狗”相关联的概率将会很高。相反，与“猫”相关联的类别标签概率将会很低。

类似地，如果我们的 Softmax 分类器预测“猫”，那么与“猫”相关联的概率将是高的，而与“狗”相关联的概率将是“低的”。

这种行为意味着在我们的预测中有一些实际的*置信度*，并且我们的算法实际上是从数据集*学习*。

确切地说，*学习如何发生涉及更新我们的权重矩阵 *W*，这归结为一个*优化问题*。我们将在未来的博客文章中回顾如何执行梯度体面和其他优化算法。

## 摘要

在今天的博客文章中，我们看了 Softmax 分类器，它是二元逻辑回归分类器的简单推广。

当构建深度学习和卷积神经网络模型时，你将*无疑*遇到 Softmax 分类器和交叉熵损失函数。

虽然铰链损失和平方铰链损失都是受欢迎的选择，但我几乎可以绝对肯定地保证，你会看到更多频率的交叉熵损失——这主要是因为 Softmax 分类器输出*概率*而不是*余量*。概率对于我们人类来说更容易解释，所以这是 Softmax 分类器的一个特别好的特性。

现在我们理解了损失函数的基本原理，我们准备给我们的损失方法加上另一个术语— ***正则化。***

正则化项被附加到我们的损失函数中，并用于控制我们的权重矩阵 *W* 看起来如何。通过控制 *W* 并确保它“看起来”像某种方式，我们实际上可以*提高分类的准确性*。

在我们讨论正则化之后，我们可以继续进行*优化*——这个过程实际上采用我们的得分和损失函数的输出，并使用这个输出来调整我们的权重矩阵 *W* 以实际“学习”。

无论如何，我希望你喜欢这篇博文！

在您离开之前，请务必在下面的表格中输入您的电子邮件地址，以便在新博文发布时得到通知！

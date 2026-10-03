
`X_train`和`X_test`包含所有特征，随机选择 80%的行，而`y_train`和`y_test`只包含相应行的目标值。让我们使用 sklearn 库中的`SVC`包来构建线性 SVM 模型。函数`predict()`用于预测特征`x`数据的目标`y`值。

```
#training SVM model with linear kernel
model = SVC(kernel='linear', random_state = 10)
model.fit(X_train, y_train)#predicting output for test data
pred = model.predict(X_test)
```

混淆矩阵是评价分类模型性能的首选方法之一。它通过绘制预测值与实际值的图表，对正确分类和错误分类的几个测试数据点进行可视化分析。

```
#building confusion matrix
cm = confusion_matrix(y_test, pred)#defining the size of the canvas
plt.rcParams['figure.figsize'] = [15,8]#confusion matrix to DataFrame
conf_matrix = pd.DataFrame(data = cm,columns = ['Predicted:0','Predicted:1', 'Predicted:2'], index = ['Actual:0','Actual:1', 'Actual:2'])#plotting the confusion matrix
sns.heatmap(conf_matrix, annot = True, fmt = 'd', cmap = 'Paired', cbar = False,linewidths = 0.1, annot_kws = {'size':25})
plt.xticks(fontsize = 20)
plt.yticks(fontsize = 20)
plt.show()
```

![](img/0f34a7e017a45a11e131705c6a4e54fb.png)

图 20:预测值与实际值的对比。

0、1 和 2 是类别，该图给出了属于相应块的测试数据点的数量。类 0 和 2 的所有 10 个数据点都被正确预测/分类。也就是说，预测等于实际。而类别 1 的 2 个数据点被错误预测为类别 2。更多的推论，如精确度、召回率、准确度分数、f1 分数等等。混淆矩阵可以用`classification_report`包提取。

```
print(classification_report(y_test,pred))
```

![](img/6d840dd5a394bbf3c602c245cd7e2f05.png)

图 21:结果，突出显示我们的 SVM 具有 94%的显著准确性。

准确率得分显著 94%。来自类别 1 的两个错误分类数据解释了 6%准确度的损失，这是合理可接受的和预期的。

**免责声明:**本文所表达的观点均为作者个人观点，不代表与作者(直接或间接)相关的任何公司的观点。这项工作并不打算成为最终产品，而是当前思想的反映，同时也是讨论和改进的催化剂。

**除非另有说明，所有图片均来自作者。**

经由[发布**走向 AI** 发布](https://towardsai.net/)

## 资源:

[](https://github.com/towardsai/tutorials/tree/master/support-vector-machine-svm) [## 支持向量机知识库| Github

### AI 相关教程。免费访问其中任何一个→https://towardsai.net/editorial-toward sai/教程

github.com](https://github.com/towardsai/tutorials/tree/master/support-vector-machine-svm) [](https://colab.research.google.com/drive/151vvpQelTep3ftrvpK3LzqTeyF_HwFGW?usp=sharing) [## SVM 介绍——谷歌合作实验室

colab.research.google.com](https://colab.research.google.com/drive/151vvpQelTep3ftrvpK3LzqTeyF_HwFGW?usp=sharing) 

## 参考资料:

[1]詹森·布朗利。2020.“机器学习中的 4 类分类任务”。机器学习精通。[https://machine learning mastery . com/types-of-class ification-in-machine-learning/。](https://machinelearningmastery.com/types-of-classification-in-machine-learning/.)

[2]“支持向量机——维基百科”。2021.En.Wikipedia.Org。[https://en . Wikipedia . org/wiki/Support-vector _ machine #定义。](https://en.wikipedia.org/wiki/Support-vector_machine#Definition.)

[3]“线性可分性——维基百科”。2021.En.Wikipedia.Org。[https://en.wikipedia.org/wiki/Linear_separability.](https://en.wikipedia.org/wiki/Linear_separability.)

[4]《UCI 机器学习知识库:葡萄酒数据集》。2021.Archive.Ics.Uci.Edu。https://archive.ics.uci.edu/ml/datasets/wine.

[](https://ws.towardsai.net/shop) [## 店铺↓ |走向 AI

### 发布最好的技术、科学和工程|社论→https://towardsai.net/p/editorial |订阅→…

ws.towardsai.net](https://ws.towardsai.net/shop) [](https://members.towardsai.net/) [## 加入我们吧↓ |面向人工智能成员|数据驱动的社区

### 向着 AI 加入。通过成为会员，你不仅将支持人工智能，但你将有机会…

members.towardsai.net](https://members.towardsai.net/) [](https://sponsors.towardsai.net/) [## 赞助商|了解如何成为《走向人工智能》的赞助商

### 无论你是想以一种吸引读者的方式突出你的产品，吸引高度相关的小众受众，还是…

sponsors.towardsai.net](https://sponsors.towardsai.net/)

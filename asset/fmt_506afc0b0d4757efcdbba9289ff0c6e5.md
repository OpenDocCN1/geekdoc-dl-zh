
![](img/288a6f16ecb00f018abe0fdb2567178d.png)

```
# getting precision, recall and f1-score via classification report

print(classification_report(Y_test, random_forest_Y_pred))
# Output
precision    recall  f1-score   support

           0       0.68      0.83      0.75        18
           1       0.93      0.85      0.89        47

    accuracy                           0.85        65
   macro avg       0.81      0.84      0.82        65
weighted avg       0.86      0.85      0.85        65
```

## 高斯朴素贝叶斯

```
# Gaussian Naive Bayes
gaussian = GaussianNB()
gaussian.fit(X_train, Y_train)
gaussian_Y_pred = gaussian.predict(X_test)
gaussian_accuracy = gaussian.score(X_test, Y_test)
gaussian_accuracy
# Output
0.8153846153846154
```

让我们创建一个混淆矩阵热图。

```
# creating confusion matrix heatmap

conf_mat = confusion_matrix(Y_test, gaussian_Y_pred)
fig = plt.figure(figsize=(10,7))
group_names = ['True Neg','False Pos','False Neg','True Pos']
group_counts = ["{0:0.0f}".format(value) for value in
                conf_mat.flatten()]
labels = [f"{v1}\n{v2}" for v1, v2 in zip(group_names,group_counts)]
labels = np.asarray(labels).reshape(2,2)
sns.heatmap(conf_mat, annot=labels, annot_kws={"size": 16}, fmt='')
plt.title("Confusion Matrix")
plt.xlabel("Predicted Label")
plt.ylabel("True Label")
plt.show()
```

![](img/920a45b6ed5157c2bd6be516ac5e43e2.png)

```
# getting precision, recall and f1-score via classification report

print(classification_report(Y_test, gaussian_Y_pred))
# Output
precision    recall  f1-score   support

           0       0.62      0.83      0.71        18
           1       0.93      0.81      0.86        47

    accuracy                           0.82        65
   macro avg       0.78      0.82      0.79        65
weighted avg       0.84      0.82      0.82        65
```

我们来比较一下各个模型的精度。

## 最佳表现车型

```
models = pd.DataFrame({
    'Model': ['Support Vector Machines', 'KNN', 'Decision Tree','Random Forest', 'Gaussian Naive Bayes'],
    'Score': [svc_accuracy, knn_accuracy, decision_tree_accuracy, random_forest_accuracy, gaussian_accuracy]})
models.sort_values(by='Score', ascending=False)
```

KNN 是性能最好的算法，准确率为 87.69%。

## 最后的话

我希望这篇文章对你有帮助。我尝试用数据科学来回答几个问题。还有很多问题要问。现在，明天我将转向另一个数据集。所有数据分析和可视化的代码都可以在这个 [GitHub 库](https://github.com/themlphdstudent/100DaysofDataScience)或者 [Kaggle 内核](https://www.kaggle.com/themlphdstudent/campus-recruitment-eda-classification)中找到。

**感谢阅读。**

我感谢任何反馈。

## 100 天的数据科学进步

[](https://towardsdatascience.com/analysing-and-visualising-the-country-wise-population-from-1955-to-2020-with-pandas-matplotlib-70b3614eed6b) [## 用熊猫分析和可视化 1955 年至 2020 年的乡村人口

### 100 天数据科学的第 1、2、3 天。

towardsdatascience.com](https://towardsdatascience.com/analysing-and-visualising-the-country-wise-population-from-1955-to-2020-with-pandas-matplotlib-70b3614eed6b) [](https://towardsdatascience.com/box-office-revenue-analysis-and-visualization-ce5b81a636d7) [## 票房收入分析和可视化

### 数据科学 100 天的第 4 天和第 5 天

towardsdatascience.com](https://towardsdatascience.com/box-office-revenue-analysis-and-visualization-ce5b81a636d7) [](https://towardsdatascience.com/world-population-from-1955-to-2020-bar-chart-race-166ff307c48e) [## 从 1955 年到 2020 年的世界人口条形图竞赛

### 数据科学 100 天的第 6 天

towardsdatascience.com](https://towardsdatascience.com/world-population-from-1955-to-2020-bar-chart-race-166ff307c48e) [](https://medium.com/python-in-plain-english/data-analysis-and-visualization-using-pandas-matplotlib-and-seaborn-5bc27e8d00c3) [## 使用 Pandas、Matplotlib 和 Seaborn 进行数据分析和可视化

### 数据科学 100 天的第 7 天和第 8 天(印度人民院选举的印度候选人名单)

medium.com](https://medium.com/python-in-plain-english/data-analysis-and-visualization-using-pandas-matplotlib-and-seaborn-5bc27e8d00c3) [](https://medium.com/towards-artificial-intelligence/campus-recruitment-eda-and-classification-part-1-ca07945f3e47) [## 校园招聘:EDA 和分类—第一部分

### 数据科学 100 天的第 13 天和第 14 天

medium.com](https://medium.com/towards-artificial-intelligence/campus-recruitment-eda-and-classification-part-1-ca07945f3e47) 

如果你喜欢我的工作并想支持我，我会非常感谢你在我的社交媒体频道上关注我:

*   支持我的最好方式就是在 [**中**](https://towardsdatascience.com/@themlphdstudent) 上关注我。

*   订阅我的新 [**YouTube 频道**](https://www.youtube.com/c/themlphdstudent) 。

*   在我的 [**邮箱列表**](http://eepurl.com/hampwT) 报名。

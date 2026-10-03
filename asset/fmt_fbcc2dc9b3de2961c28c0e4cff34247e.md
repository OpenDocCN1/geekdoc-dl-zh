
# 数据可视化与随机森林模型构建

## 箱线图可视化

以下代码使用`matplotlib`和`seaborn`库创建了一个包含30个箱线图的网格，用于展示数据集中各个特征在不同诊断类别下的分布情况：

```
fig, axs = plt.subplots(6, 5, figsize=(20, 25))
sns.boxplot(x=df["diagnosis"], y=df["radius_mean"], ax=axs[0, 0])
sns.boxplot(x=df["diagnosis"], y=df["texture_mean"], ax=axs[0, 1])
sns.boxplot(x=df["diagnosis"], y=df["perimeter_mean"], ax=axs[0, 2])
sns.boxplot(x=df["diagnosis"], y=df["area_mean"], ax=axs[0, 3])
sns.boxplot(x=df["diagnosis"], y=df["smoothness_mean"], ax=axs[0, 4])
sns.boxplot(x=df["diagnosis"], y=df["compactness_mean"], ax=axs[1, 0])
sns.boxplot(x=df["diagnosis"], y=df["concavity_mean"], ax=axs[1, 1])
sns.boxplot(x=df["diagnosis"], y=df["concave points_mean"], ax=axs[1, 2])
sns.boxplot(x=df["diagnosis"], y=df["symmetry_mean"], ax=axs[1, 3])
sns.boxplot(x=df["diagnosis"], y=df["fractal_dimension_mean"], ax=axs[1, 4])
sns.boxplot(x=df["diagnosis"], y=df["radius_se"], ax=axs[2, 0])
sns.boxplot(x=df["diagnosis"], y=df["texture_se"], ax=axs[2, 1])
sns.boxplot(x=df["diagnosis"], y=df["perimeter_se"], ax=axs[2, 2])
sns.boxplot(x=df["diagnosis"], y=df["area_se"], ax=axs[2, 3])
sns.boxplot(x=df["diagnosis"], y=df["smoothness_se"], ax=axs[2, 4])
sns.boxplot(x=df["diagnosis"], y=df["compactness_se"], ax=axs[3, 0])
sns.boxplot(x=df["diagnosis"], y=df["concavity_se"], ax=axs[3, 1])
sns.boxplot(x=df["diagnosis"], y=df["concave points_se"], ax=axs[3, 2])
sns.boxplot(x=df["diagnosis"], y=df["symmetry_se"], ax=axs[3, 3])
sns.boxplot(x=df["diagnosis"], y=df["fractal_dimension_se"], ax=axs[3, 4])
sns.boxplot(x=df["diagnosis"], y=df["radius_worst"], ax=axs[4, 0])
sns.boxplot(x=df["diagnosis"], y=df["texture_worst"], ax=axs[4, 1])
sns.boxplot(x=df["diagnosis"], y=df["perimeter_worst"], ax=axs[4, 2])
sns.boxplot(x=df["diagnosis"], y=df["area_worst"], ax=axs[4, 3])
sns.boxplot(x=df["diagnosis"], y=df["smoothness_worst"], ax=axs[4, 4])
sns.boxplot(x=df["diagnosis"], y=df["compactness_worst"], ax=axs[5, 0])
sns.boxplot(x=df["diagnosis"], y=df["concavity_worst"], ax=axs[5, 1])
sns.boxplot(x=df["diagnosis"], y=df["concave points_worst"], ax=axs[5, 2])
sns.boxplot(x=df["diagnosis"], y=df["symmetry_worst"], ax=axs[5, 3])
sns.boxplot(x=df["diagnosis"], y=df["fractal_dimension_worst"], ax=axs[5, 4])
plt.show()
```

![](img/6147861a70e407a62022c479727c5dff.png)

正如我们所看到的，一些变量在区分这两个类方面表现很好，因此我们可以期待一个具有良好准确性的模型。现在是时候建立我们的模型了：

## 构建随机森林模型

首先，我们定义特征和输出变量，将数据分割为训练集和测试集（测试集占20%），然后构建并评估随机森林模型：

```
# Define the features and output:
y = np.array(df['diagnosis'])
X = df.drop('diagnosis', axis=1)

# Split data into train an test, with test size of 20%:
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.20)

# Build the model:
rf = RandomForestClassifier()
rf.fit(X_train, y_train)

# Evaluate the model:
print("accuracy on training set: %f" % rf.score(X_train, y_train))
print("accuracy on test set: %f" % rf.score(X_test, y_test))
```

![](img/23f934d48ba35e5a2f70ca51ef2649b1.png)

## 特征重要性评估

当我们最终有了我们的模型，类似于决策树，就有可能评估特征的重要性，并因此选择要包含的特征的数量来构建保持准确性的简单模型。

```
# Print features importance:
rf.feature_importances_
```

![](img/bc2868078cc0cd6df43d5a64addce07b.png)

为了更直观地观察特征重要性，我们可以绘制图形化展示：

```
# Build a graphical visualisation of feature importance:
import matplotlib.pyplot as plt
plt.plot(rf.feature_importances_, 'o')
plt.xticks(range(X.shape[1]), X.columns, rotation=90)
plt.ylim(0, 1)
```

![](img/79cbe59d1e29abd66e8e7a1599d49c97.png)

## 构建简化模型

正如我们所看到的，大约5个特性比所有其他特性更重要，因此我们将构建一个只有5个节点的树：

```
# Using only 5 nodes:
rf_5 = RandomForestClassifier(max_depth=5)
rf_5.fit(X_train, y_train)
print("accuracy on training set: %f" % rf_5.score(X_train, y_train))
print("accuracy on test set: %f" % rf_5.score(X_test, y_test))
```

![](img/dd08e5882137f6ccaff4ac9a2ea0d6fd.png)

## 可视化决策树

为了构建具有5个节点的树的图形可视化，我们使用`Graphviz`函数：

```
# Pull out one tree from the forest:
tree = rf_5.estimators_[5]

# Export the image to a dot file:
export_graphviz(tree, out_file = 'tree.dot', feature_names = X.columns, rounded = True, precision = 1)

# Use dot file to create a graph:
(graph, ) = pydot.graph_from_dot_file('tree.dot')

# Write graph to a png file:
graph.write_png('tree.png')
```

运行代码后，您会发现`.png`文件放在你的数据库的同一个目录下。

![](img/6ebfbf69829636d3d104973f5b745849.png)

## 总结与注意事项

在构建随机森林时要记住的一件事是准确性的可变性，因为树是随机构建的，并且预期可变性很小（通常小于2%）。

感谢您的阅读！如果您对本教程有任何建议，请告诉我，不要忘记订阅以接收关于我未来出版物的通知。

**如果：** 你喜欢这篇文章，别忘了关注我，这样你就能收到关于新出版物的所有更新。

**其他如果：** 你想在Medium上阅读更多，可以通过[我的推荐链接](https://cdanielaam.medium.com/membership)订阅Medium会员。它不会花你更多的钱，但会支付我一杯咖啡。

**其他：** 谢谢！

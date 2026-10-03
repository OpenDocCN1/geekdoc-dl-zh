
# Stratified 10 fold cross validation

```
strat_kfold = StratifiedKFold(n_splits=10, shuffle=True)
#Instantiating the SVC 
svc_clf = SVC(kernel='rbf')
x = scaled_predictors.values
y = target.values
#Running the model and tallying results of stratified 10-fold cross validation
result3 = cross_validate(svc_clf, x, y, cv=strat_kfold, scoring=['accuracy','balanced_accuracy','precision','recall','roc_auc'])
```

我们比较了 `SVC` 模型的两个变体的预测结果。

```
pd.concat([pd.DataFrame(result3).mean(),
           pd.DataFrame(result4).mean()],axis=1).rename(columns={0:'Non-Penalized SVC',1:'Penalized SVC'})
```

![](img/d0d5194063e80b6226f85c9983a969c7.png)

## 一些有趣的观察

- 被罚 `SVC` 的总体**精度** (74%)和**平衡精度** (74%) 大于未罚 `SVC`。
- 与 `LogReg` 模型不同，**精度**对于 `SVC` 的两种变化都较低。
- 受惩罚的 `SVC` (75%)比不受惩罚的 `SVC` (43%)对死亡的敏感度或回忆(T19)有最大的提高。
- 0.77-0.80 的 `ROC AUC` 仍然比随机分类器要好。

# 巩固成果

在这项工作结束时，重要的是，我们要总结迄今为止取得的成果，并对这一过程中获得的见解有所了解。

- 在这个 299 名心力衰竭患者的数据集中，68%存活，而 32%没有存活；
- 5 个生活方式特征和 5 个临床特征表征了该数据集，并被用作生存的潜在预测因子；
- 与存活者相比，大多数死亡患者没有并发症，射血分数较低，肌酐磷酸激酶水平较高；
- 当传统的线性分类模型如逻辑回归和支持向量机用于预测生存率时，数据集中的不平衡会影响性能；
- 10 重交叉验证和逆频率惩罚方案提高了这些模型的预测性能；
- 在预测该数据集的死亡时，罚 `SVC` 比罚 `LogReg` 稍好；
- 使用所提供的 10 个特征，这两个模型具有很好的能力(> 70%)来区分可能存活的人和可能死亡的人。
- 给定心力衰竭患者的病史(5 种生活方式和 5 种临床史)，这两个模型在预测患者存活方面具有至少 70%的准确性。

可以提升该项目的价值的一些有趣的方面是 `PCA` 和 `CATPCA` 以消除高度相关的特征、超参数测试、尝试无监督的机器学习模型等。

这个项目到此结束，我希望这两个帖子对你有用。非常欢迎反馈！

再见！

# 参考

[1] [https://statistics.berkeley.edu/sites/default/files/tech-reports/666.pdf](https://statistics.berkeley.edu/sites/default/files/tech-reports/666.pdf)

[2] [https://machinelearningmastery.com/k-fold-cross-validation/](https://machinelearningmastery.com/k-fold-cross-validation/)

[3] [https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.StratifiedKFold.html](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.StratifiedKFold.html)

[4] [https://machinelearningmastery.com/k-fold-cross-validation/](https://machinelearningmastery.com/k-fold-cross-validation/)

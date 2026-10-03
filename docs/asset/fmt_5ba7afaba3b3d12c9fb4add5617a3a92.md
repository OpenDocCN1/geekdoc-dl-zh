
```
def train_models(self):
    self.KFold_CV_model()
    self.get_best_model()
    print('Training Process with K-Fold Cross Validation')

    ''' we will use K-fold CV for estimating average test error rate'''
    # defaults is K=5 in K-fold
    def KFold_CV_model(self):
        for model_output in self.models:
            print("Training model" + str(model_output) + " and calculating CV MSE, CV MAE, CV RMSE")
            scores_mse = cross_val_score(model_output, self.train_features, self.train_response, cv=5, scoring='neg_mean_squared_error')
            scores_mae = cross_val_score(model_output, self.train_features, self.train_response, cv=5, scoring='neg_mean_absolute_error')
            scores_rmse = cross_val_score(model_output, self.train_features, self.train_response, cv=5, scoring='neg_root_mean_squared_error')
            self.mse[model_output] = -1.0 * np.mean(scores_mse)
            self.mae[model_output] = -1.0 * np.mean(scores_mae)
            self.rmse[model_output] = -1.0 * np.mean(scores_rmse)

    # picking the model with the least CV RMSE, then fitting and predicting that model
    def get_best_model(self):
        '''Selecting best model with RMSE, fitting the model train data'''
        self.best_model = min(self.rmse, key=self.rmse.get)
        self.get_model_performance()

    def get_model_performance(self):
        print("Model Performance")
        for key, item in self.rmse.items():
            print('\n Score of the model {} :-'.format(key))
            print('\n RMSE - {}'.format(item))
        print('\n Best model with smallest RMSE\n\n {} :-'.format(self.best_model))
        print('\n RMSE - {}'.format(self.rmse[self.best_model]))
        print('\nTraining the Best Model.....')
        self.best_model.fit(self.train_features, self.train_response)
        print('\n Getting Feature Importance')
        self._plot_feature_importance()
        print('\nPrediction for test data with Best Model')
        self.testDf[self.pred_response] = self.best_model.predict(self.testDf)

        print('-------------------------- Best Model Performance ------------------------')
        print(self.testDf[self.pred_response])

    def _plot_feature_importance(self):
        '''Printing the feature importance used to train the model'''
        print('\n Feature Importance Calculation')
        features = self.train_features.columns.to_list()
        importances = self.best_model.feature_importances_
        indices = np.argsort(importances)
        plt.figure(figsize=(7, 6))
        plt.title('Feature Importances')
        plt.barh(range(len(indices)),
                 importances[indices], color='r', align='center')
        plt.yticks(range(len(indices)), [features[i] for i in indices])
        plt.xlabel('Relative Importance')
        plt.show()

    @staticmethod
    def saving_best_model(model_file, model):
        ''' Saving the best model to a file'''
        print('\n Saving Best Model to file')
        pickle.dump(model, open(model_file, 'wb'))

    print('Saving the Predictions to CSV file')

    def saving_results(self, sub_file, df):
        print('\n Saving job Salary predictions in testDf to a CSV file')
        print('--------------------------------------------------------------------------------')
        self.testDf[self.pred_response].to_csv(sub_file, index=True, header=0)

    @staticmethod
    def hyperparameter_tuning(estimator, param_grid, n_iter=5, scoring='neg_root_mean_absolute_error', cv=5, n_jobs=-2,
                              refit=False):
        ''' Finding Optimal hyper-parameters used in models'''
        rs_cv = RandomizedSearchCV(estimator=estimator, param_distribution=param_grid,
                                   n_iter=n_iter,
                                   cv=cv,
                                   n_jobs=n_jobs,
                                   refit=refit)
        rs_cv.fit(train_features, train_response)
        return (rs_cv.best_params_)
```

# 6. 评估我们的机器学习模型

我使用 K-Fold 交叉验证重采样技术来估计我的模型将在测试数据集上实现的 RMSE。这是我们在 K 次训练模型时获得的 RMSEs 的平均值，每次，Kth 折叠数据都用作测试数据的代理。

为简单起见，模型使用 **K 倍交叉验证** 使用 K=5 进行训练。培训特征已被用作一组探索性变量（`X_train`）来学习和拟合模型，而薪金被用作因变量（`Y_train`）。以这种方式训练了多个模型。然后估计他们的 CV RMSE 以比较所有模型。

每个模型的此 CV RMSE 已用于通过比较当前最佳模型与新模型 RMSE 并挑选具有最小 CV RMSE 的模型来更新最佳模型。然后，该最佳模型（即，拟合于训练特征的 GBM）被用于使用测试数据特征（X 测试）来预测薪金（Y 测试）。

GBM 最终具有最小的估计 RMSE，因此这是所选的模型 I，用于拟合模型和预测测试数据的薪资。

## 培训期间的问题

1. `JobID` 不能用作特征，因为它是每个观察唯一的。有几种方法可以解决这个问题，但最简单的解决方法是将职务 id 转换为每个数据框的索引，以便可以将其与最终文件中所需的薪资一起保存。

2. 模特们训练的时间。在这种情况下，PySpark 可能是一个更好的选择，用于训练具有百万个观察值的模型，如果有更多的特征，该过程将更加耗时。

3. 我必须做出的假设：

   - 我假设一份需要大量经验的工作的工资不能等于零，这在我看来不合逻辑。因此，我不得不删除它们。
   - 我还假设，非常高的薪水确实有意义，而且必须留在数据中，因为它们与管理职位相对应。
   - K 在 K 倍 CV，我让它成为默认的 K=5，但理想情况下，我想使用肘的方法。
   - 我在训练模型的时候做了一些迭代次数的假设，我选了足够大的（60）来确保模型的准确性。
   - 我假设 K 倍 CV RMSE 是测试 RMSE 的适当估计，因为在每个第 K 次训练期间，K-1 倍被用作训练集，第 K 倍被用作测试集的代理以获得 RMSE，然后这些 K 个 RMSE 的平均值将是测试 RMSE 的良好估计。

除了 RMSE，我还估算了 MSE 和 MAE，它们也是 RMSE 的替代指标。所有这些度量都是可以用来评估回归类型模型的性能的指标，就像我们的例子一样。

如果选择线性回归模型，我们也可以使用 R 平方或调整后的 R 平方来评估模型的准确性以及模型对工资的解释程度。然后，我们还可以查看特征的标准误差和置信区间的宽度来做出结论。

# 7. 特征重要性

![](img/870e766acc9af2717432ac34af9785ca.png)

“工作类型”似乎对薪水影响最大。对薪水有显著影响的其他特征是经验和离大都市的距离。公司 Id 和学位似乎是最不重要的特征，对我们解释工资的变化没有多大帮助。

我已经通过绘制特征重要性图确定了最重要和最不重要的特征，其中特征重要性被计算为每棵树内 RSS（残差平方和）减少的累积的平均值和标准偏差。最重要的特征在顶部，对应于最大的柱，而最不重要的特征在该图的底部，具有最短的柱。

**GitHub 知识库中有数据集和 Python 代码** [这里有](https://github.com/TatevKaren/Predicting-Jop-Postings-Salary)

# 如果你喜欢这篇文章，这里有一些你可能喜欢的其他文章：

[简单完整的 A/B 测试指南](https://towardsdatascience.com/simple-and-complet-guide-to-a-b-testing-c34154d0ce5a) — 为您的数据科学实验进行端到端 A/B 测试，面向非技术和技术专家，提供示例和…

[进行数据科学案例研究的完整指南](https://towardsdatascience.com/spotify-data-science-case-study-what-makes-a-playlist-successful-28fec482c523) — 端到端的数据科学案例研究，结合实际业务问题的技巧和 Python 实现：是什么让…

[理解机器学习中的偏差-方差权衡、过拟合和正则化](https://towardsdatascience.com/bias-variance-trade-off-overfitting-regularization-in-machine-learning-d79c6d8f20b4) — 介绍偏差-方差权衡，过度拟合 & 如何使用正则化解决过度拟合：脊和套索…

[Python 中的数据采样方法](https://tatev-aslanyan.medium.com/data-sampling-methods-in-python-a4400628ea1b) — 使用不同的数据采样技术创建 Python 中的随机样本的现成代码

[蒙特卡罗模拟和 Python 变种](https://towardsdatascience.com/monte-carlo-simulation-and-variants-with-python-43e3e7c59e1f) — 蒙特卡洛模拟指南，必须了解 Python 实现的统计抽样技术

**感谢阅读**

我鼓励你 [**加入 Medium**](https://tatev-aslanyan.medium.com/membership) 来拥有完整访问我所有关于数据科学、机器学习、AI 和其他主题的文章。

关注我 [**中**](https://medium.com/@tatev-aslanyan) 阅读更多关于各种数据科学和数据分析主题的文章。更多机器学习、数学和统计概念的实际应用，请查看我的 [**Github**](https://github.com/TatevKaren) 账号。

欢迎反馈，可在 [**LinkedIn**](https://www.linkedin.com/in/tatev-karen-aslanyan/) 上联系。

**快乐学习！**

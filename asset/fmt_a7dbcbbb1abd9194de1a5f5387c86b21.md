
# 与 LightGBM 相比，XGBoost 在默认设置下的 ROC-AUC 得分最低，训练时间相对较长，但是其预测时间很快（在相应的默认设置运行中时间第二快）。

在训练时间上，`LightGBM` 的表现优于所有其他型号。

## CatBoost vs XGBoost vs LightGBM：优化的超参数

以下是我们将在这次运行中使用的优化的超参数。三种算法中所选的参数非常相似：

- `max_depth` 和 `depth` 控制树模型的深度。
- `learning_rate` 说明了添加到树模型的修改量，并描述了模型学习的速度。
- `n_estimators` 和 `iterations` 说明了树（轮）的数量，突出了增加迭代的数量。`CatBoost` 的 `l2_leaf_reg` 表示 L2 正则化系数，以阻止学习更复杂或灵活的模型，从而防止过拟合。
- 而 `LightGBM` 的 `num_leaves` 参数对应于每棵树的最大叶子数，`XGBoost` 的 `min_child_weight` 表示每个节点中所需的最小实例数。
- 这些参数被调整以控制过拟合和学习速度。

| LightGBM | XGBoost | CatBoost |
| --- | --- | --- |
| `max_depth: 7`<br>`learning_rate: 0.08`<br>`num_leaves: 100`<br>`n_estimators: 1000` | `max_depth: 7` | `depth: 10` |

超参数调谐部分可在[参考笔记本](https://web.archive.org/web/20230219051826/https://github.com/codebrain001/Catboost-tutorial/blob/main/Catboost_vs_LightGBM_vs_XGBoost.ipynb)中找到。

现在让我们用前面提到的调整设置运行这些模型。

同样，基于调优设置的比较分析可以在 Neptune 仪表盘上查看。

```py
params = {"max_depth": 7, "learning_rate" : 0.08, "num_leaves": 100,  "n_estimators": 1000}

model_lgb_tun = lgb.LGBMClassifier(boosting_type='gbdt', objective='binary', metric='auc',**params)
run_model(model_lgb_tun, 'Tuned LightGBM without categorical support', 'LGB')

model_lgb_cat_tun = lgb.LGBMClassifier(boosting_type='gbdt', objective='binary', metric='auc',**params)
run_model(model_lgb_cat_tun, 'Tuned LightGBM with categorical support', 'LGB', cat_cols)

params = {"max_depth": 5, "learning_rate": 0.8, "min_child_weight": 6,  "n_estimators": 1000}

model_xgb_tun = xgb.XGBClassifier(**params)
run_model(model_xgb_tun, 'Tuned XGBoost','XGB')

params = {"depth": 10, "learning_rate": 0.5, "iterations": 1000, "l2_leaf_reg": 5}

model_cat_tun = cb.CatBoostClassifier(**params)
run_model(model_cat_tun,'Tuned CatBoost without categorical support', key='CAT')

model_cat_cat_tun = cb.CatBoostClassifier(**params)
cat_features_index = [3,4,5]
run_model(model_cat_cat_tun,'Default CatBoost with categorical support','CAT', cat_features_index)
```

## 结果：调整设置

从仪表板上可以明显看出：

- 在分类特征支持下，`CatBoost` 仍然保持了最快的预测时间和最佳的性能得分。`CatBoost` 对分类数据的内部识别允许它产生最慢的训练时间。
- 尽管进行了超参数调优，但默认结果和调优结果之间的差异并不大，这也凸显了 `CatBoost` 的默认设置会产生很好的结果这一事实。
- `XGBoost` 性能随着调整的设置而提高，但是，它产生了第四好的 AUC-ROC 分数，并且训练时间和预测时间变得更差。
- `LightGBM` 仍然拥有最快的训练时间和最快的参数调整时间。然而，如果你愿意在更快的训练时间和性能之间做出权衡，`CatBoost` 将是一个很好的选择。

## 结论

`CatBoost` 的算法设计可能类似于“老”一代 GBDT 模型，但是，它有一些关键属性，如：

- 排序目标函数
- 自然分类特征预处理
- 模型分析
- 最快预测时间

`CatBoost` 还提供了巨大的性能潜力，因为它在缺省参数下表现出色，在调优时显著提高了性能。本文旨在通过讨论这些关键特性及其提供的优势，帮助您决定何时选择 `CatBoost` 而不是 `LightGBM` 或 `XGBoost`。我希望现在你对此有一个很好的想法，下次你面临这样的选择时，你将能够做出明智的决定。

如果你想更深入地了解这一切，下面的链接将帮助你做到这一点。暂时就这样吧！

If you would like to get a deeper look inside all of this, the following links will help you to do just that. That’s all for now!

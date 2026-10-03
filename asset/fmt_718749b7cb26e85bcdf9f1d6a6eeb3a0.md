
```
pred=regressor.predict(x_test)
from sklearn import metrics
print('Mean Absolute Error:', metrics.mean_absolute_error(y_test, 
                                    pred))
print('Root Mean Squared Error of test dataset:',      
                 np.sqrt(metrics.mean_squared_error(y_test, pred)))
#output:
Mean Absolute Error: 64909.09488118812
Root Mean Squared Error of test dataset: 80323.76501177333
-----------------------------------------------------------------
from sklearn.metrics import r2_score
r2 = r2_score(y_test,pred)
print('r2 score for perfect model is', r2)
#output:
r2 score for perfect model is -0.8967580213939657
```

## 使用 GridSearchCV 进行超参数调整

`GridSearchCV`是一种从给定参数的网格中穷举搜索候选最佳参数的方法。需要为此交叉验证搜索方法提供搜索的目标估计值(模型)和参数。当我们为目标模型和数据集寻找最佳参数时，`GridSearchCV`非常有用。

所以这里我使用`GridSearchCV`方法来为决策树回归器寻找最佳参数。

```
from sklearn.model_selection import GridSearchCV
from sklearn.tree import DecisionTreeRegressor
#making the instance
model= DecisionTreeRegressor(random_state=1205)
#Hyper Parameters Set
params = {'max_features': ['auto', 'sqrt', 'log2'],
          'min_samples_split': [2,3,4,5,6,7,8,9,10,11,12,13,14,15], 
          'min_samples_leaf':[1,2,3,4,5,6,7,8,9,10,11],
          'random_state':[123]}
#Making models with hyper parameters sets
model = GridSearchCV(model, param_grid=params, n_jobs=-1)
#Learning
model.fit(x_train,y_train)
#The best hyper parameters set
print("Best Hyper Parameters:",model.best_params_)
#Prediction
grid_cv_prediction=model.predict(x_test)
#output:
Best Hyper Parameters: {'max_features': 'sqrt', 'min_samples_leaf': 11, 'min_samples_split': 2, 'random_state': 123}
```

上面给出的是我们的模型的最佳参数。

```
print("Training score:",model.score(x_train,y_train))
print("Testing score:",model.score(x_test,y_test))
#output:
Training score: 0.14876469974509265
Testing score: -0.09869253838487135
-------------------------------------------------------
from sklearn import metrics
print('Mean Absolute Error:', metrics.mean_absolute_error(y_test, grid_cv_prediction))
print('Root Mean Squared Error of test dataset:', np.sqrt(metrics.mean_squared_error(y_test, grid_cv_prediction)))
from sklearn.metrics import r2_score
r2 = r2_score(y_test, grid_cv_prediction)
print('r2 score for perfect model is', r2)
#output:
Mean Absolute Error: 51684.006219741175
Root Mean Squared Error of test dataset: 61133.06632846143
r2 score for perfect model is -0.09869253838487135
```

我们现在正在用最好的参数创建一个最好的模型，即使现在我们也可以看到`r2`分数并不令人满意。

正如我们所知，决策树回归器倾向于过度拟合数据。正如所看到的，很明显，它在训练模型上工作得很好，而不是在测试上，这意味着它是过度拟合的。所以，现在我们将使用随机森林来使模型更加可靠。

## 这是随机森林回归模型。

```
from sklearn.ensemble import RandomForestRegressor
rf_1_regressor = RandomForestRegressor(n_estimators = 100,
                                                  random_state =1)
rf_1_regressor.fit(x_train, y_train)
print("Training score:",rf_1_regressor.score(x_train,y_train))
print("Testing score:",rf_1_regressor.score(x_test,y_test))
#output:
Training score: 0.8474146255308276
Testing score: -0.07967104711600737
-----------------------------------------------------------
rf_1_prediction=rf_1_regressor.predict(x_test)
from sklearn import metrics
print('Mean Absolute Error:', metrics.mean_absolute_error(y_test,
                                                 rf_1_prediction))
print('Root Mean Squared Error of test dataset:', np.sqrt(metrics.mean_squared_error(y_test, rf_1_prediction)))
from sklearn.metrics import r2_score
r2 = r2_score(y_test, rf_1_prediction)
print('r2 score for perfect model is', r2)
#output:
Mean Absolute Error: 51464.25526891089
Root Mean Squared Error of test dataset: 60601.56223728373
r2 score for perfect model is -0.07967104711600737
```

以下是随机森林模型的度量值。与决策树模型相比，`MAE`和`RMSE`的价值较低。这意味着随机森林比决策树工作得更好。

为了获得更好的结果，我们还将调整随机森林中的超参数。

[](/hyper-parameters-randomseachcv-and-gridsearchcv-in-machine-learning-b7d091cf56f4) [## 超参数:机器学习中的 RandomSeachCV 和 GridSearchCV

### 提高算法精确度的技术

pub.towardsai.net](/hyper-parameters-randomseachcv-and-gridsearchcv-in-machine-learning-b7d091cf56f4) 

## 基于 GridSearchCV 方法的随机森林算法超参数调整

```
from sklearn.model_selection import GridSearchCV
param_grid = {'bootstrap': [True], 'max_depth': [5, 10, None], 
              'max_features': ['auto', 'log2']}
              }
rfr = RandomForestRegressor(random_state = 1)
g_search.fit(x_train, y_train);
print(g_search.best_params_)
#output:
{'bootstrap': True, 'max_depth': 5, 'max_features': 'log2',
                                            'n_estimators': 15}
--------------------------------------------------------------
```

这些是最好的参数。现在用这些参数建立一个模型。

```
from sklearn.ensemble import RandomForestRegressor

rfr = RandomForestRegressor(bootstrap= True, max_depth= 5,
                            max_features='log2', n_estimators=15)
rfr.fit(x_train, y_train)
#output:
RandomForestRegressor(max_depth=5, max_features='log2',
                                          n_estimators=15)
--------------------------------------------------------------
print("Training score:",rfr.score(x_train,y_train))
print("Testing score:",rfr.score(x_test,y_test))
#output:
Training score: 0.03627401309472211
Testing score: 0.0016225374683012106
---------------------------------------------------------------
rfr_pred=rfr.predict(x_test)
from sklearn import metrics
print('Mean Absolute Error:', metrics.mean_absolute_error(y_test,
                                                     rfr_pred))
print('Root Mean Squared Error of test dataset:',
              np.sqrt(metrics.mean_squared_error(y_test, rfr_pred)))
from sklearn.metrics import r2_score
r2 = r2_score(y_test, rfr_pred)
print('r2 score for perfect model is', r2)
#output:
Mean Absolute Error: 50178.12205393546
Root Mean Squared Error of test dataset: 58275.42863413414
r2 score for perfect model is 0.0016225374683012106
```

我们得到了测试数据集的正分数，但我们也将尝试使用随机`cv`进行调整，看看是否有任何变化。

## 随机森林的 RandomizedSearchCV 方法

```
from sklearn.model_selection import RandomizedSearchCV
max_features = ['auto', 'log2']
max_depth.append(None)
bootstrap = [True, False]
r_grid = {'n_estimators': n_estimators, 'max_features':
         max_features,'max_depth': max_depth,'bootstrap': bootstrap}
```

## 现在，拟合模型 3 倍

```
rfr_random = RandomizedSearchCV(estimator=rfr, param_distributions=r_grid, n_iter = 20,
            scoring='neg_mean_absolute_error', cv = 3, verbose=2,
            random_state=42, n_jobs=-1, return_train_score=True)
rfr_random.fit(x_train, y_train);
#Fitting 3 folds for each of 20 candidates, totalling 60 fits
print(rfr_random.best_params_)
#output:
{'n_estimators': 6, 'max_features': 'log2', 'max_depth': 5,
                                           'bootstrap': True}
```

这些是它的最佳参数。现在我将使用这些参数创建一个模型。

```
from sklearn.ensemble import RandomForestRegressor
rand_cv_rfr = RandomForestRegressor(n_estimators=6,    
                    max_features='log2',max_depth=5, bootstrap=True)
rand_cv_rfr.fit(x_train, y_train)
#output:
RandomForestRegressor(max_depth=5, max_features='log2', 
                                               n_estimators=6)
------------------------------------------------------------------
print("Training score:",rand_cv_rfr.score(x_train,y_train))
print("Testing score:",rand_cv_rfr.score(x_test,y_test))
#output:
Training score: 0.03377887516438849
Testing score: 0.000352599003412557
-----------------------------------------------------------------
rand_predict=rand_cv_rfr.predict(x_test)
from sklearn import metrics
print('Mean Absolute Error:', metrics.mean_absolute_error(y_test,
                                                    rand_predict))
print('Root Mean Squared Error of test dataset:', 
         np.sqrt(metrics.mean_squared_error(y_test,rand_predict)))
from sklearn.metrics import r2_score
r2 = r2_score(y_test, rand_predict)
print('r2 score for perfect model is', r2)
#output:
Mean Absolute Error: 50093.86614957989
Root Mean Squared Error of test dataset: 58312.480096178886
r2 score for perfect model is 0.000352599003412557
```

同样，我们将检查 2、4 和 5 倍的分数。现在，让我们创建一个数据框，看看哪个模型能产生最佳值。

![](img/7350d7ff996424bd9f1fdf01a385f1d2.png)

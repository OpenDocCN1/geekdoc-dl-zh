
```python
import lightgbm as lgb
cat_cols = ['building_id', 'meter', 'site_id', 'primary_use', 'dayofweek_x', 'is_holiday', 'group_x']
model = lgb.LGBMRegressor(boosting_type='gbdt', n_estimators=500, objective='regression', n_jobs=-1)
```

```python
from sklearn.model_selection import KFold
from lofo import LOFOImportance, Dataset, plot_importance
cv = KFold(n_splits=3, shuffle=False, random_state=0)
features = ['square_feet', 'air_temperature', 'cloud_coverage', 'dew_temperature', 'precip_depth_1_hr', 'sea_level_pressure', 'wind_direction', 'wind_speed', 'relative_humidity', 'feels_like'] + cat_cols
dataset = Dataset(df=train_df, target="meter_reading", features=features)
lofo_imp = LOFOImportance(dataset, model=model, cv=cv, scoring="mean_squared_error", fit_params={"categorical_feature": cat_cols})
importance_df = lofo_imp.get_importance()
plot_importance(importance_df, figsize=(12, 12))
```

![img](img/fe2a740e7306e18198b54edae52af963.png)

- **仪表类型非常重要**
- **precip_depth_1_hr 和风向伤害模型**
- **气温和海平面气压的影响最小**
- **所以从数据中删除这些特征**

## 8. 模型和超参数调整

因此，将对回归问题和竞赛结果进行均方根对数误差评估。

我已经对目标应用了 `log1p` 变换，因此在整个项目中，我将使用 `RMSE`（均方根误差）作为单一评估指标，即：

```python
def rmse(y_true, y_pred):
    return np.sqrt(np.mean(np.square(y_true - y_pred)))
```

因为模型的目标是预测仪表读数。我决定从最简单直接的方法开始，将标签的平均值作为数据的随机模型：

```python
baseline_guess = np.median(y_train)
print('The baseline guess is a score of %0.2f' % baseline_guess)
print("Baseline Performance on the valid set: RMSE = %0.4f" % rmse(y_test, baseline_guess))
```

![img](img/901e8acc28dfb9178291b79cc8869176.png)

所以对于随机模型，我们的度量是 `2.0709`。

### SGDRegressor

```python
alpha = [10 ** x for x in range(-4, 1)]
eta0 = [0.001, 0.01, 0.1]
learning_rate = ['invscaling', 'adaptive']
for i in alpha:
    for k in eta0:
        for j in learning_rate:
            linR = linear_model.SGDRegressor(loss='squared_loss', penalty='l2', learning_rate=j, eta0=k, alpha=i, early_stopping=True)
            linR.fit(X_train, y_train)
            predict_y = linR.predict(X_test)
            print('rmse for alpha = ', i, 'eta=', k, 'and learning_rate=', j, 'is', sqrt(mean_squared_error(y_test, predict_y)))
```

![img](img/0287c54afdcc13284c01655889fc7838.png)

### 决策树回归器

```python
max_depth = [3, 5, 10, 50, 100]
cv_log_error_array = []
for i in tqdm(max_depth):
    regressor = DecisionTreeRegressor(max_depth=i)
    regressor.fit(train, y_train)
    predict_y = regressor.predict(test)
    cv_log_error_array.append(sqrt(mean_squared_error(y_test, predict_y)))
for i in range(len(cv_log_error_array)):
    print('rmse for max_depth and min_sample_split = ', max_depth[i], 'is', cv_log_error_array[i])
```

![img](img/72555c0f90867dab27f130a414890b1a.png)

### 随机森林回归器

```python
estimators = [16, 32, 64, 128]
cv_log_error_array = []
for i in tqdm(max_depth):
    regressor = RandomForestRegressor(n_estimators=i, n_jobs=-1, verbose=1)
    regressor.fit(train, y_train)
    predict_y = regressor.predict(test)
    cv_log_error_array.append(sqrt(mean_squared_error(y_test, predict_y)))
```

![img](img/855d5f96a0593f7527324017d51ed7e3.png)

### XGB 回归器

```python
estimators = [50, 100, 500, 1500]
cv_log_error_array = []
for i in tqdm(estimators):
    regressor = XGBRegressor(n_estimators=i, nthread=-1)
    regressor.fit(train, y_train)
    predict_y = regressor.predict(test)
    cv_log_error_array.append(sqrt(mean_squared_error(y_test, predict_y)))
```

![img](img/f77da0b01d7c75e1546851a20b09e05f.png)

### LightGBM

```python
import lightgbm as lgb
alpha = [25, 50, 150, 500, 1000]
cv_log_error_array = []
for i in tqdm(alpha):
    lgbr = lgb.LGBMRegressor(boosting_type='gbdt', n_estimators=i, objective='regression', n_jobs=-1)
    model = lgbr.fit(train, y_train)
    predict_y = model.predict(test)
    cv_log_error_array.append(sqrt(mean_squared_error(y_test, predict_y)))
for i in range(len(cv_log_error_array)):
    print('rmse for estimators = ', alpha[i], 'is', cv_log_error_array[i])
```

![img](img/2c0140989f006c7e0f0cbd18c5ad8d3e.png)

## 9. 深度学习模型

### 简单 MLP

```python
input_dim = train.shape[1]
alpha = [64, 256, 512]
for i in tqdm(alpha):
    model = Sequential()
    model.add(Dense(i, activation='relu', input_shape=(input_dim,)))
    model.add(Dense(i, activation='relu'))
    model.add(Dense(i, activation='relu'))
    model.add(Dense(1, activation='linear'))

def root_mean_squared_error(y_true, y_pred):
    return K.sqrt(K.mean(K.square(y_pred - y_true)))

model.compile(optimizer='adam', loss=root_mean_squared_error)
model.fit(train, y_train, epochs=8, batch_size=2048, validation_data=[test, y_test])
```

![img](img/b4400aad5b9bcfcdb769d4759a51c2a3.png)

### CNN+LSTM 深度神经网络

由于我们的数据包含分类和数值特征，我决定将分类特征赋予 `Conv1d`，将数值特征赋予 `Lstm`。

![img](img/7337f0b13073601e13de22b69028f88d.png)

#### 模型架构

![img](img/c3b2baf8e1d1f0e2224f0cfc70ed3e40.png)

虽然没有得到好的结果，但是尝试总是一种好的学习习惯。

![img](img/76a896b913f600a8a5ea9b932b2334fb.png)

## 结论 — 根据以上模型

我们发现，`LGBRegressor` 模型为测试数据集提供了 `1.146` RMSE 的最佳结果。我的大部分实验都不太成功，现在让我们建立一些先进的模型，希望能得到更好的结果。

## 10. 堆叠回归器

- 将列车数据分为两部分（`df1`）和（`df2`）
- 使用 `df1` 进行基础学习者训练，然后使用这些基础学习者预测 `df2` 读数（`df2_pred`）和测试读数（`test_pred`）
- 然后用 `df2_pred` 和 `y_df2` 训练元回归器
- 然后从（`test_pred`）预测最终的测试标签

![img](img/3a3079782865bc21d4d12ebf3cc5bf34.png)

### 创建 60 个基础回归器

我从上面选择了最好的模型作为基础和元回归变量：

```python
import lightgbm as lgb
df2_pred = []
test_pred = []
for i in tqdm(range(0, 60)):
    df = df1.sample(n=200000, replace=True)
    y_train_sam = df['meter_reading']
    train_sam = df.drop(['meter_reading'], axis=1)
    regressor = lgb.LGBMRegressor(boosting_type='gbdt', n_estimators=200, max_depth=50, objective='regression', n_jobs=-1)
    regressor.fit(train_sam, y_train_sam)
    predict_df2 = regressor.predict(x_df2)
    predict_test = regressor.predict(test_df)
    k = sqrt(mean_squared_error(y_df2, predict_df2))
    print(k)
    df2_pred.append(predict_df2)
    test_pred.append(predict_test)
    del train_sam, regressor, k, df, y_train_sam, predict_df2
```

这里我使用 60 个 `lightgbm` 作为基础学习者。

对于 `df1`，我们使用替换进行采样，制作 k 个不同的样本（行采样），然后将每个样本传递给 k 个不同的基础模型，然后创建一个堆叠模型。

### 元回归器

```python
regressor_meta = lgb.LGBMRegressor(boosting_type='gbdt', n_estimators=350, max_depth=50, objective='regression', n_jobs=-1)
regressor_meta.fit(df2_pre, y_df2)
predict_y = regressor_meta.predict(test_pre)
```

预测 y 的 Kaggle 分数：

![img](img/d0e4f93d746560fca8bfa3f3aea69add.png)

## 11. 参考文献

- [https://www.appliedaicourse.com](https://www.appliedaicourse.com/)
- [https://www.kaggle.com/yamsam/ashrae-leak-data-station](https://www.kaggle.com/yamsam/ashrae-leak-data-station)
- [https://www.kaggle.com/cereniyim/save-the-energy-for-the-future-1-detailed-EDA](https://www.kaggle.com/cereniyim/save-the-energy-for-the-future-1-detailed-eda)
- [https://towardsdatascience.com/estimating-counterfactual-energy-usage-of-buildings-with-machine-learning-8ca91ec66c08](https://towardsdatascience.com/estimating-counterfactual-energy-usage-of-buildings-with-machine-learning-8ca91ec66c08)
- [https://www.kaggle.com/datadugong/locate-better-cities-by-weather-temp-fill-nans](https://www.kaggle.com/datadugong/locate-better-cities-by-weather-temp-fill-nans)
- 罗曼，Kaggle 笔记本，"EDA for ASHRAE." 从 [https://www.kaggle.com/nroman/eda-for-ashrae#meter](https://www.kaggle.com/nroman/eda-for-ashrae#meter) 检索到 2020 年 1 月

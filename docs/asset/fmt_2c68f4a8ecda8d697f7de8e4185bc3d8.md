
许多物理应用涉及时间序列数据——从探测器读数到天文观测。对时间序列使用标准交叉验证可能导致数据泄露，即未来信息无意中影响了对过去事件的预测。时间序列交叉验证保留了时间顺序：

```python
from sklearn.model_selection import TimeSeriesSplit

def time_series_cross_validation(model, X, y, n_splits=5):
    """
    Perform time series cross-validation for temporal physics data.
    This ensures validation is always done on future data.

    Parameters:
        model: Model object with fit() and predict() methods
        X: Features array (chronologically ordered)
        y: Target values (chronologically ordered)
        n_splits: Number of splits

    Returns:
        fold_scores: List of validation scores for each fold
        mean_score: Average validation score
        std_score: Standard deviation of validation scores
    """
    tscv = TimeSeriesSplit(n_splits=n_splits)
    fold_scores = []

    # Visualize the splits
    fig, ax = plt.subplots(figsize=(10, 5))
    for i, (train_idx, val_idx) in enumerate(tscv.split(X)):
        X_train, X_val = X[train_idx], X[val_idx]
        y_train, y_val = y[train_idx], y[val_idx]

        # Plot the split for visualization
        ax.scatter(np.arange(len(X))[train_idx], [i] * len(train_idx),
                   c='blue', s=10, label='Train' if i == 0 else "")
        ax.scatter(np.arange(len(X))[val_idx], [i] * len(val_idx),
                   c='red', s=10, label='Validation' if i == 0 else "")

        model.fit(X_train, y_train)
        y_pred = model.predict(X_val)

        mse = mean_squared_error(y_val, y_pred)
        fold_scores.append(mse)
        print(f"Time Series Split {i+1}: MSE = {mse:.4f}")

    ax.set_xlabel('Sample Index')
    ax.set_ylabel('Split')
    ax.set_yticks(range(n_splits))
    ax.set_title('Time Series Cross-Validation Splits')
    plt.legend()
    plt.tight_layout()

    mean_score = np.mean(fold_scores)
    std_score = np.std(fold_scores)
    print(f"Average MSE: {mean_score:.4f} ± {std_score:.4f}")

    return fold_scores, mean_score, std_score
```

对于非常小的数据集（这在专门的物理实验中很常见），留一法交叉验证可以最大化可用的训练数据。这种方法在除一个数据点外的所有数据点上进行训练，该数据点作为验证集：

```python
from sklearn.model_selection import LeaveOneOut

def leave_one_out_validation(model, X, y):
    """
    Perform leave-one-out cross-validation for small physics
    datasets.

    Parameters:
        model: Model object with fit() and predict() methods
        X: Features array
        y: Target values

    Returns:
        all_errors: List of validation errors for each sample
        mean_error: Average validation error
    """
    loo = LeaveOneOut()
    all_errors = []

    for i, (train_idx, val_idx) in enumerate(loo.split(X)):
        X_train, X_val = X[train_idx], X[val_idx]
        y_train, y_val = y[train_idx], y[val_idx]

        model.fit(X_train, y_train)
        y_pred = model.predict(X_val)

        # Calculate error for this sample
        error = np.abs(y_pred[0] - y_val[0])
        all_errors.append(error)

        if i % 10 == 0:  # Print progress every 10 samples
            print(f"Sample {i+1}: Error = {error:.4f}")

    mean_error = np.mean(all_errors)
    print(f"Average Error: {mean_error:.4f}")

    return all_errors, mean_error
```

当需要进行超参数调优时，嵌套交叉验证有助于避免选择偏差。外层循环评估模型性能，而内层循环选择最优超参数：

```python
from sklearn.model_selection import GridSearchCV

def nested_cross_validation(model, param_grid, X, y, outer_splits=5,
                           inner_splits=3):
    """
    执行嵌套交叉验证以进行无偏的超参数调优。

    参数：
        model：基础模型对象
        param_grid：待调优的超参数字典
        X：特征数组
        y：目标值
        outer_splits：用于性能评估的外部交叉验证折数
        inner_splits：用于超参数调优的内部交叉验证折数

    返回值：
        outer_scores：来自外部交叉验证的分数列表
        best_params_list：来自每个外部折的最佳参数列表
    """
    outer_cv = KFold(n_splits=outer_splits, shuffle=True, random_state=42)
    outer_scores = []
    best_params_list = []

    for i, (train_idx, test_idx) in enumerate(outer_cv.split(X)):
        X_train, X_test = X[train_idx], X[test_idx]
        y_train, y_test = y[train_idx], y[test_idx]

        # 用于超参数调优的内部交叉验证
        inner_cv = KFold(n_splits=inner_splits, shuffle=True, random_state=42)
        grid_search = GridSearchCV(model, param_grid, cv=inner_cv, scoring='neg_mean_squared_error')
        grid_search.fit(X_train, y_train)

        # 来自内部交叉验证的最佳模型
        best_model = grid_search.best_estimator_
        best_params = grid_search.best_params_
        best_params_list.append(best_params)

        # 在外部测试折上进行评估
        y_pred = best_model.predict(X_test)
        score = mean_squared_error(y_test, y_pred)
        outer_scores.append(score)

        print(f"外部折 {i+1}: MSE = {score:.4f}, 最佳参数: {best_params}")

    mean_score = np.mean(outer_scores)
    std_score = np.std(outer_scores)

    print(f"平均 MSE: {mean_score:.4f} ± {std_score:.4f}")

    return outer_scores, best_params_list
```

物理模型通常需要超出标准统计度量的领域特定验证指标。例如，在流体动力学中，质量守恒和能量守恒可能是关键的验证标准：

```python
def physics_informed_validation(model, X, y, n_splits=5,
                                physics_metrics=None):
    """
    使用领域特定物理指标的交叉验证。

    参数：
        model：具有 fit() 和 predict() 方法的模型对象
        X：特征数组
        y：目标值
        n_splits：折数
        physics_metrics：基于物理的指标函数字典

    返回值：
        statistical_scores：统计指标分数字典
        physics_scores：基于物理的指标分数字典
    """
    kf = KFold(n_splits=n_splits, shuffle=True, random_state=42)

    # 默认统计指标
    statistical_scores = {'mse': [], 'r2': []}

    # 基于物理的指标
    physics_scores = {}
    if physics_metrics:
        for metric_name in physics_metrics:
            physics_scores[metric_name] = []

    for i, (train_idx, val_idx) in enumerate(kf.split(X)):
        X_train, X_val = X[train_idx], X[val_idx]
        y_train, y_val = y[train_idx], y[val_idx]

        model.fit(X_train, y_train)
        y_pred = model.predict(X_val)

        # 计算统计指标
        mse = mean_squared_error(y_val, y_pred)
        r2 = r2_score(y_val, y_pred)
        statistical_scores['mse'].append(mse)
        statistical_scores['r2'].append(r2)

        # 计算基于物理的指标
        if physics_metrics:
            for metric_name, metric_fn in physics_metrics.items():
                score = metric_fn(X_val, y_val, y_pred)
                physics_scores[metric_name].append(score)

        print(f"折 {i+1}: MSE = {mse:.4f}, R² = {r2:.4f}")
        if physics_metrics:
            for metric_name in physics_metrics:
                print(f"  {metric_name} = {physics_scores[metric_name][-1]:.4f}")

    # 计算平均值
    for metric in statistical_scores:
        mean_val = np.mean(statistical_scores[metric])
        std_val = np.std(statistical_scores[metric])
        print(f"平均 {metric}: {mean_val:.4f} ± {std_val:.4f}")

    if physics_metrics:
        for metric in physics_scores:
            mean_val = np.mean(physics_scores[metric])
            std_val = np.std(physics_scores[metric])
            print(f"平均 {metric}: {mean_val:.4f} ± {std_val:.4f}")

    return statistical_scores, physics_scores
```

我们如何知道模型之间的性能差异是否具有统计显著性？统计显著性检验有助于确定观察到的性能差异是否有意义：

```python
from scipy import stats

def significance_test(model1_scores, model2_scores, alpha=0.05):
    """
    对两个模型的性能分数进行统计显著性检验。

    参数：
        model1_scores：模型1的验证分数列表
        model2_scores：模型2的验证分数列表
        alpha：显著性水平

    返回值：
        p_value：配对 t 检验的 p 值
        significant：指示差异是否显著的布尔值
    """
    # 执行配对 t 检验
    t_stat, p_value = stats.ttest_rel(model1_scores, model2_scores)

    # 检查差异是否显著
    significant = p_value < alpha

    print(f"配对 t 检验: t 统计量 = {t_stat:.4f}, p 值 = {p_value:.4f}")
    if significant:
        print("性能差异具有统计显著性。")
    else:
        print("性能差异不具有统计显著性。")

    return p_value, significant
```

评估模型的泛化能力对于物理应用至关重要。学习曲线有助于可视化模型性能如何随训练数据的增加而变化：

```python
def plot_learning_curves(model, X, y, cv=5,
    train_sizes=np.linspace(0.1, 1.0, 10)):
    """
```

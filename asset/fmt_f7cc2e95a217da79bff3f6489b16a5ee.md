
`parameters.assign(original_values)`

# 计算灵敏度

`relative_change = np.abs(perturbed_output - baseline) / (baseline + 1e-10)`

`sensitivity = np.mean(relative_change) / delta`

`sensitivities.append(sensitivity)`

`return sensitivities`

## 不确定性量化

不确定性量化是参数估计的另一个关键方面。现代方法旨在表征参数的完整概率分布，而不是产生单点估计。贝叶斯方法与PINNs相结合，为此提供了一个有原则的框架。

贝叶斯PINN通过将参数视为具有先验分布的随机变量来扩展标准PINN。参数的后验分布在训练过程中被近似：

```python
import tensorflow_probability as tfp

tfd = tfp.distributions

class BayesianParameterPINN:

    def __init__(self, network_architecture, prior_means, prior_stds):

        self.model = self.build_network(network_architecture)

        # 将参数定义为分布

        self.parameter_dists = []

        for mean, std in zip(prior_means, prior_stds):

            # 使用变分参数近似后验

            self.parameter_dists.append(

                tfp.layers.DistributionLambda(

                    lambda params: tfd.Normal(loc=params[0],

                                             scale=tf.nn.softplus(params[1])),

                    # 每个分布的可训练参数

                    make_distribution_parameters=[

                        tf.Variable(mean, name="param_mean"),

                        tf.Variable(np.log(np.exp(std) - 1),

                                    name="param_std_raw")

                    ]

                )

            )

    def loss_function(self, x_data, y_data, x_physics, kl_weight=0.01):

        # 从分布中采样参数

        params = [dist.sample() for dist in self.parameter_dists]

        # 使用采样参数进行标准PINN损失计算

        # ...

        # 添加来自先验的KL散度作为正则化

        kl_loss = sum(dist.kl_divergence(tfd.Normal(0., 1.))

                     for dist in self.parameter_dists)

        return data_loss + physics_loss + kl_weight * kl_loss
```

## 参数相关性分析

在处理复杂物理系统时，参数通常表现出不明显的相关性。参数相关性分析有助于识别这些关系：

```python
def parameter_correlation(samples, param_names):

    """分析估计参数之间的相关性"""

    import seaborn as sns

    import matplotlib.pyplot as plt

    import pandas as pd

    # 将样本转换为DataFrame

    df = pd.DataFrame(samples, columns=param_names)

    # 计算相关矩阵

    corr = df.corr()

    # 可视化相关性

    plt.figure(figsize=(10, 8))

    sns.heatmap(corr, annot=True, cmap='coolwarm', vmin=-1, vmax=1)

    plt.title('参数相关矩阵')

    return corr
```

## 多目标参数优化

在实践中，参数估计通常需要多个数据源。多目标参数优化允许我们平衡被建模系统的不同方面：

```python
def multi_objective_training(model, datasets, physics_domains,

                           weights=None):

    """使用多个数据集和物理约束训练PINN"""

    if weights is None:

        # 默认等权重

        n_objectives = len(datasets) + len(physics_domains)

        weights = [1.0/n_objectives] * n_objectives

    optimizer = tf.keras.optimizers.Adam(learning_rate=0.001)

    @tf.function

    def train_step():

        with tf.GradientTape() as tape:

            # 数据损失

            data_losses = []

            for i, (x_data, y_data) in enumerate(datasets):

                y_pred = model(x_data)

                data_losses.append(tf.reduce_mean(tf.square(y_pred - y_data)))

            # 物理损失

            physics_losses = []

            for domain in physics_domains:

                # 计算不同物理分量的残差

                # ...

                physics_losses.append(physics_loss)

            # 所有目标的加权和

            total_loss = sum(w*l for w, l in zip(weights, data_losses + physics_losses))

            # 优化模型参数和物理参数

            gradients = tape.gradient(total_loss, model.trainable_variables)

            optimizer.apply_gradients(zip(gradients, model.trainable_variables))

            return total_loss, data_losses, physics_losses

    return train_step
```

## 验证策略

我们如何验证估计的参数是否正确？验证策略对于确保参数估计的可靠性至关重要。一种有效的方法是将数据分为训练集和验证集，然后评估模型在验证集上的预测性能：

```python
def k_fold_parameter_validation(model_builder, full_dataset,

                                physics_constraints, k=5, epochs=1000):

    """用于参数估计的K折交叉验证"""

    import numpy as np

    from sklearn.model_selection import KFold

    kf = KFold(n_splits=k, shuffle=True)

    parameter_estimates = []

    validation_losses = []

    for train_idx, val_idx in kf.split(full_dataset[0]):

        # 创建训练/验证划分

        x_train, y_train = full_dataset[0][train_idx], full_dataset[1][train_idx]

        x_val, y_val = full_dataset[0][val_idx], full_dataset[1][val_idx]

        # 创建并训练模型

        model = model_builder()

        # ... 使用 (x_train, y_train) 和

        #     physics_constraints 训练模型

        # 在验证集上评估

        val_loss = compute_validation_loss(model, x_val, y_val, physics_constraints)

        validation_losses.append(val_loss)

        # 提取参数估计

        parameter_estimates.append(model.get_physical_parameters())

    # 分析结果

    mean_params = np.mean(parameter_estimates, axis=0)

    std_params = np.std(parameter_estimates, axis=0)

    return mean_params, std_params, validation_losses
```

## 置信区间估计

对于更复杂的物理系统，置信区间估计提供了估计参数的不确定性度量：

```python
def bootstrap_confidence_intervals(model_template, dataset,

                                   n_bootstrap=100, confidence=0.95):

    """使用自举法估计置信区间"""

    n_samples = len(dataset[0])

    parameter_samples = []

    for i in range(n_bootstrap):

        # 有放回抽样

        indices = np.random.choice(n_samples, size=n_samples, replace=True)

        bootstrap_data = (dataset[0][indices], dataset[1][indices])

        # 在自助样本上训练模型

        model = model_template()

        # ... 训练模型

        # 存储参数估计值

        parameter_samples.append(model.get_physical_parameters())

    # 计算置信区间

    parameter_samples = np.array(parameter_samples)

    lower_percentile = (1 - confidence) / 2 * 100

    upper_percentile = (1 + confidence) / 2 * 100

    confidence_intervals = np.percentile(

        parameter_samples,

        [lower_percentile, upper_percentile],

        axis=0

    )

    return confidence_intervals
```

## 最优实验设计

在设计参数估计实验时，我们的目标应是最大化信息增益。最优实验设计可以显著提高参数的可辨识性：

```python
def information_gain(model, parameter_distribution, candidate_points):

    """Estimate expected information gain for potential measurement points"""

    gains = []

    for point in candidate_points:

        # Sample from current parameter distribution

        parameter_samples = parameter_distribution.sample(100)

        # Generate predictions at this point for each parameter sample

        predictions = []

        for params in parameter_samples:

            # Set model parameters and predict

            model.set_physical_parameters(params)

            predictions.append(model(point).numpy())

        # Calculate variance of predictions (higher variance = more information)

        prediction_variance = np.var(predictions)

        gains.append(prediction_variance)

    return gains
```

## 实际应用示例

在实际应用中，使用物理信息神经网络进行参数估计已展现出显著优势。例如，在表征材料特性时，传统方法可能需要在不同条件下进行大量实验。而借助PINNs，我们通常可以利用底层物理规律，从单次实验中提取多个材料参数。

考虑一个传热问题，我们需要从温度测量中估计热导率和比热容：

```python
class HeatTransferPINN(tf.keras.Model):

    def __init__(self):

        super(HeatTransferPINN, self).__init__()

        # Neural network layers

        self.dense1 = tf.keras.layers.Dense(40, activation='tanh')

        self.dense2 = tf.keras.layers.Dense(40, activation='tanh')

        self.dense3 = tf.keras.layers.Dense(40, activation='tanh')

        self.output_layer = tf.keras.layers.Dense(1)

        # Physical parameters to estimate (thermal conductivity and specific heat)

        self.k = tf.Variable(0.5, name="thermal_conductivity")

        self.cp = tf.Variable(1.0, name="specific_heat")

        self.rho = 1.0  # Density (known)

    def call(self, inputs):

        x, t = inputs[:, 0:1], inputs[:, 1:2]

        inputs = tf.concat([x, t], axis=1)

        h = self.dense1(inputs)

        h = self.dense2(h)

        h = self.dense3(h)

        temperature = self.output_layer(h)

        return temperature

    def heat_equation_residual(self, x, t):

        """Compute residual of the heat equation"""

        inputs = tf.concat([x, t], axis=1)

        with tf.GradientTape() as tape_t:

            tape_t.watch(t)

            with tf.GradientTape(persistent=True) as tape_x:

                tape_x.watch(x)

                temperature = self(inputs)
```

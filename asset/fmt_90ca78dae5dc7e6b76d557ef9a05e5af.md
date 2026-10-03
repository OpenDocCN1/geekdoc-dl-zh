
## 6.4 最后层方法

### 6.4.1 贝叶斯最后层（BLL）

我们首先定义一个`BayesianLastLayer`类，其`fit()`方法接收输入数据`X`和标签`y`，将输入通过基函数转换后，使用TensorFlow Probability（`tfp`）构建一个联合分布模型，其中包含噪声标准差`sigma`、偏置`alpha`和权重`beta`等参数：

```python
def fit(self, X, y):
    X = tf.convert_to_tensor(self.get_basis(X), dtype=dtype)
    y = tf.convert_to_tensor(y, dtype=dtype)
    y = tf.reshape(y, (-1, 1))
    D = X.shape[1]

    # 定义联合分布
    distribution = tfp.distributions.JointDistributionNamedAutoBatched(
        dict(
            sigma=tfp.distributions.HalfNormal(scale=tf.ones([1])),
            alpha=tfp.distributions.Normal(
                loc=tf.zeros([1]),
                scale=tf.ones([1]),
            ),
            beta=tfp.distributions.Normal(
                loc=tf.zeros([D,1]),
                scale=tf.ones([D,1]),
            ),
            y=lambda beta, alpha, sigma:
                tfp.distributions.Normal(
                    loc=tf.linalg.matmul(X, beta) + alpha,
                    scale=sigma
                )
        )
    )
    . . .
```

然后我们继续使用TensorFlow Probability的`HamiltonianMonteCarlo`采样器类来设置我们的采样器。为此，我们需要定义目标对数概率函数。`distributions`模块使这变得相当简单，但我们仍然需要定义一个函数来将模型参数传递给分布对象的`log_prob()`方法（第28行）。然后我们可以将其传递给`hmc_kernel`的实例化：

```python
# 定义对数概率函数
def target_log_prob_fn(beta, alpha, sigma):
    return distribution.log_prob(beta=beta, alpha=alpha, sigma=sigma, y=y)

# 定义我们将用于采样的 HMC 核
hmc_kernel = tfp.mcmc.HamiltonianMonteCarlo(
    target_log_prob_fn=target_log_prob_fn,
    step_size=self.step_size,
   num_leapfrog_steps=self.n_leapfrog
)

# 我们可以使用自适应 HMC 来自动调整核步长
if self.adaptive:
    adaptive_hmc = tfp.mcmc.SimpleStepSizeAdaptation(
        inner_kernel=hmc_kernel,
        num_adaptation_steps=int(self.n_burnin * 0.8)
    )
. . .
```

现在设置完成，我们可以运行采样器了。为此，我们调用`mcmc.sample_chain()`函数，传入我们的HMC参数、模型参数的初始状态以及我们的HMC采样器。然后运行采样，它返回`states`（包含我们的参数样本）和`kernel_results`（包含有关采样过程的一些信息）。我们这里关心的信息与接受样本的比例有关。如果采样器运行成功，我们将有一个良好的接受样本比例（表明接受率高）。如果不成功，我们的接受率将会很低（甚至可能是0%！），我们可能需要调整采样器参数。我们将其打印到控制台，以便监控接受率（我们将`sample_chain()`调用包装在`run_chain()`函数中，以便扩展为使用多个链进行采样）：

```python
# 如果我们定义一个函数，就可以将其扩展为多个链。
@tf.function
def run_chain():
    states, kernel_results = tfp.mcmc.sample_chain(
            num_results=self.n_samples,
            num_burnin_steps=self.n_burnin,
            current_state=[
                tf.zeros((X.shape[1],1), name='init_model_coeffs'),
               tf.zeros((1), name='init_bias'),
               tf.ones((1), name='init_noise'),
           ],
           kernel=hmc_kernel
       )
   return states, kernel_results

print(f'Running HMC with {self.n_samples} samples.')
states, kernel_results = run_chain()

print('Completed HMC sampling.')
coeffs, bias, noise_std = states
accepted_samples = kernel_results.is_accepted[self.n_burnin:]
acceptance_rate = 100*np.mean(accepted_samples)
# 打印接受率 - 如果这个值很低，我们需要检查我们的
# HMC 参数
print('Acceptance rate: %0.1f%%' % (acceptance_rate))
```

一旦运行完采样器，我们就可以获取模型参数了。我们从预烧期之后的样本中取出它们，并将其分配给类变量，以便后续用于推断：

#### 步骤6：推断

我们需要做的最后一件事是实现一个函数，利用联合分布中学到的参数进行预测。为此，我们将定义两个函数：`get_pred_dist()`，用于根据输入获取后验预测分布；以及`predict()`，它将调用`get_pred_dist()`并从我们的后验分布中计算均值（$\mu$）和标准差（$\sigma$）：

```python
def get_pred_dist(self, X):
    predictions = (tf.matmul(X, tf.transpose(self.model_coeffs)) +
                   self.bias[:,0])
    noise = (self.noise_std[:,0] *
             tf.random.normal([self.noise_std.shape[0]]))
    return predictions + noise

def predict(self, X):
    X = tf.convert_to_tensor(self.get_basis(X), dtype=dtype)
    pred_dist = np.zeros((X.shape[0], self.model_coeffs.shape[0]))
    X = tf.reshape(X, (-1, 1, X.shape[1]))
    for i in range(X.shape[0]):
        pred_dist[i,:] = self.get_pred_dist(X[i,:])

    y_pred = np.mean(pred_dist, axis=1)
    y_std = np.std(pred_dist, axis=1)
    return y_pred, y_std
```

就这样！我们的BLL（贝叶斯最后层）实现完成了！通过这个类，我们拥有了一种强大且原理清晰的方法，即利用神经网络的倒数第二层作为基函数进行贝叶斯回归，从而获得贝叶斯不确定性估计。使用它很简单，只需传入我们的模型并定义我们希望用作基函数的层即可：

```python
bll = BayesianLastLayer(model, 'layer_2')

bll.fit(X_train, y_train)

y_pred, y_std = bll.predict(X_test)
```

虽然这是一个强大的工具，但它并不总是适合手头的任务。你可以自己尝试一下：尝试创建一个具有更大嵌入层的模型。随着层大小的增加，你应该会开始看到采样器的接受率下降。一旦它变得足够大，接受率甚至可能降至0%。因此，我们需要调整采样器的参数：减小步长、增加样本数量以及增加预烧样本的数量。随着嵌入维度的增长，要获得具有代表性的分布样本集变得越来越困难。

对于某些应用来说，这不是问题，但在处理复杂、高维数据时，这很快就会成为问题。在计算机视觉、语音处理和分子建模等领域的应用都依赖于高维嵌入。这里的一个解决方案是进一步降低这些嵌入的维度，例如通过降维。但这样做可能会对这些编码产生不可预测的影响：实际上，通过降低维度，你可能会无意中移除不确定性来源，从而导致质量较差的不确定性估计。

那么，我们能做什么呢？幸运的是，我们还可以采用一些其他最后层的方案。接下来，我们将了解如何使用最后层dropout来近似此处介绍的贝叶斯线性回归方法。

### 6.4.2 最后一层 MC dropout

在本章前面，我们看到了如何在测试时使用dropout来获得模型预测的分布。在这里，我们将这个概念与最后层不确定性的概念结合起来：添加一个MC dropout层，但仅作为我们添加到预训练网络中的单个层。

#### 步骤 1：连接我们的基础模型

与贝叶斯最后层方法类似，我们首先需要获取模型倒数第二层的输出：

```python
basis_func = Model(inputs=model.input,
                  outputs=model.get_layer('layer_2').output)
```

#### 步骤 2：添加一个 MC dropout 层

现在，我们不再实现贝叶斯回归器，而是直接实例化一个新的输出层，该层对倒数第二层应用dropout：

```python
ll_dropout = Sequential()
ll_dropout.add(layers.Dropout(0.25))
ll_dropout.add(layers.Dense(1, input_dim=8, activation='relu', name='dropout_layer'))
```

#### 步骤 3：训练 MC dropout 最后层

因为我们现在添加了一个新的最终层，所以需要运行额外的训练步骤，以便它能学会从倒数第二层到新输出的映射；但由于我们的原始模型承担了所有主要工作，这个训练过程既计算便宜又运行迅速：

```python
ll_dropout.compile(optimizer=optimizers.Adam(),
                loss=losses.MeanSquaredError(),
                metrics=[metrics.RootMeanSquaredError()],)
num_epochs = 50
ll_dropout.fit(basis_func.predict(X_train), y_train, epochs=num_epochs)
```

#### 步骤 4：获取不确定性

现在我们的最后层已经训练好了，我们可以实现一个函数，通过多次前向传播我们的MC dropout层来获取预测的均值和标准差；第3行之后的代码在本章前面已经见过，第2行只是获取我们原始模型倒数第二层的输出：

```python
def predict_ll_dropout(X, basis_func, ll_dropout, nb_inference):
    basis_feats = basis_func(X)
    ll_pred = [ll_dropout(basis_feats, training=True) for _ in range(nb_inference)]
    ll_pred = np.stack(ll_pred)
    return ll_pred.mean(axis=0), ll_pred.std(axis=0)
```

#### 步骤 5：推断

剩下的就是调用这个函数，获取我们新模型的输出，并附带不确定性估计：

```python
y_pred, y_std = predict_ll_dropout(X_test, basis_func, ll_dropout, 50)
```

最后层MC迄今为止是从预训练网络获取不确定性估计最简单的方法之一。与标准的MC dropout不同，它不需要从头训练模型，因此你可以事后将其应用于已经训练好的网络。此外，与其他最后层方法不同，它可以通过几个直接明了的步骤实现，这些步骤从未偏离TensorFlow的标准API。

### 6.4.3 最后层方法回顾

最后层方法是当你需要从预训练网络获取不确定性估计时的绝佳工具。考虑到神经网络训练可能多么昂贵和耗时，无需仅仅因为需要一些预测不确定性就从头开始，这是很好的。此外，鉴于越来越多的机器学习从业者依赖于最先进的预训练模型，这类技术是事后纳入模型不确定性的实用方法。

但最后层方法也有缺点。与其他方法不同，我们依赖的是一个相当有限的方差来源：模型的倒数第二层。这限制了我们可以在模型输出上诱发的随机性程度，这意味着我们可能面临预测过于自信的风险。在使用最后层方法时请牢记这一点，如果你看到过度自信的明显迹象，请考虑使用更全面的方法来获取你的预测不确定性。

## 6.5 总结

在本章中，我们已经看到熟悉的机器学习和深度学习概念如何被用来开发具有预测不确定性的模型。我们还看到，通过相对较小的修改，我们可以为预训练模型添加不确定性估计。这意味着我们可以超越标准神经网络的点估计方法：利用不确定性来获得关于模型性能的宝贵见解，并允许我们开发更稳健的应用程序。

然而，与*第5章*中介绍的方法一样，所有技术都有其优缺点。例如，最后层方法可能赋予我们向任何模型添加不确定性的灵活性，但它们受限于模型已经学习到的表示。这可能导致非常低方差的输出，从而产生一个过度自信的模型。同样，虽然集成方法允许我们捕捉网络每一层的方差，但它们代价高昂，需要我们拥有多个网络，而不仅仅是一个。

在下一章中，我们将更详细地探讨这些方法的优势与不足，并学习如何解决其中一些局限性。

## 7 贝叶斯深度学习的实际考虑因素

在过去的两章——*第5章*和*第6章*中，我们已经了解了一系列便于对神经网络进行贝叶斯推断的方法。*第5章*介绍了专门构建的贝叶斯神经网络近似方法，而*第6章*则展示了如何使用机器学习的标准工具箱为模型添加不确定性估计。这些方法体系各有其优势和不足。在本章中，我们将探讨这些差异在实际场景中的一些表现，以帮助你理解如何为当前任务选择最佳方法。

我们还将审视不同的不确定性来源，这可以增进你对数据的理解，或帮助你根据不确定性的来源选择不同的处理路径。例如，如果模型不确定是因为输入数据本身含有噪声，你可能希望将数据交由人工审查。然而，如果模型不确定是因为遇到了前所未见的输入数据，那么将这类数据添加到模型中可能有助于其降低在此类数据上的不确定性。

贝叶斯深度学习技术可以帮助你区分这些不同的不确定性来源。以下章节将涵盖这些主题：

- 平衡不确定性质量与计算考量

- BDL 与不确定性来源

## 7.1 技术要求

要完成本章的实践任务，你需要一个配备SciPy和scikit-learn工具栈的Python 3.8环境，并安装以下额外的Python包：

- TensorFlow 2.0

- TensorFlow Probability

本书的所有代码都可以在本书的GitHub仓库中找到：https://github.com/PacktPublishing/Enhancing-Deep-Learning-with-Bayesian-Inference。

## 7.2 平衡不确定性质量与计算考量

虽然贝叶斯方法具有诸多优势，但在内存和计算开销方面也需要权衡取舍。这些考量在选择最适合实际应用的方法时起着至关重要的作用。

本节中，我们将审视不同方法在性能和不确定性质量方面的权衡，并学习如何使用TensorFlow的分析工具来衡量不同模型相关的计算成本。

### 7.2.1 设置我们的实验

为了评估不同模型的性能，我们需要几个不同的数据集。其中之一是加州住房数据集，它由scikit-learn提供。我们将使用的其他数据集常用于比较不确定性模型的论文中：葡萄酒质量数据集和混凝土抗压强度数据集。让我们来看看这些数据集的构成：

- **加州住房**：该数据集包含源于1990年加州人口普查的加州不同地区的若干特征。因变量是房屋价值，以每个街区的房屋中位值提供。在较早的论文中，你会看到使用波士顿住房数据集；由于波士顿住房数据集的伦理问题，现在更倾向于使用加州住房数据集。

- **葡萄酒质量**：葡萄酒质量数据集包含与多种葡萄酒化学成分相关的特征。我们要预测的值是葡萄酒的主观质量。

- **混凝土抗压强度**：混凝土抗压强度数据集的特征描述了用于混合混凝土的成分，每个数据点代表一种不同的混凝土混合物。因变量是混凝土的抗压强度。

以下实验将使用本书GitHub仓库（https://github.com/PacktPublishing/Bayesian-Deep-Learning）中的代码，我们在之前的章节中已经以各种形式见过它。该示例假设我们是在此仓库内运行代码。

#### 导入依赖项

像往常一样，我们将从导入依赖项开始：

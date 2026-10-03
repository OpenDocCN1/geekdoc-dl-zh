
# 基于能量的模型（EBM）

`class Buffer` 是一个用于存储和采样生成图像的缓冲区类，其定义如下：

```python
class Buffer:
    def __init__(self, model):
        super().__init__()
        self.model = model
        self.examples = [
            tf.random.uniform(shape = (1, 32, 32, 1)) * 2 - 1
            for _ in range(128)
        ] 

    def sample_new_exmps(self, steps, step_size, noise):
        n_new = np.random.binomial(128, 0.05) 
        rand_imgs = (
            tf.random.uniform((n_new, 32, 32, 1)) * 2 - 1
        )
        old_imgs = tf.concat(
            random.choices(self.examples, k=128-n_new), axis=0
        ) 
        inp_imgs = tf.concat([rand_imgs, old_imgs], axis=0)
        inp_imgs = generate_samples(
            self.model, inp_imgs, steps=steps, step_size=step_size, noise = noise
        ) 
        self.examples = tf.split(inp_imgs, 128, axis = 0) + self.examples 
        self.examples = self.examples[:8192]
        return inp_imgs
```

![1](img/#ch07.xhtml_co_energy_based_models_CO3-1)

采样缓冲区使用一批随机噪声进行初始化。

![2](img/#ch07.xhtml_co_energy_based_models_CO3-2)

平均而言，每次有 5%的观测值是从头生成的（即随机噪声）。

![3](img/#ch07.xhtml_co_energy_based_models_CO3-3)

其余的则从现有缓冲区中随机抽取。

![4](img/#ch07.xhtml_co_energy_based_models_CO3-4)

将观测值连接起来，并通过朗之万采样器运行。

![5](img/#ch07.xhtml_co_energy_based_models_CO3-5)

生成的样本被添加到缓冲区，缓冲区被修剪至最多 8,192 个观测值。

图 7-5 展示了对比散度的一个训练步骤。算法将真实观测值的分数向下推，将虚假观测值的分数向上拉，而不关心在每一步之后对这些分数进行归一化。

![](img/gdl2_0705.png)

## 图 7-5. 对比散度的一个步骤

我们可以在一个自定义的 Keras 模型中编写对比散度算法的训练步骤，如示例 7-6 所示。

### 示例 7-6. 使用对比散度训练的 EBM

```python
class EBM(models.Model):
    def __init__(self):
        super(EBM, self).__init__()
        self.model = model
        self.buffer = Buffer(self.model)
        self.alpha = 0.1
        self.loss_metric = metrics.Mean(name="loss")
        self.reg_loss_metric = metrics.Mean(name="reg")
        self.cdiv_loss_metric = metrics.Mean(name="cdiv")
        self.real_out_metric = metrics.Mean(name="real")
        self.fake_out_metric = metrics.Mean(name="fake")

    @property
    def metrics(self):
        return [
            self.loss_metric,
            self.reg_loss_metric,
            self.cdiv_loss_metric,
            self.real_out_metric,
            self.fake_out_metric
        ]

    def train_step(self, real_imgs):
        real_imgs += tf.random.normal(
            shape=tf.shape(real_imgs), mean = 0, stddev = 0.005
        ) 
        real_imgs = tf.clip_by_value(real_imgs, -1.0, 1.0)
        fake_imgs = self.buffer.sample_new_exmps(
            steps=60, step_size=10, noise = 0.005
        ) 
        inp_imgs = tf.concat([real_imgs, fake_imgs], axis=0)
        with tf.GradientTape() as training_tape:
            real_out, fake_out = tf.split(self.model(inp_imgs), 2, axis=0) 
            cdiv_loss = tf.reduce_mean(fake_out, axis = 0) - tf.reduce_mean(
                real_out, axis = 0
            ) 
            reg_loss = self.alpha * tf.reduce_mean(
                real_out ** 2 + fake_out ** 2, axis = 0
            ) 
            loss = reg_loss + cdiv_loss
        grads = training_tape.gradient(loss, self.model.trainable_variables) 
        self.optimizer.apply_gradients(
            zip(grads, self.model.trainable_variables)
        )
        self.loss_metric.update_state(loss)
        self.reg_loss_metric.update_state(reg_loss)
        self.cdiv_loss_metric.update_state(cdiv_loss)
        self.real_out_metric.update_state(tf.reduce_mean(real_out, axis = 0))
        self.fake_out_metric.update_state(tf.reduce_mean(fake_out, axis = 0))
        return {m.name: m.result() for m in self.metrics}

    def test_step(self, real_imgs): 
        batch_size = real_imgs.shape[0]
        fake_imgs = tf.random.uniform((batch_size, 32, 32, 1)) * 2 - 1
        inp_imgs = tf.concat([real_imgs, fake_imgs], axis=0)
        real_out, fake_out = tf.split(self.model(inp_imgs), 2, axis=0)
        cdiv = tf.reduce_mean(fake_out, axis = 0) - tf.reduce_mean(
            real_out, axis = 0
        )
        self.cdiv_loss_metric.update_state(cdiv)
        self.real_out_metric.update_state(tf.reduce_mean(real_out, axis = 0))
        self.fake_out_metric.update_state(tf.reduce_mean(fake_out, axis = 0))
        return {m.name: m.result() for m in self.metrics[2:]}

ebm = EBM()
ebm.compile(optimizer=optimizers.Adam(learning_rate=0.0001), run_eagerly=True)
ebm.fit(x_train, epochs=60, validation_data = x_test,)
```

![1](img/#ch07.xhtml_co_energy_based_models_CO4-1)

向真实图像添加少量随机噪声，以避免模型在训练集上过拟合。

![2](img/#ch07.xhtml_co_energy_based_models_CO4-2)

从缓冲区中采样一组虚假图像。

![3](img/#ch07.xhtml_co_energy_based_models_CO4-3)

将真实和虚假图像输入模型，以产生真实和虚假分数。

![4](img/#ch07.xhtml_co_energy_based_models_CO4-4)

对比散度损失就是真实观测值和虚假观测值分数之间的差异。

![5](img/#ch07.xhtml_co_energy_based_models_CO4-5)

添加正则化损失以避免分数变得过大。

![6](img/#ch07.xhtml_co_energy_based_models_CO4-6)

计算损失函数相对于网络权重的梯度，用于反向传播。

![7](img/#ch07.xhtml_co_energy_based_models_CO4-7)

`test_step`在验证期间使用，它计算一组随机噪声和训练集数据分数之间的对比散度。它可以作为模型训练效果的一个衡量标准（参见下一节）。

## 基于能量模型的分析

训练过程中的损失曲线和支持性指标如图 7-6 所示。

![](img/gdl2_0706.png)

## 图 7-6. EBM 训练过程的损失曲线和指标

首先，请注意在训练步骤中计算的损失在各个 epoch 中大致保持恒定且较小。虽然模型在不断改进，但缓冲区中生成图像的质量也在提高，而模型需要将这些图像与训练集中的真实图像进行比较，因此我们不应期望训练损失会显著下降。

因此，为了判断模型性能，我们还设置了一个验证过程，该过程不从缓冲区中采样，而是对一组随机噪声进行评分，并将其与训练集中的样本分数进行比较。如果模型在改进，我们应该看到对比散度随着 epoch 的增加而下降（即，它在区分随机噪声和真实图像方面变得更好），如图 7-6 所示。

从 EBM 生成新样本很简单，只需从初始状态（随机噪声）开始，运行朗之万采样器大量步骤即可，如示例 7-7 所示。观测值被强制*沿梯度下降*，遵循评分函数相对于输入的梯度，从而从噪声中生成合理的观测值。

### 示例 7-7. 使用 EBM 生成新观测值

```python
start_imgs = np.random.uniform(size = (10, 32, 32, 1)) * 2 - 1
gen_img = generate_samples(
    ebm.model,
    start_imgs,
    steps=1000,
    step_size=10,
    noise = 0.005,
    return_img_per_step=True,
)
```

经过 50 个训练周期后，采样器生成的一些观测值示例如图 7-7 所示。

![](img/gdl2_0707.png)

## 图 7-7. 使用 EBM 模型指导梯度下降的朗之万采样器生成的示例

我们甚至可以通过在朗之万采样过程中对当前观测值进行快照，来展示单个观测值的生成过程回放——如图 7-8 所示。

![](img/gdl2_0708.png)

## 图 7-8. 朗之万采样过程不同步骤的观测值快照

## 其他基于能量的模型

在前面的例子中，我们使用了通过对比散度训练并配备朗之万动力学采样器的深度 EBM。然而，早期的 EBM 模型并未使用朗之万采样，而是依赖其他技术和架构。

最早的 EBM 示例之一是*玻尔兹曼机*。^(6) 这是一种全连接的无向神经网络，其中二进制单元分为*可见*（*v*）和*隐藏*（*h*）两类。给定网络配置的能量定义如下：

$$E_{\theta}(v,h) = - \frac{1}{2}\left( {v^{T}Lv + h^{T}Jh + v^{T}Wh} \right)$$

其中*W*、*L*、*J*是模型学习到的权重矩阵。训练通过对比散度实现，但使用吉布斯采样在可见层和隐藏层之间交替进行，直到找到平衡状态。实际上，这种方法非常慢，且无法扩展到大量隐藏单元。

## 提示

参见 Jessica Stringham 的博客文章[“Python 中的吉布斯采样”](https://oreil.ly/tXmOq)，其中有一个关于吉布斯采样的优秀简单示例。

该模型的一个扩展是*受限玻尔兹曼机*（RBM），它移除了同类型单元之间的连接，从而创建了一个两层二分图。这使得 RBM 可以堆叠成*深度信念网络*，以建模更复杂的分布。然而，由于仍然需要混合时间较长的吉布斯采样，使用 RBM 建模高维数据仍然不切实际。

直到 2000 年代末，EBMs 才被证明在建模更多高维数据集方面具有潜力，并建立了一个构建深度 EBMs 的框架。^(7) 朗之万动力学成为 EBMs 的首选采样方法，后来演变为一种称为*分数匹配*的训练技术。这进一步发展为一类称为*去噪扩散概率模型*的模型，它们驱动了最先进的生成模型，如 DALL.E 2 和 ImageGen。我们将在第 8 章更详细地探讨扩散模型。

# 总结

基于能量的模型是一类生成模型，它利用能量评分函数——一个经过训练的神经网络，对真实观测值输出低分，对生成的观测值输出高分。计算该评分函数给出的概率分布需要除以一个难以处理的分母。EBMs 通过利用两个技巧来避免这个问题：用于训练网络的对比散度和用于采样新观测值的朗之万动力学。

能量函数通过最小化生成样本分数与训练数据分数之间的差异来训练，这种技术称为对比散度。可以证明这等同于最小化最大似然估计所要求的负对数似然，但不需要我们计算难以处理的归一化分母。在实践中，我们近似假样本的采样过程，以确保算法保持高效。

深度 EBMs 的采样通过朗之万动力学实现，该技术利用评分相对于输入图像的梯度，通过沿梯度小步更新输入，将随机噪声逐步转化为合理的观测值。这改进了早期方法，如受限玻尔兹曼机使用的吉布斯采样。

^(1) Yilun Du and Igor Mordatch, “Implicit Generation and Modeling with Energy-Based Models,” March 20, 2019, [*https://arxiv.org/abs/1903.08689*](https://arxiv.org/abs/1903.08689).

^(2) Prajit Ramachandran et al., “Searching for Activation Functions,” October 16, 2017, [*https://arxiv.org/abs/1710.05941v2*](https://arxiv.org/abs/1710.05941v2).

^(3) Max Welling and Yee Whye Teh, “Bayesian Learning via Stochastic Gradient Langevin Dynamics,” 2011, *[*https://www.stats.ox.ac.uk/~teh/research/compstats/WelTeh2011a.pdf*](https://www.stats.ox.ac.uk/~teh/research/compstats/WelTeh2011a.pdf)*

^(4) Geoffrey E. Hinton, “Training Products of Experts by Minimizing Contrastive Divergence,” 2002, *[*https://www.cs.toronto.edu/~hinton/absps/tr00-004.pdf*](https://www.cs.toronto.edu/~hinton/absps/tr00-004.pdf)*.

^(5) Oliver Woodford, “Notes on Contrastive Divergence,” 2006, [*https://www.robots.ox.ac.uk/~ojw/files/NotesOnCD.pdf*](https://www.robots.ox.ac.uk/~ojw/files/NotesOnCD.pdf).

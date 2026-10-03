
根据经验，[Ho et al. (2020)](https://arxiv.org/abs/2006.11239)发现，训练扩散模型使用一个忽略加权项的简化目标效果更好：

$$ \begin{aligned} L_t^\text{simple} &= \mathbb{E}_{t \sim [1, T], \mathbf{x}_0, \boldsymbol{\epsilon}_t} \Big[\|\boldsymbol{\epsilon}_t - \boldsymbol{\epsilon}_\theta(\mathbf{x}_t, t)\|² \Big] \\ &= \mathbb{E}_{t \sim [1, T], \mathbf{x}_0, \boldsymbol{\epsilon}_t} \Big[\|\boldsymbol{\epsilon}_t - \boldsymbol{\epsilon}_\theta(\sqrt{\bar{\alpha}_t}\mathbf{x}_0 + \sqrt{1 - \bar{\alpha}_t}\boldsymbol{\epsilon}_t, t)\|² \Big] \end{aligned} $$

最终简单目标是：

$$ L_\text{simple} = L_t^\text{simple} + C $$

其中`C`是一个不依赖于`θ`的常数。

![](img/61fa9540b9f4cca1c9d3a0857e0111e8.png)

图 4\. DDPM 中的训练和采样算法（图片来源：[Ho et al. 2020](https://arxiv.org/abs/2006.11239)）

### 噪声条件评分网络（NCSN）的连接

[Song & Ermon (2019)](https://arxiv.org/abs/1907.05600)提出了一种基于评分的生成建模方法，其中样本是通过使用评分匹配估计的数据分布梯度的 Langevin 动力学生成的。每个样本`x`的密度概率的评分定义为其梯度`∇ₓ log q(x)`。训练一个评分网络`s_θ: ℝᴰ → ℝᴰ`来估计它，`s_θ(x) ≈ ∇ₓ log q(x)`。

为了使其在深度学习环境中适用于高维数据，他们提出使用*去噪分数匹配*（[Vincent, 2011](http://www.iro.umontreal.ca/~vincentp/Publications/smdae_techreport.pdf)）或*切片分数匹配*（使用随机投影；[Song et al., 2019](https://arxiv.org/abs/1905.07088)）。去噪分数匹配向数据`q(x̃ | x)`添加预先指定的小噪声，并用分数匹配估计`q(x̃)`。

回顾 Langevin 动力学可以使用迭代过程中的分数`∇ₓ log q(x)`从概率密度分布中采样数据点。

然而，根据流形假设，大多数数据预计会集中在低维流形中，即使观察到的数据可能看起来只是任意高维的。这对分数估计带来了负面影响，因为数据点无法覆盖整个空间。在数据密度较低的区域，分数估计不太可靠。通过向扰动数据分布添加一点高斯噪声，使其覆盖整个空间`ℝᴰ`，得分估计网络的训练变得更加稳定。[Song & Ermon (2019)](https://arxiv.org/abs/1907.05600) 通过用*不同水平*的噪声扰动数据并训练一个噪声条件的分数网络来*联合*估计不同噪声水平下所有扰动数据的分数。

增加噪声水平的时间表类似于前向扩散过程。如果我们使用扩散过程的注释，得分近似为`s_θ(x_t, t) ≈ ∇_{x_t} log q(x_t)`。给定高斯分布`x ~ N(μ, σ²I)`，我们可以将其密度函数的导数写为`∇ₓlog p(x) = ∇ₓ(-1/(2σ²)(x - μ)²) = -(x - μ)/σ² = -ε/σ`，其中`ε ~ N(0, I)`。回顾`q(x_t | x₀) ~ N(√ᾱ_t x₀, (1 - ᾱ_t)I)`，因此：

$$ \mathbf{s}_\theta(\mathbf{x}_t, t) \approx \nabla_{\mathbf{x}_t} \log q(\mathbf{x}_t) = \mathbb{E}_{q(\mathbf{x}_0)} [\nabla_{\mathbf{x}_t} q(\mathbf{x}_t \vert \mathbf{x}_0)] = \mathbb{E}_{q(\mathbf{x}_0)} \Big[ - \frac{\boldsymbol{\epsilon}_\theta(\mathbf{x}_t, t)}{\sqrt{1 - \bar{\alpha}_t}} \Big] = - \frac{\boldsymbol{\epsilon}_\theta(\mathbf{x}_t, t)}{\sqrt{1 - \bar{\alpha}_t}} $$

## `β_t` 的参数化

在[Ho et al. (2020)](https://arxiv.org/abs/2006.11239)中，前向方差被设置为一系列线性增加的常数，从`β₁ = 10⁻⁴`到`β_T = 0.02`。它们相对于归一化的图像像素值在`[-1, 1]`之间是相对较小的。他们的实验中扩散模型展示了高质量的样本，但仍无法达到其他生成模型的竞争性模型对数似然。

[Nichol & Dhariwal (2021)](https://arxiv.org/abs/2102.09672) 提出了几种改进技术，以帮助扩散模型获得更低的负对数似然。其中一种改进是使用基于余弦的方差调度。调度函数的选择可以是任意的，只要它在训练过程中提供了接近线性的下降，并在`t = 0`和`t = T`附近有微妙的变化。

$$ \beta_t = \text{clip}(1-\frac{\bar{\alpha}_t}{\bar{\alpha}_{t-1}}, 0.999) \quad\bar{\alpha}_t = \frac{f(t)}{f(0)}\quad\text{其中 }f(t)=\cos\Big(\frac{t/T+s}{1+s}\cdot\frac{\pi}{2}\Big)² $$

其中小偏移`s`是为了防止`β_t`在接近`t = 0`时过小。

![](img/d21b9c8cb66229d84465a132933a605c.png)

图 5. 在训练过程中比较`β_t`的线性和基于余弦的调度。（图片来源：[Nichol & Dhariwal, 2021](https://arxiv.org/abs/2102.09672)）

## 反向过程方差`Σ_θ`的参数化

[Ho et al. (2020)](https://arxiv.org/abs/2006.11239) 选择将`β_t`固定为常数，而不是使其可学习，并设置`Σ_θ(x_t, t) = σ_t²I`，其中`σ_t`不是可学习的，而是设置为`β_t`或`β̃_t = (1 - ᾱ_{t-1})/(1 - ᾱ_t) · β_t`。因为他们发现学习对角方差`Σ_θ`会导致不稳定的训练和较差的样本质量。

[Nichol & Dhariwal (2021)](https://arxiv.org/abs/2102.09672) 提出学习`Σ_θ(x_t, t)`作为`β_t`和`β̃_t`之间的插值，通过模型预测一个混合向量`v`：

$$ \boldsymbol{\Sigma}_\theta(\mathbf{x}_t, t) = \exp(\mathbf{v} \log \beta_t + (1-\mathbf{v}) \log \tilde{\beta}_t) $$

但是，简单的目标函数`L_simple`不依赖于`Σ_θ`。为了增加依赖性，他们构建了一个混合目标函数`L_hybrid = L_simple + λL_VLB`，其中`λ = 0.001`很小，并在`L_VLB`项中停止`μ_θ`的梯度，使得`L_VLB`只引导`Σ_θ`的学习。实证上，他们观察到`L_VLB`很难优化，可能是由于梯度噪声，因此他们建议使用时间平均平滑版本的`L_VLB`进行重要性采样。

![](img/883d1e7e803f161911cbbd7c52c4bda9.png)

图 6\. 改进的 DDPM 与其他基于似然的生成模型的负对数似然度比较。NLL 以 bits/dim 为单位报告。（图片来源：[Nichol & Dhariwal, 2021](https://arxiv.org/abs/2102.09672)）

# 加速扩散模型采样

沿着逆扩散过程的马尔可夫链生成 DDPM 的样本非常缓慢，因为`T`可以达到一千步甚至更多。来自 [Song 等人 2020](https://arxiv.org/abs/2010.02502) 的一条数据： “例如，从 DDPM 生成尺寸为 32 × 32 的 50k 张图像大约需要 20 小时，但从 Nvidia 2080 Ti GPU 上的 GAN 中生成这些图像不到一分钟。”

一种简单的方法是通过运行分层采样计划 ([Nichol & Dhariwal, 2021](https://arxiv.org/abs/2102.09672))，每`⌈T/S⌉`步进行一次采样更新，将过程从`T`减少到`S`步。用于生成的新采样计划是`{τ₁, ..., τ_S}`，其中`τ₁ < τ₂ < ... < τ_S ∈ [1, T]`，且`S < T`。

对于另一种方法，让我们将`q_σ(x_{t-1} | x_t, x₀)`重新参数化为由所需标准差`σ_t`参数化，根据 nice property：

$$ \begin{aligned} \mathbf{x}_{t-1} &= \sqrt{\bar{\alpha}_{t-1}}\mathbf{x}_0 + \sqrt{1 - \bar{\alpha}_{t-1}}\boldsymbol{\epsilon}_{t-1} \\ &= \sqrt{\bar{\alpha}_{t-1}}\mathbf{x}_0 + \sqrt{1 - \bar{\alpha}_{t-1} - \sigma_t²} \boldsymbol{\epsilon}_t + \sigma_t\boldsymbol{\epsilon} \\ &= \sqrt{\bar{\alpha}_{t-1}}\mathbf{x}_0 + \sqrt{1 - \bar{\alpha}_{t-1} - \sigma_t²} \frac{\mathbf{x}_t - \sqrt{\bar{\alpha}_t}\mathbf{x}_0}{\sqrt{1 - \bar{\alpha}_t}} + \sigma_t\boldsymbol{\epsilon} \\ q_\sigma(\mathbf{x}_{t-1} \vert \mathbf{x}_t, \mathbf{x}_0) &= \mathcal{N}(\mathbf{x}_{t-1}; \sqrt{\bar{\alpha}_{t-1}}\mathbf{x}_0 + \sqrt{1 - \bar{\alpha}_{t-1} - \sigma_t²} \frac{\mathbf{x}_t - \sqrt{\bar{\alpha}_t}\mathbf{x}_0}{\sqrt{1 - \bar{\alpha}_t}}, \sigma_t² \mathbf{I}) \end{aligned} $$

回想一下，在`q(x_{t-1} | x_t, x₀) = N(x_{t-1}; μ̃(x_t, x₀), β̃_t I)`中，因此我们有：

$$ \tilde{\beta}_t = \sigma_t² = \frac{1 - \bar{\alpha}_{t-1}}{1 - \bar{\alpha}_t} \cdot \beta_t $$

让`σ_t² = η · β̃_t`，这样我们可以调整`η ∈ ℝ⁺`作为一个超参数来控制采样的随机性。特殊情况下的`η = 0`使得采样过程*确定性*。这样的模型被命名为*去噪扩散隐式模型*（**DDIM**; [Song 等人，2020](https://arxiv.org/abs/2010.02502)）。DDIM 具有相同的边际噪声分布，但将噪声确定地映射回原始数据样本。

在生成过程中，我们只对`S`个扩散步骤`{τ₁, ..., τ_S}`进行采样，推断过程变为：

$$ q_{\sigma, \tau}(\mathbf{x}_{\tau_{i-1}} \vert \mathbf{x}_{\tau_t}, \mathbf{x}_0) = \mathcal{N}(\mathbf{x}_{\tau_{i-1}}; \sqrt{\bar{\alpha}_{t-1}}\mathbf{x}_0 + \sqrt{1 - \bar{\alpha}_{t-1} - \sigma_t²} \frac{\mathbf{x}_{\tau_i} - \sqrt{\bar{\alpha}_t}\mathbf{x}_0}{\sqrt{1 - \bar{\alpha}_t}}, \sigma_t² \mathbf{I}) $$

在实验中，所有模型都是在`T = 1000`个扩散步骤下训练的，他们观察到当`S`较小时，DDIM（`η = 0`）可以产生最高质量的样本，而当`S`较小时，DDPM（`η = 1`）的表现要差得多。当我们能够运行完整的反向马尔可夫扩散步骤时（`S = T = 1000`），DDPM 的表现更好。使用 DDIM，可以训练扩散模型达到任意数量的前向步骤，但在生成过程中只能从步骤的子集中进行采样。

![](img/946c7b57c35f8426e30d313e68517aca.png)

图 7\. CIFAR10 和 CelebA 数据集上的扩散模型的 FID 分数，包括`DDIM`（`η = 0`）和`DDPM`（`σ̂`）。（图片来源：[Song 等人，2020](https://arxiv.org/abs/2010.02502)）

与 DDPM 相比，DDIM 能够：

1. 使用更少的步骤生成更高质量的样本。
2. 具有“一致性”属性，因为生成过程是确定性的，这意味着在相同潜变量条件下的多个样本应该具有相似的高级特征。
3. 由于一致性，DDIM 可以在潜变量中进行语义上有意义的插值。

*潜扩散模型*（**LDM**；[Rombach & Blattmann 等人，2022](https://arxiv.org/abs/2112.10752)）在潜在空间而不是像素空间中运行扩散过程，使训练成本更低，推理速度更快。它受到这样的观察的启发，即图像的大多数位对感知细节有贡献，而在激进压缩后，语义和概念构成仍然存在。LDM 通过首先使用自动编码器去除像素级冗余，然后在学习到的潜变量上使用扩散过程来操作/生成语义概念，松散地分解了感知压缩和语义压缩。

![](img/51d67731ac66d23a98614b888d179141.png)

图 8\. 压缩率和失真之间的权衡图，说明两阶段压缩 - 感知和语义压缩。（图片来源：[Rombach & Blattmann 等人，2022](https://arxiv.org/abs/2112.10752)）


其中 $\mathbf{g}(\boldsymbol{\theta}) = \nabla f(\boldsymbol{\theta})$ 且 $\mathbf{F}(\boldsymbol{\theta}) = \nabla^2 f(\boldsymbol{\theta})$。这样，我们得到以下信赖域子问题：

$$
\begin{aligned} \text{maximize}_{\boldsymbol{\theta}} \quad & f(\boldsymbol{\theta}_k) + [\mathbf{g}(\boldsymbol{\theta}_k)]^\top (\boldsymbol{\theta} - \boldsymbol{\theta}_k) + \frac{1}{2} (\boldsymbol{\theta} - \boldsymbol{\theta}_k)^\top \mathbf{F}(\boldsymbol{\theta}_k) (\boldsymbol{\theta} - \boldsymbol{\theta}_k) \\ \text{s.t.} \quad & \|\boldsymbol{\theta} - \boldsymbol{\theta}_k\| \leq \delta_k^{(\text{TR})}. \end{aligned}
$$

### 8.4.1 KL散度与Fisher信息矩阵

本节回顾KL散度的定义及其性质。本节中的算法需要这些信息。

> **跨学科参考 8.3**
>
> **信息论：KL散度**

当我们讨论重要性采样的概念时，我们知道如果两个分布 $p(x)$ ($x \in \mathcal{X}$) 和 $q(x)$ ($x \in \mathcal{X}$) 满足性质：若 $p(x) > 0$ 则 $q(x) > 0$，我们称分布 $p$ 关于分布 $q$ 绝对连续（记为 $p \ll q$）。在此条件下，我们可以定义从 $q$ 到 $p$ 的KL散度 (KLD) 为

$$
d_{\text{KL}}(p \| q) \stackrel{\text{def}}{=} \mathbb{E}_{X \sim p} \left[ \ln \frac{p(X)}{q(X)} \right].
$$

从 $q$ 到 $p$ 的KL散度为0，当且仅当 $p$ 几乎处处等于 $q$。

本节将考虑 $d_{\text{KL}}(p(\boldsymbol{\theta}_k) \| p(\boldsymbol{\theta}))$，即从 $p(\boldsymbol{\theta})$ 到 $p(\boldsymbol{\theta}_k)$ 的KL散度，其中 $p(\boldsymbol{\theta})$ 和 $p(\boldsymbol{\theta}_k)$ 是两个形式相同但参数不同的分布。我们将考虑其在 $\boldsymbol{\theta} = \boldsymbol{\theta}_k$ 处的二阶近似。这个二阶近似直接与Fisher信息矩阵相关。

> **跨学科参考 8.4**
>
> **信息几何：Fisher信息矩阵**

考虑参数化分布 $p(x; \boldsymbol{\theta})$ ($x \in \mathcal{X}$)，其中 $\boldsymbol{\theta}$ 是参数。定义得分向量 $\nabla \ln p(X; \boldsymbol{\theta})$ 为对数似然函数 $\ln p(X; \boldsymbol{\theta})$ 关于参数 $\boldsymbol{\theta}$ 的梯度。我们可以证明得分向量的期望为 $\mathbf{0}$。（证明：$\mathrm{E}_{X \sim p(\boldsymbol{\theta})}[\nabla \ln p(X; \boldsymbol{\theta})] = \sum_x p(x; \boldsymbol{\theta}) \nabla \ln p(x; \boldsymbol{\theta}) = \sum_x \nabla p(x; \boldsymbol{\theta}) = \nabla \sum_x p(x; \boldsymbol{\theta}) = \nabla 1 = \mathbf{0}$。）因此，$\nabla \ln p(X; \boldsymbol{\theta})$ 的协方差可以表示为

$$
\mathbf{F} \stackrel{\text{def}}{=} \mathrm{E}_{X \sim p(\boldsymbol{\theta})}\left[\left[\nabla \ln p(X; \boldsymbol{\theta})\right]\left[\nabla \ln p(X; \boldsymbol{\theta})\right]^{\top}\right].
$$

矩阵 $\mathbf{F}$ 被称为 **Fisher信息矩阵 (FIM)**。

FIM具有以下性质：对数似然函数的负期望Hessian矩阵等于Fisher矩阵，即

$$
\mathbf{F} = -\mathrm{E}_{X}\left[\nabla^{2} \ln p(X; \boldsymbol{\theta})\right].
$$

（证明：对以下等式取期望

$$
\begin{aligned}
\nabla^{2} \ln p(X; \boldsymbol{\theta}) &= \nabla\left(\frac{\nabla p(X; \boldsymbol{\theta})}{p(X; \boldsymbol{\theta})}\right) \\
&= \frac{\left[\nabla^{2} p(X; \boldsymbol{\theta})\right] p(X; \boldsymbol{\theta}) - \left[\nabla p(X; \boldsymbol{\theta})\right]\left[p(X; \boldsymbol{\theta})\right]^{\top}}{p(X; \boldsymbol{\theta}) p(X; \boldsymbol{\theta})} \\
&= \frac{\nabla^{2} p(X; \boldsymbol{\theta})}{p(X; \boldsymbol{\theta})} - \left[\nabla \ln p(X; \boldsymbol{\theta})\right]\left[\nabla \ln p(X; \boldsymbol{\theta})\right]^{\top}.
\end{aligned}
$$

然后代入

$$
\begin{aligned}
\mathrm{E}_{X}\left[\frac{\nabla^{2} p(X; \boldsymbol{\theta})}{p(X; \boldsymbol{\theta})}\right] &= \sum_{x} p(x; \boldsymbol{\theta}) \frac{\nabla^{2} p(x; \boldsymbol{\theta})}{p(x; \boldsymbol{\theta})} \\
&= \sum_{x} \nabla^{2} p(x; \boldsymbol{\theta}) \\
&= \nabla^{2} \sum_{x} p(x; \boldsymbol{\theta}) \\
&= \nabla^{2} 1 \\
&= \mathbf{0}.
\end{aligned}
$$

证明完成。）

> **跨学科参考 8.5**
>
> **信息几何：KL散度的二阶近似**

$d_{\mathrm{KL}}(p(\boldsymbol{\theta}_k) \| p(\boldsymbol{\theta}))$ 在 $\boldsymbol{\theta} = \boldsymbol{\theta}_k$ 处的二阶近似为

$$
d_{\mathrm{KL}}(p(\boldsymbol{\theta}_k) \| p(\boldsymbol{\theta})) \approx \frac{1}{2}(\boldsymbol{\theta} - \boldsymbol{\theta}_k)^{\top} \mathbf{F}(\boldsymbol{\theta}_k)(\boldsymbol{\theta} - \boldsymbol{\theta}_k)
$$

其中 $\mathbf{F}(\boldsymbol{\theta}_k) = \mathrm{E}_{X \sim p(\boldsymbol{\theta}_k)}\left[\left[\nabla \ln p(X; \boldsymbol{\theta}_k)\right]\left[\nabla \ln p(X; \boldsymbol{\theta}_k)\right]^{\top}\right]$ 是FIM。（证明：要计算 $d_{\mathrm{KL}}(p(\boldsymbol{\theta}_k) \| p(\boldsymbol{\theta}))$ 在 $\boldsymbol{\theta} = \boldsymbol{\theta}_k$ 处的二阶近似，我们需要计算 $d_{\mathrm{KL}}(p(\boldsymbol{\theta}_k) \| p(\boldsymbol{\theta}))$、$\nabla d_{\mathrm{KL}}(p(\boldsymbol{\theta}_k) \| p(\boldsymbol{\theta}))$ 和 $\nabla^2 d_{\mathrm{KL}}(p(\boldsymbol{\theta}_k) \| p(\boldsymbol{\theta}))$ 在 $\boldsymbol{\theta} = \boldsymbol{\theta}_k$ 处的值。计算如下：

- $d_{\mathrm{KL}}(p(\boldsymbol{\theta}_k) \| p(\boldsymbol{\theta}))$ 在 $\boldsymbol{\theta} = \boldsymbol{\theta}_k$ 处的值：

$$
\left[d_{\mathrm{KL}}(p(\boldsymbol{\theta}_k) \| p(\boldsymbol{\theta}))\right]_{\boldsymbol{\theta}=\boldsymbol{\theta}_k} = \mathrm{E}_{p(\boldsymbol{\theta}_k)}\left[\ln p(\boldsymbol{\theta}_k) - \ln p(\boldsymbol{\theta}_k)\right] = 0.
$$

- $\nabla d_{\mathrm{KL}}(p(\boldsymbol{\theta}_k) \| p(\boldsymbol{\theta}))$ 在 $\boldsymbol{\theta} = \boldsymbol{\theta}_k$ 处的值：由于

$$
d_{\mathrm{KL}}(p(\boldsymbol{\theta}_k) \| p(\boldsymbol{\theta})) = \mathrm{E}_{X \sim p(\boldsymbol{\theta}_k)}\left[\ln p(X; \boldsymbol{\theta}_k) - \ln p(X; \boldsymbol{\theta})\right],
$$

我们有

$$
\begin{aligned}
\nabla d_{\mathrm{KL}}(p(\boldsymbol{\theta}_k) \| p(\boldsymbol{\theta})) &= \mathrm{E}_{X \sim p(\boldsymbol{\theta}_k)}\left[-\nabla \ln p(X; \boldsymbol{\theta})\right] \\
&= \mathrm{E}_{X \sim p(\boldsymbol{\theta}_k)}\left[-\frac{\nabla p(X; \boldsymbol{\theta})}{p(X; \boldsymbol{\theta})}\right] \\
&= -\sum_{x} p(x; \boldsymbol{\theta}_k) \frac{\nabla p(x; \boldsymbol{\theta})}{p(x; \boldsymbol{\theta})}.
\end{aligned}
$$

因此，

$$
\begin{aligned}
\left[\nabla d_{\mathrm{KL}}(p(\boldsymbol{\theta}_k) \| p(\boldsymbol{\theta}))\right]_{\boldsymbol{\theta}=\boldsymbol{\theta}_k} &= -\sum_{x} p(x; \boldsymbol{\theta}_k) \frac{\nabla p(x; \boldsymbol{\theta}_k)}{p(x; \boldsymbol{\theta}_k)} \\
&= -\nabla \sum_{x} p(x; \boldsymbol{\theta}_k) \\
&= -\nabla 1 \\
&= \mathbf{0}.
\end{aligned}
$$

- $\nabla^2 d_{\mathrm{KL}}(p(\boldsymbol{\theta}_k) \| p(\boldsymbol{\theta}))$ 在 $\boldsymbol{\theta} = \boldsymbol{\theta}_k$ 处的值：显然，我们有

### 8.4.2 代理目标的信任域

性能差异引理告诉我们，可以使用与代理优势相关的 $l(\boldsymbol{\theta} | \boldsymbol{\theta}_k)$ 来近似回报期望 $g_{\pi}(\boldsymbol{\theta})$。虽然这种近似在 $\boldsymbol{\theta} = \boldsymbol{\theta}_k$ 附近是准确的，但当 $\boldsymbol{\theta}$ 远离 $\boldsymbol{\theta}_k$ 时，近似可能不准确。(Schulman, 2017: TRPO) 证明了

$$
g_{\pi}(\boldsymbol{\theta}) \geq l(\boldsymbol{\theta} | \boldsymbol{\theta}_k) - c \max_s d_{\mathrm{KL}}(\pi(\cdot | s; \boldsymbol{\theta}_k) \| \pi(\cdot | s; \boldsymbol{\theta})),
$$

其中 $c \stackrel{\text{def}}{=} \frac{4 \gamma}{(1 - \gamma)^2} \max_{s, a} |a_{\pi(\boldsymbol{\theta})}(s, a)|$。这个结果告诉我们，$l(\boldsymbol{\theta} | \boldsymbol{\theta}_k)$ 和 $g_{\pi}(\boldsymbol{\theta})$ 之间的误差是有限的。如果我们限制 $\pi(\cdot | s; \boldsymbol{\theta}_k)$ 和 $\pi(\cdot | s; \boldsymbol{\theta})$ 之间的 KL 散度，就可以控制这个误差。另一方面，

$$
l_c(\boldsymbol{\theta} | \boldsymbol{\theta}_k) \stackrel{\text{def}}{=} l(\boldsymbol{\theta} | \boldsymbol{\theta}_k) - c \max_s d_{\mathrm{KL}}(\pi(\cdot | s; \boldsymbol{\theta}_k) \| \pi(\cdot | s; \boldsymbol{\theta}))
$$

可以被视为 $g_{\pi}(\boldsymbol{\theta})$ 的一个下界。由于 $d_{\mathrm{KL}}(\pi(\cdot | s; \boldsymbol{\theta}_k) \| \pi(\cdot | s; \boldsymbol{\theta}))$ 在 $\boldsymbol{\theta} = \boldsymbol{\theta}_k$ 处的值和梯度均为零，这个下界仍然是 $g_{\pi}(\boldsymbol{\theta})$ 的一个近似，但它小于 $g_{\pi}(\boldsymbol{\theta})$。$g_{\pi}(\boldsymbol{\theta})$、$l(\boldsymbol{\theta} | \boldsymbol{\theta}_k)$ 和 $l_c(\boldsymbol{\theta} | \boldsymbol{\theta}_k)$ 之间的关系如图 8.2 所示。

在实践中，很难准确估计 $\max_s d_{\mathrm{KL}}(\pi(\cdot | s; \boldsymbol{\theta}_k) \| \pi(\cdot | s; \boldsymbol{\theta}))$。因此，我们可以使用期望

$$
\bar{d}_{\mathrm{KL}}(\pi(\cdot | s; \boldsymbol{\theta}_k) \| \pi(\cdot | s; \boldsymbol{\theta})) \stackrel{\text{def}}{=} \mathrm{E}_{S \sim \pi(\boldsymbol{\theta}_k)} \left[ d_{\mathrm{KL}}(\pi(\cdot | S; \boldsymbol{\theta}_k) \| \pi(\cdot | S; \boldsymbol{\theta})) \right]
$$

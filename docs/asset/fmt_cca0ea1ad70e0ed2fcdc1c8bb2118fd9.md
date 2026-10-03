
接下来，我们将 `\frac{1}{\beta}r(x,y)` 展开为 `\log \exp \frac{1}{\beta}r(x,y)`，并对等式 78 进行相同的操作。采用这种优化形式，我们需要实际求解最优策略 `\pi^*`。为此，让我们将上述优化视为 KL 距离：

```
\min_{\pi}\mathbb{E}_{x\sim\mathcal{D}}\left[\mathcal{D}_{\text{KL}} \left(\pi(y|x)||\frac{1}{Z(x)}\pi_{\text{ref}}(y|x)\exp\left(\frac{1}{\beta}r(x,y)\right) \right) - \log Z(x)\right] \qquad{(83)}
```

由于配分函数 `Z(x)` 不依赖于最终答案，我们可以忽略它。这使我们只剩下我们正在学习的策略与与配分相关的形式之间的 KL 距离，`\beta`，奖励和参考策略。吉布斯不等式告诉我们，当这两个量相等时，距离为 0，此时达到最小化！因此，我们得到一个最优策略：

```
\pi^*(y|x) = \pi(y|x) = \frac{1}{Z(x)}\pi_{\text{ref}}(y|x)\exp\left(\frac{1}{\beta}r(x,y)\right) \qquad{(84)}
```

## 2. 推导布拉德利-特里模型的目标函数

首先，回顾第七章关于奖励建模和第六章关于偏好数据的内容，了解人类偏好的布拉德利-特里模型是如何形成的：

```
\log \pi^*(y|x) = \log \left( \frac{1}{Z(x)}\pi_{\text{ref}}(y|x)\exp\left(\frac{1}{\beta}r^*(x,y)\right) \right)\qquad{(86)}
```

使用 `\log(abc) = \log a + \log b + \log c` 展开右侧：

```
\log \pi^*(y|x) = -\log Z(x) + \log \pi_{\text{ref}}(y|x) + \frac{1}{\beta}r^*(x,y)\qquad{(87)}
```

对 `r^*(x,y)` 进行重新排列以求解：


# 奖励边缘与直接对齐

## 损失函数定义

损失函数定义如下：

```
\mathcal{L}(\theta) = - \log \left( \sigma \left( r_{\theta}(y_c \mid x) - r_{\theta}(y_r \mid x) - m(y_c, y_r) \right) \right) \qquad{(30)}
```

其中 `m(y_c, y_r)` 是两个数据点之间的边缘，这两个数据点 `y_c` 和 `y_r` 代表了两个注释者之间评分的 delta 数值差异。这可以通过让注释者在数值尺度上对输出进行评分来实现，或者使用量化的排名方法，例如 [李克特量表](https://en.wikipedia.org/wiki/Likert_scale)。

## 应用与扩展

奖励边缘在直接对齐文献中得到了广泛的应用，例如奖励加权 DPO（Reward weighted DPO），“奖励感知偏好优化”（“Reward-aware Preference Optimization”，RPO），它将奖励模型得分整合到 DPO 损失的更新规则中 [[25]](ch021.xhtml#ref-adler2024nemotron)，或者具有回归损失公式中奖励 delta 加权的 REBEL [[166]](ch021.xhtml#ref-gao2024rebel)。

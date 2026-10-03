
```
Epoch   0 | Train Loss: 1.176 | Train Acc:  68.34% | Val Loss: 1.01 | Val Acc: 68.33%
Saving model for best loss
Epoch  10 | Train Loss: 0.509 | Train Acc:  88.63% | Val Loss: 0.48 | Val Acc: 88.70%
Saving model for best loss
Epoch  20 | Train Loss: 0.489 | Train Acc:  90.09% | Val Loss: 0.49 | Val Acc: 89.94%
Epoch  30 | Train Loss: 0.465 | Train Acc:  89.87% | Val Loss: 0.48 | Val Acc: 89.76%
Saving model for best loss
Epoch  40 | Train Loss: 0.448 | Train Acc:  89.81% | Val Loss: 0.44 | Val Acc: 90.15%
Saving model for best loss
Epoch  50 | Train Loss: 0.445 | Train Acc:  90.04% | Val Loss: 0.44 | Val Acc: 89.89%
Epoch  60 | Train Loss: 0.443 | Train Acc:  90.22% | Val Loss: 0.44 | Val Acc: 90.45%
Epoch  70 | Train Loss: 0.439 | Train Acc:  90.38% | Val Loss: 0.43 | Val Acc: 90.16%
Saving model for best loss
Epoch  80 | Train Loss: 0.426 | Train Acc:  90.57% | Val Loss: 0.43 | Val Acc: 90.41%
Saving model for best loss
Epoch  90 | Train Loss: 0.423 | Train Acc:  90.72% | Val Loss: 0.42 | Val Acc: 90.38%
Saving model for best loss
Epoch 100 | Train Loss: 0.418 | Train Acc:  90.72% | Val Loss: 0.42 | Val Acc: 90.74%
Saving model for best loss
```

**测试门**

![](img/aafd311c4de76585c7a195f01bb03f01.png)

👉🏻完整的代码也可以通过我的 GitHub 获得。

**结论**

从计算结果可以看出，GAT 模型与 GCN 相比收敛较慢，训练/验证精度略低于 GCN。然而，从验证数据(标记数据)构建的混淆矩阵显示，召回度量从 0.45 (GCN)提高到 0.67 (GAT)。因此，GAT 模型比 GCN 模型更清楚地识别欺诈者，但对合法案件也更严格。对包含 157205 个样本的未标记数据的测试表明，在 GCN 的情况下，只有 6 %的欺诈案件，而在 GAT 的情况下，这一数量约为 18 %。

**参考文献**

1. 布朗斯坦 m .等人，几何深度学习:超越欧几里德数据(2017)，IEEE SIG PROC MAG，https://arxiv.org/pdf/1611.08097.pdf
2. Kipf T. N .，Welling M .利用图卷积网络的半监督分类(2017)，https://arxiv.org/pdf/1609.02907.pdf [ICLR](https://arxiv.org/pdf/1609.02907.pdf)
3. 周军等，图形神经网络:方法与应用综述(2020)，人工智能开放，第 1 卷，https://doi.org/10.1016/j.aiopen.2021.01.001
4. Velickovic P .等人，图形注意力网络(2018)，https://arxiv.org/pdf/1710.10903.pdf ICLR

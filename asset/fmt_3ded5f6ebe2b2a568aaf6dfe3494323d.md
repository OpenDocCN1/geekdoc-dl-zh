
# 决策变压器

决策变压器将强化学习问题形式化为*条件序列建模*的过程，输出基于期望回报、过去状态和动作的最优动作。因此，使用 Transformer 架构变得直观。决策变压器用于[离策略强化学习](https://lilianweng.github.io/posts/2018-02-19-rl-overview/#key-concepts)，其中模型只能访问由其他策略收集的固定轨迹集合。

为了鼓励模型学习如何行动以实现期望回报，它将模型提供的期望未来回报`$\hat{R} = \sum_{t’=t}^T r_{t’}$`而不是当前奖励。轨迹由三元组列表（回报到目标`$\hat{R}_t$`、状态`$s_t$`、动作`$a_t$`）组成，并用作 Transformer 的输入序列：

```
$$ \tau = (\hat{R}_1, s_1, a_1, \hat{R}_2, s_2, a_2, \dots, \hat{R}_T, s_T, a_T) $$
```

为了提取令牌嵌入，添加并训练了三个线性层，分别用于回报、状态和动作。预测头学习预测与输入令牌`$s_t$`对应的动作`$a_t$`。训练使用交叉熵损失用于离散动作或均方误差用于连续动作。在实验中发现，预测状态或回报对于提高性能并没有帮助。

实验将 DT 与几种无模型强化学习算法基线进行了比较，并显示：

+ 在数据稀缺的情况下，决策变压器比行为克隆更有效率；
+ 决策变压器（**DT**; [Chen 等人 2021](https://arxiv.org/abs/2106.01345)）很好地建模了回报的分布；
+ 拥有长期上下文对于获得良好结果至关重要；
+ 决策变压器可以处理稀疏奖励。

## 引用

引用为：

> Weng, Lilian. (2023 年 1 月). 变压器家族版本 2.0\. Lil’Log. https://lilianweng.github.io/posts/2023-01-27-the-transformer-family-v2/.

或

```py
@article{weng2023transformer,
  title   = "The Transformer Family Version 2.0",
  author  = "Weng, Lilian",
  journal = "lilianweng.github.io",
  year    = "2023",
  month   = "Jan",
  url     = "https://lilianweng.github.io/posts/2023-01-27-the-transformer-family-v2/"
} 
```

## 参考文献

[1] Ashish Vaswani 等人。[“注意力机制就是你所需要的一切。”](http://papers.nips.cc/paper/7181-attention-is-all-you-need.pdf) NIPS 2017。

[2] Rami Al-Rfou 等人。[“使用更深的自注意力进行字符级语言建模。”](https://arxiv.org/abs/1808.04444) AAAI 2019。

[3] Olah & Carter，[“注意力和增强循环神经网络”](http://doi.org/10.23915/disti)，Distill，2016 年。

[4] Sainbayar Sukhbaatar 等人。[“变压器中的自适应注意力跨度”](https://arxiv.org/abs/1905.07799)。ACL 2019。

[5] Rewon Child 等人。[“使用稀疏 Transformer 生成长序列”](https://arxiv.org/abs/1904.10509) arXiv:1904.10509 (2019)。

[6] Nikita Kitaev 等人 [“Reformer: 高效 Transformer”](https://arxiv.org/abs/2001.04451) ICLR 2020 年。

[7] Alex Graves. [“适应循环神经网络的计算时间”](https://arxiv.org/abs/1603.08983)

[8] Niki Parmar 等人 [“图像 Transformer”](https://arxiv.org/abs/1802.05751) ICML 2018 年。

[9] Zihang Dai 等人 [“Transformer-XL：超越固定长度上下文的关注语言模型。”](https://arxiv.org/abs/1901.02860) ACL 2019 年。

[10] Aidan N. Gomez 等人 [“可逆残差网络：无需存储激活的反向传播”](https://arxiv.org/abs/1707.04585) NIPS 2017 年。

[11] Mostafa Dehghani 等人 [“通用 Transformer”](https://arxiv.org/abs/1807.03819) ICLR 2019 年。

[12] Emilio Parisotto 等人 [“用于强化学习的稳定 Transformer”](https://arxiv.org/abs/1910.06764) arXiv:1910.06764 (2019 年)。

[13] Rae 等人 [“用于长距离序列建模的压缩 Transformer。”](https://arxiv.org/abs/1911.05507) 2019 年。

[14] Press 等人 [“短训练，长测试：具有线性偏差的注意力使输入长度外推成为可能。”](https://arxiv.org/abs/2108.12409) ICLR 2022 年。

[15] Wu 等人 [“DA-Transformer: 距离感知 Transformer”](https://aclanthology.org/2021.naacl-main.166) 2021 年。

[16] Elabyad 等人 [“深度自适应 Transformer。”](https://arxiv.org/abs/1910.10073) ICLR 2020 年。

[17] Schuster 等人 [“自信的自适应语言建模”](https://arxiv.org/abs/2207.07061) 2022 年。

[18] Qiu 等人 [“用于长文档理解的分块自注意力”](https://arxiv.org/abs/1911.02972) 2019 年。

[19] Roy 等人 [“使用路由 Transformer 实现高效基于内容的稀疏注意力。”](https://arxiv.org/abs/2003.05997) 2021 年。

[20] Ainslie 等人 [“ETC: 在 Transformer 中编码长和结构化输入。”](https://aclanthology.org/2020.emnlp-main.19/) EMNLP 2019 年。

[21] Beltagy 等人 [“Longformer: 长文档 Transformer。”](https://arxiv.org/abs/2004/05150) 2020 年。

[22] Zaheer 等人 [“Big Bird: 用于更长序列的 Transformer。”](https://arxiv.org/abs/2007.14062) 2020 年。

[23] Wang 等人 [“Linformer: 具有线性复杂度的自注意力。”](https://arxiv.org/abs/2006.04768) arXiv 预印本 arXiv:2006.04768 (2020 年)。

[24] Tay 等人 2020 [“Sparse Sinkhorn Attention.”](https://arxiv.org/abs/2002.11296) ICML 2020 年。

[25] Peng 等人 [“随机特征注意力。”](https://arxiv.org/abs/2103.02143) ICLR 2021 年。

[26] Choromanski 等人 [“用表演者重新思考注意力。”](https://arxiv.org/abs/2009.14794) ICLR 2021 年。

[27] Khandelwal 等人 [“通过记忆实现泛化：最近邻语言模型。”](https://arxiv.org/abs/1911.00172) ICLR 2020 年。

[28] Yogatama 等人 [“自适应半参数语言模型。”](https://arxiv.org/abs/2102.02557) ACL 2021 年。

[29] Wu 等人 [“记忆 Transformer。”](https://arxiv.org/abs/2203.08913) ICLR 2022 年。

[30] Su 等人 [“Roformer: 带有旋转位置嵌入的增强 Transformer。”](https://arxiv.org/abs/2104.09864) arXiv 预印本 arXiv:2104.09864 (2021 年)。

[31] Shaw 等人 [“具有相对位置表示的自注意力。”](https://arxiv.org/abs/1803.02155) arXiv 预印本 arXiv:1803.02155 (2018).

[32] Tay 等人 [“高效 Transformer：一项调查。”](https://arxiv.org/abs/2009.06732) ACM 计算调查 55.6 (2022): 1-28.

[33] 陈等人，[“决策 Transformer：通过序列建模进行强化学习”](https://arxiv.org/abs/2106.01345) arXiv 预印本 arXiv:2106.01345 (2021).

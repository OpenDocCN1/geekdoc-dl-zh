
# 时间序列的模型监控

> 原文：<https://web.archive.org/web/https://neptune.ai/blog/model-monitoring-for-time-series>

模型监控是 CI/CD 管道的重要组成部分。它确保了一致性，并为部署的应用程序提供了健壮性。深度学习模型的一个主要问题是，它可能在开发阶段表现良好，但在部署时，它可能表现不佳，甚至可能失败。时间序列模型尤其如此，因为数据集中的变化可能非常快。

![ML meme](img/7904b2437c4d147f0e6d44fd02feb271.png)

Model monitoring for time series | [Source](https://web.archive.org/web/20230124065351/https://nimblebox.ai/blog/mlops-maintain-scale)

在本文中，我们将探讨时间序列预测模型，以实际了解我们如何监控它。这篇文章基于一个案例研究，它将使读者能够理解 ML 监控阶段的不同方面，并且同样地执行能够使 ML 模型性能监控在整个部署中保持一致的操作。

所以让我们开始吧。

## 模型监控过程:定义项目

在这篇文章的开始，我们将定义一个简单的项目或案例研究，在这里我们可以深入了解模型监控过程的细节。对于这个项目，我们将设计一个 ML 模型，它可以**预测**在不同商店出售的商品的单位销售额。我发现厄瓜多尔的大型杂货零售商 Corporación Favorita 在 [Kaggle](https://web.archive.org/web/20230124065351/https://www.kaggle.com/competitions/store-sales-time-series-forecasting) 为我们提供了他们的数据。

这个想法是利用一个准确的预测模型，帮助零售商通过在正确的时间提供正确的产品来取悦他们的客户。使用深度学习模型进行时间序列预测可以帮助零售商对其运营做出更明智的战略决策，并提高其在市场中的竞争力。

### 理解目标

该项目的目标是:

1. 使用 `Pytorch-Forecasting` 构建深度学习模型，这是一个完全致力于时间序列分析和预测的库
2. 在 [neptune.ai 仪表板](https://web.archive.org/web/20230124065351/https://docs.neptune.ai/tutorials/monitoring_training_live/)中监控训练期间的 ML 模型性能，包括其准确性和损失，例如
   - 对称平均绝对百分比误差
   - `mqf` 2 分布损失
   - 分位数损失
3. 监控硬件性能
4. 在部署后监控模型的性能，我们将使用深度检查来监控

### 描述数据

如前所述，我们将在 [Kaggle](https://web.archive.org/web/20230124065351/https://www.kaggle.com/competitions/store-sales-time-series-forecasting) 中使用 Corporación Favorita 提供的数据。该数据包括日期、商店、产品信息以及关于产品促销的信息。其他功能包括销售数字和补充信息。

[![The data provided by Corporación Favorita in Kaggle](img/7a1c84687c7e47ccf8c1b12cf2c79d91.png)](https://web.archive.org/web/20230124065351/https://i0.wp.com/neptune.ai/wp-content/uploads/2023/01/model-monitoring-for-time-series-2.png?ssl=1)

*Dataset | Source: Author*

数据很复杂，因为它包含不同类别的要素。有目标特征、静态分类特征、时变已知分类特征、时变已知真实特征、时变未知真实特征。

由于数据集中的复杂性，我们必须非常小心地选择适当的模型，在数据集中探索和发现模式和表示。

### 探索模型[理论上]

对于这个项目，我们将使用一个时间融合变压器或 `TFT`。`TFT` 是一种专门设计用于处理时序数据(如时间序列或自然语言)的神经网络架构。它结合了通常用于 NLP 任务的 transformer 架构。`TFT` 最初是在 2020 年的一篇论文中介绍的，该论文描述了一种用于时间序列分析的多时段预测方法，其中一个模型根据过去的数据进行训练，以预测未来。在多时段预测中，模型根据过去的数据进行训练，以预测未来。

![Multi-horizon forecasting ](img/ffffa9207716720cf3a4283c559f0d6e.png)

Multi-horizon forecasting | [Source](https://web.archive.org/web/20230124065351/https://ai.googleblog.com/2021/12/interpretable-deep-learning-for-time.html)

`TFT` 的基本构建模块由四个组件组成:

1. **门控机制:** 用于跳过架构中任何未使用的组件。这里使用 `gru`，它提供有效的信息流，提供自适应的深度和网络复杂性。它还可以适应广泛的数据集和场景。
2. **变量选择网络:** 该模块用于选择每个时间步的相关输入特征。
3. **静态协变量编码器:** 该编码器用于将静态元数据集成到网络中。元数据被编码成上下文向量，并且它被用于调节时间动态。
4. **时态处理:** 该组件负责两种类型的处理:
   - **时间相关处理** 其中 `LSTM` 被用于信息的本地处理。
   - **长期依赖关系** 被多头关注块捕获。
5. **预测区间:** 本质上是在给定的地平线上近似变量的可能性。这就是所谓的分位数预测。因此，`TFT` 不会产生回归模型中常见的特定值，而是在给定时间内提供一系列可能的结果。

也就是说，`TFT` 是预测该项目的销售的完美模型。数据本身有许多输入特征，一些是静态的，而另一些是时变的。监控这样一个系统可能具有挑战性，因为有许多功能会妨碍模型的性能。

![Illustration of multi-horizon forecasting with many inputs](img/20c841311628a1c7a9bd1b6012cf8bf5.png)

Multi-horizon forecasting with many inputs | [Source](https://web.archive.org/web/20230124065351/https://arxiv.org/pdf/1912.09363.pdf)

### 建立性能基线

模型性能必须在整个部署阶段保持一致。我们衡量模型一致性的方法是选择正确的性能指标，从而建立基线。

作者使用分位数损失来最小化分位数输出的误差。类似地，对于不同的层位长度 `H`，可以使用**均方误差**和**平均绝对误差**来计算模型的精度。

![The formula for mean squared error and mean absolute error](img/8fafdc742dc2913f981c2285677de8e6.png)

*Mean squared error and mean absolute error | [Source](https://web.archive.org/web/20230124065351/https://arxiv.org/pdf/2201.12886.pdf)*

有了度量标准，我们现在必须定义模型的基线性能。基准性能由两种方法定义:

1. **持久性:** 该基线使用前一时间点的变量值作为当前时间点的预测。这对于评估时间序列深度学习模型在预测任务中的性能非常有用，预测任务的目标是根据变量的过去值预测其未来值。
2. **基准模型:** 在某些情况下，将时间序列深度学习模型的性能与被视为该领域“基准”的成熟且广泛使用的模型进行比较可能是合适的。这可以给出模型相对于最先进的方法表现如何的感觉。

当我们一切从头开始时(在我们的情况下)，我们将使用第一种方法。在下一节中，我们将学习如何使用 `Pytorch-Forecasting` 定义基线模型。一般我们会用某些不同的配置对模型进行优化，这样可以得到不同的模型。然后，我们将选择最佳部署，其准确性将作为现有模型的基准。

部署后，我们将使用当前最佳模型监控模型性能，并检查数据漂移和模型漂移。

## 构建时间序列模型[py torch]

现在，让我们使用 [Pytorch 预测库](https://web.archive.org/web/20230124065351/https://pytorch-forecasting.readthedocs.io/en/stable/index.html)构建一个 `TFT` 时间序列模型。该库由 Jan Beitner 创建，用于预测时间序列，具有最先进的网络架构，如 `TFT`、`NHiTS`、`NBeats` 等。该库构建在 `Pytorch-Lightning` 之上，用于在 GPU 和 CPU 上进行可扩展的培训，并用于自动日志记录。

可以查看完整的[笔记本](https://web.archive.org/web/20230124065351/https://colab.research.google.com/drive/1uzWH9_y_9T3rDeUW0f2nNEzuW_gpLSsT?usp=sharing)。在本文中，我将只提供必要的组件。

让我们安装 `Pytorch-Forecasting` 并导入必要的库。

```py
!pip install pytorch-forecasting

import torch

import pytorch_lightning as pl

from pytorch_lightning.callbacks import EarlyStopping

from pytorch_forecasting import Baseline, TimeSeriesDataSet, TemporalFusionTransformer

from pytorch_forecasting.data import GroupNormalizer

from pytorch_forecasting.metrics import QuantileLoss
```

`Pytorch-Forecasting` 提供了一个名为 `TimeSeriesDataSet` 的数据集对象。其本质上根据模型的要求准备数据。该数据集包括以下功能。见下图。

[![The dataset ](img/4cbb3d59aa74952781fe1001a8150c8e.png)](https://web.archive.org/web/20230124065351/https://i0.wp.com/neptune.ai/wp-content/uploads/2023/01/model-monitoring-for-time-series-2.png?ssl=1)

*The dataset* | Source: Author

这些功能必须小心处理，以便模型可以提取和捕获信息。使用时间序列数据集，我们可以为训练目的准备数据集。

```py
training = TimeSeriesDataSet(

   df_train[lambda x: x.time_idx <= training_cutoff],

   time_idx="time_idx",

   target="sales",

   group_ids=["store_nbr", "family"],

   min_encoder_length=max_encoder_length // 2,  

   max_encoder_length=max_encoder_length,

   min_prediction_length=1,

   max_prediction_length=max_prediction_length,

   static_categoricals=["store_nbr",

                        "family",

                        "city",

                        "state",

                        "store_cluster",

                        "store_type"],

   time_varying_known_categoricals=["holiday_nat",

                                    "holiday_reg",

                                    "holiday_loc",

                                    "month",

                                    "dayofweek",

                                    "dayofyear"],

   time_varying_known_reals=["time_idx", "onpromotion", 'days_from_payday', 'dcoilwtico', "earthquake_effect"

],

   time_varying_unknown_categoricals=[],

   time_varying_unknown_reals=[

       "sales",

       "transactions",

       "average_sales_by_family",

       "average_sales_by_store",

   ],

   target_normalizer=GroupNormalizer(

       groups=["store_nbr", "family"], transformation="softplus"

   ),  

   add_relative_time_idx=True,

   add_target_scales=True,

   add_encoder_length=True,

   allow_missing_timesteps=True
)
```

您还可以查看准备好的数据集的参数。

```py
print(training.get_parameters())

>> {'time_idx': 'time_idx', 'target': 'sales', 'group_ids': ['store_nbr', 'family'], 'weight': None, 'max_encoder_length': 60, 'min_encoder_length': 30, 'min_prediction_idx': 0, 'min_prediction_length': 1, 'max_prediction_length': 16, 'static_categoricals': ['store_nbr', 'family', 'city', 'state', 'store_cluster', 'store_type'], 'static_reals': ['encoder_length', 'sales_center', 'sales_scale'], 'time_varying_known_categoricals': ['holiday_nat', 'holiday_reg', 'holiday_loc', 'month', 'dayofweek', 'dayofyear'], 'time_varying_known_reals': ['time_idx', 'onpromotion', 'days_from_payday', 'dcoilwtico', 'earthquake_effect', 'relative_time_idx'], 'time_varying_unknown_categoricals': [], 'time_varying_unknown_reals': ['sales', 'transactions', 'average_sales_by_family', 'average_sales_by_store'], 'variable_groups': {}, 'constant_fill_strategy': {}, 'allow_missing_timesteps': True, 'lags': {}, 'add_relative_time_idx': True, 'add_target_scales': True, 'add_encoder_length': True, 'target_normalizer': GroupNormalizer(

	method='standard',

	groups=['store_nbr', 'family'],

	center=True,

	scale_by_group=False,

	transformation='softplus',

	method_kwargs={}

), 'categorical_encoders': …}
```

如您所见，数据集被分成子样本，其中包括静态分类特征、时变已知分类特征、时变已知真实特征和时变未知真实特征。

现在我们建立一个 `TFT` 模型。

在 `Pytorch-Forecasting` 中构建模型非常简单，您只需要调用模型对象并根据您的需求配置它，类似于我们看到的数据集。您只需要调用 `TemporalFusionTransformer` 对象并相应地配置模型。

```py
tft = TemporalFusionTransformer.from_dataset(

   training,
```

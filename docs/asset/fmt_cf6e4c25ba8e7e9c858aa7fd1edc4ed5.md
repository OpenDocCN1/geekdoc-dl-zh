
`https://www.kaggle.com/datasets/bhaveshsonagra/monthly-milk-production`

该时间序列数据集以磅为单位，衡量每头奶牛每月的产奶量，时间范围从1962年1月到1975年12月。

在本练习中，尝试使用时间序列技术预测牛奶产量。

在这里，你可以将所学知识付诸实践。尝试：

- 检验平稳性。
- 尝试移动平均平滑。
- 创建、测试并调整本章涵盖的各种时间序列预测技术的性能。

```python
import pandas as pd
df = pd.read_csv('monthly-milk-production-pounds.csv')
df.head()
```

```
  Month  Monthly milk production: pounds per cow. Jan 62 ? Dec 75
0  1962-01                                                589.0
1  1962-02                                                561.0
2  1962-03                                                640.0
3  1962-04                                                656.0
4  1962-05                                                727.0
```

## 参考文献

1. Baysan (2022) 时间序列预测导论：平滑方法。`https://medium.com/codex/introduction-to-time-series-forecasting-smoothing-methods-9a904c00d0fd`。访问于2023年4月27日
2. Brownlee J (2016) 用于数据准备和时间序列预测的移动平均平滑。`https://machinelearningmastery.com/moving-average-smoothing-for-time-series-forecasting-python/`。访问于2023年4月27日
3. Brownlee J (2017) 用于时间序列预测的自回归模型。`https://machinelearningmastery.com/autoregression-models-time-series-forecasting-python`。访问于2023年4月27日
4. Hyndman RJ, Athanasopoulos G (2021) 预测：原理与实践。OTexts
5. iPredict (2004) iPredict——时间序列预测软件。见：iPredict。`http://www.ipredict.it/TimeSeriesForecasting/`。访问于2023年4月27日
6. Rakannimer (2017) 航空乘客。见：Kaggle。`https://www.kaggle.com/datasets/rakannimer/air-passengers`。访问于2023年4月27日
7. Sonagra B (2020) 月度牛奶产量。`https://www.kaggle.com//datasets/bhaveshsonagra/monthly-milk-production`

```python
from arch import arch_model
model = arch_model(df, vol="GARCH", p=1,q=1)
results = model.fit()
results.summary()
```

```
Iteration:     1,   Func. Count:      6, Neg. LLF: 867.8646906481998
Iteration:     2,   Func. Count:     12, Neg. LLF: 858.811426534049
Iteration:     3,   Func. Count:     19, Neg. LLF: 857.6407923629904
Iteration:     4,   Func. Count:     25, Neg. LLF: 857.5452375347352
Iteration:     5,   Func. Count:     31, Neg. LLF: 857.0520810189686
Iteration:     6,   Func. Count:     37, Neg. LLF: 854.7269894558582
Iteration:     7,   Func. Count:     44, Neg. LLF: 853.324769527305
Iteration:     8,   Func. Count:     51, Neg. LLF: 846.8532975963085
Iteration:     9,   Func. Count:     59, Neg. LLF: 843.2081443338757
Iteration:    10,   Func. Count:     65, Neg. LLF: 840.9208681923458
Iteration:    11,   Func. Count:     72, Neg. LLF: 840.812365925325
Iteration:    12,   Func. Count:     78, Neg. LLF: 840.6235710976691
Iteration:    13,   Func. Count:     84, Neg. LLF: 840.6226903990031
Iteration:    14,   Func. Count:     90, Neg. LLF: 840.6225148219894
Iteration:    15,   Func. Count:     96, Neg. LLF: 840.6225066840967
Iteration:    16,   Func. Count:    102, Neg. LLF: 840.6224171929287
Iteration:    17,   Func. Count:    108, Neg. LLF: 840.6219978934255
Iteration:    18,   Func. Count:    114, Neg. LLF: 840.6199192651045
Iteration:    19,   Func. Count:    120, Neg. LLF: 840.6100925694149
Iteration:    20,   Func. Count:    126, Neg. LLF: 840.5729297977884
Iteration:    21,   Func. Count:    132, Neg. LLF: 840.5351083598802
Iteration:    22,   Func. Count:    138, Neg. LLF: 840.5335777331641
Iteration:    23,   Func. Count:    144, Neg. LLF: 840.533535251781
Optimization terminated successfully.    (Exit mode 0)
            Current function value: 840.5335346045151
            Iterations: 23
            Function evaluations: 145
            Gradient evaluations: 23
```

```
<class 'statsmodels.iolib.summary.Summary'>
"""
                Constant Mean - GARCH Model Results                
==============================================================================
Dep. Variable:            #Passengers   R-squared:                       0.000
Mean Model:            Constant Mean   Adj. R-squared:                  0.000
Vol Model:                     GARCH   Log-Likelihood:               -840.534
Distribution:                  Normal   AIC:                           1689.07
Method:            Maximum Likelihood   BIC:                           1700.95
                                        No. Observations:                 144
Date:                Tue, Feb 21 2023   Df Residuals:                     143
Time:                        23:23:22   Df Model:                           1
==============================================================================
                 coef    std err          t      P>|t|      95.0% Conf. Int.  
------------------------------------------------------------------------------
mu           202.4018      9.040     22.389  5.019e-111 [1.847e+02,2.201e+02]
==============================================================================
                     Volatility Model                     
==============================================================================
                coef    std err          t      P>|t|      95.0% Conf. Int.
--------------------------------------------------------------------------
omega        343.8344    135.831      2.531      1.136e-02 [ 77.611, 6.101e+02]
alpha[1]       1.0000      0.260      3.842      1.222e-04 [  0.490,   1.510]
beta[1]     5.3178e-17    0.261    2.040e-16      1.000     [ -0.511,   0.511]
==========================================================================

Covariance estimator: robust
"""
```

## 6 卷积神经网络

图 6.1 滑动窗口检测器示意图 [4]

![](img/bceb168784e25043b055828414392650_96_0.png)

图 6.2 卷积运算示意图 [4]

![](img/bceb168784e25043b055828414392650_96_1.png)

卷积运算。图 6.2 展示了如何使用卷积滤波器处理输入图像以生成输出特征图。

### 6.1 卷积运算

如图 6.3 所示的卷积运算与图像处理滤波器（如 Sobel 滤波器和高斯滤波器）非常相似。卷积核在图像上滑动，并将权重与每个对齐的像素进行逐元素相乘。之后，将偏置值加到输出上。

有三个超参数决定了输出特征图的空间尺寸：

- 步幅（S）是我们每次滑动滤波器的步长。当步幅为 1 时，我们每次移动滤波器一个像素。当步幅为 2（或不常见的 3 或更多，尽管这在实践中很少见）时，滤波器在滑动时每次跳跃 2 个像素。这将产生空间上更小的输出体积。
- 填充（P）：输入将根据指定的值用特定大小的边界进行填充。最常用的是零填充来填充这些位置。在神经网络框架（Caffe、TensorFlow、Pytorch、MXNet）中，这种零填充的大小是一个超参数。零填充的大小也可用于控制输出体积的空间尺寸。
- 深度（D）：输出体积的深度也是一个超参数，它对应于我们为卷积层使用的滤波器数量。

给定输入宽度为 W，滤波器宽度为 F，填充为 P，步幅为 S，则输出宽度为：(W + 2P–F)/S + 1。通常，当步幅 S=1 时，设置 P = (F – 1)/2 可确保输入体积和输出体积在空间上具有相同的大小。

对于一个 7 × 7 × 3 的输入和深度为 2 的输出，我们将有 6 个卷积核，如下所示。3 个用于第一个深度输出，另外 3 个用于第二个深度输出。每个滤波器的输出被求和以生成输出特征图。

在图 6.4 所示的示例中，滤波器 W1 的每个卷积核的输出如下：

卷积核 1 的输出 = 1

卷积核 2 的输出 = –2

卷积核 3 的输出 = 2

滤波器 W1 的输出 = 卷积核 1 的输出 + 卷积核 2 的输出 + 卷积核 3 的输出 + 偏置 = 1–2 + 2 + 0 = 1

### 6.2 池化

如今，CNN 总是利用广泛的权重共享来减少模型的自由度。池化层有助于减少计算时间，并逐步建立空间和配置不变性。对于图像理解，池化层有助于提取更多语义信息。最大池化层简单地返回卷积核操作所应用值中的最大值。下面图 6.5 中的示例说明了在给定大小为 2、步幅为 2 的卷积核时，最大池化和平均池化操作的输出。

![](img/bceb168784e25043b055828414392650_98_0.png)

图 6.4 多通道卷积运算示例 [10]

![](img/bceb168784e25043b055828414392650_98_1.png)

图 6.5 最大池化和平均池化示例 [6]

![](img/bceb168784e25043b055828414392650_99_0.png)

**图 6.6** 使用展平进行分类的 CNN 示例 [1]

### 6.3 展平

添加全连接层是一种（通常）廉价的方法，用于学习由卷积层输出所表示的高级特征的非线性组合。全连接层正在学习该空间中可能的非线性函数。

如图 6.6 所示，将图像展平为列向量使我们能够将输入图像转换为适合多层感知器的形式。展平的输出被馈送到前馈神经网络，并在每次训练迭代中应用反向传播。经过一系列的训练周期，模型能够区分图像中的主要特征和某些低级特征，并使用 Softmax 分类技术对其进行分类。

### 6.4 构建 CNN

我们将使用卷积层、最大池化层和 dropout 层构建一个小型 CNN，以预测图片中水果的类型。

我们将使用的数据集是 fruits 360 数据集。你可以从这个链接 [5] 获取数据集：

`https://www.kaggle.com/moltean/fruits`

```python
import numpy as np # linear algebra
import pandas as pd # data processing, CSV file I/O (e.g. pd.read_csv)
import os

from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, Dropout, Flatten
from tensorflow.keras.layers import Conv2D, MaxPooling2D
from tensorflow.keras import optimizers
import numpy as np
import pandas as pd
from tensorflow.keras.preprocessing.image import ImageDataGenerator

import matplotlib.pyplot as plt
import matplotlib.image as mpimg
import pathlib
```

```python
train_root = pathlib.Path("D:/Programming Stuff/Teoh's Slides/book-ai-potato (docs)/fruits-360_dataset/fruits-360/Training")
test_root = pathlib.Path("D:/Programming Stuff/Teoh's Slides/book-ai-potato (docs)/fruits-360_dataset/fruits-360/Test")
```

```python
batch_size = 10
```

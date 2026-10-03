
# 图 3 带有手写文本图像的神经网络

## 参考文献

1. Python 深度学习：使用 PyTorch、Keras 和 TensorFlow 探索深度学习技术、神经网络架构和 GANs。[作者：Ivan Vasiliev, Daniel Slater, Gianmario Spacagna, Peter Roelants, Valentino Zocca]
2. 实战迁移学习（Python）：使用 TensorFlow 和 Keras 实现高级深度学习和神经网络模型。[作者：Dipanjan Sarkar, Raghaval, Tamoghna Ghosh]
3. TensorFlow。[作者：Tom Hope, Yehezkel S. Resheff & Itay Lieder]
4. 深度学习流水线：使用 TensorFlow 构建深度学习模型。[作者：Hisham El-Amir, Mahmoud Hamdy]
5. TensorFlow 用于机器智能：动手学习算法入门。
6. Python 深度学习：使用 PyTorch、Keras 和 TensorFlow 探索深度学习技术、神经网络架构和 GANs。
7. 实战迁移学习（Python）：使用 TensorFlow 和 Keras 实现高级深度学习和神经网络模型。
8. 学习 TensorFlow
9. 深度学习流水线：使用 TensorFlow 构建深度学习模型
10. 使用深度学习和 CNN 进行计算机视觉应用程序的实践：使用 Python 使用 TensorFlow 和 Kivy 的详细说明。[作者：Ahmed Fawzy Gad]
11. 使用 Scikit-Learn 和 TensorFlow 进行机器学习实战：构建智能系统的概念、工具和技巧。[作者：Aurélien Géron]
12. 学习 TensorFlow 2.0：使用 Python 实现机器学习和深度学习模型。[作者：Pramod Singh, Avinash Manure]
13. 使用 TensorFlow 进行深度图像学习的实战：使用 TensorFlow 和 Keras 构建智能计算机视觉应用程序。[作者：Will Ballard]

## 卷积神经网络

Y. V. R. Nagapawan, Kolla Bhanu Prakash, 以及 G. R. Kanagachidambesanan

尽管卷积神经网络（CNNs）通常用于图像分析，但它们也可以用于数据分析和问题分类。

卷积层是卷积神经网络的主要构建块。CNNs [3] 是具有架构约束的神经网络，用于降低计算复杂性。

隐藏层被称为卷积层。卷积神经网络的基础是卷积层。就像其他层一样，卷积层接收输入并进行变换，然后将变换后的输入输出到下一层 [4]。通过卷积层，这种变换称为卷积操作。每个卷积层都有"滤波器"（简单地说是一个具有某些随机值的矩阵）。

### 它是如何工作的？

- 基本上使用 CNN，可以显著减少学习时间。它像图 1 所示一样"分块"读取图像。
- 附近的像素影响由"滤波器"（也称为"窗口"）进行分析，该滤波器在输入图像的 n × n 像素上滑动，直到它在图像的所有 n x n 像素上滑动 [5]。此滑动称为"卷积"。滤波器移位量称为"步幅"。
- 这减少了神经网络必须学习的权重数量，与多层感知器（MLP）相比。滤波器被分配了随机值，并随着网络的训练不断更新。图 2 说明了边缘检测和锐化滤波器概念 [6] 的操作。

> Y. V. Nagapawan · K. B. Prakash KL Deemed to be University, Vijayawada, AP, India
> G. R. Kanagachidambesanan Vel Tech Rangarajan Dr Sagunthala R&D Institute of Science and Technology, Chennai, Tamil Nadu, India
> © Springer Nature Switzerland AG 2021
> K. B. Prakash, G. R. Kanagachidambesanan (eds.), Programming with TensorFlow, EAI/Springer Innovations in Communication and Computing,
> https://doi.org/10.1007/978-3-030-57077-4_6

**图 1** CNN 中的步幅滤波器

- 然后，为每个滤波器生成特征图，并通过激活函数（通常是 ReLU 激活函数）来决定图像 [7] 的给定位置是否存在某个特征。
- 使用 ReLU 激活函数是为了增加图像中的非线性。像素之间的转换、边框、颜色等是非线性特征。
- 使用池化层来选择特征图上的最大值，并将其用作其他层的输入。通常，最大池化用于查找异常值（与其他观察点不同/遥远，图 3）。
- 在**图 3**中，猎豹展示了不同于图 4 的正常旋转扩展目的，使 CNN 能够在呈现图像时检测猎豹。
- 现在，池化特征图如图 5 所示，被展平为列，插入人工神经网络后期 [9]。

#### 边缘检测

#### 锐化

#### 单点大小

图 1：边缘检测和锐化的示例

图 2：正常模式和增强的猫图像

图 3：带有 2 块块的 3x3 图像

图 5 展平池化特征图

- **全连接：** 整个展平的池化特征图作为输入，馈入全连接神经网络 [10]。它将特征整合成更广泛的各种属性，[11] 提高了卷积网络对图像分类的能力。

以下是使用 TensorFlow 的卷积神经网络进行数字识别的示例（图 6）。最大训练准确率如图 7 所示约为 98.4%。

卷积神经网络 49

### 卷积神经网络

#### 图 6 在 Python 中训练和准确度测量代码片段

#### 图 6（续）

# 图 7 训练准确度值

迭代 44000, 小批量损失= $1304.476318$, 训练准确率 = $0.95312$
迭代 46000, 小批量损失：$618$. $953\bar{7}96$, 训练准确率= _0.$\bar{9}$
迭代 47360, 小批量损失 = $39$. $830817$, 训练准确率 $=_{-}:$:$. $.\dot{1}: i 5$

#### 参考文献

1. Agrawal A, Roy K (2019) 模拟泄漏积分 - 放电神经元尖峰神经元的自动化，用于节能的脑启发式计算。IEEE 磁性 55(1):1–7
2. Akinaga H, Shima H (2010) 基于金属氧化物的电阻随机存取存储器 (reram)。IEEE 98(12):2237–2251
3. Amit DJ, Amit DJ (1992) 脑功能建模：吸引子神经网络的世界。剑桥大学出版社，剑桥
4. Bourzac K (2017) Intel 是否创造了一种通用记忆技术？[新闻]。IEEE 频谱 54(5):9–10
5. 深度学习流水线：使用 TensorFlow 构建深度学习模型。[作者：Hisham El-Amir, Mahmoud Hamdy]
6. Goodfellow I, Bengio Y, Courville A, Bengio Y (2016) 深度学习，第 1 卷。MIT 出版社，剑桥
7. Jeong H, Shi L (2018) 用于神经网络忆阻器器件。J Phys D：应用物理 52(2):023003
8. 使用深度学习和 CNN 进行计算机视觉应用程序的实践：使用 Python 使用 TensorFlow 和 Kivy 的详细说明。[作者：Ahmed Fawzy Gad]
9. Python 深度学习：使用 PyTorch、Keras 和 TensorFlow 探索深度学习技术、神经网络架构和 GANs。[作者：Ivan Vasilev, Daniel Slater, Gianmario Spacagna, Peter Roelants, Valentino Zocca]
10. Python 机器学习：使用 Python、scikit-learn 和 TensorFlow 进行机器学习和深度学习。[作者：Sebastian Raschka, Vahid Mirjalili]
11. TensorFlow 用于机器智能：动手学习算法入门。[作者：Sam Abrahams, Daniyar Hafner, Erik Erwitt, Ariel Scapinelli]

### 循环神经网络

G. R. Banasinnam, M. A. S. Nair

无论您是支持还是讨厌这位大材，他都是顶尖的优秀黑客，他越好，这事实就越成立。

起初，他就是一个顶尖的优秀黑客。

#### 它们是如何工作的？

在这个示例中，我们有 3 种类型的神经元。它要求输入和输出保持一致。

隐藏层由 10000 个节点组成。

##### RNN 设计

RNN 设计用于接收输入并产生相同的输出。

##### RNN 设计

隐藏层由 10000 个节点组成。

###### RNN 设计

隐藏层由 10000 个节点组成。

#### 长短期记忆（Long Short-Term Memory）

LSTM 网络是循环神经网络的扩展。

LSTM 允许循环神经网络在长时间范围内记住其输入，因为它包含了接近计算机内存的内存信息，由于 LSTM 可以从其内存中读取、写入和擦除信息。

LSTM 由三个门组成：**输入门**、**遗忘门**和**输出门**。嗯，这些门的工作已由其名称定义（让新输入进来、删除信息并在当前时间步输出）。图 6 描绘了一个 LSTM 单元。

LSTM 的范围从 0 到 1。LSTM 能够保持梯度足够陡峭，因此训练时间短，且精度高。

##### Keras 中的 LSTM

以下流程在 Keras 模型中实现时，对于标准 RNN、LSTM 和门控循环单元（GRU）是相同的。

```python
from keras.models import Sequential
from keras.layers import Dense
from keras.layers import LSTM
import numpy as np
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split

#100 个由 5 个连续数字组成的矢量
data = [[(i+j)/100 for j in range(5)] for i in range(100)]
#转换为 numpy 数组
data = np.array(data, dtype=np.float32)
#每个输入序列的第 6 个连续数字
target = [(i+5)/100 for i in range(100)]
target = np.array(target, dtype=np.uint8))

shape = [100] # 占位符，用于形状信息
```

- 分割训练和测试数据，其中总大小的 20% 将用作测试数据（图 8）。
- 添加 2 层 LSTM（图 9）：

我们想让我们的模型预测下一个数字。例如，如果顺序输入是 [5, 6, 7, 8, 9]，模型应输出 10，如图 B 所示。

###### 残差网络 3D（ResNet-3D）

`model = ResNet3D()`

`model` 的 `initialize()` 方法，返回 `ResNet3D` 的 `__init__()` 方法。

####### 代码解释部分 3：LSTM

```python
from keras.models import Sequential
from keras.layers import Dense
from keras.layers import LSTM
import numpy as np
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split

#100 个由 5 个连续数字组成的矢量
data = [[(i+j)/100 for j in range(5)] for i in range(100)]
#转换为 numpy 数组
data = np.array(data, dtype=np.float32)
#每个输入序列的第 6 个连续数字
target = [(i+5)/100 for i in range(100)]
target = np.array(target, dtype=np.uint8))

model.fit(x_train,y_train,nb_epochs=1000, validation_data=(x_test,y_test))
```

**图 11：代码解释部分 3：LSTM**

```python
predict == model.predict(x_test)
plt.scatter(range(zo), predict,c='r')
plt.scatter(range(BO), y-test-c='g') plt.show()
```

**图。预测和测试的目标数字**

在训练期间

在代码中

请确保拥有最新版本的 Python。

#### 参考文献

1. Boca Raton Mhaskar H, Liao Q, Poggio T (2016) Learning functions: when is deep better than shallow.arXiv:1603.00988
2. Deep Learning for Computer Vision: Expert techniques to train advanced neural networks using TensorFlow and Keras. [作者：RajalingappaaShanmugamani]
3. Deep Learning with TensorFlow: Explore neural networks with Python [作者：Giancarlo Zaccone, Md. Reza Karim, Ahmed Menshawy]
4. Hands-on unsupervised learning with Python : implement machine learning and deep learning models using Scikit-Leam, TensorFlow, and more [作者：Bonacorso, Giuseppe]
5. Li Y, Wang Z, Midya R, Xia Q, Yang JJ (2018) Review of memristor devices in neuromorphic computing: materials sciences and device challenges. J Phys D: ApplPhys 51(50):503002
6. Liao Q, Poggio T (2016) Bridging the gaps between residual learning, recurrent neural networks and visual cortex. arXiv:1604.03640
7. Lippmann R (1987) An introduction to computing with neural nets. IEEE ASSP Mag 4(2):4–22
8. Ma J, Tang J (2017) A review for dynamics in neuron and neuronal network. Nonlinear Dyn 89(3):1569–1578
9. Maan AK, Jayadevi DA, James AP (2017) A survey of memristive threshold logic circuits. IEEE Trans Neural Netw Learn Syst 28(8):1734–1746
10. Mastering TensorFlow 1.x: Advanced machine learning and deep learning concepts using TensorFlow 1.x and Keras. [作者：Armando Fandango]
11. McCulloch WS, Pitts W (1943) A logical calculus of the ideas immanent in nervous activity. Bull Math Biophys 5(4):115–133
12. Medsker L, Jain LC (1999) Recurrent neural networks: design and applications. CRC Press.
13. Practical Computer Vision Applications Using Deep Learning with CNNs: With Detailed Examples in Python Using TensorFlow and Kivy. [作者：Ahmed Fawzy Gad]

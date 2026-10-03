
# 2.5 矩阵运算

以下代码解释了创建三个矩阵`A`、`B`和`C`的步骤，如下所示。矩阵`A`使用`tf.random_uniform()`创建，维度为 3×2，矩阵`B`使用`tf.fill()`创建，维度为 2×4。矩阵`C`作为输出矩阵使用`tf.random_normal()`创建，维度为 3×4。

```python
import tensorflow as tf
import numpy as np
ses=tf.Session()
P=tf.random.uniform([3,2])
Q=tf.fill([2,4],3.5)
R=tf.random_normal([3,4])
print(sess.run(P))

[[0.31633115 0.71407604]
[0.18088198 0.36230946]
[0.34481096 0.6156665 ]]

print(sess.run(Q))

[[3.5 3.5 3.5 3.5]
[3.5 3.5 3.5 3.5]]
```

以下代码解释了执行`PxQ+R`的步骤，如下所示。矩阵`P`和`Q`使用函数`tf.matmul(P,Q)`相乘，然后与矩阵`R`相加。

```python
print(ses.run(tf.matmul(P,Q)))

[[0.9450191 0.9453191 0.9453191 0.9453191]
[4.4488316 4.4488316 4.4488316 4.4488316]
[3.308284 3.308284 3.308284 3.308284 ]]

print(ses.run(tf.matmul(P,Q)+R)

[[4.6027136 4.5958595 6.9527874 4.413632 ]
[3.3000264 4.4702578 5.0858393 5.168917 ]
[3.1176403 4.626109 4.1446424 3.7285264]]
```

# 2.6 激活函数

激活函数描述了人脑的工作方式。神经元超过阈值的活跃状态被称为激活电位。在许多情况下，输出被限制在一个较小的范围内。激活函数如图 2.3 所示。

最常见的激活函数是 Sigmoid、双曲正切（tanh）和 ReLU。

![一张激活函数示意图。输入为 X 1 2.0、X 2 3.0 和 X 3 4.0。它们被求和后传递给激活函数以产生输出值。](img/fig2-3.jpg)

**图 2.3** 激活函数。

## 双曲正切与 Sigmoid

双曲正切和 Sigmoid 激活函数分别如图 2.4 和图 2.5 所示。

`tf.nn.tanh`和`tf.nn.sigmoid`分别用于生成双曲正切值和 Sigmoid 值，如下所示。

```python
T=tf.nn.tanh([10,2,0.5,-0.5,-1.,-2.,-10.])
print(ses.run(T))

[ 1. 0.964276 0.765942 0.4621717 0. -0.4621717
-0.765942 -0.964276 -1. ]
```

![一张图表显示了一条递增曲线和两条切线。曲线通过原点延伸在第二和第一象限之间。文字说明：tanh：对于任何输入，输出始终在-1 和 1 之间。f(x) = tanh(x)。](img/fig2-4.jpg)

**图 2.4** 双曲正切激活函数。

![一张递增曲线图，带有一条切线。曲线通过点(0, 0.5)延伸在第二和第一象限之间。方程如下：1. Y = 1, Z > 0。2. Y = 0.5, Z = 0。3. Y = 0, Z < 0。](img/fig2-5.jpg)

**图 2.5** Sigmoid 激活函数。

```python
W=tf.nn.sigmoid([10,2,1,0.5,0,-0.5, -1., -2., -10.])
print(ses.run(W))

[9.995458e-01 8.807973e-01 7.310586e-01 6.245935e-01 5.000000e-01
3.775468e-01 2.689443e-01 1.192392e-01 4.537872e-05]
```

## ReLU

生成 ReLU 的代码如下所示。

```python
Z=tf.nn.relu([-2,1,-3,13])
print(ses.run(Z))

[0 1 0 13]
```

## ReLU6

ReLU6 与 ReLU 相同，只是输出的最大值永远不能超过六，如下所示。

```python
Z1=tf.nn.relu69[-2,1,-3,13])
print(ses.run(Z1))

[0 1 0 6]

Z2=tf.nn.relu([[-2,1,-3],[10,-16,-5]])
print(ses.run(Z2)

[[0 1 0]
[10 0 0]]
```

SoftPlus 和 ReLU 的代码如下所示。

```python
Z3=tf.nn.relu([10,2,0.5,-0,-0.5,-1.,-2.,-10.])
print(ses.run(Z3))

[10. 2. 1. 0.5 0. 0. 0. 0.]

Z4=tf.nn.soft plus([10,2,1,0.5,-0,-0.5,-1.,-2.,-10.])
print(ses.run(Z4))

[1.000046e+01 2.169281e+00 1.312616e+00 9.707699e-01 6.934718e-01
4.747699e-01 3.132663e-01 1.269285e-01 4.541776e-05]
```

# 2.7 损失函数

损失函数的值需要被最小化，以获得模型中每个参数的良好值。例如，为了在权重和偏置（权重代表斜率，偏置代表 y 轴截距）上获得良好的输出，需要描述目标（y）相对于预测变量（X）的关系。通过这种方法，斜率的最佳输出是通过最小化损失函数的成本来实现的。任何模型都可以使用众多参数，例如用于预测或分类的模型结构参数。需要定义成本函数来评估模型。损失函数最小化用于寻找每个参数的最优值。L1 或 L2 是用于回归/数值预测的有用损失函数，而 Softmax 或 sigmoid 交叉熵是用于分类的流行损失函数。

# 2.8 常见损失函数

常见损失函数列表如下所示。

```python
tf.cotrib.loses.absolute_difference
tf.cotrib.loses.add_loss
tf.cotrib.loses.hinge_loss
tf.cotrib.loses.compute_weighted_loss
tf.cotrib.loses.cosine_distance
tf.cotrib.loses.get_losses
tf.cotrib.loses.get_regularization_losses
tf.cotrib.loses.get_total_loss
tf.cotrib.loses.log_loss
tf.cotrib.loses.mean_pairwise_squared_error
tf.cotrib.loses.mean_squared_error
tf.cotrib.loses.sigmoid_cross_entrophy
tf.cotrib.loses.softmax_cross_entrophy
tf.cotrib.loses.sparse_softmax_cross_entropy
tf.cotrib.loses.log(predictions,labels,weight=2.0)
```

# 2.9 优化器

最初，值是基于模型的偏置和权重（线性回归等）计算的，然后使用优化器来改进参数以获得最佳结果。最初，一组权重值为十六，偏置为四。目标是最小化，因此每个偏置和权重都被分配为零（或一或任何数字）。优化器将建议在下一次迭代中是增加权重还是减少权重。经过多次迭代后，权重将稳定下来以获得良好的参数。

优化器在每次迭代以及下一次迭代中对偏置和权重进行操作（即，TensorFlow 和深度学习框架提供优化器，这些优化器会缓慢地改变每个参数以最小化损失函数）。为每个模型选择最佳优化器是一项棘手的任务，这完全取决于如何收敛、学习权重和偏置。对于收敛更快的模型，adadelta、adagrad 等已被用作自适应技术，这些将是良好的优化器。在大多数情况下，Adam 是最佳优化器。尽管它计算成本高，但它也优于其他自适应技术。图 2.33 显示了使用`tf.train.GradientOptimizer()`使用优化器的代码。

```python
import tensorflow as tf
l=tf.variable(3,name='l',dtype=tf.float32)
log_l=tf.log(l)
log_l_squared=tf.square(log_l)
optim=tf.train.GradientDescentOptimizer(0.7)
trn=optim.minimize(log_l_squared)
```

## 常见优化器

常见优化器列表，如基于梯度和基于 delta 的，如下所示。

```python
tf.train.Optimizer
tf.train.GradientDescentOptimizer
tf.train.AdadeltaOptimizer
tf.train.AdagradOptimizer
tf.train.AdagradDAOptimizer
tf.train.MomentumOtimizer
tf.train.AdamOptimizer
tf.train.FtrlOptimizer
tf.train.ProximalGradientDescentOptimizer
tf.train.ProximalAdagradOptimizer
tf.train.RMSPropOptimizer
```

# 2.10 度量指标

度量指标用于为设计模型提供思路，并指定模型的评估时间。模型必须被评估以执行分类/回归。有各种评估指标，例如准确率、对数损失和 ROC 曲线。分类准确率定义为正确预测数与所有预测数之比。准确率被认为是一个良好的指标，因为每个类别的观测值没有被适当地扭曲，代码如下所示。

```python
tf.contrib.metrics.accuracy(actual_labels, predictions)
```

## 度量指标示例

检查了为创建的实际值（x）以及预测值（y）的准确率。准确率一词定义为实际值等于预测值的次数与总发生次数之比。编码部分如下所示。

```python
import numpy as np
import tensorflow as tf
l=tf.plcholdr(tf.int32,[5])
m=tf.plcholdr(tf.int32,[5])
ac, ac_op=tf.metrc.ac(labl=l, predct=m)
Ses=tf.InterSesn()
Ses.run(tf.glob_var_initialz())
Ses.run(tf.loc_var_initialz())
val=ses.run([ac,ac_op],feed_dict={l:[1,1,0,1,0], m:[0,1,0,0,1]})
val_ac=ses.run(ac)
print(val_ac)

0.4
```

在本章中，我们讲解了张量流基础知识，包括图的创建、会话计算、占位符创建、常量创建和变量创建，以及用于计算的整体张量组件的创建。随后，通过实例说明了矩阵计算。为了提升每个张量的性能，我们使用了激活函数、损失函数和优化器。最后，展示了用于评估模型的度量实现。

# 参考文献

1. Dean, J. and Monga, R., *TensorFlow: Large-scale machine learning on heterogeneous systems*, TensorFlow.org, US, 2015.

2. Metz, C., *Google just open sourced TensorFlow, its artificial intelligence engine*, Wired, San Francisco, California, 2015.

3. Jouppi, N., *Google supercharges machine learning tasks with TPU custom chip*, Google Cloud Platform Blog, Moncks Corner, South Carolina, USA, 2016.

4. Dean, J. and Holzel, U., *Build and train machine learning models on our new Google Cloud TPUs*, Google Blog, Mountain View, California, United States, 2017.

5. Vincent, J., *Google’s new machine learning framework is going to put more AI on your phone*, Thevergi Blog, Washington, District of Columbia, 2017.

6. TensorFlow, *TensorFlow lite now faster with mobile GPUs (Developer Preview)*, Medium, San Francisco, 2019.

7. Kundu, K., *Google announces edge TPU, Cloud IoT Edge at cloud next*, Beebom Blog, Delhi, India, 2018.

8. Barras, J. and Stone, Z., *Cloud TPU machine learning accelerators are now available in beta*, Google Cloud Platform Blog, Moncks Corner, South Carolina, USA, 2018.

9. He, H., The state of machine learning frameworks, The Gradient, Boston, Massachusetts, United States, 2019.

10. Singh, P. and Manure, A., *Learn TensorFlow 2.0: Implement machine learning and deep learning models with python*, Apress Publisher, New York, United States, 2019.

11. Rungta, K., *TensorFlow in 1 Day: Make your own neural network*, Amazon Digital Services LLC - KDP Print US, 2018.

12. Pattanayak, S., *Pro deep learning with TensorFlow: A mathematical approach to advanced artificial intelligence in python*, Apress Publisher, New York, United States, 2018.

13. Atienza, R., *Advanced deep learning with TensorFlow 2 and Keras: Apply DL, GANs, VAEs, deep RL, unsupervised learning, object detection and segmentation, and more*, Pack Publishing Limited, Mumbai, India, 2020.

14. Jain, A., Fandango, A., Kapoor, A., *TensorFlow machine learning projects: Build 13 real-world projects with advanced numerical computations using the Python ecosystem*, Packt Publishing, Mumbai, India, 2018.

15. McClure, N., *TensorFlow machine learning cookbook: Explore machine learning concepts using the latest numerical computing library - TensorFlow - with the help of this comprehensive cookbook*, Packt Publishing, Mumbai, India, 2017.

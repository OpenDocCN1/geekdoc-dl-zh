
## 4.8 TensorFlow 中的逻辑回归模型

给定的使用 TensorFlow 的逻辑回归模型[[12]](#c04.xhtml_ref12)的目标是通过获取花萼长度和花萼宽度的值来预测花的种类。这里，在鸢尾花数据集的五个属性中，花萼长度和花萼宽度作为预测属性，花的种类是目标。构建逻辑回归模型的步骤如下图所示，首先，需要导入所需的包并加载数据。这两个步骤的代码如下所示的代码行所示。

```
import numpy as np
import tensflw as tf
from sklean import datasets
import pandas as pd
from sklearn.cros_validat import trn_tst_splt
from matplotlib import pyplot
iris = datasets.load_iris()
predict_val=np.aray([predict[0:2] for predict in iris.data])
targ_vals = np.aray([1.if predict==0 else 0.for predict in iris.
    targ])
```

数据需要按 75%和 25%的比例划分为训练集和测试集。这些数据经过归一化，并为目标和预测值初始化占位符，用于将数据划分为测试集和训练集以及归一化[[13]](#c04.xhtml_ref13)，如下所示的代码行所示。

```
predict_vals_trn, predict_vals_tst,targ_vals_trn,targ_vals_tst=
  trn_tst_splt(predict_vals, targ_vals,trn_siz=0.75,rand_stat=0)
l_dat = tf.plachold(shap=[None, 2], dtype=tf.flot32)
y_targ = tf.plachold(shp=[None, 1],dtyp=tf.float32)
```

归一化后，调整网络权重和偏置。然后声明模型操作、损失函数和优化器，如下所示的代码行所示，用于声明操作以及声明损失和优化需要使用以下代码。

```
w=tf.var(tf.one(shp=[2,1]))
b=tf.var(tf.one(shp=[1,1]))
mod = tf.add(tf.matmul(l_dat, V), c)
los = tf.reduc_mean(tf.nn.sigmd_cros_entro_with_logt(logt=
   mod,labl
                   =m_targt))
my_opt=tf.trn.AdmOpti(0.02)
trn_stp=my_opt.min(los)
```

变量和会话必须为模型初始化，并计算准确率以预测输出。然后通过调整网络的权重和偏置，使用批量大小训练模型[[14]](#c04.xhtml_ref14)。这些步骤如下所示的代码行所示，用于初始化和训练模型需要使用以下代码。

```
init=tf.glb_var_ini()
ses=tf.Ses()
ses.run(init)
predict= tf.rond(tf.sigmd(mod))
predict_corect=tf.cast(tf.equ(predict,m_targt),tf.flot32)
acc=tf.reduc_mean(predict_corect)
losAray = []
trnAcc = []
tstAcc = []
for k in range(1000):
  bat_siz =4
  batInd = np.rand.cho(len(predict_vals_trn), siz=bath_siz)
  batcL=predict_vals_trn[btcIndx]
  batcM=np.trans([targ_vals_trn[batIndx]])
  ses.run(trn_stp,fed_dict={l_dta: btcL,m_targ: btcM})
  btcLos=sess.run(los,fed_dict={l_dat: bthL,m_targ: batcM})
  losAray.apnd(btcLos)
  btcAccTrn=ses.run(acc,fed_dict={l_dat: predict_vals_trn,m_targ:
   np.trans({targ_vals_trn])})
  trnAcc.apnd(bthAccTrn)
  btcAccTst=ses.run(acc,fed_dict={l_dat: predict_val_trn,m_targ:
   np.trans({targ_vals_trn])})
  trnAcc.apnd(btcAccTst)
  if(k+1)%50==0:
    print('Loss=' + str(btcLos) +'and Acc=' +str(btcAccTrn))
```

模型性能已通过代码中所示的性能损失指标进行分析，熵损失的绘图如图 4.10 所示。

```
pyplt.plt(losAray, ‘r-’)
pyplt.til(‘Logistic Regression: Cross Entropy Loss per Epoch’)
pyplt.llabl(‘Epoch’)
pyplt.mlabl(‘Cross Entropy Loss’)
pyplt.shw()
```

除了逻辑回归，下一个主题将讨论使用 TensorFlow 的多层感知器的工作原理及其代码。

## 4.9 TensorFlow 中的多层感知器

给定的多层感知器模型[[15]](#c04.xhtml_ref15)或使用 TensorFlow 的反馈人工神经网络的目标是通过调整具有一个隐藏层和非线性激活函数的权重和偏置来减少损失函数。构建多层感知器模型的步骤已说明。首先导入所有必要的库和包。然后将数据分为训练集和测试集，并为预测器和目标创建占位符。接着为网络的权重和偏置创建变量。导入包的代码如下所示，对输入数据进行分类需要使用这些代码行。同时，这些代码行也用于初始化以及定义模型的权重和偏置。

![一张趋势图比较了损失与代数的关系。代表训练损失和测试损失的曲线重叠。它们从(0, 80)开始，下降到(50, 0)，并保持恒定直到(500, 0)。](img/fig4-10.jpg)

**图 4.10** 逻辑回归模型的交叉熵损失。

```
import matpltlib.pyplot as plt
import tensorflow as tf
from sklearn import dataset
from sklearn.cros_validat import trn_tst_splt
from matpltlib import pyplt
predict_val_trn,predict_val_tst,targt_val_trn,targt_val_tst=trn_tst
_splt(predict_val,targt_val,tst_siz=0.2,rand_stat=12)
l_data=tf.placholdr(shap=[None, 3],dtype=tf.float32
m_targt=tf.placholdr(shape=[None,1],dtype=tf.float32)
hidn_layr_nod=10
S1=tf.var(tf.one(shap=[3,hidn_lay_nod]))
c1=tf.var(tf.one(shp=[hidn_lay_nod]))
S2=tf.var(tf.one(shp=[hidn_lay_nod,1]))
c2=tf.var(tf.one(shp=[1]))
```

下一步，必须定义模型[[16]](#c04.xhtml_ref16)的结构，并为损失函数和优化器创建变量。这些变量通过创建执行会话来初始化。定义模型结构、声明损失和优化器需要使用代码，初始化则需要使用下面所示的代码。

```
hidn_out=tf.nn.relu(tf.add.matmul(l_dat,S1),c1))
finl_out=tf.nn.relu(tf.add(tf.matmul(hidn_out,S2), c2))
loss = tf.reduc_men(tf.squr(m_trg - fin_out))
my_opt=tf.trn.AdmOpt(0.02)
trn_stp=my_opt.mini(los)
init=tf.glbl_var_ini()
ses=tf.Ses()
ses.run(init)
```

模型已经过训练和测试，以获得最小损失的最优结果。最后，使用指标评估模型，并绘制了训练和测试模型时的损失图，如图 4.11 所示。这些步骤的代码如下所示。

```
losAray = []
tst_los = []
btc_siz = 20
for k in range(500):
  btcIndl = np.rand.cho( len(pred_val_trn), siz=btc_siz)
  btcL=np.predict_val_trn[bthInd])
  btcM=np.trans([trg_val_trn[btcIndx]])
  sess.run(trn_step,fed_dict={l_dat: btcL,m_trg: btcM})
  losAray.apnd(np.sqrt(btcLos))
  tst_temp_los=ses.run(los,fed_dict={l_dat: predict_val_tst,m_tag:
   np.trans([trg_val_tst])})
  tst_los.apnd(np.sqrt(tst_tmp_los))
  if(k+1)%50==0:
     print(‘Loss=’ +str(btcLos))
pyplot.plt(losAray, ‘o-’, labl-’Train Loss’)
pyplot.plt(tst_loss, ‘r--’, labl=’Test Loss’)
pyplot.tile(‘los per Generat’)
pyplot.legnd(loc-’low left’)
pyplt.llabl(‘generat’)
pyplt.mlabel(‘Los’)
pyplt.shw()
```

![一张图示说明了卷积神经网络的层次结构。输入经过卷积、子采样和全连接处理后输出。](img/fig4-11.jpg)

**图 4.11** 多层感知器的训练和测试损失。

除了多层感知器，下一个主题将讨论使用 Keras 的回归模型的工作原理及其代码。

## 4.10 Keras 中从回归到 MLP

早期，研究人员使用回归模型进行分类。后来，他们开始使用在输入层和输出层之间带有隐藏层[[17]](#c04.xhtml_ref17)的简单神经网络。这个模型被称为 MLP（多层感知器）。这里使用 Python 编程，借助 Keras 构建了线性回归和逻辑回归等基本模型。除了描述，还将使用这些模型解释示例，并在后续主题中讨论。

## 4.11 对数线性模型

首先，导入必要的包，并加载鸢尾花数据集，用于训练和测试模型，通过获取花萼长度的值来预测花瓣长度。在五个属性中，前四个属性[[18]](#c04.xhtml_ref18)用作预测器，第五个属性定义类别。下面代码行展示了演示对数线性模型工作原理的代码。训练模型使用下面描绘的代码，加载输入和预测则使用给定的代码。

```
from sklearn.datasets import load_iris
from sklearn.cros_valid import trn_tst_splt
from sklearn.linr_mod import LogisticRegressionCV
from sklearn.linr_mod import LinearRegression
import numpy as np
import matplotlib.pyplot as plt
from keras.models import Sequential
from keras.layers import Dense, Activation
iris=load_iris()
l, m=iris.dat[:, :4], iris.trg
```

加载数据后，使用 scikit-learn 函数将自变量和因变量分类为训练集和测试集，用于交叉验证。然后，使用相应的数据集训练和测试模型以获得结果，测试模型需要使用下面描绘的代码。

```
trn_l, tst_l, trn_m, tst_m=trn_tst_splt(l. m, trn_siz=0.5,
rand_stat=0)
lr=LinearRegression()
lr.fit(trn_l, trn_m)
prd_l=lr. predict(tst_l)
```

除了对数线性模型，下一个主题将讨论使用 Keras 的线性回归模型的工作原理及其代码。

## 4.12 Keras 神经网络用于线性回归

要使用 Keras[[19]](#c04.xhtml_ref19)构建线性回归模型，定义模型的结构并编译它们。然后拟合模型进行训练。构建模型、编译模型、训练和拟合模型的代码如下所示。

```
model=Sequen()
model.add(Dens(16, inpt_shp-(4,)))
model.add(Activat(‘sigmd’))
model.add(Dens(3))
model.add(Activ(‘softmax’))
model.comp(los=’spars_categ_crosentpy’,
opt=’adam’, met=[‘acc’])
model.fit(trn_l, trn_m, verbose=1, btc_siz=1, nb_epoc=100)
los, acc=model.eval(tst_l, tst_m, verbose=0)
print(“\nAccuracy is using keras prediction {:.2f}”, formt(acc))
print(“”\nAccuracy is using keras prediction {:.2f}”.formt(acc))
print(“Accuracy is using regression {:.2f}”.form(lr.score(tst_l,
tst_m)))
```

除了线性回归模型，下一个主题将讨论使用 Keras 的逻辑回归的工作原理及其代码。

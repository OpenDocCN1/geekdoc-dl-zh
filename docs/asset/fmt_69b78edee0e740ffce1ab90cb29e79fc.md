
相同的人脸识别[[13]](#c07.xhtml_ref13)已使用深度学习模型在`TensorFlow`的帮助下实现，其中函数用于人脸识别。

## 7.9 基于深度学习的人脸识别

最初，导入人脸识别所需的包，并使用模型的结构初始化它们。这些步骤的代码如下所示。

```
import cv2
import numpy as np
import os
from random import shuffle
from tqdm import tqdm
from scipy import misc
import tflearn
from tflearn.layers.conv import conv_2d, max_pool_2d
from tflearn.layers.core import input_data, dropout, fully_connected
from tflearn.layers.estimator import regression
import tensorflow as tf
import glob
import matplotlib.pyplot as plt
import dlib
Initialize the variables.
from skimg import io
tf.reset_default_graph()
trn_dir='resize_a/trn'
tst_dir='resize_a/tst'
img_size=200
boxScale=1
lr=le-3
model_nam='quck.model'.format(LR, '2conv-basic')
```

名为`label_img()`的函数已创建用于生成数组形式的标签，名为`detect_faces()`的函数已用于识别图像中的人脸。这两个函数的代码如下所示。

```
def labl_img(img):
    wrd=img.split('(')[-2]
    wrd_labl=wrd[0]
    if wrd_labl=='R': return [1,0]
    elif wrd_labl=='A': return [0,1]
def det_faces(img):
    face:det=dlib.get_forntal_face:det()
    det_face=face:det(image, 1)
    face:frm=[(l.left(), l.top(), l.right(), l.bottom()) for l in
    det_faces]
    return face:fam
def create_trn_data():
    trn_data=[]
    for img in tqdm(os.listdir(trn_dir)):
        labl=labl_img(img)
        path=os.path.join(trn_dir,img)
        img=misc.imread(path)
        img=cv2.imred(path, cv2.imread_grayscale)
        img=cv2.resiz(img, (img_siz, img_siz))
        det_face=det_face(img)
        for n, face:rect in enum(det_face):
            img=Img.formarray(img).crop(face:rect)
            img=np.array(img)
            img=cv2.resize(img, (img_size, img_size))
    shuffle(trn_data)
    np.save('trn_data.npy',trn_data)
    return trn_data
```

名为`create_trn_data()`的函数已用于预处理，`process_tst_data`函数已用于测试数据预处理。训练模型后，为了获得最佳拟合以达到预期结果，训练数据将被拟合到模型中，最后使用准备好的测试数据来获得预测结果。拟合模型和测试数据以获得预测结果的代码如下所示。

```
def process_tst_data():
    tst_data=[]
    for img in tqdm(os.listdir(tst_dir)):
        path=os.path.join(tst_dir,img)
        imgnum=img.split('.')[-2]
        img_num=get_num(imgnum)
        img=misc.imread(path)
        img=cv2.imread(path,cv2,imread_grayscale)
        img=cv2.resize(img,(img_size,img_size))
        detect_faces=detect_faces(img)
        for n, face:rect in enumerate(detected_faces):
            img=Image.formarray(img).crop(face:rect)
            img=np.array(img)
        img=cv2.resize(img, (img_size, img_size)) tst_data.apnd
        ([np.array(img), img_num])
```

训练模型后，下面的代码行有助于获得最佳拟合模型以获得预期结果。

```
trn_data=create_trn_data()
trn=trn_data[:-2]
tst=trn_data[-2:]
m=np.array([k[0] for k in trn]).reshape(-1,200,200,1)
m=[k[1] for k in trn]
tst_l=np.array([k] for k in tst]).reshape(-1,200,200,1)
tst_m=[k[1] for k in tst]
con=input_data(shape=[None, 200, 200, 1], name='Input')
con=conv_2d(con,4,5,activation='relu')
con=max_pool_2d(con, 5)
con=fully_connected(con,8,activation='relu')
con=dropout(con,0,2)
con=fully_connected(connect,2,activation='softmax')
con=regression(con, optimiz='adam', learn_rate=LR,
  loss='categororical_crossentropy', name='targets')
model.fit({'input':L}, {'targets:M}, n_epoch=1, valid_set=({'input':tst_l},
  {'targets':tst_m}), snapshot_step=500, show_metric=True, run_id=
  model_name
```

一旦模型训练完成，下面这行代码将被用于测试和预测结果。

```
tst_data=process_tst_data()
fig=plt.figure()
for num,data in enumerate(tst_data[:12]):
    img_num=data[1]
    img_data=data[0]
    y=fig.add_subplot(3,4,num+1)
    orig=img_data
    data=img_data.reshap(img_size,img_size,1)
    model_out=model.predict([data])[0]
    if np.argmax(model_out)==0:
        str_label='Ronalo'
    elif np.argmax(model_out)==1:
        str_label='amite'
    m.imshow(orig,cmap='gray')
    plt.title(str_labl)
    m.axes.get_laxis().set_visi(False)
    m.axes.get_maxis().set_visi(False)
    plt.show()
```

接下来，将通过代码解释人脸识别中的迁移学习。

## 7.10 迁移学习

迁移学习无非是通过解决一个特定问题来积累知识[[14]](#c07.xhtml_ref14)，并利用获得的知识来解决其他相关类型的问题。这里，通过使用`Inception`模型（一种高效的特征提取模型），将对深度神经网络进行图像分类的预训练。这里考虑使用卷积神经网络，该网络在`ImageNet`上进行了预训练，将被用于迁移学习。将通过移除最后一个全连接层来使用这个网络进行后续训练，然后应用于新的数据集。训练完成后，使用反向传播对权重进行微调。为了实现这一点，需要导入`inception v3`模型来直接对图像进行分类。导入所需的库并定义存储路径以及模型的其他参数和函数后，即可对图像输入进行预训练分类。最后，定义模型并用输入进行测试。迁移学习这些步骤的代码如下所示。为了计算迁移值，使用了一个名为`transfer_value_cache`的函数，如图所示。创建网络后，使用了`Adam`优化器，并通过`TensorFlow`计算准确率。相关代码行如下。

```
%matplotlib inline
import matplotlib.pyplot as plt
import tensorflow as tf
import numpy as np
import os
import inception
incep.dat_dir='D:/'
incept.maybe_download()
model=incep.Incep()
def classify(img_path):
    q=Img.open(img_path)
    q.show()
pred=model.classify(img_path=img_path)
model.print_score(pred=pred, k=10, only_first_name=True)
```

迁移学习完成后，计算了迁移值，相关代码行如下。

```
from incep import trans_valu_cache
file_path_cache_trn=os.path.join(cifar10.data_path,'incep_
    cifair10_trn.pk1')
file_path_cache_tst=os.path.join(cifar10.data_path,'incep_
    cifair10_tst.pk1')
print("Computing Inception for training image ...")
img_scaled=img_trn*255.0
trans_valu_trn=trans_valu_cache(cache_path=file_path_
    cache_trn, img=img_scaled, model=model)
print("Computing Inception for test image ...")
img_scaled=img_test*255.0
trn_valu_tst=trans_valu_cache(cache_path=file_pathcache_tst,
    img=img_scaled, model=model)
l_pty=pt.wrap(l)
with pt.defaults_scope(activat_fn=tf.nn.relu):
    m_pred, loss=l_pty.\ fully_connect(size=1024,name='layer_
        fel').\ softmax_clasfy(num_class=num_class, labl=m_true)
glob_stp=tf.vab(initial_value=0, name='global_step', trn=False)
optmz=tf.trn.AdamOpt(learn_rate=le-4).minimize(loss,
    global_step)
m_pred_cls=tf.argmax(m_pred,dim=1)
corect_predict=tf.equal(m_pred_cls, m_true_cls)
accu=tf.reduce:mean(tf.cast(corect_predt, tf.float32)
session=tf.Session()
session.run(tf.glob_variab_initializ())
```

计算迁移值后，模型将使用`random_batch()`函数进行批量输入训练，并使用`optimize()`函数优化模型性能。这些步骤的代码如图所示。优化后，计算模型的混淆矩阵，并使用`predict_cls()`函数预测图像分类。此步骤的代码如图所示。

```
def random_btc():
    num_img=len(trans_valu_trn)
    idx=np.random.choice(num_img, size=trn_batch_size, replace=
        False)
    l_btc=trn_valu_trn[idx]
    m_btc=labl_trn[idx]
    return l_btc,m_btc
def optimiz(num_iterat):
    start_tim=tim.tim()
    for 1 in range(num_iterat):
        l_btc, m_true_btc=random_btc()
        fed_dict_trn={l:l_batch, m_true:m_true_btc}
        i_global=session.run([global_step,optimiz],fed_dict=fed_dict_trn)
        if(i_global %100==0) or (i==num_iterat-1):
            btc_acc=session.run(accuracy, fed_dict=fed_dict_trn)
            msg="Global Step: {0:>6}, Accuracy of Training Batch:
            {1:>6.14}"
            print(msg.format(i_global, btc_acc)
    end_tim=tim.tim()
    tim_dif=end_tim-start_tim
    print("Usage Time:"+str(timedelta(sec=int(round(tim_dif)))))
    l_btc=trans_valu_trn[idx]
    m_btc=labl_trn[idx]
    return l_btc,m_btc
```

接下来，使用以下代码行计算混淆矩阵并预测分类。

```
from sklearn.metrics import confusion_matrix
def plot_confu_matx(cls_pred):
    cm=confu_matx(m_true=cls_tst, m_pred=cls_pred)
    for k in range(num_classes):
        class_name="({}) ()".format(k, class_names[k])
        print(cm[k,:], classname)
    class_numbers=["({0})".format(k) for k in range(num_classes)]
    print("".join(class_numbers))
    batch_size=256
    def predict_cls(transfer_values, labels, cls_true):
        num_images=len(transfer_values)
        cls_pred=np.zeros(shape=num_images, dtype=np.int)
        k=0
        while k<num_images:
            n=min(k+batch_size, num_images)
            feed_diet=(l:transfer_values[k:n], mtrue:labels[k,n]}
            cls_pred[k:n]=session.run(m_pred_cls, fed_dict=fed_dict)
            k=n
        correct=(cls_true==cls_pred)
        return correct, cls_pred
```

最后，通过调用辅助函数来预测分类，并返回预测的类别及其迁移值。迁移学习模型的性能通过测试准确率这一指标来计算，并打印结果。这些步骤的代码如图所示。

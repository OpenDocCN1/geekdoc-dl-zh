
# 机器翻译

机器翻译（MT）[[13]](#c08.xhtml_ref13)本质上是将数据序列从一种形式处理为另一种形式（从一种语言到另一种语言）。在神经网络方法出现之前，这通常通过统计方法完成。如今，它被称为神经机器翻译，以区别于传统的统计机器翻译。它翻译海量文本数据所需时间非常短。机器翻译已应用于一些领域，例如企业内网公告、演示文稿、图像数据集池等。在处理[[14]](#c08.xhtml_ref14)数据进行分词时，它们通过缓解词级和字符级分词的问题，将不常见的词元视为未知词元。一些数据集包括 JW300、DiaBLa、WMT 2014、MLQA 等。要下载此类数据集，可使用[`metatext.io/datasets-list/translation-task`](https://metatext.io/datasets-list/translation-task)。下面的代码使用 Multi-30k 数据集来展示机器翻译的工作原理。这是一个大型数据集，包含匹配的图片以及德语和英语句子。它还具有多语言-多模态属性。首先导入必要的包，例如 TensorFlow。创建一个`Multi30k`类及其功能。然后通过训练翻译模型来处理数据。代码如下所示。

```python
class Mul30k(MT):
   urls = ['http://www.quest.dcs.shef.ac.uk/wmt16_files_mmt/training.tar.gz',
        'http://www.quest.dcs.shef.ac.uk/wmt16_files_mmt/validation.tar.gz',
        'http://www.quest.dcs.shef.ac.uk/'
        'wmt17_files_mmt/mmt_task1_test2016.tar.gz']
   nam = 'mul30k'
   dirctnam = ''clasmed''
   def splt(cls, exts, fild, root='.data',
        trn='trn', val='val', tst='tst2016', **kwg):
   if 'pat' not in kwg:
        fold = os.pat.join(root, cls.name)
        pat = fold if os.pat.exists(fold) else None
   else:
        pat = kwg['pat']
        del kwg['pat']
   return super(Mul30k, cls).splt(
        exts, fild, pat, root, trn, valid, tst, **kwg)
import tensorflow as tf
def Multi30K(pat):
   data = tf.data.TextLineDataset(pat)
   def con_filt(sour):
    return
tf.logic_not(tf.str.regex_full_match(sour, '([[:space:]][=])+.+([[:space:]][=])+
    [[:space:]]*'))
   data = data.filt(cont_filt)
   data = data.map(lambda x: tf.strng.splt(x, ' . '))
   data = data.unbatch()
   return data
trn= Mul30K(‘http://www.quest.dcs.shef.ac.uk/wmt16_files_mmt/training.
tar.gz’)
```

在机器翻译之后，序列到序列学习将被引入，以解决机器翻译所处理的一些挑战性任务，例如问答、创建聊天机器人和文本摘要等。详细描述将在下文给出。

## 序列到序列学习

序列到序列学习[[15]](#c08.xhtml_ref15)最初由谷歌为机器学习提出。它利用深度学习的优势来翻译输入。在此过程中，它不仅考虑当前词，还考虑相邻词。序列到序列学习适用的一些任务包括文本摘要、对话模型、图像描述等。这里，输入被视为一个词序列，以生成一个输出序列。在每个时间步，它考虑两个输入：一个来自用户，另一个来自前一时刻的输出。此时，两个组件很重要：一个是编码器，另一个是解码器，这也被称为编码器-解码器网络。编码器将输入转换为一个隐藏向量，解码器则利用这个隐藏向量、其自身的隐藏状态和当前输入来生成下一个隐藏向量。最后，它预测序列中的下一个词。LSTM 是研究人员在序列到序列学习中广泛使用的深度学习模型。要实现此模型，首先导入 Keras 的所有必要层和包。然后通过设置编码器和解码器来定义输入序列及其处理步骤，并训练模型。代码如下所示。

```python
from keras.models import model
from keras.layers import Ip, LSTM, dense

enco_ip = Ip(shape=(None, num_enco_tok))
enco = LSTM(latent_dim, return_stat=True)
enco_op, state_h, stat_c = enco(enco_ip)
enco_stat = [state_h, stat_c]
deco_ip = Input(shape=(None, num_deco_tok))
deco_lstm = LSTM(latent_dim, return_seq=True, return_stat=True)
deco_op, _, _ = deco_lstm(deco_ip,
  init_stat=enco_stat)
deco_dense = dense(num_deco_tok, activation=’softmax’)
deco_op = deco_dense(deco_op)
```

在此阶段，通过设置编码器和解码器参数，模型已针对序列预测进行了训练。

```python
model = model([enco_ip, deco_ip], deco_op)
model.compile(optimizer=’rmsprop’, loss=’categorical_crossentropy’)
model.fit([enco_ip_data, deco_ip_data], deco_target_data,
     batch_size=batch_size,
     epoc=epoc,
     vali_split=0.2)
enco_model = model(enco_ip, enco_stat)
deco_stat_ip_h = Ip(shape=(latent_dim,))
deco_stat_ip_c = Ip(shape=(latent_dim,))
deco_stat_ip = [deco_stat_ip_h, deco_stat_ip_c]
deco_op, stat_h, stat_c = deco_lstm(
  deco_ip, init_stat=deco_stat_ip)
deco_states = [state_h, state_c]
deco_op = deco_dense(deco_op)
deco_model = model(
  [deco_ip] + deco_stat_ip,
  [dec_op] + deco_stat)
def deco_seq(ip_seq):
  stat_val= enco_model.predi(ip_seq)
  targ_seq = np.zeros((1, 1, num_deco_tok))
  targ_seq[0, 0, targ_tok_ind[‘\t’]] = 1.
```

在此阶段，通过采样完成了分词。

```python
stop_con = False
dec_sent = ‘’
while not stop_con:
  op_tok, h, c = deco_model.predi( [targ_seq] + stat_value)
   samp_tok_ind = np.argmax(op_tok[0, -1, :])
  samp_char = reverse_targ_char_ind[samp_tok_ind]
  dec_sent += samp_char
  if (samp_char == ‘\n’ or
   len(dec_sent) > max_dec_seq_leng):
    stop_condition = True
  targ_seq = np.zer((1, 1, num_dec_tok))
  targ_seq[0, 0, samp_tok_ind] = 1.
```

在此阶段，需要更新状态。以下是用于更新的代码。

```python
stat_val= [c, h]
  return dec_sent
```

模型的输出如下所示。

```
Input: Hello all.
Decoded: Bonjour a tous.
Input: Good Morning!
Decoded: Bon Matin!
```

这就是序列到序列学习的工作原理。本章清晰地展示了每一种先进的深度学习模型如何工作及其代码。最初从一些先进的深度学习算法开始，例如 AlexNet、VGG、NiN、GoogLeNet、ResNet、DenseNet、GRU、LSTM、D-RNN 和 Bi-RNN。除了这些先进模型外，还介绍了机器翻译以及序列到序列学习，并基于 Keras 和 TensorFlow 平台。

## 参考文献

1.  Tallec, C. and Ollivier, Y., Unbiasing truncated backpropagation through time. *Neural Evol. Comput.,* arXiv, 5, 82–90, 2017.

2.  Tang, J. and Wang, K., Personalized top-n sequential recommendation via convolutional sequence embedding. *Proceedings of the Eleventh ACM International Conference on Web Search and Data Mining*, pp. 565–573, 2018.

3.  Tay, Y., Dehghani, M., Bahri, D., Metzler, D., Efficient transformers: A survey. *Machine Learning,* arXiv, 9, 67–74, 2009.

4.  Teye, M., Azizpour, H., Smith, K., Bayesian uncertainty estimation for batch normalized deep networks. *Machine Learning,* arXiv, 18, 55–64, 2018.

5.  Tieleman, T. and Hinton, G., Lecture 6.5-rmsprop: Divide the gradient by a running average of its recent magnitude. *Neural Netw. Mach. Learn.*, 4, 2, 26–31, 2012.

6.  Turing, A., Computing machinery and intelligence. *Mind*, 59, 433, 1950.

7.  Töscher, A., Jahrer, M., Bell, R.M., The bigchaos solution to the netflix grand prize, in: *Netflix Prize Documentation*, pp. 1–52, 2009.

8.  Uijlings, J.R., Van De Sande, K.E., Gevers, T., Smeulders, A.W., Selective search for object recognition. *Int. J. Comput. Vision*, 2, 154–171, 2013.

9.  Van Loan, C.F. and Golub, G.H., *Matrix computations*, Johns Hopkins University Press, Baltimore, Maryland, United States, 1983.

10. Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A.N., Polosukhin, I., Attention is all you need. *Adv. Neural Inf. Process. Syst.*, 59, 60–78, 2017.

11. Zaheer, M., Reddi, S., Sachan, D., Kale, S., Kumar, S., Adaptive methods for nonconvex optimization. *Adv. Neural Inf. Process. Syst.*, 9, 98–113, 2018.

12. Zeiler, M.D., Adadelta: An adaptive learning rate method. *Machine Learning,* arXiv, 12, 57–67, 2012.

13. Zhang, A., Tay, Y., Zhang, S., Chan, A., Luu, A.T., Hui, S.C., Fu, J., Beyond fully connected layers with quaternions: Parameterization of hyper complex multiplications with 1/n parameters. *International Conference on Learning Representations*, 2021.

14. Zhu, J.-Y., Park, T., Isola, P., Efros, A.A., Unpaired image-to-image translation using cycle-consistent adversarial networks. *Proceedings of the IEEE International Conference on Computer Vision*, pp. 2223–2232, 2017.

15. Zhu, Y., Kiros, R., Zemel, R., Salakhutdinov, R., Urtasun, R., Torralba, A., Fidler, S., Aligning books and movies: Towards story-like visual explanations by watching movies and reading books. *Proceedings of the IEEE International Conference on Computer Vision*, pp. 19–27, 2015.

# 增强型卷积神经网络

## 引言

本章详细讨论了增强型卷积神经网络的结构及其在生物信号处理中的应用。具体而言，本章详细讨论了使用`C-GRU-SVM`模型进行失神癫痫模式检测，并展示了以信号作为输入的相关证明。信号处理涉及信号的分析、合成与修改，其定义为“关于某些现象属性或行为的信息”[[1]](#c09.xhtml_ref1)。例如，在测量信号中检测模式或信息数据。生物信号处理是信号处理的一个应用领域。其中包括脑电图（EEG）——用于确定大脑活动，心电图（ECG）——用于测量心脏活动，肌电图（EMG）——用于确定特定肌肉活动，以及眼电图（EOG）——用于测量眼球运动。每种信号的带宽和幅度[[2]](#c09.xhtml_ref2)各不相同，其测量值如表 9.1 所示。

所有这些信号的幅度都非常低。因此，需要使用仪表放大器来获取噪声较小的稳定信号。这些信号混杂着不需要的信号分量。处理这些信号以提取信息数据是繁琐的。将原始数据转换为临床有用信息的生物信号处理通用方法如图 9.1 所示。

为了提取临床有用信息，存在许多需要在数据分析背景下解决的困难。已经发明了许多基于机器学习（ML）和深度学习（DL）的方法来克服分析问题。在生物电信号中，EEG 信号的时间分辨率很高，达到毫秒（ms）级，本研究将其作为生物信号处理的输入。

| **来源** | **幅度** | **带宽** |
| --- | --- | --- |
| EEG | 1 mV-5 mV | 0.05 Hz-100 Hz |
| ECG | 0.001 mV-0.01 mV | 0.5 Hz-40 Hz |
| EMG | 1 mV-10 mV | 20 Hz-2000 Hz |
| EOG | 0.01 mV-0.1 mV | dc-10 Hz |

**表 9.1** 生物信号的测量值。

![生物信号处理通用方法示意图。原始数据传递至信号记录。涉及的过程包括预处理、时频映射、特征提取以及解释或分类。](img/fig9-1.jpg)

**图 9.1** 生物信号处理通用方法。

### EEG 信号

大脑电活动的记录称为 EEG。大脑包含大量神经元，它们通过相互碰撞来传递信息。这种碰撞会产生少量的电，且是瞬时的[[3]](#c09.xhtml_ref3)。这些电信号在大脑中的正常流动表明个体健康，并决定其行为。因此，记录和分析这些信号可用于诊断不同的神经系统疾病。这些信号是非平稳的，其频率没有特定的时间限制。

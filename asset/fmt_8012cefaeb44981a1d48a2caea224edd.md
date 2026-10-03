
# 使用 GANs 生成合成序列数据

> 原文：<https://pub.towardsai.net/generating-synthetic-sequential-data-using-gans-a1d67a7752ac?source=collection_archive---------0----------------------->

## [深度学习](https://towardsai.net/p/category/machine-learning/deep-learning)

时序数据（具有时间依赖性的数据）在商业中非常常见，从信用卡交易到医疗保健记录再到股票市场价格。但隐私法规限制并大大减缓了对研发至关重要的有用数据的访问。这就产生了对具有高度代表性但又完全私密的合成序列数据的需求，至少可以说这是一种挑战。

生成合成时间序列和顺序数据比表格数据更具挑战性，表格数据通常将一个人的所有信息存储在一行中。在顺序数据中，信息可以分布在许多行中，如信用卡交易，保持行（事件）和列（变量）之间的相关性是关键。此外，序列的长度是可变的；一些案例可能只包含几笔交易，而其他案例可能包含数千笔交易。

时序数据和时间序列[的生成模型已经得到了广泛的研究](https://pubmed.ncbi.nlm.nih.gov/30535151/)，然而，许多这些努力导致了相对较差的合成数据质量和较低的灵活性。在许多情况下，模型被设计成特定于每个问题，因此需要详细的领域知识。

在本帖中，我们描述并应用了一种最新的强大方法的扩展版本来生成合成序列数据—[二重身](https://github.com/fjxmlzn/DoppelGANger)。它是一个基于生成对抗网络（GANs）的框架，具有一些创新，使得复杂序列数据集的合成版本的生成成为可能。

我们在这项工作的基础上引入了两项创新：

1. 加速 GAN 收敛和避免模式崩溃的学习策略。
2. 鉴别器中设计良好的噪声，以在不降低数据质量的情况下使过程有差别地私有，使用修改版本的矩会计策略来提高模型的稳定性。

# 顺序数据生成的常用方法

大多数时序数据生成模型使用以下方法之一：

**动态平稳过程**通过将时间序列中的每个点表示为添加了一些噪声的确定性过程的总和来工作。这是一种广泛使用的方法，通过像[引导](https://eranraviv.com/bootstrapping-time-series-r-code/)这样的技术来建模时间序列。然而，一些长期依赖关系的先验知识，如循环模式，必须纳入约束确定性过程。这使得用复杂的、未知的相关性来建模数据集变得非常困难。

**马尔可夫模型**是一种通过将系统动态表示为条件概率分布来对分类时间序列建模的流行方法。变体，如[隐马尔可夫模型](https://link.springer.com/article/10.1023/A:1007469218079)，也被用于时间序列的分布建模。这种方法的问题是它不能捕捉长期复杂的依赖关系。

**自回归（AR）模型**是动态平稳过程，其中序列中的每个点都被表示为前 *n* 个点的[函数](https://arxiv.org/abs/1801.07736)。非线性 AR 模型（如 ARIMA）非常强大。像马尔可夫模型这样的 AR 模型有一个保真度问题——它们产生的模型过于简单，无法捕捉复杂的时间相关性。

**递归神经网络（RNNs）**最近被用于深度学习中的时间序列建模。像自回归和马尔可夫模型一样，RNNs 使用以前时间步长的滑动窗口来确定下一个时间点。RNNs 还存储一个内部状态变量，该变量捕获时间序列的整个历史。像长短期记忆网络（LTSMs）一样，RNNs 在学习时间序列数据的判别模型方面取得了巨大的成功，这些模型预测以样本为条件的标签。然而，RNNs 不能学习某些简单的时间序列分布。

**基于 GAN 的方法**或生成式对抗网络模型已经成为一种用于生成或扩充数据集（尤其是图像和视频）的流行技术。然而，GANs 在网络数据中的保真度较差，网络数据既有复杂的时间相关性，又有混合的离散-连续数据类型。虽然存在基于 GAN 的时间序列生成技术，例如[医学时间序列](https://github.com/mp2893/medgan)，但这种技术在更复杂的数据上失败，这些数据在长序列上表现出较差的自相关得分，同时易于出现模式崩溃。这是由于数据分布是重尾的并且长度可变。这似乎对 GANs 有很大影响。

# 引入二重身以生成高质量的合成时间序列数据

在这一节中，我将探索最近的模型来生成合成序列数据[分身](https://arxiv.org/pdf/1909.13403.pdf)。我将使用这个基于 GANs 的模型和一个由递归单元组成的生成器，使用两个数据集生成交易数据的合成版本：银行交易和道路交通。我们使用了二重身模型的修改来解决顺序数据的生成模型的局限性。

传统的生成对抗网络（GANs）由于以下问题而难以对序列数据建模：

- 它们没有捕捉到时态特征和它们相关的（不可变的）属性之间的复杂关系：例如，根据所有者的特征（年龄、收入等），交易中的信用卡模式是非常不同的。
- 时间序列中的长期相关性，如日变化模式：这些相关性在性质上与图像中发现的相关性非常不同，图像具有固定的维度，不需要逐像素生成。

二重身融合了一些创新的想法，比如：

- 使用两个网络（多层感知器 MLP 和递归网络）来捕获时间依赖性
- 分离属性生成，以更好地捕捉时间序列及其属性（例如，用户的年龄、位置和性别）之间的相关性
- 批量生成—生成长序列的小堆栈批量
- 去耦归一化—将归一化因子添加到约束要素范围的生成器中

DoppelGANger 将属性的生成与时间序列解耦，同时在每个时间步将属性提供给时间序列生成器。这与传统方法形成对比，在传统方法中，属性和特征是联合生成的。

DoppelGANger 的条件生成架构还提供了更改属性分布和属性条件的灵活性。这也有助于隐藏属性分布，从而增加隐私。

二重身模型还具有根据数据属性生成数据特征的优势。

![](img/c1e7ff5f0e137b2ef242b7dd08fac032.png)

**图 1**：原二重身模型两个发生器模块和两个鉴别器的示意图。信用：[https://arxiv.org/abs/1909.13403](https://arxiv.org/abs/1909.13403)。

这个模型的另一个特点是它如何处理极端事件，这是一个非常具有挑战性的问题。跨样本的序列数据具有广泛的特征值并不罕见，一些产品可能有数千个交易，而另一些只有几个。对于 GANs 来说，这是有问题的，因为它是模式崩溃的可靠方法——样本将只包含最常见的项目，而忽略罕见的事件。对于图像——几乎所有 GANs 工作的焦点——这不是问题，因为分布是平滑的。这就是为什么《二重身》的作者提出了一种创新的方法来处理这些情况：**自动规范化**。它包括在训练之前对数据特征进行归一化，并且将最小和最大范围的特征作为两个附加属性添加到每个样本中。

在生成的数据中，这两个属性通常会将要素缩放回实际范围。这分三步完成：

1. 使用多层感知器（MLP）生成器生成属性。
2. 将生成的属性作为输入，使用另一个 MLP 生成两个“假”（最大/最小）属性。
3. 将生成的真假属性作为输入，生成要素。

# 在银行交易数据上训练二重身模型

首先，我们在银行交易数据集上评估了二重身。用于训练的数据是合成的，所以我们知道真实的分布，并且可以在这里[访问](https://www.dropbox.com/s/yz6por3n3b1o6rn/data.csv?dl=0)。我们的目的是证明这个模型能够学习数据中的时间依赖性。

## 如何准备资料？

![](img/0c0246fdb93550ed445842cf2d023e8a.png)

**图 2**：作为一组不同长度的属性和特征处理的数据的示意图。

我们假设顺序数据由一组最大长度为 `Lmax` 的序列组成—在我们的例子中，我们考虑 `Lmax = 100`。每个序列包含一组**属性** **A**（固定数量）和**特性** **F**（交易）。在我们的例子中，唯一的属性是初始银行*余额*，特征是：交易的*金额*（正或负）和另外两个描述交易的类别：*标志*和*描述*。

要运行该模型，我们需要三个 [NumPy 数组](https://cs231n.github.io/python-numpy-tutorial/#:~:text=A%20numpy%20array%20is%20a,the%20array%20along%20each%20dimension.)：

1. **data_feature**：训练特征，[NumPy float32 数组格式](https://numpy.org/doc/stable/user/basics.types.html)。大小为 `[(训练样本数) x (最大长度) x (特征的总尺寸)]`。分类特征通过一键编码存储。
2. **data_attribute**：训练属性，NumPy float32 数组格式。大小为 `[(训练样本数) x (属性总维数)]`。
3. **data_gen_flag**：表示特性激活的标志数组。大小为 `[(训练样本数) x (最大长度)]`。

此外，我们需要一个包含每个变量的数据类型、规范化和基数的类输出对象列表。在这种情况下，它是：

```
data_feature_outputs = [
output.Output(type_=OutputType.CONTINUOUS,dim=1,normalization=Normalization.ZERO_ONE,is_gen_flag=False), 
# time intervals between transactions (Dif)
    output.Output(type_=OutputType.DISCRETE,dim=20,is_gen_flag=False), 
# binarized Amount
    output.Output(type_=OutputType.DISCRETE,dim=5,is_gen_flag=False),
# Flagoutput.Output(type_=OutputType.DISCRETE,dim=44,is_gen_flag=False) 
# Description    
]
```

列表的第一个元素是事件之间的时间间隔 `Dif`，接着是 1-hot 编码的交易值（金额），接着是标志，第四个是交易描述。所有的 `gen_flags` 都被设置为 False，因为它是一个内部标志，以后会被模型本身修改。

该属性被编码为一个连续变量，归一化值在 -1 和 1 之间，以说明负余额：

```
data_attribute_outputs = [output.Output(type_=OutputType.CONTINUOUS,dim=1,normalization=Normalization.MINUSONE_ONE,is_gen_flag=False)]
```

此模拟中使用的唯一属性是初始平衡。每一步的余额只需添加相应的交易金额即可更新。

我们使用[模糊处理器](http://hazy.com)来预处理每个序列，并以正确的格式重塑它。

```
n_bins = 20
processor_dict = {
            "by_type": {
                  "float": {
                    "processor": "FloatToOneHot", #FloatToBin"
                    "kwargs": {"n_bins": n_bins}
                  },
                  "int": {
                    "processor": "IntToFloat",
                    "kwargs": {"n_bins": n_bins}
                  },
                  "category": {
                    "processor": "CatToOneHot",

        },
                 "datetime": {
                    "processor": "DtToFloat",
                  }
                }
        }from hazy_trainer.processing import HazyProcessor
processor = HazyProcessor(processor_dict)
```

现在我们将读取数据，并使用函数 `format_data` 对其进行处理。辅助变量 `categories_n` 和 `categories_cum` 分别存储变量的基数和基数的累积和。

```
data=pd.read_csv('data.csv',nrows=100000)    # read the datacategorical = ['Amount','Flag','Description'] 
continuous =['Balance','Dif']
cols = categorical + continuous
processor = HazyProcessor(processor_dict) #call Hazy processor
processor.setup_df(data[cols]) # setup the processor
categories_n = [] # Number of categories in each categorical variable
for cat in categorical:
    categories_n.append(len(processor.column_to_columns[cat]['process']))

categories_cum = list(np.cumsum(categories_n)) # Cumulative sum of number of categorical variables
categories_cum = [x for x in categories_cum] # We take one out because they will be indexes
categories_cum = [0] + categories_cum

def format_data(data, cols, nsequences=1000, Lmax=100, cardinality=70):
''' cols is a list of columns to be processednsequences  number of sequences to use for training
   Lmax is the maximum sequence length
   Cardinality shape of sequences'''
   idd=list(accenture.Account_id.unique()) # unique account ids
   data.Date = pd.to_datetime(data.Date) # format date
  # dummy to normalize the processors
 data['Dif']=np.random.randint(0,30*24*3600,size=accenture.shape[0])    data_all = np.zeros((nsequences,Lmax,Cardinality))
   data_attribut=np.zeros((nsequences))
   data_gen_flag=np.zeros((nsequences,Lmax))
   real_df = pd.DataFrame()
   for i,ids in enumerate(idd[:nsequences]):
      user = data[data.Account_id==ids]
      user=user.sort_values(by='Date')
      user['Dif']=user.Date.diff(1).iloc[1:] 
      user['Dif']=user['Dif'].dt.seconds 
      user = user[cols]
      real_df=pd.concat([real_df,user])
      processed_df = processor.process_df(user)
      Data_attribut[i] = processed_df['Balance'].values[0]
      processed_array = np.asarray(processed_df.iloc[:,1:)
      data_gen_flag[i,:len(user)]=1
      data_all[i,:len(user),:]=processed_arrayreturn data_all, data_attribut, data_gen_flag
```

**数据**

[数据](https://www.dropbox.com/s/yz6por3n3b1o6rn/data.csv?dl=0)包含大约 1000 万笔银行交易，我们将从中抽取 100,000 笔交易作为样本，其中包含 5,000 个不同的账户，每个账户平均有 20 笔交易。我们考虑以下领域：

- 交易日期
- 交易金额
- 保持平衡
- 交易标志（5 级）
- 描述（44 级）

下面是标题所用的数据：

![](img/b7ee7151ea16d463c9f7ab494ea166af.png)

表 1：银行交易数据示例

如前所述，时间信息将被建模为两个连续事务之间的时间差（以秒为单位）。

![](img/8dfa63f8763aee02537707a33b6c04e4.png)

**图 3**：不同*描述*的交易柱状图，分离为收入和流出。

![](img/4dd539b2d27cb4cff355a8355a9207e1.png)

**图 4：** 不同时间分布的交易热图。

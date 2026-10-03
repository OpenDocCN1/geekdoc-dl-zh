
```python
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize
def rem_stp_words(txt):
    tokens = word_tokenize(txt)
    fw= [w for w in tokens if w not in stopwords.words('english')]
    filtered_text = ' '.join(fw)
    return filtered_text
df1['review']=df1['review'].apply(rem_stp_words)
```

```python
df1.iloc[2][0]
```

```
'I loved movie much Im big fan Amanda Byness recently ended show I admire herbesides body acting capability She good actressThe movie great Its girl named Viola wants play soccer school cuts girls soccer team gets upset Her brother set go prestigious school decides leave England So Viola wants make impression playing soccer team boarding school She goes school tries soccer team She gets Meanwhile meets Duke sensitive guy plays soccer team He really likes Olivia Laura Ramsey likes Sebastianwho really viola Sebastian dating Monique suspects Sebastian isnt himselfThis certainly NOT chick flick I enjoyed lot Its funny lovable I dont think I seen AManda act better'
```

### 使用词干提取转换为基础形式

我们执行词干提取，使用`PortStemmer`将所有词元转换为其基础形式，如下所示：

```python
from nltk.stem import PorterStemmer
ps= PorterStemmer()
def stem_words(txt):
    words=word_tokenize(txt)
    sw= [ps.stem(w) for w in words]
    text=' '.join(sw)
    return text
df1['review']=df1['review'].apply(stem_words)
```

让我们将标签类别转换为数值形式，例如“正面”为 1，“负面”为 0。

| **`In []`** | `df1['sentiment'].replace({'positive':1,'negative':0}, inplace=True)` `df1.head()` |

| **`Out[]`** |  |

![](img/Figure-6.12.jpg)

**图 6.12：** 将“情感”转换为数值后的数据集

### 特征工程

为了使用分类模型来解决这个问题，我们需要进行特征工程。为此，我们使用上一节讨论的词袋模型将文本转换为向量形式。让我们借助以下代码来提取特征：

| **`In []`** | `from sklearn.feature_extraction.text import CountVectorizer` `CountV = CountVectorizer(max_features=1000) #` `X = CountV.fit_transform(df1['review']).toarray() # 将其转换为 numpy 数组` `X.shape` |

| **`Out[]`** | `(1000,1000)` |

| **`In []`** | `y=df1.iloc[:,-1].values` `y.shape` |

| **`Out[]`** | `(1000,)` |

现在，我们将使用`sklearn`库定义一个 80:20 比例的训练集和测试集划分：

| **`In []`** | `from sklearn.model_selection import train_test_split` `X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)` `X_train.shape` |

| **`Out[]`** | `(800,1000)` |

### 模型训练

我们使用了朴素贝叶斯分类模型来训练数据，如下所示：

| **`In []`** | `from sklearn.naive_bayes import GaussianNB` `clf = GaussianNB()` `clf.fit(X_train,y_train)` |

### 预测

我们使用`predict()`方法并提供测试数据来预测结果：

| **`In []`** | `pred=clf.predict(X_test)` |

### 性能评估

最后，我们通过计算准确率分数来评估性能，在我们的示例中为 69.5%。

| **`In []`** | `from sklearn.metrics import accuracy_score` `print(accuracy_score(y_test,pred))` |

| **`Out[]`** | `0.695` |

让我们使用支持向量机分类算法并比较准确率：

| **`In []`** | `from sklearn import metrics` `from sklearn import model_selection` `from sklearn import svm` `X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)` `#创建一个 svm 分类器` `clf = svm.SVC(kernel='linear') # 线性核` `#使用训练集训练模型` `clf.fit(X_train, y_train)` `#预测测试集的响应` `y_pred = clf.predict(X_test)` `print("Accuracy:",metrics.accuracy_score(y_test, y_pred))` |

| **`Out[]`** | `0.72` |

我们借助支持向量机和朴素贝叶斯算法的监督学习技术实现了 NLP 用例，观察到支持向量机的准确率分数更高，即 72%。我们已经在*第 3 章，数据准备与机器学习*中学习了这两种算法的工作原理。

### 结论

使用 NLP，可以利用文本、非结构化数据来提取洞察。本章有助于理解 NLP 的应用，并利用 NLTK 的各种功能来处理文本分析中的语言学问题。它概述了 NLP 流程，可以帮助读者构建实时 NLP 应用程序。

NLP 本身是一个广阔的领域，包含各种 AI 应用，如聊天机器人、文本摘要和机器翻译；然而，本章旨在帮助理解与 NLP 相关的基本入门概念。本章实现的用例提供了 NLP 流程以及文本预处理中需要执行的各种步骤的概念。

尽管 NLP 已被证明是增长最快的领域之一，但在未来仍有一些 NLP 挑战需要解决，例如语言歧义、精确度、语言的演变使用、语音语调等。

### 要点回顾

*   NLP 是 AI 的一个子领域，涉及语言学领域，使机器能够理解人类语言。借助 NLP，我们将能够像与其他人交流一样与机器交流。

*   自然语言处理无非是机器理解自然语言并理解数据的能力。这里的数据指的是文本形式的数据或音频形式。

*   NLP 的各种应用包括：

    | **自动摘要** | 此应用程序获取大量文本并以精确的方式为您提供摘要。 |

    | **语言翻译** | 一个著名的例子是谷歌翻译，其中文本从一种语言转换为另一种语言。 |

    | **社交媒体监控** | 分析社交媒体上的大量文本并检索有价值的见解是社交媒体监控的一个例子。 |

    | **聊天机器人** | 它无非是一个 AI 程序，通过消息传递模拟类似人类的自然语言对话。 |

    | **语音助手** | 它是一种可以接受人类口语命令并执行任务的设备。 |

    | **文本分类** | 将文本或文档分类到预定义类别中就是文本分类。 |

*   NLTK 是一个自然语言工具包，是一个用 Python 编写的库；因此，由于其易用性而被广泛使用。我们可以使用它执行各种功能，例如分类、分词、词干提取、标注等等。

*   NLTK 语料库是一组句子/书面文本，可用作输入。

*   NLP 流程包含三个主要步骤，如下所示：

    1.  **文本预处理**：此步骤包含移除不需要的文本、文本清理、规范化以及将文本转换为适合特征提取的形式。

    2.  **特征提取**：此步骤包含特征提取的过程，并创建一个特征矩阵，以便进一步输入到机器学习模型中。

    3.  **建模**：此步骤包括选择机器学习算法、创建模型、将训练数据拟合到模型中以及进行预测。

*   文本预处理涉及以下步骤，为将文本输入模型做准备：

    | **步骤** | **描述** |

    | 词分词 | 将文本分割成最小单位，即单词，就是词分词。 |

    | 句子分词 | 将文本分割成句子就是句子分词。 |

    | 频率分布 | 频率分布将帮助我们获取样本文本中每个单词的出现情况。 |

    | 停用词 | 文本数据中的一些单词不贡献任何重要性，在从文本中检索信息时不发挥任何作用。这些单词被称为停用词。 |

    | 词干提取 | 词干提取是将单词还原为其基本形式的过程。 |

    | 词形还原 | 在这种方法中，与词干提取不同，单词通过使用词汇和形态分析转换为基本形式。 |

    | 词性标注 | 它帮助我们将每个单词标注到语法组中，如名词、动词、副词、形容词等。 |

    | 命名实体识别 | 当您拥有大量非结构化数据时，了解文本中的关键元素非常重要，例如名称、地点、品牌等。这些被称为命名实体。 |

*   **特征提取**：文本数据高度非结构化；然而，机器学习算法需要固定长度的数据，这被称为向量。这可以通过词袋模型来实现。

*   **建模**是 NLP 流程的最后一步，包括设计机器学习模型、将其参数拟合到训练数据以及对新数据进行预测。

# 索引

**符号**

2D 数组

创建 33

3D 数组

创建 39

**A**

激活函数

关于 195

Sigmoid 函数 195

## tanh 函数 195

### 智能体类型

- 人类智能体 11

- 机器人智能体 11

- 软件智能体 11

### AI 智能体与环境

- 概述 10, 11

- 智能体 12

- 智能体，特性 13

- 理性智能体，构建 12

- 结构 11, 12

### AI 应用 5-7

- AI 在广告中的应用 6

- AI 在农业中的应用 7

- AI 在市场营销中的应用 6

### AI 发展阶段 7, 8

### 算法

- 选择 138-140

### Anaconda 导航器 26

### 数组元素

- 访问 34

### 数组操作 44

### 数组切片

- 用于访问多个值 35, 36

### 通用人工智能 (AGI) 8

### 人工智能 (AI)

- 概述 2, 3, 9

- 机器，创建 3

- 需求 4, 5

- 图灵测试 4

- 与深度学习 (DL) 的对比 8

- 与人类智能的对比 3

- 与机器学习 (ML) 的对比 8

### 专用人工智能 (ANI) 7

### 人工神经网络 (ANN) 192, 199

### 超级人工智能 (ASI) 8

## B

### 反向传播 197

### 词袋 (BoW) 模型

- 示例 233, 234

- 特征提取 232

- 使用 sklearn 库实现 235, 236

- 词汇表，管理 234

### 条形图 76

### 大数据 5

### 二元分类 111

### 二元向量 234

### 箱线图 78, 86, 87

### 广播 41, 42

## C

### 基于质心的聚类 141

### 分类

- 概述 96, 111

- 算法 111, 112

- 二元分类 111

- 决策树算法 118-120

- K-近邻 (KNN) 120

- 逻辑回归分类 112

- 多类别分类 111

- 朴素贝叶斯分类器 116

- 性能，评估 121

- 支持向量机 (SVM) 117

- 与聚类的对比 142

### 分类算法

- 用于预测贷款资格 125-138

### 分类，评估方法

- 分类报告方法 123-125

- 交叉验证方法 122

- 留出法 122

- 接收者操作特征 (ROC) 曲线 125

### 分类报告方法 123-125

### 分类器 171

### 聚类

- 概述 141

- 类型 141

- 在无监督学习中的应用 140

- 与分类的对比 142

### 聚类方法

- 基于密度的聚类 141

- 基于分布模型的聚类 141

- 模糊聚类 142

- 层次聚类 142

- 划分聚类 141

### 聚类特性

- 概述 143

- 银行客户，使用 K-Means 算法聚类 144-152

- 数据，使用 K-Means 算法聚类 143

- 指标，评估 143

### 认知建模 4

### 颜色空间

- 概述 166

- BGR 166

- 灰度 167

- HSV 167

- 图像，转换为 167

### 计算机图像

- 表示 159, 160

### 计算机视觉

- 概述 5, 6, 159

- 工作原理 159

### 卷积神经网络 (CNN) 199

### 相关矩阵 83, 84

### 交叉验证方法 122

## D

### DataFrame

- 概述 48

- CSV 数据，加载 52, 53

- 数据，描述 56, 57

- 数据，检查 53-55

- 数据子集，检索 58

- 数据，汇总 56, 57

### Pandas 中的数据结构

- DataFrame 48

- Series 48

### Python 中的数据结构

- 字典 30

- 列表 29

### 数据子集

- 索引 60, 61

- 选择 58-60

- 切片 60

### 数据可视化

- 概述 70

- Matplotlib 70

- Seaborn 库，绘图 79, 80

### 决策边界 117

### 决策树算法 118-120

### 深度学习 (DL)

- 概述 4, 10, 189-193

- 源于传统机器学习 191

- 手写检测，使用 TensorFlow 的用例 200-208

- 神经网络 (NN) 类型 199

- 技术 190

- 与人工智能 (AI) 的对比 8

- 与机器学习 (ML) 的对比 8

### 深度学习 (DL) 框架

- 概述 199

- Keras 199

- PyTorch 200

- TensorFlow 200

### 深度神经网络 (DNN) 189

### 基于密度的聚类 141

### 字典

- 概述 30

- 操作 30, 31

### 基于分布模型的聚类 141

### DL 技术

- 应用 191, 192

### Dunn 指数 143

## E

### elif 语句 27

### else 语句 27

### 熵指数 119

### 探索性数据分析 (EDA)

- 概述 47

- DataFrame，使用 51

- 过滤 62-69

- Series，使用 48, 50

- 任务，执行 47, 48

- 使用 Pandas 48

## F

### 人脸检测

- 概述 171

- 级联概念 171

- Haar 级联 171, 172

- 实现 172-175

### 人脸识别

- 概述 175

- 实现 175

- OpenCV 识别器 176

### 特征提取 220

### 前馈网络 199

### 前馈神经网络 196

### 流程控制语句

- elif 语句 27

### else 语句

27

#### if 语句

27

#### 循环

28

### for 循环

28

### 前向传播

196

### 频率分布

226

### 模糊聚类

142

## G

#### 基尼指数

119

#### 梯度下降

103

#### 梯度下降优化器

198

#### 图形处理单元 (GPU)

190

## H

#### Haar 级联

171, 172

#### 手写检测

- 使用案例，结合 TensorFlow 的深度学习 (DL) 200-208

#### 层次聚类

142

#### 直方图

76-78

#### 留出法

122

#### 人工代理

11

#### 人类智能

- 与人工智能 (AI) 的对比 3

#### 超参数调优

99

#### 超平面

117

## I

#### if 语句

27

#### 图像处理

- 需求 160

#### 图像处理，使用案例

- 自动标记 160

- 手写文本识别 161

- 医学成像 160

- 光学字符识别 161

- 反向搜索引擎 161

- 安全监控系统 161

#### 图像属性，特征

- `dtype` 164

- `shape` 164

- `size` 164

#### 初始化数组

- 创建 33

#### 簇间距离

143

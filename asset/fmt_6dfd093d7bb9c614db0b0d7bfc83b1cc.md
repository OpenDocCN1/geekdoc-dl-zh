
# 第9章

## 案例研究 IV

## 图像描述生成

### 9.1 问题陈述

案例研究IV展示了深度学习在图像描述生成问题中的实际应用。在本案例研究中，我们使用了`ResNet50`模型与长短期记忆（`LSTM`）网络，通过深度学习生成图像的文本描述。`LSTM`是一种能够处理文本、语音或视频序列的`RNN`类型。它广泛应用于自然语言处理、音频/视频分析、情感分析等领域的序列数据建模。为了训练和测试我们的模型，我们使用了一个名为“Flickr 8k Dataset”的开源数据集。该数据集包含8091张图像及其对应的描述。每张图像有五个不同的描述，清晰地描述了显著的实体和事件。该数据集可以从Kaggle网站下载[1]。“flickr8k”文件夹内的“Images”文件夹包含所有`.jpg`格式的图像，“caption.txt”文件包含所有描述。我们在本案例研究中的目标是使用`CNN`和`RNN`训练一个深度学习模型，使其能够基于训练的知识从图片生成描述。我们建议本书读者下载数据集，并按照第5章（用于GPU设置）给出的说明以及本章提供的代码来重现结果。

图9.1展示了使用`CNN`和`LSTM`进行学习过程的示意图。在本案例研究中，我们使用了一种注意力机制算法，该算法允许模型在训练过程中关注图像的不同位置。首先，图像通过`CNN`处理以生成特征，这些特征经过注意力机制，为不同的特征向量提供不同的权重以突出显示。然后，这些特征与经过标记的描述一起输入`LSTM`进行训练。在数据集上成功训练和测试后，我们使用了几张随机图像（从网上下载）来评估模型的性能，通过为未见过的图像生成有意义的描述。图9.1展示了将`CNN`和`RNN`（`LSTM`）架构应用于图像描述生成任务的示意图。

![图9.1 使用CNN和LSTM架构进行图像描述生成任务的示意图。](img/da9f77d3d9a79b9746b7f45ac2e474ee_143_0.png)

在接下来的章节中，将解释用于训练和测试操作的`Python`代码。本章中呈现的所有代码均使用Anaconda的Spyder集成开发环境（IDE）编写和执行。需要注意的是，应使用Anaconda Navigator启动Spyder IDE，或在“Anaconda Prompt”中执行“spyder”命令。否则，程序可能找不到PyTorch所需的CUDA环境，并且Spyder控制台中的“torch.cuda.is_available()”命令将返回“False”。

### 9.2 定义默认配置

我们的第一个任务是创建能够将相似类型的数据和函数分组的`Python`类。`Python`中的“类”形成一个对象，用于维护一组属性。在此程序中，创建了一个新的类变量（`DefaultConfigs`）来设置或定义可在整个程序中使用的重要默认参数（对象）。“DefaultConfigs”类通过名为“config”的变量调用（图9.2），所有类属性都可以使用引用运算符点“.”来访问。这里，声明的类对象“data_dir”和“Image_PATH”被定义为分配“Images”文件夹和描述文本的数据位置。“img_width”、“img_height”、“channels”、“lr”（学习率）、“batch_size”、“epochs”和“seed”被定义为分配默认数值。

```python
class DefaultConfigs(object):
    data_dir = r"C:\Users\tariqarif\Desktop\Image_Captioning\archive"
    Image_PATH = '/flickr8k/images/'
    img_width = 512
    img_height = 512
    channels = 3
    lr = 0.001
    batch_size = 32
    epochs = 15
    seed= 12

config = DefaultConfigs()
```

**图9.2** 创建一个“DefaultConfigs”类来定义将在整个程序中使用的参数。

### 9.3 随机种子和导入模块/库

本节介绍了运行图像描述生成深度学习模型所需的主要模块和库。首先，我们导入`Python`的“random”、“numpy”和“torch”库。然后定义了一个函数“set_all_random_seed”，使用图9.2中分配的默认种子来设置“numpy”和“torch”的随机种子。图9.3显示了在Spyder编辑器中导入这些库和函数的命令。

```python
import random
import numpy as np
import torch

def set_all_random_seed(seed = config.seed):
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)
    return seed
print(f'random seed {set_all_random_seed()}')
```

**图9.3** 导入“random”、“numpy”和“torch”库，并定义“set_all_random_seed”函数。

```python
import pandas as pd

caption_df = pd.read_csv(f'{config.data_dir}'+"/flickr8k/captions.csv")
```

### 为每张图片随机选取一个描述

```python
image_ids = [i for i in caption_df['image'].unique()]

captions = []

for i in image_ids:
    captions.append(caption_df.loc[caption_df['image']==i]['caption'].iloc[random.randint(0, 4)])

df = pd.DataFrame({'image':image_ids, 'caption':captions})
```

```python
##############
from sklearn.model_selection import train_test_split

train_data_list,valid_data_list = train_test_split(df,test_size = 0.2,random_state = config.seed+1)
```

**图 9.4** 导入“pandas”并创建一个数据框，为每张图片随机选取一个描述。同时，导入“train_test_split”以划分训练和验证数据列表。

为了从数据集中读取数据并创建数据框，我们导入了“pandas”库。在数据集中，每张图片在一个文本文件中有五个不同的描述。我们将这个文本文件转换为“.csv”文件。这可以通过将`captions.txt`文件拖放到一个空的电子表格（如Excel）中，然后从“数据”选项卡中选择“文本分列”选项来完成。将有一个选项可以选择“分隔符号”，然后点击“下一步”选择“制表符”和“逗号”作为分隔符，将这些数据（图片名称和描述）分到两列中。然后将文件保存为“.csv”格式（例如，`captions.csv`），其中图片名称和对应的描述分别位于不同的列。在这个例子中，我们希望以这样的方式预处理数据：在训练过程中，算法为每张图片随机选取五个描述中的一个。图 9.4 展示了使用图片列表和“captions.csv”文件中的一个随机描述来创建数据框的`Python`代码。

“sklearn.model_selection”类用于为训练预处理数据。所有数据使用“train_test_split()”方法随机划分为训练集和测试集。图 9.4 显示了训练图片的划分情况，其中测试数据大小占总训练数据的20%。一个整数（`config.seed+1`）13被赋值给“random_state”，以便代码稍后可以重现相似的输出。

### 9.4 对描述进行分词

对于自然语言处理，我们需要将描述单词分解为称为标记的可管理单元。大多数用于文本分析的深度学习模型都需要单词的标记化版本，其中每个单词被分配一个数值而不是原始字母。这有助于模型通过降低输入的维度来高效学习。在英语中，通常字母的组合构成有意义的单词。因此，可以在文本输入中按单词级别进行分词，单词之间用空格分隔。在这个案例研究中，我们使用了自然语言工具包（NLTK）库来为模型训练对单词进行分词[2]。NLTK提供了易于使用的接口，用于访问许多词汇资源和文本处理库套件。图 9.5 展示了如何导入NLTK将单词转换为小写，并将描述文本数据分配到不同的标记中。“nltk.download('punkt')”命令只需要在第一次运行时执行。一旦下载完成，我们应该注释掉那一行。“collections”模块中的“counter”模块用于计算每个标记在标记中出现的次数。这里，使用一个阈值变量来丢弃任何等于或少于两个单词的描述。

```python
##用于分词的库
caption = caption_df.iloc[0].caption
#NLTK
import nltk
nltk.download('punkt') #仅第一次运行
tokens_nltk = nltk.tokenize.word_tokenize(str(caption).lower())

####################
##为数据集创建词汇表（即所有单词的字典）
from collections import Counter
counter = Counter()
for i in range(len(caption_df)):
    caption = str(caption_df.iloc[i].caption)
    tokens = nltk.tokenize.word_tokenize(caption.lower())
    counter.update(tokens)

threshold = 2 # 如果单词频率小于'threshold'，则该单词被丢弃。
words = [word for word, cnt in counter.items() if cnt >= threshold]
```

**图 9.5** 导入NLTK库用于单词分词。

现在，一个名为“Vocabulary”的类被用来创建两个字典，一个用于单词，一个用于对应的索引。重复的单词和索引不会被添加到字典中。一个词汇包装器添加了四个唯一的标记‘<pads>’、‘<start>’、‘<end>’和‘<unk>’，分别定义索引‘0’、‘1’、‘2’和‘3’（图 9.6）。因此，每个描述都将以‘<start>’索引开始，并以‘<end>’索引结束。在描述中，我们总共发现了4669个单词（包括唯一标记），它们构成了训练过程的词汇字典。

### 9.5 定义数据集类和属性

导入“Dataset”库是为了在训练过程中有效维护数据集，“transform”库用于转换图像[3]，“cv2”库用于读取图像文件[4]，“augmenters”库用于实现图像增强序列，如裁剪、水平/垂直翻转、池化[5]。导入这些库和模块的命令如图 9.7 所示。

```python
##用于创建字典的词汇包装器
class Vocabulary(object):
    def __init__(self):
        self.word2idx = {}
        self.idx2word = {}
        self.idx = 0

    def add_word(self, word):
        if not word in self.word2idx:
            self.word2idx[word] = self.idx
            self.idx2word[self.idx] = word
            self.idx += 1

    def __len__(self):
        return len(self.word2idx)
# 创建一个词汇包装器并添加一些特殊标记。
vocab = Vocabulary()
vocab.add_word('<pad>')
vocab.add_word('<start>')
vocab.add_word('<end>')
vocab.add_word('<unk>')
# 将单词添加到词汇表中。
for i, word in enumerate(words):
    vocab.add_word(word)
```

**图 9.6** 创建单词和索引的词汇字典，并为“<pads>”、“<start>”、“<end>”和“<unk>”分配唯一标记。

定义了一个名为“ImageCaptionDataset”的新类变量，它有五个不同的属性。这些属性是“images_df”、“augment”、“mode”、“mean”和“std”。这些属性赋值如图 9.8 所示。“__init__”方法用于设置实例的初始值，“__len__”方法返回图像数据框中的图像项目数量，“__getitem__”方法读取图像和对应的索引。“augmentor()”方法被“__getitem__”使用，以辅助生成人工图像。“__getitem__”还使用“ToTensor()”将“ndarray”（图像特征）转换为张量，并将像素强度值从0缩放到1[6]。该方法将描述转换为小写，然后创建标记。这些标记被添加到一个名为“caption”的列表中，该列表以‘<start>’（即1）开始，后跟描述的标记，最后以‘<end>’（即2）结束。如果验证数据中找不到标记，它将分配‘<unk>’（即3，表示未知）。‘<pad>’标记用于填充，以标准化一批中单词序列的长度。“ImageCaptionDataset”类的第一部分如图 9.8 所示。

```python
#数据集
from torch.utils.data import Dataset
from torchvision import transforms as T
import cv2
from imgaug import augmenters as iaa
```

**图 9.7** 导入“Dataset”、“transforms”、“cv2”和“augmenters”用于数据处理。

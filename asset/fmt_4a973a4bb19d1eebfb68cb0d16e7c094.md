
# 嵌入示例输出

```
 1 21          21      desk  [0.012808148749172688, -0.020803043618798256, ...    0.890\
 2 042
 3 5            5     house  [-0.007176146376878023, 0.007186704780906439, ...    0.874\
 4 353
 5 9            9  computer  [-0.003079379675909877, -0.014275545254349709,...    0.861\
 6 701
 7 28          28     floor  [0.018671365454792976, -0.021179255098104477, ...    0.861\
 8 466
 9 8            8     phone  [-0.0014444905100390315, -0.02283545397222042,...    0.853\
10 143
11 11          11      book  [-0.006829570047557354, -0.019116051495075226,...    0.838\
12 060
13 24          24      lamp  [0.006781177595257759, -0.008739246986806393, ...    0.833\
14 910
15 27          27      door  [-0.004837467800825834, -0.02687481977045536, ...    0.833\
16 266
17 40          40     photo  [0.004301978275179863, -0.031353630125522614, ...    0.833\
18 180
19 13          13      food  [0.022320540621876717, -0.026822732761502266, ...    0.831\
20 016
```

你可以尝试运行代码，并输入其他词语（如“dog”、“hat”、“fashion”、“phone”、“video game”等）来查看结果。

## 深入了解：嵌入的工作原理

嵌入的概念并非新事物，它已经存在了很长时间。然而，近年来由于深度学习的兴起以及 Word2Vec、GloVe 和 FastText 等词嵌入的成功，它变得越来越受欢迎。

嵌入能够理解“Apple”比“Dog”更接近“Banana”，这是基于它们在大型数据集中的使用和上下文来捕获词语之间语义关系的结果。这个过程可以分解为几个关键组成部分：

*   **基于上下文的训练**：嵌入是通过在大规模文本语料库上训练模型生成的。这些模型，例如 [Word2Vec](https://en.wikipedia.org/wiki/Word2vec)、[GloVe](https://en.wikipedia.org/wiki/GloVe) 或 [BERT](https://en.wikipedia.org/wiki/BERT_(language_model))，通过观察词语在句子中的使用方式来学习。例如，“Apple”和“Banana”可能经常出现在与水果、食物、饮食习惯或营养相关的相似上下文中，而“Dog”则出现在与动物、宠物或户外活动相关的上下文中。

*   **捕获语义关系**：通过训练，模型学会将词语与其上下文关联起来。这意味着出现在相似上下文中的词语在嵌入空间中被放置得更近。模型并不像人类那样理解“Apple”或“Banana”的含义，而是认识到这些词语共享相似的使用模式，从而将它们与具有不同关联的“Dog”区分开来。

*   **高维向量空间**：在高维向量空间中，每个词被表示为一个向量（空间中的一个点）。这些点之间的距离是语义相似性的度量。像余弦相似度这样的技术被用来衡量这些向量之间的接近程度。“Apple”和“Banana”的向量会更接近，而“Dog”则会离这两个词更远。

*   **从共现中学习**：其基本原理是，具有相似含义的词语比含义不相关的词语更频繁地出现在相似的上下文中。这一原理通常被概括为“[通过词语的伙伴来认识它](https://en.wikipedia.org/wiki/John_Rupert_Firth)”，它允许嵌入模型推断出“Apple”和“Banana”是相关的（两者都是水果），并且两者都与“Dog”截然不同。

# 高级嵌入示例

## 预测您偏好的咖啡

本部分的目标是根据用户的输入推荐最佳的咖啡混合豆。例如，如果用户输入“*Ethiopia Dumerso*”，程序将发现“*Ethiopia Dumerso*”、“*Ethiopia Guji Natural Dasaya*”和“*Organic Dulce de Guatemala*”是与他们选择最接近的混合豆。因此，我们将开发的应用程序的输出将包含这三种混合豆。

我们需要一个可以从 Kaggle 下载的数据集。访问 Kaggle 并下载名为 [simplified_coffee.csv](https://www.kaggle.com/datasets/schmoyote/coffee-reviews-dataset?select=simplified_coffee.csv) 的数据集。（您需要创建一个账户。）或者，您可以在 [eon01/Openai_GPT_for_Python_Developers_Files](https://github.com/eon01/Openai_GPT_for_Python_Developers_Files/) GitHub 仓库中找到相同的数据集。

下载数据集并将其保存在“src/data”文件夹中。

示例：

```bash
# Create the directory
mkdir -p src/data

# Download the dataset
wget https://raw.githubusercontent.com/\
eon01/Openai_GPT_for_Python_Developers_Files/\
main/datasets/coffee_reviews_dataset/\
simplified_coffee.csv.gz \
-O src/data/simplified_coffee.csv.gz

# Extract the .gz file
gunzip -k src/data/simplified_coffee.csv.gz

# Delete the archive
rm src/data/simplified_coffee.csv.gz
```

该数据集包含 1267 行（混合豆）和 9 个特征：

*   `name`（咖啡名称）
*   `roaster`（烘焙商名称）
*   `roast`（烘焙类型）
*   `loc_country`（烘焙商所在国家）
*   `origin`（咖啡豆产地）
*   `100g_USD`（每 100 克的价格，美元）
*   `rating`（评分，满分 100）
*   `review_date`（评论日期）
*   `review`（评论文本）

我们对这个数据集的兴趣在于用户所做的评论。这些评论是由数据集所有者从 [www.coffeereview.com](http://www.coffeereview.com/) 抓取的。

当用户输入咖啡名称时，我们将使用 OpenAI 嵌入 API 端点获取该咖啡评论文本的嵌入。然后，我们将计算输入咖啡评论与数据集中所有其他评论之间的余弦相似度。余弦相似度分数最高的评论将与输入咖啡的评论最相似。然后，我们将向用户显示最相似咖啡的名称。

例如，如果我们有这些咖啡混合豆的评论（A、B、C、D、E），输入咖啡混合豆 A 名称的用户应该得到 E 作为推荐，因为它具有最高的相似度。

## 咖啡拼配品鉴回顾

### 拼配 A

精致，带有甜美的香料风味。余韵凝聚为枣子和榛子的风味，伴有雪松的底调。

醇厚，香气浓郁，带有一丝柑橘气息。香气和杯中风味呈现黑巧克力、烤核桃、橙花、雪松和红糖。甜度明亮，酸度活泼；口感饱满、丝滑。余韵以黑巧克力和核桃为主，伴有雪松底调。

### 拼配 C

活泼，带有果味精华的酸甜感。香气和杯中风味呈现覆盆子、澳洲坚果、栀子花、竹子和糖蜜。甜酸结构，酸度明快；口感轻盈、丝滑。余韵是覆盆子和澳洲坚果的愉悦融合，并伴有竹子的风味。

### 拼配 D

醇厚，带有泥土气息和一丝烟熏感。香气和杯中风味呈现黑醋栗、榛子、木槿花、橡木和糖蜜。甜度深沉，酸度低；口感顺滑、醇厚。余韵将黑醋栗和榛子与橡木背景相结合。

### 拼配 E

微妙，带有精致的香料风味和甜美的基调。香气和杯中风味呈现枣子、杏仁、兰花、雪松和枫糖浆。甜度结构，酸度柔和圆润；口感丝滑、柔滑。余韵是枣子和杏仁的平滑交织，伴有雪松的暗流。

---

让我们一步一步开始。

激活你的虚拟开发环境并安装 NLTK：

```
workon openaigptforpythondevelopers
pip install nltk==3.8.1
```

> ℹ️ 自然语言工具包，通常称为 NLTK，是一套用于符号和统计自然语言处理的库和程序。它专为英语设计，并使用 Python 编程语言实现。

让我们开始编码。我们将对上一个示例中使用的代码进行轻微修改。

这是我们新的 `app.py` 文件：

```
cat << EOF > src/api.py
import os
from openai import OpenAI

with open("src/.env") as env:
    for line in env:
        key, value = line.strip().split("=")
        os.environ[key] = value

client = OpenAI(
api_key=os.environ['API_KEY'], 
organization=os.environ['ORG_ID']
)

def get_embedding(text, model):
    text = text.replace("\n", " ")
    return client.embeddings.create(
        input = [text], 
        model=model
    ).data[0].embedding
EOF
```

我们还需要创建一个名为 `utils.py` 的新文件，其中将包含实用函数，例如我们在上一个示例中使用的 `cosine_similarity` 函数，以及本章中将要使用的其他函数。

```
cat << EOF > src/utils.py
import pandas as pd
import numpy as np
import nltk

def cosine_similarity(a, b):
    numerator = np.dot(a, b)
    denominator = np.linalg.norm(a) * np.linalg.norm(b)
    return numerator / denominator

def download_nltk_data():
    # Check and download the 'punkt' tokenizer models
    try:
        nltk.data.find('tokenizers/punkt')
    except LookupError:
        nltk.download('punkt')

    # Check and download the 'stopwords' corpus
    try:
        nltk.data.find('corpora/stopwords')
    except LookupError:
        nltk.download('stopwords')

def preprocess_text(text):
    from nltk.corpus import stopwords
    from nltk.stem import PorterStemmer
    from nltk.tokenize import word_tokenize    
    # Tokenize text
    tokens = word_tokenize(text)

    # Convert to lower case
    tokens = [
        word.lower() for word in tokens
    ]

    # Remove punctuation
    words = [
        word for word in tokens if word.isalpha()
    ]

    # Filter out stop words
    stop_words = set(
        stopwords.words('english')
    )
    words = [
        word for word in words if word not in stop_words
    ]

    # Stemming
    stemmer = PorterStemmer()
    stemmed_words = [
        stemmer.stem(word) for word in words
    ]

    return ' '.join(stemmed_words)
EOF
```

`download_nltk_data` 函数旨在确保 NLTK（自然语言工具包）库所需的数据集和模型在你的 Python 环境中可用。以下是我们正在下载的数据集和模型的细分：

*   `tokenizers/punkt`：这是 Punkt 分词器模型，用于使用无监督算法将文本分割成句子列表。
*   `corpora/stopwords`：这是一个“停用词”数据集，包含像 ‘is’、‘in’、‘at’、‘which’ 等通常在 NLP 任务的预处理步骤中被移除的词语。

`preprocess_text` 函数旨在通过分词、转换为小写、移除标点符号、移除停用词和词干提取来预处理文本。以下是每个步骤的细分：

*   **分词**：这是将文本分割成单词或句子列表的过程。在我们的例子中，我们使用单词分词器将文本分割成单词列表。
*   **转换为小写**：此过程将文本中的所有单词转换为小写。这样做是为了减少词汇量，因为像 ‘The’ 和 ‘the’ 这样的词会被分词器视为不同的词。
*   **移除标点符号**：此过程从文本中移除标点符号。标点符号对我们的任务没有用处，所以我们将其移除。
*   **移除停用词**：停用词是像 ‘is’、‘in’、‘at’、‘which’ 等通常在 NLP 任务的预处理步骤中被移除的词语。我们移除它们是因为它们对我们的任务没有用处。
*   **词干提取**：此过程将单词转换为其词根形式。例如，‘running’ 被转换为 ‘run’。这样做是为了减少词汇量，因为像 ‘running’ 和 ‘run’ 这样的词会被分词器视为不同的词。

---

在继续之前，我们将插入一段解释词干提取及其替代方法——词形还原。词干提取和词形还原都是用于将单词还原为其基本形式或词根形式的技术，但它们处理此任务的方式不同：

**词干提取**通过以某种粗略的方式截断词尾来简化单词，而不考虑单词的上下文或含义。这是一种快速但粗糙的获取词根形式的方法，但有时可能不准确，因为它仅仅基于常见模式移除后缀。

**词形还原**则是一个更复杂的过程，它考虑单词的含义及其在句子中的语法作用。它使用词典或单词的形态分析来准确地将它们还原为基本形式或词典形式（词元）。

如果你运行以下代码，你将看到词干提取和词形还原之间的区别：

# 文本处理与相似度计算

## 词干提取与词形还原

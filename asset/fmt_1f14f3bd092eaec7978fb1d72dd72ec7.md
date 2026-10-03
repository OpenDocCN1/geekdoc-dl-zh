

# 通过机器学习和人工智能推荐算法提高多样性

> 原文：<https://pub.towardsai.net/diversity-recommender-systems-in-machine-learning-and-ai-a56849c5a256?source=collection_archive---------0----------------------->

## [人工智能](https://towardsai.net/p/category/artificial-intelligence)，[机器学习](https://towardsai.net/p/category/machine-learning)

## 引发社会变革并增加客户终身价值的个性化和发现

![](img/05bbc2811c18e5c94eecdaccc20ff032.png)

根据谷歌图片编译

## 每天你都在被机器学习和 AI 推荐算法影响

你通过脸书、推特、Instagram 在社交媒体上消费的东西，你在搜索、收听或观看谷歌、Spotify、YouTube 时体验到的个性化，你使用 Airbnb 和 UberEATS 发现的东西，所有这些产品都由机器学习和人工智能[推荐系统](https://en.wikipedia.org/wiki/Recommender_system)提供支持。

![](img/b2d521a4f9a29cce48a2c0abb9e31cbc.png)

推荐系统影响着我们的日常生活

网飞上消费的所有内容的 80%和亚马逊上 980 亿美元的年收入是由推荐系统驱动的，这些公司继续投资数百万美元来构建这些算法的更好版本。

## 有两种主要类型的推荐系统

1. 协同过滤：找到与你相似的用户，并根据相似用户的喜好向你推荐一些东西。
2. 基于内容的过滤：利用你过去的历史和行为来提出建议。

还有一种基于混合的推荐系统，它混合了协作和基于内容的过滤。这些机器学习和人工智能算法是我们每天使用的消费产品的动力。

![](img/99fa274fd5d66b87def14ebe8b2b78fb.png)

推荐系统如何工作。图片由 [Sanket](https://towardsdatascience.com/brief-on-recommender-systems-b86a1068a4dd) 提供。

## 问题是这些算法从根本上是为了同一个东西而优化的：相似性

推荐算法基于只有相似性才是好的这一关键假设进行优化。如果你喜欢奇幻书，你会被推荐更多奇幻书，如果你喜欢进步政治，你会被推荐更多进步政治。遵循这些算法限制了我们的世界观，我们无法看到新的、有趣的和独特的观点。

![](img/8f0aa2a52c33634ffdb1eedbaebfd6f9.png)

推荐系统让我们陷入一种狭隘的思维

就像一匹戴着眼罩奔跑的马，我们陷入了一个回音室和危险的人工智能反馈回路，在那里算法的输出被重新用来训练模型的新版本。这缩小了我们的思维，强化了偏见。最近的事件，如[脸书-剑桥分析公司数据泄露](https://en.wikipedia.org/wiki/Facebook%E2%80%93Cambridge_Analytica_data_scandal)展示了技术对人类行为的影响及其对个人和社会的影响。

心理学和社会学一致认为：我们害怕我们不知道的东西。当人们变得近视时，就是“我们对他们”的心态产生的时候，也是偏见扎根的时候。美国和世界各地的内乱可以追溯到这些概念。幸运的是，研究还表明，观点的多样性创造了理解和联系。

## 这也是一个商业问题

典型的消费者有 3 到 5 种偏好：

* 3 到 5 本最喜欢的书或电影类型
* 3 到 5 个最受欢迎的音乐类别
* 3 到 5 种不同的时尚风格
* 3 至 5 种首选美食

![](img/481e6158bf8c886837f1909e6656ea3d.png)

消费者是多样化的

为什么这种多样化的消费者行为没有更好地反映在我们技术的行为中？事实上，如果一家企业能够将客户转变为尝试新的类别，例如将跑步客户转变为新的公路自行车客户，该客户很可能会在新活动中花费 5 到 10 倍的额外费用。对于每一个不同的类别，企业不推荐，这是失去销售和参与。

# 机会：我们如何建立一个更好的推荐系统，使消费者多样化，并增加客户的终身价值？

我们可以从顾客的角度来解决这个问题。让我们把埃隆·马斯克作为一个模范世界公民，他公开表示他从小就喜欢奇幻书籍，并且《指环王》中的《指环王》对他有很大的影响。

但如果埃隆继续遵循亚马逊上当今最可见的机器学习算法的建议，他将继续沿着幻想、幻想和更多幻想的道路前进。埃隆还表示，商业书籍塑造了他的世界观，他推荐的是**零比一**。技术应该为每个人提供更多这样的联系，而不是限制。

![](img/3503cb4426e2fd3846ff10e94d38d767.png)

现状导致更多的雷同，那么我们如何更好地匹配客户的利益？图片来自[亚马逊](https://www.amazon.com/)。

*我们如何构建一个推荐引擎，能够像《指环王》一样接受输入书籍，并推荐像《零对一》这样的输出书籍？*

如果我们可以解决像 Elon 这样的个案，那么我们就可以开始看到一个更好的推荐系统如何偏离相似性路径，以创造更有意义的多样性。

# 构建多样性推荐系统

数据科学流程：

1. 明确目标
2. 收集、探索和清理数据
3. 转换数据
4. 构建机器学习推荐引擎
5. 构建多元化推荐引擎概念验证
6. 设计模型
7. 商业价值假设和目标启动

![](img/f8119df584accf955b86d0e5adf2db96.png)

数据科学过程

## 1. 定义目标

图书是值得探索的理想行业，因为图书类别和潜在收入之间有明显的区别，不像音乐那样，听新流派的美元价值不太明确。我们的目标是建立一个推荐系统，我们输入一本书，然后输出它：

1. 基于*相似性*的建议，现状算法
2. 基于*多样性*的建议，现状的演变

长期目标是建立一个可以应用于各行各业的推荐系统，使客户能够打开不同发现的大门，并为公司增加客户终身价值。

## 2. 收集、探索和清理数据

![](img/7606d0dc427dd6a7ebf0c099d78d8328.png)

处理数据

Goodreads 提供了一个好的[数据集](https://github.com/allenjiang/Mona-Lisa-AI/tree/master/Books%20Data)。在这里，我们需要确定哪些是有用的，哪些可以删除，以及哪些数据集要合并在一起。

```
# Load book data from csv
import pandas as pd
books = pd.read_csv('../data/books.csv')
books
```

![](img/a64906d727f0d2f319d829536af59969.png)

```
# Explore features
books.columns
```

![](img/b619a82d52b7e035a48ad6d76ebba91a.png)

这个数据集中有 10，000 本书，我们希望将“图书标签”作为一个关键特性，因为它有丰富的图书数据来帮助我们进行推荐。这些数据存在于不同的数据集中，因此我们必须进行数据辩论，将数据拼图拼在一起。

```
# Load tags book_tags data from csv
book_tags = pd.read_csv('../data/book_tags.csv')
tags = pd.read_csv('../data/tags.csv')

# Merge book_tags and tags 
tags_join = pd.merge(book_tags, tags, left_on='tag_id', right_on='tag_id', how='inner')

# Merge tags_join and books
books_with_tags = pd.merge(books, tags_join, left_on='book_id', right_on='goodreads_book_id', how='inner')

# Store tags into the same book id row
temp_df = books_with_tags.groupby('book_id')['tag_name'].apply(' '.join).reset_index()
temp_df.head(5)

# Merge tag_names back into books
books = pd.merge(books, temp_df, left_on='book_id', right_on='book_id', how='inner')
books
```

![](img/a66c313083ee719c509cbbc34be503e6.png)

我们现在在一个数据集中有所有的图书标签。

## 3. 转换数据

![](img/03ad5a347061c4fe3bb83c2d702de727.png)

我们的数据集中有 10，000 本书，每本都有 100 个图书标签。这些书标签包含什么？

```
# Explore book tags
books['tag_name']
```

![](img/0cffdf7f8ce32ffa06c6bda7c82b62e0.png)

*饥饿游戏和哈利波特与魔法石的标签示例*

我们希望将这些文本转换成数值，这样我们就有了机器学习算法可以理解的数据。`TfidfVectorizer`将文本转换为特征向量。

```
# Transform text to feature vectors
from sklearn.feature_extraction.text import TfidfVectorizer
tf = TfidfVectorizer(analyzer='word', ngram_range=(1, 2), min_df=0, stop_words='english')
tfidf_matrix = tf.fit_transform(books['tag_name'])
tfidf_matrix.todense()
```

![](img/fc9975eb81a23292faa4a9ece3f108db.png)

这变成了一个 10000x144268 的矩阵

TF-IDF（术语频率—逆文档频率）计算单词相对于整个文档的重要性。TF 总结了给定单词在文档中出现的频率。IDF 缩减了文档中频繁出现的单词。这允许 TF-IDF 基于关系和加权因子来定义文档中单词的重要性。

## 4. 构建机器学习推荐引擎

![](img/edfc311a0b82ca60630343ce67cc0063.png)

现在我们构建推荐器。我们可以使用余弦相似度来计算表示书籍之间相似性的数值。

```
# Use numeric values to find similarities
from sklearn.metrics.pairwise import linear_kernel
cosine_sim = linear_kernel(tfidf_matrix, tfidf_matrix)
cosine_sim
```

![](img/9924998cc15e6cac0989cab5a71a3714.png)

余弦相似性度量在多维空间中投影的两个向量之间的角度的余弦。角度越小，余弦相似度越高。换句话说，这些图书标签之间的距离越近，这本书就越相似。

![](img/1e839f091c73d45b2d08f22ac4cebf63.png)

余弦相似矩阵如何工作的例子。图片来自 [machinelearningplus](https://www.machinelearningplus.com/nlp/cosine-similarity/) 。

接下来我们写机器学习算法。

```
# Get book recommendations based on the cosine similarity score of book tags

# Build a 1-dimensional array with book titles
titles = books['title']
tag_name = books['tag_name']
indices = pd.Series(books.index, index=books['title'])

# Function that gets similarity scores
def tags_recommendations(title):
    idx = indices[title]
    sim_scores = list(enumerate(cosine_sim[idx]))
    sim_scores = sorted(sim_scores, key=lambda x: x[1], reverse=True)
    sim_scores = sim_scores[1:11] # How many results to display
    book_indices = [i[0] for i in sim_scores]
    title_df = pd.DataFrame({'title': titles.iloc[book_indices].tolist(),
                           'similarity': [i[1] for i in sim_scores],
                            'tag_name': tag_name.iloc[book_indices].tolist()}, 
                           index=book_indices)
    return title_df
```

这是我们推荐引擎需要的基本代码。这是亚马逊 980 亿美元创收算法和其他类似算法的基础。似乎太简单了。我们可以在这里停下来，或者我们可以扩展我们的代码以显示更多的数据洞察力。

```
# Get book tags, total tags, and percentage of common tags
def recommend_stats(target_book_title):

    # Get recommended books
    rec_df = tags_recommendations(target_book_title)

    # Get tags of the target book
    rec_book_tags = books_with_tags[books_with_tags['title'] == target_book_title]['tag_name'].to_list()

    # Create dictionary of tag lists by book title
    book_tag_dict = {}
    for title in rec_df['title'].tolist():
        book_tag_dict[title] = books_with_tags[books_with_tags['title'] == title]['tag_name'].to_list()

    # Create dictionary of tag statistics by book title
    tags_stats = {}
    for book, tags in book_tag_dict.items():
        tags_stats[book] = {}
        tags_stats[book]['total_tags'] = len(tags)
        same_tags = set(rec_book_tags).intersection(set(tags)) # Get tags in recommended book that are also in target book
        tags_stats[book]['%_common_tags'] = (len(same_tags) / len(tags)) * 100

    # Convert dictionary to dataframe
    tags_stats_df = pd.DataFrame.from_dict(tags_stats, orient='index').reset_index().rename(columns={'index': 'title'})

    # Merge tag statistics dataframe to recommended books dataframe
    all_stats_df = pd.merge(rec_df, tags_stats_df, on='title')
    return all_stats_df
```

现在我们把**指环王**输入推荐引擎，看看结果。

```
# Find book recommendations
lor_recs = recommend_stats('The Fellowship of the Ring (The Lord of the Rings, #1)')
lor_recs
```

![](img/e56afd201d3249f76ee9430a5f68e413.png)

基于图书标签相似度得分的前 10 本推荐图书

我们根据图书标签列出了与《指环王》最相似的 10 本书。这些推荐看起来和亚马逊的网站几乎一样：

![](img/2d1f7238b9d6157b1aadbe701780f252.png)

截至 2020 年 8 月的 Amazon.com

成功！制作相似性推荐是第一部分。第二部分是创造多样性。

## 5. 构建多样性推荐引擎概念验证

下一部分是进化发生的地方。多样性推荐算法目前还不存在（公开），所以这门科学将会带有一些艺术。除了在研究和数学实验室花费几个月的时间，我们如何建立一个概念证明，可以验证或否定产生多样性建议的可行性？我们来探究一下数据。


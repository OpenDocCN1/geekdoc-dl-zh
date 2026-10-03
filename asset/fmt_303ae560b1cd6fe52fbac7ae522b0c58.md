
# 通过埃隆·马斯克的视角逆向工程推荐系统

由于我们正在通过埃隆·马斯克的客户镜头进行逆向工程，并希望推荐者输出零到一，让我们找到这本书相对于《指环王》的定位。

```
# Find Zero to One book
lor_recs[lor_recs.title == 'Zero to One: Notes on Startups, or How to Build the Future']
```

![](img/fa18ecb37db770a7db174c4479ba11c5.png)

与《指环王》相比，基于相似性，`Zero to One`在 10，000 本书中排名第 8，592。相当低。根据算法，这两本书处于光谱的相反两端，一点也不相似。这本书在统计学上处于最低的四分位数，这意味着你和埃隆都不会被推荐这种思想的多样性。

```
# Calculate statistical data
lor_recs.describe()
```

![](img/b40a9092bbd317925e1b74b4c4111a73.png)

使用箱线图，我们可以更好地形象化这种定位：

```
# Boxplot of similarity score
import matplotlib.pyplot as plt
lor_recs.boxplot(column=['similarity'])
plt.show()

# Boxplot of percentage of common tags
lor_recs.boxplot(column=['%_common_tags'])
plt.show()
```

![](img/25077a511135457ef8bf676212aae311.png)

与所有 10，000 本书相比，基于余弦相似性和常见图书标签的定位

根据你自己的知识，你会说这两本书是如此的不同吗？

我们可以进一步探索数据，并使用 NLTK（自然语言工具包）找到最常见的图书标签。首先，我们清理单词，如删除连字符，对单词进行标记，然后删除所有停用的单词。文字清理干净后，我们就可以计算出出现在《魔戒》图书标签中的前 10 个常用词。

```
# Store book tags into new dataframe
lor_tags = pd.DataFrame(books_with_tags[books_with_tags['title']=='The Fellowship of the Ring (The Lord of the Rings, #1)']['tag_name'])

# Find most frequent word used in book tags
import matplotlib
import nltk
top_N = 10
txt = lor_tags.tag_name.str.lower().str.replace(r'-', ' ').str.cat(sep=' ') # Remove hyphens
words = nltk.tokenize.word_tokenize(txt)
word_dist = nltk.FreqDist(words)
stopwords = nltk.corpus.stopwords.words('english')
words_except_stop_dist = nltk.FreqDist(w for w in words if w not in stopwords)
print('All frequencies, including STOPWORDS:')
print('=' * 60)
lor_rslt = pd.DataFrame(word_dist.most_common(top_N),
                    columns=['Word', 'Frequency'])
print(lor_rslt)
print('=' * 60)
lor_rslt = pd.DataFrame(words_except_stop_dist.most_common(top_N),
                    columns=['Word', 'Frequency']).set_index('Word')
matplotlib.style.use('ggplot')
lor_rslt.plot.bar(rot=0)
plt.show()
```

![](img/1606fd8cd09bbc9d3e20ff2c74602efd.png)

《指环王》标签中最常见的单词

因为我们想要多样性和多样性，我们可以选择最常用的词“幻想”和“小说”，并根据书籍类型的上下文中不同的词进行过滤。这些词可能是非小说、经济学或企业家。

```
# Filter by unlike words
lor_recs_filter = lor_recs[(lor_recs['tag_name'].str.contains('non-fiction')) & (lor_recs['tag_name'].str.contains('economics')) & (lor_recs['tag_name'].str.contains('entrepreneurial'))]
lor_recs_filter
```

![](img/4a5e59c756f2e852db0c3d4f35322e9d.png)

这缩小了列表的范围，只包括在图书标签中包含“非小说”、“经济学”或“企业家”的图书。为了确保向我们的读者推荐一本好书，我们将`average_rating`重新合并到数据集中，并按照最高的平均书籍评级对结果进行排序。

```
# Merge recommendations with ratings
lor_recs_filter_merge = pd.merge(books[['title', 'average_rating']], lor_recs_filter, left_on='title', right_on='title', how='inner')

# Sort by highest average rating
lor_recs_filter_merge = lor_recs_filter_merge.sort_values(by=['average_rating'], ascending=False)
lor_recs_filter_merge
```

![](img/255c7edbf29ea9c5c07f07fd45b14e39.png)

**出现在列表顶部的是什么——`Zero to One`**。我们设计了推荐多样性的方式。

只有一个信念的飞跃，但是相当大的一个，把《魔戒》和`Zero to One`联系起来。向前推进的下一步将是以编程方式确定这两本书和其他书之间的关系，以便它变得可重复。驱动这一点的数学和逻辑是什么？当前大多数机器学习和人工智能推荐算法都是基于寻找相似性。我们怎样才能找到多样性呢？

凭直觉，我们可以理解，对奇幻书籍感兴趣的人也可以从学习企业家精神中受益。然而，我们的算法目前不提供这种推动。如果我们能够解决这个问题并构建一个更好的算法，这不仅会极大地帮助客户，还会通过更多的销售和满意的客户来增加公司的收入。首先，我们通过图书行业的领域知识和专业技能来弥合差距。然后，我们将把这一点应用到其他行业。如果你对此有想法，我们来聊聊。这可能会改变游戏规则。

## 5.1 备选分集推荐引擎

这里有一个替代方案。我们可以基于类别进行推荐，而不是基于单本书的标签。规则：每个推荐仍然可以与原书有相似之处，但必须是一个独特的类别。

例如，亚马逊有 5 个结果来显示图书推荐。

![](img/2d1f7238b9d6157b1aadbe701780f252.png)

截至 2020 年 8 月的 Amazon.com

不是 5 本书的标签与《指环王》相似，而是 5 本书的标签与《指环王》相似，但属于不同的类别，如科幻小说。随后的结果将遵循同样的逻辑。这将使用户看到的书籍类别“多样化”，同时保持一系列的相关性。它会显示：幻想→科幻小说→技术→企业家精神→传记。

在这些类别中，可以根据与初始图书的相似性或用户评级对单本图书进行排名和排序。每个位置都显示了该类别中与原书最相关的书。

- 槽点 1：奇幻
- 槽点 2：科幻
- 槽点 3：科技
- 槽点 4：创业
- 槽点 5：传记

这种分类变成了一种分类中的分类，以确保阅读的质量、相关性和多样性。这个概念可以更系统地将《指环王》和`Zero to One`等书籍联系在一起，最终扩展到不同的产品类型或行业，如音乐。

## 6. 设计模型

![](img/3509ffa4f88a2299d54236fb6de6c140.png)

我们该如何设计呢？我们可以部署我们的算法来分配一定的百分比给多样性推荐的探索，例如 70%相似性和 30%多样性推荐的分割。

一位潜在用户反馈说，他们希望看到“多样性转变”。让我们模拟这个潜在的设计。

![](img/b736427058d35cb6b1844d956cf58e1b.png)

设计带有“多样性推荐”开关的 Amazon.com 模型

一旦客户打开它，我们可以保留 3 本书作为通常的相似性推荐，另外 2 本作为我们的多样性推荐。

![](img/86d57b2c61b86e3859dc3813ff784b65.png)

开启分集

在我们的产品指标中，我们将跟踪用户与该开关交互的次数和百分比、访问的产品页面数量的增加/减少、其他后续用户流量行为以及购买推荐书籍或其他产品的转化率。作为潜在客户，你对此有什么想法？

## 7. 商业价值假设和目标启动

这个想法背后的潜在商业价值是什么？我们可以先将目标客户范围缩小到美国 Amazon.com 的客户，他们在过去 12 个月中购买了一本书，搜索了奇幻书籍，并购买了多种书籍类别。保守假设：

```
USA customers: 112 million
x book buying customers: 25%
x searches for fantasy: 25%
x buys multiple categories: 25%
= roll out to 1.75 million customers
x conversion rate: 10%
= 175,000 customers convert
x increase in average annual spend $40
= $7 million additional annual revenue
```

2019 年，亚马逊客户的平均支出约为每年 600 美元，亚马逊的年收入为 2800 亿美元。相比之下，这一估计是轻的，这对于初始的首次展示测试来说是很好的。如果我们扩大发布范围，我们将获得更大的潜在价值。让我们扩大我们的覆盖范围，向所有购买了一本书的美国亚马逊客户推广，保守假设为 25%：

```
USA customers: 112 million
x book buying customers: 25%
= roll out to 28 million customers
x conversion rate: 10%
= 2.8 million customers convert
x increase in average annual spend $40
= $112 million additional annual revenue
```

最后，如果我们更积极，假设一半的亚马逊客户可以成为图书购买者，提高转化率，增加年均支出，我们会获得数十亿的额外价值：

```
USA customers: 112 million
x book buying customers: 50%
= roll out to 56 million customers
x conversion rate: 20%
= 28 million customers convert
x increase in average annual spend $90
= $1 billion additional annual revenue
```

潜在的缺陷是，这种新的推荐系统会对客户体验产生负面影响，并降低转化率，从而造成收入损失。这就是为什么最初的客户验证和较小的发布和测试计划是一个很好的起点。

鉴于亚马逊 35%的收入（980 亿美元）是通过推荐系统产生的，商业价值上升非常显著。即使是算法中很小的百分比改进也会带来数百万甚至数十亿的额外收入。

![](img/69518b0997ef3dccbd5ba1bcae231681.png)

构建推荐系统的端到端数据科学过程

# 下一步是什么？

这一概念验证展示了多样性推荐系统在改善客户体验、解决社会问题、增加重要商业价值方面的潜力，并概述了一个可行的数据科学流程来改进我们的技术。

通过更好的机器学习和人工智能推荐系统，技术可以实现更多样化的思维。当今社会的风气认为相似性是好的，而多样性可能是混杂的。也许这就是为什么今天大多数推荐系统的研究和开发只关注于寻找相似性。如果我们不改变我们的算法，现状将会给我们带来更多的相同。

![](img/d1b5d4170dda6e0186a0fa79df6994a9.png)

让思想多样化的技术

想象一下这样一个世界，每天影响我们的所有产品都支持思想的多样性。这对你、你的朋友和与你想法不同的人来说会如何改变世界？机器学习和人工智能推荐算法可以成为一个强大的变革代理。如果我们继续追求多元化的道路，我们可以积极地影响我们周围的人和世界。

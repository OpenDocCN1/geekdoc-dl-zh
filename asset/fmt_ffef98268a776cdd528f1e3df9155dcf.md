
# 语言使用统计

以下代码用于读取 JSON 文件并统计不同语言的使用情况：

```python
# read the json files and count the use of different languages
lan_t = tweets_total['language'].value_counts().rename_axis('language').reset_index(name='チェリまほ')
lan_c = df_cherry['language'].value_counts().rename_axis('language').reset_index(name='CherryMagic')
lan_tx = df_cherry['language'].value_counts().rename_axis('language').reset_index(name='tx_cherimaho')

# merge datasets
lans = lan_tx.merge(lan_t.merge(lan_c, on='language', how='outer'), on='language', how='outer')

# Use language rather than language code
# source: https://www.w3schools.com/tags/ref_language_codes.asp
lan_list = pd.read_excel('language_code.xlsx')
lan_list.rename(columns={'ISO Code': 'language'}, inplace=True)

# merge
lans_f = lans.merge(lan_list, on='language', how='left')

# sum, sort, get rid of Japanese, and delete unrecognized languages
lans_f['total'] = lans_f.sum(axis=1)
lans_f.sort_values(by=['total'], ascending=False, inplace=True)
lans_short = lans_f[lans_f['language'] != 'ja']
lans_short.dropna(inplace=True)

lans_short.plot(x='Language', y='total', kind='bar', figsize=(12, 8), rot=75)
```

![](img/ad1b1eb060e374efb6a445011c7511da.png)

日语岗位数量为 136170。

包括日语在内，在这些搜索中检测到 36 种语言。与其他语言的推文相比，日语的帖子太高了（136170 比 8987 的泰语）。在图表中包含日语会使图表很难阅读。在这里，我已经把日本人从之前的图表中排除了。根据图表，我们可以看到该节目在泰国的收视率最高，这与该节目在泰国的 Twitter 趋势上多次出现的事实是一致的。对于中国这样的国家，我知道这个节目肯定比这里显示的数字更受欢迎。由于 Twitter 不是中国人使用的主要社交媒体，所以中国人的推文比其他国家低是可以理解的。

# 未来的步骤

在收集 Twitter 数据方面是如此有用和强大，以至于仍然有很多东西可以获得更多的见解。其中很大一部分就是分析官方账号的关注者。到目前为止，官方账号已经有超过 47000 名粉丝，并且这个数字还在持续增长。关注一个账户是最省力的操作，相比之下，在推特上发布关于该节目的消息，回复和转发其他推文，以及喜欢一条相关主题的推文。因此，预计分析关注者将涉及更多用户，并提供更丰富的数据。

# 一些想法

首先感谢所有读到这里的人。我很高兴分享我在将数据科学技能应用于我非常感兴趣的事物方面的工作。我参与了许多项目，以完成我的博士论文，完成数据科学训练营的任务，或者制作一个项目演示，与我的学生或媒体分享。这是我第一次为了好玩而做一个项目。我确实喜欢它。如果我的工作对任何对从 Twitter 收集数据感兴趣的人有所帮助，我会很高兴。如果有人受到这篇文章的启发，并开始从事自己的项目，我会很高兴。

感谢您的阅读！这是我所有博客帖子的列表。如果你感兴趣的话，可以去看看！

[我的博客文章库](https://zzhu17.medium.com/my-blog-posts-gallery-ac6e01fe5cc3)

### 我的博客文章库

我快乐的地方

zzhu17.medium.com

[阅读朱（以及媒体上成千上万的其他作家）的每一个故事](https://zzhu17.medium.com/membership)

### 阅读朱（以及媒体上成千上万的其他作家）的每一个故事

作为一个媒体会员，你的会员费的一部分会给你阅读的作家，你可以完全接触到每一个故事…

zzhu17.medium.com


```
[['Gappers', 'RedBacked', 'Vole'],
 ['American', 'Bison', 'Bison'],
 ['Aurochs',
  'Aurochs',
  'Domestic',
  'Cattle',
  'Feral',
  'Domesticated',
  'Cattle'],
 ['Domestic', 'Sheep', 'Mouflon', 'Red', 'Sheep', 'Sheep', 'Feral'],
 ['Wapiti', 'Or', 'Elk'],
 ['WhiteTailed', 'Deer']]
```

下一步是清理每一行中的重复单词，因为它们在每个物种中不应被计数超过一次。

```
cleanRows = []

for item in common_Names:
    item = list(dict.fromkeys(item))
    cleanRows.append(item)

cleanRows[:6]
```

# 结果

```
[['Gappers', 'RedBacked', 'Vole'],
 ['American', 'Bison'],
 ['Aurochs', 'Domestic', 'Cattle', 'Feral', 'Domesticated'],
 ['Domestic', 'Sheep', 'Mouflon', 'Red', 'Feral'],
 ['Wapiti', 'Or', 'Elk'],
 ['WhiteTailed', 'Deer']]
```

```
res = list(chain.from_iterable(i if isinstance(i, list) else [i] for i in cleanRows))
res[:6]
```

# 结果

```
['Gappers', 'RedBacked', 'Vole', 'American', 'Bison', 'Aurochs']
```

现在数据已经准备好，可以计算每个单词出现的次数了。根据这一分析，似乎蝙蝠出现了 23 次，而鼩鼱出现了 18 次。

```
words_counted = []

for i in res:
    x = res.count(i)
    words_counted.append((i,x))

pd.DataFrame(set(words_counted), columns =['Word', 'Count']).sort_values("Count", ascending = False).head(10)
```

![](img/41fc2d9cc255ff08752d89a2a38a7822.png)

作者图片

在数据中，不同类型的蝙蝠有几个不同的学名。下一个任务是找出哪一行物种指的是蝙蝠。将创建一个由布尔值组成的新列来检查`is_bat`是否为`True`。

```
species['is_bat'] = species.common_names.str.contains(r"\bBat\b", regex = True)

species.head(10)
```

![](img/4011fc15cdce925916dbb4a49b3c25bd.png)

作者图片

下面是`is_bat`为`true`的数据子集，返回匹配的行。蝙蝠的种类似乎很多，受保护的和不受保护的种类混杂在一起。

```
species[species.is_bat]
```

![](img/cc4d315fd4459fcade79409ac88522e8.png)

作者图片

接下来，蝙蝠物种的结果将与观察结果合并，以创建一个包含四个国家公园蝙蝠观察结果的数据框架。

```
bat_observations = observations.merge(species[species.is_bat])
bat_observations
```

![](img/57bdde4638e4afcf24dfe5faad170cfe.png)

作者图片

让我们看看在每个国家公园总共观察了多少只蝙蝠(包括所有物种)。

过去 7 天在每个公园观察到的蝙蝠总数如下表所示。黄石国家公园似乎最大，有 8362 次观察，大烟山国家公园最小，有 2411 次。

```
bat_observations.groupby('park_name').observations.sum().reset_index()
```

![](img/7a1ddf9536d9edf6897634905ab31e73.png)

作者图片

现在让我们来看一下每个公园受保护的蝙蝠和不受保护的蝙蝠的对比。似乎除了大烟山国家公园之外，每个公园都有更多受保护蝙蝠的踪迹。这对蝙蝠来说是一个好兆头。

```
obs_by_park = bat_observations.groupby(['park_name', 'is_protected']).observations.sum().reset_index()
obs_by_park
```

![](img/f39054001145467df23f358c786e9bb2.png)

作者图片

下面是最后一次数据处理的输出图。从这张图表中，我们可以看到黄石国家公园和布莱斯国家公园似乎在蝙蝠数量方面做得很好，因为与未受保护的物种相比，受保护的蝙蝠出现的次数更多。大烟山国家公园可能需要加强他们在保护方面的努力，因为他们已经看到了更多不受保护的物种。

```
plt.figure(figsize=(16, 4))
sns.barplot(x=obs_by_park.park_name, y= obs_by_park.observations, hue=obs_by_park.is_protected)
plt.xlabel('National Parks')
plt.ylabel('Number of Observations')
plt.title('Observations of Bats per Week')
plt.show()
```

![](img/9168ac6f1a72ce17b7b7fd5f1ab211e9.png)

作者图片

# 结论

该项目能够对构成该数据集的四个国家公园中的各种物种进行一些数据可视化和推断。

这个项目也能够回答最初提出的一些问题:

1. 物种保护状态的分布情况如何？

*   绝大多数物种不在保护范围内。(5 633 对 191)

2. 某些种类的物种更有可能濒临灭绝吗？

*   哺乳动物和鸟类受到保护的比例最高。

3. 物种及其保护状态之间的差异是否显著？

*   虽然哺乳动物和鸟类在保护百分比上没有显著差异，但哺乳动物和爬行动物在统计上表现出显著差异。

4. 哪种动物最常见，它们在公园中的分布情况如何？

*   研究发现蝙蝠出现的次数最多，而且它们最有可能在黄石国家公园被发现。

我真的希望你觉得这个分析很有帮助和有趣。如果你喜欢我的工作，那么别忘了在 [Medium](https://karthikbhandary2.medium.com/) 和 [YouTube](https://www.youtube.com/channel/UCKplT0-YqAQdCq6Xajcq5Tw) 上关注我，获取更多关于生产力、自我提升、编码和技术的内容。另外，在 [Kaggle](https://www.kaggle.com/karthikbhandary2/code) 上查看我的作品，在 [LinkedIn](https://www.linkedin.com/in/karthik-bhandary-511778214/) 上关注我。

看看我最近的作品:

[](https://levelup.gitconnected.com/basic-sql-for-datascience-part-1-16b5127203c) [## 数据科学基础 SQL 第 1 部分

### 处理数据库时很有帮助

levelup.gitconnected.com](https://levelup.gitconnected.com/basic-sql-for-datascience-part-1-16b5127203c) [](https://levelup.gitconnected.com/joins-with-pandas-dataframes-bd077a6ec20d) [## 与熊猫数据框架连接

### 连接是数据科学家应该知道的关键概念之一。当一个数据科学家在工作时，它通常会…

levelup.gitconnected.com](https://levelup.gitconnected.com/joins-with-pandas-dataframes-bd077a6ec20d)

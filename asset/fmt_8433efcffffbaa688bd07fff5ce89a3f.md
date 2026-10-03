
# 一行代码中包含 10 多种与政治相关的数据

> 原文：<https://pub.towardsai.net/10-politics-related-data-visuals-in-a-single-line-of-code-772474ef4b89?source=collection_archive---------4----------------------->

## 面向需要快速即时 viz 进行测试、演示或培训的数据科学家和数据专家

## 介绍

对第一次约会来说不是个好话题。但是对于数据可视化实践、测试、演示和培训来说，这是一个很好的主题。

如果你想探索你的政治观点和意见，而不仅仅是基于你自己的主观经验，你可以从公开的数据中获取见解。同时，你可以练习数据可视化。有关获取这些数据的更多信息，请参见：

[](https://coaching.adamrossnelson.com/blog/20-politics-related-data-sets-in-a-single-line-of-code) [## 单行代码中包含 20 多个与政治相关的数据集

### TLDR：这里有 20 多个有趣且易于下载的政治相关数据集，你可以马上开始探索。一…

coaching.adamrossnelson.com](https://coaching.adamrossnelson.com/blog/20-politics-related-data-sets-in-a-single-line-of-code)

在这篇文章中，我将向你展示 10+ 政治相关的数据可视化。本文将引导您思考如何用数据驱动的方法探索与政治相关的主题，并作为关于用 `Pandas` + `Seaborn` 实现 `Python` 中的数据可视化主题的通用快速参考指南。

现在，因为我想让这篇文章具有可操作性，我将专注于只用一行代码创建所有的视觉效果。这篇文章不是关于漂亮的代码。这甚至不是美丽的视觉化。这篇文章是关于快速建立和运行数据可视化的（其他美学…几乎没有考虑）。

在本文的最后，我将讨论这种单行代码方法固有的一些限制和警告，所以请查看一下。

好了，现在我们开始吧。

## 标准导入

像往常一样，我们将首先加载数据分析任务的常用导入，例如：

- `Pandas`：用于轻松存储和操作表格数据；
- `Matplotlib`：创建和编辑数据可视化；
- `Seaborn`：用于用很少的代码创建情节；
- `requests`：向 URL 发送 HTTP 请求。我们将使用这个软件包在线下载数据。

更重要的是，我们还可以调用 `seaborn` 的 `set_context('talk')` 来轻松定制剧情的外观和感觉。“talk”上下文提供了更大的字体和更好的视觉比例。

最后，我们还将保存我的首选调色板，以便在需要时轻松设计我们的地块。

```
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
import requests

%matplotlib inline

sns.set(style='white',
        rc={'figure.figsize':(10,5)})
sns.set_context('talk')

cb = sns.color_palette('colorblind')
my_blues = cmap=sns.light_palette('#2962FF', 
                                  as_cmap=True)
my_blues_d =cmap=sns.dark_palette('#2962FF', 
                                  as_cmap= True)

my_blue = '#2962FF'
my_palette = ['#2962FF','#F6575E','#FAC33E',
              '#7FE1B5','#E1AC75','#241D50',
              '#82685C']
```

现在我们已经加载了所有需要的包，我们终于可以开始创建数据可视化了。

## 美国最高法院

对于那些不知道的人，我也是一名律师。这个话题谈到了我在数据科学之前的职业生涯。

美国最高法院是美国法律体系中的最高法院，对有关联邦法律的重要问题有最终决定权。

正因为如此，它不可避免地引起了来自政治光谱各个方面的人们的注意和批评。以至于批评家经常指责法院及其成员有偏见。

幸运的是，我们可以通过使用最高法院的数据库来检查他们是否真的偏向了某个特定的决策方向。为了便于分析，让我们只看一看本千年开始以来法院的判决。

在我们继续之前，在我们下面使用的代码和数据中，有一些事情需要记住：

首先，我们使用 `pandas` 查询方法从数据集中过滤掉我们不想要的数据。当你想通过数字数据过滤数据时，这种方法非常有用，所以如果你不完全熟悉它是如何工作的，我强烈建议你查看 `pandas` 官方文档[这里](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.query.html)。

第二，我不完全同意这些数据对决策的分类或描述。为了进行更细致的分析，我建议用新的方法更新数据。在这个演示中，我按原样处理数据。

最后，我们使用行继续符——由反斜杠 `\` 字符表示——使代码易于阅读，同时始终遵守我们的单行代码策略。

好了，现在让我们继续进行数据可视化。

```
sns.catplot(data=pd.read_csv('https://corgis-edu.github.io/'\
            +'corgis/datasets/csv/supreme_court/'\
            +'supreme_court.csv').\
        query('`decision.date.year` > 2000'),
        x='decision.direction',
        kind='count',
        palette=my_palette,
        aspect=2.5).set(
            title='SCOTUS Decisions By Political Direction',
            xlabel='Political Direction',
            ylabel='# of Decisions')
```

PS：注意，在 `pandas` 查询方法中查询的列需要在其名称前后加反引号，这是因为带空格的列名必须以这种方式引用。这个例子和其他例子使用相关的语法。

对于结果：

![](img/7c63b08527aacd97115ecaf418934d4e.png)

图片来源：作者用上面的代码生成的插图。

这种可视化的一个问题是，读者可能会不知道每个条形代表多少价值。

因此，如果您想让您的分析更加清晰，您可以很容易地将条形标签添加到图中。

不幸的是，这不能在一行代码中完成，但是因为这将使情节更加清晰，所以让我们继续做下去。

```
plot = \
sns.catplot(data=pd.read_csv('https://corgis-edu.github.io/'\
            +'corgis/datasets/csv/supreme_court/'\
            +'supreme_court.csv').\
        query('`decision.date.year` > 2000'),
        x='decision.direction',
        kind='count',
        palette=my_palette,
        aspect=2.5).set(
            title='SCOTUS Decisions By Political Direction',
            xlabel='Political Direction',
            ylabel='# of Decisions')

plot.ax.bar_label(plot.ax.containers[0],padding=-3)
```

![](img/cb6d2a30252d3585e377e911a2df433d.png)

图片来源：作者用上面的代码生成的插图。

正如你可能看到的，似乎两种政治决策的方向似乎是均匀分布的（至少从这个角度看是这样）。但是，如果您想进一步考察这个问题，也可以将数据按年可视化。

```
pd.read_csv('https://corgis-edu.github.io/'\
            +'corgis/datasets/csv/supreme_court/'\
            +'supreme_court.csv').\
        query('`decision.date.year` > 2000').\
        groupby(['decision.date.year',
                 'decision.direction']).\
        count()['id.case'].reset_index()\
        .pivot_table(index='decision.date.year',
                     columns='decision.direction',
                     values='id.case').\
                            plot.line(
                                title='SCOTUS Decisions By '\
                                     +' Political Direction',
                                xlabel='Year',
                                ylabel='# of Decisions',
                                color= my_palette,
                                legend=None).\
                                figure.legend(['Conservative',
                                               'Liberal',
                                               'Unspecifiable'],
                                               bbox_to_anchor=(0,
                                                               0.5,
                                                               0.4,
                                                               0))

# Pay attention that the column queried in the pandas 
# query method required backquotes before and after its 
# name, and that's because column names with spaces must 
# be referenced this way. This and other examples use
# related syntax.

# Also notice the parameter bbox_to_anchorinside the figure.legend()
# method in order to move the legend box to the bottom left corner 
# of the plot.
```

对于结果：

![](img/c6d91a96d567f47735aacf188f2a1a5c.png)

图片来源：作者用上面的代码生成的插图。

## 凶杀率 + 统计数据

我们来分析一下警方的拍摄数据，看能不能画出清晰的画面。在下面的代码中要记住两件事：

- 首先，我们使用 `Pandas` 的 `read_csv` 方法中的 `parse_dates` 参数轻松地将指定的列转换成 `datetime` 格式。
- 其次，我们还在 `seaborn` 的 `catplot` 方法中使用了 `col` 参数，为数据增加了另一个维度，也为我们的数据分析增加了一个视角。这个 `col` 参数给出了两个视觉效果（一个表示精神疾病的迹象=假，另一个表示精神疾病的迹象=真）。

```
sns.catplot(data=pd.read_csv('https://raw.githubusercontent.com/'\
            +'washingtonpost/data-police-shootings/master/'\
            +'fatal-police-shootings-data.csv',
            parse_dates=['date']).query('date > 2020'),
            kind='count',
            x='manner_of_death',
            hue='body_camera',
            col='signs_of_mental_illness',
            palette=my_palette).fig.suptitle(\
            "Fatal Police Shootings by Behavior and Manner of Death",
                                             y=1.1)
```

对于结果：

![](img/ebaa1bbb800f403a7930ac35e9134bbd.png)

图片来源：作者用上面的代码生成的插图。

我们还可以看看与警察枪击无关的凶杀案的分布，以发现在分析这些犯罪时哪些因素可能是重要的。

为此，我们可以使用华盛顿邮报的凶杀案数据集吗？

```
sns.displot(\
    data=pd.read_csv('https://github.com/washingtonpost/'\
                    +'data-homicides/raw/master/'\
                    +'homicide-data.csv',
                encoding='latin-1')\
            .astype({'victim_age':int},
                    errors='ignore').sort_values(
    by='victim_age'),
        x='victim_age',
        discrete=True,
        aspect=3,
        row='victim_sex',
        kde=True,
        color=my_blue,
        facet_kws={'subplot_kws':{'xticks':[1,101]}})\
        .fig.suptitle('Homicide Victims Age Distribution By Sex',
                      y=1.05)
```

对于结果：

![](img/0b2c6247c57c7e19db8d8fae3a448e69.png)

图片来源：作者用上面的代码生成的插图。

要并排查看这些，我们转向 `col` 选项。

```
sns.displot(\
    data=pd.read_csv(\
        'https://github.com/washingtonpost/'\
       +'data-homicides/raw/master/homicide-data.csv',
                     encoding='latin-1')\
            .astype({'victim_age':int},
                    errors='ignore').sort_values(by='victim_age'),
            x='victim_age',
            discrete=True,
            aspect=1,
            col='victim_sex',
            kde=True,
            color=my_blue,
            facet_kws={'subplot_kws':{'xticks':[1,101]}})\
    .fig.suptitle('Homicide Victims Age Distribution By Sex',
                  y=1.05)
```

对于结果：

![](img/06e9542465267d823f04fea333076b0b.png)

图片来源：作者用上面的代码生成的插图。

## 贫富差距引发的仇恨犯罪

仇恨犯罪的动机无非是仇恨。仇恨犯罪往往是如此残酷和毫无意义。行为和社会科学家研究了为什么这些犯罪在一些地方更频繁地发生。一种想法是，可能与贫富悬殊或财富不平等有关。

让我们调查一下每 10 万居民的仇恨犯罪数量与财富不平等（用基尼指数衡量）之间是否存在关联。根据维基百科：


# 主题-单词矩阵与主题分配

如果我们想深入了解某些单词对特定的集群有多重要，我们可以使用前面定义的`cluster_importance`函数来创建一个主题-单词矩阵，其中每个值代表该特定主题的单词重要性。

```
phi = cluster_importance(mgp) # initialize phi matrix
phi[1]['coronavirus']
```

输出值：`0.000000000001`

```
phi[0]['coronavirus']
```

**输出：**`0.000000000001`

在这里，我们可以看到“冠状病毒”一词对于聚类 1（似乎与病毒有关）的值为 `0.016`，但是对于聚类 0（似乎与医疗保健和政治有关）的值相对很小。

一旦我们完成了探索，对聚类结果感到满意，下一步就是给每个聚类分配实际的人类可解释的主题。记住，主题建模会产生“潜在的”主题。在流程的最后，我们仍然需要一个人来解释集群，并定义每个集群的内容。这样做是一门艺术🎨不过。

让我们为我们的 10 个集群而努力吧！

```
topic_dict = {}
topic_names = ['healthcare & policy',
               'virus/outbreaks',
               'cancer studies affecting woman/babies',
               'miscellaneous studies affecting women/children',
               'cancer & heart disease',
               'diet & exercise',
               'health & medical workers',
               'abortion',
               'vaping & cigarettes',
               'drug costs & opioid crisis']

for i, topic_num in enumerate(topic_indices):
    topic_dict[topic_num] = topic_names[i]
```

定义好主题后，我们现在可以使用我们的`topic_allocation`函数为每条 tweet 分配一个主题。

```
topic_allocation(tweets_df, docs, mgp, topic_dict)
```

*注意：该自定义主题分配功能是在`gsdmm`模块中原有的`choose_best_label`功能的基础上构建的，该功能选择最有可能属于某个文档的主题。如果你希望在分配主题时使用一个最小阈值，以便为任何不符合设置阈值的推文分配一个“其他”主题，你可以向帮助器函数添加一些代码，以接受一个额外的阈值输入参数。在分配主题之前，您需要调整代码来检查这种情况。*

让我们来看看我们的推文及其指定主题的样本。

```
tweets_df[['tweet', 'username', 'tokens', 'cluster',
           'topic_name']].sample(5)
```

![](img/44d1fe9f116b3ac02d440f209e562274.png)

我们做到了！这些完美吗？没有——但是我们数据集中的每条推文现在都标有我们定义的潜在主题，以及我们的 GSDMM 模型产生的潜在主题。💪 🚀 🎆

[**完整笔记本**](https://github.com/bicachu/short-text-topic-modeling-tutorial/blob/main/sttm_notebook.ipynb)

在我们结束之前，让我们确保将数据框保存到一个 csv 文件中。你也可以在这里找到它的副本[。](https://github.com/bicachu/short-text-topic-modeling-tutorial/blob/main/data/sttm_10topics_results.csv)

```
tweets_df.to_csv(r'data/sttm_10topics_results.csv', index = False,
                 header=True)
```

在本系列的下一个也是最后一个部分中，我们将开始使用热图和气泡图来更好地可视化和分析我们的主题建模结果！

## 额外收获：提取和存储每个主题模型的单词统计

如果你想看看我们如何提取每个主题的热门词、文档数、词频和词的重要性，请参考我笔记本的最后部分[这里](https://github.com/bicachu/short-text-topic-modeling-tutorial/blob/main/sttm_notebook.ipynb)。使用许多辅助函数的代码要复杂得多，并且还需要具备 Python 的中级知识，尤其是使用各种数据结构。尽管如此，它还是很有价值的，可以帮助我们创建第 4 部分中绘制气泡图所需的数据。

*我要感谢*[*Matyas Amrouche*](https://medium.com/u/ad07e8173fb2?source=post_page-----bc969a827fef--------------------------------)*启发了这个项目，并提供了我能够利用的关于 GSDMM 的类似教程——查看下面参考资料中他的有用教程！*

[](/tweet-topic-modeling-part-4-visualizing-topic-modeling-results-with-plotly-66d5dbaaf7fb)

## Tweet 主题建模第 4 部分：用 Plotly 可视化主题建模结果

### 这是一个多部分的系列，展示了如何为任何集合抓取、预处理、应用和可视化短文本主题建模…

pub.towardsai.net](/tweet-topic-modeling-part-4-visualizing-topic-modeling-results-with-plotly-66d5dbaaf7fb)

**参考资料和其他有用资源**

*   总体 STTM [研究论文](https://arxiv.org/pdf/1904.07695.pdf)
*   [GSDMM 的原始研究论文](https://dl.acm.org/doi/10.1145/2623330.2623715)
*   [STTM 笔记本](https://github.com/bicachu/short-text-topic-modeling-tutorial/blob/main/sttm_notebook.ipynb)本文供图
*   Matyas Amrouche 的 [STTM 文章](https://towardsdatascience.com/short-text-topic-modeling-70e50a57c883)
*   gsdmm [Github 页面](https://github.com/rwalk/gsdmm)
*   使用话题连贯性选择 K [指南](https://www.machinelearningplus.com/nlp/topic-modeling-gensim-python/#14computemodelperplexityandcoherencescore)

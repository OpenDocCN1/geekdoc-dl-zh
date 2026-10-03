
```
people["Standing"] = people["Standing"].str.lower()
```

我将使用一个简单的正则表达式去掉所有数字和其他字符：

```
people["Standing"].map(lambda x: re.sub('([^a-z]+)', '', x))
```

输出：

```
0       medium
1          low
2    excellant
3          low
4    excellant
Name: Standing, dtype: object
```

干净简单！

## 结论

数据可能以多种不同的方式出现。有这么多不同的数据清理选项。在本文中，我想列出一些日常数据清理的常见数据清理任务。有这样一个清单可以节省很多时间。在未来，我会增加更多的数据清理选项。

请随时关注我的[推特](https://twitter.com/rashida048)、脸书[页面](https://www.facebook.com/Regenerative-149425692134498)，并查看我的新 [YouTube 频道](https://www.youtube.com/channel/UCzJgOvsJJPCXWytXWuVSeXw)

## 更多阅读

[练习数据科学技能和制作优秀投资组合所需的所有数据集](https://towardsdatascience.com/all-the-datasets-you-need-to-practice-data-science-skills-and-make-a-great-portfolio-74f2eb53b38a)

大量不同种类的数据集

towardsdatascience.com

[30 个非常有用的熊猫函数，用于日常数据分析任务](https://towardsdatascience.com/30-very-useful-pandas-functions-for-everyday-data-analysis-tasks-f1eae16409af)

熊猫小型张

towardsdatascience.com

[利用 Python 的 Matplotlib 和 Seaborn 中的高级可视化进行探索性数据分析…](https://towardsdatascience.com/exploratory-data-analysis-with-some-cool-visualizations-in-pythons-matplotlib-and-seaborn-library-99dde20d98bf)

探索国际足联数据集

towardsdatascience.com

[用 Python 中任意形状的 WordCloud 实现文本数据可视化](/text-data-visualization-with-wordcloud-of-any-shape-in-python-8cec334e5c4f)

学习生成任何形状的单词云

pub.towardsai.net

[使用 R 中的正则表达式匹配任何模式的初学者指南](https://towardsdatascience.com/a-beginners-guide-to-match-any-pattern-using-regular-expressions-in-r-fd477ce4714c)

这比你想象的要容易

towardsdatascience.com

[我尝试了一个月的间歇禁食，以下是我的经验和结果](https://medium.com/illumination/i-tried-intermittent-fasting-for-a-month-and-here-is-my-experience-and-results-9d4adb8fbc48)

间歇性禁食是当今健康爱好者的时髦用语。已经不算太新了。人们知道这件事…

medium.com

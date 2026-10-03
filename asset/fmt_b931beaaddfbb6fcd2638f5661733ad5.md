
```
SELECT id, Age
CASE 
     WHEN Age > 40 THEN 'Old'
     WHEN Age <= 40 THEN 'Young' 
     ELSE 'Dead'
END AS AgeBracket
FROM People
```

此示例创建了一个新变量，并根据年龄将人们分组到不同的年龄段。使用`END`，因为我们可以将它作为一个新变量返回。

# 空函数

当从其他变量创建新变量时，空变量通常会破坏您的查询。如果一个变量为空，那么这个变量的倍数也将为空。SQL给了你一个函数来帮助你。

## IFNULL

允许您在值为空时指定替代值。

```
SELECT id, sales * (price + IFNULL(units, 0))
FROM Products;
```

# 怎么准备？

![](img/4662ff493b8ddeee26d09fbca7162631.png)

照片由[菲利普·布特](https://unsplash.com/@flipboo?utm_source=medium&utm_medium=referral)在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 拍摄

## 代码战争

我最喜欢的练习方式是使用 [Codewars。](https://www.codewars.com/dashboard)它用你选择的语言向你提问(这里，我们显然是用SQL，但你可以用任何你想用的语言)。尽管如此，我还是建议你为SQL面试练习SQL。

他们给你这样的挑战来训练你，如果你卡住了，你可以看到专家的解决方案。

![](img/49f73c9800f23fe821714e3b199e1f25.png)

我建议不要去看解决方案，直到你完成了问题或者你已经被卡住了一段不合理的时间。

不要担心要花多长时间。你需要一段时间来适应这一切。

个人偏好也是拿着身边的记事本做。就我个人而言，我发现用笔和纸更容易理解事物，然后用代码将其形式化。

## 像面试一样练习

你可以通过编码挑战来通过面试。正确应对挑战并不是他们所寻求的全部。通常，你会面临比在工作场所更困难的挑战。

他们寻找的是语言知识和你如何解决问题。

所以这里有一些建议。

**大声思考。**大声思考对你和面试官都有好处。这表明你知道自己在说什么，知道自己是如何思考问题的。即使你不能解决眼前的问题，你仍然可以通过你大声说出来的话来展示你的知识。

**做些笔记。**如果你边工作边记笔记，这比试图在脑子里应付要容易得多。当把任何令人畏惧的任务分解成更小的任务时，它就不那么令人畏惧了。

我倾向于把问题的目的写在这一页的顶部。然后我会记下这个问题需要的所有子目标。在此基础上，我将尝试将这些子目标按照需要的顺序重新排序。这将极大地帮助你思考问题和组织你的想法。在面试中试图平衡你头脑中的许多想法不是一个好主意。

**解决问题——然后重构。**总是简单地开始。不要试图去想最复杂的解决方案或炫耀的解决方案。先用任何可能的方法解决问题。然后，如果你能想到更好的方法，就回去重构你的代码。将一般代码改进为好代码比直接跳到好代码要容易得多。

祝你好运！

感谢您的阅读，希望这对您有所帮助。

```
If I’ve inspired you to join medium I would be really grateful if you did it through this [link](https://jamesasher4994.medium.com/membership) — it will help to support me to write better content in the future.If you want to learn more about data science, become a certified data scientist, or land a job in data science, then checkout [365 data science](https://365datascience.pxf.io/c/3458822/791349/11148) through my [affiliate link.](https://365datascience.pxf.io/c/3458822/791349/11148)
```

这是我写的其他一些东西:

[](https://towardsdatascience.com/how-to-easily-run-python-scripts-on-website-inputs-d5167bd4eb4b) [## 如何在网站输入上轻松运行 Python 脚本

### 这是我建立的一个网站的演示，它将动态分析文本情感

towardsdatascience.com](https://towardsdatascience.com/how-to-easily-run-python-scripts-on-website-inputs-d5167bd4eb4b) [](https://towardsdatascience.com/econometrics-is-the-original-data-science-6725d3f0d843) [## 计量经济学是原始的数据科学

### 这就是你应该多了解它的原因

towardsdatascience.com](https://towardsdatascience.com/econometrics-is-the-original-data-science-6725d3f0d843)

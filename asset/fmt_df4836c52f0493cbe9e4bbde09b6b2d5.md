
`chevrolet_scores, industry_scores = get_brand_sentiment_scores(brand, attr_list, topic_dfs)`

```
for attr, score in chevrolet_scores.items():
    print(attr, round(score, 3), round(industry_scores[attr], 3))
```

```
performance 0.108 0.229
look 0.469 0.33
cost 0.639 0.227
gas 0.219 0.229
size 0.178 0.296
```

我们的得分看起来相当不错。现在我们有了品牌相对于整个汽车行业的情感得分，让我们将它们分类为优势和劣势。

让我们设定一些阈值来定义什么会被认为是优势或劣势。在这里，我们将得分至少比行业高出 0.05 的属性归类为优势，得分至少比行业低 0.05 的属性归类为劣势。

```
Strengths = []
Weaknesses = []

for attr, score in chevrolet_scores.items():
    if (score - industry_scores[attr]) > 0.05:
        Strengths.append("Our " + attr + " is better than the industry standard, we can use this to our advantage")
    if (score - industry_scores[attr]) < -0.05:
        Weaknesses.append("Our " + attr + " is worse than the industry standard, we will need to improve in this aspect")
```

现在让我们看看我们一些最接近的竞争对手，土星和丰田的得分。

```
brand = "toyota"
toyota_scores, industry_scores = get_brand_sentiment_scores(brand, attr_list, topic_dfs)

for attr, score in toyota_scores.items():
    print(attr, round(score, 3), round(industry_scores[attr], 3))
```

```
performance 0.231 0.229
look 0.446 0.33
cost 0.127 0.227
gas 0.22 0.229
size 0.3 0.296
```

```
brand = "saturn"
saturn_scores, industry_scores = get_brand_sentiment_scores(brand, attr_list, topic_dfs)

for attr, score in saturn_scores.items():
    print(attr, round(score, 3), round(industry_scores[attr], 3))
```

```
performance 0.294 0.229
look 0.305 0.33
cost 0.272 0.227
gas 0.229 0.229
size 0.129 0.296
```

现在我们将雪佛兰的情感得分与竞争对手的情感得分进行比较。这次我们将更加严格，因为监控在表现上与我们接近的公司很重要。因此，我们将列出得分在我们得分 0.05 以内的竞争对手作为需要监控的威胁。随后，我们将列出竞争对手得分大于我们相应得分 +0.05 的属性作为比我们更强的威胁。最后，我们将列出竞争对手得分小于我们相应得分 -0.05 的属性作为机会。

```
Opportunities = []
Threats = []

for attr, score in chevrolet_scores.items():
    if toyota_scores[attr] < score - 0.05:
        Opportunities.append("Toyota's " + attr + " is weaker than our's, we can leverage on this opportunity")
    if abs(toyota_scores[attr] - score) < 0.05:
        Threats.append("Toyota's " + attr + " is close to our's, we will need to monitor the situation carefully")
    elif toyota_scores[attr] > score - 0.05:
        Threats.append("Toyota's " + attr + " is stronger than our's, this is a concern we need to address")

for attr, score in chevrolet_scores.items():
    if saturn_scores[attr] < score - 0.05:
        Opportunities.append("Saturn's " + attr + " is weaker than our's, we can leverage on this opportunity")
    if abs(saturn_scores[attr] - score) < 0.05:
        Threats.append("Saturn's " + attr + " is close to our's, we will need to monitor the situation carefully")
    elif saturn_scores[attr] > score - 0.05:
        Threats.append("Saturn's " + attr + " is stronger than our's, this is a concern we need to address")
```

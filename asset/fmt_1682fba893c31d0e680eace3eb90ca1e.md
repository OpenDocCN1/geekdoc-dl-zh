
这是示例的输出，展示了摘要和关键词：

```
[('Artificial', 'JJ'), ('intelligence', 'NN'), ('AI', 'NNP'), ('is', 'VBZ'),
('intelligence', 'NN'), ('demonstrated', 'VBN'), ('by', 'IN'), ('machines',
'NNS'), ('unlike', 'IN'), ('the', 'DT'), ('natural', 'JJ'), ('intelligence',
'NN'), ('displayed', 'VBN'), ('by', 'IN'), ('humans', 'NNS'), ('and', 'CC'),
('animals', 'NNS'), ('Leading', 'VBG'), ('AI', 'NNP'), ('textbooks', 'NNS'),
('define', 'VBP'), ('the', 'DT'), ('field', 'NN'), ('as', 'IN'), ('the', 'DT'),
('study', 'NN'), ('of', 'IN'), ('intelligent', 'JJ'), ('agents', 'NNS'),
('any', 'DT'), ('device', 'NN'), ('that', 'WDT'), ('perceives', 'VBZ'), ('its', 'PRP$'), ('environment', 'NN'), ('and', 'CC'), ('takes', 'VBZ'), ('actions', 'NNS'), ('that', 'IN'), ('maximize', 'VB'), ('its', 'PRP$'), ('chance', 'NN'), ('of', 'IN'), ('successfully', 'RB'), ('achieving', 'VBG'), ('its', 'PRP$'), ('goals', 'NNS'), ('[', 'RB'), ('3', 'CD'), (']', 'NNP'), ('Colloquially', 'NNP'), ('the', 'DT'), ('term', 'NN'), ('artificial', 'JJ'), ('intelligence', 'NN'), ('is', 'VBZ'), ('often', 'RB'), ('used', 'VBN'), ('to', 'TO'), ('describe', 'VB'), ('machines', 'NNS'), ('or', 'CC'), ('computers', 'NNS'), ('that', 'IN'), ('mimic', 'JJ'), ('cognitive', 'JJ'), ('functions', 'NNS'), ('that', 'WDT'), ('humans', 'NNS'), ('associate', 'VBP'), ('with', 'IN'), ('the', 'DT'), ('human', 'JJ'), ('mind', 'NN'), ('such', 'JJ'), ('as', 'IN'), ('learning', 'VBG'), ('and', 'CC'), ('problem', 'NN'), ('solving', 'NN'), ('[', 'RB'), ('4', 'CD'), (']', 'NNS')]

['artificial', 'ai', 'natural intelligence', 'ai', 'intelligent agents',
'colloquially', 'artificial intelligence', 'describe machines', 'human mind']

['Artificial', 'intelligence', 'AI', 'is', 'intelligence', 'demonstrated',
'by', 'machines', 'unlike', 'the', 'natural', 'intelligence', 'displayed',
'by', 'humans', 'and', 'animals', 'Leading', 'AI', 'textbooks', 'define',
'the', 'field', 'as', 'the', 'study', 'of', 'intelligent', 'agents', 'any',
'device', 'that', 'perceives', 'its', 'environment', 'and', 'takes', 'actions',
'that', 'maximize', 'its', 'chance', 'of', 'successfully', 'achieving', 'its',
'goals', '3', 'Colloquially', 'the', 'term', 'artificial', 'intelligence',
'is', 'often', 'used', 'to', 'describe', 'machines', 'or', 'computers', 'that',
'mimic', 'cognitive', 'functions', 'that', 'humans', 'associate', 'with',
'the', 'human', 'mind', 'such', 'as', 'learning', 'and', 'problem', 'solving',
'4']

[Sentence("Artificial intelligence (AI), is intelligence demonstrated by machines,
    unlike the natural intelligence displayed by humans and animals."),
Sentence("Leading AI textbooks define the field as the study of "intelligent
agents":
    any device that perceives its environment and takes actions that maximize its
    chance of successfully achieving its goals."), Sentence("[3] Colloquially,
the term
    "artificial intelligence" is often used to describe machines (or computers)
    that mimic "cognitive" functions that humans associate with the human mind,
    such as "learning" and "problem solving"."), Sentence("[4]")]

Sentiment(polarity=0.4375, subjectivity=0.65)
Sentiment(polarity=-0.15625, subjectivity=0.5)
```

示例 10.7 展示了一些 Python 示例代码，可以读取来自 Google 和 BBC 网站的 RSS（RDF 站点摘要或真正简单的聚合）新闻源。你需要安装几个库来解析 XML/HTML：

```
pip install beautifulsoup4
pip install lxml
```

## 示例 10.7：GOOGLENEWS.PY 程序

```python
#示例 10.7 读取 RSS 新闻源
# https://www.w3resource.com/python-exercises/basic/python-basic-1-exercise-8.php
# pip install BeautifulSoup4
# pip install lxml

import bs4
from bs4 import BeautifulSoup as soup
from urllib.request import urlopen

url="https://news.google.com/news/rss"
url="http://feeds.bbci.co.uk/news/rss.xml"
Client=urlopen(url)
page=Client.read()
Client.close()
soup_page=soup(page,"xml")
news_list=soup_page.findAll("item")
word = "UK"

# 打印包含关键词的新闻
for news in news_list:
    if word in news.title.text:
        #print(news)
        print(news.title.text)
        print(news.description.text)
        print(news.link.text)
        print(news.pubDate.text)
        print("="*80)
```

以下是输出结果的节选。如你所见，它读取并显示了所有标题中包含关键词“UK”的最新 BBC 新闻源。

```
气候变化：英国是否有望实现其目标？
随着英国准备主办全球气候峰会，政府是否有望兑现其自身承诺？
https://www.bbc.co.uk/news/58160547?at_medium=RSS&at_campaign=KARANGA
Fri, 22 Oct 2021 13:19:46 GMT
================================================================================

英国的绿色计划足以阻止气候变化吗？
对道路、航空和化石燃料钻探的支持可能会削弱英国在 COP26 上的绿色信誉。
https://www.bbc.co.uk/news/science-environment-58973826?at_medium=RSS&at_campaign=KARANGA
Wed, 20 Oct 2021 09:10:54 GMT
================================================================================

什么是净零排放，英国和其他国家做得如何？
专家建议发达国家设定目标，到 2050 年将排放量减少至净零。
https://www.bbc.co.uk/news/science-environment-58874518?at_medium=RSS&at_campaign=KARANGA
Tue, 19 Oct 2021 15:31:27 GMT
=================================================================

什么是 Covid B 计划，今年冬天英国各地的规定是什么？
卫生服务机构呼吁在英格兰实施更严格的 Covid 限制措施，以保护 NHS。
https://www.bbc.co.uk/news/explainers-52530518?at_medium=RSS&at_campaign=KARANGA
Mon, 25 Oct 2021 08:19:01 GMT
=================================================================

英国的 Covid-19：我所在地区有多少冠状病毒病例？
探索英国冠状病毒的数据，了解你所在地区有多少病例。
https://www.bbc.co.uk/news/uk-51768274?at_medium=RSS&at_campaign=KARANGA
Mon, 25 Oct 2021 16:42:40 GMT
=================================================================

Covid：为什么英国的病例如此之高？
英国的感染率高于大多数邻国，科学家们担心一个艰难的冬天。
https://www.bbc.co.uk/news/health-58954793?at_medium=RSS&at_campaign=KARANGA
Fri, 22 Oct 2021 13:37:29 GMT
=================================================================
```

## 练习 10.5

修改前面的代码，尝试不同的 RSS 新闻源和搜索不同的新闻，运行代码，并对结果进行评论。

如果你有一个关键词列表，可以使用正则表达式库或 `any()` 函数来搜索文本，查看它是否包含这些关键词。参见示例 10.8。

## 示例 10.8：GOOGLENEWS1.PY 程序

```python
#示例 10.8 在新闻源中搜索关键词
import re

search_list = ['bbc', 'google', 'yahoo']
long_string = 'Read RSS news from bbc and '

if re.compile('|'.join(search_list),re.IGNORECASE).search(long_string):
    print("Key words present")
else:
    print("Key words not present")

results = any(item in long_string for item in search_list)
print(results)
```

示例 10.9 是另一个读取和显示来自 Google 和 BBC 的新闻源的例子。你需要先通过输入以下命令安装 `feedparser` 库：

```
pip install feedparser
```

## 示例 10.9：GOOGLENEWS2.PY 程序

```python
# 示例 10.9 使用 feedparser 读取新闻源
# https://codeloop.org/how-to-read-google-rss-feeds-in-python/
# pip install feedparser

import feedparser

def getHeadlines(rss_url):
    headlines = []
    feed = feedparser.parse(rss_url)
    for newsitem in feed['items']:
        #print(newsitem)
        item = newsitem['title']+"\n"+newsitem['link']+"\n"+newsitem['published']
        headlines.append(item)
    return headlines

allheadlines = []
newsurls = {
    'googlenews': 'https://news.google.com/news/rss/',
    'bbcnews':"http://feeds.bbci.co.uk/news/rss.xml"
}

for key, url in newsurls.items():
    allheadlines.extend(getHeadlines(url))

for hl in allheadlines:
    print(hl)
    print("="*80)
```

以下是输出结果的节选。如你所见，它读取并显示了所有最新的新闻源。

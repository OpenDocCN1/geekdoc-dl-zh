
# Wordcloud with negative tweets

```python
negative_tweets = df['tweet'][df["sentiment"] == 'negative']
stop_words = ["https", "co", "RT", "WorldCup2022"] + list(STOPWORDS)
negative_wordcloud = WordCloud(width=800, height=400, background_color="black", stopwords = stop_words).generate(str(negative_tweets))
plt.figure(figsize=[20,10])
plt.title("Negative Tweets - Wordcloud")
plt.imshow(negative_wordcloud, interpolation="bilinear")
plt.axis("off")
plt.show()
```

![](img/caa9fea3e01332419bc0b117f4802f4f.png)

与负面推文相关的词

与负面推文相关的一些词是：权利、卡塔尔、BBC、开场、人类、仪式等。

# 最后的想法

社交媒体是人们自由分享想法的平台。Twitter 是使用最多的社交媒体平台之一。这个平台上的数据对公司来说是金子。公司可以利用这些数据做出更准确的决策。

在这篇博文中，我首先向您展示了如何使用 `Snscrape` 从 Twitter 中抓取数据。接下来，我解释了如何在拥抱脸中使用预先训练的模型进行情感分析。我们探索了足球迷对 2022 年世界杯的想法。我们建立的模型预测了更多积极的标签。事实证明，足球迷对 2022 年国际足联世界杯的看法更加积极。

就是这样。感谢阅读。我希望你喜欢它。你可以在这里找到我在这个博客上用过的笔记本。别忘了在 [YouTube](https://youtube.com/tirendazacademy) | [Twitter](https://twitter.com/TirendazAcademy) | [Instagram](https://www.instagram.com/tirendazacademy) | [抖音](https://www.tiktok.com/@tirendazacademy) 上关注我们 👍

[](https://heartbeat.comet.ml/7-steps-to-become-a-machine-learning-engineer-698cba0bc43c) [## 成为机器学习工程师的 7 个步骤

### 包含课程和书籍的综合指南

heartbeat.comet.ml](https://heartbeat.comet.ml/7-steps-to-become-a-machine-learning-engineer-698cba0bc43c) [](https://medium.com/geekculture/6-steps-to-become-a-machine-learning-expert-5a1f155f7207) [## 成为机器学习专家的 6 个步骤

### 成为机器学习专家需要知道的一切。

medium.com](https://medium.com/geekculture/6-steps-to-become-a-machine-learning-expert-5a1f155f7207)

# 资源

*   [使用 Python 开始情感分析](https://huggingface.co/blog/sentiment-analysis-python)
*   [推特情绪分析](https://heartbeat.comet.ml/twitter-sentiment-analysis-part-1-6063442c06f3)
*   [用 Python 进行网页抓取](https://www.freecodecamp.org/news/python-web-scraping-tutorial/)
*   [用变形金刚进行自然语言处理](https://www.amazon.com/Natural-Language-Processing-Transformers-Applications/dp/1098103246)

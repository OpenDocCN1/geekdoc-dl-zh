
最后一步是提取`title`、`pubDate`，存储封面图像本身。从*时间*开始的[封面截图示例如下:](http://content.time.com/time/covers/0,16641,20140310,00.html)

[![Figure 4: On the actual cover page, we need to extract the issue title, publish date, and cover image URL.](img/cc4ed64325e1a924d078cf3c40ff569e.png)](https://pyimagesearch.com/wp-content/uploads/2015/10/time_scrape_cover_page.jpg)

**Figure 4:** On the actual cover page, we need to extract the *issue title*, *publish date*, and cover *image URL*.

这里我用**绿色**突出显示了刊名，用**红色**突出显示了出版日期，用**紫色**突出显示了封面图片本身。剩下要做的就是定义`parse_covers`方法来提取这些数据:

```py
def parse_covers(self, response):
    # grab the URL of the cover image
    img = response.css(".art-cover-photo figure a img").xpath("@src")
    imageURL = img.extract_first()

    # grab the title and publication date of the current issue
    title = response.css(".content-main-aside h1::text").extract_first()
    year = response.css(".content-main-aside h1 time a::text").extract_first()
    month = response.css(".content-main-aside h1 time::text").extract_first()[:-2]

    # parse the date
    date = "{} {}".format(month, year).replace(".", "")
    d = datetime.datetime.strptime(date, "%b %d %Y")
    pub = "{}-{}-{}".format(d.year, str(d.month).zfill(2), str(d.day).zfill(2))

    # yield the result
    yield MagazineCover(title=title, pubDate=pub, file_urls=[imageURL])
```

正如其他解析方法一样，`parse_covers`方法也很简单。**第 30 行和第 31 行**提取封面图片的 URL。

**第 33 行**抓取杂志期的标题，而**第 35 行和第 36 行**提取出版年月。

然而，出版日期可以使用一点格式——让我们在`year-month-day`中创建一个组合格式。虽然目前还不完全清楚为什么这种日期格式是有用的，但在下周的帖子中，当我们实际上对杂志封面本身执行*时间图像分析*时，这将是*非常明显的*。

最后，**第 44 行**产生一个`MagazineCover`对象，包括`title`、`pubDate`和`imageURL`(它将被下载并存储在磁盘上)。

## 运行蜘蛛

要运行 Scrapy spider 来抓取图像，只需执行以下命令:

```py
$ scrapy crawl pyimagesearch-cover-spider -o output.json
```

这将启动图像抓取过程，将每个`MagazineCover`项序列化为一个输出文件`output.json`。由此产生的图像将被保存在`full`中，这是 Scrapy 在`output`目录中自动创建的子目录，我们通过上面`settings.py`中的`FILES_STORE`选项指定该目录。

下面是图像抓取过程运行的屏幕截图:

[![Figure 5: Kicking off our image scraper and letting it run.](img/8b1fbfe310e1359e6060e1e541c9fd08.png)](https://pyimagesearch.com/wp-content/uploads/2015/10/time_scrape_running_scrape.jpg)

**Figure 5:** Kicking off our image scraper and letting it run.

在我的系统上，整个刮抢**全部** *时间*杂志封面使用 Python + Scrapy 拍了一张迅疾的**2m 23s**——**不差近 4000 张图片！**

## 我们的全套*时代*杂志封面

既然我们的蜘蛛已经刮完了*时代*杂志封面，让我们来看看我们的`output.json`档案:

[![Figure 6: A screenshot of our output.json file.](img/ca9eb95f3aac350de01aa122bcafc170.png)](https://pyimagesearch.com/wp-content/uploads/2015/10/time_scrape_output_json.jpg)

**Figure 6:** A screenshot of our output.json file.

为了逐个检查它们，让我们启动一个 Python shell，看看我们在做什么:

```py
$ python
>>> import json
>>> data = open("output.json").read()
>>> data = json.loads(data)
>>> len(data)
3969
```

我们可以看到，我们总共刮到了*3969 张*图片。

`data`列表中的每个条目都是一个字典，它本质上映射到我们的`MagazineCover`数据模型:

```py
>>> data[0]
{u'files': [{u'url': u'http://img.timeinc.net/time/magazine/archive/covers/2014/1101140113_600.jpg', u'path': u'full/78a2264fb6103aaf20ff13982a09cb182294709d.jpg', u'checksum': u'02a6b4d22402fd9d5642535bea950c5f'}], u'file_urls': [u'http://img.timeinc.net/time/magazine/archive/covers/2014/1101140113_600.jpg'], u'pubDate': u'2014-01-13', u'title': u'2014: The Year Ahead '}
>>> data[0].keys()
[u'files', u'file_urls', u'pubDate', u'title']
```

我们可以像这样轻松地获取到*时间*封面图像的路径:

```py
>>> print("Title: {}\nFile Path: {}".format(data[0]["title"], data[0]["files"][0]["path"]))
Title: 2014: The Year Ahead 
File Path: full/78a2264fb6103aaf20ff13982a09cb182294709d.jpg
```

检查`output/full`目录我们可以看到我们有自己的*3969 张*图片:

```py
$ cd output/full/
$ ls -l *.jpg | wc -l
    3969
```

[![Figure 7: Our dataset of Time magazine cover images.](img/23cae5e27a3b8101a6ab8151ab3f6756.png)](https://pyimagesearch.com/wp-content/uploads/2015/10/time_scrape_dataset.jpg)

**Figure 7:** Our dataset of Time magazine cover images.

现在我们有了所有这些图像，最大的问题是: **"我们要用它们做什么？!"**

我将在接下来的几篇博文中回答这个问题。我们将花一些时间使用计算机视觉和图像处理技术来分析这个数据集，所以不要担心，*您的带宽没有白白浪费！*

**注意:**如果 Scrapy 没有为你工作(或者如果你不想麻烦地设置它)，不用担心——我已经在本页底部找到的帖子的源代码下载中包括了`output.json`和原始的、粗糙的`.jpg`图像。您仍然可以毫无问题地阅读即将发布的 PyImageSearch 帖子。

## 摘要

在这篇博文中，我们学习了如何使用 Python 抓取《时代》杂志的所有封面图片。为了完成这个任务，我们利用了 [Scrapy](http://scrapy.org/) ，一个快速而强大的网络抓取框架。总的来说，我们的整个蜘蛛文件由不到 **44 行代码** 组成，这真正展示了 Scrapy libray 背后的能力和抽象。

那么现在我们有了这个关于*时代*杂志封面*的数据集，我们该怎么处理它们呢？

好吧，这毕竟是一个计算机视觉博客——所以下周我们将从一个*视觉分析*项目开始，在那里我们对封面图像进行*时间调查*。这是一个非常酷的项目，我对此非常兴奋！

**请务必使用本文底部的表格注册 PyImageSearch 时事通讯— *当我们分析*时代*杂志封面数据集时，你不会想错过后续的文章！**

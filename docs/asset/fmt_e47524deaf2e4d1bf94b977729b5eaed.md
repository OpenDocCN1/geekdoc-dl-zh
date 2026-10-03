
**注：** 如果你不熟悉 JavaScript 和 jQuery 基础知识，请查阅 [Madlibs 教程](https://realpython.com/resources/#front-end)。

让我们将用户交互分解为每一个单独的交互。

### 图像点击

互动从图像点击开始。换句话说，最终用户单击页面左侧四个图像中的一个，最终目标是找到相似的图像。

更新 `main.js` 文件：

```
// ----- custom js ----- //

$(function() {

  // sanity check
  console.log( "ready!" );

  // image click
  $(".img").click(function() {

    // add active class to clicked picture
    $(this).addClass("active")

    // grab image url
    var image = $(this).attr("src")
    console.log(image)

  });

});
```

运行您的应用程序。要么：

*   重建 Docker 映像，并运行新容器。
*   运行 `python app/app.py`

然后在浏览器中导航至您的应用程序。打开您的 JavaScript 控制台，然后单击其中一个图像。您应该看到：

[![2_second-iteration](img/51840f09859b3a52efdc45f98875adaf.png)](https://pyimagesearch.com/wp-content/uploads/2014/11/2_second-iteration.png)

所以，jQuery 代码通过抓取被点击的特定图片的 URL，并添加一个 CSS 类（这个类我们还需要添加到 CSS 文件中）来处理点击事件。jQuery 代码和 HTML 之间的链接分别是 `img` 类—`$(".img").click(function()` 和 `class="img"`。这一点应该是清楚的。

### AJAX 请求

有了图像 URL，我们现在可以通过一个 [AJAX](http://en.wikipedia.org/wiki/Ajax_(programming)) 请求将它发送到后端，这是一种客户端技术，用于发出不会导致整个页面刷新的异步请求。大多数 SPA 在请求数据时使用某种异步技术来防止页面刷新，因为这可以增强整体用户体验。

更新 `main.js` 这样：

```
// ----- custom js ----- //

$(function() {

  // sanity check
  console.log( "ready!" );

  // image click
  $(".img").click(function() {

    // add active class to clicked picture
    $(this).addClass("active")

    // grab image url
    var image = $(this).attr("src")
    console.log(image)

    // ajax request
    $.ajax({
      type: "POST",
      url: "/search",
      data : { img : image },
      // handle success
      success: function(result) {
        console.log(result.results);
      },
      // handle error
      error: function(error) {
        console.log(error);
      }
    });

  });

});
```

你知道该怎么做：运行应用程序，然后刷新浏览器。再次点按图像，几秒钟后您应该会看到：

[![3_third-iteration](img/87f127c9549df3214d2a64263ec42304.png)](https://pyimagesearch.com/wp-content/uploads/2014/11/3_third-iteration.png)

**注意：** 这个请求相当慢，因为我们搜索的是 CSV 而不是**实际的**数据库，即 SQLite、Postgres、MySQL。将数据转换成数据库是一件相当简单的工作。自己试试这个。如果您有问题和/或希望我们查看的解决方案，请随时在下面发表评论。干杯！

这一次，在用户点击之后，我们向 `/search` 端点发送一个 POST 请求，其中包括图像 URL。后端执行它的魔法（抓取图像，运行搜索代码），然后以 JSON 格式返回结果。AJAX 请求有两个处理程序——一个用于成功，一个用于失败。跳回到后端，`/search` 路由或者返回 200 响应（成功）或者 500 响应（失败）以及数据或错误消息：

```
    # return success
    return jsonify(results=(RESULTS_ARRAY[::-1]))

except:

    # return error
    jsonify({"sorry": "Sorry, no results! Please try again."}), 500
```

回到前端…由于结果是成功的，您可以在 JavaScript 控制台中看到数据：

```
[Object, Object, Object, Object, Object, Object, Object, Object, Object, Object]
```

这只是一个 JSON 对象的数组。继续展开数组并打开单个对象：

[![4_json-data](img/d3454eb016016039716172fd13388f2c.png)](https://pyimagesearch.com/wp-content/uploads/2014/11/4_json-data.png)

所以，每个对象都有一个图像和一个表示查询图像和结果图像之间“相似度”的分数。分数越小，查询与结果越“相似”。相似度为零表示“完全相似”。这就是我们想要呈现给最终用户的确切数据。

### 更新 DOM

我们在最后冲刺阶段！让我们更新成功和错误处理程序，以便一旦其中一个从后端接收到数据，我们就将该数据追加到 DOM：

```
// handle success
success: function(result) {
  console.log(result.results);
  var data = result.results
  // loop through results, append to dom
  for (i = 0; i < data.length; i++) {
    $("#results").append('<tr><th><a href="'+url+data[i]["image"]+'">'+data[i]["image"]+'</a></th><th>'+data[i]['score']+'</th></tr>')
  };
},
// handle error
error: function(error) {
  console.log(error);
  // show error
  $("#error").show();
}
```

在成功处理程序中，我们遍历结果，添加一些 HTML（用于表格），然后将数据附加到 id `results`（它已经是 HTML 模板的一部分）。错误处理程序实际上并没有用返回的*确切的*错误来更新 DOM。相反，我们将确切的错误记录到控制台，供我们查看，然后“取消隐藏”一个 id 为 `error` 的 HTML 元素（同样，我们需要将其添加到 HTML 模板中）。

我们还需要在文件 JavaScript 文件的顶部添加一些全局变量：

```
// ----- custom js ----- //

// global
var url = 'http://static.pyimagesearch.com.s3-us-west-2.amazonaws.com/vacation-photos/dataset/';
var data = [];

... snip ...
```

浏览文件，看看能否找到这些变量的用法。

最后，在我们测试之前，让我们更新一下 `index.html` 模板…

添加：

```
<p id="error">Oh no! No results! Check your internet connection.</p>
```

正上方：

```
<table class="table" id="results-table">
```

好吧。想想我们测试的时候会发生什么。如果一切顺利，您应该会看到：

[![5_fourth-iteration](img/a640ffa9fc96137f853ca3c246ac8604.png)](https://pyimagesearch.com/wp-content/uploads/2014/11/5_fourth-iteration.png)

嘣！您甚至可以点击图像 URL 来查看*实际的*结果（例如，相似的图像）。请注意您是如何看到错误的。我们还有一些清理工作要做。

### DOM 清理

主要功能完成后，我们只需要做一些日常工作。更新 `main.js` 这样：

```
// ----- custom js ----- //

// hide initial
$("#searching").hide();
$("#results-table").hide();
$("#error").hide();

// global
var url = 'http://static.pyimagesearch.com.s3-us-west-2.amazonaws.com/vacation-photos/dataset/';
var data = [];

$(function() {

  // sanity check
  console.log( "ready!" );

  // image click
  $(".img").click(function() {

    // empty/hide results
    $("#results").empty();
    $("#results-table").hide();
    $("#error").hide();

    // add active class to clicked picture
    $(this).addClass("active")

    // grab image url
    var image = $(this).attr("src")
    console.log(image)

    // show searching text
    $("#searching").show();
    console.log("searching...")

    // ajax request
    $.ajax({
      type: "POST",
      url: "/search",
      data : { img : image },
      // handle success
      success: function(result) {
        console.log(result.results);
        var data = result.results
        // loop through results, append to dom
        for (i = 0; i < data.length; i++) {
          $("#results").append('<tr><th><a href="'+url+data[i]["image"]+'">'+data[i]["image"]+'</a></th><th>'+data[i]['score']+'</th></tr>')
        };
      },
      // handle error
      error: function(error) {
        console.log(error);
        // append to dom
        $("#error").append()
      }
    });

  });

});
```

看一看添加的代码…

```
// hide initial
$("#searching").hide();
$("#results-table").hide();
$("#error").hide();
```

和

```
// empty/hide results
$("#results").empty();
$("#results-table").hide();
$("#error").hide();
```

和

```
// remove active class
$(".img").removeClass("active")
```

和

```
// show searching text
$("#searching").show();
console.log("searching...")
```

和

```
// show table
$("#results-table").show();
```

我们只是根据用户交互以及 AJAX 请求的结果是成功还是失败来隐藏和显示不同的 HTML 元素。如果你真的很注意，你可能会看到有一个你以前没有见过的新的 CSS 选择器—`#searching`。这是什么意思？首先，我们需要更新模板…

添加：

```
<p id="searching">Searching...</p>
```

正上方：

```
<p id="error">Oh no! No results! Check your internet connection.</p>
```

现在，我们来测试一下！有什么不同？当最终用户点击一个图像时，文本 `Searching...` 出现，当结果被添加时，文本消失。然后，如果用户单击另一个图像，以前的结果会消失，`Searching...` 文本会重新出现，最后新的结果会添加到 DOM 中。

深呼吸。或者两个。我们现在已经完成了 JavaScript 部分。在继续之前，最好先回顾一下。

## 半铸钢ˌ钢性铸铁(Cast Semi-Steel)

在风格方面，我们可以做很多事情，但让我们保持简单。将以下代码添加到 `main.css` 中：

```
.center-container {
  text-align: center;
  padding-top: 20px;
  padding-bottom: 20px;
}

.active {
  border: 5px solid red;
}
```

运行应用程序，它现在应该看起来像这样：

[![6_fifth-iteration](img/366b72fc048e22a782e9f85ec9a3f3c4.png)](https://pyimagesearch.com/wp-content/uploads/2014/11/6_fifth-iteration.png)

最大的变化是现在当用户点击一个图像时，它的周围会出现一个红色的边框，只是提醒最终用户她/他点击了哪个图像。请尝试单击另一个图像。红色边框现在应该出现在图像周围。返回 JavaScript 文件，查看代码，了解这是如何工作的。

## 重构

我们可以在这里停下来，但是让我们稍微重构一下代码，以显示前三个结果的缩略图。毕竟，这是一个图片搜索引擎——我们应该展示一些真实的图片！

从后端开始，更新 `search()` 视图函数，以便它只返回前三个结果：

```
return jsonify(results=(RESULTS_ARRAY[::-1][:3]))
```

接下来更新成功处理程序 `main.js` 中的 for 循环：

```
// loop through results, append to dom
for (i = 0; i < data.length; i++) {
  $("#results").append('<tr><th><a href="'+url+data[i]["image"]+'"><img src="'+url+data[i]["image"]+
    '" class="result-img"></a></th><th>'+data[i]['score']+'</th></tr>')
};
```

最后，添加以下 CSS 样式：

```
.result-img {
  max-width: 100px;
  max-height: 100px;
}
```

您现在应该已经：

[![7_sixth-iteration](img/364f8b24b4c23dce741909ad24d77e4b.png)](https://pyimagesearch.com/wp-content/uploads/2014/12/7_sixth-iteration.jpg)

嘣！

# 结论和下一步措施

概括地说，我们从第一篇教程中提取了搜索引擎代码，并将其封装在 Flask 中，以创建一个全功能的 web 应用程序。如果您想继续从事 Flask 和 web 开发，请尝试：

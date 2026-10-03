
我想为一个文章构建一个网页。我不会编码，所以我需要你为我提供代码。

首先，编写一个包含以下内容的网页的 HTML 代码：
* 一个`header`元素，包含一个名为`logo.png`的图片，该图片存储在`images`子目录中，网站标题“Dream Vacations”和网站标语“Travel guides to imaginary places”。
* 一个`nav`元素，包含以下链接：
  * Home（链接到`index.xhtml`）
  * Sci-Fi（链接到`sci-fi.xhtml`）
  * Fantasy（链接到`fantasy.xhtml`）
  * Children's（链接到`childrens.xhtml`）
  * Literary（链接到`literary.xhtml`）
* 一个`main`部分，包含一个`article`元素和一个`aside`元素。
* `article`元素的标题是二级标题“Travel Guide to Narnia”。
* `aside`元素的标题是三级标题“Related Guides”。
* 一个`footer`元素，包含版权符号，后跟“Dream Vacations, LLC”。
* 在页面头部部分，包含标签`<meta charset="utf-8">`。
* 在页面头部部分，包含标签`<meta name="viewport" content="width=device-width, initial-scale=1">`。

其次，在一个单独的文件中编写以下内容的 CSS 代码：
* 页面文本使用 20px 字体大小和来自 Google Fonts 的 Baskerville 字体。
* `header`具有浅蓝色背景和 24px 内边距。
* 网站标题为 64px，并使用来自 Google Fonts 的 Raleway 字体。
* 网站标语为 32px，并使用来自 Google Fonts 的 Raleway 字体。
* 二级标题为 36px，并使用来自 Google Fonts 的 Raleway 字体。
* 三级标题为 24px，并使用来自 Google Fonts 的 Raleway 字体。
* `article`标题和`aside`标题具有 10px 的上边距。
* `aside`具有 1px 实线浅蓝色边框。
* `nav`、`article`、`aside`和`footer`元素具有 10px 内边距。
* `footer`具有 1px 浅蓝色上边框和 10px 上边距。
* 页面最大宽度为 800px，并在浏览器窗口中居中。
* 将所有链接样式设置为午夜蓝颜色且无下划线。
* 按如下方式布局页面：
  * `header`是一个两列 CSS Grid 容器，左侧列放置徽标，右侧列放置网站标题和标语。
  * 导航栏是一个行 Flexbox 容器。
  * `main`元素是一个两列 CSS Grid 容器；`article`元素列的宽度是`aside`元素列的两倍；列之间有 10px 的间隙。
* 对于宽度小于或等于 500px 的屏幕，执行以下操作：
  * 将每个两列网格转换为单列网格。
  * 将网站标题设为 40px，网站标语设为 24px。
  * 为网站徽标设置最大宽度 150px。
  * 居中`header`内容。

我使用 Copilot 的精确模式提交了我的提示。生成的代码生成了图 12.16 所示的页面。

![图片](img/build-a-website-with-chatgpt-CH12_F16_McFedries3.png)

图 12.16 添加内容前的我的文章页面

图 12.16 显示了在桌面显示器上的页面外观。为了检查提示中的媒体查询是否正常工作，你需要使用智能手机浏览器加载页面，如图 12.17 所示。在这种情况下，媒体查询已按以下方式调整页面：

+ 现在的页眉是一个一列的网格容器。
+ 网站标志的最大尺寸已被减小。
+ 网站标题和标语标签的字体大小已被减小。
+ `main`元素现在是一个一列的网格容器。

![图片](img/build-a-website-with-chatgpt-CH12_F17_McFedries3.png)

图 12.17 通过媒体查询将文章骨架调整为智能手机屏幕

将骨架文章页面的代码复制到你的文本编辑器后，你的下一个任务是填写缺失的内容。

## 12.3 向页面添加内容

ChatGPT 生成的 HTML 代码包括基本的页面标签和文本，但它缺少最重要的部分：`article`和`aside`元素的内容。为了完成你的页面，你需要将`index.xhtml`加载到你的文本编辑器中，然后手动添加内容。

首先，为了添加你的文章内容，检查 HTML 代码以查找以下标签：

```
<article>
    <h2>Travel Guide to Narnia</h2>
    <!-- Article content goes here -->
</article>
```

这里的关键行是`<!-- Article content goes here -->`，这是文章内容的占位符。（标签`<!--`和`-->`创建了一个*注释*，这是描述 HTML 代码的文本，但在浏览器中显示页面时不会出现。）你将在该行下方输入你的内容。在大多数情况下，你将添加以下内容：

+ 在文章标题（`h2`元素）下方的一组`<p>`和`</p>`标签以及你的文章介绍在这些标签之间的文本。根据需要，你可以添加两个或更多这样的段落。
+ 在引言段落（或段落）之后，添加一个或多个`section`元素，每个元素都有一个三级（`h3`）标题，后面跟着一个或多个段落（每个段落都位于一对`<p>`和`</p>`标签之间）。

一旦你的文章完成，添加你的侧边栏内容。首先，检查 HTML 代码以查找以下标签：

```
<aside>
    <h3>Related Guides</h3>
    <!-- Related guides go here -->
</aside>
```

再次强调，这里的重要行是`<!-- Related guides go here -->`（你的文本将根据你在提示中使用的标题而有所不同）。这一行是`aside`内容的占位符。你可以在该行下方输入你的内容，你的内容可能是一系列段落、链接列表或其他与文章相关的信息。根据需要，你可以自由添加新的`h3`元素。图 12.18 显示了添加了内容的文章页面的顶部部分。

![](img/build-a-website-with-chatgpt-CH12_F18_McFedries3.png)

图 12.18 我的文章页面，现在已添加了内容

如果你对自己的文章页面满意，你可能更喜欢跳过本章的其余部分，并将你的页面部署到网络上（如附录 B 中所述）。如果你想了解更多关于文章页面代码的信息，请继续阅读。

## 12.4 检查文章页面代码

下一两个部分提供了对之前在图 12.16 和 12.17 中显示的文章骨架页面的 HTML 和 CSS 代码的注释指南。我将在下一节中从 HTML 代码开始。

注意：我文章页面的生成的 HTML 和 CSS 代码可在本书的网站上找到（[www.manning.com/books/build-a-website-with-chatgpt](https://www.manning.com/books/build-a-website-with-chatgpt)）以及本书的 GitHub 仓库中：[`github.com/paulmcfe/websites-with-chatgpt`](https://github.com/paulmcfe/websites-with-chatgpt)。

### 12.4.1 检查 HTML

这里是 ChatGPT 为我文章页面生成的 HTML 代码的注释版本：

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport"                                     ①
          content="width=device-width, initial-scale=1">      ①
    <title>Dream Vacations</title>
    <link rel="stylesheet" type="text/css" href="styles.css"> ②
</head>
<body>
    <header>                                                  ③
        <img src="images/logo.png" alt="Logo">                ③④
        <div>                                                 ③
            <h1>Dream Vacations</h1>                          ③⑤
            <p>Travel guides to imaginary places</p>          ③⑥
        </div>                                                ③
    </header>                                                 ③
    <nav>                                                     ⑦
        <a href="index.xhtml">Home</a>                         ⑦
        <a href="sci-fi.xhtml">Sci-Fi</a>                      ⑦
        <a href="fantasy.xhtml">Fantasy</a>                    ⑦
        <a href="childrens.xhtml">Children's</a>               ⑦
        <a href="literary.xhtml">Literary</a>                  ⑦
    </nav>                                                    ⑦
    <main>                                                    ⑧
        <article>                                             ⑧⑨
            <h2>Travel Guide to Narnia</h2>                   ⑧⑨⑩
            <!-- Article content goes here -->                ⑧⑨⑪
        </article>                                            ⑧⑨
        <aside>                                               ⑧⑫
            <h3>Related Guides</h3>                           ⑧⑫⑬
            <!-- Related guides go here -->                   ⑧⑫⑭
        </aside>                                              ⑧⑫
    </main>                                                   ⑧
    <footer>                                                  ⑮
        © Dream Vacations, LLC                                ⑮
    </footer>                                                 ⑮
</body>
</html>
```

① 帮助页面在移动设备上正确显示

② 告诉网络浏览器在哪里找到 CSS 代码

③ 页面标题

④ 网站标志

⑤ 网站标题

⑥ 网站标语

⑦ 导航栏

⑧ `main`元素

⑨ `article`元素

⑩ 文章标题

⑪ 文章内容占位符

⑫ `aside`元素

⑬ 侧边栏标题

⑭ 侧边栏内容占位符

⑮ 页脚

注意，HTML 代码中包含以下行：

```
<link rel="stylesheet" href="styles.css">
```

这个标签告诉网络浏览器在哪里找到 CSS 代码，我将在下一节中描述。

### 12.4.2 检查 CSS

这里是 ChatGPT 为我文章页面生成的 CSS 代码的注释版本：

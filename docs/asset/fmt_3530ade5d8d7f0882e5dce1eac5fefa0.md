
幸运的是，ChatGPT 在生成 HTML 和 CSS 代码时很少出错，但在这个案例中，它确实犯了错。要查看错误，首先查看以下 HTML 代码中的以下行（每个条目都有类似的行）：

```py
<p class="entry-date">24 July 2023</p>
```

在这个`<p>`标签中，`class`属性指的是应用于段落的 CSS 样式集。在这个例子中，类名是`entry-date`。在 CSS 代码中，类样式通过在类名前添加一个点(`.`)来指定。然而，您可以整天浏览 CSS 代码，但您不会找到任何以`.entry-date`开头的 CSS 规则。最接近的是`.date`，这意味着 ChatGPT 犯了一个错误。（您如何知道？在这种情况下，您会通过查看页面并注意到条目日期没有按照提示中指定的`darkblue`颜色格式化来知道。）在 CSS 中，您可以通过将`.date`更改为`.entry-date`来修复这个问题。

如果您愿意，可以使用本节前面部分的注释来调整您的网页代码，正如我接下来要描述的。

## 5.4 自定义页面

如果您对 ChatGPT 为您生成的页面不满意，一个可能的解决方案是修改您的提示并重新提交。然而，对于相对较小的自定义，手动编辑代码通常更容易。

首先，这里有一些 HTML 代码的自定义建议：

+   在页眉中，您可以编辑标题或标语。只需确保不要编辑或删除相关的 HTML 标签：用于标题的`<h1>`和`</h1>`，以及用于标语的`<p>`和`</p>`。

+   要添加一个新条目（即，一个新的手风琴），请按照以下步骤操作：

a) 在文本编辑器中打开 HTML 文件。

b) 选择一个现有条目。也就是说，选择包括单个`<details>`和`</details>`标签之间的所有内容，如图 5.12 所示。

![图片](img/build-a-website-with-chatgpt-CH05_F12_McFedries3.png)

图 5.12 选择现有的手风琴条目。

c) 复制条目（例如，通过按 Ctrl-C 或 Cmd-C）。

d) 在你想要新条目出现的位置创建一个新行。例如，如果你想新条目出现在现有条目之上，将光标立即放在第一个`<details>`标签之前，然后按 Enter 或 Return。

e) 将光标定位在你刚刚创建的新行上，如图 5.13 所示。

![图片](img/build-a-website-with-chatgpt-CH05_F13_McFedries3.png)

图 5.13 将光标定位在你想要粘贴你复制的代码的位置。

f) 粘贴复制的代码（例如，通过按 Ctrl-C 或 Cmd-C）。

g) 编辑条目标题、日期和文本。

+   如果你的条目文本包含多个段落，你可以通过在开始和结束处分别添加`<p class="entry-text">`标签和`</p>`标签来确保每个段落正确渲染：

    ```py
    <main>
        <details>
            <summary class="entry-title">Title of Entry 1</summary>
            <p class="entry-date">24 July 2023</p>
            <p class="entry-text">Entry text goes here.</p>
            <p class="entry-text">Another paragraph goes here.</p>
            <p class="entry-text">You can keep going if you want.</p>
        </details> 
    ```

+   在 HTML 代码的页脚部分，你可以添加指向你的社交媒体账户的链接，正如我在第四章中描述的那样。

现在，这里有一些 CSS 代码的定制想法：

+   要格式化每个条目的文本，请将`.entry-text { }`添加到你的 CSS 代码底部，并填充你想要的格式。例如，以下代码调整条目字体大小：

    ```py
    .entry-text {
        font-size: 20px;
    }
    ```

+   如果你想你的页面有不同的最大宽度，将`max-width`值更改为`850px`以外的值。

+   对于任何颜色值，你可以将现有颜色更改为不同的颜色关键字。

+   对于任何字体大小值，你可以更改数字以增加或减少字体大小。只需确保保留`px`单位。

+   对于任何填充或边距值，你可以更改数字以增加或减少填充或边距。在每种情况下，务必保留`px`单位。

+   要使你的页面代码更易于访问，考虑将所有 px 测量转换为 rem 测量。默认情况下，1rem 相当于 16px，因此 20px 是 1.25rem，24px 是 1.5rem，32px 是 2rem，48px 是 3rem，依此类推。rem 单位更易于访问，因为它测量的是相对于浏览器用户在其浏览器设置中定义的默认字体大小的字体大小。

## 摘要

+   手风琴是一个特殊的 HTML 功能，它由摘要（手风琴的标题或描述）和细节（手风琴内容的全部）组成。

+   点击手风琴摘要可以切换手风琴内容的隐藏和显示状态。

+   要让 AI 根据文本提示生成图像，可以使用 OpenAI 的 DALL-E 应用或 Copilot 的图像创建器。

+   在请求图像时，使用关键词来唤起整体情绪和美学、媒介以及媒介的具体细节。

+   为了获得最佳效果，你的页面提示应该尽可能具体，包括颜色、字体大小和标题级别。

+   将生成的 HTML 保存到 index.xhtml 文件中，将生成的 CSS 保存到 HTML 代码中 ChatGPT 建议的文件名，通常是 styles.css。

# 6 添加链接和导航

本章涵盖

+   创建到其他网站和页面的链接

+   为你的网站创建导航栏

+   让 ChatGPT 帮助你设计页面

+   指示 ChatGPT 为组织构建信息网站

+   检查和自定义 ChatGPT 的网页代码

在本书中你迄今为止看到的每个网络项目中，你都巧妙地让 ChatGPT 为你提供单个网页的代码。网络上有一大堆单页网站，但一个网站拥有两个或更多页面更为常见。然而，一旦添加了第二个页面，问题很快就会出现：你如何将网站访客从主页引导到其他页面？一旦有人到达那个其他页面，你如何让他们回到主页？如何在一个拥有三页、四页甚至更多页面的网站上解决这个问题呢？

回答这些问题以及类似的问题是本章的主题。在接下来的页面中，你将学习如何通过让 ChatGPT 编写一些网页代码来创建一个可点击的链接到另一个页面，从而让访问你网站的访客能够从一个页面跳转到另一个页面。你还将学习如何让 ChatGPT 创建一个特殊的网页元素，称为导航栏，将所有网站页面的链接汇总到一个方便的位置，以便轻松访问。

所有这些信息都包含在一个详细的提示中，然后你将传递给 ChatGPT 以生成一个非常常见的项目模式的代码：一个提供组织信息的网站。本章还提供了 ChatGPT 生成的代码的高级解释以及手动自定义代码的指南，以获得你想要的一切。

## 6.1 理解本章的项目

在本章中，你将让 ChatGPT 帮助你为组织构建一个简单的信息网站。最终页面将包括以下组件：

+   包含网站标题和标语的头元素

+   包含链接到网站其他页面的导航元素

+   包含网站介绍以及一些吸引读者内容的主要元素

+   包含版权声明的页脚元素

图 6.1 展示了由 ChatGPT 生成的信息网站主页的示例。这种类型的网站可以很容易地修改，用作社区、慈善机构、活动、团队或乐队的信息网站，甚至是一部喜欢的电影或电视剧。

![图片](img/build-a-website-with-chatgpt-CH06_F01_McFedries3.png)

图 6.1 ChatGPT 生成的信息网站主页

## 6.2 构建信息网站主页

信息网站包含多个网页，因此分阶段构建网站是个好主意。我推荐的过程总结如下：

1.  指示 ChatGPT 生成网站主页的 HTML 代码。

1.  提示 ChatGPT 生成网站的 CSS 样式代码。请注意，最好将这两个步骤合并为一个提示。

1.  对于你的其他网站页面，提示 ChatGPT 生成该页面的 HTML 代码。特别是，其他网站页面的提示应包括以下内容：

    +   指示使用与步骤 2 中保存的 CSS 生成的 CSS 文件相同的 CSS 文件。

    +   指示不要生成任何额外的样式，尤其是内联样式（即直接插入 HTML 标签中的 CSS 代码）。ChatGPT 总是希望将其 HTML 输出与 CSS 样式一起包含，因此如果没有这个指示，ChatGPT 几乎肯定会添加额外的样式，这可能会与或覆盖 CSS 文件中的样式。

在你了解所有这些之前，花一分钟时间熟悉本章中介绍的新网页技术。

### 6.2.1 创建链接

HTML（实际上，它是*HTML*中的*H*）的一个显著特征是*超文本*，这只是一个更华丽的词，指的是带你去其他页面的链接，无论这些页面是否存在于你的网站上或互联网上的任何地方。链接通常是一个配置为当有人点击该文本时，网络浏览器会导航到链接配置指定的任何网页的单词或短语。

如果你正在链接到与当前 HTML 文件相同的目录中的网站页面，你可以要求 ChatGPT 提供对该文件名的链接。以下是一些请求名为 about.xhtml 的页面的代码：

```py
Provide the HTML code for a link to a web page named about.xhtml.
```

图 6.2 显示了 ChatGPT 应用输出的结果。以下是 ChatGPT 返回的 HTML 代码：

```py
<a href="about.xhtml">About</a>
```

![图片](img/build-a-website-with-chatgpt-CH06_F02_McFedries3.png)

图 6.2 ChatGPT 为 about.xhtml 页面生成的代码

如代码所示，你用来创建链接的 HTML 标签是`<a>`及其相应的`</a>`闭合标签。在`a`元素中，你使用`href`属性来插入链接的地址——通常称为*URL*（即*统一资源定位符*）——图 6.3 显示了该元素的工作方式。

![图片](img/build-a-website-with-chatgpt-CH06_F03_Mcfedries3.png)

图 6.3 `<a>`标签的语法

如果你想要链接的文件位于你的网站上的不同目录中，你需要在你的提示中包含该目录名：

```py
Provide the HTML code for a link to a web page named index.xhtml in the /faq directory.
```

图 6.4 显示了 ChatGPT 应用输出的结果。以下是 ChatGPT 返回的 HTML 代码：

```py
<a href="/faq/index.xhtml">FAQ</a>
```

![图片](img/build-a-website-with-chatgpt-CH06_F04_McFedries3.png)

图 6.4 ChatGPT 为/faq 目录中的 index.xhtml 页面生成的代码

注意，我在目录名前加了一个斜杠(`/`)，这告诉 AI 指定的目录是从网站根目录开始的。如果你要链接的文件位于当前 HTML 文件所在的目录的子目录中，请在提示中省略斜杠。

对于外部网页，通常最简单的方法是创建一个空链接（即`<a href="">链接文本</a>`），浏览到该页面，复制地址，然后将该地址粘贴到`href`属性值的引号之间。然而，如果页面可以描述——例如，您知道网站的名称，并且可以用几个词独特地描述页面内容——为什么不请您的 AI 助手为您做这项工作呢？以下是一个示例：

```py
Provide the HTML code for a link to the Wikipedia page on rutabagas.
```

图 6.5 显示了 ChatGPT 应用输出的结果。以下是 ChatGPT 返回的 HTML 代码：

```py
<a href="https://en.wikipedia.org/wiki/Rutabaga">Rutabaga</a>
```

![](img/build-a-website-with-chatgpt-CH06_F05_McFedries3.png)

图 6.5 ChatGPT 为维基百科中 rutabagas 页面的链接代码

### 6.2.2 创建导航栏

一个非常常见的网站模式是*导航栏*，它是一组指向网站其他页面（或如果网站很大，则指向网站最重要的页面）的链接。导航栏可以是水平的或垂直的，但最常见的配置是在页眉下方横跨页面的水平条。图 6.6 显示了示例。

![](img/build-a-website-with-chatgpt-CH06_F06_McFedries3.png)

图 6.6 导航栏示例

在 HTML 中，您可以使用`<nav>`和`</nav>`标签创建一个导航栏。在这些标签之间，您添加指向每个网站页面的链接。您可以通过在提示中包含以下指令来要求 ChatGPT 生成一个类似的导航栏：

```py
Create a navigation element that includes five links:
* The text "Home" that links to the file "index.xhtml".
* The text "Blog" that links to the file "blog.xhtml".
* The text "FAQ" that links to the file "faq.xhtml".
* The text "About" that links to the file "about.xhtml".
* The text "Contact" that links to the file "contact.xhtml".
```

根据这个指令，ChatGPT 将生成类似于以下 HTML 代码（这是创建图 6.6 中显示的导航栏的代码）：

```py
<nav>
    <a href="index.xhtml">Home</a>
    <a href="blog.xhtml">Blog</a>
    <a href="faq.xhtml">FAQ</a>
    <a href="about.xhtml">About</a>
    <a href="contact.xhtml">Contact</a>
</nav>
```

您可能会注意到图 6.6 中浏览器渲染列表的两种奇怪之处：

+   列表水平排列，而不是垂直排列。

+   列表项在页面中均匀分布。

浏览器以这种方式渲染导航栏，是因为以下 CSS 代码将一些属性应用于`nav`元素：

```py
nav {
    border-top: 1px solid midnightblue;        ①
    border-bottom: 1px solid midnightblue;     ①
    display: flex;                             ②
    justify-content: space-between;            ③
    margin: 20px 0;                            ④
    padding: 10px 0;                           ④
}
```

① 在`nav`元素上方和下方添加边框

② 将`nav`元素转换为 Flexbox 容器

③ 告诉浏览器均匀分配项目空间

④ 设置`nav`元素的边距和填充

这里需要注意的主要是`display: flex`声明，它将`nav`元素转换为 Flexbox 容器。默认情况下，它水平显示其项目，而不是垂直显示。（您将在第十章中了解更多关于 Flexbox 的内容。）

注意：根据导航栏中元素的数量，该元素可能太宽，无法在小屏幕上良好渲染，尤其是竖屏模式的智能手机屏幕。通常的解决方案是将导航元素转换为图标，当点击或轻触时显示菜单。要了解如何提示 ChatGPT 生成此类菜单的代码，请参阅第十二章。

现在，您已经拥有了创建 ChatGPT 主页提示所需的所有知识。

### 6.2.3 构建主页提示

本章的项目是一个信息网站。在继续展示提示部分之前，请确保您已经具备以下项目：

+   以下之一或全部：页面标志、标题和标语

+   您想要用于页面标题和页面文字的字体名称

+   您想要应用于页面背景和文字的颜色关键词

参考第三章了解这些设计元素以及如何提示 ChatGPT 提供标题、字体和颜色建议。

您现在可以请 ChatGPT 帮助您生成信息网站主页的代码。您的提示应该开始如下：

```py
I want to build a web page for an information website. I don't know how to code, so I need you to provide the code for me.
First, write the HTML code for a web page that includes the following:
```

您随后指定页面的内容，包括以下内容（参见图 6.7）：

+   包含您的网站标题和标语的页眉

+   一个包含链接到其他网站页面（或网站的主要页面）的导航元素

+   一个包含欢迎访问者到网站的引言段落的主体元素

+   一个或多个用于向读者展示引人入胜内容的章节元素

+   包含版权声明的页脚

![](img/build-a-website-with-chatgpt-CH06_F07_McFedries3.png)

图 6.7 信息网站主页的元素

接下来，您要求 ChatGPT 生成您想要页面格式的 CSS：

```py
Second, in a separate file please write the CSS code for the following:
```

您随后指定格式，包括以下内容：

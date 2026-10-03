
```py
@import url('https://fonts.googleapis.com/css2?family=Baskerville:wght@400&family=Raleway:wght@400&display=swap');

body {
    font-size: 20px;
    font-family: 'Baskerville', serif;
    max-width: 960px;
    margin: 0 auto;
}

header {
    display: grid;
    grid-template-columns: auto 1fr;
    background-color: lightblue;
    padding: 24px;
}

header h1 {
    font-size: 64px;
    font-family: 'Raleway', sans-serif;
}

header p {
    font-size: 32px;
    font-family: 'Raleway', sans-serif;
}

nav {
    display: flex;
    justify-content: space-between;
}

a {
    color: midnightblue;
    text-decoration: none;
}

main {
    display: grid;
    grid-template-columns: 2fr 1fr;
    gap: 10px;
}

article h2, aside h3 {
    margin-top: 10px;
}

aside {
    border: 1px solid lightblue;
}

nav, article, aside, footer {
    padding: 10px;
}

h2 {
    font-size: 36px;
    font-family: 'Raleway', sans-serif;
}

h3 {
    font-size: 24px;
    font-family: 'Raleway', sans-serif;
}

footer {
    border-top: 1px solid lightblue;
    margin-top: 10px;
}

@media (max-width: 500px) {
    header {
        grid-template-columns: 1fr;
        text-align: center;
    }

    header img {
        max-width: 150px;
        margin-left: auto;
        margin-right: auto;
        display: block;
    }

    header h1 {
        font-size: 32px;
    }

    header p {
        font-size: 24px;
    }

    main {
        grid-template-columns: 1fr;
    }
}
```

① 从 Google Fonts 导入 Baskerville 和 Raleway 字体

② 样式化文本大小和字体，设置最大宽度，并居中页面

③ 设置标题为两列网格

④ 样式化标题背景颜色和填充

⑤ 样式化网站标题的字体大小和字体

⑥ 样式化网站标语字体大小和字体

⑦ 将导航设置为具有均匀间隔项的 Flexbox 容器

⑧ 设置链接颜色并移除下划线

⑨ 将主元素设置为两列网格

⑩ 在文章和侧边栏标题上方添加边距

⑪ 为侧边栏添加边框样式

⑫ 为导航、文章、侧边栏和页脚元素添加填充

⑬ 设置 `h2` 字体大小和字体

⑭ 设置 `h3` 字体大小和字体

⑮ 为页脚添加顶部边框和边距

⑯ 为宽度小于或等于 500 像素的屏幕设置媒体查询

您可以参考前两个部分中的 HTML 和 CSS 注释，以帮助您定制网页代码，正如我在下一节中描述的那样。

## 12.5 定制文章页面

下面是一些针对 HTML 代码的定制建议：

+ 如果您希望侧边栏在左侧，您需要同时更改 HTML 和 CSS。首先，在 HTML 代码中，将 `aside` 元素移动到 `article` 元素之前：

```py
<main>
    <aside>
        <h3>Related Guides</h3>
        <!-- Related guides go here -->
    </aside>
    <article>
        <h2>Travel Guide to Narnia</h2>
        <!-- Article content goes here -->
    </article>
</main>
```

第二，在 CSS 中，将 `main` 元素的 `grid-template-columns` 值从 `2fr 1fr` 更改为 `1fr 2fr`，如下所示：

```py
main {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: 10px;
}
```

+ 在页眉中，您可以编辑标题和标语。只需确保不要编辑或删除相关的 HTML 标签，`<h1>` 和 `</h1>` 以及 `<p>` 和 `</p>`。

+ 在主要内容区域，您可以编辑文章标题，但不要修改相关的 HTML 标签，`<h2>` 和 `</h2>`。

+ 在 HTML 代码的页脚部分，您可以添加指向您社交媒体账户的链接，正如我在第四章中描述的那样。

现在，这里有一些针对 CSS 代码的定制想法：

+ 对于任何颜色值，您可以将现有颜色更改为不同的颜色关键字。

+ 对于任何字体大小值，您可以更改数字以增加或减少字体大小。只需确保保留 `px` 单位。

+ 对于任何填充或边距值，您可以更改数字以增加或减少填充或边距。在每种情况下，请确保保留 `px` 单位。

+ 为了使您的页面代码更具可访问性，考虑将所有 `px` 测量值转换为 `rem` 测量值。默认情况下，1 `rem` 等于 16 `px`，因此 20 `px` 等于 1.25 `rem`，24 `px` 等于 1.5 `rem`，32 `px` 等于 2 `rem`，48 `px` 等于 3 `rem`，依此类推。`rem` 单位更具可访问性，因为它测量的是相对于浏览器用户在其浏览器设置中定义的默认字体大小的字体大小。

## 摘要

+ 如果写作内容聚焦于单一主题并且可以划分为多个子主题，请使用文章布局。

+ 主要的 HTML 页面布局元素包括 `header`、`nav`、`main`、`article`、`aside`、`footer` 和 `p`。

+ 使用 `article` 元素标记一个完整、自包含的组成，类似于报纸或杂志文章。此元素也可以应用于评论、博客条目、论坛帖子或论文。

+ 使用 `aside` 元素标记包含与页面独特内容间接相关的内容的页面侧边栏区域，例如相关网站页面的链接列表、最新网站新闻、社交媒体源或广告。

+ 使用 `strong` 元素标记重要文本，使用 `b` 元素标记关键词，使用 `em` 元素为文本添加强调，并使用 `i` 元素标记替代文本。

+ 使用 CSS 网格在二维空间中布局页面。

+ 为了获得最佳效果，您的页面提示应尽可能具体，包括颜色、字体大小和标题级别。

+ 将生成的 HTML 保存到 `index.xhtml` 文件，将生成的 CSS 保存到 ChatGPT 在 HTML 代码中建议的文件名，通常是 `styles.css`。

# 13 编写交互式课程目录

本章涵盖

+ 准备 Excel 数据以便在网页上使用

+ 了解 JSON 数据格式

+ 使用 ChatGPT 将 Excel 数据转换为 JSON

+ 使用 JSON 数据使网页交互式

+ 为课程目录页面制作 ChatGPT 提示

+ 检查和自定义 ChatGPT 生成的代码

本书迄今为止看到的这些项目已经产生了有用且相当吸引人的网页。然而，您可能已经注意到一个共同点，那就是您使用 ChatGPT 帮助构建的页面：没错，它们只是静静地在那里。当然，如果页面提供有用、信息丰富或有趣的信息，那么一个不做很多事情的页面并没有什么问题。然而，如果页面以某种方式是交互式的，这真的可以增加页面的吸引力。在这里，“交互式”的意思是读者可以操作页面来更改显示的数据。例如，在一个包含大量数据的页面上，您可能包括允许用户仅显示数据子集或搜索数据的控件。

在本章中，您首先学习如何在无需配置 Web 服务器的情况下将数据放入网页，这是一个令人厌恶的复杂任务，您会庆幸自己可以跳过。特别是，本章向您展示了如何从 Excel 文件中提取数据并将其转换为可以加载到页面上的格式。示例数据是一组大学课程，目标是创建一个允许访客搜索、排序和筛选这些数据的页面。然后，您将所有这些应用到创建一个详细的提示，以便 ChatGPT 生成课程目录网页的代码。

本章提供了 ChatGPT 生成的 HTML、CSS 和 JavaScript 的注释版本，以帮助您理解课程目录的工作原理。您还可以获得一些有用的提示，以自定义代码。

## 13.1 检查本章的项目

正如我在引言中提到的，本章的项目是一个虚构大学的单页课程目录。最终页面将包括以下组件：

+ 包含网站标志和标题的页眉元素

+ 以过滤、排序和搜索目录的控件开始的主体元素

+ 对于每门课程，一个垂直元素——有时称为 *tile*——用于显示课程图片、标题、ID、讲师、系、学期和描述

+ 包含版权声明的页脚元素

图 13.1 展示了使用 ChatGPT 提供的代码创建的一个示例课程目录。示例页面是一系列瓷砖，每个瓷砖都包含一个大学课程的信息，这种布局可以用于其他类型的内容，如产品目录、可用服务列表、客户订单或几乎任何类型的有结构化数据。在这些项目中，共同点是原始的网页数据最初存储在一个 Excel 电子表格文件中，因此你需要知道如何将数据从 Excel 转换为网页浏览器可以理解的形式。

![图片](img/build-a-website-with-chatgpt-CH13_F01_McFedries3.png)

图 13.1 ChatGPT 生成的课程目录

## 13.2 从 Excel 获取数据

当你想要在网页上展示数据时，最常见的问题之一就是数据格式与网页不兼容。这些数据可能存在于文字处理文档中的表格、演示文稿、文本文件中的文本，或者笔记应用中散乱的笔记。在这个项目中，我假设数据存储在一个 Excel 文件中，而准备这些数据是下一节的主题。

### 13.2.1 准备你的 Excel 数据

由于 Excel 对大多数人来说都很熟悉，数据录入相对简单，且工作表的行和列格式与大多数数据所需的行和列格式相匹配，因此 Excel 是满足轻量级数据库需求的一个非常常见应用。要在网页上使用 Excel 数据，你需要将其转换为合适的格式。我很快就会介绍这种转换，但首先，你需要确保你的 Excel 数据已经准备好。在这里，“准备好”意味着 Excel 数据必须是以下特征之一：

+ 数据是一个范围，或者是一个已转换为表格的范围。

+ 如果数据是一个范围（即，不是一个表格），以下条件之一必须成立：

  + 工作表上没有其他数据。

  + 数据位于一个命名范围内。

+ 数据的每一列都有一个独特的标题。

图 13.2 展示了本项目作为示例将使用的 Excel 数据。这些数据是大学课程的集合，并为每个课程存储以下信息：

+ 课程 ID

+ 课程标题

+ 课程描述

+ 课程讲师的姓名

+ 提供该课程的系名

+ 提供该课程的学期

数据位于一个常规的 Excel 范围内；工作表中没有其他数据，并且每一列都有一个独特的标题。

在你学习如何将此类 Excel 数据转换为可用格式之前，你需要了解该格式，这是下一节的主题。

![图片](img/build-a-website-with-chatgpt-CH13_F02_McFedries3.png)

图 13.2 本项目将使用的 Excel 数据

### 13.2.2 了解 JSON 数据格式

您将在本章后面看到，驱动数据驱动的网页的是 JavaScript，它可以抓取文件的内容，处理文件包含的数据，在网页上显示这些数据，并允许您设置控件以执行搜索、筛选和其他数据操作。所有这一切的起点是 JavaScript 读取的文件。JavaScript 可以处理多种文件类型，但对我们来说最容易和最方便的是 JSON（JavaScript 对象表示法）格式。JSON（发音类似于名字 *Jason*）是网页上处理数据最常见的方式之一。

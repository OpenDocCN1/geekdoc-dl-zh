
# HTML 代码详解

```html
<!DOCTYPE html>
<html>
<head>
    <title>Code & Prose</title>
    <link rel="stylesheet" href="styles.css">                   ①
    <link rel="preconnect" href="https://fonts.gstatic.com">    ②
    <link href="https://fonts.googleapis.com/css2
          ?family=  Fira+Sans+Extra+Condensed:wght@700
          &family=Source+Code+Pro&display=swap" 
          rel="stylesheet">                                     ②
    <link rel="stylesheet" 
          href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2
          /css/all.min.css">
</head>
<body>
    <header>                                                    ③
        <img src="logo.png" alt="Code & Prose logo" id="logo">  ④
        <h1>Code & Prose</h1>                                   ⑤
        <p>Diving deep into the narrative side of code</p>      ⑥
    </header>                                                   ③
    <main>
        <section>                                               ⑦
            <h2>Welcome!</h2>
            <p>Welcome to Code & Prose, the only book 
               club in the world that (we think) 
               reads fiction related to web 
               development.</p>
        </section>                                              ⑧
        <section>                                               ⑨
            <h2>What We're Reading</h2>
            <img src="book-cover.png"                           ⑩
                 alt="Book cover"                               ⑩
                 id="book-cover">                               ⑩
            <p><b>Title:</b> The Web Designer<br>               ⑪
            <b>Author:</b> Paul McFedries<br>                   ⑪
            <b>Pages:</b> 1,576<br>                             ⑪
            <b>Summary:</b> At High Falutin High, [etc.]</p>    ⑪  
        </section>                                              ⑨
        <section>                                               ⑫
            <h2>Next Meetup</h2>
            <p><b>Date:</b> August 23<br>                       ⑬
            <b>Time:</b> 6:00pm<br>                             ⑬
            <b>Location:</b> The Coder Cafe<br>                 ⑬
            <b>Questions to ponder:</b> Can Daisy 
               code, or what? Does the book contain 
               too much HTML, or not enough? Why is 
               it so hard for nerds to date?</p>                ⑬
        </section>                                              ⑫
    </main>
    <footer>                                                    ⑭
        <p>Copyright 2023 Code & Prose</p>                      ⑮
        <p>                                                     ⑯
        <a href=https://www.facebook.com/CodeAndProse
        target="_blank">
        <i class="fab fa-facebook-square"></i></a>              ⑯
        <a href=https://www.instagram.com/codeandprose
        target="_blank">
        <i class="fab fa-instagram"></i></a>
        <i class="fab fa-x-twitter"></i></a>                    ⑯
        </p>                                                    ⑯
    </footer>                                                   ⑭
</body>
</html>
```

① 告诉网页浏览器在哪里找到 CSS 代码

② 从 Google Fonts 加载页面字体

③ 页面页眉

④ 页面标志

⑤ 页面标题

⑥ 页面标语

⑦ 页面的第一部分

⑧ 页面的第一部分

⑨ 页面的第二部分

⑩ 书籍封面图片

⑪ 书籍信息

⑫ 页面的第三部分

⑬ 俱乐部聚会信息

⑭ 页面页脚

⑮ 版权声明

⑯ 社交媒体链接

注意：在我的实验中，ChatGPT 偶尔会生成在页面上添加了不寻常字符的代码。如果你看到不寻常的字符，你几乎总是可以通过在 HTML 文件中的`<head>`标签后立即添加代码`<meta charset="utf-8">`来修复这个问题。这个标签告诉浏览器如何处理某些字符，例如花括号引号（“和”）。

在阅读 HTML 代码时，请注意以下几点：

+ 页面的两个图像使用`<img>`标签引用，其中`src`值是图像文件的名称。如果你更改了图像文件的名称，务必更改相应的`src`值。

+ 在书籍信息和聚会信息中，`<br>`标签告诉网络浏览器在下一行开始下一个项目，两行之间没有额外空间。如果您的页面在这两行之间有额外空间，这意味着 ChatGPT 使用了`<p>`（段落）标签而不是`<br>`（换行）标签。请在每行的开头删除`<p>`标签，并将每行末尾的`</p>`标签替换为`<br>`。

+ 在社交媒体链接中，`target="_blank"`代码告诉网络浏览器在新标签页中打开链接。如果要（首选方法）在同一标签页中打开链接，请从每个链接中删除`target="_blank"`代码。

+ 在社交媒体链接中，`class`值引用特定的 Font Awesome 图标以显示为链接文本。例如，`class="fab fa-instagram"`将显示 Instagram 图标。

最后，请注意，HTML 代码中包含以下行：

```html
<link rel="stylesheet" href="styles.css">
```

此标签告诉网络浏览器在哪里找到 CSS 代码，我将在下一节中描述。

## 检查 CSS

ChatGPT 为我书友会页面生成的 CSS 代码如下所示：

```css
body {
    font-family: 'Source Code Pro', monospace;            ①
    color: black;
    max-width: 800px;                                     ②
    margin: auto;                                         ③
}
header {
    background-color: darkorchid;                         ④
    padding: 10px;                                        ⑤
}
header img {
    float: left;                                          ⑥
}
header h1 {
    font-family: 'Fira Sans Extra Condensed', sans-serif; ⑦
    font-size: 48px;                                      ⑧
    color: lightsteelblue;                                ⑧
    text-align: right;    
}
header p {
    font-size: 24px;                                      ⑨
    color: lightsteelblue;                                ⑨
    font-style: italic;                                   ⑨
    text-align: right;                                    ⑨
    clear: right;
}
main {
    font-size: 20px;                                      ⑩
}
h2 {
    font-family: 'Fira Sans Extra Condensed', sans-serif; ⑪
    font-size: 30px;                                      ⑪
    color: darkorchid;                                    ⑪
    margin-top: 15px;                                     ⑪
}
section:nth-child(2) img {
    float: right;                                         ⑫
}
section:nth-child(2) p b,
section:nth-child(3) p b {
    color: mediumseagreen;                                ⑬
}
footer {
    background-color: darkorchid;                         ⑭
    color: lightsteelblue;                                ⑭
    padding: 5px;                                         ⑭
    margin-top: 10px;                                     ⑭
    text-align: center;                                   ⑭
}
footer a {
    margin: 0 10px;                                       ⑮
    color: lightsteelblue;                                ⑮
    text-decoration: none;                                ⑮
}
```

① 将 Source Code Pro 应用于页面文字

② 设置最大页面宽度为 800 px

③ 使页面居中

④ 将页眉背景设置为暗紫色

⑤ 在页眉文字周围添加 10 px 的空间

⑥ 将标志浮动到左侧

⑦ 将 Fira Sans Extra Condensed 字体应用于标题

⑧ 设置标题样式：字体大小 48 px，颜色浅钢蓝色，右对齐

⑨ 设置标语样式：字体大小 24 px，颜色浅钢蓝色，斜体，右对齐

⑩ 将常规页面字体大小设置为 20 px

⑪ 设置二级标题样式：Fira Sans Extra Condensed 字体，字体大小 30 px，颜色暗紫色，顶部边距 15 px

⑫ 将书封浮动到右侧

⑬ 将中等海绿色应用于粗体文字

⑭ 设置页脚样式：背景颜色为暗紫色，文字颜色为浅钢蓝色，内边距 5 px，顶部边距 10 px，文字居中

⑮ 设置页脚链接样式：左右边距 10 px，文字颜色浅钢蓝色，无下划线

如果您愿意，可以使用这些注释来调整您的网页代码，正如我在下一节中描述的那样。

## 自定义页面

如果由于某种原因 ChatGPT 的书友会页面代码不正确，您有两种方法来修复它：

+ 如果页面与您期望的相差甚远，请重新编写提示，开始一个新的聊天会话，并再次尝试。

+ 如果页面接近您想要的效果，请要求 ChatGPT 进行必要的调整。确保您在原始提示的同一会话中提交此请求。

对于第二种情况，如果 ChatGPT 生成的代码确实只需要一些小的调整，请考虑根据我在上一节中提供的注释手动修改代码。由于您不了解网页代码，最好不要尝试进行任何重大更改。然而，这仍然留下了一些方法可以修改代码以获得您想要的页面。

首先，这里有一些对 HTML 代码的定制建议：

+ 在页眉中，您可以编辑标题或标语。只是确保不要编辑或删除相关的 HTML 标签：标题使用 `<h1>` 和 `</h1>`；标语使用 `<p>` 和 `</p>`。

+ 在 HTML 代码的主要部分，您可以在每个二级标题（即 `<h2>` 和 `</h2>` 标签之间的文本）中添加、删除或编辑文本。确保您不要编辑或删除这些标签。

+ 在 HTML 代码的主要部分，您可以在每个段落（即 `<p>` 和 `</p>` 标签之间的文本）中添加、删除或编辑文本。确保您不要编辑或删除这些标签。

+ 在 HTML 代码的主要部分，您可以通过输入 `<section>` 标签后跟 `</section>` 标签来添加一个新部分。在这些标签之间，您可以添加一个标题（一些在 `<h2>` 和 `</h2>` 标签之间的文本）和一个段落（一些在 `<p>` 和 `</p>` 标签之间的文本）。

现在，这里有一些 CSS 代码的定制想法：

+ 如果您想使您的页面具有不同的最大宽度，将 `max-width` 值更改为 `800px` 以外的值。例如，如果您增加字体大小（如我稍后所述），您可能想增加页面宽度；减小字体大小意味着您可以减小页面宽度。尝试不同的宽度（通常在 600 px 的低端和 1,000 px 的高端之间），直到找到适合您页面的宽度。

+ 对于任何颜色值，您可以将现有颜色更改为不同的颜色关键字。请注意，然而，更改单个颜色可能会破坏您的页面配色方案。如果您不喜欢您的页面颜色，请选择一个新的主颜色，然后再次提示 ChatGPT 从该色调创建配色方案。

+ 对于任何字体大小值，您可以通过更改数字来增加或减少字体大小。例如，如果您的文本感觉拥挤且难以阅读，尝试通过像素或两个增加字体大小值。只是确保您保留 px 单位。

+ 对于任何填充或边距值，您可以通过更改数字来增加或减少填充或边距。例如，如果您的页面内容看起来很拥挤，您可以通过增加填充和/或边距来打开空间。同样，如果您的页面项目看起来彼此不相连，尝试减少边距。在每种情况下，请确保保留 px 单位。

+ 要使您的页面代码更易于访问，请考虑将所有 px 测量转换为 rem 测量。默认情况下，1 rem 等于 16 px，因此 20 px 等于 1.25 rem；24 px 等于 1.5 rem；32 px 等于 2 rem；48 px 等于 3 rem；依此类推。rem 单位更易于访问，因为它测量的是相对于浏览器用户在其浏览器设置中定义的默认字体大小的字体大小。

## 摘要

+ 几乎所有网页都以包含至少标志、页面标题和页面标语或副标题的页眉开始。

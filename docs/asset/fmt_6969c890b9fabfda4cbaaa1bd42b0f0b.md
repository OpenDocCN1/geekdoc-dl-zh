
这个声明意味着网络浏览器将首先尝试加载`Roboto Serif`字体。如果由于某种原因无法加载，它将回退到使用通用的`serif`字体。

您接下来将要处理的主要字体组件是字体大小。

### 3.2.3 设置字体大小

*字体大小*是每个字符的相对大小。字体大小通常以像素（缩写为`px`）为单位测量，常规页面文本的默认文本大小是`16`像素（在网页代码中写作`16px`）。

在 CSS 代码中，字体大小是通过`font-size`属性指定的：

```
font-size: *size*;
```

在这里，将`size`替换为您想要的字体大小。例如，许多人发现默认的文本大小`16px`对于舒适的阅读来说有点小，因此通常指定更大的字体大小，如`20px`：

```
font-size: 20px;
```

图 3.3 展示了几个常见的字体大小。

![图片](img/build-a-website-with-chatgpt-CH03_F03_McFedries3.png)

图 3.3 一些常见的字体大小

这里是一个向 ChatGPT 指定页面组件字体大小的示例指令：

```
Style the web page tagline with a font size of 24px.
```

### 3.2.4 与字体样式一起工作

*字体样式*是应用于一个或多个字符或单词的特殊样式。最常见的两种样式是粗体和*斜体*。

对于粗体文本，CSS 使用`font-weight`属性设置为`bold`关键字：

```
font-weight: bold;
```

这里是一个向 ChatGPT 指定使页面组件加粗的示例指令：

```
Style the first paragraph with bold.
```

对于斜体，CSS 使用`font-style`属性设置为`italic`关键字：

```
font-style: italic;
```

这里是一个向 ChatGPT 指定使用斜体样式页面组件的示例指令：

```
Style the web page tagline with italics.
```

注意：您还可以使用 HTML 标签标记关键词、标题和其他特殊文本，用粗体或斜体表示。您将在第十二章学习这些标签是如何工作的。

只需这三个方面的网络排版——字体、字体大小和字体样式——您就可以在很大程度上使您的页面看起来很棒。当您提示 ChatGPT 时，您可以像刚才展示的那样为字体应用单独的指令，或者您可以将所有内容放在一个单独的指令中，如下例所示：

```
Style the web page tagline with the Arial typeface, 24px type size, and italics.
```

如果你在你的项目中不确定使用哪种字体，ChatGPT 可以帮助你，就像我在下一节中展示的那样。

### 3.2.5 从 ChatGPT 获取字体建议

我之前提到的通用字体是不错的，但你是否知道有数百种字体可供选择？这是个好消息，因为这意味着你的网页项目可以通过使用有趣的字体脱颖而出，尤其是通过为常规页面文本和标题使用不同的字体。然而，你不能只是随机选择两种字体。因为每种字体都有特定的风格，很容易选择两种在某些方面不匹配的字体，就像选择不匹配的颜色一样。但你怎么才能不仅选择几款字体，还能确保这些字体搭配得当呢？

ChatGPT 就在这里帮助你。特别是，你可以要求 ChatGPT 从 Google Fonts（[`fonts.google.com`](https://fonts.google.com)）生成建议，这是一个包含 1500 多种免费字体的在线仓库。以下是一个通用的提示，你可以用它让 ChatGPT 建议几对兼容的字体（一个用于标题，一个用于正文）：

```
You are a font aficionado that can generate awesome font combinations for personal home pages. Use the information provided by the user to come up with suggestions that reflect the theme of the personal home page.

My personal home page is related to *X*.

First, using only fonts available at Google Fonts, suggest a *Y* font for the page headings.

Second, using only fonts available at Google Fonts, suggest a compatible *Z* font for the page text.

Third, please do not include Roboto or Open Sans in your suggestions. Be creative and bold in your choices.
```

将`X`替换为你个人主页相关的一个词或短语，将`Y`和`Z`替换为`serif`或`sans serif`。不幸的是，ChatGPT 经常建议 Roboto 和 Open Sans 字体。这些字体无疑是优秀且美丽的，但如果你想要更有趣的字体，确保在你的提示中排除这些常见的字体，就像我那样做。

在图 3.4 中，你可以看到 ChatGPT 为我推荐的字体是 Josefin Sans 和 Roboto Serif（使用 Bing Copilot 在创意模式下生成）。这些是非常好的字体，应该可以很好地搭配在一起。

![图片](img/build-a-website-with-chatgpt-CH03_F04_McFedries3.png)

图 3.4 ChatGPT 的字体建议

如果你使用的是 Bing Copilot，响应可能包括一些推荐的字体示例。如果没有，请点击链接到 Google Fonts（[`fonts.google.com`](https://fonts.google.com)）来检查推荐的字体，以确保你喜欢你所看到的。如果推荐的字体不适合你的设计，请让 ChatGPT 再次尝试：

```
The suggested typefaces don't work for my personal home page design. Please suggest two different typefaces.
```

一旦你找到了你喜欢的两种字体，你不需要做任何事情，只需写下或记住它们的名称。当你提示 ChatGPT 构建你的网页代码时，你会包括字体名称。

### 3.2.6 生成配色方案

默认情况下，网页使用黑色文字和白色背景。这种颜色组合使文字易于阅读，但不会赢得任何设计奖项。你不需要对颜色做出疯狂的选择，但跳出黑色文字在白色背景上的思维定式，是给读者一点视觉享受的简单方法。

在网络上指定颜色有许多方法，但最简单的是使用网络上的 140 个预定义颜色名称（或关键字）。它们从`aliceblue`到`yellow`不等，不仅包括标准颜色如`red`、`green`和`blue`，还包括一些非常不标准的色调，如`lemonchiffon`、`darkorchid`和`wheat`。

我已经将颜色关键词的完整列表放在我的 Web 设计游乐场网站上[wdpg.io/2/colorkeywords](https://webdesignplayground.io/2/tools/css-color-keywords/)。图 3.5 显示了一个部分列表。

![](img/build-a-website-with-chatgpt-CH03_F05_McFedries3.png)

图 3.5 要查看 Web 设计游乐场上的 CSS 颜色关键词的完整列表，请访问[wdpg.io/2/colorkeywords](https://webdesignplayground.io/2/tools/css-color-keywords/)。

在图 3.5 所示的列表中，你只需要关注颜色列和关键词列。你可以安全地忽略 RGB 值列中的奇怪之处。

CSS 定义了两个与颜色相关的属性。第一个属性是`color`，你用它来为某些文本应用颜色，第二个是`background-color`（有时简称为`background`），你用它来为元素背景应用颜色：

```
color: *keyword1*;
background-color: *keyword2*;
```

你将`keyword1`和`keyword2`替换为一个颜色关键词，例如`darkblue`和`lavender`：

```
color: darkblue;
background-color: lavender;
```

警告：当你为你的网页选择颜色时，你需要确保通过选择具有足够对比度的文本和背景颜色来确保文本的可读性。深色文本在浅色背景上或浅色文本在深色背景上是你想要追求的效果。

你的主页不需要复杂的颜色方案，但你可能想要避免使用黑白搭配，寻找更有趣的方案。以下是一个你可以使用的提示，让 ChatGPT 帮助你为你的主页生成颜色方案：

```
You are web designer and know how to create beautiful and compelling color schemes. Use the information provided by the user to come up with suggestions that reflect the theme of the personal home page.

My personal home page is related to *X*.

First, design a color scheme for my personal home page. I want the page to be visually appealing and easy on the eyes. I'm thinking of using *Y* as the dominant hue. Suggest two other colors that would go well with *Y*.

Second, show some examples of the suggested color scheme.

Third, when suggesting colors, please use the standard CSS color keywords, such as aliceblue and papayawhip.
```

将`X`替换为你个人主页相关的一个词或短语，将`Y`替换为你想要用作网站主色调的颜色关键词。我向 ChatGPT 请求了一个以`dodgerblue`为主色调的颜色方案，图 3.6 显示了结果（使用 Bing Copilot 在创意模式下生成）。

![](img/build-a-website-with-chatgpt-CH03_F06_McFedries3.png)

图 3.6 ChatGPT 的颜色方案建议

注意，提示要求 ChatGPT 使用标准的 CSS 颜色关键词来建议颜色。当你要求 ChatGPT 生成你的网页代码时，你将使用这些关键词作为提示的一部分。

你几乎准备好为 ChatGPT 构建主页提示了。你最后的准备工作是理解网页标题的工作方式，这是下一节的主题。

### 3.2.7 理解网页标题

网页*标题*是一个加粗的词或短语，它垂直地从其余文本中突出出来，并作为页面或页面部分的标题。对于大多数网页，只使用三种类型的标题：

+   一个单独的主要标题，它是页面标题

+   有一个或多个二级标题，它们作为每篇主要文章或页面部分的标题

+   在每个二级标题中，有一个或多个三级标题，它们作为子标题

幸运的是，你通常不需要对此过于具体，因为 ChatGPT 几乎总是会自动为你确定标题层次结构。然而，你可能想要控制标题的字体大小以获得你想要的外观。为了给你一个你正在处理的内容的概念，以下是一些关于前三级标题字体大小的说明：

+   *一级标题*——默认字体大小为`32px`。根据标题、长度和想要达到的效果，一级标题（在 HTML 中使用`<h1>`标签指定）可以更大，例如`48px`、`72px`，甚至更大。

+   *二级标题*——默认字体大小为`24px`。然而，二级标题（在 HTML 中使用`<h2>`标签指定）略大一些，例如`28px`或`32px`并不罕见。

+   *三级标题*——默认字体大小约为`18.2px`。由于这个默认大小仅比正常页面文本（`16px`）大一点，你可能更喜欢将三级标题（在 HTML 中使用`<h3>`标签指定）设置为更大，例如`20px`或`24px`。

再次强调，你不需要深入到网页代码的细节中。对于大多数网页提示，你只需要告诉 ChatGPT 每个标题你想要的字体大小即可，假设默认标题大小不适合你的页面设计。

### 3.2.8 编写提示

现在，你已经拥有了所有你需要提示 ChatGPT 为你提供主页网页代码的东西。你的提示应该开始如下：

```
I want to build a personal homepage. I don't know how to code, so I need you to provide the code for me.

First, write the HTML code for a simple web page that includes the following:
```

然后你指定页面内容，包括以下内容（参考图 3.7）：

+   包含你的页面标题和副标题的标题（参考第四章）。

+   一个以引言段落开头的主要部分（可能像是对读者的欢迎信息）。

+   一级或多个二级标题后跟一些文本。例如，标题“我喜欢看的电影”可以后面跟着你最喜欢的电影列表。对于每个条目，你不需要提供完整的文本；几个词或第一句话就足够了。你可以在 ChatGPT 生成代码后稍后再完成文本。

![](img/build-a-website-with-chatgpt-CH03_F07_Mcfedries3.png)

图 3.7 个人主页的各个部分

接下来，你要求 ChatGPT 为你生成你想要页面格式的 CSS：

```
Second, in a separate file please write the CSS code for the following:
```

然后你指定格式，包括以下内容：

+   标题背景颜色（这应该是你的配色方案中的主色）。

+   你想要用于页面标题和副标题的字体大小和颜色（颜色应该是配色方案中的辅助色）。

+   二级标题的字体大小和颜色（颜色应该是配色方案中的主色）。

+   正常页面文本的字体大小。

+   用于标题和正常页面文本的字体。

+   页面的最大宽度。这可以防止文本行过长。对于大多数页面，`800px`的最大长度是合适的。

这是为我主页的示例提示：

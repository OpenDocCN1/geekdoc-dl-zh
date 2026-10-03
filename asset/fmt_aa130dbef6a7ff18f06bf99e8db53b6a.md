
# 使用 ChatGPT 构建网页

## 2.3 复制 ChatGPT 的网页代码

一旦 ChatGPT 生成了您的代码，您的下一步是复制代码。您如何复制生成的代码取决于您是否使用 ChatGPT 应用程序、Bing Copilot 或 Microsoft Edge 中的 Copilot 侧边栏。每个界面都提供了一种复制代码的功能，形式为一个图标或按钮。有关如何在每个界面中复制代码的完整细节，请参阅附录 A。如果您像我一样使用 ChatGPT 应用程序，代码将出现在一个单独的 HTML 代码窗口中，该窗口右上角有一个复制代码按钮，如图 2.5 所示。

![](img/build-a-website-with-chatgpt-CH02_F05_McFedries3.png)

图 2.5 要在 ChatGPT 应用程序中复制生成的代码，请点击代码窗口右上角的“复制代码”。

复制的代码现在存储在您的计算机剪贴板中，这是一个特殊的内存区域，用于存储最近复制的数据。为了避免在剪贴板中覆盖复制的代码，请确保在您的计算机上执行任何其他操作之前（尤其是复制或剪切其他数据）继续下一步。

### 2.3.1 将网页代码保存为 HTML 文件

现在您已经复制了 ChatGPT 生成的网页代码，您的下一步是将复制的代码粘贴到文本文件中，然后将该文档保存为 HTML 文件。在开始之前，使用文件资源管理器（Windows）或 Finder（macOS）创建一个子文件夹来存储所有您的网页项目。例如，您可能想在用户账户的文档文件夹中创建一个名为 `sites` 或 `public_html` 的文件夹。

完成这些操作后，以下是保存复制的 ChatGPT 代码到 HTML 文件的步骤：

1. 打开您的文本编辑器。
2. 开始创建一个新的文本文件。在大多数文本编辑器中，您可以选择文件 > 新建（或者，根据应用程序，您可能需要选择不同的命令，例如新建文件、新建文本文件或新建文档）。您也可以通常按下 `Ctrl-N`（在 Windows 上）或 `Cmd-N`（macOS）。
3. 选择编辑 > 粘贴以将复制的代码粘贴到新的文本文件中。您也可以按 `Ctrl-V`（在 Windows 上）或 `Cmd-V`（macOS）。
4. 选择文件 > 保存。您也可以按 `Ctrl-S`（在 Windows 上）或 `Cmd-S`（macOS）。应用程序显示另存为对话框。
5. 导航到您之前创建的文件夹（命名为 `sites` 或 `public_html` 或任何名称）以存储您的网页项目。
6. 点击新建文件夹按钮，然后输入文件夹名称。您将在下一节中将此文件夹上传到网络，因此您使用的名称应仅包含小写字母、数字、破折号（`-`）和/或下划线（`_`）。不允许有空格。
7. 对于文件名，键入 `index.xhtml`。
8. 点击保存。应用程序保存您的 HTML 文件。图 2.6 显示了保存为 HTML 文件的 Pun Generator 代码。

![图片](img/build-a-website-with-chatgpt-CH02_F06_McFedries3.png)

图 2.6 ChatGPT 生成的代码已保存为 HTML 文件

在图 2.6 的顶部附近，注意我的文本编辑器显示 HTML 文件的路径：

```
paul/Documents/public_html/pun-generator/index.xhtml
```

此路径表示在我的用户账户的文档文件夹中，我创建了一个名为 `public_html` 的子文件夹来存放所有我的网站。使用前面的步骤，我首先导航到 `public_html`，创建了新的 `pun-generator` 子文件夹，然后在该新文件夹中将代码保存为 `index.xhtml`。

您现在可以在网页浏览器中测试您的页面。

## 2.4 在浏览器中测试您的网页

当您的网页代码已保存到计算机上的文件中时，在部署之前快速检查页面总是一个好主意。测试网页的最简单方法是使用您最喜欢的网页浏览器打开 HTML 文件。以下是您需要遵循的步骤：

1. 在您的网页浏览器中，显示打开对话框：
   - Windows 网页浏览器：按 `Ctrl-O`。
   - Mac 网页浏览器：选择文件 > 打开文件或按 `Cmd-O`。
2. 在打开对话框中，导航到上一节中存储您的 HTML 文件的文件夹。
3. 选择 HTML 文件。
4. 点击打开。

网页浏览器打开 HTML 文件并根据 HTML 标签和 CSS 属性显示网页。

从计算机打开网页进行测试运行非常方便，但如果您想在网络上看到您的页面，则需要部署它。

## 2.5 部署您的网页

部署您的页面意味着将 HTML 文件上传到您的网络主机。具体操作取决于主机，因此请查看主机的支持页面以获取具体步骤。以下是在大多数网络主机上遵循的一般步骤：

1. 登录您的网络托管提供商。
2. 导航到上传您的网页文件的页面。
3. 上传您在上一节中创建的子文件夹，包括该文件夹的 `index.xhtml` 文件。

对于这个例子，我将按照以下步骤将我的 Pun Generator 部署到 Cloudflare（尽管请参考附录 B 以获取更具体的说明）：

4. 在 Cloudflare 仪表板的导航侧边栏中，在 Workers & Pages 下点击概览。
5. 点击图 2.7 所示的创建应用程序按钮。（如果您是第一次在 Cloudflare 上部署，屏幕上不会有创建应用程序按钮。在这种情况下，请跳过此步骤。）

![](img/build-a-website-with-chatgpt-CH02_F07_McFedries3.png)

图 2.7 在概览页面上，点击创建应用程序。

6. 点击页面标签。
7. 滚动到直接上传创建部分，然后点击上传资源。
8. 输入您的项目名称，然后如图 2.8 所示点击创建项目。

![](img/build-a-website-with-chatgpt-CH02_F08_McFedries3.png)

图 2.8 输入项目名称，然后点击创建项目。

9. 使用以下方法之一上传您的网站文件夹：
   a) 拖动您的网站文件夹，并将其拖放到上传区域。
   b) 点击从计算机选择，然后点击上传文件夹。在出现的对话框中，导航到项目文件夹，然后点击上传。
10. 如果您的网络浏览器要求您确认操作，请点击上传。
11. 点击部署网站。
12. 点击链接在网页浏览器中查看已部署的网站。图 2.9 显示我的 Pun Generator 已部署到 [`pun-generator.pages.dev`](https://pun-generator.pages.dev)。

![](img/build-a-website-with-chatgpt-CH02_F09_McFedries3.png)

图 2.9 将 Pun Generator 网站部署到 Cloudflare Pages。

就这样：在 ChatGPT 的帮助下创建的网页，只需几个步骤就部署到了网络上。是的，您创建的页面很简单，但本书的其余部分致力于向您展示如何让 ChatGPT 帮助您构建更复杂、更有用的网站。

## 摘要

+ 获取 ChatGPT 帮助构建网页的基本过程是提示-复制-保存-部署周期。
+ 在提示 ChatGPT 时，包括目标、所需数据、页面要执行的操作以及用户启动操作的用户界面。
+ 如果 ChatGPT 没有给您提供您所要求的所有内容，运行第二个提示以请求缺失的信息。
+ 通过点击复制代码图标或按钮来复制生成的代码。
+ 使用您的操作系统文件管理应用程序创建一个文件夹，您将在其中存储所有您的网络项目。
+ 在您的文本编辑器中，将复制的代码粘贴到新的文本文件中，然后以 `index.xhtml` 的名称保存该文件，并将其保存在为项目创建的新子文件夹中。
+ 通过将项目数据上传到您的网络托管提供商来部署网站。

# 3 使用字体、颜色和标题

本章节涵盖

+ 理解字体在网页设计中的作用
+ 为您的页面创建颜色方案
+ 使用标题使页面更容易阅读
+ 提示 ChatGPT 构建个人主页
+ 检查和自定义 ChatGPT 代码

在第二章中，我带你从头开始使用相对简单的 ChatGPT 提示创建了一个功能性的网页。生成的页面运行良好，但外观并不吸引人。那个朴素的页面对我来说是合适的，因为我想要保持简单，但如果你打算在网络上建立某种存在，你肯定希望生成的页面看起来很棒。

在本章中，你将通过检查几个可以大大提高任何网页吸引力和可读性的页面格式选项，迈出第一步。这些选项包括字体、字体大小、颜色和标题。在这里，你将了解为什么这些很重要，以及如何让 ChatGPT 帮助你为你的页面做出这些设计选择。所有这些信息都将被整合到一个详细的提示中，然后你将把这个提示传递给 ChatGPT，以生成个人主页的网页代码，让你拥有一片可以称为自己的网络空间。如果你好奇，本章还解释了 ChatGPT 生成的代码，并展示了几个无需再次提示 ChatGPT 即可自定义代码的方法。

## 3.1 环顾本章的项目

在本章中，你将请求 ChatGPT 帮助你完成的项目是一个简单的个人主页，它可能包含以下部分之一或全部：

+ 标题（可能是你的名字）
+ 副标题（一个总结页面或你自己的标语，供读者参考）
+ 简短的传记
+ 简短的职业描述
+ 你爱好和兴趣的列表
+ 你最喜欢的书籍、电影、电视剧、乐队等的列表

图 3.1 展示了你将在 ChatGPT 的帮助下创建的页面类型示例。

![图片](img/build-a-website-with-chatgpt-CH03_F01_McFedries3.png)

图 3.1 ChatGPT 生成的个人主页

当然，这是你的页面，所以请随意添加任何你希望世人了解的信息。你也可以稍微修改这个页面，将其变成一个在线简历或履历。

在具体提示 ChatGPT 生成个人主页代码之前，你可以使用该模型生成一些设计建议，包括网站标题和副标题、字体和配色方案。你将在构建提示时使用这些建议。

## 3.2 构建个人主页

为了帮助你使用 ChatGPT 构建个人主页，接下来的几节将带你了解页面的每个组成部分，从标题到类型再到颜色。在每种情况下，我都会给你一些背景信息，展示相关的 HTML 和/或 CSS（如果有），然后展示如何请求 ChatGPT 生成你需要的内容。

### 3.2.1 获取网站标题和副标题建议

你个人主页最明显的标题就是你的名字。如果你觉得不够有创意，可以让 ChatGPT 帮忙提出不仅是一个网站标题，还可以是一个副标题或标语，出现在标题下方。

提示 ChatGPT 生成标题和副标题的一个有用方法是结合你从事的工作以及一个或多个爱好或兴趣，看看 ChatGPT 能提出什么建议。以下是一个你可以使用的通用提示：

```
You are a wordsmith that can generate catchy and creative titles and taglines for personal home pages. You use the information provided by the user to come up with suggestions that reflect their skills and interests.

I am *X* and my favorite hobby is *Y*.

First, think of some words or phrases that relate to *X* and *Y*.

Second, try to combine or play with these words or phrases to create catchy or witty titles.

Third, add a tagline that explains or expands on the title.
```

在这个提示中，将 *`X`* 替换为你的工作标题或描述，将 *`Y`* 替换为一个或多个兴趣或爱好。图 3.2 展示了我的结果（使用创意模式中的 Bing Copilot 生成的）。如果你找到一个你喜欢的标题和副标题（它们不必来自同一个建议），请将它们复制到某个地方，以便你可以在提示 ChatGPT 创建主页代码时使用它们。

![](img/build-a-website-with-chatgpt-CH03_F02_McFedries3.png)

图 3.2 提示 ChatGPT 生成页面标题和标语

网页字体是页面文本的样式。这是一个很大的话题，但就我们在这里的目的而言，你可以考虑三个组成部分：字体、字体大小和字体样式。

### 3.2.2 字体样式

*字体* 是任何相关字母、数字和符号集合中常见的独特设计。等一下，我听到你说，那不是 *字体* 吗？两者有什么区别？从实用角度来看，这两个术语是可以互换的。然而，从技术上来说，字体是字体的特定实现，这意味着字体是以特定的尺寸和样式渲染的。Arial 是一种字体；Arial 16 点粗体是一种字体。

你最常遇到的五种字体类别如下：

| *衬线* —*衬线*（与 *sheriff* 发音相似）字体在每个字符的末端包含细小的交叉笔画（称为 *feet*）。这些细微的附加物赋予了字体一种传统、优雅的外观，但在小尺寸的屏幕上显示时可能会丢失。 |
| --- |
| ![](img/build-a-website-with-chatgpt-CH03_UN01_McFedries3.png) |
| *无衬线* —*无衬线* 字体在字符的末端不包含交叉笔画。这些字体通常具有干净、现代的外观，非常适合屏幕文本，尤其是在小尺寸时。 |
| --- |
| ![](img/build-a-website-with-chatgpt-CH03_UN02_McFedries3.png) |
| *等宽* —*等宽* 字体（也称为 *fixed-width* 字体）为每个字符使用相同的空间，因此像 *i* 和 *l* 这样细长的字母占用与像 *m* 和 *w* 这样较宽的字母一样多的空间。 |
| --- |
| ![](img/build-a-website-with-chatgpt-CH03_UN03_McFedries3.png) |
| *手写* —*手写* 字体设计用来模仿手写笔或刷子的书写。 |
| --- |
| ![](img/build-a-website-with-chatgpt-CH03_UN04_McFedries3.png) |
| *幻想* —*幻想* 字体通常具有一些极端元素（例如非常厚）的奇异设计。 |
| --- |
| ![](img/build-a-website-with-chatgpt-CH03_UN05_McFedries3.png) |

在 CSS 代码中，字体是通过 `font-family` 属性指定的：

```
font-family: *typeface*;
```

您将*`typeface`*占位符替换为字体名称。（如果字体名称包含一个或多个空格，您需要将名称用引号括起来。）例如，每个之前的字体类别都有自己的 CSS 关键字，所以以下都是合法的 CSS 声明：

```
font-family: serif;
font-family: sans-serif;
font-family: monospace;
font-family: cursive;
font-family: fantasy;
```

这五个关键字—`serif`、`sans-serif`、`monospace`、`cursive`和`fantasy`—代表了所谓的*通用*字体，这些字体在所有网络浏览器中都是可用的。如果您想在网页的某个组件中使用这些通用字体之一，您可以将适当的字体关键字作为您对 ChatGPT 的指令的一部分：

```
Style the web page tagline with the generic cursive typeface.
```

还要注意，在单个声明中指定多个字体也是可能的，并且网络浏览器将使用用户设备上安装的第一个字体（从左到右阅读）。这一点很重要，因为 ChatGPT 几乎总是会在其生成的 CSS 中指定多个字体。以下是我们将在本章后面部分检查的网页代码的示例：

```
font-family: 'Roboto Serif', serif;
```

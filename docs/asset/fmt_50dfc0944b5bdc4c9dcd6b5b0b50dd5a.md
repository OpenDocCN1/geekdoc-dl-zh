
# 类别分类

可以丰富 `Discovery` 以对文档类型进行分类。

我们无法在本书中包含所有类型的丰富信息。我们将尝试学习如何添加实体提取，因为这是几乎所有自然语言处理任务中最常见的丰富信息。

## 查询 Watson Discovery 集合

同一页面上有一个部分提供了一些示例查询。`Watson Discovery` 允许我们查询集合以获取任何类型的数据。让我们看看如何操作。

点击左侧面板最左边的搜索图标，如图 8.3 所示：

![](img/7adf1d79f7fb52e81d0cc1aff81ef678_197_0.png)

图 8.3：构建查询视图

展开 `Search for documents` 部分。继续输入一个术语（例如银行），以查看它在 `use natural language` 下如何工作，并点击页面底部的 `Run query` 按钮。例如，在图 8.4 中，我输入了 `bank` 并在集合中搜索它：

![](img/7adf1d79f7fb52e81d0cc1aff81ef678_197_1.png)

图 8.4：在集合中搜索 'bank'

搜索结果将出现在右侧，如图 8.5 所示。让我们仔细看看 `Results` 部分。它在页面顶部提供了一个查询 URL。您可以在 Web 应用程序中使用此 URL 来获取结果。然后，它显示结果数量。默认情况下，每次查询的结果数量限制为 10 个。您可以通过展开左下角的更多选项来增加数量，如图 8.6 所示。不要将数量从 10 增加，因为 `Watson News` 仅允许显示 50 个结果：

### 更多选项

#### 文档

要返回的字段

全部 指定

要返回的文档数量

40

默认值：10

在开头跳过的查询结果数量

0

此选项用于分页

排除重复结果 Beta

关闭

图 8.5：增加返回的文档数量

您可以展开每个结果以查看在结果中找到的所有丰富信息。由于您搜索了术语 `bank`，它将为您提供找到该术语的所有片段以及这些片段中相应的丰富信息。

如果您使用 API 进行查询，您可能对结果的 JSON 版本感兴趣，您可以通过点击右窗格中 `Summary` 旁边的 `JSON` 选项卡来获取它，如图 8.6 所示：

![](img/7adf1d79f7fb52e81d0cc1aff81ef678_200_0.png)

图 8.6：搜索结果的 JSON 视图

您可能已经注意到，在查询时，您也可以使用称为 `Discovery Query Language` 的东西来查询您的提取。让我们使用 `Discovery Query Language` 来查看 `Discovery` 为找到术语 `bank` 的所有片段关联了哪些实体。现在，如果您已经感到害怕，那么 `Discovery Query Language` 并不像编程语言！您可能会注意到，在 JSON 响应中，实体列表位于 `enriched_text` 对象下。实际上，此对象存储所有丰富信息（例如概念、类别等）。

![](img/7adf1d79f7fb52e81d0cc1aff81ef678_201_0.png)

图 8.7：实体的 JSON 响应列表

因此，我们感兴趣的是包含术语 `bank` 的所有实体。现在，如果您展开实体数组，您将发现图 8.8 所示格式的数据：

![](img/7adf1d79f7fb52e81d0cc1aff81ef678_202_0.png)

图 8.8：详细实体

提取的第一个实体类型是 `company`，文本是 `Banking Systems Software`，这意味着它提取了一家名为 `Banking Systems Software` 的公司。接下来是一个职位名称 - `Banking Systems Software Industry`。虽然，这听起来可能像是在理解实体类型方面做得非常糟糕，但这是我们稍后将构建自己的识别器的地方。因此，如果我们想提取包含术语 `bank` 的所有实体，那么我们需要找到所有包含单词 `bank` 的 `enriched_text.entities.text`。

我们几乎准备好构建我们的第一个查询了！但在开始之前，我想向您介绍两个运算符：

- `::` 表示等于

- `:` 表示包含

因此，点击 `Use natural language` 选项卡旁边的 `Use the Discovery Query Language` 选项卡。您将看到一个包含 `Field`、`Operator` 和 `Value` 的下拉菜单。在下拉菜单的 `Field` 上方，有一个下拉菜单要求您在 `Select all of the following rules` 或 `Select any of the following rules` 之间进行选择。`all` 和 `any` 对应于多个规则之间的布尔 AND 和 OR 条件。您可以通过点击 `Field` 下拉选项下方的 `Add rule` 或 `Add group of rules` 来添加多个规则。

现在，从 `Field` 下拉菜单中选择 `enriched_text.entities.text`，从 `operator` 下拉选项中选择 `contains`，并在 `value` 字段中键入 `bank`，然后点击 `Run Query`（请参阅图 8.10）。如果向下滚动 JSON 查询结果部分，您可能会看到一些有趣的提取，如图 8.9 所示：

![](img/7adf1d79f7fb52e81d0cc1aff81ef678_203_0.png)

图 8.9：使用 Discovery Query Language 进行查询

`Watson Discovery` 能够将 `Andhra Bank` 识别为公司。

如果您点击 `Use a sample query` 按钮正下方的 `Edit in query language`，您将看到它使用的内部查询是 `enriched_text.entities.text:"bank"`。正如预期的那样，不是吗！

您还可以执行多个查询，如图 8.10 所示：

![](img/7adf1d79f7fb52e81d0cc1aff81ef678_204_0.png)

图 8.10：使用 Discovery Query Language 进行多个查询

在这里，我们搜索包含术语 `bank` 的实体，但也有类型为 `company` 的实体。这将确保它不会返回仅引用了银行术语的片段。正如您从图 8.11 中看到的，它正确地将 `Union Bank of India` 提取为银行和公司。注意，在 `Field` 下拉选项上方选择了 `all`，以确保两个查询字段都满足条件。

如果您点击 `Edit in the query language`，您将看到以下查询：

```
enriched_text.entities.text:"bank",enriched_text.entities.type:"Company"
```

逗号 (`,`) 表示 AND 条件。如果您选择了 `any` 而不是 `all`，那么将使用 `|`（管道）代替逗号来表示 OR 条件。此外，由于我们对第二个查询使用 `is` 而不是 `contains`，它使用运算符 `::` 而不是 `:`。

## 处理新集合

现在我们对 `Discovery` 有了大致的了解，让我们摄取自己的数据。因此，下载 `train pdf`，并通过点击左窗格顶部的 `Manage data` 符号转到主页，如图 8.11 所示：

### 标注

标注是一种手动将数据标记为特定类型以准备训练数据的方法。

回顾一下，我们的任务是识别标题和副标题。因此，我们将标注标题（和副标题）。

点击仪表板右上角的 `Configure data`，你将被带到 `Configure data` 页面。这就是神奇之处发生的地方！

图 8.15：数据配置界面

如你所见，`Watson` 已经为你提供了一个字段列表。你也可以创建自己的字段。对于我们的任务，我认为现有的字段就足够了。我们将使用标题字段进行标记（标注）。

点击放大按钮（放大镜符号）左侧的 `single page view` 按钮（页面符号）。标注将出现在文本上。目前，所有内容都被标注为文本字段。因此，点击 `title` 字段并选择页面 `Build Your Own Chat Bot` 的标题（图 8.16）。完成页面后，点击底部的 `Submit Page` 按钮：

图 8.16：标注文档

一旦你点击 `submit` 页面，你将被带到下一个页面进行标注。在第 2 页，将 `Intents`、`Entities`、`Dialogs` 和 `First Ever Project–The Chat bot` 标注为标题：

图 8.17：标注标题

继续标注所有字段。我已将以下文本标注为标题：

- `Build Your Own Chat Bot`

- `Intents`

- `Entities`

- `Dialogs`

- `First Ever Project-The Chat bot`

- `Create IBM ID`

- `Create Resource`

- `The Use Case`

- `Create your Intents`

- `Create your Entities`

- `Create the Dialogs`

你可能想知道包含数万页的大型文档会发生什么。坐着手动标注所有内容是不可能的。`Watson Discovery` 本身很智能，可以在标注的同时学习。你可能已经遇到过，在你标注的时候，它会在某个时刻预先识别出标题。因此，它在和你一起学习！至于我，`Watson` 从 `Create your Intents` 开始自动识别，无需手动标注。所以，一旦你看到 `Watson` 现在能识别了，你就可以停下来，之后也许可以随机检查几页。

完成后，点击页面右上角的 `Apply changes to collection` 按钮，`Watson` 会提示你再次上传文档。你需要再次上传此文档以及你希望模型处理的任何其他文档。我将再次上传同一个文档。

完成此操作后，如果你查询，将在 JSON 结果中收到一个标题字段以及文本。

现在，让我告诉你一个你可能不太高兴的消息。使用 `Watson Discovery` 标注应用的富化更多是基于数据格式，而不是数据本身。它试图使用文本样式（如字体、大小等）来寻找模式。但一个合适的 NLP 算法应该试图仅根据文本本身来识别或分类项目，独立于文本的格式。

这是因为格式在不同的文档中可能不同，我们的算法不应过于严格。

为了解决这个问题并构建一个合适的 NLP 模型，`Watson` 为你提供了一个专注于仅训练和构建 NLP 机器学习模型的服务——`Watson Knowledge Studio`。`Watson Knowledge Studio` 对于任何数据科学家来说都是一个非常强大的工具，我敦促你亲自尝试一下作为一个练习。

## 结论

在本章中，我们向你介绍了一个新的机器学习算法主题，即自然语言处理（NLP）。我们了解了从零开始处理 NLP 问题的基本构件。我们理解 NLP 问题需要将原始文档形式的数据转换为结构化数据，以供机器学习算法使用，以及其各种预处理和数据准备要求，包括将原始数据转换为数值特征列的嵌入机制。

然后，我们了解了 `Watson` 为解决 NLP 问题提供的工具，即 `Watson Discovery`。我们学习了如何使用此工具摄取数据以创建集合并处理它以构建查询。最后，我们还增加了一个额外的步骤，通过标注文档来修改训练过程。

现在我们已经了解了如何处理不同类型的结构化和非结构化机器学习问题，我们也必须考虑将它们产品化，因为最终，行业会要求你交付结果并将其移植到客户领域和基础设施中。我们将在接下来的章节中重点关注这个后处理步骤。

# 第 9 章 部署及其他

我希望你现在相当有信心承担一个项目了。我们使用了 `Watson` 认知服务，如 `Watson Assistant` 来构建一个出色的聊天机器人，以及 `Watson Discovery` 来执行自然语言处理任务，例如从文档中提取关键词。但在现实场景中，我们需要一个地方来将这些部署为应用程序（很可能是一个 Web 应用程序）。

因此，在离开舞台之前，我想分享一些重要的部署概念。这些将包括使用你所学的 `Watson` 服务部署端到端项目的一些方法，以及一些在项目中不可或缺的有用服务。你可以将这些服务视为实用程序。它们易于使用和设置，也是任何 AI 应用程序中必不可少的特性。

但在我们开始之前，我想让你知道，这本书不是教你 Web 开发的，也不是教你成为机器学习专家的。这本书是关于利用 IBM Watson 认知工具的力量，结合你可能已经具备的机器学习和 Web 开发技能，将其投入生产。机器学习和 Web 开发是完全不同的学科，仅关于这些主题就有成千上万的书籍。我强烈建议你在读完这本书之后，继续磨练你的 Web 开发和机器学习技能，然后回来增强你在这里构建的所有解决方案。

那么，事不宜迟，让我带你逐一了解这些主题，没有特定顺序。本章将同时教你很多东西，所以慢慢来！

### 结构

- 构建一个 Python 服务器

- 将您的 Web 应用部署到 IBM Cloud

- IBM Watson 语音音调分析器

- IBM Watson 语音合成服务

### 目标

- 学习如何使用 Python 构建一个小型服务器。我们将使用此 Python 服务器来连接并与 IBM Watson 认知服务协同工作。

- 学习如何将 Web 应用部署到类似于生产环境的 IBM Cloud 中。

- 亲身体验其他 Watson 认知工具，即 IBM Watson 语音音调分析器和 IBM Watson 语音合成服务。

## 构建 Python 服务器

当今世界是云的世界。没有互联网的一天几乎相当于地球停止自转，会造成灾难。在本节中，我们将使用 Python 创建一个非常小且通用的 Web 应用程序。正如我已经提到的，我们在这里不是在学习 Web 开发。我假设您对当今任何 Web 应用程序都遵循的客户端-服务器架构有一些基本了解。我也假设您对 HTML 标签和 HTTP 请求方法有基本了解。

任何 Web 应用程序都有两个部分 - 前端和后端。前端通常使用 HTML、CSS 和 JavaScript 构建，为最终用户提供与 Web 应用程序交互的界面。用户交互被发送到应用程序的后端，后端处理交互并将响应发送回前端供用户查看。

使用 JavaScript 创建与用户交互的脚本相当繁琐。为了减少这种工作量，有许多可用的框架，如 Angular、React、Vue 等。我建议您学习其中任何一种框架以使您的生活更轻松。但在这里，我们将使用简单的 HTML。

我们将使用 Python 作为后端。Watson 服务在多种编程语言（Python 是其中之一）中都有 SDK。您也可以使用任何其他编程语言来编写您的后端脚本，例如 Node.js、Java 等。Watson 为许多这样的语言提供了 SDK。如果您没有找到您喜欢的语言的 SDK，您会找到一个 cURL API，可用于开发您自己的 SDK。

让我们从后端代码开始，构建我们的第一个 Python 服务器。Python 服务器是一个程序，它将监听一个端口，接收任何 HTTP 请求，处理它们并发送响应。现在，我们将使用一个名为 Flask 的 Python 模块来准备我们的服务器。Flask 具有启动服务器、监听任何类型的 HTTP 请求和发送响应的所有功能。

在开始之前，您需要在命令行中使用我们最喜欢的 pip 命令安装 Flask：

```
pip install flask
```

安装完成后，打开您喜欢的 Python 编辑器并创建一个 Python 文件。这将是驱动服务器的主要文件，所有的请求和响应配置都将在此文件中。我将此文件命名为 `flaskTemplate.py`。

我们将首先导入 flask 和另外两个类。

```
import flask
from flask import request, render_template
```

现在，我们将初始化 flask 并设置一个静态 URL 路径。静态 URL 路径是您将放置所有要呈现的静态文件（如您的 CSS、图像等）的位置。

```
app = flask.Flask(__name__, static_url_path='/static')
```

现在，我们准备好编码我们的第一个请求和响应。我们将接收一个对根 (`/`) 页面的简单 GET 请求，并渲染一些 HTML。现在，HTML 可以用两种方式渲染。您可以直接在 Python 中将 HTML 代码编写为字符串，或者您可以渲染一个 HTML 文件。首选渲染 HTML 文件，因为您的 HTML 可能不限于几行，可能跨越数百行。我们将这样做。除此之外，我们还将有一些动态值需要从 Python 代码中填充。我们将有一个 Python 变量，其值将在 HTML 渲染中填充。

基本的 HTML 代码如下所示：

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Home</title>
</head>
<body>
    <h1>Title</h1>
...
</body>
</html>
```

我们需要将一个字符串变量的值作为标题插入到 `h1` 标签中。让我们考虑变量名为 `titleStr`。为此，我们需要将标题行更改为如下所示：

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Home</title>
</head>
<body>
    <h1>{{titleStr}}</h1>
</body>
</html>
```

这将用变量 `titleStr` 的值替换 `{{titleStr}}`。因此，我们将创建一个名为 `index.html` 的 HTML 文件，并将其放入一个名为 `template` 的文件夹中。当被要求时，Flask 将渲染此文件夹中的所有文件。

回到我们的 Python 文件 `flaskTemplate.py`，我们现在将在对根 (`/`) 的 GET 请求上呈现带有动态内容的 `index.html` 文件。以下代码完成此操作：


# GPT 与 ChatGPT 简介

GPT 代表*生成*（它被设计用来生成文本）、*预训练*（它接触了大量文本以学习语言模式和结构）和*转换器*（它分析请求，以给予最重要的组件更高的优先级）。

ChatGPT 是一个应用程序，它通过 OpenAI 应用程序在[`chat.openai.com`](https://chat.openai.com)、通过 Bing Copilot 在[`bing.com`](https://bing.com)（选择 Copilot 选项卡）或通过 Microsoft Copilot 在[`copilot.microsoft.com`](https://copilot.microsoft.com)上，通过 GPT 实现对话访问。

GPT 在大量编程代码上进行了训练，包括用于构建网页的代码：HTML、CSS 和 JavaScript。这种训练使 ChatGPT 能够根据简单的英语指令生成网页代码。

ChatGPT 最好用于创建不需要或依赖于存储在服务器上的数据的静态网页。

ChatGPT 帮助您通过基本的提示-复制-保存-部署周期创建网页，其中*提示*是告诉 ChatGPT 您想要哪种类型页面的指令，*复制*意味着复制 ChatGPT 生成的代码并将其粘贴到文件中，*保存*意味着将代码保存为 HTML 文件，而*部署*意味着将 HTML 文件上传到网络托管提供商。

为了获得最佳效果，您通常需要调整您的提示以使网页的结构和内容恰到好处，并且通常需要修改您的提示以修复页面问题。

# 2 创建和部署您的第一个网页

本章涵盖

+   理解创建和部署网页的过程
+   使用 ChatGPT 提示生成完整的网页
+   复制生成的网页代码
+   将代码保存到 HTML 文件
+   将您的网页文件放到网上

您可能觉得这听起来太好了而不真实，您可以让 ChatGPT 帮助您创建一个完全功能性的网站，而无需学习任何网络开发代码。如果您仍然怀疑，我理解您：即使您对 ChatGPT 如何工作有一些了解，整个项目仍然带有不可否认的魔力。毕竟，您不是要求 ChatGPT 告诉您一个敲门笑话或写一首赞美芜菁营养价值的俳句。不，我们谈论的是构建一个真正有用的网页所需的所有代码。这在任何标准下都是一个复杂的要求，所以您剩余的怀疑是完全有理由的。

在本章中，我的目标是向您展示在 ChatGPT 的帮助下创建网页是可能的。我不会通过探索更多的 ChatGPT 理论来做这件事。不，那已经足够了。相反，我会带您通过一个完整的例子，其中我会说服 ChatGPT 创建一个功能网页的代码，到本章结束时，这个网页将在网上有自己的家。为了在一个章节中完成这项工作，网页将不可避免地非常简单，但它会工作，甚至还会提供一些乐趣（取决于您对双关语的品味）。

## 2.1 理解过程

为了创建本章的功能性网页，我将使用我在第一章中介绍过的提示-复制-保存-部署循环（参考图 2.1）：

1.  提示 ChatGPT 生成网页代码。
2.  复制生成的代码。
3.  将代码粘贴到文本编辑器中，然后保存为 HTML 文件。
4.  将 HTML 文件部署到网站托管服务上。

![](img/build-a-website-with-chatgpt-CH02_F01_Mcfedries3.png)

图 2.1 本章中将要使用的提示-复制-保存-部署循环

本章剩余部分的内容将扩展到每个这些步骤。

## 2.2 提示 ChatGPT 生成你的网页代码

要开始，你首先需要将 ChatGPT 显示在屏幕上。你有以下选择：

+   如果你没有 OpenAI 账户，请访问[`chat.openai.com`](https://chat.openai.com)使用 GPT-3.5 作为模型。
+   如果你拥有 OpenAI 账户但没有 ChatGPT Plus 订阅，请访问[`chat.openai.com`](https://chat.openai.com)使用 GPT-3.5 作为模型。
+   如果你拥有 ChatGPT Plus 订阅，请访问[`chat.openai.com`](https://chat.openai.com)并点击 GPT-4 按钮。
+   如果你更喜欢使用 Bing Copilot，请访问[`bing.com`](https://bing.com)，点击 Copilot，然后点击精确对话风格。
+   如果你拥有 Microsoft 账户，请访问[`copilot.microsoft.com`](https://copilot.microsoft.com)并点击精确对话风格。

对于我的提示，我使用了带有 GPT-4 作为模型的 ChatGPT 应用，如图 2.2 所示。

![](img/build-a-website-with-chatgpt-CH02_F02_McFedries3.png)

图 2.2 选择 GPT-4 作为语言模型的 ChatGPT 应用

现在你已经让 ChatGPT 等待执行你的命令，下一步是向模型提供一个提示以生成一些网页代码。在本章中，我想强调的一点是，可以通过单个提示让 ChatGPT 输出功能网页的代码。为了达到这个目标，我们必须极大地简化事情，因此这不能是一个复杂的多功能页面，带有大量的功能。

然而，它也不必是一个最基础的“Hello World！”页面。一般来说，如果你有一个简单的页面想法，只需让 ChatGPT 生成页面的代码，并包括你想要的内容描述。这个描述将根据想法而变化，但你可能希望包括以下内容之一：

+   *目标*——你希望 ChatGPT 生成的（在这种情况下，是一个网页）
+   *数据*——你希望 ChatGPT 使用的数据（如果有的话）
+   *行动*——你希望网页执行的操作，通常是通用的或与指定的数据相关
+   *界面*——你希望用户如何启动操作或与页面交互

这是我想创建的网页的提示（参考图 2.3）：

```py
Create web page code that stores 50 puns and displays a random pun each time the user clicks a button.
```

![](img/build-a-website-with-chatgpt-CH02_F03_McFedries3.png)

图 2.3 准备发送提示的 ChatGPT 应用

这个提示如何符合目标-数据-行动-界面模式：

+   `创建网页代码`——这个提示部分告诉 ChatGPT 生成整个网页的代码。
+   `存储 50 个双关语`——告诉 ChatGPT 创建 50 个双关语作为页面数据。
+   `并显示一个随机双关语`——告诉 ChatGPT 从数据中随机选择一个双关语。
+   `每次用户点击按钮`——告诉 ChatGPT 提供一个按钮，当点击时，显示另一个随机双关语。

将提示输入到 ChatGPT 文本框中，点击发送消息图标，等待结果。

### 2.2.1 检查结果

以下代码显示了从 ChatGPT 收到的第一个响应（ChatGPT 为你生成的代码可能不同）：

```py
<!DOCTYPE html>
<html>
<head>
    <title>Pun Generator</title>                                                    ①   
    <style>
        body {                                                                      ②
            font-family: Arial, sans-serif;                                         ②
        }                                                                           ②
        #displayPun {                                                               ③
            font-size: 24px;                                                        ③
            margin-top: 20px;                                                       ③
        }                                                                           ③
    </style>
</head>
<body>
    <h1>Welcome to Pun Generator!</h1>                                              ④

    <button id="generatePun">Generate Pun</button>                                  ⑤

    <p id="displayPun"></p>                                                         ⑥
    <script>
        var puns = [                                                                ⑦
            "Time flies like an arrow; fruit flies like a banana.",                 ⑦
            "I used to be a baker because I kneaded dough.",                        ⑦
            "I used to play piano by ear, but now I use my hands.",                 ⑦
            // Add the rest of the 50 puns here...                                  ⑦
        ];    
        document.getElementById("generatePun").
addEventListener("click", function() {                                              ⑧
            var randomPunIndex = Math.floor(Math.random() * puns.length);           ⑧
            document.getElementById("displayPun").innerText = puns[randomPunIndex]; ⑧
        });                                                                         ⑧
    </script>
</body>
</html>
```

① 页面标题
② 将 Arial 字体应用于页面
③ 以 24 像素的字体显示每个双关语，顶部有 20 像素的边距
④ 页面的主要标题
⑤ 用户点击以获取新随机双关语的按钮
⑥ 页面中每个随机双关语出现的部分
⑦ （部分）页面数据，这是一个双关语的集合
⑧ 从数据中提取随机双关语的 JavaScript 代码

这里有三点需要注意：

+   尽管这是一个简单的页面，但代码本身相当复杂，所以如果你觉得它像一门外语一样，请不要担心。你不需要知道代码是如何工作的，只需知道它确实可以工作（考虑到我在这份清单中的第三点）。
+   记住，ChatGPT 是非确定性的，这意味着即使你使用相同的提示，它也不会每次都生成相同的代码。因此，如果你在 ChatGPT 中运行我的提示，你很可能得到与列表 2.1 中看到的不同代码。
+   与创建 50 个双关语不同，ChatGPT 只创建了三个双关语，然后推卸责任：

    ```py
    // Add the rest of the 50 puns here...
    ```

这种情况并不总是发生，但你应该知道这是 ChatGPT 非常常见的做法。幸运的是，这并不意味着你陷入了困境。我通过一个简单的提示让 ChatGPT 完成了它的任务：

```py
Can you fill in the rest of the puns for me?
```

ChatGPT 使用完整的双关语集重新生成了代码（尽管我确实在 ChatGPT 卡住时点击了继续生成按钮——参见图 2.4——一次）。这是一大批数据，所以完整的代码出现需要几分钟。

![](img/build-a-website-with-chatgpt-CH02_F04_McFedries3.png)

图 2.4 如果 ChatGPT 卡住了，你可能需要点击继续生成以使其恢复。

#### 理解和自定义代码（可选）

如果你想要理解和/或自定义 ChatGPT 生成的代码（这完全是可选的），以下是一些注意事项：

+   HTML 由称为*标签*的项目集合组成，用于指定页面对象，如段落、标题、项目符号列表和链接。大多数 HTML 标签都是围绕尖括号（`<`和`>`）的字母代码。例如，你用`<p>`标签指定段落的开始，用`</p>`标签指定段落的结束。作为另一个例子，上一节中 ChatGPT 生成的 HTML 代码包括以下行：

    ```py
    <h1>Welcome to Pun Generator!</h1>
    ```

    `<h1>` 和 `</h1>` 标签标记了一级标题（参考第三章了解更多关于标题的信息），因此在这种情况下，文本“欢迎来到双关语生成器！”以这样的标题形式出现在页面上。

+   CSS 由一组称为 *属性* 的项目组成，用于指定应用于页面对象的样式。例如，`font-size` 属性决定了指定对象的文本大小，因此要设置大小为 `24px`（24 像素），你使用以下 CSS 声明：

    ```py
    font-size: 24px;
    ```

    注意属性名后面的冒号（`:`）和结尾的分号（`;`）。CSS 声明被分组到 *规则* 中，这些规则包括应用声明的对象以及用大括号（`{` 和 `}`）包围的声明，如下面从之前显示的 ChatGPT 生成的代码中的例子所示：

    ```py
    #displayPun {
        font-size: 24px;
        margin-top: 20px;
    }    
    ```

    在这个例子中，`#displayPun` 是对 HTML 代码中以下元素的引用：

    ```py
    <p id="displayPun"></p>
    ```

+   `<title>` 和 `</title>` 标签之间的文本是浏览器标签中显示的页面标题。你可以自由编辑这个文本（但不要乱动这些标签）。
+   你可以通过修改 `font-size` 值来更改双关语文本的大小。无论你使用什么值，只需确保后面跟着 `px`（像素）。
+   `<h1>` 和 `</h1>` 标签之间的文本是主页标题。你可以编辑这个文本（但不要触摸这些标签）。
+   用户点击的按钮由 `<button>` 标签指定。该标签和 `</button>` 标签之间的文本就是按钮上显示的文本。如果你愿意，可以编辑这个文本。
+   ChatGPT 将页面数据存储在一个特殊的数据对象中，称为 *数组*。在这种情况下，数组中的每个项目都是文本（具体来说，是一个双关语），由双引号（`""`）包围，后面跟着一个逗号。根据需要，你可以编辑、添加或删除数组项目；只需确保完成时，每个数组项目都由双引号包围，后面跟着一个逗号。另外，不要删除开始和结束数组的方括号（`[` 和 `]`）。

在进行下一步之前，我将花一点时间给你提供一些针对简单单页网站的其它提示建议。

### 2.2.2 检查一些针对单页网站的其它提示

如果你正在跟随并想使用 ChatGPT 的帮助创建自己的单页网站，你可以使用上一节中的我的提示，或者如果你有一个一直想尝试的想法，你可以使用自己的提示。如果你不确定该做什么，这里有一些建议：

注意：ChatGPT 对你提出的问题以及在同一聊天会话中之前生成的内容有一种“记忆”。在尝试以下任何提示之前，请确保开始一个新的聊天，以免 ChatGPT 的结果受到会话早期内容的影响。

+   “创建显示 *Y*（*X* 事物清单，其中 *X* 是一个形容词，例如 *fun* 或 *interesting*，*Y* 是一个城市或地区的名称）”的网页代码。例如：

    ```py
    Create web page code that displays a list of ten entertaining things to do in Miami’s South Beach area.
    ```

+   “生成一个网页代码，提供制作 *X* 的食谱”（其中 *X* 是一道晚餐、甜点或其他可以从头开始烹饪的菜肴）。示例：

    ```py
    Generate the code for a web page that provides a recipe for making panna cotta.
    ```

+   “提供网页代码，列出完成 *X* 所需的步骤”（其中 *X* 是一个项目、维修工作、维护工作或其他任务）。示例：

    ```py
    Provide web page code that lists the steps required to replace a bathroom faucet.
    ```

+   “创建网页代码，解释 *X* 的工作原理”（其中 *X* 是一台机器、小工具、科学原理，或者实际上几乎可以是任何东西）。示例：

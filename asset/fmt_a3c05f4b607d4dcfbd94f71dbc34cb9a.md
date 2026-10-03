
# 7.2.4 让 ChatGPT 用你的风格写作

ChatGPT 生成写作的一个难以实现的目标是让模型输出的散文听起来像你。当然，ChatGPT 可以轻松（并且，经常是幽默地）生成像詹姆斯·乔伊斯、艾米莉·狄金森和苏斯博士这样的著名作家的风格散文。这是因为 ChatGPT（几乎肯定）是在这些作者的大量写作样本上进行了训练。然而，ChatGPT 可能对你如何写作一无所知。

然而，这不是问题，因为你可以“训练”ChatGPT 模仿你的写作风格。如何做到？通过给 ChatGPT 提供你写作的几个样本，要求它分析这些样本的语气和风格，然后要求它用相同的语气写一些新的内容。

这是提示：

```py
You are an experienced ghostwriter. Given several examples of an author's writing, you are skilled at detecting the tone and style of the writing and emulating that writer's voice to generate new writing. 

Below are several writing samples, with each sample between sets of triple quotation marks.

Examine the samples to determine the writer's unique voice.

Emulate the writer's voice to generate *X*.

"""
*Writing sample #1*
"""

"""
*Writing sample #2*
"""

"""
*Writing sample #3*
"""

"""
*Writing sample #4*
"""

"""
*Writing sample #5*
"""
```

将每个“*写作样本 #n*”实例替换为您自己的写作样本。

注意：理想情况下，您的写作样本应使用您想要用于您想要创建的写作的风格和语气。

您不必包括所有五个样本。您可以使用两个或三个，甚至一个单独的长样本，但请记住，您提供的文本越多，ChatGPT 提供的分析就越准确，提示就越成功。

提示：如果您有一位您钦佩并希望在一定程度上模仿的作者，请将其包含在提示中。例如，要请 ChatGPT 包含 Eudora Welty 的风格和语气的一小部分，请将以下内容添加到提示中：“请也包含大约 10%的 Eudora Welty 的语气和风格”。

在提示中，将*X*替换为您想要 ChatGPT 生成的写作的简要描述。以下是一个示例：

```py
You are an experienced ghostwriter. Given several examples of an author's writing, you are skilled at detecting the tone and style of the writing and emulating that writer's voice to generate new writing. 

Below are several writing samples, with each sample between sets of triple quotation marks.

Examine the samples to determine the writer's unique voice.

Emulate the writer's voice to generate a satirical news story based on the multiple pronunciations of the letters "ough".

"""
Researchers from Aalborg University announced today that they have finally discovered the long sought-after Soup-Nuts Continuum. Scientists around the world have been searching for this elusive item ever since Albert Einstein's mother-in-law proposed its existence in 1922\. "Today is an incredible day for the physics community and for humanity as a whole," said senior researcher Lars Grüntwerk. "Today, for the first time in history, we are on the verge of knowing everything from soup to, well, you know, nuts."
"""

"""
SCHECHENECTADY, NY--After a long and tempestuous marriage, the two senses of the word "oversight" have petitioned for a divorce. Citing irreconcilable differences, the "responsible" sense of the word ("Watchful care or management") and the "irresponsible" sense ("An omission or error") have separated. "It just got to be too much after a while," said responsible oversight. "The other oversight can't be trusted with even the smallest task. It's 'Oops!' this and 'Sorry!' that. I believe in being careful and in making sure that things get done right, so I just can't stand to live with such neglect."
"""

"""
AIEA, Hawaii--Former United Nations Secretary General Boutros-Boutros Ghali and current United Nations Undersecretary for Alphabet Mobilization Yada-Yada Yada announced today the formation of the United Nations International Vowel Assistance Committee. UNIVAC's mandate is "to help the vowel-deprived wherever they may live and to fund vowel relief efforts in the hardest hit areas." "We have a good stockpile of a's, e's, and o's," said Ng Ng, UNIVAC's Letter Distribution Officer. "We hope to have an adequate supply of i's and u's over the next six months. In the meantime, we can use our extra y's in a pinch."
"""

"""
KALAMAZOO, Michigan--A group of disgruntled grammarians calling themselves "Mad, We Are, As Hell" has filed a number of civil lawsuits over the past few weeks. The targets of these suits are writers, raconteurs, and professional man-in-the-street interviewees who, they claim, are inveterate violators of the rules of grammar. The group's spokesperson, Millicent Peevish, Head Shusher at the Kalamazoo District Library, said the grammarians could no longer sit back and allow "the splitting of blameless infinitives and the ending of sentences with evil, evil prepositions." A previous campaign -- called Shock and Appalled -- that focused on writing testy letters to the editors of various local publications, had no discernible effect.
"""

"""
In a scathing report released today, communications experts have declared that the instant messages teenagers exchange with each other are in reality nothing but gibberish. U.S. Chatmaster General Todd Dood, with technical help from the National Security Agency, examined thousands of instant messages. It has long been thought that teen instant messages contained abbreviations (such as LOL for "laughing out loud" and MAIBARP for "my acne is becoming a real problem"), short forms (such as L8R for "later" and R2D2 for "R2D2"), and slang (such as whassup for "what's up" and yo for "Hello, I am pleased to meet your acquaintance. Do you wish to have a conversation?").
"""
```

图 7.6 显示了基于我的写作样本，GPT-4（创意模式下的 Copilot）生成的故事。

![](img/build-a-website-with-chatgpt-CH07_F06_McFedries3.png)

图 7.6 Creative 模式下的 Copilot 生成的故事

这是一次相当不错的尝试：它符合写作样本的语气和风格，它是一个相当不错的创意，并且有一些真正的幽默。然而，它远非完美：

+ 它包含一些错误，例如将“匹兹堡”作为一个使用“ough”字母的单词的例子。
+ 一些写作比较笨拙，需要大量重写才能达到标准。
+ 在这样的讽刺作品中使用真实姓名（如索尼亚·索托马约尔大法官）是一个糟糕的选择。更好的做法是使用基于“ough”字母的虚构名字。

这些问题在 AI 生成的写作中很常见，因此您应该始终仔细校对 ChatGPT 创建的任何内容，并准备好进行大量的重写。

## 7.2.5 重写后文本

在您写了一些文本之后，您可能会想知道您的散文是否可以通过某种方式改进，使其更有趣、更简洁、更冗长、更容易理解、更学术化等等。幸运的是，只要您的文本是在线的，或者以您能够将其加载到网页浏览器中的形式（例如 HTML 文件、文本文件或 PDF 文件），ChatGPT——特别是 Microsoft Copilot 应用——都愿意提供帮助。以下是方法：

1. 在 Microsoft Edge 浏览器中打开 Copilot 侧边栏。
2. 导航到包含您想要重写的文本的页面或打开该文件。
3. 选择您想要重写的文本。
4. 在侧边栏中，您会看到消息“将选定的或复制的文本发送到聊天？”，如图 7.7 所示。

![](img/build-a-website-with-chatgpt-CH07_F07_McFedries3.png)

图 7.7 在当前页面中选择一些文本，Copilot 会询问您是否想将其发送到 AI。

5. 点击发送。Copilot 询问您想对文本做什么。
6. 输入您的指令。以下是一些示例：

— 使其更有趣
— 使其更简洁
— 使其更容易理解
— 使其更具学术性
— 为 10 岁孩子重写

7. 按下 Enter 或 Return 键。Copilot 将根据你在步骤 6 中提供的说明修改选定的文本。

图 7.8 展示了当我要求 Copilot 将图 7.7 中选定的文本重写为 10 岁孩子能理解的形式时的结果。

![图片](img/build-a-website-with-chatgpt-CH07_F08_McFedries3.png)

图 7.8 图 7.7 中选定的文本，为 10 岁孩子重写

你可能已经注意到了我到目前为止生成的所有写作样本。没错：没有 HTML 标签！这些标签很重要，所以你将在下一节中学习如何在 ChatGPT 生成的写作中包含它们。

## 7.2.6 不要忘记 HTML 标签

无论你与 ChatGPT 合作创作什么内容，最终文本都会存在于一个网页中。这意味着文本需要用适当的 HTML 标签进行结构化，尤其是文本标题和段落。为了让 ChatGPT 为你完成这项工作，请在你的写作提示末尾添加以下内容：

```py
Please add HTML tags to the text, but don't generate the code for an entire web page.
```

当你的网站文本准备发布时，是时候让 ChatGPT 帮助你构建主页了。你将在下一节中学习如何操作。

# 7.3 构建主页

因为这个项目是一个多页网站，最好分阶段构建网站组件。基本流程如下总结：

1. 提示 ChatGPT 生成网站主页的 HTML 代码。
2. 提示 ChatGPT 生成网站样式的 CSS 代码。请注意，最好将这两个步骤合并为一个提示。
3. 对于你的其他网站页面，提示 ChatGPT 生成该页面的 HTML 代码。特别是，其他网站页面的提示应包括以下内容：
   + 使用与步骤 2 生成的 CSS 相同的 CSS 文件
   + 指示不要生成任何额外的样式，尤其是内联样式（即直接插入 HTML 标签中的 CSS 代码）

在你开始所有这些之前，花一分钟熟悉本章中介绍的新网页技术。

## 7.3.1 与英雄图片合作

本章中你唯一需要了解的新网页技术是*英雄图片*：当你首次访问页面时，占据整个浏览器窗口宽度（通常也是整个高度）的引人注目照片或插图。图 7.9 展示了包含英雄图片的示例网页。

![面包特写，自动生成的描述](img/build-a-website-with-chatgpt-CH07_F09_McFedries3.png)

图 7.9 带有英雄图片的网页

使用英雄图片时，以下是一些需要注意的要点：

+ 图片主题应与你的页面主题相关。
+ 图片应具有戏剧性或引人注目的特点。
+ 使用高质量且无像素化等扭曲的图片。如果你使用的是照片，它应该构图良好且光线充足。
+ 不要使用过小的图像文件，否则当浏览器将其扩展以适应窗口时，它将会变形。宽度为 1,200 像素，宽高比为 16:9 的图像对于大多数较大屏幕（以及横向模式下的较小设备屏幕）是理想的大小。
+ 使用不会使你的文本丢失或难以阅读的图像。
+ 如你稍后所见，你可以告诉 ChatGPT 稍微加深图像的亮度，所以如果你的图像对于你的文本来说看起来太亮，请不要担心。

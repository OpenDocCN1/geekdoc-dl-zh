
+ 页面的背景颜色和文字颜色
+ 您想要用于页面标题和标语的字型大小
+ 标题和页面文字的字型大小
+ 用于标题和常规页面文字的字体
+ 页面的最大宽度。这可以防止文字行过长。对于这种类型的网站，800 像素的最大长度是合适的。

这是我自己的信息页面的一个示例提示：

```py
I want to build a home page for an information website. I don't know how to code, so I need you to provide the code for me.

First, write the HTML code for a web page that includes the following:
 * The page title is "Antediluvian Word Preservation Society".
 * A header that includes the title "Antediluvian Word Preservation Society" and the tagline "Preserving words from the past, for the future".
 * After the header, a navigation element that includes five links:
   * The text "Home" that links to the file "index.xhtml".
   * The text "Blog" that links to the file "blog.xhtml".
   * The text "FAQ" that links to the file "faq.xhtml".
   * The text "About" that links to the file "about.xhtml".
   * The text "Contact" that links to the file "contact.xhtml".
 * A main element that includes the following:
   * An introductory paragraph that includes the text "Welcome to the Antediluvian Word Preservation Society, where our goal is to protect, preserve, and promote old words that are in danger of becoming overlooked, outmoded, and obsolete. Stay a while, take a look around, and bask in the burnished sheen of these old and beautiful words."
  * A section element with the second-level heading "Most recent word", followed by a third-level heading with the text "*hullaballoo* (hul·uh·buh·LOO, noun)", followed by a paragraph that includes the text "A great noise or commotion; an uproar. (Example: "After hearing the **hullaballoo** that eight kids hopped up on sugar could make, Rupert decided to never again volunteer to help out at a Halloween party.") [etc.]."
  * Another section element with the second-level heading "This week's challenge" followed by a paragraph that includes the text "Your challenge this week is to use the word *tomfoolery* — foolish or silly behavior — at least once in each of the following: in conversation, in an email message, in a text message, and in a business meeting (virtual or real-world). Good luck and let us know how you make out!"
  * In the above text, make each word that's surrounded by double asterisks bold, and make each word that's surrounded by single asterisks italic. 
 * A footer element that includes the Copyright symbol, followed by the current year, followed by "Antediluvian Word Preservation Society".
 * In the page head section, include the tag <meta charset="utf-8">.

Second, in a separate file write the CSS code for the following:
 * The body element has 25px padding and a background color of oldlace.
 * Make the title 64px, line height 1, color midnightblue, 20px bottom margin, and the Playfair Display typeface from Google Fonts.
 * Make the tagline font size 30px.
 * The navigation element has a top and bottom border colored midnightblue.
 * The navigation element has 20px top and bottom border and 10px top and bottom padding.
 * Style the navigation links with font size 24px;
 * Space the navigation links so that they span the entire width of the body.
 * Style the second-level headings with size 48px, 30px top margin, 10px bottom margin, the color midnightblue, and the Playfair Display typeface from Google Fonts.
 * Style the rest of the page text with size 24px, the color darkslategray, and the Lora typeface from Google Fonts.
 * Style the links with the color steelblue and no underline.
 * The footer has 10px top and bottom padding, a 50px top margin, and a top and bottom border colored midnightblue.
 * The page has a maximum width of 800px and is centered within the browser window.
```

ChatGPT 应首先创建 HTML 代码，您可以复制然后粘贴并保存到一个名为 `index.xhtml` 的文件中。在这段代码中，您应该看到顶部附近有一行类似于以下的内容：

```py
<link rel="stylesheet" type="text/css" href="styles.css">
```

这段代码告诉网络浏览器在名为 `styles.css` 的文件中查找 CSS 代码，因此您的下一个任务是复制生成的 CSS 代码，将其粘贴到文件中，并保存为 `styles.css`（或 `<link>` 标签中显示的任何名称）。请确保将 `styles.css` 保存与您的 `index.xhtml` 文件相同的文件夹中。您还需要将您的图像文件复制到同一个文件夹中。参考附录 A 了解更多关于处理网页文件的信息。

我使用 OpenAI 的 ChatGPT 应用程序向 GPT-4 提交了这个提示。它生成的代码导致了图 6.8 所示的页面。

![](img/build-a-website-with-chatgpt-CH06_F08_McFedries3.png)

图 6.8 ChatGPT 生成的我的信息网站主页

如果您喜欢 ChatGPT 为您制作的网站信息，您可以跳过本章的其余部分，并按照附录 B 中描述的方式部署代码。但是，如果您想了解更多关于 ChatGPT 生成的代码的信息，下一节将为您提供一个更详细的了解。

## 6.3 检查主页代码

如果你好奇 ChatGPT 生成的代码，在本节中，我将为你提供一个关于上一节（信息网站主页如图 6.8 所示）提示生成的信息网站代码的简要且非技术性的概述。

注意：本书网站上提供了我的信息网站主页的生成 HTML 和 CSS 代码（[www.manning.com/books/build-a-website-with-chatgpt](https://www.manning.com/books/build-a-website-with-chatgpt)）以及 GitHub 仓库中的代码：[`github.com/paulmcfe/websites-with-chatgpt`](https://github.com/paulmcfe/websites-with-chatgpt)。

ChatGPT 的每个版本都应该输出至少与下一两个部分显示的 HTML 和 CSS 代码相似的代码，因此我的代码注释应该能帮助你理解底层发生了什么。

### 6.3.1 检查 HTML

下面展示了 ChatGPT 为我信息网站主页生成的 HTML 代码：

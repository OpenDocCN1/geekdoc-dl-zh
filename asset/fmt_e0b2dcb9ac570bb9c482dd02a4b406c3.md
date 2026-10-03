
```py
I want to build a web page for a recipe. I don't know how to code, so I need you to provide the code for me.

First, write the HTML code for a web page that includes the following:
 * A header element that includes an image named super-baker.png, the title "The Super Baker", and the tagline "The ultimate guide to super-powered baking. Learn how to make delicious treats that will boost your energy, strength, and speed.".
 * A main section with the heading "Super-Energy Nut Bars".
 * A paragraph with the text "Looking for an energy boost, either first thing in the morning or during that mid-afternoon lull? Look no further than these tasty and nutritious nut bars, which turn the energy dial up to 11\. Packed full of delicious and take-you-all-the-way-to-dinner nuts and dried fruit, all combined with a give-me-energy-now hit of honey and maple syrup, these bars just might be the perfect superhero snack."
  * Add the third-level heading "Dry Ingredients" followed by a bulleted list with the following items:
    -200g rolled oats
    -100g peanuts
    -100g almonds
    -50g pumpkin seeds
    -50g sesame seeds
    -100g dates or other dried fruit
  * Add the third-level heading "Wet Ingredients" followed by a bulleted list with the following items:
    -120g honey
    -80g maple syrup
    -1 tsp vanilla extract
    -¼ tsp sea salt
  * Add the third-level heading "Preparation" followed by a numbered list with the following items:
    -Preheat the oven to 350°F. Place one rack on the bottom shelf and another rack in the middle.
    -Cover two baking sheets with parchment paper.
    -Spread out the nuts and seeds evenly on one baking sheet.
    -Spread out the rolled oats evenly on the other baking sheet.
    -Place the nuts and seeds on the bottom rack and the oats on the middle rack.
    -Bake for 8 minutes, then remove the nuts and seeds; continue baking the oats for another 7 minutes. 
    -Allow the oats, nuts, and seeds to cool. (Don't throw out the parchment paper sheets.)
    -Chop the cooled nuts.
    -Chop the dates.
    -Combine all the dry ingredients in a large bowl.
    -Prepare an 8x10 or 7x11 pan:
     -Line the pan with one of the sheets of parchment paper from the bake.
     -Coat the parchment paper with oil (such as sunflower oil).
     -Oil one side of the other sheet of parchment paper.
    -Add the wet ingredients to a small saucepan.
    -Cook the wet ingredients on the stovetop, stirring constantly, until a quick-read thermometer inserted into the liquid reads 260°F.
    -Add to cooked liquid to the dry ingredients and mix thoroughly.
    -Add the mixture to the prepared pan.
    -Place the oiled side of the second sheet of parchment paper down on the mixture and use a spoon and/or potato masher to press the mixture into place.
    -Cool the mixture in the refrigerator for 30-60 minutes.
    -Remove from the fridge and let sit for 30-60 minutes. (You want the mixture to be warm enough that it doesn't shatter when you try to cut it.)
    -Cut into 24 pieces.
  * A footer element that includes the Copyright symbol, followed by the current year, followed by "The Super Baker".
 * In the page head section, include the tag <meta charset="utf-8">.
 * In the page head section, include the tag <meta name="viewport" content="width=device-width, initial-scale=1">.

Second, in a separate file write the CSS code for the following:
 * The page has background color azure, a 24px margin, and a line height of 1.5.
 * The header has text color darkred and 12px padding.
 * Make the header image a maximum width of 250px and floated to the left.
 * The title is 48px, centered, and with no bottom margin.
 * The tagline is 26px, italic, centered, and with no top margin.
 * The main section has a top margin of 75px.
 * The main section heading font size is 30px.
 * The main section font size is 20px.
 * For the page headings, use the Merriweather Sans font from Google Fonts. For the page text, use the Merriweather font from Google Fonts.
 * For the nested numbered list, use lower roman numerals.
 * The footer has 5px padding all around, 50px top margin, and a darkred top border.
 * Give the page a maximum width of 800px and center the body element within the browser window.
```

ChatGPT 首先生成 HTML 代码，你可以复制并粘贴到名为 `index.xhtml` 的文件中。在这段代码中，你应该看到顶部附近类似以下的一行：

```py
<link rel="stylesheet" type="text/css" href="styles.css">
```

这段代码指示网络浏览器在名为 `styles.css` 的文件中查找 CSS 代码，因此你的下一个任务是复制生成的 CSS 代码，并将其粘贴并保存到名为 `styles.css` 的文件中（或 `<link>` 标签中显示的任何名称）。务必将 `styles.css` 保存到与你的 `index.xhtml` 文件相同的文件夹中。你还需要将你的页眉图像文件复制到同一个文件夹中。参考附录 A 了解更多关于工作网页文件的信息。

我使用 OpenAI 的 ChatGPT 应用将我的提示提交给 GPT-4。生成的代码生成了图 9.13 所示的页面。

![](img/build-a-website-with-chatgpt-CH09_F13_Mcfedries3.png)

图 9.13 我的食谱页面

如果你喜欢 ChatGPT 提供的页面，你可以跳过本章的其余部分，并将代码部署到网络上（有关部署细节，请参阅附录 B）。然而，如果你想了解生成的网页代码，请继续阅读以获得更详细的了解。

## 9.5 检查食谱页面代码

本书的一个主要前提是 ChatGPT 在编写网页代码方面足够出色，即使那些不想深入了解网页开发的人也可以通过信任 ChatGPT 来完成代码部分的工作，从而将网页发布到网络上。尽管如此，尝试理解 ChatGPT 生成的代码所做的工作并没有什么规则。为此，下一两个部分将揭开面纱，检查上一节中我提出的提示所生成的食谱页面代码（该页面如图 9.13 所示）。

注意：本食谱页面的生成 HTML 和 CSS 代码可在本书的网站上找到（[www.manning.com/books/build-a-website-with-chatgpt](https://www.manning.com/books/build-a-website-with-chatgpt)）以及本书的 GitHub 仓库：[`github.com/paulmcfe/websites-with-chatgpt`](https://github.com/paulmcfe/websites-with-chatgpt)。

下面的代码注释将帮助您理解幕后发生的事情，并调整或自定义您自己的代码。

### 9.5.1 检查 HTML

这是 ChatGPT 为我食谱页面生成的 HTML 代码：

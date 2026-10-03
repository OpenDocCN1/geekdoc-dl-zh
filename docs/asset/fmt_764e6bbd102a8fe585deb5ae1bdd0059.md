
# HTML 代码解析

以下是一个完整的 HTML 页面代码，用于展示一个名为“The Super Baker”的食谱网站。代码中包含了页面的结构、样式引用以及内容布局。

```html
<!DOCTYPE html>
<html>
<head>
    <title>The Super Baker</title>
    <meta charset="utf-8">
    <meta name="viewport" 
        content="width=device-width, initial-scale=1">                         ①
    <link href="https://fonts.googleapis.com/css2?
        family=Merriweather&family=Merriweather+Sans&
        display=swap" rel="stylesheet">                                        ②
    <link rel="stylesheet" type="text/css" href="styles.css">                  ③
</head>
<body>
    <header>                                                                   ⑦
        <img src="super-baker.png" alt="The Super Baker Logo">                 ④⑦
        <h1>The Super Baker</h1>                                               ⑤⑦
        <p>The ultimate guide to super-powered baking. Learn how to            ⑥⑦
           make delicious treats that will boost your energy,                  ⑥⑦
           strength, and speed.</p>                                            ⑥⑦
    </header>                                                                  ⑦

    <main>
        <h2>Super-Energy Nut Bars</h2>                                         ⑧
        <p>                                                                    ⑨
            Looking for an energy boost, either first thing in the             ⑨
            morning or during that mid-afternoon lull? Look no further         ⑨
            than these tasty and nutritious nut bars, which turn the           ⑨
            energy dial up to 11\. Packed full of delicious and                 ⑨
            take-you-all-the-way-to-dinner nuts and dried fruit, all           ⑨
            combined with a give-me-energy-now hit of honey and maple          ⑨
            syrup, these bars just might be the perfect superhero snack.       ⑨
        </p>                                                                   ⑨
        <h3>Dry Ingredients</h3>
        <ul>                                                                   ⑩
            <li>200g rolled oats</li>                                          ⑩
            <li>100g peanuts</li>                                              ⑩
            <li>100g almonds</li>                                              ⑩
            <li>50g pumpkin seeds</li>                                         ⑩
            <li>50g sesame seeds</li>                                          ⑩
            <li>100g dates or other dried fruit</li>                           ⑩
        </ul>                                                                  ⑩

        <h3>Wet Ingredients</h3>
        <ul>                                                                   ⑪
            <li>120g honey</li>                                                ⑪
            <li>80g maple syrup</li>                                           ⑪
            <li>1 tsp vanilla extract</li>                                     ⑪
            <li>¼ tsp sea salt</li>                                            ⑪
        </ul>                                                                  ⑪

        <h3>Preparation</h3>                                                   ⑫
        <ol>                                                                   ⑫
            <li>Preheat the oven to 350°F. Place one rack on the bottom        ⑫
                 shelf and another rack in the middle.</li>                    ⑫
            <li>Cover two baking sheets with parchment paper.</li>             ⑫
            <li>Spread out the nuts and seeds evenly on one baking sheet.</li> ⑫
            <li>Spread out the rolled oats evenly on the other baking          ⑫
                sheet.</li>                                                    ⑫
            <li>Place the nuts and seeds on the bottom rack and the oats on    ⑫
                the middle rack.</li>                                          ⑫
            <li>Bake for 8 minutes, then remove the nuts and seeds; continue   ⑫
                baking the oats for another 7 minutes.</li>                    ⑫
            <li>Allow the oats, nuts, and seeds to cool. (Don't throw out the  ⑫
                parchment paper sheets.)</li>                                  ⑫
            <li>Chop the cooled nuts.</li>                                     ⑫
            <li>Chop the dates.</li>                                           ⑫
            <li>Combine all the dry ingredients in a large bowl.</li>          ⑫
            <li>Prepare an 8x10 or 7x11 pan:</li>                              ⑫
            <ol>                                                               ⑫⑬
                <li>Line the pan with one of the sheets of parchment paper     ⑫⑬
                    from the bake.</li>                                        ⑫⑬
                <li>Coat the parchment paper with oil (such as sunflower       ⑫⑬
                    oil).</li>                                                 ⑫⑬
                <li>Oil one side of the other sheet of parchment paper.</li>   ⑫⑬
            </ol>                                                              ⑫⑬
            <li>Add the wet ingredients to a small saucepan.</li>              ⑫
            <li>Cook the wet ingredients on the stovetop, stirring constantly, ⑫
                until a quick-read thermometer inserted into the liquid reads  ⑫
                260°F.</li>                                                    ⑫
            <li>Add to cooked liquid to the dry ingredients and mix            ⑫
                thoroughly.</li>                                               ⑫
            <li>Add the mixture to the prepared pan.</li>                      ⑫
            <li>Place the oiled side of the second sheet of parchment paper    ⑫
                down on the mixture and use a spoon and/or potato masher to    ⑫
                press the mixture into place.</li>                             ⑫
            <li>Cool the mixture in the refrigerator for 30-60 minutes.</li>   ⑫
            <li>Remove from the fridge and let sit for 30-60 minutes. (You     ⑫
                want the mixture to be warm enough that it doesn't shatter     ⑫
                when you try to cut it.)</li>                                  ⑫
            <li>Cut into 24 pieces.</li>                                       ⑫
        </ol>                                                                  ⑫
    </main>

    <footer>                                                                   ⑭
        &copy; 2023 The Super Baker                                            ⑭
    </footer>                                                                  ⑭
</body>
</html>
```

## 代码注释说明

① 帮助页面在移动设备上正确显示

② 从 Google Fonts 加载 Merriweather 和 Merriweather Sans 字体

③ 告诉网络浏览器在哪里找到 CSS 代码

④ 网站标志

⑤ 网站标题

⑥ 网站标语

⑦ 页面页眉

⑧ 食谱标题

⑨ 食谱简介

⑩ 干燥成分的列表项

⑪ 湿成分的列表项

⑫ 食谱准备步骤的编号列表

⑬ 嵌套编号列表

⑭ 页面页脚

## 关键代码说明

注意，HTML 代码中包含以下行：

```html
<link rel="stylesheet" href="styles.css">
```

这个标签告诉网络浏览器在哪里找到 CSS 代码，我将在下一节中描述。

### 9.5.2 检查 CSS

这是 ChatGPT 为我食谱页面生成的 CSS 代码：

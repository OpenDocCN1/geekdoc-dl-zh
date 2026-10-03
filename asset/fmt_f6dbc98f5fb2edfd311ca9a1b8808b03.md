
```css
/* Base Styling */
body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
    margin: 0;
    padding: 0;
}

/* Centered Form Styling */
form {
    max-width: 300px;
    margin: 50px auto;
    padding: 20px;
    background-color: #fff;
    box-shadow: 0 0 20px rgba(0, 0, 0, 0.1);
    border-radius: 8px;
}

h2 {
    text-align: center;
    margin-bottom: 20px;
}

/* Input Styling */
input[type="text"] {
    width: 95%;
    padding: 10px;
    margin-bottom: 10px;
    border: 1px solid #ccc;
    border-radius: 4px;
}

/* Button Styling */
input[type="submit"] {
    width: 100%;
    background-color: #007bff;
    color: #fff;
    padding: 10px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    transition: background-color 0.3s ease;
}

input[type="submit"]:hover {
    background-color: #0056b3;
}
```

在这个设计中，我们为应用选择了简单的灰色背景，搭配清晰的输入框和按钮样式。为了在我们的表单中应用这些样式，我们必须在`index.html`模板中链接`style.css`文件。Jinja2 提供了`url_for`函数，可以方便地实现样式资源的无缝集成。

图 102

```html
<html>
<head>
    <title>Recipe Generator</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='css/style.css') }}" />
</head>
```

现在，当我们在浏览器中运行应用时，会看到以下经过美化的表单：

## 输入 3 种食材

食材 1

食材 2

食材 3

生成食谱

图 103. 样式化的食谱表单

## 在 Flask 中利用 ChatGPT 进行烹饪创作

模板就绪后，是时候利用 ChatGPT 的魔力，根据用户提供的食材生成食谱了。我们的目标是确保用户输入三种所需食材并点击“生成食谱”按钮后，我们能立即连接到 OpenAI 的 ChatGPT，并请求返回一份美味的食谱。

以下是实现此集成的完整代码：

图 104

```python
from flask import Flask, render_template, request
import openai
import os
from dotenv import load_dotenv

# Initialize environment variables
load_dotenv()

app = Flask(__name__)

# Securely fetch the API key using the dotenv library
openai.api_key = os.getenv('OPENAI_API_KEY')

@app.route('/')
def index():
    # Display the main ingredient input page
    return render_template('index.html')

@app.route('/generate_recipe', methods=['POST'])
def generate_recipe():
    # Extract the three ingredients from the user's input
    ingredients = request.form.getlist('ingredient')

    if len(ingredients) != 3:
        return "Kindly provide exactly 3 ingredients."

    # Craft a conversational prompt for ChatGPT,
    # specifying our needs
    prompt = f"Craft a recipe in HTML using {', '.join(ingredients)}. Ensure the recipe ingredients appear at the top, followed by the step-by-step instructions."

    messages = [{'role': 'user', 'content': prompt}]

    # Engage ChatGPT to receive the desired recipe
    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=messages,
        temperature=0.8,
        top_p=1.0,
        frequency_penalty=0.0,
        presence_penalty=0.6,
    )

    # Extract the recipe from ChatGPT's response
    recipe = response["choices"][0]["message"]["content"]

    # Showcase the recipe on a new page
    return render_template('recipe.html', recipe=recipe)

if __name__ == '__main__':
    app.run(debug=True)
```

## generate_recipe 函数详解

首先，我们设置一个新的 Flask 应用，并将 ChatGPT API 密钥加载到其中。`index`函数渲染首页，提示用户输入三种食材。

按下“生成”按钮后，`generate_recipe`函数开始执行。它从表单中获取三种食材，并调用 ChatGPT API 请求一份定制食谱。虽然这个 API 交互过程可能让我们想起最初的故事生成 API 调用，但核心区别在于提示词的内容。本质上，这些应用背后的魔力在于它们能够构建完美的提示词！

在这个提示词中，我们指示 ChatGPT API 使用提供的三种食材来制作一份完整的食谱。模型处理请求后，会生成一份独特的食谱，我们将其传递给第二个模板`recipe.html`。

图 105

```html
<html>
<head>
    <title>Generated Recipe</title>
</head>
<body>
    <h2>Your Recipe:</h2>
    <p>{{ recipe|safe }}</p>
    <a href="/">Generate another recipe</a>
</body>
</html>
```

整个食谱内容都包含在 HTML 段落标签内。使用`safe`关键字允许我们将 HTML 直接嵌入到渲染的模板中。如果不使用这个关键字，HTML 标签会直接显示出来，而不是被正确渲染。

让我们来做一个三明治！如果我们输入三种食材来制作一份喜爱的意大利午餐，效果如下：

![](img/1c487f2f682aef955fe7e1ba555acb17_118_0.png)

图 106. 输入食材

现在，当我们点击生成按钮，应用会运行一会儿，最终在渲染的`recipe.html`页面中生成以下内容：

# 你的食谱：

## 茄子帕尔马干酪卷

## 食材：

- 1 个大茄子

- 1 杯磨碎的帕尔马干酪

- 4 个大面包卷

## 步骤：

1. 将烤箱预热至 400°F (200°C)。

2. 将茄子切成薄圆片。

3. 将茄子片放在烤盘上，淋上橄榄油，然后根据口味用盐和胡椒调味。

4. 烘烤茄子片约 15-20 分钟，直至变软。

5. 从烤箱中取出茄子片，稍微冷却。

6. 在每片茄子上均匀撒上磨碎的帕尔马干酪。

7. 将每片茄子紧紧卷起。

8. 将卷好的茄子放入烤盘中。

9. 再烘烤 10-15 分钟，直到奶酪融化并略微呈金黄色。

10. 从烤箱中取出，冷却几分钟。

11. 将茄子帕尔马干酪卷放入面包卷中，趁热食用。

[生成另一个食谱](http://localhost:5000/generate)

图 107. 生成的食谱

## 选择菜系

想象一下，使用你的三种食材开启一段烹饪之旅，同时还能自定义菜系！我们的食谱应用即将通过让你决定下一次美食探险的目的地，来展现一个全新的风味世界。这些菜肴将带你前往其他国家，选择那些能让你味蕾兴奋的最爱菜肴。让我们看看 ChatGPT 在厨房里的表现如何！

![](img/1c487f2f682aef955fe7e1ba555acb17_121_0.png)

图 108. 菜系下拉菜单

通过允许用户在准备菜肴时选择他们喜欢的菜系，我们可以从食谱应用中挖掘更多功能。每种菜系都推荐多种受欢迎的国际美食。让我们看看如何在代码中实现这一点：

## 填充菜系下拉菜单

首先，我们将在 Python 的`recipe.py`代码中添加一个菜系列表。

图 109

```python
cuisines = [
    "",
    "Italian",
    "Mexican",
    "Chinese",
    "Indian",
    "Japanese",
    "Thai",
    "French",
    "Mediterranean",
    "American",
    "Greek",
]
```

在我们的`index`方法中，我们将把这些菜系传递给`index.html`模板，以便在首页的下拉菜单中渲染。

图 110

```python
@app.route('/')
def index():
    # Display the main ingredient input page
    return render_template('index.html', cuisines=cuisines)
```

在模板内部，我们将添加 Jinja2 代码，以便能够将菜系渲染为 HTML`select`标签中的选项。Jinja2 允许我们遍历传递到模板中的每个菜系，并创建一个代表该菜系的新`option`标签。

图 111

```html
<label class="subheading" for="cuisine">Choose a cuisine:</label>
<select name="cuisine" id="cuisine">
    {% for
```

## 为菜系下拉菜单设置样式

我们还需要为下拉菜单设置样式，使其布局得当。以下是所需的额外 CSS：

图 112

```css
/* 下拉菜单的样式 */
select#cuisine {
    width: 200px;
    padding: 5px;
    border: 1px solid #ccc;
    border-radius: 5px;
    font-size: 16px;
    margin-bottom: 10px;
}

/* 下拉菜单占位符文本的样式 */
select#cuisine::placeholder {
    color: #999;
}

/* 下拉菜单选项的样式 */
select#cuisine option {
    font-size: 16px;
}

/* 标签的样式 */
.subheading {
    display: block;
    margin-top: 10px;
    font-size: 16px;
    font-weight: bold;
    margin-bottom: 10px;
}
```

## 将菜系信息传入提示词

当用户点击提交按钮时，它会将所选菜系发送给我们可靠的`generate_recipe`函数，就像处理食材时一样。在`generate_recipe`函数内部，我们可以使用以下代码从表单数据中提取菜系信息。

图 113

```python
def generate_recipe():
    ...
    # 提取菜系
    selected_cuisine = request.form.get('cuisine')
```

一旦我们获得了所选菜系，就可以在提示词中使用`selected_cuisine`：

图 114

```python
if selected_cuisine:
    prompt += f"The cuisine should be {selected_cuisine}."
```

瞧！只需对我们的应用程序进行简单的调整，我们就解锁了烹饪乐趣的全新维度。现在，你可以毫不费力地选择与心情完美匹配的菜系，这一切都基于那仅有的三种食材！

## 添加饮食限制

准备好掌控你的烹饪命运吧！我们为你的美食探索引入了另一个维度——选择符合你生活方式的饮食限制的能力。无论是无麸质、无乳制品，还是其他烹饪路径，我们都有适合每种偏好的选择。准备好品味个人自由的味道吧，我们的食谱应用将利用代码将这些烹饪选择变为现实！

## 输入 3 种食材

食材 1

食材 2

食材 3

## 选择菜系：

饮食限制：

- [ ] 无麸质

- [ ] 无乳制品

- [ ] 纯素食

- [ ] 鱼素

- [ ] 无坚果

- [ ] 犹太洁食

- [ ] 清真

- [ ] 低碳水

- [ ] 有机

- [ ] 本地采购

生成食谱

图 115. 饮食限制

## 填充饮食限制列表

为了将所有饮食限制复选框放入表单，我们首先需要在 Python 中列出它们。这是在`recipe.py`中声明的限制列表

图 116

```python
dietary_restrictions = [
    "Gluten-Free",
    "Dairy-Free",
    "Vegan",
    "Pescatarian",
    "Nut-Free",
    "Kosher",
    "Halal",
    "Low-Carb",
    "Organic",
    "Locally Sourced",
]
```

我们可以像传递菜系一样，通过`render_template`函数将这些`dietary_restrictions`传递给我们的`index.html`模板。我们只需修改`render_template`，使其也接受`dietary_restrictions`：

图 117

```python
return render_template(
    'index.html',
    cuisines=cuisines,
    dietary_restrictions=dietary_restrictions
)
```

在`index.html`模板内部，我们将利用 Jinja2 的强大功能来循环遍历`dietary_restrictions`，并生成代表每个限制的复选框。注意：在提供的 HTML 代码中，所有复选框都具有相同的`name`属性，即`restrictions`。这个共同的`name`属性有其特定目的：它允许你将这些复选框分组在一起，以便在稍后提交表单时，你可以在服务器端将所有选中的限制作为列表检索。

图 118

```html
<label class="subheading" for="restrictions">饮食限制：</label>
<div class="checkbox-container">
    {% for restriction in dietary_restrictions %}
    <div class="checkbox-group" name="restrictions">
        <label class="checkbox-label">
            <input
                type="checkbox"
                name="restrictions"
                value="{{ restriction|lower|replace(',', '_') }}"
            />
            {{ restriction }}
        </label>
    </div>
    {% endfor %}
</div>
```

## 为饮食限制复选框设置样式

我们希望创建两列限制，而不是一长列，这样限制在页面上能更好地适配。为了实现这种布局，我们需要利用 Flex。Flex 使我们能够将布局组织成网格结构，这样我们的复选框就能整齐地排列成两列：

图 119


在本章的背景下，我们将使用 Google Apps Script 与 Cohere API 交互，并直接在 Google Sheets 中执行文本分类、文本生成和文本摘要等任务。这将使我们能够创建一个强大的工具，利用 AI 和机器学习的能力，所有这些都在熟悉且易于访问的 Google Sheets 界面中完成。

在接下来的章节中，我们将更深入地探讨设置 Google Sheets 和 Google Apps Script、获取 Cohere API 密钥以及构建自定义函数的具体细节。那么，让我们继续前进，开始探索这些令人兴奋的可能性吧！

## 理解用例

在本节中，我们将深入探讨将使用 Google Sheets、Google Apps Script 和 Cohere API 解决的具体用例。这些用例围绕三个关键功能展开：文本分类、文本生成和文本摘要。让我们详细探讨每一个。

### 文本分类

文本分类是自然语言处理（NLP）中的一项常见任务，涉及将文本分类到预定义的类别中。这在各种应用中都很有用，例如垃圾邮件检测、情感分析和主题标签。

在我们的案例中，我们将使用 Cohere API 的文本分类功能，根据一组示例对一组输入文本进行分类。例如，我们可以将客户评论列表分类为“正面”、“负面”和“中性”等类别，或者将一组文档分类为“科学”、“艺术”、“音乐”等主题。

#### 文本生成

文本生成是 NLP 中的另一项重要任务，其目标是根据给定的输入生成类似人类的文本。这可以用于广泛的应用，从在聊天机器人中生成响应到为文章或社交媒体帖子创建内容。

使用 Cohere API，我们可以在 Google Sheets 中创建一个自定义函数，根据给定的提示生成文本。例如，我们可以生成关于特定主题的段落、创建对用户问题的响应，甚至根据给定的起始行生成一个故事。

### 文本摘要

文本摘要涉及为较长的文本创建简洁的摘要。这在处理大型文档或文章时特别有用，当你想要快速了解内容而无需阅读整个文本时。

使用 Cohere API，我们可以在 Google Sheets 中创建一个函数，该函数接受大段文本作为输入并返回简洁的摘要。这可用于总结新闻文章、研究论文、会议记录等。

在接下来的章节中，我们将逐步介绍如何设置 Google Sheets 环境、从 Cohere 获取必要的 API 密钥，以及创建用于文本分类、文本生成和文本摘要的自定义函数。在本章结束时，你将掌握一个强大的工具，可以直接在 Google Sheets 中执行这些复杂的自然语言处理任务。

## 前提条件

在深入探讨我们的用例实现之前，确保我们拥有所有必要的工具和知识至关重要。

### 所需知识和工具

为了充分利用本章内容，你应该对以下内容有基本的了解：

- **Google Sheets**：Google Sheets 是一个基于网络的电子表格程序，是 Google Drive 办公套件的一部分。你应该熟悉基本的电子表格操作，如输入数据、创建公式和使用函数。

- **Google Apps Script**：Google Apps Script 是一个快速应用开发平台，可以快速轻松地创建与 Google Workspace 集成的商业应用。你不需要成为专家，但熟悉 JavaScript（Apps Script 使用的语言）会有所帮助。

- **对 API 的基本理解**：我们将与 Cohere API 进行交互，因此了解 API 是什么以及它们如何工作将是有益的。

至于工具，你将需要：

- **一个 Google 帐户**：这是访问 Google Sheets 和 Google Apps Script 所必需的。

- **一个网络浏览器**：Google Sheets 和 Google Apps Script 是基于网络的，因此你需要一个现代的网络浏览器。推荐使用 Google Chrome，但大多数浏览器都可以工作。

- **一个 Cohere 帐户**：你需要在 Cohere 网站上注册一个免费帐户以获取你的 API 密钥。

## 设置 Google Sheets 和 Google Apps Script

设置 Google Sheets 非常简单，只需登录你的 Google 帐户并导航到 Google Sheets 主页。从那里，你可以点击一下按钮创建一个新的电子表格。

要访问 Google Apps Script，你可以点击 Google Sheets 中的“`Extensions`”菜单并选择“`Apps Script`”。这将打开一个带有 Apps Script 编辑器的新标签页，你可以在其中编写和运行你的脚本。

## 获取 Cohere API 密钥

要与 Cohere API 交互，你需要一个 API 密钥。这是一个唯一标识符，用于验证你对 API 的请求。你可以通过在 Cohere 网站上注册一个免费帐户来获取你的 API 密钥。注册并登录后，你可以在你的帐户设置中找到你的 API 密钥。我们在之前的章节中已经详细讨论过这一点。请参考它，并确保 API 密钥是为你自己的目的创建和保存的。

请注意，保护你的 API 密钥安全并与任何人分享是很重要的。在可能的情况下，将你的 API 密钥的使用限制在特定的 IP 地址或域名也是一个好习惯。

有了这些前提条件，我们就可以开始使用 Google Apps Script 和 Cohere API 在 Google Sheets 中构建我们的自定义函数了。让我们开始吧！

## 设置

1. 从 URL [`docs.google.com/spreadsheets/u/0/`](https://docs.google.com/spreadsheets/u/0/) 创建一个空白的 Google 表格。

   ![](img/Fig-5.1.jpg)

   **图 5.1：** 创建 Google 表格

2. 创建一个名为“`configurations`”的工作表。此工作表将用于设置开发用例所需的配置。

3. 在配置工作表中，需要创建以下条目。让我们逐一了解。

   ![](img/Figure-5.2.jpg)

   **图 5.2：** 创建配置工作表

4. 我们创建了两列“`Entities`”和“`Values`”。实体将包含以下行。

   - `API_KEY`：这是你的 Cohere API 密钥。

   - `GENERATE`、`SUMMARIZE` 和 `CLASSIFY`：这些是 API 引用，我们将分别使用它们来执行生成、摘要和分类任务。

5. 对应于各自实体的“`Values`”列将包含相应的值。

   - `API_Key` 实体将包含来自 Cohere 的 API 密钥值。

   - `Generate`、`Summarize` 和 `Classify` 实体将包含 API 使用的相应参数。有关参数的更多详细信息，请参阅 Cohere API Docs 的官方文档。

6. 配置工作表完成后，现在让我们打开 Google Sheets 脚本编辑器开始开发。

7. 点击工具栏上的“`Extensions`”，然后从下拉选项中选择“`Apps Script`”。

   ![](img/Figure-5.3.jpg)

   **图 5.3：** App 脚本编辑器导航

8. 这将打开我们可以编写代码的编辑器。默认文件名将是 `code.gs`。

9. 让我们使用它，并根据前面描述的用例开始开发功能。

   ![](img/Fig-5.4.jpg)

   **图 5.4：** App 脚本编辑器

所有代码和配置均已开发完成，供你参考。请参考作为仓库一部分提供的“*LLMs in Google Sheets*”工作表。使用该工作表的唯一前提是你拥有 API 密钥，并且必须将其输入到 `Value` 列下的 `API_KEY` 实体中。

## 样板代码开发与演练

在本节中，我们将讨论构成 Google Sheets 中自定义函数基础的样板代码。此代码将处理与 Cohere API 的交互，并为我们的特定用例实现提供结构。

### 样板代码说明

样板代码由几个关键组件组成：

- **Cohere API 客户端：** 这是一个处理与 Cohere API 交互的函数。它接受一个端点和一个请求体作为参数，构建 API 请求，并将其发送到 Cohere API。然后解析响应并返回。

  ```javascript
  function cohere(endpoint, body) {
    var url = 'https://api.cohere.ai/' + endpoint;
    var apiKey = fetchConfig('API_KEY');
    var options = {
      method: 'post',
      headers: {
        'Authorization': 'Bearer ' + apiKey,
        'Content-Type': 'application/json'
      },
      payload: JSON.stringify(body)
    };
    var response = UrlFetchApp.fetch(url, options);
    return JSON.parse(response.getContentText());
  }
  ```

- **获取配置函数：** 此函数从名为 `'configurations'` 的特定 Google Sheets 标签页中检索配置值。这些配置包括 Cohere API 密钥和每个 Cohere API 函数（`generate`、`classify` 和 `summarize`）的特定参数。

  ```javascript
  function fetchConfig(entity) {
    var sheets = SpreadsheetApp.getActiveSpreadsheet().getSheets();
    var sheet = null;
    // Loop through all sheets to find the one that matches case insensitively
    for (var i = 0; i < sheets.length; i++) {
      if (sheets[i].getName().toLowerCase() === 'configurations') {
        sheet = sheets[i];
        break;
      }
    }
    // If no matching sheet was found, throw an error
    if (sheet === null) {
      throw new Error('No configurations sheet found.');
    }
    var data = sheet.getDataRange().getValues();
    for (var i = 0; i < data.length; i++) {
      if (data[i][0].toLowerCase() === entity.toLowerCase()) {
        // Return a string if the entity is 'API_KEY', and JSON for all other entities
        var value = entity === 'API_KEY' ? data[i][1] : isJsonString(data[i][1]) ? JSON.parse(data[i][1]) : data[i][1];
        // Print the value to the console
        console.log(entity + ':', value);
        return value;
      }
    }
    // If no matching entity was found, throw an error
    throw new Error('No matching entity found in configurations.');
  }
  ```

### 代码及其结构详解

让我们逐步解析代码，了解其工作原理：

#### JSON 字符串验证器

这是一个辅助函数，用于检查字符串是否为有效的 JSON。它在 `fetchConfig` 函数中被使用，以解析配置中的 JSON 字符串。

```javascript
function isJsonString(str) {
    try {
        JSON.parse(str);
    } catch (e) {
        return false;
    }
    return true;
}
```

#### Cohere API 客户端

`cohere` 函数首先使用提供的端点构建 API 请求的 URL。然后，它通过 `fetchConfig` 函数获取 API 密钥。该 API 密钥用于向 Cohere API 发送请求时进行身份验证。

```javascript
function cohere(endpoint, body) {
    var url = 'https://api.cohere.ai/' + endpoint;
    var apiKey = fetchConfig('API_KEY');
    …
}
```

该函数随后设置 API 请求的选项，包括 HTTP 方法（POST）、请求头（包含 API 密钥）以及请求体（即提供的 `body` 的 `stringified` 版本）。

```javascript
var options = {
    method: 'post',
    headers: {
        'Authorization': 'Bearer ' + apiKey,
        'Content-Type': 'application/json'
    },
    payload: JSON.stringify(body)
};
```

该函数接着使用 `UrlFetchApp.fetch` 方法发送 API 请求，并使用 `JSON.parse` 解析响应。解析后的响应随后被返回。

```javascript
var response = UrlFetchApp.fetch(url, options);
return JSON.parse(response.getContentText());
```

#### 获取配置函数

`fetchConfig` 函数首先获取活动电子表格中的所有工作表。然后，它遍历这些工作表以查找名为 `'configurations'` 的工作表。如果找不到此工作表，它将抛出一个错误。

```javascript
function fetchConfig(entity) {
    var sheets = SpreadsheetApp.getActiveSpreadsheet().getSheets();
    var sheet = null;
    // 遍历所有工作表以查找匹配的（不区分大小写）
    for (var i = 0; i < sheets.length; i++) {
        if (sheets[i].getName().toLowerCase() === 'configurations') {
            sheet = sheets[i];
            break;
        }
    }
    …
}
```

该函数随后获取配置工作表中的所有值，并遍历它们以查找与提供的实体匹配的项（不区分大小写）。如果找不到匹配的实体，它将抛出一个错误。

```javascript
var data = sheet.getDataRange().getValues();
for (var i = 0; i < data.length; i++) {
    if (data[i][0].toLowerCase() === entity.toLowerCase()) {
        …
    }
}
```

如果函数找到匹配的实体，它会检查该实体是否为 `'API_KEY'`。如果是，它将相应的值作为字符串返回。如果不是，它会使用 `isJsonString` 函数检查该值是否为有效的 JSON 字符串。如果是，它会解析 JSON 字符串并返回结果对象。如果不是，它将原样返回该值。

```javascript
if (data[i][0].toLowerCase() === entity.toLowerCase()) {
    // 如果实体是 'API_KEY'，则返回字符串，对于所有其他实体则返回 JSON
    var value = entity === 'API_KEY' ? data[i][1] : isJsonString(data[i][1]) ? JSON.parse(data[i][1]) : data[i][1];
    // 将值打印到控制台
    console.log(entity + ':', value);
    return value;
}
```

#### JSON 字符串验证器

`isJsonString` 函数尝试使用 `JSON.parse` 将提供的字符串解析为 JSON。如果成功，它返回 true。如果失败（因为字符串不是有效的 JSON），它会捕获错误并返回 false。

```javascript
function isJsonString(str) {
    try {
        JSON.parse(str);
    } catch (e) {
        return false;
    }
    return true;
}
```

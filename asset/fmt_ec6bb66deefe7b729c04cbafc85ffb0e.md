
# 文档审查助手：VBA 与 OpenAI API 集成指南

## 第 1 步：初始化关键条款

以下三个声明应放在模块的顶部，紧接在第一行 `Option Explicit` 之后：

```vba
Private KeyClauses As Scripting.Dictionary
Private RequiredClauses As Collection
Private StandardClauses As Scripting.Dictionary
```

```vba
Sub InitializeKeyClauses()
    Set KeyClauses = New Dictionary
    KeyClauses.Add "Confidentiality", "confidentiality"
    KeyClauses.Add "Termination", "termination"
    KeyClauses.Add "Liability", "liability"
    KeyClauses.Add "Non-disclosure", "non-disclosure"
    KeyClauses.Add "End of agreement", "end of agreement"
    KeyClauses.Add "Indemnification", "indemnification"
End Sub
```

## 第 2 步：搜索和突出显示条款

编写一个函数在文档中搜索这些条款并突出显示它们。

```vba
Sub HighlightClauses()
    InitializeKeyClauses
    Dim clause As Variant
    Dim rng As Range
    For Each clause In KeyClauses
        Set rng = ActiveDocument.Content
        With rng.Find
            .Text = clause
            .MatchWildcards = True
            Do While .Execute(FindText:=clause, Forward:=True) = True
                rng.HighlightColorIndex = wdYellow
                rng.InsertAfter vbCrLf & "[" & clause & "]"
                rng.Collapse wdCollapseEnd
            Loop
        End With
    Next clause
End Sub
```

## 第 3 步：实现缺失条款检测

接下来，我们将实现一个功能来检测文档中是否缺少任何关键条款。

### 定义必需条款清单

```vba
Sub InitializeRequiredClauses()
    Set RequiredClauses = New Collection
    RequiredClauses.Add "Confidentiality"
    RequiredClauses.Add "Termination"
    RequiredClauses.Add "Liability"
End Sub
```

### 检查缺失条款

```vba
Sub CheckForMissingClauses()
    InitializeKeyClauses
    InitializeRequiredClauses
    Dim clause As Variant
    Dim rng As Range
    Dim isFound As Boolean
    Dim report As String
    report = "Missing Clauses:" & vbCrLf
    For Each clause In RequiredClauses
        isFound = False
        Set rng = ActiveDocument.Content
        With rng.Find
            .Text = clause
            .MatchWildcards = True
            Do While .Execute(FindText:=clause, Forward:=True) = True
                rng.Collapse wdCollapseEnd
                isFound = True
            Loop
        End With
        If Not isFound Then
            report = report & clause & vbCrLf
        End If
    Next clause
    If Len(report) > Len("Missing Clauses:" & vbCrLf) Then
        MsgBox report, vbExclamation
    Else
        MsgBox "All required clauses are present.", vbInformation
    End If
End Sub
```

## 第 4 步：条款比较与建议

对于此步骤，我们将使用 OpenAI API 将识别出的条款与标准模板进行比较，并提供改进建议。

### 标准条款

定义关键条款的标准版本。您可以在示例文件 `Web-Design-Contract.docx` 中找到这些内容。

```vba
Sub InitializeStandardClauses()
    Set StandardClauses = New Scripting.Dictionary
    StandardClauses.Add "Confidentiality", "您的秘密在我们这里是安全的。这包括您的专有信息（例如商业机密、技术知识或任何其他非公开的机密信息）。我们承诺，无论第三方提供多少报酬，我们都不会将您的专有信息出售给第三方。"
    StandardClauses.Add "Termination", "我们真的不愿意看到您离开。如果您决定我们不是您的咖啡（或酒）杯，您可以通过给我们十（10）天的书面通知并支付我们已完成的服务费用来终止此协议。" & String(2, vbCrLf) & _
        "如果任何一方未能履行本协议下的责任或义务，另一方可以通过给出十（10）天的书面通知来终止此协议。" & String(2, vbCrLf) & _
        "当双方都已履行本协议下的所有义务，并且所有付款都已完成后，本协议将自动终止。"
    StandardClauses.Add "Liability", "您对我们的责任仅限于本协议项下应付的费用。您不会对我们或任何第三方承担因利润损失、储蓄损失、偶然损失、后果损失或特殊损失造成的损害赔偿责任。"
End Sub
```

### 比较条款并生成建议

```vba
Sub CompareClausesAndSuggestImprovements()
    InitializeKeyClauses
    Dim clause As Variant
    Dim foundText As Variant
    Dim selectedText As Range
    Dim response As String
    Dim newComment As Comment
    For Each clause In KeyClauses
        foundText = GetClauseText(clause)
        If Not IsEmpty(foundText) Then
            response = GetImprovementSuggestion(clause, foundText(0))
            If response <> "" Then
                ' 添加带有解释的注释
                ' 获取选定的文本
                Set selectedText = foundText(1)
                Set newComment = selectedText.Comments.Add(Range:=selectedText, Text:="对 " & clause & " 的建议：" & vbCrLf & response)
                ' 设置注释的作者
                newComment.Author = "Sage-Mind AI"
            End If
        End If
    Next clause
End Sub

Function GetClauseText(ByVal pattern As String) As Variant
    InitializeStandardClauses
    Dim rng As Range
    Set rng = ActiveDocument.Content
    With rng.Find
        .Text = pattern
        .MatchWildcards = True
        Do While .Execute(FindText:=pattern, Forward:=True) = True
            GetClauseText = Array(StandardClauses(rng.Text), rng)
        Loop
    End With
End Function

Function GetImprovementSuggestion(ByVal clause As String, ByVal clauseText As String) As String
    ' 使用 OpenAI API 生成改进建议
    Dim json As Object
    Dim http As Object
    Set http = CreateObject("MSXML2.ServerXMLHTTP")
    http.Open "POST", "https://api.openai.com/v1/chat/completions", False
    http.setRequestHeader "Content-Type", "application/json"
    http.setRequestHeader "Authorization", "Bearer " & Environ("OPENAI_API_KEY")
    Set json = JsonConverter.ParseJson("{}")
    json("model") = "gpt-4o"
    json("messages") = Array( _
        JsonConverter.ParseJson("{""role"": ""system"", ""content"": ""You are a legal assistant.""}"), _
        JsonConverter.ParseJson("{""role"": ""user"", ""content"": ""Here is a clause: " & clauseText & " Suggest improvements or alternatives based on the standard clause: " & StandardClauses(clause) & """}") _
    )
    Dim jsonString As String
    jsonString = JsonConverter.ConvertToJson(json)
    http.send jsonString
    Dim response As String
    response = http.responseText
    Dim jsonResponse As Object
    Set jsonResponse = JsonConverter.ParseJson(response)
    GetImprovementSuggestion = jsonResponse("choices")(1)("message")("content")
End Function
```

## 第 5 步：测试和实施

现在所有功能都已实现，测试文档审查助手：

1. **加载示例文档**：在 Word 中打开示例法律文档（`Web-Design-Contract.docx`）。
2. **运行助手**：使用 `HighlightClauses`、`CheckForMissingClauses` 和 `CompareClausesAndSuggestImprovements` 宏来审查文档。
3. **审查输出**：助手应突出显示关键条款，报告任何缺失的条款，并为识别出的条款提出改进建议。

## 第 6 步：部署文档审查助手

一旦你对助手的性能感到满意：

1. **打包项目**：将 Word 文档保存为启用宏的文档（`.docm`）。
2. **记录功能**：为用户提供有关如何启用宏和使用助手的说明。
3. **分发文档**：与您组织中的法律专业人士或作为客户工具共享文档。

## 文档审查助手的好处

- **节省时间**：自动化条款识别和比较显著减少了审查法律文件所需的时间。

## 第十八章：常见问题解答（FAQs）

在使用 VBA 和 OpenAI API 将 ChatGPT 与 Microsoft Word 集成的过程中，您可能会遇到各种问题和挑战。本章解决常见问题，提供详细的答案，以帮助您排除故障和优化项目。

### 常见问题解答（FAQs）

**Q1: ChatGPT 是什么，它与其他 AI 模型有何不同？**

**A1:** ChatGPT 是由 OpenAI 开发的语言模型，基于 GPT（生成预训练变换器）架构。它旨在根据接收到的输入理解并生成类似人类的文本。与可能仅限于特定任务的简单 AI 模型不同，ChatGPT 可以参与更动态和上下文感知的对话，使其适用于各种应用，包括客户支持、内容生成和交互式助手。

**Q2: 为什么我应该使用 VBA 将 ChatGPT 与 Microsoft Word 集成？**

**A2:** 使用 VBA 将 ChatGPT 与 Microsoft Word 集成，允许您通过自动化复杂任务和在文档中直接引入 AI 驱动的生成内容来增强 Word 的功能。这种集成可以节省时间，提高生产力，并为写作、编辑和分析文本提供更智能的工具。

**Q3: 在此集成中，OpenAI API 是如何工作的？**

**A3:** OpenAI API 允许您向 ChatGPT 模型发送文本提示并接收响应。在此集成中，VBA 充当中介，向 OpenAI API 发送请求并在 Microsoft Word 中处理响应。这种设置使您能够创建利用 AI 自动化任务并在文档中生成内容的自定义工具。

### 技术问题解答（FAQs）

**Q4: 我如何启用 Microsoft Word 中的宏以运行 VBA 脚本？**

**A4:** 要在 Microsoft Word 中启用宏：

1. 转到“文件”>“选项”。
2. 在“Word 选项”窗口中，从侧边栏选择“信任中心”。
3. 点击“信任中心设置”。
4. 选择宏设置。
5. 选择“启用所有宏（不推荐用于通用用途）”或“禁用所有宏并通知”，以允许在确认后执行宏。
6. 点击“确定”以保存您的设置。

启用宏对于运行 VBA 脚本至关重要，但在启用此功能之前，请确保您信任文档的来源。

**Q5: 当尝试运行我的 VBA 脚本时，我遇到了错误。我该如何调试它？**

**A5:** 可以使用 VBA 编辑器中提供的几个工具来调试 VBA 脚本：

1. **立即窗口**：使用立即窗口（`Ctrl + G`）来测试代码的单独行。例如，如果你怀疑一个变量没有被正确设置，输入 `?variableName` 来检查其当前值。
2. **断点**：通过在代码窗口的左侧边缘单击来设置代码中的断点。这将暂停执行，让你能够检查变量的状态和脚本的流程。
3. **步骤执行**：使用 `F8` 逐行执行你的代码。这有助于观察你的脚本在执行过程中的每个阶段的行为。
4. **监视窗口**：将变量添加到监视窗口以监控它们的值，当你的代码运行时。这有助于你看到变量在整个脚本中的变化。
5. **错误处理**：使用 `On Error` 语句来捕获并优雅地处理错误。例如：

```vba
On Error GoTo ErrorHandler
' 在此处编写代码
Exit Sub
ErrorHandler:
MsgBox "发生了一个错误: " & Err.Description
```

**Q6: 我如何在 VBA 中安全地访问 OpenAI API 而不暴露我的 API 密钥？**

**A6:** 在 VBA 中安全访问 OpenAI API 而不暴露你的 API 密钥的最安全方法是使用环境变量。将你的 API 密钥设置为环境变量，并在你的 VBA 代码中使用 `Environ` 函数检索它：

1. **设置环境变量**：
   - 在 Windows 上：通过系统属性 > 环境变量设置变量。
2. **在 VBA 中访问变量**：

```vba
Dim apiKey As String
apiKey = Environ("OPENAI_API_KEY")
```

这种方法将你的 API 密钥从代码库中移除，减少了意外暴露的风险。

### 故障排除常见问题

**Q7: 助手对我的输入没有响应。可能出了什么问题？**

**A7:** 如果你的助手没有响应，请考虑以下故障排除步骤：

1. **检查 API 连接性**：确保你的 VBA 脚本成功地向 OpenAI API 发送请求。使用立即窗口或 `Debug.Print` 来记录响应状态：

```vba
Debug.Print http.Status
```

一个状态码为 200 表示请求成功，而其他代码可能表示问题，如认证错误（状态码 401）或连接问题。

2. **验证 API 密钥**：确保你的 API 密钥是正确的，并且已经正确地设置为环境变量。你可以在立即窗口中打印密钥来测试：

```vba
Debug.Print Environ("OPENAI_API_KEY")
```

3. **检查 JSON 负载**：使用 `Debug.Print` 来检查发送到 API 的 JSON 负载。确保数据结构与 API 的要求相匹配：

```vba
Debug.Print jsonString
```

4. **优雅地处理错误**：在你的脚本中添加错误处理来捕获 API 调用期间出现的任何问题：

```vba
On Error GoTo ErrorHandler
' API 调用代码在此处
Exit Sub
ErrorHandler:
MsgBox "发生了一个错误: " & Err.Description
```

**Q8: 我如何更新助手以使用不同的 AI 模型？**

**A8:** 要更新您的助手以使用不同的 AI 模型，请更改发送到 OpenAI API 的 JSON 有效负载中的模型参数。例如，要从 `gpt-4o` 切换到 `gpt-3.5-turbo`：

```vba
json("model") = "gpt-3.5-turbo"
```

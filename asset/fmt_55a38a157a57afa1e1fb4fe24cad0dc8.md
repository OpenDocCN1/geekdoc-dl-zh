
```python
source_text = "Large language models are powerful AI systems capable of understanding and generating human-like text. They are trained on vast datasets and can perform a wide range of natural language processing tasks, including translation, summarization, and question answering. Advanced techniques like Chain-of-Thought prompting improve their reasoning abilities."

# Step 1: Summarize
summary_output = summarize_text(source_text)
print(f"Summary: {summary_output}")

# Step 2: Extract keywords from the summary
keywords_output = extract_keywords(summary_output)
print(f"Keywords: {keywords_output}")
```

### 理由说明

这演示了一个简单的提示链。第一个 API 调用的输出（摘要）被捕获，然后通过编程方式插入到第二个 API 调用（关键词提取）的提示中。这允许通过将复杂处理管道分解为更小、可管理的步骤来构建它们，每个步骤都由一个有针对性的提示处理。更高级的链可以包含条件逻辑、并行处理以及与其他工具或数据库的集成。

> **获得最佳结果的专家策略：** 设计提示链时，请仔细考虑每个步骤的输出格式。确保一个提示的输出结构易于解析，并可用作链中下一个提示的输入。使用结构化格式（如 JSON 或项目符号列表）会很有帮助。

## 处理歧义与细微差别

现实世界的语言充满了歧义、讽刺、习语和微妙的细微差别。高级提示工程技术有助于 `Claude 4` 应对这种复杂性。

### 减少歧义的技术

1. **提供定义：** 如果使用领域特定术语或具有多重含义的术语，请在提示中明确定义它们。

2. **指定约束：** 清晰地说明输出*必须*和*不得*包含的内容。使用否定约束（例如，“不要使用行话”，“避免使用被动语态”）。

3. **使用示例（少样本）：** 通过示例展示所需的详细程度、语气和解释。

4. **请求澄清：** 在交互场景中，如果提示有歧义，指示 `Claude 4` 提出澄清性问题。

```
If the request is unclear or could be interpreted in multiple ways, please ask a clarifying question before attempting to fulfill the request.
```

5. **指定视角/语气：** 明确说明所需的视角（例如，“从历史学家的角度解释这个”）或语气（例如，“用正式、学术的语气写这个”）。

### 处理细微差别

细微差别通常要求模型理解微妙的线索、上下文或隐含意义。

1. **提供丰富的上下文：** 你提供的相关上下文越多，`Claude 4` 就越能理解微妙的含义。这包括背景信息、实体之间的关系或环境设定。

2. **关注具体细节：** 不要要求一般的摘要，而是要求分析承载细微差别的特定元素（例如，“分析作者在第 3 段中对反讽的运用”，“解释角色 A 和 B 对话中微妙的权力动态”）。

3. **使用类比或隐喻：** 有时，在提示中使用类比来解释概念可以帮助模型把握预期的含义或语气。

4. **请求多种解释：** 对于高度模糊的输入，要求 `Claude 4` 提供几种可能的解释，并解释每种情况背后的推理。

```
The following sentence is ambiguous. Please provide 2-3 possible interpretations and explain what makes the sentence ambiguous in each case.
"The quick brown fox jumps over the lazy dog." (Note: This sentence is not ambiguous, use a genuinely ambiguous one)
```

> **基本说明与直接实际影响：** `Claude 4` 处理细微差别的能力与其训练数据和模型架构直接相关。虽然提示可以引导它，但存在固有的局限性。对于需要对微妙的人类情感或复杂的社会动态具有极高敏感性的任务，人工审查或混合 AI-人工工作流程可能仍然是必要的。

## 有效利用系统提示

系统提示是一个强大且常常未被充分利用的工具，用于与 `Claude 4` 交互，尤其是在通过 API 时。它为整个对话或一系列交互中的模型设定了整体行为、个性和约束。与每轮都会变化的用户提示不同，系统提示保持不变。

### 系统提示的最佳实践

1. **定义角色和人设：** 清晰地说明 `Claude 4` 应该扮演谁（例如，“你是一位专业的金融分析师”，“你是一位创意写作助手”）。

2. **设定总体目标或使命：** 说明交互的主要目标（例如，“你的目标是帮助用户集思广益创新的营销策略”，“你的使命是提供准确、简洁的科学论文摘要”）。

3. **设定约束与规则：** 定义适用于所有回复的全局规则（例如，“始终使用正式英语回复”、“绝不泄露个人信息”、“将回复限制在 200 字以内”、“提供事实信息时引用来源”）。

4. **提供背景知识：** 包含模型在整个交互过程中需要保留的基本背景信息（例如，项目详情、公司政策、特定领域知识）。

5. **指定输出格式：** 定义所有回复的首选输出格式（例如，“始终将列表格式化为项目符号”、“在 Markdown 代码块中提供代码示例”）。

#### 深入案例研究：使用系统提示生成一致的技术文档

**背景：**

一家软件公司需要为各种 API 端点生成一致、高质量的技术文档。文档必须遵循特定结构，保持正式语气，并遵守内部风格指南。

**问题：**

手动编写文档耗时且不一致。为每个部分使用标准用户提示会导致文档不同部分和不同 API 端点之间在语气、格式和指南遵守方面存在差异。

**解决方案：**

实施一个使用 `Claude 4` API 的工作流程，其中详细的系统提示强制执行文档标准，而用户提示为每个部分或端点提供具体细节。

**步骤 1：设计系统提示。**

创建一个全面的系统提示，定义角色、使命、约束和所需的输出格式。

```
You are an AI Technical Documentation Specialist for [Company Name].

Your mission is to generate clear, accurate, and consistent technical documentation for our API endpoints based on the information provided by the user.

**Constraints and Rules:**

*   Maintain a formal, objective, and professional tone at all times.
*   Use standard US English spelling and grammar.
*   Adhere strictly to the following Markdown structure for each endpoint:
*   ### [Endpoint Name]
*   **Description:** [Brief description of the endpoint's purpose]
*   **Endpoint URL:** `[URL path]`
*   **Method:** `[HTTP Method - e.g., GET, POST]`
*   **Request Parameters:**
*   Use a Markdown table with columns: `Parameter | Type | Required | Description`
*   If no parameters, state "None".
*   **Response:**
*   Describe the expected successful response, including status codes.
*   Provide a JSON example in a Markdown code block.
*   **Error Responses:**
*   Describe common error responses (e.g., 400 Bad Request, 401 Unauthorized, 404 Not Found), including status codes and expected error structure.
*   Provide JSON examples for common errors.
*   Do not include conversational filler. Start directly with the documentation content.
*   If information provided is insufficient to complete a section, state clearly which information is missing.

**Background Knowledge:**

*   Our standard base URL is `https://api.[companyname].com/v1`. Endpoint URLs should be relative paths unless otherwise specified.
*   Common data types include `string`, `integer`, `boolean`, `array`, `object`.
*   Required parameters should be marked with "Yes" in the table. Optional with "No".
```

**步骤 2：设计用户提示。**

创建用户提示，为正在记录的端点提供具体数据。

```
Generate documentation for the following API endpoint:

Endpoint Name: Get User Profile

Description: Retrieves the profile information for a specific user.

Endpoint URL: /users/{user_id}

Method: GET

Request Parameters:

*   Parameter: user_id

Type: integer

Required: Yes

Description: The unique identifier of the user.

Response:

*   Status Code: 200 OK
*   Description: User profile details.
*   Example JSON:

```json

{

    "id": 123,

    "username": "johndoe",

    "email": "john.doe@example.com",

    "created_at": "2023-01-15T10:00:00Z"

}

```

Error Responses:

*   404 Not Found: User with the specified ID does not exist.

```json

{

    "error": "User not found"

}

```

*   401 Unauthorized: User is not authenticated.

```json

{

    "error": "Unauthorized"

}

```
```

**步骤 3：发送 API 调用。**

在会话开始时发送一次系统提示（如果使用有状态 API），或者在每个用户提示中包含它（如果使用无状态 API，这很常见）。然后为每个端点发送用户提示。

**预期的 `Claude 4` 输出（针对示例用户提示）：**

```markdown
### Get User Profile

**Description:** Retrieves the profile information for a specific user.

**Endpoint URL:** `/users/{user_id}`

**Method:** `GET`

**Request Parameters:**

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| user_id | integer | Yes | The unique identifier of the user. |

**Response:**

*   Status Code: 200 OK
*   Description: User profile details.
*   Example JSON:

```json

{

    "id": 123,

    "username": "johndoe",

    "email": "john.doe@example.com",

    "created_at": "2023-01-15T10:00:00Z"

}

```

**Error Responses:**

*   404 Not Found: User with the specified ID does not exist.

```json

{

    "error": "User not found"

}

```

*   401 Unauthorized: User is not authenticated.

```json

{

    "error": "Unauthorized"

}

```
```

**原理说明：**

系统提示充当持久指南，确保生成的每一份文档都符合公司对结构、语气和格式的具体要求，无论用户提示中提供了哪些具体的端点细节。这显著提高了文档的一致性，并减少了大量后期编辑的需要。

> **深入分析：你知道吗？：** 虽然系统提示在设定整体行为方面功能强大，但它们并不能保证完全防止“越狱”或偏离，尤其是在面对对抗性提示时。然而，对于像一致内容生成这样的标准、非恶意用例，一个精心设计的系统提示是非常有效的。

### 自我纠正与对抗性提示

高级用户可以设计提示，鼓励 `Claude 4` 批评其自身输出，或测试提示对潜在故障的鲁棒性。

#### 实施自我纠正

自我纠正涉及要求模型根据一组标准评估其初始响应，然后在必要时进行修订。

**分步流程：用于摘要准确性的自我纠正**

目标：确保生成的摘要准确反映源文本并满足特定约束。

**步骤 1：生成初始输出。**

提示 `Claude 4` 执行任务（例如，摘要）。

```
Please summarize the following article:

[Article Text]

Summary:
```

**步骤 2：提供批评指令。**

在后续提示中（或作为多轮交互的一部分），要求 `Claude 4` 根据标准评估其先前的摘要。

```
Here is the summary you just generated:

[Generated Summary]

Here is the original article again:

[Article Text]

Please review your summary and critique it based on the following points:

1.  Does the summary accurately capture the main points of the article?
2.  Is any crucial information missing from the summary?
3.  Is any information in the summary factually incorrect based on the article?
4.  Does the summary adhere to the requested length/conciseness?

Provide your critique first, then provide a revised summary if necessary.

Critique:
```

**步骤 3：根据批评请求修订。**

根据 `Claude 4` 生成的批评，然后你可以请求修订后的摘要。通常，步骤 2 就足够了，因为模型被指示在批评后提供修订后的摘要。

**预期的 `Claude 4` 输出（在“Critique:”之后）：**

### 评析：

1. 是的，摘要抓住了要点。

2. 不，没有遗漏关键信息。

3. 不，信息在事实上是正确的。

4. 是的，摘要简洁且长度合理。

### 修订后的摘要：

[如果评析指出了问题，修订后的摘要将出现在此处。如果没有，可能会说明原始摘要已足够，或为清晰起见稍作改写。]

### 理由阐述：

此技术利用了模型理解指令和评估文本的能力。通过要求模型根据特定标准来评析其自身工作，你创建了一个反馈循环，可以捕捉错误、遗漏或风格问题，从而在无需人工审阅初稿的情况下，获得更高质量的最终输出。

### 对抗性提示（用于鲁棒性测试）

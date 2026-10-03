
在列表 6-2 中，`TechSupportBot.java` 实例化了 `ChatGPTClientForQAandModeration.java`，该类（正如我们之前所述）与我们之前使用的 `ChatGPTClient` 类非常相似。`ChatGPTClientForQAandModeration.java` 的完整源代码显示在列表 6-3 中。

```
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.OutputStream;
import java.net.HttpURLConnection;
import java.net.URL;
import java.util.ArrayList;
import java.util.List;

public class ChatGPTClientForQAandModeration {
    //    //
    //  OpenAI 参数，我们已知如何使用
    //    //
    String openAIKey = "";
    String endpoint = "https://api.openai.com/v1/chat/completions";
    String model = "gpt-4";
    float temperature = 1.0f;
    int max_tokens = 256;
    float top_p = 1.0f;
    int frequency_penalty = 0;
    int presence_penalty = 0;
    String systemMessage = null;
    String initialInstructionsToChatGPT = null;
    //    //
    // 构造函数需要传递来自 FAQ.txt 文件的内容以及系统消息
    //    //
    public ChatGPTClientForQAandModeration(String systemMessage, String initialInstructionsToChatGPT) {
        this.systemMessage = systemMessage;
        this.initialInstructionsToChatGPT = initialInstructionsToChatGPT;
    }

    public String sendMessageFromDiscordUser(String discordMessageText) {
        String answerFromChatGPT = "";
        List<Message> messages = new ArrayList<>();
        messages.add(new Message("system", systemMessage));
        messages.add(new Message("user", initialInstructionsToChatGPT));
        messages.add(new Message("user", discordMessageText));
        String jsonInput = null;
        try {
            ObjectMapper mapper = new ObjectMapper();
            Chat chat = Chat.builder()
                .model(model)
                .messages(messages)
                .temperature(temperature)
                .maxTokens(max_tokens)
                .topP(top_p)
                .frequencyPenalty(frequency_penalty)
                .presencePenalty(presence_penalty)
                .build();
            jsonInput = mapper.writeValueAsString(chat);
            System.out.println(jsonInput);
        } catch (JsonProcessingException e) {
            e.printStackTrace();
        }
        try {
            URL url = new URL(endpoint);
            HttpURLConnection connection = (HttpURLConnection) url.openConnection();
            connection.setRequestMethod("POST");
            connection.setRequestProperty("Content-Type", "application/json");
            connection.setRequestProperty("Authorization", "Bearer " + openAIKey);
            connection.setDoOutput(true);
            OutputStream outputStream = connection.getOutputStream();
            outputStream.write(jsonInput.getBytes());
            outputStream.flush();
            outputStream.close();
            int responseCode = connection.getResponseCode();
            if (responseCode == HttpURLConnection.HTTP_OK) {
                BufferedReader reader = new BufferedReader(new InputStreamReader(connection.getInputStream()));
                StringBuilder response = new StringBuilder();
                String line;
                while ((line = reader.readLine()) != null) {
                    response.append(line);
                }
                reader.close();
                // 打印响应
                answerFromChatGPT = extractAnswerFromJSON(response.toString());
                System.out.println(answerFromChatGPT);
            } else {
                System.out.println("Error: " + responseCode);
            }
            connection.disconnect();
        } catch (IOException e) {
            e.printStackTrace();
        }
        return answerFromChatGPT;
    }
    //    //
    // 我们只对 JSON 响应中的 "message.content" 感兴趣
    // 所以这里有一个简单的方法来提取它
    //    //
    public String extractAnswerFromJSON(String jsonResponse) {
        String chatGPTAnswer = "";
        try {
            // 创建 ObjectMapper 实例
            ObjectMapper objectMapper = new ObjectMapper();
            // 解析 JSON 字符串
            JsonNode rootNode = objectMapper.readTree(jsonResponse);
            // 提取 "content" 参数
            JsonNode contentNode = rootNode.at("/choices/0/message/content");
            chatGPTAnswer = contentNode.asText();
            System.out.println("Content: " + chatGPTAnswer);
        } catch (Exception e) {
            e.printStackTrace();
        }
        return chatGPTAnswer;
    }
}
```

Listing 6-3

`ChatGPTClientForQAandModeration.java` 需要注意的一个重要事项是，在构造函数中，我们发送了常见问题内容的完整字符串以及我们将提供给系统的消息本身。

```
public ChatGPTClientForQAandModeration(String knowledgeBaseFileContents, String systemMessage) {
    this.knowledgeBaseFileContents = knowledgeBaseFileContents;
    this.systemMessage = systemMessage;
}
```

这样，在我们构建了 `ChatGPTClientForQAandModeration.java` 类之后，我们可以重用已经构建的对象来回答用户的单个问题。

每当在我们的 Discord 频道中发布一个问题，`TechSupportBot.java` 将会从 `ChatGPTClientForQAandModeration.java` 调用 `sendMessageFromDiscordUser()` 方法。在这个方法中，我们将执行所有必要的常规操作，以调用 Chat 端点。

### 使用 JSONPath 快速从 JSON 文件中提取内容

有时，为了从 JSON 文件中提取单个节点，编写必要的代码可能会有些混乱。因此，我编写了一个简单的方法，使用 JSONPath 来提取由 Chat 端点返回的 JSON 文件中的“message.content”节点。所有操作都通过这一行代码完成：`JsonNode contentNode = rootNode.at("/choices/0/message/content");`

在我看来，JSONPath 在从 JSON 文件中提取单个节点或节点组方面非常高效，但表达式本身以及必要的语法可能和正则表达式一样难以阅读。所以，如果你之前从未使用过 JSONPath，或者需要帮助编写表达式，那么和 ChatGPT 进行结对编程吧！

### 运行我们的智能问答机器人：TechSupportBot.java

现在，让我们运行我们新改进的问答 Java Discord 机器人，`TechSupportBot.java`。在执行应用程序后，请确保返回到您的 Discord 服务器，并开始提问。图 6-1 展示了机器人的运行情况。

![](img/chatgpt-for-java-607613_1_En_6_Fig1_HTML.png)

一张 Discord 页面截图，其中问答频道已打开。Java Chat G P T 和问答机器人的消息在对话中给出。

图 6-1

与我们的智能 DISCORD 问答机器人 `TechSupportBot.java` 列表 6-4 展示了我们与 Discord 机器人的对话。

**我**：嗨，我是这个频道的新人。我能问些什么问题？

**问答机器人**：你好！欢迎来到我们的支持频道。在这里，你可以问我们任何与 Crooks 银行移动应用相关的问题，例如：1. 如何安装和设置应用。2. 如何在应用中浏览不同的功能，如进行交易、账单支付、支票存款等。3. 与应用的安全性和安全性相关的问题。4. 如果你在使用我们的应用时遇到任何问题，我们可以提供帮助。5. 与应用相关的任何费用问题。不要犹豫，问我们任何与我们的服务相关的问题！我们在这里帮助你。

**我**：我有一部旧的黑莓手机，这个应用支持我的设备吗？

**问答机器人**：很抱歉给您带来不便，但目前 Crooks 银行移动应用仅适用于 iOS 和 Android 设备。它不支持黑莓或其他操作系统。您可以通过手机浏览器访问我们的网站来管理您的银行账户。

**我**：那么，如果我使用 iPhone，我该如何设置这个应用？

**问答机器人**：当然，以下是您如何在 iPhone 上设置 Crooks 银行移动应用的步骤：1. 打开 iPhone 上的 App Store。2. 在顶部的搜索栏中，输入“Crooks 银行移动应用”并点击“搜索”。3. 一旦您在搜索结果中看到应用，只需点击“获取”按钮下载即可。4. 应用下载完成后，点击“打开”。5. 在首次启动时，您需要同意我们的条款和条件。6. 如果您是 Crooks 银行的现有成员，可以使用您的在线银行用户 ID 和密码登录。如果您是新成员，则需要注册一个账户。7. 登录后，您可以为将来更快、更安全地登录设置 Touch ID 或 Face ID。8. 现在，您可以使用 Crooks 银行移动应用来管理您的财务、支付账单、进行交易等！请确保您定期更新应用以访问新功能和改进。如果在设置过程中遇到任何挑战，请通过应用的支持功能联系我们或拨打我们的客户服务电话。

列表 6-4

我们与智能问答 Discord 机器人的第一次对话

## 我们取得的巨大成就……但有一点小瑕疵

好的，如果你退后一步审视我们迄今为止所取得的成就，你应该意识到我们所面对的简直是一项无与伦比的成就。我们有以下这些：

+   由几个类组成的系统，允许用户输入问题，并获取有关如何使用我们移动应用的问题和答案。

+   使用一个简单的文本文件，我们可以教会我们的机器人如何回答用户的问题。这可以由公司中的任何人编辑，并可以用作知识库，以帮助机器人每天提高智能。这是了不起的事情。

+   系统允许客户使用自然语言输入问题，机器人会为他们提供智能回答。猜猜看？客户不喜欢阅读常见问题解答——尤其是特别长的那些。然而，使用这个系统，他们不需要这么做！他们只需提出与他们相关的问题即可。

所以，尽管我们已经取得了所有这些成就，但我们不能忽视一个巨大的缺陷。在列表 6-4 中，机器人对用户说：“一旦您登录，您可以为未来的快速、安全登录设置 Touch ID 或 Face ID。”不，不，不！坏机器人！如果您没有完全阅读常见问题解答文件，请允许我解释这里出了什么问题：

1. 列表 6-1 中的 `FAQ.txt` 文件明确指出 Crooks Bank 移动应用是一个移动应用。目前，Touch ID 只能在苹果的桌面和笔记本电脑上使用。所以这甚至都不合理。

2. `FAQ.txt` 文件完全没有提到移动应用的身份验证中使用的 Face ID。

所以，不幸的是，ChatGPT 在编造一些根本不真实的事情，并假设某些功能存在，而实际上并不存在。因此，为了真正的技术支持，这是绝对不可接受的。

那么，我们该如何解决这个问题？在阅读下一节之前，先思考一下你如何解决这个问题。

## 更新系统消息到 ChatGPT 并再次尝试

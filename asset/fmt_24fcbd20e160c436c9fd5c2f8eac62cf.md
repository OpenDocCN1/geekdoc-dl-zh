
+   `slf4j-api-<VERSION>.jar`

因此，列表 3-14 和 3-15 是 `Maven pom.xml` 和 `Gradle build.gradle` 文件中必要的片段（使用我测试的版本），以便构建一切。

```
<dependencies>
    <!-- Gson 库 -->
    <dependency>
        <groupId>com.google.code.gson</groupId>
        <artifactId>gson</artifactId>
        <version>2.10.1</version>
    </dependency>
    <!-- Kotlin 标准库 -->
    <dependency>
        <groupId>org.jetbrains.kotlin</groupId>
        <artifactId>kotlin-stdlib</artifactId>
        <version>1.6.20</version>
    </dependency>
    <dependency>
        <groupId>org.jetbrains.kotlin</groupId>
        <artifactId>kotlin-stdlib-jdk8</artifactId>
        <version>1.6.20</version>
    </dependency>
    <!-- OkHttp 库 -->
    <dependency>
        <groupId>com.squareup.okhttp3</groupId>
        <artifactId>okhttp</artifactId>
        <version>4.11.0</version>
    </dependency>
    <!-- Okio 库 -->
    <dependency>
        <groupId>com.squareup.okio</groupId>
        <artifactId>okio</artifactId>
        <version>3.2.0</version>
    </dependency>
    <dependency>
        <groupId>com.squareup.okio</groupId>
        <artifactId>okio-jvm</artifactId>
        <version>3.2.0</version>
    </dependency>
    <!-- Slack SDK 库 -->
    <dependency>
        <groupId>com.slack.api</groupId>
        <artifactId>slack-api-client</artifactId>
        <version>1.30.0</version>
    </dependency>
    <dependency>
        <groupId>com.slack.api</groupId>
        <artifactId>slack-api-model</artifactId>
        <version>1.30.0</version>
    </dependency>
    <!-- SLF4J 日志门面 -->
    <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-api</artifactId>
        <version>2.0.7</version>
    </dependency>
</dependencies>
```

列表 3-14

`Maven pom.xml`

```
dependencies {
    // Gson 库
    implementation 'com.google.code.gson:gson:2.10.1'
    // Kotlin 标准库
    implementation 'org.jetbrains.kotlin:kotlin-stdlib:1.6.20'
    implementation 'org.jetbrains.kotlin:kotlin-stdlib-jdk8:1.6.20'
    // OkHttp 库
    implementation 'com.squareup.okhttp3:okhttp:4.11.0'
    // Okio 库
    implementation 'com.squareup.okio:okio:3.2.0'
    implementation 'com.squareup.okio:okio-jvm:3.2.0'
    // Slack SDK 库
    implementation 'com.slack.api:slack-api-client:1.30.0'
    implementation 'com.slack.api:slack-api-model:1.30.0'
    // SLF4J 日志门面
    implementation 'org.slf4j:slf4j-api:2.0.7'
}

compileKotlin {
    kotlinOptions {
        jvmTarget = "1.8"
    }
}

compileTestKotlin {
    kotlinOptions {
        jvmTarget = "1.8"
    }
}
```

列表 3-15

`Gradle build.gradle`

现在我们已经拥有了访问令牌以及所有必要的依赖项，接下来让我们看看访问频道并获取指定时间范围内的所有聊天记录所需的代码。出于明显的原因，我们想要获取频道中每条帖子的用户名、时间戳和消息内容。

### 使用 `ChannelReaderSlackBot.java` 从 Slack 读取消息

列表 3-16 是一个简单的 Java Slack Bot，它能够获取指定时间段内频道中每条帖子的用户名、时间戳和消息内容。

```
import com.slack.api.Slack;
import com.slack.api.methods.MethodsClient;
import com.slack.api.methods.request.conversations.ConversationsHistoryRequest;
import com.slack.api.methods.response.conversations.ConversationsHistoryResponse;
import com.slack.api.methods.request.users.UsersInfoRequest;
import com.slack.api.methods.response.users.UsersInfoResponse;
import com.slack.api.model.Message;
import com.slack.api.model.User;
import com.slack.api.model.block.LayoutBlock;
import java.time.*;
import java.util.Collections;
import java.util.List;

public class ChannelReaderSlackBot {
    private static final String SLACK_BOT_TOKEN = "YOUR_SLACK_API_TOKEN";

    public static void main(String[] args) {
        Slack slack = Slack.getInstance();
        MethodsClient methods = slack.methods(SLACK_BOT_TOKEN);
        String channelId = "YOUR_CHANNEL_ID";
        LocalDateTime startTimeUTC = LocalDateTime.of(2023, Month.AUGUST, 3, 10, 0);
        LocalDateTime endTimeUTC = LocalDateTime.of(2023, Month.AUGUST, 12, 15, 0);
        long startTime = startTimeUTC.atZone(ZoneOffset.UTC).toEpochSecond();
        long endTime = endTimeUTC.atZone(ZoneOffset.UTC).toEpochSecond();
        ConversationsHistoryRequest request = ConversationsHistoryRequest.builder()
            .channel(channelId)
            .oldest(String.valueOf(startTime))
            .latest(String.valueOf(endTime))
            .build();
        try {
            ConversationsHistoryResponse response = methods.conversationsHistory(request);
            if (response != null && response.isOk()) {
                List<Message> messages = response.getMessages();
                Collections.reverse(messages);
                for (Message message : messages) {
                    String userId = message.getUser();
                    String timestamp = formatTimestamp(message.getTs());
                    UsersInfoRequest userInfoRequest = UsersInfoRequest.builder()
                        .user(userId)
                        .build();
                    UsersInfoResponse userInfoResponse = methods.usersInfo(userInfoRequest);
                    if (userInfoResponse != null && userInfoResponse.isOk()) {
                        User user = userInfoResponse.getUser();
                        System.out.println("用户: " + user.getName());
                        System.out.println("时间戳: " + timestamp);
                        System.out.println("消息: " + message.getText());
                        System.out.println();
                    }
                }
            } else {
                System.out.println("获取消息失败: " + response.getError());
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    private static String formatTimestamp(String ts) {
        double timestamp = Double.parseDouble(ts);
        Instant instant = Instant.ofEpochSecond((long) timestamp);
        LocalDateTime dateTime = LocalDateTime.ofInstant(instant, ZoneOffset.UTC);
        return dateTime.toString();
    }
}
```

列表 3-16

`ChannelReaderSlackBot.java`

当然，你应该将 `YOUR_SLACK_API_TOKEN` 替换为你的实际 Slack API 令牌，将 `YOUR_CHANNEL_ID` 替换为你想要读取消息的 Slack 通道的 ID。

如果你想做一些非常基础的事情，实际上 Slack Java API 的使用相当简单。在执行任何操作之前，你需要使用静态调用 `Slack.getInstance()` 方法来获取 `Slack` 类的实例。这连接到底层的 Slack API 基础设施，允许你与公开的方法交互并检索我们想要的信息。

接下来，我们需要通过调用 `slack.methods()` 方法来获取 `MethodsClient` 类的实例，我们提供我们的访问令牌。

为了检索聊天历史，我们使用 `ConversationsHistoryRequest` 类，这是 Slack API 提供的另一个类。在这里，你需要做的就是指定所需的通道 ID、最早的时间戳和最新的时间戳，以定义聊天历史的日期范围。在这个例子中，我们检索了从 2023 年 8 月 3 日 10:00 到 2023 年 8 月 12 日 15:00 的消息。简单易行。

列表 3-17 展示了执行 `ChannelReaderSlackBot.java` 后的输出，这里进行了截断，因为您已经在本章前面的列表 3-5 中看到了完整的文本。

```
Fatima [2023-08-11T09:04:20]：大家好，我有一个紧急问题要讨论。我刚和一个客户通完电话，他们一加载应用就会崩溃。他们真的很沮丧。我们能尽快解决这个问题吗？:tired_face:
Keith [2023-08-11T09:04:35]：谢谢你把这个问题带到我们的注意下，Fatima。让我们立即着手解决这个问题。John，由于我们的架构师今天因病缺席，你能负责调查这个问题吗？
John [2023-08-11T09:04:52]：当然可以，Keith。我会深入代码库，看看是否能找到导致崩溃的潜在原因。
John [2023-08-11T09:05:30]：Fatima，你能从客户那里收集一些额外的信息吗？请他们说明具体的设备、操作系统以及他们可能安装的任何更新……
```

列表 3-17

执行 `ChannelReaderSlackBot.java` 的输出

## 留给读者的练习

因此，显然我们还可以做几件额外的事情，这些步骤将留给您（读者）来完成，例如：

+   使 `ChatGPTClient.java`（相关类）对新手用户更加安全。例如，对于 ChatGPT，top P 参数的有效值仅在 0 到 1 之间。如果用户指定的任何内容超出了任何有效值的范围，`Chat.java` 类的构造函数应该抛出异常。

+   将 `ChannelReaderSlackBot.java` 中读取 Slack 消息的代码与 `ChatGPTClient.java` 连接起来，以便抓取消息并获取摘要成为一个单一的过程。

+   向 Slack 机器人本身添加更多功能，例如添加命令，以便频道中的任何人都可以请求摘要。在当前状态下，机器人不会在频道中发布任何内容。然而，机器人的“用户界面”就是频道本身；因此，应该有人能够通过输入命令（例如请求摘要）与 Slack 机器人进行交互。

+   确保机器人不会使糟糕的情况变得更糟。每当机器人提供摘要时，它都不应该在频道本身发布，因为这可能会给已经嘈杂的情况增加很多噪音。最佳实践是让机器人向请求摘要的人（或你创建的任何新命令）发送私密消息。

## 结论

在本章中，我们讨论了人工智能在当今企业中可以应用的多种实用方式之一。我们展示了如何通过利用构建者模式来改进我们的 `ChatGPTClient.java` 应用程序，从而使你的类构建比上一章更加灵活。

然而，最值得注意的是，我们讨论了真正的“提示工程”是什么，通过讨论提示工程不能仅仅通过向 ChatGPT 单独输入文本来完成。为了正确和有效地进行提示工程，你绝对需要理解 ChatGPT API 所有输入参数的后果。

利用我们关于提示工程的知识，我们能够成功地获取任何提供给我们的大量文本的摘要。最后，我们看到了运行一个自动机器人从任何 Slack 频道程序化地抓取消息所需的代码，如果我们指定一个有效的日期范围的话。

在本章（以及上一章）中，我们一直在使用 OpenAI API 的 Chat Completions 端点。在下一章，我们将通过实验 Whisper 和 DALL·E 端点来拓展可能性的边界。

© 作者（们），独家授权给 APress 媒体公司，Springer Nature 部分版权所有 2024B. HopkinsChatGPT for Java[`doi.org/10.1007/979-8-8688-0116-7_4`](https://doi.org/10.1007/979-8-8688-0116-7_4)

# 4. 多模态 AI：使用 Whisper 和 DALL·E 3 创建播客可视化器


![image](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_below.png)

确保数据隐私和合规性是使用 ChatGPT 等 AI 进行定性研究的关键方面。通过匿名化数据、获得知情同意、遵守数据保护法、确保存储安全、理解 OpenAI 的政策以及保持报告的透明度，您保护了您的参与者并维护了您研究的完整性。

在下一节中，我们将继续探讨有效的提示工程，我们将探讨如何创建特定的提示，以引导 ChatGPT 提供与您的研究目标一致的准确、有洞察力的回答。

## 章节要点

+ 研究人员可以使用默认的 GPT 模型或构建定制的 GPT 来在定性数据分析中应用 ChatGPT。
+ 默认 GPT 模型易于访问，需要的技术技能最少，适合一般定性任务。
+ 定制 GPT 可以通过提供特定指令来进行定制分析，而无需编程或 API。
+ 正确的数据准备——包括清理和格式化——对于准确的 AI 辅助定性分析至关重要。
+ 将大型数据集分解成小块，可以适应 ChatGPT 的令牌限制，并保持分析上下文。
+ 确保数据隐私和合规性涉及匿名化数据、获得知情同意并遵守数据保护法。
+ 研究人员必须实施数据安全措施，如加密和访问控制，以保护 AI 分析过程中的敏感数据。
+ 透明度和道德报告需要记录 AI 的作用，承认其局限性，并确保人类判断引导研究结果。

## 第十章

![image](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_corner_decoration_left.png) | | ![image](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_corner_decoration_right.png)
| --- | --- | --- |

![image](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_above.png)

# 使用 ChatGPT 和 QualCoder 进行逐步定性数据分析

![image](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_below.png)

本节提供了一个全面、易于遵循的逐步指南，用于使用 ChatGPT 进行 AI 辅助开放式编码。无论您是采用演绎法还是归纳法，本指南都将指导您进行访谈记录的清理和准备、设置 ChatGPT、创建有效的提示以及将结果与 QualCoder 等定性分析软件集成。

本章对于确保您的分析全面、透明和有效至关重要，同时利用 AI 的力量，同时保持研究者的洞察力。

![image](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_corner_decoration_left.png) | | ![image](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_corner_decoration_right.png)
| --- | --- | --- |

![image](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_above.png)

# 第 1 步：清理访谈记录

![image](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_below.png)

### 目标

在使用 ChatGPT 进行定性数据分析之前，请确保您的数据是干净的、匿名的，并且格式正确（图 10.1）。

### 流程

1. **删除不必要的文本**
   - 仔细阅读访谈记录，并删除可能干扰分析的任何无关信息。这包括：
     - 填充词：像“嗯”、“啊”和其他口头填充词。
     - 无意义短语：不贡献于研究问题的短语，如无关评论或中断。
     - 时间戳/访谈者提示：如果记录包括时间戳、访谈者问题或提示，而这些对于分析不是必需的，则删除或最小化它们。

2. **匿名化敏感信息**
   - 为了保护参与者的隐私，删除或替换任何个人标识符，如姓名、公司信息或地理细节。
   - 用通用标签替换敏感细节：
     - 示例：将“来自 ABC 公司的约翰·史密斯”替换为“来自公司 A 的参与者 1”。
   - 如果您正在使用多个访谈，请确保每个参与者在整个数据集中有一个一致的标识符（例如，“参与者 1”），以确保清晰性和匿名性。

3. **确保数据结构适合 AI**
   - 明确区分访谈者和参与者。例如：
     - 访谈者：“你对使用 VR 进行团队会议有何感受？”
     - 参与者：“我认为这既令人兴奋又具有挑战性。”

T HIS STEP ENSURES THAT ChatGPT focuses on the relevant participant responses for analysis as you can see in the hypothetical interview example in the preceding sections in Chapter 4.

图 10.1. 清理访谈记录

![公司图表描述自动生成](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-image012.png)

![图片](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_corner_decoration_left.png) | | ![图片](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_corner_decoration_right.png)
| --- | --- | --- |

![图片](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_above.png)

# 第 2 步：设置 ChatGPT 以进行定性数据分析

![图片](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_below.png)

### 目标

配置 ChatGPT 以在定性数据分析中有效使用，无论是使用默认的 GPT 模型还是构建适合你研究的自定义 GPT（图 10.2）。

### 处理过程

1. **选择你的方法**
   - 默认 GPT 模型：对于大多数研究人员来说，通过 OpenAI 网络界面使用默认的 GPT-4 模型就足够了。这种方法需要最少的设置，非常适合一般定性分析任务。
   - 自定义 GPT：如果你的研究需要高度特定的编码或涉及需要更深入定制的复杂数据集，考虑在高级 ChatGPT 版本中构建自定义 GPT 模型。此选项允许你使用特定的数据集和提示来个性化模型，从而产生更符合需求的输出。

2. **配置模型**
   - 对于这两种方法，确保你为你的定性研究背景配置 ChatGPT，并提供相关背景信息、编码框架或先前编码的数据，以便针对你的特定需求进行微调。

3. **管理令牌限制**
   - 注意令牌限制（即 ChatGPT 在单个查询中可以处理的单词或字符数）。如果需要，将较大的访谈记录分成较小的部分以提高处理效率。

注意：虽然可以通过应用程序编程接口（API）集成构建高度特定的自定义 GPT，但本书专注于利用 ChatGPT 平台直接提供的默认和高级自定义 GPT 功能。因此，通过 API 构建和部署自定义 GPT 的过程超出了本书的范围，使我们能够专注于 ChatGPT 界面内易于访问、用户友好的应用。

图 10.2. 设置 ChatGPT 以进行定性数据分析

![自动生成中等置信度的图表描述](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-image011.png)

![图片](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_corner_decoration_left.png) | | ![图片](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_corner_decoration_right.png)
| --- | --- | --- |

![图片](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_above.png)

# 第 3 步：定义主题并为演绎或归纳分析开发提示

![图片](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_below.png)

### 目标

根据你选择的定性分析方法（演绎或归纳）（图 10.3）制定生成初始编码的策略。

### 归纳主题分析：预定义主题和子主题

1. **识别预定义主题**
   - 回顾为你的研究提供信息的理论框架或文献，并确定与研究相关的关键主题和子主题。例如：
     - 主题：生产力，团队动态，情感福祉。
     - 子主题：生产力提高，协作挑战，虚拟工具带来的压力。

2. **开发基于主题编码的提示**
   - 创建指示 ChatGPT 在定义的主题内搜索特定代码的提示。例如：
     - 提示：“在这份记录中识别与生产力相关的任何陈述。关注提及的生产力提高或降低，并解释参与者如何描述这些变化。”

3. **精炼**
   - 在收到 ChatGPT 的初始代码后，根据响应质量对提示进行细化或修改，确保 AI 始终专注于您预定义的主题。

### 归纳分析：从数据生成主题

1. **无预定义主题**
   - 在归纳方法中，让数据自己说话。而不是强加预定义的主题，ChatGPT 将探索原始数据以生成自然出现的代码和主题。

2. **开发开放式提示**
   - 使用允许对数据进行开放式探索的提示。例如：
     - 提示：“分析这份记录并识别任何重复出现的想法或模式。关注与团队协作和 VR 使用中的情感反应相关的概念。”

3. **重复过程**
   - 审查 ChatGPT 的初始输出，并调整你的提示以关注似乎最相关的出现想法。你可能需要运行多次迭代来探索数据中的不同角度。

图 10.3. 定义主题和开发分析提示

![自动生成的流程描述图](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-image017.png)

以下部分说明了 ChatGPT 如何根据预定义的主题区域和结构化的演绎主题分析，从访谈记录的每个部分识别相关代码。

### ChatGPT 提示示例

**指令：**

你被要求使用预定义的主题框架对访谈记录进行演绎主题分析。你的目标是识别与提供的主题和子主题相对应的记录中的相关代码。对于每个识别出的代码，提取支持它的记录中的确切引语。

请按照以下步骤操作：

1. **仔细阅读访谈记录**
   - 仔细阅读整个记录，以了解背景和内容。

2. **使用预定义的主题框架**
   - 在分析时，以提供的主题和子主题作为指南。

3. **识别相关代码**
   - 对于每个主题和子主题，识别在记录中明显的代码。
   - 代码应该是简洁的短语，捕捉与主题相关的关键想法或概念。

4. **提取确切引语**
   - 对于每个识别出的代码，找到并提取从记录中展示该代码的确切引语（引语）。
   - 确保引用准确，并包含任何相关背景。

5. **组织您的发现**
   - 以结构化格式展示您的结果，按主题和子主题组织。
   - 在每个子主题下，列出已识别的代码及其支持性引用。

6. **确保准确性和相关性**
   - 确保所有代码和引用直接与主题和子主题相关。
   - 避免引入预定义框架中未包含的新主题。

以下是为您提供的预定义主题框架供参考。

**预定义主题框架：**

1. **沟通与互动**
   - 重点关注：VR 如何影响团队内部和团队成员之间的沟通。
   - 子主题：
     - 沟通的清晰度
     - 协作便捷性
     - 非正式与正式互动
     - VR 中的非言语线索

2. **团队凝聚力和关系**
   - 重点关注：VR 对团队动态和人际关系的效应。
   - 子主题：
     - 团队凝聚力
     - 社交联系
     - 建立信任
     - 远程团队整合

3. **生产力和工作流程**
   - 重点关注：VR 如何影响远程工作环境中个人和团队的生产力。
   - 子主题：
     - 任务效率
     - 重点关注
     - 工作流程管理
     - VR 中的多任务处理

4. **情感和心理影响**
   - 重点关注：使用 VR 作为工作工具的心理和情感影响。
   - 子主题：
     - 压力
     - 数字疲劳
     - 认知负荷
     - 沉浸过载
     - 孤独感或存在感

5. **适应和学习曲线**
   - 重点关注：在职场中采用和适应 VR 技术的容易程度或难度。
   - 子主题：
     - 培训
     - 学习挑战
     - 技能获取
     - 公司支持

6. **对未来使用的感知**
   - 重点关注：员工对 VR 在远程工作中长期可行性和未来的看法。
   - 子主题：
     - 可扩展性
     - 长期适应
     - 创新潜力
     - 采用障碍

**访谈记录：**

[请在此行下方插入访谈记录。]

**如何展示您发现示例：**

主题 1：沟通与互动

+ 子主题：沟通的清晰度
  - 代码：通过沉浸式会议提高理解
    - 引用：“自从我们开始使用 VR 以来，我感觉我更好地理解了同事们的想法，因为我们能一起可视化概念。”
+ 子主题：VR 中的非言语线索
  - 代码：缺乏真实面部表情
    - 引用：“有时很难衡量反应，因为化身无法展示真实的面部表情。”

对每个主题和子主题重复此格式。

**备注：**

+ 重点关注质量而非数量；有良好支持的代码比大量薄弱的代码更好。
+ 确保提取的引用直接与代码相关，并提供对主题的明确证据。

![图片](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_corner_decoration_left.png) | | ![图片](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_corner_decoration_right.png)
| --- | --- | --- |

![图片](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_above.png)

# 第 4 步：创建提示并运行编码过程

![图片](img/qualitative-data-analysis-with-chatgpt-and-qualcoder-chapter_title_below.png)

### 目标

通过为每个访谈记录运行定制的提示并保存输出以供进一步分析来执行编码过程（图 10.4）。

### 流程

1. **创建清晰和有针对性的提示**
   - 对于每一份记录，创建与你的研究目标一致的提示。例如，可能的提示包括：
     - 演绎示例：“对于这份记录，识别任何关于团队沟通的引用。关注参与者如何描述他们在使用 VR 时的互动和挑战。”
     - 归纳示例：“识别与参与者体验虚拟会议中的情绪福祉相关的任何新兴主题。总结提到的关键点。”

2. **为每一份记录运行提示**
   - 使用准备好的提示将每一份记录提交给 ChatGPT。确保每次运行后 AI 的输出以结构化格式（如 Word 文档或文本文件）保存。
   - 示例输出：
     - 代码：团队孤立，VR 会议中的专注力提升，学习新工具的压力。
     - 引用：“我发现我在 VR 中工作时有时会感到与团队脱节。”

3. **迭代和验证**
   - 对于每一份记录，你可能需要运行多个提示来探索数据的各个方面（例如，团队动态，情绪反应）。使用迭代提问来细化输出。例如，如果一个代码太宽泛，请要求 ChatGPT 将其分解成更具体的组成部分：
     - 提示：“你能提供更多关于参与者描述‘团队孤立’的不同方式的细节吗？具体有哪些因素导致了这种情况？”

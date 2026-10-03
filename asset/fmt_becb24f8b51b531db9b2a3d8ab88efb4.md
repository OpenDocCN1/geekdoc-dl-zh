
### 主题检测

AssemblyAI 响应 JSON 中的主题检测信息具有以下形式，其中每个检测到的主题在 `summary` 字典中列出，并带有相应的置信度分数。

```py
"iab_categories_result": {
  "status": "success",
  "results: [...]
  "summary": {
      "Sports>CollegeSports>CollegeBasketball": 0.9752611517906189,
      "Sports>Basketball": 0.9687691926956177,
      "Automotive>AutoSafety": 0.7185451984405518,
      "Education>CollegeEducation>PostgraduateEducation": 0.14552389085292816,
      "Automotive>AutoTechnology>AutoSafetyTechnologies": 0.11995891481637955,
      "Automotive>AutoRecalls": 0.11385084688663483,
      "Education>CollegeEducation>UndergraduateEducation": 0.11231876164674759,
      "Sports>CollegeSports": 0.08391721546649933,
      "Sports>Boxing": 0.06388098001480103,
      "Automotive>AutoType>DriverlessCars": 0.02020467445254326,
    }
  },
```

为了将这些信息格式化输出到仪表板，我们使用了 `helpers.py` 中的 `make_html_from_topics()` 函数。这个函数相当复杂，所以我们将看一个概念性的概述，而不是直接看代码，尽管我们鼓励感兴趣的读者点击上面的函数名来查看 GitHub 上的源代码。

`make_html_from_topics()` 首先只隔离 `summary` 字典中的关键字，潜在地过滤掉具有低值的关键字（对应于关键字所标识的主题与文本的相关性）。这给留下了一个列表，如下所示：

```py
['Sports>CollegeSports>CollegeBasketball',
 'Sports>Basketball',
 'Automotive>AutoSafety',
 'Education>CollegeEducation>PostgraduateEducation',
 'Automotive>AutoTechnology>AutoSafetyTechnologies',
 'Automotive>AutoRecalls',
 'Education>CollegeEducation>UndergraduateEducation',
 'Sports>CollegeSports',
 'Sports>Boxing',
 'Automotive>AutoType>DriverlessCars',]
```

然后这个列表通过一个函数传递，这个函数递归地把它变成一个字典，它表示一棵树，如下所示。上面列表中出现的每个主题都是一个节点，上面列表中出现的任何子主题都是它的子节点。每个节点还可能有一个空的子节点（在图中用圆圈中的 N 表示，在字典中用空的键-值对表示），这表示一个特定的主题是一个已识别的主题。这是重要的，因为例如 `CollegeSports` 本身被识别为除了 `CollegeBasketball` 之外的检测到的主题，而 `CollegeBasketball` 是它的孩子。

![](img/86f95737d8151f6c7ff4cf897ac95f48.png)

`make_html_from_topics()` 的其余部分遍历树，将其转换为 HTML，其中每个主题及其子主题递归地列出，给树的每个"层"一个不同的类 - `topic-L0`、`topic-L1`等等。所有紫色节点（即确定出现在音频中的主题）也是另一个类 `istopic` 的一部分，用于为仪表板中的相关文本着色。

![](img/69468949821d74cd571e8c2ab9edee9d.png)

下面的 CSS 提供了每个元素的样式。

```py
.istopic {
color: #6b2bd6;
}

.topic-L0 {
font-size: 30px;
text-indent: 0px;
}

.topic-L1 {
font-size: 25px;
text-indent: 18px;
}

.topic-L2 {
font-size: 20px;
text-indent: 36px;
}

.topic-L3 {
font-size: 15px;
text-indent: 54px;
}
```

CSS 被传递到仪表板中

```py
with open('styles.css', 'r') as f:
    css = f.read()

with gr.Blocks(css=css) as demo:
	# ...
```

主题检测输出示例可在[检测到的主题](#detected-topics)部分找到。

#### 情感分析

AssemblyAI response JSON 中的情感分析信息具有以下形式，其中每个句子被规定为一个 `"POSITIVE"`、`"NEGATIVE"` 或 `"NEUTRAL"` 情感。

```py
"sentiment_analysis_results": [
    {
      "text": "You will never believe what happened to me last week.",
      "start": 1150,
      "end": 4674,
      "sentiment": "NEGATIVE",
      "confidence": 0.5470982193946838,
      "speaker": "A"
    },
    "...",
    {
      "text": "What are you doing this weekend?",
      "start": 98050,
      "end": 99430,
      "sentiment": "NEUTRAL",
      "confidence": 0.8970483541488647,
      "speaker": "A"
    }
  ]
```

为了处理这些数据以显示在我们的仪表板上，我们使用了 `helpers.py` 中的 `make_sentiment_output()` 函数。这个函数简单地遍历上述内容，根据与 `sentiment key` 相关的值，使用 HTML `<mark>` 标记突出显示绿色或红色文本（或者根本不显示）。

```py
def make_sentiment_output(sentiment_analysis_results):
    p = '<p>'
    for sentiment in sentiment_analysis_results:
        if sentiment['sentiment'] == 'POSITIVE':
            p += f'<mark style="{green + to_hex(sentiment["confidence"])}">' + sentiment['text'] + '</mark> '
        elif sentiment['sentiment'] == "NEGATIVE":
            p += f'<mark style="{red + to_hex(sentiment["confidence"])}">' + sentiment['text'] + '</mark> '
        else:
            p += sentiment['text'] + ' '
    p += "</p>"
    return p
```

在[情感分析](#sentiment_analysis)部分可以找到一个示例情感分析输出。

#### 实体检测

AssemblyAI 响应 JSON 中的实体检测信息具有以下形式，其中检测到的实体通过 `text` 被标识为类 `entity_type` 的实体。

```py
"entities": [
    {
      "entity_type": "location",
      "text": "South Boston",
      "start": 12884,
      "end": 13678
    },
    "...",
    {
      "entity_type": "medical_process",
      "text": "physical therapy",
      "start": 80504,
      "end": 81274
    }
  ]
```

为了处理这些数据以显示在我们的仪表板上，我们使用了 `helpers.py` 中的 `make_entity_html()` 函数。它简单地遍历上面的列表，创建一个字典，其中每个键是一个标识的 `entity_type`，其值是该实体类型的每个检测到的实体（例如 `"South Boston"`）的列表，以及上下文转录中的周围单词。如果已识别的实体通过 PII 修订版进行了修订，则文本将替换为 `"[REDACTED]"`。

```py
def make_entity_dict(entities, t, offset=40):
    len_text = len(t)

    d = {}
    for entity in entities:
        s = t.find(entity['text'])
        if s == -1:
            p = None
        else:
            len_entity = len(entity['text'])
            p = t[max(0, s - offset):min(s + len_entity + offset, len_text)]
            p = '... ' + ' '.join(p.split(' ')[1:-1]) + ' ...'
        label = ' '.join(entity['entity_type'].split('_')).title()
        if label in d:
            d[label] += [[p, entity['text']]]
        else:
            d[label] = [[p, entity['text']]]

    return d
```

然后，使用 `helpers.py` 中的 `make_entity_html()` 函数，将这个字典转换成 HTML，类似于上面检测到的主题。该函数在 HTML 列表的最高层以紫色显示每个实体类型，每个实体类型实例在子列表中显示在其下方，被识别的实体以黄色突出显示。

```py
def make_entity_html(d, highlight_color="#FFFF0080"):
    """Input is output of `make_entity_dict`. Creates HTML for Entity Detection info"""
    h = "<ul>"
    for i in d:
        h += f"""<li style="color: #6b2bd6; font-size: 20px;">{i}"""
        h += "<ul>"
        for sent, ent in d[i]:
            if sent is None:
                h += f"""<li style="color: black; font-size: 16px;">[REDACTED]</li>"""
            else:
                h += f"""<li style="color: black; font-size: 16px;">{sent.replace(ent, f'<mark style="background-color: {highlight_color}">{ent}</mark>')}</li>"""
        h += '</ul>'
        h += '</li>'
    h += "</ul>"
    return h
```

实体检测输出示例可在[实体检测](#entity-detection)部分找到。

#### 内容安全

AssemblyAI response JSON 中的内容安全信息具有相对复杂的结构，因此我们将下面的 `"summary"` 信息分离出来：

```py
"content_safety_labels": {
    "...",
    "summary": {
      "accidents": 0.2611353717731301,
      "alcohol": 0.46347422408861444,
      "crime_violence": 0.27030136438470115
    },
}
```

每一个检测到的敏感话题都用一个值列出，该值表示每个话题在文本中的存在程度，范围为 0 到 1。为了准备在我们的仪表板上显示这些信息，我们只需使用 `helpers.py` 中的 `make_content_safety_fig()` 函数，使用 plotly 在图表中绘制这些值


这就是使用[音频智能仪表板](https://huggingface.co/spaces/oconnoob/audio-intelligence-dashboard)对音频文件进行广泛深入分析的全部内容！请随意查看 [AssemblyAI 文档](https://www.assemblyai.com/docs/)以了解以上每个分析的更多信息。

现在我们已经学习了仪表板的用法，让我们学习一下 **Gradio** 是如何工作的，为我们自己构建仪表板做准备。如果你已经熟悉了 Gradio，并想直接实现它，可以跳到[用 Gradio](#building-the-dashboard-ui-with-gradio) 构建仪表板 UI。

## Gradio 简介

在这一部分中，我们将先对 Gradio 进行简要概述，以便在深入研究音频智能仪表板实施之前，了解其结构/理念。

### Gradio 概述

让我们来看一个非常基本的 Gradio 示例，其中我们实现了一个基本情感分析模型的应用程序。

```py
import gradio as gr

def analyze_sentiment(sentence):
    if "good" in sentence:
        return "positive"
    elif "bad" in sentence:
        return "negative"
    else:
        return "neutral"

app = gr.Interface(fn=analyze_sentiment, inputs="text", outputs="label")

app.launch()
```

首先，我们定义了`analyze_sentiment`方法，这是我们的机器学习“模型”，它接受一个句子并返回一个情感分类`"positive"`、`"negative"`或`"neutral"`。接下来，我们用`gr.Interface()`定义应用程序，指定构成“模型”的函数及其输入和输出类型。最后，我们简单地使用`app.launch()`来启动应用程序。

运行上述脚本后，您可以访问应用程序的本地 URL 将显示在终端中。将此 URL 粘贴到浏览器中以打开应用程序。然后，您可以放入一个示例输入，并查看模型产生的输出

![](img/1ff29cf11b759ff50173e2ff22bfd56a.png)

这就是用 Gradio 构建一个简单应用程序的全部内容！

### Gradio 块

对于更复杂的应用，Gradio 提供了一个更低级的 [块](https://gradio.app/blocks_and_event_listeners/) API，允许更精细的控制。我们将使用积木来构建音频智能仪表板，现在让我们熟悉一下吧。上面的应用程序是用下面的代码块重新创建的:

```py
import gradio as gr

def analyze_sentiment(sentence):
    if "good" in sentence:
        return "positive"
    elif "bad" in sentence:
        return "negative"
    else:
        return "neutral"

with gr.Blocks() as app:
    sentence = gr.Textbox()
    sentiment = gr.Label()
    submit = gr.Button()

    submit.click(fn=analyze_sentiment,
                 inputs=sentence,
                 outputs=sentiment)

app.launch()
```

所有的代码都是一样的，除了用`with gr.Blocks() as app:`块替换了`app = gr.Interface(...)`行。我们在这个块中定义的所有东西都是应用程序的一个组件。我们实例化:

1. 一个`gr.Textbox()`元素，为我们输入的句子创建一个文本区域来输入或显示一个字符串

2. 一个`gr.Label()`元素，为我们的输出情感分类创建一个显示分类标签的区域，以及

3. 一个`gr.Button()`元素，创建一个可点击的按钮，用于运行情感分析。

实例化后，组件彼此之间没有任何关系。为了增加功能，我们添加了`submit.click()`方法，它告诉应用程序**当点击`submit`按钮**时该做什么。在我们的例子中，我们想要运行函数`analyze_sentiment`，使用`sentence`文本框作为输入，使用`sentiment`标签作为输出。运行该脚本会产生以下应用程序:

![](img/e302e61ea450ad3b332c7587fb892ab5.png)

我们现在有了一个功能上等同于我们在上面的中使用的[方法的应用程序！](#gradio-overview)

### 梯度块-更精细的控制

利用积木，我们可以变得更有创意。下面我们看到了上述块示例的修改版本。

```py
import gradio as gr

def analyze_sentiment(sentence):
    if "good" in sentence:
        label = "positive"
    elif "bad" in sentence:
        label = "negative"
    else:
        label = "neutral"
    return gr.Label.update(value=label, visible=True)

with gr.Blocks() as app:
    with gr.Row():
        sentence = gr.Textbox(label='Input Sentence',
                              placeholder="Enter a sentence here ...")
        sentiment = gr.Label(visible=False)

    submit = gr.Button()

    submit.click(fn=analyze_sentiment,
                 inputs=sentence,
                 outputs=sentiment)

app.launch()
```

让我们来看看每个修改和它做了什么。

首先，通过向`gr.Textbox()`构造函数添加关键字参数，我们可以向元素添加一个`label`，向文本框添加`placeholder`文本，通过向`gr.Label()`构造函数添加`visible=False`，我们可以使标签组件在默认情况下不可见。这是应用程序加载后的样子:

![](img/eae9960f20df4e7ee9bd2ea1f044fcfb.png)

接下来，不是在`analyze_sentiment`中返回一个字符串，而是返回`gr.Label.update()`方法，这允许我们更新一个`gr.Label`的特定属性。在我们的例子中，我们像以前一样更新了`value`,但是也指定了`visible=True`,以使组件在运行情感分析之后可见。这是提交一句话进行分析后 app 的样子:

![](img/f663f5a60c1f4776ec31284b46ee6a4e.png)

`with gr.Row():`块告诉应用程序将文本框和标签组件并排放置，而不是默认布局的垂直放置。

现在我们了解了 Gradio 模块的工作原理，我们终于可以自己动手构建音频智能仪表板了！首先，我们将从定义用户界面(UI)开始，然后我们将实现功能。

## 使用 Gradio 构建仪表板 UI

首先，让我们看一下我们是如何仅使用 Python 定义仪表板(UI)的。回想一下，UI 由`with gr.Blocks() as demo:`块中定义的所有 Gradio 组件组成。如果您对 UI 定义不感兴趣，想直接实现功能，请转到[将功能添加到仪表板](#adding-functionality-to-the-dashboard)部分。

我们开始吧！

### 介绍性 HTML 和 API 密钥

首先，我们使用一些`gr.HTML()`组件来构建仪表板上的介绍块，如下所示。`gr.HTML()`允许我们在仪表板上定义任意的 HTML 元素。虽然仪表盘上显示的 HTML 细节超出了本教程的范围，但相关代码可以在 GitHub [这里](https://github.com/AssemblyAI-Examples/audio-intelligence-dashboard/blob/f9f8dc20c880b2605190b1c9dde6b7492759716e/app/app.py#L247)找到，供感兴趣的读者参考。

![](img/dc428f5bb742292aed7c4cf7df533319.png)

接下来，我们为 API 键创建输入字段，如下所示:

![](img/c9dadca697b0187cd7632a2c23786c6c.png)

我们创建一个`gr.Box()`框来包含它下面的块中定义的元素。`gr.Box()`的工作方式与`gr.Row()`相似，我们在[梯度块-精细控制](#gradio-blocksfiner-control)部分使用了它。在盒子里，我们放入(1)一个用作标签的`gr.HTML()`组件，和(2)一个将输入 API 密钥的`gr.Textbox()`:

```py
import gradio as gr

with gr.Blocks(css=css) as demo:
    with gr.Box():
        gr.HTML("<p class=\"apikey\">API Key:</p>")
        # API key textbox (password-style)
        api_key = gr.Textbox(label="", elem_id="pw")
```

通过在`api_key`构造函数中指定`elem_id=pw`，我们给这个组件一个 HTML ID，我们可以使用[用 CSS](https://github.com/AssemblyAI-Examples/audio-intelligence-dashboard/blob/71866bdb5f1b68b7e407609fd0834fd57dca2114/app/styles.css#L43) 对它进行样式化，如下所示:

```py
#pw {
  -webkit-text-security: disc;
}
```

这个 CSS 将输入到`api_key`中的字符编辑成 API 密匙的额外安全层

![](img/b14717e3bb262d655c86777539e763dd.png)

这种风格也是我们在`api_key`构造函数中指定`label=""`并用不同的 HTML 元素标记文本框的原因——否则标签*也会*被编辑。

![](img/d14fa66d84235f4ee8ba30406c7c7558.png)

CSS 存储在`app/styles.css`中，并通过传递给应用程序

```py
with open('styles.css', 'r') as f:
    css = f.read()

with gr.Blocks(css=css) as demo:
	# ...
```

### 格拉迪欧州

接下来，我们定义几个`gr.State()`组件。这些组件是状态变量，并存储给定用户实例的*的值。在函数调用之外定义的任何 Python 变量都是在所有用户之间共享的**，而用`gr.State()`定义的变量只对定义它们的会话是可访问的**。更多信息请参见 [Gradio 快速入门](https://gradio.app/state_in_blocks/)。

我们添加了一个存储显示的音频图的状态和保存每个音频源(文件或麦克风)上传的数据的状态，以便在 UI 中的选项之间切换时显示给定源的适当数据。

```py
with gr.Blocks(css=css) as demo:
	# ...

	# Gradio states for - plotly Figure object, audio data for file source, and audio data for mic source
    plot = gr.State(px.line(labels={'x':'Time (s)', 'y':''}))
    file_data = gr.State([1, [0]])  # [sample rate, [data]]
    mic_data = gr.State([1, [0]])  # [Sample rate, [data]]

    # Options that the user wants
    selected_tran_opts = gr.State(list(transcription_options_headers.keys()))
    selected_audint_opts = gr.State(list(audio_intelligence_headers.keys()))

    # Current options = selected options - unavailable options for specified language
    current_tran_opts = gr.State([])
    current_audint_opts = gr.State([])
```

然后，我们定义存储用户*选择*的分析选项和*当前*分析选项的状态，这些分析选项是所选选项和不可用于所选语言(如果指定)的选项之间的差异。换句话说，如果用户正在转录一个法语音频文件，并希望对其运行 [PII 修订](https://www.assemblyai.com/docs/audio-intelligence#pii-redaction)，这对于法语不可用，那么这些状态将允许我们禁止对法语的这一选择，但如果所选语言被更改为例如美国英语，则自动启用它，对于美国英语，PII 修订*可用*。

```py
with gr.Blocks(css=css) as demo:
	# ...

	# Gradio states for - plotly Figure object, audio data for file source, and audio data for mic source
    plot = gr.State(px.line(labels={'x':'Time (s)', 'y':''}))
    file_data = gr.State([1, [0]])  # [sample rate, [data]]
    mic_data = gr.State([1, [0]])  # [Sample rate, [data]]

    # Options that the user wants
    selected_tran_opts = gr.State(list(transcription_options_headers.keys()))
    selected_audint_opts = gr.State(list(audio_intelligence_headers.keys()))

    # Current options = selected options - unavailable options for specified language
    current_tran_opts = gr.State([])
    current_audint_opts = gr.State([])
```

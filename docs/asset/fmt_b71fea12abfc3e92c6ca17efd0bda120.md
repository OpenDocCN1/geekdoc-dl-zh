
# AG News 数据集 NER 应用

## 构建 Streamlit 应用

首先，我们导入所需的库并设置应用标题：

```python
# Load libraries
import spacy
import streamlit as st
import spacy_streamlit
import numpy as np
import pandas as pd
import random

# Set title
st.title(':star: AG News Dataset')

# Define function to read data
@st.cache
def read_data(file):
    read_path = '/content/drive/My Drive/Applied-NLP-in-the-Enterprise'
    data = pd.read_csv(read_path+file)
    return data

# Read data
data = read_data('/data/ag_dataset/prepared/train_prepared.csv')
```

接下来，我们将定义一个函数来选择感兴趣的类别（商业、科技、体育或世界），并设置侧边栏小部件，允许用户选择是查看完整数据还是单篇文章，选择要探索的类别，以及在该类别内选择要显示的文章：

```python
# Define function to select category
@st.cache
def select_category(data, category_option):
    return data.loc[data.class_name==category_option]

# Set up sidebar widgets
st.sidebar.header("Parameters")
display_selections = st.sidebar.multiselect(
    "Which data would you like to display?",
    ["Full Data","Single Article"], None)

category_option = st.sidebar.radio(
    'Which category would you like to explore?',
    data.class_name.unique())

article_option = st.sidebar.number_input(
    'Which article would you like to explore?',
    data.loc[data.class_name==category_option].index.min(),
    data.loc[data.class_name==category_option].index.max(),
    data.loc[data.class_name==category_option].index.min())
```

¹ 如需更多详情，请参阅 Streamlit 官方 API 文档。

注意我们如何使用非常简单的 Streamlit 函数（如 `multiselect`、`radio` 和 `number_input`）来设置这些小部件。Streamlit 使得修改这些小部件并为自己的 Web 应用进行定制变得非常容易。

让我们根据用户的选择来设置数据的显示行为：

```python
# Set display behavior for data
if "Full Data" in display_selections:
    st.header("Full Data")
    st.write(select_category(data,category_option
                             .loc[:,["title","description"]],
                             width=1980, height=200))

if "Single Article" in display_selections:
    st.header("Single Article")
    st.subheader("Title")
    st.write(data.loc[article_option,"title"])
    st.subheader("Description")
    st.write(data.loc[article_option,"description"])
```

最后，让我们使用我们的两个 spaCy NER 模型（基础模型和自定义模型）来执行命名实体识别：

```python
# Set text
default_text = data.loc[article_option,"description"]

# Show NER Results
st.header("NER Results")
base, custom = st.beta_columns(2)

# Base spaCy model
with base:
    base_model = spacy_streamlit.load_model("en_core_web_lg")
    doc_base = base_model(default_text)
    ner_labels = ["ORG","PERSON","GPE"]
    show_table = True
    title = "Base SpaCy Model"
    sidebar_title = "Base SpaCy Model"
    spacy_streamlit.visualize_ner(doc_base,
                                  labels=ner_labels,
                                  show_table=show_table,
                                  title=title,
                                  sidebar_title=sidebar_title)

# Custom spaCy model
with custom:
    custom_ner_model = spacy_streamlit.load_model(
        '/content/drive/My Drive/Applied-NLP-in-the-Enterprise/
        models/ag_dataset/ner-base-V3/model-best')
    doc_custom = custom_ner_model(default_text)
    ner_labels = ["ORG","PERSON","GPE","TICKER"]
    show_table = True
    title = "Custom SpaCy Model"
    sidebar_title = "Custom SpaCy Model"
    spacy_streamlit.visualize_ner(doc_custom,
                                  labels=ner_labels,
                                  show_table=show_table,
                                  title=title,
                                  sidebar_title=sidebar_title)
```

注意我们如何获取用户选择的文本，并将每个 NER 模型应用于它。然后，我们向 Streamlit 传入自定义标题，并使用 Streamlit 函数 `visualize_ner` 显示结果。

这在我们下一节部署 Web 应用时会变得更加清晰。

## 部署 Streamlit 应用

既然我们已经构建了用于在 AG News 数据集上执行 NER 的 Streamlit 应用，现在让我们来部署它。要跟随操作，请参考我们书籍 GitHub 仓库中的笔记本。

要部署应用，让我们导入基础库并安装 `spacy` 和 `spacy-Streamlit`：

```python
# Import libraries
'''Main Libraries'''
import numpy as np
import pandas as pd

# Install spacy
!pip install -U spacy[cuda100]
!pip install -U spacy-lookups-data
!pip install cupy-cuda100==7.3.0

# Download pretrained language model (core model)
!python -m spacy download en_core_web_lg

# Install spacy-streamlit
!pip install spacy-streamlit
```

![](img/bef2737432932b89d3973fb5f01f26fa_242_0.png)

安装 `spacy-Streamlit` 后，你需要重启运行时。

我们还需要安装 Streamlit（当然！）和 `ngrok`，以便从 Google Colab 为我们的 Web 应用创建一个隧道：

```python
# Install Streamlit
!pip install streamlit

# Install ngrok
!pip install pyngrok
```

让我们也连接到 Google Drive：

```python
# Connect to Google Drive
from google.colab import drive
drive.mount('/content/drive', force_remount=True)
```

接下来，我们将修改 Streamlit 配置文件，以移除对 Web 应用的自动显示。默认情况下，Streamlit 会显示写在独立行上的数据，但我们希望控制显示哪些数据，而不是不必要地显示数据。

让我们定义一个函数来部署我们的 Streamlit 应用。这个函数会终止任何现有的 ngrok 隧道，并为我们的 Web 应用连接一个新的 ngrok 隧道。函数定义好后，让我们通过调用该函数并传入我们在上一节创建的 Streamlit 应用的路径来部署应用：

```python
# Define deploy function
def deploy(path):
    # Kill app
    try:
        ngrok.kill()
        print("All ngrok jobs aborted.")
    except:
        print("No ngrok jobs to kill.")

    # Set app location
    app_location = path

    # Import ngrok
    from pyngrok import ngrok

    # Set up a tunnel to the streamlit port 80
    public_url = ngrok.connect(port='80')
    print(public_url)

!streamlit run $app_location --server.port 80 >/dev/null

# Deploy app
deploy('/content/drive/"My Drive"/Applied-NLP-in-the-Enterprise/\apps/ner_app_agnews.py')
```

部署应用后，你应该会在 Google Colab 中看到类似以下 ngrok 隧道的输出：

```
No ngrok jobs to kill.
NgrokTunnel: "http://b45166a8492f.ngrok.io" -> "http://localhost:80"
```

点击第一个 URL（[http://b45166a8492f.ngrok.io](http://b45166a8492f.ngrok.io)），你应该会看到 Streamlit Web 应用在单独的浏览器标签页中打开。该应用应类似于图 10-1。

![](img/bef2737432932b89d3973fb5f01f26fa_244_0.png)

图 10-1. AG News 数据集 NER 应用

完美。我们已经为 AG News 数据集上的 NER 模型构建并部署了一个 Streamlit Web 应用。

## 探索 Streamlit Web 应用

让我们更详细地探索这个应用。结合我们在第 222 页“构建 Streamlit 应用”中创建的 Python 脚本来回顾这个 Web 应用可能会对你有所帮助。

正如你在 Web 应用右侧（主面板）看到的，有一个我们生成的标题（*:star: AG News Dataset*）以及我们两个 spaCy 模型（基础模型和自定义模型）的 NER 结果。

在 Web 应用的左侧，有一个侧边栏面板，其中包含我们创建的各种小部件。第一个小部件允许你选择是希望查看“完整数据”还是“单篇文章”。你可以选择一个或两个。如果选择两个，你应该会看到应用右侧同时加载完整数据和单篇文章（参见图 10-2）。

![](img/bef2737432932b89d3973fb5f01f26fa_245_0.png)

图 10-2. AG News 数据集侧边栏

你还可以选择要探索的类别以及要执行 NER 的文章编号。例如，如果我们选择“体育”和“第 457 篇文章”，spaCy 模型将生成以下句子的 NER 输出：

> KOHLER, Wisconsin (Reuters)—Tiger Woods failed to make the most of a red-hot start in the U.S. PGA Championship third round on Saturday, having to settle for a three-under-par 69.

图 10-3 显示了 Web 应用的结果。

你还可以使用 Web 应用中的侧边栏选择或取消选择要显示的实体标签。

## 构建并部署用于自定义命名实体识别的 Streamlit 应用

现在，我们不再对 AG 新闻数据集执行命名实体识别，而是对用户输入的自定义文本进行命名实体识别。我们想展示修改之前构建的 Streamlit 应用并使用 Streamlit 部署它是多么容易。要跟随操作，请参考我们 GitHub 仓库中的 *ch10_build_streamlit_app.ipynb*。

我们将使用与之前构建 Streamlit 应用相同的过程，但代码略有不同。最显著的区别是以下这行：

```
default_text = st.text_area("Enter text to analyze.", heights=500)
```

我们还移除了加载 AG 新闻数据集并允许用户浏览它的那些行：

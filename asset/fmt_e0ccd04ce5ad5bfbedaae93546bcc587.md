
*Above is the image of a confusion matrix that is of the shape 100X100 trained for 50 epochs. As you can see the model is quite efficient to predict true positives which can be seen in the diagonals in white color. But there are few false positives across the graph which means that the model still makes wrong predictions*

我们还可以生成精度和损失图，并将其存储在结果文件夹中。因此，我们可以使用`Sklearn`找到其他度量，但在此之前，我们必须将`tensors`数组转换为`NumPy`数组。

```py
probs = torch.zeros(len(logits_))
y_ = torch.zeros(len(ground))
idx = 0
for l, o in zip(logits_, ground):
   _, l = torch.max(l, dim=1)
   probs[idx] = l
   y_[idx] = o.item()
   idx+=1

prob = probs.to(torch.long).numpy()
y_ = y_.to(torch.long).numpy()

print(accuracy_score(y_, prob))
print(cohen_kappa_score(y_, prob))
print(classification_report(y_, prob))
```

一旦我们对模型的性能感到满意，我们就可以通过同时创建一个`Streamlit`应用程序来进行推理。

## 用于影像分类的 MLOps 管道:使用 Streamlit 创建应用程序

[Streamlit](https://web.archive.org/web/20221206144339/https://streamlit.io/) 应用将是一个网络应用，我们将部署在云上。为了构建应用程序，我们必须首先`pip install streamlit`，然后在新模块中导入库。

该模块将包含与推理模块相同的模块，我们只需要复制和粘贴评估函数，然后使用`Streamlit`库构建应用程序。下面是应用程序的代码。

[app.py](https://web.archive.org/web/20221206144339/https://github.com/Nielspace/ViT-Pytorch/blob/main/source/app.py)

```py
import warnings
warnings.simplefilter(action='ignore', category=FutureWarning)

from PIL import Image
import torch
from torchvision import transforms
import torch
import streamlit as st

from embeddings import Embeddings
from attention_block import Block
from linear import Mlp
from attention import Attention
from transformer import VisionTransformer, Transformer, Encoder

from config import Config
config = Config()

st.set_option('deprecation.showfileUploaderEncoding', False)
st.title("Bird Image Classifier")
st.write("")

file_up = st.file_uploader("Upload an image", type = "jpg")

def predict(image):
   """Return top 5 predictions ranked by highest probability.
   Parameters
   ----------
   :param image: uploaded image
   :type image: jpg
   :rtype: list
   :return: top 5 predictions ranked by highest probability
   """
   model = torch.load('model.pth')

   transform = transforms.Compose([
       transforms.Resize(128),
       transforms.CenterCrop(128),
       transforms.ToTensor(),
       transforms.Normalize(
           mean = [0.485, 0.456, 0.406],
           std = [0.229, 0.224, 0.225])])

   img = Image.open(image)
   x = transform(img)
   x = torch.unsqueeze(x, 0)
   model.eval()
   logits, attn_w = model(x)

   with open('../metadata/classes.txt', 'r') as f:
       classes = f.read().split('n')

   prob = torch.nn.functional.softmax(logits, dim = 1)[0] * 100
   _, indices = torch.sort(logits, descending = True)
   return [(classes[idx], prob[idx].item()) for idx in indices[0][:5]]

if file_up is not None:

   image = Image.open(file_up)
   st.image(image, caption = 'Uploaded Image.', use_column_width = True)
   st.write("")
   st.write("Processing...")
   labels = predict(file_up)

   for i in labels:
       st.write(f"Prediction {i[0]} score {i[1]:.2f}")
```

但是在部署之前，我们必须在本地进行测试。为了测试应用程序，我们将运行以下命令:

```py
streamlit run app.py
```

一旦执行了上述命令，您将得到以下提示:

```py
You can now view your Streamlit app in your browser.

  Local URL: http://localhost:8501
  Network URL: http://192.168.0.105:8501
```

复制网址粘贴到你的浏览器，app 就上线了(本地)。

![Bird image classifier](img/0f3cbcbf2b70d7971813d84c468c0267.png)

*Copied URL*

上传图片进行分类。

![Uploaded image](img/d029bcc363e5c61b62c40dd1e2c77b2f.png)

*Uploaded image*

随着`ViT`模型的训练和应用程序的准备，我们的目录结构应该看起来像这样:

```py
.
├── README.md
├── metadata
│   ├── Abbott's_babbler_(Malacocincla_abbotti).jpg
│   ├── classes.txt
│   ├── models
│   │   └── model.pth
│   └── results
│       ├── accuracy_loss.png
│       ├── attn.png
│       └── confusion_matrix.png
├── notebooks
│   ├── ViT.ipynb
│   └── __init__.py
└── source
    ├── __init__.py
    ├── app.py
    ├── attention.py
    ├── attention_block.py
    ├── attention_viz.py
    ├── config.py
    ├── embeddings.py
    ├── linear.py
    ├── metrics.py
    ├── preprocessing.py
    ├── test.py
    ├── train.py
    ├── transformer.py 
```

现在我们开始部署应用程序。

## 用于图像分类的 MLOps 流水线:代码格式化

首先，让我们格式化我们的`Python`脚本。为此，我们将使用`black`。`Black`是一个`Python`脚本格式化程序。你所需要做的就是`pip install black`，然后运行`black`跟在`python`模块甚至整个目录的名字后面。对于这个项目，我运行`black`，然后运行包含所有`python`模块的源目录。

```py
ViT-Pytorch git:(main) black source
Skipping .ipynb files as Jupyter dependencies are not installed.
You can fix this by running ``pip install black[jupyter]``
reformatted source/config.py
reformatted source/embeddings.py
reformatted source/attention_block.py
reformatted source/linear.py
reformatted source/app.py
reformatted source/attention_viz.py
reformatted source/attention.py
reformatted source/preprocessing.py
reformatted source/test.py
reformatted source/metrics.py
reformatted source/transformer.py
reformatted source/train.py

```

使用`black`的好处是去掉了不必要的空格，增加了双引号而不是单引号，让审查代码更快更高效。

下面给出了使用`black`格式化代码前后的图像。

[![Examples before and after using black to format the code](img/d8319bc3057d2ecaf4070643386bee1d.png)](https://web.archive.org/web/20221206144339/https://neptune.ai/mlops-pipeline-computer-vision-11)

*Examples before and after using black to format the code*

如你所见，不必要的空格被删除了。

## 用于图像分类的 MLOps 管道:设置 CI/CD

对于我们的 CI/CD 流程，我们将使用 **Github Actions** 和 **Google Cloud Build** 来集成和部署我们的`Streamlit`应用程序。以下步骤将帮助您创建完整的 MLOps 管道。

#### 创建 Github 存储库

第一步是创建`Github`存储库。但在此之前，我们必须创建三个重要文件:

- 1 `requirements.txt`
- 2 `makefile`
- 3 `main.yml`

#### requirements.txt

`requirements.txt`文件必须包含模型正在使用的所有库。有两种方法可以创建`requirements.txt`文件。

1. 如果您有专门为此项目创建的专用工作环境，那么您可以运行`pip freeze > requirements.txt`，它将为您创建一个`requirements.txt`文件。

2. 如果您有一个通用的工作环境，那么您可以运行`pip freeze`并复制粘贴您一直在工作的库。

该项目的`requirements.txt`文件如下所示:

```py
numpy==1.22.3
torch==1.12.0
torchvision==0.12.0
tqdm==4.64.0
opencv-python==4.6.0.66
streamlit==1.10.0
neptune-client==0.16.3

```

**注意:** 始终确保你提到的版本，以便在未来，应用程序保持稳定和最佳性能。

#### 生成文件

简而言之，`Makefile`是一个命令提示符文件，它可以自动完成安装库和依赖项、运行`Python`脚本等等的整个过程。典型的`Makefile`如下所示:

```py
setup:
   python3 -m venv ~/.visiontransformer
   source ~/.visiontransformer/bin/activate
   cd .visiontransformer
install:
   pip install --upgrade pip &&
       pip install -r requirements.txt
run:
   python source/test.py
all: install run
```

对于这个项目，我们的`Makefile`将有三个过程:

- 1 设置虚拟环境并激活它。
- 2 安装所有的`Python`库。
- 3 运行一个测试文件。

实际上，每次我们进行新的提交时，都会执行`makefile`，它会自动运行`test.py`模块，生成最新的性能指标并更新`README.md`文件。

但是`Makefile`只有在我们创建一个动作触发器时才能工作。让我们来创造它。

#### 动作触发器:`.github/workflow/main.yml`

要创建动作触发器，我们需要创建以下目录:`.github/workflow`，之后创建一个 **main.yml** 文件。每当 repo 被更新时，`main.yml`将创建一个动作触发器。

我们的目标是持续集成现有构建中的任何变更，如更新参数、模型架构，甚至 UI/UX。一旦检测到更改，它将自动更新`README.md`文件。这个项目的`main.yml`被设计为在任何 push 或 pull 请求时触发工作流，但是只针对 main 分支。

在每次新提交时，该文件将激活`ubuntu-latest`环境，安装特定的`python`版本，然后执行`Makefile`中的特定命令。

[main.yml](https://web.archive.org/web/20221206144339/https://github.com/Nielspace/ViT-Pytorch/blob/main/Makefile)

```py
name: Continuous Integration with Github Actions

on:
 push:
   branches: [ main ]
 pull_request:
   branches: [ main ]

jobs:
 build:
   runs-on: ubuntu-latest

   steps:
     - uses: actions/checkout@v2
     - name: Set up Python 3.8
       uses: actions/setup-python@v1
       with:
         python-version: 3.8
     - name: Install dependencies
       run: |
         make install
         make run

```

#### 测试

创建文件后，您可以将整个代码库推送到`Github`。上传后，您可以点击 Actions 选项卡，亲自查看内置进度。

![Testing](img/3f5ff86c1c826b723f08c2300d8f2c30.png)

*Build-in progress in the Actions tab*

#### 部署:Google 云构建

测试完成后，`Github README.md`文件中的所有日志和结果都已更新，我们可以进入下一步，即将应用程序集成到云中。

1. 首先，我们将访问:[https://console.cloud.google.com/](https://web.archive.org/web/20221206144339/https://console.cloud.google.com/)，然后我们将在仪表板中创建一个新项目，并将其命名为 Vision Transformer Pytorch。

![Creating a new project](img/b0055eab6416f32274279ff6ff55cff7.png)

*Creating a new project*

一旦创建了项目，您就可以导航到该项目，它看起来会像这样:

![The project](img/e98838a077b6610197ed5445dd9b0d7f.png)

*The project*

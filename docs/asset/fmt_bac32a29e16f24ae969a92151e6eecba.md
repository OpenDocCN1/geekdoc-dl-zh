
```py
class Translator(tf.Module):
 def __init__(self, tokenizers, transformer):
   self.tokenizers = tokenizers
   self.transformer = transformer

 def __call__(self, sentence, max_length=config.MAX_TOKENS):

   assert isinstance(sentence, tf.Tensor)
   if len(sentence.shape) == 0:
     sentence = sentence[tf.newaxis]

   sentence = self.tokenizers.pt.tokenize(sentence).to_tensor()

   encoder_input = sentence

   start_end = self.tokenizers.en.tokenize([''])[0]
   start = start_end[0][tf.newaxis]
   end = start_end[1][tf.newaxis]

   output_array = tf.TensorArray(dtype=tf.int64, size=0, dynamic_size=True)
   output_array = output_array.write(0, start)

   for i in tf.range(max_length):
     output = tf.transpose(output_array.stack())
     predictions, _ = self.transformer([encoder_input, output], training=False)

     predictions = predictions[:, -1:, :]  

     predicted_id = tf.argmax(predictions, axis=-1)

     output_array = output_array.write(i+1, predicted_id[0])

     if predicted_id == end:
       break

   output = tf.transpose(output_array.stack())

   text = tokenizers.en.detokenize(output)[0]  

   tokens = tokenizers.en.lookup(output)[0]

   _, attention_weights = self.transformer([encoder_input, output[:,:-1]], training=False)

   return text, tokens, attention_weights
```

如您所见，预处理和预测所需的步骤包含在同一个类对象中。现在我们测试我们的模型在看不见的数据上的表现。

```py
def print_translation(sentence, tokens, ground_truth):
 print(f'{"Input:":15s}: {sentence}')
 print(f'{"Prediction":15s}: {tokens.numpy().decode("utf-8")}')
 print(f'{"Ground truth":15s}: {ground_truth}')

sentence = 'este é um problema que temos que resolver.'
ground_truth = 'this is a problem we have to solve .'

translator = Translator(tokenizers, transformer)
translated_text, translated_tokens, attention_weights = translator(
   tf.constant(sentence))
print_translation(sentence, translated_text, ground_truth)
```

输出:

```py
Input:         : este é um problema que temos que resolver.
Prediction     : this is a problem that we have to solve .
Ground truth   : this is a problem we have to solve .
```

### 下载元数据和笔记本

一旦训练和推理完成，我们就可以从 Google Colab 下载元数据和笔记本到我们的本地目录，然后为每个类对象创建单独的 python 模块。

例如，你可以看到所有的目录已经完全被它们各自的文件和元数据填满了。

```py
machine-translation
├── metadata
│   ├── checkpoints
│   │   └── train
│   │       ├── checkpoint
│   │       ├── ckpt-1.data-00000-of-00001
│   │       └── ckpt-1.index
│   ├── ted_hrlr_translate_pt_en_converter
│   │   ├── assets
│   │   │   ├── en_vocab.txt
│   │   │   └── pt_vocab.txt
│   │   ├── saved_model.pb
│   │   └── variables
│   │       ├── variables.data-00000-of-00001
│   │       └── variables.index
│   ├── ted_hrlr_translate_pt_en_converter.zip
│   └── translator
│       ├── assets
│       │   ├── en_vocab.txt
│       │   └── pt_vocab.txt
│       ├── saved_model.pb
│       └── variables
│           ├── variables.data-00000-of-00001
│           └── variables.index
├── notebook
├── requirements.txt
└── source
    ├── attention.py
    ├── config.py
    ├── decoder.py
    ├── encoder.py
    ├── inference.py
    ├── preprocessing.py
    ├── train.py
    └── transformer.py
```

在上面的例子中，源目录由 python 模块组成，这些模块包含直接取自笔记本的函数和类对象。

### app.py

下一步是创建一个 `app.py`，它将利用 flask API 为模型服务。为了服务于该模型，我们需要:

- 1 从预处理和转换模块导入所有函数。
- 2 加载保存在翻译目录中的重量。
- 3 定义获得预测的端点。

```py
import flask
from flask import Flask
import logging
import time

import numpy as np
import matplotlib.pyplot as plt

import tensorflow_datasets as tfds
import tensorflow as tf
import tensorflow_text

import source.config as config
from source.preprocessing import *
from source.transformer import *

app = Flask(__name__)

@app.route("/predict")
def predict():
   sentence = request.args.get("sentence")
   response = translator(sentence).numpy()
   return flask.jsonify(response)

if __name__ == "__main__":
   translator = tf.saved_model.load('../translator')
   app.run(host="0.0.0.0", port="9999")
```

## 机器翻译的 MLOps 管道:操作(CI/CD)

一旦代码库准备就绪，我们就可以继续我们的第三个也是最后一个阶段，即运营，这是我们将实施持续部署和持续集成的地方。这就是事情变得有点棘手的地方。但是不要担心，我已经把整个操作分成了不同的部分，这样每个模块都清晰易懂。这些是我们将遵循的步骤:

- 1 创建 Github repo。
- 2 使用 Docker 文件创建图像。
- 3 将图像推送到 Google Cloud Build。
- 4 展开。

### 创建 GitHub repo

第一步是将您的所有代码从本地目录推到您的 GitHub 帐户。这将有助于我们将回购目录连接到谷歌云开发。在那里，我们可以创建 Kubernetes pods 并在其中部署应用程序。

### Dockerfile

dockerfile 使我们能够创建一个容器*，这是一种包装应用程序的软件，包括它的库和依赖关系*。它还创建了一个静态环境，使应用程序能够在任何环境中运行。

另一方面，Docker 是构建和管理容器的软件。我们可以创建任意多的容器。

为了给我们的 `app.py` 创建一个容器，我们需要创建一个 **Dockerfile** 。该文件即*映像*必须存储构建**容器**所需遵循的所有指令。一些一般说明如下:

- 1 安装编程语言，在我们的例子中是 python。
- 2 创造环境。
- 3 安装库和依赖项。
- 4 复制模型、API 和其他实用程序文件，以便正确执行。

在下面的例子中，你会看到我是如何构建 Docker 配置的。相当简约极简。

```py
FROM python:3.7-slim
RUN apt-get update

ENV APP_HOME /app
WORKDIR $APP_HOME
COPY . ./

RUN ls -la $APP_HOME/

RUN pip install -r requirements.txt

CMD ["python3","app.py" ]
```

### 谷歌云开发

配置 Dockerfile 后，我们将使用 Google Cloud Development 或 GCD 来自动化 CI/CD 管道。当然，你可以使用任何其他服务，比如 Azure、AWS 等等，但是我发现 GCD 简单易用。我将详细解释这一部分，以便您可以轻松掌握完整的概念并理解该过程。

第一步是登录你的 GCD 账户，如果你是新用户，你将获得 300 美元的免费积分，可以在 90 天内使用。

#### 谷歌云开发:云壳

一旦你登录到你的 GCD，创建一个**新项目。**之后点击屏幕右上角的云壳图标激活云壳。

需要注意的一点是，在大多数情况下，我们将使用内置的**云外壳**来执行流程。第一步是从 Github 克隆存储库。您可以在给定的[链接](https://web.archive.org/web/20221203090558/https://github.com/Nielspace/tensorflow-machine-translation)中使用相同的代码。

![Google Cloud development: Cloud Shell ](img/c44491ed768f67e65d30822bcdfd3657.png)

*Google Cloud development: Cloud Shell | Source: Author*

一旦回购被克隆到 cd 中。

#### 谷歌云开发:Kubernetes

现在我们将**启用**，**设置，**和**启动**Kubernetes 引擎。Kubernetes 引擎将允许我们管理我们的 dockerized 应用程序。要配置 Kubernetes，我们需要遵循 4 个步骤:

- 1 创建 `deployment.yaml` 文件。
- 2 创建一个 `service.yaml` 文件。
- 3 在 GCD 中启用 Kubernetes 引擎。
- 4 通过云壳启动 Kubernetes 引擎。

**创建一个 deployment.yaml**

`deployment.yaml` 的目的是配置部署设置。它由两部分组成:

- API 版本和操作种类

```py
apiVersion: apps/v1
kind: Deployment
```

```py
metadata:
 name: translation

spec:
 replicas: 2 
 selector:
   matchLabels:
     app: translation-app 
 template:
   metadata:
     labels:
       app: translation-app 
   spec:
     containers:
     - name: translation-app
       image: gcr.io/tensor-machine-translation/translation:v1
       ports:
       - containerPort: 9999
```

下面是我在元数据中指定的配置内容:

- 在本例中，我将使用的复制副本或 pod 的数量是 2。
- 集装箱位置。该位置也可以分为四个步骤:
  - URL: " **gcr.io** "。这是常见的容器地址。
  - 项目 ID: " **张量机器翻译**"
  - App 名称:**翻译**。您可以给出任何名称，但它必须在所有配置文件中相同。
  - 版本: **v1** 。这是一个标签。

**创建一个 service.yaml**

`service.yaml` 将整个应用程序暴露给网络。它类似于 `deployment.yaml`，但主要区别在于我们想要实现的操作类型，它也由两部分组成:

- API 版本和操作种类

```py
apiVersion: v1
kind: Service
```

```py
metadata:
 name: machinetranslation
spec:
 type: LoadBalancer
 selector:
   app: machinetranslation
 ports:
 - port: 80
   targetPort: 9999
```

配置完部署和服务文件后，让我们转到 Kubernetes。

**在 GCD 中启用 Kubernetes 引擎**

一旦我们的配置文件准备好了，我们就可以开始启用 Kubernetes API 了。这是一个用于管理 Dockerized 应用程序的开源系统。要启用 Kubernetes，只需在 GCD 搜索栏中输入*‘GKE’*。只要点击**‘启用**，你就会被导航到 Kubernetes 引擎 API 页面。

![Building MLOPS pipeline with Kubernets](img/e534dc2d5d85ea658cc968ea48f1e85a.png)

*Building MLOPS pipeline with Kubernets | Source: Author* 

启用 API 后，您需要创建 Kubernetes 集群。有两种方法可以创建集群:

- 1 只需点击屏幕上的“创建”按钮。
- 2 使用 Google-Cloud shell。

![Kubernets clusters](img/2f3027acaeae4e84c724a741e5f3ab8f.png)

*Kubernets clusters | Source: Author*

在我们的例子中，我们将使用 Google-Cloud shell，因为您可以更具体地了解您想要什么类型的集群。

**启动 Kubernetes 引擎**

要启动 Kubernetes 引擎，请在您的云 shell 中编写以下代码。

```py
!gcloud config set project tensor-machine-translation
!gcloud config set compute/zone us-central1
!gcloud container clusters create tensorflow-machine-translation --num-nodes=2
```

![Launching the Kubernetes engine](img/1a8e204884931f7220b25a7da2ccde5e.png)

*Launching the Kubernetes engine | Source: Author*

完成后，您可以在仪表板上查看 K8 集群。

![Launching the Kubernetes engine](img/c156438e95e1b9426ad2cf35157f6a46.png)

*Launching the Kubernetes engine | Source: Author*

现在，我们的 Kubernetes 配置文件和引擎已经准备好了，我们可以开始配置我们的 *clouldbuild.yaml* 文件，然后启动整个应用程序。

#### 谷歌云开发:云构建

`cloudbuild.yaml` 文件将所有进程同步在一起。这很容易理解。配置文件通常包含以下步骤:


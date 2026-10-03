
# 使用 TensorFlow Serving 部署 MNIST 图像分类模型

## 模型训练与保存

首先，我们使用以下代码训练一个简单的卷积神经网络（CNN）模型，用于 MNIST 手写数字分类：

```py
import matplotlib.pyplot as plt
import time
from numpy import asarray
from numpy import unique
from numpy import argmax
from tensorflow.keras.datasets.mnist import load_data
from tensorflow.keras import Sequential
from tensorflow.keras.layers import Dense
from tensorflow.keras.layers import Conv2D
from tensorflow.keras.layers import MaxPool2D
from tensorflow.keras.layers import Flatten
from tensorflow.keras.layers import Dropout

(x_train, y_train), (x_test, y_test) = load_data()
print(f'Train: X={x_train.shape}, y={y_train.shape}')
print(f'Test: X={x_test.shape}, y={y_test.shape}')

x_train = x_train.reshape((x_train.shape[0], x_train.shape[1], x_train.shape[2], 1))
x_test = x_test.reshape((x_test.shape[0], x_test.shape[1], x_test.shape[2], 1))

x_train = x_train.astype('float32') / 255.0
x_test = x_test.astype('float32') / 255.0

input_shape = x_train.shape[1:]

n_classes = len(unique(y_train))

model = Sequential()
model.add(Conv2D(64, (3,3), activation='relu', input_shape=input_shape))
model.add(MaxPool2D((2, 2)))
model.add(Conv2D(32, (3,3), activation='relu'))
model.add(MaxPool2D((2, 2)))
model.add(Flatten())
model.add(Dense(50, activation='relu'))
model.add(Dropout(0.5))
model.add(Dense(n_classes, activation='softmax'))

model.compile(optimizer='adam', loss='sparse_categorical_crossentropy', metrics=['accuracy'])

model.fit(x_train, y_train, epochs=10, batch_size=128, verbose=1)

loss, acc = model.evaluate(x_test, y_test, verbose=0)
print('Accuracy: %.3f' % acc)

ts = int(time.time())
file_path = f"./img_classifier/{ts}/"
model.save(filepath=file_path, save_format='tf')
```

上面的代码非常简单，首先，导入将要使用的必要包，并加载预先打包了 TensorFlow 的 MNIST 数据集。然后，您将数据整形为使用单通道（黑白），然后通过除以 `1/255.0` 进行归一化。

接下来，您创建一个简单的卷积神经网络（CNN），在输出端有 9 个类，因为您要预测 10 个类（0–9）。然后，通过指定优化器、损失函数和指标来编译模型。

接下来，使用 128 的批量大小来拟合 10 个时期的模型。拟合后，您在测试数据上评估，打印精度，最后保存模型。

保存模型的代码是基于时间戳的。这是一个很好的做法，强烈推荐。

您可以检查文件夹中保存的模型。它应该类似于下图所示：

```py
├── img_classifier
│   ├── 1600788643
│   │   ├── assets
│   │   ├── saved_model.pb
│   │   └── variables
```

## 使用 TensorFlow Serving 服务保存的模型

一旦保存了模型，并且 Docker 正确安装了 [TensorFlow Serving](https://web.archive.org/web/20221206051444/https://www.tensorflow.org/tfx/guide/serving)，您就可以将其作为 API 端点。

值得一提的是，TensorFlow Serving 支持两种类型的 API 端点— REST 和 gRPC。

- **REST** 是 Web 应用使用的一种通信“协议”。它定义了客户端如何与 Web 服务通信的通信方式。REST 客户端使用标准的 HTTP 方法（如 `GET`、`POST`、`DELETE` 等）与服务器通信。请求的有效负载大多以 JSON 格式编码。

- [**gRPC**](https://web.archive.org/web/20221206051444/https://en.wikipedia.org/wiki/GRPC) 另一方面是最初在谷歌开发的通信协议。gRPC 使用的标准数据格式称为[协议缓冲区](https://web.archive.org/web/20221206051444/https://developers.google.com/protocol-buffers)。gRPC 提供了低延迟的通信和比 REST 更小的负载，在推理过程中处理非常大的文件时是首选。

在本教程中，您将使用 REST 端点，因为它更容易使用和检查。还应该注意的是，TensorFlow Serving 将在您运行它时提供两个端点，因此您不需要担心额外的配置和设置。

按照以下步骤为您的模型提供服务：

首先在你的项目文件夹中，打开一个终端，并在下面添加 Docker 命令：

```py
docker run -p 8501:8501 --name tfserving_classifier
--mount type=bind,source=/Users/tf-server/img_classifier/,target=/models/img_classifier
-e MODEL_NAME=img_classifier -t tensorflow/serving
```

让我们来理解每一个参数：

- **-p 8501:8501:** 这是 REST 端点端口。每个预测请求都将发送到该端口。例如，您可以向 [http://localhost:8501](https://web.archive.org/web/20221206051444/http://localhost:8501/) 发出一个预测请求。

- **--name tfserving_classifier:** 这是给予运行 TF Serving 的 Docker 容器的名称。它可用于稍后启动和停止容器实例。

- **--mount type=bind，source=/Users/tf-server/img_classifier/，target=/models/img_classifier:** mount 命令只是将模型从指定路径（`/Users/tf-server/img_classifier/`）复制到 Docker 容器（`/models/img_classifier`）中，这样 TF Serving 就可以访问它了。

如果遇到路径错误：

```text
docker:来自守护程序的错误响应:类型"bind"的挂载配置无效:绑定源路径不存在:/User/TF-server/img_classifier/。
```

然后指定模型文件夹的完整路径。记住，不是模型本身，而是模型文件夹。

- **-e MODEL_NAME=img_classifier:** 要运行的模型名称。这是您用来保存模型的名称。

- **-t tensorflow/serving:** 要运行的 TF Serving Docker 容器。

运行上面的命令启动 Docker 容器，TF Serving 公开 gRPC（`0.0.0.0:8500`）和 REST（`localhost:8501`）端点。

既然端点已经启动并运行，您可以通过 HTTP 请求对它进行推理调用。下面我们来演示一下。

在您的项目文件夹中创建一个名为 `predict.py` 的新脚本，并添加以下代码行来导入一些包：

```py
import matplotlib.pyplot as plt
import requests
import json
import numpy as np
from tensorflow.keras.datasets.mnist import load_data
```

`requests` 包用于构造 HTTP 调用并将其发送到服务器，而 `json` 包将用于在发送数据（图像）之前对其进行解析。

接下来，您将加载数据并对其进行预处理：

```py
(_, _), (x_test, y_test) = load_data()

x_test = x_test.reshape((x_test.shape[0], x_test.shape[1], x_test.shape[2], 1))

x_test = x_test.astype('float32') / 255.0
```

注意，我们只关心这里的测试数据。您将加载它，并执行您在模型训练期间添加的相同预处理步骤。

接下来，定义 REST 端点 URL：

```py
url = 'http://localhost:8501/v1/models/img_classifier:predict'
```

预测 URL 由几个重要部分组成。一般结构可能如下所示：

```text
http://{HOST}:{PORT}/v1/models/{MODEL_NAME}:{VERB}
```

- **主机**: 您的模型服务器的域名或 IP 地址。
- **端口**: 您的 URL 的服务器端口。默认情况下，TF Serving 对 REST 端点使用 `8501`。
- **MODEL_NAME**: 您服务的模型的名字。
- **动词**: 动词与您的模型签名有关。您可以指定 `predict`、`classify` 或 `regress` 之一。

接下来，添加一个向端点发出请求的函数：

```py
def make_prediction(instances):
   data = json.dumps({"signature_name": "serving_default", "instances": instances.tolist()})
   headers = {"content-type": "application/json"}
   json_response = requests.post(url, data=data, headers=headers)
   predictions = json.loads(json_response.text)['predictions']
   return predictions
```

在上面的预测代码中，首先定义一个 JSON 数据负载。TF Serving 期望数据为 JSON，格式为：

```text
{
    "signature_name": "<string>",
    "instances": <value>
}
```

`signature_name` 是可选的，可以忽略。`instances` 另一方面是您想要预测的数据/输入/实例。你应该把它作为一个列表来传递。

构造完参数后，您向端点发送一个请求，并加载返回的响应。

为了测试这一点，您将对 4 幅测试图像进行预测，如下所示：

要运行 `predict.py` 文件，在新的终端窗口中运行 `python predict.py` 之前，确保 TF Serving 容器仍然是活动的。

```py
predictions = make_prediction(x_test[0:4])
```

```py
//output
[[1.55789715e-12, 1.01289466e-08, 1.07480628e-06, 1.951177e-08, 1.01430878e-10,
5.59054842e-12, 1.90570039e-17, 0.999998927, 4.16908175e-10, 5.94038907e-09],
[6.92498414e-09, 1.17453965e-07, 0.999999762, 5.34944755e-09, 2.81366846e-10,
1.96253143e-13, 9.2470593e-08, 3.83119664e-12, 5.33368405e-10, 1.53420621e-14],
[3.00994889e-11, 0.999996185, 4.14686845e-08, 3.98606517e-08, 3.23575978e-06,
1.82125728e-08, 2.17237588e-08, 1.60862257e-07, 2.42824342e-07, 4.56675897e-09],
[0.999992132, 5.11100086e-11, 2.94807769e-08, 1.22479553e-11, 1.47668822e-09,
4.50467552e-10, 7.61841738e-06, 2.56232635e-08, 6.94065747e-08, 2.13664606e-07]]
```

这将返回一个与您预测的 4 幅图像相对应的 4x10 数组，以及每个类别的概率值（0–9）。

要获得实际的预测类，可以使用如下所示的 `np.argmax` 函数：

```py
for pred in predictions:
    print(np.argmax(pred))
```

```py
7
2
1
0
```

您还可以通过与真实值进行比较来检查预测的正确程度，如下所示：

```py
for i, pred in enumerate(predictions):
    print(f"True Value: {y_test[i]}, Predicted Value: {np.argmax(pred)}")
```

```py
//output
True Value: 7, Predicted Value: 7
True Value: 2, Predicted Value: 2
True Value: 1, Predicted Value: 1
True Value: 0, Predicted Value: 0
```

`predict.py` 的完整代码如下所示：

```py
import matplotlib.pyplot as plt
import requests
import base64
import json
import numpy as np
from tensorflow.keras.datasets.mnist import load_data

(_, _), (x_test, y_test) = load_data()

x_test = x_test.reshape((x_test.shape[0], x_test.shape[1], x_test.shape[2], 1))

x_test = x_test.astype('float32') / 255.0

url = 'http://localhost:8501/v1/models/img_classifier:predict'

def make_prediction(instances):
   data = json.dumps({"signature_name": "serving_default", "instances": instances.tolist()})
   headers = {"content-type": "application/json"}
   json_response = requests.post(url, data=data, headers=headers)
   predictions = json.loads(json_response.text)['predictions']
   return predictions

predictions = make_prediction(x_test[0:4])

for i, pred in enumerate(predictions):
   print(f"True Value: {y_test[i]}, Predicted Value: {np.argmax(pred)}")
```

就是这样！您已经能够：

- 保存一个训练好的模型，
- 启动 TF Serving 服务器，
- 并向其发送预测请求。

TF Serving 为您处理所有的模型和 API 基础设施，以便您可以专注于模型优化。

请注意，一旦新模型出现在 model 文件夹中，TF Serving 就会自动加载它。例如，更改模型的一些参数，如历元大小，然后重新训练模型。

一旦训练完成并且您保存了模型，TF Serving 会自动检测这个新模型，卸载旧模型，并加载新版本。

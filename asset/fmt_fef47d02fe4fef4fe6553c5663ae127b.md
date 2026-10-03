
*Go to bucket policy to edit | Source: Author*

9. 向下滚动并点击**保存更改**：

```py
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicRead",
            "Effect": "Allow",
            "Principal": "*",
            "Action": [
                "s3:GetObject",
                "s3:GetObjectVersion"
            ],
            "Resource": "arn:aws:s3:::<REPLACE WITH THE NAME OF YOUR BUCKET>/*"
        }
    ]
}
```

就是这样！bucket 中的对象现在应该可以公开访问（读取）了。这对于我们返回图像 URL 至关重要。

[![Policy editor](img/5df97c74d4346157a46d49ce713daf3d.png)](https://web.archive.org/web/20221206031244/https://neptune.ai/deploying-your-next-image-classification-on-serverless-aws-lambda-gcp-cloud-function-azure-automation_43)

*Policy editor | Source: Author*

## 创建一个 DynamoDB 表来存储预测

[![Save the changes](img/5b63bca9bec34d9802d87beabb2ed6e3.png)](https://web.archive.org/web/20221206031244/https://neptune.ai/deploying-your-next-image-classification-on-serverless-aws-lambda-gcp-cloud-function-azure-automation_2)

*Save the changes | Source: Author*

在本指南的前面，我们了解到无服务器功能是无状态的。我们需要将我们的预测存储在某个地方，以便更容易与我们的应用程序进行通信。我们将为此使用亚马逊的 NoSQL 无服务器数据库 [DynamoDB](https://web.archive.org/web/20221206031244/https://aws.amazon.com/dynamodb/)，因为它伸缩性很好，并且很容易与无服务器功能集成。

### 与您选择的任何托管服务一样，您必须确保它符合您的应用程序要求。在我们的例子中，我们需要存储以下字段：

| 字段 | 描述 |
| --- | --- |
| 模型做出预测的日期 | 模型做出预测的日期 |
| 模型预测的蛾的名字 | 模型预测的蛾的名字 |
| 当我们在生产中监控和管理我们的模型时，由模型做出的预测的唯一 ID 将会有所帮助 | 当我们在生产中监控和管理我们的模型时，由模型做出的预测的唯一 ID 将会有所帮助 |
| 做出预测的时间 | 做出预测的时间 |
| 被预测的图像的公共 URL | 被预测的图像的公共 URL |
| 模型的概率得分 | 模型的概率得分 |
| 在给定预测日期预测的同一类别的数量 | 在给定预测日期预测的同一类别的数量 |

要创建一个 DynamoDB 表，只需要两个字段：主键（分区键）和辅键（排序键）。测试应用程序时，可以将其他键添加到表中。

要通过 CLI 创建表，请确保 CLI 配置了正确的帐户详细信息，并使用：

你也可以使用[管理控制台](https://web.archive.org/web/20221206031244/https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/getting-started-step-1.html)或者通过 [Python SDK](https://web.archive.org/web/20221206031244/https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStarted.Python.01.html) 以编程方式完成。要检查该表是否处于活动状态，请运行：

前往 `https://console.aws.amazon.com/dynamodb/` 并检查可用的桌子。如果表创建成功，您应该会看到：

```py
aws dynamodb create-table
    --table-name PredictionsTable
    --attribute-definitions
        AttributeName=PredictionDate,AttributeType=S
        AttributeName=ClassPredictionID,AttributeType=S
    --key-schema
        AttributeName=PredictionDate,KeyType=HASH
        AttributeName=ClassPredictionID,KeyType=RANGE
    --provisioned-throughput
        ReadCapacityUnits=50,WriteCapacityUnits=50
```

## 创建一个弹性容器注册库

```py
aws dynamodb describe-table --table-name PredictionsTable | grep TableStatus
```

要使用 CLI 创建一个 [ECR 私有存储库](https://web.archive.org/web/20221206031244/https://docs.aws.amazon.com/AmazonECR/latest/userguide/Repositories.html)，请在 AWS 配置的命令行中输入以下内容，用您项目的区域替换 `<区域>`：

[![Successful operation view ](img/6527d316574ccf1d3732fca70d366571.png)](https://web.archive.org/web/20221206031244/https://neptune.ai/deploying-your-next-image-classification-on-serverless-aws-lambda-gcp-cloud-function-azure-automation_14)

*Successful operation view | Source: Author*

### 您也可以从[管理控制台](https://web.archive.org/web/20221206031244/https://docs.aws.amazon.com/AmazonECR/latest/userguide/getting-started-console.html)创建私有回购。您应该会看到类似下面的输出：

检查控制台以确认您新创建的 ECR 存储库。您应该会看到类似的视图：

```py
aws ecr create-repository
    --repository-name image-app-repo
    --image-scanning-configuration scanOnPush=true
    --region <REGION>
```

复制您的库 URI，并将其保存在某个地方，因为您将在下一节中需要它。

[![Create an Elastic Container Registry repository - output](img/27bc0b614f1cc8364b262bae2a727479.png)](https://web.archive.org/web/20221206031244/https://neptune.ai/deploying-your-next-image-classification-on-serverless-aws-lambda-gcp-cloud-function-azure-automation_11)

*Output | Source: Author*

## 检查应用程序代码和配置文件

[![Confirm the newly created ECR repository ](img/d20070d837b88d424081dadd91bb8b62.png)](https://web.archive.org/web/20221206031244/https://neptune.ai/deploying-your-next-image-classification-on-serverless-aws-lambda-gcp-cloud-function-azure-automation_29)

*Confirm the newly created ECR repository | Source: Author*

要继续操作，请确保您处于 AWS CLI 环境中（您也可以选择创建一个虚拟环境）。完成以下步骤：

### 在你的本地电脑上，新建一个文件夹，命名为 `image-classification-app`。

在文件夹中，在该目录下创建一个新的 `requirements.txt` 文件。您将添加一些您的应用程序使用的外部库，这些库不是 [Lambda Python 运行时](https://web.archive.org/web/20221206031244/https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html)的本地库。这个函数将使用 `python3.8` 运行时。

1. 创建一个 `app.py` 脚本，其中包含 Lambda 函数的代码以及将您的函数与其他服务集成的粘合代码。
2. 在同一个目录下创建一个 `Dockerfile`。
3. 另外，创建一个 `buildspec.yml` 配置文件，CodeBuild 将使用它来构建 Docker 映像。
4. 下面是 `requirements.txt` 的样子：
5. 在本应用中，我们将使用 [TensorFlow 2.4](https://web.archive.org/web/20221206031244/https://blog.tensorflow.org/2020/12/whats-new-in-tensorflow-24.html)，因为我们的模型是用 TensorFlow 2 版本构建的。我们还将使用 [pytz](https://web.archive.org/web/20221206031244/https://pypi.org/project/pytz/) 来确保我们的申请时间格式正确。

接下来，我们将看看 Lambda 函数的代码。完整的代码可以在这个[库](https://web.archive.org/web/20221206031244/https://github.com/NonMundaneDev/image-classification-app/blob/master/app.py)中找到。从 lambda 函数开始，一旦事件触发了该函数，它就运行这个脚本，从包含用于推理的图像的 S3 桶中收集事件细节（`用于推理的图像`）。此外，如果客户端上传同名图像，对象将使用 `versionId` 进行版本控制，而不是被覆盖。

```py
tensorflow==2.4.0
pytz>=2013b
```

将类名存储在一个变量中，并编写代码在将图像提供给模型之前对其进行预处理。模型的输入层期望一个大小为 `224×224` 的图像：

使用模型和概率得分进行预测。也获取预测的类名：

```py
def lambda_handler(event, context):

  bucket_name = event['Records'][0]['s3']['bucket']['name']
  key = unquote(event['Records'][0]['s3']['object']['key'])

  versionId = unquote(event['Records'][0]['s3']['object']['versionId'])
```

做出预测后，代码检查 DynamoDB 表，查看当天是否已经做出了相同的预测。如果有，应用程序将更新当天预测类的计数，并用更新后的计数创建一个新条目。请注意，如果您计划在这个数据库中存储大量项目，那么使用 `table.scan` 可能会成为[的低效和高成本](https://web.archive.org/web/20221206031244/https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-query-scan.html)。您可能需要找到一种方法来用 `table.query` 或其他方式编写您的逻辑，例如 `GetItem` 和 `batch GetItem` API。

```py
  class_names = ['AAW', 'ECLW', 'FAW']
  image = readImageFromBucket(key, bucket_name).resize((224, 224))
  image = image.convert('RGB')
  image = np.asarray(image)
  image = image.flatten()
  image = image.reshape(1, 224, 224, 3)
```

如果这是当天的第一个预测，代码会将其作为新项添加到表中。

```py
  prediction = model.predict(image)
  pred_probability = "{:2.0f}%".format(100*np.max(prediction))
  index = np.argmax(prediction[0], axis=-1)
  predicted_class = class_names[index]
```

这段代码从桶中读取图像，并将其作为将由 Lambda 函数使用的[枕头图像](https://web.archive.org/web/20221206031244/https://pillow.readthedocs.io/en/stable/reference/Image.html)返回：

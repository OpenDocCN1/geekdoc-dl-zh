
```
import time
timestamp = time.strftime('-%Y-%m-%d-%H-%M-%S', time.gmtime())
model_name = training_job_name + '-model' + timestamptraining_image = training_info['AlgorithmSpecification']['TrainingImage']
model_data = training_info['ModelArtifacts']['S3ModelArtifacts']primary_container = {
    'Image': training_image,
    'ModelDataUrl': model_data,
}from sagemaker import get_execution_rolerole = get_execution_role()create_model_response = client.create_model(
    ModelName = model_name,
    ExecutionRoleArn = role,
    PrimaryContainer = primary_container)print(create_model_response['ModelArn'])
```

在我们部署模型之前，我们必须创建一个端点配置。这在您执行 a/b 测试或者尝试您的端点后面的模型的不同变体的情况下特别有用。

```
timestamp = time.strftime('-%Y-%m-%d-%H-%M-%S', time.gmtime())
endpoint_config_name = training_job_name + '-epc' + timestamp
endpoint_config_response = client.create_endpoint_config(
    EndpointConfigName = endpoint_config_name,
    ProductionVariants=[{
        'InstanceType':'ml.t2.medium',
        'InitialInstanceCount':1,
        'ModelName':model_name,
        'VariantName':'AllTraffic'}])print('Endpoint configuration name: {}'.format(endpoint_config_name))
print('Endpoint configuration arn:  {}'.format(endpoint_config_response['EndpointConfigArn']))
```

一旦创建了端点配置，您就可以通过 sagemaker 仪表板或使用 `create_endpoint` API 来创建端点。

```
timestamp = time.strftime('-%Y-%m-%d-%H-%M-%S', time.gmtime())
endpoint_name = training_job_name + '-ep' + timestamp
print('Endpoint name: {}'.format(endpoint_name))endpoint_params = {
    'EndpointName': endpoint_name,
    'EndpointConfigName': endpoint_config_name,
}
endpoint_response = client.create_endpoint(**endpoint_params)
print('EndpointArn = {}'.format(endpoint_response['EndpointArn']))#check the endpoint status
endpoint_name="endpoint name from above steps"
# get the status of the endpoint
response = client.describe_endpoint(EndpointName=endpoint_name)
status = response['EndpointStatus']
print('EndpointStatus = {}'.format(status))
```

一旦端点准备就绪，我们就可以使用下面的代码执行一个推理请求。

```
#Check for the test images
import glob
test_images = glob.glob('test/*')
print(*test_images, sep="\n")def prediction_to_bbox_data(image_path, prediction):
    class_id, confidence, xmin, ymin, xmax, ymax = prediction
    width, height = Image.open(image_path).size
    bbox_data = {'class_id': class_id,
               'height': (ymax-ymin)*height,
               'width': (xmax-xmin)*width,
               'left': xmin*width,
               'top': ymin*height}
    return bbox_dataimport matplotlib.pyplot as pltruntime_client = boto3.client('sagemaker-runtime')# Call SageMaker endpoint to obtain predictions
def get_predictions_for_img(runtime_client, endpoint_name, img_path):
    with open(img_path, 'rb') as f:
        payload = f.read()
        payload = bytearray(payload)response = runtime_client.invoke_endpoint(EndpointName=endpoint_name, 
                                       ContentType='application/x-image', 
                                       Body=payload)result = response['Body'].read()
    result = json.loads(result)
    return result# wait until the status has changed
client.get_waiter('endpoint_in_service').wait(EndpointName=endpoint_name)
endpoint_response = client.describe_endpoint(EndpointName=endpoint_name)
status = endpoint_response['EndpointStatus']
if status != 'InService':
    raise Exception('Endpoint creation failed.')for test_image in test_images:
    result = get_predictions_for_img(runtime_client, endpoint_name, test_image)
    confidence_threshold = .2
    best_n = 3
    # display the best n predictions with confidence > confidence_threshold
    predictions = [prediction for prediction in result['prediction'] if prediction[1] > confidence_threshold]
    predictions.sort(reverse=True, key = lambda x: x[1])
    bboxes = [prediction_to_bbox_data(test_image, prediction) for prediction in predictions[:best_n]]
    show_annotated_image(test_image, bboxes)
```

## 5. 使用模型调整作业的超参数优化

尽管我们已经创建并部署了我们的模型。为了提高模型的准确性，我们可能需要调整超参数。

要创建超参数优化作业，可以使用 API 或 AWS 控制台。你可以使用贝叶斯优化策略或随机搜索策略。

![](img/f1be4f760782be74dc481da3434c88bb.png)

屏幕截图 22

在职务定义中，参数几乎与培训职务部分相同。唯一的区别是您现在可以选择选项或指定范围。

![](img/93e6a9ff358087971a85087cd1431b79.png)

屏幕截图 23

训练、验证和输出通道的配置如下所示。

![](img/ee26e1d55942020162d88c54eb997d47.png)

屏幕截图 24

![](img/106824597ff00b89e2c5f43abeff549b.png)

屏幕截图 25

![](img/46dbb9d83bb58b2cae1d972e95f698f6.png)

屏幕截图 26

现在您可以配置资源了。

![](img/495e3b0908a7aac1ccc39b4628719226.png)

屏幕截图 27

在下一步中，您将指定资源限制。

![](img/47b75eab6a460acc081442ae2a3d6e02.png)

屏幕截图 28

超参数作业完成后，您可以查看具有最佳客观指标值的作业历史记录

![](img/3fd8f11010ed1cfa2911859c3d0e22c2.png)

屏幕截图 29

您可以从摘要中选择超参数的最佳组合。

![](img/1e9041286ece1a4b193bceb2dd2be224.png)

## 6. 如果需要，清理不必要的资源

您可以使用 `delete_endpoint` API 删除不必要的资源或端点。

```
client.delete_endpoint(EndpointName=endpoint_name)
```

真实世界用例中需要的数据工程方面超出了本文的范围。我们一定会在以后的文章中讨论这些设计原则。

我们还将详细讨论如何在单个端点后使用多模型架构，转移一部分流量，进行 A/B 测试，并用新的生产变体替换模型。

如果你真的喜欢这篇文章，那么请考虑关注我，获取关于人工智能/机器学习、数据分析和商业智能的高质量内容和教程。

在 [LinkedIn](https://www.linkedin.com/in/anurag-bisht-39935a59/) 上查看我

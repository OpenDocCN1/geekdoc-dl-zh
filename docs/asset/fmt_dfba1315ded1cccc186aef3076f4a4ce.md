
AWS 提供了多种适合深度学习的计算实例类型。查看本指南[以决定哪一个最适合您的使用案例](https://cdn.jiripik.com/2022/06/08122920/AL-ML-for-Startups-Select-the-Right-ML-Instance.pdf)。

我们使用了这个实例：

![](img/09f4ef9447fa1126210d878b3c8e7260.png)

注意：

1. 我们将所需的磁盘空间增加到 1 TB 的安全值。
2. 我们不需要使用[弹性推理](https://docs.aws.amazon.com/sagemaker/latest/dg/ei.html)——它是用来添加一个分数 GPU，以更低的成本加速推理。在我们的例子中，我们已经在使用一个完整的 V100 GPU 附带的 `ml.p3.2xlarge` 的 GPU 实例，因此我们不需要弹性推理。
3. 我们用的是亚马逊 Linux 2 的平台标识符，Jupyter Lab 1。使用不同的值可能会导致版本冲突。
4. Jupyter 实验室用于解决方案笔记本的内核是`conda_amazonei_pytorch_latest_p37`。使用不同的内核可能会导致版本冲突。

## 6.2.2 步骤 1 —安装模型所需的库

```
!pip install torch -U
!pip install -qU pip awscli boto3 sagemaker transformers
!pip install nvidia-pyindex
!pip install tritonclient[http]
!pip3 install pickle5
!pip install datasets
!pip install nltk
```

注意：我们已经将 PyTorch 库升级到了最新版本。如果没有这个步骤，我们将无法保存 ONNX 文件并将其部署到 NVIDIA Triton 推理服务器。此升级会导致较小的库版本冲突，我们不依赖于它们：

```
ERROR: pip's dependency resolver does not currently take into account all the packages that are installed. This behaviour is the source of the following dependency conflicts.
torchvision 0.6.1 requires torch==1.5.1, but you have torch 1.11.0 which is incompatible.
torcheia 1.0.0 requires torch==1.5.1, but you have torch 1.11.0 which is incompatible.
```

## 6.2.3 步骤 2 —训练模型

该代码已在第 4.4 节中描述。

通常，我们会添加一个在更大的测试数据集上评估模型的步骤。我们不与解决方案共享数据集，因此我们省略了。

## 6.2.4 步骤 3 —生成 ONNX 文件

```
!docker run --gpus=all --rm -it -v `pwd`/workspace-trt:/workspace nvcr.io/nvidia/pytorch:21.08-py3 /bin/bash generate_models.sh
```

ONNX 文件由[workspace-trt/generate_models.sh](https://github.com/jiripik/nvidia-triton-c-suite-labs-spam-detection-engine/blob/main/workspace-trt/generate_models.sh)中的脚本生成，需要出现在解决方案中。

```
#!/bin/bash
pip install transformers[onnx]
python -m transformers.onnx --model=./ --feature=sequence-classification ./
trtexec --onnx=model.onnx --saveEngine=model_bs16.plan --minShapes=input_ids:1x128,attention_mask:1x128 --optShapes=input_ids:1x128,attention_mask:1x128 --maxShapes=input_ids:1x128,attention_mask:1x128 --fp16 --verbose --workspace=14000 | tee conversion_bs16_dy.txt
```

`trtexec`是 TensorRT 的命令行工具，用于从 ONNX 文件构建`.plan`优化 TensorRT 模型文件。其参数`--saveEngine`（此处为`model_bs16.plan`）用于指定输出引擎的名称。

您可以通过在 PyTorch NGC 容器中运行`trtexec --help`来了解更多信息。

注意 TensorRT 的`trtexec`命令的参数指定了**输入和输出的形状**：

1. **批量大小**
   - 当我们将`minShapes`指定为`1x128`，`optShapes`指定为`1x128`，`maxShapes`指定为`1x128`时，我们被定义为固定的批处理大小，这意味着模型只能接受批处理大小 1。
   - 然而，TensorRT 支持构建具有动态形状的优化引擎，因此我们也可以，例如，将`minShapes`指定为`1x128`，将`optShapes`指定为`16x128`，将`maxShapes`指定为`128x128`，这意味着该模型可以接受 1 到 128 之间的批量大小，并且针对批量大小 16 进行了优化。

2. **序列长度**
   - 它由这些形状轮廓中的第二维表示。在本例中，它固定为 128（但是您可以将其更改为最适合您的模型的序列长度）。

**警告：只有 ONNX 到 TensorRT 的转换步骤需要在与部署 GPU 相同的 GPU 上进行。**

这意味着，如果您在具有 `g4dn.xlarge`（具有 T4 GPU）的端点上进行部署，那么您需要确保 ONNX 到 TensorRT 转换步骤（我们也称之为构建 TensorRT 引擎）需要在 T4 GPU（`g4dn`实例）上进行。

从训练模型到将模型导出到 ONNX 的所有其他事情都可以在训练 GPU 上发生，训练 GPU 可以是 `p3`实例、`p4`实例甚至 `g4dn`实例。

`trtexec`命令支持的参数取决于其版本：

- PyTorch 21.08 NGC 容器具有 TensorRT 8.0.1.6，它不支持 DistilBERT 模型的动态形状。在 PyTorch 22.04 NGC 容器中，此限制在最近的 TensorRT 版本 8.2.4.2 中得到修复。
- 然而，在当前的 SageMaker 推断端点版本中使用最新的 PyTorch NGC 容器是不可能的。为了在 Triton 中成功运行 TensorRT 模型，我们还需要更新到较新的 Triton 版本，如 22.05，它具有 TensorRT 版本 8.2.4.2 或更高版本。目前 SageMaker 支持的最新 Triton 容器版本是 21.08，其中有旧的 TensorRT 版本 8.0.1.6，但我们需要 TensorRT 8.2.4.2 或更高版本，最近有 [NGC Triton 22.5 容器](https://eur02.safelinks.protection.outlook.com/?url=https%3A%2F%2Fcatalog.ngc.nvidia.com%2Forgs%2Fnvidia%2Fcontainers%2Ftritonserver&data=05%7C01%7Cjiri%40jiripik.com%7C2eba4243907e4a9c2e0e08da43918c02%7Cc16662ac71064a71b92a97c86d48549a%7C0%7C0%7C637896590958586963%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=T4I%2FHI%2BpH4dou6AgGq8N3BJvp6IvQ5mGu4p4skeJic0%3D&reserved=0)。不幸的是，SageMaker 团队还没有一个具体的发布日期，他们将在 SageMaker 中正式添加新的 Triton 22.05 容器。

## 6.2.5 步骤 4 —创建 SageMaker 模型包，并上传至 SageMaker

```
!mkdir -p triton-serve-trt/bert/1/
!cp workspace-trt/model_bs16.plan triton-serve-trt/bert/1/model.plan
!tar -C triton-serve-trt/ -czf model.tar.gz bert
```

```
import boto3, json, sagemaker, time
from sagemaker import get_execution_role
sess = boto3.Session()
sm = sess.client("sagemaker")
sagemaker_session = sagemaker.Session(boto_session=sess)
role = get_execution_role()
client = boto3.client("sagemaker-runtime")
model_uri = sagemaker_session.upload_data(path="model.tar.gz", key_prefix="triton-serve-trt")
```

该脚本依赖于定义 NVIDIA Triton 推理服务器模型的[**模型配置文件**](https://github.com/triton-inference-server/server/blob/main/docs/model_configuration.md)[`triton-serve-trt/bert/config.pbtxt`](https://github.com/jiripik/nvidia-triton-c-suite-labs-spam-detection-engine/blob/main/triton-serve-trt/bert/config.pbtxt)的存在，该文件需要存在于解决方案中。

```
name: "bert"
platform: "tensorrt_plan"
max_batch_size: 128
input [
  {
    name: "input_ids"
    data_type: TYPE_INT32
    dims: [128]
  },
  {
    name: "attention_mask"
    data_type: TYPE_INT32
    dims: [128]
  }
]
output [
  {
    name: "logits"
    data_type: TYPE_FP32
    dims: [2]
  }
]
instance_group {
  count: 1
  kind: KIND_GPU
}
```

## 6.2.6 步骤 5 —创建 SageMaker 推理端点

```
sm_model_name = "triton-nlp-bert-trt-" + time.strftime("%Y-%m-%d-%H-%M-%S", time.gmtime())
container = {
    "Image": triton_image_uri,
    "ModelDataUrl": model_uri,
    "Environment": {"SAGEMAKER_TRITON_DEFAULT_MODEL_NAME": "bert"},
}
create_model_response = sm.create_model(
    ModelName=sm_model_name, ExecutionRoleArn=role, PrimaryContainer=container
)
print("Model Arn: " + create_model_response["ModelArn"])
endpoint_config_name = "triton-nlp-bert-trt-" + time.strftime("%Y-%m-%d-%H-%M-%S", time.gmtime())
create_endpoint_config_response = sm.create_endpoint_config(
    EndpointConfigName=endpoint_config_name,
    ProductionVariants=[
        {
            "InstanceType": "ml.p3.2xlarge",
            "InitialVariantWeight": 1,
            "InitialInstanceCount": 1,
            "ModelName": sm_model_name,
            "VariantName": "AllTraffic",
        }
    ],
)
print("Endpoint Config Arn: " + create_endpoint_config_response["EndpointConfigArn"])
endpoint_name = "triton-nlp-bert-trt-" + time.strftime("%Y-%m-%d-%H-%M-%S", time.gmtime())
create_endpoint_response = sm.create_endpoint(
    EndpointName=endpoint_name, EndpointConfigName=endpoint_config_name
)
print("Endpoint Arn: " + create_endpoint_response["EndpointArn"])
```

该代码在 AWS ECR 中找到 NVIDIA Triton 推理服务器的最近位置，并将其部署到 AWS SageMaker 推理端点。部署应该不到 10 分钟。

**注意：**

- 在端点配置中，我们定义端点实例类型，它必须与用于创建 TensorRT 模型的实例相同。从 ONNX 模型创建 TensorRT 模型（引擎），即 ONNX 到 TensorRT 的转换步骤，需要在与目标部署 GPU 相同的 GPU 上进行。因此，如果您想在 T4 GPU 上部署 TensorRT 模型，这是在 `g4dn`实例中，然后您在 `g4dn`实例上构建 TensorRT 引擎。类似地，如果您在 `p3`实例中的 V100 GPU 上部署模型，那么您需要在 `p3`实例上从 ONNX 模型构建 TensorRT 引擎。目前，我们不能放松 TensorRT 的这一硬性要求。
- 部署日志可从 AWS SageMaker 推断端点获得（用于 [us-east-1](https://us-east-1.console.aws.amazon.com/sagemaker/home?region=us-east-1#/endpoints)）。如果创建时间超过 10 分钟，请检查它们。如果它包含错误，部署将在 30 分钟后失败，然后您可以删除该端点。

## 6.2.7 步骤 6 —测试 Triton SageMaker 推断端点

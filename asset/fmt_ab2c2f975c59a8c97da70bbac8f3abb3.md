
# 使用 Matplotlib 绘制训练曲线

`plt.xlabel("Epoch")`

`plt.ylabel("Accuracy")`

`plt.legend()`

`plt.show()`

`plt.plot(epoch_loss, label="Training")`

`plt.plot(testing_loss, label="Test")`

`plt.xlabel("Epoch")`

`plt.ylabel("Accuracy")`

`plt.legend()`

`plt.show()`

`![](img/00052.jpeg)![](img/00053.jpeg)`

## 保存 Flax ResNet 模型

保存训练好的 Flax ResNet 模型使用`save_checkpoint`函数。该函数期望：

- 将保存 ResNet 模型的文件夹。
- 要保存的模型– 目标。
- 训练步骤– 训练步骤编号。
- 模型前缀。
- 是否覆盖现有模型。

```
!pip install tensorstore
```

```
from flax.training import checkpoints
```

```
ckpt_dir = 'model_checkpoint/'
```

```
checkpoints.save_checkpoint(ckpt_dir=ckpt_dir,
target=state, step=100,
prefix='flax_model', overwrite=True
)
```

`![](img/00054.jpeg)`

## 加载 Flax ResNet 模型

保存的 ResNet Flax 模型也可以加载以进行预测。Flax 模型使用`restore_checkpoint`函数加载。该函数期望：

- 目标状态。
- 包含保存模型的文件夹。
- 模型的前缀。

```
loaded_model = checkpoints.restore_checkpoint(
ckpt_dir=ckpt_dir, target=state, prefix='flax_model'
)
```

`![](img/00055.gif)`

## 最后的想法

在本文中，您已经学习了如何在 Flax 中从头开始训练 ResNet 模型。具体来说，您已经涵盖了：

- 在 Flax 中创建 ResNet 模型。
- 为 ResNet Flax 模型定义训练状态。
- 在分布式方式下训练 Flax ResNet 模型。
- 使用 TensorBoard 跟踪 Flax ResNet 模型的性能。
- 保存和加载 Flax ResNet 模型。

## 使用 JAX 和 Flax 进行迁移学习

训练大型神经网络可能需要几天或几周。一旦这些网络被训练好，您可以利用它们的权重并将它们应用于新任务– 迁移学习。因此，您可以微调一个预训练的 ResNet 网络，并在短时间内获得良好的结果。让我们看看如何在 JAX 和 Flax 中对预训练的 ResNet 网络进行微调。

## 安装 JAX ResNet

我们将使用`jax-resnet`库提供的 ResNet 检查点。

```
pip install jax-resnet
```

让我们一起导入它和本文中使用的其他软件包。

```
# pip install flax
```

```
import numpy as np
import pandas as pd
from PIL import Image
import jax
import optax
import flax
import jax.numpy as jnp
from jax_resnet import pretrained_resnet, slice_variables, Sequential
from flax.training import train_state
from flax import linen as nn
from flax.core import FrozenDict, frozen_dict
from functools import partial
import os
import torch
from torch.utils.data import DataLoader
from torchvision import transforms
from torch.utils.data import Dataset
import matplotlib.pyplot as plt
%matplotlib inline
```

```
# 忽略无害的警告
import warnings
warnings.filterwarnings("ignore")
```

## 下载数据集

我们将微调 ResNet 模型以预测来自猫狗数据集的两个类。下载并提取猫和狗的图像。

```
pip install wget
```

```
import wget
wget.download("https://ml.machinelearningnuggets.com/train.zip")
```

```
import zipfile
with zipfile.ZipFile('train.zip', 'r') as zip_ref:
    zip_ref.extractall('.')
```

## 在 JAX 中加载数据

JAX 不包含数据加载工具。我们使用现有的 TensorFlow 和 PyTorch 数据加载器加载数据。让我们使用 PyTorch 加载图像数据。

第一步是创建一个 PyTorch`Dataset`类。

```
class CatsDogsDataset(Dataset):
    def __init__(self, root_dir, annotation_file, transform=None):
        self.root_dir = root_dir
        self.annotations = pd.read_csv(annotation_file)
        self.transform = transform

    def __len__(self):
        return len(self.annotations)

    def __getitem__(self, index):
        img_id = self.annotations.iloc[index, 0]
        img = Image.open(os.path.join(self.root_dir, img_id)).convert("RGB")
        y_label = torch.tensor(float(self.annotations.iloc[index, 1]))
        if self.transform is not None:
            img = self.transform(img)
        return (img, y_label)
```

## 数据处理

接下来，使用图像路径和标签创建一个 Pandas DataFrame。

```
train_df = pd.DataFrame(columns=["img_path","label"])
train_df["img_path"] = os.listdir("train/")
for idx, i in enumerate(os.listdir("train/")):
    if "cat" in i:
        train_df["label"][idx] = 0
    if "dog" in i:
        train_df["label"][idx] = 1
train_df.to_csv(r'train_csv.csv', index = False, header=True)
```

`![](img/00056.jpeg)`

定义一个函数来堆叠数据并将图像和标签作为 NumPy 数组返回。

```
def custom_collate_fn(batch):
    transposed_data = list(zip(*batch))
    labels = np.array(transposed_data[1])
    imgs = np.stack(transposed_data[0])
    return imgs, labels
```

我们还需要调整图像大小以确保它们的尺寸一致。在配置字典中定义尺寸。稍后我们将使用其他配置变量。

```
config = {
    'NUM_LABELS': 2,
    'BATCH_SIZE': 32,
    'NUM_EPOCHS': 5,
    'LEARNING_RATE': 0.001,
    'IMAGE_SIZE': 224,
    'WEIGHT_DECAY': 1e-5,
    'FREEZE_BACKBONE': True,
}
```

使用 PyTorch 转换调整图像大小。接下来，使用`CatsDogsDataset`类定义训练和测试数据加载器。

```
transform = transforms.Compose([
    transforms.Resize((config["IMAGE_SIZE"], config["IMAGE_SIZE"])),
    np.array
])
```

```
dataset = CatsDogsDataset("train", "train_csv.csv", transform=transform)
train_set, validation_set = torch.utils.data.random_split(dataset, [20000, 5000])
train_loader = DataLoader(dataset=train_set, collate_fn=custom_collate_fn, shuffle=True, batch_size=config["BATCH_SIZE"])
validation_loader = DataLoader(dataset=validation_set, collate_fn=custom_collate_fn, shuffle=False, batch_size=config["BATCH_SIZE"])
```

## ResNet 模型定义

预训练的 ResNet 模型在许多类上进行了训练。但是，我们的数据集只有两类。因此，我们使用 ResNet 作为主干，并定义一个自定义分类层。

## 创建头部网络

创建一个头部网络，输出与问题相符，本例中为二进制图像分类。

```
"""
参考 - https://www.kaggle.com/code/alexlwh/happywhale-flax-jax-tpu-gpu-resnet-baseline
"""
class Head(nn.Module):
    '''head model'''
    batch_norm_cls: partial = partial(nn.BatchNorm, momentum=0.9)

    @nn.compact
    def __call__(self, inputs, train: bool):
        output_n = inputs.shape[-1]
        x = self.batch_norm_cls(use_running_average=not train)(inputs)
        x = nn.Dropout(rate=0.25)(x, deterministic=not train)
        x = nn.Dense(features=output_n)(x)
        x = nn.relu(x)
        x = self.batch_norm_cls(use_running_average=not train)(x)
        x = nn.Dropout(rate=0.5)(x, deterministic=not train)
        x = nn.Dense(features=config["NUM_LABELS"])(x)
        return x
```

## 将 ResNet 主干与头部模型结合

将预训练的 ResNet 主干与您上面创建的自定义头部结合。

```
class Model(nn.Module):
    """结合主干和头部模型"""
    backbone: Sequential
    head: Head

    def __call__(self, inputs, train: bool):
        x = self.backbone(inputs)
        # 平均池化层
        x = jnp.mean(x, axis=(1, 2))
        x = self.head(x, train)
        return x
```

## 加载预训练的 ResNet 50

接下来，创建一个函数，加载预训练的 ResNet 模型。省略网络的最后两层，因为我们已定义了一个自定义头部。该函数返回 ResNet 模型及其参数。使用`slice_variables`函数获取模型参数。

```
def get_backbone_and_params(model_arch: str):
    """
    获取主干和参数
    1. 加载预训练模型(resnet50)
    2. 获取模型和参数结构，除了最后 2 层
    3. 提取变量字典的相应子集
    输入：model_arch
    RETURNS backbone, backbone_params
    """
    if model_arch == 'resnet50':
        resnet_tmpl, params = pretrained_resnet(50)
        model = resnet_tmpl()
    else:
        raise NotImplementedError

    # 获取主干模型及其参数结构
    start, end = 0, len(model.layers) - 2
    backbone = Sequential(model.layers[start:end])
    backbone_params = slice_variables(params, start, end)
    return backbone, backbone_params
```

## 获取模型和变量

使用上述函数创建最终模型。定义一个函数：

- 初始化网络的输入。
- 获取 ResNet 主干及其参数。
- 将输入传递给主干并获取输出。
- 初始化网络的头部。
- 使用主干和头部创建最终模型。
- 结合来自主干和头部的参数。

```
def get_model_and_variables(model_arch: str, head_init_key: int):
    """
    Get model and variables
    1. 初始化输入(shape=(1,image_size,image_size,3))
    2. Get backbone and params
    3. Apply backbone model and get outputs
    4. Initialise head
    5. Create final model using backbone and head
    6. Combine params from backbone and head
    INPUT model_arch, head_init_key
    RETURNS model, variables
    """
    # backbone
    inputs = jnp.ones((1, config['IMAGE_SIZE'], config['IMAGE_SIZE'], 3), jnp.float32)
    backbone, backbone_params = get_backbone_and_params(model_arch)
    key = jax.random.PRNGKey(head_init_key)
    backbone_output = backbone.apply(backbone_params, inputs, mutable=False)

    # head
    head_inputs = jnp.ones((1, backbone_output.shape[-1]), jnp.float32)
    head = Head()
    head_params = head.init(key, head_inputs, train=False)

    # final model
    model = Model(backbone, head)
    variables = FrozenDict({
        'params': {
            'backbone': backbone_params['params'],
            'head': head_params['params']
        },
        'batch_stats': {
            'backbone': backbone_params['batch_stats'],
            'head': head_params['batch_stats']
        }
    })
    return model, variables
```

所有与骨干网络相关的名称都以"backbone"作为前缀。您可以使用任何名称，但所有骨干变量名称应该相同。在冻结层时，这一点非常重要，正如我们将在后面看到的那样。

接下来，使用上述定义的函数创建模型。

```
model, variables = get_model_and_variables('resnet50', 0)
```

`![](img/00057.jpeg)`

## Zero gradients

由于我们正在应用迁移学习，需要确保不更新骨干网络。否则，我们将从头开始训练网络。我们希望利用预训练的权重，并将它们用作网络的特征提取器。为此，我们冻结所有以"backbone"和"head"开头的层的参数。

```
"""
参考 - https://github.com/deepmind/optax/issues/159#issuecomment-896459491
"""
def zero_grads():
    '''
    Zero out the previous gradient computation
    '''
```

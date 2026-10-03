
# 创建 PyTorch 分类器

既然我们的数据集创建已经完成，是时候进入`food_classifier.py`脚本并定义我们的分类器了。

```py
# import the necessary packages
from torch.cuda.amp import autocast
from torch import nn

class FoodClassifier(nn.Module):
	def __init__(self, baseModel, numClasses):
		super(FoodClassifier, self).__init__()

		# initialize the base model and the classification layer
		self.baseModel = baseModel
		self.classifier = nn.Linear(baseModel.classifier.in_features,
			numClasses)

		# set the classifier of our base model to produce outputs
		# from the last convolution block
		self.baseModel.classifier = nn.Identity()
```

我们首先定义我们的自定义`nn.Module`类（**第 5 行**）。这通常是在架构更复杂时完成的，在定义我们的模型时允许更大的灵活性。在类内部，我们的第一项工作是定义`__init__`函数来初始化对象的状态。

第 7 行上的`super`方法将允许访问基类的方法。然后，在第 **10** 行，我们将基本模型初始化为构造函数（`__init__`）中传递的`baseModel`参数。然后我们创建一个单独的分类输出层（**第 11 行**），带有 **11 个输出**，每个输出代表我们之前定义的一个类。最后，由于我们使用了自己的分类层，我们用`nn.Identity`替换了`baseModel`的内置分类层，这只是一个占位符层。因此，`baseModel`的内置分类器将正好反映其分类层之前的卷积模块的输出。

```py
	# we decorate the *forward()* method with *autocast()* to enable 
	# mixed-precision training in a distributed manner
	@autocast()
	def forward(self, x):
		# pass the inputs through the base model and then obtain the
		# classifier outputs
		features = self.baseModel(x)
		logits = self.classifier(features)

		# return the classifier outputs
		return logits
```

在**第 21 行**上，我们定义了自定义模型的`forward()`道次，但在此之前，我们用`@autocast()`修饰模型。这个 decorator 函数在训练期间支持混合精度，由于数据类型的智能分配，这实质上使您的训练更快。我已经把链接到了 **TensorFlow** 的一个博客，里面详细解释了混合精度。最后，在**第 24 行和第 25 行**上，我们获得`baseModel`输出，并将其通过自定义`classifier`层以获得最终输出。

## 使用分布式训练来训练 PyTorch 分类器

我们的下一个目的地是`train_distributed.py`，在那里我们将进行模型训练，并学习如何使用多个 GPU！

```py
# USAGE
# python train_distributed.py

# import the necessary packages
from pyimagesearch.food_classifier import FoodClassifier
from pyimagesearch import config
from pyimagesearch import create_dataloaders
from sklearn.metrics import classification_report
from torchvision.models import densenet121
from torchvision import transforms
from tqdm import tqdm
from torch import nn
from torch import optim
import matplotlib.pyplot as plt
import numpy as np
import torch
import time

# determine the number of GPUs we have
NUM_GPU = torch.cuda.device_count()
print(f"[INFO] number of GPUs found: {NUM_GPU}...")

# determine the batch size based on the number of GPUs
BATCH_SIZE = config.LOCAL_BATCH_SIZE * NUM_GPU
print(f"[INFO] using a batch size of {BATCH_SIZE}...")
```

`torch.cuda.device_count()`函数（**第 20 行**）将列出我们系统中兼容 CUDA 的 GPU 数量。这将用于确定我们的全局批量大小（**行 24**），即`config.LOCAL_BATCH_SIZE * NUM_GPU`。这是因为如果我们的全局批量大小是`B`，并且我们有`N`兼容 CUDA 的 GPU，那么每个 GPU 都会处理批量大小`B/N`的数据。例如，对于全局批量`12`和`2`兼容 CUDA 的 GPU，每个 GPU 都会评估批量`6`的数据。

```py
# define augmentation pipelines
trainTansform = transforms.Compose([
	transforms.RandomResizedCrop(config.IMAGE_SIZE),
	transforms.RandomHorizontalFlip(),
	transforms.RandomRotation(90),
	transforms.ToTensor(),
	transforms.Normalize(mean=config.MEAN, std=config.STD)
])
testTransform = transforms.Compose([
	transforms.Resize((config.IMAGE_SIZE, config.IMAGE_SIZE)),
	transforms.ToTensor(),
	transforms.Normalize(mean=config.MEAN, std=config.STD)
])

# create data loaders
(trainDS, trainLoader) = create_dataloaders.get_dataloader(config.TRAIN,
	transforms=trainTansform, bs=BATCH_SIZE)
(valDS, valLoader) = create_dataloaders.get_dataloader(config.VAL,
	transforms=testTransform, bs=BATCH_SIZE, shuffle=False)
(testDS, testLoader) = create_dataloaders.get_dataloader(config.TEST,
	transforms=testTransform, bs=BATCH_SIZE, shuffle=False)
```

接下来，我们使用 PyTorch 的一个非常方便的函数，称为`torchvision.transforms`。它不仅有助于构建复杂的转换管道，而且还赋予我们对选择使用的转换的许多控制权。

注意**第 28-34 行**，我们为我们的训练集图像使用了几个数据增强，如`RandomHorizontalFlip`、`RandomRotation`等。我们还使用此函数将均值和标准差归一化值添加到我们的数据集。

我们再次使用`torchvision.transforms`进行测试转换（**第 35-39 行**），但是我们没有添加额外的扩充。相反，我们通过在`create_dataloaders`脚本中创建的`get_dataloader`函数传递这些实例，并分别获得训练、验证和测试数据集和数据加载器（**第 42-47 行**）。

```py
# load up the DenseNet121 model
baseModel = densenet121(pretrained=True)

# loop over the modules of the model and if the module is batch norm,
# set it to non-trainable
for module, param in zip(baseModel.modules(), baseModel.parameters()):
	if isinstance(module, nn.BatchNorm2d):
		param.requires_grad = False

# initialize our custom model and flash it to the current device
model = FoodClassifier(baseModel, len(trainDS.classes))
model = model.to(config.DEVICE)
```

我们选择`densenet121`作为我们的基础模型来覆盖我们模型架构的大部分（**Line 50**）。然后我们在`densenet121`层上循环，并将`batch_norm`层设置为不可训练（行 54-56）。这样做是为了避免由于批次大小不同而导致的批次标准化不稳定的问题。一旦完成，我们将`densenet121`发送给`FoodClassifier`类，并初始化我们的定制模型（**Line 59**）。最后，我们将模型加载到我们的设备上（**第 60 行**）。

```py
# if we have more than one GPU then parallelize the model
if NUM_GPU > 1:
	model = nn.DataParallel(model)

# initialize loss function, optimizer, and gradient scaler
lossFunc = nn.CrossEntropyLoss()
opt = optim.Adam(model.parameters(), lr=config.LR * NUM_GPU)
scaler = torch.cuda.amp.GradScaler(enabled=True)

# initialize a learning-rate (LR) scheduler to decay the it by a factor
# of 0.1 after every 10 epochs
lrScheduler = optim.lr_scheduler.StepLR(opt, step_size=10, gamma=0.1)

# calculate steps per epoch for training and validation set
trainSteps = len(trainDS) // BATCH_SIZE
valSteps = len(valDS) // BATCH_SIZE

# initialize a dictionary to store training history
H = {"train_loss": [], "train_acc": [], "val_loss": [],
	"val_acc": []}
```

首先，我们使用一个条件语句来检查我们的系统是否适合 PyTorch 数据并行（**行 63 和 64**）。如果条件为真，我们通过`nn.DataParallel`模块传递我们的模型，并将我们的模型并行化。然后，在**第 67-69 行**，我们定义我们的损失函数，优化器，并创建一个 PyTorch 渐变缩放器实例。梯度缩放器是一个非常有用的工具，有助于将混合精度引入梯度计算。然后，我们初始化一个学习率调度器，使其每 10 个历元衰减一个因子的值（**行 73**）。

在**第 76 行和第 77 行**，我们为训练和验证批次计算每个时期的步骤。第 **80** 行和第 **81** 行的`H`变量将是我们的训练历史字典，包含训练损失、训练精度、验证损失和验证精度等值。

```py
# loop over epochs
print("[INFO] training the network...")
startTime = time.time()

for e in tqdm(range(config.EPOCHS)):
	# set the model in training mode
	model.train()

	# initialize the total training and validation loss
	totalTrainLoss = 0
	totalValLoss = 0

	# initialize the number of correct predictions in the training
	# and validation step
	trainCorrect = 0
	valCorrect = 0

	# loop over the training set
	for (x, y) in trainLoader:
		with torch.cuda.amp.autocast(enabled=True):
			# send the input to the device
			(x, y) = (x.to(config.DEVICE), y.to(config.DEVICE))

			# perform a forward pass and calculate the training loss
			pred = model(x)
			loss = lossFunc(pred, y)

		# calculate the gradients
		scaler.scale(loss).backward()
		scaler.step(opt)
		scaler.update()
		opt.zero_grad()

		# add the loss to the total training loss so far and
		# calculate the number of correct predictions
		totalTrainLoss += loss.item()
		trainCorrect += (pred.argmax(1) == y).type(
			torch.float).sum().item()

	# update our LR scheduler
	lrScheduler.step()
```

为了评估我们的模型训练的速度有多快，我们对训练过程进行计时（**Line 85**）。为了开始我们的模型训练，我们开始在**第 87 行**循环我们的纪元。我们首先将 PyTorch 定制模型设置为训练模式（**第 89 行**），并初始化训练和验证损失以及正确预测（**第 92-98 行**）。

然后，我们使用 train dataloader（**Line 101**）循环我们的训练集。一旦进入训练集循环，我们首先启用混合精度（**行 102**）并将输入（数据和标签）加载到 CUDA 设备（**行 104**）。最后，在**第 107 行和第 108 行**，我们让我们的模型执行向前传递，并使用我们的损失函数计算损失。

`scaler.scale(loss).backward`函数自动为我们计算梯度（**第 111 行**），然后我们将其插入模型权重并更新模型（**第 111-113 行**）。最后，我们在完成一遍后使用`opt.zero_grad`重置梯度，因为`backward`函数不断累积梯度（我们每次只需要逐步梯度）。

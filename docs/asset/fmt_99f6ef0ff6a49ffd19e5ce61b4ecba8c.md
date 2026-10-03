
```py
# import the necessary packages
from . import config
from torch.nn import ConvTranspose2d
from torch.nn import Conv2d
from torch.nn import MaxPool2d
from torch.nn import Module
from torch.nn import ModuleList
from torch.nn import ReLU
from torchvision.transforms import CenterCrop
from torch.nn import functional as F
import torch
```

在**第 2-11 行**，我们从 PyTorch 导入必要的层、模块和激活函数，我们将使用它们来构建我们的模型。

总的来说，我们的 U-Net 模型将由一个`Encoder`类和一个`Decoder`类组成。编码器将逐渐减小空间维度来压缩信息。此外，它将增加通道的数量，即每个阶段的特征图的数量，使我们的模型能够捕捉我们图像中的不同细节或特征。另一方面，解码器将采用最终的编码器表示，并逐渐增加空间维度和减少通道数量，以最终输出与输入图像具有相同空间维度的分割掩模。

接下来，我们定义一个`Block`模块作为编码器和解码器架构的构建单元。值得注意的是，我们定义的所有模型或模型子部分都需要从 PyTorch `Module`类继承，该类是 PyTorch 中所有神经网络模块的父类。

```py
class Block(Module):
	def __init__(self, inChannels, outChannels):
		super().__init__()
		# store the convolution and RELU layers
		self.conv1 = Conv2d(inChannels, outChannels, 3)
		self.relu = ReLU()
		self.conv2 = Conv2d(outChannels, outChannels, 3)

	def forward(self, x):
		# apply CONV => RELU => CONV block to the inputs and return it
		return self.conv2(self.relu(self.conv1(x)))
```

我们从在第 13-23 行的**上定义我们的`Block`类开始。该模块的功能是获取具有`inChannels`个通道的输入特征图，应用两个卷积运算并在它们之间进行 ReLU 激活，并返回具有`outChannels`个通道的输出特征图。**

`__init__`构造器将两个参数`inChannels`和`outChannels`（**第 14 行**）作为输入，这两个参数分别确定输入特征图和输出特征图中的通道数。

我们初始化两个卷积层（即`self.conv1`和`self.conv2`）以及第 17-19 行上的一个 ReLU 激活。在**第 21-23 行**上，我们定义了`forward`函数，该函数将我们的特征图`x`作为输入，应用`self.conv1 => self.relu => self.conv2`操作序列并返回输出特征图。

```py
class Encoder(Module):
	def __init__(self, channels=(3, 16, 32, 64)):
		super().__init__()
		# store the encoder blocks and maxpooling layer
		self.encBlocks = ModuleList(
			[Block(channels[i], channels[i + 1])
			 	for i in range(len(channels) - 1)])
		self.pool = MaxPool2d(2)

	def forward(self, x):
		# initialize an empty list to store the intermediate outputs
		blockOutputs = []

		# loop through the encoder blocks
		for block in self.encBlocks:
			# pass the inputs through the current encoder block, store
			# the outputs, and then apply maxpooling on the output
			x = block(x)
			blockOutputs.append(x)
			x = self.pool(x)

		# return the list containing the intermediate outputs
		return blockOutputs
```

接下来，我们在第 25-47 行的**上定义我们的`Encoder`类。类构造器（即`__init__`方法）将通道维度（**行 26**）的元组（即`channels`）作为输入。请注意，第一个值表示我们的输入图像中的通道数量，随后的数字逐渐使通道尺寸加倍。**

我们首先在第 29-31 行的**上 PyTorch 的`ModuleList`功能的帮助下初始化编码器的块列表（即`self.encBlocks`）。每个`Block`获取前一个块的输入通道，并将输出特征图中的通道加倍。我们还初始化了一个`MaxPool2d()`层，它将特征图的空间维度（即高度和宽度）减少了 2 倍。**

最后，我们在第 34-47 行的**上为我们的编码器定义了`forward`函数。该功能将图像`x`作为输入，如**行 34** 所示。在第 36**行**上，我们初始化一个空的`blockOutputs`列表，存储来自编码器模块的中间输出。请注意，这将使我们能够稍后将这些输出传递给解码器，在那里可以用解码器特征映射来处理它们。**

在**第 39-44 行**上，我们循环通过编码器中的每个块，通过该块处理输入特征图（**第 42 行**，并将该块的输出添加到我们的`blockOutputs`列表中。然后，我们对我们的块输出应用最大池操作（**行 44**）。这是对编码器中的每个块进行的。

最后，我们在第 47 行的**返回我们的`blockOutputs`列表。**

```py
class Decoder(Module):
	def __init__(self, channels=(64, 32, 16)):
		super().__init__()
		# initialize the number of channels, upsampler blocks, and
		# decoder blocks
		self.channels = channels
		self.upconvs = ModuleList(
			[ConvTranspose2d(channels[i], channels[i + 1], 2, 2)
			 	for i in range(len(channels) - 1)])
		self.dec_blocks = ModuleList(
			[Block(channels[i], channels[i + 1])
			 	for i in range(len(channels) - 1)])

	def forward(self, x, encFeatures):
		# loop through the number of channels
		for i in range(len(self.channels) - 1):
			# pass the inputs through the upsampler blocks
			x = self.upconvs[i](x)

			# crop the current features from the encoder blocks,
			# concatenate them with the current upsampled features,
			# and pass the concatenated output through the current
			# decoder block
			encFeat = self.crop(encFeatures[i], x)
			x = torch.cat([x, encFeat], dim=1)
			x = self.dec_blocks[i](x)

		# return the final decoder output
		return x

	def crop(self, encFeatures, x):
		# grab the dimensions of the inputs, and crop the encoder
		# features to match the dimensions
		(_, _, H, W) = x.shape
		encFeatures = CenterCrop([H, W])(encFeatures)

		# return the cropped features
		return encFeatures
```

现在我们定义我们的`Decoder`类（**第 50-87 行**）。类似于编码器定义，解码器`__init__`方法将信道维度（**行 51**）的元组（即`channels`）作为输入。请注意，与编码器端相比，这里的不同之处在于通道逐渐减少 2 倍，而不是增加。

我们初始化**线 55** 上的通道数。此外，在**第 56-58 行**，我们定义了一列上采样块（即`self.upconvs`），它们使用`ConvTranspose2d`层以因子 2 对特征图的空间维度（即高度和宽度）进行上采样。此外，该层还将通道数量减少了 1/2。

最后，我们为解码器初始化一个类似于编码器端的块列表（即`self.dec_Blocks`）。

在**第 63-75 行**，我们定义了`forward`函数，它将我们的特征图`x`和来自编码器的中间输出列表（即`encFeatures`）作为输入。从**行 65** 开始，我们循环遍历多个通道，并执行以下操作：

*   首先，我们通过我们的第 *i* 上采样块（**行 67**）对解码器的输入（即`x`）进行上采样

*   由于我们必须（沿着通道维度）将来自编码器的第 *i*（即`encFeatures[i]`）个中间特征图与来自上采样块的当前输出`x`连接起来，我们需要确保`encFeatures[i]`和`x`的空间维度匹配。为了完成这个，我们在第 73 行使用了我们的`crop`函数。

*   接下来，我们沿着**行 74** 上的通道维度，将我们裁剪的编码器特征图（即`encFeat`）与我们当前的上采样特征图`x`连接起来

*   最后，我们将级联的输出通过我们的第 *i* 个解码器模块（**线 75**）

循环完成后，我们在**线 78** 上返回最终的解码器输出。

在**第 80-87 行**，我们定义了我们的裁剪函数，该函数从编码器（即`encFeatures`）获取一个中间特征图，从解码器（即`x`）获取一个特征图输出，并在空间上将前者裁剪为后者的尺寸。

为此，我们首先获取第 83 行**上`x`的空间尺寸（即高度`H`和宽度`W`）。然后，我们使用`CenterCrop`函数（**行 84**）将`encFeatures`裁剪到空间维度`[H, W]`，并最终在**行 87** 上返回裁剪后的输出。**

既然我们已经定义了组成我们的 U-Net 模型的子模块，我们就准备构建我们的 U-Net 模型类。

```py
class UNet(Module):
	def __init__(self, encChannels=(3, 16, 32, 64),
		 decChannels=(64, 32, 16),
		 nbClasses=1, retainDim=True,
		 outSize=(config.INPUT_IMAGE_HEIGHT,  config.INPUT_IMAGE_WIDTH)):
		super().__init__()
		# initialize the encoder and decoder
		self.encoder = Encoder(encChannels)
		self.decoder = Decoder(decChannels)

		# initialize the regression head and store the class variables
		self.head = Conv2d(decChannels[-1], nbClasses, 1)
		self.retainDim = retainDim
		self.outSize = outSize
```

我们首先定义`__init__`构造函数方法（**第 91-103 行**）。它将以下参数作为输入：

*   `encChannels`：元组定义了当我们的输入通过编码器时通道维度的逐渐增加。我们从 3 个通道（即 RGB）开始，然后将通道数量增加一倍。

*   `decChannels`：元组定义了当我们的输入通过解码器时，信道维度的逐渐减小。我们每走一步都将通道减少 2 倍。

*   `nbClasses`：这定义了我们必须对每个像素进行分类的分割类别的数量。这通常对应于我们的输出分割图中的通道数，其中每个类有一个通道。

    *   因为我们正在处理两个类（即，二进制分类），所以我们保持单个通道并使用阈值进行分类，这将在后面讨论。

*   `retainDim`：表示是否要保留原来的输出尺寸。

*   `outSize`：决定输出分割图的空间尺寸。我们将其设置为与输入图像相同的尺寸（即（`config.INPUT_IMAGE_HEIGHT, config.INPUT_IMAGE_WIDTH`））。

在第 97 和 98 行上，我们初始化我们的编码器和解码器网络。此外，我们初始化一个卷积头，稍后通过它将我们的解码器输出作为输入，并输出我们的具有`nbClasses`个通道的分割图（**行 101**）。

我们还在**行 102 和 103** 上初始化`self.retainDim`和`self.outSize`属性。

```py
def forward(self, x):
		# grab the features from the encoder
		encFeatures = self.encoder(x)

		# pass the encoder features through decoder making sure that
		# their dimensions are suited for concatenation
		decFeatures = self.decoder(encFeatures[::-1][0],
			encFeatures[::-1][1:])

		# pass the decoder features through the regression head to
		# obtain the segmentation mask
		map = self.head(decFeatures)

		# check to see if we are retaining the original output
		# dimensions and if so, then resize the output to match them
		if self.retainDim:
			map = F.interpolate(map, self.outSize)

		# return the segmentation map
		return map
```

最后，我们准备讨论我们的 U-Net 模型的`forward`功能（**第 105-124 行**）。

我们从通过编码器传递输入`x`开始。这将输出编码器特征图列表（即`encFeatures`，如**行 107** 所示。注意`encFeatures`列表包含从第一个编码器模块输出到最后一个的所有特征映射，如前所述。所以我们可以把这个列表中的特征图顺序倒过来：`encFeatures[::-1]`。

现在`encFeatures[::-1]`列表包含逆序的特征映射输出（即从最后一个到第一个编码器模块）。请注意，这一点很重要，因为在解码器端，我们将从最后一个编码器模块输出到第一个编码器模块输出开始利用编码器特征映射。

接下来，我们通过**线 111** 将最终编码器块的输出（即`encFeatures[::-1][0]`）和所有中间编码器块的特征映射输出（即`encFeatures[::-1][1:]`）传递给解码器。解码器的输出存储为`decFeatures`。

我们将解码器输出传递给我们的卷积头（**行 116**）以获得分段掩码。

最后，我们检查`self.retainDim`属性是否为`True`（**第 120 行**）。如果是，我们将最终分割图插值到由`self.outSize`（**行 121**）定义的输出尺寸。我们在第 124 行返回最终的分割图。

这就完成了我们的 U-Net 模型的实现。接下来，我们将了解细分渠道的培训程序。

### 训练我们的细分模型

现在我们已经实现了数据集类和模型架构，我们准备在 PyTorch 中构建和训练我们的分段管道。让我们从项目目录中打开`train.py`文件。

具体来说，我们将详细了解以下内容：

*   构建数据加载管道

*   初始化模型和训练参数

*   定义训练循环

*   可视化训练和测试损失曲线

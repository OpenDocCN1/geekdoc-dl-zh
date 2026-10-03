
```py
def generate_adversarial_batch(model, total, images, labels, dims,
	eps=0.01):
	# unpack the image dimensions into convenience variables
	(h, w, c) = dims

	# we're constructing a data generator here so we need to loop
	# indefinitely
	while True:
		# initialize our perturbed images and labels
		perturbImages = []
		perturbLabels = []

		# randomly sample indexes (without replacement) from the
		# input data
		idxs = np.random.choice(range(0, len(images)), size=total,
			replace=False)

		# loop over the indexes
		for i in idxs:
			# grab the current image and label
			image = images[i]
			label = labels[i]

			# generate an adversarial image
			adversary = generate_image_adversary(model,
				image.reshape(1, h, w, c), label, eps=eps)

			# update our perturbed images and labels lists
			perturbImages.append(adversary.reshape(h, w, c))
			perturbLabels.append(label)

		# yield the perturbed images and labels
		yield (np.array(perturbImages), np.array(perturbLabels))
```

由于我们在之前的帖子中详细讨论了该函数，所以我将推迟对该函数的完整讨论，但在高级别上，您可以看到该函数：

1. 从我们的输入`images`集（通常是我们的训练集或测试集）中随机抽取 *N 个*图像（`total`）
2. 然后，我们使用 FGSM 从我们随机采样的图像中生成对立的例子
3. 该函数通过将对立的图像和标签返回给调用函数来完成

**这里最重要的一点是`generate_adversarial_batch`方法只返回*和*对立的图像。**

然而，这个帖子的目标是**包含*正常图像*和敌对图像**的混合训练。因此，我们需要实现第二个助手函数：

```py
def generate_mixed_adverserial_batch(model, total, images, labels,
	dims, eps=0.01, split=0.5):
	# unpack the image dimensions into convenience variables
	(h, w, c) = dims

	# compute the total number of training images to keep along with
	# the number of adversarial images to generate
	totalNormal = int(total * split)
	totalAdv = int(total * (1 - split))
```

顾名思义，`generate_mixed_adverserial_batch`创造了一个混合了*和*正常形象和敌对形象的作品。

此方法有几个参数，包括：

1. 我们正在训练和使用 CNN 来生成敌对的图像
2. `total`：我们每批需要的图像总数
3. `images`：输入图像集（通常是我们的训练或测试分割）
4. `labels`：对应的属于`images`的分类标签
5. `dims`：输入图像的空间尺寸
6. `eps`：用于生成对抗图像的小ε值
7. `split`：正常图像与对抗图像的百分比；在这里，我们做的是五五分成

从那里，我们将`dims`元组分解成我们的高度、宽度和通道数（**第 43 行**）。

我们还基于我们的`split`（**第 47 行和第 48 行**）导出训练图像的总数和对抗图像的数量。

现在让我们深入了解数据生成器本身：

```py
	# we're constructing a data generator so we need to loop
	# indefinitely
	while True:
		# randomly sample indexes (without replacement) from the
		# input data and then use those indexes to sample our normal
		# images and labels
		idxs = np.random.choice(range(0, len(images)),
			size=totalNormal, replace=False)
		mixedImages = images[idxs]
		mixedLabels = labels[idxs]

		# again, randomly sample indexes from the input data, this
		# time to construct our adversarial images
		idxs = np.random.choice(range(0, len(images)), size=totalAdv,
			replace=False)
```

**第 52 行**开始一个无限循环，一直持续到训练过程完成。

然后，我们从我们的输入集中随机抽取总共`totalNormal`幅图像（**第 56-59 行**）。

接下来，**行 63 和 64** 执行第二轮随机采样，这次是为了对抗图像生成。

我们现在可以循环这些`idxs`：

```py
		# loop over the indexes
		for i in idxs:
			# grab the current image and label, then use that data to
			# generate the adversarial example
			image = images[i]
			label = labels[i]
			adversary = generate_image_adversary(model,
				image.reshape(1, h, w, c), label, eps=eps)

			# update the mixed images and labels lists
			mixedImages = np.vstack([mixedImages, adversary])
			mixedLabels = np.vstack([mixedLabels, label])

		# shuffle the images and labels together
		(mixedImages, mixedLabels) = shuffle(mixedImages, mixedLabels)

		# yield the mixed images and labels to the calling function
		yield (mixedImages, mixedLabels)
```

对于每个图像索引`i`，我们：

1. 抓取当前`image`和`label`（**线 70 和 71**）
2. 通过 FGSM 生成对抗图像（**行 72 和 73**）
3. 用我们的敌对形象和标签更新我们的`mixedImages`和`mixedLabels`列表（**第 76 行和第 77 行**）

**80 线**联合洗牌我们的`mixedImages`和`mixedLabels`。我们执行这种混洗操作是因为正常图像和敌对图像被顺序地加在一起，这意味着正常图像出现在列表的*前面*，而敌对图像出现在列表的*后面*。洗牌确保我们的数据样本在整个批次中随机分布。

然后，将混洗后的一批数据交给调用函数。

### 创建我们的混合图像和对抗图像训练脚本

实现了所有的助手函数后，我们就可以创建我们的训练脚本了。

打开项目结构中的`train_mixed_adverserial_defense.py`文件，让我们开始工作：

```py
# import the necessary packages
from pyimagesearch.simplecnn import SimpleCNN
from pyimagesearch.datagen import generate_mixed_adverserial_batch
from pyimagesearch.datagen import generate_adversarial_batch
from tensorflow.keras.optimizers import Adam
from tensorflow.keras.utils import to_categorical
from tensorflow.keras.datasets import mnist
import numpy as np
```

**第 2-8 行**导入我们需要的 Python 包。请注意我们的定制实施，包括：

1. 我们将要训练的 CNN 架构。
2. `generate_mixed_adverserial_batch`：批量生成*正常图像和对抗图像*
3. *`generate_adversarial_batch`：生成一批*专属*的敌对图像*

我们将在 MNIST 数据集上训练`SimpleCNN`，现在让我们加载并预处理它：

```py
# load MNIST dataset and scale the pixel values to the range [0, 1]
print("[INFO] loading MNIST dataset...")
(trainX, trainY), (testX, testY) = mnist.load_data()
trainX = trainX / 255.0
testX = testX / 255.0

# add a channel dimension to the images
trainX = np.expand_dims(trainX, axis=-1)
testX = np.expand_dims(testX, axis=-1)

# one-hot encode our labels
trainY = to_categorical(trainY, 10)
testY = to_categorical(testY, 10)
```

**第 12 行**从磁盘加载 MNIST 数字数据集。然后，我们通过以下方式对其进行预处理：

1. 将像素强度从范围*[0，255]*缩放到*[0，1]*
2. 向数据添加批次维度
3. 一键编码标签

我们现在可以编译我们的模型了：

```py
# initialize our optimizer and model
print("[INFO] compiling model...")
opt = Adam(lr=1e-3)
model = SimpleCNN.build(width=28, height=28, depth=1, classes=10)
model.compile(loss="categorical_crossentropy", optimizer=opt,
	metrics=["accuracy"])

# train the simple CNN on MNIST
print("[INFO] training network...")
model.fit(trainX, trainY,
	validation_data=(testX, testY),
	batch_size=64,
	epochs=20,
	verbose=1)
```

**第 26-29 行**编译我们的模型。然后，我们根据我们的`trainX`和`trainY`数据在**的第 33-37 行**上训练它。

培训后，下一步是评估模型：

```py
# make predictions on the testing set for the model trained on
# non-adversarial images
(loss, acc) = model.evaluate(x=testX, y=testY, verbose=0)
print("[INFO] normal testing images:")
print("[INFO] loss: {:.4f}, acc: {:.4f}\n".format(loss, acc))

# generate a set of adversarial from our test set (so we can evaluate
# our model performance *before* and *after* mixed adversarial
# training)
print("[INFO] generating adversarial examples with FGSM...\n")
(advX, advY) = next(generate_adversarial_batch(model, len(testX),
	testX, testY, (28, 28, 1), eps=0.1))

# re-evaluate the model on the adversarial images
(loss, acc) = model.evaluate(x=advX, y=advY, verbose=0)
print("[INFO] adversarial testing images:")
print("[INFO] loss: {:.4f}, acc: {:.4f}\n".format(loss, acc))
```

**第 41-43 行**根据我们的测试数据评估模型。

然后我们在第 49 行和第 50 行的**上生成一组*专有的*敌对图像。**

然后，我们的模型被重新评估，这一次是在对抗性图像上（**第 53-55 行**）。

正如我们将在下一节中看到的，我们的模型将在原始测试数据上表现良好，但在敌对图像上准确性将*骤降*。

**为了帮助防御敌对攻击，我们可以在由*正常图像和敌对示例组成的数据批次上微调模型。**

下面的代码块完成了这项任务：

```py
# lower the learning rate and re-compile the model (such that we can
# fine-tune it on the mixed batches of normal images and dynamically
# generated adversarial images)
print("[INFO] re-compiling model...")
opt = Adam(lr=1e-4)
model.compile(loss="categorical_crossentropy", optimizer=opt,
	metrics=["accuracy"])

# initialize our data generator to create data batches containing
# a mix of both *normal* images and *adversarial* images
print("[INFO] creating mixed data generator...")
dataGen = generate_mixed_adverserial_batch(model, 64,
	trainX, trainY, (28, 28, 1), eps=0.1, split=0.5)

# fine-tune our CNN on the adversarial images
print("[INFO] fine-tuning network on dynamic mixed data...")
model.fit(
	dataGen,
	steps_per_epoch=len(trainX) // 64,
	epochs=10,
	verbose=1)
```

第 61-63 行降低我们的学习速度，然后重新编译我们的模型。

从那里，我们创建我们的数据生成器（**第 68 行和第 69 行**）。在这里，我们告诉我们的数据生成器使用我们的`model`来生成数据批次（每批中有`64`个数据点），从我们的训练数据中采样，对于正常图像和敌对图像，以 50/50 的比例进行分割。

**通过我们的`dataGen`到`model.fit`允许我们的 CNN 在这些混合批次上接受训练。**

让我们进行最后一轮评估：

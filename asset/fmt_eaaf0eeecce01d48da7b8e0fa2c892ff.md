
```
Model: "sequential_6"

Layer (type)                 Output Shape              Param #
=================================================================
vgg16 (Model)                (None, 7, 7, 512)         14714688
_________________________________________________________________
flatten_5 (Flatten)          (None, 25088)             0
_________________________________________________________________
dense_13 (Dense)             (None, 1024)              25691136
_________________________________________________________________
dense_14 (Dense)             (None, 1024)              1049600
_________________________________________________________________
dense_15 (Dense)             (None, 6)                 6150
=================================================================
Total params: 41,461,574
Trainable params: 26,746,886
Non-trainable params: 14,714,688
_________________________________________________________________
None
Train on 46 samples, validate on 21 samples
Epoch 1/50
 - 25s - loss: 4.6965 - accuracy: 0.1957 - val_loss: 4.2004 - val_accuracy: 0.3333
Epoch 2/50
 - 27s - loss: 5.0228 - accuracy: 0.3043 - val_loss: 5.6886 - val_accuracy: 0.1905
Epoch 3/50
 - 29s - loss: 4.2033 - accuracy: 0.4348 - val_loss: 3.1784 - val_accuracy: 0.3810
Epoch 4/50
 - 31s - loss: 1.7474 - accuracy: 0.5652 - val_loss: 1.7178 - val_accuracy: 0.3810
Epoch 5/50
 - 31s - loss: 1.0725 - accuracy: 0.5435 - val_loss: 0.3896 - val_accuracy: 0.9048

... ...

 - 33s - loss: 1.7668e-04 - accuracy: 1.0000 - val_loss: 0.1156 - val_accuracy: 0.9048
Epoch 49/50
 - 34s - loss: 1.6812e-04 - accuracy: 1.0000 - val_loss: 0.1155 - val_accuracy: 0.9048
Epoch 50/50
 - 35s - loss: 1.6058e-04 - accuracy: 1.0000 - val_loss: 0.1147 - val_accuracy: 0.9048
```

训练完成后，你将能够使用训练好的神经网络模型对您自己的图像进行分类。示例 5.6f 展示了如何加载新训练的模型，并使用 `X` 和 `Y` 测试图像评估其性能：

## 示例 5.6F：TRANSFERLEARNINGKERAS. IPYNB 程序（第 6 部分）

```python
model = load_model('model.h5')
score = model.evaluate(testX, testY, verbose=0)
print('Test loss:', score[0])
print('Test accuracy:', score[1])
```

以下是输出结果，显示了损失值和准确率。在此例中，准确率为 39%。你可以通过增加样本数量或增加训练轮次（即更多轮训练）来提高准确率。

```
Test loss: 2.6502907276153564
Test accuracy: 0.39130434
```

示例 5.6g 是用于对 `X` 测试图像数据进行预测的代码。

## 示例 5.6G：TRANSFERLEARNINGKERAS. IPYNB 程序（第 7 部分）

```python
names = model.predict(testX)
print(len(testX))
print((trainX[0,:].shape))
print(name)
print(testY)
```

以下是输出结果：

```
23
(224, 224, 3)
Forearm
[[0. 0. 1. 0. 0. 0.]
 [0. 0. 1. 0. 0. 0.]
 [0. 0. 0. 0. 1. 0.]
 [1. 0. 0. 0. 0. 0.]
 [1. 0. 0. 0. 0. 0.]
 [0. 0. 0. 0. 1. 0.]
 [1. 0. 0. 0. 0. 0.]
 [0. 1. 0. 0. 0. 0.]
 [0. 0. 1. 0. 0. 0.]
 [0. 0. 0. 1. 0. 0.]
 [0. 0. 0. 0. 0. 1.]
 [0. 0. 0. 1. 0. 0.]
 [0. 1. 0. 0. 0. 0.]
 [1. 0. 0. 0. 0. 0.]
 [0. 0. 0. 1. 0. 0.]
 [0. 0. 0. 0. 0. 1.]
 [0. 0. 1. 0. 0. 0.]
 [0. 0. 1. 0. 0. 0.]
 [1. 0. 0. 0. 0. 0.]
 [0. 1. 0. 0. 0. 0.]
 [0. 0. 0. 0. 1. 0.]
 [1. 0. 0. 0. 0. 0.]
 [0. 0. 1. 0. 0. 0.]]
```

示例 5.6h 是用于对特定图像文件进行预测的代码：

## 示例 5.6H：TRANSFERLEARNINGKERAS. IPYNB 程序（第 8 部分）

```python
import numpy as np
from keras.preprocessing import image
base_dir = datapath
testfile = base_dir +'\Face\elen_f4-r02-03.jpg'
image_size = 224
test_image = image.load_img(testfile , target_size=(image_size,
image_size))
test_image = image.img_to_array(test_image)
test_image = np.expand_dims(test_image, axis=0)
results = model.predict(test_image)
print(results)
i=0
prediction="Unknown"
for name in classNames:
    if results[0] [i]>0.4:
        prediction=name
        break
    i += 1
print(prediction)

plt.figure()
plt.title(str(testfile))
plt.imshow(image.load_img(testfile ))
plt.show()
```

以下是输出结果，图 5.4 是用于预测的图像：

```
[[0.0000000e+00 1.4933567e-10 0.0000000e+00 0.0000000e+00 1.0000000e+00
 0.0000000e+00]]
Neck
```

该示例的完整代码可在本书配套示例代码的第 6 章文件夹中的 Jupyter Notebook 文件 `TransferLearningKeras.ipynb` 中找到。你可以从网页浏览器中编辑和运行该文件，如图 5.5 所示。

![](img/0af3630b4fb74ae50fd5239700832216_250_0.png)

**图 5.4：** 用于分类的测试图像

![](img/0af3630b4fb74ae50fd5239700832216_250_1.png)

**图 5.5：** 在网页浏览器中的 `TransferLearningKeras.ipynb` 文件

**练习 5.5**

使用不同的预训练模型运行前面的 Python 程序，并评论其性能，即训练所需的时间和可达到的准确率。

**练习 6.6**

在前面的 Python 程序中添加更多基础模型，并评论其性能。

模型优化器是迁移学习的关键因素之一。更多详情，请参阅以下内容：

```
https://keras.io/api/optimizers/
```

示例 5.7 展示了另一个用于皮肤癌图像分类的迁移学习版本。在此例中，使用 `ImageDataGenerator()` 函数来存储图像，并使用 `model.fit_generator()` 函数来训练模型。同样，我们将分节展示代码。完整代码可在名为 `TransferLearningKeras2.ipynb` 的 IPython Jupyter Notebook 文件中找到，如图 5.6 所示。

![](img/0af3630b4fb74ae50fd5239700832216_251_0.png)

第一部分，如示例 5.7a 所示，展示了如何加载所有需要的库。

## 示例 5.7A：TRANSFERLEARNINGKERAS2.IPYNB 程序（第 1 部分）

```python
from keras.preprocessing.image import ImageDataGenerator
import numpy as np
import matplotlib.pyplot as plt
import os
```

第二部分，如示例 5.7b 所示，展示了如何指定训练图像和测试图像的文件夹，在此例中为 `SkinArea`。然后使用 `ImageDataGenerator()` 函数来生成训练图像数据。

## 示例 5.7B：TRANSFERLEARNINGKERAS2.IPYNB 程序（第 2 部分）

```python
train_path = os.getcwd() + "\SkinArea"
test_path = os.getcwd() + "\SkinArea"

batch_size = 16
image_size = 224 # For Inception use 299

train_datagen = ImageDataGenerator(validation_split=0.3,
                                   shear_range=0.2,
                                   zoom_range=0.2,
                                   horizontal_flip=True)

train_generator = train_datagen.flow_from_directory(
                                   directory=train_path,
                                   target_size=(image_size,image_size),
                                   batch_size=batch_size,
                                   class_mode='categorical',
                                   color_mode='rgb',
                                   shuffle=True)

x_batch, y_batch = train_generator.next()

it = train_generator.class_indices
print(it.items())
print(train_generator.n)
print(np.unique(train_generator.classes))
num_classes = len(np.unique(train_generator.classes))

fig=plt.figure(figsize=(15,6))
columns = 4
rows = 4
for i in range(1, columns*rows):
    num = np.random.randint(batch_size)
    image = x_batch[num].astype(np.int)
    fig.add_subplot(rows, columns, i)
    plt.title(y_batch[num])
    plt.imshow(image)
plt.show()
```

图 5.7 展示了一些示例训练图像的绘图。

![](img/0af3630b4fb74ae50fd5239700832216_253_0.png)

**图 5.7：** 示例训练图像

第三部分，在示例 5.7c 中，展示了如何基于 `VGG16`、`ResNet50` 等创建定制的深度学习模型；训练模型；并将其保存。

## 示例 5.7C：TRANSFERLEARNINGKERAS2.IPYNB 程序（第 3 部分）

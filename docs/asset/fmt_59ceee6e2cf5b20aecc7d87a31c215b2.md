
# 训练与评估模型

对于模型，我们将使用 Tensorflow/Keras 序列模型。训练和评估过程嵌入在一个函数中，该函数将批量大小和优化器作为输入。这个函数稍后将用于评估优化器对批量大小的影响。

```py
def get_accuracy_for_batch_size(opt, batch_size):
  print("Evaluating batch size " + str(batch_size))
  # prepare iterators
  datagen = ImageDataGenerator(rescale=1.0/255.0)
  train_it = datagen.flow_from_directory(directory='train/',
    class_mode='binary', batch_size=batch_size, target_size=(200, 200))
  val_it = datagen.flow_from_directory(directory='validation/',
    class_mode='binary', batch_size=batch_size, target_size=(200, 200))
  test_it = datagen.flow_from_directory('test/',
    class_mode='binary', batch_size=batch_size, target_size=(200, 200))

  # create model
  model = keras.Sequential()
  model.add(keras.layers.Conv2D(32, (3, 3), activation='relu', kernel_initializer='he_uniform', padding='same', input_shape=(200, 200, 3)))
  model.add(keras.layers.MaxPooling2D((2, 2)))
  model.add(keras.layers.Flatten())
  model.add(keras.layers.Dense(128, activation='relu', kernel_initializer='he_uniform'))
  model.add(keras.layers.Dense(1, activation='sigmoid'))

  # compile model
  model.compile(optimizer=opt, loss='binary_crossentropy', metrics=['accuracy'])

  # train the model
  model.fit(train_it,
                      validation_data = train_it,
                      steps_per_epoch = train_it.n//train_it.batch_size,
                      validation_steps = val_it.n//val_it.batch_size,
                      epochs=5, verbose=0)

  # evaluate model
  _, acc = model.evaluate(test_it, steps=len(test_it), verbose=0)
  return acc
```

## 比较优化器：SGD vs Adam

对于不同的批量大小值（16、32、64 和 128），我们将在 5 个时期后评估 Adam 和 SGD 优化器的模型准确性。

```py
batch_size_array = [16,32,64,128]
accuracies_sgd = []
optimizer = "sgd"
for bs in batch_size_array:
  accuracies_sgd.append(get_accuracy_for_batch_size(optimizer, bs))

accuracies_adam = []
optimizer = "adam"
for bs in batch_size_array:
  accuracies_adam.append(get_accuracy_for_batch_size(optimizer, bs))
```

然后，我们将使用 `Matplotlib` 绘制结果。

```py
import matplotlib.pyplot as plt
plt.plot(batch_size_array, accuracies_sgd, color='green',label='SGD')
plt.plot(batch_size_array, accuracies_adam, color='red',label='Adam')
plt.show()
```

![](img/c821c059c76be165800bf87f0caed9ac.png)

Accuracy vs batch size for Adam & SGD optimizers

我们可以清楚地看到，对于批量 16，`SGD` 的准确度约为 62%，随着批量的增加，准确度开始迅速下降。这与 `Adam` 的情况不同，准确度下降不太明显，在批量 64 左右，准确度仍在 67% 附近，这表示增加了四倍，同时仍保持可接受的准确度。

但是，我们也可以注意到，对于这两个优化器，从批量大小 128 开始，准确性急剧下降。因此，我们可以推导出，在这个模型中，`Adam` 的最佳批量是 64，`SGD` 的最佳批量是 16。

## 数据扩充的效果

让我们首先为扩充的训练和验证数据创建新的目录。

```py
!mkdir -p train_augmented/Cat
!mkdir -p train_augmented/Dog
!mkdir -p validation_augmented/Cat
!mkdir -p validation_augmented/Dog
```

现在，让我们用原始数据和每个图像的新的调整大小和裁剪版本填充这些文件夹。这将导致最终数据集的大小是原始数据集的两倍。所述操作也通过图像预处理 Keras 库来完成：

```py
from tensorflow import image
# load dogs vs cats dataset, reshape into 200x200 files
classes = ['Cat','Dog']
photos, labels = list(), list()
files_per_class = 1000
for classe in classes:
  i = 0
  # enumerate files in the directory
  for file in listdir('PetImages/'+classe):
    if file.endswith(".jpg"):
      # determine class
      output = 0.0
      if classe == 'Dog':
        output = 1.0
      # load image
      photo = load_img('PetImages/'+classe +'/' + file, target_size=(200, 200))
      photo_resized = photo.resize((250,250))
      photo_cropped = photo_resized.crop((0,0, 200, 200))
      if i < 600:
        save_img('train_augmented/'+classe+'/'+file, photo)
        save_img('train_augmented/'+classe+'/augmented_'+file, photo_cropped)
      elif i < 800:
        save_img('validation_augmented/'+classe+'/'+file, photo)
        save_img('validation_augmented/'+classe+'/augmented_'+file, photo_cropped)
      else:
        save_img('test/'+classe+'/'+file, photo)
      i = i + 1
      if i == files_per_class:
        break
```

现在我们引入一个新的训练和评估函数，它将训练/验证文件夹以及批量大小作为输入。该函数将对所有数据集使用 `Adam` 优化器。

```py
def get_accuracy_for_batch_size_augmented_data(train_folder,validation_folder, batch_size):
  print("Evaluating batch size " + str(batch_size))
  # prepare iterators
  datagen = ImageDataGenerator(rescale=1.0/255.0)
  train_it = datagen.flow_from_directory(directory=train_folder,
    class_mode='binary', batch_size=batch_size, target_size=(200, 200))
  val_it = datagen.flow_from_directory(directory=validation_folder,
    class_mode='binary', batch_size=batch_size, target_size=(200, 200))
  test_it = datagen.flow_from_directory('test/',
    class_mode='binary', batch_size=batch_size, target_size=(200, 200))

  # create model
  model = keras.Sequential()
  model.add(keras.layers.Conv2D(32, (3, 3), activation='relu', kernel_initializer='he_uniform', padding='same', input_shape=(200, 200, 3)))
  model.add(keras.layers.MaxPooling2D((2, 2)))
  model.add(keras.layers.Flatten())
  model.add(keras.layers.Dense(128, activation='relu', kernel_initializer='he_uniform'))
  model.add(keras.layers.Dense(1, activation='sigmoid'))

  # compile model
  model.compile(optimizer="adam", loss='binary_crossentropy', metrics=['accuracy'])

  # train the model
  model.fit(train_it,
                      validation_data = train_it,
                      steps_per_epoch = train_it.n//train_it.batch_size,
                      validation_steps = val_it.n//val_it.batch_size,
                      epochs=5, verbose=0)

  # evaluate model
  _, acc = model.evaluate(test_it, steps=len(test_it), verbose=0)
  return acc
```

然后，我们将评估不同批量的准确性。在原始数据和扩充数据集的两种情况下。

```py
batch_size_array = [16,32,64,128,256]
accuracies_standard_data = []
for bs in batch_size_array:
  accuracies_standard_data.append(get_accuracy_for_batch_size_augmented_data("train/","validation/", bs))

accuracies_augmented_data = []
for bs in batch_size_array:
  accuracies_augmented_data.append(get_accuracy_for_batch_size_augmented_data("train_augmented/","validation_augmented/", bs))
```

最后，我们绘制两个数据集的结果精度值。您可能会在一个免费的 GPU 上耗尽内存，因此[考虑升级到我们的 Pro 或 Growth plan，以访问 Paperspace 上更强大的 GPU。](https://www.paperspace.com/pricing)

```py
import matplotlib.pyplot as plt
plt.plot(batch_size_array, accuracies_standard_data, color='green',label='Standard data')
plt.plot(batch_size_array, accuracies_augmented_data, color='red',label='Augmented data')
plt.legend(bbox_to_anchor =(1.25, 0.8))
plt.show()
```

![](img/b96667ab73485862a8fb937d470abebb.png)

Accuracy vs batch size for Standard & Augmented data

使用增加的数据，我们可以增加批量大小，同时降低对准确性的影响。事实上，仅用 5 个历元进行训练，我们就可以以 **58%** 的准确度读取批量 **128**，以 **57.5%** 的准确度读取 **256**。

由于结合了这两种策略（`Adam` 优化器和数据扩充），我们能够采用 128 而不是 16 的批量大小，这是 8 倍的收益，同时保持了可接受的准确率。

## 结论

在本文中，我们讨论了在训练神经网络体系结构时可能出现的批量大小限制。我们还看到了 GPU 的能力和内存容量如何影响这一因素。然后，我们评估了批量增加对模型精度的影响。最后，我们研究了如何确定我们的 GPU/模型组合的理想批量大小。

通常存在一个阈值，超过该阈值，模型的质量会随着用于模型训练的批量的增加而降低。然而，通过一些正确的方法，如案例研究中所示，这种降级可能会传递到更大的批量，从而允许我们增加该参数并更好地利用现有的 GPU 功能。

## 资源

[https://etd.ohiolink.edu/apexprod/rws_etd/send_file/send?accession=osu1587693436870594](https://etd.ohiolink.edu/apexprod/rws_etd/send_file/send?accession=osu1587693436870594)

[https://arxiv.org/pdf/1711.00489.pdf](https://arxiv.org/pdf/1711.00489.pdf)

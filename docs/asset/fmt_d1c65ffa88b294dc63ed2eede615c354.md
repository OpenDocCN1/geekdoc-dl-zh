
这种模式代表了多个 CSV 格式的标准存储安排。命名约定有一个明显的模式：要么所有文件都有相同的标题行，要么都没有标题行。

保持文件命名模式是个好主意，无论你有几十个还是几百个文件，这都会派上用场。而且当你的命名模式可以很容易地用通配符表示时，更容易创建一个指向存储中所有数据的引用或文件模式对象。

在下一节中，我们将了解如何使用 TensorFlow API 创建文件模式对象，我们将用它来为这个数据集创建一个流式对象。

## 使用 tf.io 创建文件模式对象

TensorFlow `tf.io` API 用于引用包含具有共同命名模式文件的分布式数据集。这并不是说你想读取分布式数据集：你想要的是所有你想读取的数据集文件的文件路径和名称列表。这不是一个新想法。例如，在 Python 中，`glob` 库是获取类似列表的流行选择。`tf.io` API 简单地利用 `glob` 库生成符合模式对象的文件名列表：

```
import tensorflow as tf

base_pattern = 'dataset'
file_pattern = 'owid-covid-data-part*'
files = tf.io.gfile.glob(base_pattern + '/' + file_pattern)
```

`files` 是一个列表，包含所有属于原始 CSV 的 CSV 文件名，顺序不定：

```
['dataset/owid-covid-data-part0091.csv',
 'dataset/owid-covid-data-part0085.csv',
 'dataset/owid-covid-data-part0052.csv',
 'dataset/owid-covid-data-part0046.csv',
 'dataset/owid-covid-data-part0047.csv',
 ...]
```

这个列表将作为下一步的输入，即基于 Python 生成器创建流式数据集对象。

## 创建流式数据集对象

现在你已经准备好文件列表，可以将其作为输入来创建流式数据集对象。请注意，此代码*仅*用于演示如何将 CSV 文件列表转换为 TensorFlow 数据集对象。如果你真的要使用这些数据来训练监督式机器学习模型，你还需要执行数据清洗、归一化和聚合，所有这些我们将在第 8 章中介绍。出于本示例的目的，选择了 `new_deaths` 作为目标列：

```
csv_dataset = tf.data.experimental.make_csv_dataset(files,
    header = True,
    batch_size = 5,
    label_name = 'new_deaths',
    num_epochs = 1,
    ignore_errors = True)
```

前面的代码指定 `files` 中的每个文件都包含标题行。为了方便检查，我们设置了一个较小的批处理大小 5。我们还通过 `label_name` 指定了一个目标列，就好像我们要使用这些数据来训练监督式机器学习模型一样。`num_epochs` 用于指定你希望流式处理整个数据集的次数。

要查看实际数据，你需要使用 `csv_dataset` 对象来迭代数据：

```
for features, target in csv_dataset.take(1):
    print("Target: {}".format(target))
    print("Features:")
    for k, v in features.items():
        print("  {:>20s}: {}".format(k, v))
```

此代码使用数据集的第一批数据（`take(1)`），其中包含五个样本。

由于你指定了 `label_name` 作为目标列，因此其他列都被视为特征。在数据集中，内容以键值对的形式组织。上述代码的输出将类似于：

```
'Target': [ 0.  0. 16.  0.  0.]
'Features:'
    'iso_code'          : [b'SWZ' b'ESP' b'ECU' b'ISL' b'FRO']
    'continent'         :
[b'Africa' b'Europe' b'South America' b'Europe' b'Europe']
    'location'          :
[b'Swaziland' b'Spain' b'Ecuador' b'Iceland' b'Faeroe Islands']
    'date'              :
[b'2020-04-04' b'2020-02-07' b'2020-07-13' b'2020-04-01'
 b'2020-06-11']
    'total_cases'       : [9.000e+00 1.000e+00 6.787e+04
1.135e+03 1.870e+02]
    'new_cases'         : [ 0.  0. 661. 49.  0.]
    'total_deaths'      : [0.000e+00 0.000e+00 5.047e+03
2.000e+00 0.000e+00]
    'total_cases_per_million':
    [7.758000e+00 2.100000e-02 3.846838e+03
3.326007e+03 3.826870e+03]
    'new_cases_per_million': [  0.       0.      37.465
143.59    0.    ]
    'total_deaths_per_million': [  0.       0.     286.061
  5.861    0.    ]
    'new_deaths_per_million':
[0.       0.       0.907 0.       0.    ]
    'new_tests'         :
[b'' b'' b'1331.0' b'1414.0' b'']
    'total_tests'       :
[b'' b'' b'140602.0' b'20889.0' b'']
    'total_tests_per_thousand':
[b'' b'' b'7.969' b'61.213' b'']
    'new_tests_per_thousand':
[b'' b'' b'0.075' b'4.144' b'']
    'new_tests_smoothed':
[b'' b'' b'1986.0' b'1188.0' b'']
    'new_tests_smoothed_per_thousand':
[b'' b'' b'0.113' b'3.481' b'']
    'tests_units':
[b'' b'' b'units unclear' b'tests performed' b'']
    'stringency_index'  :
[89.81 11.11 82.41 53.7  0.  ]
    'population'        :
[ 1160164. 46754784. 17643060.  341250.   48865.]
    'population_density':
[79.492 93.105 66.939  3.404 35.308]
    'median_age'          :
[21.5 45.5 28.1 37.3  0.  ]
    'aged_65_older'       :
[ 3.163 19.436  7.104 14.431  0.   ]
    'aged_70_older'       :
[ 1.845 13.799  4.458  9.207  0.   ]
    'gdp_per_capita'      :
[ 7738.975 34272.36  10581.936 46482.957     0.   ]
    'extreme_poverty'     : [b'' b'1.0' b'3.6' b'0.2' b'']
    'cardiovasc_death_rate':
[333.436  99.403 140.448 117.992   0.   ]
    'diabetes_prevalence' : [3.94 7.17 5.55 5.31 0. ]
    'female_smokers'      :
[b'1.7' b'27.4' b'2.0' b'14.3' b'']
    'male_smokers'        :
[b'16.5' b'31.4' b'12.3' b'15.2' b'']
    'handwashing_facilities':
[24.097  0.    80.635  0.     0.   ]
    'hospital_beds_per_thousand':
[2.1 2.97 1.5 2.91 0. ]
    'life_expectancy'     :
[60.19 83.56 77.01 82.99 80.67]
```

这些数据是在运行时检索的（延迟执行）。根据批处理大小，每列包含五条记录。接下来，我们将讨论如何流式传输此数据集。

## 流式传输 CSV 数据集

既然已经创建了 CSV 数据集对象，你可以使用这行代码轻松地按批次迭代它，该代码使用 `iter` 函数从 CSV 数据集创建一个迭代器，并使用 `next` 函数返回迭代器中的下一个项目：

```
features, label = next(iter(csv_dataset))
```

请记住，在此数据集中有两种类型的元素：特征和标签。这些元素以元组的形式返回（类似于对象列表，但对象的顺序和值不能更改或重新分配）。你可以通过将元组元素赋值给变量来解包元组。

如果你检查标签，你会看到第一批的内容：

```
<tf.Tensor: shape=(5,), dtype=float32,
numpy=array([ 0.,  0.,  1., 33., 29.], dtype=float32)>
```

如果你再次执行相同的命令，你会看到第二批：

```
features, label = next(iter(csv_dataset))
```

让我们只看一下标签：

```
<tf.Tensor: shape=(5,), dtype=float32,
numpy=array([ 7., 15.,  1.,  0.,  6.], dtype=float32)>
```

确实，这是第二批观测值；它包含与第一批不同的值。这就是在数据摄入管道中生成流式 CSV 数据集的方式。当每个批次被发送到模型进行训练时，模型在 *前向传播* 中计算预测，该过程通过将输入值与神经网络每个节点中的当前权重和偏差相乘来计算输出。然后，它将预测与标签进行比较并计算损失函数。接下来是 *反向传播*，模型计算相对于预期输出的变化，并反向遍历网络的每个节点以更新权重和偏差。然后模型重新计算并更新梯度。新的一批数据被发送到模型进行训练，该过程重复进行。

接下来，我们将看看如何组织图像数据以进行存储，并像流式传输结构化数据一样流式传输它们。

## 组织图像数据

图像分类任务需要以特定方式组织图像，因为与 CSV 或表格数据不同，为图像附加标签需要特殊的技术。组织图像文件的一种简单且常见的模式是使用以下目录结构：

```
<PROJECT_NAME>
    train
        class_1
            <FILENAME>.jpg
            <FILENAME>.jpg
            ...
        class_n
            <FILENAME>.jpg
            <FILENAME>.jpg
            ...
    validation
        class_1
            <FILENAME>.jpg
            <FILENAME>.jpg
            ...
        class_n
            <FILENAME>.jpg
            <FILENAME>.jpg
            ...
    test
        class_1
            <FILENAME>.jpg
            <FILENAME>.jpg
            ...
        class_n
            <FILENAME>.jpg
            <FILENAME>.jpg
            ...
```

`<PROJECT_NAME>` 是基础目录。其下第一层包含训练、验证和测试目录。在每个目录中，都有以图像标签命名的子目录（`class_1`、`class_2` 等，在以下示例中是花卉类型），每个子目录包含原始图像文件。如图 2-4 所示。

这种结构很常见，因为它便于跟踪标签及其对应的图像，但这绝不是组织图像数据的唯一方式。让我们看看另一种组织图像的结构。这与前一种非常相似，只是训练、测试和验证是分开的。在 `<PROJECT_NAME>` 目录正下方是不同图像类别的目录，如图 2-5 所示。

![](img/65a89c7922a35e12a25eb7e7a4621cca_41_0.png)

图 2-4. 用于图像分类和训练工作划分的文件组织

![](img/65a89c7922a35e12a25eb7e7a4621cca_41_1.png)

图 2-5. 基于标签的图像文件组织

## 使用 TensorFlow 图像生成器

现在让我们看看如何处理图像。除了文件组织的细微差别外，处理图像还需要某些步骤来标准化和规范化图像文件。模型架构要求所有图像具有固定的形状（固定的尺寸）。在像素级别，值被规范化，通常归一化到 [0, 1] 范围（将像素值除以 255）。

在这个例子中，你将使用一个包含五种不同类型花卉的开源图像集（或者随意使用你自己的图像集）。我们假设图像应为 224 × 224 像素，其中尺寸对应于高度和宽度。如果你想使用预训练的残差神经网络（ResNet）作为图像分类器，这些是输入图像的预期尺寸。

首先，让我们下载图像。以下代码下载五种类型的花卉，它们都具有不同的尺寸，并将它们放入后面 **图 2-6** 所示的文件结构中：

```
import tensorflow as tf

data_dir = tf.keras.utils.get_file(
    'flower_photos',
    'https://storage.googleapis.com/download.tensorflow.org/example_images/flower_photos.tgz', untar=True)
```

我们将 `data_dir` 称为基础目录。它应该类似于：

```
'/Users/XXXXX/.keras/datasets/flower_photos'
```

如果你列出基础目录的内容，你会看到：

```
-rw-r-----  1 mbp16  staff  418049 Feb  8  2016 LICENSE.txt
drwxr-x---  801 mbp16  staff   25632 Feb 10  2016 tulips
drwxr-x---  701 mbp16  staff   22432 Feb 10  2016 sunflowers
drwxr-x---  643 mbp16  staff   20576 Feb 10  2016 roses
drwxr-x---  900 mbp16  staff   28800 Feb 10  2016 dandelion
drwxr-x---  635 mbp16  staff   20320 Feb 10  2016 daisy
```

流式传输图像有三个步骤。让我们仔细看看：

1.  创建一个 `ImageDataGenerator` 对象并指定规范化参数。使用 `rescale` 参数表示规范化比例，使用 `validation_split` 参数指定 20% 的数据将被留出用于交叉验证：

```
train_datagen = tf.keras.preprocessing.image.ImageDataGenerator(
    rescale = 1./255,
    validation_split = 0.20)
```

或者，你可以将 `rescale` 和 `validation_split` 包装成一个由键值对组成的字典：

```
datagen_kwargs = dict(rescale=1./255,
                     validation_split=0.20)
```

```
train_datagen = tf.keras.preprocessing.image.ImageDataGenerator(**datagen_kwargs)
```

这是一种便捷的方式，可以重用相同的参数，并将多个输入参数统一管理。（将字典数据结构传递给函数是一种 Python 技术，称为*字典解包*。）

2.  将 `ImageDataGenerator` 对象连接到数据源，并指定参数将图像调整为固定尺寸：

```
IMAGE_SIZE = (224, 224) # Image height and width
BATCH_SIZE = 32
dataflow_kwargs = dict(target_size=IMAGE_SIZE,
                      batch_size=BATCH_SIZE,
                      interpolation="bilinear")

train_generator = train_datagen.flow_from_directory(
    data_dir, subset="training", shuffle=True,
    **dataflow_kwargs)
```

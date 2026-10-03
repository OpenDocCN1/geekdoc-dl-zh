
```python
def apples_to_oranges(apples, generator_network):
    generated_samples = generator_network.predict_on_batch(apples)
    return generated_samples

def oranges_to_apples(oranges, generator_network):
    generated_samples = generator_network.predict_on_batch(oranges)
    return generated_samples

def get_apple_samples(batch_size):
    random_files = np.random.choice(apples_train, size=batch_size)
    images = []
    for file in random_files:
        img = cv2.imread(file)
        img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
        images.append((img-127.5)/127.5)
    apple_images = np.array(images)
    return apple_images

def get_orange_samples(batch_size):
    random_files = np.random.choice(oranges_train, size=batch_size)
    images = []
    for file in random_files:
        img = cv2.imread(file)
        img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
        images.append((img-127.5)/127.5)
    orange_images = np.array(images)
    return orange_images

def show_generator_results_apples_to_oranges(
    generator_network_AB, generator_network_BA):
    images = []
    for j in range(7):
        file = np.random.choice(apples_test)
        img = cv2.imread(file)
        img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
        images.append(img)
    print ('Input Apple Images')
    plt.figure(figsize=(13, 13))
    for j, img in enumerate(images):
        plt.subplot(770 + 1 + j)
        plt.imshow(img)
        plt.axis('off')
        #plt.title(trainY[i])
    plt.show()
    print ('Translated (Apple -> Orange) Images')
    translated = []
    plt.figure(figsize=(13, 13))
    for j, img in enumerate(images):
        img = (img-127.5)/127.5
        output = apples_to_oranges(np.array([img]),
            generator_network_AB)[0]
        translated.append(output)
        output = (output+1.0)/2.0
        plt.subplot(770 + 1 + j)
        plt.imshow(output)
        plt.axis('off')
        #plt.title(trainY[i])
    plt.show()
    print ('Translated reverse ( Fake Oranges -> Fake Apples)')
    plt.figure(figsize=(13, 13))
    for j, img in enumerate(translated):
        output = oranges_to_apples(np.array([img]),
            generator_network_BA)[0]
        output = (output+1.0)/2.0
        plt.subplot(770 + 1 + j)
        plt.imshow(output)
        plt.axis('off')
        #plt.title(trainY[i])
    plt.show()

def show_generator_results_oranges_to_apples(
    generator_network_AB, generator_network_BA):
    images = []
    for j in range(7):
        file = np.random.choice(oranges_test)
        img = cv2.imread(file)
        img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
        images.append(img)
    print ('Input Orange Images')
    plt.figure(figsize=(13, 13))
    for j, img in enumerate(images):
        plt.subplot(770 + 1 + j)
        plt.imshow(img)
        plt.axis('off')
        #plt.title(trainY[i])
    plt.show()
    print ('Translated (Orange -> Apple) Images')
    translated = []
    plt.figure(figsize=(13, 13))
    for j, img in enumerate(images):
        img = (img-127.5)/127.5
        output = oranges_to_apples(np.array([img]),
            generator_network_BA)[0]
        translated.append(output)
        output = (output+1.0)/2.0
        plt.subplot(770 + 1 + j)
        plt.imshow(output)
        plt.axis('off')
        #plt.title(trainY[i])
    plt.show()
    print ('Translated reverse (Fake Apples -> Fake Oranges)')
    plt.figure(figsize=(13, 13))
    for j, img in enumerate(translated):
        output = apples_to_oranges(np.array([img]),
            generator_network_AB)[0]
        output = (output+1.0)/2.0
        plt.subplot(770 + 1 + j)
        plt.imshow(output)
        plt.axis('off')
        #plt.title(trainY[i])
    plt.show()
```

我们现在已准备好开始训练我们的 Cycle GAN 网络。

---

![image](img/scene_break.png)

## 第 8 步：训练 Cycle-GAN

在本步骤中，我们将编写 Cycle GAN 的训练迭代循环。在每个训练步骤中，我们将首先使用来自每个域的真实翻译输出和虚假翻译输出的独立批次来更新判别器网络的权重。建议在真实和虚假样本的独立批次上训练判别器。每个判别器网络的输出是一个大小为 8 x 8 x 1 的图像块，并与一个类似大小的图像块进行比较。真实图像的图像块填充为 1，而虚假图像的图像块填充为 0。

然后，我们冻结判别器网络的权重，并通过传递输入图像批次、输出图像批次和真实图像的图像块（填充为 1）来在单次传递中更新生成器网络的权重。这里，我们传递真实图像的图像块是为了让判别器相信它们是输入图像的真实翻译，并计算损失值。

以下 Python 代码定义了 Cycle GAN 的训练设置：

```python
epochs = 500
batch_size = 1
steps = 1000

for i in range(0, epochs):
    for j in range(steps): 
        if j%100 == 0:
            show_generator_results_apples_to_oranges(
                generator_network_AB, generator_network_BA)
            print ("-"*100)
            show_generator_results_oranges_to_apples(
                generator_network_AB, generator_network_BA)

        # A == Apples
        # B == Oranges
        domain_A_images = get_apple_samples(batch_size)
        domain_B_images = get_orange_samples(batch_size)

        fake_patch = np.zeros((batch_size, 8, 8, 1))
        real_patch = np.ones((batch_size, 8, 8, 1))

        fake_B_images = generator_network_AB(domain_A_images)
        fake_A_images = generator_network_BA(domain_B_images)

        # Updating Discriminator A weights
        discriminator_network_A.trainable=True
        discriminator_network_B.trainable=False
        loss_d_real_A = discriminator_network_A.train_on_batch(
            domain_A_images, real_patch)
        loss_d_fake_A = discriminator_network_A.train_on_batch(
            fake_A_images, fake_patch)
        loss_d_A = np.add(loss_d_real_A, loss_d_fake_A)/2.0

        # Updating Discriminator B weights
        discriminator_network_B.trainable=True
        discriminator_network_A.trainable=False
        loss_d_real_B = discriminator_network_B.train_on_batch(
            domain_B_images, real_patch)
        loss_d_fake_B = discriminator_network_B.train_on_batch(
            fake_B_images, fake_patch)
        loss_d_B = np.add(loss_d_real_B, loss_d_fake_B)/2.0

        # Make the Discriminator belive that these are real
        #samples and calculate loss to train the generator
        discriminator_network_A.trainable=False
        discriminator_network_B.trainable=False

        # Updating Generator weights
        loss_g = cycle_gan.train_on_batch(
            [domain_A_images, domain_B_images],
            [real_patch, real_patch, domain_A_images,
             domain_B_images, domain_A_images, domain_B_images])

        if j%50 == 0:
            print ("Epoch:%.0f, Step:%.0f, DA-Loss:%.3f, \
                DA-Acc:%.3f, DB-Loss:%.3f, \
                DB-Acc:%.3f, G-Loss:%.3f"\
                %(i,j,loss_d_A[0],loss_d_A[1]*100,loss_d_B[0],\
                loss_d_B[1]*100,loss_g[0]))
```

以下是我们 Cycle GAN 的训练日志：

输出：

```
Epoch:0, Step:0, DA-Loss:2.378, DA-Acc:53.906, DB-Loss:1.842, DB-Acc:48.438, G-Loss:131.370
Epoch:0, Step:50, DA-Loss:0.343, DA-Acc:53.906, DB-Loss:0.479, DB-Acc:44.531, G-Loss:11.231
Epoch:0, Step:100, DA-Loss:0.317, DA-Acc:62.500, DB-Loss:0.332, DB-Acc:64.062, G-Loss:15.323
Epoch:0, Step:150, DA-Loss:0.325, DA-Acc:51.562, DB-Loss:0.407, DB-Acc:66.406, G-Loss:9.195
.  .  .  .  .
.  .  .  .  .
.  .  .  .  .
.  .  .  .  .
Epoch:1, Step:300, DA-Loss:0.250, DA-Acc:56.250, DB-Loss:0.597, DB-Acc:48.438, G-Loss:3.750
Epoch:1, Step:350, DA-Loss:0.175, DA-Acc:79.688, DB-Loss:0.204, DB-Acc:73.438, G-Loss:4.371
```

---

![image](img/scene_break.png)

由于这是一个非常大的模型，我们只训练了几个步骤。现在让我们来看看结果。

---

![image](img/scene_break.png)

## 第 9 步：结果

输出：

![图形用户界面，应用程序，PowerPoint 自动生成的描述](img/image079.png)

图 8.8：Cycle GAN 在 apple2orange 数据集上的结果。前三行表示苹果到橙子的转换，后三行表示橙子到苹果的转换。

如图 8.8 所示，我们的 Cycle GAN 模型能够成功地将苹果图像转换为橙子，反之亦然。由于这是一个相当大的模型且训练速度较慢，我们只能训练几个步骤。尽管如此，我们可以看到结果看起来非常可信。它理解苹果本质上是红色的，而橙子是橙色的。Cycle GAN 最好的地方在于，它能够在不需要配对样本的情况下解决图像到图像的转换问题。

接下来，让我们也在 horses2zebras 数据集上训练 Cycle GAN。

| ![image](img/chapter_title_corner_decoration_left.png) |  | ![image](img/chapter_title_corner_decoration_right.png) |

![image](img/chapter_title_above.png)

# 用于马到斑马实验的 Cycle GAN

![image](img/chapter_title_below.png)

## 目标

在本实验中，我们将为马到斑马数据集实现并训练一个 Cycle GAN 模型。

本实验包含以下步骤：

*   导入库

*   下载并解压数据

*   查看几个样本

*   定义生成器网络

*   定义判别器网络

*   定义 Cycle-GAN

*   定义实用函数

*   训练 Cycle-GAN

*   结果

让我们开始吧。

## 步骤 1：导入库

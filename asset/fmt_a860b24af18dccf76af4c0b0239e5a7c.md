
```py
# get the dataset
print("[INFO] loading the test dataset...")
testTfr = glob(tfrTestPath + "/*.tfrec")
testDs = load_dataset(testTfr, config.INFER_BATCH_SIZE, train=False)

# get the first batch of testing images
(lrImage, hrImage) = next(iter(testDs))

# call the strategy scope context manager
with strategy.scope(): 
    # load the SRGAN trained models
    print("[INFO] loading the pre-trained and fully trained SRGAN model...")
    srganPreGen = load_model(pretrainedGenPath, compile=False)
    srganGen = load_model(genPath, compile=False)

    # predict using SRGAN
    print("[INFO] making predictions with pre-trained and fully trained SRGAN model...")
    srganPreGenPred = srganPreGen.predict(lrImage)
    srganGenPred = srganGen.predict(lrImage)
```

在第 67 行和第 68 行，我们获得了用于推理的数据集。

使用`next(iter())`，我们得到第一批测试图像（第 71 行）。接下来，预训练的 SRGAN 和完全训练的 SRGAN 模型权重被加载和初始化，第一个低分辨率图像通过它们（第 74-83 行）。

```py
# plot the respective predictions
print("[INFO] plotting the SRGAN predictions...")
(fig, axes) = subplots(nrows=config.INFER_BATCH_SIZE, ncols=4,
    figsize=(50, 50))

# plot the predicted images from low res to high res
for (ax, lowRes, srPreIm, srGanIm, highRes) in zip(axes, lrImage,
        srganPreGenPred, srganGenPred, hrImage):
    # plot the low resolution image
    ax[0].imshow(array_to_img(lowRes))
    ax[0].set_title("Low Resolution Image")

    # plot the pretrained SRGAN image
    ax[1].imshow(array_to_img(srPreIm))
    ax[1].set_title("SRGAN Pretrained")

    # plot the SRGAN image
    ax[2].imshow(array_to_img(srGanIm))
    ax[2].set_title("SRGAN")

    # plot the high resolution image
    ax[3].imshow(array_to_img(highRes))
    ax[3].set_title("High Resolution Image")
```

在第 87 和 88 行上，我们初始化子情节。然后，循环子图的列，我们绘制低分辨率图像、SRGAN 预训练结果、完全 SRGAN 超分辨率图像和原始高分辨率图像（第 91-107 行）。

```py
# check whether output image directory exists, if it doesn't, then
# create it
if not os.path.exists(config.BASE_IMAGE_PATH):
    os.makedirs(config.BASE_IMAGE_PATH)

# serialize the results to disk
print("[INFO] saving the SRGAN predictions to disk...")
fig.savefig(config.GRID_IMAGE_PATH)

# plot the zoomed in images
zoom_into_images(srganPreGenPred[0], "SRGAN Pretrained")
zoom_into_images(srganGenPred[0], "SRGAN")
```

如果输出图像的目录还不存在，我们就创建一个用于存储输出图像的目录（行 111 和 112）。

我们保存该图并绘制输出图像的放大版本（行 116-120）。

---

### SRGAN 的训练和可视化

让我们来看看我们训练过的 SRGAN 的一些图像。图 4-7 显示了在 TPU 和 GPU 上训练的 SRGANs 的输出。

我们可以清楚地看到，经过完全训练的 SRGAN 输出比未经训练的 SRGAN 输出显示出更多的细节。

---

## 汇总

SRGANs 通过将传统 GAN 元素与旨在提高视觉性能的配方相结合，非常巧妙地实现了更好的图像超分辨率效果。

与以前的工作相比，输出的像素比较的简单增加给了我们明显更强的结果。然而，由于 GANs 本质上是试图重新创建数据，使其看起来像是属于训练分布，因此需要大量的计算能力来实现这一点。SRGANs 可以帮助你实现你的目标，但是问题是你必须准备好大量的计算能力。

---

### 引用信息

**Chakraborty，D.** 【超分辨率生成对抗网络(SRGAN)】*PyImageSearch*，P. Chugh，A. R. Gosthipaty，S. Huot，K. Kidriavsteva，R. Raha，A. Thanki 合编。，2022 年，[https://pyimg.co/lgnrx](https://pyimg.co/lgnrx)

```py
@incollection{Chakraborty_2022_SRGAN,
  author = {Devjyoti Chakraborty},
  title = {Super-Resolution Generative Adversarial Networks {(SRGAN)}},
  booktitle = {PyImageSearch},
  editor = {Puneet Chugh and Aritra Roy Gosthipaty and Susan Huot and Kseniia Kidriavsteva and Ritwik Raha and Abhishek Thanki},
  year = {2022},
  note = {https://pyimg.co/lgnrx},
}
```

---

**要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），只需在下面的表格中输入您的电子邮件地址！**

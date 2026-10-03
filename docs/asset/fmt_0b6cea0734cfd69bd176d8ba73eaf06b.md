
# 代码解析与排版

## 训练步骤（`train_step`）

### 分层采样与精细模型构建

```py
# compute the middle values of t vals
tValsCoarseMid = (0.5 * 
    (tValsCoarse[..., 1:] + tValsCoarse[..., :-1]))

# apply hierarchical sampling and get the t vals for the fine
# model
tValsFine = self.samplePdf(tValsMid=tValsCoarseMid,
    weights=weightsCoarse, nF=self.nF)
tValsFine = tf.sort(
    tf.concat([tValsCoarse, tValsFine], axis=-1), axis=-1)

# build the fine rays and positional encode it
raysFine = (raysOriCoarse[..., None, :] + 
    (raysDirCoarse[..., None, :] * tValsFine[..., None]))
raysFine = self.encoderFn(raysFine, self.lxyz)

# build the fine directions and positional encode it
dirsFineShape = tf.shape(raysFine[..., :3])
dirsFine = tf.broadcast_to(raysDirCoarse[..., None, :],
    shape=dirsFineShape)
dirsFine = self.encoderFn(dirsFine, self.lDir)
```

- 在**第 73-81 行**，我们使用`sample_pdf`函数计算精细模型的`tValsFine`。
- 接下来，我们为精细模型建立光线和方向（**行 84-92**）。

### 精细模型前向传播与损失计算

```py
# keep track of our gradients
with tf.GradientTape() as fineTape:
    # compute the predictions from the fine model
    rgbFine, sigmaFine = self.fineModel([raysFine, dirsFine])

    # render the image from the predictions
    renderFine = self.renderImageDepth(rgb=rgbFine,
        sigma=sigmaFine, tVals=tValsFine)
    (imageFine, _, _) = renderFine

    # compute the photometric loss
    lossFine = self.lossFn(images, imageFine)
```

- **第 94-105 行**用于定义精细模型的正向传递。这与粗略模型的正向传递相同。

### 梯度计算与参数更新

```py
# get the trainable variables from the coarse model and
# apply back propagation
tvCoarse = self.coarseModel.trainable_variables
gradsCoarse = coarseTape.gradient(lossCoarse, tvCoarse)
self.optimizerCoarse.apply_gradients(zip(gradsCoarse, 
    tvCoarse))

# get the trainable variables from the coarse model and
# apply back propagation
tvFine = self.fineModel.trainable_variables
gradsFine = fineTape.gradient(lossFine, tvFine)
self.optimizerFine.apply_gradients(zip(gradsFine, tvFine))
psnr = tf.image.psnr(images, imageFine, max_val=1.0)

# compute the loss and psnr metrics
self.lossTracker.update_state(lossFine)
self.psnrMetric.update_state(psnr)

# return the loss and psnr metrics
return {"loss": self.lossTracker.result(),
    "psnr": self.psnrMetric.result()}
```

- 在**行 109**上，我们获得粗略模型的可训练参数。计算这些参数的梯度（**行 110**）。我们使用优化器将计算的梯度应用到这些参数上（**行 111 和 112**）。
- 然后对精细模型的参数重复相同的操作（**行 116-119**）。
- **行 122 和 123** 用于更新损耗和峰值信噪比（PSNR）跟踪器，然后通过**行 126 和 127** 返回。

## 测试步骤（`test_step`）

```py
def test_step(self, inputs):
    # get the images and the rays
    (elements, images) = inputs
    (raysOriCoarse, raysDirCoarse, tValsCoarse) = elements

    # generate the coarse rays
    raysCoarse = (raysOriCoarse[..., None, :] + 
        (raysDirCoarse[..., None, :] * tValsCoarse[..., None]))

    # positional encode the rays and dirs
    raysCoarse = self.encoderFn(raysCoarse, self.lxyz)
    dirCoarseShape = tf.shape(raysCoarse[..., :3])
    dirsCoarse = tf.broadcast_to(raysDirCoarse[..., None, :],
        shape=dirCoarseShape)
    dirsCoarse = self.encoderFn(dirsCoarse, self.lDir)

    # compute the predictions from the coarse model
    (rgbCoarse, sigmaCoarse) = self.coarseModel([raysCoarse,
        dirsCoarse])

    # render the image from the predictions
    renderCoarse = self.renderImageDepth(rgb=rgbCoarse,
        sigma=sigmaCoarse, tVals=tValsCoarse)
    (_, _, weightsCoarse) = renderCoarse

    # compute the middle values of t vals
    tValsCoarseMid = (0.5 * 
        (tValsCoarse[..., 1:] + tValsCoarse[..., :-1]))

    # apply hierarchical sampling and get the t vals for the fine
    # model
    tValsFine = self.samplePdf(tValsMid=tValsCoarseMid,
        weights=weightsCoarse, nF=self.nF)
    tValsFine = tf.sort(
        tf.concat([tValsCoarse, tValsFine], axis=-1), axis=-1)

    # build the fine rays and positional encode it
    raysFine = (raysOriCoarse[..., None, :] + 
        (raysDirCoarse[..., None, :] * tValsFine[..., None]))
    raysFine = self.encoderFn(raysFine, self.lxyz)

    # build the fine directions and positional encode it
    dirsFineShape = tf.shape(raysFine[..., :3])
    dirsFine = tf.broadcast_to(raysDirCoarse[..., None, :],
        shape=dirsFineShape)
    dirsFine = self.encoderFn(dirsFine, self.lDir)

    # compute the predictions from the fine model
    rgbFine, sigmaFine = self.fineModel([raysFine, dirsFine])

    # render the image from the predictions
    renderFine = self.renderImageDepth(rgb=rgbFine,
        sigma=sigmaFine, tVals=tValsFine)
    (imageFine, _, _) = renderFine

    # compute the photometric loss and psnr
    lossFine = self.lossFn(images, imageFine)
    psnr = tf.image.psnr(images, imageFine, max_val=1.0)

    # compute the loss and psnr metrics
    self.lossTracker.update_state(lossFine)
    self.psnrMetric.update_state(psnr)

    # return the loss and psnr metrics
    return {"loss": self.lossTracker.result(),
        "psnr": self.psnrMetric.result()}

@property
def metrics(self):
    # return the loss and psnr tracker
    return [self.lossTracker, self.psnrMetric]
```

现在我们定义`test_step`（**第 129-194 行**）。`test_step`和`train_step`是一样的。唯一的区别是我们没有计算`test_step`中的梯度。

最后，我们将损失跟踪器和 PSNR 跟踪器定义为类属性（**第 196-199 行**）。

---

## 自定义回调

这里需要注意的重要一点是，NeRF 模型非常占用内存。因此，虽然看到结果很酷，但同样重要的是将每个训练过程可视化。

为了可视化每个步骤，我们创建了一个自定义回调。我们建议阅读本教程，以便更好地理解 Keras 中的自定义回调。

我们打开`pyimagesearch/train_monitor.py`开始挖吧。

```py
# import the necessary packages
from tensorflow.keras.preprocessing.image import array_to_img
from tensorflow.keras.callbacks import Callback
import matplotlib.pyplot as plt
import tensorflow as tf
```

我们首先为这个脚本导入必要的包（**第 2-5 行**）。

```py
def get_train_monitor(testDs, encoderFn, lxyz, lDir, imagePath):
    # grab images and rays from the testing dataset
    (tElements, tImages) = next(iter(testDs))
    (tRaysOriCoarse, tRaysDirCoarse, tTvalsCoarse) = tElements

    # build the test coarse ray
    tRaysCoarse = (tRaysOriCoarse[..., None, :] + 
        (tRaysDirCoarse[..., None, :] * tTvalsCoarse[..., None]))

    # positional encode the rays and direction vectors for the coarse
    # ray
    tRaysCoarse = encoderFn(tRaysCoarse, lxyz)
    tDirsCoarseShape = tf.shape(tRaysCoarse[..., :3])
    tDirsCoarse = tf.broadcast_to(tRaysDirCoarse[..., None, :],
        shape=tDirsCoarseShape)
    tDirsCoarse = encoderFn(tDirsCoarse, lDir)
```

- 在第 7 行的**上，我们定义了`get_train_monitor`方法，该方法构建并返回一个自定义回调。
- 在**第 9 行和第 10 行**上，我们对来自`testDs`（测试数据集）的输入进行解包。
- 接下来在**第 13 行和第 14 行**，我们为粗略模型生成光线。
- 在第**行第 18-22**行，我们使用位置编码对粗略模型的光线和方向进行编码。

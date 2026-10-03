
请注意，有大量的区域需要处理。如果这个数字减少了，那么模型就会快很多。下一节将讨论如何指导 Mask R-CNN 模型，其中用户告诉模型要在哪些区域中搜索对象。

## 定向屏蔽 R-CNN

与使用 RPN 搜索区域提议的掩码 R-CNN 模型相比，**定向掩码 R-CNN** 仅在一些用户定义的区域内搜索。因此，定向掩模 R-CNN 适用于对象可以位于一些预定义的区域集合中的应用。定向屏蔽 R-CNN 的代码可在[这里](https://github.com/ahmedfgad/Mask-RCNN-TF2/tree/master/mrcnn_directed)获得。

我们可以从一个实验开始，在这个实验中，模型被迫只保留前 4 个区域建议。这里的想法是将保存区域提议的张量乘以掩码，对于前 4 个区域提议的坐标，该掩码被设置为 1.0，否则为 0.0。

在`ProposalLayer`结束时，正好在`return proposals`行之前，可以使用以下 3 行。

```py
zeros = np.zeros(shape=(1, self.config.POST_NMS_ROIS_INFERENCE, 4), dtype=np.float32)
zeros[0, :4, :] = 1.0

proposals = KL.Multiply()([proposals, tf.convert_to_tensor(zeros)])
```

这里是只使用了 4 个区域的`ProposalLayer`的新代码。

```py
class ProposalLayer(KE.Layer):
    def __init__(self, proposal_count, nms_threshold, config=None, **kwargs):
        super(ProposalLayer, self).__init__(**kwargs)
        self.config = config
        self.proposal_count = proposal_count
        self.nms_threshold = nms_threshold

    def call(self, inputs):
        scores = inputs[0][:, :, 1]
        deltas = inputs[1]
        deltas = deltas * np.reshape(self.config.RPN_BBOX_STD_DEV, [1, 1, 4])
        anchors = inputs[2]

        pre_nms_limit = tf.minimum(self.config.PRE_NMS_LIMIT, tf.shape(anchors)[1])
        ix = tf.nn.top_k(scores, pre_nms_limit, sorted=True,
                         name="top_anchors").indices
        scores = utils.batch_slice([scores, ix], lambda x, y: tf.gather(x, y),
                                   self.config.IMAGES_PER_GPU)
        deltas = utils.batch_slice([deltas, ix], lambda x, y: tf.gather(x, y),
                                   self.config.IMAGES_PER_GPU)
        pre_nms_anchors = utils.batch_slice([anchors, ix], lambda a, x: tf.gather(a, x),
                                    self.config.IMAGES_PER_GPU,
                                    names=["pre_nms_anchors"])

        boxes = utils.batch_slice([pre_nms_anchors, deltas],
                                  lambda x, y: apply_box_deltas_graph(x, y),
                                  self.config.IMAGES_PER_GPU,
                                  names=["refined_anchors"])

        window = np.array([0, 0, 1, 1], dtype=np.float32)
        boxes = utils.batch_slice(boxes,
                                  lambda x: clip_boxes_graph(x, window),
                                  self.config.IMAGES_PER_GPU,
                                  names=["refined_anchors_clipped"])

        def nms(boxes, scores):
            indices = tf.image.non_max_suppression(
                boxes, scores, self.proposal_count,
                self.nms_threshold, name="rpn_non_max_suppression")
            proposals = tf.gather(boxes, indices)
            # Pad if needed
            padding = tf.maximum(self.proposal_count - tf.shape(proposals)[0], 0)
            proposals = tf.pad(proposals, [(0, padding), (0, 0)])
            return proposals
        proposals = utils.batch_slice([boxes, scores], nms,
                                      self.config.IMAGES_PER_GPU)

        zeros = np.zeros(shape=(1, self.config.POST_NMS_ROIS_INFERENCE, 4), dtype=np.float32)
        zeros[0, :4, :] = 1.0

        proposals = KL.Multiply()([proposals, tf.convert_to_tensor(zeros)])

        return proposals

    def compute_output_shape(self, input_shape):
        return (None, self.proposal_count, 4)
```

下图显示了 4 个区域。

![](img/731d64c38851c3429bad8c82354a4127.png)

也可以通过硬编码它们的值来为模型提供您自己的自定义坐标，但是它们必须在 0.0 和 1.0 之间缩放。

以下代码分配 5 个区域建议的静态坐标值。

```py
zeros = np.zeros(shape=(1, self.config.POST_NMS_ROIS_INFERENCE, 4), dtype=np.float32)

zeros[0, 0, :] = [0.0,  0.0 ,  0.2,   0.3]
zeros[0, 1, :] = [0.42, 0.02,  0.8,   0.267]
zeros[0, 2, :] = [0.12, 0.52,  0.55,  0.84]
zeros[0, 3, :] = [0.61, 0.71,  0.87,  0.21]
zeros[0, 4, :] = [0.074, 0.83, 0.212, 0.94]

proposals = tf.convert_to_tensor(zeros)
```

`ProposalLayer`的代码现在可以简化为以下内容。

```py
class ProposalLayer(KE.Layer):
    def __init__(self, proposal_count, nms_threshold, config=None, **kwargs):
        super(ProposalLayer, self).__init__(**kwargs)
        self.config = config

    def call(self, inputs):
        zeros = np.zeros(shape=(1, self.config.POST_NMS_ROIS_INFERENCE, 4), dtype=np.float32)

        zeros[0, 0, :] = [0.0,  0.0 ,  0.2,   0.3]
        zeros[0, 1, :] = [0.42, 0.02,  0.8,   0.267]
        zeros[0, 2, :] = [0.12, 0.52,  0.55,  0.84]
        zeros[0, 3, :] = [0.61, 0.71,  0.87,  0.21]
        zeros[0, 4, :] = [0.074, 0.83, 0.212, 0.94]

        proposals = tf.convert_to_tensor(zeros)

        return proposals
```

下图显示了用户指定的 5 个区域的边界框。这样，用户迫使模型在预定义的区域内搜索对象。

![](img/52660d52213f989532f5b424962f63b9.png)

注意，`Config`类中的`POST_NMS_ROIS_INFERENCE`属性的默认值是 1000，这意味着前面的代码在 1000 个区域中搜索对象。如果您想在特定数量的区域中搜索对象，您可以在`Config`类中设置`POST_NMS_ROIS_INFERENCE`属性，如下面的代码所示。这迫使模型只能在 5 个区域上工作。

```py
class SimpleConfig(mrcnn_directed.config.Config):
    NAME = "coco_inference"

    GPU_COUNT = 1
    IMAGES_PER_GPU = 1

    NUM_CLASSES = len(CLASS_NAMES)

    POST_NMS_ROIS_INFERENCE = 5
```

下一节将讨论与[屏蔽 R-CNN](https://github.com/ahmedfgad/Mask-RCNN-TF2/tree/master/mrcnn) 相比，[定向屏蔽 R-CNN](https://github.com/ahmedfgad/Mask-RCNN-TF2/tree/master/mrcnn_directed) 的 Python 实现中的变化。

## 定向屏蔽 R-CNN 的变化

[在这里](https://github.com/ahmedfgad/Mask-RCNN-TF2/tree/master/mrcnn_directed)你可以找到所有实现定向屏蔽 R-CNN 的文件。最重要的文件是 [`model.py`](https://github.com/ahmedfgad/Mask-RCNN-TF2/blob/master/mrcnn_directed/model.py) 。

与 [mrcnn](https://github.com/ahmedfgad/Mask-RCNN-TF2/tree/master/mrcnn) 目录相比，有 4 个变化:

1.  `config.Config`级。

2.  `ProposalLayer`级。

3.  `MaskRCNN`级。

4.  `visualize.display_instances()`法。

### 第一次更改

第一个变化是 [`mrcnn_directed.config.Config`](https://github.com/ahmedfgad/Mask-RCNN-TF2/blob/master/mrcnn_directed/config.py) 类有了一个新的属性叫做 [`REGION_PROPOSALS`](https://github.com/ahmedfgad/Mask-RCNN-TF2/blob/dcbe06229bebc6a67c8da4548d93159192594d6f/mrcnn_directed/config.py#L24) 。该属性的默认值是`None`，这意味着区域提议将由 RPN 生成。 [`REGION_PROPOSALS`](https://github.com/ahmedfgad/Mask-RCNN-TF2/blob/dcbe06229bebc6a67c8da4548d93159192594d6f/mrcnn_directed/config.py#L24) 属性在 [`mrcnn.config.Config`](https://github.com/ahmedfgad/Mask-RCNN-TF2/blob/master/mrcnn/config.py) 类中不存在。

用户可以设置该属性的值，以传递一些预定义的区域建议，模型将在这些区域中查看。这就是用户如何指导 Mask R-CNN 模型查看某些特定区域。

要使用 [`REGION_PROPOSALS`](https://github.com/ahmedfgad/Mask-RCNN-TF2/blob/dcbe06229bebc6a67c8da4548d93159192594d6f/mrcnn_directed/config.py#L24) 属性，首先创建一个形状为`(1, POST_NMS_ROIS_INFERENCE, 4)`的 NumPy 数组，其中`POST_NMS_ROIS_INFERENCE`是区域建议的数量。

在下一个代码块中，`POST_NMS_ROIS_INFERENCE`属性被设置为 5，以便只使用 5 个区域建议。创建新的 NumPy 个零数组，然后指定区域建议的坐标。

```py
POST_NMS_ROIS_INFERENCE = 5

REGION_PROPOSALS = numpy.zeros(shape=(1, POST_NMS_ROIS_INFERENCE, 4), dtype=numpy.float32)

REGION_PROPOSALS[0, 0, :] = [0.49552074, 0\.        , 0.53763664, 0.09105143]
REGION_PROPOSALS[0, 1, :] = [0.5294977 , 0.39210293, 0.63644147, 0.44242138]
REGION_PROPOSALS[0, 2, :] = [0.36204672, 0.40500385, 0.6706183 , 0.54514766]
REGION_PROPOSALS[0, 3, :] = [0.48107424, 0.08110721, 0.51513755, 0.17086479]
REGION_PROPOSALS[0, 4, :] = [0.45803332, 0.15717855, 0.4798005 , 0.20352092]
```

之后，创建一个 [`mrcnn_directed.config.Config`](https://github.com/ahmedfgad/Mask-RCNN-TF2/blob/master/mrcnn_directed/config.py) 类的实例，将 2 个属性`POST_NMS_ROIS_INFERENCE`和 [`REGION_PROPOSALS`](https://github.com/ahmedfgad/Mask-RCNN-TF2/blob/dcbe06229bebc6a67c8da4548d93159192594d6f/mrcnn_directed/config.py#L24) 设置为前面代码中创建的 2 个属性。这样，模型被迫使用上面定义的区域建议。

注意，如果 [`REGION_PROPOSALS`](https://github.com/ahmedfgad/Mask-RCNN-TF2/blob/dcbe06229bebc6a67c8da4548d93159192594d6f/mrcnn_directed/config.py#L24) 设置为`None`，那么区域建议将由 RPN 生成。这是第一个变化的结束。

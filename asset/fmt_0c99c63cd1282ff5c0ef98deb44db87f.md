
```py
X_input = Input(shape=(256,256,3))

# Stage 1
X = Conv2D(64, (3, 3), name='conv1', padding="same", kernel_initializer=glorot_uniform(seed=0))(X_input)
X = BatchNormalization(axis=3, name='bn_conv1')(X)
X = Activation('relu')(X)
X = MaxPooling2D((2, 2), strides=(2, 2))(X)
print(X.shape)

# First Convolutional Block

c1 = convolutional_block(kernel=3,  filters=[4,4,8], stride=2)(X)
print("C1 Shape = ", c1.shape)

I11 = identity_block()(c1)
print("I11 Shape = ", I11.shape)

# Second Convolutional Block

c2 = convolutional_block(kernel=3,  filters=[8,8,16], stride=2)(I11)
print("C2 Shape = ", c2.shape)

I21 = identity_block(kernel=3,  filters=[8,8,16])(c2)
print("I21 Shape = ", I21.shape)

I22 = identity_block(kernel=3,  filters=[8,8,16])(I21)
print("I22 Shape = ", I22.shape)

# Third Convolutional Block

c3 = convolutional_block(kernel=3,  filters=[16,16,32], stride=1)(I22)
print("C3 Shape = ", c3.shape)

I31 = identity_block(kernel=3,  filters=[16,16,32])(c3)
print("I31 Shape = ", I31.shape)

I32 = identity_block(kernel=3,  filters=[16,16,32])(I31)
print("I32 Shape = ", I32.shape)

I33 = identity_block(kernel=3,  filters=[16,16,32])(I32)
print("I33 Shape = ", I33.shape)

# Fourth Convolutional Block

c4 = convolutional_block(kernel=3,  filters=[32,32,64], stride=1)(I33)
print("C3 Shape = ", c4.shape)

I41 = identity_block(kernel=3,  filters=[32,32,64])(c4)
print("I41 Shape = ", I41.shape)

I42 = identity_block(kernel=3,  filters=[32,32,64])(I41)
print("I42 Shape = ", I42.shape)

I43 = identity_block(kernel=3,  filters=[32,32,64])(I42)
print("I43 Shape = ", I43.shape)

I44 = identity_block(kernel=3,  filters=[32,32,64])(I42)
print("I44 Shape = ", I44.shape)
```

### 输出:

```py
(None, 128, 128, 64)
C1 Shape =  (None, 64, 64, 8)
I11 Shape =  (None, 64, 64, 8)
C2 Shape =  (None, 32, 32, 16)
I21 Shape =  (None, 32, 32, 16)
I22 Shape =  (None, 32, 32, 16)
C3 Shape =  (None, 32, 32, 32)
I31 Shape =  (None, 32, 32, 32)
I32 Shape =  (None, 32, 32, 32)
I33 Shape =  (None, 32, 32, 32)
C3 Shape =  (None, 32, 32, 64)
I41 Shape =  (None, 32, 32, 64)
I42 Shape =  (None, 32, 32, 64)
I43 Shape =  (None, 32, 32, 64)
I44 Shape =  (None, 32, 32, 64) 
```

现在我们有了一个简单的想法，我们已经走上了正确的道路，因为我们所有的图像形状似乎都完美地匹配，我们可以进入本文的下一部分，实现 `CANet` 模型架构的进一步步骤。

---

## 全局流和上下文流

![](img/68cb26d44bd12b3ecbf9df14baa31ce9.png)

如上图所示，我们将利用全局平均池架构来开始构建全局流。此函数计算整个空间维度数据的全局平均值。然后，我们将这些信息传递给下一个模块，即批量标准化层、`ReLU` 激活函数和 `1x1` 卷积层。我们获得的最终输出形状的格式为`(无，1，1，过滤器数量)`。然后，我们可以将这些值通过一个使用双线性池作为插值技术的上采样层或 `Conv2D` 转置层（就像我们在上一篇文章中所做的那样）。

```py
class global_flow(tf.keras.layers.Layer):
    def __init__(self, input_dim, output_dim, channels, name="global_flow"):
        super().__init__(global_flow)

        self.input_dim = input_dim
        self.output_dim = output_dim
        self.channels = channels

        self.conv1 = Conv2D(64,kernel_size=(1,1),strides=(1,1),padding='same')
        self.global_avg_pool = GlobalAveragePooling2D()
        self.bn = BatchNormalization(axis=3)
        self.activation = Activation("relu")
        self.upsample = UpSampling2D(size=(self.input_dim,self.output_dim),interpolation='bilinear')

    def call(self, X):
        # implement the global flow operatiom

        global_avg = self.global_avg_pool(X)

        global_avg= tf.expand_dims(global_avg, 1)
        global_avg = tf.expand_dims(global_avg, 1)

        bn1 = self.bn(global_avg)
        act1 = self.activation(bn1)

        conv1 = self.conv1(act1)

        X = self.upsample(conv1)

        return X
```

对于上下文流，我们有上下文融合模块，其中我们从 `C4` 卷积块中获取输出，从全局流中获取输出，将它们连接在一起作为一个单元。然后，我们继续应用平均池和卷积层。我们可以跳过频道切换，因为这不是真正需要的。然后，我们有上下文细化模块，在向上采样（或通过 `Conv2D` 转置层运行）之前执行以下操作：

$$y=(x⊗σ((1∗1)conv(relu((1∗1)conv(x)))))⊕x$$

```py
class context_flow(tf.keras.layers.Layer):    
    def __init__(self, name="context_flow"):
        super().__init__(context_flow)

        self.conv_1 = Conv2D(64, kernel_size=(3,3), strides=(1,1), padding="same")
        self.conv_2 = Conv2D(64, kernel_size=(3,3), strides=(1,1), padding="same")
        self.conv_3 = Conv2D(64, kernel_size=(1,1), strides=(1,1), padding="same")
        self.conv_4 = Conv2D(64, kernel_size=(1,1), strides=(1,1), padding="same")

        self.concatenate = Concatenate()

        self.avg_pool = AveragePooling2D(pool_size=(2,2))

        self.activation_relu = Activation("relu")
        self.activation_sigmoid = Activation("sigmoid")

        self.add = Add()
        self.multiply = Multiply()

        self.upsample = UpSampling2D(size=(2,2),interpolation='bilinear') 

    def call(self, X):        

        # here X will a list of two elements 
        INP, FLOW = X[0], X[1] 

        # implement the context flow as mentioned in the above cell      

        # Context Fusion Module

        concat = self.concatenate([INP, FLOW])
        avg_pooling = self.avg_pool(concat)
        conv1 = self.conv_1(avg_pooling)
        conv2 = self.conv_2(conv1)

        # Context Refinement Module

        conv3 = self.conv_3(conv2)
        act1 = self.activation_relu(conv3)
        conv4 = self.conv_4(act1)
        act2 = self.activation_sigmoid(conv4)

        # Combining and upsampling

        multi = self.multiply([conv2, act2])
        add = self.add([conv2, multi])
        X = self.upsample(add)

        return X
```

您可以在此步骤之后执行形状验证，也可以进行可选的评估，以确保您当前处于正确的轨道上。一旦确保没有形状不匹配，就可以继续下一节来实现接下来的几个块。

---

## 特征选择模块和【AGCN】【全球卷积网络】

我们将构建的下两个代码块相对较小，也更容易理解。这种方法类似于注意力层的工作方式，输入通过卷积层。并且所获得的卷积层的输出被分成两段。第一个通过一些包含 `sigmoid` 函数的层，另一个乘以 `sigmoid` 层的输出。

```py
class fsm(tf.keras.layers.Layer):
    def __init__(self, name="feature_selection"):
        super().__init__(fsm)

        self.conv_1 = Conv2D(32, (3,3), (1,1), padding="same")
        self.global_avg_pool = GlobalAveragePooling2D()
        self.conv_2 = Conv2D(32 ,kernel_size=(1,1),padding='same')
        self.bn = BatchNormalization()
        self.act_sigmoid = Activation('sigmoid')
        self.multiply = Multiply()
        self.upsample = UpSampling2D(size=(2,2),interpolation='bilinear')

    def call(self, X):

        X = self.conv_1(X)
        global_avg = self.global_avg_pool(X)
        global_avg= tf.expand_dims(global_avg, 1)
        global_avg = tf.expand_dims(global_avg, 1)
        conv1= self.conv_2(global_avg)
        bn1= self.bn(conv1)
        Y = self.act_sigmoid(bn1)
        output = self.multiply([X, Y])
        FSM_Conv_T = self.upsample(output)

        return FSM_Conv_T
```

我们要看的下一个结构是自适应全球卷积网络（`AGCN`）。

![](img/57217c90001f9601e710abf718190c9d.png)

`AGCN` 块将从 `C1` 卷积块的输出接收输入。在上面的所有层中，我们将使用 `padding = "same"` 并将步幅设置为`(1，1)`。因此，最终获得的输入和输出矩阵具有相同的大小。让我们研究代码块来查看实现。

```py
class agcn(tf.keras.layers.Layer):    
    def __init__(self, name="global_conv_net"):
        super().__init__(agcn)
        self.conv_1  = Conv2D(32,kernel_size=(1,7),padding='same')
        self.conv_2  = Conv2D(32,kernel_size=(7,1),padding='same')
        self.conv_3  = Conv2D(32,kernel_size=(1,7),padding='same')
        self.conv_4  = Conv2D(32,kernel_size=(7,1),padding='same')
        self.conv_5  = Conv2D(32,kernel_size=(3,3),padding='same')
        self.add = Add()

    def call(self, X):
        # please implement the above mentioned architecture
        conv1 = self.conv_1(X)
        conv2= self.conv_2(conv1)

        # side path
        conv3 = self.conv_4(X)
        conv4 = self.conv_3(conv3)

        add1 = self.add([conv2,conv4])

        conv5 = self.conv_5(add1)

        X = self.add([conv5,add1])

        return X
```

现在我们已经完成了整个架构的构建，模型构建的最后一步是确保我们已经完成了预期的结果。找到工作过程的最佳方法是通过架构传递一个图像大小作为输入大小，并验证以下结果。如果这些形状与您通过下采样和上采样手动计算的形状相匹配，那么最终的上采样输出就是原始图像大小。除了要素/类的总数替换了 `RGB` 或灰度通道之外，此图像大小将与输入完全相同。

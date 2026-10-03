
到现在为止，你可能同意嵌入是有用的。但我们如何获得它们？

便利的是，这些向量作为模型训练的一部分被学习。*嵌入模块*是接受整数输入并学习将它们映射到向量的模块。

在创建这样的模块时，你指定有多少不同的整数（`num_embeddings`），以及你希望学习到的向量有多长（`embedding_dim`）。这些参数共同告诉模块其权重矩阵应该如何看起来。权重矩阵不过是一个查找表（虽然是可以修改的！）它将整数映射到相应的向量：

```r
module <- nn_embedding(num_embeddings = 3, embedding_dim = 5)
module$weight
```

```r
torch_tensor
 2.3271  0.0894  0.6558 -0.5836 -0.1074
 0.0367  0.1822 -0.0446  0.2059 -0.7540
-0.7577 -1.7773 -0.6619  1.2884  0.3946
[ CPUFloatType{3,5} ][ requires_grad = TRUE ]
```

在模块创建时，这些映射是随机初始化的。尽管如此，我们可以通过在某个特征上调用模块——比如`slope`——来测试代码是否按预期工作。

```r
# slope
module(ds[1]$x[[1]][3])
```

```r
torch_tensor
-0.7577 -1.7773 -0.6619  1.2884  0.3946
[ CPUFloatType{1,5} ][ grad_fn = <EmbeddingBackward0> ]
```

现在，你可能会说，我们以一种某种漫不经心的态度，略过了这些映射是如何优化的这个问题。技术上，这就像任何模块一样工作：通过反向传播。*但是有一个含义：* 这意味着整体模型，更重要的是，给定的*任务*将决定这些学习到的映射“好”的程度。

然而，还有一件更重要的事情：*数据*。

当然，这不用说，你可能认为。但是当使用嵌入时，学习到的映射有时会被呈现为一种额外的结果，一种额外的利益。例如，模型本身可能是一个分类器，预测人们是否会违约。现在假设有一个输入特征——比如种族——它使用嵌入进行处理。一旦模型被训练，获得的表现就会提取出来。反过来，这种表现将反映训练数据集中存在的所有问题——偏见、不公正、扭曲等。

下面，我将展示如何获得和绘制这样的表示。对于一个领域专家来说，这种表示可能或可能不足以令人满意；无论如何，在这个例子中不太可能造成伤害。然而，在处理现实世界任务时，我们总是必须意识到可能造成的伤害，并严格分析训练工作流程中固有的任何偏见和假设。

回到实现上，这是我们用于任务的嵌入模块。实际上，没有*单个*嵌入模块；每个分类特征都有一个。包装器`embedding_module()`将它们都保存在`nn_module_list()`中，并在调用时遍历它们并连接它们的输出：

```r
embedding_module <- nn_module(
 initialize = function(cardinalities, embedding_dim) {
 self$embeddings <- nn_module_list(
 lapply(
 cardinalities,
 function(x) {
 nn_embedding(
 num_embeddings = x, embedding_dim = embedding_dim
 )
 }
 )
 )
 },
 forward = function(x) {
 embedded <- vector(
 mode = "list",
 length = length(self$embeddings)
 )
 for (i in 1:length(self$embeddings)) {
 embedded[[i]] <- self$embeddings[[i]](x[, i])
 }
 torch_cat(embedded, dim = 2)
 }
)
```

*这个包装器——让我们称它为“嵌入器”——将是构成顶级模型的一个模块。

顶级模块的逻辑很简单。对于其输入的分类部分，它委托给嵌入器，并将获得的嵌入附加到数值部分。然后，得到的张量通过一系列线性模块传递：

```r
model <- nn_module(
 initialize = function(cardinalities,
 num_numerical,
 embedding_dim,
 fc1_dim,
 fc2_dim) {
 self$embedder <- embedding_module(
 cardinalities,
 embedding_dim
 )
 self$fc1 <- nn_linear(
 embedding_dim * length(cardinalities) + num_numerical,
 fc1_dim
 )
 self$drop1 <- nn_dropout(p = 0.7)
 self$fc2 <- nn_linear(fc1_dim, fc2_dim)
 self$drop2 <- nn_dropout(p = 0.7)
 self$output <- nn_linear(fc2_dim, 1)
 },
 forward = function(x) {
 embedded <- self$embedder(x[[1]])
 all <- torch_cat(list(embedded, x[[2]]), dim = 2)
 score <- all %>%
 self$fc1() %>%
 nnf_relu() %>%
 self$drop1() %>%
 self$fc2() %>%
 nnf_relu() %>%
 self$drop2() %>%
 self$output()
 score[, 1]
 }
)
```

*查看最终输出，你会发现这些是原始分数，而不是概率。对于二元目标，这意味着我们将使用`nn_bce_with_logits_loss()`来训练模型。

现在，我们仍然需要进行一些维护和配置：

```r
# cardinalities of categorical features
cardinalities <- heart_df %>%
 select(pain_type, rest_ecg, slope, ca, thal) %>%
 mutate(across(.fns = as.factor)) %>%
 summarise(across(.fns = nlevels))

# cardinalities of categorical features,
# adjusted for presence of NAs in ca and thal
cardinalities <- cardinalities + c(0, 0, 0, 1, 1) 

# number of numerical features
num_numerical <- ncol(heart_df) - length(cardinalities) - 1

embedding_dim <- 7

fc1_dim <- 32
fc2_dim <- 32
```

*注意这里请求的嵌入维度（`embedding_dim`）。

通常的最佳实践会选择较低的值，这大致相当于特征基数的一半。例如，如果某个类别的值有三十个不同，我们可能会选择大约十五个长度的向量。当然，如果我有三十个值，我肯定会这么做。但在这个例子中，基数要低得多：两个、三个、四个或五个。（这已经将`NA`视为一个额外的因素值。）将这些数字减半几乎不会留下任何表示能力。因此，在这里，我采取了相反的做法：给模型一个更大的空间来操作。（超过七个，即选择的价值，我没有看到进一步的训练改进。）

所有的准备工作都完成了，我们可以训练模型。通常，在这个时候我们会运行学习率查找器。在这里，数据集真的太小了，以至于这样做没有意义，至少在没有大幅调整学习率查找器的默认设置的情况下。此外，对于如此小的数据集，实验花费的时间非常少；而选择的学习率是基于几次快速实验的。

```r
fitted <- model %>%
 setup(
 optimizer = optim_adam,
 loss = nn_bce_with_logits_loss(),
 metrics = luz_metric_binary_accuracy_with_logits()
 ) %>%
 set_hparams(
 cardinalities = cardinalities,
 num_numerical = num_numerical,
 embedding_dim = embedding_dim,
 fc1_dim = fc1_dim, fc2_dim
 ) %>%
 set_opt_hparams(lr = 0.001) %>%
 fit(train_dl,
 epochs = 200,
 valid_data = valid_dl,
 callbacks = list(
 luz_callback_early_stopping(patience = 10)
 ),
 verbose = TRUE
 )
```

```r
# Epoch 1/200
# Train metrics: Loss: 0.7445 - Acc: 0.4091
# Valid metrics: Loss: 0.6988 - Acc: 0.541
# Epoch 2/200
# Train metrics: Loss: 0.7036 - Acc: 0.5248
# Valid metrics: Loss: 0.6966 - Acc: 0.5246
# Epoch 3/200
# Train metrics: Loss: 0.7029 - Acc: 0.5124
# Valid metrics: Loss: 0.6946 - Acc: 0.5082
# ...
# ...
# Epoch 124/200
# Train metrics: Loss: 0.3884 - Acc: 0.8512
# Valid metrics: Loss: 0.4026 - Acc: 0.8525
# Epoch 125/200
# Train metrics: Loss: 0.3961 - Acc: 0.8471
# Valid metrics: Loss: 0.4023 - Acc: 0.8525
# Epoch 126/200
# Train metrics: Loss: 0.359 - Acc: 0.8554
# Valid metrics: Loss: 0.4019 - Acc: 0.8525
# Early stopping at epoch 126 of 200
```

```r
fitted %>% plot()
```

*![顶部行：显示在训练期间分类精度如何发展的曲线，对于训练集和验证集。两者以类似的方式上升，验证集的噪声更少。底部行：对应损失曲线。两者以类似的方式下降，验证集的曲线要平滑得多。](img/6076db8f886cf53379c58ea3472b9b11.png)

图 20.1：二进制心脏病分类的损失和精度（分别对应训练和验证）。

如您所见（图 20.1），模型训练进展顺利，并产生了良好的精度。

在我们离开表格数据的话题之前，这里是如何提取、后处理和可视化学习表示的。

## 20.6 通过示例生成的嵌入表示

这里，以示例方式，是`slope`的权重矩阵。

```r
embedding_weights <- vector(mode = "list")

for (i in 1:length(fitted$model$embedder$embeddings)) {
 embedding_weights[[i]] <-
 fitted$model$embedder$embeddings[[i]]$
 parameters$weight$to(device = "cpu")
}

slope_weights <- embedding_weights[[3]]
slope_weights
```

```r
torch_tensor
-0.9226 -1.0282  0.8935  0.3152  0.5481  0.8376  0.9990
 0.0604  0.1904  0.6788  0.8542  0.8007  1.5226 -0.1789
 1.2504 -0.0827 -0.7259  1.2885 -1.7847  0.1813  0.4418
[ CPUFloatType{3,7} ][ requires_grad = TRUE ]
```

对于可视化，我们希望将七个维度减少到两个。我们可以通过运行 PCA（主成分分析）来实现这一点，使用 R 的内置`prcomp()`函数：

```r
pca <- prcomp(slope_weights, center = TRUE, scale = TRUE)
pca
```

```r
Standard deviations (1, .., p=3):
[1] 2.138539e+00 1.557771e+00 2.173695e-16

Rotation (n x k) = (7 x 3):
            PC1         PC2         PC3
[1,]  0.4650931 -0.06650143  0.18974889
[2,]  0.2915618 -0.50187753  0.42034629
[3,] -0.4539313 -0.15412668  0.46092035
[4,]  0.4562585 -0.14058058 -0.16106015
[5,] -0.4203277 -0.28128658  0.29209764
[6,] -0.2903728 -0.50317497 -0.68060609
[7,] -0.1531762  0.60652402  0.01925451
```

这个打印输出反映了两条信息：主成分的标准差（也作为`pca$sdev`可用），以及变量加载矩阵（也作为`pca$rotation`可用）。

前者反映了结果组件的重要性；我们使用它们来决定是否将组件减少到两个是允许的。以下是每个组件解释的方差量：

```r
(pca$sdev² / sum(pca$sdev²)) %>% round(2)
```

```r
[1] 0.65 0.35 0.00
```

从那个输出中，省略第三个组件是完全可以接受的。

变量加载矩阵另一方面告诉我们每个变量（在这里：学习嵌入中的每个槽位）在确定“意义”方面扮演着多大的角色。在这里，可视化比原始数字更有帮助（图 20.2）：

```r
biplot(pca)
```

*![一个正方形图形，中心发出七个箭头。其中三个箭头指向相似的方向，另外两个也是如此。](img/c6ed6acd2629b75d70a55d6fe465ff75.png)

图 20.2：`heart_disease$slope`：嵌入权重的 PCA，双图可视化因子载荷。

这个图可以理解为，从纯粹的表现力角度来看，即不考虑训练性能，四个嵌入维度就足够了。

最后，我们追求的主要目标是什么：在二维空间中表示斜率类别？

这个信息由`pca$x`提供。它告诉我们原始输入类别如何与主成分相关。

```r
pca$x
```

```r
 PC1        PC2           PC3
[1,] -1.9164879  1.1343079  1.783213e-17
[2,] -0.3903307 -1.7761457  6.993398e-16
[3,]  2.3068187  0.6418377 -4.977644e-16
```

忽略第三个分量，类别在（二维）空间中的分布可以轻松可视化（图 20.3）：

```r
library(ggplot2)
library(ggrepel)

slopes <- c("up", "flat", "down")

pca$x[, 1:2] %>%
 as.data.frame() %>%
 mutate(class = slopes) %>%
 ggplot(aes(x = PC1, y = PC2)) +
 geom_point() +
 geom_label_repel(aes(label = class)) +
 coord_cartesian(
 xlim = c(-2.5, 2.5),
 ylim = c(-2.5, 2.5)
 ) +
 theme(aspect.ratio = 1) +
 theme_classic()
```

*![一个正方形图像，有三个在空间中分散的数据点，分别标记为'up'（向上）、'down'（向下）和'flat'（平坦）。](img/9396f02e59861b8d7a249fc93d2b8f70.png)

图 20.3：`heart_disease$slope`：嵌入权重的 PCA，定位原始输入值在二维空间中的位置。

这种表示是否合理，我将留给专家来判断。我的目标在这里是展示这项技术，以便你可以在它*确实*提供一些见解时使用它。即使不这样做，嵌入模块对于分类特征或混合特征数据在训练成功中也做出了重大贡献。

 * *

1.  例如，参见[`en.my-ekg.com/how-read-ekg/st-segment.html`](https://en.my-ekg.com/how-read-ekg/st-segment.html)、[`ecg.utah.edu/lesson/10`](https://ecg.utah.edu/lesson/10)或[Wikipedia](https://en.wikipedia.org/wiki/ST_segment)。↩︎

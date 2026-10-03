
## 模型摘要与 `te()` 与 `ti()` 的比较

如果我们查看显示特性重要性部分的模型摘要，可以看到边际的重要性较低（我们对`x1`的边际项具有重要性，但为了探究`te()`，我认为它的重要性不高，但如果您面对这些类型的结果，您应该坚持`ti()`，因为它比`te()`更稳定）。基于此，我们可以看到贡献主要是由于相互作用项。因此，在这种情况下，`te()`提供了更好的结果（并不总是取决于数据），因为在`te()`中，自由度比`ti()`大（`ti`由于边缘项约束而失去了一些自由度）。

现在让我们看看`te()`模型的结果。

```
te_model_interaction <- gam(y ~ te(x1, x2, k = c(20,20)), data = train_df, method = 'ML')
te_model_interaction %>% summary()
```

![](img/d612ac1cd6d8260f4f4d72a3e309cbeb.png)

来源—作者提供的图片。`te()`模型摘要

好吧，这个模型只是在性能上有一点点改进（但即使比`ti()`给定的相同节数要好）。在上面的总结中，如果你看一下`edf`（估计自由度），这些对于`te()`比`ti()`更大，这给予`te()`甚至模拟复杂决策表面的优势（正如我上面提到的，`ti()`在处理边缘约束时损失了一些自由度）。

只是为了澄清一些疑问，`te()`和`ti()`是在建模同一个东西。在`te()`中我们不能清楚地看到边际效应 -> `ti()`是通过 ANOVA 分解作为近似值引入到`te()`中，以分离所有效应并提供稳定的公式。

```
# A good library for visualizing the gam() model trends
library(mgcViz)

# coverting gam object to a getViz object for plotting gam terms
te_model_interaction <- getViz(te_model_interaction)

# plot method from mgcViz object helps in plotting 2D
plot(sm(te_model_interaction, 1)) + l_fitRaster() + l_fitContour()
```

![](img/5a9697a870ef421f38610b92ba860bd7.png)

来源—作者提供的图片。`gam()`模型以趋势为目标。

哇哦。！！我们已经拟合了一个 2D 超曲面，并且我们可以将这个概念类似地扩展到 n 维。

## 结尾（开玩笑）！！！

在结束之前，我还想给你看一样东西。

你不觉得模型拟合太简单了吗？这是因为`mgcv()`包是一个很好的包装器函数，就像今天的大多数数据科学从业者一样，我们忘记了看一下幕后发生了什么。让我们不要让它那样。所以，我想向你们展示最后一件事——`te()`究竟是如何通过视觉来构建的。

我想让你们再看看下面的等式

![](img/00f8c28ae001db06c20c15020bba03e1.png)

`d(z)`和`a(x)`是曲线`x`和`z`的基函数，张量积样条是基于`x`和`z`的基的张量积形成的。

因此张量样条的基础也是高阶维数（我们有 1D 插值情况的 1D 曲线[第一部分](/gams-and-smoothing-splines-part-1-simplified-8c5e2c10dbaa)试着以类似的方式思考；这是 2D 表面的 2D 插值的情况）。

现在让我们看看我们上面拟合的张量样条的基础。

```
# predict.gam using type = 'lpmatrix' gives the basis matrix and if 
# this is removed and given 'newdata' argument it gives prediction 
# on new data

# te basis matrix 
te_basis_matrix <- predict.gam(te_model_interaction, type = "lpmatrix")

# Visualizing te() basis matrix (only top 40 basis out o 400)
te_basis_matrix %>% as.data.frame() %>% tbl_df() %>%
  select(-'(Intercept)') %>%
  tibble::rowid_to_column() %>%
  left_join(coarse_grid %>% tibble::rowid_to_column(), by = 'rowid') %>%
  tidyr::gather(key = "key", value = "value", -rowid, -x1, -x2) %>%
  tidyr::separate(key, 
                  c("te_word", "te_id"),
                  sep = '\\.',
                  fill = "right",
                  remove = FALSE) %>%
  filter(te_id %in% seq(1, 40, by = 2)) %>%
  ggplot(mapping = aes(x = x1, y = x2)) +
  geom_raster(aes(fill = value)) +
  facet_wrap(~ te_id, labeller = "label_both") +
  scale_fill_viridis_b() +
  theme_bw()
```

![](img/59729a6f5d189dbe6e7476902a9c2fe1.png)

来源—作者提供的图片。`Te()`基础可视化。

在上面，我们可以看到由`te()`样条创建的基础曲面。由于我们使用 400 个自由度，每个基础都是高度局部化的（从单个像素级别来看）。

在[第一部分](/gams-and-smoothing-splines-part-1-simplified-8c5e2c10dbaa)中，我已经向你展示了你可以使用`smoothCon()`来创建平滑样条，并使用线性模型来拟合结果基。这里我不会向您展示完整方法，但是让我们使用`smoothCon()`来看看低自由度的基础。

```
# te() spline smooth creation using smoothCon
SmoothCon_te_basis = smoothCon(te(x1, x2, k=c(4,4)), data = train_df)[[1]]

# visualizing the tensor product basis.
SmoothCon_te_basis$X %>% as.data.frame() %>% tbl_df() %>% 
  tibble::rowid_to_column() %>% 
  left_join(coarse_grid %>% tibble::rowid_to_column(),
            by = "rowid") %>%
  tidyr::gather(key = "key", value = "value", -rowid, -x1, -x2) %>%
  mutate(id = factor(key, levels = as.vector(unique(key)))) %>%
  ggplot(mapping = aes(x = x1, y = x2)) +
  geom_raster(mapping = aes(fill = value)) +
  facet_wrap(~ id, labeller = "label_both") +
  scale_fill_viridis_b() +
  theme_bw()
```

![](img/3f9d6603eb188a9189a5f754e749a96a.png)

上图看起来更有解释性。现在，当看到上图时，你会想到什么 -> 在图像维度上移动的内核激活。我把它们看做在维度间移动的图像激活过滤器。你可以认为它们类似于一层 CNN 过滤器，但是过滤器设置为静态的（不要把它们直译为静态 CNN 过滤器。只是为了解释他们在某种程度上，我比较他们与 CNN 过滤器）。

好了，现在我真的要结束了。如果你想检查预测部分，我已经在下面链接的 github 中添加了代码。

## 结论

总之，我已经向您展示了张量积样条函数，以及如何使用`mgcv gams`函数拟合它们，并解释了其基本原理。

你一定在很多地方听说过这一点，我在这里也指出了这一点 -> 张量积是在加法模型中表示平滑相互作用的自然数学方法。

我想分享的另一个想法是在示例数据中；我们能够仅使用 20*20 的缩减尺寸来适合尺寸为 40*40 的图像。因此，这种方法也可以用作降维技术，并在某种意义上优于 PCA（只能产生离散值），因为这种方法为您提供了数据的功能等价物。所以，你甚至可以生成新的数据（高分辨率）。

检查我的 [Github](https://github.com/saipradeep-peri/GAMs_Tensor_Products_fits) 上面的代码，其中添加了关于预测的代码和一些与张量积样条相关的更多实验。

## 参考资料

1. 广义加性模型导论。
2. [https://stat.ethz.ch/R-manual/R-devel/library/mgcv/html/smooth.terms.html](https://stat.ethz.ch/R-manual/R-devel/library/mgcv/html/smooth.terms.html)

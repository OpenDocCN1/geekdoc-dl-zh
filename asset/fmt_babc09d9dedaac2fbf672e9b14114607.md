
`PI <- predictInterval(model.5, newdata = SerumDairyCompl, level = 0.95, n.sims = 1000, stat = "median", type = "linear.prediction", include.resid.var = T)`

`head(PI)`

`ggplot(aes(x = 1:30, y = fit, ymin = lwr, ymax = upr), data = PI[1:30,]) + geom_point() + geom_linerange() + labs(x = "Index", y = "Prediction w/95% PI") + theme_bw()`

![](img/a59ce3091bb48665f8fa4c1e1c0b9ffa.png)

通过 bootstrapping 对模型进行线性预测，显示前 30 次提取。

```
mySumm <- function(.) {
        predict(., newdata = SerumDairyCompl, re.form = NULL)
}
#### Collapse bootstrap into median, 95% PI
sumBoot <- function(merBoot) {
        return(
                data.frame(fit = apply(merBoot$t, 2, function(x) as.numeric(quantile(x, probs = .5, na.rm = TRUE))),
                           lwr = apply(merBoot$t, 2, function(x) as.numeric(quantile(x, probs = .025, na.rm = TRUE))),
                           upr = apply(merBoot$t, 2, function(x) as.numeric(quantile(x, probs = .975, na.rm = TRUE)))))
}
boot1 <- lme4::bootMer(model.5, mySumm, nsim = 1000, use.u = FALSE, type = "parametric")
PI.boot1 <- sumBoot(boot1)
ggplot(PI.boot1) +
  geom_density(aes(x = fit)) +
  geom_density(aes(x = lwr, fill = "red"), alpha = 0.5) +
  geom_density(aes(x = upr, fill = "red"), alpha = 0.5) +
  theme_bw() +
  theme(legend.position = "none")
```

![](img/9d03aac7d526f4550d52dd764f0f1eb1.png)

现在你可以看到它们了——拟合的置信区间和上下置信区间是它们自身的分布，有重叠的地方。情节可能看起来有点奇怪，但我真的很有兴趣在这里传播。我的模特表现有多好？

我现在要做的是，稍微回顾一下，看看相互作用。我想弄清楚发生了什么，我将使用方差分析模型来仔细观察。由于数据是平衡的，方差分析会工作得很好。否则，我将不得不使用混合模型。

```
model.5.aov <- aov(Zn.ppm ~ Daydiff + Treatment * Block, data = SerumDairyCompl)
coef(model.5.aov)
summary(model.5.aov)
par(mfrow = c(2, 1))
interaction.plot(SerumDairyCompl$Daydiff, SerumDairyCompl$Block, SerumDairyCompl$Zn.ppm, col = seq(1, 12, 1))
interaction.plot(SerumDairyCompl$Daydiff, SerumDairyCompl$Treatment, SerumDairyCompl$Zn.ppm, col = seq(1, 6, 1))
```

![](img/c082282165c99367395ce1e93b7b4907.png)

看起来有互动的空间，但这些效果确实是白天的效果。每个模特都在展示这一点。

```
rr <- ranef(model.5)
dotplot(ranef(model.5, condVar = T))
qqmath(ranef(model.5)); abline(0, 1)
```

![](img/b3f9bca732e04f1ca698c4dd0a1fe8c6.png)![](img/9ad89d46dbe3d3dca0bff8585851fe60.png)![](img/bb0eab9cde084052a0a4c74b736cf5a3.png)

评估模型的随机效应。可以肯定地说，不包含任何随机效应是好的。你可能会期待不同的线，不相似的平均值，和疯狂的置信区间。

您还可以使用引导来比较模型。劳动密集型的电脑，所以要确保你并行运行。

```
# parametric bootstrapping of confidence values when comparing models
(nc <- detectCores())
cl <- makeCluster(rep("localhost", nc))
PBmodcomp(model.5, model.14, nsim = 2000, cl = cl)
```

![](img/19a79ecb6404fcaf17eed679adaaed05.png)

14 型并不比 5 型好。

让我们再次使用 MerTools 包，进一步研究这些模型。通过 MerTools，您可以使用 `arm::sim` 函数模拟来自后部的固定效果值。`FEsim` 是一个方便的包装器，提供了一个信息丰富的数据框架。

```
fastdisp(model.4)
feEx <- FEsim(model.4, 5000) # simulate values of the fixed effects from the posterior using arm::sim. FEsim is a convenience wrapper to do this and provides an informative dataframe
cbind(feEx[, 1], round(feEx[, 2:4], 3))
library(ggplot2)
plotFEsim(feEx) +
        theme_bw() +
        labs(title = "Coefficient Plot of InstEval Model", x = "Median Effect Estimate", y = "Evaluation Rating") # The lighter bars represent grouping levels that are not distinguishable from 0 in the data.
reEx <- REsim(model.5, 5000); reEx
table(reEx$groupFctr)
table(reEx$term)
lattice::dotplot(ranef(model.5, condVar = TRUE))
p1 <- plotREsim(reEx); p1
```

![](img/759cc02e62f52fa8a67c4f4823b25d6d.png)![](img/cb2bfd70555fc4eb3bda65e8c6a64027.png)![](img/26ea333d9fb824f66d72985948fa2871.png)![](img/9c8f10f9ca3b36f2357e0af896170124.png)![](img/d1e12cf28cdf1f492e18283ce4f51805.png)

只显示单一治疗效果，绝对不需要随机效果。我们已经知道了。

```
plot(model.4)
plot_model(model.4, type = "diag")
```

![](img/4f708ef4cc977f801030372957edcdd6.png)![](img/8fb047c66f60e8afd30b238281bd3111.png)![](img/687bd4555d4e55e6415c00088c75b499.png)![](img/3689cff007ceca83babae1ecbd60b8ab.png)![](img/14a700f60771a686d3eea6808dd01154.png)

而 `model.4` 也好不到哪里去。

最后但并非最不重要的，预测与观察，看看模型适合。

```
SerumDairyFitted <- broom.mixed::augment(model.4)
ggplot(SerumDairyFitted, aes(x = Zn.ppm, y = .fitted, colour = .resid, size = Block)) +
  geom_point() +
  geom_abline(slope = 1, lty = 2) +
  scale_color_viridis_c(option = "C") +
  facet_wrap(~Treatment, scales = "free") +
  labs(title = "Fitted vs Observed from Mixed Model 4",
       x = "Observed Zn (ppm)",
       y = "Predicted Zn (ppm)") +
  theme_bw()
```

![](img/efdf2bfcd3169156e349f71ab61a97d3.png)

太可怕了。

有时，最好保留数据，不要建模。我们已经从图表中看到了这一点，但当时我不能就此罢休。反正是商业数据。

不要犯我的错误！

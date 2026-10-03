
# 使用 `mgcv::gamm()` 拟合广义加性混合模型

首先，我们使用 `mgcv` 包中的 `gamm()` 函数，以 `time` 为平滑项，对 `D9std` 进行拟合：

```
gamm_fit<-mgcv::gamm(D9std~s(time), data=data_grouped)
plot(gamm_fit$gam,pages=1)
summary(gamm_fit$lme) 
summary(gamm_fit$gam) 
anova(gamm_fit$gam) 
par(mfrow = c(2, 2))
mgcv::gam.check(gamm_fit$gam)
```

![](img/0c16224f15d168ad5b2ab1586abd2920.png)

均值曲线看起来不错，但置信带却很吓人。欢迎来到数据中有高方差和一些奇怪曲线的后果。

以及 **lme**（混动车型）部分的 [**gamm**](https://www.rdocumentation.org/packages/mgcv/versions/1.8-40/topics/gamm) 功能。

![](img/9b9e5c25ce8dcb94f90ab7ed6ba2529c.png)![](img/e905b1763da93f25829482110522fd33.png)![](img/8e9b6fe444c1a51b1679c5b7d06fcbf1.png)

残差清楚地显示了模型是如何失去对数据的控制的。太多的差异，太多的传播没有多大用处。

## 添加随机截距

让我们通过添加一个随机截距来合并模型中的层次结构。

```
gamm_fit2<-mgcv::gamm(D9std~s(time),
                      data=data_grouped,
                      random=list(Big=~1))
plot(gamm_fit2$gam,pages=1)
big <- data_grouped$Big
rm(big)
par(mfrow = c(2, 2))
mgcv::gam.check(gamm_fit2$gam)
```

![](img/4d2489f7b6d1292ffcf8925ab370ef95.png)![](img/8e6bcafe723cf44269fbd2c029745387.png)

老实说，什么都没有改变。正如所料，差异并不是一开始就有的。

## 添加随机斜率

让我们添加一个随机的斜率。

```
gamm_fit2.1<-mgcv::gamm(D9std~s(time),
                      data=data_grouped,
                      random=list(Big=~time))
anova(gamm_fit$lme, gamm_fit2$lme, gamm_fit2.1$lme)
```

![](img/bd7c7cb96eaa50d335a146a8fc88be77.png)

现在，令人惊讶的是，随机斜率并没有好到哪里去。事实上，随机截距确实优于均值模型，但随机斜率则不然。因此，本着想要有一个**简约**模型的想法，我们将选择 AIC /似然比。

## 模型验证

最后但同样重要的是，我想检查我做的模型是否有意义。过度拟合总是一个问题，由于我已经失去了非线性函数的生物学相关性，我想至少确保这个数据驱动的模型正在寻找正确的东西。

```
pred<-fitted(gamm_fit2$lme);pred
pred<-fitted(gamm_fit2$gam);preddata_grouped$pred<-pred
ggplot(data_grouped, 
       aes(x=time))+
  geom_point(aes(y=D9std))+
  geom_point(aes(y=pred), col="red")+
  geom_line(aes(y=pred), col="red", lty=2)+
  theme_bw()+
  facet_wrap(~Big)
```

![](img/8cc6bbe4031c1b3a65409ced003a701e.png)![](img/da1acdc4c8c9ca5aff4b5e470a460300.png)

看起来是的！当然，每头猪的曲线都是不同的，在某种程度上，这些曲线确实遵循了数据。然而，对于这样的数据集，这样的方差，只有**时间**是不行的。

最后一次检查是为特定的猪创建完整的时间路径。

```
df<-data.frame(time = seq(0,5000, 1),Big  = "15")
rand_big<-ranef(gamm_fit2$lme, level=2)
df$pred<-rand_big$`(Intercept)`[2] + mgcv::predict.gam(gamm_fit2$gam,df)
ggplot(df, 
       aes(x=time))+
  geom_line(aes(y=pred), col="red", lty=2)+
  geom_point(data=data_grouped[data_grouped$Big=="15", ], 
             aes(x=time, y=D9std), col="black")+
    theme_bw()
```

![](img/02ef8609b26a30273582ce1db8d0970b.png)

看起来也不错。

## 结语

所以，我希望你喜欢这个小帖子。别忘了，做模特并不容易。这就是为什么它很有趣！

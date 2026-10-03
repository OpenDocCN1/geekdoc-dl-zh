
# 使用 R 进行动物死亡预测建模

## 初始模型：泊松回归

首先，我们使用泊松回归建立一个基础模型，并绘制预测值与实际值的对比图：

```
ggplot(df_fit_combined, 
       aes(x=animals_dead, 
           y=pred_fit))+
  geom_point(alpha=0.7)+
  geom_abline(intercept = 0, slope=1, lty=2, col="red")+
  facet_grid(lcn_id~month, scales="free")+
  labs(x="Observed deaths", 
       y="Predicted deaths")+
  theme_bw()+
  theme(legend.position="bottom")
```

![](img/e214b86e7233104709f02c3359f9e661.png)

乍一看似乎还不错，但是校准线没有沿对角线移动的事实已经暗示了刻度范围太远。让我们创建一个更清晰的图片：

```
ggplot(df_fit_combined, 
       aes(x=animals_dead, 
           y=pred_fit))+
  geom_point(alpha=0.3)+
  geom_abline(intercept = 0, slope=1, lty=2, col="red")+
  geom_smooth(method='lm', lty=2, col="blue", se=FALSE)+
  facet_grid(lcn_id~month, scales="free")+
  labs(x="Observed deaths", 
       y="Predicted deaths")+
  theme_bw()+
  theme(panel.grid.major = element_blank(), panel.grid.minor = element_blank(),
        panel.background = element_blank(), axis.line = element_line(colour = "black"))+
  theme(legend.position="bottom")
```

![](img/a66a183cd2f9c6e4c036f4de9a4e7bb3.png)

一点也不好看！其实这些预测都是乱七八糟的。难怪其余的看起来不太好。

## 尝试负二项分布

好的，我们需要改进，我首先从去掉泊松分布开始。这是一个好的开始，但是是时候探索其他的了，比如负二项分布。为此，我将使用带有 `glm.nb` 的 `MASS` 包。

```
df_pois<-day%>%
  dplyr::filter(!lcn_id %in% c('1435'))%>%
  dplyr::filter_at(vars(animals_start), all_vars(!is.na(.)))%>%
  dplyr::select(lcn_id, date_interval, animals_dead, t_min_in, t_max_in)%>%
  replace(is.na(.), 0)%>%
  dplyr::mutate(diff=t_max_in-t_min_in,
                day = lubridate::day(date_interval), 
                month=lubridate::month(date_interval))%>%
  dplyr::select(lcn_id, day, month, diff, animals_dead, date_interval)
fit<-MASS::glm.nb(animals_dead~
           splines::ns(day,5)*
           splines::ns(diff,5)+
           as.factor(month)+
           as.factor(lcn_id),
         data=df_pois)
summary(fit)
pred_fit<-exp(predict(fit,newdata=df_pois))
df_fit_combined<-cbind(df_pois, pred_fit)
ggplot(df_fit_combined, 
       aes(x=animals_dead, 
           y=pred_fit))+
  geom_point(alpha=0.3)+
  geom_abline(intercept = 0, slope=1, lty=2, col="red")+
  geom_smooth(method='lm', lty=2, col="blue", se=FALSE)+
  facet_grid(lcn_id~month, scales="free")+
  labs(x="Observed deaths", 
       y="Predicted deaths")+
  theme_bw()+
  theme(panel.grid.major = element_blank(), panel.grid.minor = element_blank(),
        panel.background = element_blank(), axis.line = element_line(colour = "black"))+
  theme(legend.position="bottom")
```

![](img/4cf537bc7aeec1dea5f4947f7f9e1520.png)

不能说我太激动了。出于某种原因，我无法获取数据。

## 检查零膨胀问题

也许，我应该处理零通货膨胀，我怀疑我因为关注日期、日子和时间而跨过了零通货膨胀。

```
ggplot(df_pois, aes(x=animals_dead, 
                    fill=as.factor(lcn_id)))+
  geom_histogram(alpha=0.5, bins=20)+
  theme_bw()+
  labs(x="Animals Dead", 
       y="Count", 
       fill="Location")
```

![](img/50ab2be767256bc0b39c1bd5cde6241a.png)

呜哇！我应该先做的，实际上我有点愚蠢。现在，一切都水落石出了。这是严重的零通胀，需要加以应对。

## 零膨胀泊松模型

我最近发表了一篇关于零膨胀模型的文章，用贝叶斯方法对它们进行了分析。他们并不容易，因为他们将模型分成两部分——一部分预测零或非零死亡，另一部分预测有多少非零死亡。我将使用 `pscl` 包作为零膨胀泊松模型的标准 `glm` 方法。你将看到我做的是复制以前的模型，但也为零部分添加一个特定的模型。这里我选择了*月*。

```
fit<-pscl::zeroinfl(animals_dead~
           splines::ns(day,5)*
           splines::ns(diff,5)+
           as.factor(month)+
           as.factor(lcn_id) | month, data = df_pois)
summary(fit)
```

![](img/2f56c20cc5fdc472f02d9cc69323090b.png)

现在，让我们检查性能：

```
pred_fit<-predict(fit,newdata=df_pois)
df_fit_combined<-cbind(df_pois, pred_fit)
ggplot(df_fit_combined, 
       aes(x=animals_dead, 
           y=pred_fit))+
  geom_point(alpha=0.3)+
  geom_abline(intercept = 0, slope=1, lty=2, col="red")+
  geom_smooth(method='lm', lty=2, col="blue", se=FALSE)+
  facet_grid(lcn_id~month, scales="free")+
  labs(x="Observed deaths", 
       y="Predicted deaths")+
  theme_bw()+
  theme(panel.grid.major = element_blank(), panel.grid.minor = element_blank(),
        panel.background = element_blank(), axis.line = element_line(colour = "black"))+
  theme(legend.position="bottom")
ggplot(df_fit_combined)+
  geom_histogram(aes(x=animals_dead), fill="red", alpha=0.5)+
  geom_histogram(aes(x=pred_fit), fill="blue", alpha=0.5)+
  facet_grid(lcn_id~month, scales="free")+
  labs(x="Day", 
       y="Deaths",
       main="Predicted (blue) vs Observed (red) Deaths from a Zero-Inflated Poisson model")+
  theme_bw()
```

该模型运行，但检查预测与观察到的死亡并没有真正给我感觉这个模型做得更好。也许是时候重新检查整个模型了，因为位置参数 `lcn_id` 似乎有巨大的主要影响，但在这个模型中，我没有任何东西与之交互。

![](img/eaf598517ba0cf3b37c931cd28523b23.png)![](img/4ee5ac199ee45fa38054cb8e974099cc.png)

## 加入交互项

```
fit2<-pscl::zeroinfl(animals_dead~
                      splines::ns(day,5)*
                      splines::ns(diff,5)+
                      as.factor(month) + 
                       splines::ns(day,5):as.factor(month)  +
                      as.factor(lcn_id) | month, data = df_pois)
summary(fit2)
AIC(fit); AIC(fit2)
pred_fit<-predict(fit2,newdata=df_pois)
df_fit_combined<-cbind(df_pois, pred_fit)
ggplot(df_fit_combined, 
       aes(x=animals_dead, 
           y=pred_fit))+
  geom_point(alpha=0.3)+
  geom_abline(intercept = 0, slope=1, lty=2, col="red")+
  geom_smooth(method='lm', lty=2, col="blue", se=FALSE)+
  labs(x="Observed deaths", 
       y="Predicted deaths")+
  theme_bw()+
  theme(panel.grid.major = element_blank(), panel.grid.minor = element_blank(),
        panel.background = element_blank(), axis.line = element_line(colour = "black"))+
  theme(legend.position="bottom")+
  ylim(0,50)
ggplot(df_fit_combined)+
  geom_histogram(aes(x=animals_dead), fill="red", alpha=0.5)+
  geom_histogram(aes(x=pred_fit), fill="blue", alpha=0.5)+
  labs(x="Deaths", 
       y="Frequency",
       title="Predicted (blue) vs Observed (red) Deaths from a Zero-Inflated Poisson model")+
  theme_bw()+
  xlim(0,30)
```

![](img/6358c0dd8b36e267f1c9569f45e13e9b.png)

根据 AIC 的说法，日与月交互的模型更适合。

![](img/f8806c5a8eec175a4c379a8b0dd7bac6.png)![](img/b4ffb83d619171f000297f03bc5dbce5.png)

但是，仍然有足够的改进空间。像这样的事件数据真的不容易预测。

```
ggplot(df_fit_combined)+
  geom_histogram(aes(x=animals_dead), fill="red", alpha=0.5)+
  geom_histogram(aes(x=pred_fit), fill="blue", alpha=0.5)+
  facet_grid(lcn_id~month, scales="free")+
  labs(x="Day", 
       y="Frequency",
       main="Predicted (blue) vs Observed (red) Deaths from a Zero-Inflated Poisson model")+
  theme_bw()+
  xlim(0,30)
```

![](img/26c6c924f3a349360897cc27edeff3f1.png)

## 将日变量加入零部分

让我们把日作为一个变量加到零的部分。

```
fit3<-pscl::zeroinfl(animals_dead~
                       splines::ns(day,5)*
                       splines::ns(diff,5)+
                       as.factor(month) + 
                       splines::ns(day,5):as.factor(month)  +
                       as.factor(lcn_id) | day + month, 
                     dist="poisson", 
                     link="log",
                     data = df_pois)
summary(fit3)
AIC(fit); AIC(fit2); AIC(fit3)
```

![](img/77b89f724bce7f9a95e8e717608480bf.png)

那并不顺利。

## 最终模型：加入更多交互项

我们将进行另一轮建模，这一次参照原始温度，包括更多的相互作用，现在是位置。因为我们知道日期、月份和位置会区分数据。

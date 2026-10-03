
# 逻辑回归模型比较

以下代码定义了一个名为`logisticReg_comparison(data, c)`的函数，用于比较不同正则化强度`c`下的逻辑回归模型性能。

```python
def logisticReg_comparison(data,c):
    x = data[['BD','FeNO',]].values
    y = data['dx'].astype(int).values
    LogReg = LogisticRegression(C=c, multi_class='multinomial',
                                                      max_iter=1000)
    LogReg.fit(x,y)
    print(LogReg.score(x,y))
    #Plot decision region:
    plot_decision_regions(x,y, clf=LogReg, legend=1)
    #Adding axes annotations:
    plt.xlabel('X_train')
    plt.ylabel('y_train')
    plt.title('LogReg with C='+str(c))
    plt.show()
```

调用示例：`logisticReg_comparison(data,1)`

![模型比较结果](img/204481d4e00ea72cdab2eec06fe70dbb.png)

## 一对一休息

对于一对一（One-vs-Rest）策略，使用以下代码：

```python
def logisticReg_comparison(data,c):
    x = data[['BD','FeNO',]].values
    y = data['dx'].astype(int).values
    LogReg = LogisticRegression(C=c, multi_class='ovr',
                                               max_iter=1000)
    LogReg.fit(x,y)
    print(LogReg.score(x,y))
    #Plot decision region:
    plot_decision_regions(x,y, clf=LogReg, legend=1)
    #Adding axes annotations:
    plt.xlabel('X_train')
    plt.ylabel('y_train')
    plt.title('LogReg with C='+str(c))
    plt.show()
```

调用示例：`logisticReg_comparison(data,0.5)`

![一对一模型结果](img/f5af430deaf9634fd19634db0158cf26.png)

## 结语

感谢您的阅读！如果您有任何更正或建议，请告诉我，不要忘记订阅以接收关于我未来出版物的通知。

如果你喜欢这篇文章，别忘了关注我，这样你就能收到所有关于新出版物的更新。

如果你想了解更多，你可以通过[我的推荐链接](https://cdanielaam.medium.com/membership)订阅媒体会员。它不会花你更多的钱，但会支付我一杯咖啡。

**其他：** 谢谢！


```
>>> final_df['prediction'] **=** results.predict(start**=**396, end**=**430)
>>> final_df[['Production','prediction']].plot(figsize**=**(12,8))
```

![](img/1d4fa7a3d38ef80c4ea3e8df00433fb6.png)

对于未来值，可以清楚地看到预测线。

# 结论

ARIMA 模型被成功地用于预测发电量的未来值，这是一个具有非平稳行为的季节性数据集。使用适当的步骤，将数据转换为平稳形式，并建立预测模型。

> 此处参考笔记本和数据集[。](https://github.com/jayashree8/Finance_Trading_In_Python/tree/main/ARIMA)

> 联系我: [LinkedIn](https://www.linkedin.com/in/jayashree-domala8/)

> 看看我的其他作品: [GitHub](https://github.com/jayashree8)

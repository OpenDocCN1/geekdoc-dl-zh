
```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split( X, y, test_size=0.4, random_state=0)
y_train_std = sc_y.fit_transform(y_train[:, np.newaxis]).flatten()
X_train_std = sc_x.fit_transform(X_train)
X_test_std = sc_x.transform(X_test)
alpha = np.linspace(0.01,0.4,10) #lasso parameters
from sklearn.linear_model import Lasso
lasso = Lasso(alpha=0.7)
r2_train=[]
r2_test=[]
norm = []
for i in range(10):
    lasso = Lasso(alpha=alpha[i])
    lasso.fit(X_train_std,y_train_std)
    y_train_std=lasso.predict(X_train_std)
    y_test_std=lasso.predict(X_test_std)
    r2_train=np.append(r2_train,r2_score(y_train,sc_y.inverse_transform(y_train_std)))
    r2_test=np.append(r2_test,r2_score(y_test,sc_y.inverse_transform(y_test_std)))
    norm= np.append(norm,np.linalg.norm(lasso.coef_))
plt.scatter(alpha,r2_train,label='r2_train')
plt.plot(alpha,r2_train)
plt.scatter(alpha,r2_test,label='r2_test')
plt.plot(alpha,r2_test)
plt.scatter(alpha,norm,label = 'norm')
plt.plot(alpha,norm)
plt.ylim(-0.1,1)
plt.xlim(0,.43)
plt.xlabel('alpha')
plt.ylabel('R2_score')
plt.legend()
plt.show()
```

![](img/739934f2c58023d864e489c090d4b624.png)

**来自第 9b 部分的观察:**

我们观察到，随着正则化参数`alpha`的增加，回归系数的范数变得越来越小。这意味着更多的回归系数被强制为零，这将增加偏差误差(过度简化)。平衡偏差-方差权衡的最佳值是当`alpha`保持较低时，比如`alpha = 0.1`或更低。

## 摘要

总之，我们已经展示了如何使用`cruise_ship_info.csv`[数据集](https://github.com/bot13956/ML_Model_for_Predicting_Ships_Crew_Size)构建一个简单的回归模型，为潜在的船舶买家预测船员数量。这个推荐系统的代码可以在 [GitHub](https://github.com/bot13956/ML_Model_for_Predicting_Ships_Crew_Size.) 上找到。

## 参考文献

1. 拉什卡、塞巴斯蒂安和瓦希德·米尔贾利利**。** *Python 机器学习，第二版*。帕克特出版社，2017 年。

2. Benjamin O. Tayo，*预测船只船员规模的机器学习模型*，[https://github . com/bot 13956/ML _ Model _ for _ Predicting _ Ships _ Crew _ Size](https://github.com/bot13956/ML_Model_for_Predicting_Ships_Crew_Size)。

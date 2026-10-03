
当 `C=0.01` 时，我们可以看到测试集的准确性有一点提高，所以我们应该使用这个值。现在让我们使用特征`湿度`和`温度_c`，以及 `C=0.01` 来构建一个具有决策边界的图形：

```
data = pd.read_csv('weather.csv')
def LinearSVM_comparison(data,c):
    x = data[['Humidity','Temperature_c',]].values
    y = data['Description'].astype(int).values
    LinearSVM_plot = LinearSVC(C=c)
    LinearSVM_plot.fit(x,y)
    print(LinearSVM_plot.score(x,y))
    #Plot decision region:
    plot_decision_regions(x,y, clf=LinearSVM_plot, legend=2)
    #Adding axes annotations:
    plt.xlabel('X_train') 
    plt.ylabel('y_train') 
    plt.title('Linear SVM with C='+str(c))
    plt.show()
LinearSVM_comparison(data,0.01)
```

感谢您的阅读！如果你有建议要添加到这个列表中，请告诉我，不要忘记订阅以接收关于我未来出版物的通知。

如果：你喜欢这篇文章，别忘了关注我，这样你就能收到所有关于新出版物的更新。

否则如果：你想了解更多，你可以通过[我的推荐链接](https://cdanielaam.medium.com/membership)订阅媒体会员。它不会花你更多的钱，但会支付我一杯咖啡。

否则：谢谢！

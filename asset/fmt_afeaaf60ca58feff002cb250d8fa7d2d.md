
# 协同过滤

## 17.1 协同过滤

### 17.1.1 训练与评估

以下代码展示了`CF_learner`类的训练过程，包括计算批次误差和更新参数：

```
"training =",self.eval2string(self.training_data),
"test =",self.eval2string(self.test_data))
# determine errors for a batch
for (user,item,rating) in random.sample(self.training_data,
 batch_size):
 error = self.prediction(user,item) - rating
 self.user_bias_delta[user] += error
 self.item_bias_delta[item] += error
 for p in range(self.num_properties):
 self.user_prop_delta[user][p] += error*self.item_prop[item][p]
 self.item_prop_delta[item][p] += error*self.user_prop[user][p]
# Update all parameters
for user in self.users:
 self.user_bias[user] -= (self.step_size*self.user_bias_delta[user]
 +reglz*self.user_bias[user])
 self.user_bias_delta[user] = 0
 for p in range(self.num_properties):
 self.user_prop[user][p] -= (self.step_size*self.user_prop_delta[user][p]
 + reglz*self.user_prop[user][p])
 self.user_prop_delta[user][p] = 0
for item in self.items:
 self.item_bias[item] -= (self.step_size*self.item_bias_delta[item]
 + reglz*self.item_bias[item])
 self.item_bias_delta[item] = 0
 for p in range(self.num_properties):
 self.item_prop[item][p] -= (self.step_size*self.item_prop_delta[item][p]
 + reglz*self.item_prop[item][p])
 self.item_prop_delta[item][p] = 0
```

`evaluate`方法在评分集上评估当前的预测：

```
# relInCollFilt.py — (continued)
def evaluate(self, ratings, useMean=False):
 """returns (average_absolute_error, average_sum_squares_error) for
 ratings
 """
 abs_error = 0
 sumsq_error = 0
 if not ratings: return (0,0)
 for (user,item,rating) in ratings:
 prediction = self.ave_rating if useMean else self.prediction(user,item)
 error = prediction - rating
 abs_error += abs(error)
 sumsq_error += error * error
 return abs_error/len(ratings), sumsq_error/len(ratings)
    
    def eval2string(self, *args, **nargs):
        """returns a string form of evaluate, with fewer digits
        """
        (abs,ssq) = self.evaluate(*args, **nargs)
        return f"({abs:.4f}, {ssq:.4f})"
```

让我们在`grades`评分集上测试代码：

```
#lg = CF_learner(grades_rs,step_size = 0.1, regularization = 0.01,
#    num_properties = 1)
#lg.learn(num_epochs = 500)
# lg.item_bias
# lg.user_bias
# lg.plot_property(0,plot_all=True) # can you explain why?
```

- **练习 17.1**：在使用`grades_rs`的`CF_learner`时，使用0个属性是否效果更好？它是否过拟合了数据？如何调整过拟合？
- **练习 17.2**：修改代码，使得`self.ave_rating`也被学习。它应该从平均评分开始。应该对它进行正则化吗？它会从初始值改变吗？效果是变好还是变差？
- **练习 17.3**：使用Movielens 100K数据集，当批处理大小为整个训练集时，误差会趋向无穷大吗？如何修正这个问题？
- **练习 17.4**：正则化能否避免在每批处理后迭代所有用户和项目的参数？考虑那些出现在许多批次中的项目与只出现在少数或根本没有出现在批次中的项目。（警告：要正确实现具有挑战性。）

### 17.1.2 绘图

`plot_predictions`方法绘制每个真实评分的累积分布。图17.1展示了Movielens 100K数据集的绘图。考虑评分=1的线条。x轴的值是当真实评分为1时，预测值≤x的预测的比例。其他线条同理。图17.1是在训练数据上运行一次的结果。你期望测试数据看起来会是什么样子？

```
def plot_predictions(self, examples="test"):
    """
    examples is either "test" or "training" or the actual examples
    """
    if examples == "test":
        examples = self.test_data
    elif examples == "training":
        examples = self.training_data
    plt.ion()
    plt.xlabel("prediction")
    plt.ylabel("cumulative proportion")
    self.actuals = [[] for r in range(0,6)]
    for (user,item,rating) in examples:
        self.actuals[rating].append(self.prediction(user,item))
    for rating in range(1,6):
        self.actuals[rating].sort()
        numrat=len(self.actuals[rating])
        yvals = [i/numrat for i in range(numrat)]
        plt.plot(self.actuals[rating], yvals,
            label="rating="+str(rating))
    plt.legend()
    plt.draw()
```

`plot_property`方法绘制单个潜在属性；参见图17.2。每个`(user, item, rating)`都被绘制出来，其中x轴值是用户在该属性上的值，y轴值是项目在该属性上的值，而评分则被绘制在这个(x, y)位置。也就是说，评分被绘制在`(x, y)`位置`(p(user), p(item))`处。

因为评分太多无法全部显示，`plot_property`会随机选择一些点进行绘制。这让人很难看清发生了什么；`create_top_subset`方法被创建出来，用于显示被评分最多的项目以及对这些项目评分最多的用户。这应该有助于可视化潜在属性的作用。

![](img/4876dd46faf0697561fe235299a6bed6_370_0.png)

图17.2：`learner1.plot_property(0)`绘制了200个随机评分点。评分 `(u, i, r)` 的 `r` 被绘制在位置 `(p(u), p(i))`，其中 `p` 是所选的潜在属性。

```
def plot_property(self,
    p, # property
    plot_all=False, # true if all points should be plotted
    num_points=200 # number of random points plotted if not all
):
    """plot some of the user-movie ratings,
    if plot_all is true
    num_points is the number of points selected at random plotted.

    the plot has the users on the x-axis sorted by their value on
    property p and
    with the items on the y-axis sorted by their value on property p and
    the ratings plotted at the corresponding x-y position.
    """
    plt.ion()
    plt.xlabel("users")
    plt.ylabel("items")
    user_vals = [self.user_prop[u][p]
                 for u in self.users]
    item_vals = [self.item_prop[i][p]
            for i in self.items]
    plt.axis([min(user_vals)-0.02,
              max(user_vals)+0.05,
              min(item_vals)-0.02,
              max(item_vals)+0.05])
    if plot_all:
        for (u,i,r) in self.training_data:
            plt.text(self.user_prop[u][p],
                     self.item_prop[i][p],
                     str(r))
    else:
        for i in range(num_points):
            (u,i,r) = random.choice(self.training_data)
            plt.text(self.user_prop[u][p],
                     self.item_prop[i][p],
                     str(r))
    plt.show()
```

### 17.1.3 从文件和网站加载评分集

此处假设使用Movielens数据集的格式，该数据集由Harper和Konstan [2015]提供，可从http://grouplens.org/datasets/movielens/获取。

Movielens数据集由`(user, movie, rating, timestamp)`元组组成。这里的目标是根据过去预测未来。`data_split`之前的元组构成训练集，之后的构成测试集。

评分集可以从互联网读取，也可以从本地文件读取。默认是从互联网读取Movielens 100K数据集。将数据集保存为本地文件，然后设置`local_file = True`会更高效，因为这样就不需要在每次程序运行时都下载数据集。

```
reltnCollFilt.py — (continued)
221 class Rating_set_from_file(Rating_set):
222     def __init__(self,
223                 date_split=892000000,
224                 local_file=False,
225                 url="http://files.grouplens.org/datasets/movielens/ml-100k/u.data",
226                 file_name="u.data"):
227         self.display(1,"reading...")
228         if local_file:
229             lines = open(file_name,'r')
230         else:
231             lines = (line.decode('utf-8') for line in
232                      urllib.request.urlopen(url))
233             all_ratings = (tuple(int(e) for e in line.strip().split('\t'))
234                          for line in lines)
235         self.training_data = []
236         self.training_stats = {1:0, 2:0, 3:0, 4:0 ,5:0}
237         self.test_data = []
```

```
for (user,item,rating,timestamp) in all_ratings:

    if timestamp < date_split: # rate[3] is timestamp

        self.training_data.append((user,item,rating))

        self.training_stats[rating] += 1

    else:

        self.test_data.append((user,item,rating))

        self.test_stats[rating] += 1

self.display(1,"...read:", len(self.training_data),"training ratings and",

             len(self.test_data),"test ratings")

tr_users = {user for (user,item,rating) in self.training_data}

test_users = {user for (user,item,rating) in self.test_data}

self.display(1,"users:",len(tr_users),"training,",len(test_users),"test,",

             len(tr_users & test_users),"in common")

tr_items = {item for (user,item,rating) in self.training_data}

test_items = {item for (user,item,rating) in self.test_data}

self.display(1,"items:",len(tr_items),"training,",len(test_items),"test,",

             len(tr_items & test_items),"in common")

self.display(1,"Rating statistics for training set: ",

             self.training_stats)

self.display(1,"Rating statistics for test set: ",self.test_stats)
```

### 17.1.4 顶级项目和用户的评分

有时，为所有（用户，项目，评分）三元组绘制某个属性是有用的。数据集中这样的三元组太多了。`create_top_subset` 方法创建了一个更小的数据集，使得这种绘制变得有意义。它选取评分最多的项目，然后选取在这些项目上评分最多的用户。该方法旨在描绘属性的含义，可能对其他目的没有用处。生成的图表如图 17.3 所示。

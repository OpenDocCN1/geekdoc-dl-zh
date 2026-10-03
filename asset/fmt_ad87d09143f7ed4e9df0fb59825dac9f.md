
为了高效分配资源，供应链管理者必须能够估算将一种资源或产品从一个地点转移到另一个地点所需的时间。低估资源配送所需时间可能导致供应链后续环节出现延误，而高估所需时间则会导致资源分配效率低下。因此，供应链管理者能够监控和预测配送所需时间至关重要。人工智能能够综合来自众多来源的信息，以准确预测配送时间，从而使供应链管理者能够据此进行规划。在本示例中，我们将开发一个模型来预测从餐厅到配送地点的食品配送时间。

我们将使用的数据集来自此链接 [3]：

`https://www.kaggle.com/datasets/gauravmalik26/food-delivery-dataset?select=train.csv`

让我们从导入所需的包和数据开始。

```python
import pandas as pd
import numpy as np
from geopy.distance import geodesic
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestRegressor
from sklearn.model_selection import GridSearchCV
from sklearn.metrics import r2_score, mean_absolute_error
```

```python
df = pd.read_csv("Supply_Chain/train.csv")
df
```

| ID | Delivery_person_ID | Delivery_person_Age | Delivery_person_Ratings | Restaurant_latitude | Restaurant_longitude | Delivery_location_latitude | Delivery_location_longitude | Order_Date | Time_Orderd | Time_Order_picked | Weatherconditions | Road_traffic_density | Vehicle_condition |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0x4607 | INDORES13DEL02 | 37 | 4.9 | 22.745049 | 75.892471 | 22.765049 | 75.912471 | 19-03-2022 | 11:30:00 | 11:45:00 | | | |
| 1 | 0xb379 | BANGRES18DEL02 | 34 | 4.5 | 12.913041 | 77.683237 | 13.043041 | 77.813237 | 25-03-2022 | 19:45:00 | 19:50:00 | | | |
| 2 | 0x5d6d | BANGRES19DEL01 | 23 | 4.4 | 12.914264 | 77.678400 | 12.924264 | 77.688400 | 19-03-2022 | 08:30:00 | 08:45:00 | | | |
| 3 | 0x7a6a | COIMBRES13DEL02 | 38 | 4.7 | 11.003669 | 76.976494 | 11.053669 | 77.026494 | 05-04-2022 | 18:00:00 | 18:10:00 | | | |
| 4 | 0x70a2 | CHENRES12DEL01 | 32 | 4.6 | 12.972793 | 80.249982 | 13.012793 | 80.289982 | 26-03-2022 | 13:30:00 | 13:45:00 | | | |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 45588 | 0x7c09 | JAPRES04DEL01 | 30 | 4.8 | 26.902328 | 75.794257 | 26.912328 | 75.804257 | 24-03-2022 | 11:35:00 | 11:45:00 | | | |
| 45589 | 0xd641 | AGRRES16DEL01 | 21 | 4.6 | 0.000000 | 0.000000 | 0.070000 | 0.070000 | 16-02-2022 | 19:55:00 | 20:10:00 | | | |
| 45590 | 0x4f8d | CHENRES08DEL03 | 30 | 4.9 | 13.022394 | 80.242439 | 13.052394 | 80.272439 | 11-03-2022 | 23:50:00 | 00:05:00 | | | |
| 45591 | 0x5eee | COIMBRES11DEL01 | 20 | 4.7 | 11.001753 | 76.986241 | 11.041753 | 77.026241 | 07-03-2022 | 13:35:00 | 13:40:00 | | | |
| 45592 | 0x5fb2 | RANCHIRES09DEL02 | 23 | 4.9 | 23.351058 | 85.325731 | 23.431058 | 85.405731 | 02-03-2022 | 17:10:00 | 17:15:00 | | | |

```
0           conditions Sunny           High            2
1           conditions Stormy           Jam             2
2           conditions Sandstorms       Low             0
3           conditions Sunny            Medium          0
4           conditions Cloudy           High            1
...
45588       conditions Windy            High            1
45589       conditions Windy            Jam             0
45590       conditions Cloudy           Low             1
45591       conditions Cloudy           High            0
45592       conditions Fog              Medium          2
```

```
    Type_of_order Type_of_vehicle multiple_deliveries Festival
0           Snack        motorcycle                   0       No
1           Snack            scooter                   1       No
2           Drinks        motorcycle                   1       No
3           Buffet        motorcycle                   1       No
4           Snack            scooter                   1       No
...
45588         Meal        motorcycle                   0       No
45589       Buffet        motorcycle                   1       No
45590       Drinks            scooter                   0       No
45591         Snack        motorcycle                   1       No
45592         Snack            scooter                   1       No
```

```
              City Time_taken(min)
0           Urban          (min) 24
1     Metropolitan          (min) 33
2           Urban          (min) 26
3     Metropolitan          (min) 21
4     Metropolitan          (min) 30
...
45588 Metropolitan          (min) 32
45589 Metropolitan          (min) 36
45590 Metropolitan          (min) 16
45591 Metropolitan          (min) 26
45592 Metropolitan          (min) 36
```

[45593 行 x 20 列]

现在，我们将通过使用测地距离将餐厅和配送地点的经纬度值转换为距离度量，来执行一些特征工程。我们还需要相应地格式化数据，使所用时间成为浮点数，并去除天气状况列的前缀。

```python
df["Straight_Line_KM"] = df.apply(lambda x: geodesic(np.array([x.Restaurant_latitude, x.Restaurant_longitude]), np.array([x.Delivery_location_latitude, x.Delivery_location_longitude])).km, axis=1)
df["Time_taken(min)"] = df["Time_taken(min)"].apply(lambda x: float(x.split(" ")[-1]))
df["Weatherconditions"] = df["Weatherconditions"].apply(lambda x: x.split(" ")[-1])
```

接下来，我们需要删除那些对预测配送所需时间没有帮助的列。

```python
df = df.drop(["Time_Orderd", "Time_Order_picked",
    "Delivery_person_ID", "ID", "Order_Date",
    "Restaurant_latitude", "Restaurant_longitude",
    "Delivery_location_latitude", "Delivery_location_longitude"], axis=1)
df = df.drop(df[(df == "NaN ").any(axis=1)].index)
df = df.drop(df[df.Straight_Line_KM > 100].index)
```

在这里，我们将数据格式化为适当的类型。

```python
df["Vehicle_condition"] = df["Vehicle_condition"].astype(str)
df["Delivery_person_Age"] = df["Delivery_person_Age"].astype(np.int_)
df["Delivery_person_Ratings"] = df["Delivery_person_Ratings"].astype(np.float16)
```

非数值变量需要转换为虚拟变量，以表示特定条件的存在或不存在。例如，在晴朗的天气下，`Sunny`列将为`True`值，而`Windy`、`Stormy`、`Cloudy`、`Fog`和`Sandstorms`列将为`False`。

```python
df = pd.get_dummies(df)
```

现在，我们需要将数据集格式化为特征和标签，并将其拆分为训练集和测试集。

```python
X = df.drop(["Time_taken(min)"], axis=1)
y = df["Time_taken(min)"]
x_train, x_test, y_train, y_test = train_test_split(X, y, test_size=0.33, random_state=42)
```

让我们训练模型并评估其性能。

```python
regressor=RandomForestRegressor(n_estimators= 20,
                                min_samples_split= 4,
                                min_samples_leaf= 1)
regressor.fit(x_train, y_train)
y_pred = regressor.predict(x_test)
```

### 12.3.4 配送优化

配送优化通过选择最有效的配送路线，帮助确定从A点到B点最省时、最经济的运输方式。

更复杂的优化算法帮助企业在考虑司机排班、可用工时、总停靠点、履约预估和法律要求等因素的同时完成订单。优化的重点并非最快或最便宜的路线，而是找到一条能有效且充分考虑所有相关因素的路径。

在本例中，我们将演示如何通过确定曼哈顿每家面包店应向每家咖啡馆配送多少可颂面包来优化供应链[6]。我们将通过最小化Wasserstein损失（也称为推土机距离）来实现这一目标。

我们将使用Python最优传输包来完成此任务[6]。

```python
try:
    import ot
except:
    !pip install POT
```

```python
import numpy as np
import matplotlib.pyplot as plt
import time
import ot
```

我们使用的数据是通过Google地图查询曼哈顿的面包店和咖啡馆提取的。我们合成了虚构的生产和销售数值，两者总和均为相同数量的可颂面包。该文件可从[6]下载：

`https://github.com/PythonOT/POT/blob/master/data/manhattan.npz?raw=true`

在此案例中，解决方案将通过计算推土机距离生成。推土机距离是指在给定成本矩阵的情况下，将一个分布（可颂面包的生产）转换为另一个分布（可颂面包的消费）所产生的最小成本。

```python
data = np.load('Supply_Chain/manhattan.npz')

bakery_pos = data['bakery_pos']
bakery_prod = data['bakery_prod']
cafe_pos = data['cafe_pos']
cafe_prod = data['cafe_prod']
Imap = data['Imap']

print('Bakery production: {}'.format(bakery_prod))
print('Cafe sale: {}'.format(cafe_prod))
print('Total croissants : {}'.format(cafe_prod.sum()))
```

`Bakery production: [31. 48. 82. 30. 40. 48. 89. 73.]`

`Cafe sale: [82. 88. 92. 88. 91.]`

`Total croissants : 441.0`

让我们在地图上绘制位置和供应/需求数量。较大的圆圈代表较大的需求/供应量。

```python
plt.figure(1, (14, 12))
plt.clf()
plt.imshow(Imap, interpolation='bilinear')  # plot the map
plt.scatter(bakery_pos[:, 0], bakery_pos[:, 1], s=bakery_prod, c='r', ec='k', label='Bakeries')
plt.scatter(cafe_pos[:, 0], cafe_pos[:, 1], s=cafe_prod, c='b', ec='k', label='Cafés')
plt.legend()
plt.title('Manhattan Bakeries and Cafés')
```

`Text(0.5, 1.0, 'Manhattan Bakeries and Cafés')`

# 曼哈顿面包店与咖啡馆

![](img/bceb168784e25043b055828414392650_255_0.png)

现在，我们将计算面包店和咖啡馆之间的成本矩阵，即运输成本矩阵。`ot.dist`将返回各位置之间的欧几里得距离平方。它也可以返回其他距离度量，例如曼哈顿距离。该成本矩阵也可以使用其他方法填充，例如前面示例中的预估配送时间，甚至是多种度量的融合。

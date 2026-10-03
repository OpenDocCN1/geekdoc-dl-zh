
# 训练推荐模型

## 环境配置与数据读取

首先，导入所需的库并配置环境：

```python
import os
import sys
import pickle
import itertools
from math import sqrt
from operator import add
from os.path import join, isfile, dirname
from pyspark import SparkContext, SparkConf, SQLContext
from pyspark.mllib.recommendation import ALS, MatrixFactorizationModel, Rating
from pyspark.sql.types import StructType, StructField, StringType, FloatType
```

### 配置数据库连接

请修改以下配置（`CLOUDSQL_INSTANCE_IP` 和 `CLOUDSQL_PWD` 需要根据实际情况更改）：

```python
# MAKE EDITS HERE
CLOUDSQL_INSTANCE_IP = '104.155.188.32'  # ← CHANGE (database server IP)
CLOUDSQL_DB_NAME = 'recommendation_spark'  # ← leave as-is
CLOUDSQL_USER = 'root'  # ← leave as-is
CLOUDSQL_PWD = 'root'  # ← CHANGE
```

### 初始化 Spark 上下文

```python
# DO NOT MAKE EDITS BELOW
conf = SparkConf().setAppName("train_model")
sc = SparkContext(conf=conf)
sqlContext = SQLContext(sc)
jdbcDriver = 'com.mysql.jdbc.Driver'
jdbcUrl = 'jdbc:mysql://%s:3306/%s?user=%s&password=%s' % (CLOUDSQL_INSTANCE_IP, CLOUDSQL_DB_NAME, CLOUDSQL_USER, CLOUDSQL_PWD)

# checkpointing helps prevent stack overflow errors
sc.setCheckpointDir('checkpoint/')
```

### 从 Cloud SQL 读取数据

```python
# Read the ratings and accommodations data from Cloud SQL
dfRates = sqlContext.read.format('jdbc').options(driver=jdbcDriver, url=jdbcUrl, dbtable='Rating', useSSL='false').load()
dfAccos = sqlContext.read.format('jdbc').options(driver=jdbcDriver, url=jdbcUrl, dbtable='Accommodation', useSSL='false').load()
print("read ...")
```

## 训练模型

使用 ALS 算法训练推荐模型：

```python
# train the model
model = ALS.train(dfRates.rdd, 20, 20)  # you could tune these numbers, but these are reasonable choices
print("trained ...")
```

## 生成预测

为前 100 个用户生成推荐预测：

```python
# use this model to predict what the user would rate accommodations that she has not rated
allPredictions = None
for USER_ID in range(0, 100):
    dfUserRatings = dfRates.filter(dfRates.userId == USER_ID).rdd.map(lambda r: r.accoId).collect()
    rddPotential = dfAccos.rdd.filter(lambda x: x[0] not in dfUserRatings)
    pairsPotential = rddPotential.map(lambda x: (USER_ID, x[0]))
    predictions = model.predictAll(pairsPotential).map(lambda p: (str(p[0]), str(p[1]), float(p[2])))
    predictions = predictions.takeOrdered(5, key=lambda x: -x[2])  # top 5
    print("predicted for user={0}".format(USER_ID))
    if (allPredictions == None):
        allPredictions = predictions
    else:
        allPredictions.extend(predictions)
```

## 保存预测结果

将预测结果写入 MySQL 数据库：

```python
# write them
schema = StructType([StructField("userId", StringType(), True), StructField("accoId", StringType(), True), StructField("prediction", FloatType(), True)])
dfToSave = sqlContext.createDataFrame(allPredictions, schema)
dfToSave.write.jdbc(url=jdbcUrl, table='Recommendation', mode='overwrite')
```

## 部署与执行

出现提示时，单击在新窗口中打开。

更改云实例 IP 和 root 密码。

![配置界面](img/54a59dc470e60bdc085e8579d2b7700d.png)

现在保存并复制到桶中。我们将使用 dataproc 从存储位置选取代码。

```bash
gsutil cp train_and_apply.py gs://$DEVSHELL_PROJECT_ID
```

![复制文件](img/0054a960daaee542935c6358cb65d42d.png)

## 向 Dataproc 集群提交 ML 作业

导航到 `dataproc` -> `作业` -> `提交作业`。

指定作业 ID、集群、`pyspark` 形式的作业类型、主 Python 文件存储桶路径，然后单击提交作业。

![提交作业1](img/90a51a185f4f5e7e0c9f551299607728.png)
![提交作业2](img/cdddba776ef8f7a24f0b7618a672b1dc.png)

## 查询推荐表

一旦作业成功完成，您就可以查询 MySQL 表 `Recommendation`，以获得基于 `user_id` 的特定建议。

![查询结果](img/1ab0a6973206204a2281e22c8803c24e.png)

> **注意**：确保删除资源并关闭服务，以避免谷歌云的计费出现任何意外。

---

如果您有任何疑问或想法，欢迎在 [LinkedIn](https://www.linkedin.com/in/anurag-bisht-39935a59/) 上与我联系。您可以关注我关于人工智能/机器学习、数据分析和商业智能的教程。

## 参考文献

- [http://yifanhu.net/PUB/cf.pdf](http://yifanhu.net/PUB/cf.pdf)
- [https://spark.apache.org/docs/latest/ml-collaborative-filtering.html](https://spark.apache.org/docs/latest/ml-collaborative-filtering.html)
- [http://stanford.edu/~rezab/classes/cme323/S15/notes/lec14.pdf](http://stanford.edu/~rezab/classes/cme323/S15/notes/lec14.pdf)
- [https://developers.google.com/machine-learning/recommendation/collaborative/matrix](https://developers.google.com/machine-learning/recommendation/collaborative/matrix)

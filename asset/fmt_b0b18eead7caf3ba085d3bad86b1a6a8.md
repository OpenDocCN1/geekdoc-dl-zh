
```py
import matplotlib.pyplot as plt

plt.scatter(range(1,clean_scaled_df.shape[1]+1),ev)
plt.plot(range(1,clean_scaled_df.shape[1]+1),ev)
plt.title('Scree Plot')
plt.xlabel('Factors')
plt.ylabel('Eigenvalue')
plt.grid()
plt.show()
```

![Scree plot for the 4 factors](img/ae4dd76a079c54bf8bcfffe8502c6cb6.png)

*Scree plot for the 4 factors*

检查如何将在 [matplotlib](https://web.archive.org/web/20221117203556/https://docs.neptune.ai/essentials/integrations/visualization-libraries/matplotlib) 中生成的图表记录到 Neptune。

让我们对这 4 个因素进行因素分析轮换，以获得更好的解释。旋转可以是正交的或倾斜的。它有助于在观察到的变量之间重新分配[公度](https://web.archive.org/web/20221117203556/https://www.datacamp.com/community/tutorials/introduction-factor-analysis)，具有清晰的载荷模式。

```py
fac_rotation = FactorAnalyzer(n_factors=4, rotation='varimax')
fac_rotation.fit(clean_scaled_df)

fac_rotation.get_factor_variance()
```

| 特征 | 因素 1 | 因素 2 | 因素 3 | 因素 4 |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

我们得出这四个分量解释的方差为 **51.4%** ，是令人满意的。基于此，我们决定用四个因素进行进一步分析。

显示 4 个因素及其各自的可观察特征，我们看到:

![Factors and Observable Features ](img/f3b8c16fc4b9974b459fb50444817554.png)

*Factors and Observable Features side by side*

**我的观察**

*   变量`30-59 过期`、`60-89 过期现在`和`num 90 延迟`在**工厂 1** 上加载高。这意味着这一因素导致借款人越来越拖欠。因此我们可以把这个因素命名为 ***财务斗争*** 。

**二观察**

*   变量 `DbtRatio` 、 `NumOpenLines` 和 `NumRealEstLines` 在 **Factor2** 上加载高。这意味着这一因素导致借款人承担更多的债务和更多的信贷额度。我们可以将其命名为 ***财务要求*** 。

**三观察**

*   变量`年龄`、`家庭成员`和`旋转`在**因子 3** 上负载高，年龄与因子 3 成间接比例。这个因素被命名为 ***消耗性收入*** ，因为随着年龄的增长，消耗性收入也会增加。

**四观察**

*   变量`收入`和`家庭成员`加载到**工厂 4** 上。所以我们可以很容易地将其命名为 ***行为生活方式*** 因为随着收入的增加，我们的生活方式和我们家庭成员的生活方式也会增加。

现在我们有了 ML 分析的四个因素:

*   财务斗争
*   财务要求
*   消耗性收入
*   行为生活方式

### 使用 Dag 自动化 ETL 流程

一旦提取和转换管道形成并准备好进行部署，我们就可以开始考虑将以前的数据存储在数据库中的方法。

为了简化和便于说明，我们将使用 `Sql_Alchemy` python 包将之前转换的数据框加载到本地 MySQL 数据库中。

```py
pip install SQLAlchemy
```

```py
from sqlalchemy.engine import create_engine

def load_data(self):
        database_config = {
            'username': 'your_username',
            'password': 'your_pass',
            'host': '127.0.0.1',
            'port':'3306',
            'database':'db_name'
        }

        engine = create_engine('mysql+mysqlconnector://{}:{}@{}:{}/{}'.format(
            database_config['username'],
            database_config['password'],
            database_config['host'],
            database_config['port'],
            database_config['database']
        ))

        data_to_load = type(pd.DataFrame())(self.credit_scoring_df)
        try:
            data_to_load.to_sql('Credit Scoring', con=engine, if_exists='append', index=False)
        except Exception as err:
            print(err)
```

#### 气流有向图:有向无环图

Airflow 计划自动化的数据工作流，包括共享特定依赖关系的多个任务或流程。气流文件对 Dag 的定义如下:

在 Airflow 中，DAG(或有向无环图)是您想要运行的所有任务的集合，以反映它们的关系和依赖性的方式组织。在 Python 脚本中定义了一个 DAG，它将 DAG 结构(任务及其依赖项)表示为代码

要安装并开始使用 Airflow，可以查看网站，网站对每一步都解释的很透彻: [AirFlow Doc](https://web.archive.org/web/20221117203556/https://airflow.apache.org/docs/apache-airflow/stable/installation.html) 。

在我们的例子中，我们将编写一个小的 DAG 文件来模拟 ETL 的自动化。我们将安排 DAG 从 2021 年 3 月 25 日开始每天运行。DAG 将有三个 python 运算符，分别代表提取、转换和加载功能。

```py
from datetime import timedelta, datetime
from airflow import DAG
from airflow.operators.python import PythonOperator

```

```py
from etl_process import DataETLManager, DATA_PATH

default_dag_args = {
    'owner': 'airflow',
    'depends_on_past': False,
    'start_date': datetime(2021, 3, 9),
    'email': ['airflow@example.com'],
    'email_on_failure': False,
    'email_on_retry': False,
    'retries': 2,
    'retry_delay': timedelta(minutes=1),
}

etl_dag = DAG(
    'etl_retail',
    default_args=default_dag_args,
    description='DAG for ETL retail process',
    schedule_interval=timedelta(days=1),
    tags=['retail']
)
```

负责运行每个 ETL 过程的 `PyhtonOperators`:

```py
etl_manager = DataETLManager(DATA_PATH, 'OnlineRetail.csv')

extract = PythonOperator(
    task_id='extract_data',
    python_callable=etl_manager.extract_data,
    dag=etl_dag
)

transform = PythonOperator(
    task_id='transform_data',
    python_callable=etl_manager.transform_data,
    dag=etl_dag
)

load = PythonOperator(
    task_id='load_data',
    python_callable=etl_manager.load_data,
    dag=etl_dag
)
```

最后，我们定义任务相关性:提取，然后转换，然后加载到数据库中。

```py
extract >> transform >gt; load
```

## 运行预测和基准测试结果

在这一部分中，我们将把我们获得的经过转换和简化的数据分成训练集和测试集，并使用三种集成算法，使用我们之前提取的 4 个因素来预测严重的拖欠行为。

我们将把我们所有的 ML 开发与 Neptune 集成在一起，以跟踪和比较我们一路上得到的所有指标。

* * *

请注意，由于最近的 [API 更新](/web/20221117203556/https://neptune.ai/blog/neptune-new)，这篇文章也需要一些改变——我们正在努力！与此同时，请检查[海王星文档](https://web.archive.org/web/20221117203556/https://docs.neptune.ai/)，那里的一切都是最新的！

* * *

使用三个 ML 模型，我们将能够比较结果，并看到每种方法在哪里可以表现得更好。我们将为此特定任务测试三个 ML 模型:

*   逻辑回归
*   决策树
*   极端梯度推进

### 为发展设定海王星

安装所需的 neptune 客户端库，开始将您的代码与 Neptune 集成:

安装 neptune 库:

```py
pip  install neptune-client
```

安装 Neptune 笔记本，这样可以将我们所有的工作保存到 Neptune 网站

```py
pip install -U neptune-notebooks
```

通过安装以下扩展来启用 jupiter 集成

```py
jupyter nbextension enable --py neptune-notebooks
```

获取您的 api 密钥，将您的笔记本与您的 Neptune 会话连接起来:

![ML-development-API](img/fbebb4c833672af60262b6d9cd07ba05.png)

*Set up your Neptune Token from the website*

要完成设置，请在笔记本中导入 neptune 客户端库，并调用 `neptune.init()` 方法初始化连接:

```py
import neptune
neptune.init(project_qualified_name='aymane.hachcham/CreditScoring')
```

### 逻辑回归

回归模型的主要目标是根据特定的数学标准找到最适合一组数据的预测值组合。

在分类反应数据问题中最常用的回归模型是逻辑回归。通常，逻辑回归使用逻辑函数的基本形式，根据各种预测值对二元因变量进行建模。

该模型的训练非常简单。我们使用著名的机器学习库 *SciKit-Learn* 来实现逻辑模型。之前在数据处理方面所做的努力将在这一部分对我们有很大帮助。

包含先前定义的因子的表格如下所示:

![ETL final_table](img/d2181a816a555649f03c9524d163d54f.png)

*Table that aggregates the values for the 4 factors*

```py
credit_scoring_final = pd.DataFrame(new_data_frame, columns=['Financial_Struggle', 'Finance_Requirements', 'Expendable_Income', 'Behavioral_LifeStyle'])
credit_scoring_final
```

**分离训练集和测试集中的数据:**

```py
X = credit_scoring_final
x_train, x_test, y_train, y_test = train_test_split(X, target, test_size=0.25, random_state=56)
```

**用逻辑回归训练:**

```py
from sklearn.linear_model import LogisticRegression

model = LogisticRegression(C=0.00026366508987303583, class_weight=None, dual=False, max_iter=100, multi_class='auto', n_jobs=None, penalty='l1',
random_state=None, solver='saga')
model.fit(x_train, y_train)
```

**测试结果:**

```py
from sklearn.metrics import accuracy_score, classification_report

predictions = model.predict(x_test)
test_accuracy = accuracy_score(y_test, predictions)
```

| 准确(性) | 回忆 | 精确 | f1-分数 | 因素 4 |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

**ROC 曲线和混淆矩阵:**

![ROC Curve and Confusion Matrix](img/475bd039be647ec88f16c26a114b4b92.png)

*ROC Curve and Confusion Matrix for the Logistic Regression*

由于坏账在数据中所占的比例，该模型总是能预测出比好债务人更好的坏账。这是不可避免的，回归模型无法超越这一限制，无论涉及的工程水平如何。

### XGBoost

**EXtreme Gradient Boosting**(XGBoost)是华盛顿大学博士生陈天琦(Tianqi Chen)创建的梯度增强的优化和并行化开源实现。

XGBoost 使用决策树(像 random forest)来解决分类(二进制和多类)、排序和回归问题。所以，我们在这里的监督学习算法领域。

从初始化海王星实验开始:

```py
import neptune
from neptunecontrib.monitoring.xgboost import neptune_callback

params_attempt3 = {
    'max_depth':10,
    'learning_rate':0.001,
    'colsample_bytree': 0.7,
    'subsample':0.8,
    'gamma': 0.3,
    'alpha':0.35,
    'n_estimator': 100,
    'objective': 'binary:logistic',
    'eval_metric': 'error'
}

neptune.create_experiment(
    name='CreditScoring XGB',
    tags=['XGBoost', 'Credit Scoring'],
    params=params
)
```

拆分数据并实例化 DMatrix 数据加载器:

```py
x_train, x_test, y_train, y_test = train_test_split(X, target, test_size=0.25, random_state=56)

dtrain = xgb.DMatrix(x_train, label=y_train)
dtest = xgb.DMatrix(x_test, label=y_test)
```

让我们开始训练模型，并使用[Neptune XGBoost integration](https://web.archive.org/web/20221117203556/https://docs.neptune.ai/essentials/integrations/machine-learning-frameworks/xgboost)跟踪每个指标。

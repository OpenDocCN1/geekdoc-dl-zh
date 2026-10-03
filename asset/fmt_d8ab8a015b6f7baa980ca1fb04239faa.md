
```py
import pandas as pd
import pickle

from utils import create_predictors
from skforecast.model_selection import grid_search_forecaster
from skforecast.ForecasterAutoregCustom import ForecasterAutoregCustom
from sklearn.ensemble import RandomForestRegressor

import requests
from datetime import datetime

import os
from dotenv import load_dotenv
import neptune.new as neptune
load_dotenv()

NEPTUNE_API_KEY = os.environ.get('NEPTUNE_API_KEY')
NEPTUNE_PROJECT = os.environ.get('NEPTUNE_PROJECT')

steps = 36
n_datos_entrenar = 200
path_fichero = 'bitcoin.csv'
path_modelo = 'model.pickle'
uri_mlflow = 'http://104.198.136.57:8080/'
experiment_name = "bictoin_transactions"

url = 'https://api.blockchain.info/charts/transactions-per-second?timespan=all&sampled=false&metadata=false&cors=true&format=json'
resp = requests.get(url)

data = pd.DataFrame(resp.json()['values'])

data['x'] = [datetime.utcfromtimestamp(x).strftime('%Y-%m-%d %H:%M:%S') for x in data['x']]
data['x'] = pd.to_datetime(data['x'])

data.columns = ['date', 'transactions']

data['date'] = data['date'].dt.round('H')
grouped_data = data.groupby('date').sum().reset_index()

grouped_data = grouped_data.set_index('date')
grouped_data = grouped_data['transactions']

train_data = grouped_data[ -n_datos_entrenar:-steps]
test_data  = grouped_data[-steps:]

forecaster_rf = ForecasterAutoregCustom(
                    regressor      = RandomForestRegressor(random_state=123),
                    fun_predictors = create_predictors,
                    window_size    = 20
                )

param_grid = { 'n_estimators': [100, 500], 'max_depth': [3, 5, 10] }

grid_results = grid_search_forecaster(
                        forecaster  = forecaster_rf,
                        y           = train_data,
                        param_grid  = param_grid,
                        steps       = 10,
                        method      = 'cv',
                        metric      = 'mean_squared_error',
                        initial_train_size    = int(len(train_data)*0.5),
                        allow_incomplete_fold = True,
                        return_best = True,
                        verbose     = False
                    )

for i in range(grid_results.shape[0]):

  run = neptune.init(
      project= NEPTUNE_PROJECT,
      api_token=NEPTUNE_API_KEY,
  ) 

  params = grid_results['params'][i]
  run["parameters"] = params
  run["mean_squared_error"] = grid_results['metric'][i]

  run.stop()

last_training_date = test_data.index[-1].strftime('%Y-%m-%d %H:%M:%S')
pickle.dump(last_training_date, open('last_training_date.pickle', 'wb'))
pickle.dump(forecaster_rf, open(path_modelo, 'wb'))
```

[![Neptune with Github Actions example](img/5e7d9243454ff22e81a8b7a4ab3735a6.png)](https://web.archive.org/web/20220926085139/https://i0.wp.com/neptune.ai/wp-content/uploads/Neptune-with-Github-Actions-example.png?ssl=1)

*Tracked runs visible in the Neptune UI | [Source](https://web.archive.org/web/20220926085139/https://app.neptune.ai/anderfernandezj/mlops-github-example/experiments?compare=IwFgDANMU8Q&split=tbl&dash=leaderboard&viewId=standard-view)*

现在我们已经构建了模型，让我们看看如何将它包装成一个 API 来使模型服务。

### 将模型包装成 API

一旦创建了模型，为了将它投入生产，我们将创建一个 API 来接收模型参数作为输入并返回预测。

此外，除了返回预测，API 将输入数据和预测保存在数据库中也同样重要。通过这种方式，我们可以稍后将预测与现实进行比较，从而了解我们的模型表现如何，如果它表现不正常，我们可以重新训练它。

如何在 API 中包装模型将取决于您使用的语言类型，以及您的偏好。在使用 R 的情况下，最正常的事情是你使用 [plumber](https://web.archive.org/web/20220926085139/https://www.rplumber.io/) 库，而在 Python 中你有几个库，如 [FastAPI](https://web.archive.org/web/20220926085139/https://fastapi.tiangolo.com/) 或 [Flask](https://web.archive.org/web/20220926085139/https://flask.palletsprojects.com/en/1.1.x/api/) 。

说到这里，让我们看看如何在我们的例子中实现这一点。

#### 将模型包装成 API 的例子

为了用 Python 创建 API，我选择使用 FastAPI 作为 API 生成框架，因为它允许轻松创建 API，还可以检查输入的数据类型。

此外，为了保存模型的预测，我在 Postgres 数据库中创建了一个表。通过这样做，因为真实数据在一个表中，而预测在另一个表中，所以我创建了一个视图，其中有：

1. 我预测的时间
2. 我对那个小时的预测
3. 那一小时的实际交易数量
4. 预测绝对误差

通过这样做，创建一个可视化的视图来显示模型随时间推移的性能，就像连接到这个视图并显示一些图表和 KPI 一样简单。

关于 API，内部发生的事情非常简单，你只需加载模型，进行预测，然后将其插入数据库。

然而，在我们的例子中，由于它是一个时间序列模型，它有一个额外的复杂性层，因为我们可能会对某个日期进行预测，而我们之前已经对该日期进行了预测。在这种情况下，在数据库中进行插入是不够的，还必须替换以前的值。

因此，在下面的脚本中，您可以看到我是如何创建 API 的：

```py
from fastapi import FastAPI
app = FastAPI()
@app.post("/forecast")
def forecast(num_predictions = 168, return_predictions = True):

    import pandas as pd
    import requests
    from datetime import datetime
    from sqlalchemy import create_engine
    import pickle
    import os
    uri = os.environ.get('URI')

    forecaster_rf = pickle.load(open('model.pickle', 'rb'))
    last_training_date = pickle.load(open('last_training_date.pickle', 'rb'))
    last_training_date = datetime.strptime(last_training_date, '%Y-%m-%d %H:%M:%S') 

    url = 'https://api.blockchain.info/charts/transactions-per-second?timespan=all&sampled=false&metadata=false&cors=true&format=json'
    resp = requests.get(url)
    data = pd.DataFrame(resp.json()['values'])

    data['x'] = [datetime.utcfromtimestamp(x).strftime('%Y-%m-%d %H:%M:%S') for x in data['x']]
    data['x'] = pd.to_datetime(data['x'])

    engine = create_engine(uri)
    query = engine.execute('SELECT MAX(prediction_date) FROM predictions;')
    last_prediction_date= query.fetchall()[0][0]
    query.close()        

    if  (last_prediction_date is None) or (last_prediction_date > last_training_date):

        predictions = forecaster_rf.predict(num_predictions)

        fechas = pd.date_range(
            start = last_training_date.strftime('%Y-%m-%d %H:%M:%S'),
            periods = num_predictions,
            freq = '1H'
            )

    elif last_prediction_date > last_training_date:

        dif_seg= last_prediction_date - last_training_date
        hours_extract = num_predictions + dif_seg.seconds//3600
        predictions = forecaster_rf.predict(num_predictions)

        predictions = predictions[-num_predictions:]

        fechas = pd.date_range(
            start = last_prediction_date.strftime('%Y-%m-%d %H:%M:%S'),
            periods = num_predictions,
            freq = '1H'
            )
    else:

        predictions = forecaster_rf.predict(num_predictions)

        fechas = pd.date_range(
            start = last_training_date.strftime('%Y-%m-%d %H:%M:%S'),
            periods = num_predictions,
            freq = '1H'
            )

    upload_data = list(zip([
    datetime.now().strftime('%Y-%m-%d %H:%M:%S')] * num_predictions,
    [fecha.strftime('%Y-%m-%d %H:%M:%S') for fecha in fechas ],
        predictions
    ))

    for upload_day in upload_data:
        timestamp, fecha_pred, pred = upload_day
        pred = round(pred, 4)

        result = engine.execute(f"INSERT INTO predictions (timestamp, prediction_date,  prediccion)\
            VALUES('{timestamp}', '{fecha_pred}', '{pred}') \
            ON CONFLICT (prediction_date) DO UPDATE \
            SET timestamp = '{timestamp}', \
                prediccion = '{pred}'\
            ;")
        result.close()
    if return_predictions:
        predictions
    else:
        return 'New data inserted'
```

现在我们已经创建了 API，我们进入 MLOps 部分，看看如何将模型进行 dockerize 以将其投入生产。让我们去吧！

### 将 API 归档

一旦我们创建了返回预测的 API，我们将把它包含在 Docker 容器中。通过这样做，我们将能够在任何使用 Docker 或 Kubernetes 的环境中把我们的代码投入生产，使我们的代码更加可移植和独立。

*注意：如果你是 Docker 的新手，我推荐你阅读[这篇关于如何使用 Docker 进行数据科学的教程](https://web.archive.org/web/20220926085139/https://anderfernandez.com/en/blog/docker-tutorial-for-data-science/)。另一方面，如果你已经有了一些经验，肯定会对 Docker 最佳实践中的这篇文章感兴趣。*

因此，为了对我们的 API 进行 Docker 化，我们必须创建一个 Docker 文件，因为它是告诉 Docker 如何构建映像的文件。从这个意义上说，Dockerfile 文件包含以下几点非常重要：

1. 安装我们使用的编程语言和 API 框架。
2. 安装必要的库来正确执行我们的代码。
3. 复制 API、模型和 API 正确运行所需的所有文件。
4. 在我们想要的端口中执行 API。

一旦我们创建了 docker 文件，验证它是否正常工作是很重要的。为此，我们必须执行以下命令：

```py
cd <folder_where_Dockerfile_is_located>
docker build -t <image_name> .
docker run -p <port:port> <image_name>
```

之后，我们可以访问我们的端口并检查 API 是否正常工作。如果是的话，我们可以进入下一步：将我们的模型投入生产。

### 使用云和 GitHub 建立持续部署管道


修改前面的代码，从 UCI 网站（`https://archive.ics.uci.edu/ml/index.php`）选择一个不同的数据集，运行代码，并对结果进行评论。

`Pandas`库还允许你从网页读取表格数据。示例 11.4 展示了如何从网站读取表格数据。你需要通过输入以下命令安装`html5lib`库：

```
pip install html5lib
```

### 示例 11.4：`html5lib1.py`程序

```python
#Example 11.4 - html5lib library
import matplotlib.pyplot as plt
from scipy import stats
import pandas as pd
import numpy as np

#pip install html5lib
df = pd.read_html('https://en.wikipedia.org/wiki/World_population')
print(f'Total tables: {len(df)}')
df = pd.read_html('https://en.wikipedia.org/wiki/World_population',
match='Global annual population growth')
df =df[0]

x = df['Year'].astype('float')
y = df['Population'].astype('float')

plt.scatter(x, y)
plt.show()
```

图 11.4 展示了结果。

![](img/0af3630b4fb74ae50fd5239700832216_584_0.png)

`BeautifulSoup`是另一个允许你从网页读取表格数据的库。示例 11.5 展示了如何从维基百科读取表格数据。

网站。你需要通过输入以下命令来安装`beautifulsoup4`库和`requests`库：

```
pip install requests beautifulsoup4
```

## 示例 11.5：`BeautifulSoup1.py`程序

```
#示例 11.5 使用 BeautifulSoup 抓取维基表格
#pip install requests beautifulsoup4
from bs4 import BeautifulSoup
import requests
import csv

#url = "https://en.wikipedia.org/wiki/List_of_countries_by_GDP_(nominal)"
url = "https://en.wikipedia.org/wiki/World_population"
soup = BeautifulSoup(requests.get(url).text, 'html.parser')

tables = soup.find_all('table', class_='sortable')
print(len(tables))

for table in tables:
    ths = table.find_all('th')
    headings = [th.text.strip() for th in ths]
    #print(headings)

table = tables[4]
population = []
for tr in table.find_all('tr'):
    tds = tr.find_all('td')
    #print(tds)
    if not tds:
        continue
    population.append(tds[0].text.replace('\n', ' ').strip())
print(population)
```

示例 11.6 展示了如何从雅虎财经网站获取一系列公司的财务数据。

## 示例 11.6：`BeautifulSoup2.py`程序

```
#示例 11.6 使用 BeautifulSoup 抓取财经数据
#pip install requests beautifulsoup4
import pandas as pd
from bs4 import BeautifulSoup
import requests

def get_stock(t):
    url = f'http://finance.yahoo.com/quote/{t}?p={t}'
    res = requests.get(url)
    soup = (BeautifulSoup(res.content, 'lxml'))
    table = soup.find_all('table')[0]
    labels, data = pd.read_html(str(table))[0].values.T
    return pd.Series(data, labels, name = t)

stock_name = ["AAPL","AMZN","GOOG","TSLA"]
df = pd.concat(map(get_stock, stock_name), axis=1)
print(df.T)
```

示例 11.7 展示了一个如何从文件夹中读取所有 CSV 数据文件，然后对所有数据文件执行线性回归并绘制所有结果的示例。

## 示例 11.7：`fit1.py`程序

```
# 示例 11.7 从文件夹进行线性回归
import matplotlib.pyplot as plt
from scipy import stats
import pandas as pd

from os import listdir
from os.path import isfile, join

def myFit(file):
    df = pd.read_csv(file)
    #print(df.columns)
    x = df[df.columns[0]]
    y = df[df.columns[1]]

    slope, intercept, r, p, std_err = stats.linregress(x, y)
    print(file)
    print("slope: ", slope)
    print("intercept: ", intercept)
    print("std_err: ", std_err)
    def myfunc(x):
        return slope * x + intercept
    mymodel = list(map(myfunc, x))
    plt.figure()
    plt.scatter(x, y, label='original data')
    plt.plot(x, mymodel, "r", label='fitted line')
    plt.title(file)
    plt.xlabel(df.columns[0])
    plt.ylabel(df.columns[1])
    plt.legend()

mypath = "./datasets"
files = [join(mypath, f) for f in listdir(mypath) if f.split(".")[-1]=="csv"]
#print(files)

for file in files:
    myFit(file)
plt.show()
```

另一种从文件夹获取所有文件的方法是使用`Glob`库。

```
import glob
mypath = "./datasets"
files = glob.glob(join(mypath,"*.csv"))
```

以下是程序的输出，显示了文件夹中三个 CSV 文件的最小二乘拟合：

```
./datasets\data0.csv
slope:  0.9030303030303031
intercept:  20.636363636363637
std_err:  0.08549536957373294
Index(['Time', 'Voltage'], dtype='object')
./datasets\data1.csv
slope:  0.9333333333333333
intercept:  10.399999999999999
std_err:  0.08287754140107488
Index(['Time', 'Voltage'], dtype='object')
./datasets\data2.csv
slope:  0.9515151515151515
intercept:  30.21818181818182
std_err:  0.1087536875450082
```

图 11.5 显示了绘图结果，展示了三个不同数据文件的数据和拟合线。

**练习 11.4**

修改前面的代码，使用`Glob`库获取文件夹中的所有数据文件，运行代码，并对结果进行评注。

### 11.2.3 偏最小二乘回归

偏最小二乘（PLS）回归是一种广泛用于分析光谱数据的技术。它不是在原始数据上进行回归，而是在一组较小的不相关成分上工作，并对这些成分执行最小二乘回归。PLS 在自变量数量明显大于因变量数量的情况下尤其有用。PLS 回归主要用于化学、制药、食品和塑料行业。一个常见的应用是研究光谱测量（NIR、IR、UV）数据与样品化学成分之间的关系，这被称为*化学计量学*。

![](img/0af3630b4fb74ae50fd5239700832216_588_0.png)

**图 11.5：** 前一个示例的绘图结果，显示了三个不同数据文件的数据和拟合线。

以下是 NIRPY Research 网站，该网站有许多关于使用各种技术（如 PLS 回归）进行近红外（NIR）光谱分析的有趣文章。

`https://nirpyresearch.com/`

以下是 NIRPY Research 对应的 GitHub 站点。

`https://github.com/nevernervous78/nirpyresearch`

示例 11.8 展示了如何使用 Scikit-Learn 库对不同的 NIR 光谱数据执行 PLS 回归。它是基于 NIRPY 研究网站提供的 Python 代码修改而来的。我们将逐节展示示例代码；完整代码可在名为`Python_PLS.ipynb`的 IPython Notebook 文件中找到。

示例 11.8a 展示了如何导入所有库。

```
#示例 11.8 偏最小二乘
from sys import stdout
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from scipy.signal import savgol_filter
from sklearn.cross_decomposition import PLSRegression
from sklearn.model_selection import cross_val_predict
from sklearn.metrics import mean_squared_error, r2_score
```

以下代码段展示了如何从 NIRPY GitHub 站点获取 NIR 光谱数据并绘制数据。在本例中，我们获取奶粉光谱。请注意，不同的光谱具有不同的波长范围，因此请查看 NIRPY 网站并选择正确的范围。参见示例 11.8b。

```
data = pd.read_csv('https://raw.githubusercontent.com/nevernervous78/nirpyresearch/master/data/milk-powder.csv')
#data = pd.read_csv('https://raw.githubusercontent.com/nevernervous78/nirpyresearch/master/data/milk.csv')
#data = pd.read_csv('https://raw.githubusercontent.com/nevernervous78/nirpyresearch/master/data/plums.csv')

y = pd.DataFrame.as_matrix(data)[:,1].astype('uint8')
X = pd.DataFrame.as_matrix(data)[:,2:]
wl = np.linspace(350,2500, num=X.shape[1], endpoint=True)
# wl = np.arange(1100,2300,2) # wavelengths

import matplotlib.pyplot as plt
plt.plot(wl,X.T)
plt.ylabel('Absorption')
plt.title('NIR Spectra')
plt.figure()
plt.plot(y)
plt.title('Milk %')
plt.ylabel('Measured Values')
plt.show()
```

图 11.6 显示了相应的输出，包括奶粉光谱（上）和牛奶浓度水平（下）。

![](img/0af3630b4fb74ae50fd5239700832216_590_0.png)

图 11.6：奶粉光谱（上）和牛奶浓度水平（下）。

示例 11.8c 展示了如何计算 NIR 光谱的二阶导数以及如何绘制它们。

```
示例 11.8C：PYTHON PLS.IPYNB 程序（第 3 部分）

# 计算二阶导数
X2 = savgol_filter(X, 17, polyorder = 2,deriv=2)
# 绘制二阶导数
plt.figure(figsize=(8,4.5))
with plt.style.context(('ggplot')):
    plt.plot(X2.T)
    plt.xlabel('Wavelength (nm)')
    plt.ylabel('D2 Absorbance')
    plt.show()
```

图 11.7 显示了奶粉光谱数据二阶导数的相应绘图输出。

# 第 558 页 第三部分 ■ AI 应用

![](img/0af3630b4fb74ae50fd5239700832216_591_0.png)

图 11.7：奶粉光谱数据的二阶导数。

示例 11.8d 展示了如何对奶粉光谱数据执行偏最小二乘回归，以及如何找出给出最低均方误差（MSE）的最佳成分数。一旦找到最佳成分数，它就会绘制 PLS 回归结果。

```
示例 11.8D：PYTHON PLS.IPYNB 程序（第 4 部分）

def optimise_pls_cv(X, y, n_comp, plot_components=True):
    '''运行 PLS，包括可变数量的成分，最多到
    n_comp，
        并计算 MSE '''
        mse = []
        component = np.arange(1, n_comp)
        for i in component:
            pls = PLSRegression(n_components=i)
            # 交叉验证
            y_cv = cross_val_predict(pls, X, y, cv=10)
            mse.append(mean_squared_error(y, y_cv))
            comp = 100*(i+1)/40
            # 在同一行更新状态的技巧
            stdout.write("\r%d%% completed" % comp)
            stdout.flush()
        stdout.write("\n")
```

## 11.3 时间序列分析

时间序列数据是在一段时间内收集的测量值集合。它是我们日常生活中最常见的数据类型之一。例如，股市股价、随时间变化的传感器测量数据、全球温度和二氧化碳水平变化、季节性顾客数量和购物模式等，都属于时间序列数据。

### 11.3.1 股票价格数据

你可以从雅虎网站获取金融股票价格数据，在“历史数据”选项卡中，你可以选择数据的时间段。点击“应用”按钮以应用更改，然后点击“下载”按钮将数据下载为 CSV 文件。

`https://finance.yahoo.com/quote/GOOG/history?p=GOOG`

示例 11.9 展示了如何从雅虎或谷歌网站获取特定公司的股票价格数据，计算 20 天滚动平均值和 100 天滚动平均值，并绘制数据图。它使用`pandas_datareader`库从网站读取数据。

```
示例 11.9：STOCK1.PY 程序
#示例 11.9 从雅虎获取股票数据
from pandas_datareader import data
import matplotlib.pyplot as plt
import pandas as pd

symbol = 'MSFT'            #'AMZN','AAPL', 'GOOGL'
data_source='yahoo'        #'google'
start_date = '2016-01-01'
end_date = '2021-01-01'

df = data.DataReader(symbol, data_source, start_date, end_date)
#print(df)
close = df['Close']
#print(close)
#print(close.head(10))
#print(close.describe())
```

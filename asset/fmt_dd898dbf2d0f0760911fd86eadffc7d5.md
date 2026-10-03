
以下是程序的输出：

```
Epoch 1/10
1127/1127 - 1s - loss: 0.0050

Epoch 2/10
1127/1127 - 1s - loss: 1.4707e-04

Epoch 3/10
1127/1127 - 1s - loss: 1.4058e-04

Epoch 4/10
1127/1127 - 1s - loss: 1.2915e-04

Epoch 5/10
1127/1127 - 1s - loss: 1.2593e-04

Epoch 6/10
1127/1127 - 1s - loss: 1.1901e-04

Epoch 7/10
1127/1127 - 1s - loss: 1.2254e-04

Epoch 8/10
1127/1127 - 1s - loss: 1.2025e-04

Epoch 9/10
1127/1127 - 3s - loss: 1.1931e-04

Epoch 10/10
1127/1127 - 1s - loss: 1.0878e-04

训练集得分: 1.06 RMSE
测试集得分: 4.79 RMSE
```

图 11.12 展示了上一个示例的绘图结果。右侧 10% 的数据展示了预测数据，这是基于左侧 90% 的训练数据得出的。结果显示，预测结果与真实的股票价格数据匹配得相当合理。

![](img/0af3630b4fb74ae50fd5239700832216_601_0.png)

**图 11.12：** 上一个示例的绘图结果。

## 练习 11.7

修改前面的代码，为 LSTM 模型添加更多层，运行代码，并对结果进行评论。

## Streamlit 股票价格 Web 应用

示例 11.11 展示了一个使用 Streamlit 库构建的非常酷的股票价格 Web 应用示例。

## 示例 11.11：GOOGLE-APP.PY 程序

```python
# 示例 11.11
import yfinance as yf
import streamlit as st
from datetime import datetime
from datetime import date
import datetime as dt
import pandas as pd
import numpy as np
import altair as alt

st.write("""
# 简易股票价格应用
展示的是某公司的股票**收盘价**和***成交量***！
""")

@st.cache
def load_data():
    url = 'https://en.wikipedia.org/wiki/List_of_S%26P_500_companies'
    html = pd.read_html(url, header = 0)
    df = html[0]
    return df

@st.cache
def load_ftse100data():
    url = 'https://en.wikipedia.org/wiki/FTSE_100_Index'
    html = pd.read_html(url, header = 0)
    df = html[3]
    return df

start = date.today()-dt.timedelta(days=365)
st.sidebar.markdown("# 开始和结束日期：")
w1 = st.sidebar.date_input("开始", start, min_value=date(1970, 1, 1))
#st.write("值 1:", w1)
w2 = st.sidebar.date_input("结束", date.today(), min_value=date(1970, 1, 1))
#st.write("值 1:", w2)

tickerSymbol = 'GOOGL'
name = 'Google'
option = st.sidebar.selectbox(
    '选择股票市场：',
    ["S&P 500","FTSE 100"], index=0)
st.sidebar.write('您选择了：', option)

if option == "S&P 500":
    df = load_data()
    #print(df)
    #coms = df.groupby('EPIC')
    #coms = df['Symbol'].unique()
    #names = df['Security'].unique()
    coms = df['Symbol']
    names = df['Security']
    #print(coms)
    # 侧边栏 - 行业选择
    #selected_scoms = st.sidebar.multiselect('公司', coms , coms)
    option1 = st.sidebar.selectbox(
        '选择一家公司：',
        coms, index=0)
    #st.sidebar.write('您选择了：', option1)
    i=[i for i, j in enumerate(coms) if j == option1]
    #i = np.where(coms == option1)
    name = names[i]
    #print(i)
    #print(name)
    tickerSymbol = option1
    st.sidebar.write(option1)
elif option == "FTSE 100":
    df = load_ftse100data()
    #print(df)
    #coms = df.groupby('EPIC')
    coms = df['EPIC']
    names = df['Company']
    #print(coms)
    # 侧边栏 - 行业选择
    #selected_scoms = st.sidebar.multiselect('公司', coms , coms)
    option2 = st.sidebar.selectbox(
        '选择一家公司：',
        coms, index=0)
    #st.sidebar.write('您选择了：', option2)
    i=[i for i, j in enumerate(coms) if j == option2]
    #i = np.where(coms == option2)
    name = names[i]
    tickerSymbol = option2
    st.sidebar.write(option2)

# https://towardsdatascience.com/how-to-get-stock-data-using-python-c0de1df17e75
#定义股票代码
#tickerSymbol = 'GOOGL'
#获取该股票的数据
tickerData = yf.Ticker(tickerSymbol)
#获取该股票的历史价格
tickerDf = tickerData.history(period='1d', start=w1, end=w2)
# 开盘价        最高价        最低价        收盘价        成交量        股息
# 股票拆分
st.write(name)
st.write("""
## 收盘价
""")
if (len(tickerDf)>1):
    st.line_chart(tickerDf.Close)
    st.write("百分比变化 : " +str(int((tickerDf.Close[-1] - tickerDf.Close[0])/tickerDf.Close[0]*1000)/10.0) + "%")
else:
    st.write("数据不可用...")

st.write("""
## 成交量
""")
if (len(tickerDf)>1):
    st.line_chart(tickerDf.Volume)
else:
    st.write("数据不可用...")

toplist = []
if ( st.button("表现最佳")):
    #for i in coms:
    for i in range(len(coms)):
        tickerData = yf.Ticker(coms[i])
        #获取该股票的历史价格
        tickerDf = tickerData.history(period='1d', start=w1, end=w2)
        print(len(tickerDf))
        if (len(tickerDf)<1):
            continue
        percentChange = int((tickerDf.Close[-1] - tickerDf.Close[0])/tickerDf.Close[0]*1000)/10.0
        name = names[i]
        toplist.append([coms[i],name,percentChange])
        print(coms[i])
        print(name)
        print(percentChange )

results = sorted(toplist,key=lambda l:l[2], reverse=True)
st.write(results[0:19])
#https://docs.streamlit.io/en/stable/api.html
#chart_data = pd.DataFrame(
#    np.random.randn(50, 3),
#    columns=["a", "b", "c"])
#st.bar_chart(chart_data)

#https://discuss.streamlit.io/t/sort-the-bar-chart-in-descending-order/1037/2
#import streamlit as st
#import pandas as pd
#import altair as alt

x = [x[0] for x in results[0:19]]
print(x)
y = [x[1] for x in results[0:19]]
print(y)
z = [x[2] for x in results[0:19]]
print(z)
data = pd.DataFrame({
    'Company Symbol': x,
    'Company Name': y,
    'Percentage Change': z,
})

st.write(data)
st.write(alt.Chart(data).mark_bar().encode(
    x=alt.X('Company Symbol', sort=None),
    y='Percentage Change',
))
```

要运行该程序，只需输入以下命令：

```
streamlit run google-app.py
```

图 11.13 是上述程序的网页输出，你可以从中选择股价的起始和结束日期、标普 500 或富时 100 的股票市场指数，以及该指数的成分股。

![](img/0af3630b4fb74ae50fd5239700832216_606_0.png)

**图 11.13：** Streamlit 股价网页应用示例的网页输出。

**练习 11.8**

修改前面的代码，使其能够显示所选公司的最高和最低股价，运行代码，并对结果进行评论。

## 11.3.4 季节性趋势分析

使用 LOESS 的季节性趋势分解，或称 STL，是一种通用且稳健的数学算法，用于分解时间序列。STL 由 Cleveland、McRae 和 Terpenning 于 1990 年开发。STL 可以将时间序列分解为三个组成部分：趋势、季节性和残差。STL 使用局部估计散点图平滑（LOESS）来提取这三个组成部分的平滑估计。STL 有三个关键输入参数。

- **季节性（Season）：** 季节性平滑器的长度。必须是奇数。
- **趋势（Trend）：** 趋势平滑器的长度，通常是季节性长度的 150% 左右。必须是奇数且大于季节性长度。
- **低通滤波（Low_pass）：** 低通估计窗口的长度，通常是最小的、大于数据周期性的奇数。

使用 STL 最简单的方法是通过 Statsmodels 库，正如我们在第 3 章中看到的。你需要先安装它。

```
pip install statsmodels
```

示例 11.12 展示了一个简单的例子，说明如何使用 STL 将全球 CO2 年度数据分解为趋势和季节性。在此代码中，它首先从美国国家海洋和大气管理局地球系统研究实验室（NOAA ESRL）网站检索全球 CO2 数据，格式为 CSV 文件。然后使用 STL 将其分解为趋势、季节性和残差分量。最后，它还展示了如何使用 ARIMA 模型预测未来 24 个月的数据。

### 示例 11.12：STL1.PY 程序

```python
import pandas as pd

#全球CO2数据
df = pd.read_csv('https://www.esrl.noaa.gov/gmd/webdata/ccgg/trends/co2/co2_mm_gl.csv', comment='#')
print(df.head())

dl = df['average'].values.tolist()
df = pd.Series(dl, index=pd.date_range('1-1-1980', periods=len(df), freq='M'), name = 'CO2')
print(df.head())
df.describe()

from statsmodels.tsa.seasonal import STL
stl = STL(df)
res = stl.fit()
fig = res.plot()
fig.show()

#预测 ============================================================
from statsmodels.tsa.forecasting.stl import STLForecast
from statsmodels.tsa.arima.model import ARIMA
import matplotlib.pyplot as plt

data = df
stlf = STLForecast(data , ARIMA, model_kwargs={"order": (2, 1, 0)})
res = stlf.fit()
forecast = res.forecast(24)

plt.figure()
plt.plot(data)
plt.plot(forecast)
plt.show()
```

以下是程序的文本输出。它首先显示了自 1980 年 1 月以来全球 CO₂ 数据的前五行。然后显示了用于 STL 分析的数据序列的前五行。

```
   year  month  decimal  average  trend
0  1980      1  1980.042  338.56  337.93
1  1980      2  1980.125  339.27  338.22
2  1980      3  1980.208  339.60  338.25
3  1980      4  1980.292  340.00  338.38
4  1980      5  1980.375  340.43  338.91

1980-01-31  338.56
1980-02-29  339.27
1980-03-31  339.60
1980-04-30  340.00
1980-05-31  340.43
```

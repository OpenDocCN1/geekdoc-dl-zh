
# 导入库

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
```

# 导入训练集

```python
data_train = pd.read_csv('training_data.csv')
training_set = dataset_train.iloc[:,1:2].values
```

# 特征缩放（MinMax）用于数据归一化

归一化函数使数据范围变为 0-1。

```python
from sklearn.preprocessing import MinMaxScaler
sc = MinMaxScaler(feature_range = (0,1))
training_set_scaled = sc.fit_transform(training_set)
```

## 步骤 2：将数据转换为包含时间步的正确结构

```python
# 这里我们创建包含 60 个时间步和 1 个输出的数据结构
# 注意：防止过拟合
X_train = []
y_train = []
for i in range(60,1258):
    X_train.append(training_set_scaled[i-60:i,0])
    y_train.append(training_set_scaled[i,0])
X_train, y_train = np.array(X_train), np.array(y_train)
X_train = np.reshape(X_train, (X_train.shape[0],X_train.shape[1],1)) # 行数、时间步数、指标数
```

## 步骤 3：循环神经网络设置

```python
# 开始构建 RNN
from keras.models import Sequential
from keras.layers import Dense
from keras.layers import LSTM
from keras.layers import Dropout

# 初始化 RNN
regressor = Sequential()

# 添加第一个长短期记忆单元（LSTM）层及 dropout 正则化
regressor.add(LSTM(units = 50, return_sequences = True, input_shape = (X_train.shape[1],1)))
regressor.add(Dropout(0.2))

# 添加第二个长短期记忆单元（LSTM）层及 dropout 正则化
regressor.add(LSTM(units = 50, return_sequences = True))
regressor.add(Dropout(0.2))

# 添加第三个长短期记忆单元（LSTM）层及 dropout 正则化
regressor.add(LSTM(units = 50, return_sequences = True))
regressor.add(Dropout(0.2))

# 添加第四个长短期记忆单元（LSTM）层及 dropout 正则化
regressor.add(LSTM(units = 50))
regressor.add(Dropout(0.2))

# 添加输出层
regressor.add(Dense(units = 1))
```

## 步骤 4：预测

```python
# 导入测试集
data_test = pd.read_csv('training_data.csv')
real_price = dataset_test.iloc[:,1:2].values

# 将测试数据添加到预测中
dataset_total = pd.concat((dataset_train['value'], dataset_test['value']),axis = 0)
inputs = dataset_total[len(dataset_total)-len(dataset_test) -60:].values
inputs = inputs.reshape(-1,1)
inputs = sc.transform(inputs)

X_test = []
for i in range(60,80):
    X_test.append(inputs[i-60:i,0])
    #y_train.append(training_set_scaled[i,0])
X_test = np.array(X_test)
X_test = np.reshape(X_test, (X_test.shape[0],X_test.shape[1],1))

predicted_price = regressor.predict(X_test)
predicted_price = sc.inverse_transform(predicted_price)
```

## 步骤 5：在 Matplotlib 中绘制数据

```python
plt.plot(real_price, color = 'green', label = 'Actual Data')
plt.plot(predicted_price, color = 'blue', label = 'Predicted Value')
plt.title('Stock Price Prediction')
plt.xlabel('Time-->')
plt.ylabel('$ Amount -->')
plt.legend()
plt.show()
```

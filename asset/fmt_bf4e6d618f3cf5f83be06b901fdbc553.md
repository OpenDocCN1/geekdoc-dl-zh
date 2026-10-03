
# Import and load dataset

```
df = pd.read_csv('/content/weather.csv')
df
```

# Drop non-numerical columns

```
df = df.drop(df.columns[[5, 7, 8, 19]], axis = 1)
```

# Define X and y

```
y = df['RainTomorrow']
X = df.drop('RainTomorrow', axis=1)
```

# Drop NaN from X

```
X = X.dropna()
```

# Convert X to np.array

```
X = np.array(X)
```

# Define Normalize function

```
X_normalized = preprocessing.normalize(X)
```

# Reconvert to pandas DataFrame

```
X_normalized = pd.DataFrame(X_normalized)
```

# Rename columns

```
X_normalized.columns = ['MinTemp', 'MaxTemp', 'Rainfall', 
         'Evaporation', 'Sunshine', 'WindGustSpeed', 'WindSpeed9am', 
         'WindSpeed3pm', 'Humidity9am', 'Humidity3pm','Pressure9am', 
         'Pressure3pm', 'Cloud9am', 'Cloud3pm', 'Temp9am', 
         'Temp3pm', 'RISK_MM']
```

# Add y

```
X_normalized['RainTomorrow'] = y
```

现在，让我们检查一下我们的转变的效果:

```
# Scatter plot before transformation:
sns.lmplot(data= df, x="MinTemp", y='MaxTemp', fit_reg=False, hue='RainTomorrow')
# Plotting both distibutions before transformation:
fig = sns.kdeplot(df['MinTemp'], shade=True, color="r")
fig = sns.kdeplot(df['MaxTemp'], shade=True, color="b")
plt.show()
# Scatter plot after transformation:
sns.lmplot(data= X_normalized, x="MinTemp", y='MaxTemp', fit_reg=False, hue='RainTomorrow')
# Plotting both distibutions after transformation:
fig = sns.kdeplot(X_normalized['MinTemp'], shade=True, color="r")
fig = sns.kdeplot(X_normalized['MaxTemp'], shade=True, color="b")
plt.show()
```

![](img/5261da666dd27f6d9c23a0e84e455ff3.png)

该图像在左侧显示转换前的数据，在右侧显示转换后的数据。请注意，只有数据缩放受到影响，而不影响变量如何影响结果`RainTomorrow`或变量如何分布，以及保持不同的均值。

## 7. 编码分类特征

有时，将分类特征转换为整数会很有用。

### a) 顺序编码器

序数编码器的工作原理是将序数分类特征转换成整数。例如，我们可以将“空”、“中”和“满”转换为 0、1 和 2。顺序编码器假定值有一个顺序。

```
# Import and load data:
df = pd.read_csv('/content/weather.csv')
df
```

这一次，我们将需要丢弃数字数据，并维护类别特征。我们将检查数据类型和需要删除的变量。

```
# Check data types:
df.dtypes
# Drop numerical features:
df = df.drop(['MaxTemp', 'Rainfall', 'Evaporation', 'Sunshine', 
              'WindGustSpeed', 'WindSpeed9am', 'WindSpeed3pm',
              'Humidity9am', 'Humidity3pm', 'Pressure9am', 
              'Pressure3pm', 'Cloud9am', 'Cloud3pm', 'Temp9am', 
              'Temp3pm', 'RISK_MM'], axis =1)
# Define X and y:
y = df['MinTemp']
X = df.drop('MinTemp', axis=1)
# Check X:
X
```

![](img/e4141d752ae3af92d713799f1b8fdf07.png)

可以看到`X`只包含分类变量。我们可以进一步探索这些变量:

```
# Count the number of different categories in each feature:
print("WindGustDir:\n", X["WindGustDir"].value_counts())
print("\nWindDir9am:\n", X["WindDir9am"].value_counts())
print("\nWindDir3pm:\n", X["WindDir3pm"].value_counts())
print("\nRainToday:\n", X["RainToday"].value_counts())
print("\nRainTomorrow:\n", X["RainTomorrow"].value_counts())
# Visualize data:
X['WindGustDir'].value_counts().plot(kind='bar')
X['WindDir9am'].value_counts().plot(kind='bar')
X['WindDir3pm'].value_counts().plot(kind='bar')
X['RainToday'].value_counts().plot(kind='bar')
X['RainTomorrow'].value_counts().plot(kind='bar')
```

![](img/a0d80e9ce265a03f24213a1a73be23a1.png)

下一段代码将实现序号编码器转换:

```
# Transform X in np.array:
X = np.array(X)
# Define Ordinal Encoder function:
enc = preprocessing.OrdinalEncoder()
enc.fit(X)
# Transform X:
X_enc = pd.DataFrame(X_enc)
# Rename columns:
X_enc.columns = ['WindGustDir', 'WindDir9am', 'WindDir3pm', 
                 'RainToday', 'RainTomorrow']
# Check X:
X_enc
```

![](img/d7bb460482499643e6720921bb52b895.png)

我们的数据框现在只有数字要素。现在我们可以根据不同的需要使用数值变量。例如，现在我们可以执行相关性测试或绘制散点图。

```
# Add y to data frame:
X_enc['MinTemp'] = y
# Drawn a heatmap with correlations (impossible to do with categorical features):
corr_matrix=X_enc.corr()
mask = np.zeros_like(corr_matrix)
mask[np.triu_indices_from(mask)] = True
sns.heatmap(corr_matrix, mask=mask, square=True)
```

![](img/2e891c5174a6cc901fe3647913562e65.png)

```
# Build pair-plot:
sns.pairplot(X_enc_sns, hue="RainTomorrow", height=2.5)
```

![](img/d7278873b1bc7d8a4ce64585e5ab5642.png)

### b) 一个热编码器

One Hot 编码器功能将所有名义类别转换为二进制类别(虚拟变量)。这样，函数将在原始变量中创建任何可用的特性。所有新要素都将被编码为 0，只有一个除外，它将被编码为 1 并表示原始变量值。

例如:

如果我们有**5 个主题**和**4 个位置**，我们可以使用名义特征:

```
[Louis, New York]
[Maria, London]
[Peter, New York]
[Ann, Hong Kong]
[John, Tokyo]
```

- 路易斯、玛丽亚、彼得、安、约翰(5 类)
- 伦敦、纽约、香港、东京(4 个类别)

编码这些变量的另一种方法是:

```
[1 #Louis, 0 #Maria, 0 #Peter, 0 #Ann, 0 #John, 0 #London, 1 #New York, 0 #Hong Kong, 0 #Tokyo]
```

- 请注意，对于路易斯和纽约，我们只有“1”

```
[0, 1, 0, 0, 0, 1, 0, 0, 0]
```

- 1 辆开往玛丽亚和伦敦

```
[0, 0, 1, 0, 0, 0, 1, 0, 0]
```

- 1 为彼得和纽约

```
[0, 0, 0, 1, 0, 0, 0, 1, 0]
```

- 1 用于安和香港

```
[0, 0, 0, 0, 1, 0, 0, 0, 1]
```

- 1 用于约翰和东京

在我们的示例中，生成的数据框架将比原始数据大得多，列数与每个要素中的不同类别一样多。

```
# Import and load data:
df = pd.read_csv('/content/weather.csv')
df
# Drop numerical features:
df = df.drop(['MaxTemp', 'Rainfall', 'Evaporation', 'Sunshine', 
              'WindGustSpeed', 'WindSpeed9am', 'WindSpeed3pm',  
              'Humidity9am', 'Humidity3pm', 'Pressure9am', 
              'Pressure3pm', 'Cloud9am', 'Cloud3pm', 'Temp9am', 
              'Temp3pm','RISK_MM'], axis =1)
# Define X and y:
y = df['MinTemp']
X = df.drop('MinTemp', axis=1)
# Convert X to np.array:
X = np.array(X)
# Define OneHotEncoder function:
hotenc = preprocessing.OneHotEncoder()
hotenc.fit(X)
# Transform X:
X_hotenc = hotenc.transform(X).toarray()
```

我们可以检查编码了哪些名词类别:

```
# Print encoded categories:
print(hotenc.categories_)
```

![](img/bb12664d131c08d4351b92741e3a916b.png)

现在，我们可以对新的编码数据进行一些分析:

```
# Convert data to pandas DataFrame:
X_hotenc = pd.DataFrame(X_hotenc)
X_hotenc
```

这一次我们不会重命名列，因为列的数量比以前大得多:

![](img/95ba31cca2b69a3fe229eb81705cbbc5.png)

有了这些数据，我们可以对单个类别进行分析，例如，我们可以将一个风向与所有其他类别的最低温度进行比较:

```
# Add y:
X_hotenc['MinTemp'] = y
# Build Box-Plot:
sns.boxplot( x=df[1], y=df["MinTemp"] )
```

![](img/e16b38afcd9b84c4a8a50b973884bf8c.png)

### 结论

数据预处理是数据科学中的一个重要步骤，特别是如果我们的模型需要某种类型的数据(如果我们正在进行无监督的机器学习)，或者简单地说，如果我们需要以不同的方式可视化我们的数据。

感谢您的阅读！如果你有建议要添加到这个列表中，请告诉我，不要忘记订阅以接收关于我未来出版物的通知。

如果:你喜欢这篇文章，别忘了关注我，这样你就能收到所有关于新出版物的更新。

如果你想了解更多，你可以通过[我的推荐链接](https://cdanielaam.medium.com/membership)订阅媒体会员。它不会花你更多的钱，但会支付我一杯咖啡。

Else:谢谢！

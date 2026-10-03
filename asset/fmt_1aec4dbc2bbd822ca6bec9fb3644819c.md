
```python
emp_data['min_sal'] = pd.to_numeric(emp_data['min_sal'], errors='coerce')
emp_data['min_sal'] = emp_data['min_sal'].replace(np.nan, emp_data['min_sal'].mean())

emp_data['max_sal'] = emp_data['Salary Estimate'].str.split(',').str[0].str.replace('(Glassdoor est.)','')
emp_data['max_sal'] = emp_data['max_sal'].str.replace('(Glassdoor est.)','').str.split('-').str[0].str.replace('$','')
emp_data['max_sal'] = emp_data['max_sal'].str.replace('K','')
emp_data['max_sal'] = emp_data['max_sal'].str.replace('Employer Provided Salary:','')
emp_data['max_sal'] = pd.to_numeric(emp_data['max_sal'], errors='coerce')
emp_data['max_sal'] = emp_data['max_sal'].replace(np.nan, emp_data['min_sal'].mean())

emp_data['avg.salary'] = (emp_data['min_sal'] + emp_data['max_sal']) / 2
```

现在文本都已清理完毕，让我们创建虚拟变量来表示我们的分类数据列。

```python
processed_data = emp_data[['Rating',
       'Company Name', 'Size',
       'Type of ownership','Sector', 'Revenue',
       'JobTitles', 'Job Seniority', 'python_job',
       'excel_job', 'r studio_job',
       'spark_job', 'aws_job', 'HQ', 'location spots',
       'competitor company', 'Ownership','avg.salary']]
processed_data = pd.get_dummies(data = processed_data,
       columns = ['Company Name', 'Size', 'Type of ownership', 'Sector',
       'Revenue', 'JobTitles', 'Job Seniority','HQ', 'location spots',
       'competitor company', 'Ownership'])
processed_data.head()
```

| | Rating | python_job | excel_job | r studio_job | spark_job | aws_job |
|---|---|---|---|---|---|---|
| 0 | 3.8 | 1 | 1 | 0 | 0 | 0 |
| 1 | 3.4 | 1 | 0 | 0 | 0 | 0 |
| 2 | 4.8 | 1 | 1 | 0 | 1 | 0 |
| 3 | 3.8 | 1 | 0 | 0 | 0 | 0 |
| 4 | 2.9 | 1 | 1 | 0 | 0 | 0 |

```
avg.salary  Company Name_1-800-FLOWERS.COM, Inc.  Company Name_19041abs
0         53.0                                  0                    0
1         63.0                                  0                    0
2         80.0                                  0                    0
3         56.0                                  0                    0
4         86.0                                  0                    0
```

```
Company Name_23andMe  ...  competitor company_World Wide Technology
0                    0 ...                                          0
1                    0 ...                                          0
2                    0 ...                                          0
3                    0 ...                                          0
4                    0 ...                                          0
```

```
competitor company_YOOX NET-A-PORTER GROUP  competitor company_Zocdoc
0                                          0                        0
1                                          0                        0
2                                          0                        0
3                                          0                        0
4                                          0                        0
```

```
competitor company_bluebird bio  competitor company_eClinicalWorks
0                              0                                0
1                              0                                0
2                              0                                0
3                              0                                0
4                              0                                0
```

```
competitor company_no competitors  Ownership_ Private  Ownership_ Public
0                                1                  1                  0
1                                1                  0                  0
2                                1                  1                  0
3                                0                  0                  0
4                                0                  1                  0
```

```
Ownership_1  Ownership_others
0           0                0
1           0                1
2           0                0
3           0                1
4           0                0
```

[5 rows x 758 columns]

我们将应用最小-最大缩放器将所有特征缩放到0到1之间，这样所有特征在数量级上权重相等，不会因极端数字而扭曲数据。

```python
ms = MinMaxScaler()
scaled_data = processed_data.copy()
scaled_data[['Rating', 'avg.salary']] = ms.fit_transform(processed_data[['Rating', 'avg.salary']])

X = scaled_data.drop(columns= 'avg.salary').values
y = scaled_data["avg.salary"].values
```

现在我们已经完成了数据处理，接下来将数据拆分并训练我们的模型。

```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=0)
# 创建随机森林回归模型
model = RandomForestRegressor(n_estimators=100, criterion='mse', random_state=0)
# 将数据集拟合到模型
model.fit(X_train, y_train)

min_avg_salary = processed_data["avg.salary"].min()
max_avg_salary = processed_data["avg.salary"].max()

train_error = mean_absolute_error(y_train, model.predict(X_train))
train_error = (train_error * (max_avg_salary - min_avg_salary) * 1000)
print("Average training error: ${0}".format(round(train_error, 2)))
test_error = mean_absolute_error(y_test, model.predict(X_test))
test_error = test_error * (max_avg_salary - min_avg_salary) * 1000
print("Average test error: ${0}".format(round(test_error, 2)))
```

```
Average training error: $3799.53
Average test error: $9666.36
```

现在我们有了一个模型，其年薪估算误差约为9700美元。通过更多数据以及从职位描述和头衔中提取更细粒度的特征，可以进一步改进该模型。

### 9.3.2 招聘

招聘中最具挑战性的环节之一是从大量申请中筛选候选人。这个过程非常耗时且繁琐。一名普通招聘人员大约需要花费15小时才能确定合适的候选人[6]。数字时代求职的便捷性加剧了这个问题。由于通过简单的网络搜索就能轻松找到成千上万个工作岗位，申请数量持续显著增加。在人力相同的情况下，人力资源人员必须更高效地筛选简历。这正是人工智能在招聘流程中可以大放异彩的地方，因为它可以帮助自动化处理并筛选大量简历，提供候选人适用性的排名。此外，通过这个初步筛选过程，可以减少无意识的人为偏见。在这个例子中，我们将开发一个简单的AI算法来演示它如何在招聘流程中应用[9]。

我们将使用来自此链接[8]提供的数据：

`https://www.kaggle.com/datasets/rafunlearnhub/recruitment-data`

该数据集包含招聘过程中各种候选人的特征。结果标签在`Recruitment_Status`列下，表示候选人最终是否被录用。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn import tree
from imblearn.over_sampling import SMOTE
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, confusion_matrix
```

我们将导入数据并快速查看一下。

```python
df = pd.read_csv('Human_Resources/recruitment_decision_tree.csv')
df.head()
```

| Serial_no | Gender | Python_exp | Experience_Years | Education | Internship | Score | Salary * 10E4 | Offer_History | Location | Recruitment_Status |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | Male | Yes | 0.0 | Graduate | No | 5139 | 0.0 | 1.0 | Urban | Y |
| 1 | 2 | Male | No | 1.0 | Graduate | No | 4583 | 128.0 | 1.0 | Rural | N |
| 2 | 3 | Male | No | 0.0 | Graduate | Yes | 3000 | 66.0 | 1.0 | Urban | Y |
| 3 | 4 | Male | No | 0.0 | Not Graduate | No | 2583 | 120.0 | 1.0 | Urban | Y |
| 4 | 5 | Male | Yes | 0.0 | Graduate | No | 6000 | 141.0 | 1.0 | Urban | Y |

好的，我们的数据包含各种分类变量和布尔变量。让我们将它们映射为数字。

```python
sex_map = {'Male':1, 'Female':0}
df['Gender'] = df['Gender'].map(sex_map)

pyth_map = {'Yes':1, 'No':0}
df['Python_exp'] = df['Python_exp'].map(pyth_map)

edu_map = {'Graduate':1, 'Not Graduate':0}
df['Education'] = df['Education'].map(edu_map)

intern_map = {'Yes':1, 'No':0}
df['Internship'] = df['Internship'].map(intern_map)

locat_map = {'Urban':3, 'Semiurban':2, 'Rural':1}
df['Location'] = df['Location'].map(locat_map)

status_map = {'Y':1, 'N':0}
df['Recruitment_Status'] = df['Recruitment_Status'].map(status_map)

df = df.drop('Serial_no', axis=1)
df.head()
```

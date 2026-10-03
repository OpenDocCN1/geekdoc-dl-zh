
将属性变量二进制化为 4 个新的 0 和 1 变量…

例如，`属性`变量有 4 个子变量或代码: - { `A121` ，…， `A124` }。通过应用二进制化，`属性`被 4 个新变量取代{ `A121` 、 `A122` 、 `A123` 、 `A124` }，这些变量现在成为我们数据集中的不同变量，默认情况下包含 0，并且仅在`属性`变量中各自之前占据的位置包含 1……参见 [链接](https://deepai.org/machine-learning-glossary-and-terms/binarization)

```
# Let's binarize categorical variables and save in a new dataframe.
loan_df_dummies = pd.get_dummies(loan_df)
# we use the pd.get_dummies func to binarize variables.
```

好了，让我们从二值化数据框中选择理想的分类变量。记住我们想要满足这个条件的变量:- ( `默认< =0.4 |默认> =0.6`)。

```
# First we make a list of all categorical columns.
categorical_cols = loan_df.select_dtypes(['object']).columns
# Next we define a simple method to sort out the features to delete
def delete_categorical_feature(categorical_cols):
    """ This method takes a list of categorical columns,and returns a list of feature attributes to delete based on set threshold """
    delete_list = []
    for x in categorical_cols:
        default_df = loan_df.groupby(x)['Default_On_Payment'].value_counts(normalize=True).to_frame()[1::2]
        delete_feature = default_df[(default_df.Default_On_Payment >= 0.4) & (default_df.Default_On_Payment <= 0.6)]
        delete = [delete_feature.index[i][0] for i in range(len(delete_feature))]
        for i in range(len(delete)):
            delete[i] = x + '_' + delete[i]
        delete_list += delete
    return delete_list
# Next, we call the method with the list of categorical columns
delete_list = delete_categorical_feature(categorical_cols)
# Finally, let's see the columns to be deleted.
print('Total cols to be deleted-', len(delete_list))
print(delete_list)
>>
Total cols to be deleted- 11
['Marital_Status_Gender_A91',
 'Housing_A153',
 'Property_A124',
 'Present_Employment_Years_A72',
 'Status_Checking_Acc_A11',
 'Credit_History_A31',
 'Credit_Purpose_A410',
 'Credit_Purpose_A46',
 'Other_Debtors_Guarantors_A102',
 'Other_Inst_Plans_A141',
 'Other_Inst_Plans_A142']
```

既然我们已经确定了不合格的变量，让我们排除它们…

```
loan_df_dummies = loan_df_dummies.drop(delete_list, axis=1)
loan_df_dummies.shape
>>
(5000, 53)
```

> 我们的二值化数据框现在有 53 列，包括目标变量，从 23 列增加到 53 列。这是由于来自二进制化的附加变量。

**检查数值变量:**

我们来看看原始数据集的数值特征， `loan_df`。

```
# first let's make a list of numerical columns
numerical_columns = loan_df.select_dtypes(['number']).columns
# Next, let's see the list
print(numerical_columns)
>>
Index(['Customer_ID', 'Age', 'Dependents', 'Current_Address_Yrs',
       'Credit_Amount', 'Duration_in_Months', 'Inst_Rate_Income',
       'Num_Curr_Credits', 'Default_On_Payment', 'Count'],
      dtype='object')
```

让我们看看数字特征的历史图

```
loan_df[numerical_columns].hist(figsize=(16,12))
plt.suptitle('Histogram of Numerical Features', fontsize=18, y=0.95)
plt.show()
```

![](img/36a25cdf60cfcccb875138d730d2aa8e.png)

数字特征的直方图。

`Customer_ID`和`Count`变量不会给我们的模型添加任何值，它们只是帮助索引每个客户，应该被删除。

`年龄`特征具有大量 36 岁以下的年轻人，较少的老年人导致直方图向右倾斜。而`信用_金额`列显示大多数信用低于 2500 美元，一些高达约 5000 美元

其余的变量，如`客户年龄`、`家属人数`、`信贷金额`等，在训练我们的模型时都很重要。

但是让我们来看看数字特征的相关数据

```
corr_data = loan_df[numerical_columns].corr()
plt.figure(figsize=(12, 8))
sns.set_style('ticks')
sns.heatmap(corr_data, annot=True)
plt.show()
```

![](img/980caed1e743ba38ae3d93a10a5f0507.png)

数字特征的相关矩阵

目标变量( `Default_On_Payment`) 与任何特性都没有实质性的相关性。`信用_金额`和`持续_月数`是与0.62 最相关的特征。

那么这些显著的低相关性数字告诉了我们什么呢？嗯……首先，我们的独立变量相对不同，我们的数据集被认为没有多重共线性问题。

特征与目标不相关的事实对于`线性回归模型`来说是一个问题，对于`逻辑回归(LR)` 来说也可能是一个问题，但是通过一些微调，`逻辑回归`模型可能会做得很好。

很明显，这是一个`二元分类`问题，不是线性回归。

好的，让我们从二进制数据帧中去掉不需要的变量。

```
loan_df_dummies.drop(['Count', 'Customer_ID'], axis=1, inplace=True)
# Next let's send the target variable to the extreme right position
temp = loan_df_dummies.Default_On_Payment
loan_df_dummies = loan_df_dummies.drop('Default_On_Payment', axis=1)
loan_df_dummies['Default_On_Payment'] = temp
# next let's inspect few rows of our binarized data frame
loan_df_dummies.head()
```

![](img/19a29f681dcfbab8642a0d9d3e660a64.png)

一切都好……让我们进入下一个紧迫的问题。

**我们的数据集有多均衡？**

> 我们的课堂观察分布不均匀吗？如果数据有偏差…模型可能有偏差。

让我们检查数据集中违约者与非违约者的比率。

```
loan_df.Default_On_Payment.value_counts(normalize=True)
>>
0    0.701
1    0.299
```

数据集中 70%的信用客户没有违约，只有 30%违约…

> 不平衡数据集是指类元素排列不均匀或不公平的数据集。

```
plt.figure(figsize=(8, 8))
x = loan_df_dummies.Default_On_Payment.replace(to_replace=[0, 1], value=['Non-Defaulters','Defaulters'])
sns.countplot(x)
plt.title('Count of Defaulters and Non-Defaulters')
plt.show()
```

![](img/20b461077322c3e0e526b9defd724906.png)

显示不平衡等级分布的计数图

**平衡数据集:**

不平衡的数据集使得模型对于优势类具有高识别率 ( `灵敏度` ) 。在不平衡的数据集中，模型的`F1`分数可能不可靠。 [链接](https://sebastianraschka.com/faq/docs/computing-the-f1-score.html)

让我们继续使用 SMOTE (合成少数过采样 [技术](https://imbalanced-learn.readthedocs.io/en/stable/generated/imblearn.over_sampling.SMOTE.html) ) 来平衡数据集。注意其他技术也可用于处理不平衡数据。详见本 [丰富文章](https://towardsdatascience.com/handling-imbalanced-datasets-in-machine-learning-7a0e84220f28) 。

`SMOTE`将通过综合创建少数类的更多观察值来平衡数据集，以等同于优势类。在这种情况下，将创建额外的 2，000 个观察值并添加到 defaulters 类，这样每个类就有 3，500 个观察值，总共有 7，000 个观察值。

```
from imblearn.over_sampling import SMOTE
sm = SMOTE(sampling_strategy='minority', random_state=19, k_neighbors=5)
over_sampled_features, over_sampled_target = sm.fit_resample(loan_df_dummies.drop('Default_On_Payment', axis=1), loan_df_dummies.Default_On_Payment)
```

让我们看看新的重采样数据集

```
plt.figure(figsize=(8, 8))
yy = pd.Series(over_sampled_target).replace(to_replace=[0, 1], value=['Non-Defaulters','Defaulters'])
sns.countplot(yy)
plt.title('Count of Defaulters and Non-Defaulters')
plt.show()
```

![](img/c2c7cec6ccdd973ec74a8ba0faa80aad.png)

违约者和非违约者的平衡数据。

在过采样练习之后，让我们适当地重新排列我们的数据集。

```
# First we concat the features and target back into one data frame
over_sampled_features = pd.DataFrame(over_sampled_features)
over_sampled_features['x'] = over_sampled_target
resampled_data = over_sampled_features
resampled_data.head(2)
# Next, let's add the column headers
resampled_data.columns = loan_df_dummies.columns
```

好了，下一步是`规范化`我们的数据集。

**特征归一化:**

这个过程确保我们的模型不会受到任何特定特性的过度影响，因为它将所有特性限制在特定的值范围内。

我们将使用`最小-最大`归一化器。

> 也就是说，对于每个特征，我们从所有值中减去最小值，然后除以值的范围。最小-最大确保所有特征值都在 0 和 1 之间。

让我们在一行代码中使用 python `apply`和`lambda`函数来应用`min-max`规格化器。

```
# We apply min-max to all relevant features excluding the target feature.
resampled_data.iloc[:,:-1] = resampled_data.iloc[:,:-1].apply(lambda x: (x - min(x)) / (max(x) - min(x)))
```

让我们再看看我们的数据集，只是为了确保它都是好的…

```
resampled_data.head()
>>
```

![](img/e5f403fd8391b68aabd81a1132546973.png)

好的，一切都检查过了…

**特征分割:**

作为构建模型之前的最后一步，让我们将数据分成训练集、验证集和测试集，并为每个子集添加标签。我们用训练集训练，用验证集验证每个模型的性能，只有当我们对模型满意时，我们才接近测试集。

我们把数据按照 70%和 30%的比例拆分成训练和测试。

```
from sklearn.model_selection import train_test_split
X = resampled_data.iloc[:,:-1]
Y = resampled_data.Default_On_Payment
x_train, x_test, y_train, y_test = train_test_split(X, Y, test_size = 0.3, stratify=Y)
```

现在让我们通过将测试集分成两半来定义验证集…

```
X = x_test
Y = y_test
x_val, x_test, y_val, y_test = train_test_split(X, Y, test_size = 0.5, stratify=Y)
```

因此，我们有一个包含 70%数据的训练集，以及各包含 15%数据的验证和测试集。总计= `100%`。

让我们看看我们分叉的形状…

```
print('x_train shape is:', x_train.shape)
print('y_train shape is:', y_train.shape)
print('x_val shape is:', x_val.shape)
print('y_val shape is:', y_val.shape)
print('x_test shape is:', x_test.shape)
print('y_test shape is:', y_test.shape)
>>
x_train shape is: (4907, 50)
y_train shape is: (4907,)
x_val shape is: (1051, 50)
y_val shape is: (1051,)
x_test shape is: (1052, 50)
y_test shape is: (1052,)
```

所有统一的形状和正确的尺寸…让我们开始建模。

# 第 4 部分:建模和评估

模型和超参数优化的选择与现有`现金`工具*(组合算法选择和超参数优化)*的参数一样多种多样。

> 一些常见的现金工具包括 GridSearchCV、RandomizedSearchCV、auto-sklearn(SMAC:基于序列模型的算法配置)、Hyperopt、TPOT 和 LALE

![](img/1f08ca2d7649c2dcc2c0f9416394a37a.png)

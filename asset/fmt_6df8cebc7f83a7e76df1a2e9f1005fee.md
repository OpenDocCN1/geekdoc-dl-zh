
输出的第一行显示`evaluate()`方法实际上将三批数据通过了训练好的模型。这是因为我们的测试数据集有`n = 12,000`个实例。深度学习专家通常称这个过程为“推理”，它在概念上与我们之前在回归或分类模型上使用`predict()`方法是相同的。得到的损失和准确率值是在这三批数据上取平均值。输出的最后一行只是重申了我们从诊断输出中已经看到的内容。

推理结果：最终模型准确率为95.8%。由于这与训练过程中的最终验证准确率相符，我们确信模型已得到适当训练，没有过拟合，并且能够在未来对手写数字进行良好预测。

至此，本章的深度学习示例结束。我们演示的三个模型都被称为“前馈”模型，因为数据仅在一个方向上传输。我们训练和测试的模型也使用了一种简单的输入数据形式，即包含一个或多个`X`值的列表，这些值以一维向量的形式呈现给模型。存在更复杂的深度学习架构，可以处理多维数组的`X`值，例如全彩数字照片。一种称为“卷积神经网络”的模型可以检查这些数组的小区域，寻找相邻数据点之间出现的模式。另一种称为“循环”模型的模型可以设置为处理数据序列，例如文本或音频。最后，“Transformer”模型使用深度嵌套层和丰富的交叉连接来检测数据中复杂的相互依赖性和关联性。这些`Transformer`模型是机器翻译和生成式人工智能等应用的基础。

## 案例研究：在航空公司调查中使用深度学习

让我们将深度学习方法应用于我们的案例研究数据。我们将使用数据来预测谁是贬损者。我们使用与之前相同的步骤读取数据，然后将分类变量转换为虚拟编码。

```python
survey['Detractor'] = \
    survey['Detractor'].replace({True: 1, False: 0})

features = ['Shopping.Amount.at.Airport', 'Age',
            'Price.Sensitivity', 'Airline.Status',
            'Type.of.Travel', 'Gender', 'Class']

dummy_df = pd.get_dummies(survey[features], sparse=False, \
                          drop_first=True)

dummy_df.columns
```

```
Index(['Shopping.Amount.at.Airport', 'Age', 'Price.Sensitivity',
       'Airline.Status_Gold', 'Airline.Status_Platinum',
       'Airline.Status_Silver', 'Type.of.Travel_Mileage tickets',
       'Type.of.Travel_Personal Travel', 'Gender_Male', 'Class_Eco',
       'Class_Eco Plus'], dtype='object')
```

我们已准备好使用深度学习，代码将与本章前面使用的示例类似。我们可以留出20%的数据用于交叉验证，其余用于训练：

```python
from sklearn.model_selection import train_test_split

X = dummy_df
y = survey.Detractor

X_train, X_test, y_train, y_test = \
            train_test_split(X, y, test_size=0.25, random_state=11)

X_train.shape, X_test.shape, y_train.shape, y_test.shape
```

```
((66072, 11), (22024, 11), (66072,), (22024,))
```

这里的输出显示我们有11个预测列。训练数据中有`n = 66072`个实例，测试数据中有`n = 22024`个实例。我们现在可以设置一个简单的神经网络模型：

```python
inp_size = X_train.shape[1]

survey_model = tf.keras.models.Sequential()
survey_model.add(tf.keras.layers.Dense(input_shape=[inp_size],\
                units=33, activation='relu'))
survey_model.add(tf.keras.layers.Dropout(rate=0.2))
survey_model.add(tf.keras.layers.Dense(units=1, \
                activation='sigmoid'))

survey_model.compile(optimizer=\
                tf.keras.optimizers.Adam(learning_rate=0.006),
                loss="binary_crossentropy",
                metrics=['accuracy'])
```

```python
survey_model.summary()
```

```
Model: "sequential_3"
```

| 层（类型） | 输出形状 | 参数数量 |
| :--- | :--- | :--- |
| dense_85 (Dense) | (None, 33) | 396 |
| dropout_32 (Dropout) | (None, 33) | 0 |
| dense_86 (Dense) | (None, 1) | 34 |

```
总参数：430
可训练参数：430
不可训练参数：0
```

第一行代码通过查看`X_train`的形状来确定`X`数据的宽度。之后，我们设置一个神经模型，包含一个`relu`层，该层将其输出发送到单个`sigmoid`神经元。最后一层是`sigmoid`，因为我们有一个二元结果变量。出于同样的原因，损失函数是二元交叉熵。我们在`relu`和`sigmoid`层之间使用一个`dropout`层来控制过拟合。最后，我们可以创建并训练我们的深度学习神经网络：

```python
history = survey_model.fit(x=X_train, y=y_train,
                          batch_size=6000, epochs=50,
                          shuffle=True, validation_split=0.2)
```

```
Epoch 1/50
9/9 [==============================] - 0s 19ms/step - loss: 0.4642 - accuracy: 0.8073 - val_loss: 0.4565 - val_accuracy: 0.8136
. . .
Epoch 50/50
9/9 [==============================] - 0s 15ms/step - loss: 0.4598 - accuracy: 0.8110 - val_loss: 0.4548 - val_accuracy: 0.8136
```

最后一个`epoch`显示验证准确率为0.81，这与我们在第11章中使用的分类器模型所达到的结果大致相同。对于像这样简单的神经模型，我们不期望它比朴素贝叶斯或决策树分类器有显著的改进。我们可以运行`model.evaluate()`将测试集通过训练好的模型：

```python
survey_model.evaluate(x=X_test, y=y_test, batch_size=6000)
```

```
4/4 [==============================] - 0s 4ms/step - loss: 0.4546 - accuracy: 0.8136
[0.4545832872390747, 0.813567042350769]
```

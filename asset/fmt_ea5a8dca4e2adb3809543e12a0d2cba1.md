
`tokenizer = keras_nlp.BertTokenizer()`

### 对文本进行分词

```python
text = "Hello world!"

tokens = tokenizer.tokenize(text)

print(tokens)
```

### 加载预训练的 BERT 嵌入

```python
bert_embedding = keras_nlp.BertLayer()
```

### 获取词元的嵌入

```python
embeddings = bert_embedding(tokens)

print(embeddings)
```

TensorFlow Text 和 KerasNLP 为各种自然语言处理任务提供了强大的工具和实用程序，包括分词、嵌入和预训练模型。通过利用这些库，开发者可以简化使用 TensorFlow 和 Keras 构建和训练自然语言处理模型的过程。

# 第 7 章

## 定义损失函数和评估指标（准确率、精确率、召回率、F1 分数）

训练和评估自然语言处理模型涉及定义适当的损失函数和评估指标，以衡量模型的性能。在本指南中，我们将探讨自然语言处理任务中常用的损失函数和评估指标，并提供使用 TensorFlow、NLTK 和 Keras 实现它们的代码示例。

1. 损失函数：

损失函数量化了模型的预测输出与实际真实标签之间的差异。对于自然语言处理中的分类任务，交叉熵损失通常被用作损失函数。它根据预测概率分布与实际类别标签分布之间的差异对模型施加惩罚。以下是使用 TensorFlow 定义交叉熵损失的示例：

```python
import tensorflow as tf

### 定义交叉熵损失
loss_fn = tf.keras.losses.CategoricalCrossentropy()
```

2. 评估指标：

评估指标用于评估自然语言处理模型在测试数据上的性能。分类任务的典型评估指标包括准确率、精确率、召回率和 F1 分数。这些指标提供了对模型性能不同方面的洞察，例如整体正确性、正确识别正实例的能力以及避免假阳性的能力。以下是使用 TensorFlow 定义和计算这些评估指标的示例：

```python
### 定义评估指标
metrics = [
    tf.keras.metrics.Accuracy(),
    tf.keras.metrics.Precision(),
    tf.keras.metrics.Recall(),
    tf.keras.metrics.F1_Score()
]

### 计算评估指标
model.evaluate(test_dataset, metrics=metrics)
```

3. 准确率：

准确率量化了测试数据集中所有实例中被正确分类实例的比例。它计算为正确预测的数量与模型进行的总预测数量的比率。

4. 精确率：

精确率衡量模型生成的所有正预测中准确正预测的比例。它关注正预测的正确性，计算为真正例预测与真正例和假正例预测之和的比率。

5. 召回率：

召回率衡量测试集中所有实际正实例中真正例预测的比例。它关注模型识别正实例的能力，计算为真正例预测与真正例和假负例预测之和的比率。

6. F1 分数：

F1 分数是一个平衡指标，代表精确率和召回率的调和平均值，提供了对模型有效性的全面评估。它同时考虑了假正例和假负例，计算为精确率和召回率乘积的 2 倍除以精确率和召回率之和。

定义适当的损失函数和评估指标对于有效训练和评估自然语言处理模型至关重要。通过使用交叉熵损失以及准确率、精确率、召回率和 F1 分数等指标，开发者可以评估其模型的性能，并对模型改进和优化做出明智的决策。

## 正则化技术（Dropout、L1/L2 正则化）

正则化技术对于防止神经网络模型过拟合至关重要，尤其是在自然语言处理任务中。在本指南中，我们将探讨两种常见的正则化技术：Dropout 和 L1/L2 正则化，并提供使用 TensorFlow、NLTK 和 Keras 实现它们的代码示例。

1. Dropout：

Dropout 是一种正则化技术，通过在训练过程中随机丢弃一部分神经元来防止过拟合。这有助于减少模型对特定神经元的依赖，并增强鲁棒性。在 TensorFlow 中，可以使用 `Dropout` 层将 Dropout 应用于层。

```python
import tensorflow as tf

### 定义带有 Dropout 的神经网络模型
model = tf.keras.Sequential([
    tf.keras.layers.Dense(64, activation='relu'),
    tf.keras.layers.Dropout(0.2),  # Dropout 层，丢弃率为 0.2
    tf.keras.layers.Dense(32, activation='relu'),
    tf.keras.layers.Dense(num_classes, activation='softmax')
])
```

2. L1/L2 正则化：

L1 和 L2 正则化是用于惩罚模型参数中较大权重的技术。这有助于通过鼓励模型学习更简单的模式来防止过拟合。在 TensorFlow 中，可以使用 `kernel_regularizer` 参数将 L1 和 L2 正则化应用于层。

```python
### 定义带有 L1/L2 正则化的神经网络模型
model = tf.keras.Sequential([
    tf.keras.layers.Dense(64, activation='relu', kernel_regularizer=tf.keras.regularizers.l1(0.01)),
    tf.keras.layers.Dense(32, activation='relu', kernel_regularizer=tf.keras.regularizers.l2(0.01)),
    tf.keras.layers.Dense(num_classes, activation='softmax')
])
```

3. 解释：在 Dropout 示例中，在第一个全连接层之后添加了一个丢弃率为 0.2 的 Dropout 层。在训练过程中，全连接层中 20% 的神经元将被随机丢弃，从而降低过拟合的风险。

在 L1/L2 正则化示例中，第一个全连接层应用了正则化率为 0.01 的 L1 正则化，第二个全连接层应用了相同率的 L2 正则化。这惩罚了模型参数中的较大权重，鼓励更简单的模型。

4. 训练：

一旦模型设置了 Dropout 或正则化层，它就会进行标准的训练步骤，包括使用合适的损失函数和优化器进行编译，然后将其拟合到训练数据。

```python
### 编译模型
model.compile(loss='categorical_crossentropy', optimizer='adam', metrics=['accuracy'])

### 训练模型
model.fit(X_train, y_train, batch_size=32, epochs=10, validation_data=(X_test, y_test))
```

5. 评估：

训练完成后，可以在单独的测试集上评估模型的性能，以评估其泛化能力以及在未见数据上进行预测的有效性。

```python
### 评估模型
loss, accuracy = model.evaluate(X_test, y_test)

print(f'Test Loss: {loss}, Test Accuracy: {accuracy}')
```

## 评估策略（交叉验证、超参数调优）

评估策略对于评估自然语言处理（NLP）模型的性能并微调其超参数以获得最佳结果至关重要。在本指南中，我们将探讨两种关键的评估策略：交叉验证和超参数调优，并附上使用 TensorFlow、NLTK 和 Keras 实现的代码示例。

### 1. 交叉验证

交叉验证是一种稳健的技术，用于评估机器学习模型的泛化性能。它通过将数据集划分为多个子集，在不同子集上训练模型，并在剩余子集上评估其性能来实现。最常见的交叉验证形式是 k 折交叉验证，其中数据集被划分为 k 个大小相等的折。

```python
from sklearn.model_selection import KFold
from sklearn.metrics import accuracy_score

#### Define the number of folds
k = 5

#### Initialize the k-fold cross-validator
kf = KFold(n_splits=k)

#### Iterate over each fold
for train_index, test_index in kf.split(X):
    X_train, X_test = X[train_index], X[test_index]
    y_train, y_test = y[train_index], y[test_index]

    # Train and evaluate the model
    model.fit(X_train, y_train)
    y_pred = model.predict(X_test)
    accuracy = accuracy_score(y_test, y_pred)
    print(f'Accuracy: {accuracy}')
```

### 2. 超参数调优

超参数调优涉及优化机器学习模型的超参数以提高其性能。这可以通过网格搜索和随机搜索等技术来实现，其中评估不同的超参数组合以找到最佳配置。

```python
from sklearn.model_selection import GridSearchCV
from sklearn.svm import SVC

#### Define the hyperparameters to tune
param_grid = {'C': [0.1, 1, 10, 100], 'gamma': [0.01, 0.1, 1, 10]}

#### Initialize the grid search cross-validator
grid_search = GridSearchCV(SVC(), param_grid, cv=5)

#### Perform grid search
grid_search.fit(X_train, y_train)

#### Print the best hyperparameters
print(f'Best Hyperparameters: {grid_search.best_params_}')

#### Evaluate the model with the best hyperparameters
best_model = grid_search.best_estimator_
accuracy = best_model.score(X_test, y_test)
print(f'Accuracy: {accuracy}')
```

### 3. 解释

在交叉验证演示中，数据集被分成 5 折，模型进行了 5 次训练和评估。每次迭代使用一个不同的折作为测试集，而其余折作为训练集。模型的准确率在每个折上进行计算。

在超参数调优示例中，使用了一个支持向量机（SVM）分类器，并在指定的超参数网格上执行了网格搜索。然后使用最佳超参数训练最终模型，并在测试集上评估其准确率。

### 4. 训练与评估

使用交叉验证和超参数调优选择最佳超参数后，可以在整个训练集上训练最终模型，并在测试集上评估其性能，以评估其在未见数据上的表现。

```python
#### Train the final model with optimal hyperparameters
final_model = SVC(C=10, gamma=0.1)
final_model.fit(X_train, y_train)

#### Evaluate the final model
accuracy = final_model.score(X_test, y_test)
print(f'Final Model Accuracy: {accuracy}')
```

交叉验证和超参数调优是评估和优化机器学习模型（包括用于自然语言处理任务的模型）的基本技术。通过系统地评估不同的模型配置和超参数设置，开发者可以确保他们的模型能够很好地泛化到未见数据，并达到最佳性能。

## 早停与模型检查点

早停和模型检查点是训练神经网络模型（包括用于自然语言处理任务的模型）的基本技术。在本指南中，我们将探讨这些技术，并演示如何使用 TensorFlow、NLTK 和 Keras 实现它们。

### 1. 早停

早停是一种正则化技术，通过在训练期间监控模型在验证集上的性能来防止过拟合。它的工作原理是，当验证集上的性能开始下降时停止训练过程，从而防止模型学习训练数据中的噪声。

```python
from tensorflow.keras.callbacks import EarlyStopping

#### Define early stopping criteria
early_stopping = EarlyStopping(monitor='val_loss', patience=5, restore_best_weights=True)

#### Train the model with early stopping
history = model.fit(X_train, y_train, validation_split=0.2, epochs=100, callbacks=[early_stopping])
```

### 2. 模型检查点

模型检查点是一种技术，用于在训练期间按一定间隔或满足特定条件时保存模型的权重。这允许你监控训练过程，并在以后恢复性能最佳的模型权重以进行评估或进一步训练。

```python
from tensorflow.keras.callbacks import ModelCheckpoint

#### Define model checkpointing criteria
checkpoint_path = 'model_checkpoint.h5'
model_checkpoint = ModelCheckpoint(checkpoint_path, monitor='val_accuracy', save_best_only=True)

#### Train the model with model checkpointing
history = model.fit(X_train, y_train, validation_split=0.2, epochs=100, callbacks=[model_checkpoint])
```

### 3. 解释

在早停示例中，根据验证损失（`val_loss`）监控训练过程，如果验证损失在一定数量的轮次（由 `patience` 参数定义）内没有改善，则停止训练。`restore_best_weights` 参数将模型恢复到产生最低验证损失的权重。

在模型检查点示例中，每当验证准确率（`val_accuracy`）提高时，模型的权重就会保存到文件（`model_checkpoint.h5`）中。`save_best_only` 参数确保只保存与性能最佳模型对应的权重。

## 4. 优势

早停通过在模型在验证集上的性能开始下降时停止训练过程来防止过拟合。

模型检查点允许你在训练期间保存性能最佳的模型权重，确保你可以在以后恢复它们以进行评估或部署。

通过将早停和模型检查点纳入训练过程，开发者可以有效地监控训练进度，防止过拟合，并确保他们能够访问用于其 NLP 任务的最佳性能模型。

# 第 8 章：保存和加载 NLP 模型（TensorFlow SavedModel，Keras HDF5）

保存和加载 NLP 模型是机器学习工作流程的一个关键方面，允许开发者部署训练好的模型以进行推理或进一步训练。在本指南中，我们将探讨如何使用 TensorFlow 的 SavedModel 格式和 Keras 的 HDF5 格式保存和加载 NLP 模型，并附上基于自然语言处理任务的代码示例。

## 1. 保存 NLP 模型

TensorFlow 提供了 SavedModel 格式来保存训练好的模型，其中包括模型架构、权重和优化器状态。另一方面，Keras 使用 HDF5 格式（`.h5`）来保存模型。两种格式都提供了一种方便的方式来序列化训练好的模型以供以后使用。

```python
### TensorFlow SavedModel format
model.save('tf_saved_model')

### Keras HDF5 format
model.save('keras_model.h5')
```

## 2. 加载 NLP 模型

要加载已保存的模型，你可以使用 TensorFlow 的 `tf.keras.models.load_model()` 函数，该函数同时支持 SavedModel 和 HDF5 格式。

```python
### 加载 TensorFlow SavedModel
loaded_model = tf.keras.models.load_model('tf_saved_model')

### 加载 Keras HDF5 模型
loaded_model = tf.keras.models.load_model('keras_model.h5')
```

## 3. 示例：保存和加载文本分类模型

让我们演示一下保存和加载使用 TensorFlow 和 Keras 训练的文本分类模型的过程。

```python
### 示例：文本分类模型
import tensorflow as tf
from tensorflow.keras.layers import Embedding, LSTM, Dense
```

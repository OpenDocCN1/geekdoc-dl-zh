
# NLP 意图识别与任务管理代码示例

## 1. 数据准备与模型训练

### 1.1 加载意图数据并构建特征

```python
import json
import numpy as np
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, Dropout
from sklearn.preprocessing import LabelEncoder
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.model_selection import train_test_split

# 加载意图文件
with open('data/intents.json') as file:
    intents = json.load(file)

# 提取模式及其对应的标签
patterns = []
tags = []
for intent in intents['intents']:
    for pattern in intent['patterns']:
        patterns.append(pattern)
        tags.append(intent['tag'])

# 编码标签
label_encoder = LabelEncoder()
labels = label_encoder.fit_transform(tags)

# 将模式向量化
vectorizer = TfidfVectorizer()
X = vectorizer.fit_transform(patterns).toarray()
y = np.array(labels)

# 将数据划分为训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

### 1.2 构建并训练模型

```python
# 构建模型
model = Sequential()
model.add(Dense(128, input_shape=(X_train.shape[1],), activation='relu'))
model.add(Dropout(0.5))
model.add(Dense(64, activation='relu'))
model.add(Dropout(0.5))
model.add(Dense(len(label_encoder.classes_), activation='softmax'))

# 编译模型
model.compile(loss='sparse_categorical_crossentropy', optimizer='adam', metrics=['accuracy'])

# 训练模型
model.fit(X_train, y_train, epochs=100, batch_size=8, verbose=1, validation_data=(X_test, y_test))

# 保存模型和分词器
model.save('models/nlp_model.h5')
with open('models/tokenizer.pickle', 'wb') as file:
    pickle.dump(vectorizer, file)
with open('models/label_encoder.pickle', 'wb') as file:
    pickle.dump(label_encoder, file)
```

### 1.3 使用 SMOTE 平衡数据集

```python
from imblearn.over_sampling import SMOTE

# 检查缺失数据
print(f"Missing values: {np.isnan(X).sum()}")

# 处理缺失数据（如果有）
X = np.nan_to_num(X)

# 使用 SMOTE（合成少数类过采样技术）平衡数据集
smote = SMOTE(random_state=42)
X_resampled, y_resampled = smote.fit_resample(X, y)

# 将重采样后的数据划分为训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(X_resampled, y_resampled, test_size=0.2, random_state=42)

# 使用平衡后的数据集训练模型
model.fit(X_train, y_train, epochs=100, batch_size=8, verbose=1, validation_data=(X_test, y_test))
```

## 2. 意图预测引擎

### 2.1 加载预训练模型

```python
import json
import numpy as np
import tensorflow as tf
from tensorflow.keras.models import load_model
import nltk
from nltk.corpus import stopwords
from nltk.stem import WordNetLemmatizer
import string
import pickle

# 加载预训练模型和其他资源
model = load_model('models/nlp_model.h5')
with open('models/vectorizer.pickle', 'rb') as file:
    vectorizer = pickle.load(file)
with open('models/label_encoder.pickle', 'rb') as file:
    label_encoder = pickle.load(file)

# 初始化词形还原器
lemmatizer = WordNetLemmatizer()
```

### 2.2 定义预处理与预测函数

```python
# 定义预处理函数
def preprocess_text(text):
    text = text.lower()
    tokens = nltk.word_tokenize(text)
    tokens = [word for word in tokens if word not in string.punctuation and word not in stopwords.words('english')]
    tokens = [lemmatizer.lemmatize(word) for word in tokens]
    return ' '.join(tokens)

# 定义预测意图的函数
def predict_intent(text):
    preprocessed_text = preprocess_text(text)
    input_vector = vectorizer.transform([preprocessed_text]).toarray()
    predictions = model.predict(input_vector)
    predicted_intent = label_encoder.inverse_transform([np.argmax(predictions)])
    return predicted_intent[0]

# 测试NLP引擎
user_input = "Can you set a reminder?"
predicted_intent = predict_intent(user_input)
print(f"Predicted Intent: {predicted_intent}")
```

## 3. 外部 API 集成

### 3.1 天气查询功能

```python
import requests

# 定义获取天气更新的函数
def get_weather(city):
    api_key = "your_openweathermap_api_key"
    base_url = "http://api.openweathermap.org/data/2.5/weather?"
    complete_url = base_url + "q=" + city + "&appid=" + api_key + "&units=metric"

    response = requests.get(complete_url)
    data = response.json()
    if data["cod"] != "404":
        main = data["main"]
        weather = data["weather"][0]
        temperature = main["temp"]
        weather_description = weather["description"]
        return f"The temperature in {city} is {temperature}°C with {weather_description}."
    else:
        return "City not found."

# 测试天气API集成
city = "New York"
weather_update = get_weather(city)
print(f"Weather Update: {weather_update}")
```

## 4. 任务管理器功能

### 4.1 提醒事项的增删查

```python
import json
from datetime import datetime

# 从文件加载提醒事项
def load_reminders():
    try:
        with open('data/reminders.json', 'r') as file:
            reminders = json.load(file)
    except FileNotFoundError:
        reminders = []
    return reminders

# 将提醒事项保存到文件
def save_reminders(reminders):
    with open('data/reminders.json', 'w') as file:
        json.dump(reminders, file, indent=4)

# 添加新提醒
def add_reminder(reminder_text, reminder_time):
    reminders = load_reminders()
    reminder = {
        "text": reminder_text,
        "time": reminder_time
    }
    reminders.append(reminder)
    save_reminders(reminders)
    return "Reminder added successfully."

# 查看所有提醒
def view_reminders():
    reminders = load_reminders()
    if not reminders:
        return "You have no reminders."
    reminders_str = "\n".join([f"{reminder['time']}: {reminder['text']}" for reminder in reminders])
    return f"Your reminders:\n{reminders_str}"

# 删除提醒
def delete_reminder(reminder_text):
    reminders = load_reminders()
    reminders = [reminder for reminder in reminders if reminder['text'] != reminder_text]
    save_reminders(reminders)
    return "Reminder deleted successfully."

# 测试任务管理器功能
print(add_reminder("Buy groceries", "2024-06-27 18:00"))
print(view_reminders())
print(delete_reminder("Buy groceries"))
print(view_reminders())
```


# 6.1 BERT 变体分类器组件

- `BertVanillaClassifier` 表示输出层为简单线性层（仅包含一个 `dropout` 层，没有任何复杂的 LSTM 或 GRU 架构）的 BERT 模型：

```python
class BertVanillaClassifier(nn.Module):
    def __init__(self, n_classes, \
            pre_trained_model_name='bert-base-cased'):
        super(BertVanillaClassifier, self).__init__()
        self.bert = BertModel.from_pretrained(pre_trained_model_name)
        self.drop = nn.Dropout(p=0.3)
        self.out = nn.Linear(self.bert.config.hidden_size, n_classes)

    def forward(self, input_ids, attention_mask):
        _, pooled_output = self.bert(
            input_ids=input_ids,
            attention_mask=attention_mask
        )
        output = self.drop(pooled_output)
        return self.out(output)
```

- `BertVanillaClassifierPredictor` 表示我们应如何使用这个训练好的模型进行预测：

```python
class BertVanillaClassifierPredictor:
    def __init__(self, model: BertVanillaClassifier):
        self.model = model

    def predict(self, data_loader, device=torch.device('cpu')):
        model = self.model.eval()
        texts = []
        predictions = []
        prediction_probs = []
        real_values = []
        with torch.no_grad():
            for d in data_loader:
                texts = d["text"]
                input_ids = d["input_ids"].to(device)
                attention_mask = d["attention_mask"].to(device)
                targets = d["targets"].to(device)
                outputs = model(
                    input_ids=input_ids,
                    attention_mask=attention_mask
                )
                _, preds = torch.max(outputs, dim=1)
                probs = F.softmax(outputs, dim=1)
                texts.extend(texts)
                predictions.extend(preds)
                prediction_probs.extend(probs)
                real_values.extend(targets)
        predictions = torch.stack(predictions).cpu()
        prediction_probs = torch.stack(prediction_probs).cpu()
        real_values = torch.stack(real_values).cpu()
        return texts, predictions, prediction_probs, real_values
```

- `BertVanillaClassifierDataset` 表示数据集应按照 `torchtext` 库进行预处理：

```python
class BertVanillaClassifierDataset(Dataset):
    def __init__(self, texts, targets, tokenizer, max_len=180):
        self.texts = texts
        self.targets = targets
        self.tokenizer = tokenizer
        self.max_len = max_len

    def __len__(self):
        return len(self.texts)

    def __getitem__(self, item):
        text = str(self.texts[item])
        target = self.targets[item]
        encoding = self.tokenizer.encode_plus(
            text,
            add_special_tokens=True,
            max_length=self.max_len,
            truncation=True,
            return_token_type_ids=False,
            pad_to_max_length=True,
            return_attention_mask=True,
            return_tensors='pt',
        )
        return {
            'text': text,
            'input_ids': encoding['input_ids'].flatten(),
            'attention_mask': encoding['attention_mask'].flatten(),
            'targets': torch.tensor(target, dtype=torch.long)
        }
```

- `BertVanillaClassifierDataLoader` 扩展了 `torchtext` 库的 `DataLoader` 类，这在训练模型和定义数据集的批次时非常有用：

```python
class BertVanillaClassifierDataLoader:
    @staticmethod
    def create_data_loader(df: pd.DataFrame, tokenizer, \
                          batch_size=16, max_len=180, num_workers=4):
        ds = BertVanillaClassifierDataset(
            texts=df.text.to_numpy(),
            targets=df.sentiment.to_numpy(),
            tokenizer=tokenizer,
            max_len=max_len,
        )
        return DataLoader(
            ds,
            batch_size=batch_size,
            num_workers=num_workers
        )
```

## 6.2 微调 BERT 的代码示例

首先，让我们为训练定义一些配置参数：

```python
EPOCHS = 10
model = BertVanillaClassifier(n_classes=4, \
        pre_trained_model_name=self.pretrained_model_name)
Parameters = model.parameters()
optimizer = transformers.AdamW(parameters, lr=2e-5, correct_bias=False)
total_steps = len(train_data_loader) * EPOCHS
scheduler = transformers.get_linear_schedule_with_warmup(
    optimizer,
    num_warmup_steps=0,
    num_training_steps=total_steps
)
loss_fn = torch.nn.CrossEntropyLoss()
```

现在，让我们看看训练的工具方法：

```python
def train_epoch(
    model,
    data_loader,
    loss_fn,
    optimizer,
    device,
    scheduler,
    n_examples
):
    model = model.train()
    losses = []
    correct_predictions = 0
    for d in data_loader:
        input_ids = d["input_ids"].to(device)
        attention_mask = d["attention_mask"].to(device)
        targets = d["targets"].to(device)

        outputs = model(
            input_ids=input_ids,
            attention_mask=attention_mask
        )

        _, preds = torch.max(outputs, dim=1)
        loss = loss_fn(outputs, targets)
        correct_predictions += torch.sum(preds == targets)
        losses.append(loss.item())
        loss.backward()
        nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
```

现在让我们来检查评估工具函数：

```python
def eval_model(model, data_loader, loss_fn, device, n_examples):
    model = model.eval()
    losses = []
    correct_predictions = 0

    with torch.no_grad():
        for d in data_loader:
            input_ids = d["input_ids"].to(device)
            attention_mask = d["attention_mask"].to(device)
            targets = d["targets"].to(device)

            outputs = model(
                input_ids=input_ids,
                attention_mask=attention_mask
            )
            _, preds = torch.max(outputs, dim=1)
            loss = loss_fn(outputs, targets)
            correct_predictions += torch.sum(preds == targets)
            losses.append(loss.item())
    return correct_predictions.double() / n_examples, np.mean(losses)
```

现在，让我们开始训练，我们将使用前面提到的两个工具函数：

```python
history = defaultdict(list)
best_accuracy = 0

for epoch in range(EPOCHS):
    print('Starting epoch {}/{}...'.format(epoch + 1, EPOCHS))

    training_acc, training_loss = train_epoch(
        model,
        train_data_loader,
        loss_fn,
        optimizer,
        device,
        scheduler,
        len(df_train)
    )

    print('Training Accuracy: {}'.format(training_acc))
    print('Training Loss: {}'.format(training_loss))

    validation_acc, validation_loss = eval_model(
        model,
        val_data_loader,
        loss_fn,
        device,
        len(df_val)
    )

    print('Validation Accuracy: {}'.format(validation_acc))
    print('Validation Loss: {}'.format(validation_loss))

    history['training_acc'].append(training_acc)
    history['training_loss'].append(training_loss)
    history['validation_acc'].append(validation_acc)
    history['validation_loss'].append(validation_loss)

    if validation_acc > best_accuracy:
        torch.save(model.state_dict(), 'best_bert_vanilla_classifier-10.bin')
        best_accuracy = validation_acc
```

## 6.3 结论

总之，为了实现用于文本分类的 BERT 模型，我们需要定义不同的组件。这个列表包括分类器模型（这是对 BERT 内置架构的细微修改）、预测器、自定义数据集类（负责数据集的组织方式）以及数据加载器（处理批处理大小和其他加载属性）。

## 6.4 问题

1. 在代码中，将模型加载到内存时使用 `map_location` 参数的目的是什么？
2. 如果在训练模型时不使用梯度裁剪会怎样？
3. 如果我们想实现一个二分类器，最后一层应该配置多少个神经元？
4. 使用数据加载器有什么好处？

# 索引

## A

- 抽取式摘要 [21](p. 21)
- 准确性度量
  - 准确率 [57](p. 57)
  - AUC（曲线下面积） [58](p. 58)
  - 混淆矩阵 [56](p. 56)
  - F1 分数 [58](p. 58)
  - MAE [59](p. 59)
  - MSE [59](p. 59)
  - 精确率 [58](p. 58)
  - 召回率 [58](p. 58)
  - ROC 曲线 [58](p. 58)
- Adadelta [55](p. 55)
- AdaGrad [54](p. 54)
- Adam [55](p. 55)
- 高级 NLP 技术（使用 ML/DL） [9](p. 9)
- AUC（曲线下面积） [58](p. 58)
- 自动化根本原因分析，关系抽取用例 [17](p. 17), [18](p. 18)

## B

- BERT
  - 关于 [81](p. 81)-[83](p. 83)
  - 架构变更 [125](p. 125)
  - 深度学习框架 [116](p. 116)
  - 嵌入 [95](p. 95)
  - 深入解析 [84](p. 84)
  - 掩码语言模型 [MLM] [113](p. 113)
  - 下一句预测 [NSP] [114](p. 114), [115](p. 115)
- BERT 架构
  - 关于 [84](p. 84)
  - BERT-base [84](p. 84)
  - BERT-large [84](p. 84)
  - 编码器 [85](p. 85)
  - 用于二分类器 [127](p. 127)
  - 机器翻译示例 [86](p. 86)
- BERT-base 模型 [92](p. 92), [95](p. 95)
- BERT 预训练步骤
  - 伪任务 [113](p. 113)
  - 在工业界实现 [116](p. 116)

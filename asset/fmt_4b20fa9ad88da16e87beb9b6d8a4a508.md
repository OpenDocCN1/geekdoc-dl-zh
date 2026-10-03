
# 数据准备与可视化

以下命令可用于将数据直接下载到您的 colab 笔记本：

```py
!gdown --id 16MIleqoIr1vYxlGk4GKnGmrsCPuWkkpT
```

数据下载完成后，我们将其解压到目标文件夹中。`mkdir -p` 命令创建一个子目录和父目录。在我们的例子中，`data` 是父目录，`timeseries` 是子目录。

```py
!mkdir -p data/timeseries
```

同样，我们可以使用 `!unzip ECG5000.zip -d data/timeseries` 来解压文件。参数 `-d` 允许文件在期望的路径中解压。在我们的例子中，这是我们创建的目录。

```py
!unzip ECG5000.zip -d data/timeseries
```

我们将定义用于 CPU 或 GPU 的设备。

```py
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
```

一旦文件被解压，我们就可以使用 `a2p` 函数打开它，该函数使用 pandas 数据帧打开 arff 文件。

```py
with open('data/timeseries/ECG5000_TRAIN.arff') as f:
    train = a2p.load(f)

with open('data/timeseries/ECG5000_TEST.arff') as f:
    test = a2p.load(f)
```

可视化数据。

```py
df = train.append(test)
df = df.sample(frac=1.0)
df.shape
CLASS_NORMAL = 1

class_names = ['Normal','R on T','PVC','SP','UB']

ax = sns.countplot(df.target)
ax.set_xticklabels(class_names);
```

![Autoencoders classes](img/cd26b6dcfe8870aeee97f1e34d3ad41a.png)

*从上面的柱状图可以看出，正常类别的样本数量远多于其他类别。现在让我们绘制一个时间序列图，看看这些特征相对于目标特征的表现。*

```py
def plot_time_series_class(data, class_name, ax, n_steps=10):
    time_series_df = pd.DataFrame(data)

    smooth_path = time_series_df.rolling(n_steps).mean()
    path_deviation = 2 * time_series_df.rolling(n_steps).std()

    under_line = (smooth_path - path_deviation)[0]
    over_line = (smooth_path + path_deviation)[0]

    ax.plot(smooth_path, linewidth=2)
    ax.fill_between(
        path_deviation.index,
        under_line,
        over_line,
        alpha=.125
    )
    ax.set_title(class_name)

classes = df.target.unique()

fig, axs = plt.subplots(
    nrows=len(classes) // 3 + 1,
    ncols=3,
    sharey=True,
    figsize=(14, 8)
)

for i, cls in enumerate(classes):
    ax = axs.flat[i]
    data = df[df.target == cls]
        .drop(labels='target', axis=1)
        .mean(axis=0)
        .to_numpy()
    plot_time_series_class(data, class_names[i], ax)

fig.delaxes(axs.flat[-1])
fig.tight_layout()
```

![Autoencoders classes](img/3ffd3d7ed593446718191dfb29e9123e.png)

*如果仔细观察，正常类别与其他类别相比非常突出。这一数据特征可以帮助自编码器更容易地发现异常。*

# 数据集构建

使用条件语句创建带有两个变量（正常和异常）的数据集的时间。一旦创建了这两个变量，我们就可以使用 sklearn 中的 `train_test_split` 来分离训练、测试和验证数据。

```py
normal_df = df[df.target == str(CLASS_NORMAL)].drop(labels='target', axis=1)

anomaly_df = df[df.target != str(CLASS_NORMAL)].drop(labels='target', axis=1)
train_df, val_df = train_test_split(
    normal_df,
    test_size=0.15,
    random_state=RANDOM_SEED
)

val_df, test_df = train_test_split(
    val_df,
    test_size=0.33,
    random_state=RANDOM_SEED
)
```

一旦数据被分离，我们就将 NumPy 转换成二维张量，自编码器可以用它来训练和模拟数据。

```py
def create_dataset(df):
    sequences = df.astype(np.float32).to_numpy().tolist()
    dataset = [torch.tensor(s).unsqueeze(1).float() for s in sequences]
    n_seq, seq_len, n_features = torch.stack(dataset).shape
    return dataset, seq_len, n_features

train_dataset, seq_len, n_features = create_dataset(train_df)
val_dataset, _, _ = create_dataset(val_df)
test_normal_dataset, _, _ = create_dataset(test_df)
test_anomaly_dataset, _, _ = create_dataset(anomaly_df)
```

# 自编码器模型

现在，让我们编码自编码器。与我们之前用来建模图像的方法不同，我们使用不同的方法来建模时间序列或序列数据。在这个案例研究中，我们将使用长短期记忆或 LSTM。

LSTMs 擅长对顺序数据建模。它们可以记住长期序列，这使得根据序列长度预测变量变得更加容易。

```py
class Encoder(nn.Module):
    def __init__(self, seq_len, n_features, embedding_dim=64):
        super(Encoder, self).__init__()
        self.seq_len, self.n_features = seq_len, n_features
        self.embedding_dim, self.hidden_dim = embedding_dim, 2 * embedding_dim

        self.lstm1 = nn.LSTM(
            input_size=n_features,
            hidden_size=self.hidden_dim,
            num_layers=1,
            batch_first=True
        )

        self.lstm2 = nn.LSTM(
            input_size=self.hidden_dim,
            hidden_size=embedding_dim,
            num_layers=1,
            batch_first=True
        )

    def forward(self, x):
        x = x.reshape((1, self.seq_len, self.n_features))
        x, (_, _) = self.lstm1(x)
        x, (hidden_n, _) = self.lstm2(x)
        return hidden_n.reshape((self.n_features, self.embedding_dim))
```

一旦编码器准备好了，我们还要定义一个解码器。解码器也将具有相同的 LSTM 架构。

```py
class Decoder(nn.Module):
    def __init__(self, seq_len, input_dim=64, n_features=1):
        super(Decoder, self).__init__()
        self.seq_len, self.input_dim = seq_len, input_dim
        self.hidden_dim, self.n_features = 2 * input_dim, n_features

        self.lstm1 = nn.LSTM(
            input_size=input_dim,
            hidden_size=input_dim,
            num_layers=1,
            batch_first=True
        )

        self.lstm2 = nn.LSTM(
            input_size=input_dim,
            hidden_size=self.hidden_dim,
            num_layers=1,
            batch_first=True
        )

        self.output_layer = nn.Linear(self.hidden_dim, n_features)

    def forward(self, x):
        x = x.repeat(self.seq_len, self.n_features)
        x = x.reshape((self.n_features, self.seq_len, self.input_dim))
        x, (hidden_n, cell_n) = self.lstm1(x)
        x, (hidden_n, cell_n) = self.lstm2(x)
        x = x.reshape((self.seq_len, self.hidden_dim))
        return self.output_layer(x)
```

让我们将编码器和解码器封装在一个模块中。

```py
class RecurrentAutoencoder(nn.Module):
    def __init__(self, seq_len, n_features, embedding_dim=64):
        super(RecurrentAutoencoder, self).__init__()
        self.encoder = Encoder(seq_len, n_features, embedding_dim).to(device)
        self.decoder = Decoder(seq_len, embedding_dim, n_features).to(device)

    def forward(self, x):
        z = self.encoder(x)
        o = self.decoder(z)
        return o
```

现在我们定义模型。

```py
model = RecurrentAutoencoder(seq_len, n_features, 128)
model = model.to(device)
```

# 模型训练

让我们写一个我们将要训练的函数。

```py
def train_model(model, train_dataset, val_dataset, n_epochs):
    optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)
    criterion = nn.L1Loss(reduction='sum').to(device)
    history = dict(train=[], val=[])

    best_model_wts = copy.deepcopy(model.state_dict())
    best_loss = 10000.0

    for epoch in range(1, n_epochs + 1):
        model = model.train()
        train_losses = []
        for seq_true in train_dataset:
            optimizer.zero_grad()
            seq_true = seq_true.to(device)
            seq_pred = model(seq_true)
            loss = criterion(seq_pred, seq_true)
            loss.backward()
            optimizer.step()
            train_losses.append(loss.item())

        val_losses = []
        model = model.eval()
        with torch.no_grad():
            for seq_true in val_dataset:
                seq_true = seq_true.to(device)
                seq_pred = model(seq_true)
                loss = criterion(seq_pred, seq_true)
                val_losses.append(loss.item())

        train_loss = np.mean(train_losses)
        val_loss = np.mean(val_losses)
        history['train'].append(train_loss)
        history['val'].append(val_loss)

        if val_loss < best_loss:
            best_loss = val_loss
            best_model_wts = copy.deepcopy(model.state_dict())

        print(f'Epoch {epoch}: train loss {train_loss} val loss {val_loss}')

    model.load_state_dict(best_model_wts)
    return model.eval(), history
```

注意：我们使用 `L1Loss` 或平均绝对误差。这在处理数据中的异常值或异常时非常有用。此外，对于序列分析，它工作得非常好，因为它使用与被测量的数据相同的尺度。

让我们开始训练吧。

```py
model, history = train_model(
    model,
    train_dataset,
    val_dataset,
    n_epochs=150
)
```

# 模型评估

一旦模型经过训练，我们就可以开始预测值，并将它们与原始数据进行比较，以了解我们的模型的表现如何。

```py
def predict(model, dataset):
    predictions, losses = [], []
    criterion = nn.L1Loss(reduction='sum').to(device)
    with torch.no_grad():
        model = model.eval()
        for seq_true in dataset:
            seq_true = seq_true.to(device)
            seq_pred = model(seq_true)
            loss = criterion(seq_pred, seq_true)
            predictions.append(seq_pred.cpu().numpy().flatten())
            losses.append(loss.item())
    return predictions, losses

_, losses = predict(model, train_dataset)
sns.distplot(losses, bins=50, kde=True)
```

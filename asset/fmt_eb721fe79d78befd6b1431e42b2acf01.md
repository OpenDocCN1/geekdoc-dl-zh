
### 12.6.6 使用 IQN 解决 Pong

IQN 的网络结构与分类 DQN 和 QR-DQN 不同。在算法 12.4 中，分位数网络的输入是状态-动作对 `(s, a)` 和累积概率 `ω`。出于与分类 DQN 和 QR-DQN 相同的原因，由于 Pong 的动作空间是有限的，我们不使用动作作为输入，而是使用动作从网络输出中进行选择。此外，我们不仅需要将状态 `s` 输入到网络，还需要将累积概率 `ω` 输入到向量 `cos(πωt)` 中，其中 `t = (1, 2, …, k)^T`，`k` 是向量的长度，`cos()` 是逐元素余弦函数。然后我们将该向量传递给全连接网络以获得嵌入特征。接着，我们对 CNN 特征和嵌入特征进行逐元素乘法，以组合这两个部分。组合后的结果进一步传递给另一个全连接网络，以获得最终的分位数输出。该网络的结构和代码如图 12.3、代码 12.7 和 12.8 所示。

## 12.6 案例研究：雅达利游戏《Pong》

![](img/2fd8c6f6a8bc79409a29878da081a142_419_0.png)

### 代码 12.7 分位数网络（TensorFlow 版本）

`PongNoFrameskip-v4_IQN_tf.ipynb`

```python
class Net(keras.Model):
    def __init__(self, action_n, sample_count, cosine_count):
        super().__init__()
        self.cosine_count = cosine_count
        self.conv = keras.Sequential([
            keras.layers.Permute((2, 3, 1), input_shape=(4, 84, 84)),
            layers.Conv2D(32, kernel_size=8, strides=4,
                          activation=nn.relu),
            layers.Conv2D(64, kernel_size=4, strides=2,
                          activation=nn.relu),
            layers.Conv2D(64, kernel_size=3, strides=1,
                          activation=nn.relu),
            layers.Reshape((1, 3136))])
        self.emb = keras.Sequential([
            layers.Dense(3136, activation=nn.relu,
                         input_shape=(sample_count, cosine_count))])
        self.fc = keras.Sequential([
            layers.Dense(512, activation=nn.relu),
            layers.Dense(action_n),
            layers.Permute((2, 1))])

    def call(self, input_tensor, cumprob_tensor):
        logit_tensor = self.conv(input_tensor)
        index_tensor = tf.range(1, self.cosine_count + 1, dtype=tf.float32)[
            np.newaxis, np.newaxis, :]
        cosine_tensor = tf.math.cos(index_tensor * np.pi * cumprob_tensor)
        emb_tensor = self.emb(cosine_tensor)
        prod_tensor = logit_tensor * emb_tensor
        output_tensor = self.fc(prod_tensor)
        return output_tensor
```

### 代码 12.8 分位数网络（PyTorch 版本）

`PongNoFrameskip-v4_IQN_torch.ipynb`

```python
class Net(nn.Module):
    def __init__(self, action_n, sample_count, cosine_count=64):
        super().__init__()
        self.sample_count = sample_count
        self.cosine_count = cosine_count
        self.conv = nn.Sequential(
            nn.Conv2d(4, 32, kernel_size=8, stride=4), nn.ReLU(),
            nn.Conv2d(32, 64, kernel_size=4, stride=2), nn.ReLU(),
            nn.Conv2d(64, 64, kernel_size=3, stride=1), nn.ReLU(),
            nn.Flatten())
        self.emb = nn.Sequential(
            nn.Linear(in_features=64, out_features=3136), nn.ReLU())
        self.fc = nn.Sequential(
            nn.Linear(in_features=3136, out_features=512), nn.ReLU(),
            nn.Linear(in_features=512, out_features=action_n))

    def forward(self, input_tensor, cumprob_tensor):
        batch_size = input_tensor.size(0)
        logit_tensor = self.conv(input_tensor).unsqueeze(1)
        index_tensor = torch.arange(start=1, end=self.cosine_count + 1).view(1,
            1, self.cosine_count)
        cosine_tensor = torch.cos(index_tensor * np.pi * cumprob_tensor)
        emb_tensor = self.emb(cosine_tensor)
        prod_tensor = logit_tensor * emb_tensor
        output_tensor = self.fc(prod_tensor).transpose(1, 2)
        return output_tensor
```

代码 12.9 和 12.10 实现了 IQN 智能体。每次我们估计动作值时，都会采样 8 个累积概率值。

### 代码 12.9 IQN 智能体（TensorFlow 版本）

`PongNoFrameskip-v4_IQN_tf.ipynb`

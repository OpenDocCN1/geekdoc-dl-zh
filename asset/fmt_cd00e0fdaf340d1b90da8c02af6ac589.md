
```python
def detect_physics_outliers(time_series, timestamps,
                            method='zscore', threshold=3.0,
                            physics_constraints=None):
    """
    Detect outliers in physics time series with domain knowledge

    Args:
        time_series: Array of measurements
        timestamps: Corresponding time points
        method: Detection method ('zscore', 'iqr', or 'physics')
        threshold: Detection threshold
        physics_constraints: Dictionary of physical limits and constraints

    Returns:
        Boolean mask indicating outliers
    """
    outlier_mask = np.zeros_like(time_series, dtype=bool)

    if method == 'zscore':
        # Z-score method
        z_scores = np.abs((time_series - np.mean(time_series)) / np.std(time_series))
        outlier_mask = z_scores > threshold

    elif method == 'iqr':
        # Interquartile range method
        q1, q3 = np.percentile(time_series, [25, 75])
        iqr = q3 - q1
        lower_bound = q1 - threshold * iqr
        upper_bound = q3 + threshold * iqr
        outlier_mask = (time_series < lower_bound) | (time_series > upper_bound)

    elif method == 'physics' and physics_constraints:
        # Physics-based constraints
        if 'min_value' in physics_constraints:
            outlier_mask |= time_series < physics_constraints['min_value']
        if 'max_value' in physics_constraints:
            outlier_mask |= time_series > physics_constraints['max_value']
        if 'max_change_rate' in physics_constraints:
            # Check rate of change against physical limits
            delta_t = np.diff(timestamps)
            delta_x = np.diff(time_series)
            rates = np.abs(delta_x / delta_t)
            rate_violations = rates > physics_constraints['max_change_rate']
            # Expand to original size (marking both points in violating pairs)
            rate_mask = np.zeros_like(outlier_mask)
            rate_mask[:-1] |= rate_violations
            rate_mask[1:] |= rate_violations
            outlier_mask |= rate_mask

    return outlier_mask
```

我们处理时间数据的方法如何影响我们能提取的物理洞察？通过仔细考虑时间序列的特性、依赖关系、预处理需求和分析方法，我们将原始的序列数据转化为有价值的科学见解。下一步涉及开发能有效捕捉这些时间模式的模型，这将引导我们走向循环神经网络和其他专门为物理中序列数据分析设计的高级架构。

## 用于简单时间序列的普通RNN

循环神经网络是物理研究中建模序列数据的一种基本方法。这些网络擅长捕捉时间序列数据中的时间依赖性，使其成为分析实验测量、预测系统动力学以及检测物理过程模式的宝贵工具。普通RNN提供了构建更复杂循环模型的基础架构。尽管与LSTM和GRU等现代变体相比相对简单，但普通RNN在许多物理应用中仍然相关，特别是当时间依赖关系直接且序列相对较短时。理解其结构、数学原理和实现细节，对于任何希望将深度学习应用于时间相关问题的物理学家来说都是必要的知识，这些问题范围从粒子轨迹到振荡系统。

基本的RNN架构通过引入循环连接的记忆组件，与标准的前馈网络不同。在每个时间步，RNN同时处理当前输入和存储在隐藏状态中的先前步骤信息。这种递归结构使网络能够在序列中保持上下文，捕捉对物理应用至关重要的时间模式。

普通RNN的数学原理可以通过以下关键方程表达：

```python
#### Basic RNN equations
h_t = tanh(W_hh @ h_{t-1} + W_xh @ x_t + b_h)  # Hidden state update
y_t = W_hy @ h_t + b_y                          # Output calculation
```

这里，`h_t`表示时间`t`的隐藏状态，`x_t`是时间`t`的输入，`y_t`是输出。参数包括用于隐藏到隐藏连接的权重矩阵（`W_hh`）、输入到隐藏连接的权重矩阵（`W_xh`）以及隐藏到输出连接的权重矩阵（`W_hy`），以及相应的偏置项。双曲正切激活函数（`tanh`）引入了非线性，同时将值保持在`[-1, 1]`范围内，这有助于训练稳定性。

隐藏状态的演化构成了RNN记忆机制的核心。在每个时间步，网络根据当前输入和先前的隐藏状态更新其隐藏状态。这种递归更新允许信息在时间中流动，使网络能够检测跨序列数据点的模式。在物理背景下，这种机制可以捕捉振荡、衰减过程或状态转变等现象。

要在PyTorch中从头实现一个基本的RNN，我们可以编写：

```python
import torch
import torch.nn as nn

class VanillaRNN(nn.Module):
    def __init__(self, input_size, hidden_size, output_size):
        super(VanillaRNN, self).__init__()
        self.hidden_size = hidden_size

        # Define network parameters
        self.hidden_layer = nn.Linear(input_size + hidden_size, hidden_size)
        self.output_layer = nn.Linear(hidden_size, output_size)
        self.tanh = nn.Tanh()

    def forward(self, x, hidden):
        # Combine input and previous hidden state
        combined = torch.cat((x, hidden), 1)

        # Update hidden state
        hidden = self.tanh(self.hidden_layer(combined))

        # Calculate output
        output = self.output_layer(hidden)

        return output, hidden

    def init_hidden(self, batch_size):
```

## 训练RNN

训练RNN需要一种称为时间反向传播（BPTT）的专用算法。与标准反向传播不同，BPTT将循环网络在时间步上展开，并通过考虑误差如何在序列中向后传播来计算梯度。这个过程使网络能够学习时间依赖性。

BPTT与标准反向传播有何不同？虽然数学基础相似，但BPTT必须考虑跨时间步的共享权重以及梯度在序列中的累积。在实践中，这意味着计算每个时间步的梯度贡献，并将它们相加以更新权重。

原始RNN的一个重大挑战是梯度消失问题。当误差信号通过多个时间步向后传播时，由于与循环权重矩阵的重复相乘，梯度可能变得极小。这种效应阻碍了网络学习长期依赖关系，并可能导致训练不稳定。当使用`sigmoid`或`tanh`激活函数时，这个问题尤其明显，因为它们的梯度被限制在`0`和`1`之间，导致反向传播过程中梯度收缩。

对于具有短期依赖性的物理应用，这种限制可能是可以接受的。然而，许多物理系统表现出短期和长期相关性，这使得这一点成为关键考虑因素。

让我们使用PyTorch内置的RNN模块实现一个简单的时间序列预测模型：

```python
import torch
import torch.nn as nn
import torch.optim as optim
import numpy as np
import matplotlib.pyplot as plt

class PhysicsRNN(nn.Module):
    def __init__(self, input_size, hidden_size,
                 output_size, num_layers=1):
        super(PhysicsRNN, self).__init__()
        self.hidden_size = hidden_size
        self.num_layers = num_layers

        # PyTorch's built-in RNN module
        self.rnn = nn.RNN(
            input_size=input_size,
            hidden_size=hidden_size,
            num_layers=num_layers,
            batch_first=True,  # Input shape: (batch, seq, feature)
            nonlinearity='tanh'
        )

        self.fc = nn.Linear(hidden_size, output_size)

    def forward(self, x):
        # x shape: (batch_size, sequence_length, input_size)
        batch_size = x.size(0)

        # Initialize hidden state with zeros
        h0 = torch.zeros(self.num_layers, batch_size,
                         self.hidden_size).to(x.device)

        # Forward pass through RNN
        # out shape: (batch_size, sequence_length, hidden_size)
        # hn shape: (num_layers, batch_size, hidden_size)
        out, hn = self.rnn(x, h0)

        # We want the output from the last time step
        out = self.fc(out[:, -1, :])
        return out
```

```python
#### Generate synthetic oscillatory data (like a damped oscillator)
def generate_physics_data(n_samples=1000):
    t = np.linspace(0, 10, n_samples)
    # Damped oscillator: A*exp(-gamma*t)*cos(omega*t)
    A, gamma, omega = 1.0, 0.2, 5.0
    y = A * np.exp(-gamma * t) * np.cos(omega * t)
    # Add noise
    y += 0.1 * np.random.randn(n_samples)
    return t, y
```

```python
#### Prepare data for RNN (create sequences)
def create_sequences(data, seq_length):
    xs, ys = [], []
    for i in range(len(data) - seq_length):
        x = data[i:i+seq_length]
        y = data[i+seq_length]
        xs.append(x)
        ys.append(y)
    return np.array(xs), np.array(ys)
```

在处理物理中的时间序列时，我们必须根据预测目标考虑不同的RNN架构。三种常见模式是：

1. **多对一**：使用多个时间步预测单个未来值，适用于预测物理参数。

2. **一对多**：从单个输入生成序列，用于从初始条件模拟系统演化。

3. **序列到序列**：将输入序列映射到输出序列，适用于在不同物理表示之间进行转换。

RNN的训练过程需要仔细考虑几个因素。权重初始化在训练稳定性中起着至关重要的作用。适当的初始化有助于防止梯度消失和爆炸问题。常见技术包括循环权重的正交初始化和其他连接的`Xavier/Glorot`初始化。

让我们继续实现训练循环和评估：

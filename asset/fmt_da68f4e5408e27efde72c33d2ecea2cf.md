
$$q_{\pi}(\text{full}, \text{ignore}) = -1 + \frac{4}{5} \left( 0 q_{\pi}(\text{hungry}, \text{ignore}) + \frac{5}{9} q_{\pi}(\text{hungry}, \text{feed}) + \frac{5}{24} q_{\pi}(\text{full}, \text{ignore}) + \frac{5}{6} q_{\pi}(\text{full}, \text{feed}) \right)$$

$$q_{\pi}(\text{full}, \text{feed}) = +1 + \frac{4}{5} \left( 0 q_{\pi}(\text{hungry}, \text{ignore}) + \frac{1}{9} q_{\pi}(\text{hungry}, \text{feed}) + \frac{1}{24} q_{\pi}(\text{full}, \text{ignore}) + \frac{1}{6} q_{\pi}(\text{full}, \text{feed}) \right).$$

求解此方程组，我们将得到

$$q_{\pi}(\text{hungry}, \text{ignore}) = -\frac{161}{33}, \quad q_{\pi}(\text{hungry}, \text{feed}) = -\frac{314}{99}$$

$$q_{\pi}(\text{full}, \text{ignore}) = -\frac{85}{22}, \quad q_{\pi}(\text{full}, \text{feed}) = -\frac{20}{11}.$$

将这些动作价值和表 2.6 中的策略代入使用状态价值来备份动作价值的关系式中，我们将得到状态价值为

$$v_{\pi}(\text{hungry}) = \frac{1}{4}\left(-\frac{161}{33}\right) + \frac{3}{4}\left(-\frac{314}{99}\right) = -\frac{475}{132}$$

$$v_{\pi}(\text{full}) = \frac{5}{6}\left(-\frac{85}{22}\right) + \frac{1}{6}\left(-\frac{20}{11}\right) = -\frac{155}{44}.$$

计算步骤可以写成以下向量形式：奖励向量为

$$\mathbf{r} = \begin{bmatrix} r(\text{hungry, ignore}) \\ r(\text{hungry, feed}) \\ r(\text{full, ignore}) \\ r(\text{full, feed}) \end{bmatrix} = \begin{bmatrix} -2 \\ -1/3 \\ -1 \\ +1 \end{bmatrix}.$$

转移矩阵的转置为

$$\mathbf{P}^{\top}_{S_{t+1}, A_{t+1} | S_t, A_t; \pi} = \begin{bmatrix} 1/4 & 3/4 & 0 & 0 \\ 1/12 & 1/4 & 5/9 & 1/9 \\ 3/16 & 9/16 & 5/24 & 1/24 \\ 0 & 0 & 5/6 & 1/6 \end{bmatrix}.$$

动作价值向量为

$$\mathbf{q}_{\pi} = \left(\mathbf{I} - \gamma \mathbf{P}^{\top}_{S_{t+1}, A_{t+1} | S_t, A_t; \pi}\right)^{-1} \mathbf{r}$$

$$= \left(\begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix} - \frac{4}{5} \begin{bmatrix} 1/4 & 3/4 & 0 & 0 \\ 1/12 & 1/4 & 5/9 & 1/9 \\ 3/16 & 9/16 & 5/24 & 1/24 \\ 0 & 0 & 5/6 & 1/6 \end{bmatrix}\right)^{-1} \begin{bmatrix} -2 \\ -1/3 \\ -1 \\ +1 \end{bmatrix}$$

$$= \begin{bmatrix} -161/33 \\ -314/99 \\ -85/22 \\ -20/11 \end{bmatrix}.$$

方法三：将表 2.6 中的策略、表 2.4 中的期望奖励和表 2.3 中的转移概率代入状态价值与动作价值之间的关系式中，我们将得到

$$v_{\pi}(\text{hungry}) = \frac{1}{4} q_{\pi}(\text{hungry, ignore}) + \frac{3}{4} q_{\pi}(\text{hungry, feed})$$

$$v_{\pi}(\text{full}) = \frac{5}{6} q_{\pi}(\text{full}, \text{ignore}) + \frac{1}{6} q_{\pi}(\text{full}, \text{feed})$$

$$q_{\pi}(\text{hungry}, \text{ignore}) = -2 + \frac{4}{5} \left( 1 v_{\pi}(\text{hungry}) + 0 v_{\pi}(\text{full}) \right)$$

$$q_{\pi}(\text{hungry}, \text{feed}) = -\frac{1}{3} + \frac{4}{5} \left( \frac{1}{3} v_{\pi}(\text{hungry}) + \frac{2}{3} v_{\pi}(\text{full}) \right)$$

$$q_{\pi}(\text{full}, \text{ignore}) = -1 + \frac{4}{5} \left( \frac{3}{4} v_{\pi}(\text{hungry}) + \frac{1}{4} v_{\pi}(\text{full}) \right)$$

$$q_{\pi}(\text{full}, \text{feed}) = +1 + \frac{4}{5} \left( 0 v_{\pi}(\text{hungry}) + 1 v_{\pi}(\text{full}) \right).$$

求解此方程组将得到

$$v_{\pi}(\text{hungry}) = -\frac{475}{132}, \quad v_{\pi}(\text{full}) = -\frac{155}{44}$$

$$q_{\pi}(\text{hungry}, \text{ignore}) = -\frac{161}{33}, \quad q_{\pi}(\text{hungry}, \text{feed}) = -\frac{314}{99}$$

$$q_{\pi}(\text{full}, \text{ignore}) = -\frac{85}{22}, \quad q_{\pi}(\text{full}, \text{feed}) = -\frac{20}{11}.$$

所有这三种方法都得到了表 2.13 中的状态价值和表 2.14 中的动作价值。

**表 2.13** 由表 2.2 和 2.6 推导出的状态价值。

| $s$ | $v_{\pi}(s)$ |
|---|---|
| hungry | $-475/132$ |
| full | $-155/44$ |

**表 2.14** 由表 2.2 和 2.6 推导出的动作价值。

| $s$ | $a$ | $q_{\pi}(s, a)$ |
|---|---|---|
| hungry | ignore | $-161/33$ |
| hungry | feed | $-314/99$ |
| full | ignore | $-85/22$ |
| full | feed | $-20/11$ |

整个价值计算过程仅使用了策略和动态特性的信息。它没有使用初始状态分布的信息。因此，初始状态分布对价值没有影响。

### 2.2.4 使用价值计算初始期望回报

本节展示如何使用价值来计算初始期望回报。

$t = 0$ 时的期望回报可以通过以下公式计算

$$g_{\pi} = \mathbb{E}_{S_0 \sim p_{S_0}} [v_{\pi}(S_0)].$$

它也可以用向量形式表示：

$$g_{\pi} = \mathbf{p}_{S_0}^{\top} \mathbf{v}_{\pi},$$

其中 $\mathbf{v}_{\pi} = (v_{\pi}(s) : s \in \mathcal{S})^{\top}$ 是状态价值向量，$\mathbf{p}_{S_0} = (p_{S_0}(s) : s \in \mathcal{S})^{\top}$ 是初始状态分布向量。

*示例 2.10 (Feed and Full)* 从表 2.2 和 2.6 出发，我们可以得到 $t = 0$ 时的期望回报为

$$g_{\pi} = \frac{1}{2} \left( -\frac{475}{132} \right) + \frac{1}{2} \left( -\frac{155}{44} \right) = -\frac{235}{66}.$$

### 2.2.5 策略的偏序与策略改进

我们可以基于价值的定义为策略定义一个偏序。一种偏序版本基于状态价值：对于两个策略 $\pi$ 和 $\pi'$，如果对于所有状态 $s \in \mathcal{S}$ 都有 $v_{\pi}(s) \leq v_{\pi'}(s)$ 成立，我们称策略 $\pi$ 不差于策略 $\pi'$，记为 $\pi \preccurlyeq \pi'$。

*示例 2.11 (Feed and Full)* 考虑表 2.2 中的动态特性和折扣因子 $\gamma = \frac{4}{5}$。我们已知，对于表 2.6 中的策略，状态价值如表 2.13 所示。我们可以使用类似的方法得到表 2.7 中所示策略的状态价值，如表 2.15 所示。比较这两个策略的状态价值，我们知道表 2.7 中所示的策略优于表 2.6 中所示的策略。

**表 2.15** 由表 2.2 和 2.7 推导出的状态价值。

| $s$ | $v_{\pi}(s)$ |
|---|---|
| hungry | 35/11 |
| full | 5 |

现在我们准备学习策略改进定理。策略改进定理有许多版本。一个著名的版本如下：

**策略改进定理：** 对于两个策略 $\pi$ 和 $\pi'$，如果

$$v_{\pi}(s) \leq \sum_{a} \pi'(a|s) q_{\pi}(s, a), \quad s \in \mathcal{S}$$

即

$$v_{\pi}(s) \leq \mathbb{E}_{A \sim \pi'(s)} [q_{\pi}(s, A)], \quad s \in \mathcal{S}$$

那么 $\pi \leqslant \pi'$，即

$$v_{\pi}(s) \leq v_{\pi'}(s), \quad s \in \mathcal{S}.$$

此外，如果存在一个状态 $s \in \mathcal{S}$ 使得前一个不等式成立，那么也存在一个状态 $s \in \mathcal{S}$ 使得后一个不等式也成立。（证明：由于

$$v_{\pi}(s) = \mathbb{E}_{\pi'} [v_{\pi}(s)] = \mathbb{E}_{\pi'} [v_{\pi}(S_t) | S_t = s], \quad s \in \mathcal{S},$$

$$\mathbb{E}_{A \sim \pi'(s)} [q_{\pi}(s, A)] = \mathbb{E}_{A_t \sim \pi'(s)} [\mathbb{E}_{\pi'} [q_{\pi}(S_t, A_t) | S_t = s]]$$

$$= \mathbb{E}_{\pi'} [q_{\pi}(S_t, A_t) | S_t = s], \quad s \in \mathcal{S},$$

前一个不等式等价于

$$v_{\pi}(s) = \mathbb{E}_{\pi'} [v_{\pi}(S_t) | S_t = s] \leq \mathbb{E}_{\pi'} [q_{\pi}(S_t, A_t) | S_t = s], \quad s \in \mathcal{S},$$

其中期望是对从状态 $S_t = s$ 开始并随后由策略 $\pi'$ 驱动的轨迹取的。此外，我们有

$$\mathbb{E}_{\pi'} [v_{\pi}(S_{t+\tau}) | S_t = s]$$

$$= \mathbb{E}_{\pi'} [\mathbb{E}_{\pi'} [v_{\pi}(S_{t+\tau}) | S_{t+\tau}] | S_t = s]$$

$$\leq \mathbb{E}_{\pi'} [\mathbb{E}_{\pi'} [q_{\pi}(S_{t+\tau}, A_{t+\tau}) | S_{t+\tau}] | S_t = s]$$

$$= \mathbb{E}_{\pi'} [q_{\pi}(S_{t+\tau}, A_{t+\tau}) | S_t = s], \quad s \in \mathcal{S}, \tau = 0, 1, 2, \ldots$$

考虑到

$$\mathbb{E}_{\pi'} [q_{\pi}(S_{t+\tau}, A_{t+\tau}) | S_t = s] = \mathbb{E}_{\pi'} [R_{t+\tau+1} + \gamma v_{\pi}(S_{t+\tau+1}) | S_t = s]$$

$$s \in \mathcal{S}, \tau = 0, 1, 2, \ldots$$

因此，

$$\mathbb{E}_{\pi'} [v_{\pi}(S_{t+\tau}) | S_t = s] \leq \mathbb{E}_{\pi'} [R_{t+\tau+1} + \gamma v_{\pi}(S_{t+\tau+1}) | S_t = s]$$

$$s \in \mathcal{S}, \tau = 0, 1, 2, \ldots$$

所以，

$$v_{\pi}(s) = \mathbb{E}_{\pi'} [v_{\pi}(S_t) | S_t = s]$$

$$\leq \mathbb{E}_{\pi'} [R_{t+1} + \gamma v_{\pi}(S_{t+1}) | S_t = s]$$

$$\leq \mathbb{E}_{\pi'} [R_{t+1} + \gamma \mathbb{E}_{\pi'} [R_{t+2} + \gamma v_{\pi}(S_{t+2}) | S_t = s] | S_t = s]$$

$$\leq \mathrm{E}_{\pi'}\left[R_{t+1}+\gamma R_{t+2}+\gamma^{2} R_{t+3}+\gamma^{3} v_{\pi}\left(S_{t+3}\right) \mid S_{t}=s\right]$$

$$\cdots$$

$$\leq \mathrm{E}_{\pi'}\left[R_{t+1}+\gamma R_{t+2}+\gamma^{2} R_{t+3}+\gamma^{3} R_{t+4}+\cdots \mid S_{t}=s\right]$$

$$=\mathrm{E}_{\pi'}\left[G_{t} \mid S_{t}=s\right]$$

$$=v_{\pi'}(s), \quad s \in \mathcal{S}.$$

（不等式的证明类似。）

> **注意**
>
> 上述证明使用了期望的许多性质。阅读证明时，请务必理解每个期望是对什么求期望，并理解期望的应用。类似的证明方法在强化学习中很有用。

策略改进定理告诉我们，对于任意策略 $\pi$，如果存在一个状态-动作对 $(s', a')$，使得 $\pi(a'|s') > 0$ 且 $q_{\pi}(s', a') < \max_{a} q_{\pi}(s', a)$，我们可以构造一个新的确定性策略 $\pi'$，该策略在状态 $s'$ 采取动作 $\arg \max_{a} q_{\pi}(s', a)$（如果多个动作达到最大值，我们可以任选一个），并在除 $s'$ 以外的状态采取与 $\pi$ 相同的动作。我们可以验证，

$$v(s') = \sum_{a \in \mathcal{A}} \pi(a|s') q_{\pi}(s', a) < \sum_{a \in \mathcal{A}} \pi'(a|s') q_{\pi}(s', a)$$

$$v(s) = \sum_{a \in \mathcal{A}} \pi(a|s) q_{\pi}(s, a) = \sum_{a \in \mathcal{A}} \pi'(a|s) q_{\pi}(s, a), \quad s \neq s'.$$

因此，策略 $\pi$ 和策略 $\pi'$ 满足策略改进定理的条件。通过这种方式，我们可以将策略 $\pi$ 改进为一个更好的策略 $\pi'$。

### 算法 2.1 检查策略是否最优。

```
输入：策略的动作值 $q_{\pi}$。
输出：一个指示符，表明该策略是否最优。

1. 对于每个状态-动作对 $s \in \mathcal{S}, a \in \mathcal{A}(s)$，
   1.1. 如果 $\pi(a|s) > 0$ 且 $q_{\pi}(s, a) < \max_{a' \in \mathcal{A}} q_{\pi}(s, a')$，则意味着该策略不是最优的，可以进一步改进。
2. 如果在步骤 1 中没有找到这样的状态-动作对，则该策略是最优的，无法改进。
```

### 算法 2.2 策略改进。

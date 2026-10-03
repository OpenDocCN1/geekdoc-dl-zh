
如果初始观测 $O_0$ 是平凡的，则初始状态分布 $b_0$ 等于初始状态 $S_0$ 的分布。否则，我们可以从 $O_0$ 获得初始信息。

- 动态：使用转移概率 $\Pr[B_{t+1} = b' | B_t = b, A_t = a]$

$= \sum_{o \in O} \Pr[B_{t+1} = b', O_{t+1} = o | B_t = b, A_t = a]$

$= \sum_{o \in O} \Pr[B_{t+1} = b' | B_t = b, A_t = a, O_{t+1} = o] \Pr[O_{t+1} = o | B_t = b, A_t = a]$

$= \sum_{o \in O} \mathbb{1}_{[b' = u(b, a, o)]} \omega(o | b, a)$

$= \sum_{o \in O: b' = u(b, a, o)} \omega(o | b, a), \quad b \in \mathcal{B}, a \in \mathcal{A}, b' \in \mathcal{B}^+$.

这也可以写成

$\Pr[B_{t+1} = b' | B_t = b, A_t = a]$

$= \sum_{o \in O: b' = u(b, a, o)} \sum_{s'} o(o | a, s') \sum_{s} p(s' | s, a) b(s), \quad b \in \mathcal{B}, a \in \mathcal{A}, b' \in \mathcal{B}^+$.

我们还可以得到如下量

$r(b, a) \stackrel{\text{def}}{=} \mathbb{E}_{\pi}[R_{t+1} | B_t = b, A_t = a] = \sum_{s} r(s, a) b(s), \quad b \in \mathcal{B}, a \in \mathcal{A}$.

## 示例 15.6（老虎）

任务“老虎”如表 15.8 所示。

### 表 15.8 任务“老虎”中的 $r(b, a)$

| $b$ | $a$ | $r(b, a)$ |
| :--- | :--- | :--- |
| $(b_{\text{left}}, b_{\text{right}})^\top$ | $a_{\text{left}}$ | $+10b_{\text{left}} - 100b_{\text{right}}$ |
| $(b_{\text{left}}, b_{\text{right}})^\top$ | $a_{\text{right}}$ | $-100b_{\text{left}} + 10b_{\text{right}}$ |
| $(b_{\text{left}}, b_{\text{right}})^\top$ | $a_{\text{listen}}$ | $-1$ |

可以证明，如果智能体从一个情节开始到情节中的某个特定时间，观察到了 $c_{\text{left}}$ 次观测 $o_{\text{left}}$ 和 $c_{\text{right}}$ 次观测 $o_{\text{right}}$，那么信念为 $\frac{1}{0.85^{\Delta c} + 0.15^{\Delta c}} \begin{pmatrix} 0.85^{\Delta c} \\ 0.15^{\Delta c} \end{pmatrix}$，其中 $\Delta c = c_{\text{left}} - c_{\text{right}}$。

证明：我们可以使用数学归纳法。开始时，$c_{\text{left}} = c_{\text{right}} = 0$。初始信念 $(0.5, 0.5)^\top$ 满足假设。现在我们假设在某一步信念变为 $\begin{pmatrix} b_{\text{left}} \\ b_{\text{right}} \end{pmatrix} = \frac{1}{0.85^{\Delta c} + 0.15^{\Delta c}} \begin{pmatrix} 0.85^{\Delta c} \\ 0.15^{\Delta c} \end{pmatrix}$。如果下一个观测是 $o_{\text{left}}$，信念更新为

$$\frac{1}{0.85b_{\text{left}} + 0.15b_{\text{right}}} \begin{pmatrix} 0.85b_{\text{left}} \\ 0.15b_{\text{right}} \end{pmatrix} = \frac{1}{0.85 \times 0.85^{\Delta c} + 0.15 \times 0.15^{\Delta c}} \begin{pmatrix} 0.85 \times 0.85^{\Delta c} \\ 0.15 \times 0.15^{\Delta c} \end{pmatrix} = \frac{1}{0.85^{\Delta c+1} + 0.15^{\Delta c+1}} \begin{pmatrix} 0.85^{\Delta c+1} \\ 0.15^{\Delta c+1} \end{pmatrix}$$

这满足假设。如果下一个观测是 $o_{\text{right}}$，信念更新为

$$\frac{1}{0.85b_{\text{left}} + 0.15b_{\text{right}}} \begin{pmatrix} 0.85b_{\text{left}} \\ 0.15b_{\text{right}} \end{pmatrix} = \frac{1}{0.15 \times 0.85^{\Delta c} + 0.85 \times 0.15^{\Delta c}} \begin{pmatrix} 0.15 \times 0.85^{\Delta c} \\ 0.85 \times 0.15^{\Delta c} \end{pmatrix} = \frac{1}{0.85^{\Delta c-1} + 0.15^{\Delta c-1}} \begin{pmatrix} 0.85^{\Delta c-1} \\ 0.15^{\Delta c-1} \end{pmatrix}$$

这也满足假设。证明完成。

在任务“老虎”中，智能体对状态的猜测可以完全由 $\Delta c$ 指定。因此，我们也可以使用 $\Delta c$ 来量化信念。使用这种方式，信念是一个整数，信念空间 $\mathcal{B}$ 是整数集。这种信念 MDP 如图 15.3 所示。

![](img/2fd8c6f6a8bc79409a29878da081a142_522_0.png)

**图 15.3** 任务“老虎”的信念 MDP。信念状态圆圈中的数字是 $\Delta c$。图中未描绘奖励。

在信念 MDP 中，智能体根据信念选择动作。因此，智能体的策略是 $\pi : \mathcal{B} \times \mathcal{A} \rightarrow \mathbb{R}$：

$\pi(a|b) \stackrel{\text{def}}{=} \Pr[A_t = a | B_t = b], \quad b \in \mathcal{B}, a \in \mathcal{A}$.

### 15.5.4 信念值

信念 MDP 有其自身的状态值和动作值。以折扣回报设置为例，给定策略 $\pi : \mathcal{B} \rightarrow \mathcal{A}$，我们可以如下定义折扣回报信念值：

- 信念状态值 $v_\pi(b)$：

$$v_\pi(b) \stackrel{\text{def}}{=} \mathrm{E}_\pi[G_t | B_t = b], \quad b \in \mathcal{B}.$$

- 信念动作值 $q_\pi(b, a)$：

$$q_\pi(b, a) \stackrel{\text{def}}{=} \mathrm{E}_\pi[G_t | B_t = b], \quad b \in \mathcal{B}, a \in \mathcal{A}.$$

由于策略 $\pi$ 也是原始 POMDP 的策略，这里的信念状态值和信念动作值也可以视为原始 POMDP 的信念状态值和信念动作值。

信念值之间的关系包括：

- 使用时间 $t$ 的信念动作值来备份时间 $t$ 的信念状态值：

$$v_\pi(b) = \sum_a \pi(a|b) q_\pi(b, a), \quad b \in \mathcal{B}.$$

证明：

$$v_\pi(b) = \mathrm{E}_\pi[G_t | B_t = b]$$

$$= \sum_g g \Pr[G_t = g | B_t = b]$$

$$= \sum_g g \sum_a \Pr[G_t = g, A_t = a | B_t = b]$$

$$= \sum_g g \sum_a \Pr[A_t = a | B_t = b] \Pr[G_t = g | B_t = b, A_t = a]$$

$$= \sum_a \Pr[A_t = a | B_t = b] \sum_g g \Pr[G_t = g | B_t = b, A_t = a]$$

$$= \sum_a \Pr[A_t = a | B_t = b] \mathrm{E}_\pi[G_t | B_t = b, A_t = a]$$

$$= \sum_a \pi(a|b) q_\pi(b, a).$$

证明完成。

- 使用时间 $t+1$ 的信念状态值来备份时间 $t$ 的信念动作值：

$q_{\pi}(b, a) = r(b, a) + \gamma \sum_{o} \omega(o|b, a) v_{\pi}(\mathbf{u}(b, a, o)), \quad b \in \mathcal{B}, a \in \mathcal{A}$.

证明：

$\begin{aligned} \mathrm{E}_{\pi}\left[G_{t+1} \mid B_{t}=b, A_{t}=a\right] &= \sum_{g} g \operatorname{Pr}\left[G_{t+1}=g \mid B_{t}=b, A_{t}=a\right] \\ &= \sum_{g} g \sum_{o, b'} \operatorname{Pr}\left[B_{t+1}=b', O_{t+1}=o, G_{t+1}=g \mid B_{t}=b, A_{t}=a\right] \\ &= \sum_{g} g \sum_{o, b'} \operatorname{Pr}\left[B_{t+1}=b' \mid B_{t}=b, A_{t}=a, O_{t+1}=o\right] \\ & \quad \operatorname{Pr}\left[O_{t+1}=o \mid B_{t}=b, A_{t}=a\right] \\ & \quad \operatorname{Pr}\left[G_{t+1}=g \mid B_{t}=b, A_{t}=a, B_{t+1}=b', O_{t+1}=o\right] \\ &= \sum_{o, b'} \operatorname{Pr}\left[B_{t+1}=b' \mid B_{t}=b, A_{t}=a, O_{t+1}=o\right] \\ & \quad \operatorname{Pr}\left[O_{t+1}=o \mid B_{t}=b, A_{t}=a\right] \\ & \quad \sum_{g} g \operatorname{Pr}\left[G_{t+1}=g \mid B_{t}=b, A_{t}=a, B_{t+1}=b', O_{t+1}=o\right] \\ &= \sum_{o, b'} 1_{\left[b'=\mathbf{u}(b, a, o)\right]} \operatorname{Pr}\left[O_{t+1}=o \mid B_{t}=b, A_{t}=a\right] \\ & \quad \sum_{g} g \operatorname{Pr}\left[G_{t+1}=g \mid B_{t}=b, A_{t}=a, B_{t+1}=b', O_{t+1}=o\right]. \end{aligned}$

注意到 $\operatorname{Pr}\left[G_{t+1}=g \mid B_{t}=b, A_{t}=a, B_{t+1}=b', O_{t+1}=o\right] = \operatorname{Pr}\left[G_{t+1}=g \mid B_{t+1}=b'\right]$ 且求和仅在 $b' = \mathbf{u}(b, a, o)$ 时非零，我们有

$\begin{aligned} \mathrm{E}_{\pi}\left[G_{t+1} \mid B_{t}=b, A_{t}=a\right] &= \sum_{o} \operatorname{Pr}\left[O_{t+1}=o \mid B_{t}=b, A_{t}=a\right] \sum_{g} g \operatorname{Pr}\left[G_{t+1}=g \mid B_{t+1}=\mathbf{u}(b, a, o)\right] \\ &= \sum_{o} \omega(o|b, a) v_{\pi}(\mathbf{u}(b, a, o)). \end{aligned}$

此外，

$\begin{aligned} q_{\pi}(b, a) &= \mathrm{E}_{\pi}\left[R_{t+1} \mid B_{t}=b, A_{t}=a\right] + \gamma \mathrm{E}_{\pi}\left[G_{t+1} \mid B_{t}=b, A_{t}=a\right] \\ &= r(b, a) + \gamma \sum_{o} \omega(o|b, a) v_{\pi}(\mathbf{u}(b, a, o)). \end{aligned}$

证明完成。

- 使用时间 $t + 1$ 的信念状态值来备份时间 $t$ 的信念状态值：

$$v_{\pi}(b) = \sum_{a} \pi(a|b) \left[ r(b, a) + \gamma \sum_{o} \omega(o|b, a) v_{\pi}(\mathbf{u}(b, a, o)) \right], \quad b \in \mathcal{B}.$$

- 使用时间 $t + 1$ 的信念动作值来备份时间 $t$ 的信念动作值：

$$q_{\pi}(b, a) = r(b, a) + \gamma \sum_{o} \omega(o|b, a) \sum_{a'} \pi(a'|\mathbf{u}(b, a, o)) q_{\pi}(\mathbf{u}(b, a, o), a'), \quad b \in \mathcal{B}, a \in \mathcal{A}.$$

- 最优信念状态值：

$$v_{*}(b) \stackrel{\text{def}}{=} \sup_{\pi} v_{\pi}(b), \quad b \in \mathcal{B}.$$

- 最优信念动作值：

$$q_{*}(b, a) \stackrel{\text{def}}{=} \sup_{\pi} q_{\pi}(b, a), \quad b \in \mathcal{B}, a \in \mathcal{A}.$$

- 使用时间 $t$ 的最优动作值来备份时间 $t$ 的最优状态值：

$$v_{*}(b) = \max_{a} q_{*}(b, a), \quad b \in \mathcal{B}.$$

- 使用时间 $t + 1$ 的最优状态值来备份时间 $t$ 的最优动作值：

$$q_{*}(b, a) = r(b, a) + \gamma \sum_{o} \omega(o|b, a) v_{*}(\mathbf{u}(b, a, o)), \quad b \in \mathcal{B}, a \in \mathcal{A}.$$

- 使用时间 $t + 1$ 的最优状态值来备份时间 $t$ 的最优状态值：

我们可以进一步定义最优值和最优策略。

为简单起见，我们总是假设最优值存在。

最优策略定义为

$$\pi_{*}(b) \stackrel{\text{def}}{=} \arg \max_{a} q_{*}(b, a), \quad b \in \mathcal{B}.$$

为简单起见，我们总是假设最优策略存在。

最优值之间的关系包括：$v_*(b) = \max_a \left[ r(b, a) + \gamma \sum_o \omega(o|b, a) v_*(\mathbf{u}(b, a, o)) \right], \quad b \in \mathcal{B}$.

- 使用时间 $t + 1$ 的最优动作值来反向推导时间 $t$ 的最优动作值：

$q_*(b, a) = r(b, a) + \gamma \sum_o \omega(o|b, a) \max_{a'} q_*(\mathbf{u}(b, a, o), a'), \quad b \in \mathcal{B}, a \in \mathcal{A}$.

### 示例 15.7（折扣老虎）

将折扣因子 $\gamma = 1$ 引入“老虎”任务，我们可以使用 VI（见第 15.6.2 节）得到该折扣 POMDP 的最优信念值和最优策略（见表 15.9）。

#### 表 15.9 任务“老虎”的折扣最优值和最优策略

| 信念 $\Delta c$ | 信念 $b$ | 最优信念动作值 $q_*(b, a_{\text{left}})$ | 最优信念动作值 $q_*(b, a_{\text{right}})$ | 最优信念动作值 $q_*(b, a_{\text{listen}})$ | 最优信念状态值 $v_*(b)$ | 最优策略 $\pi_*(b)$ |
|---|---|---|---|---|---|---|


# 2.2.2 状态值与动作值的回溯

其中，列向量 $\mathbf{v}_{\pi} = (v_{\pi}(s) : s \in \mathcal{S})^{\top}$ 包含 $|\mathcal{S}|$ 个元素，列向量 $\mathbf{r}_{\pi} = (r_{\pi}(s) : s \in \mathcal{S})^{\top}$ 包含 $|\mathcal{S}|$ 个元素，单步转移矩阵的转置 $\mathbf{P}_{S_{t+1}|S_t;\pi}^{\top}$ 是一个 $|\mathcal{S}| \times |\mathcal{S}|$ 的矩阵。回溯图如图 2.5(a) 所示。

- 使用时间 $t + 1$ 的动作值来表示时间 $t$ 的动作值：

$$q_{\pi}(s, a)$$

$$= r(s, a) + \gamma \sum_{s' \in \mathcal{S}, a' \in \mathcal{A}} p_{\pi}(s', a'|s, a)q_{\pi}(s', a')$$

$$= \sum_{s' \in \mathcal{S}, r \in \mathcal{R}} p(s', r|s, a) \left[ r + \gamma \sum_{a' \in \mathcal{A}} \pi(a'|s')q_{\pi}(s', a') \right], \quad s \in \mathcal{S}, a \in \mathcal{A}(s).$$

它可以重写为

$$q_{\pi}(S_t, A_t) = \mathrm{E}_{\pi}\left[R_{t+1} + \gamma q_{\pi}(S_{t+1}, A_{t+1})\right].$$

其向量形式为

$$\mathbf{q}_{\pi} = \mathbf{r} + \gamma \mathbf{P}_{S_{t+1}, A_{t+1}|S_t, A_t;\pi}^{\top} \mathbf{q}_{\pi},$$

其中，列向量 $\mathbf{q}_{\pi} = (q_{\pi}(s, a) : (s, a) \in \mathcal{S} \times \mathcal{A})^{\top}$ 包含 $|\mathcal{S}||\mathcal{A}|$ 个元素，列向量 $\mathbf{r} = (r(s, a) : (s, a) \in \mathcal{S} \times \mathcal{A})^{\top}$ 包含 $|\mathcal{S}||\mathcal{A}|$ 个元素，单步转移矩阵的转置 $\mathbf{P}_{S_{t+1}, A_{t+1}|S_t, A_t;\pi}^{\top}$ 是一个 $|\mathcal{S}||\mathcal{A}| \times |\mathcal{S}||\mathcal{A}|$ 的矩阵。回溯图如图 2.5(b) 所示。

> **注意**
>
> 本书的大部分内容不会使用向量表示。有时当它能使事情变得简单得多时，我们仍会使用它。理想情况下，我们需要理解这种表示。

![](img/2fd8c6f6a8bc79409a29878da081a142_61_0.png)

**图 2.5** 状态值和动作值回溯自身。

## 2.2.3 计算值

本节介绍在给定环境和策略的数学表述下计算值的方法。我们还将证明值不依赖于初始状态分布。

为简单起见，本小节仅考虑有限 MDP。

在上一节中，我们已经了解了策略值之间的关系。我们可以利用这些关系得到一个方程组来计算值。贝尔曼期望方程的向量表示对于状态值和动作值都具有 $\mathbf{x}_\pi = \mathbf{r}_\pi + \gamma \mathbf{P}_\pi^\top \mathbf{x}_\pi$ 的形式。由于 $\mathbf{I} - \gamma \mathbf{P}_\pi^\top$ 通常是可逆的，我们可以使用 $\mathbf{x}_\pi = (\mathbf{I} - \gamma \mathbf{P}_\pi^\top)^{-1} \mathbf{r}_\pi$ 来求解值。

**方法一**：首先将期望奖励 $r_\pi(s)$ ($s \in \mathcal{S}$)、转移概率 $p_\pi(s'|s)$ ($s, s' \in \mathcal{S}$) 和折扣因子 $\gamma$ 代入状态值贝尔曼期望方程，得到状态值 $v_\pi(s)$ ($s \in \mathcal{S}$)。然后使用得到的状态值 $v_\pi(s)$ ($s \in \mathcal{S}$) 以及期望奖励 $r(s, a)$ ($s \in \mathcal{S}, a \in \mathcal{A}$)、转移概率 $p(s'|s, a)$ ($s \in \mathcal{S}, a \in \mathcal{A}, s' \in \mathcal{S}$) 和折扣因子 $\gamma$ 来计算动作值 $q_\pi(s, a)$ ($s \in \mathcal{S}, a \in \mathcal{A}$)。这种方法可以用向量形式表示如下：首先将 $\mathbf{r}_\pi = (r_\pi(s) : s \in \mathcal{S})^\top$ 和 $\mathbf{P}_{S_{t+1}|S_t; \pi}^\top = (p_\pi(s'|s) : s \in \mathcal{S}, s' \in \mathcal{S})$ 代入 $\mathbf{v}_\pi = (\mathbf{I} - \gamma \mathbf{P}_{S_{t+1}|S_t; \pi}^\top)^{-1} \mathbf{r}_\pi$ 得到状态值向量 $\mathbf{v}_\pi = (v_\pi(s) : s \in \mathcal{S})^\top$。然后将 $\mathbf{r} = (r(s, a) : (s, a) \in \mathcal{S} \times \mathcal{A})^\top$、$\mathbf{P}_{S_{t+1}|S_t, A_t}^\top = (p(s'|s, a) : (s, a) \in \mathcal{S} \times \mathcal{A}, s' \in \mathcal{S})$ 和状态值向量代入 $\mathbf{q}_\pi = \mathbf{r} + \gamma \mathbf{P}_{S_{t+1}|S_t, A_t}^\top \mathbf{v}_\pi$ 得到动作值向量 $\mathbf{q}_\pi = (q_\pi(s, a) : (s, a) \in \mathcal{S} \times \mathcal{A})^\top$。

**方法二**：首先将期望奖励 $r(s, a)$ ($s \in \mathcal{S}, a \in \mathcal{A}$)、转移概率 $p_\pi(s', a'|s, a)$ ($s \in \mathcal{S}, a \in \mathcal{A}, s' \in \mathcal{S}, a' \in \mathcal{A}$) 和折扣因子 $\gamma$ 代入动作值贝尔曼期望方程，得到动作值 $q_\pi(s, a)$ ($s \in \mathcal{S}, a \in \mathcal{A}$)。然后使用得到的动作值 $q_\pi(s, a)$ ($s \in \mathcal{S}$) 和策略 $\pi(a|s)$ ($s \in \mathcal{S}, a \in \mathcal{A}$) 来计算状态值 $v_\pi(s)$ ($s \in \mathcal{S}$)。这种方法可以用向量形式表示如下：首先将 $\mathbf{r} = (r(s, a) : (s, a) \in \mathcal{S} \times \mathcal{A})^\top$ 和 $\mathbf{P}_{S_{t+1}, A_{t+1}|S_t, A_t; \pi}^\top = (p_\pi(s', a'|s, a) : (s, a) \in \mathcal{S} \times \mathcal{A}, (s', a') \in \mathcal{S} \times \mathcal{A})$ 代入 $\mathbf{q}_{\pi} = \left(\mathbf{I} - \gamma \mathbf{P}_{S_{t+1}, A_{t+1} | S_t, A_t; \pi}^{\top}\right)^{-1} \mathbf{r}$ 得到动作值向量 $\mathbf{q}_{\pi} = (q_{\pi}(s, a) : (s, a) \in \mathcal{S} \times \mathcal{A})^{\top}$。然后将 $\pi(a|s)$ ($s \in \mathcal{S}, a \in \mathcal{A}$) 和动作值代入 $v_{\pi}(s) = \sum_{a} \pi(a|s) q_{\pi}(s, a)$ ($s \in \mathcal{S}$) 得到状态值 $v_{\pi}(s)$ ($s \in \mathcal{S}$)。

还有其他方法。例如，我们可以将策略 $\pi(a|s)$ ($s \in \mathcal{S}, a \in \mathcal{A}$)、期望奖励 $r(s, a)$ ($s \in \mathcal{S}, a \in \mathcal{A}$)、转移概率 $p(s'|s, a)$ ($s \in \mathcal{S}, a \in \mathcal{A}, s' \in \mathcal{S}$) 和折扣因子 $\gamma$ 全部代入状态值和动作值相互表示的关系中，并从一个线性方程组中同时计算状态值 $v_{\pi}(s)$ ($s \in \mathcal{S}$) 和动作值 $q_{\pi}(s, a)$ ($s \in \mathcal{S}, a \in \mathcal{A}$)。

### 示例 2.9（喂食与饱腹）

在表 2.2 和 2.6 的例子中，设置折扣因子 $\gamma = \frac{4}{5}$。我们可以使用三种方法得到值。

**方法一**：将表 2.12 中的期望奖励、表 2.10 中的转移概率和折扣因子代入状态值贝尔曼期望方程，我们将得到

$$v_{\pi}(\text{hungry}) = -\frac{3}{4} + \frac{4}{5} \left( \frac{1}{2} v_{\pi}(\text{hungry}) + \frac{15}{24} v_{\pi}(\text{full}) \right)$$

$$v_{\pi}(\text{full}) = -\frac{2}{3} + \frac{4}{5} \left( \frac{1}{2} v_{\pi}(\text{hungry}) + \frac{9}{24} v_{\pi}(\text{full}) \right).$$

解这个方程组得到状态值

$$v_{\pi}(\text{hungry}) = -\frac{475}{132}, \quad v_{\pi}(\text{full}) = -\frac{155}{44}.$$

将这些状态值、表 2.4 中的期望奖励、表 2.3 中的转移概率和折扣因子代入使用状态值回溯动作值的关系中，我们将得到

$$q_{\pi}(\text{hungry}, \text{ignore}) = -2 + \frac{4}{5} \left( 1 \left( -\frac{475}{132} \right) + 0 \left( -\frac{155}{44} \right) \right) = -\frac{161}{33},$$

$$q_{\pi}(\text{hungry}, \text{feed}) = -\frac{1}{3} + \frac{4}{5} \left( \frac{1}{3} \left( -\frac{475}{132} \right) + \frac{2}{3} \left( -\frac{155}{44} \right) \right) = -\frac{314}{99},$$

$$q_{\pi}(\text{full}, \text{ignore}) = -1 + \frac{4}{5} \left( \frac{3}{4} \left( -\frac{475}{132} \right) + \frac{1}{4} \left( -\frac{155}{44} \right) \right) = -\frac{85}{22},$$

$$q_{\pi}(\text{full}, \text{feed}) = +1 + \frac{4}{5} \left( 0 \left( -\frac{475}{132} \right) + 1 \left( -\frac{155}{44} \right) \right) = -\frac{20}{11}.$$

计算步骤可以用向量形式表示如下：奖励向量为

$$\mathbf{r}_{\pi} = \begin{bmatrix} r_{\pi}(\text{hungry}) \\ r_{\pi}(\text{full}) \end{bmatrix} = \begin{bmatrix} -3/4 \\ -2/3 \end{bmatrix}.$$

转移矩阵的转置为

$$\mathbf{P}_{S_{t+1}|S_t;\pi}^{\top} = \begin{bmatrix} p_{\pi}(\text{hungry}|\text{hungry}) & p_{\pi}(\text{full}|\text{hungry}) \\ p_{\pi}(\text{hungry}|\text{full}) & p_{\pi}(\text{full}|\text{full}) \end{bmatrix} = \begin{bmatrix} 1/2 & 1/2 \\ 5/8 & 3/8 \end{bmatrix}.$$

状态价值向量为

$$\mathbf{v}_{\pi} = \left(\mathbf{I} - \gamma \mathbf{P}_{S_{t+1}|S_t;\pi}^{\top}\right)^{-1} \mathbf{r}_{\pi}$$

$$= \left(\begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} - \frac{4}{5} \begin{bmatrix} 1/2 & 1/2 \\ 5/8 & 3/8 \end{bmatrix}\right)^{-1} \begin{bmatrix} -3/4 \\ -2/3 \end{bmatrix} = \begin{bmatrix} -475/132 \\ -155/44 \end{bmatrix}.$$

动作价值向量为

$$\mathbf{q}_{\pi} = \mathbf{r} + \gamma \mathbf{P}_{S_{t+1}|S_t, A_t}^{\top} \mathbf{v}_{\pi} = \begin{bmatrix} -2 \\ -1/3 \\ -1 \\ +1 \end{bmatrix} + \frac{4}{5} \begin{bmatrix} 1 & 0 \\ 1/3 & 2/3 \\ 3/4 & 1/4 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} -475/132 \\ -155/44 \end{bmatrix} = \begin{bmatrix} -161/33 \\ -314/99 \\ -85/22 \\ -20/11 \end{bmatrix}.$$

**方法二**：将表 2.4 中的期望奖励和表 2.3 中的转移概率代入动作价值贝尔曼期望方程，我们有

$$q_{\pi}(\text{hungry}, \text{ignore}) = -2 + \frac{4}{5} \left( \frac{1}{4} q_{\pi}(\text{hungry}, \text{ignore}) + \frac{1}{12} q_{\pi}(\text{hungry}, \text{feed}) + \frac{3}{16} q_{\pi}(\text{full}, \text{ignore}) + 0 q_{\pi}(\text{full}, \text{feed}) \right)$$

$$q_{\pi}(\text{hungry}, \text{feed}) = -\frac{1}{3} + \frac{4}{5} \left( \frac{3}{4} q_{\pi}(\text{hungry}, \text{ignore}) + \frac{1}{4} q_{\pi}(\text{hungry}, \text{feed}) + \frac{9}{16} q_{\pi}(\text{full}, \text{ignore}) + 0 q_{\pi}(\text{full}, \text{feed}) \right)$$

$$q_{\pi}(\text{full}, \text{ignore}) = -1 + \frac{4}{5} \left( 0 q_{\pi}(\text{hungry}, \text{ignore}) + \frac{5}{9} q_{\pi}(\text{hungry}, \text{feed}) + \frac{5}{24} q_{\pi}(\text{full}, \text{ignore}) + \frac{5}{6} q_{\pi}(\text{full}, \text{feed}) \right)$$

$$q_{\pi}(\text{full}, \text{feed}) = +1 + \frac{4}{5} \left( 0 q_{\pi}(\text{hungry}, \text{ignore}) + \frac{1}{9} q_{\pi}(\text{hungry}, \text{feed}) + \frac{1}{24} q_{\pi}(\text{full}, \text{ignore}) + \frac{1}{6} q_{\pi}(\text{full}, \text{feed}) \right).$$

求解这个方程组，我们将得到

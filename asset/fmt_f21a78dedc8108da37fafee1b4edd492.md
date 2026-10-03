
# 8.3.1 最优控制律推导

首先，定义哈密顿函数如下：

$$H(x, V_a, \omega_c) = \mathbf{L}_1(\xi) + \omega_c \mathbf{L}_2(\xi) + S\omega_c^2 \quad (8.30)$$

展开后得到：

$$\quad + \mathbf{V}_\mathbf{x}^T (w_c g(x) + f(x, V_a, R_0))$$

$$\quad = \mathbf{L}_1(\xi) + \omega_c \mathbf{L}_2(\xi) + S\omega_c^2 + \frac{\partial V}{\partial i_L} \left( \frac{-v_C \omega_c}{L} \right)$$

$$\quad + \frac{\partial V}{\partial v_C} \left( \frac{1}{C} i_L \omega_c + \frac{V_a i_L - R_L i_L^2}{v_C C} - \frac{v_C}{R_0 C} \right)$$

$$\quad = \mathbf{L}_1(\xi) + \omega_c \mathbf{L}_2(\xi) + S\omega_c^2$$

$$\quad + p \left( \frac{\partial V_a}{\partial i_L} i_L + V_a \right) \left( \frac{\partial^2 V_a}{\partial i_L^2} i_L + 2 \frac{\partial V_a}{\partial i_L} \right) \left( \frac{-v_C \omega_c}{L} \right).$$

然后，通过求解以下方程，获得最小化给定哈密顿量的最优控制律：

$$\frac{\partial H(x, V_a, \omega_c)}{\partial \omega_c} = \mathbf{L}_2(\xi) + 2\omega_c S$$

$$\quad + p \left( \frac{\partial V_a}{\partial i_L} i_L + V_a \right) \left( \frac{\partial^2 V_a}{\partial i_L^2} i_L + 2 \frac{\partial V_a}{\partial i_L} \right) \left( \frac{-v_C}{L} \right) = 0.$$

因此，最优控制律由下式给出：

$$\omega_c^* = \frac{-1}{2S} \left[ \mathbf{L}_2(\xi) \quad (8.31)$$

$$\quad + p \left( \frac{\partial V_a}{\partial i_L} i_L + V_a \right) \left( \frac{\partial^2 V_a}{\partial i_L^2} i_L + 2 \frac{\partial V_a}{\partial i_L} \right) \left( \frac{-v_C}{L} \right) \right].$$

为了简化计算，定义了一个中间函数 $\bar{\xi}$，如 (8.25) 所示，由此方程 (8.31) 和 (8.31) 变为

$$H(x, V_a, \omega_c) = \mathbf{L}_1(\xi) + \omega_c (\mathbf{L}_2(\xi) - p\xi\bar{\xi}) + S\omega_c^2,$$

$$\omega_c^* = \frac{-1}{2S} (\mathbf{L}_2(\xi) - p\xi\bar{\xi}), \quad (8.32)$$

分别。此外，将 $\omega_c^*$ 代入 Hamilton–Jacobi–Bellman (HJB) 方程可得

$$\inf_{\omega_c(\cdot) \in \Gamma} \{H(x, V_a, \omega_c)\} = H(x, V_a, \omega_c^*) \quad (8.33)$$

$$= \mathbf{L}_1(\xi) - \frac{1}{2S}(\mathbf{L}_2(\xi) - p\xi\bar{\xi})^2 + \frac{1}{4S}(\mathbf{L}_2(\xi) - p\xi\bar{\xi})^2$$

$$= \mathbf{L}_1(\xi) - \frac{1}{4S}(\mathbf{L}_2(\xi) - p\xi\bar{\xi})^2.$$

为了确定最优控制输入，只需选择 $\mathbf{L}_1$ 和 $\mathbf{L}_2$ 函数，使其满足引理 8.1 所要求的最优性和稳定性条件。关于 (8.27) 中值函数的结构，条件 (8.11) 和 (8.12) 成立。此外，为保证渐近稳定性，我们需要验证所获得的反馈控制满足 (8.14)。利用 (8.8) 和 (8.29)，$\dot{V}$ 可表示为：

$$\dot{V} = \mathbf{V}_x^T(w_c g(x) + f(x, V_a, R_0))$$

$$= \left[ p \left( \frac{\partial V_a}{\partial i_L} i_L + V_a \right) \left( \frac{\partial^2 V_a}{\partial i_L^2} i_L + 2 \frac{\partial V_a}{\partial i_L} \right) \right]^T$$

$$\left( \omega_c \begin{bmatrix} -\frac{1}{L} v_C \\ \frac{1}{C} i_L \end{bmatrix} + \begin{bmatrix} 0 \\ \frac{V_a i_L - R_L i_L^2}{v_C C} - \frac{v_C}{R_0 C} \end{bmatrix} \right)$$

$$= p \left( \frac{\partial V_a}{\partial i_L} i_L + V_a \right) \left( \frac{\partial^2 V_a}{\partial i_L^2} i_L + 2 \frac{\partial V_a}{\partial i_L} \right) \left( \frac{-v_C \omega_c}{L} \right). \quad (8.34)$$

利用 (8.25) 中定义的 $\bar{\xi}$ 和最优控制律 (8.32)，可得

$$\dot{V}|_{\omega_c^*} = -p\xi\bar{\xi} \left( \frac{-1}{2S}(\mathbf{L}_2(\xi) - p\xi\bar{\xi}) \right)$$

$$= \frac{1}{2S} p\xi\bar{\xi} \mathbf{L}_2(\xi) - \frac{1}{2S} (p\xi\bar{\xi})^2, \quad (8.35)$$

其中 $p$ 和 $S$ 为正常数。此外，根据 (8.25)，$\bar{\xi}$ 的符号取决于 $\frac{\partial V_a}{\partial i_L}$ 和 $\frac{\partial^2 V_a}{\partial i_L^2}$，考虑到太阳能光伏电池的电气特性，已知两者均为负值。例如，参见图 8.3 和 8.4 中太阳能电池阵列的电流-电压特性曲线，其中电压相对于电流严格递减且向下凹。因此，$\bar{\xi}$ 仅取负值。在 (8.35) 中，第二项显然是负定的；然而，要确定 $\dot{V}$ 的符号，我们仍需考察

160 | 8 太阳能光伏系统的应用

![](img/480ea1caf78525c9287e88962cb6abe4_197_0.png)

图 8.3 通过将辐照功率从 400 改变到 1000 W/m² 模拟的太阳能电池阵列的输出结果，其中实线代表使用所提出的 NOC 方法获得的 MPP 轨迹。

![](img/480ea1caf78525c9287e88962cb6abe4_197_1.png)

图 8.4 通过将环境温度从 5 改变到 65 °C 模拟的太阳能电池阵列的输出结果，其中实线代表使用所提出的 NOC 获得的 MPP 轨迹。

$\xi$ 和 $\mathbf{L}_2$ 可以取任意正或负的实数值。为处理这种不确定情况，令 $\mathbf{L}_2$ 如 (8.24) 所示，则

$$\dot{V}|_{\omega_c^*} = \frac{1}{2S}(p\bar{\xi})^2\bar{\xi} - \frac{1}{2S}(p\bar{\xi}\bar{\xi})^2 < 0$$

当 $\bar{\xi} < 0$ 且 $x \notin E$ 时，该式显然是负定的，并满足 (8.14)。此外，这通过 (8.26) 完成了最优控制输入，同时也验证了 (8.13) 对于 (8.10) 中定义的集合 $E$ 成立。

现在，我们选择 $\mathbf{L}_1$ 如 (8.24) 所示以满足 HJB 方程。代入 $\mathbf{L}_1$ 和 $\mathbf{L}_2$，由 (8.33) 可得

$$H(x, V_a, \omega_c^*) = \frac{p^2}{4S} \xi^2 (\bar{\xi} - 1)^2 + \frac{1}{2S} p \xi (\bar{\xi} - 1) (p \xi - p \xi \bar{\xi}) + S \left( \frac{1}{2S} p \xi (\bar{\xi} - 1) \right)^2$$

$$= \frac{p^2}{4S} \xi^2 (\bar{\xi} - 1)^2 - \frac{p^2}{2S} \xi^2 (\bar{\xi} - 1)^2 + \frac{p^2}{4S} \xi^2 (\bar{\xi} - 1)^2$$

$$= 0. \tag{8.36}$$

因此，HJB 最优性条件如 (8.15) 所示成立。最后一步，我们需要检查由 (8.32) 给出的哈密顿量，以确保其对所有容许控制 $\omega_c \in W$ 均为正，如 (8.16) 所要求，

$$H(x, V_a, \omega_c) = \mathbf{L}_1(\xi) + \omega_c (\mathbf{L}_2(\xi) - p \xi \bar{\xi}) + S \omega_c^2$$

$$= \frac{p^2}{4S} \xi^2 (\bar{\xi} - 1)^2 + \omega_c (p \xi - p \xi \bar{\xi}) + S \omega_c^2$$

$$= \left( \frac{p}{2\sqrt{S}} \xi (\bar{\xi} - 1) \right)^2 - \omega_c p \xi (\bar{\xi} - 1) + (\sqrt{S} \omega_c)^2$$

$$= \left( \frac{p}{2\sqrt{S}} \xi (\bar{\xi} - 1) - \sqrt{S} \omega_c \right)^2 \geq 0. \tag{8.37}$$

这完成了引理 8.1 中需要验证的条件。因此，所获得的反馈控制也满足最优性条件，并以 (8.23) 给出的性能度量调节 MPPT 控制器的性能。

此外，闭环系统 (8.8) 在控制律 (8.26) 下的平衡电流，可以利用系统 (8.8) 的第一个状态方程求得：

$$i_L^{eq} = \begin{cases} -V_a \bigg/ \dfrac{\partial V_a}{\partial i_L}, \\ \left( \dfrac{L}{v_C} - 2 \dfrac{\partial V_a}{\partial i_L} \right) \left( 1 \bigg/ \dfrac{\partial^2 V_a}{\partial i_L^2} \right), \end{cases} \tag{8.38}$$

其中后者由于偏导数为负，显然为负且不在 $D$ 内。因此，只有第一个平衡电流属于 $D$。将有效的平衡电流代入系统 (8.8) 的第二个状态方程，可得电容器平衡电压的关系如下：

$$v_C^{eq} = \pm \frac{\sqrt{-R_0 \left(R_L + \frac{\partial V_a}{\partial i_L}\right)}}{\frac{\partial V_a}{\partial i_L}} V_a. \tag{8.39}$$

类似地，其中一个平衡电压关系始终为负且不在 $D$ 内。因此，对于固定的 $R_0$，系统的运行点收敛到唯一有效的平衡点

$$(i_L^{eq}, v_C^{eq}) = \left( -V_a \bigg/ \frac{\partial V_a}{\partial i_L}, -\frac{\sqrt{-R_0 \left(R_L + \frac{\partial V_a}{\partial i_L}\right)}}{\frac{\partial V_a}{\partial i_L}} V_a \right), \tag{8.40}$$

对于不同的 $R_0 \in \Omega$，该点取值于 $E$ 中。

相应地，为获得正的实平衡电压，我们还需要电感的设计规格满足 $0 < R_L < \left| \frac{\partial V_a}{\partial i_L} \right|$，对于任意 $x \in D$。因此，$R_L$ 上限的一个实用且安全的选择是 $\inf_{x \in D} \left\{ \left| \frac{\partial V_a}{\partial i_L} \right| \right\} = \lim_{i_L \to 0} \left\{ \left| \frac{\partial V_a}{\partial i_L} \right| \right\}$，这可以从太阳能光伏阵列在开路状态附近的电压-电流特性曲线或实验结果中估算。

**注 8.2** 考虑关系式 (8.40)，平衡电流不直接依赖于输出负载。因此，所提出的控制律可以独立地跟踪 MPP，无论施加的负载如何，而平衡电压则可以通过仅调节 $R_0$ 来选择。在连接到交流电网的太阳能光伏阵列中，负载通常由单独的 PI 控制器控制，以将输出电压 $v_C$ 调节在固定水平，这对于向电网正确注入功率至关重要。此外，为确保升压转换器的有效运行，我们需要 $v_C > V_a$。这表明施加负载的下限如下：

$$R_0 > -\left(\frac{\partial V_a}{\partial i_L}\right)^2 \bigg/ \left(R_L + \frac{\partial V_a}{\partial i_L}\right), \tag{8.41}$$

对于任意 $x \in D$，这可用于估算 $\Omega$。

## 8.3.2 参考电压跟踪控制

在第 8.3.1 节中，我们提出了一个框架来最优控制太阳能光伏阵列以获得最大功率。作为所提框架的第二个应用，我们设计了一个最优反馈控制规则，将太阳能光伏阵列的输出电压调节到参考值。

### 推论 8.1

考虑非线性仿射动态系统 (8.8) 和性能指标 (8.23)，其中 $\mathbf{L}_1$ 和 $\mathbf{L}_2$ 分别选取为 (8.24)，其中

$$\xi = V_a - V_{\text{ref}}, \quad \bar{\xi} = \frac{\partial V_a}{\partial i_L} \frac{v_C}{L}. \tag{8.42}$$

那么，通过由 (8.42) 构建的反馈控制规则 (8.26)，系统 (8.8) 的解将收敛到由 (8.10) 定义的集合 $E$，并且性能指标 (8.23) 被最小化。

**证明：** 考虑到运行代价的结构，最优值函数被假设具有如下二次形式：

$$\mathbf{V} = \frac{1}{2} p (V_a - V_{\text{ref}})^2. \tag{8.43}$$

通过求导，我们得到

$$\dot{\mathbf{V}} = \mathbf{V}_{\mathbf{x}}^T (w_c g(x) + f(x, V_a, R_0))$$

$$= \begin{bmatrix} p(V_a - V_{\text{ref}}) \left( \frac{\partial V_a}{\partial i_L} \right) \\ 0 \end{bmatrix}^T \left( \omega_c \begin{bmatrix} -\frac{1}{L} v_C \\ \frac{1}{C} i_L \end{bmatrix} + \begin{bmatrix} 0 \\ V_a i_L - R_L i_L^2 - \frac{v_C}{R_0 C} \end{bmatrix} \right)$$

$$= p(V_a - V_{\text{ref}}) \left( \frac{\partial V_a}{\partial i_L} \right) \left( \frac{-v_C \omega_c}{L} \right). \tag{8.44}$$

对于闭环系统，通过代入由 (8.42) 构建的控制规则 (8.26)，可以得出以下结论

$$\dot{\mathbf{V}} = \frac{p^2}{2S} (V_a - V_{\text{ref}})^2 \left( \frac{-\partial V_a}{\partial i_L} \frac{v_C}{L} \right) \left( \frac{\partial V_a}{\partial i_L} \frac{v_C}{L} - 1 \right) < 0.$$

这是基于以下事实得出的：第一个偏导数始终为负，这也使得最后一项为负，而其他相乘的项均为正。因此，通过选择 $\xi$ 如 (8.42) 所定义的集合 $E$ 是吸引的。其余部分的证明类似于定理 8.1 的证明，通过将哈密顿量定义为 (8.30)，并选择 $\xi$ 和 $\bar{\xi}$ 如 (8.42) 所示，此外，这满足了引理 8.1 的条件 (8.15) 和 (8.16)。

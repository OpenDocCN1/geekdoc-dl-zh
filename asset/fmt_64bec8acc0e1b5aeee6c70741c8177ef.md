
# 使用 CVXPY 进行稀疏向量重构

首先，安装 `cvxpy` 包：

```
! pip install cvxpy
```

然后，我们导入一些包，包括 `cvxpy`：

```
import cvxpy as cp
import numpy as np
import matplotlib.pyplot as plt
```

现在，我们设置优化问题中的参数。我们假设原始向量`x_orig`的大小`n`为 100，其中 5 个元素为 1，其余为 0。也就是说，原始向量是一个 5-稀疏向量。五个非零元素的索引是随机选择的。Python 代码如下：

```
# Vector size (number of people)
n = 100

# Number of positives
k = 5

# Random seed
np.random.seed(1)

# Original vector (n-dimensional, k-sparse)
x_orig = np.zeros(n)
S = np.random.randint(n, size=k)
x_orig[S] = 1
```

我们固定检测次数`m = 20`，并将矩阵`A`定义为一个随机矩阵，其元素独立地从`{0, 1}`上的均匀分布中抽取。这在 Python 中通过以下方式完成：

```
# Number of tests
m = 20

# Testing matrix
A = np.random.randint(2, size=(m, n))
```

向量`b`通过以下方式计算：

```
# Result vector
b = A @ x_orig
```

最后，我们编写此优化的 CVXPY 代码：

```
# Optimization variable
x = cp.Variable(n)

# Cost function (L1 norm)
cost = cp.norm1(x)

# Constraints (linear equations)
constraints = [A @ x == b]

# Optimization problem
prob = cp.Problem(cp.Minimize(cost), constraints)

# Solve by CVXPY
prob.solve()

# Print the result
print("status:", prob.status)
print("optimal value", prob.value)
```

在此代码中：

- `cp.Variable(n)`定义了大小为`n`的优化变量`x`。
- `cp.norm1(x)`是`x`的`ℓ¹`范数，这是我们问题中的代价函数。
- 约束`Ax = b`被描述为`[A @ x == b]`。
- `cp.Problem`定义了约束优化问题。
- `prob.solve()`数值求解该问题。

如果我们运行此代码，将得到以下输出：

```
status: optimal
optimal value 4.9999999999886 .
```

状态表明 CVX 中的优化算法达到了最优值 4.9999999999886。注意`‖x_orig‖₁ = 5`，这个结果表明最小化器（我们记为`x̂`）具有几乎相同的`ℓ¹`范数。

图 6.5 显示了原始`x_orig`和重构的`x̂`的茎叶图（程序在第 6.6.1 节的 Python 代码 6.1 中给出）。我们可以看到重构向量与原始向量几乎相同。

最后，我们对重构的`x̂`的值进行四舍五入，并查看它通过分组检测检测阳性个体的精确度：

![](img/6f6a40195ea61efdca2c32abeddbaaca_182_0.png)

图 6.5 原始稀疏向量`x_orig`（左）和通过`ℓ¹`优化重构的向量（右）

```
python
print(np.nonzero(x_orig))
x_est = np.round(x.value)
print(x_est.nonzero())
```

结果如下：

```
(array([ 9, 12, 37, 72, 75]),)
(array([ 9, 12, 37, 72, 75]),) .
```


# 6.6.2 Python 代码 6.2：基于梯度投影的群组测试

Python 代码 6.2 是一个用于示例 6.3 中基于梯度投影的群组测试的 Python 程序。

## Python 代码 6.2：示例 6.3 中的基于梯度投影的群组测试

```python
import numpy as np
import matplotlib.pyplot as plt

###### Parameter settings
m = 20 # Number of tests
n = 100 # Number of people
k = 5 # Number of positives

# Original vector
np.random.seed(1)
x_orig = np.zeros(n)
S = np.random.randint(n,size=k)
x_orig[S] = 1

# Testing matrix
A = np.random.randint(2,size=(m, n))

# Result vector
b = A @ x_orig

###### Closed-form solution
Ap = np.linalg.pinv(A) # Moore-Penrose pseudo inverse of A
x_opt = Ap @ b

###### Optimization by gradient projection algorithm
###### Parameter settings
alpha = 1.5 # Step size
max_itr = 100 # Number of iterations
x = np.random.randn(n) # Initial guess
M = np.eye(n) - Ap @ A
v = Ap @ b
error = np.zeros(max_itr) # Residual

# Iteration
for k in range(max_itr):
    error[k] = np.linalg.norm(x_opt - x)
    x = M @ (x - alpha * x) + v

###### Error analysis
fig = plt.figure()
plt.semilogy(error)
plt.xlabel("k")
plt.ylabel("error")
```

# 6.6.3 Python 代码 6.3：基于次梯度法的群组测试

Python 代码 6.3 是一个用于示例 6.5 中基于次梯度法的群组测试的 Python 程序。

## Python 代码 6.3：示例 6.5 中的基于次梯度法的群组测试

```python
import numpy as np
import matplotlib.pyplot as plt

###### Parameter settings
m = 20 # Number of tests
n = 100 # Number of people
k = 5 # Number of positives

# Original vector
np.random.seed(1)
x_orig = np.zeros(n)
S = np.random.randint(n,size=k)
x_orig[S] = 1

# Testing matrix
A = np.random.randint(2,size=(m, n))

# Result vector
b = A @ x_orig

###### Optimization by subgradient method
# Parameter setting
alpha = 100 # Step size = alpha/(1+k)
max_itr = 100000 # Number of iterations
x = np.zeros(n) # Initial guess
Ap = np.linalg.pinv(A) # Moore-Penrose pseudo inverse of A
M = np.eye(n) - Ap @ A
v = Ap @ b
error = np.zeros(max_itr) # residual

# Iteration
for k in range(max_itr):
    error[k] = np.linalg.norm(x_orig - x)
    gk = np.sign(x)
    ak = alpha/(1+k)
    x = M @ (x - ak * gk) + v

###### Error analysis
fig = plt.figure()
plt.semilogy(error)
plt.xlabel("k")
plt.ylabel("error")
```

# 6.6.4 Python 代码 6.4：基于 FISTA 的群组测试

Python 代码 6.4 是一个用于示例 6.6 中基于 FISTA 算法的群组测试的 Python 程序。

## Python 代码 6.4：示例 6.6 中的基于 FISTA 算法的群组测试

```python
import numpy as np
import matplotlib.pyplot as plt

###### Parameter settings
m = 100 # Number of tests
n = 1000 # Number of people
k = 5 # Number of positives

# Original vector
np.random.seed(1)
x_orig = np.zeros(n)
S = np.random.randint(n,size=k)
x_orig[S] = 1

# Testing matrix
A = np.random.randint(2,size=(m, n))

# Result vector with noise
b = A @ x_orig + 0.1 * np.random.randn(m)

###### Optimization by FISTA
# Soft-thresholding function
def St(lmbd, v):
    n = v.shape[0]
    Sv = np.zeros(n)
    i = np.abs(v) > lmbd
    Sv[i] = v[i] - np.sign(v[i]) * lmbd
    return Sv

###### Parameter settings
lmbd = 5
A_norm = np.linalg.norm(A,2)
gamma = 1/A_norm**2 # Step size
max_itr = 5000 # Number of iterations
x = np.zeros(n) # Initial guess for x
z = x # Initial guess for z
t = 0 # Initial guess for t
error = np.zeros(max_itr) # residual

# Iteration
for k in range(max_itr):
    error[k] = np.linalg.norm(x_orig - x)
    res = A @ z - b
    x2 = St(gamma*lmbd, z - gamma*A.T @ res)
    t2 = (1 + np.sqrt(1+4*t**2))/2
    z = x2 + (t-1)/t2 * (x2 - x)
    x = x2
    t = t2

###### Error analysis
fig = plt.figure()
plt.semilogy(error)
plt.xlabel("k")
plt.ylabel("error")

###### Reconstructed vector
fig = plt.figure()
ax1 = fig.add_subplot(1, 2, 1)
ax1.stem(x_orig,use_line_collection=True)
ax2 = fig.add_subplot(1, 2, 2)
ax2.stem(x,use_line_collection=True)

###### Estimation of positives
print(np.nonzero(x_orig))
x_est=np.round(x)
print(x_est.nonzero())
```

# 6.6.5 Python 代码 6.5：基于分布式次梯度投影的群组测试

Python 代码 6.5 是一个用于示例 6.8 中基于分布式次梯度投影的群组测试的 Python 程序。

## Python 代码 6.5：示例 6.8 中的基于分布式次梯度投影的群组测试

```python
import numpy as np
import numpy.linalg as LA
import matplotlib.pyplot as plt
import networkx as nx

###### Parameter settings
m = 20 # Number of tests
n = 100 # Number of people
k = 5 # Number of positives

# Original vector
np.random.seed(1)
x_orig = np.zeros(n)
S = np.random.randint(n,size=k)
x_orig[S] = 1

# Testing matrix
A = np.random.randint(2,size=(m, n))

# Result vector
b = A @ x_orig

###### Network
N_agents = m
G = nx.erdos_renyi_graph(N_agents,p=0.3,seed=1)
V = list(G.nodes)
from networkx.drawing.nx_pydot import graphviz_layout
pos = graphviz_layout(G, prog="circo")
nx.draw(G, pos, node_size=500,
        node_color='orange', with_labels=True)

###### Distributed subgradient projection
# Perron matrix
L = nx.laplacian_matrix(G)
epsl = 0.1
P = np.eye(N_agents) - epsl * L

##### Parameters
alpha = 100 # step size = alpha/(1+k)
max_itr = 1000000 # number of iterations
x = np.zeros([n, N_agents]) # initial guess
error = np.zeros([max_itr, N_agents]) # Residual

# Iteration
for k in range(max_itr):
    for i in range(N_agents):
        error[k,i] = LA.norm(x[:,i]-x_orig)
        gk = np.sign(x[:,i])
        alpha_k = alpha/(1+k)
        ai = A[i,:]
        pxi = (x @ P[i,:].T).getA1()
        v = pxi - alpha_k*gk
        x_next = v + (b[i] - np.dot(ai, v))/np.dot(ai,ai) * ai
        x[:,i] = x_next

# Estimation
x_est = np.sum(x,axis=1)/N_agents

###### Reconstructed vector
fig = plt.figure()
ax1 = fig.add_subplot(1, 2, 1)
ax1.stem(x_orig,use_line_collection=True)
ax2 = fig.add_subplot(1, 2, 2)
ax2.stem(x_est,use_line_collection=True)

###### Error analysis
fig = plt.figure()
plt.semilogy(error[1:-1,:])
plt.xlabel("k")
plt.ylabel("error")
```

# 6.6.6 Python 代码 6.6：基于分布式 ADMM 的群组测试

Python 代码 6.6 是一个用于示例 6.10 中讨论的分布式最小二乘问题的分布式 ADMM 算法的 Python 程序。

## Python 代码 6.6：示例 6.10 中的基于分布式 ADMM 的群组测试

```python
import numpy as np
import numpy.linalg as LA
import matplotlib.pyplot as plt

###### Parameter settings
m = 20 # Number of tests
n = 20 # Number of people
k = 2 # Number of positives

# Original vector
np.random.seed(1)
```

# 6.6.7 Python 代码 6.7：带正则化的分布式 ADMM 分组测试

Python 代码 6.7 是一个用于示例 6.11 中带正则化的分布式 ADMM 分组测试的 Python 程序。

## Python 代码 6.7：示例 6.11 中带正则化的分布式 ADMM 分组测试

```python
import numpy as np
import numpy.linalg as LA
import matplotlib.pyplot as plt

###### 参数设置
m = 20 # 测试数量
n = 20 # 人数
k = 2 # 阳性数量

# 原始向量
np.random.seed(1)
x_orig = np.zeros(n)
S = np.random.randint(n,size=k)
x_orig[S] = 1

# 测试矩阵
A = np.random.randint(2,size=(m, n))

# 带噪声的结果向量
b = A @ x_orig + 0.01 * np.random.randn(m)

# 优化参数
lmbd = 1

###### 通过带正则化的分布式 ADMM 进行优化
# 软阈值函数
def St(lmbd, v):
    n = v.shape[0]
    Sv = np.zeros(n)
    i = np.abs(v) > lmbd
    Sv[i] = v[i] - np.sign(v[i]) * lmbd
    return Sv

# 参数
rho = 1
N_agents = m
```

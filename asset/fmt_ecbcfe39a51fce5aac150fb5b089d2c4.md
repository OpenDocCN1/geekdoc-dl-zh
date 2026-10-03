
# 张量微分与自动求导

在 PyTorch 中，区分张量是否参与梯度计算至关重要。若张量设置了`requires_grad=True`，则在其上调用`.backward()`时，PyTorch 会自动计算该张量的梯度。

对于 PyTorch 的早期版本，我们需要使用`torch.autograd.Variable`类来区分张量。在 PyTorch 1.0 之后，我们可以在创建需要微分的张量时简单地使用`requires_grad=True`参数。或者，我们可以使用就地操作`requires_grad_()`。

## 简单多项式求导

例如，让我们计算一个简单多项式的导数：

![](img/07e2f46025deb458e8cb14b56fdcc613.png)

从微积分中，我们知道：

![](img/1ff9e04eaa632296a2cc3131d549937b.png)

使用 PyTorch 可以获得相同的结果：

```python
# Creates tensor explicitely saying that gradients are required
x = torch.tensor([2.], requires_grad=True)

# Calculate a scalar function of the variable
p = x**3

# Backward pass on p to calculate gradient w.r.t. all variables
p.backward()

# Acessing the derivative on x variable
x.grad
```

输出为`tensor([12.])`。

## 更复杂的函数

对于更复杂的函数，我们也可以这样做：

![](img/dd5197c2a8e20ad100a0b008db49bf3b.png)

```python
x = torch.tensor([3.], requires_grad=True)
p = torch.exp(torch.cos(x))
p.backward()
x.grad
```

输出为`tensor([-0.0524])`。

我们得到了：

![](img/3c023fa2e70c9dca073fabcaa5fc59af.png)

而不必显式地计算导数。

**例 5：** 我们将计算的导数：

![](img/cf55ab9db80c9e766d519444d31180f3.png)![](img/16b1ddab4cd040dc1ffc01f6f093e620.png)

使用 PyTorch 自动求导功能：

```python
x = torch.tensor([0.8], requires_grad=True)
p = torch.sin(torch.log(x))
p.backward()
x.grad
```

输出为`tensor([1.2190])`。

## 多变量函数

前面的例子使用了单个变量的函数，但是我们可以很容易地处理多个变量的函数。

例如，函数：

![](img/743e3e5b4ca9377d396d84b450c5757a.png)![](img/5d794ecde6059564deb63ca5fba617aa.png)

注意，`x`被初始化为向量：

![](img/5d794ecde6059564deb63ca5fba617aa.png)

```python
# Create variable
x = torch.arange(10,14, dtype=torch.float)

# Set requires_grad to True
x.requires_grad_()

# Calculate y=sum(x**2)
y = torch.sum(x**2)
# Calculate gradient (dy/dx=2x)
y.backward()
# Print values
print(x, y, x.grad)
```

输出为：

```
tensor([10., 11., 12., 13.], requires_grad=True) tensor(534., grad_fn=<SumBackward0>) tensor([20., 22., 24., 26.])
```

## 梯度累积

微分累积梯度。这有时是你想要的，有时不是。**如果执行 SGD，请确保批次之间的梯度为零，否则会得到奇怪的结果！**

```python
# Create a variable
x = torch.arange(10,14, dtype=torch.float, requires_grad=True)
# Differentiate
torch.sum(x**2).backward()
print('First gradient')
print(x.grad)

# Differentiate again (accumulates gradient)
torch.sum(x**2).backward()
print('Second gradient without zeroing gradients')
print(x.grad)

# Zero gradient before differentiating
x.grad.data.zero_()
torch.sum(x**2).backward()
print('Gradient after zeroing')
print(x.grad)
```

输出为：

```
First gradient
tensor([20., 22., 24., 26.])
Second gradient without zeroing gradients
tensor([40., 44., 48., 52.])
Gradient after zeroing
tensor([20., 22., 24., 26.])
```

![](img/f19e9ffb4637b0efaf0a1d7150d9ac7f.png)

来源：[谷歌图片](https://images.app.goo.gl/nR2ev3H7vZCJ9d729)（我的清晨散步；）

最初，我是一名机械工程师，但一直对数学和人工智能充满热情，后来我在这两个领域都找到了理想的职业，成为一名数据科学家。我热衷于将这些学科的严谨性应用于复杂的分析问题。我热爱教学，我兼职辅导 A-Level 数学、物理和化学。我也是一个受自然启发的优化爱好者（查看我的[已发表的论文](https://www.researchgate.net/publication/317803017_An_Experimental_Study_on_Competitive_Coevolution_of_MLP_Classifiers)）和一个板球和网球的超级粉丝。在[LinkedIn](https://www.linkedin.com/in/rahullalchandani-/)上找我！

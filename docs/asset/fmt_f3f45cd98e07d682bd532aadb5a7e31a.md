
# 递归神经网络的反向传播

在所有现代的深度学习框架中，你只需要实现前向传递，框架负责后向传递，所以大多数深度学习工程师不需要为后向传递的细节费心。然而，如果你正处于学习阶段，或者你有足够的好奇心去看看 RNN 模型是如何真正工作的，那么看一看或者甚至从头开始实现它将是很重要的。

## RNN 落后的牢房

RNN 的向后传球如下图所示。我们将首先实现该单元，然后使用它来实现 RNN 的反向传播:

![](img/b1ed6950354f88a4d398fb65693e5180.png)

图 4。RNN 的反向传递细胞。

要计算 RNN 向后像元，可以使用以下公式:

![](img/9a96dec32478627a807f499310970994.png)

现在让我们使用下面的代码来实现这些等式:

```
def rnn_cell_backward(da_next, cache):
    """
    Implements the backward pass for the RNN-cell (single time-step).

    Arguments:
    da_next -- Gradient of loss with respect to next hidden state
    cache -- python dictionary containing useful values (output of rnn_cell_forward())

    Returns:
    gradients -- python dictionary containing:
                        dx -- Gradients of input data, of shape (n_x, m)
                        da_prev -- Gradients of previous hidden state, of shape (n_a, m)
                        dWax -- Gradients of input-to-hidden weights, of shape (n_a, n_x)
                        dWaa -- Gradients of hidden-to-hidden weights, of shape (n_a, n_a)
                        dba -- Gradients of bias vector, of shape (n_a, 1)
    """

    # Retrieve values from cache
    (a_next, a_prev, xt, parameters) = cache

    # Retrieve values from parameters
    Wax = parameters["Wax"]
    Waa = parameters["Waa"]
    Wya = parameters["Wya"]
    ba = parameters["ba"]
    by = parameters["by"]

    # compute the gradient of tanh with respect to a_next (≈1 line)
    dtanh = (1-a_next*a_next)*da_next

    # compute the gradient of the loss with respect to Wax (≈2 lines)
    dxt = np.dot(Wax.T,  dtanh)
    dWax = np.dot(dtanh,xt.T)

    # compute the gradient with respect to Waa (≈2 lines)
    da_prev = np.dot(Waa.T, dtanh)  
    dWaa = np.dot( dtanh,a_prev.T)

    # compute the gradient with respect to b (≈1 line)
    dba = np.sum( dtanh,keepdims=True,axis=-1)

    # Store the gradients in a python dictionary
    gradients = {"dxt": dxt, "da_prev": da_prev, "dWax": dWax, "dWaa": dWaa, "dba": dba}

    return gradients
```

## RNN 向后传球

在每个时间步长 t 计算成本相对于`𝑎⟨𝑡⟩at`的梯度是有用的，因为这有助于梯度反向传播到前一个 RNN 小区。要做到这一点，我们需要迭代所有的时间步骤，从最后开始，在每一步，你增加整个`𝑑𝑏⟨𝑎⟩`，`𝑑𝑊⟨𝑎𝑎⟩`，`𝑑𝑊⟨𝑎𝑥⟩`和你存储`𝑑𝑥`。

**指令**:

执行`rnn_backward`功能。首先用零初始化返回变量，然后在每个时间步长调用`rnn_cell_backward`时循环所有时间步长，并相应地更新其他变量。

```
def rnn_backward(da, caches):
    """
    Implement the backward pass for a RNN over an entire sequence of input data.

    Arguments:
    da -- Upstream gradients of all hidden states, of shape (n_a, m, T_x)
    caches -- tuple containing information from the forward pass (rnn_forward)

    Returns:
    gradients -- python dictionary containing:
                        dx -- Gradient w.r.t. the input data, numpy-array of shape (n_x, m, T_x)
                        da0 -- Gradient w.r.t the initial hidden state, numpy-array of shape (n_a, m)
                        dWax -- Gradient w.r.t the input's weight matrix, numpy-array of shape (n_a, n_x)
                        dWaa -- Gradient w.r.t the hidden state's weight matrix, numpy array of shape (n_a, n_a)
                        dba -- Gradient w.r.t the bias, of shape (n_a, 1)
    """

    ### START CODE HERE ###

    # Retrieve values from the first cache (t=1) of caches (≈2 lines)
    (caches, x) = caches
    (a1, a0, x1, parameters) = caches[0]

    # Retrieve dimensions from da's and x1's shapes (≈2 lines)
    n_a, m, T_x = da.shape
    n_x, m = x1.shape 

    # initialize the gradients with the right sizes (≈6 lines)
    dx = np.zeros((n_x, m, T_x)) 
    dWax = np.zeros((n_a, n_x))
    dWaa = np.zeros((n_a, n_a))
    dba = np.zeros((n_a, 1)) 
    da0 = np.zeros((n_a, m))
    da_prevt = np.zeros((n_a, m))  

    # Loop through all the time steps
    for t in reversed(range(T_x)):
        # Compute gradients at time step t. Choose wisely the "da_next" and the "cache" to use in the backward propagation step. (≈1 line)
        gradients = rnn_cell_backward(da[:, :, t] + da_prevt, caches[t])
        # Retrieve derivatives from gradients (≈ 1 line)
        dxt, da_prevt, dWaxt, dWaat, dbat = gradients["dxt"], gradients["da_prev"], gradients["dWax"], gradients["dWaa"], gradients["dba"]
        # Increment global derivatives w.r.t parameters by adding their derivative at time-step t (≈4 lines)
        dx[:, :, t] = dxt  
        dWax += dWaxt  
        dWaa += dWaat  
        dba += dbat  

    # Set da0 to the gradient of a which has been backpropagated through all time-steps (≈1 line) 
    da0 = da_prevt
    ### END CODE HERE ###

    # Store the gradients in a python dictionary
    gradients = {"dx": dx, "da0": da0, "dWax": dWax, "dWaa": dWaa,"dba": dba}

    return gradients
```

如果你喜欢这篇文章并愿意支持我，请务必:

- 👏为这个故事鼓掌(50 次)并跟我来👉
- 📰查看我的媒体档案中的更多内容
- 🔔关注我: [LinkedIn](https://www.linkedin.com/in/youssef-hosni-b2960b135/) | [Medium](https://medium.com/@youssefraafat57) | [GitHub](https://github.com/youssefHosni) | [Twitter](https://twitter.com/Youssef70125494)
- 🚀👉 加入 [中等会员](https://youssefraafat57.medium.com/membership) 计划继续无限制学习。如果你使用下面的链接，我会收到一小部分会员费，不需要你额外付费。

[加入我的介绍链接媒体-优素福胡斯尼](https://youssefraafat57.medium.com/membership)

> 阅读 Youssef Hosni(以及媒体上成千上万的其他作家)的每一个故事。您的会员费直接支持…

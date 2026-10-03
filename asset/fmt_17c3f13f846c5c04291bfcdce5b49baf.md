
```
if curr_lay_idx == 0:
    layer_weights_derivs = [MLP.sop_w_deriv(x)] + layer_weights_derivs
else:
    layer_weights_derivs = [MLP.sop_w_deriv(sop_activ_mul[curr_lay_idx - 1][1])] + layer_weights_derivs
```

处理输入层和第一隐藏层之间的权重时，导数通过将输入数组`x`代入`sop_w_deriv()`方法来计算。对于其他网络权重，激活输出被用作此方法的参数。乘法根据以下代码完成。

```
for layer_idx in range(w.shape[0] - 1):
    w[layer_idx] = MLP.update_weights(w[layer_idx],
                                     layer_weights_grads[layer_idx],
                                     deriv_chain_final[layer_idx],
                                     learning_rate)
```

在讨论了`MLP`类的内容之后，下一节给出了一个使用`train()`方法的示例。

## 示例：训练网络

要使用`MLP`类的`train()`方法，只需准备好训练数据的输入、输出和网络参数。准备好所需参数后，调用`train()`方法来训练网络。下面的代码给出了如何使用`train()`方法的示例。

```
import numpy
import MLP

x = numpy.array([0.1, 0.4, 4.1])
y = numpy.array([0.2])

network_architecture = [7, 5]

trained_ann = MLP.MLP.train(x=x,
                            y=y,
                            net_arch=network_architecture,
                            max_iter=500,
                            learning_rate=0.7,
                            debug=True)

print("Derivative Chains : ", trained_ann["derivative_chain"])
print("Training Time : ", trained_ann["training_time_sec"])
print("Number of Training Iterations : ", trained_ann["elapsed_iter"])
```

第一行导入`MLP`模块。输入和输出分别在数组`x`和`y`中定义。网络架构在`network_architecture`列表中定义，该列表创建了一个具有2个隐藏层的网络，其中第一层有7个神经元，第二层有5个神经元。之后，在传递了适当的参数后调用`train()`方法。

`train()`方法返回一个作为字典的已训练模型，其中包含有关训练模型的信息。信息包括训练好的权重、训练时间、训练迭代次数、导数链等。此字典可用于恢复模型，并将其用于进行预测或在其他时间恢复训练。

网络成功训练后，图 9.6 显示了预测输出在每次迭代中如何变化。`max_iter`参数设置为500，但网络仅在85次迭代后就达到了良好状态。这是使用容忍度的好处。其默认值为 0.0000001 = (1/10,000,000)。

当目标输出和预测输出之间的差异低于容忍度时，网络停止训练，因为网络在少于`max_iter`参数定义的迭代次数内就达到了其理想状态。

图 9.7 显示了网络误差与每次迭代之间的关系。

可以根据下一行使用键`derivative_chain`从字典中返回导数链。

```
print("Derivative Chains : ", trained_ann["derivative_chain"])
```

以下是导数链。

导数链：

```
[
array([-2.31188043e-10, -2.31033925e-10, -2.63270575e-10, -1.82982595e-09, -1.46619621e-09, -4.02330435e-10, -4.02764490e-10])
array([-2.42464635e-10, -1.10626401e-09, -3.11348768e-10, -7.57573224e-10, -6.74954383e-10])
array([2.91164024e-08])
]
```

## 第九章 带有两个隐藏层的网络预测与迭代

![](img/7cb7430374f31195cd5213ade532fcf7_203_0.png)

图9.6 一个具有两个隐藏层的网络的预测与迭代。

![](img/7cb7430374f31195cd5213ade532fcf7_203_1.png)

图9.7 一个具有两个隐藏层的网络的误差与迭代。

返回的数组包含3个子数组，每个层对应一个。根据之前的例子，有两个隐藏层，分别有7个和5个神经元。因此，第一个子数组有7个元素，第二个子数组有5个元素。

最后，有一个只有1个元素的子数组。这是输出神经元的导数链的乘积。

接下来的两行打印训练时间和用于训练网络的迭代次数。

```python
print("Training Time : ", trained_ann["training_time_sec"])
print("Number of Training Iterations : ", trained_ann["elapsed_iter"])
```

以下是打印语句的输出。网络训练耗时0.13秒。它在仅仅85次迭代后达到了稳定状态。

```
Training Time :  0.13034510612487793
Number of Training Iterations :  85
```

训练网络后，可以使用`predict()`方法进行预测，如下一节所述。

## 进行预测

`MLP`类有一个名为`predict()`的方法用于进行预测。这是一个简单的方法。其实现如下所示。

`predict()`方法接受两个参数：

1.  `trained_ann`: 训练好的网络。这是由`train()`方法返回的模型（即字典）。

2.  `x`: 要预测其输出的样本。

```python
def predict(trained_ann, x):
    in_size = trained_ann["in_size"]
    if x.shape[0] != in_size:
        print("Input shape ", x.shape[0], " does not match the expected network input shape ", in_size)
        return
    
    w = trained_ann["w"]
    
    activation = trained_ann["activation"]
    if activation == "sigmoid":
        activation_func = MLP.sigmoid
    else:
        activation_func = MLP.sigmoid
        print("Sorry. Only Sigmoid is supported at the current time. So, Sigmoid will still be used.")
    
    sop_activ_mul = MLP.forward_path(x, w, activation_func)
    prediction = sop_activ_mul[w.shape[0] - 1][1]
    
    return prediction
```

在该方法内部，应用了输入大小验证，以确保输入大小与网络训练时的输入大小匹配。如果存在不匹配，该方法返回。

如果输入大小与网络期望的输入大小匹配，那么从`trained_ann`字典中检索以下项：

1.  `w`: 训练好的权重

2.  `activation`: 用于训练网络的激活函数。到目前为止，sigmoid是唯一支持的函数。在准备好它们在前向和反向传递中的工作方式后，可以轻松添加更多函数。

返回权重和激活函数后，在传递其三个参数（输入、权重和激活函数）后调用`forward_pass()`方法。像往常一样，该函数返回一个包含前向传递中所有计算的NumPy数组。通过索引此数组，访问预测输出并由`predict()`方法返回。

在讨论了`predict()`方法之后，这里有一个它对新样本进行预测的示例。

```python
predicted_output = MLP.MLP.predict(trained_ann, [0.2, 3.1, 1.7])
print("Predicted Output : ", predicted_output)
```

打印的消息如下：

`Predicted Output : 0.1932237758982283`

# 结论

本章在神经网络Python实现方面达到了一个里程碑，因为它可以与任意数量的隐藏层和任意数量的神经元一起工作。本章讨论了一种通用策略，用于准备所有权重的导数链并计算它们的梯度。该策略依赖于准备3个数组来保存整个网络的单独导数。这些数组被命名为**数组1**、**数组2**和**数组3**。

Python实现的组织方式是，将核心函数和方法移入一个名为`MLP.py`的脚本中，在其中创建了一个名为`MLP`的类。用户被提供了一个简单的接口来使用代码。创建和训练网络所需的全部工作就是创建`MLP`类的一个实例，并在传递适当的参数后调用其`train()`方法。

`train()`方法将训练好的网络作为字典返回，该字典保存了关于网络的所有信息。`predict()`方法接受这个字典来对新样本进行预测。

在下一章中，有四项成就，因为实现将：

1.  使用任意数量的输出。

2.  使用多个样本进行训练。

3.  在前向和反向传递中支持偏置。

4.  支持批量梯度下降。

## 第十章 通用ANN

章节大纲

- 为任意数量的输出准备初始权重 203

- 计算所有输出神经元的梯度 205

  - 具有2个输出的网络 212

  - 具有3个输出的网络 214

- 处理多个训练样本 215

  - 计算输入和输出的大小 215

  - 遍历训练样本 216

  - 计算网络误差 217

- 实现ReLU 218

- MLP类的新实现 219

- 使用多个样本训练网络的示例 225

- 使用偏置 226

  - 初始化网络偏置 227

  - 在前向传递中使用偏置 228

  - 使用梯度下降更新偏置 230

  - 带有偏置的完整实现 232

- 随机梯度下降和批量梯度下降 239

  - 示例 244

- 结论 245

摘要

在第9章中，我们达到了一个里程碑，构建了一个通用的神经网络，它独立于输入数量、隐藏层数量以及这些层内的隐藏神经元数量。主要有两个局限性如下：

1.  输出层只能有一个神经元。因此，每个输入样本必须只有一个输出。

2.  使用单个训练样本。

本章克服了第9章中描述的局限性，并增加了新功能。本章有4个里程碑如下：

1.  处理任意数量的输出，而不仅限于单个输出。

2.  使用多个训练样本。

3.  在前向和反向传递中引入偏置。

4.  支持批量梯度下降。

## 为任意数量的输出准备初始权重

在第9章构建的实现中，有一个名为“MLP.py”的脚本，其中有一个名为“MLP”的类，所有用于构建、训练和测试网络的操作都在其中。该类中的主要方法是`train()`方法。

`train()`方法接受的一个参数名为`net_arch`，它接受网络架构。该参数被传递给`initialize_weights()`方法以创建初始网络权重数组。在本节中，`initialize_weights()`方法被编辑为可以处理多个输出。

```python
net_arch, w_initial = MLP.initialize_weights(net_arch)
```

`initialize_weights()`方法被设计为仅使用单个输出。根据第9章中给出的下一个代码中的实现，“if”语句假定输出层只有一个神经元。

```python
def initialize_weights(net_arch):
    if (net_arch.shape[0] == 3 and net_arch[1] == 1):
        net_arch = numpy.delete(net_arch, [1])
    elif (net_arch[-1] == net_arch[-2] == 1):
        net_arch = numpy.delete(net_arch, [net_arch.shape[0] - 1])

    w = []
    w_temp = []
    for layer_counter in numpy.arange(net_arch.shape[0] - 1):
        for neuron_counter in numpy.arange(net_arch[layer_counter]):
            w_temp.append(numpy.random.rand(net_arch[layer_counter]))
            w.append(numpy.array(w_temp))
            w_temp = []

    w = numpy.array(w)
    w[-1] = w[-1][0]
    return net_arch, w
```

`initialize_weights()`方法中支持多个输出的更改如下：

1.  代码开头的“if”语句被注释掉了。

2.  最后2行被注释掉了。

```python
def initialize_weights(net_arch):
# if (net_arch.shape[0] == 3 and net_arch[1] == 1):
# net_arch = numpy.delete(net_arch, [1])
# elif (net_arch[-1] == net_arch[-2] == 1):
# net_arch = numpy.delete(net_arch, [net_arch.shape[0] - 1])

    w = []
    w_temp = []
    for layer_counter in numpy.arange(net_arch.shape[0] - 1):
        for neuron_counter in numpy.arange(net_arch[layer_counter + 1]):
            w_temp.append(numpy.random.rand(net_arch[layer_counter]))
            w_temp = numpy.array(w_temp)
            w.append(w_temp)
            w_temp = []

# w = numpy.array(w)
# w[-1] = w[-1][0]
    return net_arch, w
```

根据编辑后的`initialize_weights()`方法，权重数组已准备好可以处理多个输出。

请注意，前向传播不需要任何改动。下一个改动是在`backward_pass()`方法内部，将在下一节进行讨论。

## 计算所有输出神经元的梯度

在第9章中，网络只使用了单一输出。因此，在输出层只计算了单个梯度。该梯度是根据`backward_pass()`方法内部的下一行代码计算的。

```
w[-1] = w[-1] - layer_weights_grads[0][0] * learning_rate
```

为了支持多输出，主要的改动是循环遍历所有输出神经元，并根据下面的代码计算它们的梯度。

```
for out_neuron_idx in range(y.shape[0]):
    w[-1][out_neuron_idx] = w[-1][out_neuron_idx] - layer_weights_grads[0][out_neuron_idx] * learning_rate
```

通过使用上述循环，修改后的`backward_pass()`方法在下面的代码中给出。处理单一输出的旧行被注释掉，并添加了新行以支持任意数量的输出。

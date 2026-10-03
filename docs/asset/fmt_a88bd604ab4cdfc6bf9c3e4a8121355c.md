
[断言操作的完整列表](https://www.tensorflow.org/api_guides/python/check_ops)请见官方文档。

### 使用`tf.Print`记录张量的值

用于调试的另一个有用的内置函数是`tf.Print`，它将给定的张量记录到标准错误：

```py
input_copy = tf.Print(input, tensors_to_print_list)
```

请注意，`tf.Print`返回第一个参数的副本作为输出。强制`tf.Print`运行的一种方法，是将其输出传递给另一个执行的操作。例如，如果我们想在添加张量`a`和`b`之前，打印它们的值，我们可以这样做：

```py
a = ...
b = ...
a = tf.Print(a, [a, b])
c = a + b
```

或者，我们可以手动定义控制依赖。

### 使用`tf.compute_gradient_error`检查梯度

TensorFlow 中并非所有操作都带有梯度，并且很容易在无意中构建 TensorFlow 无法计算梯度的图形。

我们来看一个例子：

```py
import tensorflow as tf

def non_differentiable_entropy(logits):
    probs = tf.nn.softmax(logits)
    return tf.nn.softmax_cross_entropy_with_logits(labels=probs, logits=logits)

w = tf.get_variable("w", shape=[5])
y = -non_differentiable_entropy(w)

opt = tf.train.AdamOptimizer()
train_op = opt.minimize(y)

sess = tf.Session()
sess.run(tf.global_variables_initializer())
for i in range(10000):
    sess.run(train_op)

print(sess.run(tf.nn.softmax(w)))
```

我们使用`tf.nn.softmax_cross_entropy_with_logits`来定义类别分布的熵。然后我们使用 Adam 优化器来找到具有最大熵的权重。如果你通过了信息论课程，你就会知道均匀分布的熵最大。所以你期望结果是`[0.2,0.2,0.2,0.2,0.2]`。但如果你运行这个，你可能会得到意想不到的结果：

```py
[ 0.34081486  0.24287023  0.23465775  0.08935683  0.09230034]
```

事实证明，`tf.nn.softmax_cross_entropy_with_logits`的梯度对标签是未定义的！但如果我们不知道，我们怎么能发现它？

幸运的是，TensorFlow 带有一个数值微分器，可用于查找符号梯度误差。让我们看看我们如何使用它：

```py
with tf.Session():
    diff = tf.test.compute_gradient_error(w, [5], y, [])
    print(diff)
```

如果你运行它，你会发现数值和符号梯度之间的差异非常大（在我的尝试中为`0.06 - 0.1`）。

现在让我们使用熵的可导版本，来修复我们的函数并再次检查：

```py
import tensorflow as tf
import numpy as np

def entropy(logits, dim=-1):
    probs = tf.nn.softmax(logits, dim)
    nplogp = probs * (tf.reduce_logsumexp(logits, dim, keep_dims=True) - logits)
    return tf.reduce_sum(nplogp, dim)

w = tf.get_variable("w", shape=[5])
y = -entropy(w)

print(w.get_shape())
print(y.get_shape())

with tf.Session() as sess:
    diff = tf.test.compute_gradient_error(w, [5], y, [])
    print(diff)
```

差应该约为`0.0001`，看起来好多了。

现在，如果再次使用正确的版本运行优化器，你可以看到最终权重为：

```py
[ 0.2  0.2  0.2  0.2  0.2]
```

这正是我们想要的。

[TensorFlow 摘要](https://www.tensorflow.org/api_guides/python/summary)和 [tfdbg（TensorFlow 调试器）](https://www.tensorflow.org/api_guides/python/tfdbg)是可用于调试的其他工具。请参阅官方文档来了解更多信息。

## 十二、TensorFlow 中的数值稳定性

当使用任何数值计算库（如 NumPy 或 TensorFlow）时，重要的是要注意，编写数学上正确的代码并不一定能产生正确的结果。你还需要确保计算稳定。

让我们从一个简单的例子开始吧。从小学我们知道`x * y / y`等于`x`的任何非零值。但是，让我们看看在实践中是否总是如此：

```py
import numpy as np

x = np.float32(1)

y = np.float32(1e-50)  # y would be stored as zero
z = x * y / y

print(z)  # prints nan
```

结果不正确的原因是`y`对于`float32`类型来说太小了。当`y`太大时会出现类似的问题：

```py
y = np.float32(1e39)  # y would be stored as inf
z = x * y / y

print(z)  # prints 0
```

`float32`类型可以表示的最小正值是`1.4013e-45`，低于该值的任何值都将存储为零。此外，任何超过`3.40282e+38`的数字都将存储为`inf`。

```py
print(np.nextafter(np.float32(0), np.float32(1)))  # prints 1.4013e-45
print(np.finfo(np.float32).max)  # print 3.40282e+38
```

为确保计算稳定，你需要避免使用绝对值非常小或大的值。这可能听起来非常明显，但这些问题可能变得非常难以调试，尤其是在 TensorFlow 中进行梯度下降时。这是因为你不仅需要确保正向传播中的所有值都在数据类型的有效范围内，而且还需要确保反向传播也相同（在梯度计算期间）。

让我们看一个真实的例子。我们想要在`logits`向量上计算 softmax。一个朴素的实现看起来像这样：

```py
import tensorflow as tf

def unstable_softmax(logits):
    exp = tf.exp(logits)
    return exp / tf.reduce_sum(exp)

tf.Session().run(unstable_softmax([1000., 0.]))  # prints [ nan, 0.]
```

请注意，计算`logits`中相对较小数字的指数会产生浮点范围之外的巨大结果。我们的初始 softmax 实现的最大有效`logit`是`ln(3.40282e + 38）= 88.7`，除此之外的任何东西都会产生`nan`结果。

但是我们怎样才能让它更稳定呢？解决方案相当简单。很容易看出`exp(x - c)/Σexp(x - c)= exp(x)/Σexp(x)`。因此，我们可以从`logits`中减去任何常量，结果将保持不变。我们选择此常量作为`logits`的最大值。这样，指数函数的定义域将被限制为`[-inf，0]`，因此其值域将是`[0.0,1.0]`，这是预期的：

```py
import tensorflow as tf

def softmax(logits):
    exp = tf.exp(logits - tf.reduce_max(logits))
    return exp / tf.reduce_sum(exp)

tf.Session().run(softmax([1000., 0.]))  # prints [ 1., 0.]
```

让我们来看一个更复杂的案例。考虑一下我们的分类问题。我们使用 softmax 函数从我们的`logits`中产生概率。然后，我们将损失函数定义为，我们的预测和标签之间的交叉熵。回想一下，分类分布的交叉熵可以简单地定义为`xe(p, q) = -∑ p_i log(q_i)`。所以交叉熵的朴素实现看起来像这样：

```py
def unstable_softmax_cross_entropy(labels, logits):
    logits = tf.log(softmax(logits))
    return -tf.reduce_sum(labels * logits)

labels = tf.constant([0.5, 0.5])
logits = tf.constant([1000., 0.])

xe = unstable_softmax_cross_entropy(labels, logits)

print(tf.Session().run(xe))  # prints inf
```

注意，在此实现中，当 softmax 输出接近零时，`log`的输出接近无穷大，这导致我们的计算不稳定。我们可以通过扩展 softmax 并进行一些简化来重写它：

```py
def softmax_cross_entropy(labels, logits):
    scaled_logits = logits - tf.reduce_max(logits)
    normalized_logits = scaled_logits - tf.reduce_logsumexp(scaled_logits)
    return -tf.reduce_sum(labels * normalized_logits)

labels = tf.constant([0.5, 0.5])
logits = tf.constant([1000., 0.])

xe = softmax_cross_entropy(labels, logits)

print(tf.Session().run(xe))  # prints 500.0
```

我们还可以验证梯度是否也计算正确：

```py
g = tf.gradients(xe, logits)
print(tf.Session().run(g))  # prints [0.5, -0.5]
```

是正确的。

让我再次提醒一下，在进行梯度下降时必须格外小心，来确保函数范围以及每层的梯度都在有效范围内。指数和对数函数在朴素使用时尤其成问题，因为它们可以将小数字映射到大数字，反之亦然。

## 十三、使用学习 API 构建神经网络训练框架

为简单起见，在这里的大多数示例中，我们手动创建会话，我们不关心保存和加载检查点，但这不是我们通常在实践中做的事情。你最有可能希望使用学习 API 来处理会话管理和日志记录。我们提供了一个简单但实用的框架，用于使用 TensorFlow 训练神经网络。在本节中，我们将解释此框架的工作原理。

在试验神经网络模型时，你通常需要进行训练/测试分割。你希望在训练集上训练你的模型，之后在测试集上评估它并计算一些指标。你还需要将模型参数存储为检查点，理想情况下，你希望能够停止和恢复训练。TensorFlow 的学习 API 旨在使这项工作更容易，让我们专注于开发实际模型。

使用`tf.learn` API 的最基本方法是直接使用`tf.Estimator`对象。你需要定义模型函数，它定义了损失函数，训练操作，一个或一组预测，以及一组用于求值的可选的指标操作：

```py
import tensorflow as tf

def model_fn(features, labels, mode, params):
    predictions = ...
    loss = ...
    train_op = ...
    metric_ops = ...
    return tf.estimator.EstimatorSpec(
        mode=mode,
        predictions=predictions,
        loss=loss,
        train_op=train_op,
        eval_metric_ops=metric_ops)

params = ...
run_config = tf.contrib.learn.RunConfig(model_dir=FLAGS.output_dir)
estimator = tf.estimator.Estimator(
    model_fn=model_fn, config=run_config, params=params)
```

要训练模型，你只需调用`Estimator.train(0`函数，同时提供读取数据的输入函数。

```py
def input_fn():
    features = ...
    labels = ...
    return features, labels

estimator.train(input_fn=input_fn, max_steps=...)
```

要评估模型，只需调用`Estimator.evaluate()`：

```py
estimator.evaluate(input_fn=input_fn)
```

对于简单的情况，`Estimator`对象可能已经足够好了，但 TensorFlow 提供了一个名为`Experiment`的更高级别的对象，它提供了一些额外的有用功能。创建实验对象非常简单：

```py
experiment = tf.contrib.learn.Experiment(
    estimator=estimator,
    train_input_fn=train_input_fn,
    eval_input_fn=eval_input_fn,
    eval_metrics=eval_metrics)
```

现在我们可以调用`train_and_evaluate`函数来计算训练时的指标。

```py
experiment.train_and_evaluate()
```

更高级别的运行实验的方法，是使用`learn_runner.run()`函数。以下是我们的主函数在提供的框架中的样子：

```py
import tensorflow as tf

tf.flags.DEFINE_string("output_dir", "", "Optional output dir.")
tf.flags.DEFINE_string("schedule", "train_and_evaluate", "Schedule.")
tf.flags.DEFINE_string("hparams", "", "Hyper parameters.")

FLAGS = tf.flags.FLAGS

def experiment_fn(run_config, hparams):
  estimator = tf.estimator.Estimator(
    model_fn=make_model_fn(), config=run_config, params=hparams)
  return tf.contrib.learn.Experiment(
    estimator=estimator,
    train_input_fn=make_input_fn(tf.estimator.ModeKeys.TRAIN, hparams),
    eval_input_fn=make_input_fn(tf.estimator.ModeKeys.EVAL, hparams),
    eval_metrics=eval_metrics_fn(hparams))

def main(unused_argv):
  run_config = tf.contrib.learn.RunConfig(model_dir=FLAGS.output_dir)
  hparams = tf.contrib.training.HParams()
  hparams.parse(FLAGS.hparams)

  estimator = tf.contrib.learn.learn_runner.run(
    experiment_fn=experiment_fn,
    run_config=run_config,
    schedule=FLAGS.schedule,
    hparams=hparams)

if __name__ == "__main__":
  tf.app.run()
```

`schedule`标志决定调用`Experiment`对象的哪个成员函数。因此，如果你将`schedule`设置为`train_and_evaluate`，则会调用`experiment.train_and_evaluate()`。

输入函数可以返回两个张量（或张量的字典），提供要传递给模型的特征和标签。

```py
def input_fn():
    features = ...
    labels = ...
    return features, labels
```

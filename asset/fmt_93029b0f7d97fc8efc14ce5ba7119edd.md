
```py
$ time python shape_predictor_tune.py
[INFO] starting training...
shape_predictor_training_options(be_verbose=1, cascade_depth=15, tree_depth=4, num_trees_per_cascade_level=500, nu=0.1005, oversampling_amount=21, oversampling_translation_jitter=0.15, feature_pool_size=550, lambda_param=0.5, num_test_splits=160, feature_pool_region_padding=0, random_seed=, num_threads=20, landmark_relative_padding_mode=1)
Training with cascade depth: 15
Training with tree depth: 4
Training with 500 trees per cascade level.
Training with nu: 0.1005
Training with random seed:
Training with oversampling amount: 21
Training with oversampling translation jitter: 0.15
Training with landmark_relative_padding_mode: 1
Training with feature pool size: 550
Training with feature pool region padding: 0
Training with 20 threads.
Training with lambda_param: 0.5
Training with 160 split tests.
Fitting trees...
Training complete
Training complete, saved predictor to file temp.dat
[INFO] train error: 5.518466441668642
[INFO] test error: 6.977162396336371
[INFO] optimal inputs: [4.0, 0.1005, 15.0, 550.0, 160.0, 21.0, 0.15, 0.0, 0.5]
[INFO] optimal output: 6.977162396336371
...
[INFO] starting training...
shape_predictor_training_options(be_verbose=1, cascade_depth=20, tree_depth=4, num_trees_per_cascade_level=500, nu=0.1033, oversampling_amount=29, oversampling_translation_jitter=0, feature_pool_size=677, lambda_param=0.0250546, num_test_splits=295, feature_pool_region_padding=0.0974774, random_seed=, num_threads=20, landmark_relative_padding_mode=1)
Training with cascade depth: 20
Training with tree depth: 4
Training with 500 trees per cascade level.
Training with nu: 0.1033
Training with random seed:
Training with oversampling amount: 29
Training with oversampling translation jitter: 0
Training with landmark_relative_padding_mode: 1
Training with feature pool size: 677
Training with feature pool region padding: 0.0974774
Training with 20 threads.
Training with lambda_param: 0.0250546
Training with 295 split tests.
Fitting trees...
Training complete
Training complete, saved predictor to file temp.dat
[INFO] train error: 2.1037606164427904
[INFO] test error: 4.225682000183475
[INFO] optimal parameters: [4.0, 0.10329967171060293, 20.0, 677.0, 295.0, 29.0, 0.0, 0.09747738830224817, 0.025054553453757795]
[INFO] optimal error: 4.225682000183475

real    8047m24.389s
user    98916m15.646s
sys     464m33.139s
```

在我配有 20 个内核的 3 GHz 英特尔至强 W 处理器的 iMac Pro 上，总共运行 100 个`MAX_TRIALS`用了 **~8047m24s**，或者说 **~5.6 天**。如果您没有功能强大的计算机，我建议您在功能强大的云实例上运行这个过程。

查看输出，您可以看到`find_min_global`函数找到了以下最佳形状预测超参数：

*   `tree_depth`：4
*   `nu`：0.1033
*   `cascade_depth`：20
*   `feature_pool_size`：677
*   `num_test_splits`：295
*   `oversampling_amount`：29
*   `oversampling_translation_jitter`：0
*   `feature_pool_region_padding`：0.0975
*   `lambda_param`：0.0251

在下一节中，我们将获取这些值并更新我们的`train_best_predictor.py`脚本以包含它们。

### 使用`find_min_global`的结果更新我们的形状预测选项

此时，我们知道最佳可能的形状预测器超参数值，但是我们仍然需要使用这些值来训练我们的最终形状预测器。

要进行 make，打开`train_best_predictor.py`文件并插入以下代码：

```py
# import the necessary packages
from pyimagesearch import config
import multiprocessing
import argparse
import dlib

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-m", "--model", required=True,
	help="path serialized dlib shape predictor model")
args = vars(ap.parse_args())

# determine the number of processes/threads to use
procs = multiprocessing.cpu_count()
procs = config.PROCS if config.PROCS > 0 else procs

# grab the default options for dlib's shape predictor
print("[INFO] setting shape predictor options...")
options = dlib.shape_predictor_training_options()

# update our hyperparameters
options.tree_depth = 4
options.nu = 0.1033
options.cascade_depth = 20
options.feature_pool_size = 677
options.num_test_splits = 295
options.oversampling_amount = 29
options.oversampling_translation_jitter = 0
options.feature_pool_region_padding = 0.0975
options.lambda_param = 0.0251

# tell the dlib shape predictor to be verbose and print out status
# messages our model trains
options.be_verbose = True

# number of threads/CPU cores to be used when training -- we default
# this value to the number of available cores on the system, but you
# can supply an integer value here if you would like
options.num_threads = procs

# log our training options to the terminal
print("[INFO] shape predictor options:")
print(options)

# train the shape predictor
print("[INFO] training shape predictor...")
dlib.train_shape_predictor(config.TRAIN_PATH, args["model"], options)
```

**2-5 线**导入我方`config`、`multiprocessing`、`argparse`、`dlib`。

从那里，我们使用从上一节找到的最佳值来设置形状预测器`options`（**第 14-39 行**）。

最后，**线 47** 训练输出模型。

关于这个脚本的更详细的回顾，请务必参考我之前的教程。

### 训练最终形状预测器

最后一步是执行我们的`train_best_predictor.py`文件，该文件将使用通过`find_min_global`找到的最佳超参数值来训练 dlib 形状预测器：

```py
$ time python train_best_predictor.py --model best_predictor.dat
[INFO] setting shape predictor options...
[INFO] shape predictor options:
shape_predictor_training_options(be_verbose=1, cascade_depth=20, tree_depth=4, num_trees_per_cascade_level=500, nu=0.1033, oversampling_amount=29, oversampling_translation_jitter=0, feature_pool_size=677, lambda_param=0.0251, num_test_splits=295, feature_pool_region_padding=0.0975, random_seed=, num_threads=20, landmark_relative_padding_mode=1)
[INFO] training shape predictor...
Training with cascade depth: 20
Training with tree depth: 4
Training with 500 trees per cascade level.
Training with nu: 0.1033
Training with random seed:
Training with oversampling amount: 29
Training with oversampling translation jitter: 0
Training with landmark_relative_padding_mode: 1
Training with feature pool size: 677
Training with feature pool region padding: 0.0975
Training with 20 threads.
Training with lambda_param: 0.0251
Training with 295 split tests.
Fitting trees...
Training complete
Training complete, saved predictor to file best_predictor.dat

real    111m46.444s
user    1492m29.777s
sys     5m39.150s
```

命令执行完毕后，您应该在本地目录结构中有一个名为`best_predictor.dat`的文件：

```py
$ ls -lh *.dat
-rw-r--r--@ 1 adrian  staff    24M Dec 22 12:02 best_predictor.dat
```

然后，您可以使用这个预测器，并使用`predict_eyes.py`脚本在实时视频中定位眼睛：

```py
$ python predict_eyes.py --shape-predictor best_predictor.dat
[INFO] loading facial landmark predictor...
[INFO] camera sensor warming up...
```

### 什么时候应该使用 dlib 的`find_min_global`功能？

[![](img/4059d48494ecc6d08149b099f0b7769b.png)](https://pyimagesearch.com/wp-content/uploads/2020/01/dlib_find_min_global_vs_grid_search.png)

**Figure 4:** Using the `find_min_global` method to optimize a custom dlib shape predictor can take significant processing time. Be sure to review this section for general rules of thumb including guidance on when to [use a Grid Search method](https://pyimagesearch.com/2019/12/23/tuning-dlib-shape-predictor-hyperparameters-to-balance-speed-accuracy-and-model-size/) to find a shape predictor model.

与盲目探索超参数集的标准网格搜索不同，`find_min_global`函数是真正的**优化器**，使其能够迭代探索超参数空间，选择最大化我们的准确性和最小化我们的损失/错误的选项。

然而，`find_min_global`的一个缺点是它*不能以一种简单的方式与*并行。

另一方面，标准网格搜索*可以通过以下方式使*并行：

1.  将超参数的所有组合分成 *N* 个大小的块
2.  然后在 *M* 个系统中分配每个块

这样做将导致*比使用`find_min_global`更快的*超参数空间探索。

缺点是您可能没有超参数的“真正”最佳选择，因为网格搜索只能探索您硬编码的值。

**因此，我推荐以下经验法则：**

如果你有 ***多台机器，*** 使用一个标准的网格搜索并在机器间分配工作。网格搜索完成后，取找到的最佳值，然后将它们作为 dlib 的`find_min_global`的输入，以找到您的最佳超参数。

如果你有一台*单机，使用 dlib 的`find_min_global`，**确保削减你想要探索的超参数范围。**例如，如果你知道你想要一个小而快的模型，你应该限制`tree_depth`的范围上限，防止你的 ERTs 变得太深（因此更慢）。

虽然 dlib 的`find_min_global`功能非常强大，但它也可能*缓慢*，所以请确保您提前考虑并计划出哪些超参数对于您的应用程序来说是真正重要的*。

你也应该阅读我以前的关于训练自定义 dlib 形状预测器的教程，详细了解每个超参数控制什么，以及如何使用它们来平衡速度、精度和模型大小。

使用这些建议，您将能够成功地调整和优化您的 dlib 形状预测器。

## 摘要

在本教程中，您学习了如何在训练自定义形状预测器时使用 dlib 的`find_min_global`函数来优化选项/超参数。

该功能*非常*易于使用，并使*非常简单*调整 dlib 形状预测器的超参数。

我还建议你使用我之前的教程，通过网格搜索调整 dlib 形状预测器选项——将网格搜索（使用多台机器）与`find_min_global`结合起来可以产生更好的形状预测器。

我希望你喜欢这篇博文！

**要下载这篇文章的源代码（并在未来教程在 PyImageSearch 上发布时得到通知），*只需在下面的表格中输入您的电子邮件地址！***

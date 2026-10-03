
```py
def process_images(payload):
	# display the process ID for debugging and initialize the hashes
	# dictionary
	print("[INFO] starting process {}".format(payload["id"]))
	hashes = {}

	# loop over the image paths
	for imagePath in payload["input_paths"]:
		# load the input image, compute the hash, and conver it
		image = cv2.imread(imagePath)
		h = dhash(image)
		h = convert_hash(h)

		# update the hashes dictionary
		l = hashes.get(h, [])
		l.append(imagePath)
		hashes[h] = l

	# serialize the hashes dictionary to disk using the supplied
	# output path
	print("[INFO] process {} serializing hashes".format(payload["id"]))
	f = open(payload["output_path"], "wb")
	f.write(pickle.dumps(hashes))
	f.close()
```

在单独的`extract.py`脚本中，我们将使用 Python 的`multiprocessing`库启动一个专用的 Python 进程，将其分配给处理器的特定内核，然后在该特定内核上运行`process_images`函数。

`process_images`函数是这样工作的：

- 它接受一个`payload`作为输入（**行 32**）。假设`payload`是一个 Python 字典，但实际上可以是任何数据类型，只要我们可以对它进行 pickle 和 unpickle。
- 初始化`hashes`字典（**第 36 行**）。
- 在`payload`（**第 39 行**）的输入图像路径上循环。在循环中，我们加载每个图像，提取散列，并更新`hashes`字典（**第 41-48 行**）。
- 最后，我们将`hashes`作为`.pickle`文件写入磁盘（**第 53-55 行**）。

为了这篇博文的目的，我们正在利用**多重处理**来促进输入数据集的更快图像散列；但是，你应该使用这个函数作为模板来对你自己的数据集进行处理。

你应该很容易在关键点检测/局部不变特征提取、颜色通道统计、[局部二进制模式](https://pyimagesearch.com/2015/12/07/local-binary-patterns-with-python-opencv/)等方面进行切换。在那里，你可以根据自己的需要修改这个函数。

## 实现 OpenCV 和多重处理脚本

既然我们的实用程序方法已经实现，让我们创建多处理驱动程序脚本。

**该脚本将负责：**

1. 获取输入数据集中的所有图像路径。
2. 将图像路径分成大小相等的 *N* 个块（其中 *N* 是我们希望使用的进程总数）。
3. 使用`multiprocessing`、`Pool`和`map`调用处理器每个内核上的`process_images`函数。
4. 从每个独立的过程中获取结果，然后将它们组合起来。

如果你需要**复习 Python 的多处理模块**，一定要[查阅文档](https://docs.python.org/3.7/library/multiprocessing.html)。

让我们看看如何实现 OpenCV 和多重处理脚本。打开`extract.py`文件并插入以下代码：

```py
# import the necessary packages
from pyimagesearch.parallel_hashing import process_images
from pyimagesearch.parallel_hashing import chunk
from multiprocessing import Pool
from multiprocessing import cpu_count
from imutils import paths
import numpy as np
import argparse
import pickle
import os
```

**第 2-10 行**导入我们的包、模块和函数：

- 从我们的定制`parallel_hashing`文件中，我们导入了我们的`process_images`和`chunk`函数。
- 为了适应并行处理，我们将使用 python`multiprocessing`模块。具体来说，我们导入`Pool`（构建一个处理池）和`cpu_count`（如果没有提供`--procs`命令行参数，则获取可用 CPUs 内核的数量）。

我们所有的多重处理设置代码必须在主线程中执行：

```py
# check to see if this is the main thread of execution
if __name__ == "__main__":
	# construct the argument parser and parse the arguments
	ap = argparse.ArgumentParser()
	ap.add_argument("-i", "--images", required=True, type=str,
		help="path to input directory of images")
	ap.add_argument("-o", "--output", required=True, type=str,
		help="path to output directory to store intermediate files")
	ap.add_argument("-a", "--hashes", required=True, type=str,
		help="path to output hashes dictionary")
	ap.add_argument("-p", "--procs", type=int, default=-1,
		help="# of processes to spin up")
	args = vars(ap.parse_args())
```

第 13 行确保我们在执行的主线程中。这有助于防止多重处理错误，尤其是在 Windows 操作系统上。

**第 15-24 行**解析四个[命令行参数](https://pyimagesearch.com/2018/03/12/python-argparse-command-line-arguments/)：

- `--images`：输入图像目录的路径。
- `--output`：存放中间文件的输出目录路径。
- `--hashes`：输出哈希字典的路径。泡菜格式。
- `--procs`：为多重处理启动的进程数。

随着我们的命令行参数被解析并准备就绪，现在我们将（1）确定要启动的并发进程的数量，以及（2）准备我们的映像路径（有点预多处理开销）：

```py
	# determine the number of concurrent processes to launch when
	# distributing the load across the system, then create the list
	# of process IDs
	procs = args["procs"] if args["procs"] > 0 else cpu_count()
	procIDs = list(range(0, procs))

	# grab the paths to the input images, then determine the number
	# of images each process will handle
	print("[INFO] grabbing image paths...")
	allImagePaths = sorted(list(paths.list_images(args["images"])))
	numImagesPerProc = len(allImagePaths) / float(procs)
	numImagesPerProc = int(np.ceil(numImagesPerProc))

	# chunk the image paths into N (approximately) equal sets, one
	# set of image paths for each individual process
	chunkedPaths = list(chunk(allImagePaths, numImagesPerProc))
```

第 29 行决定了我们将要启动的并发进程的总数，而**第 30 行**给每个进程分配一个 ID 号。默认情况下，我们将利用系统上的所有 CPUs 内核。

**第 35 行**获取数据集中输入图像的路径。

**第 36 行和第 37 行**通过将图像路径数除以进程数并取上限来确定每个进程的图像总数，以确保我们从此处开始使用整数值。

**第 41 行**利用我们的`chunk`函数创建一个由 *N* 个大小相等的图像路径组成的列表。我们将把每个块映射到一个独立的进程。

让我们准备好分配给每个进程的`payloads`（我们最后的预多处理开销）：

```py
	# initialize the list of payloads
	payloads = []

	# loop over the set chunked image paths
	for (i, imagePaths) in enumerate(chunkedPaths):
		# construct the path to the output intermediary file for the
		# current process
		outputPath = os.path.sep.join([args["output"],
			"proc_{}.pickle".format(i)])

		# construct a dictionary of data for the payload, then add it
		# to the payloads list
		data = {
			"id": i,
			"input_paths": imagePaths,
			"output_path": outputPath
		}
		payloads.append(data)
```

**第 44 行**初始化`payloads`列表。每个有效载荷将由`data`组成，包括：

1. 一个 **ID**
2. 输入路径列表
3. 到中间文件的**输出路径**

第 47 行在我们的分块图像路径上开始一个循环。在循环内部，我们指定中间输出文件路径（它将存储该特定图像路径块的相应图像散列），同时在文件名中小心地用进程 ID 命名它（**第 50 行和第 51 行**）。

为了完成这个循环，我们`append`我们的`data`——一个由（1）ID、`i`、（2）输入`imagePaths`和（3）`outputPath`（**第 55-60 行**）组成的字典。

下一个块是我们**在系统总线上分配数据集处理的地方**：

```py
	# construct and launch the processing pool
	print("[INFO] launching pool using {} processes...".format(procs))
	pool = Pool(processes=procs)
	pool.map(process_images, payloads)

	# close the pool and wait for all processes to finish
	print("[INFO] waiting for processes to finish...")
	pool.close()
	pool.join()
	print("[INFO] multiprocessing complete")
```

`Pool`类在处理器的每个内核上创建 Python 进程/解释器（**第 64 行**）。

调用`map`获取`payloads`列表，然后在每个核上调用`process_images`，将`payloads`分配给每个核（**行 65**）。

然后我们将关闭接受新任务的`pool`，并等待多重处理完成（**第 69 行和第 70 行**）。

最后一步（后多处理开销）是获取我们的*中间*散列并构建最终的*组合*散列。

```py
	# initialize our *combined* hashes dictionary (i.e., will combine
	# the results of each pickled/serialized dictionary into a
	# *single* dictionary
	print("[INFO] combining hashes...")
	hashes = {}

	# loop over all pickle files in the output directory
	for p in paths.list_files(args["output"], validExts=(".pickle"),):
		# load the contents of the dictionary
		data = pickle.loads(open(p, "rb").read())

		# loop over the hashes and image paths in the dictionary
		for (tempH, tempPaths) in data.items():
			# grab all image paths with the current hash, add in the
			# image paths for the current pickle file, and then
			# update our hashes dictionary
			imagePaths = hashes.get(tempH, [])
			imagePaths.extend(tempPaths)
			hashes[tempH] = imagePaths

	# serialize the hashes dictionary to disk
	print("[INFO] serializing hashes...")
	f = open(args["hashes"], "wb")
	f.write(pickle.dumps(hashes))
	f.close()
```

**第 77 行**初始化散列字典来保存我们将从每个中间文件中填充的组合散列。

**第 80-91 行**填充组合散列字典。为此，我们循环所有中间的`.pickle`文件（即，每个进程一个`.pickle`文件）。在循环内部，我们（1）从数据中读取散列和相关的`imagePaths`，以及（2）更新`hashes`字典。

最后，**第 94-97 行**将`hashes`序列化为磁盘。我们可以[使用序列化的哈希来构建一个 VP-Tree，并在这个时候在一个单独的*脚本中搜索接近重复的图像*](https://pyimagesearch.com/2019/08/26/building-an-image-hashing-search-engine-with-vp-trees-and-opencv/)。

**注意：** 您可以更新代码从系统中删除临时`.pickle`文件；然而，我把它作为实现决策留给了读者。

## OpenCV 和多重处理结果

让我们来测试一下 OpenCV 和多重处理方法。确保您已经：

1. 使用本教程的**【下载】**部分下载源代码。
2. 使用上面的*“我们的示例数据集”*部分中的说明下载了 CALTECH-101 数据集。

首先，让我们测试仅使用单核处理我们的 9，144 张图像数据集**需要多长时间**：

```bash
$ time python extract.py --images 101_ObjectCategories --output temp_output \
	--hashes hashes.pickle --procs 1
[INFO] grabbing image paths...
[INFO] launching pool using 1 processes...
[INFO] starting process 0
[INFO] process 0 serializing hashes
[INFO] waiting for processes to finish...
[INFO] multiprocessing complete
[INFO] combining hashes...
[INFO] serializing hashes...

real	0m9.576s
user	0m7.857s
sys		0m1.489s
```

仅使用单个进程（我们处理器的单核）需要 **9.576 秒**来处理整个图像数据集。

**现在，让我们尝试使用所有的 *20 个进程*（可以映射到我的处理器的所有 20 个内核）：**

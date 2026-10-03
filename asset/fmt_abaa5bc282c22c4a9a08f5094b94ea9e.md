
```python
class Data_from_file(Data_set):
    def __init__(self, file_name, separator=',', num_train=None,
                 prob_test=0.3,
                 has_header=False, target_index=0, boolean_features=True,
                 categorical=[], target_type= None, include_only=None,
                 seed=None): #seed=12345):
        """create a dataset from a file
        separator is the character that separates the attributes
        num_train is a number specifying the first num_train tuples are
            training, or None
        prob_test is the probability an example should in the test set (if
            num_train is None)
        has_header is True if the first line of file is a header
        target_index specifies which feature is the target
        boolean_features specifies whether we want to create Boolean
            features
            (if False, it uses the original features).
        categorical is a set (or list) of features that should be treated
            as categorical
        target_type is either None for automatic detection of target type
            or one of "numeric", "boolean", "categorical"
        include_only is a list or set of indexes of columns to include
        """
        self.boolean_features = boolean_features
        with open(file_name,'r',newline='') as csvfile:
            self.display(1,"Loading",file_name)
            # data_all = csv.reader(csvfile,delimiter=separator) # for more
            # complicated CSV files
            data_all = (line.strip().split(separator) for line in csvfile)
            if include_only is not None:
                data_all = ([v for (i,v) in enumerate(line) if i in
                    include_only]
                    for line in data_all)
            if has_header:
                header = next(data_all)
            else:
                header = None
            data_tuples = (interpret_elements(d) for d in data_all if
                len(d)>1)
            if num_train is not None:
                # training set is divided into training then text examples
                # the file is only read once, and the data is placed in
                # appropriate list
                train = []
                for i in range(num_train):  # will give an error if
                    # insufficient examples
                    train.append(next(data_tuples))
                test = list(data_tuples)
                Data_set.__init__(self,train, test=test,
                    target_index=target_index,header=header)
            else:   # randomly assign training and test examples
                Data_set.__init__(self,data_tuples, test=None,
                    prob_test=prob_test,
```

## 7.1. 数据和预测的表示

以下类用于训练集和测试集在不同文件中的数据集

```python
________________learnProblem.py — (continued)________________
class Data_from_files(Data_set):
    def __init__(self, train_file_name, test_file_name, separator=',',
                 has_header=False, target_index=0, boolean_features=True,
                 categorical=[], target_type= None, include_only=None):
        """create a dataset from separate training and file
        separator is the character that separates the attributes
        num_train is a number specifying the first num_train tuples are
            training, or None
        prob_test is the probability an example should in the test set (if
            num_train is None)
        has_header is True if the first line of file is a header
        target_index specifies which feature is the target
        boolean_features specifies whether we want to create Boolean
            features
            (if False, it uses the original features).
        categorical is a set (or list) of features that should be treated
            as categorical
        target_type is either None for automatic detection of target type
            or one of "numeric", "boolean", "categorical"
        include_only is a list or set of indexes of columns to include
        """
        self.boolean_features = boolean_features
        with open(train_file_name,'r',newline='') as train_file:
            with open(test_file_name,'r',newline='') as test_file:
                # data_all = csv.reader(csvfile,delimiter=separator) # for more
                # complicated CSV files
                train_data = (line.strip().split(separator) for line in
                              train_file)
                test_data = (line.strip().split(separator) for line in
                              test_file)
                if include_only is not None:
                    train_data = ([v for (i,v) in enumerate(line) if i in
                                   include_only]
                                  for line in train_data)
                    test_data = ([v for (i,v) in enumerate(line) if i in
                                  include_only]
                                 for line in test_data)
                if has_header: # this assumes the training file has a header
                               # and the test file doesn't
                    header = next(train_data)
                else:
                    header = None
                train_tuples = [interpret_elements(d) for d in train_data if
                                len(d)>1]
```

```python
test_tuples = [interpret_elements(d) for d in test_data if len(d)>1]

Data_set.__init__(self,train_tuples, test_tuples, target_index=target_index, header=header)
```

从文件读取时，所有值都是字符串。接下来的这个方法尝试将每个值转换为数字（整数或浮点数）或布尔值（如果可能的话）。

```python
learnProblem.py — (续)
def interpret_elements(str_list):
    """尽可能将字符串列表 str_list 的元素转换为数值。
    否则，去除首尾空格。
    """
    res = []
    for e in str_list:
        try:
            res.append(int(e))
        except ValueError:
            try:
                res.append(float(e))
            except ValueError:
                se = e.strip()
                if se in ["True","true","TRUE"]:
                    res.append(True)
                elif se in ["False","false","FALSE"]:
                    res.append(False)
                else:
                    res.append(e.strip())
    return res
```

## 7.1.5 增强特征

有时我们希望用从旧特征计算出的新特征来增强特征（例如，特征的乘积）。这里我们允许从旧数据集创建一个具有新特征的新数据集。注意，这些的特例是核函数；将原始特征空间映射到新空间，这为许多映射提供了一种在增强空间中进行学习的简洁方法（“核技巧”）。这超出了 AIPython 的范围；感兴趣者应阅读关于支持向量机的内容。

特征是样本的函数。一元特征构造器接受一个特征并返回一个新特征。二元特征组合器接受两个特征并返回一个新特征。

```python
learnProblem.py — (续)
class Data_set_augmented(Data_set):
    def __init__(self, dataset, unary_functions=[], binary_functions=[],
                include_orig=True):
        """创建一个类似于 dataset 的数据集，但具有新特征。
        unary_function 是一元特征构造器的列表。
        binary_functions 是二元特征组合器的列表。
        include_orig 指定是否应包含原始特征。
        """
        self.orig_dataset = dataset
        self.unary_functions = unary_functions
        self.binary_functions = binary_functions
        self.include_orig = include_orig
        self.target = dataset.target
        Data_set.__init__(self,dataset.train, test=dataset.test,
                         target_index = dataset.target_index)

    def create_features(self):
        if self.include_orig:
            self.input_features = self.orig_dataset.input_features.copy()
        else:
            self.input_features = []
        for u in self.unary_functions:
            for f in self.orig_dataset.input_features:
                self.input_features.append(u(f))
        for b in self.binary_functions:
            for f1 in self.orig_dataset.input_features:
                for f2 in self.orig_dataset.input_features:
                    if f1 != f2:
                        self.input_features.append(b(f1,f2))
```

以下是一些有用的一元特征构造器和二元特征组合器。

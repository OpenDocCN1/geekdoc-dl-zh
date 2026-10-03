
# 列表 8.21

从两个导入语句和一个渲染蜂窝图的`plot_swarm()`函数开始。列表 8.21 的第二部分使用 Seaborn 内置数据集`iris`的内容初始化 Pandas 数据帧`data`，然后使用变量`data`调用`plot_swarm()`。图 8.21 显示了通过在列表 8.21 中启动代码生成的蜂窝图。

![图片](img/oswald-campesato-python-3-and-machine-learning-using-chatgpt-p250.jpg)

图 8.21 使用 Seaborn 创建的蜂窝图

## 二元数据的联合图

Seaborn 的`jointplot`显示了两个变量之间的关系。它结合了散点图、回归图，甚至与直方图一起的六边形图。它显示了两个变量之间的关系，以及它们的各自分布。以下提示被提供给 GPT-4 以生成用于二元数据的蜂窝图的 Python 代码：“请生成用于绘制二元数据的蜂窝图的 Python 代码。”

列表 8.22 展示了 ChatGPT 生成的用于使用 Seaborn 绘制联合图的`joint_plot.py`的内容。

### 列表 8.22: joint_plot.py

```
导入 matplotlib.pyplot 库
导入 seaborn 库

def plot_jointplot(data, x_col, y_col, kind='scatter'):
    sns.jointplot(x=x_col, y=y_col, data=data, kind=kind)
    plt.show()

# 使用方法
data = sns.load_dataset("iris")
plot_jointplot(data, "sepal_length", "sepal_width", "hex")
```

列表 8.22 从两个导入语句和用于渲染联合图的`plot_joint()`函数开始。列表 8.22 的第二部分使用 Seaborn 内置数据集`iris`的内容初始化 Pandas 数据帧`data`，然后使用变量`data`调用`plot_pair()`。图 8.22 显示了通过运行列表 8.22 中的代码所渲染的联合图。

![图片](img/oswald-campesato-python-3-and-machine-learning-using-chatgpt-p251.jpg)

图 8.22 使用 Seaborn 创建的联合图

## 因子视图的点图

点图可以用来突出显示点之间的差异，尤其是在按因素（如使用示例中的性别）分类时。连接点的线条可以帮助强调任何趋势。用线条强调点之间的比较。以下提示被提供给 GPT-4 以生成用于点图的 Python 代码：“请生成用于显示点图的 Python 代码。”

列表 8.23 显示了 ChatGPT 生成的`point_plot.py`的内容，用于使用 Seaborn 渲染点图。

### 列表 8.23: point_plot.py

```
导入 matplotlib.pyplot 库
导入 seaborn 库

def plot_pointplot(data, x_col, y_col, hue=None):
    sns.pointplot(x=x_col, y=y_col, hue=hue, data=data)
    plt.show()

# 使用方法
data = sns.load_dataset("tips")
plot_pointplot(data, "day", "total_bill", "sex")
```

列表 8.23 从两个导入语句和用于渲染点图的`plot_pointplot()`函数开始。列表 8.23 的第二部分使用 Seaborn 内置数据集`tips`的内容初始化 Pandas 数据帧`data`，然后使用变量`data`调用`plot_pointplot()`。图 8.23 显示了通过运行列表 8.23 中的代码所渲染的点图。

![图片](img/oswald-campesato-python-3-and-machine-learning-using-chatgpt-p252.jpg)

图 8.23 使用 Seaborn 创建的点图

## SEABORN 的 KDE 图用于密度估计

核密度估计（KDE）图用于可视化连续变量的概率密度。它们可以被视为平滑的直方图，当想要辨别数据集的潜在分布时特别有用。以下提示被提供给 GPT-4 以生成用于 KDE 图的 Python 代码：“请生成用于渲染 KDE 图的 Python 代码。”

列表 8.24 显示了 ChatGPT 生成的`kde_plot.py`的内容，用于使用 Seaborn 渲染 KDE 图。

### 列表 8.24: kde_plot.py

```
导入 matplotlib.pyplot 库
导入 seaborn 库

def plot_kde(data, column):
    sns.kdeplot(data[column], shade=True)
    plt.show()

# 使用方法
data = sns.load_dataset("iris")
plot_kde(data, "sepal_length")
```

清单 8.24 从两个导入语句和用于渲染 KDE 图的`plot_kde()`函数开始。清单 8.23 的第二部分使用 Seaborn 内置数据集`iris`的内容初始化 Pandas 数据帧`data`，然后使用变量`data`调用`plot_kde()`。图 8.24 显示了通过启动清单 8.24 中的代码生成的点图。

![图片](img/oswald-campesato-python-3-and-machine-learning-using-chatgpt-p253.jpg)

图 8.24 使用 Seaborn 创建的 KDE 图

## SEABORN 的 RIDGE 图

岭图本质上是一系列重叠的 KDE 图，允许比较不同类别之间的分布。它们显示叠加的分布图，这对于可视化类别间的分布变化非常有用。以下提示被提供给 GPT-4 以生成用于岭图的 Python 代码：“请生成用于绘制岭图的 Python 代码。”

清单 8.25 展示了 ChatGPT 生成的`ridge_plot.py`的内容，用于使用 Seaborn 渲染岭图。

### 清单 8.25：ridge_plot.py

```
import matplotlib.pyplot as plt
import seaborn as sns

def plot_ridge(data, x_col, category_col):
    g = sns.FacetGrid(data, row=category_col, hue=category_col, aspect=5)
    g.map(sns.kdeplot, x_col, clip_on=False, shade=True, alpha=1, lw=1.5, bw_method=0.2)
    g.map(sns.kdeplot, x_col, clip_on=False, color="w", lw=1, bw_method=0.2)
    g.map(plt.axhline, y=0, lw=2, clip_on=False)
    plt.show()

# 用法
data = sns.load_dataset("diamonds")
subset_data = data[data['cut'].isin(['Ideal', 'Fair', 'Good'])]
plot_ridge(subset_data, "price", "cut")
```

清单 8.25 从两个导入语句和用于渲染岭图的`plot_ridge()`函数开始。清单 8.25 的第二部分使用 Seaborn 内置数据集`diamonds`的内容初始化 Pandas 数据帧`data`，然后使用变量`data`调用`plot_ridge()`。图 8.25 显示了通过启动清单 8.25 中的代码生成的岭图。

![图片](img/oswald-campesato-python-3-and-machine-learning-using-chatgpt-p255.jpg)

图 8.25 使用 Seaborn 创建的岭图

## 摘要

本章包含了 ChatGPT 为各种任务生成的基于 Python 的解决方案。你了解了各种图表和图形的类型，何时使用它们，以及每种图表和图形类型的优缺点。

你学习了如何使用一个流行的开源 Python 库 Matplotlib 进行数据可视化，它可以渲染多种类型的图表和图形。

你还学会了如何渲染直方图、小提琴图和时间序列可视化。通过掌握这些技术，人们可以从数据中构建引人入胜的故事，帮助决策和洞察力的生成。精心制作的可视化胜过千行原始数据。

## 索引

### A

准确率，46–47

激活函数，78–81

添加变量（部分回归）图，154

额外的模型诊断，155–156

调整的 R²，132–133

调整的兰德指数 (ARI)，201–202

高级数据分析，108

克劳德 2 对比，108–109

代码解析者，109

机器学习和 ChatGPT，115–116

相似性传播，199

聚类，196，198–199

聚类层次聚类算法，206–207

AI21，95

OpenAI 的基于 AI 的聊天机器人，102

Ajax，123

指数信息准则 (AIC)，132–133

亚马逊 Alexa，89

算法选择，39

AlphaGo，92

AlphaGo 100-0，92

AlphaGo Zero，92

AlphaStar，92

AlphaZero，92

ChatGPT 的替代方案，114–115

异常检测，37，196

人类学，96

苹果 GPT，123

艺术和音乐创作，88

人工智能 (AI)，159–160

属性选择，41

自相关，153

自动编码器，42

### B

柱状图，222

与 Seaborn 一起，240–241

贝叶斯分类器，66，76–77

贝叶斯推理，74–76

贝叶斯定理，74–76

最大后验 (MAP) 假设，75–76

术语，75

贝叶斯信息准则 (BIC)，133

偏差-方差权衡，45，165

二元对多类分类，67

必应聊天，123

双变量分析，141，143

以及多元分析，146–148

布尔数据框，8–9

柱状图，224，228

使用 Matplotlib 绘制胡须图，228

### C

Calinski-Harabasz 指数，201

标准相关分析（CCA），42

ChatBotX，98

ChatGPT，94，100，102–106，110–111，129

替代方案，114–115

自定义指令，104

以及数据可视化，221–256

教育者，110

生成与危险话题，110–111

Google “代码红色警报”，103

Google 搜索对比，103–104

以及 GPT-4，91–92，121–126

GPTBot，105–106

机器学习与，115–116

在移动设备和浏览器上，104–105

游戏场，106

插件，107

以及提示，105

样本查询和响应，112–113

优点和缺点，111

ChatGPT-3，92

ChatGPT-3.5，102

Chrome 扩展，102

分类，机器学习算法，37–38

机器学习中的分类器，66

激活函数，78–81

贝叶斯分类器，76–77

贝叶斯推理，74–76

二元对比多类分类，67

决策树，69–73

定义，66

评估，77–78

指数线性单元（ELU），82

hardmax 函数，83

kNN（k-最近邻）算法，68

线性分类器，68

逻辑回归，83–85

假设，84

线性可分数据，85

阈值值，84

多标签分类，67–68

随机森林，73

ReLU，81–82

Sigmoid 函数，83

softmax 激活函数，82

softmax 函数，83

softplus 激活函数，82

支持向量机，73–74

tanh 激活函数，83

在 kNN 中绑定，68–69

训练分类器，77

Claude 2，96，108–109，124

与高级数据分析相比，108–109

聚类，37–38

算法，197–200

应用，196

挑战，196–197

DBSCAN，204，208–209

定义，195

层次聚类，203–204

层次聚类算法，206–208

k-means 算法，205–206

k-means 聚类，203

机器学习模型

使用 DBSCAN 算法，215–218

使用层次聚类算法，213–215

使用 k-means 算法，209–212

度量，196，200–203

Code Whisperer，109

Codex，94，123

决定系数，131–132

Cohere，94

凝聚力，202

计算效率，165

条件数，155

混淆矩阵，46

等高线图，Matplotlib，235–236

对话式人工智能，89

评估，90

与生成式人工智能相比，89–90

在 Pandas 中将字符串转换为日期，18–20

卷积神经网络 (CNNs)，66–67，82

库克距离，155

CoPilot (OpenAI/Microsoft)，122–123

正确的模型指定，154

相关性分析，142

余弦相似度，207

反事实后悔最小化 (CFR)，93

反事实价值与策略网络（CVPN），93

协方差矩阵，42–43

创建与分类比较，88

交叉验证，164

维度诅咒，197

曲线拟合与线性回归比较，49

客户支持聊天机器人，89

### D

DALL-E，90–91

DALL-E 2，96

Dask（用于分布式处理），3

数据

增强学习，89

清洗，39

生成，88

归一化与标准化比较，45

类型序列，2

数据框，1–3，6–8

以及数据清洗任务，3

特征，3

作为 HTML 网页，31–33

输入类型，1

使用 Numpy 示例，4–6

以及随机数，9–11

数据点，36

数据集，36

线性回归的准备过程，139–141

Datatable（Python 中的 R 数据表），3

数据可视化和 ChatGPT

层次聚类，248–249

双变量数据的联合图，250–251

核密度估计（KDE）密度估计图，252–253

Matplotlib

使用 3D 表面图，232–233

使用箱线图，228

等高线图，235–236

使用饼图，231

与之配合的线图，225–226

使用饼图，227

使用径向（或蜘蛛）图，23–235

使用堆叠条形图，230

使用时间序列可视化，229

因子视图的点图，251–252

极坐标图，239–240

向量场箭头图，238–239

岭图，254–255

Seaborn

使用条形图，240–241

与面网格，247–248

使用相关矩阵的热图，242–243

使用直方图，244

使用 pairplot() 函数，246–247

使用回归线绘制散点图，241–242

使用小提琴图，245

使用向量场流线图，236–238

蜂窝图，249–250

与图表和图形一起工作，222–225

Davies-Bouldin 指数，196，201

DBSCAN（基于密度的噪声应用空间聚类），196，198，204

算法，208–209

death.csv 数据集，线性回归

使用代码，150–153

详细 EDA，143–145

特征，138–139

决策树，38，66，69–73

算法，189–191

优缺点，191

算法，190

案例，191

概念和组件，189–190

扩展，191

使用机器学习模型，172–176

分割的度量，190

类型，190

DeepMind，92–93，95

分隔符属性，12

系统发育树，206，213

对话管理，90

维度降低，37，39，41–42

距离度量，165

分布分析，142–143

多样化的输出，88

数据集中的多样性，165

领域专家，40

领域知识，165

使用 Matplotlib 绘制饼图，231

药物发现，89

Dunn 指数，201

重复值，40

Durbin-Watson 统计量，132–133

### E

肘部方法，196

对于 k 近邻（kNN）算法，165–166

嵌入策略，41

实体提取，90

错误矩阵，46

欧几里得距离，207

评估，77–78

even vs. odd k, 165

期望最大化，37–38

探索性数据分析 (EDA)，141–143

death.csv 数据集，线性回归，143–145

指数线性单元 (ELU)，80，82

### F

F1 分数，48

使用 Seaborn 的面元网格，247–248

特征，36

工程学，40–41

提取，40–41

投影，40–41

缩放，197

选择，39–41

联邦信息处理标准 (FIPS) 代码，138，140

少样本学习，97

少样本提示，97

过滤策略，41

微调模型，39

修复错误值，39

Fowlkes-Mallows 指数，202

F 统计量，132–133

### G

GANs，参见生成对抗网络 (GANs)

门控循环单元 (GRU)，82–83

高斯混合模型 (GMM)，196，199

双子星，122

广义判别分析 (GDA)，42

生成文本检测，109–110

生成对抗网络 (GANs)，88，90

生成式 AI

高级数据分析，108

AI21，95

ChatGPT 的替代方案，114–115

人类中心主义，96

ChatGPT，102–106，110–111

ChatGPT 和 GPT-4，91–92

Claude 2，108–109

代码轻语者，109

Cohere，94

对话式 AI 对比，89–90

DALL-E，90–91

DeepMind，92–93

特征，87–88

生成文本检测，109–110

生成模型，88–89

GPT-4，120–121

GPT-4 竞争对手，121–126

GPT-5，126–127

Hugging Face，94–95

inflectionAI，95

InstructGPT，117

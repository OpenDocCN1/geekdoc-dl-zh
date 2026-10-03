
此步骤的预期结果是基于README文件清晰地理解数据集的组织结构和目的。这些文件通常包含无价的细节，例如数据字段的描述、预处理步骤，甚至关于数据异常的说明。通过总结README文件中的信息，Dick确保Harry拥有必要的上下文，以便有效地开始探索和分析CSV数据。

此步骤结束了Dick在预测性维护项目初始阶段的角色。

## 总结

随着数据集被审查、结构化并得到充分记录，项目过渡到Harry，他将应用数据科学技术来揭示数据中的模式和见解。这种结构化的交接确保了探索过程的顺利推进。该项目通过实例展示了AI副驾驶和人类团队成员的互补优势。

## 72. 数据科学副驾驶

在完成数据工程任务后，Dick在Max Data的帮助下，已经下载、解压并分析了NASA电池数据集。收集了关键见解，包括数据集结构的摘要、其目录的组织结构以及README文件中的详细信息。该数据集在MIT许可证下提供，包含三个不同的文件夹，其中包含针对不同测试条件的电池的CSV文件：`regular_alt_batteries`、`recommissioned_batteries`和`second_life_batteries`。

在过程中确定的目录大小如下：

- `regular_alt_batteries`：1.7 GB
- `recommissioned_batteries`：1.1 GB
- `second_life_batteries`：435 MB

## 第一步，观察

## 第二步，定位

在配方72的观察步骤中，数据科学家哈里开始对数据集进行初步探索。他的主要目标是理解NASA电池数据集中CSV文件的结构和内容。哈里使用Python脚本遍历数据集目录，加载各个CSV文件并检查其内容。在Max Data的支持下，哈里获得了关于应关注哪些方面的指导，包括识别关键列、检查数据质量以及确保时间序列的完整性。

这种协作展示了Max Data的上下文理解和建议如何能够简化数据探索过程，使哈里能够高效地从原始数据中发现洞察。哈里在Max Data帮助下编写的代码复制如下：

```python
import os
import pandas as pd

def quick_look(directory):
    for root, dirs, files in os.walk(directory):
        for file in files:
            if file.endswith(".csv"):
                file_path = os.path.join(root, file)
                print(f"Analyzing: {file_path}")
                try:
                    df = pd.read_csv(file_path)
                    # Display basic information
                    print("Size of DataFrame:", df.size)
                    print("First few rows:")
                    print(df.head())
                    print("DataFrame Info:")
                    df.info()
                    # Check if start_date is monotonic increasing
                    if "start_date" in df.columns:
                        is_monotonic = df["start_date"].is_monotonic_increasing
                        print(f"Is 'start_date' monotonic increasing: {is_monotonic}")
                    # Get unique values in the start_date column
                    if "start_date" in df.columns:
                        unique_markers = df["start_date"].unique()
                        print(f"Unique markers in 'start_date': {unique_markers}")
                except Exception as e:
                    print(f"Error reading {file_path}: {e}")
                print("\n" + "-" * 50 + "\n")

# Replace with the path to your dataset directory
dataset_directory = "data/battery_alt_dataset/"
quick_look(dataset_directory)
```

哈里在Max Data的支持下检查输出。几个洞察浮现出来：

1. **文件内容和结构：**
   a. 每个CSV文件包含10列，数据有完整和部分填充的混合情况。
   b. 列包括：
      i. `start_time`：提供时间戳，但格式和单调性不一。
      ii. `voltage_charger`、`temperature_battery`和`time`：在大多数文件中是完全填充的数值列。
      iii. `voltage_load`、`current_load`、`temperature_mosfet`和`temperature_resistor`：在许多情况下填充稀疏。
2. **数据质量观察：**
   a. 一些文件由于列中混合数据类型（如`temperature_battery`）而触发警告。
   b. 许多列（`voltage_load`、`current_load`等）包含大量`NaN`值，表明数据缺失或不完整。
   c. 文件大小差异显著，有些文件达到数百兆字节，反映了数据集的复杂性和丰富性。
3. **DataFrame特征：**
   a. 内存使用范围从几十兆字节到每个文件超过300 MB。
   b. 数据集以时间序列为导向，但由于格式不一致，需要清理和协调。

这一步强调了Max Data支持的价值，它帮助哈里理解数据集的细微之处，同时为哈里应用其专业知识提供了灵活性。这种结构化方法确保数据科学工作流程建立在坚实的基础上。

## 第三步，决策

哈里评估他展示和分析数据集的选项。面对跨越多个CSV文件的大量数据，交互式可视化洞察将是释放其价值的关键。
哈里感觉数据应该在Holoviz Panel中以仪表板的形式进行社会化，组件包括Perspective、SciPy和Plotly。
哈里权衡了不同工具和技术在社会化洞察方面的优势。认识到交互性和可访问性的价值，他选择了Holoviz Panel，这是一个强大的框架，用于构建丰富的交互式Web应用程序，包含Perspective、SciPy和Plotly等组件。它为哈里提供了一个坚实的基础，用于展示洞察、探索趋势以及与利益相关者分享发现。这一决定确保结果不仅对技术团队成员可访问，也对非技术利益相关者可访问。
哈里的选择反映了他对协作和迭代改进的关注。通过利用交互式可视化，他可以收集反馈、动态调整方法，并确保分析与更广泛的业务目标保持一致。

## 第四步，行动

在Max Data的帮助下，哈里概述了三个不同的工作包，每个工作包专注于Panel生态系统中的一个特定工具。这些工作包将构成*手册*中接下来三个配方的基础：

- **配方73. Perspective：** 哈里计划使用Perspective，一个交互式可视化引擎，为探索数据集创建一个动态且直观的界面。该工具将使利益相关者能够轻松地过滤、排序和透视数据，揭示隐藏的洞察。
- **配方74. SciPy：** 在这个配方中，哈里将应用SciPy，一个科学计算库，对数据执行高级信号处理。他旨在识别关键模式，例如电池性能中的峰值周期，并量化这些洞察以用于预测性维护。
- **配方75. Plotly：** 为了补充交互式分析，哈里将使用Plotly，一个多功能的绘图库，创建视觉上引人注目的仪表板。这些仪表板将突出数据集中的趋势、关系和异常，增强利益相关者的决策能力。

每个工作包都设计为建立在前一个工作包的输出之上，最终形成一套全面的可视化和分析。哈里向他的团队传达了这个计划，并开始为这些配方的实施奠定基础。

## 总结

在这个配方中，哈里的方法被构建为一个**观察、定位、决策、行动（OODA）**循环，这是一个最初由美国空军战斗机飞行员使用的结构化决策过程。OODA框架使哈里能够有条不紊地应对数据集的初始不确定性，利用他自己的专业知识和AI副驾驶Max Data的指导。

通过观察数据集、定位其结构、决定工具集并概述可操作的工作包，哈里为项目设定了一个清晰且有目的的轨迹，这放大了人类创造力与AI驱动逻辑之间的协同作用。

随着我们进入接下来的三个配方——Perspective、SciPy和Plotly——读者将看到哈里的计划通过Python代码得以实现。这些配方将展示如何使用尖端工具从复杂数据集中提取可操作的洞察，继续从探索到产生影响结果的旅程。

## 73. 使用Perspective进行CSV分析

在这个配方中，我们深入探讨Perspective⁴在交互式探索大型复杂数据集方面的强大功能。Perspective提供了一种直观的方式来可视化趋势、识别相关性以及揭示时间序列数据中的模式。通过利用这个工具，哈里可以高效地导航和分析电池数据集，这是10X Batteries预测性维护项目中的关键一步。

Perspective的使用非常符合哈里对探索性、迭代式数据分析方法的需求。特别是，它处理大型数据集并提供可操作的视觉洞察的能力，使其成为理想的选择

理解电池性能随时间变化的细微差别。
本方案通过四个关键步骤展开，每一步都建立在前一步的基础上，以最大化洞察力并确保后续的战略步骤：

1. **启动Perspective**：Harry首先将`battery20.csv`数据集加载到Perspective中，使用HoloViz Panel在网页浏览器窗口中渲染交互式可视化。
2. **探索数据**：利用Y Line和Perspective的其他功能，Harry检查时间趋势、日周期以及`temperature_battery`、`voltage_charger`和`mode`等变量之间的相关性。
3. **与Max Data讨论**：在识别出模式和相关性后，Harry咨询Max Data以获取另一个视角。
4. **考虑后续步骤**：Max Data建议Harry使用SciPy进行信号处理，以进行进一步分析。

Perspective是这种迭代探索的关键起点，帮助Harry为更深入的分析和数据驱动的决策奠定基础。

## 步骤1，启动Perspective

在此步骤中，Harry通过将数据集`battery20.csv`加载到Perspective中来启动他的分析。此设置允许Harry动态地探索数据集，专注于发现数据中的模式和相关性。代码创建一个Perspective Pane并在新的浏览器标签页或窗口中启动它，Harry可以在此开始他的探索。
Perspective非常适合时间序列数据和多变量分析，因为它提供了拖放交互、排序、过滤和动态图表创建等功能。这些功能使其成为探索性数据分析的理想起点。
以下是在HoloViz Panel中加载和显示Perspective的Python代码：

```python
import pandas as pd
import panel as pn

pn.extension("perspective")

# Load the smallest CSV file
file_path = "data/battery_alt_dataset/regular_alt_batteries/battery20.csv"
df = pd.read_csv(file_path)

# Create a Perspective Pane
perspective_pane = pn.pane.Perspective(
    df,
    height=600,
    width=1000,
    title="Battery 20"
)

# Spin up a server which will show the Perspective Pane
# in a new browser tab/window
bokeh = perspective_pane.show()
```

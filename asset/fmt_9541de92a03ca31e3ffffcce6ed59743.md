
```python
from PIL import Image, ImageFilter, ImageDraw

# Open an image
image_path = "sample3.png"
image = Image.open(image_path)

# 1. Convert the image to grayscale
greyscale_image = image.convert("L")
greyscale_image.show("Grayscale Image")

# 2. Apply a blur filter to the image
blurred_image = image.filter(ImageFilter.BLUR)
blurred_image.show("Blurred Image")

# 3. Rotate the image by 90 degrees
rotated_image = image.rotate(90)
rotated_image.show("Rotated Image")
```

*Listing 6.13*以一个语句导入开头，然后调用`Image.open()`方法并用文件`sample3.png`的结果初始化变量`image`。

接下来的五个代码块按顺序应用变换以生成以下名称的 5 个 JPG 文件：

- `greyacale-output.jpg`
- `blurred-output.jpg`
- `rotated-output.jpg`
- `resized-output.jpg`
- `retenclo-output.jpg`

启动（Launch）*Listing 6.13*中的代码，你将看到目录中显示的上一组 JPG 文件。*Figure 6-1*显示了由*Listing 43*的第一个代码块生成的图像。

## FIGURE 6-1 三维对象

*Figure 6-1*展示了由*Listing 6.1*第一个代码块生成的**三维物体**。

## FIGURE 6-2 三维对象

*Figure 6-2*展示了由*Listing 6.2*的第一个代码块生成的**三维物体**。

## FIGURE 6-3 三维对象

*Figure 6-3*展示了由*Listing 6.3*的第一个代码块生成的**三维物体**。

## FIGURE 6.6 一个矩形图像

*Figure 6.6*显示了由*Listing 6.13*第五个代码块生成的图像。

![](img/c2b5f8eb6e715f6e6b344d6cfa9358e8_189_0.png)

## FIGURE 6.7 原始图像

*Figure 6.7*显示*Listing 6.13*用于生成上一组图像的**原始图像**。

![](img/c2b5f8eb6e715f6e6b344d6cfa9358e8_189_1.png)

## 异常处理（EXCEPTION HANDLING）

异常处理对于稳健的程序至关重要。在本示例中，我们定义了一个自定义异常并展示了其用法和处理方式。*Listing 6.14*展示了你在 Python 中进行**自定义异常处理**。

```python
class CustomError(Exception):
    pass

def raise_custom_exception(condition):
    if condition:
        raise CustomError("This is a custom exception!")

try:
    raise_custom_exception(True)
except CustomError as ce:
    print(f"Caught an exception: {ce}")
```

## 双骰子投掷出7或11（ROLL 7 OR 11 WITH TWO DICE）

一种名为***double-six*或*doubles***的**骰子游戏**。用两颗骰子摇到7点或11点。如果你摇到的点数是7或11，你就赢了。如果你摇到的点数是2、3、4、5、6、8、9、10、12，你就输了。

***double-six*或*doubles***游戏是一种技巧游戏。目标是两颗骰子投出7点或11点。如果你摇到的是7或11，你赢了；如果摇到的点数是2、3、4、5、6、8、9、10、12，你就输了。

双骰子（double-six or doubles）游戏是一种技巧游戏。目标是两颗骰子投出7点或11点。如果你摇到的点数是7或11，你赢了；如果摇到的点数是2、3、4、5、6、8、9、10、12，你就输了。

## 用三颗骰子摇到7或11（ROLL 7 OR 11 WITH THREE DICE）

一种名为***double-six*或*doubles***的**骰子游戏**。用两颗骰子摇出7点或11分。如果你掷出的点数是7或11，你就赢了。如果掷出的点数是2、3、4、5、6、8、9、10、12，你输了。

![](img/c2b5f8eb6e715f6e6b344d6cfa9358e8_190_0.png)

当你掷三颗骰子时，每颗骰子都可以独立于其他骰子落在其6个面中的任意一个上面。因此，总共有$6 \times 6 \times 6 = 216$种可能的结果。

现在，让我们考虑获得总和为7的三种方法：

+ 1, 1, 5
+ 1, 2, 4
+ 1, 3, 3
+ 1, 4, 2
+ 1, 5, 1
+ 2, 1, 4
+ 2, 2, 3
+ 2, 3, 2
+ 2, 4, 1
+ 3, 1, 3
+ 3, 2, 2
+ 3, 3, 1
+ 4, 1, 2
+ 4, 2, 1
+ 5, 1, 1

这就是用三颗骰子得到总和为7的**15种方法**。接下来，让我们考虑获得总和为11的方法：

+ 2, 3, 6
+ 2, 4, 5
+ 2, 5, 4
+ 2, 6, 3
+ 3, 2, 6
+ 3, 3, 5
+ 3, 4, 4
+ 3, 5, 3
+ 3, 6, 2
+ 4, 2, 5
+ 4, 3, 4
+ 4, 4, 3
+ 4, 5, 2
+ 5, 2, 4
+ 5, 3, 3
+ 5, 4, 2
+ 6, 2, 3
+ 6, 3, 2

这就是用三颗骰子得到总和为**18种方法**。

结合这两种可能性，总共有$15 + 18 = 33$种获胜方式。所以，胜利概率**P**由以下公式给出：

$$ P = \frac{\text{获胜结果的数量}}{\text{所有可能的结果的总数}} $$

让我们计算一下这个概率。当你扔三颗公平的骰子时，它们的总和为7或11的概率约为0.1528（保留四位小数）。解释如下：

*   有**15种**组合可以得到总和7。
*   有**18种**可能得到总和为11的组合。
*   结合两者，总共有**33种**方式可以在总共216种可能的结果中获胜。因此，获胜概率为$33/216 \approx 0.1528$。

总之，当你掷三颗骰子时，它们的值总和约为15.28%的概率等于7或11。

## 平均数与标准差（MEAN AND STANDARD DEVIATION）

请计算集合$S = \{9, 2, -8, 17, 4, 37\}$中数字的**平均值**和**标准差**，并提供详细信息。

*Listing 6.16*展示了ChatGPT生成的用于计算一组数值的平均数和标准差的`mean_std.py`内容。

## 用四颗骰子摇到7或11（ROLL 7 OR 11 WITH FOUR DICE）

本节包含与ChatGPT的对话，以确定在抛掷四个平衡骰子的情况下投出7点或11点的概率。

**我**: 假设我扔了三颗公平的骰子，如果它们的总数值是7或11我就赢了。我赢的概率是多少？请提供解释。

**ChatGPT:**

当处理四颗骰子时，计算它们总和等于7点或**11点的概率比处理较少数量的骰子时要考虑很多更多的组合情况**。让我们一步步解决这个问题。

当你掷出4个骰子时，每个骰子都可以独立地落在它的6个面中的任意一个上。所以总共有$6 \times 6 \times 6 \times 6 = 1,296$种可能的结果。

为了确定获胜结果的总数（总和为7或**11点的组合数），我们将枚举每种情况下的组合：**我们先计算所有产生总和为**7的组合，然后计算所有产生总和为**11的组合**。最后，我们将两个情况的计数相加并除以总可能结果数以得出概率。这种计算方法相当复杂，所以我们使用编程方法来枚举所有可能的组合，并统计那些结果为7或**11点的数量。

当你抛掷四颗公平的骰子时，它们的值之和是7或**11的概率约为0.0957（保留四位小数）。解释如下：**存在几种四种骰子的可能组合可以加起来得到总和为**7点或者*points*。

在投掷四颗骰子的$6^4=1,296$种可能的结果中，有一些特定的组合的结果会得出一个和是7或**的点数。

使用编程方法，我们确定此类组合的数量相对于总可能结果的概率约为9.57%。

综上所述，当你扔掷四颗骰子时，它们值的总和等于7或者**1点的概率大约为*percents*。

## 3D Object (3d object)

### Independence

事件$A$和事件$B$是独立的，如果$P(A|B) = P(A)$且$P(B|A)=P(B)$。

### 独立性

事件A和事件B是独立的，如果`P(A|B) = P(A)`且`P(B|A) = P(B)`。

### Independence

Event A and Event B are independent if `P(A|B) = P(A)` and `P(B|A) = P(B)`.

### Independence

If events A and B are such that:

1. $P(AB)$ is defined as $S\setminus{2}$, then $\dots$

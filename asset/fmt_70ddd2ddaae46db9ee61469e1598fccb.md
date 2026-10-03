
```python
def predict(self, inputs):
    """
    Predict the next movement of the snake.

    inputs (list): The vision of the snake

    outputs (list): Outputs of the neural network (one for each direction)
    """
    weights = []
    for layer in range(len(self.bias)):
        weights.append(np.vstack((self.weights[layer], self.bias[layer])))
    outputs = np.matrix([inputs])
    for layerWeights in weights:
        outputs = self.addBias(outputs)
        outputs = outputs.dot(layerWeights)
        outputs[outputs < 0] = 0  # ReLU function
    return outputs
```

此方法将获取突触权重和偏置权重的值，并执行不同层权重与输入之间的矩阵乘法。然后应用 ReLU（*修正线性单元*）激活函数（非线性）来确定`outputs`列表中的输出值。

突触权重和偏置权重是需要确定的网络参数。它们的值将直接决定蛇在游戏某一时刻（一个状态）根据其视觉所表现出的行为。因此，我们需要尝试优化最初随机生成的权重，以期收敛到一个能产生蛇最佳行为的配置。

训练阶段由遗传算法处理。当以“训练”模式启动程序时，`SnakeTrainer.py`文件中的`SnakesManager`类将负责管理蛇群的世代训练。

在`train.py`文件中，选择蛇训练选项时，可以看到`SnakesManager`中使用的超参数定义：

```python
population = args.population
layers = [20, 10]
mutation = args.mutation
hunger = 150
elitism = args.elitism

snakesManager = SnakesManager(
    game,
    population,
    layersSize=layers,
    mutationRate=mutation,
    hunger=hunger,
    survivalProportion=elitism,
)
snakesManager.train()
```

这里使用了一个具有 26 个神经元输入层、两个分别包含 20 个和 10 个神经元的隐藏层，以及一个包含四个神经元的输出层（与之前定义的输入/输出一致）的网络。其他超参数在程序启动时定义。默认值为：种群大小 1000，变异概率 0.01，精英比例 0.12。它们都传递给`SnakesManager`类的构造函数，用于配置遗传算法的行为。然后调用该类的`train`方法：

```python
def train(self):
    # Best game score and fitness so far
    bestScore = -1
    bestFitness = -1
    itEnd = 0
    # Create new generations until the stop condition is satisfied
    while itEnd < 150:
        print(
            f"Generation {self.generation}, best: {bestScore}, bestfit: {bestFitness}"
        )
        self.eval_gen()
        currentScore = self.get_best_gen_score()
        currentFitness = self.get_best_gen_fitness()
        self.change_generation()
        # Check if the game score or fitness for this generation improved
        if currentScore <= bestScore and currentFitness <= bestFitness:
            itEnd += 1
        else:
            # Improvement + reset counter
            bestScore = max(bestScore, currentScore)
            bestFitness = max(bestFitness, currentFitness)
            itEnd = 0
```

此函数将评估当前世代，然后通过精英选择-交叉-变异-选择过程创建新世代，并重复此过程。只要新世代在每 150 代内至少有一次提升蛇的性能，此过程就会持续。`eval_gen`方法在性能测试期间评估一个世代中的不同神经网络。蛇的性能通过以下方法（来自`Snake`类）衡量：

```python
def compute_fitness(self, gameScore):
    """
    Compute the fitness of the snake based on the number of moves done
    and its game score.

    Return the snake's fitness (float)
    """
    bonus = self.get_nbr_move()
    self.fitness = gameScore ** 2 * bonus
    return self.fitness
```

分数代表蛇消耗的食物单位数量。奖励对应于达到该分数所需的移动次数。因此，蛇的性能通过以下函数计算：

`f(score, moves) = score² * moves`

```python
def change_generation(self):
    """
    Creates a new generation of snakes.
    """
    # Sort the snakes by their fitness (decreasing)
    newSnakes = sorted(
        self.snakes, key=lambda x: x.get_fitness(), reverse=True
    )
    # Select best snakes
    newSnakes = newSnakes[: int(self.nbrSnakes * self.survivalProportion)]
    # Generate new snakes
    while len(newSnakes) < self.nbrSnakes:
        # Create a new snake and add it to the next generation
        parents = self.pick_parents_rank(newSnakes)
        baby = parents[0].mate(parents[1], mutationRate=self.mutationRate)
        newSnakes.append(baby)
    # Update
    self.snakes = newSnakes
    self.bestGenFitness = 0
    self.bestGenScore = 0
    self.totalGenScore = 0
    self.generation += 1
```

在世代交替时，根据性能选择最佳蛇，并通过`Snake`类的`mate`方法（如下）创建新蛇。为此，根据排名选择两条蛇。通过`pick_parents_rank`方法，基于前一代蛇的交叉和变异创建新世代。

```python
def mate(self, other, mutationRate=0.01):
    """
    Mate with another state to create a new snake.

    other (Snake): The other snake that mates with this one
    mutationRate (float): The probability for the DNA to mutate

    Returns the newly created snake (Snake)
    """
    newDna = self.dna.mix(other.dna, mutationRate)
    return Snake(newDna)
```

`mate`函数调用`Dna`类的`mix`方法，而`mix`方法又使用以下`cross_layer`、`crossover`、`mutate_layer`和`mutate`函数：

```python
def mix(self, other, mutationRate=0.01):
    """
    Mix the copy of this DNA with the copy of another one to create a new one.
    A crossover is first performed on the two DNA, giving a new one,
    then the new DNA is mutated.

    other (Dna): The other DNA used for the mixing
    mutationRate (float): The probability for a weight or bias to be mutated
    """
    newWeights = self.crossover(self.weights, other.weights)
    newBias = self.crossover(self.bias, other.bias)
    newDna = Dna(newWeights, newBias)
    newDna.mutate(mutationRate)
    return newDna

def cross_layer(self, layer1, layer2):
    """
    Performs a crossover on two layers.

    layer1 (list): The first layer used to do the crossover
    layer2 (list): The second layer used to do the crossover
    """
```

返回结果的副本（列表）

```python
lineCut = rd.randint(0, np.size(layer1, axis=0) - 1)

if len(layer1.shape) == 1: # the layer is only one dimension
    return np.hstack((layer1[:lineCut], layer2[lineCut:]))

columnCut = rd.randint(0, np.size(layer1, axis=1) - 1)
res = np.vstack(
    (
        layer1[:lineCut],
        np.hstack(
            (layer1[lineCut, :columnCut], layer2[lineCut, columnCut:])
        ),
        layer2[lineCut + 1 :],
    )
)
return res
```

```python
def crossover(self, dna1, dna2):
    """
    Performs a crossover on the layers (weights and biases).

    dna1 (Dna): The first DNA on which the crossover is performed
    dna2 (Dna): The second DNA on which the crossover is performed

    Returns the crossover of the two DNA (list)
    """
    res = []
    for layer in range(len(dna1)):
        newLayer = self.cross_layer(dna1[layer], dna2[layer])
        res.append(newLayer)
    return res
```

G0101094-L'intelligence artificielle en pratique avec Python-INT-.book Page 81 Thursday, February 2, 2023 4:42 PM

## 玩转贪吃蛇

**81**

*第 5 章*

```python
def mutate_layer(self, layer, mutationRate=0.01):
    """
    Mutate a layer by adding a value from a gaussian distribution of mean 0
    and standard deviation of 0.5

    layer (list): The layer that is mutated
    mutationRate(float): The probability for a value of the layer to be mutated
    """
    with np.nditer(layer, op_flags=["readwrite"]) as it:
        for x in it:
            if rd.random() < mutationRate:
                x[...] += min(max(rd.gauss(0, 0.5), -1), 1)
```

```python
def mutate(self, mutationRate=0.01):
    """
    Mutate the DNA.

    mutationRate (float): The probability for a value of the layer to be mutated
    """
    # Mutation of the weights
    for layer in self.weights:
        self.mutate_layer(layer, mutationRate)

    # Mutation of the bias
    for layer in self.bias:
        self.mutate_layer(layer, mutationRate)
```

这些函数用于对将被选入下一代的不同蛇执行交叉和变异操作。我们蛇的神经网络参数因此会收敛，大约在 200 代之后，达到在死亡前吞食约 50 到 70 个食物单位的分数（在足够多的代数之后，有可能获得更好的分数）。

G0101094-L'intelligence artificielle en pratique avec Python-INT-.book Page 82 Thursday, February 2, 2023 4:42 PM

![](img/index-97_1.png)

G0101094-L'intelligence artificielle en pratique avec Python-INT-.book Page 83 Thursday, February 2, 2023 4:42 PM

# 6

## 玩转俄罗斯方块

**图 6–1**

为您提供的用于俄罗斯方块游戏的 Python 软件截图。

![](img/index-98_1.png)

G0101094-L'intelligence artificielle en pratique avec Python-INT-.book Page 84 Thursday, February 2, 2023 4:42 PM

**Python 人工智能实践**

**84**

### 原理 – 算法选择

俄罗斯方块是一款非常流行的单人电子游戏，创建于 1984 年。玩家的目标是通过操作被称为*tetrominos*（四格骨牌）的、逐渐下落的方块，使其嵌入游戏区域，从而尽可能长时间地生存下去。每当一个方块被放置在游戏区域上，一个新的方块就会开始下落。目标是保持在游戏区域的边界内，为此，玩家必须通过操作四格骨牌来填满行。当一行被填满时，它会被消除（这可以防止游戏区域上升并填满屏幕，导致玩家失败），玩家会获得一定的分数。人工智能玩俄罗斯方块有很多种方式。和往常一样，由于混淆和混合是必然的，在这些尝试中，我们可以找到遗传算法、搜索算法和强化学习算法。

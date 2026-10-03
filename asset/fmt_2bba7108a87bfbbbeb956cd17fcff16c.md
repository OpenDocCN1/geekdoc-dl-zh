
```python
class Electric:
    def __init__(self, battery_size):
        self.battery_size = battery_size

    def battery_info(self):
        return f"Capacity: {self.battery_size} kWh"

class ElectricCar(Car, Electric):
    def __init__(self, make, model, year, doors, battery_size):
        Car.__init__(self, make, model, year, doors)
        Electric.__init__(self, battery_size)

    def electric_car_info(self):
        return f"{self.car_info()}, {self.battery_info()}"

ecar = ElectricCar("Tesla", "Model S", 2022, 4, 100)
print(ecar.electric_car_info())
```

这里，`ElectricCar` 同时继承自 `Car` 和 `Electric`，展示了多继承。这种方法能够容纳更丰富的类行为，增强了模型的表达能力，但也可能引入与 Python 3 中方法解析顺序（MRO）相关的复杂性，该顺序使用 C3 线性化算法来确定方法继承顺序。

多态确保方法可以根据对象的类来以不同方式处理对象。在实践中，这意味着一个单一的接口可以表示不同的底层数据类型。这可以通过方法重写来实现，即子类提供一个在其父类中已经定义的方法的具体实现。

```python
class Animal:
    def sound(self):
        return "Some sound"

class Dog(Animal):
    def sound(self):
        return "Bark"

class Cat(Animal):
    def sound(self):
        return "Meow"

def animal_sound(animal):
    return animal.sound()

dog = Dog()
cat = Cat()
print(animal_sound(dog))
print(animal_sound(cat))
```

在这个场景中，`Dog` 和 `Cat` 都继承自 `Animal` 并重写了 `sound` 方法。函数 `animal_sound` 通过调用 `sound` 来演示多态，动态绑定到 `Dog` 或 `Cat` 的相关方法实现。

多态也可以通过运算符重载来实现，它扩展或改变了运算符处理新数据类型或对现有数据类型执行改进操作的能力：

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

    def __str__(self):
        return f"({self.x}, {self.y})"

v1 = Vector(2, 3)
v2 = Vector(5, 7)
v3 = v1 + v2
print(v3)
```

`__add__` 方法重写了 `+` 运算符以执行向量加法。此类方法允许与用户定义类型进行直观交互，模仿内置类型的行为。此外，Python 中的多态在超越单个类的集成和应用中具有根本性的实用价值。

理解 Python 中的继承和多态有助于编写既灵活又模块化的代码。多态行为支持开发能够增强不同类之间互操作性的接口。当类实现相同的方法时，这些方法可以独立于类类型被调用，从而实现可扩展和可维护的程序架构。

继承结构经过精心设计，考虑了 DRY（不要重复自己）原则，并确保类层次结构之间保持逻辑关系。这不仅避免了冗余，还加速了开发、简化了调试，并简化了未来的适应或增强。

Python 凭借其动态和解释性的特性，通过强调继承和多态实用性的库和框架扩展了这些面向对象的原则，强化了它们在反射编程、组件集成和设计模式实现中的作用。

有效利用这些面向对象范式能够产生健壮的代码库，能够封装功能、增强可重用性，并确保在软件生命周期内可预测的数据访问路径。这确保了按照现代软件开发实践的要求，无缝地构建和扩展复杂系统。进一步研究封装和其他面向对象方法将充实规范 Python 编程的更多方面，利用面向对象编程来应对多样化和不断发展的计算任务。

### 4.4 封装与数据隐藏

封装和数据隐藏是面向对象编程中的关键机制，它们对降低系统复杂性和增强代码安全性与可维护性有显著贡献。封装涉及将数据和操作这些数据的方法捆绑在一个单元或类中。这个概念结合了限制直接访问对象某些组件的过程，提供了一个受控的交互接口。数据隐藏是封装的一个方面，它强制限制对对象内部状态的访问，防止外部实体直接篡改它。

在 Python 中，封装和数据隐藏通常通过定义类及其属性或方法的命名约定来实现。尽管 Python 提供了动态改变对象结构的灵活性，但适当的封装实践为维护数据完整性和安全性提供了更稳定的方法。

在一个典型的封装类中，实例变量和方法以单下划线为前缀，以传达其预期的可访问性级别：

```python
class Employee:
    def __init__(self, emp_id, name, salary):
        self.__emp_id = emp_id
        self._name = name
        self.__salary = salary

    def display_employee_info(self):
        return f"Employee ID: {self.__emp_id}, Name: {self._name}"

    def get_salary(self):
        return self.__salary

    def set_salary(self, salary):
        if salary > 0:
            self.__salary = salary
        else:
            raise ValueError("Salary must be positive")

employee = Employee(101, "Alice", 70000)
print(employee.display_employee_info())
print(employee.get_salary())
employee.set_salary(75000)
print(employee.get_salary())
```

在这个 `Employee` 类中，`__emp_id` 和 `__salary` 是私有属性，表示它们不应该从类外部直接访问。然而，`_name` 是一个受保护的属性，暗示用于内部或子模块使用，但与私有成员相比限制较少。尽管这些访问级别不是由 Python 解释器强制执行的，但遵守这些约定对于可靠的封装至关重要。

Python 的封装允许使用名称修饰来访问这些私有变量。解释器以一种使其对类唯一的方式改变变量的名称，使其只能通过特定模式访问。例如，`__salary` 在内部被重命名为 `_Employee__salary`，使其不易被意外更改或访问：

```python
## 使用名称修饰访问私有成员
print(employee._Employee__salary)  # 绕过封装的访问
```

本示例突显了在 Python 中封装在技术上是可以被规避的。然而，建议保持封装的规范性，因为它确保对象中的数据通过清晰、受限的接口进行管理。

封装超越了对对象内部数据和方法的访问限制——它引入了 getter 和 setter 方法（也称为访问器和修改器）的概念，用于受控的数据检索和更新。这不仅有助于保护私有数据，还提供了一个抽象层，以便在访问属性时实施检查或转换：

```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance

    def get_balance(self):
        return self.__balance

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
            return f"Deposited ${amount}. New balance: ${self.__balance}"
        else:
            return "Invalid deposit amount"

    def withdraw(self, amount):
        if amount <= self.__balance:
            self.__balance -= amount
            return f"Withdrew ${amount}. Remaining balance: ${self.__balance}"
        else:
            return "Insufficient funds"

account = BankAccount(1000)
print(account.deposit(500))
print(account.withdraw(200))
print(account.get_balance())
```

在这个 `BankAccount` 类中，直接访问 `__balance` 是被禁止的，而是利用方法在更改余额之前验证交易，从而维护数据完整性。因此，封装允许在属性处理中引入业务逻辑。

封装还确保了关注点分离，这是一个促进类职责的原则。通过封装数据和功能，可以在不影响外部接口的情况下更改类的实现细节，从而在类内部需要更新时，无需在系统其他地方进行大量代码修改。这维护了代码库的健壮性，正如在 API 或库中所展示的那样，其内部逻辑可能改变，但外部方法签名保持一致。

Python 的装饰器通过属性装饰器（`@property`）进一步增强了封装，将方法调用转换为无缝的属性式访问，在核心可用性与传统封装结构之间取得平衡：

```python
class Temperature:
    def __init__(self, celsius):
        self.__celsius = celsius

    @property
    def celsius(self):
        return self.__celsius

    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Temperature cannot be below absolute zero")
        self.__celsius = value

    @property
    def fahrenheit(self):
        return (self.__celsius * 9/5) + 32

temp = Temperature(25)
print(temp.celsius)
print(temp.fahrenheit)
temp.celsius = 30
print(temp.fahrenheit)
```

`Temperature` 类展示了使用属性进行封装，以实现有意义的数据访问和转换，允许直观的交互，同时封装了验证逻辑。

尽管封装历史上与对象内的数据隐藏有关，但在 Python 编程中，它扩展到了模块或包级别，实现了功能的封装。这可以通过使用下划线前缀的模块或函数名来实现，表示这些是打算在包内部使用的内部组件，但实际上是可以访问的：

```python
## Internal use module element
def _internal_function():
    return "This function is for internal use only"
```

Python 的封装范式，尽管在执行上是软性的，但为构建弹性、模块化的应用程序建立了一种结构化方法。遵循数据封装约定使开发者能够构建行为可预测且一致的代码库，有效地将接口与实现分离，并确保跨不同程序的逻辑完整性。仔细应用封装原则为构建连贯的系统铺平了道路，既保护了程序数据和操作，又能在需求变化时促进适应性。围绕封装的全面叙述随着封装元素与其他 OOP 范式协同工作而展开，以完善复杂系统的架构和编排。

### 4.5 魔术方法与运算符重载

魔术方法，也称为特殊方法或 dunder 方法（因其双下划线前缀和后缀），是 Python 面向对象能力的一个关键方面，它允许为内置操作定制对象行为。它们促进了运算符重载，允许开发者为用户定义的类定义或扩展运算符的功能，从而增强语言的表达力和灵活性。

魔术方法涵盖广泛的功能，从对象创建到算术计算、对象表示和自定义迭代。为了在 Python 中有效地进行运算符重载和利用魔术方法，理解这些方法的上下文和意图至关重要。

魔术方法在响应特定 Python 操作时被隐式调用。例如，`__init__` 初始化对象，`__str__` 和 `__repr__` 处理字符串表示，`__add__`、`__sub__` 及其对应方法管理算术操作，还有更多。以下是一个展示一些典型魔术方法的示例：

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __add__(self, other):
        if isinstance(other, Vector):
            return Vector(self.x + other.x, self.y + other.y)
        raise TypeError("Operand must be of type Vector")

    def __sub__(self, other):
        if isinstance(other, Vector):
            return Vector(self.x - other.x, self.y - other.y)
        raise TypeError("Operand must be of type Vector")

    def __str__(self):
        return f"Vector({self.x}, {self.y})"

    def __eq__(self, other):
        return self.x == other.x and self.y == other.y

    def __ne__(self, other):
        return not self.__eq__(other)

v1 = Vector(2, 3)
v2 = Vector(4, 5)
v_sum = v1 + v2      # Uses __add__
v_diff = v1 - v2      # Uses __sub__
are_equal = v1 == v2  # Uses __eq__
print(v_sum)          # Outputs via __str__
print(v_diff)         # Outputs via __str__
print(are_equal)
```

这里，`Vector` 类实现了几个基本的魔术方法：

- `__add__` 和 `__sub__` 定义了 `Vector` 对象的加法和减法。

- `__str__` 自定义了 `Vector` 对象如何转换为字符串。

- `__eq__` 和 `__ne__` 分别定义了相等和不等比较。

这些功能允许 `Vector` 实例直观地执行算术操作，类似于原始数据类型，从而利用运算符重载创建无缝且可读的代码接口。

Python 提供了大量的魔术方法用于算术（`__mul__`、`__truediv__` 等）、逻辑（`__and__`、`__or__` 等）、就地操作（`__iadd__`、`__isub__` 等）以及其他方面，如数据表示和上下文管理。探索魔术方法的深度，复杂的算术或聚合操作获得了直观的表达性。

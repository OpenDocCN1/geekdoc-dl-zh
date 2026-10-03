
```python
class X(object):
    def __new__(cls, *args, **kwargs):
        print("new")
        print(args, kwargs)
        return object.__new__(cls)

    def __init__(self, *args, **kwargs):
        print("init")
        print(args, kwargs)

x = X(1,2,3,a=4)
```

```
new
(1, 2, 3) {'a': 4}
init
(1, 2, 3) {'a': 4}
```

这种方法对于工厂设计模式很有用。

```python
class WindowsVM(object):
    def __init__(self, state="off"):
        print("New windows vm. state : %s" %state)
    def operation(self):
        print("windows ops")

class LinuxVM(object):
    def __init__(self, state="off"):
        print("New linux vm. state : %s" %state)
    def operation(self):
        print("linux ops")

class VM(object):
    MAP = {"Linux" : LinuxVM, "Windows": WindowsVM}

    def __new__(self, vm_type, state="off"):
        # return object.__new__(VM.MAP[vm_type]) #--不会调用其他类的 init
        vm = object.__new__(VM.MAP[vm_type])
        vm.__init__(state)
        return vm

vm1 = VM("Linux")
print(type(vm1))
vm1.operation()
print()
```

```python
vm2 = VM("Windows", state="on")
print(type(vm2))
vm2.operation()
```

```
New linux vm. state : off
<class '__main__.LinuxVM'>
linux ops

New windows vm. state : on
<class '__main__.WindowsVM'>
windows ops
```

## 6.7 属性

属性是为实例变量访问添加行为的方式，即在访问变量时触发一个函数。这最常用于 getter 和 setter。

```python
# 简单示例
class C(object):
    def __init__(self):
        self._x = None

    def getx(self):
        print("getx")
        return self._x

    def setx(self, value):
        print("setx")
        self._x = value

    def delx(self):
        print("delx")
        del self._x

    x = property(getx, setx, delx, "I'm the 'x' property.")

c = C()
c.x = 5 # 所以当我们使用 C 对象的 'x' 变量时，getter 和 setter 被调用了！
print(c.x)
del c.x

#print(C.x) 错误
```

```
setx
getx
5
delx
```

```python
# 同样的属性也可以用装饰器的形式使用！
class M(object):
    def __init__(self):
        self._x = None

    @property
    def x(self):
        print("getx")
        return self._x

    @x.setter
    def x(self, value):
        print("setx")
        self._x = value

    @x.deleter
    def x(self):
        print("delx")
        del self._x

m = C()
m.x = 5
print(m.x)
del m.x
```

```
setx
getx
5
delx
```

那么这个魔法是如何发生的？属性是如何工作的？碰巧属性是数据描述符。描述符是具有`__get__`、`__set__`、`__del__`方法的对象。当作为成员变量被访问时，相应的函数会被调用。`property`是一个实现了这个描述符接口的类，仅此而已。

```python
# 这是 property 的纯 Python 实现

class Property(object):
    "Emulate PyProperty_Type() in Objects/descrobject.c"

    def __init__(self, fget=None, fset=None, fdel=None, doc=None):
        self.fget = fget
        self.fset = fset
        self.fdel = fdel
        if doc is None and fget is not None:
            doc = fget.__doc__
        self.__doc__ = doc

    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        if self.fget is None:
            raise AttributeError("unreadable attribute")
        return self.fget(obj)

    def __set__(self, obj, value):
        if self.fset is None:
            raise AttributeError("can't set attribute")
        self.fset(obj, value)

    def __delete__(self, obj):
        if self.fdel is None:
            raise AttributeError("can't delete attribute")
        self.fdel(obj)

    def getter(self, fget):
        return type(self)(fget, self.fset, self.fdel, self.__doc__)

    def setter(self, fset):
        return type(self)(self.fget, fset, self.fdel, self.__doc__)

    def deleter(self, fdel):
        return type(self)(self.fget, self.fset, fdel, self.__doc__)

# 在直播环节，解释这如何映射到
# 之前装饰器版本的 property。
```

## 6.8 元类

元类是创建新类的类（或者更确切地说，是一个其实例本身就是类的类）。当你想要动态创建自己的类型时，它们很有用。例如，当你必须基于描述文件（XML）创建类时——就像在某些基于 WSDL 构建的库（如 PyVmomi）中，或者在你想要动态混合两种或多种类型的类以创建一个新类的情况下（例如，一个 VM 类型、一个 OS 类型和一个接口类型——用于自动化团队开发的 NuTest 框架中）。

另一个原因是在用户定义的类中强制执行某些检查/设置限制。就像抽象基类（ABCMeta）的情况一样。创建用户定义类的元类可以运行一些预检查（例如是否定义了某些函数等），并在需要时进行一些预处理（添加新方法等）。

```python
class MyMet(type):
    """Here we see that MyMet doesn't inherit 'object' but rather 'type' class - the builtin metaclass"""
    def __new__(cls, name, bases, attrs):
        """
        Args:
            name (str) : name of the new class being created
            bases (tuple) : tuple of the classes which are the parents of cls
            attrs (dict) : the attributes that belong to the class
        """
        print ("In new")
        print (name)
        print (bases)
        print (attrs)
        return super(MyMet, cls).__new__(cls, name, bases, attrs)

    def __init__(self, *args, **kwargs):
        print ("In init")
        print (self)
        print (args)
        print (kwargs)

class Me(object):
    __metaclass__ = MyMet

    def foo(self):
        print ("I'm foo")

m = Me()
m.foo()
```

```
I'm foo
```

在这种情况下，我们看到“m”作为“Me”的一个实例，其行为符合预期。这里我们使用元类只是为了打印出流程，但我们能做的远不止这些。另外，如果你注意到，我们会发现`__init__`的参数与`__new__`的参数相同，这也符合预期。

```python
class MyMet(type):
    """Here we see that MyMet doesn't inherit 'object' but rather 'type' class - the builtin metaclass"""
    def __new__(cls, name, bases, attrs):
        """
        Args:
            name (str) : name of the new class being created
            bases (tuple) : tuple of the classes which are the parents of cls
            attrs (dict) : the attributes that belong to the class
        """
        print ("In new")
        print (name)
        print (bases)
        print (attrs)
        def foo(self):
            print ("I'm foo")
        attrs['foo'] = foo
        return super(MyMet, cls).__new__(cls, name, bases, attrs)

    def __init__(self, name, bases, attrs):
        print ("In init")
        print (self) # actually the object being created
        print (name)
        print (bases)
        print (attrs)
        def bar(self):
            print ("I'm bar")
        setattr(self, "bar", bar)

    def test(self):
        print ("in test")

    #def __call__(self):
    #    print "self :", self
    # Note : If I override call here, then I have to explicitly call self.__new__
    #         otherwise it is completely skipped. Normally a class calls type's __call__
    #         which re-routes it to __new__ of the class
```

```python
class Me(object):
    __metaclass__ = MyMet

    def foo(self):
        pass

    def bar(self):
        pass
```

```python
print ("\n-----------------------------------\n")

m = Me()
print (type(Me)) # not of type 'type' anymore!
m.foo()
m.bar()
print (type(m))
```

```
-----------------------------------

<class 'type'>
<class '__main__.Me'>
```

注意，`__metaclass__`的作用是告诉解释器解析相关的类，获取名称、属性字典和基类，并使用一个“type”类型（在本例中是`MyMet`类）来创建它。在其最原始的形式中，这就是类被创建的方式，使用内置的“type”类。我们在NuTest中经常使用这种方法来动态混合类。

```python
class A(object):
    def __init__(self):
        print ("init A")
    def foo(self):
        print ("foo A")
    def bar(self):
        print ("bar A")

class B(object):
    def __init__(self):
        print ("init B")
    def doo(self):
        print ("doo B")
    def bar(self):
        print ("bar B")

def test(self):
    print ("Self : ", self)

Cls = type("C", (A,B), {"test": test})

c = Cls()
print (Cls)
print (Cls.__name__, type(Cls))
print (c)
```

## 6.8 元类

```
init A
<class '__main__.C'>
C <class 'type'>
<__main__.C object at 0x000002C3C0855448>
```

```python
c.foo()
c.bar()
c.doo()
c.test()
```

```
foo A
bar A
doo B
Self : <__main__.C object at 0x000002C3C0855448>
```

## 第7章

Python数据分析

**摘要** 本章将介绍算法开发中的伦理问题以及用于数据分析的常用工具。伦理是开发人工智能算法时的一个重要考量因素。计算机的输出源自作为输入提供的数据以及人工智能开发者开发的算法，这些开发者必须对其分析负责。本章涵盖了Numpy、Pandas和Matplotlib等工具，以辅助数据分析过程。Numpy是一套强大的工具集，用于高效处理完整的数据列表。Pandas是一个旨在使处理“关系型”或“标记”数据变得简单直观的软件包。最后，Matplotlib是一个强大的Python绘图库，用于数据可视化。

**学习成果：**

-   识别伦理推理中的概念，这些概念可能影响我们对数据的分析和结果。

-   学习并应用来自Numpy、Pandas和Matplotlib核心数据分析库的一套基本方法。

数据已成为我们这个时代最重要的语言，它为从自动化机器的智能到医疗诊断中的预测分析等一切事物提供信息。此类系统所需原始资源（数据、软件、分布式计算和传感器）成本的急剧下降和易于获取，正在推动数据驱动决策的采用和增长。

随着收集个人和系统数据变得越来越容易，各种从未接受过此类需求培训的专业人士，正努力应对分析和数据管理技能的不足，以及拥有和使用此类数据和工具所带来的伦理风险。

在我们继续进行技术培训之前，请考虑以下关于我们所使用数据的伦理问题。

## 7.1 伦理

计算机无法做出决策。它们的输出是所提供的输入数据以及应用于分析该输入的算法的绝对函数。计算机在决策中的辅助作用并不能取代人类的责任和问责。

应该期望数据和算法都能经得起审查，以证明其输出所做出的任何和所有决策是合理的。“计算机说不行”并非一个无可置疑的陈述。
